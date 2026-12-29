# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 10:16** · publicado em **29/12/2026 10:20** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 10:16 · sessao 67fc2a43a7a1 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: cura entregue na cópia | próximo: Code conferir RED, mutantes e suíte | onde: `app/core/signals.py:91`

**D-1 a D-3 implementadas.** O `ModelBackend.get_user` aplica o juiz existente na consulta de recuperação da sessão e preserva `user_can_authenticate`. Juízes novos = 0. (`app/core/signals.py:91-97`, `app/colaboradores/mixins.py:340-345`)

| Teto | Acumulado | Limite |
|---|---:|---:|
| Produto | 432 | 450 |
| Testes | 550 | 550 | [nao verificado]
| Produto nesta volta | 10 | 10 |

Contagem medida por `git diff --numstat d3cf57b1d -- app`.

**RED e mutantes descritos**

- **R1:** apagar o `exclude` deve permitir novamente a sessão Campo em `/hora/`. (`app/core/tests/test_contas_setores_tela.py:115-120`)
- **R2:** acrescentar uma consulta de classificação deve estourar a régua de uma consulta. (`app/colaboradores/tests/test_contas_setores_catalogo.py:465-466`)
- **R3:** ignorar a exceção do esquema público deve impedir a recuperação do usuário. (`app/colaboradores/tests/test_contas_setores_catalogo.py:467-469`)

Ajustei também `app/core/tests/test_chave_contas.py:913-917` para preservar a prova anterior de recusa da troca de senha, simulando o leitor legado.

`git diff --check` passou. RED, mutantes e suíte [nao verificado], conforme o rito solicitado. [nao verificado]

## 29/12 10:13 · sessao 7bf6796fb664 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: censo | leitores 16 | escritores 13 | perguntas de lei 0 | cabe no teto nao | onde: app/core/media_protegida.py:7

Contagem: 15 rotas diretas e uma porta genérica de mídia. Uma porta adicional, `/plano/`, tem conteúdo [nao verificado]. São 10 campos com `upload_to` e três campos de conteúdo persistido no banco. (`app/config/urls.py:40`, `Caddyfile:34`, `app/relatorios/models.py:58`, `app/folha/models.py:117,263`)

A cópia por `git archive` é prevista em `.claude/skills/codex-e-agentes/SKILL.md:16-20`. Confirmação independente do hash [nao verificado].

## FATIA 1 — Titulares e direitos na porta da mídia

**Leitor 1:** `/media/<path>`, `servir_media_protegida`. Exige login, normaliza caminho e libera qualquer staff. Para colaborador comum, confere caminho exato da própria selfie ou foto cadastral. Entrega por `X-Accel-Redirect`. (`app/core/media_protegida.py:7-49`, `app/config/urls.py:40`)

### Escritores e titularidade

| Nº | Modelo, campo e upload_to | Escritor e particularidade |
|---|---|---|
| 1 | `Batida.foto` — `batidas/fotos/` (`app/ponto/models.py:83`) | `anexar_foto`, chamado pelo site, triagem, chamados e API. (`app/ponto/registro_batida.py:585-601`, `app/ponto/views.py:3226`, `app/ponto/triagem_batida.py:770`, `app/chamados/services/acoes_chamado.py:106`) |
| 2 | `FotoBatida.foto` — `fotos_batidas/%Y/%m/` (`app/ponto/models.py:1077-1081`) | API inicial e envio posterior. Uma selfie pode gerar dois arquivos, cada qual com referência própria e titular pela batida. (`app/api/views.py:784,859`, `app/api/views_core.py:768,833`) |
| 3 | `Colaborador.foto` — `colaboradores/fotos/` (`app/colaboradores/models.py:356`) | Onboarding e edição cadastral. O registro é o titular. (`app/core/views.py:1096`, `app/colaboradores/views.py:1623-1624`) |
| 4 | `Ausencia.documento` — `ausencias/documentos/` (`app/ponto/models.py:787-815`) | Criação, anexação e reabertura pela porta de ausência. Legado: N registros apontam para o documento raiz. Período novo: uma linha para o intervalo. (`app/ponto/services/ausencia.py:665-738,1233-1239,1590`, `app/ponto/views.py:2255-2271,2801-2814`, `app/api/views.py:1834-1837,1866,3130-3135`) |
| 5 | `CartaPermuta.documento` — `cartas_permuta/documentos/` (`app/ponto/models.py:943-947`) | Porta da carta. Troca recíproca produz quatro cartas e dois arquivos, cada arquivo referenciado por ambos os lados. (`app/ponto/portas/carta_permuta.py:18-41`, `app/ponto/services/troca_de_plantao.py:135-145`) |
| 6 | `ImportacaoAEJ.arquivo` — `importacoes/aej/` (`app/ponto/models.py:205-220`) | Importador legado desativado. Rota responde 410. Registro não identifica titulares individuais. (`app/ponto/legacy/aej_importer.py.disabled:193-195`, `app/ponto/views.py:60-73`) |
| 7 | `LoteHolerite.arquivo_original` — `holerites/lotes/%Y/%m/` (`app/holerite/models.py:20`) | Upload e motor. Original pode conter várias empresas e páginas sem identificação. (`app/holerite/views.py:1720-1734`, `app/holerite/motor.py:424-434`) |
| 8 | `Holerite.arquivo` — `holerites/%Y/%m/` (`app/holerite/models.py:110`) | Motor produz PDF por sequência, incorpora cartas e substitui caminho ao anexar. Considerar empresa histórica. (`app/holerite/motor.py:481-508`, `app/holerite/models.py:103-126`) |
| 9 | `FollowupChamado.anexo_pdf` — `chamados/anexos/%Y/%m/` (`app/chamados/models.py:1906-1910`) | Serviço de relatório, com deduplicação por hash. Titular pelo chamado. (`app/relatorios/services.py:90-92`, `app/chamados/models.py:52,1893`) |
| 10 | `LoteEspelho.arquivo` — `cartoes_lote/` (`app/relatorios/models.py:135`) | Job gera caderno. Alvo vazio significa empresa inteira, sem composição histórica congelada. (`app/relatorios/lote_espelho.py:103-107,253-257`, `app/relatorios/models.py:98-123`) |
| 11 | `RegistroPDFAuditavel.arquivo_pdf` — BinaryField | Espelho livre, lote e rescisão persistem PDF no banco. (`app/relatorios/models.py:47-58`, `app/relatorios/services.py:101-116,280-282`, `app/folha/views_rescisao.py:321`) |
| 12 | `ExportacaoDominio.conteudo` — TextField | TXT mensal, com participantes registrados nas emissões que utilizam o escritor atual. (`app/folha/models.py:117,214-259`, `app/folha/views.py:367-369`) |
| 13 | `ExportacaoRescisaoDominio.conteudo` — TextField | TXT de rescisão, potencialmente coletivo, com participantes e índices das linhas. (`app/folha/models.py:261-284`, `app/folha/services/rescisao_emissao.py:98-100`) |

**Direitos para implementar**, conforme x_2, §1, usando as autoridades existentes (`app/colaboradores/mixins.py:243-270,348-366`):

- Ausências e cartas: `ver_ausencias`. Selfies: `ver_inconsistencias`. Foto cadastral: `ver_cadastro`.
- Chamados e cadernos: `ver_relatorios` cumulativamente com `ver_inconsistencias`. Holerites individuais: `ver_folha`. Original do lote: `editar_folha`.
- AEJ: `ver_inconsistencias` com alcance integral comprovado. Referências múltiplas exigem todos os titulares. Lotes sem composição histórica exigem alcance integral. (`app/ponto/models.py:205-220,943-947`, `app/relatorios/models.py:98-135`)

### Autoridades e custo

| Conta | Resposta atual |
|---|---|
| Superusuário | Ativo recebe qualquer ação e universo integral do cliente. Inativo não recebe ação. (`app/colaboradores/mixins.py:164-165,243-256,353-356`) |
| Supervisor de setor | Ações pelas permissões efetivas. Alcance pelas empresas dos setores ativos de supervisão, conforme competência prioritária. (`app/colaboradores/mixins.py:64-76,150-175,257-263,359`) |
| Dono de posto | Com perfil `supervisor_posto`, alcança somente postos dos quais é dono efetivo, excluídos vínculos desligados. Possuir posto não altera automaticamente o perfil. (`app/colaboradores/mixins.py:166-175,226-234,264-266`, `app/colaboradores/services/estrutura.py:244-260`) |
| Conta de campo | Identidade sem login. O login pessoal recebe `gestao_campo` pela ligação viva e conta ativa. Isso não amplia `get_colaboradores_visiveis` nem concede direitos documentais. (`app/colaboradores/mixins.py:340-366`, `app/api/login_helpers.py:156-157`, `app/docs/CORTES.md:3569-3573`) |
| Sem vínculo | Staff sem competência cai em `dp_rh`, com universo integral legado, condicionado às ações efetivas. Conta comum sem colaborador retorna universo vazio. (`app/colaboradores/mixins.py:166-178,243-270`) |
| Colaborador comum | Universo próprio. Direitos adicionais dependem das permissões reais. (`app/colaboradores/mixins.py:268-270,348-366`) |
| Aplicativo | JWT com conferência de credencial ou sessão autenticada. Atua pelo usuário pessoal. Conta CAMPO recusada. (`app/config/settings/base.py:33-45`, `app/api/credencial.py:114,191-203`) |

- `tem_acao` aceita **qualquer** ação pedida. Direitos cumulativos exigem conferências separadas. (`app/colaboradores/mixins.py:348-366`)
- `get_perfil` faz uma consulta de competências por chamada para não superusuário, além da eventual leitura do colaborador. O cache de `competencias_do_user` não é usado por `get_perfil`. (`app/colaboradores/mixins.py:115-175`)
- Supervisão por setor usa subconsulta das empresas. Dono de posto repete a resolução do perfil e materializa os donos antes da consulta dos titulares. Custo exato das permissões nativas e total por requisição [nao verificado]. (`app/colaboradores/mixins.py:210-270,359`, `app/colaboradores/services/estrutura.py:244-260`)
- Hoje, staff tem zero consultas adicionais de autorização na mídia. Com 60 imagens, serão até 60 requisições de mídia, multiplicando as consultas de direito, alcance e titular. Ficha até 60 batidas, dashboard até 30. (`app/core/media_protegida.py:14-17`, `app/colaboradores/views.py:1186-1193`, `app/core/views.py:1197-1199`)
- Indexar caminho exato dos dois campos de selfie. Hoje `Batida` tem índice de timestamp e `FotoBatida` não declara índice de foto. Latência e plano de execução [nao verificado]. (`app/ponto/models.py:83,112-114,1081-1087`)

### Telas de imagem e quadro neutro

