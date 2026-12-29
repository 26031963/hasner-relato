# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 04:33** · publicado em **29/12/2026 04:33** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 04:33 · sessao 3681c5168fa9 · ESMERIL-V2 · leitura · origem=Code

RESUMO: achado | altas 8, médias 15, baixas 1, fora do teto 0 | proximo: eixo 8, infra e staging | onde: scripts/backup_all.sh:5

Eixo 7 — LOGS E OBSERVABILIDADE. Leitura autorizada pelo aval registrado em `app/docs/CORTES.md:3662`, conforme o escopo de `CLAUDE.md:31`.

## ACHADOS

| Nº | Gravidade | arquivo:linha | O que é | O que se ganha | Dona |
|---:|---|---|---|---|---|
| 1 | Alta | `scripts/backup_all.sh:5` | Falha na consulta dos schemas pode ser mascarada pelo sucesso do `tr`, produzindo backup vazio com exit 0. O vigia aceita esse resultado (`bin/cron_run.sh:22`). | Saber imediatamente quando nenhum backup foi produzido. | sem dona |
| 2 | Alta | `app/holerite/urls.py:51` | O token que autoriza baixar um holerite sem sessão integra a URL gravada pelo access log (`app/gunicorn.conf.py:48`). O selo confirma a autorização pelo token (`app/holerite/tests/test_selo_link_temporario.py:61`). | Impedir acesso ao documento mediante credencial recuperada do log. | sem dona |
| 3 | Alta | `app/api/views.py:2657` | A telemetria de câmera registra CPF integral e texto recebido do cliente em WARNING. A rota está registrada em `app/api/urls.py:102`. | Investigar falhas de câmera preservando os dados pessoais. | sem dona |
| 4 | Alta | `app/ponto/management/commands/processar_alertas_turno.py:243` | Crons gravam nomes associados a batidas, geofence e férias, também em `app/ponto/management/commands/detectar_ausencias.py:451`, `app/ponto/management/commands/reconciliar_geofence.py:37`, `app/ponto/management/commands/detectar_cluster_espurio.py:87` e `app/ferias/management/commands/alertar_ferias_vencendo.py:87`. A persistência está em `app/config/crons.py:2045`. | Reduzir a exposição de dados pessoais nos logs operacionais. | sem dona |
| 5 | Alta | `app/chamados/push_utils.py:54` | Falhas de WebPush registram o username, que pode ser o CPF cadastrado como login (`app/colaboradores/views.py:1421`). | Diagnosticar falhas de entrega mediante identificador interno. | sem dona |
| 6 | Alta | `app/chamados/fcm_utils.py:95` | O campo chamado hash contém os primeiros caracteres do token FCM original; o mesmo ocorre em `:44` e `:104`. | Preservar a identificação técnica do dispositivo sem expor parte da credencial. | sem dona |
| 7 | Alta | `app/core/esteira_vigia.py:755` | Senha do banco de teste passada no argv do Docker, também em `bin/db_teste.sh:55`. Contraria L-076 (`app/docs/LEIS.md:105`), cujo selo possui cobertura parcial (`bin/tests/test_segredo_fora_do_argv.sh:23`). | Eliminar a exposição pela listagem de processos. | SEGREDO-ARGV-VIGIA (`app/docs/BACKLOG.md:2175`); SEGREDO-ARGV-RESIDUO (`:2825`) |
| 8 | Alta | `app/chamados/services/materializacao.py:602` | A resposta original do colaborador entra no contexto do log de divergência. Existe filtragem específica para a reconstrução da Resolver (`app/chamados/management/commands/reconstruir_lista_resolver.py:16`). | Preservar a privacidade das respostas nos demais caminhos. | PERGUNTA-VIVA-LOGA-PREVISTO-COMO-FALHA (`app/docs/BACKLOG.md:1156`) |
| 9 | Média | `app/ponto/portas/celula.py:466` | A regeneração de células pode prosseguir quando a auditoria falha, pois `evento_kw` utiliza a modalidade best-effort (`app/core/observ.py:156`). | Garantir a trilha do ato que alterou a escala, conforme L-007. | CELULA-TRILHA-QUE-FALHA-ENGOLIDA (`app/docs/BACKLOG.md:2995`) |
| 10 | Média | `app/core/views_usuarios.py:231` | Vincular ou desvincular setor registra somente a ação posterior e permite concluir a alteração mesmo se a auditoria falhar (`app/core/auditoria.py:19`). Viola a completude exigida pela L-007 (`app/docs/LEIS.md:65`). | Reconstruir integralmente alterações de permissões. | sem dona |
| 11 | Média | `app/core/management/commands/health_crawl.py:64` | O crawler contabiliza erros HTTP e exceções, imprime o resumo e termina normalmente, inclusive quando encontrou falhas. O cron está declarado em `app/config/crons.py:466`. | Fazer o vigia reconhecer falhas detectadas pelo próprio crawler. | sem dona |
| 12 | Média | `app/core/services/crons_quebrados.py:31` | Arquivo do placar ausente ou ilegível resulta em zero crons quebrados, comportamento explicitamente aceito pelo selo `app/core/tests/test_crons_quebrados.py:51`. | Distinguir ausência de falhas de ausência de medição. | sem dona |
| 13 | Média | `app/core/management/commands/pipeline_placar.py:124` | A ausência de corridas de um cron recorrente só é acusada após seu último horário diário, acrescido da tolerância. O pipeline está agendado às 08:40 (`app/config/crons.py:826`). | Detectar interrupções durante o próprio dia. | sem dona |
| 14 | Média | `bin/placar_code.sh:37` | Falha na execução de `crons.sh check` sem saída em formato de diff pode resultar em zero divergências, inclusive quando o render falha (`bin/crons.sh:18`). | Evitar resultado verde para uma conferência que não aconteceu. | sem dona |
| 15 | Média | `bin/vigia_logins.sh:43` | A falha na obtenção dos logs é neutralizada por `\|\| true`, podendo virar zero aparelhos e saída bem-sucedida. O selo cobre a entrada vazia (`bin/tests/test_vigia_logins.sh:38`). | Detectar quando o instrumento de vigilância ficou cego. | sem dona |
| 16 | Média | `bin/placar_code.sh:442` | A medição de latência da Central devolve p95 zero quando não há amostras, inclusive quando a fonte dos logs falha (`:428`). | Distinguir tela rápida de tela não medida. | sem dona |
| 17 | Média | `app/config/settings/saas.py:138` | Os arquivos de erros e de ponto usam rotação individual por processo, embora existam múltiplos workers (`app/gunicorn.conf.py:18`, `app/gunicorn.core.conf.py:2`). A rotação dos access logs já evita essa classe de concorrência (`app/core/management/commands/rotacionar_access_log.py:7`). | Preservar a sequência dos registros durante a rotação. | sem dona |
| 18 | Média | `bin/cron_run.sh:13` | O placar cresce por acréscimo de linhas e seu leitor percorre o arquivo completo (`app/core/management/commands/pipeline_placar.py:67`). A retenção encontrada trata logs de suite (`bin/retencao_disco.py:23`). Corte específico do placar [nao verificado]. | Limitar o crescimento do armazenamento e o custo da consulta. | sem dona |
| 19 | Média | `mensageria/nucleo/management/commands/enviar_outbox.py:25` | O envio trata tentativas e falhas individuais, mas sua saída final informa somente quantas mensagens foram enviadas. O selo cobre tentativas (`mensageria/nucleo/tests/test_enviar_outbox.py:47`), sem medir a idade da fila parada. | Detectar acúmulo de notificações antes de reclamações. | sem dona |
| 20 | Média | `app/core/middleware.py:111` | O access log identifica pessoa e cliente, mas não possui identificador único da requisição. A auditoria e a chamada à mensageria também não o propagam (`app/core/observ.py:138`, `mensageria/nucleo/core_client.py:83`). | Seguir um ato entre HTTP, banco e mensageria. | sem dona |
| 21 | Média | `app/core/views_config.py:605` | A tela de saúde engole a exceção da consulta de migrations e exibe apenas N/A. | Preservar a causa da falha apresentada na própria tela de diagnóstico. | sem dona |
| 22 | Média | `app/core/esteira_vigia.py:941` | O vigia captura e descarta o resultado do comando que publica a Pauta de alarme. O relato é escrito mesmo quando essa publicação falha (`:1637`). | Confirmar que o aviso chegou ao canal previsto. | sem dona |
| 23 | Média | `app/core/services/crons_quebrados.py:17` | O RC 2 do vigia de cluster fica fora do contador de quebras, e o pipeline também o exclui da lista de alarmes (`app/core/management/commands/pipeline_placar.py:145`). O selo explicita essa exclusão (`app/chamados/tests/test_contract_crons.py:204`). | Tornar visível a pendência de batidas detectada pelo vigia. | O169-RC2-ENGOLIDO (`app/docs/BACKLOG.md:2800`) |
| 24 | Baixa | `app/chamados/services/materializacao.py:599` | Uma divergência esperada entre marcos gera exceção sintética em nível ERROR. A reconstrução da Resolver já agrega essas ocorrências, com selo em `app/chamados/tests/test_avisos_resolver.py:425`. | Reduzir ruído e preservar a atenção às exceções reais. | PERGUNTA-VIVA-LOGA-PREVISTO-COMO-FALHA (`app/docs/BACKLOG.md:1156`) |

## PARA ADR

- **Sentry desativado deliberadamente.** Registrar a escolha dos arquivos rotativos e do console como meios de observabilidade (`app/config/settings/saas.py:117`).
- **Nome da pessoa no PDF do holerite.** Escolha expressa para identificação do documento compartilhado e protegida por selo (`app/holerite/views.py:1305`, `app/holerite/tests/test_selo_ver_compartilhar.py:67`).
- **Retenção dos access logs por sete dias.** Prazo deliberado com rotação centralizada (`app/core/management/commands/rotacionar_access_log.py:31`).
- **Healthcheck como smoke do roteamento.** O `/health/` confirma schema e host; convém documentar a extensão dessa garantia (`app/core/views.py:1294`).
- **Vigia de login por IP.** O instrumento usa endereço de rede como aproximação de aparelho (`bin/vigia_logins_conta.py:20`). Registrar a limitação dessa medida.

## NÃO LIDO

- **Produção:** logs efetivamente gravados, alertas recebidos, última execução válida do backup, frequência do ruído, latências e incidentes reais. O anexo não contém essas medições. [nao verificado]
- **Capacidade do banco:** existe medição de ocupação do disco do PostgreSQL em `bin/disco_estado.py:87`. Ocupação atual, conexões, crescimento e antecedência dos avisos [nao verificado].
- **Retenção legal:** prazo aplicável aos registros de auditoria, documentos e backups. O backup possui retenção configurada de 14 dias (`scripts/backup_tenant.sh:4`). Suficiência jurídica e retenção adicional [nao verificado].
- **Cobertura integral:** demais comandos de cron, escritores de auditoria, arquivos de configuração do host e implementações de vigia fora dos trechos examinados. Fora do alcance desta leitura enxuta. [nao verificado]
- **Execução dos selos:** conferência estática feita na cópia. Resultado de execução [nao verificado].

Nenhuma correção, instalação ou criação de arquivo foi realizada. O próximo eixo permanece **infra e staging**, conforme o escopo do aval (`app/docs/CORTES.md:3662`).

## 29/12 04:25 · sessao b497b379e5ab · ESMERIL-V2 · leitura · origem=Code

RESUMO: achado | altas 14, médias 8, baixas 1, fora do teto 0 | proximo: eixo 7, logs e observabilidade | onde: app/chamados/migrations/0051_decisao_pergunta.py:41

## Achados — eixo 6, migrations

As gravidades consideram as consequências demonstráveis pelo código quando as migrations são aplicadas ou revertidas. A ocorrência efetiva em produção permanece [nao verificado]. [nao verificado]

| Nº | Gravidade | Arquivo:linha | O que é | O que se ganha | Dona |
|---:|---|---|---|---|---|
| 1 | Alta | `app/chamados/migrations/0051_decisao_pergunta.py:41` | Renomeia tabela e colunas enquanto ainda existem workers antigos. O selo `bin/tests/test_deploy_portoes_antes_do_migrate.sh:9` registra essa classe de falha e protege a ordem dos portões. | Publicação em duas subidas, preservando a compatibilidade entre versões. | **FIO-E0-V4-E1-ENTRADAS** (`app/docs/BACKLOG.md:2604`). Proteção operacional em **BUG-DEPLOY-PORTAO-ANTES-DO-MIGRATE** (`:2606`). |
| 2 | Alta | `app/ponto/migrations/0038_batida_is_intervalo.py:13` | Coluna obrigatória com default exclusivamente Python pode impedir a inserção pelo worker antigo. Mesmo padrão em `app/escala/migrations/0038_celuladia_dna_anterior_celuladia_regeneracoes_and_more.py:18`, `app/chamados/migrations/0060_perguntadisputa_origem_marco.py:10` e `app/core/migrations/0012_tokenacessoweb_cliente.py:13`. A casa já prova e cura essa classe em `app/chamados/tests/test_f2_db_default_das_colunas_novas.py:18`. | Continuidade das gravações de batida, célula, pergunta e credencial durante o deploy. | **ATELA-PERGUNTA-PROPRIA-SEM-PAR** (`app/docs/BACKLOG.md:2320`) para a origem da 0060. Residual transversal sem dona. |
| 3 | Alta | `app/colaboradores/migrations/0012_matricula_hasner.py:13` | Remove a matrícula anteriormente obrigatória e única (`0001_initial.py:69`) sem transportar seu conteúdo para os novos campos. Proteção de migração desse dado [nao verificado]. | Preservar a identificação histórica. | sem dona |
| 4 | Alta | `app/ponto/migrations/0004_alter_justificativa_options_and_more.py:20` | Elimina aprovação, data e minutos antigos e cria data de turno fixa e estado pendente; a 0007 também elimina o horário de saída informado (`app/ponto/migrations/0007_batida_aprovada_em_justificativa_saida_informada_and_more.py:73`). Preservação dos valores anteriores [nao verificado]. | Preservar justificativas, decisões e horários históricos. | sem dona |
| 5 | Alta | `app/escala/migrations/0013_alter_tipoescalabloco_options_and_more.py:22` | Descarta `dia_semana` e atribui `dia_ciclo=1` aos registros existentes, sem converter a programação anterior. Proteção da conversão [nao verificado]. | Manter a distribuição original dos dias de trabalho. | sem dona |
| 6 | Alta | `app/ponto/migrations/0009_offline_campos_batida.py:13` | Renomeia `Ausencia.aprovado_em`, quebrando consultas do modelo antigo durante a janela do deploy. A remoção de `Feriado.recorrente` tem risco equivalente (`app/core/migrations/0013_remove_feriado_recorrente_feriado_fonte.py:49`). L-083 disciplina o deploy (`app/docs/LEIS.md:112`). | Preservar as consultas em andamento durante mudanças de schema. | sem dona |
| 7 | Alta | `app/ponto/migrations/0067_diapago.py:49` | A unicidade permite múltiplos ajustes com data nula, embora o leitor some essas linhas (`app/ponto/services/dia_pago.py:632`). O vigia acusa duplicatas, mas elas são aceitas pelo banco (`app/ponto/tests/test_o208_contador_do_recalculo.py:253`). | Impedir duplicação de valores e saldo na apuração. | **O-DIA-PAGO** (`app/docs/BACKLOG.md:1303`), fechada. Contador em **O196** (`:1669`). |
| 8 | Alta | `app/folha/models.py:70` | A unicidade de rubrica por evento e empresa admite duplicatas globais porque empresa pode ser nula. A exportação resolve o mapa por dicionário (`app/folha/export.py:1156`). O selo de precedência (`app/folha/tests/test_r1_caracterizacao_rubricas_map.py:25`) cobre outro recorte. | Garantir uma rubrica global inequívoca por evento financeiro. | sem dona |
| 9 | Alta | `app/folha/migrations/0008_folga_trabalhada_rubrica_200.py:10` | A reversa transforma indiscriminadamente rubricas globais 200 em 150, inclusive as que já eram 200. O teste `app/ponto/tests/test_classe3_folga_100.py:73` cobre a ida. | Restaurar exatamente o cadastro financeiro anterior. | sem dona |
| 10 | Alta | `app/folha/migrations/0009_evento_he100_rubrica_200.py:13` | A reversa pode excluir rubrica global preexistente que a ida apenas encontrou. O selo `app/folha/tests/test_he100_rubrica.py:32` cobre a configuração resultante. | Preservar rubricas que precederam a migration ou receberam configuração posterior. | sem dona |
| 11 | Alta | `app/ponto/migrations/0052_seed_tipoausencia.py:33` | A ida usa `get_or_create`, mas a reversa apaga os tipos por código, inclusive registros preexistentes ou posteriormente editados. Ausências guardam o código (`app/ponto/models.py:748`). | Preservar o catálogo associado às ausências históricas. | **ABONO-LE-O-CATALOGO** (`app/docs/BACKLOG.md:2357`). |
| 12 | Alta | `app/ponto/migrations/0066_semente_motivos_retratacao.py:23` | A reversa apaga motivos por nome, inclusive os preexistentes e utilizados. A trilha guarda referências em JSON (`app/ponto/services/retratar_humano.py:187`). O selo `app/ponto/tests/test_porta_retratar_batida.py:244` protege a inativação. | Preservar a procedência dos motivos de retratação. | **O6** (`app/docs/BACKLOG.md:1457`). |
| 13 | Alta | `app/core/models.py:274` | A unicidade de `ParametroSistema` aceita duas linhas globais da mesma chave; o leitor da chave financeira `regua_cct_ativa` seleciona a primeira (`app/core/regua_cct.py:496`). O selo `app/ponto/tests/test_prorrogacao_pos5h_por_cadastro.py:142` verifica o comportamento da chave. | Impedir configuração financeira contraditória no banco. | sem dona |
| 14 | Alta | `app/ponto/migrations/0029_batida_batida_timestamp_idx.py:13` | Cria índice sem `CONCURRENTLY`, bloqueando escritas durante a construção. Mesmo padrão em `app/chamados/migrations/0007_indexes.py:8` e `0009_chamadocolaborador_chamados_status_idx_and_more.py:13`. O selo de deploy verifica portões, sem medir duração do DDL (`bin/tests/test_deploy_portoes_antes_do_migrate.sh:47`). | Evitar indisponibilidade de gravações durante a indexação. | sem dona |
| 15 | Média | `app/ponto/migrations/0062_fim_dos_17_tipos.py:58` | A reversa força `bloqueia_ponto=False` na maternidade, embora a semente anterior já estabelecesse `True` (`app/ponto/migrations/0052_seed_tipoausencia.py:21`). O selo `app/ponto/tests/test_fim_separado.py:76` cobre as datas. | Recuperar o estado anterior em uma reversão de cliente novo. | sem dona |
| 16 | Média | `app/ponto/migrations/0082_semente_desconta_parcial.py:21` | Atualiza a configuração de desconto parcial com reversa vazia. O teste `app/ponto/tests/test_abono_le_catalogo.py:140` cobre seletividade e idempotência da ida. | Restaurar a configuração anterior em caso de recuo. | **ABONO-LE-O-CATALOGO** (`app/docs/BACKLOG.md:2357`). |
| 17 | Média | `app/chamados/migrations/0024_rebaixar_urgencia_resolvidos_regressao.py:14` | A reversa também desfaz rebaixamentos realizados pela 0023. O selo `app/chamados/tests/test_s123_urgencia.py:21` cobre transições de urgência. | Reverter uma migration sem desfazer a anterior. | sem dona |
| 18 | Média | `app/colaboradores/migrations/0037_acoes_folha_ferias_comunicados.py:29` | A reversa conserva permissões adicionais concedidas pela ida. Problema equivalente em `0035_catalogo_acoes_rbac_2.py:33`. O selo `app/colaboradores/tests/test_setor_semeia_acoes.py:16` cobre a semeadura e personalização dos setores. | Restabelecer as permissões anteriores corretamente. | sem dona |
| 19 | Média | `app/holerite/migrations/0008_alter_holerite_unique_together_and_more.py:16` | As reversões da 0003 e 0008 restauram unicidades incompatíveis com holerites complementares e versionados; a 0005 volta a exigir publicação para lotes que podem estar pendentes. Selos `app/holerite/tests/test_selo_verbos.py:213` e `test_selo_job_lote.py:63`. | Permitir recuo da aplicação preservando versões e trabalhos pendentes. | sem dona |
| 20 | Média | `app/relatorios/migrations/0003_registro_pdf_livre.py:8` | Reversões da 0003 e 0004 restauram obrigatoriedade de hash e autor, contrariando os fluxos que admitem ausência desses dados (`app/relatorios/services.py:112`, `app/folha/tests/test_rescisao.py:594`). | Preservar PDFs e registros de auditoria na volta. | **O58** (`app/docs/BACKLOG.md:1541`). |
| 21 | Média | `app/inteligencia/migrations/0003_alter_scorecolaborador_options_and_more.py:19` | A reversa restaura relação OneToOne, incompatível com várias competências por colaborador. O selo `app/inteligencia/tests/test_scores_competencia.py:100` protege a evolução mensal. | Recup​​erar a versão anterior da aplicação preservando o histórico de scores. | sem dona |
| 22 | Média | `app/core/migrations/0004_alter_logauditoria_acao.py:16` | A reversa reduz `acao` de 64 para 20 caracteres, embora existam escritores de verbos maiores (`app/chamados/services/acoes_disputa.py:260`) e testes que os esperam (`app/chamados/tests/test_ui2_abrir_para_colaborador.py:66`). | Evitar incompatibilidade da reversão com a trilha acumulada. | sem dona |
| 23 | Baixa | `app/colaboradores/migrations/0025_onboarding_db_defaults.py:11` | Dois `RunSQL` estabelecem defaults persistentes sem atualizar o estado declarado pelo Django (`app/colaboradores/models.py:369`). Selo específico de equivalência do schema [nao verificado]. | Alinhar o estado declarado ao schema efetivo. | sem dona |

