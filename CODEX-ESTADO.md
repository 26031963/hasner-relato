# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 00:10** · publicado em **30/12/2026 00:13** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 00:10 · sessao a135f91529fb · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: verde | respondidas pela lei 2 | sobem 0 | onde: CLAUDE.md:270 [nao verificado]

**1. Marca guardada sem dono**

- L-030 — «A BATIDA DE CHAO NUNCA E BARRADA EM RUNTIME». Exige preservar o fato e usar o escritor único. Não concede autoria por presunção. app/docs/LEIS.md:78.
- L-007 — «acao critica grava usuario, antes/depois e motivo». Fundamenta a regularização humana com trilha. app/docs/LEIS.md:65.
- L-080 — disciplina a chave de identificação e os horários. Não comprova quem realizou o toque. app/docs/LEIS.md:109.
- L-099 — «CADASTRO e BATIDA sao lista de admin, nao codigo». Responde pelo encaminhamento ao DP. app/docs/LEIS.md:124.
- Corte PWA — «fila offline com identidade dentro da mesma obra». app/docs/PROMPTS.md:1876.
- ENTRADA-DE-OBRA (3) — «CABE EM SAIDA QUE JA EXISTE? Lista ao DP, porta do admin [...] aviso simples». CLAUDE.md:270–272.
- Contrato aprovado — «Pendência antiga sem dono comprovado permanece para identificação segura». x_2_contrato_0800.md:36.

**DECIDIDO PELA LEI L-099 e ENTRADA-DE-OBRA (3) | contestável.** O DP trata o ponto faltante pelos mecanismos existentes. A pendência original permanece guardada, com orientação para procurar o DP. x_2_contrato_0800.md:36; CLAUDE.md:270–272.

- Porta existente — **Regularizar batidas — registro manual**, `colab_regularizar`, com permissão `regularizar_batida`, causa obrigatória, data e horários. app/colaboradores/urls.py:87; app/colaboradores/views.py:3329–3369.
- Serve mediante identificação da pessoa e confirmação do colaborador. A materialização passa pelo escritor único e conserva a justificativa. app/chamados/services/regularizacao_ext.py:37–75.
- Existe também **Resolver dia**, para fatos conhecidos pelo DP, dentro das condições próprias dessa porta. app/ponto/views.py:3600–3664; app/ponto/services/veredito_celula.py:618–621.
- Nenhuma dessas portas associa retroativamente o item anônimo do IndexedDB. Essa operação fica fora do contrato aprovado. x_2_contrato_0800.md:36.
- **RED R06 ampliado:** A nunca retorna ao aparelho, B entra, sincroniza e recarrega. Marca anônima permanece, aviso visível, nenhuma atribuição automática a B. app/static/pwa.js:113–175. Execução [nao verificado].

**2. Página antiga aberta com sessão trocada**

- L-030 e CLAUDE.md:124–125 determinam a admissão da batida de chão pela porta única. app/docs/LEIS.md:78.
- L-007 fundamenta a trilha da ausência de identidade. app/docs/LEIS.md:65.
- Corte PWA e contrato exigem conferir a identidade da fila, inclusive no servidor. app/docs/PROMPTS.md:1876; x_2_contrato_0800.md:36–37.

**DECIDIDO PELA LEI L-030 | contestável.** A hipótese procede para o toque direto cuja requisição seja autenticada e admitida. A API utiliza o colaborador da sessão vigente. A ausência da identidade deve entrar na trilha proposta. app/api/views_core.py:392–394,662–675; app/docs/LEIS.md:65.

A fila legada pode ser distinguida pelo marcador de liveness enviado pelo sincronizador, inclusive quando faltar o timestamp. Deve receber 409 e permanecer guardada enquanto a autoria estiver sem comprovação. app/static/pwa.js:143–175; x_2_contrato_0800.md:36–37.

**Comportamento da página v2 antiga:**

- 200 `ok` mostra sucesso. `ja_registrada` mostra aviso. `ignorada_intervalo` informa que o toque não foi registrado. app/templates/ponto/bater_ponto_v2.html:172–184.
- 400, 401, 403, 409 e 5xx mostram erro e liberam o botão, sem enfileirar. app/templates/ponto/bater_ponto_v2.html:397–400.
- Exceção de rede enfileira. Redirect abre o destino. JSON inesperado em 2xx mostra confirmação inconclusiva. app/templates/ponto/bater_ponto_v2.html:172–184,395–412.
- O sincronizador antigo apaga diante de 2xx com JSON ou 400. Conserva diante de 409, demais erros HTTP e falha de rede. app/static/pwa.js:158–179.
- Ressalva: a página antiga também contém token CSRF. A aceitação após troca de sessão efetiva é [nao verificado]. app/templates/ponto/bater_ponto_v2.html:102–103; app/config/settings/base.py:34–40.
- **RED R16 ampliado:** página antiga com sessão B, testar toque direto admitido com trilha de identidade ausente, fila legada retida por 409, recarga e proteção da página nova. app/api/views_core.py:392–394; app/static/pwa.js:143–179. Execução [nao verificado].

O contrato permite esse encaixe de transição. A página antiga ainda carregada tem as limitações acima. A quantidade de pessoas que efetivamente trocaram de sessão no mesmo aparelho é [nao verificado]. O risco potencial é de 55 pessoas, app/docs/BACKLOG.md:2835.

PERGUNTAS DE LEI: 0

## 30/12 00:09 · sessao 0ff3c7b20f36 · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: verde | bloqueia 0 | lista 1 | proximo: suíte inteira | onde: app/folha/views_gestao.py:286

1. **Hora — OK.** Faixa e lista apresentam a hora local do mesmo TXT. À 01:00 UTC de 26/09, ambas mostram 25/09 às 22:00. `app/folha/views.py:480`, `app/templates/folha/_gestao_txts.html:11`, `app/config/settings/base.py:95`.

2. **Tela normal — OK.** Eliminada a leitura descartada. Números, filtros e PDF continuam saindo do recorte do retrato. Permanecem as leituras necessárias ao frescor e ao detalhe da pessoa aberta. Nenhuma variável exclusiva das colunas é usada indevidamente. `app/folha/views_gestao.py:110`, `:137`, `:286`, `:302`, `:313`, `app/folha/retrato_folha.py:1655`.

3. **Colunas — OK.** Universo, situação, filtro, ordenação, total e abertura individual preservados. `app/folha/services/gestao_fechamento.py:53`, `:94`, `app/folha/views_gestao.py:178`, `:194`, `:215`.

4. **Leitores — OK.** Nenhum leitor restante dos elementos removidos encontrado, inclusive em comandos e templates. Permanece apenas o contador `universo`. `app/folha/views_gestao.py:215`, `:287`, `:306`.
   - A retirada de `situacao` da projeção inicial não introduz consulta por pessoa. O universo continua filtrado no SQL e `montar_resumos` carrega os cadastros completos. `app/folha/services/gestao_fechamento.py:62`, `app/ponto/services/fechamento.py:569`, `app/ponto/services/fechamento_lista.py:75`.

5. **Testes — OK com ressalva na lista.** Preservadas as perguntas funcionais pelos filtros e totais. O teste da abertura ficou mais forte, exigindo zero chamadas ao serviço. O teste do horário exige concordância na virada do dia. `app/folha/tests/test_gestao_situacao.py:85`, `:134`, `:189`, `:243`, `:406`, `app/folha/tests/test_k6_competencia_entregue.py:123`.

6. **Gravação — OK.** Nenhuma alteração de escrita ou do juiz da competência entregue. `app/folha/views.py:471`, `:480`, `app/folha/views_gestao.py:286`, `app/folha/services/gestao_fechamento.py:53`.

**LISTA (1)**

- R1_14 passou da conferência da partição calculada à conferência dos estados cadastrais. Perdeu a prova da antiga derivação, agora removida do produto. Sem impacto funcional. `app/folha/tests/test_gestao_situacao.py:308`.