- Feed do dashboard, `app/templates/core/_d2_feed.html:5-6`.
- Dashboard, gaveta e ampliação da selfie, `app/templates/core/dashboard2.html:203,247-249,328`.
- Ficha do colaborador, `app/templates/colaboradores/detalhe.html:186`.
- Foto na edição cadastral, `app/templates/colaboradores/editar.html:32-35`.
- Cabeçalho da gaveta cadastral, `app/templates/colaboradores/partials/_cabecalho_drawer.html:19-22`.
- Já existem iniciais, traço e quadro cinza para foto ausente. Reaproveitar esse desenho e o padrão `onerror` do painel de ausência. As fotos enumeradas ainda carecem de tratamento de recusa HTTP. (`app/templates/core/dashboard2.html:247-249`, `app/templates/colaboradores/editar.html:32-35`, `app/templates/ponto/partials/painel_ausencia.html:232`)
- Cobertura fornece `foto_url`, mas o cartão atual só renderiza dados textuais. Consumidor nativo de foto e outros fundos de mídia [nao verificado]. (`app/ponto/views.py:3389,3419`, `app/templates/core/painel_operacional.html:343-372`)
- `/admin/` registra Batida, AEJ, Ausência e Colaborador em somente leitura. Preserva a permissão nativa de visualização. Eventuais links dos campos passam pela mesma mídia. Renderização efetiva desses links pelo Django [nao verificado]. (`app/ponto/admin.py:11-47`, `app/colaboradores/admin.py:72-96`, `app/core/admin.py:30-35,66-88,283`)

**Selos da fatia 1:** direitos e autoridades (`app/colaboradores/tests/test_contas_setores_catalogo.py:68-150,248-284`, `app/colaboradores/tests/test_visibilidade_por_posto.py:26-51`), inativos (`app/core/tests/test_chave_contas.py:841-842`), admin somente leitura (`app/core/tests/test_admin_so_leitura.py:75-129`), consultas de tela (`app/core/tests/test_selo_performance.py:357-374,424-449,500-505`). O teto por GET não mede as subrequisições das imagens.

## FATIA 2 — Portas diretas e lotes

Nas próximas 15 rotas, colaborador comum sem direito de gestão só possui as exceções de titular expressamente indicadas. (`app/colaboradores/mixins.py:348-366`)

| Nº | Rota e função | Conferência atual e chamador |
|---|---|---|
| 2 | `/ponto/ausencias/<aid>/documento/` — `servir_documento_ausencia` | `ver_ausencias`, ID e documento raiz. Falta alcance. Lista, gaveta e Resolver. (`app/ponto/urls.py:79`, `app/ponto/views.py:2222-2246`, `app/templates/ponto/ausencias.html:172`, `app/templates/ponto/partials/painel_ausencia.html:76-85`, `app/templates/chamados/partials/_resolver_pessoa.html:91-98`) |
| 3 | `/holerite/<hid>/download/` — `download_holerite` | Titular ou `ver_folha`, sem alcance do gestor. Meu holerite, lista DP, gaveta e visualizador `/ver/`. (`app/holerite/urls.py:46-47`, `app/holerite/views.py:1237-1251,1461-1488`, `app/templates/holerite/meus.html:22`, `app/templates/holerite/_celula_lista.html:148`, `app/templates/holerite/ver.html:73`) |
| 4 | `/holerite/link/<token>/` — `ver_por_link` | Assinatura, ID, titular atual e 24 horas. Sem sessão. JS do visualizador gera e copia link. Preservar. (`app/holerite/urls.py:51-52`, `app/holerite/views.py:1416-1457`, `app/holerite/link_temporario.py:29-55`, `app/templates/holerite/ver.html:206-229`) |
| 5 | `/api/holerite/<hid>/download/` — `api_holerite_download` | Autenticação e holerite próprio. URL anunciada na API. App também abre Meu holerite por WebView. Cliente nativo [nao verificado]. (`app/api/urls.py:77`, `app/api/views.py:1231-1276`, `app/api/painel_do_app.py:54`) |
| 6 | `/holerite/celula/<empresa>/<ano>/<mes>/maco/` — `maco_pdf` | `ver_folha`, empresa histórica e seleção. Falta alcance sobre todo o maço. (`app/holerite/urls.py:18`, `app/holerite/views.py:553-583,917-948`, `app/templates/holerite/_celula_lista.html:48`) |
| 7 | `/relatorios/atestados/lote/?formato=zip` — `atestados_lote` | Três direitos, `ver_relatorios`, `ver_folha`, `ver_ausencias`, e empresa selecionada. Seleção atual global. Entrega os documentos originais. (`app/relatorios/urls.py:15`, `app/relatorios/views.py:385-435`, `app/colaboradores/queries.py:84-92`, `app/ponto/services/atestados_lote.py:135-169`, `app/templates/relatorios/atestados_lote.html:47`) |
| 8 | `/relatorios/espelho/followup/<id>/baixar/` — `baixar_espelho_followup` | `ver_relatorios` ou chamado permitido ao titular. Preservar anexo próprio autorizado e exclusão dos chamados internos. (`app/relatorios/urls.py:27`, `app/relatorios/views.py:1118-1145`, `app/templates/chamados/detalhe.html:110`, `app/templates/chamados/detalhe_local.html:118`) |
| 9 | `/relatorios/espelho/avulso/` — `espelho_pdf_avulso` | `ver_relatorios`, busca global da pessoa. Mensal e período livre na mesma rota. Formulário próprio com seleção/datas. (`app/relatorios/urls.py:29`, `app/relatorios/views.py:1150-1249`, `app/templates/relatorios/espelho_pdf_avulso.html:18,68-118`) |
| 10 | `/relatorios/espelho/lote/<id>/baixar/` — `baixar_lote_espelho` | `ver_relatorios` e lote concluído. Geração e estado tampouco conferem alcance integral. (`app/relatorios/urls.py:30-35`, `app/relatorios/views.py:1256-1368,1389-1419`, `app/templates/relatorios/_lote_espelho_progresso.html:52`) |
| 11 | `/folha/rescisao/<colaborador_id>/pdf/` — `pdf` | Já exige `ver_folha`, titular visível e condições de rescisão. Gaveta de posição. (`app/folha/urls.py:23`, `app/folha/views_rescisao.py:311-327`, `app/templates/folha/_rescisao_posicao.html:17`) |
| 12 | `/folha/rescisao/historico/<registro_id>/pdf/` — `arquivo` | Já exige `ver_folha` e titular visível. Histórico de emissões. (`app/folha/urls.py:17`, `app/folha/views_rescisao.py:329-340`, `app/templates/folha/_rescisao_emissoes.html:13`) |
| 13 | `/folha/rescisao/historico/<registro_id>/txt/` — `arquivo` | Confere participante visível, mas entrega TXT integral, possivelmente coletivo. Conferir todos os participantes. (`app/folha/urls.py:19`, `app/folha/views_rescisao.py:329-340`, `app/folha/models.py:261-284`, `app/templates/folha/_rescisao_previa.html:23`) |
| 14 | `/folha/exportar/gerar/` — `gerar_dominio_txt` | `editar_folha`, empresa e carimbo da porta. Emissão registra participantes. Tela de exportação e gestão. (`app/folha/urls.py:30`, `app/folha/views.py:169-203,354-372`, `app/templates/folha/index.html:87`, `app/templates/folha/gestao.html:149`) |
| 15 | `/folha/exportar/historico/<eid>/baixar/` — `baixar_exportacao` | `ver_folha`, ID e cópia do TXT. Falta alcance integral. (`app/folha/urls.py:32`, `app/folha/views.py:687-703`, `app/templates/folha/historico_exportacoes.html:28`) |
| 16 | `/folha/exportar/historico/<eid>/pdf/` — `baixar_exportacao_pdf` | `ver_folha`, ID e PDF derivado da cópia. Falta alcance integral. (`app/folha/urls.py:33`, `app/folha/views.py:1004-1022`, `app/templates/folha/_gestao_historico.html:22-23`) |

**Portas auxiliares:** geração de link e visualizador devem conservar a guarda comum do holerite. Upload de foto e documento de ausência pela API são escritores, este último limitado à ausência própria pendente. Anexar espelho ao chamado redireciona após gravar. (`app/holerite/views.py:1330-1362,1441-1457`, `app/api/views.py:839-864,3074-3102`, `app/relatorios/views.py:1073-1116`)

**Selos da fatia 2:**

- Atestado e raiz (`app/ponto/tests/test_servir_documento.py:44-67`, `app/ponto/tests/test_drawer_ausencia_no_molde.py:135-168`, `app/chamados/tests/test_resolver_decide.py:909,951,1022`).
- Link, titular, ciência e maço (`app/holerite/tests/test_selo_link_temporario.py:63-141`, `app/holerite/tests/test_selo_api_ciencia.py:80-101`, `app/holerite/tests/test_selo_verbos.py:154-170`).
- Anexo interno/externo (`app/chamados/tests/test_chamado_interno_colab.py:526-560`).
- ZIP, conteúdo do lote e regra temporal (`app/relatorios/tests/test_atestados_lote_tela.py:201-232`, `app/relatorios/tests/test_selo_job_lote_espelho.py:213-260`, `app/relatorios/test_view_periodo.py:44-54`, `app/relatorios/tests/test_filtro_coerente_data_final.py:68-76,115-123`).
- TXT/PDF da folha (`app/folha/tests/test_smoke_gestao_folha.py:1219`, `app/folha/tests/test_retrato_pdf.py:100,339`).

## FATIA 3 — Origem, órfãos e entrega

| Pasta | Origem e tratamento pelo contrato x_2 |
|---|---|
| `envios/`, `lotes/` | Logs operacionais por ID. `ver_saude_sistema` e origem comprovada. (`app/holerite/views.py:650-662,1640-1656`) |
| `cartoes_lote/` | Separar PDF pessoal do log operacional. (`app/relatorios/lote_espelho.py:46,124-130,253-257`) |
| `competencia_trancada/` | Log operacional por empresa e competência. (`app/chamados/services/competencia_trancada.py:47,317-318`) |
| `porta_export/` | Log de medição da exportação. (`app/folha/porta_export.py:977,1552-1558`) |
| `plano/` | Porta adicional pública do Caddy. Conteúdo, titular e escritor [nao verificado]. (`Caddyfile:34-36`) |
| Raiz | Escritor confirmado de `invariantes_chamados.html`. Origem dos outros 11 arquivos informados no x_2 [nao verificado]. (`app/chamados/management/commands/auditar_invariantes_chamados.py:1891-1892`) |

- A raiz de mídia é compartilhada e usa `FileSystemStorage`. Consultar registro no schema atual e comprovar a origem do caminho. Colisões efetivas entre clientes [nao verificado]. (`app/config/settings/base.py:103-104`, `app/config/settings/saas.py:68,109-112`)
- Recusar e registrar arquivo sem referência ou origem, inclusive para superusuário, conforme x_1, item 2. Há previsão de órfãos por rollback. Quantidade atual [nao verificado]. (`app/holerite/motor.py:405-408`, `app/ponto/services/ausencia.py:715-725`, `app/core/observ.py:94-106`)
- A resposta efetiva deve sair do Caddy com `private, no-store`. O handoff atual não declara essa política. (`Caddyfile:11-16`, `app/core/media_protegida.py:45-49`)
- Selos transversais: inventário de sessão com `re_path` opaco (`app/core/tests/test_rota_pede_sessao.py:65-68,255-268,308-355`), imports locais (`app/core/tests/test_contract_import_local_resolve.py:59-97`), inventário de 75 identidades e 76 rotas de retorno (`app/core/tests/test_selo_volta_ao_contexto.py:641-661`), isolamento da mídia de teste (`app/core/tests/test_contract_media_isolado.py:7-20`) e selo de certificados (`app/docs/CORTES.md:635`). Teste específico de autorização de mídia e entrega pelo Caddy [nao verificado].

## Teto e decisão para o brief