### Janela do deploy [nao verificado]

A migration precede o HUP, e os workers antigos terminam as requisições em andamento (`bin/deploy.sh:295`, `:304`, `:339`). Para os achados 1, 2 e 6, a sequência segura em duas subidas é:

1. Expandir o schema com campos anuláveis ou defaults persistentes, preservar campos antigos e publicar código compatível com ambas as representações.
2. Após a drenagem dos workers anteriores e a conferência dos dados transportados, impor as restrições definitivas e retirar a representação antiga.

A casa já possui o padrão Expand-Contract, L-127 (`app/docs/LEIS.md:150`), e um exemplo de compatibilidade por `db_default` (`app/ponto/migrations/0064_fechamento_horas_folga_trabalhada.py:17`).

### Tamanho das tabelas

Há referências históricas no código, úteis para avaliar o risco de DDL:

| Tabela | Referência histórica |
|---|---|
| `Batida` | 25.867 batidas vivas em 30 dias (`app/ponto/management/commands/marcar_foto_ausente_retro.py:20`). |
| `CelulaDia` | 123.482 linhas (`app/escala/alimentacao.py:134`). |
| `LogAuditoria` | Aproximadamente 450 mil linhas por mês (`app/core/migrations/0015_logauditoria_ator.py:5`). |
| `ChamadoColaborador` | Aproximadamente 2 mil chamados materializados pelo painel (`app/chamados/services/painel.py:462`). Cardinalidade total [nao verificado]. |

Volume no instante de cada migration, tamanho atual e duração dos bloqueios [nao verificado].

## PARA ADR

- **Restrição `NOT VALID` em vínculos.** Preserva o passado congelado enquanto protege novas escritas, decisão respaldada pela L-021 (`app/escala/migrations/0041_ec_vigencia_not_valid.py:3`, `app/docs/LEIS.md:72`). 
- **Tabela de competências pagas preservada no rollback.** Escolha explícita para manter histórico financeiro, com teste de ida e volta (`app/folha/migrations/0014_competenciapagaforadosistema.py:45`, `app/folha/tests/test_competencia_ja_paga.py:491`).
- **Reconstrução de prazos em reversões.** As migrations A4 remontam estados e relógios mediante regras declaradas e trilha (`app/ponto/migrations/0057_a4_backfill_pendente.py:45`, `0058_a4_relogio_recomeca.py:43`, `0059_a4_d0_no_primeiro_dia_do_cron.py:37`). Convém explicitar no ADR a semântica dessa reversão.
- **Campos aposentados de `PerfilApuracao`.** A preservação física do dado é deliberada e selada (`app/ponto/models.py:1012`, `app/ponto/tests/test_perfil_apuracao_lapide.py:1`).
- **Reversa vazia de backfill em coluna recém-criada.** A coluna será eliminada na própria reversão estrutural (`app/holerite/migrations/0005_loteholerite_concluido_em_loteholerite_erro_and_more.py:14`).
- **Dependências Python preservadas para migrations antigas.** Validadores e classes de campos personalizados precisam permanecer importáveis para permitir instalações novas (`app/colaboradores/migrations/0004_colaborador_data_demissao_alter_colaborador_cpf_and_more.py:25`, `0032_alter_contabancaria_agencia_and_more.py:17`).

## NÃO LIDO

- **Cobertura das migrations:** 324 arquivos numerados abertos, em 14 apps. A leitura integral sofreu truncamento nas janelas de `escala` 0015 e 0027; `ponto` 0013, 0060, 0061, 0064 e 0065; `chamados` 0050; `colaboradores` 0010, 0011 e 0032. Integralidade desses 11 arquivos [nao verificado].
- **Models:** declarações e classes críticas examinadas. Métodos e helpers restantes de `ponto`, `escala`, `chamados` e `colaboradores` tiveram cobertura parcial [nao verificado].
- **Grafo de migrations:** a varredura das dependências literais encontrou uma folha por app, sem numeração repetida ou ciclo entre as migrations do projeto. Validação pelo carregador real do Django [nao verificado].
- **Multi-cliente:** a divisão entre apps compartilhados e de tenant está em `app/config/settings/saas.py:22` e `:34`. Execução completa em schema recém-criado, isolamento efetivo dos dados e eventuais falhas de migração [nao verificado].
- **Campos e tabelas mortos:** censo semântico exaustivo de leitores e escritores, inclusive acessos dinâmicos [nao verificado].
- **Banco efetivo:** migrations aplicadas, divergência física de schema, perdas históricas, duplicatas presentes e impacto em colaboradores ou minutos [nao verificado]. [nao verificado]

Leitura encerrada no escopo do item (2) do aval registrado em `app/docs/CORTES.md:3662`. Nenhum arquivo alterado.

## 29/12 04:22 · sessao 73de1d2194e0 · - · - · origem=Ronald (tmux)

### Achados do lote

| Gravidade | Arquivo:linha | Achado | Ganho | Dona |
|---|---|---|---|---|
| Alta | `app/chamados/migrations/0051_decisao_pergunta.py:41` | Renomeia tabela e campos enquanto o deploy ainda mantém processos antigos. O selo `bin/tests/test_deploy_portoes_antes_do_migrate.sh:9–13` documenta a incompatibilidade. | Duas subidas compatíveis, primeiro expandindo e depois contraindo o schema. | `FIO-E0-V4-E1-ENTRADAS`, BACKLOG:2604, fechada. |
| Alta | `app/colaboradores/migrations/0012_matricula_hasner.py:13` | Elimina matrícula antiga obrigatória e única (`0001_initial.py:69`) sem copiar seu conteúdo às novas colunas. Volume perdido [nao verificado]. | Preservar identificação histórica. | sem dona |
| Alta | `app/chamados/migrations/0060_perguntadisputa_origem_marco.py:10` | Adiciona coluna obrigatória sem `db_default`, incompatível com inserções dos processos antigos durante a janela do deploy (`bin/deploy.sh:295,304–307`). | Compatibilidade transitória entre versões. | `ATELA-PERGUNTA-PROPRIA-SEM-PAR`, BACKLOG:2320, pousada. |
| Média | `app/chamados/migrations/0024_rebaixar_urgencia_resolvidos_regressao.py:14` | A reversa desfaz rebaixamentos realizados também pela migration 0023. | Reverter somente as linhas efetivamente modificadas. | sem dona |
| Média | `app/colaboradores/migrations/0037_acoes_folha_ferias_comunicados.py:29` | A reversa mantém concessões de permissões preexistentes adicionadas pela migration. Problema equivalente em `0035_catalogo_acoes_rbac_2.py:33–41`. | Restabelecer corretamente as permissões anteriores. | sem dona |
| Baixa | `app/colaboradores/migrations/0025_onboarding_db_defaults.py:11` | SQL reversível altera defaults persistentes que não constam no estado das migrations nem no modelo (`models.py:369–371`). | Alinhar estado declarado e schema efetivo. | sem dona |

Busca de proteções efetuada nos testes, cron, LEIS e BACKLOG. Os testes de urgência em `app/chamados/tests/test_s123_urgencia.py:21–61` cobrem transições. O selo de criação de setores em `app/colaboradores/tests/test_setor_semeia_acoes.py:16–36` cobre semeadura e preservação da personalização. Os respectivos testes de reversão específicos não foram encontrados [nao verificado].

### NÃO LIDO

- 123 migrations numeradas abertas. Retornos parcialmente truncados em chamados 0050 e colaboradores 0010, 0011 e 0032 [nao verificado].
- Modelos de chamados parcialmente lidos. Métodos extensos e helpers restantes de colaboradores não alcançados.
- Tamanho das tabelas e duração das operações em produção [nao verificado].

## 29/12 04:21 · sessao 2cc51f90187a · - · - · origem=Ronald (tmux)

Leitura concluída dos 43 arquivos numerados de migrations, sete `__init__.py` e sete `models.py` dos apps atribuídos.

Achados prioritários enviados ao agente principal, incluindo reversões destrutivas de rubricas, unicidade insuficiente de rubricas globais, incompatibilidade de schema durante o deploy e bloqueios de rollback de holerites, PDFs e scores. [nao verificado]

**PARA ADR:** preservação deliberada da tabela de competências pagas durante rollback (`app/folha/migrations/0014_competenciapagaforadosistema.py:45`) e reversa vazia do backfill de uma coluna recém-criada (`app/holerite/migrations/0005_loteholerite_concluido_em_loteholerite_erro_and_more.py:14`).

**NÃO LIDO:** censo semântico exaustivo de leitores e escritores de todos os campos. Volume das tabelas, duração de bloqueios e ocorrência efetiva dos riscos em produção [nao verificado].

Nenhum arquivo alterado.

## 29/12 04:21 · sessao 251d0b162671 · - · - · origem=Ronald (tmux)

Leitura de 127 migrations numeradas de `ponto` e `escala`, com achados e referências encaminhados para consolidação. Os models receberam leitura das declarações de schema e das classes críticas. Algumas janelas foram truncadas pela ferramenta, conforme informado ao agente principal.

Nenhuma alteração realizada. Impacto em produção, duração de bloqueios e divergências efetivas no banco [nao verificado].

## 29/12 04:17 · sessao 91a44f7ff012 · ESMERIL-V2 · leitura · origem=Code

RESUMO: achado | altas 11, médias 9, baixas 5, fora do teto 6 | proximo: eixo 6, migrations (o 5, app Kotlin, sai como não lido: o código não está neste repositório) | onde: app/static/pwa.js:113

**ESMERIL-V2 — Eixo 4/8 — FRONT E JS**

Aval conferido conforme `app/docs/CORTES.md:3662`, `app/docs/BACKLOG.md:1966` e `CLAUDE.md:157`.

As gravidades consideram as consequências possíveis pelos caminhos do código. Ocorrências efetivas em produção [nao verificado]. Os selos citados foram localizados por leitura estática.

## ACHADOS

