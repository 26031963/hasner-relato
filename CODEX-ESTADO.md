# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 04:05** · publicado em **29/12/2026 04:07** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 04:05 · sessao 9c126e4debdb · - · - · origem=Ronald (tmux)

- A conta deve ficar em serviço isolado, com chamada apenas pelo fragmento ADMIN e pelo quadro. A ficha é compartilhada com o copiloto. `app/colaboradores/services/ficha.py:99,267-283`
- A abertura do calendário já tem permissão, contexto `na_gaveta` e template único. `app/colaboradores/views.py:2244-2260,2280-2300`
- As setas estão em `app/templates/colaboradores/calendario_partial.html:45-67`. Carregamento posterior com `hx-include="unset"`, alvo próprio e link normal `hx-boost="false"`. A existência de formulário ancestral com `hx-include` neste fluxo está [nao verificado].
- A trava atual da Resolver é `_exige_acesso`, `app/chamados/views_resolver.py:40-43`. O escopo de pessoa está em `app/colaboradores/mixins.py:238-265`; o endereço atual da gaveta busca pessoa sem esse filtro. `app/chamados/views_resolver.py:334-341`
- A autorização individual `tem_acao` mora em `app/colaboradores/mixins.py:322-335`. O caminho solicitado `app/core/escopo.py` não foi encontrado.
- Preserve teto de 55 consultas no calendário e nenhuma consulta adicional dependente dos 56 dias na abertura. `app/core/tests/test_selo_performance.py:260,439-493`
- Smoke de navegador nas duas cascas, em página e drawer, já tem modelo. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:32,581,723-786`
- PDF, aplicativo e espelho do colaborador usam portas distintas do calendário administrativo. `app/relatorios/pdf_espelho.py:176-180`, `app/api/views.py:1332-1346`, `app/ponto/views.py:116-128,213-214`.

## 29/12 04:05 · sessao 8759e13ff977 · DATA-DIGITADA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | commit 74c53ed265b4fa98f51348907295a22cf7d80bc6 | proximo: proteger a data digitada na navegação entre meses | onde: app/templates/colaboradores/partials/_fase_12x36.html:23-24

**BLOQUEIO 1 — Ainda é possível gravar a data anterior à digitada.**

- Reprodução pela porta do vínculo: projetar 15/12/2026, digitar 16/12/2026, apertar Enter, reter essa resposta e clicar em avançar mês.
- A seta envia 15/12, embutido no HTML anterior. O `hx-sync` cancela o pedido de 16/12. `app/templates/colaboradores/partials/_fase_12x36.html:3,23-24`
- O novo pedido registra 16/12 como valor do campo na saída. A resposta com 15/12 passa pela guarda, que compara somente o valor do campo antes e depois do pedido. `app/templates/colaboradores/partials/_fase_12x36.html:63-76`
- O servidor projeta 15/12 como início e âncora. Após a troca, Salvar autoriza essa data e a porta a grava. `app/colaboradores/views_fase.py:86-100`, `app/templates/colaboradores/partials/_fase_12x36.html:93-94`, `app/colaboradores/services/vinculo.py:328-330`
- Teste que falharia: acrescentar essa sequência ao modo `atrasada`, exigindo 16/12 no campo, POST, vigência, âncora e histórico. `app/colaboradores/tests/test_smoke_data_digitada.py:65-72,115-119`. Reprodução executada [nao verificado].

**Conferência**

0. O cenário literal de x_7 foi corrigido. A resposta atrasada é descartada, a intenção anterior é limpa e Salvar solicita a projeção da nova data. A cobertura exige a gravação de 16/12. `app/templates/colaboradores/partials/_fase_12x36.html:69-97`, `app/colaboradores/tests/test_smoke_data_digitada.py:65-72,115-119`

   Ainda pode haver divergência temporária entre rádio selecionado, início e âncora da projeção anterior após um descarte. A rotina preserva o bloco existente sem reconciliar o rádio. `app/templates/colaboradores/partials/_fase_12x36.html:34-44,73-78`

   Exigir completar a data mesmo com outra opção selecionada é compatível com o corte de data incompleta. `app/templates/colaboradores/partials/_fase_12x36.html:91-92`

1. **Origem:** teclado, Tab, Enter e Salvar estão cobertos nas duas cascas, com conferência do POST e da trilha. `app/colaboradores/tests/test_smoke_data_digitada.py:64-83,91-119`

2. **Datas incompletas e apagadas:** mensagem e ausência de POST conferidas pelo teste. 31/02, ano curto e colagem [nao verificado]. `app/colaboradores/tests/test_smoke_data_digitada.py:60-63`

3. **Calendário e projeção:** seleção por `change` testada; escolha nativa seguida de gravação [nao verificado]. A função de cálculo permanece a mesma no diff fornecido. `app/colaboradores/tests/test_smoke_data_digitada.py:56-59`, `app/colaboradores/views_fase.py:109-110`

4. **Pedidos:** Histórico confere a sequência exata. Resolver preserva o formulário e impede consultas concorrentes. A repetição de Enter após abortar ganhou cobertura, fechando F5 de x_7. `app/colaboradores/tests/test_smoke_data_digitada.py:67,111`, `app/templates/chamados/partials/_js_resolver.html:79-99,229-240`

5. **Atividades:** o teste exige uma única busca com 15/12 e confirma a data após recarga, nas duas cascas. Os 13 modos regulares e as três variantes de atraso estão presentes. Comparação integral com o teste anterior [nao verificado]. `app/colaboradores/tests/test_smoke_data_digitada.py:36-39,92,105-107`

6. **Parte 2:** Dia a dia permanece com o gatilho imediato que substitui a seção ou a gaveta. `app/templates/core/partials/_painel_campo_dia.html:8-9`, `app/templates/core/partials/_supervisores_script.html:736-756`

**FILA — sem bloquear**

- F1 — Construtor da parte 2. Corrigir Dia a dia e cobrir teclado real. `app/templates/core/partials/_painel_campo_dia.html:8-9`
- F2 — Construtor. Cobrir calendário nativo seguido de Salvar. `app/colaboradores/tests/test_smoke_data_digitada.py:56-59`
- F3 — Construtor. Cobrir 31/02, ano curto e colagem. `app/templates/core/_data_digitada.html:1-7`
- F4 — Construtor. Conferir dupla busca no clique direto em Buscar e contagem exata dos pedidos do Resolver. `app/templates/core/config/_contas_setores_atividades.html:10-12`, `app/colaboradores/tests/test_smoke_data_digitada.py:45-49`
- F5 — Construtor. Reconciliar a opção selecionada após descarte da projeção. `app/templates/colaboradores/partials/_fase_12x36.html:73-78`
- F6 — Responsável pela obra. Pedir o print da tela com início e fim. Identidade da tela [nao verificado].

Pista verde conforme relato fornecido, com o último mutante ainda em execução. Resultado independente, suíte inteira e produção [nao verificado]. [nao verificado]

## 29/12 04:05 · sessao df128a13bcad · - · - · origem=Ronald (tmux)

A Resolver já abre a gaveta sem caso, pela rota `chamados:resolver_pessoa` e pelo teste correspondente. `app/chamados/urls.py:32`, `app/chamados/views_resolver.py:328-394`, `app/chamados/tests/test_resolver.py:569`.

O endereço novo pode usar `?pessoa=<pk>` na Resolver, com abertura direta pelo drawer genérico. Revalidar o colaborador visível na página e no fragmento, devolvendo 404. O lookup atual da gaveta consulta o PK sem recorte por ator. `app/chamados/views_resolver.py:255,335`, `app/colaboradores/mixins.py:238`, `app/templates/core/_drawer_generico.html:13`.

O quadro deve ser independente dos casos, antes da lista da gaveta. `app/templates/chamados/partials/_resolver_pessoa.html:18-19`, `app/chamados/services/resolver.py:288-322,389`.

- Aplicar usa o predicado existente, gestor, ausência de recorte por posto e empresa visível. `app/escala/views.py:830-846`, `app/escala/services/cadastro_realidade.py:991-1013`.
- Vincular exige `editar_cadastro` e `editar_escalas`. `app/colaboradores/views.py:38-41,490-503`, `app/escala/services/cadastro_realidade.py:13,1165`.
- Folgas usa `folga_trabalhada_no_6x1`, Plano de Folgas e `ver_escalas`. `app/escala/services/cadastro_realidade.py:867-872,970-977`, `app/escala/views_plano_folgas.py:28-40`.

O BACKLOG já contém a exceção da escala trocada. `app/docs/BACKLOG.md:2953`.

Nenhum arquivo gravado, nenhuma suíte executada. [nao verificado]

## 29/12 04:05 · sessao b63041798d5a · ESMERIL-V2 · leitura · origem=Code

RESUMO: achado | altas 14, médias 11, baixas 0, fora do teto 1 | proximo: eixo 3, dependências | onde: mensageria/nucleo/views.py:83

## 1. Contagem das rotas

Aval conferido em `app/docs/CORTES.md:3662` e `app/docs/BACKLOG.md:1966`.

| Aplicação | Total | Com guarda localizada | Sem guarda | Fonte |
|---|---:|---:|---:|---|
| Colaboradores | 66 | 64 | 2 | `app/colaboradores/urls.py:9` |
| Chamados | 53 | 53 | 0 | `app/chamados/urls.py:11` |
| Core, incluindo WebView | 82 | 77 | 5 | `app/core/urls.py:19` |
| Holerite | 27 | 27 | 0 | `app/holerite/urls.py:7` |
| Comunicados | 9 | 9 | 0 | `app/comunicados/urls.py:8` |
| Pautas | 7 | 6 | 1 | `app/pautas/urls.py:8` |
| Ponto | 74 | 70 | 4 | `app/ponto/urls.py:9` |
| Escala | 27 | 23 | 4 | `app/escala/urls.py:7` |
| Folha | 32 | 32 | 0 | `app/folha/urls.py:6` |
| Férias | 20 | 20 | 0 | `app/ferias/urls.py:6` |
| Relatórios | 26 | 21 | 5 | `app/relatorios/urls.py:8` |
| Inteligência | 6 | 6 | 0 | `app/inteligencia/urls.py:6` |
| API UI | 85 | 83 | 2 | `app/api/urls.py:9` |
| API Core | 12 | 12 | 0 | `app/api/urls_core.py:8` |
| Mensageria | 6 | 2 | 4 | `mensageria/config/urls.py:11` |
| Rotas diretas adicionais | 8 | 3 | 5 | `app/config/urls.py:25`, `app/config/urls_core.py:5`, `app/config/urls_public.py:8` |
| **Subtotal Django** | **540** | **508** | **32** | |
| SSE independente | 1 | 0 | 1 | `app/sse_server.py:60` |
| Arquivos servidos pelo proxy | 1 | 0 | 1 | `Caddyfile:34` |
| **Total estático identificado** | **542** | **508** | **34** | |

Das 32 rotas Django sem guarda localizada, 17 são públicas, redirecionamentos ou portas desativadas. As outras 15 incluem operações com guarda de ação ausente ou insuficiente. O subtotal deriva dos arquivos de rotas acima.

A categoria com guarda inclui autenticação, titularidade, assinatura, permissão por ação e credencial de serviço. A suficiência de todas essas guardas, considerando cada objeto acessado, permanece parcialmente medida [nao verificado].

Há três montagens adicionais de `/admin/`. A quantidade de rotas geradas internamente pelo Django Admin é [nao verificado]. Foram examinadas suas guardas customizadas em `app/core/admin.py:59-218` e os registros de modelos.

**Busca de guardas externas realizada** nos includes de `app/config/urls.py:23-39`, middleware de `app/config/settings/base.py:54-68`, `app/config/settings/saas.py:67-77`, `app/core/middleware.py:240-289`, `app/core/service_class.py:65-81` e permissões de `app/colaboradores/mixins.py:198-350`.

## 2. Achados

| Nº | Gravidade | Arquivo:linha | O que é e por qual caminho acontece | O que se ganha | Dona |
|---:|---|---|---|---|---|
| 1 | Alta | `mensageria/nucleo/views.py:26-59`, `:83-108` | Console e chat acessam informações de clientes sem autenticação. A porta de tratamento também altera alertas por ID sem login. A exposição externa do serviço é [nao verificado]. | Impedir leitura, consultas e alterações anônimas entre clientes. | sem dona |
| 2 | Alta | `app/core/media_protegida.py:14-17`, `Caddyfile:11-16` | Qualquer usuário staff recebe autorização para arquivos cujo caminho conheça, sem conferir ação, titular ou área. A raiz de mídia também é comum na configuração SaaS (`app/config/settings/base.py:103`, `saas.py:109`). | Proteger documentos médicos, fotos e PDFs, inclusive entre clientes. | sem dona |
| 3 | Alta | `app/holerite/link_temporario.py:32-52`, `app/holerite/views.py:1415-1436` | Link assinado contém IDs do holerite e titular sem identificar o schema. A chave é compartilhada pela configuração herdada (`base.py:7`, `saas.py:10`). Se os IDs coincidirem entre clientes, o link pode abrir outro documento. Coincidências reais [nao verificado]. | Vincular cada autorização ao cliente emissor. | sem dona |
| 4 | Alta | `app/sse_server.py:31-45`, `:69-94`, `app/ponto/realtime.py:33-43` | SSE aceita uma sessão existente e não expirada, sem verificar usuário autenticado, papel ou bloqueio, e transmite eventos de batida de todo o cliente. Ativação do serviço [nao verificado]. | Restringir localização temporal dos registros aos usuários autorizados. | sem dona |
| 5 | Alta | `app/colaboradores/views.py:574-584`, `:1149-1173`, `:1954-1962`, `app/core/views.py:976-1044`, `app/ponto/views.py:122-129`, `:3482-3488` | Detalhes cadastrais, históricos bancários, espelhos, horários e coordenadas são consultados por ID sem aplicar sistematicamente o recorte de empresa ou posto definido em `app/colaboradores/mixins.py:238-265`. | Restringir dados pessoais e de jornada à área autorizada. | `ESCOPO-POR-BASE` — `BACKLOG.md:2956`, cobertura parcial |
| 6 | Alta | `app/relatorios/views.py:1577`, `:1666`, `app/relatorios/views_pend.py:76`, `:89`, `app/relatorios/views.py:77-105`, `:1087-1105`, `:1374-1380` | Quatro relatórios exigem apenas staff. Outros exigem `ver_relatorios`, mas aceitam filtros e IDs sem recorte, inclusive para emissão de espelhos individuais e em lote. | Aplicar autorização de leitura e escopo na geração de relatórios. | sem dona |
| 7 | Alta | `app/pautas/views.py:109-114`, `app/pautas/services.py:176-213`, `:233-242` | A resposta a uma pauta valida o remetente, mas não confere sua participação na pauta-pai obtida por ID. | Impedir intervenções em conversas privadas de terceiros. | sem dona |
| 8 | Alta | `app/colaboradores/views.py:2456-2470`, `:2498-2509`, `app/colaboradores/services/beneficios.py:36-59` | Operações POST de transporte e configuração de vale-alimentação gravam dados mediante permissões de leitura. Os serviços chamados também não conferem autorização de escrita. | Impedir alteração de benefícios por usuários somente leitores. | sem dona |
| 9 | Alta | `app/ponto/views.py:2133-2151`, `:2159-2176`, `app/ponto/services/ausencia.py:1214-1237` | Documento médico é consultado ou substituído por ID sem conferir se o colaborador pertence ao universo autorizado do operador. | Preservar sigilo e integridade de atestados. | sem dona |
| 10 | Alta | `app/ponto/views.py:3263-3279`, `app/ponto/services/cobertura.py:73-114` | A criação de cobertura aceita IDs de titular, substituto, posto e chamado sem aplicar o recorte administrativo sobre esses objetos. | Impedir designações fora da área do operador. | sem dona |
| 11 | Alta | `app/ferias/views.py:109-122`, `:290-320`, `:853-862`, `:885-899` | Permissão funcional de férias permite consultar e editar períodos de colaboradores obtidos por ID sem recorte. Os serviços de gravação não acrescentam essa guarda (`app/ferias/services.py:563-602`, `:846-880`). | Preservar informações e direitos de férias de outras áreas. | sem dona |
| 12 | Alta | `app/chamados/views.py:260-290`, `:313-340` | Gestor genérico pode consultar ou modificar chamado GLPI por ID sem exigir associação com chamado local autorizado. O cliente GLPI usa credencial de serviço. Abrangência da integração externa [nao verificado]. | Conter o acesso administrativo aos chamados autorizados. | sem dona |
| 13 | Alta | `app/escala/views.py:781-848`, `app/colaboradores/services/vinculo.py:1175-1187` | Três portas de correção de escala aceitam gestor genérico sem exigir a ação específica, chegando à gravação do vínculo por ID. | Impedir alterações de escala por operadores sem a permissão correspondente. | `ESCOPO-POR-BASE` — `BACKLOG.md:2956`, cobertura parcial |
| 14 | Alta | `app/inteligencia/views.py:419-441`, `app/inteligencia/models.py:60-68` | A autorização de leitura do painel permite alterar alertas de colaboradores, inclusive marcá-los globalmente como lidos. | Impedir supressão de alertas de outras áreas. | sem dona |
| 15 | Média | `app/api/credencial.py:124-153`, `:186-199` | JWT legado sem carimbo suficiente pode ser aceito em condições permissivas. A credencial também não carrega identificação explícita do tenant. Aceitação cruzada depende de estado legado e coincidência de usuários [nao verificado]. | Fechar a barreira de identidade entre schemas. | `O4` — `BACKLOG.md:1455`, migração de legado já encerrada |
| 16 | Média | `app/api/views_mensageria.py:33-38`, `:490-512`, `mensageria/nucleo/views.py:111-127`, `:161-170` | Credenciais globais autorizam operações de integração sem delimitação individual de cliente, ação ou prazo no mecanismo examinado. | Reduzir o alcance do comprometimento de uma credencial de serviço. | sem dona |
| 17 | Média | `app/api/views.py:2443-2454`, `app/config/settings/base.py:48-52`, `app/core/views.py:1258-1268`, `app/core/credenciais.py:273` | Logout remove o registro FCM sem revogar o JWT. O refresh dura 30 dias e não há blacklist declarada. O token WebView previamente emitido também não é condicionado à versão atual da senha no consumo. | Encerrar efetivamente credenciais após saída ou alteração de acesso. | sem dona |
| 18 | Média | `app/api/login_helpers.py:130-173`, `app/core/views.py:47-81`, `app/api/views.py:215-233`, `app/api/views_core.py:195-213` | Login web e API não apresentam limite de tentativas no caminho examinado. Limitação anterior à aplicação [nao verificado]. | Reduzir tentativas automatizadas contra contas. | `SENHA-ERRADA-MEDE-O-LIMITE` — `BACKLOG.md:2957` |
| 19 | Média | `app/core/credenciais.py:97-119`, `app/colaboradores/views.py:1420-1423`, `app/api/views_core.py:226-228` | Admissão e reset utilizam identificador pessoal como senha inicial. A API emite credencial e informa a necessidade de troca ao aplicativo. Contas atualmente nessa condição [nao verificado]. | Eliminar senhas iniciais previsíveis. | sem dona |
| 20 | Média | `app/ponto/views.py:1982-2006`, `app/ponto/webpush.py:50-55`, `app/chamados/push_utils.py:40-46` | O endereço de inscrição push fornecido pelo usuário chega ao emissor sem validação de destino. A atualização de inscrição existente pode ainda substituir seu titular. Alcance de rede interna [nao verificado]. | Evitar SSRF e preservar a titularidade das inscrições. | sem dona |
| 21 | Média | `app/ponto/views.py:1947-1979`, `:3263-3279`, `app/escala/views.py:471-514`, `app/relatorios/views.py:1029-1074`, `app/core/views.py:84-89` | Há escritas por sessão explicitamente isentas de CSRF e operações de alteração acessíveis por GET, incluindo escala, anexação de espelho e logout. | Exigir intenção verificável do usuário nas operações de estado. | sem dona |
| 22 | Média | `app/ponto/registro_batida.py:460-476`, `app/ponto/services/ausencia.py:890-922`, `app/holerite/views.py:1159-1197`, `:1718-1737` | Uploads de selfie, documentos de ausência e holerites chegam ao armazenamento sem validação suficiente de conteúdo e tamanho no caminho examinado. Limites efetivos de infraestrutura [nao verificado]. | Conter arquivos indevidos e consumo de recursos. | sem dona |
| 23 | Média | `app/config/settings/base.py:7`, `app/config/settings/prod.py:14`, `mensageria/config/settings.py:3-5` | Chaves e senha de configuração possuem valores literais de fallback. Mensageria também admite hosts indiscriminadamente. Valores efetivamente utilizados em produção [nao verificado]. | Evitar execução com credenciais conhecidas e ampliar a proteção da configuração. | sem dona |
| 24 | Média | `app/api/views.py:2657`, `:2437`, `:2452`, `app/core/views.py:44`, `app/core/observ.py:69-80`, `app/gunicorn.conf.py:48-49`, `app/holerite/urls.py:53` | Caminhos de log registram identificador pessoal integral, fragmentos de token, chave de sessão em exceção e URL que pode conter credencial de holerite. Ocorrências reais e acesso aos logs [nao verificado]. | Diminuir a exposição de dados e credenciais em registros operacionais. | sem dona |
| 25 | Média | `app/pautas/context_processors.py:23-33`, `app/core/context_processors_ia.py:12-29` | Cache de pautas usa apenas PK do usuário e cache do estado de IA usa chave global. Nenhuma das chaves identifica o schema. | Evitar reaproveitamento de resultados entre clientes atendidos pelo mesmo processo. | sem dona |

### Fora do teto

**1 achado médio** de proteção do transporte da integração GLPI. A configuração admite HTTP e desabilita, por padrão, a verificação do certificado TLS (`app/config/settings/base.py:118-119`, `app/chamados/glpi_client.py:32-35`, `:58-66`). Configuração efetiva [nao verificado]. Sem dona.

A obra `RBAC-ESCRITA-POR-PAPEL` foi localizada e está encerrada como morta, sem dona, conforme `app/docs/BACKLOG.md:2006`.

### CSRF — cobertura conferida

- Chat da mensageria e as duas escritas de ponto permanecem nos achados 1 e 21.
- Integração de mensageria e endpoint de perguntas utilizam guarda por token (`app/api/views_mensageria.py:489-494`, `mensageria/nucleo/views.py:121-127`).
- Contas e setores exige GET e superusuário ativo (`app/core/views_contas_setores.py:29-41`).
- Batida offline responde HTTP 410 (`app/ponto/views.py:430-442`).

## 3. PARA ADR

- **Gestor com visibilidade global de chamados.** A política declarada precisa ser conciliada com os novos perfis recortados por posto (`app/chamados/utils.py:76-79`, `app/colaboradores/mixins.py:238-265`).
- **Portas públicas declaradas.** Registrar os motivos e critérios de exposição de health, versão do aplicativo, documentos assinados e service worker (`app/core/rotas_publicas.py:20-69`).
- **Gate por plataforma.** Registrar a finalidade da restrição por User-Agent e as isenções deliberadas (`app/core/middleware.py:240-289`).
- **Credencial temporária de compartilhamento de holerite.** Registrar a necessidade funcional da abertura no navegador externo e seus limites de autorização (`app/holerite/link_temporario.py:1-29`).
- **HTTPS no proxy.** A aplicação delega o redirecionamento HTTPS ao proxy, uma decisão de topologia que merece registro (`app/config/settings/saas.py:100-107`, `Caddyfile:20-39`).

## 4. NÃO LIDO

| Escopo | Motivo |
|---|---|
| Total de folhas internas do Django Admin | Rotas geradas pela biblioteca. Montagens identificadas em `app/config/urls.py:24`, `app/config/urls_public.py:7`, `mensageria/config/urls.py:17`. Quantidade [nao verificado]. |
| Autorização completa das 542 rotas | Censo estático de guardas realizado. A leitura integral de todos os serviços transitivos e todas as combinações de perfil e objeto permanece [nao verificado]. |
| SQL textual, XSS, desserialização e SSRF em toda a árvore | Busca dirigida realizada. Os caminhos transitivos e formatos de entrada não foram esgotados [nao verificado]. |
| `bin/` | Busca dirigida por comandos, credenciais e operações sensíveis. Leitura integral de todos os scripts [nao verificado]. |
| Arquivos servidos diretamente em `/plano/` | Porta identificada em `Caddyfile:34-36`. Conteúdo e sensibilidade dos arquivos [nao verificado]. |
| Isolamento físico de arquivos e tarefas | Volumes, containers, workers e schemas efetivamente ativos [nao verificado]. |
| Configuração efetiva de produção | A cópia declara DEBUG desativado, cookies seguros e HSTS nos perfis principais (`app/config/settings/prod.py:4-29`, `app/config/settings/saas.py:14`, `:100-108`). Valores efetivos, HttpOnly, SameSite, CORS, firewall e cabeçalhos finais [nao verificado]. |
| Webhooks e assinaturas em serviços externos | Inventário integral das integrações implantadas [nao verificado]. |
| Incidentes, exploração e quantidade de pessoas afetadas | O dado fornecido não contém medições de segurança. Acesso a banco e logs indisponível [nao verificado]. |

**Total registrado: 25 achados.** Nenhum arquivo criado, editado ou apagado. A entrega é exclusivamente esta lista de leitura.

## 29/12 04:05 · sessao 6e06cbd696ba · - · - · origem=Ronald (tmux)

Conta e teto mapeados. A função única em `app/escala/services/escala_descreve.py` deve reproduzir x_3 com `CargaDaJanela`, excluindo dias sem célula trabalhada, sem marcos ou feriados, e contar por `data_turno`. A estimativa é de até oito SELECTs na conta completa, com zero acrescentados à abertura do Espelho pelo carregamento tardio. `app/ponto/turnos.py:3154-3243,3318-3387`, `app/escala/alimentacao.py:54-81,146-161`, `app/core/feriados.py:135-166`.

O registro novo está autorizado literalmente em `app/docs/CORTES.md:3643`. Acrescentar a pergunta na família `escala` em `app/core/juizes.py:1344`, atualizar `app/docs/MAPA-JUIZES.md:65-72,188-202`.

O BACKLOG registra a parte (1) no ar antes da medida e já contempla a ressalva de troca da col592. `app/docs/BACKLOG.md:1950,2953`. O pouso efetivo e as consultas executadas permanecem [nao verificado].

## 29/12 04:03 · sessao d53b421155b4 · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

RESUMO: achado | produto 220 de 220, teste 210 de 210 | proximo: bateria HTTP, RED e mutantes pela sessão, seguida da sombra | onde: app/core/views_gestao_campo.py:130

## Entrega

Pessoa, Hoje, No tempo, detalhe do dia e histórico construídos na cópia solicitada. As quatro portas compartilham a autorização territorial e o universo de chamados autorizado. (`app/core/urls.py:27-30`, `app/core/views_gestao_campo.py:130-174`)

| Diff | Adições | Remoções |
|---|---:|---:|
| Produto | 220 | 26 |
| Testes | 210 | 3 | [nao verificado]

**Saldo do teto:** zero linhas de produto e zero de teste. [nao verificado]

O calendário também teve sua consulta de ofertas de resolução desativada para o novo leitor de Pessoa. (`app/colaboradores/services/calendario.py:676-718`)

## Provas

Três testes existentes sem banco passaram, identificados em: [nao verificado]

- `app/folha/tests/test_os6_botao_do_dia_c5.py:101`
- `app/folha/tests/test_os6_botao_do_dia_c2.py:300`
- `app/chamados/tests/test_e3_catraca_respondedores.py:491`

Validação sintática Python e `git diff --check` concluídas.

**RED HTTP, mutantes derrubados, fiscalização SQL, navegador a 375 px e tempos de abertura:** [nao verificado]. Os três novos testes estão em `app/core/tests/test_gestao_campo.py:341,375,437`. A execução depende da bateria da sessão.

## Mutantes para o RED-CERTO

Todos aguardam execução e certificação pela sessão.

| RED | Defeito a plantar | Sítio |
|---|---|---|
| R1–R3 | Buscar pessoa fora do queryset autorizado, inclusive especificamente no dia, ou retirar o filtro de ativos. | `app/core/views_gestao_campo.py:141`, `app/colaboradores/services/estrutura.py:357` |
| R4 | Retirar separadamente as duas verificações de CAMPO ativa. | `app/colaboradores/mixins.py:364`, `app/colaboradores/services/estrutura.py:351` |
| R5 | Substituir carimbo por `modo_app`. | `app/core/views_gestao_campo.py:36` |
| R6 | Aceitar POST. | `app/core/views_gestao_campo.py:133` |
| R7 | Inserir uma linha de auditoria após autorizar a pessoa. | `app/core/views_gestao_campo.py:141` |
| R8–R9 | Usar todos os chamados para o titular ou buscar o histórico diretamente pelo modelo. | `app/core/views_gestao_campo.py:144-145` |
| R10 | Retirar, separadamente, o recorte do calendário, a pertença do pai agrupador e o filtro do crédito. | `app/colaboradores/services/calendario.py:647-667`, `app/chamados/services/raiox.py:82-83` |
| R11–R12 | Expor assunto, rótulo ou ícone privado de ausência. | `app/core/views_gestao_campo.py:98,167-169` |
| R13–R14 | Expor o rótulo original do evento ou o texto da resposta. | `app/core/views_gestao_campo.py:88-90,119-123` |
| R15 | Usar a data civil incondicionalmente, retirar retratadas ou retirar GPS. | `app/core/views_gestao_campo.py:156-164` |
| R16 | Substituir a data do fato por `criado_em`. | `app/core/views_gestao_campo.py:95` |
| R17 | Registrar exibição durante a consulta. | `app/core/views_gestao_campo.py:108` |
| R18 | Retirar o link da pessoa ou impor largura mínima de 400 px. | `app/templates/core/gestao_campo.html:16`, `app/templates/core/_gestao_campo_pessoa.html:37` |
| R19 | Consultar tarefa individualmente por integrante ou atribuir o responsável agregado a todos os casos. | `app/core/views_gestao_campo.py:106-126` |

## Inventário

- **Autorização:** `app/core/views_gestao_campo.py:35`, `app/colaboradores/services/estrutura.py:349`, `app/chamados/services/janela_colab.py:49`.
- **Ficha, turno e marcações:** `app/colaboradores/services/ficha.py:267`, `app/ponto/turnos.py:2332`, `app/chamados/services/resolver.py:360`.
- **Chamados, perguntas e responsáveis:** `app/chamados/juizes.py:197,2702,2719`, `app/chamados/services/fio.py:98,576`, `app/chamados/services/tarefa_do_dia.py:504,1247`, `app/chamados/services/verbos.py:30`, `app/chamados/services/raiox.py:72`.
- **Histórico e calendário:** `app/chamados/services/historico.py:147`, `app/colaboradores/services/calendario.py:365`.
- **Escritores funcionais novos:** zero na inspeção estática das portas. Prova dinâmica pendente. (`app/core/views_gestao_campo.py:78-174`)

### Consumidores dos leitores parametrizados

- Fio administrativo e do colaborador. `app/chamados/views.py:700,790,1013`, `app/chamados/services/fio.py:820`.
- Carga de perguntas da Resolver e competência. `app/chamados/services/resolver_caso.py:54,408`, `app/chamados/juizes.py:2779`.
- Calendário administrativo, gaveta, relatórios e ponto. `app/colaboradores/views.py:2269`, `app/colaboradores/services/drawer.py:142`, `app/relatorios/furos.py:184`, `app/ponto/views.py:3748`.
- Créditos e verbos da Central, Resolver, fila, cobrança, arquivamento, ficha, navbar e mensageria. `app/chamados/services/painel.py:230`, `app/chamados/services/resolver.py:47`, `app/chamados/services/fila.py:55`, `app/chamados/views_cobrar.py:78,171`, `app/chamados/views_arquivar.py:141`, `app/colaboradores/services/ficha.py:155`, `app/core/context_processors.py:90`, `app/api/views_mensageria.py:408,466,1168`.

**LEI-AKITA:** nenhuma autoridade de negócio nova identificada no diff. (`app/core/views_gestao_campo.py:78-174`)

**RELATO:** a ENTRADA-DE-OBRA da obra já está registrada em `app/docs/RELATO.md:27843`.

## AVISO AO RONALD

Caminho para testar após o pouso: [nao verificado]

1. Em Contas e setores, criar a CAMPO e vinculá-la à pessoa.
2. Em Gestão de campo, atribuir os postos.
3. No aparelho, entrar com o login pessoal e tocar **Gestão → Postos → posto → Pessoa**.
4. Alternar **Hoje** e **No tempo**, abrir um dia ou histórico e retornar ao posto.

(`app/core/urls.py:26-30,51-58`, `app/api/painel_do_app.py:58-60`, `app/templates/core/_gestao_campo_pessoa.html:2-12`)

**Mediana na sombra:** [nao verificado]. O pouso permanece condicionado às provas da sessão, à medição prevista no aval e à leitura final com APROVA-DIFF. [nao verificado]

## 29/12 04:03 · sessao f62b59b62815 · - · - · origem=Ronald (tmux)

### Censo das rotas

| Aplicação | Total | Guarda de ação ou titular | Sem guarda específica | Neutras |
|---|---:|---:|---:|---:|
| Ponto (`app/ponto/urls.py:9`) | 74 | 70 | 1 | 3 |
| Escala (`app/escala/urls.py:7`) | 27 | 23 | 3 | 1 |
| Folha (`app/folha/urls.py:6`) | 32 | 32 | 0 | 0 |
| Férias (`app/ferias/urls.py:6`) | 20 | 20 | 0 | 0 |
| Relatórios (`app/relatorios/urls.py:8`) | 26 | 21 | 4 | 1 |
| Inteligência (`app/inteligencia/urls.py:6`) | 6 | 6 | 0 | 0 |
| **Subtotal** | **185** | **172** | **8** | **5** |

Guarda contabilizada inclui autorização inline, decoradores e serviços. Exemplos em `app/colaboradores/mixins.py:322`, `app/ponto/portas/he.py:196`, `app/ponto/services/par_relampago_na_lista.py:413`. A presença da guarda não garante seu recorte.

Busca de guarda externa realizada em `app/config/urls.py:27-34`, `app/config/settings/base.py:54-68`, `app/config/settings/saas.py:67-77`, `app/core/service_class.py:65`, `app/core/middleware.py:240-289` e `app/colaboradores/mixins.py:238-350`.

### Achados agrupados

| Gravidade | Arquivo:linha | O que é e caminho | Ganho | Dona |
|---|---|---|---|---|
| Alta | `app/core/media_protegida.py:14-17` | Qualquer staff recebe autorização para caminho de mídia válido, inclusive arquivos pessoais sem a ação respectiva. Caddy serve o arquivo em `Caddyfile:11-16`. | Proteger anexos médicos, fotos e PDFs. | sem dona |
| Alta | `app/ponto/views.py:2133-2151`, `2159-2176` | Documento médico lido/substituído por ID sem recorte do colaborador. O serviço grava o anexo sem conferir alcance do ator (`app/ponto/services/ausencia.py:1214-1237`). | Preservar sigilo e integridade dos documentos. | sem dona |
| Alta | `app/ponto/views.py:122-129`, `app/chamados/views.py:47-50` | Espelho de outra pessoa acessível pelo gestor genérico, que aceita qualquer staff e busca colaborador por ID. | Restringir registros de jornada ao alcance concedido. | sem dona |
| Alta | `app/ponto/views.py:3482-3488`, `app/ponto/presenca.py:89-132` | A ação de painel permite consultar coordenadas e horários da batida por ID, sem escopo. | Resguardar localização de colaboradores. | sem dona |
| Alta | `app/relatorios/views.py:1577`, `1666`, `app/relatorios/views_pend.py:76`, `89` | Quatro relatórios sensíveis exigem somente staff, embora o juiz de relatórios espere `ver_relatorios` (`app/relatorios/views.py:22-25`). | Aplicar direitos concedidos por ação. | sem dona |
| Alta | `app/relatorios/views.py:77-105`, `147-171`, `852-863`, `885-925` | Relatórios e buscas exibem registros de outras empresas/postos para quem tem `ver_relatorios`, com filtros escolhidos pelo próprio solicitante. | Respeitar o universo de supervisão definido em `app/colaboradores/mixins.py:238-265`. | sem dona |
| Alta | `app/relatorios/views.py:1042`, `1093-1105`, `1153`, `1180`, `1275-1298`, `1357`, `1374-1380` | Emissão, anexação e download de espelhos individuais ou em lote sem recorte do gestor. Serviços de emissão e lote sem autorização adicional em `app/relatorios/services.py:72-90`, `app/relatorios/pdf_espelho.py:812-855`, `app/relatorios/lote_espelho.py:83-114`. | Proteger os espelhos e registros de outros colaboradores. | sem dona |
| Alta | `app/ferias/views.py:109-122`, `853-862`, `885-899`, `290-320` | Leitura e edição de férias por ID com ação, porém sem recorte do colaborador. Serviços de edição/agendamento gravam sem recorte adicional (`app/ferias/services.py:563-602`, `846-880`). | Conservar férias e direitos no universo autorizado. | sem dona |
| Alta | `app/escala/views.py:781-848` | Três ações de correção de escala aceitam gestor genérico, excluindo supervisor de posto, sem exigir ação específica. Corroboração grava pelo ID do vínculo em `app/colaboradores/services/vinculo.py:1175-1187`. | Evitar alteração de escala e supressão de cobranças por operador sem direito. | `ESCOPO-POR-BASE` (`app/docs/BACKLOG.md:2956`) |
| Alta | `app/ponto/views.py:3266-3279`, `app/ponto/services/cobertura.py:73-114` | Operador autorizado a editar cobertura pode selecionar titular, substituto, posto e chamado de outra área pelos IDs, sem recorte. | Limitar designações administrativas à área do operador. | sem dona |
| Alta | `app/inteligencia/views.py:419-441` | A permissão de leitura do painel permite marcar alertas de qualquer colaborador como lidos, inclusive todos de uma vez. Modelo ligado ao colaborador e ao leitor em `app/inteligencia/models.py:60-68`. | Impedir supressão de alerta de área alheia. | sem dona |
| Média | `app/ponto/views.py:1982-2006`, `app/ponto/webpush.py:50-55`, `app/chamados/push_utils.py:40-46` | Endpoint de push fornecido pelo usuário chega ao emissor sem validação de destino. Alcance da rede interna [nao verificado]. | Reduzir superfície de SSRF. | sem dona |
| Média | `app/ponto/views.py:1998-2005`, `app/ponto/models.py:552` | Inscrição push existente pode ter o titular substituído se outro usuário conhecer o endpoint. | Preservar vínculo da assinatura de avisos. | sem dona |
| Média | `app/ponto/views.py:1947-1979`, `3263-3279` | Duas escritas autenticadas por sessão estão isentas de CSRF sem verificação equivalente no caminho. | Proteger negativa de avisos e designações de cobertura. | sem dona |
| Média | `app/escala/views.py:471-514`, `app/relatorios/views.py:1029-1074` | Copiar/excluir escala e anexar espelho podem gravar por GET, sem proteção CSRF do método. | Exigir ato deliberado de escrita. | sem dona |
| Média | `app/ponto/views.py:2162-2173`, `app/ponto/services/ausencia.py:890-922`, `1227-1229` | Upload de documento aceita conteúdo desconhecido após normalização do nome. Limite efetivo no servidor [nao verificado]. | Conter conteúdo inadequado e consumo de armazenamento. | sem dona |
| Média | `app/ponto/views.py:3123-3132`, `app/ponto/registro_batida.py:460-476` | Upload de selfie grava arquivo sem validar tipo e tamanho no caminho inspecionado. | Restringir armazenamento ao conteúdo permitido. | sem dona |
| Média | `app/chamados/push_utils.py:50`, `app/colaboradores/queries.py:20-31` | Falha do push registra username, que pode conter identificador pessoal. | Minimizar dados pessoais em logs. | sem dona |

A antiga `RBAC-ESCRITA-POR-PAPEL` está encerrada como morta, sem dona (`app/docs/BACKLOG.md:2006`), motivo pelo qual não foi atribuída aos achados de autorização.

### PARA ADR

- Alertas de inteligência possuem estado de leitura compartilhado no banco (`app/inteligencia/models.py:64-68`). O alcance administrativo pretendido desse estado precisa ser definido [nao verificado].

### NÃO LIDO

- Isolamento real de arquivos entre tenants, embora o storage padrão seja filesystem com raiz comum (`app/config/settings/base.py:103`, `app/config/settings/saas.py:109-112`). Volumes e schemas efetivamente compartilhados em produção [nao verificado].
- Validação exaustiva de todos os serviços, formulários, uploads e consultas de cada uma das 185 rotas [nao verificado]. A contagem mede presença da guarda e não certifica a autorização de todos os objetos.
- Banco e logs de produção indisponíveis, inclusive quantidade de contas atingidas [nao verificado].

## 29/12 04:02 · sessao cb3bc75f335a · - · - · origem=Ronald (tmux)

**Censo de 244 rotas declaradas**, sem incluir rotas internas geradas pelo Django Admin.

| App | Total | Com guarda | Sem guarda adequada de escrita | Públicas |
|---|---:|---:|---:|---:|
| Colaboradores | 66 | 64 | 2 | 0 |
| Chamados | 53 | 52 | 0 | 1 |
| Core | 82 | 77 | 0 | 5 |
| Holerite | 27 | 27 | 0 | 0 |
| Comunicados | 9 | 9 | 0 | 0 |
| Pautas | 7 | 6 | 1 | 0 |
| **Total** | **244** | **235** | **3** | **6** |

Fontes `app/colaboradores/urls.py:9-88`, `app/chamados/urls.py:11-64`, `app/core/urls.py:19-110`, `app/holerite/urls.py:7-54`, `app/comunicados/urls.py:8-16`, `app/pautas/urls.py:8-14`. Guarda inclui RBAC, papel explícito, autorização por titular, credencial assinada ou autenticação em recurso próprio. A insuficiência do recorte fica nos achados.

Achados comunicados ao agente principal. Destaques:

- Alta, escrita de linha de transporte e configuração VA por usuários com ação apenas de leitura. `app/colaboradores/views.py:2456,2498`, `app/colaboradores/services/beneficios.py:36,47`. Sem dona.
- Alta, acesso sem recorte de empresa/posto a detalhe, painel, histórico bancário e batidas. `app/colaboradores/views.py:574,1157,1957`, `app/core/views.py:986`, escopo esperado `app/colaboradores/mixins.py:238`. Dona `ESCOPO-POR-BASE`, `app/docs/BACKLOG.md:2956`.
- Alta, qualquer staff pode solicitar arquivo protegido sem conferir autorização do objeto. `app/core/media_protegida.py:16`. Sem dona.
- Alta, token de holerite permite reuso entre schemas se coincidirem IDs de documento e titular. `app/holerite/link_temporario.py:32-52`, `app/config/settings/base.py:7`. Sem dona. Coincidências reais [nao verificado].
- Alta, resposta em pauta de terceiros sem conferir participação no fio. `app/pautas/views.py:109`, `app/pautas/services.py:233,176`. Sem dona.
- Média, upload avulso de holerite apenas exige presença do arquivo. `app/holerite/views.py:1159-1197`, `app/holerite/models.py:110`. Sem dona.
- Média, logout por GET, sem CSRF. `app/core/views.py:84-89`. Sem dona.

O `csrf_exempt` de Contas e Setores está coberto por `require_GET` e usuário super ativo (`app/core/views_contas_setores.py:29-41`).

**PARA ADR:** visibilidade global dos chamados por gestor, expressa em `app/chamados/utils.py:76-79`, em relação ao recorte de supervisores de posto (`app/colaboradores/mixins.py:198-267`).

**NÃO LIDO integralmente:** código interno Django Admin, serviços transitivos de todos os endpoints e integrações externas. ContasAdmin, GruposAdmin e SoLeitura têm guardas locais em `app/core/admin.py:59-218`. Quantidade de rotas geradas pelo Django e configuração efetiva em produção [nao verificado].

## 29/12 04:02 · sessao 72c87889d367 · - · - · origem=Ronald (tmux)

Censo das rotas sob minha responsabilidade, por declaração de rota folha:

| Arquivo | Total | Com guarda de entrada | Sem guarda |
|---|---:|---:|---:|
| app/api/urls.py:9-106 | 85 | 83 | 2 |
| app/api/urls_core.py:8-19 | 12 | 12 | 0 |
| mensageria/config/urls.py:10-15 | 6 | 2 | 4 |
| **Total** | **103** | **97** | **6** |

O include administrativo da mensageria é adicional (mensageria/config/urls.py:16). As 45 rotas de integração e as duas do painel usam credenciais globais de serviço, sem vinculação à ação ou ao cliente (app/api/views_mensageria.py:33-38; mensageria/nucleo/views.py:111-127,161-170).

Achados e referências encaminhados ao agente principal. A cobertura das guardas de entrada foi completa. A leitura integral dos corpos das views, bibliotecas externas, serviços auxiliares e a comprovação em produção permanecem [nao verificado].

## 29/12 04:00 · sessao db5b9c30f311 · AUSENCIA-UMA-VIGENTE · leitura · origem=Code

RESUMO: decisao a | proximo: aplicar a redução e conferir F6 | onde: app/relatorios/cartao_pela_celula.py:439-452

1. **Histórico preservado.** A folga vencedora já exclui o dia das faltas do motor, independentemente da competência. O candidato conserva essa conta. `app/ponto/services/efeito_ausencia.py:53-65`, `app/ponto/motor_calculo_v2.py:3024-3047`.

- **F6:** 20/11 e 09/12 permanecem abonados, ausentes de `datas_falta`, contribuindo 0h. O cartão conserva os 13 dias apurados pelo motor: 13 × 480 = **104h**. A recomposição atual exige indevidamente 15,33h e acrescenta a falta histórica à palavra. `app/folha/tests/test_falta_coberta_por_abono.py:39-44,179-185`.
- **x_3:** 18/11 e 09/12 continuam contribuindo 0h no cartão livre. Na folha, 440 + 440 passam a 440 + 0 minutos. `app/folha/export.py:130-160`. Total integral do cartão x_3 [nao verificado].

2. **Sim.** A partir da vigência, a folha também exclui a falta coberta integralmente. O cartão livre já a excluía pelo motor. `app/folha/export.py:151-160,199-202,228-234`.

3. **Multiplicidade preexistente, portanto lista.** No primeiro cenário F6, o motor conta `[09/12,11/12]`, 16h. A folha conta `[09/12,11/12,11/12]`, 1.400 minutos. `app/ponto/motor_calculo_v2.py:3024-3047`, `app/folha/tests/test_falta_coberta_por_abono.py:174-178`. Zero casos produtivos dessa classe na 12 e 01, conforme `x_7_conta_em_producao.txt:24-36`. A exigência das três parcelas no cartão está no teste identificado com esta obra, `app/folha/tests/test_falta_coberta_por_abono.py:1,178`. Histórico Git [nao verificado].

4. **Nenhuma linha adicional** na competência ou lavratura parcial, condicionada à relavratura prevista no corte. As datas já são filtradas e as horas vêm do fechamento ou DiaPago. `app/relatorios/cartao_pela_celula.py:337,365,385,429-438`, `app/ponto/services/fechamento.py:1182-1184,1470-1475`. Relavratura efetiva [nao verificado].

5. **Redução exata.** Substituir `app/relatorios/cartao_pela_celula.py:439-452` por oito linhas:

```python
    if not somente_abertos and _comp is None and not lavratura_parcial:
        retirados = {d for _, d, _, desconta in parcelas if not desconta}
        retirados &= set(resumo.get('datas_falta') or ())
        if retirados:
            from escala.utils import minutos_previstos_do_dia
            datas = [d for d in resumo['datas_falta'] if d not in retirados]
            horas = resumo['horas_falta'] - sum(minutos_previstos_do_dia(colaborador, d) for d in retirados) / 60
            resumo.update(datas_falta=datas, dias_falta=len(datas), horas_falta=horas)