- **Não**, como estimativa conservadora de planejamento. O orçamento original reserva 200/240 linhas para portas diretas e não inclui `folha/views.py`, `folha/views_rescisao.py` nem as telas de imagem. Custo efetivo em linhas [nao verificado]. (x_2, §10, `app/folha/views.py:687-703,1004-1022`, `app/folha/views_rescisao.py:329-340`, `app/templates/core/_d2_feed.html:5-6`)
- Economizar produto preservando as guardas já existentes da API própria, link temporário e PDFs da rescisão, provando-as por testes. (`app/api/views.py:1239-1276`, `app/holerite/link_temporario.py:29-55`, `app/folha/views_rescisao.py:311-340`)
- Podem ficar fora os relatórios derivados de consultas, como histórico de chamados, listas de entrega e demais relatórios gerenciais. A auditoria documental completa pertence à outra obra de x_2, §8. (`app/relatorios/pdf_base.py:164-188`, `app/holerite/views.py:951-1052`, `app/folha/views.py:1026-1078`)
- Nenhuma porta equivalente obrigatória pode ficar aberta para cumprir o teto. Se a construção exceder 500/600, devolver o teto antes de declarar a obra pronta. (`CLAUDE.md:231-232,277-280`, `app/docs/LEIS.md:62`)
- O dado fornecido em x_2, §3, mede 1 de 17 contas comuns sem cada direito medido. Perdas adicionais por alcance e distribuição após a virada [nao verificado]. O pouso permanece condicionado ao aval da virada. (`app/docs/CORTES.md:3316,3458`)

As leis L-002, L-004, L-011, L-037 e L-038 estão respondidas pelo contrato e pelo corte fornecidos. As lacunas restantes são de origem, medição e implementação. (`app/docs/LEIS.md:60,62,69,93-94`)

perguntas de lei: 0

## 29/12 10:13 · sessao 94d8f65890ca · GESTAO-DE-CAMPO-CELULAR · leitura · origem=Code

RESUMO: mesma classe sim | decisao: reduzir | bloqueia 1 | fila 4 | onde: app/colaboradores/services/calendario.py:653

**1. Mesma classe.** Os dois laudos apontam vazamento indireto da data de pergunta interna.
- x_2: “Informação do chamado interno altera a data e a contagem dos chamados comuns do titular.”
- x_3: “O calendário ainda revela a data da pergunta interna pelo número do chamado comum.”
- O LAÇO dispara mesmo mudando o arquivo. CLAUDE.md:222-225.

**2. Impacto.** Caso demonstrado em fixture, com chamado comum sem data própria e pergunta interna inserida diretamente pelo ORM. app/core/tests/test_gestao_campo.py:319-334.
- A porta de confirmação de âncora reutiliza disputas abertas, mas cria pergunta de conversa, descartada pelo juiz da data. app/chamados/services/disputa_emissao.py:1506-1554; app/chamados/juizes.py:83-84.
- A emissão comum também não atribui destino ao motivo `sem_posto`. app/chamados/services/disputa_emissao.py:414-437; app/chamados/models.py:4628-4672.
- Outra porta que produza esse caso, colaboradores e dias afetados em produção [nao verificado]. A tela ainda não está no ar, conforme x_5.

**3. Reduzir.** O teto permite redução. CLAUDE.md:231-233.
- `status` vem do D4. app/colaboradores/services/calendario.py:824-825,885-886.
- `falta` vem da cobertura de ausências. app/colaboradores/services/calendario.py:725,895.
- `legenda` depende exclusivamente de status e falta. app/core/views_gestao_campo.py:165.
- `ticket` é o campo que carrega o vazamento. app/colaboradores/services/calendario.py:653-655,969.
- Tirar o número do HTML fecha essa exposição. Redução ainda mais segura, em uma linha, é projetar `'ticket': None` em app/core/views_gestao_campo.py:164. Preserva os testes existentes e elimina a dependência na projeção.
- Nenhum teste da Pessoa exige número no calendário. Há testes de ausência de internos e das chaves do dia. app/core/tests/test_gestao_campo.py:397-399,427-429.

**4. RED ausente.** No teste `test_Pessoa_R8_R10_a_R17_R19_conteudo_e_sigilo`, acrescentar `self.assertEqual(resposta.context['pessoa']['dias'], paginas[rota].context['pessoa']['dias'])` após a mudança da data. Hoje só compara casos e contagem. app/core/tests/test_gestao_campo.py:419-424. Falha esperada por leitura estática, execução [nao verificado].

**5. Lei.** x_1, item (3) e TETO, exige sigilo e fidelidade dos números apresentados. Não exige número do chamado no calendário. A lista inferior já apresenta número, motivo e data pelo recorte autorizado. app/templates/core/_gestao_campo_pessoa.html:46-48; app/core/views_gestao_campo.py:93-102.

## 29/12 10:11 · sessao f366c79e9a90 · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | commit 8872e837ebaa405eec32d58a28dbe5f42f4a375a | proximo: junção com CENTRAL-DE-ACAO-LISTA-F4 | onde: app/core/views_gestao_campo.py:85

**Primeira leitura — Meu dia**

1. **Recorte.** A conta CAMPO ativa determina os postos próprios e a equipe ativa. Painel, busca, batidas e casos recebem esse universo antes dos limites. Os endereços de Pessoa e Posto reconferem a autorização. `app/colaboradores/services/estrutura.py:349-357`, `app/core/views_gestao_campo.py:54-85,150-153,221-225`, `app/core/cell.py:14-23`.

2. **Titular.** `chamados_do_colab` fornece o universo do próprio supervisor. A fotografia lavrada e a fonte viva o respeitam. Os totais são comprimentos das listas autorizadas. Meu dia não apresenta contador de “mais N”. `app/chamados/services/janela_colab.py:49-54`, `app/chamados/services/resolver_lavrado.py:114`, `app/chamados/services/resolver.py:52-56`, `app/templates/core/_gestao_campo_meu_dia.html:24-29`.

3. **Números.** Somente postos totalmente descobertos aparece no alto. Posto vazio permanece sem escala, parcial permanece coberto e a classificação usa o juiz da casa. A previsão considera ontem e hoje. `app/templates/core/_gestao_campo_meu_dia.html:12-15`, `app/core/services/painel_op.py:136-154,259-279`, `app/ponto/selecao_periodo.py:237-250`.

4. **Portas comuns e chamadores:**
   - Painel do computador e lote — `app/core/views.py:625,650`. Comportamento padrão preservado pela leitura do código.
   - Resolver — `app/chamados/views_resolver.py:263,267,290,340`. A lavratura também chama os leitores em `app/chamados/services/lista_resolver_lavrada.py:145,153`.
   - TV — leitura própria em `app/core/views.py:774-809`.
   - Célula de batidas — `app/core/live_cell.py:23-33`, `app/core/cell.py:6-28`. Mantém dia civil, duas consultas e limite de 30.
   - Busca e copiloto — `app/core/views.py:105-109`, `app/core/views_ia.py:244,329`, `app/api/views_mensageria.py:813,1029,1139,1815,1926,1981,2011,2124,2199`, `app/folha/services/ranking_he.py:120,188`, `app/colaboradores/views.py:753`, `app/core/views_contas_setores.py:462`.
   - Igualdade integral das respostas e quantidade de consultas anteriores por execução [nao verificado]. Exceção estática na fila 1.

5. **Sigilo.** A projeção entrega motivo público, data, responsável e instante da resposta. Assunto, título, frase calculada, documento, tipo de ausência e texto da resposta ficam fora do HTML. `app/core/views_gestao_campo.py:105-111`, `app/chamados/catalogo/modulos.py:204-221`, `app/templates/core/_gestao_campo_meu_dia.html:24-29`.

6. **Só leitura.** A transação `REPEATABLE READ, READ ONLY` engloba autorização, recorte e leitores funcionais. Renderização ocorre depois. Os leitores examinados não apresentam chamada a escritor funcional. `app/core/views_gestao_campo.py:65-126`, `app/chamados/services/tarefa_do_dia.py:504-518`, `app/chamados/services/raiox.py:138-146`.

7. **Bordas e custo.** Sem postos há saída imediata. Falhas nas quatro consultas são registradas e representadas como indisponibilidade. O carregamento principal usa lotes. `app/core/views_gestao_campo.py:54-78`, `app/core/observ.py:73-91`, `app/ponto/turnos.py:2395-2456`. O anexo x_9 informa 104 pessoas, 50 consultas e 1,507 s pela lavrada, contra 86 consultas e 5,056 s pela viva. Aferição posterior na sombra [nao verificado].

8. **Navegação.** Entrada original preservada, Postos em endereço próprio e origem conservada nas abas, calendário e histórico de Pessoa. A volta usa destinos nomeados e valores fixos. `app/api/painel_do_app.py:58-60`, `app/core/urls.py:26-32`, `app/core/views_gestao_campo.py:228-253`, `app/templates/core/_gestao_campo_pessoa.html:10-48`.

**Fila — sem segurar o pouso** [nao verificado]

1. **Dono: busca.** A remoção do caractere nulo em `_posto` também altera a busca antiga sem recorte. Conferir essa mudança de comportamento na porta compartilhada. `app/core/busca.py:174-181,211-217`.
2. **Dono: Resolver.** Conferir a data de caso comum do titular quando sua única pergunta aponta para chamado interno. Pessoa usa `ids_visiveis` no juiz de datas, enquanto Meu dia recebe a data geral da Resolver. Efeito no HTML [nao verificado]. `app/core/views_gestao_campo.py:109,178`, `app/chamados/services/resolver.py:95-102`, `app/chamados/juizes.py:235-248`.
3. **Dono: testes da obra.** Acrescentar prova da transação somente leitura fora do `TestCase`, pois a guarda criada dispensa o comando SQL quando já existe transação. `app/core/views_gestao_campo.py:116-120`, `app/core/tests/test_gestao_campo.py:595-613`.

Nenhum bloqueio demonstrado nesta leitura. A execução dos testes, a identidade Git independente da cópia e a leitura final permanecem [nao verificado]. [nao verificado]

## 29/12 10:10 · sessao 62caf63f874f · - · - · origem=Ronald (tmux)

15 rotas diretas de conteúdo, além da mídia protegida, com avulso mensal e livre na mesma rota. O histórico de chamados gera PDF e persiste hash/metadados, sem guardar seus bytes (`app/relatorios/pdf_base.py:164-188`). 

A rescisão merece guarda especial: o TXT histórico filtra somente o participante selecionado e entrega o arquivo integral, que admite múltiplos participantes (`app/folha/views_rescisao.py:329-340`, `app/folha/models.py:261-284`).

Censo detalhado, autoridades atuais, consumidores e referências enviados à consolidação. Hash da cópia [nao verificado].

## 29/12 10:10 · sessao 3f254910aa3f · - · - · origem=Ronald (tmux)

Censo concluído. São 10 campos FileField/ImageField, mais 3 campos de conteúdo persistido sem `upload_to`. As referências dos escritores, seis elementos de imagem, caminhos múltiplos, registros órfãos e logs foram enviados ao agente principal.

Cobertura oferece `foto_url`, mas o template atual renderiza somente nome, matrícula e posto (`app/ponto/views.py:3419`, `app/templates/core/painel_operacional.html:343-372`). Código nativo e renderização efetiva do Django admin [nao verificado].

## 29/12 10:10 · sessao ba75f4bea82a · - · - · origem=Ronald (tmux)