| Nº | Gravidade | Arquivo:linha | O que é | O que se ganha | Dona |
|---:|---|---|---|---|---|
| 1 | Alta | `app/static/pwa.js:50,113,126-155` | A fila IndexedDB guarda foto, localização e horário sem identificar o titular, e o sincronizador envia pela sessão corrente, cujo usuário determina o colaborador em `app/api/views.py:407-410`; o logout encerra a sessão em `app/core/views.py:84-89`. | Isolamento de dados e autoria da batida em aparelho compartilhado. | **PWA-OFFLINE-APP-SHELL** (`app/docs/BACKLOG.md:2125`, encerrada sem mexida). |
| 2 | Alta | `app/static/pwa.js:335-340` | A inscrição de push permanece depois do logout e a próxima sessão pode reutilizá-la sem atualizar o titular (`app/static/pwa.js:246-252`); o SW exibe o conteúdo recebido independentemente da sessão (`app/static/sw.js:88-102`). O selo `app/chamados/tests/test_push_subscription_ativa.py:62,112` cobre inscrições inativas. | Impedir que avisos de uma pessoa apareçam no aparelho depois que ela sai. | sem dona |
| 3 | Alta | `app/templates/colaboradores/partials/agenda_edit_dia.html:257-285` | Colar uma agenda apaga blocos e cria outros em pedidos independentes, sem conferir os resultados HTTP; uma recusa intermediária pode deixar a agenda incompleta, pois as escritas são independentes em `app/escala/services/agenda.py:11-28`. Selos das portas individuais em `app/colaboradores/tests/test_agenda_endpoints.py:52-120`. | Integridade da agenda e confirmação do resultado da decisão. | sem dona |
| 4 | Alta | `app/templates/chamados/meu_atendimento.html:233-241` | O envio de mensagem apaga o texto e apresenta confirmação visual mesmo quando o servidor devolve erro HTTP, com possibilidade de envio repetido; a porta efetivamente recusa pedidos em `app/chamados/views.py:1172-1174`. | Preservar a manifestação do colaborador até sua confirmação. | sem dona |
| 5 | Alta | `app/static/pwa.js:158-176` | A sincronização elimina batidas pendentes tanto em HTTP 400 quanto em resposta 2xx com status de batida ignorada, sem apresentar o desfecho à pessoa; o selo `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:153` cobre o envio imediato. | Conservar a marca pendente e tornar sua recusa visível, conforme `app/docs/LEIS.md:78`. | **PWA-FILA-OFFLINE-400** (`app/docs/BACKLOG.md:2835`) e **PWA-SYNC-NAO-DIZ-STATUS** (`:2677`, fechada sem obra). |
| 6 | Alta | `app/templates/ponto/bater_ponto_v2.html:391-410` | Resposta HTTP 5xx no envio imediato reabilita a interface, mas a entrada na fila offline fica reservada ao caminho de exceção de rede. | Preservar a batida durante indisponibilidade do servidor. | **PWA-FILA-OFFLINE-400** (`app/docs/BACKLOG.md:2835`). |
| 7 | Alta | `app/static/sw.js:45-48` | Navegações fazem fetch sem gravar o documento no cache e podem impedir a abertura da tela de batida sem rede; o selo `app/core/tests/test_sw_offline_fallback.py:79-96` testa o fallback, sem comprovar a captura completa offline. | Permitir a captura da batida durante perda de conectividade. | **TRIAGEM-OFFLINE-RED-HEADLESS** (`app/docs/BACKLOG.md:3499`) e **PWA-OFFLINE-APP-SHELL** (`:2125`). |
| 8 | Alta | `app/templates/ponto/triagem/apto.html:212,243-256`; `app/templates/ponto/bater_ponto_v2.html:332-337,380-381` | A falha da câmera pode impedir a captura ou o enfileiramento da batida; o selo `app/ponto/tests/test_l030_forma_js.py:93-134` verifica GPS e o caminho da fila. | Preservar a batida de chão conforme L-030 (`app/docs/LEIS.md:78`). | **TRIAGEM-OFFLINE-SEM-CAMERA** (`app/docs/BACKLOG.md:2740`, revertida). |
| 9 | Alta | `app/templates/relatorios/espelho_lote.html:101-103`; `app/templates/relatorios/historico_chamados.html:169-174`; `app/templates/core/painel_operacional.html:368-372`; `app/templates/inteligencia/index.html:312-320` | Dados pessoais vindos de JSON são interpolados diretamente em HTML, criando possibilidade de interpretação como código; existe selo geral contra markup cru em `app/core/tests/test_contract_template_bem_formado.py:180`. | Impedir execução de conteúdo injetado e possível exposição de informações pessoais. | sem dona |
| 10 | Alta | `app/templates/core/painel_tv.html:192-239`; `app/templates/chamados/fio_colaborador.html:316-328`; `app/templates/chamados/painel_gestao.html:619-639`; `app/templates/ponto/turnos_abertos.html:128-132` | Nomes provenientes de dados do template ou de atributos DOM são novamente interpretados como HTML; o escape realizado na entrada do JavaScript não protege essa segunda interpretação. Selo geral em `app/core/tests/test_contract_template_bem_formado.py:180`. | Impedir injeção de HTML em painéis, mapas e gavetas. | sem dona |
| 11 | Alta | `app/templates/ponto/_fech_linha.html:3`; `app/templates/colaboradores/gestao_usuarios.html:65,73` | Nomes de pessoas entram em literais JavaScript de atributos `onclick` com escape HTML, inadequado para esse contexto. Selo de permissões em `app/colaboradores/tests/test_rbac_aliases_s100.py:45-49`. | Evitar quebra do clique ou execução de código por conteúdo cadastrado. | sem dona |
| 12 | Média | `app/static/pwa.js:177-199,320-328` | Respostas 403/404/5xx deixam registros pendentes para novas tentativas, sem desfecho individual visível; a deduplicação do servidor existe em `app/api/views.py:539-557`. | Informar por que uma batida continua pendente. | **PWA-SYNC-NAO-DIZ-STATUS** (`app/docs/BACKLOG.md:2677`). |
| 13 | Média | `app/static/pwa.js:246-252,365-372` | A inscrição de push retorna sucesso sem conferir `Response.ok` e pode mostrar “Avisos ligados” após recusa HTTP. O selo `app/core/tests/test_pwa_endpoints.py:42` verifica as rotas. | Confirmação verdadeira da ativação dos avisos. | sem dona |
| 14 | Média | `app/static/pwa.js:113-119,141-152` | A fila offline deixa de preservar campos de precisão do GPS e diagnóstico do relógio que o servidor sabe receber (`app/api/views.py:438`; `app/api/hora_do_aparelho.py:124-154`). | Preservar as evidências usadas na avaliação de uma batida. | **TRIAGEM-OFFLINE-FILA** (`app/docs/BACKLOG.md:2770`). |
| 15 | Média | `app/templates/inteligencia/index.html:334-348` | As ações de marcar alertas como lidos retiram-nos da interface sem conferir sucesso HTTP; as portas estão em `app/inteligencia/views.py:419-442`. | Manter visível o alerta cuja ação falhou. | sem dona |
| 16 | Média | `app/templates/relatorios/espelho_lote.html:116-151` | As buscas de posto, escala e colaborador não tratam falhas HTTP ou de rede, podendo apresentar resultado vazio ou deixar a seleção sem resposta. O selo `app/relatorios/tests/test_filtro_coerente_data_final.py:69-76` cobre coerência dos filtros. | Distinguir ausência de resultados de falha na consulta. | sem dona |
| 17 | Média | `app/templates/holerite/historico_lotes.html:51-60` | O botão fica desabilitado em “Enviando” se o fetch ou a leitura da resposta falhar por exceção; `app/holerite/tests/test_avisar_lote.py:44` testa a porta no servidor. | Recuperar o botão e mostrar o erro ao DP. | sem dona |
| 18 | Média | `app/templates/core/_drawer_generico.html:170-192`; `app/templates/ponto/fechamento.html:357-365`; `app/templates/ponto/fila_justificativas.html:141-150`; `app/templates/ponto/turnos_abertos.html:135-139`; `app/templates/ponto/tipos_ausencia.html:62-67` | As aberturas de gaveta repetem pedidos sem tratamento suficiente de erro; a gaveta genérica pode marcar como carregado um conteúdo recusado. Selo de retorno ao calendário em `app/colaboradores/tests/test_volta_calendario_drawer.py:62`. | Recuperação da interface e nova tentativa compreensível. | sem dona |
| 19 | Média | `app/templates/core/onboarding.html:269-281` | O POST de localização pode avançar a etapa após erro HTTP ou deixá-la parada numa falha de rede; a porta pode recusar em `app/core/views.py:1081-1102`. | Informar corretamente o resultado do cadastro. | sem dona |
| 20 | Média | `app/templates/holerite/_celula_lista.html:31,39` | O mesmo botão acumula indicador e desabilitação do htmx, situação registrada como causa do rótulo “Enviando” preso; o selo `app/holerite/tests/test_selo_feedback_envio.py:77-96` exige os atributos no HTML. | Restaurar o estado do botão após falha. | **BOTAO-PRESO-NO-ENVIANDO** (`app/docs/BACKLOG.md:3052`) e **HOLERITE-UM-ENVIO-POR-VEZ** (`:3053`), ambas encerradas. |
| 21 | Baixa | `app/templates/relatorios/ferias_vencendo.html:50` | A tela usa `<= hoje` para rotular férias vencidas, enquanto o modelo usa `< hoje` (`app/ferias/models.py:103`); o cron de alerta existe em `app/config/crons.py:781`. | Classificação de vencimento coerente com a autoridade do servidor. | **TELA-42** (`app/docs/BACKLOG.md:3161`, inventário de tela). |
| 22 | Baixa | `app/templates/holerite/confirmacao.html:17` | O contador de pendentes usa `total\|add:"-"\|add:assinados`, expressão que não representa uma subtração; a view fornece os inteiros em `app/holerite/views.py:1573-1578`. Resultado renderizado [nao verificado]. | Contador confiável de documentos pendentes. | **TELA-33** (`app/docs/BACKLOG.md:3152`, inventário de tela). |
| 23 | Baixa | `app/templates/login.html:134-163`; `app/templates/core/trocar_senha.html:92-115`; `app/templates/colaboradores/partials/painel_vinculo.html:275-296` | O comportamento de mostrar/ocultar senha possui três implementações, com diferenças de estado acessível e botões excluídos da navegação por Tab. O login também utiliza placeholders como rótulos. | Componente consistente, rótulos persistentes e acesso pelo teclado. | sem dona |
| 24 | Baixa | `app/templates/colaboradores/fila_solicitacoes_beneficio.html:39,51-53,85,114` | A tabela de 780 px possui rolagem, mas a gaveta e sua margem fixa de 460 px excedem a largura de 375 px; a abertura pela linha depende de `onclick`. Renderização efetiva [nao verificado]. | Acesso à solicitação em celular e pelo teclado. | sem dona |
| 25 | Baixa | `app/static/js/doc-table.js:1`; `app/static/js/dropdown.js:1`; `app/static/js/hasner-icons.js:1`; `app/static/css/ui-table.css:95,127,134,161` | Há três arquivos JS sem carregador literal localizado e seletores CSS sem ocorrência literal no código de produção; o selo `app/core/tests/test_contract_static_no_manifest.py:102-131` verifica existência dos estáticos referenciados. | Reduzir código residual e superfície de manutenção. | sem dona |

### Busca de proteção

Os achados foram precedidos por buscas dirigidas pelo nome do arquivo, função, seletor e comportamento em `app/*/tests`, `bin/tests`, crons, comandos de vigia, `app/docs/LEIS.md` e `app/docs/BACKLOG.md`.

As proteções transversais encontradas incluem:

- L-030, sobre captura da batida de chão (`app/docs/LEIS.md:78`).
- L-072, sobre smoke obrigatório nas duas cascas (`app/docs/LEIS.md:101`).
- L-111, sobre sítios sem chamadores (`app/docs/LEIS.md:139`).
- L1, L2 e L3 de UI, sobre contador, autoridade e estado (`app/docs/LEIS-UI.md:12-37`).
- L5 de UI, sobre feedback obrigatório em ações lentas (`app/docs/LEIS-UI.md:56-66`).

### Fora do teto — 6 achados de gravidade baixa

| Tipo | Referência |
|---|---|
| Duplicação do controle dos menus nas duas cascas | `app/templates/base.html:358-404`; `app/templates/base_app.html:99-144` |
| Inclusão duplicada do motor de tabelas, com guarda de inicialização | `app/templates/base.html:84`; `app/templates/chamados/painel_gestao.html:295`; `app/static/js/hasner-table.js:7-9` |
| Diálogo modal sem confinamento completo do foco | `app/templates/core/_dialogo.html:120,153,195,211` |
| Repetição em JS da distância circular e dos limiares de hora implausível | `app/templates/chamados/partials/_script_formulario_pergunta.html:117-134`; `app/chamados/juizes.py:2087-2111`; **TELA-20**, `app/docs/BACKLOG.md:3139` |
| Limiar do desvio do relógio repetido no template | `app/templates/ponto/batidas_offline_pendentes.html:79`; `app/api/views_core.py:889-897`; **TELA-64**, `app/docs/BACKLOG.md:3183` |
| Imagens de documentos sem altura ou proporção reservada | `app/templates/chamados/partials/_resolver_pessoa.html:83`; `app/templates/ponto/partials/painel_ausencia.html:80` |

### Medida de peso

- **11.648 bytes de JS próprio** sem carregador literal localizado, somando os três arquivos do achado 25 por `wc -c`. Redução de tráfego decorrente da remoção desses arquivos [nao verificado].
- **61 classes CSS distintas candidatas a desuso**, estimadas pela extração de seletores simples com prefixos `hx-`, `estado-` e `badge-` e busca literal em HTML, JS e Python de produção. Exemplos em `app/static/css/hasner-ui.css:334-372`, `app/static/css/hasner-ponto.css:490` e `app/static/css/ui-table.css:127-153`. Uso por montagem dinâmica [nao verificado].
- PDF.js, Leaflet e Chart.js possuem chamadas de uso nas páginas que os carregam (`app/templates/holerite/ver.html:176`; `app/templates/ponto/bater_ponto_v2.html:234`; `app/templates/inteligencia/index.html:381`).

## PARA ADR

- **JavaScript dentro do template.** A concentração de lógica em scripts inline merece uma decisão sobre modularização e configuração fornecida pelo servidor (`app/templates/chamados/partials/_js_resolver.html:3`; `app/templates/core/partials/_supervisores_script.html:2`).
- **Política de cache da PWA.** Os estáticos usam cache-first, sem prazo explícito de expiração, e o cache anterior é eliminado na ativação da nova versão (`app/static/sw.js:1-22,55-62`). A navegação autenticada consulta a rede, com proteção `no-store` no servidor (`app/core/middleware.py:202-214`).
- **Atualização da PWA.** Há verificação no carregamento, retorno de foco, reconexão e intervalo de 15 minutos, além de tratamento de formulário alterado antes da recarga (`app/static/pwa.js:12-46`). O contrato de versão possui selo próprio (`app/core/tests/test_sw_casca_versao.py:83-126`).
- **Persistência offline.** Definir a política de retenção da fila com identificação do titular, considerando a conservação da batida que ainda precisa ser transmitida (`app/static/pwa.js:50-57,107-155`).
- **Idempotência da batida.** As tentativas de sincronização podem repetir pedidos, enquanto o servidor possui deduplicação temporal. O identificador estável do clique já tem registro próprio (`app/api/views.py:539-557`; **BATIDA-ID-DO-CLIQUE**, `app/docs/BACKLOG.md:2759`).
- **Formulários offline.** A fila persistente identificada é a de batidas e o SW deixa passar métodos diferentes de GET. O contrato de persistência dos demais formulários precisa de definição (`app/static/pwa.js:50-57`; `app/static/sw.js:35`).

### Os 12 maiores blocos de script em templates

Contagem física inclusiva, da abertura `<script>` ao fechamento `</script>`, localizada por `rg -n`. Total dos 12 blocos de **4.649 linhas**.

| Nº | Arquivo:linha inicial–final | Linhas |
|---:|---|---:|
| 1 | `app/templates/chamados/partials/_js_resolver.html:3-840` | 838 |
| 2 | `app/templates/core/partials/_supervisores_script.html:2-817` | 816 |
| 3 | `app/templates/chamados/painel_gestao.html:296-672` | 377 |
| 4 | `app/templates/core/_copiloto.html:296-655` | 360 |
| 5 | `app/templates/colaboradores/partials/_gaveta_posto_script.html:2-338` | 337 |
| 6 | `app/templates/ponto/bater_ponto.html:285-612` | 328 |
| 7 | `app/templates/core/config/usuarios_ad.html:103-409` | 307 |
| 8 | `app/templates/ponto/bater_ponto_v2.html:137-425` | 289 |
| 9 | `app/templates/escala/wizard_tipo_escala.html:230-499` | 270 |
| 10 | `app/templates/escala/plano_folgas.html:116-379` | 264 |
| 11 | `app/templates/holerite/ver.html:63-299` | 237 |
| 12 | `app/templates/core/onboarding.html:115-340` | 226 |

## NÃO LIDO

| Escopo | Motivo |
|---|---|
| Aplicativo Kotlin — eixo 5 | Inventário `rg --files -g '*.kt'` retornou zero arquivos. |
| Leitura integral dos templates e CSS | Foi realizada busca dirigida nos 326 templates localizados e nos arquivos JS/CSS próprios, seguida de leitura dos trechos pertinentes. Cobertura linha a linha [nao verificado]. |
| Bibliotecas minificadas de terceiros | Excluídas por instrução do eixo. |
| Navegadores, celular de 375 px e navegação assistiva | Comportamento avaliado estaticamente. Execução e geometria efetiva [nao verificado]. |
| Armazenamento, expiração e atualização no aparelho real | Contratos lidos em `app/static/sw.js:1-77` e `app/static/pwa.js:12-57`. Retenção efetiva pelo navegador e comportamento sob pressão de armazenamento [nao verificado]. |
| Peso comprimido, tempo de carregamento e CSS efetivamente utilizado | Sem medição no navegador [nao verificado]. |
| Produção, banco, logs e incidência dos achados | O anexo fornecido contém o aval e seu contexto, sem medidas de incidência deste eixo. Impacto efetivo em pessoas ou competências [nao verificado]. |

Nenhum arquivo criado, editado ou apagado. Nenhuma obra aberta. A próxima etapa segue para o eixo 6, conforme o aval de `app/docs/CORTES.md:3662`.

## 29/12 04:15 · sessao 510219b2a87e · - · - · origem=Ronald (tmux)

Achados encaminhados ao agente principal, com referências, busca de selos e obras donas.

O mais grave está em `app/templates/colaboradores/partials/agenda_edit_dia.html:268-285`: a colagem pode apagar blocos da agenda e falhar ao recriá-los, sem conferir o resultado HTTP de cada operação. As portas realizam escritas independentes em `app/escala/services/agenda.py:11-26`.

**NÃO LIDO:** leitura integral de todos os templates e CSS, renderização a 375 px, navegação assistiva e impacto em produção [nao verificado]. Nenhum arquivo alterado.

## 29/12 04:15 · sessao 7f26023b6ac8 · - · - · origem=Ronald (tmux)

Leitura de escape e cliques concluída. Enviei os candidatos priorizados, as referências dos selos existentes, donos localizados e limites da leitura ao agente principal. Nenhum arquivo alterado.

## 29/12 04:14 · sessao e2270325204b · - · - · origem=Ronald (tmux)

Fechada a leitura das categorias 3 e 4. Os 11 candidatos foram encaminhados à consolidação, com referências às obras e aos mecanismos existentes.

**PARA ADR**

- Estratégia de atualização e retenção do cache, considerando o compromisso entre captura offline e privacidade (`app/static/sw.js:35-77`, `app/docs/BACKLOG.md:2125`).
- Identificação e retenção das batidas pendentes através da troca de sessão (`app/static/pwa.js:107-155`).
- Política de persistência offline de outros formulários (`app/static/sw.js:35`, `app/static/pwa.js:50-57`).

**NÃO LIDO**

Comportamento efetivo dos navegadores, armazenamento sob pressão, duração real dos dados no aparelho e ocorrências em produção [nao verificado].

## 29/12 04:13 · sessao 89f8c29b05ff · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 5, teste entra 548 de 548 | proximo: Code conferir os sete RED, mutantes e suíte | onde: app/colaboradores/mixins.py:348

Diff entregue na cópia, com as sete correções implementadas. O corte retirou **116 linhas** da contagem original. A execução dos testes permanece [nao verificado]. [nao verificado]

### Correções

| Decisão | Local |
|---|---|
| D-1. Portão do admin por `setattr` | `app/core/admin.py:283` |
| D-2. Consulta direta à ligação viva por `apps.get_model` | `app/colaboradores/mixins.py:361` |
| D-3. Quatro colunas no PDF vazio | `app/core/tests/test_painel_campo.py:564` |
| D-4. Mensagem exata da recusa de senha | `app/core/tests/test_chave_contas.py:893` |
| D-5. Retirada da porta extinta | `app/colaboradores/tests/test_contas_setores_catalogo.py:251` |
| D-6. Liberação interna e recusa da conta de campo com postos | `app/colaboradores/tests/test_contas_setores_escritor.py:430` |
| D-7. Dublê com `order_by` | `app/chamados/tests/test_os6_relogio_memoria.py:197` |

### RED-CERTO

| RED | Testemunha | Mutante a conferir |
|---|---|---|
| R5-01 | `app/core/tests/test_supervisao_campo.py:201` | Ler ligação interna como campo |
| R5-02 | `app/core/tests/test_supervisao_campo.py:201` | Desativar vínculos dos postos durante a leitura |
| R5-03 | `app/core/tests/test_supervisao_campo.py:201` | Incluir inelegíveis nos destinos |
| R5-04 | `app/core/tests/test_supervisao_campo.py:548` | Desligar a conta durante Soltar |
| R5-05 | `app/core/tests/test_supervisao_campo.py:580` | Oferecer Desfazer com acesso bloqueado |
| R5-06 | `app/core/tests/test_supervisao_campo.py:613` | Retirar a recusa de fotografia vencida |
| R5-07 | `app/core/tests/test_supervisao_campo.py:393` | Restaurar as portas antigas |
| R5-08 | `app/core/tests/test_smoke_supervisao_campo.py:718`, `:1633` | Suprimir Desfazer ou alterar o destino de Soltar |
| R5-09 | `app/core/tests/test_painel_campo.py:286` | Atribuir todos os atos à primeira conta |
| R5-10 | `app/core/tests/test_supervisao_campo.py:651`, `:670` | Autorizar edição pela ação de celular ou retirar CSRF |

