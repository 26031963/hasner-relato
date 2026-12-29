# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 10:50** · publicado em **29/12/2026 10:49** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 10:50 · sessao 75e3c91641dd · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | commit be4219f040b19b56868ecaed826faf6fef8eaba4 | proximo: colher prova r_tc11 | onde: app/core/signals.py:91

**1. Bloqueio de x_2 fechado na classe de sessão síncrona.**

- A recuperação do usuário exclui Campo pela identidade persistida, independentemente da senha, do setor ligado à pessoa ou de privilégios de superusuário. `app/core/signals.py:91-97`, `app/colaboradores/mixins.py:340-345`.
- Login convencional, Django Admin, JWT, renovação e passagem WebView mantêm suas guardas. `app/api/login_helpers.py:152-157`, `app/core/admin.py:140-144,281-283`, `app/api/credencial.py:114-115,190-203`, `app/core/views.py:1286-1295`, `app/api/views.py:3041-3050`.
- A sessão legada com hash válido é conferida nas portas `/hora/` e Contas e setores. `app/core/tests/test_contas_setores_tela.py:115-120`.
- `force_login` continua sendo um recurso de teste; a recuperação posterior da sessão passa pela guarda. `app/core/tests/test_chave_contas.py:908-918`, `app/core/signals.py:91-97`.

**2. Alcance da troca.**

- O `ready()` importa os signals. A atribuição ocorre uma vez por importação normal do módulo, abrangendo UI, core e comandos que carregam o app. `app/core/apps.py:8-10`, `app/config/settings/saas.py:34-53`, `app/manage.py:9-18`.
- Mensageria tem configuração Django própria, sem o app core. `mensageria/config/settings.py:6-10`.
- Nenhum outro backend Django ou sobrescritor identificado na cópia. O JWT possui leitor próprio protegido. `app/api/credencial.py:189-203`. Configuração efetiva em produção [nao verificado].
- A atribuição cobre somente `get_user`. A implementação de `aget_user` da dependência Django 5.2.14 e sua utilização efetiva [nao verificado]. `app/core/signals.py:97`, `app/requirements.txt:13`.

**3. Preservação das sessões e consultas.**

- Internas, superusuários comuns e usuários sem ContaEquipe continuam elegíveis, respeitando `user_can_authenticate`. O público recebe filtro vazio. `app/core/signals.py:91-96`, `app/colaboradores/mixins.py:340-345`.
- Recuperação síncrona autenticada, 1 consulta antes e 1 depois, conforme a proposta de x_3 e a asserção nova. Público, 1 consulta sem ContaEquipe. Total por clique e custo do SQL em produção [nao verificado]. `app/colaboradores/tests/test_contas_setores_catalogo.py:465-469`.

**4. Janela de migration.**

- ContaEquipe e `setor_id` existem desde a 0061. A guarda independe da coluna `especie` acrescentada pela 0064. `app/colaboradores/migrations/0061_contas_e_setores.py:217-226`, `app/colaboradores/migrations/0064_conta_campo.py:96-97`.
- Cliente novo normalmente recebe o esquema antes do domínio. Num esquema incompleto, a consulta pode falhar por tabela ausente. Existência efetiva da 0061 no ar [nao verificado]. `app/tenants/models.py:20-21`, `app/tenants/services.py:11-13`, `app/core/signals.py:93-95`.

**5. Testes.** A compactação preserva as asserções comparadas. O patch simula especificamente o leitor legado para provar a invalidação pela senha e exercitar a recusa de troca de senha. A guarda real recebe provas próprias sem patch. `app/colaboradores/tests/test_contas_setores_catalogo.py:443-469`, `app/core/tests/test_chave_contas.py:913-918`, `app/core/tests/test_contas_setores_tela.py:115-120`.

**6. Fila.** Nenhum item anterior virou bloqueio.

- Construtor — repor provas concorrentes de Soltar. `app/core/tests/test_supervisao_campo.py:604-627`.
- Construtor — sanear privilégios residuais de Campo após reversão. `app/colaboradores/migrations/0064_conta_campo.py:100-104`, `app/core/credenciais.py:422-435`.
- Construtor — conferir cobertura assíncrona do backend. `app/core/signals.py:97`.
- Coordenação — conferir disponibilidade da tabela 0061 nos esquemas antes da recarga. `app/colaboradores/migrations/0061_contas_e_setores.py:217`, `bin/deploy.sh:294-305`.

Registro do teclado resolvido. `app/docs/BACKLOG.md:2956`. Suíte, 65 defeitos, bateria, sonda e pouso [nao verificado].

Ocorrência de leitura acima do teto: uma janela de 141 linhas em `app/api/credencial.py:95-235`.

## 29/12 10:50 · sessao 5a7cd38b0d8a · TXT-RESCISAO-DOMINIO · construtor · origem=Code

Cura entregue na cópia, com o teto exato.

| Arquivo | Acréscimos | Retiradas |
|---|---:|---:|
| `bin/tests/claude_md_linhas.ref:119,372,651,676,860` | 5 | 0 |
| `bin/tests/claude_md_regras.ref:182` | 1 | 0 |

**RED em pasta temporária fora da cópia**

| Mutante | Base | Após a cura |
|---|---|---|
| R1 — apagar a linha 53 da skill | Verde, rc 0 | Vermelho, rc 1 | [nao verificado]
| R2 — apagar o nome da regra na linha 51 da skill | Verde, rc 0 | Vermelho, rc 1 | [nao verificado]

R1 acusou uma linha sumida (`bin/tests/test_claude_md_regras_preservadas.sh:128`). R2 acusou o nome ausente e uma linha sumida (`:67` e `:128`).

Controle com a skill íntegra verde, rc 0, com 942 linhas e 207 nomes protegidos (`:223`). [nao verificado]

Suíte e certificação independente [nao verificado]. [nao verificado]

## 29/12 10:49 · sessao 2355b03b766f · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

Redução aplicada na cópia. [nao verificado]

- Chave `ticket` removida da projeção do dia. `app/core/views_gestao_campo.py:163`
- Número removido do calendário. `app/templates/core/_gestao_campo_pessoa.html:41`
- Teste compara os dias e o conteúdo do calendário antes e depois da mudança de data, nas quatro rotas. `app/core/tests/test_gestao_campo.py:398,419–426`

**Teto conferido pelo `git diff --numstat`**

| Escopo | Adições | Remoções | Saldo |
|---|---:|---:|---:|
| Produto | 2 | 3 | −1 |
| Teste | 4 | 3 | +1 | [nao verificado]

**Mutantes para RED-CERTO**

- R1 — Restaurar a chave `ticket`. A conferência das chaves deve falhar. `app/core/tests/test_gestao_campo.py:398`
- R2 — Reinserir `<br>#{{ pessoa.casos.0.pk }}` na célula do calendário. A comparação deve falhar pela presença do número. `app/core/tests/test_gestao_campo.py:426`

LEI-AKITA: origem=app/core/views_gestao_campo.py:163, testemunha=app/core/views_gestao_campo.py:163, RED=R1 e R2, quem-mais-le=0, juizes novos=0, padrao=Single Source of Truth.

Suíte, compilação e mutantes não executados, conforme D-4. Resultado dos REDs [nao verificado]. [nao verificado]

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

_8387 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