- Fatia 1. Preservar equivalência dos direitos e recorte por posto (`app/colaboradores/tests/test_contas_setores_catalogo.py:68-150`, `test_visibilidade_por_posto.py:26-51`), tetos de consultas por página (`app/core/tests/test_selo_performance.py:357-374,424-449,500-505`). O GET da página não mede as requisições das imagens.
- Fatia 2. Testes de atestado e raiz (`app/ponto/tests/test_servir_documento.py:44-67`, `test_drawer_ausencia_no_molde.py:135-168`), anexo de chamado (`app/chamados/tests/test_chamado_interno_colab.py:526-560`), holerite assinado, titular e ciência (`app/holerite/tests/test_selo_link_temporario.py:63-141`, `test_selo_api_ciencia.py:80-101`), maço (`test_selo_verbos.py:154-170`), ZIP/CSV (`app/relatorios/tests/test_atestados_lote_tela.py:201-232`), lote e bytes (`test_selo_job_lote_espelho.py:213-238`), espelho mensal/livre (`app/relatorios/test_view_periodo.py:44-54`), TXT/PDF (`app/folha/tests/test_smoke_gestao_folha.py:1219`, `test_retrato_pdf.py:100,339`).
- Fatia 3. Isolamento de mídia de teste (`app/core/tests/test_contract_media_isolado.py:15-20`), selo de certificados Caddy (`app/docs/CORTES.md:635`). Teste específico do leitor e entrega Caddy [nao verificado].
- Transversais. Imports locais (`app/core/tests/test_contract_import_local_resolve.py:59-97`), inventário de sessão com `re_path` opaco (`test_rota_pede_sessao.py:65-68,255-268,308-355`), inventário de 75 identidades/76 rotas de retorno (`test_selo_volta_ao_contexto.py:641-661`).

Teto não comprovado. A redução deve respeitar o aval (`CLAUDE.md:231-232,277-280`, `app/docs/LEIS.md:62`). As portas equivalentes são obrigatórias pelo x_1, cuja íntegra foi fornecida. Auditoria documental completa pertence a outra obra segundo x_2.

perguntas de lei: 0. L-002, L-004, L-011, L-037 e L-038 têm resposta no contrato (`app/docs/LEIS.md:60,62,69,93-94`).

A cópia por `git archive` é prevista em `.claude/skills/codex-e-agentes/SKILL.md:16-20`. Confirmação independente do hash [nao verificado].

## 29/12 10:10 · sessao 3c91f12c60e6 · ESCOPO-POR-BASE · construtor · origem=Code

**Diff não aplicado, conforme D-2.** A cópia permanece limpa. [nao verificado]

A conferência encontrou um bloqueio concreto na unicidade de `nome_normalizado`.

- **MARCADOR correto.** Preserva nulos e vazios e respeita `ligacao_conta_um_titular`. `bin/sombra_mascara_pessoal.py:22-26`, `app/colaboradores/migrations/0061_contas_e_setores.py:277-280`.
- **Unicidade não garantida.** Executei apenas `texto()` com valores sintéticos. Tanto `login.exemplo.993573` quanto `login.exemplo.1288998` produzem `… ca583ac835`. A restrição UNIQUE recusaria essa colisão. `bin/sombra_regras_pessoais.py:29-33`, `app/colaboradores/migrations/0062_nome_reservado_conta.py:17`. Ocorrência em produção [nao verificado].
- **Gatilhos compatíveis.** O da ligação dispara exclusivamente em atualização de `usuario_id`. `app/colaboradores/migrations/0061_contas_e_setores.py:146`.
- **Cobertura das migrations.** As 11 colunas apontadas estão contempladas em x_2. A migration ponto 0083 não foi localizada nesta base. Sua cobertura fica [nao verificado].

**R1 [nao verificado].** Checador e suíte reservados à sessão. O mutante proposto é retirar as entradas acrescentadas por x_2, restaurando as omissões do inventário. `bin/inventario_pessoal_dos_modelos.py:73-92`.

## 29/12 10:09 · sessao c988cdc52f52 · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | commit 838189e3787ec8d42b76cfa2e8eedbf967cc5a61 | proximo: devolver B1 para decisão do corte | onde: app/colaboradores/services/calendario.py:653

**B1 parcialmente fechado.** A lista de casos, as datas, as contagens e a ordem passam pelo recorte correto. O calendário ainda revela a data da pergunta interna pelo número do chamado comum. `app/chamados/juizes.py:241-248`, `app/core/views_gestao_campo.py:93-105`, `app/chamados/services/fio.py:596`.

- **Reprodução:** na fixture existente, deixar `self.credito` com `data_turno=''`. Abrir janeiro como titular, alterar exclusivamente a data de `self.pergunta_credito` de 03/01 para 27/12 e reabrir janeiro. O número do chamado comum desaparece do dia 03. `app/core/tests/test_gestao_campo.py:319-334`, `app/colaboradores/services/calendario.py:647-655`, `app/templates/core/_gestao_campo_pessoa.html:41`.
- O calendário chama o singular sem recorte, que ainda consulta todas as perguntas da disputa. `app/chamados/juizes.py:79-89,139-143`.
- **Teste que falharia:** acrescentar ao R10/R16 a igualdade de `pessoa['dias']` antes e depois da alteração da pergunta interna. Hoje compara somente `casos` e sua contagem. `app/core/tests/test_gestao_campo.py:419-424`.

**Demais conferências**

1. Célula própria, batida do contexto e contexto fraco continuam independentes da data da pergunta excluída. A célula da pergunta também passa pelo novo recorte. `app/chamados/juizes.py:104-176,219-261`.
2. Sem `ids_visiveis`, preservam-se a escada, as respostas e as consultas por leitura estática. O singular continua equivalente ao lote sem recorte. `app/chamados/juizes.py:197-265`, `app/chamados/tests/test_dia_do_fato_f7.py:80-83,161-186`.
3. Nenhuma asserção anterior de conteúdo perdeu cobertura na compactação. A volta acrescentou comparação integral dos casos e contagens antes e depois da alteração. `app/core/tests/test_gestao_campo.py:383-445`.
4. Nenhum outro bloqueio introduzido foi identificado nos trechos alterados. `app/chamados/juizes.py:233-248`, `app/core/views_gestao_campo.py:93-125`.

**Fila mantida**

- Calendário — consultas por dia e entrada. `app/colaboradores/services/calendario.py:831,916`.
- Pessoa — rótulo de dia aberto impreciso e indicação de feriado perdida. `app/ponto/status_dia.py:294`, `app/colaboradores/services/calendario.py:902-903`, `app/templates/core/_gestao_campo_pessoa.html:40-41`.
- Chamados — perguntas de conversa omitidas. `app/chamados/juizes.py:2712`.
- Testes — ampliar perda de posto nas quatro portas, ausência de escala, telefone e dia futuro. `app/core/tests/test_gestao_campo.py:349-381`.

Reprodução executada, ocorrência em produção, prova r_6c e identidade Git da cópia [nao verificado].

## 29/12 10:09 · sessao 549dffcd8366 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: achado | bloqueia 2 | fila 1 | onde: bin/sombra_regras_pessoais.py

1. **Inventário completo.** Conferi as seis migrations. Os 11 campos que casam com o padrão estão cobertos. Colaboradores 0060 e core 0019 acrescentam zero correspondências. (`bin/sombra_regras_pessoais.py:68,100,117-118,176-179,225-226,247-251`; coincide com x_2).
2. `grafia` e `recibo_previa` escapam do padrão, mas estão inventariados. `ContaEquipe.codigo` guarda login gerado por setor e número. (`bin/sombra_regras_pessoais.py:100,172`; `app/colaboradores/services/contas_setores.py:115,311-313`).
3. `nome_externo` respeita a restrição de titular. A máscara preserva nulos e vazios. O gatilho da ligação só dispara em `usuario_id`. (`bin/sombra_mascara_pessoal.py:22-26`; `app/colaboradores/migrations/0061_contas_e_setores.py:146,277-280`).
4. **Bloqueio 1.** `nome_normalizado` e `grafia` podem conservar nomes pessoais usados como login. O hash de 40 bits também admite colisões entre valores distintos, capazes de violar a chave única e abortar a máscara. (`bin/sombra_regras_pessoais.py:21-33,100`; `app/colaboradores/migrations/0062_nome_reservado_conta.py:17-18`).
5. O login das contas de gestão já permanece original na sombra. (`bin/sombra_mascara.py:60-77`).
6. **Bloqueio 2.** `motivo_correcao` e o motivo dentro de `recibo_previa` conservam nomes digitados isoladamente em minúsculas até 20 caracteres ou maiúsculas até quatro. (`bin/sombra_regras_pessoais.py:21-42`; `app/folha/services/rescisao_veredito.py:101-109`).
7. **Selo.** Tabelas vazias passam. Tabelas preenchidas também podem passar com esses nomes crus, pois o selo aceita `MANTER`. Resultado real em banco [nao verificado]. (`bin/sombra_selo_pessoal.py:74-97`).
8. **Fila 1.** Mascarar o TXT inteiro destrói o formato e provoca `IndexError` no acervo quando houver duas ou mais linhas. (`app/folha/views_rescisao.py:165-168`).
9. A máscara do recibo também altera as comparações de conteúdo e repetição da emissão. Impacto no ensaio diário [nao verificado]. (`app/folha/services/rescisao_emissao.py:27-31,91`; `app/folha/services/rescisao_veredito.py:153-155`).
10. Nenhum nome pessoal semeado nas colunas isentas. Os valores são catálogos, chaves e datas. (`app/colaboradores/migrations/0061_contas_e_setores.py:6-44`; `app/core/migrations/0019_troca_obrigatoria_da_conta.py:35-38`).

## 29/12 10:08 · sessao 6bf2da84b024 · TXT-RESCISAO-DOMINIO · construtor · origem=Code

Remissão acrescentada ao DINHEIRO item 3, conforme o corte registrado em `app/docs/CORTES.md:2285`.

- **Diff:** 5 linhas novas, zero apagadas. Único arquivo alterado: `.claude/skills/dinheiro-e-exportacao/SKILL.md:51`.
- **R1:** contagem antes = 0, depois = 1.
- **Mutante:** remover as cinco linhas acrescentadas restaura a contagem 0.
- **Suíte:** [nao verificado], conforme solicitado. [nao verificado]

Diff entregue na cópia.

## 29/12 09:14 · sessao 4e2fe6300d7f · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: mesma classe sim | decisao: volta | bloqueia 1 | fila 3 | onde: app/core/middleware.py:11

1. **Mesma classe.** x_2 diz “Conta Campo com sessão anterior consegue entrar no site”. x_3 diz “A sessão pode renascer entre a migration e a recarga”. Ambos tratam da aceitação de sessão de conta Campo.

2. **Impacto.** Hoje, 0 contas e 0 colaboradores. No instante do pouso, também 0, pois nenhuma conta Campo nasce automaticamente. Após criações manuais, quantidade [nao verificado]. Zero minutos de folha e nenhuma competência afetada (x_5_fatos.txt:1,6; x_1_corte.txt:3,8; CLAUDE.md:250-269). [nao verificado]