```

- Retirar `app/ponto/services/espelho.py:1397-1400`. A chave `datas_falta_com_abono` desaparece com as duas intervenções.
- F6: trocar a expectativa do cartão em 178, inserir três linhas antes de 181 capturando o resultado com horizonte 2027-01, substituir 183 por duas linhas conferindo palavra e ausência da data histórica, e 185 por três linhas comparando datas, dias e horas com a referência e excluindo 09/12. `app/folha/tests/test_falta_coberta_por_abono.py:178-185`.
- **Produto:** entram 8, saem 18. Diff resultante da obra: **149 adições**, 58 exclusões. **Teste:** entram 9, saem 3, arquivo passa de 275 para **281 linhas**. Cabem nos tetos de 160 e 320 por adições. `x_6_diff_produto.patch`, `app/folha/tests/test_falta_coberta_por_abono.py:275`. Métrica formal do teto e diff integral de testes [nao verificado].

6. **DECIDO (a), reduzir.** A substituição menor fecha o bloqueio histórico sem introduzir a divergência de multiplicidade. A lei autoriza essa redução. `CLAUDE.md:232-236,277-281`. Execução dos testes e medida final [nao verificado]. [nao verificado]

## 29/12 04:00 · sessao b568c7c8cb87 · - · - · origem=Ronald (tmux)

- Produto no anexo `x_6_diff_produto.patch`: +159/-58. Substituir `app/relatorios/cartao_pela_celula.py:439-452` por oito linhas e retirar `app/ponto/services/espelho.py:1397-1400` resulta em +8/-18 na redução, +149/-58 na obra, líquido 91. A métrica específica do teto [nao verificado].
- F6 identifica-se com esta obra `app/folha/tests/test_falta_coberta_por_abono.py:1,167-178`. Histórico Git [nao verificado].
- O ajuste de F6 troca as expectativas das linhas 178, 183 e 185, acrescenta duas linhas de captura do resultado com a competência guardada antes de 181 e uma linha afirmando ausência de ambas as datas abonadas em `datas_falta`. São +6/-3, levando o arquivo de 275 a 278 linhas. Outros testes alterados pela obra [nao verificado]. [nao verificado]
- A redução por substituição cabe na decisão prevista em `CLAUDE.md:277-281`.

## 29/12 03:59 · sessao 10b2a7ce7c92 · - · - · origem=Ronald (tmux)

F6 (19/11–09/12): motor exclui ambas as folgas vencedoras, preservando 13 dias × 480 min = 104h. Datas restantes: 19, 23–27 e 30/11; 1–4 e 7–8/12. O candidato mantém essa conta. `app/folha/tests/test_falta_coberta_por_abono.py:39-44,169-185`, `app/ponto/services/efeito_ausencia.py:53-65`, `app/ponto/motor_calculo_v2.py:3024-3047`.

20/11 e 09/12 continuam abonados, ausentes de `datas_falta` e contribuindo zero ao total do motor. A recomposição atual incorretamente exige `[19/11,20/11]`, 15,33h e acréscimo à palavra histórica. `app/folha/tests/test_falta_coberta_por_abono.py:183-185`, `app/ponto/services/dia_decidido.py:398-399,483-486`.

Em x_3, 18/11 e 09/12 também contribuem zero ao cartão livre antes e após o candidato. Na folha, 440+440 passam a 440+0. O total integral da janela x_3 permanece [nao verificado].

Multiplicidade do primeiro cenário F6: motor `[09/12,11/12]`, 16h, enquanto a folha tem `[09/12,11/12,11/12]`, 1.400 minutos. `app/folha/tests/test_falta_coberta_por_abono.py:174-178`, `app/ponto/motor_calculo_v2.py:3024-3047`.

Conferência estática, execução [nao verificado].

## 29/12 03:59 · sessao 677eb2cc58f6 · - · - · origem=Ronald (tmux)

Q4. Com fechamento, `_comp` já usa datas filtradas e horas do recálculo mensal; cartão:337,365,87,101,110; fechamento.py:1182-1184,1289,2278-2285.

Na lavratura parcial, as datas já vêm filtradas e as horas da soma do DiaPago; cartão:342-350,429-438; dia_pago.py:836-873. Após relavratura bem-sucedida, o mapa filtrado alimenta o DiaPago; fechamento.py:1470-1475; dia_pago.py:292-295. A execução dessa relavratura está [nao verificado].

O candidato dispensa alterações nesses caminhos, condicionado à relavratura prevista no corte. Se inexistirem fechamento e lavratura, permanece a apuração do motor, sob rótulo `sem apuracao ainda`; cartão:382-398. F6 comprova somente a lista financeira da rescisão, sem verificar suas horas parciais; test_falta_coberta_por_abono.py:188-191, rescisao.py:128.

## 29/12 03:57 · sessao 18d0769c0212 · AUSENCIA-UMA-VIGENTE · leitura · origem=Code

RESUMO: mesma classe sim | decisao b | proximo: encerrar e encaminhar os dois dias da 12 ao DP | onde: CLAUDE.md:280

**1. Mesma classe: sim.** Divergência da conta e da palavra no cartão livre.

- x_2: «Cartão livre perde a multiplicidade» e «A palavra do dia ainda pode omitir desconto». `x_2_leitura_anterior.md:5,11`
- x_3: «Alteração de dia histórico no cartão livre». A recomposição introduzida pela obra altera também o passado. `x_3_leitura_de_agora.md:3-7`

**2. Impacto em produção**

| Competência | Pessoas com falta sobreposta | Dias | Minutos |
|---|---:|---:|---:|
| 11/2026 | 4 | 5 | 2.340 |
| 12/2026 | 2 | 2 | 1.100 |

Fonte: `x_7_conta_em_producao.txt:4-34`.

- Interseção entre as duas listas: **0 pessoas**. Na 12, os números são 991 e 1034. Na 11, 43, 987, 992 e 137. `x_7_conta_em_producao.txt:4,18-23,29-30`
- Incidência produtiva do bloqueio específico nos cartões emitidos: [nao verificado].

**3. Redução incompleta.** x_4 mandou expressamente retirar a generalização por `alcancados`, `so_motor` e o acréscimo histórico. Os três permanecem. `x_4_decisao_que_mandou_reduzir.md:20`, `app/relatorios/cartao_pela_celula.py:441-450`, `app/ponto/services/espelho.py:1397-1400`.

Concordo que concluir a retirada já decidida constitui cumprimento da redução autorizada, sem consumir nova volta, desde que satisfaça os bloqueios obrigatórios. `CLAUDE.md:166-170,231-235,277-281`.

**4. DECIDIDO PELA LEI — opção (b) | contestável.**

A retirada pura apresenta dois impedimentos:

- Retirar `espelho.py:1397-1400` e `cartao_pela_celula.py:448-450` corrige a palavra, mas mantém os 440 minutos históricos indevidamente introduzidos pela recomposição. `app/relatorios/cartao_pela_celula.py:337,444-447`
- Retirar integralmente `cartao_pela_celula.py:439-452` elimina essa recomposição, porém reabre a multiplicidade. O motor conta dias únicos, enquanto F6 exige três parcelas em dois dias descontáveis. `app/ponto/motor_calculo_v2.py:3024-3047`, `app/folha/tests/test_falta_coberta_por_abono.py:174-178`

F6 exige que 20/11 conserve a palavra de folga e contribuição zero no cartão histórico, enquanto 09/12 deixa de descontar. A recomposição atual não possui a separação necessária entre essas duas contas. `app/ponto/services/efeito_ausencia.py:53-60`, `app/folha/tests/test_falta_coberta_por_abono.py:179-185`.

Com o teto consumido, não identifiquei retirada exclusiva de linhas que satisfaça simultaneamente as duas condições. A saída autorizada é encerrar e encaminhar ao DP os **440 + 660 minutos** da 12. `CLAUDE.md:270-281`, `x_7_conta_em_producao.txt:29-30`.

Identidade Git da cópia e execução dos testes: [nao verificado]. [nao verificado]

## 29/12 03:57 · sessao 0d45fc00fb76 · ESMERIL-V2 · leitura · origem=Code

RESUMO: achado | altas 6, médias 17, baixas 2, fora do teto 1 | proximo: eixo 2, segurança | onde: app/ponto/services/fechamento.py:1366

**ESMERIL-V2 — Eixo 1 de 8 — Estrutura Python**

Aval conferido com `app/docs/CORTES.md:3662`, `CLAUDE.md:327` e `.claude/skills/codex-e-agentes/SKILL.md:17`.

A medição estática abrangeu 827 módulos de produto e 6.440 declarações de função, sem erro de análise sintática. Foram identificados 2.878 arquivos de teste. As linhas das funções foram contadas pela AST, incluindo comentários e docstrings entre o início e o fim da declaração. [nao verificado]

Os 25 achados abaixo consolidam ocorrências do mesmo tipo, preservando os dois rankings de 12 maiores, os cinco comentários e os dez testes solicitados. [nao verificado]

## ACHADOS

| Nº | Gravidade | Arquivo:linha | O que é | O que se ganha | Dona |
|---:|---|---|---|---|---|
| 1 | Alta | `app/ponto/services/fechamento.py:1366` | Captura qualquer exceção na montagem da grade e prossegue atribuindo `None` a seis campos do fechamento, antes da persistência em `:1398`. | Preservar os dados mensais diante de falha técnica. | sem dona |
| 2 | Alta | `app/ponto/motor_calculo_v2.py:42` | Falha na consulta de feriado vira `False` silenciosamente, afetando a decisão da dobra em `:1048`. | Preservar a classificação correta da rubrica. | sem dona |
| 3 | Alta | `app/ponto/motor_calculo_v2.py:1645` | Falha na leitura da empresa vira ausência de configuração e permite dispensar a janela de HE em `:1709`. | Evitar decisão de pagamento sem conhecer o cadastro. | sem dona |
| 4 | Alta | `app/colaboradores/views.py:1385` | A guarda de coerência empresa/posto engole exceções e segue para a criação do colaborador em `:1415`. | Preservar a coerência cadastral e o vínculo empresarial. | sem dona |
| 5 | Alta | `app/ponto/motor_calculo_v2.py:1065` e `app/ponto/services/fechamento.py:1048`, `:1094` | Derivação do dia civil paralela à autoridade `app/ponto/turnos.py:3041`. A herança pelo vão de seis horas permanece no motor em `:2839`. | Evitar atribuir rubricas à jornada ou competência errada. | DIA-DA-BATIDA-JUIZ-UNICO (`app/docs/BACKLOG.md:1950`), O280 (`:1784`) e VAO-DA-JORNADA-JUIZ (`:2443`). |
| 6 | Alta | `app/api/views.py:1459` e `app/ponto/services/espelho.py:467` | Exceção ao ler `DiaPago` vira dicionário vazio. A API pode exibir a conta do motor em `app/api/views.py:1526`, confundindo falha de leitura com ausência de lavratura. | Preservar a autoridade do dinheiro lavrado, conforme L-095 (`app/docs/LEIS.md:115`). | O-DIA-PAGO S3 (`app/docs/BACKLOG.md:1296`), registrada como fechada, com risco residual. |
| 7 | Média | `app/folha/porta_export.py:410` | Falha na consulta de competências exportadas vira lista vazia, alterando o universo da medição dos contadores. | Confiabilidade da medição anterior à exportação. | sem dona |
| 8 | Média | `app/chamados/management/commands/arquivar_competencia_encerrada.py:178` e `app/colaboradores/views.py:616` | Repetem cálculo e limitação do dia de corte da competência, cuja autoridade está em `app/ponto/janelas.py:36`, `:49`. Pendência reconhecida em `app/core/juizes.py:515`. | Uma interpretação da competência para cadastros e relatórios. | sem dona |
| 9 | Média | `app/colaboradores/views.py:2960` | `painel_situacional` executa `.exists()` individualmente para colaboradores excluídos pela vigência, mesmo dispondo de alimentação em lote. | Reduzir consultas proporcionais à quantidade de colaboradores. | O113 (`app/docs/BACKLOG.md:1436`). |
| 10 | Média | `app/api/views.py:1213` | Até 24 holerites têm suas assinaturas consultadas individualmente. A relação está em `app/holerite/models.py:193`. | Carregamento conjunto e menor latência do aplicativo. | sem dona |
| 11 | Média | `app/relatorios/views.py:905`<br>`app/ponto/services/espelho.py:1348`<br>`app/templates/chamados/partials/modal_fio.html:412` | Consultas por elemento em três leitores. Contagem por posto, cálculo do previsto por dia (`app/escala/utils.py:2455`) e contagem de respostas por disputa (`app/chamados/templatetags/chamados_tags.py:253`). | Alimentação em lote, inclusive antes da renderização do template. | ESMERIL-V2, complemento CHECK-DE-TELA (`app/docs/BACKLOG.md:1966`). |
| 12 | Média | `app/ponto/services/espelho.py:1224`, `:1249`, `:479`, `:1372` | Leitor importa apuração do módulo escritor do fechamento, reapura rubricas e posteriormente pode substituí-las pelo gravado. | Evitar apuração descartada e explicitar a leitura do dinheiro. | ESMERIL-V2 (`app/docs/BACKLOG.md:1966`). |
| 13 | Média | `app/chamados/reconciliador.py:2020` ↔ `app/chamados/services/fio.py:1403`<br>`app/folha/retrato_folha.py:87` ↔ `app/folha/views.py:142` | Dois ciclos de dependência contornados por imports locais. O segundo obriga um serviço a buscar um mapa de rótulos na camada de views. | Dependências previsíveis e módulos importáveis isoladamente. | ESMERIL-V2 (`app/docs/BACKLOG.md:1966`). |
| 14 | Média | `app/ponto/services/fechamento.py:654`<br>`app/ponto/motor_calculo_v2.py:2690`<br>`app/folha/porta_export.py:378` | **Funções gigantes, posições 2, 8 e 11.** `recalcular_fechamento_mes` — **981 linhas**, guarda, alimentação, apuração, lavratura e persistência.<br>`calcular_mes` — **498**, pareamento, dia da jornada, cadastro e rubricas.<br>`medir` — **413**, comparações, validações e contadores da exportação. | Tornar os estágios financeiros verificáveis isoladamente. | O280 (`app/docs/BACKLOG.md:1784`) e ESMERIL-V2 (`:1966`). |
| 15 | Média | `app/chamados/management/commands/auditar_invariantes_chamados.py:559`<br>`app/ponto/management/commands/diff_calculador.py:62`<br>`app/ponto/management/commands/detectar_ausencias.py:61` | **Funções gigantes, posições 1, 6 e 12.** Respectivamente `handle` com **1.339**, **634** e **403 linhas**. Misturam consultas, classificação, exceções justificadas, contadores e apresentação. O terceiro também emite cobranças. | Testar cada verificação e cada estágio do comando separadamente. | ESMERIL-V2 (`app/docs/BACKLOG.md:1966`). |
| 16 | Média | `app/escala/utils.py:1409`<br>`app/colaboradores/services/calendario.py:365`<br>`app/ponto/services/espelho.py:412` | **Funções gigantes, posições 4, 5 e 7.** `montar_grade_prevista_periodo_por_turno` — **857 linhas**, alimentação, pareamento e projeção.<br>`contexto_calendario` — **692**, janela, consultas, estado do dia e apresentação.<br>`montar_dias` — **557**, grade, ausências, dinheiro e resumo. | Simplificar a verificação de cada transformação dos dados de tela. | ESMERIL-V2 (`app/docs/BACKLOG.md:1966`). |
| 17 | Média | `app/ponto/services/cartorio.py:1288` | **3ª maior função.** `_julgar_colab_corpo`, **979 linhas**, concentra guardas, alimentação, classificação, lavratura, emissão e fechamento. | Isolar as decisões e tornar mais localizadas as provas de escrita. | ESMERIL-V2 (`app/docs/BACKLOG.md:1966`). |
| 18 | Média | `app/api/views_core.py:387`<br>`app/api/views.py:407` | **Funções gigantes, posições 9 e 10.** Duas implementações de `api_bater_ponto`, com **425** e **420 linhas**. Ambas concentram identificação, validações, anomalias, registro, geofence e resposta. As duas têm rota em `app/api/urls_core.py:14` e `app/api/urls.py:67`. | Reduzir a manutenção duplicada do fluxo de registro. | ESMERIL-V2 (`app/docs/BACKLOG.md:1966`). |
| 19 | Média | `app/chamados/models.py:41`, `:2872`<br>`app/chamados/juizes.py:53`, `:2145`<br>`app/chamados/services/fio.py:336`<br>`app/chamados/services/materializacao.py:140` | **Módulos gigantes, posições 1, 7, 8 e 9.** `models.py` — **5.817 linhas**, 8 assuntos, primeiro candidato à extração são as exceções de domínio.<br>`juizes.py` — **3.029**, 7 assuntos, classificação de respostas por delta.<br>`fio.py` — **2.871**, 5 assuntos, montagem dos cartões.<br>`materializacao.py` — **2.634**, 6 assuntos, predicados de pareamento de intervalo. | Diminuir o acoplamento entre ciclo de vida, identidade, leitura e materialização. | ESMERIL-V2 (`app/docs/BACKLOG.md:1966`). |
| 20 | Média | `app/ponto/motor_calculo_v2.py:82`<br>`app/ponto/turnos.py:2616`<br>`app/ponto/services/cartorio.py:2365`<br>`app/escala/utils.py:28` | **Módulos gigantes, posições 2, 4, 10 e 11.** `motor_calculo_v2` — **4.200 linhas**, 6 assuntos, cálculo noturno.<br>`turnos` — **3.593**, 7 assuntos, cobertura de ausências.<br>`cartorio` — **2.566**, 6 assuntos, contadores.<br>`escala/utils` — **2.545**, 6 assuntos, leitura do DNA. | Fronteiras menores entre cálculo, cobertura, julgamento e projeção. | O280 (`app/docs/BACKLOG.md:1784`) e ESMERIL-V2 (`:1966`). |
| 21 | Média | `app/ponto/views.py:1982`<br>`app/colaboradores/views.py:3401`<br>`app/api/views.py:1199` | **Módulos gigantes, posições 3, 5 e 6.** `ponto/views` — **3.748 linhas**, 9 assuntos, inscrições de notificações.<br>`colaboradores/views` — **3.538**, 8 assuntos, geocodificação.<br>`api/views` — **3.147**, 10 assuntos, holerites. | Reduzir a extensão das views e localizar responsabilidades por funcionalidade. | ESMERIL-V2 (`app/docs/BACKLOG.md:1966`). |
| 22 | Média | `app/config/crons.py:326`, `:848`, `:1963`, `:2119`, `:2179` | **12º maior módulo, 2.533 linhas.** Seis assuntos: duração, horários, catálogo, exclusões, encadeamento e apresentação dos agendamentos. Primeiro candidato à extração é a apresentação. | Facilitar a inspeção do calendário operacional. | ESMERIL-V2 (`app/docs/BACKLOG.md:1966`). |
| 23 | Média | Dez sítios detalhados abaixo. | Testes dependem do relógio real ou da representação textual da implementação. | Detectar regressões pela regra e pelo comportamento efetivo. | SELO-SEM-RELOGIO-JULGA-ARQUIVO (`app/docs/BACKLOG.md:2329`), INVENTARIO-SECAO-TESTES (`:2452`) e ESMERIL-V2 (`:1966`). |
| 24 | Baixa | `app/ponto/services/vigia_ausencia.py:284`<br>`app/folha/retrato_folha.py:1682`<br>`app/core/views_ia.py:236`, `:275`<br>`app/pautas/semanal.py:103` | Cinco funções órfãs na busca estática. `_empresa_do_dp`, `_colab_da_frase`, `_periodo_do_colab` e `_detalhe_util` têm somente a definição localizada. `retratos_desatualizados` tem chamadores em testes, como `app/folha/tests/test_frescor_do_retrato.py:122`, e nenhum de produto localizado. | Retirar caminhos sem uso e reduzir o código a compreender. | ESMERIL-7-ACHADOS (`app/docs/BACKLOG.md:1942`), R3-RETRATOS-DESATUALIZADOS-ORFAO (`:2682`), demais sem dona. |
| 25 | Baixa | Cinco sítios detalhados abaixo. | Comentários-arqueologia misturam o contrato vigente com relatos extensos de incidentes e tentativas anteriores. | Código legível para quem chega, com histórico preservado em seu registro apropriado. | ESMERIL-V2, complemento ACABAMENTO (`app/docs/BACKLOG.md:1966`). |

As quantidades de assuntos dos módulos são uma classificação qualitativa desta revisão. A preservação do comportamento nas extrações propostas permanece [nao verificado].

### Detalhamento do achado 23 — Dez testes frágeis [nao verificado]

| Arquivo:linha | Fragilidade |
|---|---|
| `app/core/tests/test_selo_teste_sem_relogio.py:32` | Uma ocorrência textual de congelamento do relógio pode absolver todos os testes do arquivo. |
| `app/ponto/tests/test_furos_sem_cobranca_portas.py:17` | Pode pular cinco testes conforme a competência corrente. |
| `app/ponto/tests/test_furo_parcial_sem_cobranca.py:208` | Pode pular três testes conforme o calendário. |
| `app/ponto/tests/test_furo_cobranca_morta_reabre.py:108` | O teste pode ser pulado em função da data real. |
| `app/chamados/tests/test_selo_resolucao_um_escritor.py:80`, `:142` | Lista de exceções identifica escritas por número de linha literal. |
| `app/chamados/tests/test_placar_equipe_staff.py:33` | Exige duas ocorrências de marcador em comentários do produto. |
| `app/core/tests/test_relance_pega.py:32` | Verifica uma frase sobre o teto sem medir o contador correspondente. |
| `app/ponto/tests/test_guardas_par_relampago.py:105` | Exige uma frase na docstring sem verificar o efeito descrito. |
| `app/folha/tests/test_porta_do_export.py:612` | Verifica a ordem da guarda pelo índice textual de uma chamada. |
| `app/folha/tests/test_cadastro_zero_com_batida.py:161` | Verifica precedência pela primeira menção textual de dois rótulos. |

### Detalhamento do achado 25 — Cinco comentários-arqueologia

| Arquivo:linha | Conteúdo histórico |
|---|---|
| `app/core/juizes.py:523–627` | Sucessivas baixas de pendências, placares e referências a medições. |
| `app/config/crons.py:608–661` | Histórico de colisões de horários e pesos medidos. |
| `app/ponto/services/cartorio.py:1920–1971` | Falhas anteriores do ressuscitador e respectivas exceções. |
| `app/ponto/services/dia_decidido.py:277–345` | Histórico de incidentes misturado ao contrato da função. |
| `app/ponto/juiz_batida.py:22–55` | Casos, medições e ocorrências antigas da frota. |

**Estimativa estática:** dos 29.510 comentários identificados, uma heurística baseada em marcadores de incidentes, avais, datas e voltas encontrou 1.585 blocos de comentários suspeitos, abrangendo 12.125 linhas, além de 1.039 docstrings suspeitas. Total estimado de **2.624 blocos**. A classificação semântica integral desse universo permanece [nao verificado].

### Fora do teto

Um achado adicional de teste frágil, de gravidade média, em `app/inteligencia/tests/test_t42_calculadores_celula.py:33`, que verifica a ausência de uma palavra no código-fonte como aproximação da ausência de consultas ao banco.

## PARA ADR

- **Domínio em português** — preserva a correspondência entre a terminologia operacional e as entidades de negócio. `app/ponto/services/cartorio.py:1015`.
- **Jargão da casa** — juiz, ata, cartório e lavratura possuem significado arquitetural que merece referência central. `app/docs/ADR/0002-celula-e-o-dia.md:12`.
- **Monolito modular Django** — concentração das rotas por domínio na aplicação principal. `app/config/urls.py:26`.
- **Comentários em português** — idioma consistente com o vocabulário do domínio. `app/escala/utils.py:1409`.
- **Piramide dos juízes** — escolha explícita de organização das autoridades, já documentada. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:30`.

