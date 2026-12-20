# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 16:29** · publicado em **20/12/2026 16:29** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 16:29 · sessao 36f7dcf30e6b · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: completar as sequências de trava pendentes antes de decidir a ordem global | onde: app/ponto/services/geofence.py:282-292,357-358,394-398

# MAPA-TRAVAS — LEITURA

Hash informado: `4c2c73a300a90d77f6fb5e2a9665cf974fbfa660`.

**Resultado parcial.** Há uma ordem explícita para os escritores de chamados e para a trava de entrega. A ordem global envolvendo vínculo, Posto, CelulaDia e ContadorPauta ainda está [nao verificado]. Os trechos lidos também revelam decisões de cadastro tomadas antes da aquisição das travas. `app/chamados/models.py:3239-3338`, `app/folha/export.py:599-620`, `app/ponto/services/geofence.py:282-398`.

## 1. JA FAZ? Mapa dos escritores

### Legenda

- `S/` = `app/ponto/services/`
- `M/` = `app/ponto/management/commands/`
- E = Empresa, C = Colaborador, V = vínculo de escala, D = DisputaSupervisao, Ch = ChamadoColaborador, P = PerguntaDisputa.
- SFU = `select_for_update`.
- Uma chamada delegada com sequência interna pendente está marcada como [nao verificado].
- INSERT, UPDATE e DELETE identificam operações de escrita. A aquisição efetiva das travas decorrentes das FKs e o momento de verificação de cada constraint permanecem [nao verificado].

As referências abreviadas correspondem aos caminhos indicados acima.

### Travas compartilhadas encontradas seguindo as chamadas

| Porta compartilhada | Ordem demonstrada | Referência |
|---|---|---|
| `PerguntaDisputa.trava_na_ordem` | MetricaSnapshot, quando solicitado → C por PK crescente, SFU `no_key=True` → D por PK → Ch por PK → P por PK, SFU `of=('self',)`. Os três últimos grupos dependem dos argumentos. | `app/chamados/models.py:3239-3338` |
| `travar_entrega` | E, SFU `no_key=True`. Exige transação aberta e registra a aquisição. | `app/folha/export.py:599-620` |
| `_abrir_ato` de ausência | E → C → Ausencia, SFU `of=('self',)`, com releitura da instância. | `S/ausencia.py:118-141` |
| Emissão de disputa | C → universo de D abertas → universo de Ch vivos. | `app/chamados/services/disputa_emissao.py:577,714`, `app/chamados/models.py:3239-3338` |
| `travar_contador` | ContadorPauta, criação se necessário → SFU. | `app/pautas/services.py:369-379` |
| `lavrar` contador | ContadorPauta, criação se necessário → UPDATE. Os `count()` sobre Pauta entram no cálculo do UPDATE. | `app/pautas/services.py:382-395` |

### Serviços — cadastro, escala e cobertura

| Porta | Entidades na ordem encontrada | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| Designar cobertura | INSERT OrdemSubstituicao → transição Ch → nota. Pais envolvidos incluem titular, substituto, Posto e escala. Travas internas e FK [nao verificado]. `S/cobertura.py:103-138` | `S/cobertura.py:102` | Não. Cadastro e disponibilidade anteriores, `:74-93` | Push síncrono depois do atomic local, `:161-188`. UPDATE da ordem, `:192` | Disponibilidade e IntegrityError, `:85-93,145-159` | Supervisor POST, `:24-34` |
| Declarar cobertura passada, com substituto | INSERT OrdemSubstituicao → marcar Pauta feita → transicionar Ch → nota. `S/cobertura.py:298-337` | `:292` | Não, escala e marcos anteriores, `:285-290` | Evento dentro, `:302-307` | Temporal, identidade e dedup, `:280-296` | Pessoa, `:252-268` |
| Declarar cobertura passada, sem substituto | Ch → nota → escrever Pauta. Ordem efetiva das travas delegadas [nao verificado]. `S/cobertura.py:339-350` | `:292` | Não, `:285-290` | Sem push nesse ato, `:260-262` | Temporal e dedup, `:280-296,339` | Pessoa, `:252-268` |
| Declarar folga | C → `lancar_folga` com vínculo anteriormente carregado → fechar fio. Travas de V/CelulaDia internas [nao verificado]. `S/declarar_dia.py:190-209` | `:188` | Não para V, `:182-193` | [nao verificado] | Veto de precedência, `:120` | Admin, `:156-158` |
| Declarar falta | Delega a `veredito_celula`. `S/declarar_dia.py:213-219` | [nao verificado] | [nao verificado] | [nao verificado] | Veto e confirmação do retorno, `:120,217` | Admin, `:156-158` |
| Lançar ausência pelo copiloto | `criar_ausencia`. Sequência interna [nao verificado]. `S/checar_ausencia.py:45-48` | [nao verificado] | [nao verificado] | [nao verificado] | Delegada [nao verificado] | Pessoa, `:44-48` |

### Serviços — ponto, chamados e batidas