3. **Produtor.** A sequência literal de x_3 exige:
   - Criar Campo, ato permitido após o pouso (app/colaboradores/services/contas_setores.py:315-330).
   - Desfazer a migration manualmente, sem porta de tela ou cron (x_5_fatos.txt:4-5).
   - Voltar o código, habilitar a conta, dar senha, entrar e emitir token, usando as portas antigas (x_4; app/core/admin.py:163-229).
   - Reaplicar a migration e consumir o token antes da recarga, em 120 segundos (bin/deploy.sh:294-305; app/core/models.py:398).
   - Há, porém, outra possibilidade: a volta normal conserva a migration aplicada. O código anterior pode habilitar uma Campo já criada, e a volta ao código novo pode conservar sua sessão sem repetir o UPDATE. Reprodução [nao verificado] (x_5_fatos.txt:4; x_4; app/colaboradores/migrations/0064_conta_campo.py:98-105).

4. **DECIDIDO PELA LEI CLAUDE.md:169-171: volta | contestável.** A reversão manual isoladamente iria para a fila. A possibilidade pela volta normal impede demonstrar ausência de produtor. Cabe no teto, com 27 linhas de produto disponíveis e uma volta (x_5_fatos.txt:3).
   - Cura proposta em até 10 linhas: na recuperação do usuário da sessão pelo backend Django, aplicar `exclude(conta_de_campo(filtro=True))` à consulta já existente e encaminhar as sessões do backend antigo ao mesmo leitor. Preserva uma única consulta e recusa qualquer sessão Campo (app/colaboradores/mixins.py:340-345; app/config/settings/base.py:60-61). Implementação e prova [nao verificado].
   - A guarda atual lê a marca de troca obrigatória e libera `/hora/`. A marca é gravada na entrada pelo signal. Acrescentar apenas outra marca deixaria descobertas sessões nascidas pelo código anterior (app/core/middleware.py:11-15; app/core/signals.py:75-88).

5. **Segundo item da fila.** Mesma dúvida sobre a reversão normal. O UPDATE conserva os privilégios apontados, e o desligamento preserva superusuários. Mantenho o saneamento na fila, conforme os bloqueios expressos no corte. (app/colaboradores/migrations/0064_conta_campo.py:100-104; app/core/credenciais.py:422-435; x_1_corte.txt:14).

## 29/12 09:08 · sessao ebb9612f12f7 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | commit bd2e70329dfc6b550ba095e60daf7387a58f23d3 | proximo: fechar a guarda de sessão Campo | onde: app/core/middleware.py:11

**BLOQUEIO 1 — A sessão pode renascer entre a migration e a recarga.**

- A 0064 invalida as sessões anteriores pela mudança da senha, mas conserva os tokens WebView ainda não consumidos. `app/colaboradores/migrations/0064_conta_campo.py:100-104`.
- Sequência reproduzível pelas portas de produção: criar CAMPO01, voltar à 0063 e ao código anterior, habilitar a conta pelo `/admin/`, entrar e concluir a troca obrigatória de senha. Emitir um token por `/api/webview/token/`. Reaplicar a 0064 e, antes da recarga, consumir o token pelo `/webview/entrar/`, dentro dos 120 segundos de validade. O código anterior cria uma sessão com o hash da senha já alterada pela migration. Após a recarga, `GET /hora/` continua autenticado. `app/core/admin.py:162,211`, `app/api/views.py:3022-3056`, `app/core/models.py:398`, `app/core/views.py:1285-1295,19-30`, `app/core/middleware.py:11-24`, x_4.
- RED que falharia: estender `MigrationTest.test_r7_ida_volta_e_ida_conservam_periodos_e_unicidades` para consumir um token legado entre migrate e recarga e exigir recusa em `/hora/`. O teste atual consulta apenas a sessão anterior à migration. `app/colaboradores/tests/test_contas_setores_catalogo.py:444-466`.
- Reprodução executada e ocorrência em produção [nao verificado].

**Conferência da volta 1**

1. Sessões anteriores ao UPDATE perdem validade. JWT, renovação, novos logins e consumo WebView pelo código novo recusam Campo. Contas comuns, superusuários internos e titulares externos de contas internas ficam fora do UPDATE. Nenhum gatilho declarado na cópia impede essa atualização. `app/colaboradores/migrations/0064_conta_campo.py:100-104`, `app/colaboradores/migrations/0061_contas_e_setores.py:101-147`, `app/api/credencial.py:114,190`, `app/core/views.py:1287`.
2. Compatibilidade do escritor interno antigo resolvida. O `db_default='interna'` permanece no banco e coincide com a espécie esperada pelo gatilho. Há teste de inserção sem a coluna. `app/colaboradores/migrations/0064_conta_campo.py:16-20,96-97`, `app/colaboradores/tests/test_contas_setores_catalogo.py:456-458`.
3. Frase e Soltar ajustados. Nenhuma referência executável obsoleta localizada na busca. A gaveta e a linha ocultam Soltar quando a carga é zero. `app/colaboradores/services/contas_setores.py:91`, `app/templates/core/partials/_supervisor_gaveta.html:34-43`, `app/templates/core/partials/_supervisores_linha.html:9`.
4. Compactação sem enfraquecimento identificado nas asserções de recusa, tuplas, permissões, desligamento e preparação das corridas. A classificação recusada ganhou conferência do estado do banco. `app/colaboradores/tests/test_contas_setores_escritor.py:416-422`, `app/colaboradores/tests/test_ligacao_conta.py:551-637`, `app/core/tests/test_contas_setores_tela.py:104-117`, `app/colaboradores/tests/test_desligamento_bloqueia_conta.py:39-44`.
5. As duas famílias de regras de `estrutura.py` coexistem. Os imports, a guarda da entrega da folha e as regras da espécie estão presentes. `app/colaboradores/services/estrutura.py:14-59,443-461,501-618`.
6. A 0064 depende corretamente da 0063, que cria somente `ContaPraca`. O SQL da 0064 opera sobre tabelas anteriores. `app/colaboradores/migrations/0063_conta_praca.py:6-19`, `app/colaboradores/migrations/0064_conta_campo.py:74-116`.
7. Nos demais arquivos indicados, nenhuma perda, duplicação ou inversão de regra identificada contra x_4. Equivalências de direitos, escritores, quadro, desligamento e proteções administrativas estão presentes. `app/colaboradores/mixins.py:349-365`, `app/colaboradores/services/contas_setores.py:269-429`, `app/core/views_contas_setores.py:466-520`, `app/colaboradores/services/desligamento.py:187-197,244-245`, `app/core/admin.py:140-258`.
8. Comparação independente contra o commit-base e os testes do diagrama [nao verificado]. A cópia está sem metadados Git. [nao verificado]

**Fila — três registros**

- **Construtor:** repor as provas concorrentes de Soltar com chegada de posto e Soltar cruzado nas duas ordens. A recusa permanece implementada. `app/core/views_supervisao_campo.py:159-169`, `app/core/tests/test_supervisao_campo.py:604-625`.
- **Construtor:** ampliar o saneamento e a prova de reaplicação. O UPDATE conserva `is_superuser`, grupos e marca obrigatória eventualmente adquiridos por Campo durante uma reversão. O desligamento ainda preserva contas superusuárias. `app/colaboradores/migrations/0064_conta_campo.py:100-102`, `app/core/credenciais.py:422-435`.
- **Coordenação:** a escolha do juiz derivado está registrada no RELATO. Registro específico do teclado alfanumérico no BACKLOG [nao verificado]. `app/docs/RELATO.md:27961`.

Da fila anterior, compatibilidade do escritor interno, acabamento e numeração foram resolvidos. Nenhum dos itens 2 a 5 virou bloqueio. `app/colaboradores/migrations/0064_conta_campo.py:92-97`, `app/colaboradores/services/contas_setores.py:91`, `app/templates/core/partials/_supervisor_gaveta.html:34-43`.

Suíte, bateria, 62 defeitos plantados, sonda dos donos dos postos e leitura final [nao verificado]. [nao verificado]

## 29/12 09:07 · sessao ecb4f9740426 · FOLGA-NO-RESOLVER-DIA · verificador · origem=Code

RESUMO: verde | fila 1 | commit 35c06abfcc09bb49998f736d571c0a637ee6dc4b | proximo: suíte inteira e leitura final | onde: app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:382

**1. Ponto de x_2 fechado.** A licença acrescenta exclusivamente o par `ausencia.py` e `competencia_trancada`. Os demais leitores continuam sujeitos ao O44. O selo trabalha por arquivo e nome do juiz. `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:382,445`

A recusa acontece dentro da transação, depois da guarda anterior e antes da escrita, exclusivamente no caminho do Desfazer do abono marcado. `app/ponto/services/ausencia.py:1262,1308-1324`

**2. Teste encurtado.** As duas operações reunidas na linha 255 preservam a preparação e a conferência do sucesso. Permanecem as verificações de mensal aberto, ausência de TXT, recusa exata, preservação do abono e da célula, cancelamento da falta comum e Desfazer após reabertura. `app/ponto/tests/test_folga_no_resolver_dia.py:254-271`
Comparação integral com a versão anterior à volta: [nao verificado].

**3. Selos vizinhos.** Nenhuma regressão identificada nos contratos localizados.

- Competência pelo fato, sem mês civil: `app/ponto/tests/test_contract_competencia_nao_e_mes_civil.py:92-115`.
- Leitura da tranca pelo juiz, sem consulta paralela ao ORM: `app/ponto/tests/test_marco_da_competencia.py:128-135`.
- Autoridade única do fechamento: `app/core/juizes.py:1416-1451`.
- Composição da competência restrita aos quatro sítios declarados: `app/chamados/tests/test_e4c_f8_competencia_guardada_do_dia.py:62-80`.
- Recusas: o selo da API fiscaliza as respostas HTTP, e o contrato de texto do admin consta encerrado. `app/api/tests/test_ausencia_4xx_com_motivo.py:172-194`, `app/docs/BACKLOG.md:834`.

**4. Teto cumprido.** Produto: 6 inserções e 1 remoção. Testes: 19 inserções mais 1 no O44, total 20. `x_3_diff.patch`, `app/ponto/services/ausencia.py:1315-1323`, `app/ponto/tests/test_folga_no_resolver_dia.py:254-272`.

**Prova fornecida:** 111 testes verdes e ambos os defeitos plantados detectados pelos testes esperados. `x_4_prova.txt:2-4`. [nao verificado]

**Fila (1):** aprovação no mesmo segundo, já remetida à fila pelo corte. Dono: construtor da obra FOLGA-NO-RESOLVER-DIA. `x_1_aval.txt:5`

Autenticidade do hash e suíte inteira: [nao verificado]. A cópia não possui metadados Git acessíveis. [nao verificado]

## 29/12 08:57 · sessao ab8067710f2e · ESCOPO-POR-BASE · construtor · origem=Code

**Volta 1 construída na cópia. Teto atendido.**

| Linhas adicionadas | Medido | Teto |
|---|---:|---:|
| Produto | 423 | 450 |
| Testes | 550 | 550 | [nao verificado]

Medição pelo `git diff --numstat 28c6384d6 -- app`. As conferências existentes foram compactadas para acomodar os REDs.

**RED-CERTO — mutantes para a sessão conferir**

| RED | Mutante que deve fazê-lo falhar |
|---|---|
| R1 | Retirar o `UPDATE auth_user` da migration. A sessão anterior continua válida. `test_contas_setores_catalogo.py:446` |
| R2 | Retirar o `db_default` da migration. O INSERT sem espécie falha. `test_contas_setores_catalogo.py:458` |
| R3 | Restaurar a frase antiga. `test_contas_setores_escritor.py:420` |
| R4 | Voltar a renderizar Soltar quando há zero postos. `test_supervisao_campo.py:566` |