As testemunhas catalogadas de R1 a R7 permanecem em `app/colaboradores/tests/test_contas_setores_catalogo.py:71`, `:98`, `:146`, `:153`, `:170`, `:175` e `:380`.

### Corte realizado

- Unificação das provas de espécie e concorrência nas preparações existentes. `app/colaboradores/tests/test_ligacao_conta.py:223`, `:396`.
- Reaproveitamento do caso composto para as duas ordens de bloqueio. `app/colaboradores/tests/test_contas_setores_escritor.py:430`.
- Reunião da autenticação web, API e JWT no mesmo caso. `app/api/tests/test_login_campos.py:38`.
- Retirada dos casos específicos da antiga escolha de conta e reaproveitamento da porta atual de Contas e setores. `app/core/tests/test_contas_setores_tela.py:58`.

### Conferência pendente

AST e `git diff --check` passaram. Nenhuma linha acrescentada de teste excede 160 colunas. [nao verificado]

Os sete resultados verdes, a equivalência integral dos RED numerados das entregas anteriores, os mutantes, mypy e Chromium permanecem **[nao verificado]**.

Sem commit. [nao verificado]

## 29/12 04:13 · sessao 2454367e113f · GESTAO-DE-CAMPO-CELULAR · leitura · origem=Code

RESUMO: achado | produto 228 de 230, teste 208 de 210 | perguntas de lei: 0 | onde: app/chamados/services/resolver_lavrado.py:104

- Os tetos apresentados são estimativas de construção. As linhas efetivas e o tempo ainda estão [nao verificado].
- A conta de campo ativa já determina o direito `gestao_campo`. `app/colaboradores/mixins.py:347-365`
- O recorte compartilhado já reúne ligação de campo, conta ativa, donos efetivos e pessoas ativas dos postos. `app/colaboradores/services/estrutura.py:349-357`
- As telas Postos e Pessoa já possuem portão, restrição de métodos, proteção territorial e resposta sem cache. `app/core/views_gestao_campo.py:35-76,131-145`
- Pessoa já protege os chamados internos do titular e entrega uma apresentação reduzida das perguntas e do histórico. `app/core/views_gestao_campo.py:85-128,145`
- Falta Meu dia, a separação das duas abas e o retorno conforme a origem da navegação. `app/core/urls.py:26-31`, `app/templates/core/gestao_campo.html:1-42`
- O painel já classifica cobertura e lê turnos em lote. Falta parametrizar seu universo. `app/core/services/painel_op.py:38-80,242-283`
- **Achado:** a Resolver lavrada carrega toda a tabela. A volta à fonte durante a reconciliação também pode ampliar o alcance e consultar em lotes de 50 pessoas. `app/chamados/services/resolver_lavrado.py:30-46,104-131`, `app/chamados/services/lista_resolver_lavrada.py:32,138-155`
- **Achado:** a leitura de batidas corta as 30 primeiras da empresa inteira e trabalha com data civil. Precisa receber o universo e a janela de horas. `app/core/cell.py:7-20`
- **Achado:** o painel possui consultas potenciais por pessoa na apresentação de escala personalizada e na consulta de feriados. A prova de custo deve alcançar esses caminhos. `app/core/services/painel_op.py:92-98,122-145`, `app/escala/models.py:507,1671-1676`
- As preparações dos testes anteriores, a captura de gravações e o navegador a 375 px podem ser reaproveitados. `app/core/tests/test_gestao_campo.py:170-277,279-340,437-482`

=== PEDIDO

PAPEL: construir

# FATIA 3/3 — Meu dia do supervisor no celular

OBRA: GESTAO-DE-CAMPO-CELULAR

APETITE: uma chamada de até 32 minutos, teto de 230 linhas de produto e 210 de teste, contando somente adições. Uma volta depois da primeira leitura do verificador. `CLAUDE.md:277-283` [nao verificado]

BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

CASO-DE-ORIGEM: em dados de teste, 28/12/2026, competência 01/2027, dois supervisores com contas CAMPO distintas e 100 pessoas. Postos próprios e alheios, posto sem equipe, posto previsto totalmente descoberto, posto parcialmente ocupado e turno noturno aberto desde ontem. Um supervisor trabalha em seu próprio posto e possui chamados comuns e internos. Cada supervisor abre Meu dia pelo aplicativo, vê exclusivamente seu universo, consulta os problemas, abre as pessoas e os postos autorizados e retorna. Nenhuma gravação funcional. `app/core/tests/test_gestao_campo.py:170-222,279-374`, `app/ponto/selecao_periodo.py:237-249`

ARQUIVOS:

- `app/core/views_gestao_campo.py`
- `app/core/urls.py`
- `app/core/services/painel_op.py`
- `app/chamados/services/resolver_lavrado.py`
- `app/chamados/services/resolver.py`
- `app/core/cell.py`
- `app/core/busca.py`
- `app/templates/core/gestao_campo.html`
- `app/templates/core/_gestao_campo_meu_dia.html`
- `app/templates/core/_gestao_campo_pessoa.html`
- `app/core/tests/test_gestao_campo.py`

**Distribuição prevista das adições**

| Produto | Linhas |
|---|---:|
| Entrada, composição, projeção segura e navegação | 76 |
| Painel operacional parametrizado | 34 |
| Resolver lavrada parametrizada | 30 |
| Resolver viva parametrizada | 14 |
| Leitura de batidas | 18 |
| Busca parametrizada | 5 |
| URL | 1 |
| Templates | 50 |
| **Total previsto** | **228** |

Estimativa estática sobre os sítios existentes, total efetivo [nao verificado]. `app/core/views_gestao_campo.py:35-175`, `app/core/services/painel_op.py:38-283`, `app/chamados/services/resolver_lavrado.py:104-131`, `app/chamados/services/resolver.py:42-183`, `app/core/cell.py:7-20`, `app/core/busca.py:116-177`

| Teste | Linhas | [nao verificado]
|---|---:|
| Complementação das fixtures e atualização dos endereços anteriores | 40 |
| Cobertura, números, listas, busca e atividade | 48 |
| Sigilo territorial, titular, ausência e resposta | 54 |
| Métodos, falha de leitura, gravações e consultas | 44 |
| Cascas, navegador e retorno | 22 |
| **Total previsto** | **208** |

Reaproveitar a preparação existente. Total efetivo [nao verificado]. `app/core/tests/test_gestao_campo.py:41-120,170-340,375-482`

Se exceder o teto, cortar primeiro acabamento visual, textos acessórios e preservação cosmética dos filtros na volta. Os dados obrigatórios, o recorte, o sigilo, a fonte única e suas provas permanecem. Se ainda exceder, entregar o saldo como bloqueio de construção. `CLAUDE.md:8-34,277-283`

leitores:

- `app/core/views_gestao_campo.py:35-76,131-175` — portão, Postos, Pessoa e resposta sem cache.
- `app/colaboradores/mixins.py:347-365` — direito determinado pela conta de campo ativa.
- `app/colaboradores/services/estrutura.py:150-165,336-357` — ligação vigente, donos efetivos e recorte.
- `app/core/services/painel_op.py:38-136,142-283` — presença, previsão, situações e classificação operacional.
- `app/ponto/selecao_periodo.py:237-249` — autoridade da classificação de cobertura.
- `app/ponto/turnos.py:2359-2452` — turnos abertos em lote, inclusive noturnos.
- `app/core/feriados.py:70-83,96-99,124-132` — alimentação em lote de feriados do vínculo.
- `app/chamados/services/resolver_lavrado.py:20-131` — controle da fotografia, avisos, casos e respostas.
- `app/chamados/services/resolver.py:42-65,145-189,235-269` — fonte viva, verbos, casos exigíveis, competência paga e resposta.
- `app/chamados/services/lista_resolver_lavrada.py:93-181,343-354` — reconciliação, alcance e controle de falhas.
- `app/chamados/services/tarefa_do_dia.py:504-519,1247-1252,1284-1311` — exigibilidade por pergunta, tarefa e responsabilidade.
- `app/chamados/juizes.py:1923-1935,2702-2719` — fio dos verbos e perguntas dos chamados.
- `app/chamados/utils.py:40-53` — departamento responsável.
- `app/chamados/catalogo/modulos.py:204-225` — motivos públicos da Resolver.
- `app/core/views_gestao_campo.py:79-82,114-128` — apresentação de responsabilidade já adotada por Pessoa.
- `app/chamados/services/janela_colab.py:49-54` — universo permitido ao titular.
- `app/core/cell.py:7-20` — batidas cruas e indicação de geofence.
- `app/core/busca.py:116-156,172-177` — busca de pessoas e postos.
- `app/core/context_processors.py:194-210`, `app/templates/core/_voltar.html:1-11` — cascas e retorno.
- `app/api/painel_do_app.py:58-60`, `app/chamados/views.py:740-758` — entradas pelo aplicativo.

escritores:

- `app/chamados/services/lista_resolver_lavrada.py:248-285,357-406,418` — persistência da fotografia, publicação, invalidação e confirmação de avisos. Nenhum será chamado.
- `app/chamados/services/pergunta_no_aparelho.py:28-56` — escritores de chegada e exibição no aparelho. Nenhum será chamado.
- `app/colaboradores/services/estrutura.py:168-179,267-309,444-557` — atribuição de postos e ligação de contas. Permanecem nas portas administrativas.
- `app/core/observ.py:73-92` — registro de falhas por log, permitido pelo corte x_1.
- `app/core/observ.py:94-152` — escritor de auditoria funcional. Não chamar para registrar abertura de Meu dia.
- Sessão e lembretes comuns de página permanecem nas ressalvas de leitura do x_1, item (4). `app/docs/CORTES.md:3524`

decisoes:

- D-1. `/webview/gestao-campo/`, nome `core:gestao_campo`, passa a abrir Meu dia. Preservar os dois caminhos de entrada do aplicativo. `app/core/urls.py:31`, `app/api/painel_do_app.py:58-60`, `app/chamados/views.py:758`
- D-2. Mover a lista Postos para `/webview/gestao-campo/postos/`, nome `core:gestao_campo_postos`, preservando sua busca e seus dados. Os endereços dos detalhes existentes permanecem válidos. `app/core/urls.py:26-31`, `app/core/views_gestao_campo.py:46-76`
- D-3. Exibir somente as abas principais **Meu dia** e **Postos**, com indicação da aba atual. `app/templates/core/gestao_campo.html:22-41`, `app/templates/core/_gestao_campo_pessoa.html:9-12`
- D-4. Voltar de Meu dia leva a Chamados; da lista Postos leva a Meu dia; do detalhe do posto leva a Postos, ou a Meu dia quando este foi a origem. Pessoa conserva o retorno ao posto quando aberta por ele e retorna a Meu dia quando aberta por um problema, busca ou batida de Meu dia. Preservar a origem nas abas e endereços internos de Pessoa. Usar somente destinos nomeados, com `origem=meu-dia` e sem aceitar URL de retorno arbitrária. `app/templates/core/gestao_campo.html:9-10,23-24`, `app/core/views_gestao_campo.py:152`, `app/templates/core/_gestao_campo_pessoa.html:2,10-11,32-48`
- D-5. Todas as portas continuam exigindo `gestao_campo_liberada`. Navegador comum, parâmetro `app=1` isolado e login pessoal sem direito recebem 404. Conta de campo bloqueada recebe 404 para o usuário comum, inclusive em sessão já aberta. `app/core/views_gestao_campo.py:35-50`, `app/core/utils.py:46-82`, `app/colaboradores/mixins.py:347-365`
- D-6. GET e HEAD são os únicos métodos admitidos. Cliente autorizado com POST, PUT, PATCH, DELETE ou OPTIONS recebe 405. O portão de autorização precede a guarda de métodos. `app/core/views_gestao_campo.py:46-50,62-66,131-135`
- D-7. Usar exclusivamente `recorte_gestao_campo(request.user)` em cada abertura. Sem recorte, mostrar **“Você ainda não tem postos sob sua supervisão.”**, sem consultar ou apresentar dados funcionais globais. Superusuário conserva a exceção de entrada atual e o mesmo recorte vazio quando não possui postos. `app/colaboradores/services/estrutura.py:349-357`, `app/colaboradores/mixins.py:347-365`
- D-8. Parametrizar `montar_painel_operacional` com os IDs de postos e pessoas autorizados. Restringir `qs_colab` antes de `colaborador_ids`, carga de células e turnos; restringir alertas, escalas e `_qs_postos` nas respectivas consultas. Omitir a carga de chamados e o D4 que Meu dia não utiliza por parâmetro explícito. Os consumidores do computador mantêm os valores e o comportamento atuais dos parâmetros padrão. `app/core/services/painel_op.py:38-118,213,246-249`, `app/core/views.py:625-672`
- D-9. A cobertura continua julgada exclusivamente por `classificar_cobertura` e pelo mapeamento existente. Considerar turno noturno desde o dia anterior e previsão pela grade. Informar abaixo do número que é a cobertura operacional atual, sem o saldo completo de substituições. `app/core/services/painel_op.py:122-136,242-268`, `app/ponto/turnos.py:2359-2452`
- D-10. Exibir no alto somente **Postos totalmente descobertos**. A lista é formada pelas linhas com `cobertura == 'descoberto'`. Posto parcialmente ocupado, posto sem equipe, posto inativo e posto sem previsão atual ficam fora da lista. `app/core/services/painel_op.py:243-260`, `app/ponto/selecao_periodo.py:237-249`
- D-11. O número de postos descobertos é `len(descobertos)`. Tocá-lo abre a própria lista na página, por âncora ou seção de leitura. Cada linha abre o detalhe daquele posto. A lista completa alimenta o número, inclusive quando ultrapassa o limite de 30 postos do computador. `app/core/views.py:657-669`, `app/docs/LEIS-UI.md:12-20`
- D-12. Os outros três números do protótipo ficam ausentes do HTML, inclusive quando poderiam receber zero. Sem vagas, coberturas em andamento ou total de pendências pessoais do supervisor. `app/core/services/painel_op.py:268`, `app/chamados/services/verbos.py:25-27`, `app/docs/CORTES.md:3054-3058`
- D-13. Nos problemas atuais de presença, mostrar somente fatos classificados pelo painel. Geofence e turno aberto além do limite vêm de `status` e `tem_geofence`. Exibir pessoa, posto, fato e data/hora disponível. Cada linha abre Pessoa. Ausência de batida ou previsão isolada jamais vira falta decidida pela tela. `app/core/services/painel_op.py:149-175,192-210`
- D-14. Para chamados, montar o universo autorizado antes de formar casos. Para o titular, partir de `chamados_do_colab(titular)`; para os demais integrantes, usar os chamados das pessoas autorizadas, conforme Pessoa. Unir os dois universos sem repetir `MODULOS_INTERNOS`. `app/core/views_gestao_campo.py:141-145`, `app/chamados/services/janela_colab.py:49-54`
- D-15. A Resolver lavrada recebe o universo autorizado como parâmetro opcional. Filtrar `CasoResolverLavrado` antes de `list(...)`, `_adaptar`, catálogo, respostas e formação de contadores. Conferir a correspondência entre o chamado atual e a pessoa autorizada. Agrupar pelos postos atuais do recorte, sem expor nomes de postos antigos alheios existentes na fotografia. `app/chamados/services/resolver_lavrado.py:59-81,104-131`
- D-16. Conservar o controle de validade, versão, idade e avisos da fotografia. No caminho restrito, diante de aviso pendente, controle inválido ou inconsistência, recorrer à fonte viva autorizada já existente. Evitar a expansão global de `_reconciliar` no celular e a publicação de qualquer fotografia. Os consumidores atuais da Resolver conservam sua reconciliação e comportamento padrão. `app/chamados/services/resolver_lavrado.py:20-46,104-131`, `app/chamados/views_resolver.py:263-269`
- D-17. Parametrizar o caminho vivo de `resolver.montar_casos`/`fila`, levando o alcance de pessoas à leitura de vivos antes de formar e materializar casos. Aplicar o universo autorizado de chamados antes de `casos_de_chamado`, do cálculo de datas, das respostas, de qualquer agrupamento e limite. Preservar a autoridade do crédito e da âncora das perguntas, inclusive quando o destino é interno ou alheio. Nenhum destino oculto pode ser reinterpretado como inexistente para alterar a atribuição de uma resposta. `app/chamados/services/resolver.py:42-65,145-183`, `app/chamados/services/raiox.py:72-94,163-189`, `app/chamados/services/fio.py:98-112`
- D-18. A lista **Todos os casos, por posto** mostra os casos vivos autorizados devolvidos pela Resolver, com seu motivo público, dia do fato e pessoa correspondente. Usar a fonte de exigibilidade da tarefa para as perguntas associadas a esses casos. Omitir casos de folha paga conforme a separação existente. HE avulsa, sem chamado, fica fora desta leitura. `app/chamados/services/resolver.py:176-189`, `app/chamados/services/tarefa_do_dia.py:504-519`
- D-19. A lista **Respostas para validar** sai dos mesmos casos autorizados, selecionando o verbo `validar` e resposta efetivamente reconhecida pela Resolver. É leitura dos casos da central que esperam validação. Cada caso abre Pessoa; nenhuma resposta será validada pelo celular. `app/chamados/services/verbos.py:25-46`, `app/chamados/services/resolver.py:235-269`
- D-20. O nome de quem aparece no problema vem do cadastro da pessoa autorizada. O papel de quem age vem de `exigencia_das_perguntas`, em lote, e de `_dono_pessoa`, reaproveitado de Pessoa. Para caso residual, usar `fio_pelos_verbos` e `dono_e_acao_do_fio`. Para responsável administrativo, usar `departamento_do_chamado`. Quando o leitor não informa responsável, omitir o campo. `app/core/views_gestao_campo.py:79-82,119-128`, `app/chamados/services/tarefa_do_dia.py:504-519,1247-1252`, `app/chamados/utils.py:40-53`
- D-21. Resposta que aguarda DP aparece com o papel DP. O fato de o supervisor possuir o posto ou de o caso estar na Resolver não lhe atribui a responsabilidade individual. Nenhuma contagem “com você” será apresentada. `app/core/views_gestao_campo.py:79-82`, `app/chamados/utils.py:40-53`
- D-22. A apresentação da ausência usa somente **Ausência** ou **Falta**, quando a fonte distingue a falta decidida, e a data correspondente. O motivo público vem de `motivo_do_modulo`. A atual apresentação da Resolver pode trazer `ausencia.get_tipo_display()`, `ch.assunto`, `ch.titulo`, `frase_calculada` e `frase` com texto sensível. Nenhum desses campos livres entra no contexto de Meu dia. Também ficam excluídos documento, referência de ausência, anexo e `contexto_json`. `app/chamados/catalogo/modulos.py:204-225`, `app/chamados/services/resolver_caso.py:137-182`, `app/chamados/services/resolver_lavrado.py:77-81,137-153`
- D-23. O único dado exibido sobre o que a pessoa respondeu é **Respondeu**, acompanhado de `resposta_em`. A Resolver hoje produz `resposta_lista` e `resposta`, alimentados por `texto_resposta` e `resposta_colab`. Esses campos e os objetos de pergunta e chamado ficam fora do contexto do template. `app/chamados/services/resolver.py:221-226,235-269`
- D-24. Construir uma projeção explícita das linhas de Meu dia: IDs autorizados necessários à navegação, nome, posto autorizado, motivo público, dia, papel e instante de resposta. Nenhum objeto completo de chamado, ausência, pergunta, fotografia ou registro de mensagem será enviado ao template. `app/core/views_gestao_campo.py:85-128`, `app/chamados/services/resolver_lavrado.py:59-81`
- D-25. O interno do próprio titular fica fora das linhas, contagens das respectivas listas, respostas para validar e qualquer dado derivado de chamado. O interno de outra pessoa autorizada segue a decisão vigente de Pessoa. A atividade de batidas vem exclusivamente das marcações cruas e seus alertas. `app/core/views_gestao_campo.py:145`, `app/chamados/services/janela_colab.py:49-54`, `app/core/cell.py:7-20`
- D-26. Últimas batidas tem janela padrão de 2 horas, com escolhas de 4 e 8 horas. Reutilizar a consulta de `cell_ultimas_batidas` mediante um leitor compartilhado em `cell.py`. Para Meu dia, aplicar `colaborador_id__in` e intervalo `[agora-horas, agora]` antes da ordenação e de qualquer limite. Carregar alertas pelos IDs das batidas selecionadas. A célula do computador conserva sua consulta civil e limite de 30. `app/core/cell.py:7-20`
- D-27. Na atividade, mostrar hora local, pessoa, tipo da marcação, posto autorizado e indicação de geofence existente. Usar a lista completa da janela autorizada para sua quantidade. A marcação cruza a meia-noite quando pertence à janela de horas. Cada batida abre Pessoa. `app/core/cell.py:9-19`, `CLAUDE.md:129-145`, `app/docs/LEIS-UI.md:12-20`
- D-28. A busca utiliza `qs_colaborador(q)` restrito ao queryset autorizado antes de `[:TETO]`. Parametrizar `_posto` com IDs autorizados, aplicando-os antes de `order_by(...)[:TETO]`. Renderizar resultados com nomes e links autorizados de Pessoa e Posto. Os demais consumidores da busca mantêm suas respostas. `app/core/busca.py:116-177`
- D-29. A busca recebe exclusivamente o universo calculado pelo servidor. Seleções de posto, pessoa, origem, horas ou demais parâmetros GET não ampliam o recorte. `app/colaboradores/services/estrutura.py:349-357`, `app/core/views_gestao_campo.py:67-70,141-145`
- D-30. O painel operacional, `turnos_abertos_de`, as consultas de batidas e alertas e a busca possuem caminhos de leitura. O painel altera dicionários em memória, inclusive em `_d4_em_lote`; Meu dia dispensa essa etapa e os contadores de chamados do painel. Preservar os juízes e excluir cargas dispensáveis. `app/core/services/painel_op.py:192-213,285-307`, `app/ponto/turnos.py:2359-2452`, `app/core/cell.py:9-19`, `app/core/busca.py:116-177`
- D-31. A Resolver lavrada é leitura: `_reconciliar` pode chamar a fonte viva e `_linha` constrói instâncias em memória. A Resolver viva também lê. `creditos_perguntas` deixou a relavratura para o cron, e `exigencia_das_perguntas` declara zero escritores. Meu dia não chama os escritores de casos, avisos, chegada ou exibição. `app/chamados/services/resolver_lavrado.py:30-46,104-131`, `app/chamados/services/lista_resolver_lavrada.py:138-181,248-285`, `app/chamados/services/raiox.py:137-151`, `app/chamados/services/tarefa_do_dia.py:504-519`
- D-32. A leitura restrita dispensa a apresentação textual completa da Resolver lavrada e viva. Usar os campos seguros já identificados, evitando `apresentar` e `enriquecer_casos` somente para produzir texto. `app/chamados/services/resolver_lavrado.py:134-153`, `app/chamados/services/resolver_caso.py:395-449`
- D-33. 