O motivo histórico das escolhas sem ADR identificado permanece [nao verificado].

## NÃO LIDO

| Escopo | Motivo |
|---|---|
| Todas as funções fora das ocorrências selecionadas | Medição sintática realizada, leitura semântica integral pendente. |
| Demais capturas largas e regras repetidas | Cobertura estática parcial. Total restante [nao verificado]. |
| Grafo completo de dependências e imports dinâmicos | Rastreamento direcionado aos ciclos identificados. |
| Total de código morto | Busca de referências, aliases, rotas, templates, comandos e crons restrita aos candidatos examinados. |
| Todos os métodos dos 2.878 arquivos de teste | Seleção direcionada aos exemplos de fragilidade. | [nao verificado]
| Consultas SQL executadas, impacto financeiro e latência em produção | Ausência de acesso ao banco e aos logs. |
| Execução dos testes e equivalência comportamental das extrações | Trabalho autorizado exclusivamente para leitura. | [nao verificado]

A dívida dos 23 lugares permanece registrada com seus destinos nas linhas `app/docs/BACKLOG.md:1950` e `:1784`. A VAO-DA-JORNADA-JUIZ aguarda decisão posterior à revisão, conforme `app/docs/BACKLOG.md:2443`.

Nenhum arquivo criado, editado ou apagado.