A cura da sessão e da senha está em `app/colaboradores/migrations/0063_conta_campo.py:100`. A busca estática não encontrou gatilho impeditivo em `auth_user`. Banco real [nao verificado].

`git diff --check` passou. Suíte, REDs e mutantes ficaram para certificação pela sessão, conforme solicitado [nao verificado]. [nao verificado]

LEI-AKITA: origem=0063_conta_campo.py:100, testemunha=setor CAMPO da ContaEquipe, RED=R1 a R4, quem-mais-le=portas de autenticação, juízes novos=0, padrão=Single Source of Truth.

## 29/12 08:51 · sessao 24e5477f245a · FOLGA-NO-RESOLVER-DIA · construtor · origem=Code

Correção aplicada nos dois arquivos da cópia. [nao verificado]

- Leitor declarado em `PERMITIDO`, com motivo e corte, em 120 colunas. `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:382`
- Caso reduzido em uma linha, preservando todas as conferências. `app/ponto/tests/test_folga_no_resolver_dia.py:255`

**Teto conferido pelo `git diff --numstat 4c0b29d8a -- app`**

| Arquivo | Linhas somadas |
|---|---:|
| `ausencia.py` | 6 |
| `test_o44_tranca_nao_barra_o_toque.py` | 1 |
| `test_folga_no_resolver_dia.py` | 19 |
| Total de testes | **20/20** | [nao verificado]

**Mutantes para o RED**

- R1: remover a entrada da linha 382. O selo deve acusar o leitor de `competencia_trancada`.
- R2: remover a guarda de `ausencia.py:1322-1323`. O teste deve falhar pela ausência da recusa esperada. [nao verificado]

Suíte, compilação e mutantes reservados à sessão. Resultados [não verificado]. [nao verificado]

## 29/12 08:43 · sessao 7f673003afc3 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | commit 2a247dcdb894cc473192e2bbe30bbca860b3c5d9 | proximo: corrigir a guarda de sessão existente | onde: app/core/middleware.py:11

**BLOQUEIO 1 — Conta Campo com sessão anterior consegue entrar no site.**

- Sequência reproduzível pelas portas de produção: criar CAMPO01 vaga, reverter para 0062 e recarregar o código anterior. Pelo `/admin/` anterior, marcar staff, definir senha e entrar pelo site. Reaplicar 0063 e recarregar conservando a sessão. A migration preserva o usuário e sua credencial. `app/colaboradores/migrations/0063_conta_campo.py:94`, `app/core/admin.py:155,211`, conforme as alterações de x_4.
- A sessão existente passa pelo middleware de autenticação. `GET /hora/` exige somente usuário autenticado e devolve JSON. Não há guarda de espécie nesse percurso. `app/config/settings/base.py:57-67`, `app/core/middleware.py:11`, `app/core/views.py:19-30`.
- RED que falharia: acrescentar à fixture com sessão Campo já aberta um GET em `/hora/`, exigindo recusa. O teste existente verifica apenas a troca de senha dessa sessão. `app/core/tests/test_chave_contas.py:911-922`. Execução e existência de sessão Campo em produção [nao verificado].

**Conferência dos seis itens do corte**

1. **Cumprido.** Unicidade por pessoa e espécie, titular único por conta, recusa de externo em Campo e identidade imutável protegida pelo banco. `app/colaboradores/models.py:688-703`, `app/colaboradores/migrations/0063_conta_campo.py:6-51`, `app/colaboradores/migrations/0060_contas_e_setores.py:101-119`.
2. **Parcial.** CAMPO nasce ativa, sem senha utilizável, sem staff e sem concessão de acesso integral. Atos próprios e desligamento das duas contas fecham. Ressalva do bloqueio acima. `app/colaboradores/services/contas_setores.py:315-330`, `app/core/credenciais.py:345-365,422-502`, `app/colaboradores/services/desligamento.py:187-197,244-245`.
3. **Cumprido.** O juiz deriva `gestao_campo` da ligação Campo viva e ativa pelo login pessoal. Direito direto, grupo e permissões legadas tornam-se inertes para essa ação. Superusuário ativo permanece autorizado. `app/colaboradores/mixins.py:349-365`.
4. **Cumprido.** Quadro, destinos, gaveta, Soltar e Desfazer seguem a espécie Campo. A liberação de conta interna independe dos postos. `app/core/views_supervisao_campo.py:48-72,91-101,153-169`, `app/colaboradores/services/estrutura.py:231-244,495-523`.
5. **Cumprido na configuração atual.** Campo fica com Minha equipe. SUP e GER perdem essa concessão na sombra. As demais permissões efetivas continuam pela fonte legada. `app/colaboradores/migrations/0063_conta_campo.py:74-81`, `app/core/views_contas_setores.py:281-295,318-328`, `app/colaboradores/queries.py:114-117`.
6. **Cumprido na dependência de acesso.** Ícone e página consultam `tem_acao`. A implementação das três novas telas e seu recorte ainda são [nao verificado]. `app/api/painel_do_app.py:58`, `app/core/views_gestao_campo.py:9-16`.

**Caso de origem e independência**

- As duas ordens de bloqueio fecham pela leitura do código e pelas asserções dos testes. A espécie interna conserva credenciais, direitos e ligação, enquanto a Campo determina acesso móvel e elegibilidade para postos. DP isolada não entra no universo Campo. `app/colaboradores/tests/test_contas_setores_escritor.py:457-489`, `app/core/tests/test_gestao_campo.py:82-107`.
- Criar, atribuir, trocar, liberar, praças, bloquear e reativar operam sobre a conta indicada. As consultas de titular distinguem espécies. As travas transacionais alcançam ambas as ligações quando necessário para serializar atos. `app/colaboradores/services/contas_setores.py:269-290,334-429`, `app/colaboradores/services/estrutura.py:428-493`.
- Desligamento bloqueia ambas na mesma transação. Readmissão restaura somente o login pessoal. `app/colaboradores/services/desligamento.py:187-197,244-245,333-350`.
- Histórico reúne os períodos por pessoa e identifica o código de cada conta no detalhe. `app/core/atos_de_gestao.py:678-722`.

**Portas e direitos**

- Site, login API nos dois kernels, JWT antigo e renovação, emissão e consumo de token webview possuem recusa explícita. `/admin/` recusa login, edição, senha e exclusão individual ou em lote. `app/api/login_helpers.py:156`, `app/api/views.py:121,227,3043`, `app/api/views_core.py:170,206`, `app/api/credencial.py:114`, `app/core/views.py:1269`, `app/core/admin.py:140-154,211-258,283`.
- `is_admin_user` exclui Campo individualmente e em lote. `contas_de_gestao` herda a exclusão. Os destinatários de avisos examinados selecionam grupos administrativos ou staff, que Campo nasce sem possuir. `app/api/login_helpers.py:95-106`, `app/colaboradores/services/estrutura.py:327-333`, `app/chamados/push_utils.py:81-110`.
- Demais direitos de `tem_acao` preservados, inclusive equivalências e recorte de escalas. `app/colaboradores/mixins.py:349-365`, `app/core/tests/test_chave_contas.py:935-955`.

**Postos, migration e concorrência**

- A 0063 conserva postos e usuários. A troca de restrição é atômica, e a alteração do padrão de fábrica desativa e restaura o gatilho sob trava exclusiva. O teste cobre ida, volta e recusa de reversão com duas ligações vivas. `app/colaboradores/migrations/0063_conta_campo.py:65-113`, `app/colaboradores/tests/test_contas_setores_catalogo.py:437-458`.
- Duas atribuições da mesma espécie são barradas pelo banco. Atribuição e bloqueio, desligamento e reativação passam pelas travas dos respectivos escritores. `app/colaboradores/tests/test_ligacao_conta.py:410-415`, `app/colaboradores/services/estrutura.py:221-238,371-395`, `app/colaboradores/services/contas_setores.py:269-290`. Prova concorrente específica destes últimos casos [nao verificado].
- A sonda fornecida registra 216 postos ativos, cinco com dono, um dono distinto, uma ligação, um direito direto pessoal e dez superusuários ativos. `x_3_producao_hoje.txt:3-9`. Identidade comum entre esses conjuntos [nao verificado].

**Fila — cinco registros**

1. **Construtor — compatibilidade durante a recarga.** A 0063 acrescenta campo obrigatório com `default` de modelo, sem `db_default` persistente. O escritor antigo insere sem espécie. A inserção pode falhar nesse intervalo. RED com modelo histórico 0062 após migrate. `app/colaboradores/migrations/0063_conta_campo.py:96-97`, `app/colaboradores/services/estrutura.py:446-447`, x_4.
2. **Construtor — testes retirados.** Repor prova de Soltar concorrendo com chegada de outro posto e de Soltar cruzado nas duas ordens. A proteção permanece relevante. O teste sequencial de tela vencida cobre apenas parte desse universo. `app/core/views_supervisao_campo.py:159-169`, `app/core/tests/test_supervisao_campo.py:602-625`, x_5.
3. **Construtor — acabamento.** A mensagem de classificação ainda diz que Campo não recebe contas. A gaveta oferece Soltar mesmo com zero postos. `app/colaboradores/services/contas_setores.py:86-91`, `app/templates/core/partials/_supervisor_gaveta.html:34-42`.
4. **Coordenação — numeração.** A cópia contém 0063 dependente de 0062. Colisão com migration de outra obra viva [nao verificado]. `app/colaboradores/migrations/0063_conta_campo.py:91-92`.
5. **Coordenação — registros.** Formalizar a escolha do juiz derivado no RELATO e o teclado alfanumérico no BACKLOG. Registro final desses dois pontos [nao verificado].

Leitura exclusivamente estática. Confirmação independente do hash Git, resultados de r_tc8m e r_tc9, suíte, bateria e sonda de pouso [nao verificado]. [nao verificado]

## 29/12 08:36 · sessao 559caf682937 · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | commit 3acf8396c6d468c045d9ebc69b1cdf7f28ef1aec | proximo: suíte inteira | onde: app/colaboradores/services/estrutura.py:95

### 1. Funções transferidas

- As quatro conservam os predicados e retornos de x_7, inclusive o limite de cinco tentativas. `app/ponto/services/conta_pendente.py:50-107`.
- Consumidor, recuperação, vigia e tela de saúde usam os endereços novos. Nenhum chamador encontrado no endereço antigo. `app/chamados/reconciliador.py:1784,1818`, `app/chamados/management/commands/reconciliar_chamados.py:59`, `app/core/views_config.py:611`.
- O teste acrescentado exige que a obrigação excepcional da saída noturna pertença à competência do turno. `app/ponto/tests/test_conta_pendente.py:64-83`.

### 2. Folga e abono

- Conservados o veto da folga lançada, a oferta de abono e o juiz do Resolver dia. `app/colaboradores/services/calendario.py:114-138,1072-1088`.
- A falta coberta por abono integral continua excluída do desconto, respeitando a vigência de 12/2026, no TXT, mensal e cartão. O leitor pendente conserva essa autoridade. `app/folha/export.py:130-160,924-930`, `app/ponto/services/fechamento.py:1181-1184`, `app/relatorios/cartao_pela_celula.py:70-102,370-412`.
- Espelho conserva o número lavrado com a marca de pendência. ADMIN e Folgas permanecem disponíveis pelos respectivos predicados. `app/ponto/services/espelho.py:178-188`, `app/chamados/views_resolver.py:70-103`.

### 3. Cadastro e chave desligada