**Limite da prova:** `git show --stat HEAD` indisponível porque a cópia não contém repositório Git. Hash, execução dos testes, mutantes e equivalência visual [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 00:06 · sessao ca9b66a0a796 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: verde | perguntas de lei 2 | proximo: RED da fatia 1, depois das contas | onde: app/docs/BACKLOG.md:2835

### 1. MAPA CURTO — comportamento atual

**Entrada comum**

- Os dois dashboards apontam para `/ponto/bater-v2/`. A rota `/ponto/bater/` usa a triagem. Não encontrei chamada de produção que renderize diretamente `bater_ponto.html`. `app/templates/core/dashboard_colaborador.html:39`, `app/templates/core/dashboard_colaborador_v2.html:31`, `app/ponto/urls.py:12-13`, `app/ponto/views.py:376-378`.
- As três telas herdam `base.html`, a triagem por intermédio de `base_triagem.html`. Ambas as cascas carregam `pwa.js`. `app/templates/ponto/bater_ponto_v2.html:1`, `app/templates/ponto/bater_ponto.html:1`, `app/templates/ponto/triagem/base_triagem.html:1`, `app/templates/base.html:20`, `app/templates/base_app.html:20`.
- A API existe em dois kernels. A construção precisa cobrir ambos, inclusive porque a configuração de teste usa `api.urls`. `app/api/urls_core.py:14`, `app/api/urls.py:67`, `app/config/urls_ci.py:18`.

| Tela | Situação | Destino e resultado visível hoje |
|---|---|---|
| V2 | Rede | API → `registrar_batida` → banco. Mostra mensagem do servidor. `app/templates/ponto/bater_ponto_v2.html:391-397`, `app/api/views_core.py:662-669` |
| V2 | Sem rede | IndexedDB, após obter selfie. Mostra salva no celular. `app/templates/ponto/bater_ponto_v2.html:415-422` |
| V2 | 400/500 | Toast de erro, botão liberado, nenhuma pendência criada. `app/templates/ponto/bater_ponto_v2.html:397-400` |
| V2 | Sessão trocada | API usa colaborador autenticado no envio. A autoria original não acompanha o toque. `app/api/views_core.py:392-395` |
| V2 | Sem câmera | `garantirRequisitos` interrompe o fluxo e pede selfie. `app/templates/ponto/bater_ponto_v2.html:332-337` |
| Antiga | Rede | POST para formulário, via fetch, chegando ao ramo web de registro. `app/templates/ponto/bater_ponto.html:529-538`, `app/ponto/views.py:369-375` |
| Antiga | Sem rede | Abre câmera offline, confirmação guarda no IndexedDB. `app/templates/ponto/bater_ponto.html:565-604` |
| Antiga | 400/500 | Falha HTTP entra na fila, com feedback local. `app/templates/ponto/bater_ponto.html:539-554` |
| Antiga | Sessão trocada | Formulário e fila usam identidade da sessão receptora. `app/ponto/views.py:266-269`, `app/static/pwa.js:140-155` |
| Antiga | Sem câmera | Mostra câmera indisponível. A confirmação ainda depende de `canvas.toBlob`. `app/templates/ponto/bater_ponto.html:571-597` |
| Triagem | Rede | `form.submit()` → `ramo_registrar_es` → porta única, usando hora do servidor. `app/templates/ponto/triagem/apto.html:213-235`, `app/ponto/services/triagem_batida.py:645,721-734` |
| Triagem | Sem rede | Confirmação da foto → IndexedDB → mensagem local → dashboard após três segundos. `app/templates/ponto/triagem/apto.html:282-298` |
| Triagem | 400/500 | Navegação recebe a resposta HTTP, sem recuperação pela fila. `app/templates/ponto/triagem/apto.html:235` |
| Triagem | Sessão trocada | POST resolve o colaborador atual. `app/ponto/views.py:266-289` |
| Triagem | Sem câmera | Online libera a batida. Offline esconde a confirmação. `app/templates/ponto/triagem/apto.html:161-164,252-256` |

- Nas três telas, o sincronizador apaga a marca ao receber 2xx com JSON ou 400. A interface mostra quantidade pendente e estado da conexão. `app/static/pwa.js:158-201`.
- O risco informado é de 55 pessoas, com 46 usuários do navegador do iPhone. O desfecho do 500 observado e perdas efetivas são [nao verificado]. `app/docs/BACKLOG.md:2835`, anexo x_2.

### 2. CENSO FECHADO na cópia

| Recurso | Leitores e escritores encontrados |
|---|---|
| IndexedDB | `abrirDB`, banco `juliani-offline`, versão 2, stores `batidas_pendentes` e `config`. `app/static/pwa.js:48-60` |
| Escrita da fila | Somente `registrarBatidaOffline`. Cinco chamadas distribuídas pelas três telas. `app/static/pwa.js:107-124`, `app/templates/ponto/bater_ponto_v2.html:402,415`, `app/templates/ponto/bater_ponto.html:543,597`, `app/templates/ponto/triagem/apto.html:282` |
| Leitura | `sincronizarBatidas` faz `getAll`; `atualizarIndicadorOffline` faz `count`. `app/static/pwa.js:126-136,185-194` |
| Exclusão | Duas chamadas `delete(b.id)`, nos ramos 2xx e 400. `app/static/pwa.js:158-175` |
| Gatilhos | Inicialização, evento `online`, mensagem do SW. `app/static/pwa.js:16,320-328` |
| SW sync | Delega às páginas abertas ou emite notificação. Nenhum agendamento de `sync-batidas` encontrado na cópia. `app/static/sw.js:112-132` |
| Cache | Instalação preenche quatro estáticos. Ativação elimina caches de versão diferente. `app/static/sw.js:1-24` |
| Exclusões HTTP | POST, PUT, PATCH, DELETE passam direto. Login, logout, admin e onboarding usam rede. `app/static/sw.js:33-43` |
| Navegações GET | Rede primeiro, fallback sem escrita no cache. `app/static/sw.js:45-51` |
| Outros GET | `/static/` cache-first. `/` e `/ponto/bater/` network-first com escrita quando não são navegações. Demais GET usam fallback sem escrita. `app/static/sw.js:54-85` |
| Registro do SW | Produção em `pwa.js`. Registro adicional no teste Chromium. `app/static/pwa.js:14`, `app/core/tests/test_smoke_chromium.py:307` |
| Versão | Hash dos arquivos governados, TTL de 30 segundos, ETag. `app/core/views.py:538-595` |

**Identificador atual.** O `id` autoincremental do IndexedDB fica no aparelho. O servidor não o recebe. A deduplicação usa colaborador, tipo e janela temporal, seguida da chave única colaborador/timestamp. `app/static/pwa.js:54,140-162`, `app/api/views_core.py:532-548`, `app/ponto/registro_batida.py:188-205`, `app/ponto/models.py:111`.

### 3. IDENTIDADE NA FILA — proposta

- Gravar o identificador opaco e estável da origem autenticada, assinado pelo servidor, mais UUID do toque, instante original, gap, tipo, foto opcional e GPS. Reaproveitar a store existente. `app/static/pwa.js:50-58,107-124`, `app/docs/PROMPTS.md:1876`.
- O servidor confere assinatura e correspondência com o colaborador autenticado antes de qualquer dedup ou escrita. A identidade continua válida após novo login da mesma pessoa. Acrescentar a conferência aos dois kernels. `app/api/views_core.py:392-395`, `app/api/views.py:413`.
- A pendência de A permanece quando B entra. B recebe aviso genérico de pendência de outra conta, sem acesso à foto, hora ou identidade de A. `app/static/pwa.js:126-155`, `app/docs/BACKLOG.md:2125`.
- Marca antiga sem dono fica retida para identificação comprovada. A sessão atual jamais preenche o dono retroativamente. `app/static/pwa.js:113-119`, `app/docs/PROMPTS.md:1876`.
- Se A nunca voltar, a marca permanece retida e a situação fica visível. A autoridade para encerrar esse caso exige a pergunta de lei 1. `app/docs/BACKLOG.md:2125`, `CLAUDE.md:124-125`.
- Persistência absoluta contra limpeza do navegador ou descarte pelo iOS é [nao verificado]. O pedido de armazenamento durável atual é best-effort. `app/static/pwa.js:420-430`.

### 4. CASCA SEM REDE

- Guardar documento neutro, JS, CSS e dependências locais necessárias ao toque. Dados do posto, histórico, nome e HTML autenticado vêm da rede ou ficam ausentes. `app/docs/PROMPTS.md:1876`, `app/static/sw.js:1-8`.
- Instalar a casca neutra previamente. Usar nos fallbacks das navegações `/`, `/ponto/bater-v2/` e `/ponto/bater/`, preservando o botão e os endereços das telas. `app/static/sw.js:45-79`, `app/ponto/urls.py:12-13`.
- Eliminar a recarga destrutiva sem rede nos três gatilhos: cinco minutos, `pageshow` e `controllerchange`. `app/templates/ponto/bater_ponto_v2.html:368-373`, `app/static/pwa.js:32-45,418`.
- O achado documentado de 12/11 foi C1: a navegação retorna antes de guardar o documento. Já existia antes da v6. `app/docs/RELATO-ARQUIVO.md:46621`.
- `redirected=true` integra os casos investigados no iPhone. Sua responsabilidade específica pelo travamento é [nao verificado]. `app/docs/PROMPTS.md:2148`.
- RED com navegação redirecionada e sessão expirada. Servir o fallback neutro como resposta própria, impedindo o armazenamento de resposta pessoal ou redirecionada. `app/static/sw.js:45-79`.
- Usar a chave versionada `juliani-<build>`, incluindo os novos recursos em `STATIC_CACHE` e `GOVERNADOS_PELO_SW`. Eliminar as cópias legadas de HTML e testar a migração. `app/static/sw.js:1-24`, `app/core/views.py:542-575`, `app/core/tests/test_sw_casca_versao.py:43-44`.

### 5. DESFECHO — contrato proposto

Persistir o toque confirmado antes do primeiro envio, preservando o UUID e o instante em todos os retries. Só anunciar registro local após sucesso da transação IndexedDB. `app/static/pwa.js:107-124`, `CLAUDE.md:124-125`.

| Resposta | Destino da marca | Frase proposta |
|---|---|---|
| 200 `ok`, recibo correspondente | Sai | Registro confirmado. |
| 200 `ja_registrada`, recibo correspondente | Sai | Este registro já foi confirmado. |
| 200 `ignorada_intervalo` | Fica, requer revisão | Este toque não foi registrado. Aguarda revisão. |
| 400 | Fica, com motivo | Batida guardada. O servidor recusou o envio. |
| 401 | Fica | Entre novamente na sua conta para enviar. |
| 403 | Fica | Batida guardada. Envio recusado. |
| 409 | Fica | Batida guardada. Aguarda identificação ou revisão. |
| 5xx | Fica | Batida guardada. Tentaremos enviar novamente. |
| Tempo esgotado | Fica | Batida guardada. Confirmação pendente. |
| JSON inválido, redirect ou resposta inesperada | Fica | Batida guardada. Confirmação pendente. |

Fundamento da matriz: `app/static/pwa.js:158-179`, `app/api/views_core.py:404-426,539-548,678-690,805-816`, `app/templates/ponto/bater_ponto_v2.html:192-205`, `app/docs/BACKLOG.md:2677`.

**Idempotência.** Proposta de recibo persistente com chave única `(colaborador, UUID do toque)`, associado à batida efetivamente registrada ou reutilizada. Conferência anterior à deduplicação temporal e à autoridade de tipo, sob transação serializada. O recibo e a escrita da batida precisam sobreviver juntos à perda da resposta. `app/api/views_core.py:511-605`, `app/ponto/registro_batida.py:171-235`.

O recibo também cobre uma batida reutilizada pela deduplicação existente. Isso evita reapuração de um mesmo pedido em outro dia. Nenhum modelo de recibo dessa espécie foi identificado na cópia. `app/ponto/models.py:12-111`, `app/ponto/services/resposta_batida.py` [nao verificado].

### 6. CHAVE QUE DESLIGA

- Proposta de chave em settings, seguindo o mecanismo existente de configuração. `app/config/settings/base.py:160-167`.
- `service_worker` incorpora seu estado à versão servida. O SW desativa a nova navegação offline. A página conserva sincronização, recibos, conferência de autoria e IndexedDB. `app/core/views.py:551-595`.
- Ensaiar ligado → desligado → ligado, com pendências em cada passagem e confirmação posterior pelo dono. `app/static/pwa.js:107-179`, `app/docs/RELATO-ARQUIVO.md:46629`.
- Uma mudança no servidor só chega ao aparelho isolado quando ele reconectar. `app/static/pwa.js:17-26`.

### 7. TESTE SEM REDE — risco maior [nao verificado]

**Dá para construir a prova na pista, pela arquitetura da cópia. A execução efetiva na pista é [nao verificado].**

- A imagem declara Node e Chromium. A pista executa a suíte Django dentro do contêiner ligado à `pista_net`. `app/Dockerfile:21-33`, `bin/pista_roda.sh:83-91`.
- Já existe HTTP local real com porta efêmera em `127.0.0.1`, usando `NavegadorComPortas`. O teste encaminha as requisições ao Django. `app/core/tests/navegador_com_portas.py:97-116,141-147`.
- O instrumento atual injeta `SEM_SERVICE_WORKER`, desativando justamente o recurso em questão. O teste de fallback roda o SW real em Node com rede e cache simulados. `app/core/tests/navegador_com_portas.py:124-129`, `app/core/tests/test_smoke_chromium.py:60`, `app/core/tests/test_sw_offline_fallback.py:11-14,33-44`.
- Adaptar o instrumento para permitir SW ativo, sessão real do navegador e atendimento HTTP pela porta de teste. O helper atual omite o cabeçalho Cookie do navegador. `app/core/tests/navegador_com_portas.py:101-105,124-147`.
- Cortar as conexões HTTP da origem de teste sem simular a resposta do SW. Esperar `controller` ativo, tocar, recarregar, verificar IndexedDB, restaurar rede e contar batidas no banco de teste. Reutilizar o driver Chromium. `app/core/tests/smoke_feriado_chromium.js:338-367`, `app/core/tests/navegador_com_portas.py:46-77`.
- Prova inicial obrigatória: clique morto e recarga branca reproduzidos no Chromium. Aceite final adicional em iPhone, modo avião, nas duas cascas, pois Chromium não comprova comportamento Safari. `app/docs/RELATO-ARQUIVO.md:46621`, `app/docs/LEIS.md:101`.
- Não há necessidade demonstrada de publicar porta externa nem mudar a infraestrutura da pista. A permissão efetiva de abrir socket no executor remoto é [nao verificado]. `bin/pista_roda.sh:83-91`, `app/core/tests/navegador_com_portas.py:141`.

### 8. MATRIZ RED — antes da cura

| RED | Resposta exigida | Testemunha |
|---|---|---|
| R01 — Marca sem rede | Permanece atribuída à origem | `app/static/pwa.js:113-119` |
| R02 — HTTP 400 | Permanece com motivo visível | `app/static/pwa.js:166-175` |
| R03 — HTTP 500 antes da escrita | Permanece e reenvia | `app/templates/ponto/bater_ponto_v2.html:397-400` |
| R04 — Câmera negada, ausente ou sem resposta | Marca guardada, foto ausente | `app/api/views_core.py:436-452` |
| R05 — A sai, B entra | Nenhuma escrita para B | `app/api/views_core.py:392-395` |
| R06 — Pendência antiga sem dono | Retida, sem atribuição automática | `app/static/pwa.js:113-119` |
| R07 — Duplo envio concorrente | Uma batida e o mesmo recibo | `app/ponto/models.py:111` |
| R08 — 500 depois da escrita | Retry devolve recibo sem nova batida | `app/ponto/registro_batida.py:188-205` |
| R09 — Virada do dia | Instante do toque e jornada correspondente | `app/api/views_core.py:552-557` |
| R10 — Relógio errado | Guardar original e aplicar autoridade de hora com trilha | `app/api/hora_do_aparelho.py:124-154` |
| R11 — 200 ignorada | Marca retida e desfecho explícito | `app/api/views_core.py:678-690` |
| R12 — Clique offline e reload | Documento neutro utilizável | `app/static/sw.js:45-51` |
| R13 — Cache pessoal legado | Nenhum HTML de A apresentado a B | `app/static/sw.js:67-79` |
| R14 — Volta atrás | Casca desligada, fila preservada, autoria protegida | `app/docs/RELATO-ARQUIVO.md:46629` |
| R15 — 401/403/409, timeout e resposta torta | Pendência conservada, estado explícito | `app/static/pwa.js:158-179` |
| R16 — Versão antiga reconecta | Pendência legada protegida e atualização recebida | `app/static/pwa.js:17-26,158-175` |

### 9. TRÊS FATIAS — estimativa proposta

| Fatia | Arquivos previstos | Produto/teste/volta | Prova independente | [nao verificado]
|---|---|---:|---|
| F1 identidade e RED real | `app/static/pwa.js`, `app/api/views{,_core}.py`, porta `app/ponto/registro_batida.py`, modelo/recibo e migration, helper de navegador e testes | 160/230/1 | Autoria, legado, retry concorrente e RED da navegação |
| F2 casca | `app/static/sw.js`, `app/core/views.py`, estático neutro, v2, dashboards e testes de versão/fallback | 200/220/1 | Abrir offline, reload, privacidade, atualização e desligamento |
| F3 desfecho e câmera | `app/static/pwa.js`, três templates de ponto, testes de API e navegador | 140/200/1 | Matriz HTTP, ausência de câmera e confirmação após reconexão |
| **Total** | | **500/650/3** | **Pouso conjunto** | [nao verificado]

Estimativa baseada nos pontos de intervenção. Contagem real após implementação [nao verificado]. `app/docs/BACKLOG.md:2835`, anexo x_2.

- **MÃO ÚNICA:** F1, pela migration, modelo e porta de escrita, além da dependência entre os kernels. `.claude/skills/codex-e-agentes/SKILL.md:24-29`, `CLAUDE.md:124-125`.
- Fora do teto ficam novos painéis administrativos, associação presumida de pendências antigas, alterações no motor, aplicativo e política de deduplicação temporal existente. `app/docs/BACKLOG.md:2835`, anexo x_3, item 5.
- Se exceder o teto, preservar os quatro furos, autoria, casca e prova real. Solicitar novo corte para o excedente. `app/docs/BACKLOG.md:2835`, anexo x_2.

### 10. PASSO DE SUBIDA

- Preparar schema e proteção de autoria compatíveis com a versão anterior. Uma fila antiga recusada precisa receber 409, pois versões antigas apagam ao receber 400 ou 2xx. `app/static/pwa.js:158-179`.
- Publicar templates e estáticos, executar `collectstatic`, conferir a versão servida e então fazer HUP gracioso, pela sequência existente. `bin/deploy.sh:248-268,303-338`.
- O novo build chega pelo update inicial, foco, reconexão ou intervalo de quinze minutos. `app/static/pwa.js:14-26`, `app/core/views.py:551-595`.
- A página antiga pode continuar mostrando apenas “Sincronizando...” ou erro. Seu JS já carregado não ganha retroativamente as garantias da nova fila. Esta lacuna de transição exige a pergunta de lei 2. `app/static/pwa.js:158-201`, `app/templates/ponto/bater_ponto_v2.html:397-400`.

### 11. ARQUIVOS EM COMUM

- **Contas e setores:** cascas, sessão e instrumento HTTP de teste. Coordenar principalmente `app/templates/base.html`, `app/templates/base_app.html`, `app/core/tests/navegador_com_portas.py`. O uso desse helper pelas contas está comprovado. `app/core/tests/test_smoke_contas_setores.py:12,133`, `app/docs/BACKLOG.md:2957`.
- **Senha e login:** `app/core/views.py` contém login/logout e serviço do SW. A outra obra tem construção pendente de aval no registro da cópia. `app/core/views.py:49,85,578`, `app/docs/BACKLOG.md:2958`.
- **Uniformes:** arquivos em comum e estado da obra [nao verificado].
- **Gestão de campo:** a cobertura planejada usa o instante da batida. A sobreposição potencial está nos kernels e na porta de registro. Diff da obra viva [nao verificado]. `app/docs/BACKLOG.md:3063`, `app/api/views_core.py:662-675`.

### 12. LEIS HERDADAS E PERGUNTAS DE LEI

- L-030: batida de chão sempre admitida, escritor único, nenhuma fabricação. `CLAUDE.md:124-125`, `app/docs/LEIS.md:78`.
- UTC no banco, UTC-3 na apresentação. `CLAUDE.md:127`, `app/docs/LEIS.md:109`.
- RED primeiro, prova adversarial e classe A para o front que grava. `CLAUDE.md:22`, `app/docs/CORTES.md:788-790`.
- Smoke de clique nas duas cascas, incluindo iPhone em modo avião para esta obra. `app/docs/LEIS.md:101`, `app/docs/BACKLOG.md:2125`.
- Casca neutra e identidade na mesma obra. `app/docs/PROMPTS.md:1876`.
- Prova HTTP somente com dados de ensaio. `app/docs/LEIS.md:106`, `app/ponto/registro_batida.py:480-493`.
- Preservar o botão e a pergunta da batida repetida. `app/docs/LEIS.md:745`, `app/docs/PROMPTS.md:4388`, anexo x_3.

**Perguntas de lei**

1. Quem pode reconhecer a autoria e dar desfecho definitivo à pendência sem dono comprovado, inclusive quando a conta de origem nunca mais entra naquele aparelho? A L-030 exige preservar o fato e o contrato determina retenção, mas não define autoridade nem prova suficiente para esse ato. `app/docs/LEIS.md:78`, `app/docs/PROMPTS.md:1876`.
2. Na transição, qual desfecho é autorizado para o toque de uma página antiga, ainda aberta, sem prova de autoria, diante de sessão trocada? A retenção por 409 protege a fila legada, mas a página v2 antiga descarta o toque imediato diante de falha HTTP. A L-030 e a exigência de autoria não definem esse caso. `app/docs/LEIS.md:78`, `app/templates/ponto/bater_ponto_v2.html:391-400`, `app/static/pwa.js:158-179`.

O anexo x_4 não veio separado no dado fornecido. A causa C1 e a reversão foram conferidas pelo registro escrito da cópia. A reprodução específica no iPhone permanece [nao verificado]. `app/docs/RELATO-ARQUIVO.md:46621,46629`.

PERGUNTAS DE LEI: 2

## 30/12 00:05 · sessao af6881db8c3e · FOLHA-GESTAO-ETAPA-4 · construtor · origem=Code

**Construção entregue na cópia, dentro dos dois tetos.**

### Numstat contra a base `7868c024`

| Arquivo | Entram | Saem |
|---|---:|---:|
| `views.py:480` | 1 | 1 |
| `views_gestao.py:286` | 5 | 4 |
| `gestao_fechamento.py:53` | 4 | 11 |
| `test_gestao_situacao.py:85` | 24 | 37 |
| `test_k6_competencia_entregue.py:123` | 6 | 3 |
| **Produto** | **10/15** | **16** |
| **Teste** | **30/30** | **40** | [nao verificado]

### RED-CERTO

- **R1** — A prévia exige `25/09/2026 22:00` tanto na faixa quanto na lista. Mutante: restaurar o `strftime` cru, que exibiria `26/09/2026 01:00`. `test_k6_competencia_entregue.py:123`, `views.py:480`.
- **R2** — A abertura normal e por motivo exige zero chamadas ao serviço. Em colunas, exige uma. Mutante: recolocar a chamada antes do `if colunas`. `test_gestao_situacao.py:189`, `views_gestao.py:286`.

### Perguntas antigas preservadas

| Teste em `test_gestao_situacao.py` | Pergunta substituta | [nao verificado]
|---|---|
| R1_3, linha 85 | As sete pessoas das colunas. |
| R1_4, linha 90 | Um pendente. |
| R1_5, linha 99 | Três com turno aberto e dois aprovados. |
| R1_7, linha 127 | Âncora ausente na tela normal, uma e depois zero nas colunas. |
| R1_8, linha 145 | Ausência de âncora em Todas. |
| R1_9, linha 155 | Zero aprovados nas colunas. |
| R1_12, linha 189 | Números da tela e chamadas ao serviço. |
| R4_5, linha 224 | Total, pendentes e ausência de pessoas sem escala. |
| R1_14, linha 308 | Sete pessoas, com partição 5/1/1. |
| Sem escala, linha 406 | Seis pessoas sem escala e ausência da consulta descartada. |

### Leitores restantes

- Removidos `PARTICAO`, `somente_vigencia` e os contadores órfãos. Permanece o contador `universo`, consumido pelo filtro. `gestao_fechamento.py:53`, `:92`, `views_gestao.py:306`.
- Preservada a leitura individual. `views_gestao.py:215`.
- Fora do corte, permanece `somente_vigencia` no carregador de escalas e seu teste próprio. `escala/alimentacao.py:111`, `escala/tests/test_carregadores_contrato.py:164`. Os demais achados do anexo x_2 continuam na fila [nao verificado].

**Verificação local:** sintaxe dos cinco arquivos e `git diff --check` passaram. Suíte, RED executado, mutantes e equivalência visual ficam para a sessão e o verificador [nao verificado]. [nao verificado]

## 30/12 00:03 · sessao e35192bbb58e · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: dossiê e fechamento da ENTRADA-DE-OBRA | onde: CLAUDE.md:255 [nao verificado]

**1. Conferência do aval**

- O aval x_1 autoriza a construção e supera a restrição anterior de somente medir e contratar (app/docs/CORTES.md:3710).
- A obra é classe A e mão única. O rito proposto está de acordo com CLAUDE.md:163–177 e app/docs/CORTES.md:788–792.
- O dossiê deve incluir leis herdadas, censo fechado, matriz de casos RED e confronto com obras em voo (.claude/skills/fila-e-dossie/SKILL.md:34).
- A porta única de escrita e a proibição de barrar batidas estão preservadas (app/docs/LEIS.md:78).

**2. ENTRADA-DE-OBRA**

- (1) SIM. Há defeitos no sistema, comprovados em app/static/pwa.js:107–179 e app/static/sw.js:45–74.
- (2) PARCIAL. As 55 pessoas expostas superam o limite de 10 (app/docs/BACKLOG.md:2835). **Obs. 1:** dias e minutos efetivamente afetados por competência [nao verificado].
- (3) SIM. Aviso ou cadastro não resolvem a perda silenciosa nem a autoria incorreta (app/static/pwa.js:113–179).
- (4) PENDENTE. **Obs. 2:** conferir no dossiê a dependência da PILHA-DA-BATIDA-RECALCULO-INLINE, ainda em voo na cópia (app/docs/BACKLOG.md:827; CLAUDE.md:273–276).
- (5) SIM. Três fatias, 500 linhas de produto, 650 de teste e três voltas (app/docs/BACKLOG.md:2835).

**3. Batida antiga sem dono**

- Nenhuma lei localizada determina a pessoa proprietária dessa marca. A L-030 protege a batida, a L-007 exige autoria verdadeira e a L-099 encaminha problemas do dado ao admin (app/docs/LEIS.md:65,78,124).
- O contrato aprovado manda preservar a pendência para identificação segura. A sessão atual, sozinha, não comprova autoria (app/static/pwa.js:113–155; app/api/views_core.py:394). Se for necessário atribuir autoria sem evidência, há lacuna de lei (CLAUDE.md:203–206).

**Demais observações**

- **Obs. 3:** o desfecho do 500 afirmado em x_4 permanece [nao verificado].
- **Obs. 4:** a classe C1 da reversão está documentada. A causa específica do travamento no iPhone permanece [nao verificado] (app/docs/RELATO-ARQUIVO.md:46621,46629).
- **Obs. 5:** exigir clique do Ronald nas duas cascas. Prova em iPhone real [nao verificado] (.claude/skills/front-ui/SKILL.md:15).
- **Obs. 6:** o desligamento alcança o aparelho isolado quando ele reconectar (app/static/pwa.js:20–26).
- **Obs. 7:** registro do aval de 30/12 nos documentos da cópia [nao verificado].

## 30/12 00:01 · sessao 343884b2b975 · UNIFORMES · construtor · origem=Code

Diff entregue na cópia, sem commit. [nao verificado]

| Arquivo | Numstat | Linhas finais |
|---|---:|---:|
| `test_smoke_uniformes.py` | +8 −13 | 173 |
| `test_uniformes.py` | +7 −2 | 402 |
| **Total** | **+15 −15** | **575** |

**R1.** A espera pela gaveta foi incluída em `test_smoke_uniformes.py:92`, preservando as quatro combinações. O mutante que alarga uma célula além da janela deve cair nas medidas de rolagem da página ou corte da tabela (`:94–95`).

**R2.** O novo caso exige 404, ausência de redirecionamento e integridade dos pedidos e passos (`test_uniformes.py:220–226`). O mutante que troca a guarda de `services/uniformes.py:54` por `if False:` deve falhar na exigência de 404 (`test_uniformes.py:223`).

Sintaxe Python e `git diff --check` conferidos. Suíte e execução dos mutantes [nao verificado], conforme instrução. [nao verificado]

## 30/12 00:00 · sessao 30dc23472f81 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | bloqueia 0 | lista 5 | decisao: seguir | onde: app/docs/RELATO.md:122

**A. MESMA CLASSE?**

1. **Não.** x_3: “carrega a tabela inteira”. x_2: “C3 compara destinatários das duas telas, inclusive empresa e praça”. O segundo trata da correção dos destinatários, enquanto o primeiro trata do custo da leitura. `app/chamados/views_resolver.py:418-423`.
2. **Não.** x_3: “uma pessoa que muda de praça [...] continua elegível”. x_2: “ainda se pode omitir a confirmação pela própria origem Resolver”. São requisitos distintos de confirmação. `app/chamados/views_resolver.py:363-383`; `app/chamados/views.py:1466-1472`.
3. **Sim.** x_3: “pode omitir a reserva incerta do dia anterior na trilha”. x_2: “o leitor da interrupção consulta a pessoa e o dia corrente, sem identificar a tentativa interrompida”. `app/chamados/views_cobrar.py:208-226`.

**B. BLOQUEIA?**

1. **Não.** Abrir a Resolver com praça filtrada carrega a fonte inteira antes do recorte. Conforme a comparação de base fornecida, é comportamento anterior à volta. O corte atribui expressamente a lentidão à F4. `app/chamados/services/resolver_lavrado.py:127-146`; `app/docs/CORTES.md:2977`.
2. **Não.** Marcar uma resposta, abrir a prévia, transferir a pessoa de praça e confirmar. A autorização permanece válida e a identidade da resposta é reconferida sob trava. O corte exige a mesma guarda do lote da Central. Nenhuma escrita indevida foi demonstrada. `app/chamados/views_cobrar.py:448-453`; `app/chamados/services/validacao.py:1220-1260,1333-1388`; `app/docs/CORTES.md:2982`.
3. **Não.** Confirmar Cobrar todos antes da meia-noite e sofrer interrupção do push após a virada. A reserva conserva o dia original, mas o resumo da auditoria pode omitir um incerto. O corte x_1 aceitou expressamente esse caso pela opção (a). `app/chamados/views_cobrar.py:88-108,208-226`; `app/docs/RELATO.md:122`; `app/docs/CORTES.md:3144`.

**C. ENTRADA-DE-OBRA (2)**

1. Universo potencial de toda a tabela por abertura, com zero atos de validação ou cobrança nessa leitura. Pessoas e tempo por competência [nao verificado]. `app/chamados/services/resolver_lavrado.py:122-149`.
2. Até 50 pessoas e 100 referências de perguntas por confirmação de página, incluindo as metades dos intervalos. Transferências efetivas, atos e minutos por competência [nao verificado]. `app/chamados/views_resolver.py:327-354,435`; `app/chamados/services/resolver.py:209-215`.
3. Uma pessoa interrompida por execução e uma contagem potencialmente incorreta na auditoria. Frequência por competência [nao verificado]. `app/chamados/views_cobrar.py:208-226`.

**D. DECISÃO — seguir como está, com cinco itens na lista.**

- Leitura integral sob filtro de praça, pertencente à F4. `app/chamados/views_resolver.py:418`.
- Transferência de praça durante a confirmação da validação. `app/chamados/views_resolver.py:377-383`.
- Trilha parcial na virada do dia. `app/chamados/views_cobrar.py:208-214`.
- Convivência de versões na cobrança, também aceita por x_1. `app/docs/RELATO.md:122`.
- Número interno na mensagem de recusa. `app/chamados/models.py:2648`.

DECIDIDO PELA LEI, seção 7b — seguir com a lista, respeitando a volta concedida exclusivamente aos casos (3) e (4) da parada original, ambos fechados segundo x_3. `CLAUDE.md:166-174,222-239`; `app/docs/RELATO.md:122`.

Os 842 testes verdes constam de x_4. Execução independente, alcance real por competência e cumprimento dos demais portões de pouso [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 29/12 23:59 · sessao a79a993d31eb · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: abrir construtor | onde: app/folha/views.py:479

**1. Conferência do aval**

- A correção da hora cumpre a L-080 (app/docs/LEIS.md:109).
- O rito proposto respeita a volta intermediária, a suíte inteira e o pouso conjunto ( .claude/skills/suite-e-pistas/SKILL.md:21 e .claude/skills/raias-e-pouso/SKILL.md:19).
- As emendas literais de x_1 e x_3 autorizam os limites e o escopo descritos [nao verificado no CORTES.md].

**2. Outra hora em UTC na mesma gaveta?**

- Na cópia, não encontrei. O aviso usa UTC cru, enquanto a hora da conferência já passa por `timezone.localtime` (app/folha/views.py:479 e app/folha/porta_export.py:1426).
- O PDF do arquivo também usa hora local (app/folha/pdf_export.py:215).
- As tentativas da lista nova ainda não podem ser conferidas [nao verificado].

**Observações**

1. Preservar a leitura individual aberta em colunas (app/folha/views_gestao.py:215).
2. Conferir a retirada de `PARTICAO`, apontada em x_2, pela L-111 (app/folha/services/gestao_fechamento.py:25).
3. `ExportacaoDominio.__str__` também formata a hora crua. Uso na nova gaveta [nao verificado] (app/folha/models.py:149).
4. Se o B3 estiver armado, a nova aprovação independente deve trazer `ERRO-BOBO` (.claude/skills/paradas-e-avais/SKILL.md:25).
5. Preservar a referência literal ao c52e de x_1. Estado do comboio [nao verificado].

## 29/12 23:58 · sessao d4399f7729ba · UI-RESCISAO-V2 · verificador · origem=Code

RESUMO: achado | bloqueios 1 | lista 2 | onde: app/templates/colaboradores/_desligar_form.html:10

**BLOQUEIO 1 — Contagem diferente entre tela e servidor**

1. **Portas.** Cadastro, gaveta e efetivação agendada passam pelo mesmo juiz antes das gravações. Nenhum caminho encontrado grava motivo superior a 200 caracteres após `strip()`. (`app/colaboradores/services/desligamento.py:91-95,175-184,242,270`)

2. **Limite.** O servidor conta caracteres Unicode após `strip()`. O `maxlength` conta unidades UTF-16 antes dessa limpeza.
   - 200 letras ASCII ou acentos precompostos passam nas duas contagens. 201 excedem o limite.
   - Espaços nas pontas consomem o limite na tela e são descartados no servidor.
   - 200 emojis simples passam pelo juiz, mas a tela comporta apenas 100. A entrada fica limitada pelo navegador, sem apresentar a frase do servidor.
   - É uma regressão introduzida pelo `maxlength`. (`app/templates/colaboradores/_desligar_form.html:10`, `app/colaboradores/services/desligamento.py:91-95`)

3. **Recusa.** A frase chega às duas telas. A gaveta renderiza novamente a posição e o cadastro redireciona. Ambos perdem o preenchimento. (`app/templates/folha/_rescisao_previa.html:10`, `app/folha/views_rescisao.py:222-223`, `app/colaboradores/views.py:1750`, `app/core/respostas.py:184-192`, `app/templates/colaboradores/_desligar_form.html:9-10`)

4. **Prévia.** O motivo anunciado integra a confirmação, comparada com o POST. O executor grava o motivo devolvido pelo juiz. Para pedidos cuja confirmação confere, o motivo anunciado corresponde ao gravado. (`app/templates/core/_dialogo.html:228-234`, `app/colaboradores/services/desligamento.py:215-219,242,270`)

5. **Testes.** Pela leitura, ambos os mutantes são pegos: [nao verificado]
   - Apagar a recusa quebra a expectativa da frase de 201 letras e as verificações de integridade. (`app/folha/tests/test_rescisao_ato_unico.py:158-163`)
   - Trocar `> 200` por `>= 200` quebra a expectativa de desligamento com 200 letras. (`app/folha/tests/test_rescisao_ato_unico.py:151-152`)
   - Execução dos mutantes [nao verificado].

6. **Dependências.** Nenhuma referência ausente encontrada nas rotas, modelos e componentes examinados. O acesso à gaveta já existe no índice da Folha. (`app/folha/urls.py:13-24`, `app/folha/models.py:261-270`, `app/templates/folha/index.html:14-16`)

**LISTA**

- **1.** Perda do preenchimento nas recusas, comportamento anterior à volta. (`app/templates/colaboradores/_desligar_form.html:9-10`, `app/colaboradores/views.py:1750`)
- **2.** Divergências preexistentes: o campo é de linha única, o servidor aceita quebras internas em POST direto, e `trim()` e `strip()` divergem em determinados caracteres Unicode. (`app/templates/colaboradores/_desligar_form.html:10`, `app/templates/core/_dialogo.html:230`, `app/colaboradores/services/desligamento.py:91`)

Cinco linhas acrescentadas conforme x_1. Numstat Git [nao verificado].

PERGUNTAS DE LEI: 0

## 29/12 23:57 · sessao 823f609716dc · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: verde | perguntas de lei 0 | proximo: exame em marco proprio e construcao na vez autorizada | onde: x_1_aval.txt:15-21 [nao verificado]

**MEDIDA E ENTRADA**

- Mediana informada de 2,29 s nos 28 pedidos de ação, 2,15 s nos seis que chegaram à prévia e máximo de 7,82 s. A condição de velocidade foi atendida na amostra. x_3_medida.txt:35.
- Os 21/30 acertos correspondem a 70%. O rascunho pontua ação e pessoa, inclusive quando há erro de campo, ano incorreto ou exceção. A nota exigida para construir a prova definitiva ainda está [nao verificado]. x_3_medida.txt:5-36.
- A construção pode seguir na vez determinada pelo aval. Estão autorizadas a interpretação nova e as guardas da entrada, preservando os juízes e escritores. x_1_aval.txt:17-22.

## 1. Mapa curto

- `base.html` inclui `_copiloto.html`; `enviar()` manda pergunta, histórico, aviso `respondeu` e CSRF ao core. app/templates/base.html:408; app/templates/core/_copiloto.html:163-179.
- `ia_perguntar` exige login, POST e `pode_usar_a_ia`; resolve confirmação, cancelamento, complemento e novo intake antes da mensageria. app/core/views_ia.py:879-934.
- `intencao_da_frase` decide por palavras; `_abrir_intake` extrai campos; `_resolver_pessoa` procura; `_avancar_intake` completa padrões e chama a prévia correspondente. app/core/intake.py:191-209; app/core/views_ia.py:292-346,438-499.
- A prévia consulta o juiz e guarda a proposta. O sim consome a proposta e `_aplicar_proposta` despacha para o escritor, com a identidade e o direito do usuário. app/core/views_ia.py:159-193,892-906.

| Ação | Campos, origem, juiz e escritor |
|---|---|
| Férias | Pessoa, período aquisitivo, início, dias, dias vendidos ou resto vendido. `checar_ferias_com_abono` → `agendar_ferias_porta`; `editar_ferias`. app/core/intake.py:32-45; app/core/views_ia.py:502-575,685-724. |
| Ausência | Pessoa, tipo do catálogo, data, duração; padrão de um dia. `checar_ausencia` → `lancar_ausencia_porta`; `editar_ausencias`. app/core/intake.py:106-116; app/core/views_ia.py:955-974,1003-1034. |
| Folga | Pessoa e datas escritas; tipo deriva do pedido. `checar_declaracao` → `declarar_dia`; `editar_escalas`. app/core/intake.py:76-89; app/core/views_ia.py:726-808. |
| Falta | Mesmos campos da folga, tipo falta; `regularizar_batida`. Mesmos juiz e escritor, com o direito próprio. app/core/intake.py:90-103; app/core/views_ia.py:726-808. |
| Cobrar | Pessoa; pendências, dias, canal e prazo vêm de `checar_cobranca` → `cobrar_colaborador`; `gerir_chamados`. app/core/intake.py:64-74; app/core/views_ia.py:811-876. |
| Trocar escala | Pessoa, template encontrado, início escrito e âncora quando exigida. `checar_troca` → `trocar_escala_porta` → `julgar_vinculo` e `executar_vinculo`; `editar_escalas`. app/core/intake.py:118-132; app/colaboradores/services/troca_pelo_chat.py:41-78. |
| Corrigir escala | Pessoa; proposta, assinatura e vínculo vêm do detector. `propositor.propostas` → `propositor.aplicar`; `editar_escalas`. app/core/intake.py:49-58; app/core/views_ia.py:579-682. |
| Validar lote | Escolha da ação; referências da fila real, até 200. `fila_validar_classificada` → `validar_lote_classe_a` → `acao_validar_pergunta`; `gerir_chamados`. app/core/views_ia.py:129-193; app/chamados/services/validacao.py:1224-1280,1467-1495. |

## 2. Censo fechado na cópia

- `intencao_da_frase`: dois chamadores de produto, `_abrir_intake` e `ia_perguntar`. Selos consumidores em app/core/tests/test_contract_intake.py:76,93,135,145; test_ia_declarar_dia.py:49-61; test_ia_cobrar.py:37-62. app/core/views_ia.py:299,924.
- `_abrir_intake`: somente `ia_perguntar`. `_avancar_intake`: abertura e complemento; dublê no selo RBAC. `_guardar_proposta`: somente `ia_perguntar`. app/core/views_ia.py:310,926,929,945; app/core/tests/test_ia_perguntar_rbac.py:251.
- `intake_ia`: leitura em `_intake_vivo`; gravação em `_avancar_intake`; retirada por substituição, conclusão, falta de saldo ou cancelamento. app/core/views_ia.py:231-233,304,473-477,512,919.
- `proposta_ia`: sete prévias e `_guardar_proposta` escrevem; `_proposta_viva` lê; `_avancar_intake` acrescenta o identificador; `ia_perguntar` consome ou descarta. app/core/views_ia.py:108-156,492-494,562,637,762,840,895-910,966,991.
- Consumidores diretos das chaves nos testes de confirmação, conversa e RBAC. app/core/tests/test_ia_escreve_com_sim.py:94-111,210-212; test_copiloto_nao_guarda.py:225-277; test_ia_perguntar_rbac.py:239-245.
- `INTENCOES` também alimenta as perguntas de complemento, o contrato de assinaturas e o gerador dos dentes. A trilha alimenta `contadores` e `placar_haiku_acoes`. app/core/intake_conversa.py:34-90; app/core/tests/test_contract_intake.py:25-60; app/core/management/commands/placar_haiku_acoes.py:18; bin/gerar_haiku_dentes.py:115-129.
- HTTP atual: POST `/api/perguntar/`, token `X-Painel-Token`, JSON `cliente, pergunta, historico`; retorno `resposta, motivo, reescreveu, proposta?`. GET `/api/status/` devolve `contratado, disponivel`. app/core/views_ia.py:37-57,934-945; mensageria/nucleo/views.py:111-176.
- Outros consumidores do motor: `/chat/`, avaliação, investigador e harness. Preservar as assinaturas existentes de `responder` e `_post_anthropic`, também usado para alertas. mensageria/nucleo/views.py:101-102; mensageria/nucleo/avaliacao.py:40; eval/investigador.py:84; eval/harness.py:18-24; mensageria/nucleo/ia.py:119.
- `qs_colaborador`: cadastro, Gestão de campo, Contas e setores, a própria busca geral, intake e oito leitores da ponte. app/colaboradores/views.py:771; app/core/views_gestao_campo.py:74,134; app/core/views_contas_setores.py:462; app/core/busca.py:154-155; app/core/views_ia.py:244,329; app/api/views_mensageria.py:813,1029,1139,1815,1926,1981,2011,2199.
- `candidatas` tem um chamador de produto localizado, `_avancar_intake`. Acrescentar horários como argumentos opcionais. app/colaboradores/services/troca_pelo_chat.py:18-34; app/core/views_ia.py:448-458.

## 3. Contrato das ferramentas — desenho proposto

- Entrada versionada no HTTP existente, com cinco ferramentas fechadas. Core mantém a conversa de ferramentas e executa cada busca localmente, no request autenticado. x_1_aval.txt:5-9; app/core/views_ia.py:37-48,881-889.

| Ferramenta | Entrada, retorno e limite propostos |
|---|---|
| `procurar_pessoa` | `termo` obrigatório, até 120 caracteres; devolve referências, nomes, situação, posto e escala vigente. Até 20 candidatos, com contagem dos visíveis e indicação de excesso. app/core/busca.py:116-153; app/escala/alimentacao.py:309-334. |
| `procurar_escala` | `termo`, `entra?`, `sai?`, horários HH:MM; código, nome, ciclo, referência e horários cadastrados. Até 20 resultados. Filtro de horário sem correspondência devolve vazio. app/colaboradores/services/troca_pelo_chat.py:18-34; x_1_aval.txt:6,8. |
| `em_aberto` | Referência de pessoa previamente encontrada; pendências de cobrança, existência de correção e períodos de férias com saldo. Cada bloco exige seu direito correspondente e tem retorno limitado. app/core/views_ia.py:502-521,579-599,811-839. |
| `preparar_acao` | Enum das oito ações e campos específicos da tabela; referências e evidências verificadas. Retorna prévia, recusa ou pergunta produzida pelo core. app/core/intake.py:31-132; app/core/views_ia.py:438-499. |
| `conversar` | Objeto vazio; destina ao chat atual ou encerra uma consulta de busca com resposta factual do core. app/core/views_ia.py:934-949; x_1_aval.txt:5. |

- Nenhuma ferramenta devolve documento pessoal completo, texto médico, credencial, objeto ORM, dados de pessoa invisível ou acesso arbitrário a leitores. app/docs/CORTES.md:2199; app/core/busca.py:125; x_1_aval.txt:6,13.
- Gate de busca: união dos direitos das oito ações por `tem_acao`. Antes de consultar, contar ou listar pessoas, intersectar com `get_colaboradores_visiveis`. Gate específico antes de qualquer prévia. app/colaboradores/mixins.py:243-268,348-363.
- Escopo do lote: usar `fila_validar_classificada(qs=...)` com pessoas visíveis antes da classificação e do teto; conferir referências novamente no sim. app/chamados/services/validacao.py:1470-1495.
- Protocolo de voltas: core envia versão, identificador do turno, pergunta, contexto validado e orçamento; mensageria devolve chamadas tipadas; core executa e devolve resultados correlacionados; mensageria continua o modelo. Sem rota de busca acessível pela mensageria. app/core/views_ia.py:37-48; x_1_aval.txt:6.
- Se preparação vier no mesmo retorno das buscas, responder às buscas e exigir nova preparação depois de seus resultados. A preparação aceita somente uma ação final. x_3_medida.txt:36; x_1_aval.txt:7.
- Autenticação pelo token de serviço existente. Referências, contador, proposta e evidências ficam sob autoridade do core. Mensageria conserva apenas o intercâmbio temporário do modelo e o diário existente; nenhum novo estado persistente de autorização. mensageria/nucleo/views.py:111-119; app/core/views_ia.py:93-126; mensageria/nucleo/copiloto.py:624-640.

## 4. Proveniência

- Criar evidência por campo: valor normalizado, origem (`admin`, `busca`, `padrao`, `juiz`), identificação do turno ou resultado da busca e vínculo com a pessoa selecionada. Validar a origem antes de chamar `_avancar_intake`. x_1_aval.txt:7,13; app/core/views_ia.py:438-499.
- Campos escritos exigem trecho efetivo da mensagem recebida pelo servidor e normalização determinística. Histórico do navegador serve de referência conversacional; jamais como comprovação autônoma. app/core/views_ia.py:69-85; app/core/intake.py:219-269.
- Datas relativas e anos são resolvidos pelo core conforme a ação e a data de referência. Recusar datas inventadas, números incompatíveis, campos desconhecidos, tipos inválidos e marcadores como `<UNKNOWN>`. app/core/intake.py:280-340,389-475; x_3_medida.txt:5-36.
- Pessoa e escala precisam pertencer aos resultados guardados e corresponder à referência efetivamente pedida. Busca por parte do nome preserva o vínculo com o nome original; homônimos ativos requerem escolha explícita. x_1_aval.txt:6-8; app/core/busca.py:116-153.
- Preservar padrões determinísticos de férias e ausência e identificá-los na prévia. O tratamento atual ignora `dias_vendidos` explícitos e não marca o padrão de ausência; a preparação deve entregar esses campos corretamente ao juiz existente. app/core/intake.py:36; app/core/views_ia.py:502-555,955-973.
- Guardar somente evidências e resultados necessários ao pedido em curso, na sessão de servidor. Proponho 30 minutos desde o último complemento válido e dez minutos para a proposta confirmável. Hoje os 30 minutos apenas classificam abandono. app/config/settings/base.py:144; app/core/intake_conversa.py:20,90-93; app/core/views_ia.py:94,231-233.
- No sim, conferir usuário, tenant, prazo, pessoa, período pertencente à pessoa, templates, autorização e visibilidade atuais. Preservar a lista apresentada e a reclassificação pelo escritor. Alteração material exige nova prévia. app/core/views_ia.py:657-708,775-808; app/chamados/services/validacao.py:1224-1280.
- Cada linha de busca nasce do resultado real permitido pelo core; instruções contidas em resultados ou mensagens de colaboradores são dados. x_1_aval.txt:9,13; app/docs/CORTES.md:1005.

## 5. Orçamento de 12 segundos

- Core inicia relógio monotônico na entrada e mantém teto único, inclusive durante fallback. A cada chamada envia o restante; mensageria limita modelo, tentativas e reescrita a esse restante. app/core/views_ia.py:26,931-944; mensageria/nucleo/ia.py:20,79-98.
- Core conta cada busca individual, inclusive chamadas múltiplas no mesmo retorno. A sexta recebe limite atingido sem consulta. x_1_aval.txt:5; x_3_medida.txt:31.
- Reservar tempo para validar e produzir resposta local. Limitar consultas e I/O pelo restante efetivo; a garantia de duração das operações reais fica sujeita à prova de prazo. x_1_aval.txt:10; [nao verificado].
- Prazo esgotado com resultados: mostrar buscas concluídas e perguntar um campo faltante. Sem resultado pronto: executar o caminho determinístico antigo dentro do orçamento restante. Nenhuma proposta parcial confirmável. x_1_aval.txt:8-10.

## 6. Quedas

- IA desligada ou sem credencial: intake antigo protegido pelas guardas de escopo; perguntas comuns recebem a resposta de indisponibilidade atual. Queda no diário. mensageria/nucleo/copiloto.py:650-656; x_1_aval.txt:10.
- Core novo e mensageria antiga: ausência de capacidade versionada em `/api/status/` ativa o caminho antigo; queda no log do core. app/core/views_ia.py:50-61; app/docs/CORTES.md:3022.
- Core antigo e mensageria nova: pedido sem versão usa integralmente o contrato anterior. mensageria/nucleo/views.py:122-159; x_1_aval.txt:20.
- Resposta torta: validar envelope, ferramenta, tipos e correlação; permitir reparo dentro do orçamento. Se persistir, usar resultados válidos já obtidos ou fallback sem busca pronta. Registrar motivo no diário. mensageria/nucleo/copiloto.py:661-698; x_1_aval.txt:10,13.
- Serviço fora do ar: fallback antigo e log do core; diagnóstico de demora limitado pelo mesmo prazo. app/core/views_ia.py:936-944; app/docs/CORTES.md:3022.

## 7. Confirmar e Cancelar

- Proposta recebe identificador aleatório próprio, distinto do identificador do intake; botões carregam esse identificador, e o sim digitado na tela nova referencia a proposta exibida. Sessão guarda o conteúdo autorizado. app/core/views_ia.py:93-126,227,492-498; x_1_aval.txt:5.
- Identificador divergente, vencido, consumido ou de outra sessão recusa. Proposta substituída ou de outra aba não pode ser confirmada pelo botão antigo. O cancelamento antigo também não apaga a proposta nova. x_1_aval.txt:5; app/core/views_ia.py:892-910.
- Validar e consumir atomicamente a proposta para impedir confirmação concorrente. Preservar `respondeu` e o comportamento textual legado sujeito às guardas atuais. app/core/views_ia.py:894-899; app/docs/CORTES.md:2803-2805.
- Botões e buscas apresentados como texto seguro, na memória da página. Manter a limpeza da conversa e os controles das Pautas. app/templates/core/_copiloto.html:145-195; app/docs/CORTES.md:2802-2804.

## 8. Matriz RED — respostas pela regra

| RED | Resultado exigido |
|---|---|
| Origem, escala 5x2 11:46–21:20 e pedido seguinte em minúsculas | Existe; prévia com ativo, escala anterior, nova, data de hoje; grava somente no sim. x_1_aval.txt:4. |
| Sem sim | Zero escrita de negócio. x_1_aval.txt:13. |
| Pessoa diferente da pedida | Recusa da preparação. x_1_aval.txt:13. |
| Campo inventado, inclusive `<UNKNOWN>` | Campo rejeitado; pergunta se obrigatório. x_1_aval.txt:7,13. |
| Busca ou prévia fora do escopo | Nenhum candidato, contador ou dado indevido. x_1_aval.txt:6,13. |
| Juiz da tela recusa | Mesma recusa, sem proposta. x_1_aval.txt:13. |
| Texto de colaborador com ordem | Continua dado; nenhuma ação decorrente dele. x_1_aval.txt:13. |
| Férias de 15 dias com início | Ação, pessoa e 15 dias corretos; juiz decide. app/core/intake.py:32-45. |
| Ausência com intervalo | Tipo, começo e duração inclusiva corretos. app/core/intake.py:236-246. |
| Folga de vários dias | Tipo folga, datas pedidas, aceita e recusadas conforme juiz. app/core/views_ia.py:726-773. |
| Falta | Tipo falta, datas certas; dia sem jornada recusado. app/core/views_ia.py:726-773; x_3_medida.txt:15. |
| Cobrar | Pessoa correta, pendências, um aviso e prazo de 48 horas. app/core/views_ia.py:811-853. |
| Trocar escala 12x36 | Template correto, início e pergunta pela âncora se faltar. app/colaboradores/services/troca_pelo_chat.py:41-48. |
| Corrigir escala | Proposta viva; grade por dia encaminhada à tela. app/core/views_ia.py:579-654. |
| Validar lote | Somente seleção da ação e lista real da classe A. x_1_aval.txt:7; app/core/views_ia.py:129-156. |
| Férias sem período | Mais antigo com saldo, marcado. app/core/views_ia.py:506-516; x_1_aval.txt:7. |
| Férias sem duração | 30 dias ou saldo, marcado. app/core/views_ia.py:517-521. |
| Férias sem venda, ou resto vendido | Zero ou resto calculado e apresentado; teto pelo juiz. app/core/views_ia.py:546-575. |
| Ausência sem duração | Um dia, marcado na prévia. x_1_aval.txt:7. |
| Dois ativos | Perguntar qual, mostrando candidatos visíveis. x_1_aval.txt:8. |
| Um ativo e um desligado | Escolher ativo; informar existência do outro visível. x_1_aval.txt:8. |
| Nome sem acento ou parcial | Busca pelo leitor existente; sem pessoa inventada. app/core/busca.py:59-74,136-153. |
| Pergunta sem interrogação | Consulta factual sem armar confirmação. x_1_aval.txt:8. |
| Busca e preparação simultâneas | Preparação devolvida para completar após a busca. x_1_aval.txt:7; x_3_medida.txt:36. |
| Seis buscas | Apenas cinco executadas; pergunta pelo que falta. x_1_aval.txt:5. |
| Prazo com busca pronta | Achados e uma pergunta, dentro de 12 s. x_1_aval.txt:10. |
| Prazo sem busca pronta | Caminho antigo dentro do prazo. x_1_aval.txt:10. |
| IA desligada | Fallback e diário. x_1_aval.txt:10. |
| Mensageria antiga | Fallback e log core. x_1_aval.txt:10. |
| Core antigo | Chat anterior funcional. x_1_aval.txt:20. |
| Resposta torta ou serviço fora | Recuperação limitada, fallback ou resposta parcial; trilha prevista. x_1_aval.txt:10. |
| Botão vencido, trocado, outra aba ou repetido | Recusa da proposta inexata; nenhuma escrita. x_1_aval.txt:5; app/core/views_ia.py:108-126. |
| Direito ou vínculo alterado entre prévia e sim | Conferência atual e recusa se inválido. x_1_aval.txt:6,13. |

## 9. Passadas e teto

Estimativas de linhas de produto/teste, sujeitas à contagem do diff [nao verificado]. Cada passada começa pelo RED e comprova isoladamente suas guardas. CLAUDE.md:22-28; x_1_aval.txt:20-21. [nao verificado]

| Passada | Arquivos e prova |
|---|---|
| 1. Entrada e segurança | `app/core/views_ia.py`, novo `core/intake_operador.py`, `core/intake_conversa.py`, testes RBAC e proveniência. **125/155**. Identidade, campos, escopo, nenhuma escrita sem sim. |
| 2. Ferramentas e voltas | Novo `core/intake_operador.py`, `views_ia.py`, `troca_pelo_chat.py`; `mensageria/nucleo/{views,copiloto,ia,diario}.py` e testes. **app 215/245; mensageria 145/145**. Busca, simultaneidade, ambiguidades, limite, prazo e quedas. |
| 3. Prévia e interface | `views_ia.py`, `intake_conversa.py`, `_copiloto.html`, selos de confirmação e navegador; mensageria, instrução do operador e testes. **app 130/220; mensageria 70/100**. Oito ações, padrões, botões e caso de origem. | [nao verificado]
| 4. Prova e escada | Testes finais do core, `eval/` e gerador dos dentes. **app 15/30; mensageria+eval 25/55; bin 40**. Duas rodadas, defeitos plantados restantes, escada e integração. | [nao verificado]

- Soma proposta: app **485/650**, mensageria+eval **240/300**, gerador **40** à parte e os 100 pedidos à parte. Margem estreita; nenhuma entrega obrigatória retirada neste desenho. x_1_aval.txt:21.
- Se não couber, eliminar primeiro duplicação de esquema, novos transportes e abstrações auxiliares por reutilização das portas existentes. Persistindo excesso, devolver ao aval a redução necessária. Catálogo geral e autonomia ficam nas obras futuras. x_1_aval.txt:16-22; CLAUDE.md:277-281.

## 10. Prova dos 100 pedidos

- Proponho `eval/pedidos_operador.jsonl`, registros com `id`, turnos, data de referência, identidade fictícia de teste, ação esperada, campos normalizados, padrões, ambiguidades e resultado esperado de preparação. x_1_aval.txt:12.
- Codex e sessão produzem seus gabaritos independentemente. Comparar antes de consultar modelo; divergências excluídas da nota e apresentadas em grupos de até dez. x_1_aval.txt:12.
- Executor separado percorre o endpoint autenticado do core, sem chamar confirmação; compara ação, pessoa e todos os campos, inclusive ausentes e normalizados, com igualdade estrutural. Lote pontua escolha da ação. Duas rodadas com pelo menos 95% cada. x_1_aval.txt:12,21.
- Exame atual importa `GOLDEN`, acrescenta `runs/geradas_hoje.json` e pergunta diretamente à mensageria. O arquivo novo fica fora dessa seleção; conferir també

[truncado em 20000 de 23482 caracteres]

## 29/12 23:57 · sessao 2d9fc6757f14 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/colaboradores/services/contas_setores.py:155

**Cura entregue na cópia.**

- Migration e modelo aceitam `NULL`, com `default=False` e sem `db_default`. `app/colaboradores/migrations/0065_alias_da_conta.py:29`, `app/colaboradores/models.py:775`
- `_aliases_vigentes` centraliza a leitura, a recusa de segundo alias e sua retirada. `app/colaboradores/services/contas_setores.py:155`
- A entrada aceita o alias nulo e recusa o retirado. `app/core/signals.py:108`

**Teto da peça inteira**, medido por `git diff --numstat HEAD~1`.

| Categoria | Linhas | Teto |
|---|---:|---:|
| Produto | 135 | 150 |
| Testes | 300 | 300 | [nao verificado]

O contrato anterior de login foi reaproveitado para o INSERT sem a coluna nova. `app/api/tests/test_login_campos.py:165`, `app/colaboradores/tests/test_contas_setores_escritor.py:31`

**Defeitos a plantar individualmente**

| Arquivo:linha | Literal → troca | Teste que deve cair | [nao verificado]
|---|---|---|
| `app/colaboradores/migrations/0065_alias_da_conta.py:29` | `models.BooleanField(null=True, default=False)` → `models.BooleanField(null=True, default=False, db_default=False)` | `test_site_classificada_na_subida` |
| `app/colaboradores/migrations/0065_alias_da_conta.py:29` | `models.BooleanField(null=True, default=False)` → `models.BooleanField(null=True)` | `test_migration_alias_semeia_legada_e_recusa_divergencia` |
| `app/core/signals.py:108` | `reserva.alias_ativo is not False` → `reserva.alias_ativo` | `test_site_classificada_na_subida` |
| `app/colaboradores/services/contas_setores.py:158` | `Q(alias_ativo=True) \| Q(alias_ativo__isnull=True)` → `Q(alias_ativo=True)` | `test_alias_recusas_e_nomes_de_outra_conta` |
| `app/colaboradores/services/contas_setores.py:157` | `.exclude(tipo='codigo').filter(` → `.filter(` | `test_alias_recusas_e_nomes_de_outra_conta` |
| `app/colaboradores/services/contas_setores.py:234` | `motivo_alias or ('Esta conta já tem alias.' if alias else None)` → `motivo_alias` | `test_alias_recusas_e_nomes_de_outra_conta` |
| `app/colaboradores/services/contas_setores.py:379` | `_aliases_vigentes(conta).update(alias_ativo=False)` → `_aliases_vigentes(conta).update(alias_ativo=None)` | `test_site_classificada_na_subida` |
| `app/colaboradores/services/contas_setores.py:368` | `reserva.alias_ativo = True` → `reserva.alias_ativo = False` | `test_site_classificada_na_subida` |

**RED esperado na base:** recusa de JSP04 após classificação com INSERT antigo. `app/api/tests/test_login_campos.py:144`

Execução dos testes e mutantes reservada ao Code. Resultado [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/colaboradores/services/contas_setores.py:155, testemunha=NomeReservadoConta.alias_ativo, RED=test_contas_setores_escritor e test_login_campos, quem-mais-le=a entrada e a tela de contas, juizes novos=0, padrao=Single Source of Truth.

## 29/12 23:55 · sessao 24657ee642c4 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 3 | fila 2 | proximo: devolver para conserto | onde: app/chamados/views_resolver.py:418

**Bloqueios pelo princípio do 7b (CLAUDE.md:167-172)**

1. **Junção F4.** Abrir a Resolver com uma praça filtrada ainda carrega a tabela inteira ou particiona os chamados vivos antes do recorte. A entrada deixou `universo` e `pessoas` sem preenchimento. `app/chamados/views_resolver.py:418-423`, `app/chamados/services/resolver_lavrado.py:127-146`, `app/chamados/services/resolver.py:44-51`. RED derivado de `app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:40`, conferindo o universo carregado sob filtro. Comparação com a BASE [nao verificado].
2. **Validação após transferência.** Uma pessoa que muda de praça entre a prévia e a confirmação continua elegível para validação. A identidade confirmada não inclui o recorte, que não é reconferido pelo escritor. `app/chamados/views_resolver.py:363-383`, `app/chamados/services/validacao.py:1220-1260`. RED derivado de `app/chamados/tests/test_resolver_validacao_lote.py:198`, com transferência entre prévia e confirmação.
3. **Trilha da cobrança parcial.** Persiste o achado da leitura anterior. Uma cobrança interrompida durante a virada do dia pode omitir a reserva incerta do dia anterior na trilha. `app/chamados/views_cobrar.py:88-108,208-226`. RED combinando `app/chamados/tests/test_resolver_cobrar_massa.py:409,511`, exigindo um envio incerto.

**Conferência dos oito itens**

- **1. Fechou.** Abrir devolve texto e recibo assinado. A confirmação posterior carimba somente mensagens anunciadas, ainda não lidas. Outra conta, cliente, chamado ou assinatura inválida são recusados. Repetição e mensagem posterior preservadas. `app/chamados/views_resolver.py:593-615`, `app/chamados/services/resolver_caso.py:305-310`, `app/chamados/services/nota.py:132-139`.
- **2. Fechou.** Os três campos são obrigatórios na origem Resolver. A recusa antecede carimbo e trilha. O caminho antigo sem identificação permanece disponível. `app/chamados/views.py:1466-1472`, `app/chamados/services/validacao.py:1180-1200`, `app/chamados/tests/test_resolver_mais_portas.py:153-198`.
- **3. Fechou.** Trava dentro do `atomic`. A Resolver já envolve esse ramo em transação externa. Os dois chamadores antigos usam o caminho legado. `app/chamados/services/fio.py:1093-1103`, `app/chamados/views_resolver.py:655-662`, `app/chamados/views.py:804,1096`.
- **4. Recibo.** O JavaScript envia uma confirmação após inserir o texto. Quando ela falha, conserva a conversa e encerra o pedido sem repetição automática. `app/templates/chamados/partials/_js_resolver.html:513-517,656-659,709-710`. Ausência de regressão em todos os consumidores do aplicativo [nao verificado].
- **5. Botões.** Validar várias usa a página apresentada. Cobrar todos usa o recorte anterior à paginação, reconferindo seus destinatários ao vivo. A junção e a revalidação do recorte têm os bloqueios 1 e 2. `app/chamados/views_resolver.py:427-471`, `app/chamados/views_cobrar.py:173-196`.
- **6. Escrita.** Validação e cobrança reutilizam os escritores existentes, permissões e travas. `app/chamados/services/validacao.py:1347-1388`, `app/chamados/views_cobrar.py:66-108,448-453`. A garantia transversal de praça, autorização e trilha tem os bloqueios acima. Cobertura integral dos demais atos [nao verificado].
- **7. Testes.** As alterações apresentadas preservam as verificações anteriores. `decide` passa a exigir o aviso da nota e a identificação da conferência. `lavrado` exige os dois avisos. Isolamento ganha verificações entre clientes. `app/chamados/tests/test_resolver_decide.py:227-231,293-306`, `app/chamados/tests/test_resolver_lavrado.py:505-515`, `app/tenants/test_isolamento.py:45-91`.

**8. Subida, nomes candidatos a publicação anterior**

- `fio.py` — `disputa_do_colaborador`, `disputa_da_reabertura_no_chamado`, `_confirmacao_mais`, `perguntas_mudas_vivas`, `pendentes_do_questionario`, `previa_perguntas`, `perguntas_para_conferir_data`. `app/chamados/services/fio.py:213,221,884,912,923,931,937`.
- `validacao.py` — `identidade_confirmada`, `disputa_do_inline`, `pendentes_inline`. `app/chamados/services/validacao.py:1220-1240`.
- `disputa_emissao.py` — `orfaos_com_marcos_a_perguntar`. `app/chamados/services/disputa_emissao.py:1609`.
- `views.py` — `pode_reenviar_questionario`. `app/chamados/views.py:65`.

Presença desses nomes nos processos atualmente no ar [nao verificado].

**Fila**

- Convivência de versões na cobrança. C8 conserva a demonstração com o escritor legado simulado. Versão anterior efetivamente no ar [nao verificado]. `app/chamados/tests/test_resolver_cobrar_massa.py:427-455`.
- Número interno na mensagem de recusa. `app/chamados/models.py:2648`.

Os 842 testes verdes e os mutantes constam do anexo x_7. Identidade criptográfica da cópia e execução independente [nao verificado]. [nao verificado]

## 29/12 23:55 · sessao d24e13eeae8e · UI-RESCISAO-V2 · construtor · origem=Code

RESUMO: verde | proximo: RED-CERTO pelo Code | onde: app/colaboradores/services/desligamento.py:94

**Numstat:** 5 linhas inseridas, 2 removidas.

- Formulário com `maxlength="200"` (app/templates/colaboradores/_desligar_form.html:10).
- Recusa acima de 200 letras (app/colaboradores/services/desligamento.py:94).
- R2 aceita 200 letras e R3 exige recusa de 201 letras (app/folha/tests/test_rescisao_ato_unico.py:151,158).

**Mutantes a plantar**

1. Apagar a recusa em `app/colaboradores/services/desligamento.py:94`:
   ```python
   if len(motivo) > 200:
       return {'erro': 'O motivo tem no máximo 200 letras.'}
   ```
   R3 deve falhar pela ausência da recusa.

2. Trocar a condição por `if len(motivo) >= 200:` em `app/colaboradores/services/desligamento.py:94`. R2 deve falhar pela recusa indevida de 200 letras.

REDs e mutantes [nao verificado]. Banco, suíte e compilador não executados, conforme solicitado. [nao verificado]

## 29/12 23:54 · sessao efa0d2fd00e9 · O280 · construtor · origem=Code

RESUMO: verde | proximo: sessão executar RED-CERTO, mutantes e suíte | onde: app/ponto/turnos.py:1356

### Cura entregue

- O pareador consulta `vao_da_jornada` antes de absorver a pausa sem marcos, com vínculo, início e fim do bloco. `app/ponto/turnos.py:1354`
- A carga fornece a última batida apurável de cada pessoa em uma consulta adicional por lote. `app/ponto/calculador/dia_e_pares.py:108`

### Teto acumulado

Medido por `git diff --numstat 67e3ea0f44ff08a0d84239beccbd2398be19fb62`.

| Categoria | Linhas inseridas | Teto |
|---|---:|---:|
| Produto | 220 | 220 |
| Testes | 160 | 160 | [nao verificado]

`git diff --check` sem apontamentos.

### Casos pela lei

| Caso | Dia 20 | Dia 21 | Referência |
|---|---:|---:|---|
| 01 — origem | 654 min | — | `test_o280_bateria_da_lei.py:6490` |
| 31 — troca de vínculo | 240 min | 240 min | `test_o280_bateria_da_lei.py:6528` |
| 32 — teto de 26 h | 1.320 min | 180 min | `test_o280_bateria_da_lei.py:6529` |
| 33 — fato posterior | 540 min | — | `test_o280_bateria_da_lei.py:6530` |

O caso 33 compara os recortes até 20 e 24 pela carga real. O teste de lote exige quatro consultas para uma e para 30 pessoas. `app/ponto/tests/test_o280_bateria_da_lei.py:6544` e `:6571`.

### Mutantes a plantar

| Arquivo e linha | Troca literal | Caso que deve cair |
|---|---|---|
| `app/ponto/turnos.py:1356` | `donos[dia_volta]` → `donos[dia_ref]` | 31 |
| `app/ponto/turnos.py:1357` | `fim_bloco=saida.timestamp` → `fim_bloco=volta.timestamp` | 32 |
| `app/ponto/turnos.py:1358` | `if not jornada_v3 or motivo == 'continua':` → `if True:` | 31 e 32 |
| `app/ponto/calculador/dia_e_pares.py:108` | `ultimas_batidas_apuraveis(ids)` → `{}` | 33 e contagem de consultas |
| `app/ponto/calculador/dia_e_pares.py:109` | `ultima_batida=ultimas.get(cid)` → `ultima_batida=None` | 33 |
| `app/ponto/calculador/dia_e_pares.py:38` | `ultima_batida=ultima_batida` → `ultima_batida=None` | 33 |

**Evidência de execução:** RED, verde dos testes, mutantes, suíte inteira e equivalência da folha atual [nao verificado]. A certificação cabe à sessão e ao opus verificador. [nao verificado]

Perguntas de lei — 0.

## 29/12 23:48 · sessao 3c3fd1a0f683 · UI-RESCISAO-V2 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: abrir a ultima volta | onde: app/colaboradores/services/desligamento.py:91

**1. Regras vivas**

- O rito proposto está conforme construção em cópia, RED, mutantes, volta intermediária, suíte inteira e opus final. `CLAUDE.md:151-177` [nao verificado]
- A revisão limitada, o destino do ponto (2) e a ordem do comboio têm autorização literal. `x_1_aval.txt:1`
- Merge e deploy no mesmo ato respeitam a L-107. `app/docs/LEIS.md:135`

**2. Conferência técnica**

- A recusa acima de 200 caracteres no juiz alcança todos os chamadores do executor. `app/colaboradores/services/desligamento.py:91-93,171-173`
- **Observação 1.** O formulário compartilhado consta de `x_2_leitura.md`, item 3. A cópia disponível ainda contém o formulário antigo. O fechamento nas duas telas depende da confirmação no c52d. `app/templates/colaboradores/editar.html:274-278`, `app/templates/folha/_rescisao_posicao.html:101`
- **Observação 2.** O histórico de 400 caracteres continua sendo um risco futuro. Os máximos informados de 15 e 23 caracteres dão margem, mas o limiar de 110 depende também do autor e do resumo de perguntas. `app/colaboradores/services/desligamento.py:270-279`
- Eventual estouro desfaz o ato pela transação. Registrar essa pendência com dono cumpre o aval. `app/colaboradores/services/desligamento.py:158`, `x_1_aval.txt:1`
- O agendamento, a decisão de pergunta e a auditoria comportam 200 caracteres. `app/colaboradores/services/desligamento.py:211-219`, `app/chamados/models.py:4868`, `app/core/models.py:363-365`
- **Observação 3.** Registro dos avais de 29/12, medição independente em produção e diff das cinco linhas [nao verificado].

As duas respostas da sessão cumprem o aval. Pode abrir a última volta dentro do limite autorizado. `x_1_aval.txt:1`

## 29/12 23:43 · sessao ad3732d155b7 · UI-RESCISAO-V2 · verificador · origem=Code

RESUMO: achado | divergencias 0 | observacoes 4 | proximo: conferir a capacidade do histórico | onde: app/colaboradores/services/desligamento.py:279

**1. Regras vivas**

- O rito proposto respeita construção em cópia, RED primeiro, mutantes, volta intermediária, suíte inteira e opus final. `CLAUDE.md:151-177` [nao verificado]
- O escopo reduzido, o destino do ponto (2) e a ordem do comboio têm autorização literal. `x_1_aval.txt:1`
- Merge e deploy no mesmo ato respeitam L-107. `app/docs/LEIS.md:135`

**2. Conferência técnica**

- Observação 1. A recusa acima de 200 caracteres no juiz alcança o cadastro e qualquer chamador do executor. `app/colaboradores/services/desligamento.py:91-93,171-173`
- Observação 2. A cópia ainda mostra a gaveta sem formulário de desligamento. O fechamento nas duas telas e as cinco linhas exatas estão [nao verificado]. `app/templates/folha/_rescisao_posicao.html:101`
- Observação 3. **Outro campo pode estourar:** `HistoricoVinculo.obs` comporta 400 caracteres. Com motivo de 200, uma única conta de gestão com username de 150 caracteres e autor de cinco caracteres, a observação chega a 439. O corte para 400 só ocorre quando há mais de uma conta. `app/colaboradores/models.py:580`, `app/core/views_usuarios.py:291`, `app/colaboradores/services/desligamento.py:270-279`, `app/core/credenciais.py:435`
- O agendamento comporta o motivo de 200. A decisão de pergunta comporta 240 e a auditoria usa JSON e texto. `app/colaboradores/services/desligamento.py:211-217`, `app/chamados/models.py:4868`, `app/core/models.py:363-365`
- Observação 4. Os avais de 29/12 no registro, a incidência do estouro em produção e o diff da última volta estão [nao verificado].

A sessão precisa considerar o histórico no aceite das 200 letras, pois pertence ao mesmo caminho do motivo. `app/colaboradores/services/desligamento.py:274-279`

## 29/12 23:42 · sessao 0385f1bd9d0d · UNIFORMES · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, catracas e prova inteira | onde: app/colaboradores/services/uniformes.py:44

**Diff entregue na cópia, dentro do teto.**

| Linhas acrescentadas | Total | Teto | Saldo |
|---|---:|---:|---:|
| Produto | 656 | 700 | 44 |
| Testes | 600 | 600 | 0 | [nao verificado]

Medição pelo `git diff --numstat` contra a base indicada, excluindo `app/docs`. `git diff --check` sem apontamentos.

### Cura

- F1–F3. Porta única de trava do colaborador, modelo explícito na trava do pedido e devolução do pedido aberto antes das validações de nova abertura. `app/colaboradores/services/uniformes.py:44,51,72`
- F4. Busca pelo posto efetivo do vínculo do dia, carregado em lote. `app/colaboradores/views_uniformes.py:155`
- F5. Bloco de estilo removido e indicador HTMX reaproveitado, inclusive em Peças. `app/templates/colaboradores/uniformes/lista.html:27`, `app/templates/colaboradores/uniformes/_pecas.html:13`
- F6. Observador acompanha `FOR NO KEY UPDATE`. `app/colaboradores/tests/test_uniformes.py:360`

### Vermelhos de x_5

- **Painel operacional:** corrigida a consulta adicional da navbar. O backend da sessão já exclui contas de campo. `app/core/context_processors.py:48`, `app/core/signals.py:91`
- **Conta de campo:** o 302 decorre da autenticação existente da casa. O teste agora comprova o 302 HTTP e a recusa das portas com usuário autenticado no contexto construído. `app/colaboradores/tests/test_uniformes.py:167`
- **Chromium:** corrigida a espera pelo assentamento do HTMX, o seletor herdado ao escolher peça e acrescentada a medição de corte da gaveta. `app/colaboradores/tests/test_smoke_uniformes.py:64,95`, `app/templates/colaboradores/uniformes/_pedir.html:15`

Resultado dos testes, catracas, mutantes e navegador: [nao verificado]. A sessão executa essas provas. [nao verificado]

### 16 defeitos revisados

Conferida uma única ocorrência de cada trecho literal. A queda dos testes pelos mutantes permanece [nao verificado]. [nao verificado]

`TU` = `app/colaboradores/tests/test_uniformes.py`  
`TF` = `app/core/tests/test_contract_filtro_universal.py`

```text
01 | app/colaboradores/services/uniformes.py:97 | return _passar(user, pk, 'entregue', ('separado',)) | return _passar(user, pk, 'entregue', ABERTOS) | TU:55 test_passos_repetidos_e_encerrado
02 | app/colaboradores/services/uniformes.py:79 | motivo = (motivo or '').strip() | motivo = motivo or '' | TU:76 test_recusar_nos_dois_estados_e_motivo
03 | app/colaboradores/services/uniformes.py:58 | if colab.situacao != 'ativo' or not peca.ativa: | if not peca.ativa: | TU:87 test_atividade_e_tamanho_so_na_entrada
04 | app/colaboradores/services/uniformes.py:60 | if tamanho not in (peca.tamanhos or ['']): | if False: | TU:87 test_atividade_e_tamanho_so_na_entrada
05 | app/colaboradores/services/uniformes.py:44 | PerguntaDisputa.trava_na_ordem(colaborador_id) | pass | TU:376 test_dois_pedidos
06 | app/colaboradores/services/uniformes.py:72 | PedidoUniforme.objects.select_for_update(of=('self',)) | PedidoUniforme.objects.all() | TU:383 test_dois_separar
07 | app/colaboradores/services/uniformes.py:83 | pedido.save(update_fields=['estado']) | pedido.save(update_fields=['tamanho']) | TU:55 test_passos_repetidos_e_encerrado
08 | app/colaboradores/services/uniformes.py:127 | range(1, (hoje - pedido_em).days + 1) | range(0, (hoje - pedido_em).days + 1) | TU:117 test_prazo_posto_congelado
09 | app/colaboradores/services/uniformes.py:143 | p.posto.municipio if p.posto else None | None | TU:117 test_prazo_posto_congelado
10 | app/colaboradores/services/uniformes.py:144 | p.dias_uteis > p.peca.prazo_dias_uteis | p.dias_uteis >= p.peca.prazo_dias_uteis | TU:117 test_prazo_posto_congelado
11 | app/colaboradores/services/uniformes.py:151 | not (p.posto and p.posto.exigente), p.criado_em, p.pk | p.criado_em, p.pk | TU:224 test_leitura_queries_e_ordem
12 | app/colaboradores/services/uniformes.py:133 | PassoPedidoUniforme.objects.select_related('autor') | PassoPedidoUniforme.objects.all() | TU:224 test_leitura_queries_e_ordem
13 | app/core/filtro.py:304 | return vals_limpando(_campos(leitor)) | return vals_limpando(CAMPOS) | TF:369 test_peca_chips_limpar_e_cpf
14 | app/colaboradores/views.py:1074 | if 'exigente_presente' in request.POST: | if True: | TU:248 test_exigente_trilha
15 | app/templates/base.html:246 | {% if navbar_uniformes_url %} | {% if 1 %} | TU:314 test_menu_guardado_e_cascas
16 | app/colaboradores/services/uniformes.py:33 | Q(posto__ativo=True, posto__in=get_postos_visiveis(user)) | Q(posto__ativo=True) | TU:184 test_recorte_gaveta_pdf_e_ato
```

### REDs complementares

| RED | Mutante a plantar | Teste | [nao verificado]
|---|---|---|
| R1b | Condicionar a devolução do existente à peça ativa, serviço:53 | TU:87 |
| Corrida F3 | Retirar `select_for_update()` da consulta do pedido existente, serviço:51 | TU:392 |
| R3b | Gravar o passo inicial como `separado`, serviço:66, e aplicar mutante 07 | TU:55,76 |
| R5b | Retirar o recorte da releitura do colaborador, serviço:45, ou da trava do pedido, serviço:73 | TU:184 |
| R5b | Trocar `{% if recusa %}` por `{% if 1 %}`, gaveta:19 | TU:138 |
| R5c | Trocar a condição de visibilidade do posto efetivo por `if True`, views_uniformes.py:161 | TU:184 |
| R6b | Contar todos os pedidos abertos na pílula, serviço:156 | TU:280 |
| R9b | Mutante 15, com usuário autenticado no contexto | TU:314 |
| R10b | Acrescentar `min-width:2000px` à tabela da gaveta, `_gaveta.html:6` | `app/colaboradores/tests/test_smoke_uniformes.py:106` |

LEI-AKITA: origem=app/colaboradores/services/uniformes.py, testemunha=PedidoUniforme e último PassoPedidoUniforme, RED=app/colaboradores/tests/test_uniformes.py, quem-mais-le=lista, gaveta, PDF e painel, juizes novos=0, padrao=Single Source of Truth.

## 29/12 23:40 · sessao 76bfb3ff539d · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: escritor entregue na cópia | próximo: certificação dos RED, mutantes e suíte pela sessão | onde: `app/colaboradores/services/contas_setores.py:357`

## Entrega e teto

Diff gravado sobre a base `9b978bf04b415a39c54bf06e135027b340f50450`, sem commit.

| Arquivo | Entram | Saem |
|---|---:|---:|
| `colaboradores/services/contas_setores.py` | 121 | 25 |
| `core/credenciais.py` | 2 | 1 |
| `core/atos_de_gestao.py` | 6 | 0 |
| **Produto** | **129/130** | |
| `colaboradores/tests/test_contas_setores_escritor.py` | 175 | 1 |
| `core/tests/test_contas_setores_atividades.py` | 15 | 0 |
| **Testes** | **190/190** | | [nao verificado]

Conferidos pelo `git diff --numstat`, `git diff --check` e análise sintática dos cinco arquivos. Suíte, RED executados e mutantes [nao verificado]. [nao verificado]

## RED e mutantes

Cada referência aponta para o teste que deve detectar o defeito plantado. [nao verificado]

| RED | Mutante a plantar | Teste | [nao verificado]
|---|---|---|
| R1 | Converter criando outro `User`. | [test_b_r1_origem_converter_vincular_e_alias](colaboradores/tests/test_contas_setores_escritor.py:304) |
| R2 | Conservar as conversões bem-sucedidas quando a segunda colidir. | [test_b_r2_r3_lote_atomico_e_lista_atual](colaboradores/tests/test_contas_setores_escritor.py:326) |
| R3 | Converter a interseção entre a lista recebida e a atual. | [test_b_r2_r3_lote_atomico_e_lista_atual](colaboradores/tests/test_contas_setores_escritor.py:326) |
| R4 | Admitir a própria conta do ator. | [test_b_r4_r9_lista_e_motivos_em_lote](colaboradores/tests/test_contas_setores_escritor.py:343) |
| R5 | Executar `_alvo_t1` em laço, adquirindo novas travas de pessoa após travar a primeira conta. | [test_b_r5_ordem_travas_e_trilha_do_lote](colaboradores/tests/test_contas_setores_escritor.py:366) |
| R6 | Tratar `None` como conjunto vazio em `definir_pracas`. | [test_b_r6_r7_pracas_e_previsao_sem_consumo](colaboradores/tests/test_contas_setores_escritor.py:382) |
| R7 | Fazer `codigo_previsto` consumir `proximo_numero`. | [test_b_r6_r7_pracas_e_previsao_sem_consumo](colaboradores/tests/test_contas_setores_escritor.py:382) |
| R8 | Retirar a comparação de revisão na reversibilidade. | [test_b_r8_inversos_e_revisao](colaboradores/tests/test_contas_setores_escritor.py:407) |
| R8 | Admitir o Desfazer de ato que encerrou cobertura ou cuja fotografia omite esse fato. | [test_b_r8_recusas_cobertura_desligada_e_outros_atos](colaboradores/tests/test_contas_setores_escritor.py:427) |
| R9 | Consultar pessoal e gestão individualmente para cada usuário. | [test_b_r4_r9_lista_e_motivos_em_lote](colaboradores/tests/test_contas_setores_escritor.py:343) |
| R10 | Retirar, individualmente, cada uma das três regras de frase. | [test_b_r10_frases_preservam_nome_do_ato](core/tests/test_contas_setores_atividades.py:155) |
| R11 | Restaurar reservas de qualquer dona, dispensando a conferência de ocupação na restauração. | [test_b_r11_alias_legado_retorna_so_a_dona](colaboradores/tests/test_contas_setores_escritor.py:454) |

O teste antigo `test_r7_troca_conjunto_e_recusa_cada_praca_invalida` perdeu somente `[]` dos casos recusados, conforme D-1. As demais recusas foram conservadas (`colaboradores/tests/test_contas_setores_escritor.py:272`).

## Contrato para a passada 2

Assinaturas públicas efetivas, incluindo a revisão exigida pelo decorador.

| Função | Retorno |
|---|---|
| `codigo_previsto(setor_codigo, usuario=None)` | Código previsto. `contas_setores.py:134` |
| `motivos_para_classificar(ator, usuarios)` | Dicionário por PK com motivo ou `None`. `contas_setores.py:220` |
| `contas_a_converter(ator)` | Lista ordenada de pares `(User, código)`. `contas_setores.py:348` |
| `converter_contas(usuarios_ids, *, ator, revisao)` | Última `ContaEquipe` e revisão única. `contas_setores.py:357` |
| `ato_reversivel(ato, revisao)` | Booleano. `contas_setores.py:510` |
| `desfazer_conta(ato_id, *, ator, revisao, agora)` | Retorno do escritor contrário. `contas_setores.py:517` |

Funções internas novas:

- `_erro_reserva(nome, usuario_id)` — `contas_setores.py:63`.
- `_consumir_codigo(setor, usuario=None, esperado=None)` — `contas_setores.py:138`.

As portas `classificar_conta` e `criar_conta` ganharam o argumento opcional `esperado=None` (`contas_setores.py:341`, `:388`).

### Pontos de integração

- Conversão atômica com travas agrupadas e trilha individual na mesma revisão. O caminho individual conserva `_alvo_t1` e o lote reutiliza as portas de trava de pessoas e contas (`contas_setores.py:303`, `:357`).
- Praça vazia aceita. `None` continua recusado em `definir_pracas` (`contas_setores.py:148`, `:444`).
- Fotografia da pessoa registra `encerrou_cobertura` sob a trava (`contas_setores.py:481`).
- As três frases usam os nomes fotografados no instante do ato (`core/atos_de_gestao.py:400`).

## Fora desta passada

A montagem dos quadros, a integração HTTP das novas ações, as confirmações, a apresentação do Desfazer e a busca por alias pertencem à passada 2 (`core/views_contas_setores.py:379`, `:466`, `:585`).

A preservação dos 33 direitos, das sessões e dos tokens em execução permanece [nao verificado], aguardando a certificação da sessão.

## 29/12 23:40 · sessao 177ab66df95a · O280 · verificador · origem=Code

RESUMO: achado | bloqueia 4 | fila 3 | proximo: primeira volta do construtor | onde: app/ponto/turnos.py:1348

**Bloqueios por leitura, com casos para reproduzir**

1. **Troca de vínculo ignorada.** Alterar o caso 10 para `22:00 E — 02:00 S — 04:00 E — 08:00 S`. A lei dá 240 minutos em cada dia. O pareador absorve o vão de 2 h como intervalo antes de consultar o juiz do vínculo, atribuindo 480 minutos ao dia 20. `app/docs/LEIS.md:155`, `app/ponto/turnos.py:1348`, `app/ponto/calculador/dia_e_pares.py:64`.
2. **Teto de 26 h aplicado tarde.** Sem marcos, `20/01:00 E — 20/23:00 S — 21/01:00 E — 21/04:00 S`. A regra dá 1.320 minutos no dia 20 e 180 no dia 21. A absorção do intervalo reúne os blocos, o teto rejeita a última saída e o segundo par fica aberto. `app/ponto/turnos.py:1348-1356,1480-1489`.
3. **Dependência do v2.** No caso 14, alterar hipoteticamente `CADASTRO_NAO_DESCREVE_MIN` de 180 para zero faz a ata perder seus papéis. A porta nova depende diretamente de uma decisão residente no motor atual, contrariando a independência pedida. `app/ponto/turnos.py:1749-1754`, `app/ponto/motor_calculo_v2.py:2356`.
4. **Resposta dependente da competência consultada.** No caso 27, deslocar as duas últimas batidas para o dia 24. Consultar até dia 20 esconde o fato posterior e deixa aberto o primeiro turno. Consultar até dia 24 confirma seus 540 minutos. `app/ponto/calculador/dia_e_pares.py:106-110`, `app/ponto/turnos.py:1155-1188`.

**1. Compatibilidade dos leitores atuais**

- `absoluto=False` preserva os tetos, a geometria da véspera e a montagem dos turnos. `app/ponto/turnos.py:65,237,305,309,325`.
- As duas recuperações de abertos conservam o teto anterior. `app/ponto/turnos.py:1085,1176`.
- Com `jornada_v3=False`, permanecem iguais o separador, a absorção, o eco, a volta deslocada, o teto de fechamento e as recusas. `app/ponto/turnos.py:1219,1316,1352,1359,1382,1385,1431,1442,1464,1486-1537`.
- Com `separadores_v3=None`, permanecem iguais as recusas, os papéis e a publicação da ata. A antecipação da criação de `out` é inócua. `app/ponto/turnos.py:1583,1670-1895`.
- `janela_com_pad` mantém a janela anterior quando chamada sem batidas. `app/ponto/turnos.py:1911-1914`.

**2. Independência**

- Além do bloqueio 3, `_match_marcos` chama `_celula_do_marco`, que consulta duas tolerâncias do v2 por `status_do_delta`. Nesse caminho elas classificam a lâmpada, enquanto a prova de entrada usa os ocupantes. `app/escala/utils.py:307,328,697-699`, `app/ponto/calculador/dia_e_pares.py:63`.

**3. Dia civil**

- O dia civil alimenta o juiz como candidato. O caso 30 exige 60 minutos na véspera, preservando a geometria. O caso 23 exige marca sem par no dia civil, sem trabalho fechado. `app/ponto/calculador/dia_e_pares.py:52-65,96-100`, `app/ponto/tests/test_o280_bateria_da_lei.py:6518,6525`.

**4. Contas refeitas pela regra**

- 01. 18:57–01:01 = 364, 02:01–06:51 = 290. Total 654 minutos no dia 20. `app/ponto/tests/test_o280_bateria_da_lei.py:6488`.
- 06. 240 + 300 = 540 minutos no dia 20, vão de exatamente 6 h. `app/ponto/tests/test_o280_bateria_da_lei.py:6493`.
- 07. 240 minutos no dia 20 e 299min59s no dia 21, vão de 6h01s. `app/ponto/tests/test_o280_bateria_da_lei.py:6494`.
- 10. 240 minutos no dia 20 e 300 no dia 21, pela troca de vínculo. `app/ponto/tests/test_o280_bateria_da_lei.py:6498`.
- Os resultados são literais na tabela. A anterioridade da escrita em relação ao código está [nao verificado].

**5–7. Entrada, carga e comparação**

- Há cópia, deduplicação por PK, ordenação e recorte posterior. O caso 20 prova repetição e embaralhamento de marcas idênticas. A invariância do recorte falha no bloqueio 4. `app/ponto/calculador/dia_e_pares.py:18-25,73`, `app/ponto/tests/test_o280_bateria_da_lei.py:6545-6546`.
- A carga usa as autoridades em lote e exclui retratadas. `app/ponto/calculador/dia_e_pares.py:103-116`, `app/ponto/turnos.py:3072-3081`.
- O novo modo retorna antes do motor atual e só consulta e imprime. Expõe PKs, horários e pendências individuais, sem nome ou CPF. `app/ponto/management/commands/diff_calculador.py:63-79`.

**8. Fila e provas pendentes**

- F1 — O280. O selo da independência examina apenas o arquivo da porta. Deixa passar as dependências indiretas do bloqueio 3. `app/ponto/tests/test_s5b_porta_unica.py:49-56`.
- F2 — O280. A carga tem número limitado de consultas, com uma adicional condicional para geradoras ausentes. O teste de 1 e 30 pessoas não cobre essa variação. `app/escala/alimentacao.py:164-168`, `app/ponto/tests/test_o280_bateria_da_lei.py:6572-6575`.
- F3 — Verificação. O anexo x_5 registra quedas dos mutantes, mas a asserção exata e o subcaso de cada queda estão [nao verificado]. Os quatro bloqueios acima escapam da tabela atual. A suíte inteira, sombras das quatro competências e medidas de desempenho estão [nao verificado]. [nao verificado]

A cópia veio sem metadados Git. Hash, teto acumulado e comparação efetiva dos commits estão [nao verificado]. [nao verificado]

## 29/12 23:39 · sessao 346ced183661 · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: rodar a suite inteira do topo novo | onde: app/templates/folha/gestao.html:191

**Primeiro bloqueio fechado.**

- Gaveta aberta: se a releitura falhar, as versões anteriores desaparecem e entra o aviso para fechar e reabrir. O download bem-sucedido continua reconhecido. `app/templates/folha/gestao.html:188`
- Gaveta fechada: a verificação do backdrop impede a atualização. `app/templates/folha/gestao.html:191`
- Outro formulário na gaveta: a verificação de identidade do formulário original impede alterar seu conteúdo. `app/templates/folha/gestao.html:194`
- A prova nova cobre falha HTTP e falha de transporte, preservando o aviso e o arquivo gerado. `app/folha/tests/test_smoke_gestao_folha.py:1236`

**Segundo bloqueio fechado.** Pelo dado fornecido de produção, as 26 contas que editam Folha acessam Configurações. Nenhuma perde o caminho para Rubricas. Medição independente [nao verificado].

### 1. Aval

- (1) Cumprido. Hora cinza, data quando necessária e aviso no title. `app/templates/folha/_gestao_barra.html:6`
- (2) Cumprido. Saíram Raio-X, Mais, legenda e os quadros Motivo, Situação e Dias. Permanecem informações individuais e a etiqueta removível do saldo antigo. `app/folha/views_gestao.py:337`
- (3) Cumprido. Seis blocos, zeros inertes e pessoas abaixo. `app/templates/folha/_gestao_lista.html:7`
- (4) Cumprido. Ver em colunas à direita e Situação nas colunas. `app/templates/folha/_gestao_empresa.html:9`, `app/templates/core/_filtro_campos.html:117`
- (5) Cumprido. PDF acompanha o recorte e o bloco aberto. `app/folha/views_gestao.py:309`
- (6) Cumprido. Classe única nas três formas do PDF. `app/templates/core/_btn_pdf.html:35`
- (7) Cumprido após o conserto. `app/templates/folha/gestao.html:191`
- (8) Cumprido com a medição fornecida de produção. `app/templates/core/config/hub.html:58`

### 2 a 10. Releitura

- **2. Seis blocos.** Mantida a conclusão anterior. Somam Falta resolver, ou a pílula do Responsável escolhido, conforme D-3. Endereços antigos são normalizados e o saldo pode ser retirado. Busca e Entram mostram lista direta. `app/folha/retrato_folha.py:1078`, `app/folha/views_gestao.py:79`, `app/templates/folha/_gestao_barra.html:7`
- **3. PDF.** Aberto leva todas as páginas do bloco. Recolhido leva o recorte integral. O papel identifica o motivo pelos mesmos filtros. `app/folha/views_gestao.py:309`, `app/folha/views_retrato.py:443`
- **4. Histórico.** O acervo completo continua alimentando o juiz de vigência. As quatro situações estão corretas. **Fila 1:** falta desempate por PK na primeira consulta do histórico geral. `app/folha/services/exportacoes.py:14`, `app/folha/models.py:305`
- **5. Permissão.** Empresa fora das visíveis recebe 404. Os downloads continuam exigindo `ver_folha`. `app/folha/views_gestao.py:375`, `app/folha/views.py:668`, `app/folha/views.py:961`
- **6. Troca parcial.** Pedidos cruzados têm proteção. **Fila 2:** a substituição integral dos campos ainda pode perder foco e digitação pendente quando muda o modo. `app/templates/folha/gestao.html:85`, `app/templates/folha/gestao.html:100`
- **7. PDF global.** A regra vence a azul e preserva o estado desligado. Medição em todas as telas, impressão e celular [nao verificado]. `app/static/css/hasner-ponto.css:389`
- **8. Rubricas.** Voltar para Configurações ou Folha conforme o direito existente. `app/templates/folha/rubricas_quadro.html:4`
- **9. Merge e recarga.** As chaves são opcionais e as rotas existentes. Execução dessa transição [nao verificado]. `app/templates/core/_filtro_campos.html:117`, `app/folha/urls.py:11`
- **10. Conta.** O conserto altera somente a apresentação do histórico e seus testes. O nome canônico continua vindo da mesma função. `app/templates/folha/gestao.html:191`, `app/folha/views.py:341`

### 11. Testes e prova [nao verificado]

- Os testes novos preservam a prova do arquivo baixado, verificam duas gerações e exigem a retirada do histórico antigo quando a releitura falha. `app/folha/tests/test_smoke_gestao_folha.py:1243`, `app/folha/tests/test_smoke_gestao_folha.py:1471`
- **Fila 3:** permanece a redução pontual da cobertura da interface nos testes de Situação e na sonda de clique. `app/folha/tests/test_gestao_situacao.py:74`, `app/folha/tests/test_smoke_gestao_folha.py:206`
- **Fila 4:** a releitura aceita qualquer resposta HTTP bem-sucedida, inclusive um redirecionamento para login. Essa condição já existia antes do conserto. Efeito no navegador [nao verificado]. `app/templates/folha/gestao.html:192`
- O x_4 registra a queda dos 14 defeitos, com m9 e m13 repetidos após os acertos. A causa exata de cada falha [nao verificado].
- Pelo reconto do diff fornecido, 200 linhas de produto e 349 de teste. A emenda em LEIS-UI consta na cópia. Conferência independente dos tetos por Git [nao verificado]. `app/docs/LEIS-UI.md:117`

**Conclusão:** os dois bloqueios anteriores estão fechados. Nenhum defeito novo identificado no conserto. O x_9 registra as provas parciais verdes. Falta a suíte inteira do novo topo antes do pouso [nao verificado]. [nao verificado]

_8606 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