| Porta | Entidades na ordem encontrada | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| Reconciliar cluster espúrio | Fechar Ch → abrir Ch. `S/cluster_espurio.py:191-215`. Travas delegadas [nao verificado]. | Sem atomic comum demonstrado, `:178-218` | Não demonstrada, situação e escala anteriores, `:185-189` | [nao verificado] | Situação e escala, `:185-188` | Cron/cartório, `:179-181` |
| Tratar legado do cluster | C, SFU pelo helper → reabrir Ch. `S/cluster_espurio.py:281-289` | `:280` | Sim, Ch, C e universo, `:283-285` | Evento interno, `:293-299` | Conferência do universo, `:264-268,285` | Pessoa, `:241-242` |
| Cobrar supervisão por afastado | Escrever Pauta. `S/afastado_avisa.py:74-79` | Sem atomic local demonstrado, `:46-83` | Não, `:62-68` | Falhas capturadas, `:80-83` | PK e dedup, `:54-68` | Batida, `:93-94` |
| Registrar alerta de turno | AlertaTurno `get_or_create` referenciando C. Trava FK [nao verificado]. `S/alerta_turno.py:24-25` | [nao verificado] | Não local, `:19-25` | [nao verificado] | Idempotência do `get_or_create`, `:24` | Cron, `:22` |
| Apagar alertas em ensaio | DELETE AlertaTurno. `S/alerta_turno.py:32` | [nao verificado] | [nao verificado] | [nao verificado] | Exige banco de ensaio, `:30-31` | [nao verificado] |
| Resolver cobrança de entrada sincronizada | Ch, transição com pauta → nota → Justificativa UPDATE → fechar disputa. `S/entrada_sincronizada.py:28-64` | Delegado [nao verificado] | Dia, Ch e marcos lidos antes, `:28-34` | Nota, `:39` | Delegada [nao verificado] | Evento, `:19-65` |
| `flip_tipo` | C → Batida, SFU. `S/flip_batida.py:23-24` | `:20` | Parcial, Batida relida `:25`, consulta de competência `:41-45` | Anotar e recomputar, `:51-60`. Forma de despacho [nao verificado] | Trava de C, `:23` | Pessoa ou serviço chamador [nao verificado] |
| Verificar geofence | Escritas AlertaGeofence → push → C, SFU → abrir/anexar Ch. `S/geofence.py:271-320,333-340,357-369` | `:357`, subato de chamado | Não para posto e raio, `:258-292,394-398` | Push síncrono antes desse atomic, `:333-340` | Recusa de nascimento e consulta de Ch vivo, `:359-364` | Batida, `:254-406` |
| Reavaliar chamados geofence | Consulta Posto → retratar Ch. Ordem interna [nao verificado]. `S/geofence.py:433-452` | Delegado [nao verificado] | Não demonstrada, `:433-443` | Log, `:458` | Recusa/retenção da porta, `:455-456` | Comando/evento de cadastro, `:417-424` |
| Fechar pelo marco do colaborador | Leitura CelulaDia → porta de fecho → nota. Ordem interna [nao verificado]. `S/lastro.py:488-498` | `:498` | [nao verificado] | Nota no mesmo ato, `:496-498` | Gate de fecho, `:496` | [nao verificado] |
| Regularizar turno órfão | Justificativa `get_or_create` → UPDATE → nota. Chamados e ausência internos [nao verificado]. `S/regularizacao.py:89-137` | `:87` | [nao verificado] | Nota, `:137` | [nao verificado] | [nao verificado] |
| Triagem, solicitar anuência | C, SFU → atendimento delegado. `S/triagem_batida.py:331-332` | `:331,382` | [nao verificado] | [nao verificado] | `leitura_de_donos_do_ato`, `:331` | Pessoa, `:331-382` |
| Triagem, bloqueio de horário CLT | C, SFU → Ch, com contexto horário/escala. `S/triagem_batida.py:450-479` | `:450` | [nao verificado] | Sessão, `:490` | `leitura_de_donos_do_ato`, `:450` | Pessoa, `:450-494` |
| Triagem, regularizar saída | Justificativa `update_or_create` → portas do atendimento. `S/triagem_batida.py:261-281` | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa, `:225-281` |
| Triagem, registrar E/S | Turno, escala e substituição anteriormente lidos → chamada de registro da batida → disputa → geofence/autoresolução. `S/triagem_batida.py:663-727,743-766` | Ordem interna do registro [nao verificado] | Dados anteriores às chamadas, `:663-727` | Geofence e autoresolução após registro, `:765-766` | Caminho sem recusa por horário, `:491-494` | Batida de chão, `:630-779` |
| Autoresolver F2/F4 | Consultar turno, Ch e CelulaDia → transicionar Ch → nota → Justificativa UPDATE. `S/triagem_batida.py:539,589-626` | Delegado [nao verificado] | Não demonstrada, `:539,589-609` | Nota, `:616` | [nao verificado] | Evento da batida, `:526-626,765-766` |
| Retratar batida por humano | `retratar_batida`, após conferir motivo ativo. `S/retratar_humano.py:175-185` | Delegado [nao verificado] | [nao verificado] | [nao verificado] | Conferência de motivo, `:175-180` | Pessoa, `:159-197` |
| Desfazer retratação humana | Anotar batida. Ordem interna [nao verificado]. `S/retratar_humano.py:217` | [nao verificado] | Prazo/status anteriores, `:207-215` | [nao verificado] | Prazo e status, `:207-215` | Pessoa, `:200-220` |
| Cobrar furos sem cobrança | `cartorio.julgar_celula`, com `forcar`. `S/furos_sem_cobranca.py:128` | Delegado [nao verificado] | C buscado antes da chamada, `:127` | [nao verificado] | Delegada [nao verificado] | Serviço público, `:117-132` |
| Vigia de hora | Advisory de sessão por E → julgamento CelulaDia. `S/vigia_de_hora.py:146-150,183,189` | Subato de emissão `:123` | Candidatos/decisão anteriores ao atomic, `:108-124` | Outbox `emitir_evento_celula`, `:124` | Advisory e avaliação temporal, `:146-183` | Cron, `M/vigia_de_hora.py:15,24` |

### Serviços — folha, HE e lavras