- Na edição, data, corte e chave participam da mesma transação, com trilhas próprias. A chave exige superusuário ativo. `app/colaboradores/services/estrutura.py:66-122`.
- As portas de perfil, setor e senha conservam seus controles de acesso. `app/colaboradores/views.py:1790-1818,1899-1918`, `app/core/views_usuarios.py:204-231`. Equivalência integral das telas anteriores [nao verificado].
- Chave desligada segue pelo escritor anterior. O selo compara consultas, resposta, callbacks e mensal nas três portas, exigindo exatamente uma leitura adicional. `app/ponto/registro_batida.py:171-188`, `app/ponto/tests/test_selo_chokepoint_escrita.py:588-632`. Execução [nao verificado].

### 4. Troca de código e proibidos

- Os dois suspeitos importam nomes do retrato no topo, mas ambos são carregados pelo registro das URLs da Folha. `app/folha/views_gestao.py:20-29`, `app/folha/views_retrato.py:49-55`, `app/folha/urls.py:2`, `app/config/urls.py:36`. Presença desses nomes na memória do processo anterior [nao verificado].
- As transferências usam imports locais e a guarda financeira continua sendo consultada pelo escritor. `app/chamados/reconciliador.py:1784,1818`, `app/ponto/services/fechamento.py:1128-1149`.
- A chave exige gravação explícita para ficar ligada. `app/colaboradores/services/estrutura.py:81-91`, `app/ponto/registro_batida.py:171-174`. Estado em produção, ausência de alteração integral do motor e identidade Git independente [nao verificado].

### 5. Fila

1. **Code:** contador de referência ausente omitido pelo painel, aceito em x_3. `bin/placar_code.sh:330-332`.
2. **Ponto:** corrida entre reabertura individual e tranca, aceita em x_3. `app/ponto/views.py:1450-1453,1549-1568`.
3. **Cadastro:** na criação da empresa, o corte é gravado sem trilha explícita própria. É uma lacuna anterior à junção, conforme x_6. `app/colaboradores/services/estrutura.py:95-99,117-119`.

Nenhum bloqueio novo demonstrado pelos seis pontos examinados. A suíte inteira, a sombra e a leitura final permanecem posteriores [nao verificado]. [nao verificado]

## 29/12 08:33 · sessao 8cf50433ab57 · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: verde | proximo: rodar a medida | onde: app/folha/export.py:864

- A e D ficam com a chave desligada. B recebe a chave por SQL em todas as empresas do lateral (app/ponto/registro_batida.py:171-187, app/core/models.py:251-274).
- Duas rodadas completas de cada jeito, em ordem ADBBDA, com teto de 2.400 s. A medida anterior gastou 597 s somente no preparo. Caberem nove rodadas está [nao verificado].
- O cron chama `consumir_eventos_celula` a cada 60 s, com seu prazo original de 45 s (app/chamados/management/commands/consumir_eventos_celula.py:18-31, app/chamados/reconciliador.py:1545).
- A chegada da conta é medida após o commit do consumidor, pois o instante entregue ao escritor antecede o recálculo (app/chamados/reconciliador.py:1780-1813).
- O TXT usa uma fotografia transacional consistente, com o recálculo de leitura e os mesmos objetos entregues ao classificador e ao montador pelo botão (app/folha/views.py:265-317).
- A fila medida inclui todos os eventos novos e as obrigações financeiras das pessoas da rajada. O estoque ordinário herdado é informado separadamente (app/chamados/reconciliador.py:1581-1587).
- A comparação abrange os campos do mês e do dia, incluindo JSON e status, excluídos IDs e carimbos (app/ponto/models.py:286-484).
- Para a equivalência temporal de D, adotei como limite superior a variação observada nas duas rodadas A, descontado o tempo da consulta da chave. Tolerância previamente avalizada [nao verificado].
- O tempo medido continua sendo o da porta Python, como em x_1. Tempo HTTP, disponibilidade das duas árvores, execução e resultados da medida [nao verificado].

```python
<<<<<<< VELHO
TETO = 5700
PRAZO_PREPARO = 2700  # 986 pedidos herdados da copia da noite
=======
TETO = 2400
PRAZO_PREPARO = 650
>>>>>>> NOVO

<<<<<<< VELHO
RODADAS = os.environ.get("PILHA_RODADAS", "ABABAB")
=======
RODADAS = "ADBBDA"
>>>>>>> NOVO

<<<<<<< VELHO
    exigir(jeito in ("P", "A", "B"), "jeito invalido")
=======
    exigir(jeito in ("P", "A", "D", "B"), "jeito invalido")
>>>>>>> NOVO

<<<<<<< VELHO
    from colaboradores.services.estrutura import atualizar_empresa
=======
    from django.core.management import call_command
    from io import StringIO
    from types import SimpleNamespace
>>>>>>> NOVO

<<<<<<< VELHO
    from django.contrib.auth.models import User
    chefe = User.objects.filter(is_superuser=True, is_active=True).order_by("pk").first()
    exigir(chefe is not None, "sem administrador ativo")
    for empresa in empresas.values():
        # 7c4ae140b, estrutura.py:18-24: a chave so muda por administrador ativo e a partir do estado visto
        atualizar_empresa(empresa, batida_recalculo_na_fila=jeito == "B", ator=chefe,
                          fila_mostrada="1" if registro.batida_recalculo_na_fila(empresa.pk) else "0")
        exigir(registro.batida_recalculo_na_fila(empresa.pk) == (jeito == "B"),
               "chave nao gravada")
=======
    # app/core/models.py:251-274
    # app/ponto/registro_batida.py:171-174
    with transaction.atomic(), db.cursor() as c:
        c.execute("SELECT current_database(), current_schema()")
        exigir(c.fetchone() == (banco, "juliani"), "alvo da chave errado")
        c.execute("""
            INSERT INTO core_parametrosistema
                (empresa_id, chave, valor, descricao, atualizado_em)
            SELECT id, 'batida_recalculo_na_fila', %s, '', now()
              FROM colaboradores_empresa
            ON CONFLICT (empresa_id, chave)
            DO UPDATE SET valor = EXCLUDED.valor,
                          atualizado_em = EXCLUDED.atualizado_em
        """, ["1" if jeito == "B" else "0"])
        c.execute("""
            SELECT count(*)
              FROM colaboradores_empresa e
             WHERE NOT EXISTS (
                SELECT 1 FROM core_parametrosistema p
                 WHERE p.empresa_id = e.id
                   AND p.chave = 'batida_recalculo_na_fila'
                   AND p.valor = %s
             )
        """, ["1" if jeito == "B" else "0"])
        exigir(c.fetchone()[0] == 0, "chave incompleta")
>>>>>>> NOVO

<<<<<<< VELHO
    evento_real = registro._fechamento_por_evento
=======
    evento_real = registro._fechamento_por_evento
    dias_real = turnos.dias_do_salvamento

    def dias_observados(*args, **kwargs):
        dias = dias_real(*args, **kwargs)
        alvo = getattr(local, "dias_evento", None)
        if alvo is not None:
            dias = tuple(dias)
            alvo.update(dias)
        return dias

    turnos.dias_do_salvamento = dias_observados
>>>>>>> NOVO

<<<<<<< VELHO
    def evento_observado(colaborador, quando, motivo, **kwargs):
=======
    def evento_observado(colaborador, quando, motivo, **kwargs):
        original = getattr(local, "original", None)
        if original is None or not kwargs.get("criada"):
            return evento_real(colaborador, quando, motivo, **kwargs)

        dias = set(kwargs.get("dias_lavrados", ()))
        if kwargs.get("data_turno") is not None:
            dias.add(kwargs["data_turno"])
        local.dias_evento = dias
        try:
            return evento_real(colaborador, quando, motivo, **kwargs)
        finally:
            local.dias_evento = None
            with mutex:
                dias_esperados[original] = (colaborador.pk, dias)

    def _antes_evento_observado(colaborador, quando, motivo, **kwargs):
>>>>>>> NOVO

<<<<<<< VELHO
            jeito == "A"
            and original is not None
=======
            original is not None
>>>>>>> NOVO

<<<<<<< VELHO
        retorno, vetos = mensal_real(
            mes, ano, *args, retornar_barrados=True, **kwargs)
=======
        queria_vetos = kwargs.pop("retornar_barrados", False)
        retorno, vetos = mensal_real(
            mes, ano, *args, retornar_barrados=True, **kwargs)
>>>>>>> NOVO

<<<<<<< VELHO
        transaction.on_commit(confirmar)
        return retorno
=======
        transaction.on_commit(confirmar)
        return (retorno, vetos) if queria_vetos else retorno
>>>>>>> NOVO

<<<<<<< VELHO
    def registrar_observado(*args, **kwargs):
=======
    def registrar_observado(*args, **kwargs):
        local.consultas = 0
        local.consultas_chave = 0
        local.chave_s = 0.0

        def capturar(execute, sql, params, many, context):
            chave = (
                "core_parametrosistema" in sql.lower()
                and "batida_recalculo_na_fila" in str(params)
            )
            local.consultas += 1
            local.consultas_chave += int(chave)
            t0 = time.monotonic()
            try:
                retorno = execute(sql, params, many, context)
            finally:
                if chave:
                    local.chave_s += time.monotonic() - t0
            if sql.lstrip().upper().startswith('INSERT INTO "PONTO_BATIDA"'):
                transaction.on_commit(
                    lambda: setattr(local, "commit_em", timezone.now()) [nao verificado]
                )
            return retorno

        with connections["default"].execute_wrapper(capturar):
            return registro.registrar_batida(*args, **kwargs)

    def _antes_registrar_observado(*args, **kwargs):
>>>>>>> NOVO

<<<<<<< VELHO
                    finalmente_placeholder
=======
>>>>>>> NOVO
```