[truncado em 20000 de 35234 caracteres]

## 29/12 04:12 · sessao 2cd9f881c0d9 · FOLHA-GESTAO-ETAPA-3 · construtor · origem=Code

RESUMO: verde | produto 5, teste 12 | proximo: Code conferir RED, mutante e suíte | onde: app/folha/views.py:150

- Volta do TXT conserva `modo`, `situacao`, `ordem` e `direcao`, incluindo a orientação da ordenação. `app/folha/views.py:150-152`
- Textos corrigidos em `app/folha/views_gestao.py:1`, `app/templates/core/manual.html:162-164` e `app/folha/tests/test_retrato_folha_contador.py:218-220`.

**Mutante R1:** retirar os quatro campos acrescentados em `app/folha/views.py:151`, restaurando a lista da BASE. A asserção em `app/folha/tests/test_gestao_txt.py:214` deverá falhar pela ausência desses parâmetros.

Controle de destinos inválidos preservado em `app/folha/tests/test_gestao_txt.py:485-492`.

Sintaxe Python e `git diff --check` conferidos. Diff entregue na cópia, sem commit. [nao verificado]

Execução do RED, mutante e suíte: [nao verificado]. [nao verificado]

## 29/12 04:11 · sessao 77c78e2c8224 · DATA-DIGITADA · leitura · origem=Code

RESUMO: mesma classe sim | decisao b | proximo: encerrar sem pouso e emitir aviso de uso do calendário | onde: CLAUDE.md:272-284 [nao verificado]

**1. Mesma classe**

- x_2 — “A projeção anterior pode apagar a última data digitada.” Uma resposta atrasada restaura a data anterior. `app/templates/colaboradores/partials/_fase_12x36.html:63-78`
- x_3 — “Ainda é possível gravar a data anterior à digitada.” Um pedido posterior à digitação transporta a data antiga e passa pela guarda. `app/templates/colaboradores/partials/_fase_12x36.html:23-24,63-78`
- Ambos perdem a última intenção da pessoa e permitem gravar a data anterior. Dispara o laço por arquivo e por classe. `CLAUDE.md:214-228`

**2. Impacto e origem**

- O alcance potencial é quem abre o painel de vínculo cíclico. O corte informa 0 colaboradores, 0 minutos e nenhuma competência afetada. Quantidade real de usuários afetados e gravações incorretas em produção [nao verificado].
- A origem da brecha antecede a obra. Pelo diff x_4, as setas já carregavam a data embutida, enquanto a obra acrescentou `hx-sync="this:replace"`. `app/templates/colaboradores/partials/_fase_12x36.html:3,23-24`
- Se a resposta da seta substituir o bloco, a pessoa verá **a data antiga no campo antes de Salvar**, inclusive como início e âncora quando selecionada a opção declarada. `app/colaboradores/views_fase.py:86-99`; `app/templates/colaboradores/partials/_fase_12x36.html:20,47,57`
- Na base, `change` já disparava a projeção durante a escrita, conforme x_4. A corrida específica com cancelamento pelo `hx-sync` nasceu na obra. Inspeção independente do hash base e ordem efetiva das respostas em produção [nao verificado].

**3. R1 — transportar os valores atuais**

- `hx-include` sozinho exige alterar os seletores dos filhos, inclusive o calendário compartilhado. O HTMX acrescenta os parâmetros à URL existente. `app/templates/colaboradores/partials/_fase_12x36.html:5,23-49`; `app/templates/colaboradores/partials/_calendario_fase.html:8-9`; `app/core/tests/vendor/htmx-1.9.10.min.js:1`
- Parâmetros repetidos são perigosos. O `GET.get()` do Django usa o último valor, enquanto `URLSearchParams.get()` da guarda usa o primeiro. A implementação instalada do Django [nao verificado]. `app/colaboradores/views_fase.py:86-87`; `app/templates/colaboradores/partials/_fase_12x36.html:66-69`
- `htmx:configRequest` é a alternativa mais centralizada. Permite retirar os parâmetros antigos de `detail.path` e preencher `detail.parameters` com os atuais. `app/core/tests/vendor/htmx-1.9.10.min.js:1`
- Retirar a comparação antes da troca reabre exatamente x_2. A pessoa ainda pode digitar outra data depois da saída do pedido. `app/templates/colaboradores/partials/_fase_12x36.html:69-78`

Nas sequências abaixo, N é a nova data válida, A é a anterior. Considero inicialmente selecionada a opção declarada e Salvar autorizado pela porta.

| Sequência | Resultado previsto após a resposta com R1 |
|---|---|
| Enter e seta | Campo N, declarada, início N, âncora N, grava N. `app/colaboradores/views_fase.py:86-99` |
| Seta sem Enter | Mesmo resultado, se o pedido efetivamente transportar N. `app/templates/colaboradores/partials/_fase_12x36.html:23-24` |
| Outra opção de início | Campo N, opção escolhida, início e âncora derivados dela. Grava os derivados. `app/colaboradores/views_fase.py:93-99` |
| Dia do calendário | Campo N, declarada, início e âncora N. O dia clicado deixa de determinar a âncora selecionada. `app/colaboradores/views_fase.py:62-70,93-99` |
| Troca de escala | Cíclica: campo N, declarada, grava N/N. Não cíclica: campo e opções desaparecem, início permanece no formulário, âncora volta à atual. `app/colaboradores/views_fase.py:53-58,93-99`; `app/templates/colaboradores/partials/_fase_12x36.html:101-102` |
| Data pela metade e seta | O servidor substitui a data inválida pela sugerida, podendo torná-la gravável. Exige bloquear o pedido antes da saída. `app/colaboradores/views_fase.py:30-34,86-99` |
| Resposta que falha | Campo N, início e âncora anteriores. Na opção declarada, Salvar solicita nova projeção. `app/templates/colaboradores/partials/_fase_12x36.html:72-97` |

**R2 — impedir temporariamente setas e dias**

| Sequência | Resultado previsto com R2 |
|---|---|
| Enter e seta | Primeiro clique bloqueado. Projeção concluída: N, declarada, início e âncora N. Segundo clique navega e Salvar grava N. `app/templates/colaboradores/partials/_fase_12x36.html:23-24,93-94` |
| Seta sem Enter | A saída do campo solicita projeção. Clique bloqueado até concluir. Depois, mesmo resultado anterior. `app/templates/core/_data_digitada.html:6-7` |
| Outra opção de início | Continua podendo enviar A, marcar a outra opção, devolver seus derivados e gravá-los. `app/templates/colaboradores/partials/_fase_12x36.html:34-44,91` |
| Dia do calendário | Primeiro clique bloqueado. Segundo clique envia apenas dia, mês e ano. Retorna opção mudança, data sugerida e início/âncora derivados, que serão gravados. `app/templates/colaboradores/partials/_calendario_fase.html:7-9`; `app/colaboradores/views_fase.py:86-99` |
| Troca de escala | Continua enviando sem data declarada nem modo. Na cíclica, retorna mudança e derivados. Na não cíclica, desaparece o campo declarado. `app/templates/colaboradores/partials/_fase_12x36.html:4-5,101-102`; `app/colaboradores/views_fase.py:53-58,86-99` |
| Data pela metade e seta | Clique bloqueado, campo incompleto preservado, início e âncora anteriores. Salvar bloqueado com mensagem. `app/templates/colaboradores/partials/_fase_12x36.html:90-92` |
| Resposta que falha | Campo N preservado, projeção anterior visível, navegação bloqueada enquanto N estiver pendente. Enter pode repetir a consulta. `app/templates/colaboradores/partials/_fase_12x36.html:72-81`; `app/templates/core/_data_digitada.html:6-7` |

**4. Corte.** Nenhuma das duas reduções, como formulada, fecha a classe inteira. R1 altera o comportamento da marcação de fase pelo calendário e reabre x_2. R2 deixa abertas outras portas. Enter continua impedindo submissão e o cálculo permanece na função existente. `app/templates/core/_data_digitada.html:1`; `app/colaboradores/views_fase.py:93-110`

**5. Teto e prova.** Contagem pelo diff fornecido, x_4 e x_5.

- Produto atual: 60 inserções, 8 exclusões. Encerrando sem pouso: 0/60 inserções e 0 exclusões entregues. [nao verificado]
- Teste atual: 120 inserções. Encerrando sem pouso: 0/120 entregues. [nao verificado]
- Para uma eventual redução comprovada, seria necessário ampliar `atrasada`, `calendario`, `incompleta` e testar rádio e troca de escala nas duas cascas. Defeitos a plantar: URL velha, descarte da guarda, substituição de data incompleta e projeção anterior autorizando POST. `app/colaboradores/tests/test_smoke_data_digitada.py:56-83,92-119`
- Terceira redução que feche todos esses casos dentro do teto [nao verificado].

**6. DECIDIDO PELA LEI ENTRADA-DE-OBRA (2), (3) e (5): encerrar | contestável.** O impacto informado está abaixo do limite, existe saída operacional e nenhuma redução integral dentro do teto foi demonstrada. `CLAUDE.md:250-252,268-289`

**Aviso operacional:** selecionar a escala e a opção de início declarado, escolher a data pelo calendário nativo do campo, aguardar a projeção, conferir a data exibida e o início do turno, então Salvar. A porta existente grava início e âncora projetados. `app/templates/colaboradores/partials/_fase_12x36.html:43-49,57`; `app/colaboradores/services/vinculo.py:98-102,328-330`. Confirmação em produção [nao verificado].

**7.** Dispensado pela decisão b. `CLAUDE.md:272-284`

## 29/12 04:11 · sessao be4a115d6768 · ESMERIL-V2 · leitura · origem=Code

RESUMO: achado | altas 5, médias 7, baixas 10, fora do teto 0 | proximo: eixo 4, front e JS | onde: app/api/login_helpers.py:108

**ESMERIL-V2 — Eixo 3 de 8 — Dependências**

Leitura autorizada pelo item (2) do corte em `app/docs/CORTES.md:3662`. As versões instaladas e respectivas correções abaixo vêm exclusivamente do anexo x_3.

## Achados