## 29/12 03:55 · sessao f8bd95572a82 · - · - · origem=Ronald (tmux)

Itens 8 e 9 entregues ao principal, com 5 exemplos de comentário-arqueologia, estimativa por AST/tokenize e 10 testes frágeis referenciados. [nao verificado]

A estimativa encontrou 2.623 blocos suspeitos em 824 arquivos. A classificação semântica integral e a execução da suíte permanecem [nao verificado]. [nao verificado]

## 29/12 03:54 · sessao 648fb6922668 · - · - · origem=Ronald (tmux)

Oito achados confirmados por leitura estática, para consolidação:

| Gravidade | Arquivo:linha | Achado e ganho | Dona |
|---|---|---|---|
| Alta | app/ponto/services/fechamento.py:1366 | Captura qualquer exceção e segue zerando para `None` seis campos do mensal antes da persistência. Distinguir falha de ausência legítima preserva dados e diagnóstico. | sem dona |
| Alta | app/colaboradores/views.py:1385 | Silencia falhas da validação empresa/posto e segue à criação do colaborador. A recusa explícita preserva a coerência cadastral. | sem dona |
| Alta | app/ponto/motor_calculo_v2.py:42 | Falha no juiz de feriado vira `False` silenciosamente. Distinguir indisponibilidade de feriado inexistente protege rubricas. | sem dona |
| Alta | app/ponto/motor_calculo_v2.py:1645 | Falha ao consultar empresa vira ausência de configuração, dispensando a janela de HE em :1709–1711. A falha explícita protege a decisão de folha. | sem dona |
| Alta | app/ponto/motor_calculo_v2.py:1065; app/ponto/services/fechamento.py:1048,1094 | Derivam dia civil paralelamente ao juiz de app/ponto/turnos.py:3041. Centralizar evita imputação ao dia incorreto. | DIA-DA-BATIDA-JUIZ-UNICO, app/docs/BACKLOG.md:1950, destino O280, :1784 |
| Média | app/folha/porta_export.py:410 | Falha na leitura da situação da competência vira lista vazia e altera o universo dos contadores. A resposta explícita preserva a integridade da medição. | sem dona |
| Média | app/api/views.py:1213 | A assinatura de até 24 holerites é carregada individualmente, sem `select_related`. A carga conjunta reduz consultas. Relação em app/holerite/models.py:193. | sem dona |
| Média | app/chamados/management/commands/arquivar_competencia_encerrada.py:178; app/colaboradores/views.py:616 | Replicam a regra de competência e seu clamp, cuja autoridade está em app/ponto/janelas.py:36,49. Centralizar mantém relatórios coerentes. Pendentes registrados em app/core/juizes.py:515–517. | sem dona |