| Porta | Entidades na ordem encontrada | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| Autorizar HE período, prévia | `autorizar_em_lote` → escrever Pauta. `S/autorizacao_he_periodo.py:277,299-302,244-246` | `:321`, rollback `:323` | Parcial, limite lido antes `:276`, números medidos novamente `:280` | On_commit cancelado pelo rollback, `:316-318` | [nao verificado] | Pessoa, `:306-318` |
| Autorizar HE período, confirmação | `autorizar_em_lote` → escrever Pauta. `S/autorizacao_he_periodo.py:277,299-302` | `:343` | Parcial, `:276-280` | Pauta no atomic, `:226-228`. Recalcular por evento em on_commit, `:316-318` | Comparação do diff, `:345-346` | Pessoa, `:330-339` |
| Lavrar DiaPago | DELETE DiaPago → bulk_create DiaPago. Referência C. `S/dia_pago.py:377-395` | `:393` | Não, monta dados antes, `:377-390` | [nao verificado] | [nao verificado] | [nao verificado] |
| Retratar DiaPago exportado | bulk_update DiaPago → salvar ajuste → bulk_create. `S/dia_pago.py:622-629` | `:618` | Não, lê FechamentoMensal, grade e DiaPago antes, `:545-551,588-605` | Evento da guarda antes do atomic, `:538-540` | Competência guardada, `:535-544` | Comando, `:506` |
| Apurar furo da exportada | UPDATE DiaPago verdadeiro → UPDATE falso. `S/dia_pago.py:761-763` | `:759` | Não, seleciona linhas antes, `:730-748` | Evento dentro, `:764-771` | Rejeição de `furos=None`, `:730` | [nao verificado] |
| Apurar lote HE pendente | MetricaSnapshot SFU → se ausente, advisory transacional → repetir SFU. `S/he_pendente_lavrado.py:275-282` | `:224,286` | Parcial, decisões relidas `:227-230`, limite E anterior `:193` | Revogação anterior ao lote, `:198-205` | Trava do retrato, `:226,275-282` | Serviço público, `:186-235` |
| Decidir ponta pequena | `recusar_ponta_pequena`, após leitura de limite E, motivo e minutos. `S/ponta_pequena.py:89-105` | Delegado, comentário `:25` | Parcial alegada no comentário `:25`, execução completa [nao verificado] | Consumidor do outbox, `:110-118` | Pré-filtro, `:102` | Evento, `:110-118` |
| Lavrar par-relâmpago | C, SFU → MetricaSnapshot `get_or_create` e UPDATE. `S/par_relampago_na_lista.py:131,159,168` | `:116` | Sim para C/E, `:141` | [nao verificado] | Trava de C, `:131` | Serviço público |
| Travar batidas do sinal | E → C → Batidas por PK. A ordem E consta do contrato local, sua aquisição completa nesta chamada [nao verificado]. `S/par_relampago_na_lista.py:172-187` | `:182` | [nao verificado] | [nao verificado] | Trava C e Batidas, `:185-186` | Serviço chamado por atos de par |
| Classificar par novo | Travas do sinal delegadas, sequência integral [nao verificado]. `S/par_relampago_na_lista.py:220-239` | `:220` | C relido por empresa, `:239` | [nao verificado] | [nao verificado] | Serviço público |
| Ratificar retratação pelo cron | Sequência interna [nao verificado]. `S/par_relampago_na_lista.py:461` | `:461` | [nao verificado] | [nao verificado] | [nao verificado] | Cron, `:461` |
| Restaurar par | Sequência interna [nao verificado]. `S/par_relampago_na_lista.py:482` | `:482` | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] |
| Manter par | Sequência interna [nao verificado]. `S/par_relampago_na_lista.py:511` | `:511` | [nao verificado] | Reabertura da porta tem on_commit em `:453`. Encadeamento específico [nao verificado] | [nao verificado] | [nao verificado] |
| Medir diff da frota | Recalcular → callback de mutação → recalcular. Travas dependem do callback. `S/diff_frota.py:84-88` | `:72`, rollback `:89` | [nao verificado] | Rollback, `:89` | [nao verificado] | Ensaio, `:72-89` |

### Serviços — Pauta e ContadorPauta

| Porta | Entidades na ordem encontrada | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| Sincronizar pautas do esmeril | Escrever Pauta / marcar feita. `S/pautas_do_esmeril.py:76-79` | Delegado [nao verificado] | Não, lê C/Posto e pautas antes, `:27-49,63-74` | [nao verificado] | Comparação das pautas vivas, `:63-68` | `M/pautas_do_esmeril.py:10-16` |
| Sincronizar pautas dos deslogados | Escrever Pauta / marcar feita. `S/pautas_dos_deslogados.py:77-80` | Delegado [nao verificado] | Não, alvo e pautas anteriores, `:62-72` | [nao verificado] | Comparação das vivas, `:65-72` | Serviço público, `:52-86` |
| Sincronizar pautas dos discordantes | Escrever Pauta / marcar feita. `S/pautas_dos_discordantes.py:205,211` | Delegado [nao verificado] | Não, `:187-199` | [nao verificado] | Comparação das vivas, `:189-199` | `M/pautas_discordantes.py:122-124` |
| Revisão semanal de ausência | `escrever_semanal`, delega Pauta. `S/vigia_ausencia.py:277` | Delegado [nao verificado] | Contadores anteriores, `:276` | [nao verificado] | [nao verificado] | Cron semanal, `:265-281` |

A escrita de ContadorPauta foi localizada na porta compartilhada `app/pautas/services.py:382-395`. O encadeamento completo de cada `escrever` e `marcar_feita_pelo_sistema` até o contador permanece [nao verificado].

### Comandos — portas de aplicação, reparação e ensaio