| Nº | Gravidade | Arquivo:linha | O que é | O que se ganha | Dona |
|---:|---|---|---|---|---|
| 1 | Alta | `app/api/login_helpers.py:108-118` | **DRF 3.17.1 → 3.18.2.** O login público recebe `request.data`, expondo a leitura de JSON, os cabeçalhos de tipo de conteúdo e a negociação do Accept. O percurso interno de exploração [nao verificado]. | Corrigir consumo excessivo de CPU, escolha indevida de codec e contorno do limite de memória descritos em x_3. | sem dona |
| 2 | Alta | `app/api/credencial.py:228-240`, `app/core/middleware.py:187-199` | **PyJWT 2.14.0 → 2.15.0.** Dois caminhos decodificam tokens externos com `verify_signature=False`. Há captura de exceções, portanto o efeito efetivo de indisponibilidade [nao verificado]. | Corrigir a leitura vulnerável anterior à verificação da assinatura. | sem dona |
| 3 | Alta | `app/api/views.py:215-225`, `app/core/busca.py:139-196` | **Django core 5.2.14 → 5.2.20.** O login recebe cabeçalhos externos e as buscas administrativas recebem texto usado em `contains`/`icontains`, incluindo potencialmente `%`, relevante ao CVE-2026-132092. Injeção efetiva no PostgreSQL [nao verificado]. | Proteger o processamento de pedidos e corrigir as falhas do ORM. | sem dona |
| 4 | Alta | `app/ponto/views.py:1984-2006`, `app/chamados/push_utils.py:40-47`, `app/chamados/glpi_client.py:61-114` | **urllib3 2.7.0 → 2.8.0.** GLPI consome respostas HTTP externas e o colaborador pode fornecer o endpoint de Web Push. O transporte transitivo do Web Push pela urllib3 [nao verificado]. | Corrigir consumo descontrolado de memória, travamento de respostas comprimidas e configuração TLS de proxy. | sem dona |
| 5 | Alta | `mensageria/nucleo/whatsapp.py:55`, `mensageria/nucleo/ia.py:81`, `app/chamados/fcm_utils.py:88` | **certifi 2026.7.22 → 2026.10.18**, nos dois contêineres. As chamadas HTTPS externas ficam potencialmente expostas à cadeia certificadora comprometida indicada em x_3. Uso efetivo dessa cadeia [nao verificado]. | Retirar a confiança nos certificados afetados. | sem dona |
| 6 | Média | `app/holerite/motor.py:87-98,126-143` | **pdfminer-six 20250506 → 20251230.** O PDF fornecido pelo DP chega à extração de texto via pdfplumber, expondo o parser ao arquivo externo. A implementação transitiva instalada [nao verificado]. | Corrigir execução de código por PDF malformado e desserialização insegura de CMap. | sem dona |
| 7 | Média | `app/holerite/motor.py:48-53,87-98`, `app/holerite/views.py:1719-1736` | **pypdf 6.14.2 → 7.2.0.** O PDF fornecido pelo DP é aberto, tem páginas percorridas e objetos clonados, sem limite explícito de arquivo ou validação de tipo anterior ao parser nesse caminho. | Reduzir travamentos e consumo excessivo de memória e CPU. | sem dona |
| 8 | Média | `mensageria/requirements.txt:1`, `mensageria/nucleo/views.py:83-96,121-136` | **Django mensageria 5.1.15 → 5.2.19.** Há processamento de pedidos HTTP, mas o core encaminha Content-Type fixo (`app/core/views_ia.py:37-46`). Acesso direto externo [nao verificado]. | Corrigir as falhas de processamento de cabeçalhos e demais componentes listadas em x_3. | sem dona |
| 9 | Média | `mensageria/requirements.txt:1-5` | Cinco dependências sem versão exata. Django, psycopg e Gunicorn usam curingas; httpx e anthropic estão inteiramente soltos. | Evitar mudanças silenciosas de comportamento numa reconstrução. | sem dona |
| 10 | Média | `app/requirements.txt:12-50`, `app/core/views_ia.py:17,42-47` | Dependências transitivas sem congelamento completo, inclusive **httpx**, importado diretamente pelo core sem declaração própria. | Tornar a reconstrução previsível e garantir a presença do cliente HTTP. | sem dona |
| 11 | Média | `app/Dockerfile:1,30-38`, `mensageria/Dockerfile:1-4` | Imagens-base `python:3.13-slim` e `python:3.12-slim` sem digest fixo. O core também instala pacotes apt sem versões exatas. | Reproduzir a imagem e identificar quais componentes mudaram em cada rebuild. | sem dona |
| 12 | Média | `app/templates/colaboradores/posto_form.html:5` | Google Maps carregado pelo canal `weekly`, sujeito a mudanças de versão independentes do código da casa. | Preservar a compatibilidade do cadastro de postos entre atualizações. | sem dona |
| 13 | Baixa | `app/requirements.txt:20,27`, `app/holerite/comprovante.py:93-96,127` | **Pillow 11.0.0 → 13.0.0.** O uso encontrado gera PNG de QR e mantém campos de imagem. A abertura de fotos externas pelo Pillow [nao verificado]. O CVE-2026-137940 permanece sem correção em x_3. | Reduzir a superfície de decodificadores vulneráveis e preservar a geração de QR. | sem dona |
| 14 | Baixa | `app/core/crypto_fields.py:5-24`, `app/api/views.py:180-193` | **cryptography 49.0.0 → 50.0.0.** A casa usa Fernet, HKDF e verificação de assinaturas. A operação vulnerável de descriptografia PKCS#7 [nao verificado]. | Retirar a falha indicada em x_3 preservando a criptografia e validação existentes. | sem dona |
| 15 | Baixa | `app/requirements.txt:12-50`, `app/core/views_ia.py:37-47` | **aiohttp 3.14.3 → 3.14.4.** Os clientes HTTP encontrados são síncronos. Uso transitivo das partes vulneráveis [nao verificado]. | Reduzir exposição a falhas de cookies, parsers, multipart, WebSocket e alocação. | sem dona |
| 16 | Baixa | `app/requirements.txt:12-50` | **msgpack 1.2.2 → 1.2.3.** Uso de decodificação com `strict_map_key` [nao verificado]. | Corrigir vazamento de memória da extensão instalada. | sem dona |
| 17 | Baixa | `app/requirements.txt:12-50` | **multidict 6.8.0 → 6.9.1.** Uso das operações vulneráveis de união e subtração [nao verificado]. | Corrigir vazamento de referências. | sem dona |
| 18 | Baixa | `app/requirements.txt:30`, `app/config/settings/saas.py:117` | **opentelemetry-api 1.44.0 → 1.45.2.** Sentry está desativado e o uso direto de `traceparent`/`tracestate` [nao verificado]. | Corrigir o processamento de cabeçalhos de rastreamento. | sem dona |
| 19 | Baixa | `app/chamados/fcm_utils.py:11-16`, `app/api/views.py:180-193` | **pyasn1 0.6.4 → 0.6.5.** A credencial Firebase é interna e as assinaturas externas usam cryptography. Decodificação vulnerável pelo pyasn1 [nao verificado]. | Corrigir consumo quadrático de CPU. | sem dona |
| 20 | Baixa | `app/requirements.txt:13`, `mensageria/requirements.txt:1` | **sqlparse 0.6.0 core e 0.5.5 mensageria → 0.6.1.** Importação direta e formatação de SQL externo para Python ou PHP [nao verificado]. | Corrigir os parsers e geradores vulneráveis das duas imagens. | sem dona |
| 21 | Baixa | `app/requirements.txt:30`, `mensageria/requirements.txt:5`, `mensageria/nucleo/ia.py:79-99` | **sentry-sdk** e **anthropic** são solicitados pelos requisitos sem importação localizada. Sentry está desativado deliberadamente e a API Anthropic é chamada pelo httpx. | Reduzir dependências desnecessárias e sua superfície transitiva. | sem dona |
| 22 | Baixa | `app/config/crons.py:326,843`, `app/requirements.txt:1-11` | Existe cuidado documentado com versões exatas, mas a busca por verificação recorrente de CVEs em crons, vigias, selos e leis não encontrou instrumento específico. Controle externo [nao verificado]. | Detectar automaticamente novas falhas entre reconstruções. | sem dona |

A classificação baixa dos pacotes transitivos é provisória quanto ao uso de suas implementações instaladas, que não vieram na cópia [nao verificado].

### Verificação dos caminhos de maior interesse

| Entrada | Caminho efetivamente encontrado |
|---|---|
| Foto de batida | Os bytes recebidos são gravados diretamente em `app/ponto/registro_batida.py:460-476`, `app/api/views.py:843-853` e `app/api/views_core.py:818-828`. |
| Foto de onboarding | Limite de 1.000 a 5.000.000 bytes depois da decodificação base64. A extensão deriva do cabeçalho declarado em `app/core/views.py:1063-1073`. |
| Atestado e documento | Verificação dos primeiros 12 bytes para normalização do nome. Tipos desconhecidos são preservados em `app/ponto/services/ausencia.py:885-924`. Entrega por `FileResponse` ou ZIP dos originais em `app/ponto/views.py:2142-2151` e `app/ponto/services/atestados_lote.py:157-158`. |
| PDF de holerites | Permissão `editar_folha`, recebimento do arquivo e encaminhamento ao processamento em `app/holerite/views.py:1678-1681,1719-1736`. Leitura integral no job em `app/holerite/management/commands/processar_lote_holerite.py:88-94`. |
| Busca Django | A busca central administrativa recebe `q` em `app/core/views.py:92-108` e monta consultas em `app/core/busca.py:139-196`. Filtros de período transformam os parâmetros em inteiros e datas em `app/core/sanitiza.py:14-35` e `app/ponto/janelas.py:66-69`. |
| DRF e tamanho | O código registra o limite Django de 2.621.440 bytes, referente aos campos que não são arquivos, em `app/api/views.py:1704-1735`. Proteção efetiva contra o contorno descrito em x_3 [nao verificado]. |

### Selos e vigias existentes, considerados antes dos achados

| Área | Cuidado localizado |
|---|---|
| Autenticação | Selos de token inválido, semântica do 401 e integridade do corpo em `app/api/tests/test_401_diz_qual.py:51`, `app/core/tests/test_401_com_dono.py:89` e `app/api/tests/test_corpo_chegou_inteiro.py:39-81`. |
| Busca | Selos funcionais em `app/core/tests/test_contract_busca.py:66-86,119-122`. Proteção específica contra o CVE-2026-132092 [nao verificado]. |
| PDF | Selo de dependência e parser real em `app/holerite/tests/test_selo_c1_parser_vivo.py:52-83`. Vigia do processo de lote em `app/holerite/views.py:1603-1621`. Prazo máximo de execução do parser [nao verificado]. |
| Imagem | Admin de leitura coberto em `app/core/tests/test_admin_so_leitura.py:108-109,127-129`. Conteúdo dos anexos coberto em `app/ponto/tests/test_tipo_real_documento.py:7-19`. |
| Rede | Selos funcionais de GLPI e push em `app/chamados/tests/test_glpi_offline.py:82-95` e `app/chamados/tests/test_push_fcm.py:159-207`. Bloqueio de rede nos testes da mensageria em `mensageria/nucleo/tests/test_sem_rede.py:17-45`. |
| Reconstrução | Histórico do BUG 129 em `app/requirements.txt:1-11`, selo do tblib em `app/core/tests/test_contract_tblib_no_paralelo.py:35-42` e selo do pdfplumber em `app/holerite/tests/test_selo_c1_parser_vivo.py:60-83`. |

### Diferenças entre solicitado e instalado

- As versões declaradas de Django, DRF, Pillow, pypdf, cryptography e urllib3 no core coincidem com x_3 (`app/requirements.txt:13-33`).
- Na mensageria, Django 5.1.15 satisfaz o curinga declarado. A correção 5.2.19 exige alterar a série solicitada (`mensageria/requirements.txt:1`).
- Os demais pacotes vulneráveis de x_3 são dependências sem declaração direta nos dois requisitos lidos (`app/requirements.txt:12-50`, `mensageria/requirements.txt:1-5`).

### Riscos de atualização

| Dependência | Acoplamento encontrado |
|---|---|
| Django, DRF e PyJWT | `JWTComCredencial` herda de `JWTAuthentication` e modifica a semântica dos erros. O refresh herda de `TokenRefreshView`. `app/api/credencial.py:177-256`, `app/api/views.py:79-141`. |
| Django e DRF | O código acessa atributos internos do pedido, como `_stream`, `_request` e `_read_started`. `app/api/corpo_recebido.py:45-77`. |
| Django | Herança de `TenantMixin`, configuração de backend e middleware multi-tenant. `app/tenants/models.py:14`, `app/config/settings/saas.py:68-93`. |
| pypdf e pdfminer | Leitura, fatiamento, escrita de páginas e extração pelo pdfplumber fixado em 0.11.7. `app/holerite/motor.py:48-53,87-98`, `app/requirements.txt:22`. |
| Pillow | Geração de QR em PNG e campos de imagem. `app/holerite/comprovante.py:93-96,127`, `app/colaboradores/models.py:355`. |
| cryptography | Campos criptografados próprios e verificação de assinaturas. `app/core/crypto_fields.py:32-68`, `app/api/views.py:180-193`. |
| httpx | O runner remenda os métodos dos transportes síncrono e assíncrono. `mensageria/nucleo/runner.py:49-55`. |
| urllib3 e certifi | Preservar comportamento de indisponibilidade do GLPI e tratamento das respostas de Web Push. `app/chamados/tests/test_glpi_offline.py:82-95`, `app/chamados/tests/test_push_fcm.py:152-175`. |

A compatibilidade das novas versões com o grafo completo de dependências [nao verificado].

### Bibliotecas de tela

| Biblioteca | Versão | Quem carrega | Falhas conhecidas |
|---|---|---|---|
| Leaflet local | 1.9.4 | `app/templates/ponto/bater_ponto_v2.html:6,136` | [nao verificado] |
| Leaflet CDN | 1.9.4 | `app/templates/chamados/fio_colaborador.html:303-304` | [nao verificado] |
| PDF.js e worker locais | 3.11.174 | `app/templates/holerite/ver.html:62,115,176` | [nao verificado] |
| HTMX CDN | 1.9.10 | `app/templates/base.html:19`, `app/templates/base_app.html:19` | [nao verificado] |
| HTMX guardado para testes | 1.9.10 | `app/core/tests/test_smoke_chromium.py:59,105-107` | [nao verificado] |
| Chart.js CDN | 4.4.0 | `app/templates/inteligencia/index.html:252` | [nao verificado] |
| Google Maps | Canal semanal; versão exata [nao verificado] | `app/templates/colaboradores/posto_form.html:5` | [nao verificado] |

As versões locais foram identificadas em `app/static/leaflet/leaflet.js:2`, `app/static/pdfjs/pdf.min.js:22`, `app/static/pdfjs/pdf.worker.min.js:22` e `app/core/tests/vendor/htmx-1.9.10.min.js:1`.

O visualizador possui selo que exige o worker local (`app/holerite/tests/test_selo_ver_visualizador.py:116-122`). O anexo x_3 não contém levantamento de falhas das bibliotecas JavaScript.

### Obras relacionadas consultadas

| Obra | Escopo encontrado |
|---|---|
| `O152` — `app/docs/BACKLOG.md:1624` | Unificação da busca. |
| `BUG-APP-SESSAO-401` — `app/docs/BACKLOG.md:1320` | Semântica da autenticação e do 401. |
| `O19` — `app/docs/BACKLOG.md:1496` | Envio de ausência e comunicação dos erros. |
| `UI-ANEXO-AUSENCIA` — `app/docs/BACKLOG.md:1321` | Exibição do anexo conforme conteúdo. |
| `HJ-058` — `app/docs/BACKLOG.md:3511` | Tratamento de HEIC. |

Atribuição específica da atualização das dependências vulneráveis a essas obras [nao verificado]. Por isso constam como `sem dona`.

## PARA ADR

- **Imagem compartilhada por execução e testes.** Coverage, Hypothesis, Ruff, Vulture, mypy, django-stubs, freezegun e tblib integram os requisitos; Chromium e Node integram a imagem que inicia Gunicorn. A decisão tem motivação documentada de manter os instrumentos de verificação disponíveis (`app/requirements.txt:12-50`, `app/Dockerfile:10-44`).
- **Distribuição local ou CDN.** PDF.js e parte do Leaflet são locais, enquanto HTMX e Chart.js dependem de CDN. Os smokes substituem o HTMX externo por cópia local para executar sem rede (`app/core/tests/test_smoke_chromium.py:28-37,105-107`).
- **Desativação do Sentry.** A decisão de manter captura própria de erros está explicitamente registrada em `app/config/settings/saas.py:117` e `app/config/settings/prod.py:52`.

## NÃO LIDO

- `docker-compose.yml` — ausente da cópia disponibilizada.
- Implementações e metadados dos pacotes instalados — indisponíveis na cópia e no anexo x_3.
- Limites efetivos de upload impostos pela infraestrutura de produção — indisponíveis no dado fornecido.
- Corpo integral dos arquivos JavaScript minificados, source map e recursos binários — leitura limitada aos identificadores de versão e consumidores.
- Histórico de CVEs das bibliotecas JavaScript e pacotes apt — ausente do x_3.
- Compatibilidade efetiva das versões corrigidas e reprodução das vulnerabilidades — nenhuma execução ou instalação autorizada neste eixo.

Nenhum arquivo criado, editado ou apagado.

## 29/12 04:10 · sessao f452e7f790b7 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | commit 28c6384d670120cdd92695badbd01a23172be647 | proximo: suíte e leitura final | onde: app/static/js/contas-setores.js:2-3

1. **Bloqueio de x_1 fechado.** Qualquer POST em curso no formulário presente na página ou gaveta impede outra confirmação e exibe o aviso. `app/static/js/contas-setores.js:1-6`

2. Todos os formulários de gravação estão contemplados, inclusive o de arraste. `app/templates/core/config/_contas_setores_conta.html:25-27`, `_contas_setores_modulo.html:14-16`, `_contas_setores_setores.html:4-22`