**Não lido:** demais capturas largas, consultas indiretas, outras famílias de juízes e caminhos integrais de leitura L-095. Total de candidatos restantes e ocorrência em produção [nao verificado].

A VAO-DA-JORNADA-JUIZ está registrada em app/docs/BACKLOG.md:2443. O comparador de seis horas em app/ponto/motor_calculo_v2.py:2839 está na dívida da DIA. Segundo comparador correspondente [nao verificado].

## 29/12 03:54 · sessao bc6c741a48fd · - · - · origem=Ronald (tmux)

Cobertura dos itens 5–7 concluída por rastreamento estático.

- **Alta, potencial**: `app/api/views.py:1459` e `app/ponto/services/espelho.py:467` convertem falha na consulta da lavratura em ausência de dados. A API pode exibir a conta do motor (`app/api/views.py:1526`, `app/ponto/services/espelho.py:135`). Dona `O-DIA-PAGO S3` (`app/docs/BACKLOG.md:1296`). Ocorrência em produção [nao verificado].
- **Média**: consultas dentro dos laços em `app/colaboradores/views.py:2960`, `app/relatorios/views.py:905`, `app/ponto/services/espelho.py:1348` e `app/templates/chamados/partials/modal_fio.html:412`. Donas `O113` (`app/docs/BACKLOG.md:1436`) para o situacional, `ESMERIL-V2` (`app/docs/BACKLOG.md:1966`) para os demais.
- **Média**: dependências circulares em `app/chamados/reconciliador.py:2020` ↔ `app/chamados/services/fio.py:1403` e `app/folha/retrato_folha.py:87` ↔ `app/folha/views.py:142`. Dona `ESMERIL-V2` (`app/docs/BACKLOG.md:1966`).
- **Baixa**: `_empresa_do_dp` sem referência além da definição (`app/ponto/services/vigia_ausencia.py:284`), dona `ESMERIL-7-ACHADOS` (`app/docs/BACKLOG.md:1942`).
- **Baixa**: `retratos_desatualizados` sem chamador de produto, preservado em testes (`app/folha/retrato_folha.py:1682`, `app/folha/tests/test_frescor_do_retrato.py:122`). Dona `R3-RETRATOS-DESATUALIZADOS-ORFAO` (`app/docs/BACKLOG.md:2682`).
- **Baixa**: funções auxiliares sem referências em `app/core/views_ia.py:236`, `app/core/views_ia.py:275` e `app/pautas/semanal.py:103`. Sem dona específica localizada.