| Porta | Entidades na ordem encontrada | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `alertar_disputas_pendentes` | D, renovar contexto. `M/alertar_disputas_pendentes.py:48` | Delegado [nao verificado] | Não demonstrada, D/C/E lidos antes, `:33-35` | Push direto, `:59,103` | Contexto de idempotência, `:48` | Cron diário, `:28` |
| `aplicar_09_corte_b` | Recalcular frota → restaurar FechamentoMensal, em lote. `M/aplicar_09_corte_b.py:230-251` | `:228` | Dados anteriores à trava, `:202-211` | Snapshot externo prévio, `:219-224` | Competência guardada, `:187-192,232` | Pessoa, `--aplicar`, `:23` |
| `aplicar_09_he_intra` | Restaurar FechamentoMensal. `M/aplicar_09_he_intra.py:147-150` | Aplicação sem atomic externo, `:157-158`. Ensaio, `:161-168` | Medição/delta anteriores, `:99-119,139-147` | Foto anterior, `:125-131` | Interna [nao verificado] | Pessoa, `:157-168` |
| `censo_fase_12x36` | Julgar V → executar V. `M/censo_fase_12x36.py:427-428` | Delegado [nao verificado] | Escala/vínculo e decisão anteriores, `:402-425` | Snapshot prévio, `:398-399` | Decisão de no-op/âncora/template, `:419-425` | Pessoa |
| `curar_ausencia_sem_fim` | `rederivar_fim`, Ausencia. `M/curar_ausencia_sem_fim.py:50` | Delegado [nao verificado] | Candidatas anteriores, `:29-34` | Evento depois, `:60-66` | Dry por padrão, `:42-44` | Pessoa |
| `curar_residuo_bug115` | Renovar contexto Ch. Outro ramo gera CelulaDia → julga → transiciona Ch com pauta → nota. `M/curar_residuo_bug115.py:124-165` | `:123`, ramo do contexto | Não demonstrada, ata/escala e chamados anteriores, `:75-87` | Nota, `:162-165` | Aplicação explícita, `:91` | Pessoa |
| `desvio_o68b`, ensaio | Recalcular FechamentoMensal. `M/desvio_o68b.py:93-99` | `:93`, rollback | [nao verificado] | Rollback, `:95-99` | Ensaio | Pessoa |
| `desvio_o68b`, reversão | Restaurar FechamentoMensal por C ordenado. `M/desvio_o68b.py:194-199` | `:192` | Snapshot anterior, `:195-196` | [nao verificado] | Interna [nao verificado] | Pessoa, `:184-199` |
| `marcar_abandono_provisorio` | Ausencia pela porta `garantir_ausencia`, importada em `M/marcar_abandono_provisorio.py:10`. E e competência importadas em `:24-25`. Sequência efetiva [nao verificado]. | `:22` | [nao verificado] | [nao verificado] | `--apply`, `:18-20` | Comando, `:16` |
| `rederivar_minutos_h06_comp11` | E → C → Ausencia SFU via `_abrir_ato` → editar Ausencia. `M/rederivar_minutos_h06_comp11.py:136-140,168-172`, `S/ausencia.py:118-141` | `M/rederivar_minutos_h06_comp11.py:136` | Sim para Ausencia e identidade, `:140-153`. Derivação integral [nao verificado] | Diário de snapshot dentro, `:164-165`, trilha `:180-187` | Identidade, minutos esperados, carimbo, cerca, alteração de outros campos, `:143-188` | Pessoa, `:197-198` |
| `reverter_situacao_afastado` | Colaborador UPDATE por `gravar`; helper de trava do cadastro chama `trava_na_ordem`. `M/reverter_situacao_afastado.py:73`, `app/colaboradores/services/colaborador.py:81,126-137` | Interno em `gravar`, `app/colaboradores/services/colaborador.py:130` | Parcial. Juiz do afastamento anterior, `M/reverter_situacao_afastado.py:60-67`. Há guarda do cadastro, `app/colaboradores/services/colaborador.py:132-135` | Evento após `gravar`, `M/reverter_situacao_afastado.py:77-80` | Guarda de situação, `app/colaboradores/services/colaborador.py:129-133` | Pessoa, `M/reverter_situacao_afastado.py:54-67` |
| `reabrir_chamados_ausencia_aberta` | Reabrir Ch → nota. `M/reabrir_chamados_ausencia_aberta.py:48-53` | Delegado [nao verificado] | Não demonstrada, Ausencia consultada em `:30-38` | Nota, `:49-53` | Seleção de ausência aberta, `:35-38` | Pessoa, `:44-46` |
| `reconciliar_fantasmas` | Resolver perguntas/disputas → nota → evento. `M/reconciliar_fantasmas.py:271-298` | Delegado [nao verificado] | [nao verificado] | Evento de auditoria, `:283-298` | Recusa de competência entregue, `:273-277` | Comando dry/apply, `:307-311` |
| `marcar_foto_ausente_retro` | C → D abertas → Ch vivos, via emissão de disputa. `M/marcar_foto_ausente_retro.py:96-104`, `app/chamados/services/disputa_emissao.py:577,714` | Delegado [nao verificado] | Candidatas e presença de foto lidas antes, `M/marcar_foto_ausente_retro.py:65-77` | [nao verificado] | Dry por padrão, `:89-93` | Pessoa, `:89-104` |
| `reavaliar_ausencias_lancadas` | Ch, pela porta `reconciliar_por_ausencia`. `M/reavaliar_ausencias_lancadas.py:52-55` | Delegado [nao verificado] | Parcial, repete consulta da porta no apply, `:34,53` | [nao verificado] | Modo alarme impede aplicação, `:26,44-50` | Comando |
| `reconciliar_vinculo` | Retratar Ch. `M/reconciliar_vinculo.py:64-71` | Delegado [nao verificado] | Não demonstrada, lê posto/vínculo e GPS antes, `:31-51` | Evento após retratação, `:72-83` | Premissa morta e dry/apply, `:45-61` | Comando |
| `reconciliar_alertas_geofence` | UPDATE AlertaGeofence. `M/reconciliar_alertas_geofence.py:52` | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Comando |
| `zerar_dados_operacionais` | Exclusões de AlertaGeofence → AlertaTurno → PushSubscription → Ausencia → FechamentoMensal → Justificativa → Batida → ImportacaoAEJ → PingGeo. `M/zerar_dados_operacionais.py:85-98`. Exclusões de chamados anteriores [nao verificado]. | `:80` | [nao verifi

[truncado em 20000 de 41881 caracteres]

## 20/12 16:24 · sessao 50fe98de48d5 · - · - · origem=Ronald (tmux)

Complemento a-l. Cada referência abaixo tem prefixo `app/ponto/management/commands/`. Onde há delegação, a sequência interna deve ser completada pela leitura do serviço correspondente ou marcada [não verificado]. Execução simultânea em produção [não verificado].

| Porta | Atos em ordem e referências | Atomic externo | Releitura | Efeito/guarda | Origem |
|---|---|---|---|---|---|
| detectar_ausencias | Chamado.abrir :705; espelhar :756, agrupar :773, contexto :777, repasse disputa :830; fechar via transicionar_com_pauta :850,865,877 → nota :853,868,880 | [não verificado] | Cadastro prévio :599–680, revalidação interna [não verificado] | Vetos :608–639,667, pergunta CSF :863, push direto :790–799 | Cron/pessoa [não verificado] | [nao verificado]
| detectar_cluster_espurio | reconciliar_colab :81 | Delegado | Escala prévia :71 | --apply :69 | Comando |
| detectar_intervalo_ausente | transicionar_com_pauta :143 | Delegado | C/empresa/posto/vínculo prévios :116–118 | CSF :141, dry :110 | Comando |
| detectar_par_relampago | classificar_par_novo :248,261 | Delegado | Escala prévia :230 | dry :228 | Comando |
| detectar_vinculo_divergente | lavrar MetricaSnapshot :29–30,52 | Delegado | Itens prévios :42 | frota/janela :44–51 | Comando |
| diff_janela_he | atualizar_empresa :101,103 | :74 | C/empresa prévios :99 | Ensaio; trava interna [não verificado] | Pessoa |
| diff_janela_he_total | atualizar_empresa :106–107 via diff_frota.medir :109–111 | diff_frota | [não verificado] | rollback :114, JSON após :150 | Pessoa |
| diff_reclassificar_partido | recalcular_fechamento_mes :194; no segundo atomic Empresa NO KEY via travar_entrega :244 (competência guardada, sem veto inicial) → TipoEscala reclassificar_base :255 → recalcular_fechamento_frota :256 | :193,235 | Sim para guarda de competência :245–246; plano anterior :232 | rollback :197, guarda :236–251, snapshot :183–188 | Pessoa |
| escalonar_chamados_supervisao | contexto Chamado :65; marcar_escalonado_dp :104; N2 escalar_urgencia :133 → contexto :139; N3 Disputa :158 → Chamado :162; N4/N5 contexto :178,194 | N2 :132 | Prévia :43–47,58–60; interna [não verificado] | push direto antes :99,115,173,189 | Comando | [nao verificado]
| escalonar_documentos_ausencia | escalonar_aguardando_documento :25–26 | Delegado | [não verificado] | apply :26 | Comando |
| fechar_chamados_ausencia | fechar_chamados_ausencia_decidida :44 | Delegado | Alvos prévios :29 | dry :41–43 | Pessoa |
| fechar_chamados_meio_periodo | transicionar_com_pauta → ch.fechar :110–111 | Delegado | Vínculo ativo prévio :60–61, texto usa template anterior :111 | apply :95–97 | Pessoa |
| fechar_chamados_vinculo_na_lista | transicionar_com_pauta → cancelar :58–60 | Delegado | Lista anterior :33–43 | exige lavra :33–35, apply :53 | Pessoa |
| flip_automatico | flip_tipo :72 (C → Batida em services/flip_batida.py:23–24) → notas Chamado :80–83 | :66 | Tipo e causa prévios :42–46,67–71; interna [não verificado] | push após :87–91 | Comando |
| folga_que_sumiu | recalcular_fechamento_mes :70 | :69 | [não verificado] | rollback :71 | Pessoa |
| gerar_batidas_smoke_motor | semear :107 | :106 | [não verificado] | dry/executar :100–103 | Pessoa |
| gerar_celulas | medir :346 → regenerar hoje :347 → gerar_celulas_periodo :349 → lavrar :353 | :345 | Medida anterior :346 | guardas e locks internos [não verificado] | Comando |
| lavrar_deslogados | MetricaSnapshot.update_or_create :69 → sincronizar pauta :82 | Sem atomic comum visível :65–82 | Apuração anterior :82 | apply :65–67 | Comando |
| lavrar_dias_pagos | recalcular com somente_leitura+lavrar DiaPago :108–109 ou retratar_exportada :125 | Delegado | Decisão exportada antes :106 | hash FM :134–141, risco de escolher ramo antigo e DiaPago distinto do gravado :99–101 | Comando |
| lavrar_estoque_par_relampago | travar_batidas_do_sinal :45 (Empresa→C→Batida pelo serviço) → lavrar :67 | :18 | Sim, Batida e C/empresa/origem :46–48 | dry :14–16 | Pessoa |
| lavrar_he_pendente | apurar_lote :38 | Delegado | Empresa prévia :31 | apply :25 | Comando |
| lavrar_status_competencia | julgar_colab :56–57 | Delegado | Empresa/janela :39–40, C/Células :50–54 prévios | Status entregue informativo :43 | Pessoa |
| lavrar_cxr_do_motor | lavrar :40 | Delegado | Dados prévios :36 | apply :37 | Comando |
| lavrar_teto_do_dia | lavrar :34 | Delegado | Dados prévios :30 | apply :31 | Comando |
| cobrar_furos_sem_cobranca | cobrar :30 | Delegado | Medida anterior :19 | apply :27 | Pessoa |
| emitir_turno_aberto_retroativo | Chamado.abrir :151 | Delegado | Vínculo/ausência prévios :104–109, dedupe :118–125, fim :148 | dry verifica porta :134,138 | Pessoa |
| emitir_furo_retroativo | futura emissão [não verificado] | [não verificado] | Célula/EC :78–80, cobertura :104, classifica :106–115, parcial :126, vínculo :135 | [não verificado] | Pessoa |

`fechar_cobranca_com_lastro` apenas vigia no trecho :52–53,77–83. `alertar_justificativas_sla` leitura :19–20 e push :32. `diff_calculador` neutraliza lavra e usa somente leitura :129–143. [nao verificado]

Inversão adicional confirmada [não verificado]. Possíveis dados antigos: detectar_ausencias, vínculo, posto, cobertura e horário :608–680,845–882; fechar_chamados_meio_periodo, template :60–61,110–111; fechar_chamados_vinculo_na_lista, evidência anterior :33–43,58–60; flip_automatico, tipo/causa :42–46,67–72; emitir_turno_aberto_retroativo, cobertura/horário :104–109,148–151; lavrar_dias_pagos, escolha entre motor e retrato :99–109,125. Nos serviços delegados, guarda e releitura internas [não verificado].

Arquivos com sed a-l: alertar_disputas_pendentes, alertar_justificativas_sla, aplicar_09_corte_b, aplicar_09_he_intra, aplicar_col900, aplicar_janela_he_total, apurar_furo_da_exportada, backfill_b5_insumos, celula_veredito_velho, censo_fase_12x36, curar_ausencia_sem_fim, curar_residuo_bug115, desvio_o68b e todos os nomes da tabela acima, mais diff_calculador, fechar_cobranca_com_lastro. Os trechos de aplicar_col900, aplicar_janela_he_total, apurar_furo_da_exportada, backfill_b5_insumos e celula_veredito_velho foram truncados na entrega da ferramenta, logo [não verificado] além das linhas do anexo. 

Sem sed: ausência_bloqueante_sem_fim, ausencias_sem_efeito_na_celula, batidas_retratadas_por_humano, bordas_realizado, carimbo_gravado, censo_col900, checklist_golive, diff_col900, diff_espelho_alimentacao, diff_passivo_s84, dna_x_batida_real, e6_oraculo, e6_piso_autopsia, esmeril_espelho, faltas_de_hoje_sem_cobranca, furos_sem_cobranca_viva, furos_vetados_por_regua, lavrar_abriu_nao_bateu, __init__. Todos foram incluídos na busca inicial rg, cobertura semântica incompleta.

## 20/12 16:23 · sessao b4a8f8196e89 · - · - · origem=Ronald (tmux)

**Fechamento — leitura parcial, com teto de três comandos atingido.** Referências `F` correspondem a `app/ponto/services/fechamento.py`.

| Porta | Ordem das travas | Atomic | Releitura | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `recalcular_fechamento_mes` | Na competência guardada, Empresa (F:1127) → Colaborador (F:1132) → FechamentoMensal (F:1192 ou F:1198, F:1405). Fora desse ramo, mensal (F:1106,1192,1198,1405). FK [nao verificado]. | F:1104,1191 | Parcial: empresa_id (F:1133-1138), insumos carregados antes (F:771,840,859-877,890-901). | Pauta DP no mesmo atomic, conforme F:677-681. Ordem ContadorPauta [nao verificado]. | `ordem_travas`, `competencia_entregue`, `empresa_alterada` (F:1112-1138). | Serviço |
| `recalcular_por_evento`, serializado | Empresa → Colaborador (F:2324-2325) → núcleo acima (F:2263). | F:2322 | Sim, quanto ao colaborador/empresa (F:2326-2328). | `on_commit` (F:2280-2287). | Repetição se empresa mudou (F:2327-2328). | Batida/célula (F:2217). |
| `recalcular_por_evento`, comum | Núcleo acima (F:2249-2264). | F:1104 | Parcial no núcleo, competência derivada antes da trava usando objeto recebido (F:2249-2254). | `on_commit` (F:2284). | Núcleo; falha capturada (F:2273-2277). | HE (app/ponto/portas/he.py:250), folga aceita (app/chamados/services/validacao.py:636). |
| `recalcular_por_evento`, `no_atomic_do_ato` | Núcleo (F:2228-2230). | Atomic do chamador [nao verificado]. | Competência do objeto recebido (F:2227). | Imediato, erro propagado (F:2230-2235). | Núcleo. | Serviço. |
| `recalcular_na_revisao` | Empresa → Colaborador → Batida, segundo contrato documentado (F:2337-2340), depois mensal (F:2357). | Chamador (F:2335-2340). | Sim, F:2349-2350. | Mesmo atomic (F:2339-2340). | Competência exportada (F:2354). | Admin (F:2340). |
| `invalidar_previsto` | UPDATE FechamentoMensal (F:2019). | F:2014. | Não demonstrada. | [nao verificado] | Guarda de competência sem atomicidade com primeira entrega TXT (F:2010,2017). | Signal de escala (app/escala/signals.py:137-151). |
| `invalidar_fechamento` | UPDATE FechamentoMensal (F:2069). | F:2057,2060. | Competência calculada do objeto recebido (F:1976,2058). | Captura falha (F:2076-2080). | Guarda de competência (F:2061); sem atomicidade com primeira entrega (F:2041). | Serviço chamado por ausência, justificativa, célula e view. |
| `restaurar_fechamento` | FechamentoMensal S4U `of=self` (F:1741) → UPDATE (F:1749). | F:1739 | [nao verificado] | [nao verificado] | [nao verificado] | Comandos. |
| `reabrir_lote` | UPDATE FechamentoMensal (F:1666). | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | View (app/ponto/views.py:1449). |
| `reabrir` | Save FechamentoMensal (F:1674). | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Serviço. |
| `_repor_previsto_da_regen` | UPDATE FechamentoMensal (F:1695). | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Serviço interno. |
| `aprovar_lote` / `aprovar` | Mensal referenciado (F:1646). Operação exata [nao verificado]. | F:1650 | [nao verificado] | [nao verificado] | [nao verificado] | Views (app/ponto/views.py:1388, app/folha/views.py:243). |
| `trancar_periodo` | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | app/ponto/views.py:1393, F:1759. |
| `reabrir_periodo` | UPDATE FechamentoMensal (F:1808-1811), outras travas [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | app/ponto/views.py:1569, F:1791. |
| `apagar_em_ensaio` | DELETE FechamentoMensal (F:2181). | [nao verificado] | [nao verificado] | [nao verificado] | Banco de ensaio (F:2179-2180). | Comando. |

A possível inconsistência principal é apurar com posto, escala, célula e corte carregados antes da trava, verificando somente se `empresa_id` permanece igual (F:771,840,859-895,1133-1138). Isso pode materializar horas divergentes (F:1215-1220). Ocorrência ou dinheiro efetivamente exportado por essa corrida [nao verificado].

`exigir_colaboradores_travados` encontra Colaborador explicitamente adquirido em F:2325 e F:1132, este último apenas no ramo guardado. Para escritores que somente atualizam mensal (F:1666,1674,1741,2019,2069), a precondição não foi comprovada. A batida agenda o recálculo em `on_commit`, capturando inclusive falha no agendamento (F:2273-2287).

Chamadas localizadas, com corpo parcial ou indisponível devido ao teto:

- `app/ponto/views.py:1278,1388,1393,1449,1569,1797`; `app/folha/views.py:203,243`.
- `app/ponto/portas/celula.py:132,1411,1577`; `app/ponto/portas/he.py:250,549`; `app/ponto/portas/regen_exportada.py:286`.
- `app/ponto/registro_batida.py:276,419,446`; `app/escala/folgas.py:788,839`; `app/escala/signals.py:146`.
- `app/chamados/reconciliador.py:1760`; `app/chamados/services/validacao.py:636,820`; `app/chamados/services/foto_e4b.py:78`.
- `app/ponto/services/ausencia.py:273`; `app/ponto/services/justificativa.py:406,737`.
- Comando principal `app/ponto/management/commands/recalcular_fechamento.py:121-132`, somente `--apply` escreve, e foto JSON posterior (133-146).
- Demais comandos localizados em `app/ponto/management/commands/`: `aplicar_09_corte_b.py:230,249,296`, `aplicar_09_he_intra.py:147`, `lavrar_dias_pagos.py:108`, `folga_que_sumiu.py:70`, `apurar_furo_da_exportada.py:111`, `celula_veredito_velho.py:176`, `plano_b_no_dinheiro.py:110`, `diff_reclassificar_partido.py:194,256,285`, `medir_p95_juiz_unico.py:62`, `desvio_o68b.py:94,197`; `app/folha/management/commands/simular_folha.py:123,130`. Contextos adicionais, recorrência cron e ordem de travas anteriores à chamada [nao verificado].

As lacunas não permitem comprovar inversão completa em produção neste recorte. Foram lidos trechos de `fechamento.py`, chamadas de views, registro de batida, portas HE/célula, signals e comando de recálculo. Os corpos restantes, a cadeia interna de Pauta/ContadorPauta, FKs e os atomic dos demais chamadores ficaram [nao verificado].

## 20/12 16:23 · sessao 0882cd84b55d · - · - · origem=Ronald (tmux)

Leitura de `app/ponto/services/ausencia.py` concluída em três comandos, com 17 portas de serviço identificadas e seus chamadores encaminhados à consolidação.

Achados principais:

- A Empresa é travada condicionalmente, antes do Colaborador, quando nenhum Colaborador está anteriormente travado. `app/ponto/services/ausencia.py:115-125`.
- A alteração de uma ausência existente relê a linha sob `select_for_update(of=('self',))`, conferindo seu colaborador. `app/ponto/services/ausencia.py:128-142`.
- A criação deriva `data_fim` antes das travas e posteriormente relê a admissibilidade do tipo sob `FOR SHARE`. `app/ponto/services/ausencia.py:462,499-509,541-563,91-103`.
- O espelhamento de férias calcula a janela desejada antes de travar os donos. `app/ponto/services/ausencia.py:1608-1626`.
- Backfill e reversão de origem das férias possuem caminhos próprios, sem aquisição explícita da trava de Colaborador. `app/ponto/services/ausencia.py:1935-1964,1983-1986`.

A ordem integral dos chamadores externos, os bloqueios efetivos em produção e a aquisição efetiva das travas de FK permanecem [nao verificado].

## 20/12 16:23 · sessao a56f2f9507d6 · - · - · origem=Ronald (tmux)

Leitura do bloco A, 3 comandos utilizados.

Abreviações de caminho: `S/` = `app/ponto/services/`. As travas delegadas ao núcleo de chamados devem receber as referências desse núcleo verificadas pelo agente principal.

| Porta | Entidades na ordem observada | Atomic | Releitura | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| Designar cobertura | INSERT OrdemSubstituicao com titular, substituto, Posto, escala e chamado (`S/cobertura.py:103-115`) → transição Chamado (`:117-128`) → nota (`:138`). Ordem das travas FK [nao verificado] | `:102` | Não, cadastro `:74-77`, disponibilidade `:85-93` | Push síncrono após atomic local `:161-188`, UPDATE ordem `:192` | Disponibilidade, IntegrityError `:145-159`, sem guarda colaborador local | Supervisor POST `:24-34` |
| Declarar cobertura passada | Com nome: INSERT OrdemSubstituicao `S/cobertura.py:298-301` → marcar Pauta feita `:312-314` → transicionar Chamado `:318-327` → nota `:331-337`. Sem nome: chamado → nota → escrever Pauta `:339-350`. Travas FK e internas [nao verificado] | `:292` | Não, escala/marcos `:285-290` | Evento `:302-307` interno, sem push `:260-262` | Temporal e identidade `:280-290`; dedup `:295-296`, `:339`; sem guarda colaborador local | Pessoa `:252-268` |
| Declarar dia, folga | Colaborador `S/declarar_dia.py:190` → `lancar_folga` com ec previamente lido `:191-193` → fechar fio `:205-209` | `:188` | Não para ec `:182` | [nao verificado] | Veto de precedência `:120`, trava C `:190` | Admin `:156-158` |
| Declarar dia, falta | Delega `veredito_celula` `S/declarar_dia.py:213-219` | [nao verificado] | Delegado [nao verificado] | [nao verificado] | Veto anterior `:120`, confirmação retorno `:217` | Admin `:156-158` |
| Autorizar HE período, prévia | `autorizar_em_lote` `S/autorizacao_he_periodo.py:277` → Pauta escrever `:299-302`, `:244-246`. Travas internas [nao verificado] | `:321`, rollback `:323` | Parcial, números medidos novamente `:280`, limite cadastro `:276` antes da porta | On_commit cancelado pelo rollback `:316-318` | Sem guarda C local | Pessoa `:306-318` |
| Autorizar HE período, confirmar | Mesma sequência da prévia | `S/autorizacao_he_periodo.py:343` | Parcial `:276-280` | On_commit `:316-318`, pauta dentro atomic `:226-228` | Comparação diff `:345-346`, sem guarda C local | Pessoa `:330-339` |
| Reconciliar cluster | Fechar chamados `S/cluster_espurio.py:191-193` → abrir chamados `:198-215`, travas delegadas | Sem atomic local `:178-218` | Não demonstrada; situação do objeto `:185`, escala ativa `:187`, pendências `:189` | [nao verificado] | Situação/escala `:185-188`, sem guarda C local | Cron/cartório `:179-181` |
| Tratar legado cluster | Colaborador `S/cluster_espurio.py:281` → reabrir chamado `:289` | `:280` | Sim, relê chamado+colaborador `:283` e universo `:285` | Evento interno `:293-299` | Universo esperado `:264-268`, revalida `:285` | Pessoa, aplicar explicitamente `:241-242` |
| Cobrar supervisão afastado | Pauta escrever `S/afastado_avisa.py:74-79` | Sem atomic local `:46-83` | Não; dedup antes `:62-68` | [nao verificado] | PK e dedup `:54-68`, falhas capturadas `:80-83` | Batida `:93-94` |
| Lançar ausência pelo copiloto | Delega criar_ausencia `S/checar_ausencia.py:45-48` | [nao verificado] | [nao verificado] | [nao verificado] | Delegada [nao verificado] | Pessoa `:44-48` |
| Registrar alerta | AlertaTurno get_or_create, referência Colaborador `S/alerta_turno.py:24-25`, FK real [nao verificado] | [nao verificado] | Não local `:19-25` | [nao verificado] | Idempotência get_or_create `:24` | Cron `:22` |
| Apagar alertas ensaio | DELETE AlertaTurno `S/alerta_turno.py:32` | [nao verificado] | [nao verificado] | [nao verificado] | Exigir banco ensaio `:30-31` | Pessoa [nao verificado] |
| Lavrar DiaPago | DELETE DiaPago `S/dia_pago.py:394` → bulk_create DiaPago `:395`, referência Colaborador `:377`, `:389`, FK real [nao verificado] | `:393` | Dados construídos antes `:377-390` | [nao verificado] | [nao verificado] | [nao verificado] |
| Retratar exportada DiaPago | bulk_update DiaPago `S/dia_pago.py:622` → ajuste save `:626` → bulk_create `:629` | `:618` | Não, FechamentoMensal/grade `:545-548`, DiaPago `:550-551`, ajuste `:588-605` | Evento da guarda `:538-540` antes do atomic | Competência guardada `:535-544`, sem guarda C local | Comando `:506` |
| Apurar furo exportada | UPDATE DiaPago true `S/dia_pago.py:761` → UPDATE false `:763` | `:759` | Não, furos recebidos `:730-734`, linhas/situação NULL lidas `:739-740` | Evento interno `:764-771` | Rejeita furos=None `:730`; sem guarda C local | [nao verificado] |
| Medir diff_frota | Recalcular leitura `S/diff_frota.py:84-85` → callback mutacao `:86` → recalcular leitura `:87-88`, locks variáveis [nao verificado] | `:72`, rollback `:89` | Depende callback [nao verificado] | Rollback `:89` | Sem guarda C local | Pessoa [nao verificado] |

**Inversões candidatas:** cobertura passada com nome percorre Pauta → Chamado, sem nome percorre Chamado → Pauta (`S/cobertura.py:312-327`, `:339-350`). A identidade de linhas conflitantes, aquisição efetiva das travas e concomitância em produção [nao verificado].

**Cadastro antes da trava:**

- Cobertura futura, disponibilidade pode mudar antes do INSERT (`S/cobertura.py:74-103`).
- Cobertura passada, horários/tipo de escala podem ser antigos (`S/cobertura.py:285-301`).
- Folga usa ec lido antes da trava C (`S/declarar_dia.py:182-193`).
- HE usa limite da empresa antes da porta (`S/autorizacao_he_periodo.py:276-278`), âncora da Pauta por `colaborador.empresa_id` (`:239`).
- Cluster pode selecionar situação, escala e célula antigas (`S/cluster_espurio.py:167-175`, `:185-198`), guardas internas da emissão [nao verificado].
- Retrato DiaPago pode copiar abono/previsto/realizado/DSR/banco anteriores (`S/dia_pago.py:545-551`, `:588-629`).
- Furo DiaPago pode sobrescrever linha que concorrente já apurou, filtros UPDATE usam apenas PKs escolhidas antes (`S/dia_pago.py:739-748`, `:761-763`). Ocorrência real [nao verificado].

**Encaixe:** exigir_colaboradores_travados é candidato após trava de C na folga (`S/declarar_dia.py:190`) e legado cluster (`S/cluster_espurio.py:281`), sujeito ao registro de trava do helper. A cobrança afastado faz parte da batida e é tolerante a falha (`S/afastado_avisa.py:49`, `:80-83`, `:93-94`), portanto vedado exigir de modo que recuse a batida. Demais portas sem trava C local dependeriam de garantias do chamador [nao verificado].

**Arquivos:** varredura `rg` em `abriu_nao_bateu`, `adesao`, `afastado_avisa`, `alerta_turno`, `alertas_ausencia`, `atestados_lote`, `autorizacao_he_periodo`, `aviso_da_batida`, `bordas_realizado`, `checar_ausencia`, `cluster_espurio`, `cobertura`, `credito_parcial`, `cxr_na_lista`, `declarar_dia`, `deslogados`, `dia_decidido`, `dia_do_colab`, `dia_pago`, `diagnostico_escala`, `dias_em_aberto`, `diff_frota`, `disputa`, `efeito_ausencia`, `efeito_mensal`. Leitura de janelas nos arquivos da tabela e `efeito_ausencia.py:28-65`. `cxr_na_lista.py:145` escreve MetricaSnapshot, demais arquivos somente varridos por `rg`, ausência absoluta de escritor [nao verificado]. Janelas truncadas pelo retorno do comando limitam a verificação integral.

## 20/12 16:23 · sessao a6afcb0302fc · - · - · origem=Ronald (tmux)

Leitura parcial de serviços concluída em três comandos. Os achados, sequências, referências e lacunas foram enviados ao agente principal. Nenhuma alteração realizada.

O caso confirmado de ordem anteriormente invertida está documentado em `app/ponto/services/flip_batida.py:13-16`. A implementação atual trava Colaborador antes de Batida, em `app/ponto/services/flip_batida.py:20-25`.

O geofence decide pelo posto e raio antes da trava de Colaborador, com esses valores incorporados ao chamado posteriormente. `app/ponto/services/geofence.py:258-292,357-358,394-398`.

A ocorrência simultânea em produção e o impacto financeiro permanecem [nao verificado].

## 20/12 16:23 · sessao 8cc5634875e4 · - · - · origem=Ronald (tmux)

Relato de `cartorio.py` enviado ao agente principal, com referências, portas identificadas, ordens condicionais de trava e lacunas. Consumi os três comandos atribuídos.

A releitura de células está comprovada sob a trava do colaborador, mas o objeto `Colaborador` recebido permanece em uso (`app/ponto/services/cartorio.py:1054`, `1096-1122`, `2211`). A proteção contra inversão Empresa → Colaborador existe na lavra unitária (`app/ponto/services/cartorio.py:2444-2470`, `2528-2532`). A abrangência dessa proteção nos chamadores com `reler_lote=False` permanece [nao verificado].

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

_5760 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