3. **Fila 1 — dono: Tela/T2.** Confirmar Cobrir, manter sua resposta pendente e enviar Praças ainda descarta silenciosamente o segundo pedido. Essa lacuna já existia em x_1 e também alcança Trocar pessoa. O pedido descartado não chega ao escritor. `app/static/js/contas-setores.js:2-3`, `app/colaboradores/services/contas_setores.py:235-246`, `app/templates/core/config/_contas_setores_conta.html:25-27`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`

4. Busca de pessoa e filtro permanecem livres, pois são GET e escapam ao seletor de gravação. `app/templates/core/config/_contas_setores_conta.html:24`, `app/templates/core/config/contas_setores.html:48-52,95-99`

5. **Teste correto.** No código antigo, Cobrir abriria o modal durante a gravação de Praças e falharia na asserção da linha 333. As conferências anteriores foram preservadas e a sequência esperada ganhou o POST de Praças. `app/core/tests/test_smoke_contas_setores.py:331-339,459-473`

6. Placar das três mutações indisponível na cópia. Resultado da prova executada [nao verificado].

## 29/12 04:10 · sessao 9218289148d0 · ESCALA-BOTAO-ADMIN · leitura · origem=Code

RESUMO: pronto | produto 190 de 200, teste 210 de 220 | perguntas de lei: 0 | onde: app/docs/CORTES.md:3638-3651

- O corte está registrado, com autorização literal do juiz novo. A ressalva da escala trocada já consta no BACKLOG. app/docs/CORTES.md:3643; app/docs/BACKLOG.md:2953.
- A medida fornecida passou pelo portão: 94 acesos, col592 com 40/40 dias divergentes, col219 com 1/26. app/docs/BACKLOG.md:2953; x_4_saida_da_medida.txt:3-6.
- A ficha tem serviço compartilhado com outros leitores. A conta nova deve ficar fora dele. app/colaboradores/services/ficha.py:99,267-283.
- O calendário administrativo já tem uma carga de turnos, navegação mensal e identificação da gaveta. app/colaboradores/services/calendario.py:365,429; app/colaboradores/views.py:2280; app/templates/colaboradores/calendario_partial.html:45.
- O espelho do colaborador, o PDF e o aplicativo têm portas próprias. app/ponto/views.py:213; app/relatorios/pdf_espelho.py:812; app/api/views.py:1346.
- Turnos, células, feriados e distância circular dos horários já têm leitores disponíveis. app/ponto/turnos.py:3351-3387; app/core/feriados.py:135; app/escala/regua_defesa.py:393.
- A Resolver já abre uma gaveta sem caso. Falta o endereço que abre a página com essa gaveta automaticamente. app/chamados/tests/test_resolver.py:569; app/chamados/views_resolver.py:355.
- A gaveta atual busca a pessoa pelo PK. O recorte dos casos é aplicado depois. Falta proteger o endereço novo pelo recorte da pessoa. app/chamados/views_resolver.py:335; app/chamados/services/resolver.py:288-322.
- Aplicar, Vincular e Folgas têm portas existentes. app/escala/views.py:817; app/colaboradores/views.py:490; app/escala/services/cadastro_realidade.py:970-1013.
- Cabe em uma chamada, reaproveitando essas portas. A distribuição de linhas é estimativa de construção. [nao verificado]

=== PEDIDO

PAPEL: construir

OBRA: ESCALA-BOTAO-ADMIN. Botão roxo ADMIN no Espelho e quadro da escala na gaveta da Resolver. app/docs/CORTES.md:3638-3651.

APETITE: 32 minutos. Teto de 200 linhas acrescentadas de produto e 220 de teste. Planejamento: 190 de produto (65 conta e registro, 40 botão, 30 endereço, 55 quadro) e 210 de teste (90 conta, 85 portas, 35 navegador). Duas voltas depois da primeira leitura do verificador. app/docs/CORTES.md:3646. Estimativa de linhas [nao verificado].

BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

x_1 manda. Cumpra as observações de x_2. A função reproduz a regra de x_3, medida em x_4. app/docs/CORTES.md:3642-3645.

CASO-DE-ORIGEM: col592, comp 12, cadastro 14:40–23:00, marcas próximas de 08:00–16:20, botão aceso. Escala nova reinicia a contagem. Controle col219 apagado. app/docs/CORTES.md:3641-3645.

ARQUIVOS:

- `app/escala/services/escala_descreve.py`
- `app/core/juizes.py`
- `app/docs/MAPA-JUIZES.md`
- `app/colaboradores/views.py`
- `app/templates/colaboradores/calendario_partial.html`
- `app/chamados/urls.py`
- `app/chamados/views_resolver.py`
- `app/templates/chamados/resolver.html`
- `app/templates/chamados/partials/_resolver_pessoa.html`
- `app/escala/tests/test_escala_descreve.py`
- `app/chamados/tests/test_escala_botao_admin.py`
- `app/core/tests/test_smoke_escala_botao_admin.py`

leitores:

- Turnos, células e vínculos da janela. app/ponto/turnos.py:3318-3387.
- Feriados da pessoa e distância dos marcos. app/core/feriados.py:135; app/escala/regua_defesa.py:393.
- Calendário administrativo, inclusive ficha, detalhe e gaveta. app/colaboradores/views.py:2244-2300; app/templates/colaboradores/partials/painel_colaborador.html:186; app/templates/colaboradores/detalhe.html:215; app/templates/chamados/partials/_resolver_pessoa.html:160.
- Lavra das sugestões e das assinaturas do Cadastro x Realidade. app/ponto/services/esmeril_espelho.py:405; app/escala/services/cadastro_realidade.py:970-1013.
- Permissões e recorte do usuário autenticado. app/chamados/views_resolver.py:40; app/colaboradores/mixins.py:238,322.
- Lista, contadores e próximo caso da Resolver. app/chamados/services/resolver.py:288-322,389.

escritores:

- A obra acrescenta somente leituras e apresentação. app/docs/CORTES.md:3638,3650.
- As alterações de escala continuam pela porta existente, `executar_vinculo`. app/colaboradores/services/vinculo.py:206; app/escala/regua_defesa.py:283.
- Aplicar continua pelo POST existente. Folgas continua pelas portas do Plano de Folgas. app/escala/views.py:817-846; app/escala/views_plano_folgas.py:28-40.

decisoes:

- D-1. Criar uma única função `escala_descreve_a_pessoa(colab, hoje)` em `escala/services/escala_descreve.py`. Devolver denominador `n`, numerador `ruim`, início da janela, `aceso` e os horários do quadro. Seus dois leitores de produto serão o fragmento do botão e o quadro da gaveta. app/docs/CORTES.md:3643; app/ponto/turnos.py:3351-3387.
- D-2. Pessoa ativa com escala `ativa=True`. Havendo várias, escolher a de maior PK, inclusive quando as datas de início diferirem, conforme x_3. Excluir escala sem tipo e tipo intermitente. A célula continua determinando o previsto de cada dia. app/docs/CORTES.md:3643; app/escala/alimentacao.py:107.
- D-3. `ini0 = hoje - timedelta(days=56)`, `fim = hoje - timedelta(days=1)`, `ini = max(ini0, e.data_inicio)`. Janela inclusiva. Se `ini > fim`, zero dias elegíveis. O mês exibido no Espelho não altera a janela. app/docs/CORTES.md:3643; app/ponto/turnos.py:3351.
- D-4. Carregar `CargaDaJanela([colab], ini0, fim)` conforme x_3. Agrupar turnos completos por `data_turno`. Um dia com dois turnos conta uma vez, pela menor entrada e maior saída em timestamp. Turno noturno pertence ao `data_turno` fornecido pelo juiz, mesmo quando a saída cai amanhã. app/ponto/turnos.py:3318-3387.
- D-5. Perguntar pelos feriados com `celulas=cels, vinculos=carga.vinculos_de(colab.pk)`. Excluir dia sem célula, `not cel.trabalha`, sem `dna.marcos.hi/hf` ou feriado. Dia de folga trabalhada fica fora mesmo com marcas completas. app/core/feriados.py:135-166; app/docs/CORTES.md:3643.
- D-6. Converter os marcos previstos em horas e as marcas reais para hora local. `ruim` cresce uma vez se `distancia_do_marco(...) > 60` em qualquer ponta. Preservar segundos na comparação. `aceso = n >= 8 and ruim / n > .20`. app/escala/regua_defesa.py:393-436; app/docs/CORTES.md:3643.
- D-7. O quadro mostra o par previsto mais frequente nas células elegíveis, rotulado **Cadastro (horário previsto mais frequente)**. Mostra também o par observado mais frequente de primeira entrada e última saída, em HH:MM. Contar pares inteiros entre todos os dias elegíveis. Em empate, escolher o menor par lexicográfico. Exibir `ruim` de `n` dias. Decisão de apresentação baseada em app/ponto/turnos.py:3351-3387 e app/docs/CORTES.md:3644.
- D-8. Registrar o juiz na família `escala`, antes do fechamento do dicionário em app/core/juizes.py:1344. Pergunta `o horario da escala vigente descreve os dias da pessoa?`, resposta `escala/services/escala_descreve.py::escala_descreve_a_pessoa`. Atualizar o mapa e seus totais. A autorização está escrita em app/docs/CORTES.md:3643; app/docs/MAPA-JUIZES.md:65-72,193-202; bin/tests/test_mapa_juizes.sh:2.
- D-9. Extrair da `_exige_acesso` o predicado compartilhado `pode_abrir_resolver(user)`, preservando `_is_gestor(user) and tem_acao(user, 'ver_saude_sistema')`. A própria `_exige_acesso` passa a usá-lo. app/chamados/views_resolver.py:40-43; app/chamados/views.py:47-50; app/colaboradores/mixins.py:322-334.
- D-10. Em `calendario_ponto`, oferecer o carregador somente para `not ctx['na_gaveta'] and pode_abrir_resolver(request.user)`. O fragmento repete a autorização e verifica a pessoa no recorte. O template recebe a URL somente quando permitido. app/colaboradores/views.py:2244-2300.
- D-11. Colocar o carregador vazio na linha das setas. Sua resposta contém uma âncora pequena, roxa, com o texto literal `ADMIN` exclusivamente quando `aceso`. Sem resultado, resposta vazia. app/templates/colaboradores/calendario_partial.html:45-67.
- D-12. Manter a conta fora da abertura inicial. Criar GET `chamados:resolver_escala_admin`, em `resolver/<int:colaborador_id>/escala-admin/`, com `login_required`, `require_GET` e `never_cache`. A mediana de 1,8 ms e o máximo de 2.939,8 ms fornecidos justificam essa escolha. app/chamados/urls.py:31-32; app/chamados/views_resolver.py:328; app/docs/CORTES.md:3645. Tempo reproduzido nesta cópia [nao verificado].
- D-13. Orçamento de consultas: zero consultas da janela nova na abertura do Espelho, até uma consulta fixa adicional da trava, até oito SELECTs da função isolada e teto de 20 para o GET completo do fragmento com autenticação e recorte. Manter o teto existente de 55 do calendário. Testar 8 e 56 dias sem crescimento do número de consultas da conta. app/ponto/turnos.py:3318-3387; app/core/feriados.py:135; app/core/tests/test_selo_performance.py:260,439-443. Quantidades novas são tetos propostos [nao verificado].
- D-14. Carregador HTMX com `hx-trigger="load"`, `hx-target="this"`, `hx-swap="outerHTML"`, `hx-include="unset"`, `hx-select="unset"` e `hx-sync="unset"`. A pessoa está no path. A âncora retornada tem `href` normal e `hx-boost="false"`. O pedido deve sobreviver a um formulário ancestral com `hx-include` apontando para elemento inexistente. app/templates/colaboradores/calendario_partial.html:46-64; app/templates/core/_drawer_generico.html:40.
- D-15. O espelho próprio do colaborador, PDF e aplicativo seguem por suas portas atuais, sem contexto do botão. Na gaveta da Resolver, o `na_gaveta=1` exclui inclusive o carregador. app/ponto/views.py:213; app/relatorios/pdf_espelho.py:812; app/api/views.py:1346; app/chamados/views_resolver.py:377.
- D-16. Falha de leitura da conta resulta em ausência de botão, registrada pelo logger da aplicação. O calendário já entregue continua utilizável. Testar exceção proveniente de `CargaDaJanela`. app/docs/CORTES.md:3645; app/ponto/turnos.py:3318.
- D-17. O endereço do botão será `/chamados/resolver/?pessoa=<pk>`. Depois de `_exige_acesso`, validar o PK e consultar `get_object_or_404(get_colaboradores_visiveis(request.user).filter(empresa__in=empresas_visiveis()), pk=pk)`. PK inexistente, malformado ou fora do recorte recebe 404. app/chamados/views_resolver.py:255,335; app/colaboradores/mixins.py:238-263; app/colaboradores/queries.py:78.
- D-18. A página passa a URL autorizada para o template. Em `DOMContentLoaded`, abrir diretamente `abrirDrawer` com a rota `resolver_pessoa`, acrescentando `escala_admin=1`. O GET parcial revalida o mesmo recorte antes da conta. A abertura independe de existir uma linha na fila. app/templates/chamados/resolver.html:114; app/templates/core/_drawer_generico.html:13-44; app/templates/chamados/partials/_js_resolver.html:311-326.
- D-19. Calcular o quadro no GET da gaveta sinalizado por esse endereço. Preservar o sinal nas releituras dessa gaveta em seus próprios endereços, fora do token `busca`. Se a conta apagou entre clique e abertura, entregar a gaveta normal, sem quadro. app/chamados/views_resolver.py:328-394; app/templates/chamados/partials/_resolver_pessoa.html:4-5.
- D-20. Inserir o quadro no alto da gaveta, antes da lista interna. Texto: «A escala cadastrada não descreve os horários observados em X de Y dias». Sem identidade de caso ou número de chamado no quadro. app/templates/chamados/partials/_resolver_pessoa.html:18-19; app/docs/CORTES.md:3644.
- D-21. Ler `ler_lavra`, `_vinculos([pk], hoje)`, `proposta`, `por_colab` e `ciclos_dos_destinos` da mesma forma que `aplicar_proposta_da_lista`. O quadro consome esses predicados sem executar propositor ou recalcular termômetro. app/escala/views.py:834-839; app/escala/services/cadastro_realidade.py:914,980-1013.
- D-22. **Aplicar** sai somente quando `botao_da_proposta(...) == 'aplicar' and _is_gestor(user) and not recortado_por_posto(user)`, dentro da empresa autorizada. Form POST com CSRF para `escala:aplicar_proposta_da_lista`, sem destino fornecido pelo cliente. Preservar o redirecionamento atual. A porta atual usa essas permissões. app/escala/views.py:830-846; app/escala/urls.py:19.
- D-23. **Vincular** sai quando o predicado da proposta difere de `'aplicar'` e há tanto `editar_cadastro` quanto `editar_escalas`. Usa `TELA_VINCULO` com a busca existente da pessoa. app/escala/services/cadastro_realidade.py:13,921,1165; app/colaboradores/views.py:38-41,490-503.
- D-24. **Folgas** sai adicionalmente quando `folga_trabalhada_no_6x1(v, sig)` e `tem_acao(user, 'ver_escalas')`, com o vínculo acessível pelas regras do Plano de Folgas. Usar `acao` para a URL de A2/A8. As alterações continuam exigindo `editar_escalas` na porta. app/escala/services/cadastro_realidade.py:867-872,970-977; app/escala/views_plano_folgas.py:28-60.
- D-25. O quadro fica em chave própria do contexto. Casos, linhas, pílulas, total de pessoas, contados, próximo e paginação continuam saindo das funções atuais. Nenhuma linha artificial na fila. app/chamados/views_resolver.py:269-322,380-386; app/chamados/services/resolver.py:389.
- D-26. Não guardar o resultado em cache. A próxima abertura ou releitura após troca de escala consulta novamente a vigência, conta desde o novo início e apaga enquanto não satisfizer os limiares. app/docs/CORTES.md:3643.

RED:

Os mutantes abaixo apontam o sítio exato da árvore que dá origem à linha nova e a troca literal a plantar. As numerações das linhas acrescentadas serão registradas no r.md após o diff. [nao verificado]

| Caso | Resposta exigida pela regra | Defeito literal a plantar |
|---|---|---|
| R1 | 7 dias, todos ruins: apagado | `n >= 8` → `n >= 1`. app/docs/CORTES.md:3643 |
| R2 | 2/10 ruins: apagado. 3/10: aceso | `ruim / n > .20` → `ruim / n >= .20`. app/docs/CORTES.md:3643 |
| R3 | Desvio de 60 min: fora de `ruim`. Desvio de 61 min: dentro | `> 60` → `>= 60`, nas duas pontas. app/escala/regua_defesa.py:393 |
| R4 | 8 dias bons e 3 folgas trabalhadas divergentes: 8/0, apagado | Retirar `or not cel.trabalha` do filtro. app/ponto/turnos.py:3351 |
| R5 | 8 dias bons e 3 feriados divergentes: 8/0, apagado | Retirar `or d in feriados` do filtro. app/core/feriados.py:135 |
| R6 | Escala anterior acesa, nova iniciada ontem: apagado; 8 novos dias ruins: aceso | `ini = max(ini0, e.data_inicio)` → `ini = ini0`. app/docs/CORTES.md:3643 |
| R7 | Intermitente com marcas divergentes: apagado | `in (None, 'intermitente')` → `in (None,)`. app/docs/CORTES.md:3643 |
| R8 | Usuário que abre calendário, mas não Resolver: ausência do carregador e do botão no HTML | Retirar `and pode_abrir_resolver(request.user)` da oferta do carregador. app/colaboradores/views.py:2280 |
| R9 | Colaborador autenticado vendo o próprio Espelho: ausência de ADMIN | Plantar inclusão incondicional do link ADMIN no template desse leitor. app/ponto/views.py:213 |
| R10 | Quadro sem número de chamado, com caso e sem caso | Acrescentar `<span>Chamado #{{ caso.chamado.pk\|default:"123" }}</span>` ao quadro. app/templates/chamados/partials/_resolver_pessoa.html:19 |
| R11 | Mesma fotografia, mesmos totais com e sem endereço direto | `'pessoas': len(linhas)` → `'pessoas': len(linhas) + int(bool(pessoa_admin))`. app/chamados/views_resolver.py:312 |
| R12 | Supervisor de posto, autorizado a abrir Resolver e a ver a pessoa, sem direito de Aplicar: botão ausente | Retirar `and not recortado_por_posto(user)` da oferta de Aplicar. app/escala/views.py:830 |
| R13 | Pessoa de outro posto ou empresa fora do recorte: 404 na página e no GET direto da gaveta | Trocar `get_colaboradores_visiveis(request.user).filter(empresa__in=empresas_visiveis())` por `Colaborador.objects.all()` no lookup novo de cada entrada. app/chamados/views_resolver.py:255,335 |

Controles RED adicionais:

- Duas escalas ativas com PK e início em ordens diferentes, dois turnos no mesmo dia, turno 23:00–07:00, dia de hoje excluído, dia 57 excluído, ausência de marcos, empate de moda e horário previsto variável. app/ponto/turnos.py:3351-3387.
- Proposta aplicável, cíclica, já aplicada, inexistente, 6x1 com A2/A8 e permissões individuais. app/escala/services/cadastro_realidade.py:970-1013.
- A conta real com fixture persistida respeita o teto de consultas. O calendário inicial continua abrindo quando a conta lança exceção. app/core/tests/test_selo_performance.py:439-443.
- Chromium nas duas cascas, abrindo Espelho na ficha, recebendo ADMIN por HTMX e clicando até abrir a gaveta sem caso. Repetir com `hx-include="#inexistente"` no formulário ancestral. O mutante `hx-include="unset"` → retirada do atributo deve matar o pedido e o teste deve cair. app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:581; .claude/skills/front-ui/SKILL.md:15-17.

GUARDA:

- Na mesma fotografia, comparar IDs e ordem da lista, pílulas, totais, paginação, casos e `proximo`, com e sem quadro. app/chamados/views_resolver.py:269-322,380-386.
- GET do botão e da gaveta sem novas gravações de chamado, escala, aviso ou conta. app/docs/CORTES.md:3638,3650.
- Espelho do colaborador, PDF, aplicativo e calendário interno da Resolver não chamam o juiz novo. app/ponto/views.py:213; app/relatorios/pdf_espelho.py:812; app/api/views.py:1346; app/chamados/views_resolver.py:377.
- Feedback de espera da gaveta pelo componente já existente. Smoke nas duas cascas com pedido e clique efetivos. app/templates/core/_drawer_generico.html:24; app/docs/LEIS-UI.md:56.