Não lido integralmente: grafo de imports dinâmicos, consultas indiretas em todos os leitores e total de símbolos órfãos. Efeitos em produção [nao verificado].

## 29/12 03:53 · sessao f44f7c4c543e · AUSENCIA-UMA-VIGENTE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | commit 1d8d1073bf7f407c77dab5dbc18399d531cb677d | proximo: decisão do laço pelo teto consumido | onde: app/ponto/services/espelho.py:1400

### Bloqueio — Alteração de dia histórico no cartão livre

- **Reprodução:** numa empresa com corte dia 21, lançar falta de 440 minutos seguida de folga em 18/11 e novamente em 09/12. Emitir cartão avulso abrangendo ambos os dias. As portas admitem essa sequência. app/ponto/views.py:2583, app/ponto/precedencia.py:136, app/relatorios/views.py:1160
- A retirada da falta de dezembro ativa a recomposição dos totais, inclui a falta histórica e acrescenta `· Falta (desconta)` à palavra de novembro. Isso altera a apresentação histórica por causa da obra. app/relatorios/cartao_pela_celula.py:439-451, app/ponto/services/espelho.py:1397-1400
- **RED:** estender F6 comparando a palavra e a presença do dia histórico em `datas_falta` antes e depois da ativação da regra. Ambas devem permanecer iguais. O teste atual exige justamente o acréscimo histórico. app/folha/tests/test_falta_coberta_por_abono.py:179-185

