# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 04:12** · publicado em **29/12/2026 04:12** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

_8278 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