PROIBIDO: motor, ponto/ e folha/; migration; chamado, push ou aviso ao colaborador; trocar escala de alguem sem clique do admin; mexer no termometro e na tela Cadastro x Realidade. [nao verificado]

ENTREGA: diff na cópia, sem commit. RED, mutantes e testes focados, incluindo navegador. Entregar saldo real de linhas acrescentadas, linha e troca literal efetivamente plantada de cada mutante, consultas da conta isolada e das portas, e resultado dos controles no r.md. O portão posterior de produção deve chamar a função real e repetir os controles col592 e col219, conforme app/docs/CORTES.md:3645,3651 e .claude/skills/cura-e-selos/SKILL.md:18,55-57.

LEI-AKITA: origem=app/docs/CORTES.md:3642-3644, testemunha=app/ponto/turnos.py:3351-3387 e app/core/feriados.py:135 e app/escala/regua_defesa.py:393, RED=app/escala/tests/test_escala_descreve.py e app/chamados/tests/test_escala_botao_admin.py e app/core/tests/test_smoke_escala_botao_admin.py, quem-mais-le=fragmento ADMIN e quadro da gaveta, juizes novos=escala_descreve_a_pessoa autorizado em app/docs/CORTES.md:3643, padrao=Single Source of Truth

perguntas de lei: 0

=== FIM

**4. O que o corte pede e ainda falta na árvore**

- A conta específica, o botão e o quadro precisam nascer. app/docs/CORTES.md:3642-3644.
- Falta abrir diretamente a Resolver com a pessoa e conferir o recorte da pessoa nessa entrada. app/chamados/views_resolver.py:255,335.
- O caminho solicitado `app/core/escopo.py` não foi encontrado. A implementação de `tem_acao` está em app/colaboradores/mixins.py:322.

**Não conferido**

- Identidade da função futura com a medida fornecida, pessoa a pessoa. [nao verificado]
- Dias afetados por competência e conferência da competência anterior exigida em CLAUDE.md:263-268. [nao verificado]
- Pouso efetivo da parte (1) em produção, embora registrado em app/docs/BACKLOG.md:1950. [nao verificado]
- Tempo da abertura do Espelho e consultas reais da implementação futura. [nao verificado]
- Existência de formulário ancestral com `hx-include` no percurso atual da ficha. [nao verificado]
- Saldo efetivo do diff e resultados dos testes e mutantes. [nao verificado] [nao verificado]

## 29/12 04:09 · sessao 11c9d655f5bc · - · - · origem=Ronald (tmux)

- **Alta — DRF 3.17.1 → 3.18.2.** Login público recebe corpo JSON/form via `request.data`; negociação de Accept e charset usam configuração padrão. CVEs de consumo de CPU, codec e limite do corpo alcançam essa entrada. `app/api/urls.py:60`, `app/api/views.py:215`, `app/api/login_helpers.py:108`, `app/config/settings/base.py:33`. Teto padrão de 2.621.440 bytes documentado em `app/api/views.py:1714`, com selo `app/api/tests/test_o19_ausencia_diz_por_que_falhou.py:92`. TokenProxy/AdminRenderer não localizados [nao verificado]. Dona sem dona.
- **Alta — Django core 5.2.14 → 5.2.20.** Cabeçalhos externos chegam ao login público; caminho interno de `parse_header_parameters` [nao verificado]. A CVE crítica de SQL injection merece atenção porque buscas administrativas recebem texto diretamente em `contains/icontains`, inclusive `%` em alguns campos, `app/core/views.py:92`, `app/core/busca.py:144`, `app/colaboradores/views.py:52`. `range` recebe datas derivadas de mês/ano já validados, `app/ponto/views.py:1008`, `app/core/sanitiza.py:30`, `app/ponto/views.py:1026`. Exploração SQL [nao verificado]. Admin com subclasses e buscas, `app/core/admin.py:114`, `app/colaboradores/admin.py:8`. Selo funcional da busca `app/core/tests/test_contract_busca.py:119`. Risco de subir pela dependência em internos do request Django e DRF, `app/api/corpo_recebido.py:45`, selo `app/api/tests/test_corpo_chegou_inteiro.py:39`. O152 (`app/docs/BACKLOG.md:1624`) trata unificação da busca; CVEs sem dona.
- **Alta — PyJWT 2.14.0 → 2.15.0.** Dois decodes sem verificar assinatura sobre Bearer vindo de fora, `app/api/credencial.py:236`, `app/core/middleware.py:192`. Ambos capturam exceções, logo efeito anunciado de RecursionError/DoS [nao verificado]. JWTComCredencial herda JWTAuthentication, altera detalhes da exceção, e refresh herda TokenRefreshView, `app/api/credencial.py:186`, `app/api/credencial.py:251`, `app/api/views.py:79`. Selos `app/api/tests/test_401_diz_qual.py:39`, `app/api/tests/test_r15_token_por_credencial.py:162`, `app/core/tests/test_401_com_dono.py:89`. BUG-APP-SESSAO-401 (`app/docs/BACKLOG.md:1320`) cuida da semântica 401; CVEs sem dona.
- **Média — Django mensageria 5.1.15 → 5.2.19.** Há POST/form/JSON em `mensageria/nucleo/views.py:83`, `mensageria/nucleo/views.py:121`. Exposição direta externa [nao verificado]. Serviço tem `expose` interno, proxy autenticado gera Content-Type fixo, `docker-compose.mensageria.yml:15`, `app/core/views_ia.py:37`, `app/core/views_ia.py:879`. Cache de dados por aplicação, `mensageria/nucleo/ferramentas.py:251`, sem middleware de cache na lista `mensageria/config/settings.py:11`. GIS, formsets, locale controlado pelo solicitante sem uso localizado [nao verificado]. Subclasses ModelAdmin `mensageria/nucleo/admin.py:5`. Dona sem dona.
- **Baixa — cryptography 49.0.0 → 50.0.0.** Uso de PEM/verify RSA/EC e Fernet/HKDF, `app/api/views.py:180`, `app/core/crypto_fields.py:5`, sem uso direto encontrado de PKCS#7 EnvelopedData. Selos `app/api/tests/test_assinatura_ec_p256.py:76`, `app/api/tests/test_assinatura_ec_p256.py:90`, `app/colaboradores/tests/test_porta_cadastro.py:112`. Dona sem dona.
- **Baixa — sqlparse core 0.6.0 e mens 0.5.5 → 0.6.1.** Sem import direto identificado [nao verificado]; SQL interno literal em migração `app/chamados/migrations/0058_decisao_entrada_do_ato_historico.py:31`. Uso transitivo de parsing/formatação pelo Django [nao verificado]. Dona sem dona.

Buscas por CVE, OSV, pacote, pip-audit, segurança de parser, selos, vigia e cron em `app/*/tests`, `bin/tests`, `app/docs/LEIS.md`, `app/config/crons.py` e BACKLOG não localizaram rotina específica de atualização de vulnerabilidades [nao verificado]. Os selos funcionais identificados estão nas respectivas linhas acima. Nenhum teste executado, nenhuma reprodução de falha, nenhum arquivo alterado.

## 29/12 04:08 · sessao 8e03986a5eea · - · - · origem=Ronald (tmux)

| Gravidade | Referência | Achado | Ganho | Dona |
|---|---|---|---|---|
| Média | `app/holerite/motor.py:48-53,87-98,126-143` | **pypdf 6.14.2 → 7.2.0 (x_3).** Recebe PDF externo enviado pelo DP, lê árvores de páginas e clona objetos. O envio exige `editar_folha`, mas não apresenta limite explícito de arquivo nem validação de tipo anterior ao parser (`app/holerite/views.py:1678-1681,1719-1736`). O maço também processa arquivos avulsos armazenados (`app/holerite/views.py:917-941`). | Corrigir os riscos de consumo excessivo de CPU/memória e travamentos apontados em x_3. Verificar compatibilidade das operações de leitura, fatiamento e escrita. | sem dona |
| Média | `app/holerite/motor.py:87-98,126-143` | **pdfminer-six 20250506 → 20251230 (x_3).** A extração de texto via `pdfplumber.open` e `extract_text` ocorre sobre PDF externo do DP. O risco de execução de código por PDF forjado consta em x_3; a entrada pelo CMap local e a implementação transitiva exata [nao verificado]. | Corrigir as duas falhas de x_3, verificando compatibilidade com `pdfplumber==0.11.7` (`app/requirements.txt:22`). | sem dona |
| Baixa | `app/requirements.txt:20,27`; `app/holerite/comprovante.py:93-96,127` | **Pillow 11.0.0 → 13.0.0 (x_3)** cobre as falhas com correção publicada; CVE-2026-137940 permanece sem versão de cura em x_3. Os usos encontrados são campos de imagem e geração de PNG de QR. Não foi encontrada abertura de fotos externas pelo Pillow (`app/ponto/registro_batida.py:460-476`; `app/core/views.py:1063-1073`). | Reduzir exposição futura e preservar QR, ReportLab e campos de imagem durante a mudança de versão. | sem dona |

**Cuidados existentes**

- O parser de holerites tem selo de importação, declaração e leitura real (`app/holerite/tests/test_selo_c1_parser_vivo.py:52-83`). O job roda em processo próprio e tem vigia de morte, coberto por testes (`app/holerite/views.py:1603-1621,1643-1668`; `app/holerite/tests/test_selo_job_lote.py:71-92,142-161`). O vigia detecta processo desaparecido, sem prazo máximo explícito (`app/holerite/models.py:68-90`).
- O admin Django de fotos está protegido pelo mixin de leitura (`app/colaboradores/admin.py:47-72`; `app/ponto/admin.py:11-16`; `app/core/admin.py:63-80`). Há testes dessa proteção (`app/core/tests/test_admin_so_leitura.py:108-109,127-129`).
- Fotos do onboarding têm limite explícito entre 1.000 e 5.000.000 bytes após base64 e extensão derivada do cabeçalho declarado (`app/core/views.py:1063-1073`). Fotos nas outras portas são gravadas diretamente (`app/api/views.py:843-853`; `app/api/views_core.py:818-828`; `app/ponto/services/triagem_batida.py:767-770`; `app/colaboradores/views.py:1599-1607`).
- Atestado e documento passam por identificação de 12 bytes e normalização do nome, preservando arquivos de tipo desconhecido (`app/ponto/services/ausencia.py:885-924`). A entrega usa `FileResponse` ou ZIP de originais (`app/ponto/views.py:2142-2151`; `app/ponto/services/atestados_lote.py:157-158`). O limite Django de 2,5 MB registrado no código diz respeito aos campos que não são arquivos (`app/api/views.py:1714-1718`). Os testes conferem identificação do conteúdo e visualização (`app/ponto/tests/test_tipo_real_documento.py:7-19`; `app/ponto/tests/test_anexo_pelo_conteudo.py:112-128`).
- A busca por selos, crons, leis e dona não encontrou controle específico das CVEs. `UI-ANEXO-AUSENCIA` (`app/docs/BACKLOG.md:1321`) e `HJ-058` (`app/docs/BACKLOG.md:3511`) tratam HEIC. Os registros de holerite das linhas `2599-2600` tratam identificação e publicação. [nao verificado] controle externo à cópia.

**NÃO LIDO:** fontes dos pacotes instalados e metadados da dependência transitiva `pdfplumber`/`pdfminer-six`, limites externos à cópia e comportamento dos CVEs sob execução real. [nao verificado]

## 29/12 04:08 · sessao 3d41c91d72d5 · - · - · origem=Ronald (tmux)

| Gravidade | Arquivo:linha | Achado e ganho | Dona |
|---|---|---|---|
| Alta, alcance indireto [nao verificado] | app/ponto/views.py:1984-2006; app/chamados/push_utils.py:40-47; app/chamados/glpi_client.py:61-114 | **urllib3 2.7.0 → 2.8.0** (x_3). GLPI usa requests para respostas externas; colaborador fornece endpoint Web Push, usado inclusive pelo cron app/config/crons.py:415-416. As falhas chunk-size/deflate podem comprometer disponibilidade se o transporte Web Push instalado usar urllib3. Proxy TLS e transporte transitivo [nao verificado]. Ganho: robustez das respostas. | sem dona |
| Alta, alcance indireto [nao verificado] | mensageria/nucleo/whatsapp.py:18,55; mensageria/nucleo/ia.py:17,81; app/chamados/fcm_utils.py:88 | **certifi 2026.7.22 → 2026.10.18**, ambos contêineres (x_3). Clientes externos HTTPS expostos à cadeia CA comprometida se usarem o certificado do pacote; implementação instalada [nao verificado]. Ganho: remover confiança comprometida. | sem dona |
| Baixa | app/requirements.txt:12-49; app/ponto/webpush.py:39-55; app/core/views_ia.py:37-47 | **aiohttp 3.14.3 → 3.14.4** (x_3). Nenhum import/chamada própria encontrado; os clientes lidos são síncronos. Uso transitivo de servidor, cookies, parser, multipart e WebSocket [nao verificado]. Ganho: reduzir superfície instalada. | sem dona |
| Baixa | app/requirements.txt:12-49 | **multidict 6.8.0 → 6.9.1** (x_3). Nenhum import ou operação de união/subtração de views encontrado; uso transitivo [nao verificado]. | sem dona |
| Baixa | app/requirements.txt:12-49 | **msgpack 1.2.2 → 1.2.3** (x_3). Nenhuma decodificação `strict_map_key` encontrada; uso transitivo [nao verificado]. | sem dona |
| Baixa | app/requirements.txt:30; app/config/settings/saas.py:117; app/config/settings/prod.py:52 | **opentelemetry-api 1.44.0 → 1.45.2** (x_3). Sentry desabilitado; nenhuma propagação traceparent/tracestate encontrada. Uso transitivo [nao verificado]. | sem dona |
| Baixa | app/chamados/fcm_utils.py:11-16; app/api/views.py:154,180-193 | **pyasn1 0.6.4 → 0.6.5** (x_3). Credencial Firebase interna; PEM e assinatura externa passam por cryptography. Nenhum decoder pyasn1 encontrado; uso transitivo [nao verificado]. | sem dona |

**Cuidados encontrados:** app/chamados/tests/test_glpi_offline.py:43,55,82,95; app/chamados/tests/test_push_fcm.py:106,159,207; app/chamados/tests/test_push_subscription_ativa.py:54,90; mensageria/nucleo/tests/test_sem_rede.py:17,25,32,45. São selos funcionais com dublos e bloqueio de rede em testes; busca de CVEs, pacotes, OSV e pip-audit em testes, `bin/`, crons e LEIS não encontrou selo específico. Busca em BACKLOG não encontrou dona específica.

**Dependências declaradas sem import:** `anthropic` em mensageria/requirements.txt:5, com acesso direto via httpx em mensageria/nucleo/ia.py:79-99; `sentry-sdk[django]` em app/requirements.txt:30, explicitamente desativado em app/config/settings/saas.py:117.

**Risco de reconstrução:** httpx é usado no core sem declaração direta, app/core/views_ia.py:17 e app/requirements.txt:12-49. Na mensageria, está sem pin, mensageria/requirements.txt:4. O runner remenda `HTTPTransport.handle_request` e `AsyncHTTPTransport.handle_async_request`, mensageria/nucleo/runner.py:49-55. Preservar esse contrato ao subir.

**Não lido:** implementação instalada dos pacotes, grafo transitivo, configuração TLS/proxy efetiva e exploração real, indisponíveis na cópia e no dado x_3.

## 29/12 04:08 · sessao c1e20f2849e5 · AUSENCIA-UMA-VIGENTE · construtor · origem=Code

RESUMO: verde | produto saldo -18, teste saldo +10 | proximo: Code conferir RED-CERTO e mutantes | onde: app/relatorios/cartao_pela_celula.py:439

**D-2 — nenhum caminho encontrado.**

A folha retira a falta quando a cobertura vencedora abona o dia inteiro. Essa mesma cobertura inclui o dia em `justificadas`, conjunto que o motor exclui de `datas_falta`. As oito linhas são dispensáveis. `app/folha/export.py:151-160`, `app/ponto/services/efeito_ausencia.py:53-65`, `app/ponto/motor_calculo_v2.py:3024-3047`.

**Entrega**

- Removidas 18 linhas de produto, sem adições. `app/relatorios/cartao_pela_celula.py:439`, `app/ponto/services/espelho.py:1396`.
- `_decididas` permanece porque alimenta a classificação dos dias em aberto. `app/relatorios/cartao_pela_celula.py:428,482`.
- F6 ficou com 285 linhas no arquivo de teste, preservando as guardas e a rescisão. `app/folha/tests/test_falta_coberta_por_abono.py:167-202`.

**Mutantes a plantar isoladamente**

- **R1 — palavra histórica.** Antes de `app/relatorios/cartao_pela_celula.py:439`, inserir:

```python
    if _comp is None and any(not desconta for _, _, _, desconta in parcelas):
        resumo['datas_falta_com_abono'] = sorted({
            d for a, d, _, desconta in parcelas
            if a.tipo == 'falta' and desconta and d in (dias_inteiros or ())
        })
```

Após `app/ponto/services/espelho.py:1396`, inserir:

```python
    for dia in dias:
        if dia['data'] in resumo.get('datas_falta_com_abono', []):
            dia['palavra_dia'] += ' · Falta (desconta)'
```

Mordida esperada em `app/folha/tests/test_falta_coberta_por_abono.py:193`.

- **R2 — retirada indevida da falta sem abono.** Antes de `app/relatorios/cartao_pela_celula.py:439`, inserir:

```python
    if _comp is None and any(not desconta for _, _, _, desconta in parcelas):
        resumo['datas_falta'] = [
            d for d in resumo.get('datas_falta') or ()
            if d not in datas_falta
        ]
```

Mordida esperada em `app/folha/tests/test_falta_coberta_por_abono.py:194-195`.

**Conferência pendente**

Sintaxe dos três arquivos e `git diff --check` conferidos. RED, GREEN, execução dos mutantes, suíte e efeitos em produção [nao verificado]. [nao verificado]

Diff entregue na cópia, sem commit. [nao verificado]

_8289 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