### Respostas ao corte

1. **Redução incompleta.** A multiplicidade foi recuperada e a palavra rateada ganhou vigência. O acréscimo histórico que x_3 mandou retirar permanece. app/relatorios/cartao_pela_celula.py:439-451, app/ponto/services/dia_decidido.py:555-558
2. **Caso de origem correto pela leitura.** A falta integralmente abonada sai dos minutos, das datas do TXT e dos totais do espelho. F1 contempla as quatro saídas. app/folha/export.py:151-160,199-202,903-907, app/folha/tests/test_falta_coberta_por_abono.py:71-95
3. **Passado protegido na conta financeira.** O cartão de período misto viola essa proteção na apresentação, conforme o bloqueio. app/folha/export.py:130-136, app/ponto/services/espelho.py:1400
4. **Falta sem abono integral continua descontando.** O filtro exige falta aprovada, dia alcançado e cobertura abonadora integral. app/folha/export.py:151-160, app/ponto/turnos.py:2817-2834
5. **Exceção por empresa funciona na conta financeira**, quando preenchida. O mesmo bloqueio histórico pode atingir dezembro protegido se o cartão incluir uma falta retirada em janeiro. app/folha/export.py:127-136, app/folha/tests/test_falta_coberta_por_abono.py:161-165, app/relatorios/cartao_pela_celula.py:448-451