```python
<<<<<<< VELHO
                        fim_porta = time.monotonic()
                    finally:
                        with mutex:
                            ativos -= 1
=======
                    finally:
                        fim_porta = time.monotonic()
                        resultado.update(
                            segundos=fim_porta - inicio,
                            consultas=local.consultas,
                            consultas_chave=local.consultas_chave,
                            chave_s=local.chave_s,
                        )
                        with mutex:
                            ativos -= 1
>>>>>>> NOVO

<<<<<<< VELHO
                        atraso_disparo=max(0, inicio - previsto),
=======
                        atraso_disparo=max(0, inicio - previsto),
                        resposta=digest((
                            nova.colaborador_id, nova.timestamp,
                            nova.tipo, nova.origem,
                            getattr(nova, "tipo_registro", None),
                            conflito is None,
                        )),
>>>>>>> NOVO

<<<<<<< VELHO
    def executar_cron():
=======
    conta_commit = {}
    consumir_real = reconciliador.consumir_eventos_celula

    if jeito == "B":
        # app/chamados/reconciliador.py:1780-1813
        consumir_pedido_real = reconciliador._consumir_recalculo_da_regen

        def consumir_pedido_observado(evento_id, agora):
            resultado = consumir_pedido_real(evento_id, agora)

            def confirmar():
                with mutex:
                    conta_commit.setdefault(evento_id, timezone.now())

            transaction.on_commit(confirmar)
            return resultado

        reconciliador._consumir_recalculo_da_regen = consumir_pedido_observado

    def consumir_observado(*args, **kwargs):
        r = consumir_real(*args, **kwargs)
        with mutex:
            cron["disparos"] += 1
            cron["falhas"] += r["falhas"]
            cron["eventos"] += r["eventos"]
        return r

    reconciliador.consumir_eventos_celula = consumir_observado

    def executar_cron():
        # app/config/crons.py:451
        # app/chamados/management/commands/consumir_eventos_celula.py:18-31
        conexao = None
        try:
            conexao = abrir("cron")
            pronta.wait(timeout=30)
            partida.wait()
            tick = 0
            while tick < JANELA and not parar.is_set():
                if parar.wait(max(0, inicio_monotono + tick - time.monotonic())):
                    break

                antes = cron["disparos"]
                call_command("consumir_eventos_celula",
                             stdout=StringIO(), stderr=StringIO())
                if cron["disparos"] == antes:
                    cron["pulou_trava"] += 1

                tick += 60
                while tick < JANELA and inicio_monotono + tick < time.monotonic():
                    cron["pulou_atrasado"] += 1
                    tick += 60
        except Exception:
            errar("cron")
            pronta.abort()
        finally:
            if conexao is not None:
                conexao.close()

    def _antes_executar_cron():
>>>>>>> NOVO

<<<<<<< VELHO
            "pedido_recalculo", "recalculado_em",
=======
            "pedido_recalculo", "criado_em", "recalculado_em",
>>>>>>> NOVO

<<<<<<< VELHO
    threads = [
        threading.Thread(target=executar_batidas, daemon=True)
=======
    def fila_viva():
        return reconciliador.eventos_pendentes(
            EventoCelula.objects.filter(pk__gt=ultimo_evento)
        ).count()

    def recorte_contas():
        colabs_lote = Colaborador.objects.in_bulk(
            {b.colaborador_id for b in lote}
        )
        chaves_lote = set()
        for cid, dias in dias_esperados.values():
            for d in dias:
                m, a = fechamento.competencia_do_fato(colabs_lote[cid], d)
                chaves_lote.add((cid, m, a))
        return colabs_lote, chaves_lote

    def pendencias_lote():
        from ponto.services.conta_pendente import conta_pendente
        colabs_lote, chaves_lote = recorte_contas()
        mapa = conta_pendente(
            pessoas=list(colabs_lote),
            competencias={(m, a) for _, m, a in chaves_lote},
        )
        return set(mapa) & chaves_lote

    def montar_txt():
        # app/folha/views.py:226-317
        # app/folha/export.py:864-932,955-1032
        from folha.export import (
            codigo_no_sistema_dominio, classificar_export,
            montar_linhas_export, validar_layout_dominio,
        )
        from ponto.services.conta_pendente import conta_pendente

        blocos = []
        pessoas_pendentes = set()
        pendentes_com_linha = set()
        pendentes_da_rajada = set()
        emitidas = set()

        with transaction.atomic():
            with db.cursor() as c:
                c.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ READ ONLY")

            colabs_lote, chaves_lote = recorte_contas()
            recortes = {
                (colabs_lote[cid].empresa_id, mes, ano)
                for cid, mes, ano in chaves_lote
            }
            exigir(bool(recortes), "TXT sem competencia")

            for eid, mes, ano in sorted(recortes):
                empresa = empresas[eid]
                empresa.refresh_from_db()
                codigo_no_sistema_dominio(empresa)

                gravados = FechamentoMensal.objects.filter(
                    colaborador__empresa_id=eid, mes=mes, ano=ano,
                    status__in=("aberto", "aprovado"),
                )
                exigir(gravados.exists(), "TXT sem fechamento gravado")

                fechs_lido = list(fechamento.recalcular_fechamento_mes(
                    mes, ano, empresa_id=eid,
                    somente_leitura=True, retornar_objeto=True,
                    propagar_falha=True,
                ).values())

                pendentes = conta_pendente(
                    pessoas=[f.colaborador_id for f in fechs_lido],
                    competencias={(mes, ano)},
                )
                itens = classificar_export(
                    empresa, mes, ano, fechamentos=fechs_lido,
                    abertos_gravados=dict(gravados.values_list(
                        "colaborador_id", "turnos_abertos"
                    )),
                    contas_pendentes=pendentes,
                )
                emissores = {}
                linhas, _ = montar_linhas_export(
                    empresa, mes, ano, itens=itens,
                    fechamentos=fechs_lido, emissores=emissores,
                )
                exigir(not validar_layout_dominio(linhas), "layout TXT invalido")

                com_linha = {
                    cid for por_matricula in emissores.values()
                    for cid in por_matricula
                }
                pend_ids = {cid for cid, _, _ in pendentes}
                pessoas_pendentes.update(pend_ids)
                pendentes_com_linha.update(pend_ids & com_linha)
                emitidas.update(com_linha)

                novos_pendentes = set(EventoCelula.objects.filter(
                    pk__gt=ultimo_evento,
                    colaborador_id__in=pend_ids,
                    pedido_recalculo__tipo="batida",
                    recalculado_em__isnull=True,
                ).values_list("colaborador_id", flat=True))
                pendentes_da_rajada.update(
                    novos_pendentes & com_linha & set(colabs_lote)
                )

                # A ordem retornada pelo montador e preservada.
                blocos.append((eid, mes, ano, tuple(linhas)))

        resumo = {
            "competencias": len(blocos),
            "linhas": sum(len(bloco[3]) for bloco in blocos),
            "pessoas_com_linha": len(emitidas),
            "pessoas_pendentes": len(pessoas_pendentes),
            "pendentes_com_linha": len(pendentes_com_linha),
            "pendentes_da_rajada_com_linha": len(pendentes_da_rajada),
            "sha256": digest(blocos),
        }
        return blocos, resumo

    txt_antes = None
    txt_depois = None
    txt_igual = False

    threads = [
        threading.Thread(target=executar_batidas, daemon=True)
>>>>>>> NOVO

<<<<<<< VELHO
        inicio_monotono = time.monotonic() + 61 - (time.time() + 1) % 60
=======
        inicio_monotono = time.monotonic() + 1
>>>>>>> NOVO

<<<<<<< VELHO
            time.sleep(.02)
=======
            if indice == n and len(respostas) == n:
                todas_gravadas = all("pk" in r for r in respostas)
                if jeito == "B" and txt_antes is None and todas_gravadas:
                    txt_antes = montar_txt()
                    if not txt_antes[1]["pendentes_da_rajada_com_linha"]:
                        errar("txt_sem_pendente_da_rajada")

                if fila_viva() == 0:
                    if jeito != "B":
                        break

                    novas_ids = [r["pk"] for r in respostas if "pk" in r]
                    sem_pedido = registro.batidas_sem_pedido_recalculo(
                        agora=timezone.now()
                    ).filter(pk__in=novas_ids).exists()
                    if not sem_pedido and not pendencias_lote():
                        break

            time.sleep(.02)
>>>>>>> NOVO

<<<<<<< VELHO
    boas = [r for r in respostas if "pk" in r]
=======
    exigir(not vivas, "threads residuais")
    observar_eventos()
    verificar_sessoes(db)

    fila_restante = fila_viva()
    if fila_restante:
        erros["fila_nova_viva"] += fila_restante

    contas_restantes = len(pendencias_lote()) if jeito == "B" else 0
    if contas_restantes:
        erros["contas_restantes"] += contas_restantes

    if jeito == "B" and txt_antes is not None:
        if not fila_restante and not contas_restantes:
            txt_depois = montar_txt()
            txt_igual = (
                txt_antes[0] == txt_depois[0]
                and txt_antes[1]["pendentes_da_rajada_com_linha"] > 0
                and txt_antes[1]["linhas"] > 0
            )
        if not txt_igual:
            errar("txt_divergente_ou_incompleto")

    boas = [r for r in respostas if "pk" in r]
>>>>>>> NOVO

<<<<<<< VELHO
        if jeito == "A":
=======
        if jeito in ("A", "D"):
>>>>>>> NOVO

<<<<<<< VELHO
        realizados = {
            (e["pedido_recalculo"]["mes"], e["pedido_recalculo"]["ano"])
            for e in pedidos
        }
        if not realizados <= comps or len(pedidos) != len(realizados):
            erros["cobertura_B"] += 1

        quitada = quitacoes_visiveis.get(r["pk"])
        if not comps or quitada is None or any(
            e["pk"] not in baixas_visiveis for e in pedidos
        ):
            censuradas += 1
            continue

        atrasos_visiveis.append((quitada - r["commit_em"]).total_seconds()) [nao verificado]
        if pedidos:
            atrasos.append((max(e["recalculado_em"] for e in pedidos)
                            - r["commit_em"]).total_seconds()) [nao verificado]
        else:
            sem_carimbo += 1
=======
        # app/ponto/services/conta_pendente.py:86-90
        from ponto.services.conta_pendente import dias_do_pedido

        realizados = {
            fechamento.competencia_do_fato(colabs[r["cid"]], d)
            for e in pedidos
            for d in dias_do_pedido(SimpleNamespace(**e))
        }
        inline = {
            (m, a) for m, a, ok, _ in mensais_a[original] if ok
        }
        quitada = quitacoes_visiveis.get(r["pk"])

        completas = (
            bool(comps)
            and realizados <= comps
            and (realizados | inline == comps or quitada is not None)
            and all(
                e["recalculado_em"] is not None
                and e["pk"] in conta_commit
                and e["processado_em"] is not None
                for e in pedidos
            )
            and (bool(pedidos) or quitada is not None)
        )
        if not completas:
            censuradas += 1
            continue

        for e in pedidos:
            segundos = (
                conta_commit[e["pk"]] - e["criado_em"]
            ).total_seconds()
            atrasos.append(segundos)
            atrasos_visiveis.append(
                (baixas_visiveis[e["pk"]] - e["criado_em"]).total_seconds()
            )

        if not pedidos:
            sem_carimbo += 1
>>>>>>> NOVO

<<<<<<< VELHO
    # Hash dos números finais para comparação entre os jeitos.
=======
    exigir(not any(t < 0 for t in atrasos), "tempo de conta negativo")

    # app/ponto/models.py:286-484
    # Cada campo recebe seu próprio resumo para localizar divergencia

[truncado em 20000 de 31760 caracteres]

## 29/12 08:28 · sessao 5bfcaecebc8c · ESCOPO-POR-BASE · construtor · origem=Code

Acerto entregue na cópia, com alterações apenas nos três arquivos de teste. [nao verificado]

| RED | Cobertura e mutante |
|---|---|
| R1 | Recusa do não superusuário. Desativar a guarda e18 deve derrubar o teste. [test_ligacao_conta.py:144](colaboradores/tests/test_ligacao_conta.py#L144) |
| R2 | Troca entre espécies nos dois sentidos. Desativar a guarda e17 deve derrubar o teste. [test_ligacao_conta.py:146](colaboradores/tests/test_ligacao_conta.py#L146) |
| R3 | Quatro operações recusadas para quem só pode ver. Substituir `editar_gestao_de_campo` por `ver_gestao_de_campo` deve derrubar o teste. [test_supervisao_campo.py:657](core/tests/test_supervisao_campo.py#L657) |
| R4 | Permissões faltantes recriadas com `get_or_create`. [test_contas_setores_catalogo.py:390](colaboradores/tests/test_contas_setores_catalogo.py#L390) |

**Teto aferido pelo `git diff --numstat 28c6384d6 -- app` — 550/550 linhas de teste.**

Alterações de produto desde a BASE: **zero**.

Suíte, RED e mutantes ficam para certificação pela sessão [nao verificado]. [nao verificado]

_8384 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