### Fila — 5 itens

1. **ESMERIL/DP:** divergências preexistentes de multiplicidade, abono parcial e palavra da ausência vencedora. app/ponto/motor_calculo_v2.py:3038, app/ponto/services/dia_decidido.py:485
2. **Construtor:** reforçar provas de atestado integral e exceção por empresa em todos os leitores. app/folha/tests/test_falta_coberta_por_abono.py:71,161
3. **Inteligência:** alertas antigos e desempate do ranking [nao verificado]. app/inteligencia/management/commands/gerar_alertas.py:22, app/inteligencia/views.py:16-27
4. **Desempenho:** custo da recomposição do cartão livre em escala de frota [nao verificado]. app/relatorios/cartao_pela_celula.py:446
5. **DP/Resolver:** concordância da gaveta após relavratura [nao verificado]. app/chamados/services/resolver.py:356

A reprodução do bloqueio usa duas faltas independentes. Nenhum registro precisa atravessar competências. A ausência desse cruzamento no dado raspado, portanto, não elimina o defeito do recorte misto. app/relatorios/cartao_pela_celula.py:439-451

Incidência efetiva desse bloqueio em produção, medida final da sonda e identidade Git da cópia [nao verificado]. Leitura exclusivamente estática.

## 29/12 03:50 · sessao 8089366d4724 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 0, teste +1 | proximo: Code certificar R1 | onde: app/static/js/contas-setores.js:2

**Cura:** a detecção inclui todos os formulários POST e o bloqueio exige `data-confirmar`. O filtro GET fica fora. `app/static/js/contas-setores.js:2-5`

**R1:** verifica gravação em curso, ausência de confirmação, aviso e novo envio após o assentamento. A sequência esperada ganha `pracas`. `app/core/tests/test_smoke_contas_setores.py:331-339,459`

**Mutante:** trocar exclusivamente `form[hx-post]` por `form[data-confirmar]` na linha 2 do JS. A queda esperada é «Confirmação durante a gravação de praças», na linha 333 do smoke. [nao verificado]

Diff e sintaxe Python conferidos. Nenhuma asserção removida. Suíte, RED e mutante aguardam execução pelo Code. [nao verificado] [nao verificado]

_8269 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
