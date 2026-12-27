# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 16:19** · publicado em **27/12/2026 16:19** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 16:19 · sessao d03b845f887c · CHAMADOS-NAO-LIDO-FORA-DA-TELA · construtor · origem=Code

RESUMO: verde | proximo: sessão executar RED-CERTO e volta intermediária do passo 1 | onde: app/chamados/services/nota.py:75

Construção concluída. Certificação pela suíte, RED e mutantes [nao verificado]. [nao verificado]

## Decisões

| Decisão | Entrega | Referência |
|---|---|---|
| V1 | Campo nullable com escolhas `pessoa` e `sistema`. Migration sem preenchimento histórico. | `app/chamados/models.py:1897`, `app/chamados/migrations/0064_origem_mensagem_dp.py:5` |
| V2 | Classificação obrigatória para DP/RH. Demais autores recebem NULL. | `app/chamados/services/nota.py:90` |
| V3 | Os 18 sítios escritores classificados explicitamente. | Censo abaixo. |
| V4 | Deduplicação preservada, inclusive recuperação de nota legada. | `app/chamados/services/nota.py:97-118` |
| V5 | Escrita concentrada na porta existente, com assinatura do wrapper preservada. | `app/chamados/models.py:1869`, `app/chamados/services/nota.py:75` |
| V6 | Selo ampliado para autoria dinâmica e `create(**campos)`. | `app/chamados/tests/test_porta_nota_do_fio.py:42-105` |
| V7 | Predicado e apresentação do número reservados ao passo 4. | `app/chamados/services/pergunta_no_app.py:146` |
| V8 | Primeira alteração em `models.py` na linha 1897. | `app/chamados/models.py:1897` |
| V9 | Nenhuma consulta adicional introduzida pela classificação. Medição dos tetos [nao verificado]. | `app/chamados/services/nota.py:90-118` |

## R3 — censo e mutantes por escritor

Cada teste consulta a nota persistida e confere origem, autor e usuário. Na BASE, o campo está ausente. Com apenas a migration, as notas desses escritores permanecem NULL. `app/chamados/tests/test_origem_mensagem_dp.py:60-64`

| Escritor | Trecho correto → defeito a plantar | Teste destinado a matar | [nao verificado]
|---|---|---|
| E1 `app/chamados/views.py:1092` | `origem_mensagem_dp='pessoa'` → `origem_mensagem_dp='sistema'` | `app/chamados/tests/test_origem_mensagem_dp.py:109` |
| E2 `app/chamados/services/fio.py:1119` | `origem_mensagem_dp='pessoa'` → `origem_mensagem_dp='sistema'` | `app/chamados/tests/test_origem_mensagem_dp.py:114` |
| E3 `app/chamados/services/acoes_chamado.py:355` | `'pessoa' if gestor else None` → `'sistema' if gestor else None` | `app/chamados/tests/test_origem_mensagem_dp.py:121` |
| E4 `app/colaboradores/views.py:2376` | `'pessoa' if resposta else 'sistema'` → `'sistema' if resposta else 'pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:134` |
| E5 `app/chamados/views_arquivar.py:51` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:150` |
| E6 `app/chamados/views_arquivar.py:103` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:150` |
| E7 `app/chamados/views.py:1578` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:157` |
| E8 `app/chamados/services/acoes_chamado.py:114` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:167` |
| E9 `app/chamados/services/acoes_chamado.py:278` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:175` |
| E10 `app/chamados/services/acoes_chamado.py:336` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:175` |
| E11 `app/chamados/services/acoes_disputa.py:462` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:185` |
| E12 `app/chamados/services/validacao.py:1095` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:194` |
| E13 `app/chamados/services/disputa_emissao.py:2022` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:201` |
| E14 `app/chamados/services/cobranca.py:186` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:207` |
| E15 `app/chamados/views_cobrar.py:64` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:222` |
| E16 `app/chamados/views_cobrar.py:148` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:229` |
| E17 `app/chamados/management/commands/arquivar_sem_dia_irrecuperavel.py:104` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:236` |
| E18 `app/chamados/management/commands/arquivar_competencia_encerrada.py:300` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:236` |

## Demais RED e mutantes

**R1 — Estoque histórico**

O teste cria quatro notas pelo modelo histórico da migration 0063 e compara todos os campos depois da 0064, incluindo autores, conteúdo, carimbos e chave de evento. Na BASE, a migration e o campo estão ausentes. `app/chamados/tests/test_origem_mensagem_dp.py:24-52`

Mutante em `app/chamados/migrations/0064_origem_mensagem_dp.py:13`:

```python
null=True, blank=True,
```

→

```python
null=True, blank=True, default='pessoa',
```

**R2 — Validação da porta**

Na BASE, uma nota DP sem classificação é aceita. O teste exige recusa antes da gravação, cobre valor inválido e confirma NULL nos demais autores. `app/chamados/tests/test_origem_mensagem_dp.py:66-84`

Mutantes em `app/chamados/services/nota.py:77,90-91`:

- `origem_mensagem_dp=None` → `origem_mensagem_dp='pessoa'`.
- Remover integralmente o bloco de validação que lança `ValueError`.

**R4 — Perfis e texto digitado**

Na BASE, as notas dos dois perfis e as avaliações de benefício carecem do campo. Os testes cobrem gestor, titular, resposta escrita, resposta vazia e motivo interpolado. `app/chamados/tests/test_origem_mensagem_dp.py:121-148`

Mutante adicional em `app/colaboradores/views.py:2376`:

```python
origem_mensagem_dp='pessoa' if resposta else 'sistema'
```

→

```python
origem_mensagem_dp='pessoa' if msg else 'sistema'
```

Mutante por usuário em `app/chamados/services/nota.py:95`:

```python
origem_mensagem_dp=origem_mensagem_dp if autor_tipo == 'dp_rh' else None
```

→

```python
origem_mensagem_dp='pessoa' if autor_user else None
```

Destinados aos testes R2 e R4. [nao verificado]

**R5 — Fio administrativo e Resolver**

Ambas as portas são exercitadas. Na BASE, falta a origem nas respostas persistidas. `app/chamados/tests/test_origem_mensagem_dp.py:114-119`

Mutante em `app/chamados/services/fio.py:1118-1119`, retirando o argumento `origem_mensagem_dp='pessoa'` da chamada compartilhada.

**R6 — Deduplicação**

O teste compara o registro inteiro antes e depois da repetição, tanto para nota automática nova quanto para nota legada NULL. Na BASE, falta o campo cuja preservação é exigida. `app/chamados/tests/test_origem_mensagem_dp.py:86-107`

Mutante em `app/chamados/services/nota.py:115`:

```python
nota = FollowupChamado.objects.get(evento_chave=chave)
```

→

```python
nota = FollowupChamado.objects.get(evento_chave=chave)
nota.origem_mensagem_dp = origem_mensagem_dp
nota.save(update_fields=['origem_mensagem_dp'])
```

**R7 — Tripwire**

O selo acusa os 18 sítios sem classificação na BASE. A prova sintética inclui autor literal, autor dinâmico e argumentos expandidos. A escrita direta já era abrangida pelo censo existente, agora exercitado também com `create(**campos)`. `app/chamados/tests/test_porta_nota_do_fio.py:42-105`

Mutantes:

- Omitir a classificação em E2 ou E3. Teste em `app/chamados/tests/test_porta_nota_do_fio.py:83`.
- Em `app/chamados/views_cobrar.py:62`, plantar a escrita direta:

```python
campos = {'chamado': ch, 'autor_tipo': 'dp_rh', 'conteudo': 'x'}
FollowupChamado.objects.create(**campos)
```

Teste em `app/chamados/tests/test_porta_nota_do_fio.py:61`.

## Apetite e lacunas

| Grupo | Inclusões | Exclusões | Total ± | Teto |
|---|---:|---:|---:|---:|
| Produção | 62 | 18 | **80** | 120 |
| Testes | 281 | 6 | **287** | 360 | [nao verificado]

Contagem conferida pelo diff e pelos dois arquivos novos. `app/chamados/migrations/0064_origem_mensagem_dp.py:1`, `app/chamados/tests/test_origem_mensagem_dp.py:1`

Sintaxe AST conferida nos 17 arquivos alterados e `git diff --check` sem apontamentos. Volta intermediária, execução das migrations, motivo efetivo dos RED, morte dos mutantes, desempenho e suíte inteira [nao verificado]. [nao verificado]

LEI-AKITA — origem em `app/chamados/services/nota.py:75`, testemunha `FollowupChamado`, escritor único preservado e RED R1–R7 entregues para certificação.

## 27/12 16:17 · sessao 50de9a8d35d2 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os dois testes e conferir o mutante | onde: app/escala/tests/test_escopo_do_supervisor.py:543

- D-1. Permissões recompostas por `get_or_create` antes da carga, com o tipo de conteúdo da migração. `app/escala/tests/test_escopo_do_supervisor.py:544-549`
- D-2. As duas permissões são cobradas explicitamente no supervisor. `app/escala/tests/test_escopo_do_supervisor.py:550-552`
- D-3. Seis portas, prazos e asserções preservados. `app/escala/tests/test_escopo_do_supervisor.py:566-611`

**Diff** — Teste +9/-0. Produção +0/-0. Sintaxe e `git diff --check` conferidos. [nao verificado]

**Mutante** — Remover a recomposição das permissões nas linhas 545–548. A asserção da linha 550 deve falhar no segundo teste. [nao verificado] [nao verificado]

**Pendente** — Execução dos dois testes e certificação do mutante pelo Code. [nao verificado] [nao verificado]

LEI-AKITA: juizes novos=0 | padrao=Single Source of Truth | app/escala/tests/test_escopo_do_supervisor.py:550

## 27/12 16:15 · sessao 72e737b97580 · TXT-RESCISAO-DOMINIO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar REDs, guarda e mutantes na copia | onde: app/folha/tests/test_lista_do_mensal.py:119

Lote B1b construído. [r.md completo](/tmp/tmp.rG5itFD9wh/r.md), com as nove decisões, os motivos esperados dos REDs e os nove mutantes descritos com trechos literais antes e depois.

- Escritor único e transacional da lista mensal. `app/folha/models.py:213-245`
- Tela e comando ligados ao mesmo escritor. `app/folha/views.py:362-366`, `app/folha/management/commands/regerar_txt_dominio.py:121-133`
- Sete testes entregues, incluindo a guarda byte a byte. `app/folha/tests/test_lista_do_mensal.py:119-271`
- Trava existente da tela conferida. `app/folha/views.py:167,216`

**Apetite:** 41 linhas de produção e 279 de testes, total de 320 linhas de alteração. [nao verificado]

Conferência estática dos sete arquivos e `git diff --check` concluídos. Execução dos REDs, suíte, guarda e mutantes [nao verificado]. Certificação reservada ao Code e ao opus verificador. [nao verificado]

LEI-AKITA: origem=app/folha/models.py:213-245, testemunha=app/folha/export.py:881-1153, RED=app/folha/tests/test_lista_do_mensal.py:119,190, quem-mais-le=app/folha/views.py:362 e app/folha/management/commands/regerar_txt_dominio.py:121-133, juizes novos=0, padrao=Single Source of Truth.

## 27/12 16:10 · sessao 7184f4548c13 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · leitura · origem=Code

RESUMO: verde | proximo: passo 1, campo de autoria e escritores | onde: app/chamados/services/nota.py:75

## 1. O que mudou desde o contrato de 26/12

**Os 18 sítios escritores continuam 18.** Todos foram reencontrados, com suas referências atualizadas no pedido do passo 1 abaixo. A Resolver ganhou outra entrada para o mesmo escritor do fio. `app/chamados/views_resolver.py:411`, `app/chamados/services/fio.py:1118`

| Mudança | Situação nesta cópia |
|---|---|
| A1 — universo do titular | Já existe `chamados_do_colab`, excluindo os seis módulos internos. A janela deriva dele. `app/chamados/services/janela_colab.py:30-76` |
| A2 — contador | Já exclui internos, ainda exige `VIVOS` e aceita qualquer nota DP/RH. `app/chamados/services/pergunta_no_app.py:146-150` |
| A2 — gravação e push | Guardas incorporadas nas respostas, carimbos e notificações. `app/chamados/views.py:1146-1152,1233-1257`, `app/chamados/services/fio.py:1121-1133`, `app/chamados/services/acoes_chamado.py:357-369` |
| Lista — Resolver | Quatro portas administrativas, incluindo decisão que chama `processar_post_fio(estado_primeiro=True)`. `app/chamados/urls.py:31-34`, `app/chamados/views_resolver.py:393-415` |
| Lista — leitor novo | A gaveta administrativa lê mensagens da conversa. `app/chamados/services/resolver_caso.py:345-353` |
| Tabela pronta | `CasoResolverLavrado` e `AvisoResolver`, escritor e reconstrução próprios. Ainda sem leitor de tela da tabela. `app/chamados/models.py:5625,5695`, `app/chamados/services/lista_resolver_lavrada.py:188-217`, `app/chamados/management/commands/reconstruir_lista_resolver.py:25` |
| Gaveta de postos | Porta administrativa de equipe e escala, sem leitura de followups. `app/colaboradores/views.py:707-719`, `app/colaboradores/services/gaveta_posto.py:39,53` |

**Emenda de ordem:** o corte de 27/12 dispensa B de esperar a fatia 1 da velocidade. Espera somente a Lista. `app/docs/CORTES.md:2592`

### Censo atualizado das portas relevantes

| Porta ou leitor | Situação e referência atual |
|---|---|
| Meu Atendimento | Universo seguro, contagem própria por cartão. `app/chamados/views.py:686-689,732-733` |
| Arquivados | Universo seguro, complemento da lista antes de datas e limite de 50. `app/chamados/views_arquivar.py:198-221` |
| Detalhe local | Universo seguro, exige ticket nulo. `app/chamados/views.py:382-393` |
| Detalhe GLPI | Universo seguro para titular, mas tenta PK local antes do ticket e carrega followups do GLPI. `app/chamados/views.py:248-297` |
| Comentário GLPI | Guarda do titular presente. Formulário ainda envia PK local à rota por ticket. `app/chamados/views.py:301-334`, `app/templates/chamados/detalhe.html:127` |
| Lista parcial | Universo seguro. `app/chamados/views.py:338-363` |
| Anexo do espelho | Guarda do titular incorporada. `app/relatorios/views.py:1078,1098` |
| Responder pelo cartão | Universo seguro. `app/chamados/views.py:1146-1152` |
| Corrigir disputa | Guarda incorporada. `app/chamados/models.py:2718-2728` |
| Carimbo unitário/lote | Universo seguro, ainda carimba por chamado inteiro. `app/chamados/views.py:1233-1257` |
| API v2 POST | Universo seguro. `app/api/views.py:975-981` |
| API v2 GET | Nova fotografia compartilhada da janela, mas carimba todo universo acessível antes da serialização. `app/chamados/services/janela_colab.py:89-102`, `app/api/views.py:1004-1032,1113-1127` |
| API v2 resposta | Ainda sem `chamados_nao_lidos`. `app/api/views.py:1173-1176` |
| Cartão e navegador | Marcador por DP/RH sem autoria. `chamLidos` ainda guarda ID permanente e confirma antes do sucesso. `app/templates/chamados/partials/_card_atendimento.html:53-65`, `app/templates/chamados/meu_atendimento.html:164-177` |
| `/api/me/` | Ambos os kernels leem a mesma projeção. `app/api/views.py:323-327,368-383`, `app/api/views_core.py:309-313,354-367` |
| Painel do colaborador | Lê a projeção e conserva prioridade de perguntas. `app/colaboradores/views.py:1169-1170`, `app/templates/colaboradores/partials/painel_colaborador.html:195-196` |
| Badge administrativo | Continua pertencendo à fila administrativa. `app/core/context_processors.py:185-189`, `app/templates/base.html:173` |
| Avisos e cobrança | Perguntas de internos preservadas e cobrança segue seu regime. `app/docs/CORTES.md:2275-2276,1912` |

O dado x_3 registra 273 chamados fora da tela, dos quais 41 internos e 232 antigos ou arquivados. A quantidade atual e a autoria humana efetiva são [nao verificado].

## 2. App 34, iPhone, 35 e PWA

**Percurso que o servidor oferece:**

- App 35 recebe `painel → Chamados → /chamados/meu-atendimento/ → Arquivados`. `app/api/painel_do_app.py:50`, `app/templates/chamados/meu_atendimento.html:45`, `app/chamados/urls.py:18,40`
- Ponte autenticada `POST /api/webview/token/` com `next=/chamados/meu-atendimento/` → token de uso único → `/webview/entrar/` → sessão e redirecionamento. `app/api/urls.py:65`, `app/api/views.py:2997-3023`, `app/core/views.py:1241-1276`
- API v2 serve uma tela nativa. `app/api/urls.py:73`, `app/api/views.py:1034-1036`
- PWA já possui o caminho até Chamados. A view fornece apenas o número de perguntas ao dashboard V2. `app/core/views.py:253-273`, `app/templates/core/dashboard_colaborador_v2.html:74-83`

**Prova exclusiva do aparelho:** app 34 e iPhone efetivamente chamarem a ponte ou API v2, apresentarem as chaves antigas e possuírem navegação até a gaveta [nao verificado]. O repositório do app é externo. `app/docs/CORTES.md:1812,1906`

**Decisão pelo contrato:** manter `chamados_nao_lidos=0` nas chaves legadas de apresentação e `chamados_badge` de perguntas quando houver. Sem perguntas, badge legado nulo. O número verdadeiro vai pelo `painel` do 35, pela PWA e pela projeção comum. `app/chamados/services/pergunta_no_app.py:151-161`, `app/api/painel_do_app.py:49-50`

Existe identificador do Android 35+ no User-Agent das páginas. Sua presença nas requisições nativas de `/api/me/` é [nao verificado]. A supressão pode ser aplicada às chaves legadas em ambos os kernels, independentemente desse identificador. `app/core/utils.py:68-80`

O template antigo do dashboard ainda contém um leitor de `chamados_nao_lidos`. O corte preserva esse painel antigo. `app/templates/core/dashboard_colaborador.html:90-91`, `app/docs/CORTES.md:1907`

## 3. Divisão da construção

Quatro passos intermediários, cada um com seus RED e bateria verde, dentro de uma obra integrada com teto total de duas voltas. A migration e o número devem chegar no mesmo pouso, após todos os escritores classificados. `CLAUDE.md:150-177`, `app/docs/CORTES.md:2279`

| Passo | Entrega independente | Teto produto ± | Teto teste ± | [nao verificado]
|---|---|---:|---:|
| 1 | Campo, migration, 18 escritores e selo de autoria. `app/chamados/services/nota.py:75` | 120 | 360 |
| 2 | Detalhes local/GLPI, link correto, colisão ticket/PK, comentário e carimbo das mensagens entregues. `app/chamados/views.py:248-297,390-393` | 130 | 230 |
| 3 | Fotografia e carimbo por IDs no GET nativo e nas portas web. Retirar `chamLidos`, confirmar após sucesso e preservar mensagem concorrente. `app/api/views.py:1032,1113`, `app/chamados/views.py:1233-1257` | 160 | 270 |
| 4 | Predicado único, gaveta marcada, abas, número pós-carimbo, PWA, painel 35 e supressão legada. `app/chamados/services/pergunta_no_app.py:146`, `app/chamados/views_arquivar.py:207` | 200 | 350 |
| **Total** | | **610** | **1.210** |

Tetos propostos, contando inclusões e exclusões somadas. Cabimento efetivo [nao verificado].

No passo 4, destacar todo chamado elegível antes do filtro por data e do limite de 50. O histórico inclui também chamados correntes com notas DP legadas, sem duplicar os destacados. O predicado conta chamados distintos do universo A1, inclusive encerrados, com mensagem humana pós-pouso ainda não lida. `app/chamados/services/janela_colab.py:49-53`, `app/chamados/views_arquivar.py:207-221`, `app/chamados/services/pergunta_no_app.py:146-150`

Primeira exclusão de escopo se faltar apetite: habilitação do número nos clientes legados mediante prova de aparelho. O restante é aceite obrigatório do B. Bloqueio na segunda volta retorna ao Ronald. `app/docs/CORTES.md:2279-2281`, `CLAUDE.md:277-280`

## 4. Pedido integral do passo 1

PAPEL: construir  
OBRA: CHAMADOS-NAO-LIDO-FORA-DA-TELA, passo 1 de 4, volta 1 de 2  
APETITE: 1 passada, teto de 120 linhas de produção e 360 de teste, somando entradas e saídas. Estimativa [nao verificado].   [nao verificado]
BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa)

CASO-DE-ORIGEM: chamado comum antigo do grupo de 173 da sonda x_3, ID/dia/competência [nao verificado] → mensagem histórica conserva autoria indeterminada, nova resposta digitada recebe `pessoa` e texto automático recebe `sistema`. `app/docs/CORTES.md:2279`

ARQUIVOS: app/chamados/models.py, app/chamados/migrations/0064_origem_mensagem_dp.py (nova), app/chamados/services/nota.py, app/chamados/views.py, app/chamados/services/fio.py, app/chamados/services/acoes_chamado.py, app/colaboradores/views.py, app/chamados/views_arquivar.py, app/chamados/services/acoes_disputa.py, app/chamados/services/validacao.py, app/chamados/services/disputa_emissao.py, app/chamados/services/cobranca.py, app/chamados/views_cobrar.py, app/chamados/management/commands/arquivar_sem_dia_irrecuperavel.py, app/chamados/management/commands/arquivar_competencia_encerrada.py, app/chamados/tests/test_porta_nota_do_fio.py, app/chamados/tests/test_origem_mensagem_dp.py (novo).

leitores:

- Projeção dos dois kernels e painel do colaborador, cuja conta será alterada no passo 4. `app/chamados/services/pergunta_no_app.py:131-162`
- Gaveta, detalhes, cartões e API nativa. `app/chamados/views_arquivar.py:207`, `app/chamados/views.py:271,393,686`, `app/api/views.py:1113`
- Conversa administrativa da Resolver e SLA existente. `app/chamados/services/resolver_caso.py:345-353`, `app/chamados/tests/test_sla.py:158-166`
- Modelo e porta canônica de notas. `app/chamados/models.py:1887-1928`, `app/core/portas.py:244`

escritores:

- E1. Mensagem rápida — pessoa, antiga linha 1103 → `app/chamados/views.py:1091`
- E2. Resposta DP — pessoa, 1085 → `app/chamados/services/fio.py:1118`
- E3. Resposta livre — pessoa quando gestor, 304 → `app/chamados/services/acoes_chamado.py:351`
- E4. Benefício avaliado — pessoa se resposta digitada, sistema se texto automático, 2355 → `app/colaboradores/views.py:2360-2375`
- E5. Arquivamento — sistema, 49 → `app/chamados/views_arquivar.py:47-50`
- E6. Resgate — sistema, 100 → `app/chamados/views_arquivar.py:101`
- E7. Questionário reaberto — sistema, 1588 → `app/chamados/views.py:1576`
- E8. Exceção aprovada — sistema, 72 → `app/chamados/services/acoes_chamado.py:113`
- E9. Geofence autorizado — sistema, 229 → `app/chamados/services/acoes_chamado.py:274-276`
- E10. Geofence recusado — sistema, 286 → `app/chamados/services/acoes_chamado.py:331-333`
- E11. Horário corrigido — sistema, 449 → `app/chamados/services/acoes_disputa.py:458-461`
- E12. Resposta recusada — sistema, 1090 → `app/chamados/services/validacao.py:1092-1094`
- E13. Recobrança — sistema, 2021 → `app/chamados/services/disputa_emissao.py:2018-2021`
- E14. Cobrança — sistema, 185 → `app/chamados/services/cobranca.py:181-185`
- E15. Cobrança push — sistema, 63 → `app/chamados/views_cobrar.py:63-64`
- E16. Cobrança push em massa — sistema, 146 → `app/chamados/views_cobrar.py:146-147`
- E17. Arquivamento sem dia — sistema, 103 → `app/chamados/management/commands/arquivar_sem_dia_irrecuperavel.py:102-103`
- E18. Arquivamento competência — sistema, 299 → `app/chamados/management/commands/arquivar_competencia_encerrada.py:297-299`
- Escritor canônico único de todos esses sítios: `app/chamados/services/nota.py:75-111`

decisoes:

- V1. Acrescentar `origem_mensagem_dp`, nullable, choices `pessoa` e `sistema`. Migration 0064, dependente de `0063_lista_resolver`, sem preenchimento histórico. `app/chamados/models.py:1887-1917`, `app/chamados/migrations/0063_lista_resolver.py:1-8`
- V2. Exigir classificação explícita e válida para cada nova nota `dp_rh` na porta existente. Outros autores recebem NULL. `app/chamados/services/nota.py:75-101`
- V3. Classificar os 18 sítios conforme o censo. Motivo digitado interpolado em registro automático continua sistema. Resposta efetivamente digitada do benefício é pessoa. `app/colaboradores/views.py:2360-2375`
- V4. Conservar `autor_tipo`, `autor_user`, deduplicação, conteúdo e carimbos. Retorno de nota histórica deduplicada conserva NULL. `app/chamados/services/nota.py:91-109`, `app/chamados/models.py:1895-1917`
- V5. A autoridade da classificação é a porta de escrita. O wrapper de notas de sistema conserva sua assinatura. `app/chamados/models.py:1869-1880`
- V6. Acrescentar tripwire de classificação explícita ao selo existente, incluindo chamadas com autor dinâmico e escrita por `create(**campos)`. `app/chamados/tests/test_porta_nota_do_fio.py:24-77`
- V7. Campo e escritores entram nesta passada. A troca do predicado e a apresentação do número ficam no passo 4. `app/chamados/services/pergunta_no_app.py:146-161`

RED:

- R1. Migration sobre estoque com autores e carimbos mistos, todos preservados, novo campo NULL. Plantar preenchimento histórico como `pessoa`. `app/chamados/models.py:1895-1917`
- R2. Nova nota DP sem classificação ou com classificação inválida é recusada antes da gravação. Nota de colaborador ou sistema permanece NULL. Plantar valor padrão humano ou retirada da validação. `app/chamados/services/nota.py:75-101`
- R3. Exercitar E1–E18 pelas respectivas portas, conferindo a nota efetivamente persistida, com operador autenticado quando aplicável. Plantar em cada sítio a classificação oposta à exigida. Referências E1–E18 acima.
- R4. E3 nos dois perfis e E4 com resposta escrita, vazia e motivo automático. Plantar classificação pela existência de `autor_user` ou pelo texto preenchido. `app/chamados/services/acoes_chamado.py:351`, `app/colaboradores/views.py:2360-2375`
- R5. Resposta do fio pela porta administrativa existente e pela decisão da Resolver, ambas gravando `pessoa`. Plantar omissão da classificação no escritor compartilhado. `app/chamados/views_resolver.py:411`, `app/chamados/services/fio.py:1118`
- R6. Repetição de nota automática deduplicada conserva identidade e origem, inclusive nota legada NULL. Plantar atualização da origem da nota recuperada. `app/chamados/services/nota.py:91-109`
- R7. Selo acusa nova chamada DP sem classificação e escrita direta fora de nota.py. Plantar ambos os desvios. `app/chamados/tests/test_porta_nota_do_fio.py:24-77`

perguntas de lei: 0

PROIBIDO: arquivo fora de ARQUIVOS, outro escritor ou juiz, reescrita histórica, alteração da janela, contadores, poderes administrativos, push, motor, ponto/ ou folha/, import novo dentro de função, afrouxar/pular teste, rodar suíte ou navegador pelo construtor, criar `__pycache__`, usar `py_compile`, commit. `app/docs/CORTES.md:2276,2280`, `CLAUDE.md:22-32`, `.claude/skills/codex-e-agentes/SKILL.md:22-31`

ENTREGA: r.md com RESUMO na primeira linha, cada decisão e RED com arquivo:linha, motivo da queda na BASE, trecho literal antes/depois de cada defeito plantado e teste que o mata, contagem ± de produção e testes separada, lacunas verificadas. Sessão executa a volta intermediária, suíte inteira, mutantes, verificador Codex e opus final com APROVA-DIFF. `CLAUDE.md:150-177`, `.claude/skills/codex-e-agentes/SKILL.md:23-31`

LEI-AKITA: origem=app/chamados/services/nota.py:75, testemunha=FollowupChamado, RED=R1–R7, quem-mais-le=censo acima, juizes novos=0, padrao=Single Writer Principle. `app/docs/GLOSSARIO.md:12`

## 5. Selos vizinhos que precisam entrar na conferência

| Selo | Risco no passo 1 |
|---|---|
| `app/chamados/tests/test_e4b_c12_selo.py:23-36,121-155` | Exige nove sítios nominais e vigia migrations de estado. |
| `app/chamados/tests/e4b_c12_ast.py:18-29` | Identidade inclui linhas literais até 1865. Campo em 1887+ evita deslocá-las. Import anterior deslocaria todas. |
| `app/chamados/tests/e4b_c12_verificar.py:85-98,144-163` | Confere texto e ordinal das chamadas de fecho. Preservar ambos. |
| `app/core/tests/test_contract_escritores_estado.py:14-35,200-241` | Censo por campo. Regex atual não detecta `create(**campos)`. O tripwire específico da porta precisa cobrir essa escrita. |
| `app/chamados/tests/test_porta_nota_do_fio.py:44-77,115-136` | Sela a porta única. Quatro chamadas DP de teste precisam da origem explícita, conservando asserções de dedup. |
| `app/core/tests/test_selo_performance.py:351-369,406-417,512-554` | Tetos de consultas do placar, painel, modal e navbar. Classificação deve custar zero consulta adicional. |
| `app/chamados/tests/test_resolver_lista.py:395-425` | Custo constante para 1/50/51 casos e ausência de escrita no enriquecimento. |
| `app/chamados/tests/test_resolver_lista_autoridades.py:823-831,854-881,914-942` | Tetos por carga e leitura em memória. |
| `app/chamados/tests/test_contract_deus_objeto.py:18-27` | Veda novas funções de módulo em models.py. |
| `app/core/tests/test_contract_portas.py:20-51` | Confere inventário de portas. Nenhuma nova necessária. |
| `app/chamados/tests/test_pergunta_chegou_e_viu.py:484-503` | Censo nominal da projeção de chegada/exibição. Preservar suas portas. |

**Selos dos passos posteriores:** `test_chamado_interno_fatia2.py:149-169,197` exige hoje carimbar antigos e arquivados no GET. Essa expectativa será emendada pelo B, preservando a exclusão dos seis internos. `test_chamado_interno_colab.py:380-392` exige duas consultas da janela. Ambos em `app/chamados/tests/`.

Também adaptar, no passo 4, fixtures que pressupõem que todo `dp_rh` conta. `app/chamados/tests/test_e3_app_orm.py:66`, `app/chamados/tests/test_meu_atendimento_caracterizacao.py:87`, `app/core/tests/test_dashboard_badge.py:90`, `app/colaboradores/tests/test_ui_painel_mostra_o_app_orm.py:162,184`

## 6. Lei

**Zero perguntas de lei.** O B resolve autoria, alcance e leitura. A emenda da bolinha preserva fonte única e prioridade das perguntas. O corte da tabela pronta resolve a ordem. `app/docs/CORTES.md:2279,2287-2293,2592`

A migration, a divisão em passos e a supressão de apresentação são decisões técnicas. `CLAUDE.md:203-208`, `.claude/skills/paradas-e-avais/SKILL.md:40-48`

Leitura concluída sem alteração de arquivos. Suíte, produção, aparelhos e confirmação independente do hash da cópia arquivada [nao verificado]. [nao verificado]

## 27/12 16:08 · sessao 691111cc4edb · - · - · origem=Ronald (tmux)

- `app/chamados/tests/test_e4b_c12_selo.py:23-36` exige todos os sítios e nove entradas nominais. `app/chamados/tests/e4b_c12_ast.py:18-29` inclui linhas literais até 1865. Import ou edição anterior desloca a identidade. Acrescentar o campo em `models.py:1887` evita esse deslocamento. A migration exclusivamente `AddField` nullable preserva o selo de migrations de estado em `test_e4b_c12_selo.py:121-155`.
- `app/core/tests/test_contract_escritores_estado.py:14-35,200-241` exige dono declarado dos campos enumerados. Seu regex não detecta `create(**campos)`. Declarar a nova autoria exige prova própria dessa forma de escrita, sem cadastrar os chamadores como escritores.
- `app/chamados/tests/test_porta_nota_do_fio.py:24-77` já vigia escritor único e declaração explícita de `tipo`. Lugar natural para o RED da autoria. As quatro chamadas DP em `:115,125,127,135` exigem atualização explícita, preservando deduplicação.
- `app/core/tests/test_selo_performance.py:351-369,406-417,512-554` mede consultas do painel, placar, modal e navbar. Tetos atuais 54, 36 e 92 em `:145,118,153`. Classificação na escrita existente deve acrescentar zero consultas.
- `app/chamados/tests/test_resolver_lista.py:395-425` exige custo constante para 1/50/51 casos, uma consulta dos donos e ausência de escrita. `test_resolver_lista_autoridades.py:823-831,854-881,914-928,940-942` prende consultas da Lista.
- `app/chamados/tests/test_chamado_interno_colab.py:380-392` exige duas consultas da janela. `test_chamado_interno_fatia2.py:149-169,197` prende carimbos e contadores antigos. Nos próximos passos, atualizar o comportamento deliberadamente emendado pelo B, preservando a cobertura de sigilo.
- `app/chamados/tests/test_contract_deus_objeto.py:18-27` proíbe nova função de módulo em `models.py`. `app/core/tests/test_contract_portas.py:20-22,32-51` vigia o censo das portas.
- `app/chamados/tests/test_pergunta_chegou_e_viu.py:484-503` vigia nominalmente leitores e escritores da tabela do aparelho e portas de chegada/exibição.

Execução dos testes [nao verificado]. [nao verificado]

## 27/12 16:08 · sessao 8458f4951cb6 · - · - · origem=Ronald (tmux)

- A1/A2 já integradas. Universo seguro `app/chamados/services/janela_colab.py:49-53`, lista `:56-76`. Contador ainda exige `VIVOS`, `app/chamados/services/pergunta_no_app.py:146-150`.
- Fotografia nova compartilhada pelo GET em `app/chamados/services/janela_colab.py:89-102`, porém carimbo global ao titular permanece em `app/api/views.py:1032`, antes da serialização `:1113-1127`. Resposta ainda sem número `:1173-1176`.
- Gaveta segura ainda exclui lista corrente e corta por datas e 50 `app/chamados/views_arquivar.py:207-221`. Link local fixo `app/templates/chamados/partials/_meus_arquivados.html:29`. Risco de colisão ticket/PK local provado `app/chamados/views.py:252-262`, carregamento exclusivo dos followups GLPI `:271-274`, detalhe local exige ticket nulo `:390-393`.
- Portas de carimbo unitário/lote seguras, ainda por chamado `app/chamados/views.py:1233-1257`. `chamLidos` ainda autoridade local `app/templates/chamados/meu_atendimento.html:164-177`.
- Resolver trouxe portas administrativas `app/chamados/urls.py:31-34`, guarda `app/chamados/views_resolver.py:40-43`, lista `:242`, gaveta `:304`, escrita encaminhada ao fio `:393-415`. Novo leitor administrativo de followups `app/chamados/services/resolver_caso.py:345,349,353`. Tabela `app/chamados/models.py:5625,5695`, escrita própria `app/chamados/services/lista_resolver_lavrada.py:188-204`, sem conexão com contagem do colaborador.
- Gaveta de postos `app/colaboradores/views.py:707-719`, consulta equipe, escala e semana `app/colaboradores/services/gaveta_posto.py:39,53`.
- Ponte autenticada comprovada `app/api/views.py:2997-3023`, consumo com TTL/login/redirect `app/core/views.py:1241-1276`; acionamento e percurso efetivo em app34/iPhone [nao verificado].
- Lei reindexada `app/docs/CORTES.md:1899,1905-1912`; emenda A2 bolinha única `:2287-2293`; emenda mais recente dispensa esperar fatia 1 de velocidade para B, espera apenas Lista `:2592`.

## 27/12 16:08 · sessao 12a46a36616a · HE-GAVETA-CABECALHO-LEGIVEL · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO, mutante e suite | onde: app/templates/chamados/partials/_he_da_central.html:9

- **D-1:** quebra de linha habilitada no título “Dias sem decisão”, localmente. `app/templates/chamados/partials/_he_da_central.html:9`
- **D-2:** textos, ordem, números, links e `data-fixed` preservados. `app/templates/chamados/partials/_he_da_central.html:7-22`

**RED esperado:** na BASE, `white-space: nowrap` impede a quebra. A sonda mede a largura de cada linha dos quatro títulos na gaveta de 500 px e verifica a ausência de rolagem horizontal. `app/static/css/hasner-ponto.css:419-428`, `app/chamados/tests/test_atalho_he_na_central.py:605-621`

**Mutante a plantar** (`app/templates/chamados/partials/_he_da_central.html:9`)

Antes:
```html
<th data-fixed class="text-center" style="white-space:normal;">Dias sem decisão</th>
```

Depois:
```html
<th data-fixed class="text-center">Dias sem decisão</th>
```

**Diff dentro do teto**

- Produto: +1 −1 = **2 linhas**.
- Teste: +15 −1 = **16 linhas**. [nao verificado]

**[nao verificado]:** resultado visual a 500 px, execução do RED, morte do mutante e suite. `app/chamados/tests/test_atalho_he_na_central.py:634-641`

LEI-AKITA: origem=app/templates/chamados/partials/_he_da_central.html:9, testemunha=app/static/css/hasner-ponto.css:419-428, RED=app/chamados/tests/test_atalho_he_na_central.py:579, quem-mais-le=app/chamados/views.py:869, juizes novos=0, padrao=Architectural Invariants + Fitness Functions (app/docs/GLOSSARIO.md:14).

## 27/12 16:07 · sessao bad573098196 · - · - · origem=Ronald (tmux)

**18 escritores confirmados na árvore, sem novos sítios de gravação DP/RH encontrados.**

| Escritor | Origem | Referência atual |
|---|---|---|
| Mensagem rápida | Pessoa | app/chamados/views.py:1091 |
| Resposta DP | Pessoa | app/chamados/services/fio.py:1118 |
| Resposta livre | Pessoa se gestor | app/chamados/services/acoes_chamado.py:351 |
| Benefício | Pessoa se resposta digitada | app/colaboradores/views.py:2360-2375 |
| Arquivamento | Sistema | app/chamados/views_arquivar.py:47-50 |
| Resgate | Sistema | app/chamados/views_arquivar.py:101 |
| Questionário reaberto | Sistema | app/chamados/views.py:1576 |
| Exceção aprovada | Sistema | app/chamados/services/acoes_chamado.py:113 |
| Geofence autorizado | Sistema | app/chamados/services/acoes_chamado.py:274-276 |
| Geofence recusado | Sistema | app/chamados/services/acoes_chamado.py:331-333 |
| Horário corrigido | Sistema | app/chamados/services/acoes_disputa.py:458-461 |
| Resposta recusada | Sistema | app/chamados/services/validacao.py:1092-1094 |
| Recobrança | Sistema | app/chamados/services/disputa_emissao.py:2018-2021 |
| Cobrança | Sistema | app/chamados/services/cobranca.py:181-185 |
| Cobrança push | Sistema | app/chamados/views_cobrar.py:63-64 |
| Cobrança push massa | Sistema | app/chamados/views_cobrar.py:146-147 |
| Arquivo sem dia | Sistema | app/chamados/management/commands/arquivar_sem_dia_irrecuperavel.py:102-103 |
| Arquivo competência | Sistema | app/chamados/management/commands/arquivar_competencia_encerrada.py:297-299 |

- Porta de escrita única `nota.anexar_ocorrencia`, `app/chamados/services/nota.py:75-111`, declarada em `app/core/portas.py:244`.
- Próxima migration `0064_origem_mensagem_dp.py`, dependente de `0063_lista_resolver`, campo no modelo de `app/chamados/models.py:1887-1928`.
- RED da migration: legado permanece NULL, carimbos intactos. Plantar preenchimento histórico.
- RED da porta: DP/RH exige origem válida explícita. Plantar valor padrão humano ou inferência pela assinatura/texto. Conferir gravação pelas 18 portas, ambos os ramos de benefício e de resposta livre.
- Preservar deduplicação automática mesmo quando há autor DP. `app/chamados/services/nota.py:91-109`.
- Vizinho `test_porta_nota_do_fio.py:44-77` sela a porta e a declaração de tipo. Chamadas diretas de teste em :115, :125-128 e :135-136 precisam da classificação explícita, preservadas as asserções de deduplicação. [nao verificado]
- A mistura de workers durante pouso já está documentada em `app/chamados/services/nota.py:68-72`; o número deve entrar após todos os escritores classificados.

Execução dos testes e verificação independente de produção [nao verificado]. Nenhum arquivo alterado. [nao verificado]

## 27/12 16:00 · sessao 316130661397 · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED e mutantes | onde: app/folha/views_gestao.py:51

- D-1. Dicionário inicial preserva a ordem aberto, página, pessoa. `app/folha/views_gestao.py:51-56`
- D-2. `esta_aberto` concentra a comparação e alimenta os dois leitores. `app/folha/views_gestao.py:72-74`
- D-3. Diff restrito aos dois trechos autorizados. `app/folha/views_gestao.py:51-74`

**Medição estática**

- Expressões do contrato: 1 linha acusada na BASE, 0 na cópia alterada. `app/chamados/tests/test_contract_status_literal.py:41-42`
- Ocorrências de `.update(`: 2 → 0. `app/folha/views_gestao.py:51-74`
- Diff: 4 entradas + 5 saídas = 9 linhas de produto, 0 de teste. `app/folha/views_gestao.py:51-74`

**Mutantes para o Code**

- Endereço perde o aberto: trocar `estado = {'aberto': aberto} if aberto else {}` por `estado = {}`. `app/folha/views_gestao.py:51`
- Nenhum motivo abre: trocar `esta_aberto = m['chave'] == aberto` por `esta_aberto = False`. `app/folha/views_gestao.py:72`
- Contrato volta ao vermelho: restaurar a leitura `m.get('aberto')` na condição de `destino`. `app/folha/views_gestao.py:74`

Suíte, execução dos mutantes e comportamento em tela: [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/folha/views_gestao.py:51-74, testemunha=app/chamados/tests/test_contract_status_literal.py:41-42, RED=app/chamados/tests/test_contract_status_literal.py:50, quem-mais-le=app/templates/folha/_gestao_lista.html:17-24 e app/folha/tests/test_gestao_folha.py:593-641, juizes novos=0, padrao=Single Source of Truth.

## 27/12 15:57 · sessao 66f4b087d42c · CENTRAL-DE-ACAO-LISTA-F3 · leitura · origem=Code

RESUMO: achado | proximo: guardar a copia e encerrar a volta | onde: app/chamados/tests/e4b_c12_ast.py:21  
DECISAO: encerrar | mesma classe: sim | lei: ENTRADA-DE-OBRA item (5), CLAUDE.md:278-281

## 1. Mesma classe

**Sim.**

- x_3, bloqueio 2: «O produtor classifica o conjunto como ato 11.» (app/chamados/services/validacao.py:165-180)
- x_4, bloqueio 1: «Ambas sobrevivem ao filtro novo e RESPOSTA determina o aviso 11.» (app/chamados/models.py:3913-3929,5381-5385)

Mudou a origem das linhas de RESPOSTA. Permaneceu o defeito na escolha do número do ato. A execução da reprodução está [nao verificado].

## 2. O que efetivamente bloqueia

O número do ato identifica a ocorrência. O 11 significa responder pergunta e o 12, decidir pergunta. (app/chamados/models.py:5758-5759)

Quem o lê:

- A restrição do banco exige número entre 1 e 41. (app/chamados/models.py:5832)
- A cerca E4B exige número presente. (app/chamados/services/foto_e4b.py:324-337)
- Os testes conferem qual ato produziu o aviso. (app/chamados/tests/test_avisos_resolver_chamados.py:43)

O consumidor determina o alcance pelo escopo, pelos identificadores e pelo dia. A troca isolada de 11 por 12 conserva o alcance e o conteúdo publicado na tabela. (app/chamados/services/lista_resolver_lavrada.py:394-447,513-518)

| Achado | Bloqueia? | Fundamento |
|---|---|---|
| 11 no lugar de 12 | Sim, pela entrega literal de D-2 | A classificação pedida permanece incompleta. Sem efeito na projeção pela troca isolada. app/chamados/models.py:5381-5385 |
| Rastro com exceção bruta | Sim | Regressão criada pela volta. app/chamados/services/lista_resolver_lavrada.py:378-391 e app/core/observ.py:82 |
| Contrato e4b_c12 vermelho | Sim | Regressão do bloco 2 e portão obrigatório vermelho. app/chamados/tests/e4b_c12_ast.py:21-31 |
| R11 vermelho | Sim | Prova obrigatória impossível de satisfazer com a montagem atual. app/chamados/tests/test_avisos_resolver_chamados.py:202-211 |

O PRINCIPIO determina que regressões e entregas obrigatórias incompletas bloqueiam. A suíte verde continua obrigatória. (CLAUDE.md:166-176) [nao verificado]

**Sobre o rastro:** `_causa_tecnica` já extrai classe, SQLSTATE e local. O `exc_info=True` recupera a exceção bruta em tratamento, inclusive seu encadeamento. A cura deve conservar o registro e usar somente a causa sanitizada, dispensando o traceback bruto. (app/chamados/services/lista_resolver_lavrada.py:350-359,378-391; app/core/observ.py:73-83)

Vazamento efetivo em registros de produção [nao verificado].

## 3. Causa exata do e4b_c12

O contrato inclui o número de linha na identidade dos nove sítios nominais da cadeia de escrita. (app/chamados/tests/e4b_c12_ast.py:19-31,222-225)

O bloco dos três auxiliares `avisar_*`, iniciado em **app/chamados/models.py:30**, ocupa 25 linhas antes dos sítios. A emissão introduzida em **app/chamados/models.py:365** acrescenta mais uma linha aos sítios seguintes.

| Linha nominal | Linha atual | Deslocamento |
|---:|---:|---:|
| 231 | 256 | +25 |
| 337 | 362 | +25 |
| 502 | 528 | +26 |
| 709 | 735 | +26 |
| 881 | 907 | +26 |
| 901 | 927 | +26 |
| 1547 | 1573 | +26 |
| 1845 | 1871 | +26 |
| 1865 | 1891 | +26 |

Fonte das linhas nominais: app/chamados/tests/e4b_c12_ast.py:21-31. Linhas atuais: app/chamados/models.py, conforme a tabela.

O AST deixa de reconhecer os sítios como integrantes do corpo nominal. O verificador apresenta as violações restantes como escritores novos. (app/chamados/tests/e4b_c12_verificar.py:144-162; app/chamados/tests/test_e4b_c12_selo.py:22-32)

**Menor cura estrutural limpa no produto:**

- Deslocar os auxiliares de models.py:30-54 para depois de `ChamadoColaborador`, antes de models.py:1913.
- Compensar a linha adicional do aviso em models.py:365 retirando a linha vazia em models.py:389.

Isso restaura as nove posições, preservando os auxiliares e a emissão. São aproximadamente 51 linhas de diff, contando retiradas e inclusões. Mesmo uma recomposição apenas por retiradas exigiria 26 linhas. Curva verde após a alteração [nao verificado]. [nao verificado]

## 4. Causa exata do R11

**O teste exige uma mudança que a regra da Resolver não produz naquele cenário.** [nao verificado]

A montagem cria uma pergunta de conversa, com `conversa=True`. (app/chamados/tests/test_avisos_resolver_chamados.py:186-193,202-205; app/chamados/models.py:3486)

Dois leitores excluem expressamente conversas:

- A seleção da última resposta, em app/chamados/services/resolver.py:204-235.
- A seleção da pergunta exibida, em app/chamados/juizes.py:2702-2715.

O vermelho fornecido chega ao `assertNotEqual` da linha 53. Portanto, já passaram as cobranças de emissão do aviso, dono, confirmação e igualdade com a fonte viva. (app/chamados/tests/test_avisos_resolver_chamados.py:42-53)

Em relação a `428a8af3`, o contexto do patch x_6 demonstra que `mudou=True` já existia antes da volta. A comparação integral com aquele commit está [nao verificado], pois a cópia não contém o repositório Git.

**Correção que mantém a cobrança:**

- Na conversa, conservar a resposta e a correção pela porta real, exigir o ato 11, sua confirmação e igualdade com a fonte viva. (app/chamados/tests/test_avisos_resolver_chamados.py:42-53,202-211)
- Cobrar `mudou=True` na resposta e correção de pergunta de fato, com instantes distintos, verificando a referência e a data da resposta na tabela. Já existe uma montagem próxima em app/chamados/tests/test_avisos_resolver_chamados.py:213-223.

Assim permanece a exigência de que retirar o aviso derrube a prova. (app/docs/CORTES.md:2479)

## 5. Decisão pela lei viva

**IMPACTO.** A obra autorizada alcança 556 colaboradores, zero minutos e nenhuma competência. A ENTRADA-DE-OBRA item (2) registra esse impacto e não barra esta fatia de produto. (app/docs/CORTES.md:2474,2483)

Nesta cópia, nenhum colaborador está afetado em produção, conforme a premissa fornecida. Incidência potencial dos defeitos [nao verificado].

O Ronald concedeu uma volta adicional para cada bloco, conforme x_1, item 4. O pedido x_5 limita expressamente esta construção a uma passada e proíbe outra volta.

- Produto: 46 de 70. Restam 24 linhas.
- Testes: 170 de 190. Restam 20 linhas. [nao verificado]

Contagens fornecidas pelos anexos x_5 e x_6. Conferência independente [nao verificado].

**Um novo despacho seria uma nova volta.** A anterior já foi entregue e recebeu a segunda leitura. O saldo de linhas não repõe o número de voltas autorizado.

Além disso, a recomposição das posições do e4b_c12 já excede, sozinha, as 24 linhas restantes. (app/chamados/models.py:30-54,365)

A PARADA 3 permite reduzir ao que cabe ou encerrar. MENOS-E-MAIS veda introduzir complexidade para contornar o problema. (CLAUDE.md:179-183,231-235,278-281)

**Saída pelo item (3):**

- Guardar a cópia e registrar os quatro achados.
- Manter a Resolver pela leitura viva existente. (app/chamados/services/resolver.py:170-176)
- Registrar as pendências em aviso técnico simples. (CLAUDE.md:270-272)
- Manter vedado o pouso e a passagem ao bloco seguinte enquanto faltar a entrega obrigatória. (CLAUDE.md:166-176) [nao verificado]

Há ainda o vermelho R4 informado na pista, distinto dos quatro examinados. Sua causa exata permanece [nao verificado]. (app/chamados/tests/test_avisos_resolver_chamados.py:117-125)

## 6. Pedido do construtor

Encerrado pelo teto. Nenhum novo despacho de construção. (CLAUDE.md:278-281)

## 27/12 15:57 · sessao af8c6f8bab51 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e conferir os ciclos restantes | onde: app/escala/services/cadastro_tipo.py:396

Construção entregue nos cinco arquivos autorizados, dentro dos dois tetos. Certificação [nao verificado].

## Decisões

- **V-1.** Conferência única da geradora da célula, antes da prévia e após as travas na confirmação. Célula sem geradora permanece admitida. `app/escala/escopo.py:35`, `app/escala/views_plano_folgas.py:166,237`. Teste: R-1.
- **V-2.** As quatro portas conferem o alcance antes de adquirir as travas e reconferem depois. `app/escala/views.py:496,683,766`, `app/escala/views_wizard.py:133`. Teste: R-2.
- **V-3.** Aplicado `no_key=True` às travas desta fatia sobre tipos e calendários. `app/escala/views.py:497,684,768,769`, `app/escala/views_wizard.py:137,146`. Teste: R-3.
- **V-4.** Células, folgas de todas as datas, feriados e blocos dos ciclos alimentados em lote. Sobram zero consultas de feriado por dia e até uma consulta de defeito por vínculo 6x1 sem folga semanal definida. `app/escala/views_plano_folgas.py:88-112,125`, `app/escala/models.py:1508-1517`. Testes: R-4 e R-5.
- **V-5.** Os perfis amplos conservam os ramos de autorização existentes. Igualdade em execução pendente. `app/escala/escopo.py:13-20`, `app/escala/tests/test_escopo_do_supervisor.py:376`.

## Ordem das travas

- A edição do calendário toma calendário → postos → empresa → pessoas → vínculos. A troca individual toma empresa → pessoa → vínculo → FK do calendário. A compatibilidade de `no_key=True` com a trava da FK elimina a incompatibilidade que originou B5 nessa ordem. `app/escala/views.py:684-690`, `app/escala/escopo.py:40-56`, `app/colaboradores/services/vinculo.py:507-526`.
- **Sobra ciclo possível em `salvar_tipo`.** A trava integral do tipo antecede a regeneração, que pode esperar a empresa. `executar_vinculo` pode deter a empresa durante a regeneração e esperar a FK do tipo no commit. `app/escala/services/cadastro_tipo.py:396,438,461`, `app/colaboradores/services/vinculo.py:324,365-373`, `app/ponto/portas/celula.py:293-301`.
- Há também inversão possível entre vínculo e empresa no executor: o vínculo pode ser atualizado antes de a regeneração solicitar a trava de entrega. `app/colaboradores/services/vinculo.py:319,365,739`, `app/escala/escopo.py:51-56`.

Reprodução desses ciclos residuais [nao verificado].

## RED preparado

| RED | Teste | Motivo previsto da queda na BASE | [nao verificado]
|---|---|---|
| R-1 | `app/escala/tests/test_escopo_do_supervisor.py:243` | A prévia pode ler a célula gerada pelo vínculo oculto e responder 200. |
| R-2 | `app/escala/tests/test_escopo_do_supervisor.py:557` | A recusa depende da liberação da linha travada. |
| R-3 | `app/escala/tests/test_escopo_do_supervisor.py:574` | A trava integral do calendário conflita com a FK da troca concorrente. |
| R-4 | `app/escala/tests/test_escopo_do_supervisor.py:395` | As consultas de células e folgas crescem com as cinco pessoas adicionais. |
| R-5 | `app/escala/tests/test_escopo_do_supervisor.py:436` | A BASE responde mediante consultas individuais. A asserção de alimentação falha. O mutante de janela mensal altera a paridade junto à fronteira do mês. |

Execução dos REDs e confirmação dos motivos [nao verificado].

## Mutantes a plantar

**M-1 — apagar a conferência da célula.** R-1, `app/escala/escopo.py:35-37`.

Antes:

```python
def celulas_fora_do_escopo(user, ec, datas):
    return CelulaDia.objects.filter(colaborador_id=ec.colaborador_id, data__in=datas,
        escala_geradora__isnull=False).exclude(escala_geradora__in=vinculos_visiveis(user, EscalaColaborador.objects.all())).exists()
```

Depois:

```python
def celulas_fora_do_escopo(user, ec, datas):
    return False
```

**M-2 — conferir somente na prévia.** R-1, `app/escala/views_plano_folgas.py:166,237`.

Antes:

```python
if recortado_por_posto(request.user) and celulas_fora_do_escopo(request.user, ec, [d]):
```

Depois:

```python
if not recebido and recortado_por_posto(request.user) and celulas_fora_do_escopo(request.user, ec, [d]):
```

Antes:

```python
if limitado and any(celulas_fora_do_escopo(request.user, vinculos[ec_id], datas) for ec_id, datas in por_ec.items()):
```

Depois:

```python
if not recebido and limitado and any(celulas_fora_do_escopo(request.user, vinculos[ec_id], datas) for ec_id, datas in por_ec.items()):
```

**M-3 — travar antes de conferir.** R-2, `app/escala/views.py:496-497`.

Antes:

```python
get_object_or_404(catalogo_visivel(request.user, tipos, 'tipo_escala_id', exclusivo=True), pk=tid)
tipos = tipos.select_for_update(no_key=True)
```

Depois:

```python
tipos = tipos.select_for_update(no_key=True)
```

A conferência posterior permanece. Aplicar a mesma retirada das conferências antecipadas nas demais portas de V-2.

**M-4 — restaurar trava integral do calendário.** R-3, `app/escala/views.py:684`.

Antes:

```python
cals = cals.select_for_update(no_key=True)
```

Depois:

```python
cals = cals.select_for_update()
```

**M-5 — retirar alimentação de células.** R-4, `app/escala/views_plano_folgas.py:112`.

Antes:

```python
prev = ec.eh_dia_trabalho(d, celulas=celulas, folgas=folgas, feriados=datas_feriado) if te else None
```

Depois:

```python
prev = ec.eh_dia_trabalho(d, folgas=folgas, feriados=datas_feriado) if te else None
```

**M-6 — retirar alimentação de folgas.** R-4, na mesma linha de M-5.

Depois:

```python
prev = ec.eh_dia_trabalho(d, celulas=celulas, feriados=datas_feriado) if te else None
```

**M-7 — carregar somente folgas do mês.** R-5, `app/escala/views_plano_folgas.py:91`.

Antes:

```python
folgas = folgas_do_periodo([e.pk for e in ecs], datetime.date.min, datetime.date.max)
```

Depois:

```python
folgas = folgas_do_periodo([e.pk for e in ecs], dias[0], dias[-1])
```

Mutantes executados [nao verificado].

## Apetite

| Categoria | Entram | Saem | Total | Teto |
|---|---:|---:|---:|---:|
| Produção | 34 | 11 | **45** | 45 |
| Testes | 157 | 4 | **161** | 170 | [nao verificado]

Conferência estática por AST e `git diff --check` concluída nos cinco arquivos. Suíte, navegador, REDs, mutantes, consultas medidas e igualdade de produção [nao verificado]. [nao verificado]

LEI-AKITA: juizes novos=0 | padrao=Single Source of Truth | `app/escala/escopo.py:13,23,35`

## 27/12 15:51 · sessao d088e0c80455 · CENTRAL-DE-ACAO-LISTA-F2 · construtor · origem=Code

RESUMO: achado | proximo: sessão executar suíte com quatro processos e mutantes | onde: app/chamados/services/lista_resolver_lavrada.py:28

**Decisões aplicadas** [nao verificado]

- D-1. Lista literal com os 25 campos do modelo, na mesma ordem, compartilhada pela comparação e pela gravação. Novo teste de cobertura. (app/chamados/services/lista_resolver_lavrada.py:28,151,189; app/chamados/tests/test_lista_resolver_lavrada.py:92)
- D-2. Cabeçalho de bolha acrescentado à docstring existente. (app/chamados/services/lista_resolver_lavrada.py:6)
- D-3. CLASSIFICAR registra o dia civil local de `agora`, usado na consulta de HE pendente. (app/core/tests/test_medida_turno_do_par.py:345; app/chamados/services/lista_resolver_lavrada.py:85)
- D-4. Auxiliar único com `os.fork`, prazo monotônico, `SIGKILL` e cobrança do código de saída. Preservadas as provas de fotografia, trava e cache. (app/chamados/tests/test_reconstruir_lista_resolver.py:221,278,285,319)
- D-5. As três ocorrências acusadas usam operações de dicionário equivalentes, preservando `aberto`. (app/folha/views_gestao.py:53,74,75)

**Mutantes a plantar pela sessão**

1. Retirar um campo da lista (app/chamados/services/lista_resolver_lavrada.py:33).

   Antes:
   ```python
       'frase_ausencia_id', 'versao_lista', 'lista_lavrada_em',
   ```

   Depois:
   ```python
       'versao_lista', 'lista_lavrada_em',
   ```

   Teste: `test_campos_gravados_cobrem_modelo` (app/chamados/tests/test_lista_resolver_lavrada.py:92).

2. Filho sair com zero mesmo após erro (app/chamados/tests/test_reconstruir_lista_resolver.py:230).

   Antes:
   ```python
                os._exit(codigo)
   ```

   Depois:
   ```python
                os._exit(0)
   ```

   Teste: `test_processo_filho_com_erro_e_vermelho` (app/chamados/tests/test_reconstruir_lista_resolver.py:245).

3. Endereço perder o parâmetro `aberto` (app/folha/views_gestao.py:53).

   Antes:
   ```python
        estado.update(aberto=aberto)
   ```

   Depois:
   ```python
        estado.update()
   ```

   Teste: `test_R8_filtros_cumulativos_e_limpar` (app/folha/tests/test_gestao_folha.py:593,635).

**Contagem do diff**

| Arquivo | Entram | Saem |
|---|---:|---:|
| lista_resolver_lavrada.py:28 | 14 | 6 |
| views_gestao.py:53 | 3 | 3 |
| **Produto** | **17** | **9** |
| test_lista_resolver_lavrada.py:92 | 5 | 0 |
| test_reconstruir_lista_resolver.py:221 | 35 | 19 |
| test_medida_turno_do_par.py:345 | 1 | 0 |
| **Teste** | **41** | **19** | [nao verificado]

Produto: **26/45**. Teste: **60/60**. [nao verificado]

Os cinco arquivos passaram pela análise estática de sintaxe. A ordem dos 25 campos foi conferida contra a declaração do modelo (app/chamados/models.py:5625). Suíte paralela, motivo dos REDs, execução dos mutantes e equivalência em execução [não verificado].

LEI-AKITA: origem=app/chamados/services/lista_resolver_lavrada.py:28 e app/folha/views_gestao.py:53, testemunha=app/chamados/models.py:5625, RED=x_1 e mutantes descritos [não verificado], quem-mais-le=app/chamados/services/lista_resolver_lavrada.py:151,189 e app/templates/folha/_gestao_lista.html:17, juizes novos=0, padrao=Single Source of Truth.

## 27/12 15:50 · sessao 693a7b3f98e9 · CENTRAL-DE-ACAO-LISTA-F3 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | commit 609c3a2b9800cf54bf04f453a7bb2ee7fca35b4f | proximo: devolver D-2 e D-4 | onde: app/chamados/models.py:5383

## BLOQUEIOS

1. **D-2 — O carimbo de validação ainda pode emitir ato 11. Mesma classe do bloqueio 2 anterior.**
   - Reprodução pela porta `resolver_perguntas_por_chamado_resolvido`, com pergunta legada contendo texto sem instante. Já existe essa montagem em `app/chamados/tests/test_materializar_carimba_respondida.py:62-79`.
   - A porta pede `resposta='validar'`, mas produz RESPOSTA e VALIDACAO com `MOTIVO_DO_CARIMBO`. Ambas sobrevivem ao filtro novo e RESPOSTA determina o aviso 11. `app/chamados/services/disputa_emissao.py:2358-2359`, `app/chamados/models.py:3913-3929,5381-5385`.
   - RED necessário: ampliar o teste existente para exigir aviso 12 e ausência do 11. Falharia na BASE e nesta volta pela mesma classificação. Execução [nao verificado]. [nao verificado]

2. **D-4 — A correção expõe o conteúdo bruto da exceção. Regressão da volta, distinta dos três bloqueios anteriores.**
   - `_causa_tecnica` elimina deliberadamente mensagens do driver que podem conter a linha inteira. O novo posicionamento do registro entrega a exceção original ao `exc_info=True`, contornando essa filtragem. `app/chamados/services/lista_resolver_lavrada.py:350-391`, `app/core/observ.py:73-82`.
   - Reprodução pelo escritor de produção `emitir_aviso_resolver`, passando colaborador, dia e `tipo_ato=42`. A restrição rejeita o INSERT e o traceback pode expor os campos da linha rejeitada nos registros persistentes. `app/chamados/models.py:5789-5835`, `app/config/settings/saas.py:128-151,183`.
   - RED necessário: ampliar R-8 para cobrar SQLSTATE, origem correta, ausência dos valores pessoais e da exceção exterior no texto formatado. O teste atual verifica apenas a exceção principal e a causa técnica. `app/chamados/tests/test_avisos_resolver.py:95-112`. Execução [nao verificado].

## FILA

- **B2** — A fotografia consolidada pode atribuir ao lote alterações de avisos antigos feitas pelo consumidor concorrente. O resultado alimenta o relato, sem nova aplicação da cerca. `app/chamados/management/commands/backfill_fio_morto_e4b.py:578-580`, `app/chamados/services/lista_resolver_lavrada.py:455-469,514-518`.
- **B2** — Cobrir captura com conflito, savepoint desfeito, aviso de falha e dois colaboradores no comando real. `app/chamados/tests/test_avisos_resolver_chamados.py:337-407`.
- **B2** — Ampliar os testes de devolução com acervo, validação de duas perguntas antigas e rollback da retratação. `app/chamados/tests/test_avisos_resolver_chamados.py:225-307`.
- **B2** — Agregação de INSERTs e redução das emissões redundantes continuam pendentes. `app/chamados/models.py:40-47`, `app/chamados/services/fio.py:2011-2012`.

## RESPOSTAS 1 A 9

1. **Curas de classe:** D-1 resolve a concorrência entre conexões. D-2 conserva o defeito acima. D-3 cobre as identidades retratadas e a canônica. D-4 corrige a origem do traceback, com a regressão descrita. `app/chamados/services/foto_e4b.py:340-343`, `app/chamados/models.py:5381-5385`, `app/chamados/services/fio.py:2008-2013`, `app/chamados/services/lista_resolver_lavrada.py:378-391`.
2. **D-1:** cada dia instala captura própria. Aviso próprio de terceiro recebe alcance vazio e recusa. Aviso concorrente de outra conexão fica fora da captura. Savepoint desfeito deixa chave na memória, mas sua linha desaparece da consulta. Conflito com zero linhas não acrescenta chave. Aviso de falha inserido é capturado. `app/chamados/services/foto_e4b.py:135-138,183-199,324-343`, `app/chamados/services/lista_resolver_lavrada.py:373-387`.
   - Callbacks permitidos executam antes da segunda fotografia, sob captura. Os recusados desfazem o dia. Cada pessoa/dia recebe nova captura; as fotografias inicial e final consultam por pessoa, fora dela. `app/chamados/services/foto_e4b.py:74-104`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:478-580`.
3. **ContextVar:** conserva a referência da conexão, mas exige wrapper ainda instalado. No comando sequencial, a captura anterior não é reutilizada. Efeito entre requisições ou inquilinos com capturas simultâneas [nao verificado]. `app/chamados/services/foto_e4b.py:10-17,114-116`.
4. **Rowcount:** a leitura ocorre imediatamente após `bulk_create`, antes da saída do atomic. Nenhum comando intermediário explícito na porta. Comportamento interno do ORM/driver [nao verificado]. `app/chamados/services/lista_resolver_lavrada.py:373-387`.
5. **D-2:** resposta de acervo + validação resulta em 12; resposta nova em 11; recusa e devolução em 12. Duas perguntas com validação geram um aviso por pessoa. Ressalva do carimbo misto no bloqueio 1. `app/chamados/models.py:40-47,5381-5385`, `app/chamados/services/validacao.py:177,311,389,1087`.
6. **D-3:** o 13 entra no mesmo atomic, deduplicado por PK, com destino e dia de cada identidade. A retratação não troca esses campos; a costura separada registra antes/depois. O save comum continua emitindo também o 12, conforme D-3. Há redundância de atualização. `app/chamados/services/fio.py:1253-1263,2005-2034`, `app/chamados/models.py:50-52,4015-4019`, `app/chamados/signals.py:302-306`.
7. **D-4:** o formato e os argumentos da mensagem técnica permanecem. O traceback completo muda e pode conter dados pessoais, conforme bloqueio 2. `app/core/observ.py:73-82`, `app/chamados/services/lista_resolver_lavrada.py:350-391`.
8. **Custo:** D-1, D-2 e D-4 sem SQL adicional explícito na porta. D-3 acrescenta INSERT e par de savepoints por identidade. Os selos de fechamento e batida têm tetos fixos; queda efetiva [nao verificado]. `app/chamados/services/lista_resolver_lavrada.py:373-377`, `app/ponto/tests/test_selo_chokepoint_escrita.py:124,218,254,349`.
9. **Testes:** R-1 usa duas conexões e portas reais; R-3/4/5/6/7 atravessam as portas pedidas e cobram mudança da projeção. R-8 cobra a origem do erro, mas deixa escapar o conteúdo bruto do registro. `app/chamados/tests/test_avisos_resolver_chamados.py:170-307,366-407`, `app/chamados/tests/test_avisos_resolver.py:95-112`.
   - A adaptação em memória preserva as recusas por terceiro e alcance inválido, com chaves injetadas artificialmente. R-16 mantém ambas as cobranças e passa a instalar a captura usada pelo comando. `app/chamados/tests/test_e4b_c4v7_memoria.py:494-522`, `app/chamados/tests/test_avisos_resolver_chamados.py:337-363`.

## NAO VERIFICADO

HEAD via Git indisponível nesta cópia, os 23 defeitos plantados, execução dos REDs, selos, concorrência efetiva, registros de produção e prevalência do legado [nao verificado].

## 27/12 15:49 · sessao dd0c7efc8af6 · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | commit 2c48852539afd08fdae083c8a0fa13ae06184391 | proximo: certificar RED e mutantes na pista | onde: app/core/tests/test_smoke_supervisao_campo.py:1273

## BLOQUEIOS

Nenhum identificado na leitura estática, aplicado o corte autorizado da última volta e o princípio de `CLAUDE.md:166-174`. [nao verificado]

## FILA

1. Após recusa e falha da leitura da gaveta, voltar pelo posto recupera os controles, mas pode conservar o aviso de falha e omitir os nomes dos postos mudados. `_supervisores_script.html:221,574,597-598`.
2. Dar dois postos → fechar → provocar releitura isolada que falha. O Desfazer válido desaparece e seu texto é substituído, mesmo sem mudança de dono. É o saldo já apontado na volta 2. `_supervisores_script.html:140-148,785-790`.

## RESPOSTAS

**1. B3 a B6**

- **B3 — curado na classe da concorrência entre as duas releituras.** A segunda emissão saiu. A gravação própria permanece travada até terminar sua leitura vigente. `_supervisores_script.html:224-227,613-619,762`.
- **B4 — curado para toda releitura boa da página.** A conferência alcança todos os postos do ato, independentemente da origem. Ressalva da fila 2. `_supervisores_script.html:197-199,265,379-382`.
- **B5 — curado na classe do fechamento durante a gravação.** A devolução depende da identidade da abertura e ocorre depois de retirar `inert`. `_supervisores_script.html:225-227,340-345`.
- **B6 — curado para a releitura vigente bem-sucedida.** Os nomes chegam aos dois avisos. O 404 também os recupera quando a página foi relida com sucesso. Ressalva da fila 1. `_supervisores_script.html:206-214,229-233,637`.

**2. D-1.** Escape incrementa a abertura. Ao terminar o POST, o foco retorna ao controle de origem ou ao quadro. A mesma identidade autoriza a publicação final do texto da página, inclusive quando nenhuma releitura da gaveta foi emitida. `_drawer_generico.html:88-101`; `_supervisores_script.html:225-229,340-345`.

**3. D-2.** Página e gaveta chamam `venceuAto`. Dar registra o destinatário esperado, Tirar registra dono vazio, e Excluir suprime o ato. Basta um dos dois postos divergir para esconder o botão, preservando o texto em leitura boa. Posto alheio ao ato não interfere. A falha isolada permanece na fila 2. `_supervisores_script.html:178,197-204,265,378-384,580-585`.

**4. D-3.** Permanece o caso raro autorizado. Transferir um posto, fechar enquanto o POST demora e abrir o supervisor antes da gravação efetiva pode deixar a fotografia antiga com ações habilitadas. A página se atualiza e a gaveta aguarda gravação própria ou retorno pelo posto. `_gaveta_posto_script.html:167-189,267-271`; `_supervisores_script.html:613-619,668-674,758-791`.

- O servidor recusa dono divergente, posto inativo, Desfazer vencido ou exclusão com posto novo omitido. A transação é integral. `app/colaboradores/services/estrutura.py:210-258`; `app/core/views_supervisao_campo.py:224-262`.
- A série, a identidade da abertura, o nome do supervisor e os ouvintes restantes continuam utilizados. `_supervisores_script.html:541-542,595,616-619,672,745,770-791`.

**5. Testes.** A leitura do diff não mostrou retirada de cobrança independente da releitura eliminada. As provas de identidade, foco, trava, marcas, retorno e confirmação vencida continuam presentes. `app/core/tests/test_smoke_supervisao_campo.py:1175-1216,1293-1431,1787-1860`.

- R1 cobra o foco correto após Escape. `test_smoke_supervisao_campo.py:1273-1291`.
- R2 cobra botão escondido e texto preservado após transferência. `test_smoke_supervisao_campo.py:274-279,318-320,1783`.
- R3 cobra a preservação e execução do Desfazer válido. `test_smoke_supervisao_campo.py:151-156,595-602`.
- R4 cobra ausência do pedido excedente e operabilidade. Sua preparação já grava o novo dono antes de produzir a fotografia da gaveta, deixando o caso do dono velho sem prova de navegador. `test_smoke_supervisao_campo.py:533-539,1797-1805,1826-1828`.
- R5 cobra exatamente uma ocorrência do nome em cada aviso. O mutante específico mira essa cobrança. A BASE também pode cair pelo pedido excedente. `test_smoke_supervisao_campo.py:1306-1318,1368-1372`.

**6. Escopo e teto.** Pelo diff fornecido em x_6, as alterações correspondem a D-1 a D-3 e atingem somente os dois arquivos autorizados.

- Produção: **15 inclusões, 13 retiradas**, total 28/30. `_supervisores_script.html:10,197-229,265,379-382,580-585,762`.
- Testes: **73 inclusões, 36 retiradas**, total 109/110. `test_smoke_supervisao_campo.py:151-1860`. [nao verificado]

## NAO VERIFICADO

HEAD independente, diff contra a BASE no Git, execução dos RED, mutantes, navegador, suíte, pista e produção. [nao verificado] [nao verificado]

## 27/12 15:44 · sessao 1b26a0f7ee71 · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO, mutantes e suíte | onde: app/templates/core/partials/_supervisores_script.html:227

## Decisões construídas

- **D-1.** Foco restaurado pela identidade da abertura. A publicação do texto também usa essa identidade quando a gaveta fecha antes da resposta. Teste R-1. `app/templates/core/partials/_supervisores_script.html:227-229`
- **D-2.** Página e gaveta compartilham `venceuAto`, que compara os postos e donos esperados com a fotografia recebida. Testes R-2 e R-3. `app/templates/core/partials/_supervisores_script.html:265,379,582`
- **D-3.** Retirada a segunda releitura automática do supervisor. A página segue relendo. Testes R-4 e R-5. `app/templates/core/partials/_supervisores_script.html:758-791`
- **D-4.** O diff está restrito aos dois arquivos autorizados. O aviso e seu texto permanecem. `app/templates/core/partials/_supervisores_script.html:265`

## RED e mutantes a plantar

**R-1 — Foco após Escape.** Na BASE, o fechamento antes da resposta impede a emissão da releitura exigida pela condição antiga. A prova exige o foco no controle de origem ou no quadro. `app/core/tests/test_smoke_supervisao_campo.py:1273-1290`

Antes de plantar:

```javascript
if (contexto && !drawerVisivel() && numeroAberturaDrawer === abertura + 1) devolverFoco(contexto.origem);
```

Depois:

```javascript
if (contexto && !drawerVisivel() && mandaGaveta(abertura + 1, pedido)) devolverFoco(contexto.origem);
```

**R-2 — Desfazer vencido.** Na BASE, a transferência pela gaveta do posto deixa disponível o Desfazer da página. A prova exige botão escondido e texto preservado. `app/core/tests/test_smoke_supervisao_campo.py:320,1755-1783`

Plantar removendo estas duas linhas, restando exclusivamente a conferência da gaveta. `app/templates/core/partials/_supervisores_script.html:199,265`

```javascript
if (paginaRelida && venceuAto(vistosAtoPagina, raiz)) aviso.querySelector('[data-desfazer]').hidden = true;
if (venceuAto(vistosAtoPagina, nova)) aviso.querySelector('[data-desfazer]').hidden = true;
```

**R-3 — Desfazer válido.** O posto Cais muda de dono fora do ato que deu Norte e Sul. A prova exige o botão disponível e o Desfazer executado. É uma proteção contra a invalidação indiscriminada e deve passar também na BASE. `app/core/tests/test_smoke_supervisao_campo.py:151-156,595-602`

Antes de plantar:

```javascript
if (venceuAto(vistosAtoPagina, nova)) aviso.querySelector('[data-desfazer]').hidden = true;
```

Depois:

```javascript
aviso.querySelector('[data-desfazer]').hidden = true;
```

**R-4 — Gravação solta do posto.** Na BASE, o término da gravação emite uma segunda leitura. A prova exige exatamente um pedido novo para a página e confirma que Excluir responde ao clique. `app/core/tests/test_smoke_supervisao_campo.py:1787-1805`

Antes de plantar:

```javascript
if (gavetaSupervisor() && emCena(supervisorAberto)) return;
if (historico) {
```

Depois:

```javascript
if (gavetaSupervisor() && emCena(supervisorAberto)) {
  const contexto = supervisorAberto, abertura = numeroAberturaDrawer, pedido = serieGaveta + 1;
  relerSupervisor(contexto).catch(falha => {
    if (!mandaGaveta(abertura, pedido)) return;
    if (falha.status === 404) { contexto.origem.controle = null; gavetaSupervisor().remove(); raiz.inert = false; fecharDrawer(); }
    else avisoAtualizacao(gavetaSupervisor(), 'A gaveta não atualizou: ' + causa(falha) + '. Recarregue a página (F5).');
  });
} else if (historico) {
```

**R-5 — Nome do posto nos dois avisos.** Na BASE, a releitura concorrente pode retirar a autoridade da primeira leitura. Na prova atual, a BASE também pode cair pelo pedido excedente. O mutante específico abaixo mantém o nome na gaveta e impede sua publicação na página. A prova exige exatamente uma ocorrência em cada aviso. `app/core/tests/test_smoke_supervisao_campo.py:1293-1318`

Antes de plantar:

```javascript
if (mandaGaveta(abertura, pedido) || !drawerVisivel() && numeroAberturaDrawer === abertura + 1) aviso.querySelector('[data-texto]').textContent = texto;
```

Depois:

```javascript
if (mandaGaveta(abertura, pedido) && !erro || !drawerVisivel() && numeroAberturaDrawer === abertura + 1) aviso.querySelector('[data-texto]').textContent = texto;
```

## Cobranças anteriores adaptadas

| Teste | Antes → Depois | [nao verificado]
|---|---|
| `test_releitura_e_dia_atrasados_nao_substituem_outra_abertura` | Releitura automática atrasada → releitura após Dar e Tirar, preservando as verificações de identidade e foco. `app/core/tests/test_smoke_supervisao_campo.py:1175` |
| `test_recusa_com_gaveta_extinta_ou_sem_releitura_impede_outro_dar` | G2 automática e recuperação automática → releitura da página e recuperação pela volta do posto. Mantém a prova de trava e marcas. `app/core/tests/test_smoke_supervisao_campo.py:1293` |
| `test_desfazer_respeita_todos_os_donos_na_volta_e_na_releitura_automatica` | Atualização automática da gaveta → atualização da página e retorno pelo posto, incluindo a confirmação vencida. `app/core/tests/test_smoke_supervisao_campo.py:1386` |
| `test_tirar_gente_e_voltar_rele_a_equipe_e_o_turno_do_supervisor` | Segunda leitura atrasada → ausência de segunda leitura, operabilidade e atualização no retorno. `app/core/tests/test_smoke_supervisao_campo.py:1787` |
| `test_foco_volta_ao_nome_clicado_em_postos_e_nao_ao_novo_dono` | Releitura da página e gaveta → releitura da página, preservando a cobrança do foco. `app/core/tests/test_smoke_supervisao_campo.py:1836` |

## Diff medido contra BASE

| Arquivo | Inclusões | Retiradas | Total | Teto |
|---|---:|---:|---:|---:|
| `app/templates/core/partials/_supervisores_script.html` | 15 | 13 | 28 | 30 |
| `app/core/tests/test_smoke_supervisao_campo.py` | 73 | 36 | 109 | 110 |

HEAD conferido. `git diff --check` e análise sintática Python concluídos.

**[nao verificado]** Execução dos RED, mutantes, suíte, sintaxe JavaScript, navegador e produção. Os motivos dos RED acima são conclusões de leitura estática, pendentes da certificação pelo Code. [nao verificado]

LEI-AKITA: origem=app/templates/core/partials/_supervisores_script.html:379, testemunha=app/colaboradores/services/estrutura.py:248-262, RED=app/core/tests/test_smoke_supervisao_campo.py:1273, quem-mais-le=página e gaveta (app/templates/core/partials/_supervisores_script.html:265,582), juizes novos=0, padrao=Single Source of Truth.

## 27/12 15:42 · sessao 1862e3b93d7a · CENTRAL-DE-ACAO-LISTA-F3 · construtor · origem=Code

RESUMO: verde | proximo: Code executar REDs e mutantes, opus conferir | onde: app/chamados/services/foto_e4b.py:340

### Decisões

- **D-1.** A porta única registra na captura da conexão as chaves dos avisos efetivamente inseridos, inclusive o sinal de falha. Aproveita o `execute_wrapper` existente, sem SQL adicional. R-1 e R-2. `app/chamados/services/foto_e4b.py:13,136,340`, `app/chamados/services/lista_resolver_lavrada.py:371-387`.
- **D-2.** Linhas de acervo ficam fora da classificação quando existe ato pedido. Mantido o comportamento do lote exclusivamente de acervo. R-3, R-4 e R-5. `app/chamados/models.py:5381-5385`.
- **D-3.** Retratação emite aviso 13 para as perguntas retratadas e a canônica, por identidade, dentro do atomic existente. R-6. `app/chamados/services/fio.py:2005-2013`.
- **D-4.** Os dois registros de falha recebem o traceback da exceção correspondente. R-8. `app/chamados/services/lista_resolver_lavrada.py:378-391`.
- **D-5.** Importação de módulo no escopo global. Preservadas as três funções `avisar_*` em `models.py`. R-6. `app/chamados/services/fio.py:232`, `app/chamados/models.py:30-55`.

### REDs e guardas

As razões abaixo decorrem da leitura estática da BASE. Execução [nao verificado].

| RED | Resultado esperado na BASE | Teste | [nao verificado]
|---|---|---|
| R-1 | Recusa pelo aviso concorrente de terceiro. | `test_avisos_resolver_chamados.py:366` |
| R-2 | A recusa existente deve passar. | `test_avisos_resolver_chamados.py:337` |
| R-3 | RESPOSTA de acervo classifica indevidamente a validação como 11. | `test_avisos_resolver_chamados.py:245` |
| R-4 | Mesmo defeito pela entrada pública do lote. | `test_avisos_resolver_chamados.py:251` |
| R-5 | Guarda do ato 11 com acervo, deve passar. | `test_avisos_resolver_chamados.py:213` |
| R-6 | Ausência do aviso 13 das retratações. | `test_avisos_resolver_chamados.py:295` |
| R-7 | Guarda do aviso 9. Deve passar pela cobertura existente em `app/chamados/signals.py:139`. | `test_avisos_resolver_chamados.py:170` |
| R-8 | Traceback associado à exceção exterior. | `test_avisos_resolver.py:95` |

### Mutantes a plantar

**M-1 — fotografia integral dos avisos.** R-1. `app/chamados/services/foto_e4b.py:341`.

```python
# Antes
    avisos = (AvisoResolver.objects.filter(chave_evento__in=captura.avisos_resolver) if captura is not None
              else AvisoResolver.objects.filter(colaborador_id=colab.pk))
# Depois
    avisos = AvisoResolver.objects.filter()
```

**M-2 — perda da recusa de terceiro.** R-2. `app/chamados/services/foto_e4b.py:341`.

```python
# Antes
    avisos = (AvisoResolver.objects.filter(chave_evento__in=captura.avisos_resolver) if captura is not None
              else AvisoResolver.objects.filter(colaborador_id=colab.pk))
# Depois
    avisos = AvisoResolver.objects.filter(colaborador_id=colab.pk)
```

**M-3 — classificação anterior.** R-3 e R-4. `app/chamados/models.py:5381`.

```python
# Antes
                atos = ({d.ato for d in criadas if d.ato_motivo != cls.MOTIVO_PROJECAO_SEM_LINHA}
                        or {d.ato for d in criadas})
# Depois
                atos = {d.ato for d in criadas}
```

**M-4 — resposta também vira 12.** R-5. `app/chamados/models.py:5383`.

```python
# Antes
                tipo_aviso = 12 if cls.RESPOSTA not in atos and atos & {cls.VALIDACAO, cls.RECUSA, cls.DEVOLUCAO} else 11
# Depois
                tipo_aviso = 12
```

**M-5 — aviso exclusivo da canônica.** R-6. `app/chamados/services/fio.py:2011`.

```python
# Antes
            for p in {p.pk: p for p in feitas + [canonica]}.values():
# Depois
            for p in [canonica]:
```

**M-6 — registro fora do tratamento correto.** R-8, plantar cada retirada de indentação separadamente. `app/chamados/services/lista_resolver_lavrada.py:380,391`.

```python
# Antes
        registrar_engolido(__name__, 'emitir_aviso', causa, evento=chave_evento)
# Depois
    registrar_engolido(__name__, 'emitir_aviso', causa, evento=chave_evento)
```

```python
# Antes
        registrar_engolido(__name__, 'sinal_aviso', causa, evento=chave_evento)
# Depois
    registrar_engolido(__name__, 'sinal_aviso', causa, evento=chave_evento)
```

### Consultas

- D-1 dispõe de zero SQL novo para a captura. A primeira fotografia com conjunto vazio pode economizar um SELECT. A segunda consulta por UUID. `app/chamados/services/foto_e4b.py:340-343`.
- D-2 e D-4, zero consultas adicionais pela alteração. `app/chamados/models.py:5381-5385`, `app/chamados/services/lista_resolver_lavrada.py:378-391`.
- D-3, previsão estrutural de três comandos SQL por identidade avisada, incluindo INSERT e savepoint. `app/chamados/services/fio.py:2011-2012`, `app/chamados/services/lista_resolver_lavrada.py:373-377`.
- Contagens efetivas e duração [nao verificado].

### Apetite e conferência

| Diff | Inclusões | Retiradas | Total | Teto |
|---|---:|---:|---:|---:|
| Produção | 38 | 8 | **46** | 70 |
| Testes | 161 | 9 | **170** | 190 | [nao verificado]

Somente os sete arquivos autorizados foram modificados. Sintaxe AST e `git diff --check` conferidos. HEAD verificado em `428a8af3e191200c34c931ae896be8552d0146f1`.

Suíte, REDs executados, mutantes executados, concorrência efetiva, igualdade da tabela e dado de produção [nao verificado]. Certificação pendente pelo Code e pelo opus. [nao verificado]

**LEI-AKITA:** origem=app/chamados/services/lista_resolver_lavrada.py:361, testemunha=app/chamados/services/foto_e4b.py:340, juizes novos=0, padrao=Single Source of Truth.

## 27/12 15:37 · sessao a71e5ca55ddc · TXT-RESCISAO-DOMINIO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suíte, seguido de opus final | onde: app/folha/models.py:229

## B1a — Construção

- **H-1:** três tabelas reunidas na migration 0015. Data de início reservada ao B1d. `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:73` — R1.
- **H-2:** participação mensal identificada pelo colaborador, com empresa e código fotografados e unicidade por arquivo e pessoa. `app/folha/models.py:229` — R3/R4.
- **H-3:** data, autor e origem da lista mensal, inicialmente nulos. Origens `geracao` e `comando`. `app/folha/models.py:133` — R5.
- **H-4:** arquivo e participação rescisória com os campos do contrato. Escolhi índices de linhas, começando em zero, para suportar a associação individual exigida pela emenda P8. `app/folha/models.py:242` — R1.
- **H-5:** unicidade parcial por colaborador e data de demissão enquanto a substituição estiver nula. `app/folha/models.py:267` — R2.
- **H-6:** novas FKs com `PROTECT`. A reversão conserva tabelas e metadados da lista. `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:49` e `:68` — R1/R6.
- **H-7:** migration sem preenchimento retrospectivo do mensal. `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:80` — R6.
- **H-8:** docstrings identificam as tabelas e os respectivos lotes escritores. `app/folha/models.py:230`, `:243` e `:252`.

## RED-CERTO

Arquivo `app/folha/tests/test_rescisao_esquema.py`. Motivos previstos por leitura estática, execução [nao verificado].

| RED | Linha | Motivo da queda na BASE |
|---|---:|---|
| R1 | 56 | Modelos inexistentes no registro Django. |
| R2 | 82 | Participação rescisória e sua restrição inexistentes. |
| R3 | 98 | Participação mensal inexistente. |
| R4 | 105 | Estruturas de participação por pessoa inexistentes. |
| R5 | 115 | Campos de autoria e origem da lista inexistentes. |
| R6 | 137 | Migration 0015 inexistente. Guarda do acervo na ida, volta e reaplicação. |

## Defeitos a plantar pelo Code

**R1 — Permitir exclusão em cascata.** `app/folha/models.py:232`

Antes:

```python
    colaborador = models.ForeignKey('colaboradores.Colaborador', on_delete=models.PROTECT, related_name='+')
```

Depois:

```python
    colaborador = models.ForeignKey('colaboradores.Colaborador', on_delete=models.CASCADE, related_name='+')
```

`test_esquema_tres_tabelas` deve reprovar o `on_delete`.

**R2 — Retirar a unicidade parcial.** `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:136`

Antes:

```python
            options={'constraints': [
                models.UniqueConstraint(fields=('colaborador', 'data_demissao'),
                                        condition=models.Q(substituido_por__isnull=True),
                                        name='folha_rescisao_vigente_unica'),
            ]},
```

Depois:

```python
            options={'constraints': []},
```

`test_banco_recusa_duas_rescisoes_vigentes` deve falhar pela ausência do `IntegrityError`.

**R3 — Retirar a unicidade mensal.** `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:104`

Antes:

```python
            options={'constraints': [
                models.UniqueConstraint(fields=('arquivo', 'colaborador'), name='folha_mensal_participante_unico'),
            ]},
```

Depois:

```python
            options={'constraints': []},
```

`test_banco_recusa_participante_mensal_repetido` deve falhar pela ausência do `IntegrityError`.

**R4 — Identificar pelo código Domínio.** `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:105`

Antes:

```python
                models.UniqueConstraint(fields=('arquivo', 'colaborador'), name='folha_mensal_participante_unico'),
```

Depois:

```python
                models.UniqueConstraint(fields=('arquivo', 'codigo_dominio'), name='folha_mensal_participante_unico'),
```

`test_mesmo_codigo_em_duas_pessoas_nao_se_confunde` deve falhar ao inserir a segunda pessoa.

**R5 — Presumir lista existente.** `app/folha/models.py:137`

Antes:

```python
    lista_participantes_origem = models.CharField(
        max_length=7, choices=[('geracao', 'Geração'), ('comando', 'Comando posterior')],
        null=True, blank=True,
    )
```

Depois:

```python
    lista_participantes_origem = models.CharField(
        max_length=7, choices=[('geracao', 'Geração'), ('comando', 'Comando posterior')],
        null=True, blank=True, default='geracao',
    )
```

`test_lista_ausente_difere_da_lista_completa` deve reprovar a origem presumida.

**R6 — Apagar o histórico na reversão.** `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:49`

Antes:

```python
        pass
```

Depois:

```python
        super().database_backwards(app_label, schema_editor, from_state, to_state)
```

`test_migration_preserva_acervo_mensal` deve reprovar a ausência das tabelas. O mesmo mutante em `:68` deve reprovar a perda dos metadados da lista após reaplicação.

Resultados dos mutantes [nao verificado].

## Selos da casa

| Selo | O que cobra e encaminhamento |
|---|---|
| `app/core/tests/test_contract_escritores_estado.py:203` | Acrescentar os campos da lista em `:15` no B1b e `substituido_por` no B1e, quando existirem escritores. |
| `app/core/tests/test_contract_portas.py:32` | Censo das rotas de escrita. B1a somente estabelece o esquema. |
| `app/core/tests/test_censo_escritas.py:312` | Conferência dos modelos declarados. Acrescentar as três entidades em `app/core/portas.py:78` e seus escritores em `:517`, nos B1b/B1e. |
| `app/folha/tests/test_chokepoint_folha_gate.py:62` | Acrescentar as entidades à enumeração em `:32` nos lotes dos respectivos escritores. |
| `app/core/tests/test_contract_configuracao_nao_mente.py:93` | Conferência de campos editáveis nas telas e admins. B1a somente estabelece o esquema. |
| `bin/tests/test_mao_unica.sh:38` | A migration exige o rito de mão única e APROVA-DIFF. |

## Diff

| Arquivo | Linhas acrescentadas |
|---|---:|
| `app/folha/models.py:133` | 52 |
| `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:1` | 142 |
| `app/folha/tests/test_rescisao_esquema.py:1` | 200 |
| **Total** | **394** |

Sintaxe AST conferida nos três arquivos. Diff dentro do apetite de 400 linhas.

Execução da migration, recusas efetivas do banco, concorrência, RED/VERDE, mutantes e suíte [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/folha/models.py:267, testemunha=restrição única parcial do banco, RED=app/folha/tests/test_rescisao_esquema.py:82, quem-mais-le=app/folha/export.py:670 e app/folha/services/competencia_paga.py:23, juizes novos=0, padrao=Single Source of Truth.

## 27/12 15:36 · sessao 85dd786df205 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: achado 2 | proximo: medir na sombra nas duas arvores | onde: app/escala/views.py:474,490

Dois achados de leitura:

- `copiar_tipo_escala` permite copiar mediante GET. A função chamada cria um registro. [app/escala/views.py:472-483, app/escala/services/cadastro_tipo.py:504-525]
- `excluir_tipo_escala` permite excluir mediante GET, satisfeitas as condições de exclusão. [app/escala/views.py:487-517, app/escala/services/cadastro_tipo.py:528-530]

Essas portas de escrita ficam fora do ensaio, assim como as demais operações de alteração. [app/escala/urls.py:8-39]

O script intercepta o `render` para medir o contexto produzido pela view, incluindo a materialização dos seus dados. Os processadores de contexto da IA e das pautas escrevem no cache durante a renderização. Portanto, a contagem cobre a leitura da tela até o contexto, inclusive o JSON. [app/core/context_processors_ia.py:22-29, app/pautas/context_processors.py:16-33]

O plano mensal pode custar muitas consultas. A quantidade real de contas, supervisores, pessoas e diferenças permanece [nao verificado]. O resumo `[nome]` confere contagens e maiores pks, conforme solicitado. Alterações de conteúdo que preservem esses dois indicadores podem passar pelo resumo.

```python
import hashlib
import json
import logging
import os
import sys
import traceback

from collections import Counter, defaultdict
from contextlib import ExitStack, redirect_stdout, redirect_stderr
from datetime import timedelta
from importlib.util import find_spec
from unittest.mock import patch


AGORA = '2026-12-27T12:00:00-03:00'
HOST = 'juliani.hasner.com.br'
SCHEMA = 'juliani'
AMOSTRA = 3

SAIDA = sys.stdout
N_MEDIDAS = 0


class FalhaMedicao(RuntimeError):
    pass


class DescartarSaida:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


class ContarConsultas:
    def __init__(self):
        self.n = 0

    def __call__(self, execute, sql, params, many, context):
        self.n += 1
        return execute(sql, params, many, context)


class VigiarSQL:
    def __init__(self):
        self.falhou = False

    def __call__(self, execute, sql, params, many, context):
        try:
            return execute(sql, params, many, context)
        except BaseException:
            self.falhou = True
            raise

    def conferir(self):
        if self.falhou:
            raise FalhaMedicao('Falha SQL durante a leitura')


def emitir(texto):
    print(texto, file=SAIDA, flush=True)


def resumo(valor):
    conteudo = json.dumps(
        valor,
        ensure_ascii=True,
        sort_keys=True,
        separators=(',', ':'),
    )
    return hashlib.sha256(conteudo.encode('utf-8')).hexdigest()


def medir(tela, conta, ids, consultas, *, total=None):
    global N_MEDIDAS

    ids = sorted(ids)

    if total is None:
        total = len(ids)

    emitir(
        f'MEDIDA {tela} {conta["perfil"]} '
        f'conta {conta["numero"]:03d} '
        f'total={total} resumo={resumo(ids)} '
        f'consultas={consultas}'
    )

    N_MEDIDAS += 1


def conferir_instancia():
    # Guardas do x_2 e de bin/sombra.sh:182-196.
    assert settings.HASNER_SOMBRA
    assert settings.BANCO_DE_ENSAIO
    assert connection.settings_dict['HOST'] == 'sombra_db'
    assert connection.settings_dict['NAME'] == 'sombra'
    assert connection.vendor == 'postgresql'
    assert not connection.in_atomic_block
    assert connection.get_autocommit()


def conferir_banco():
    with connection.cursor() as cursor:
        cursor.execute(
            'SELECT current_database(), current_schema()'
        )
        assert cursor.fetchone() == ('sombra', SCHEMA)

        cursor.execute('SHOW transaction_read_only')
        assert cursor.fetchone() == ('on',)

    assert Domain.objects.filter(
        domain=HOST,
        tenant__schema_name=SCHEMA,
    ).exists()


def fontes():
    modelos = (
        User,
        Colaborador,
        Empresa,
        Posto,
        Setor,
        PostoSupervisor,
        LigacaoConta,
        EscalaColaborador,
        TipoEscala,
        FolgaCalendario,
        FolgaCalendarioTamanho,
        FolgaDia,
        CelulaDia,
        User.groups.through,
        User.user_permissions.through,
        Group.permissions.through,
        Permission,
    )

    dados = {}

    for modelo in modelos:
        dados[modelo._meta.db_table] = (
            modelo._base_manager.aggregate(
                quantidade=Count('pk'),
                maior_pk=Max('pk'),
            )
        )

    return resumo(dados)


def pks(objetos):
    return sorted(obj.pk for obj in objetos)


def perfil_publicavel(user):
    # app/colaboradores/models.py:284-290
    # app/colaboradores/mixins.py:35-77,146-174
    perfil = get_perfil(user)
    conhecidos = (
        {valor for valor, _ in Colaborador.PERFIL_CHOICES}
        | COMPETENCIAS_VALIDAS
    )

    if perfil in conhecidos:
        return perfil

    # Preserva a identidade de eventual perfil legado sem
    # publicar texto arbitrario vindo do cadastro.
    return 'perfil_' + resumo([perfil])


def inventario():
    contas = []
    grupos = defaultdict(list)
    perfis = Counter()
    elegiveis = Counter()

    usuarios = User.objects.filter(
        is_active=True,
    ).order_by('pk')

    for numero, user in enumerate(usuarios, 1):
        perfil = perfil_publicavel(user)
        ver = tem_acao(user, 'ver_escalas')
        editar = tem_acao(user, 'editar_escalas')
        supervisor = perfil == 'supervisor_posto'

        conta = {
            'numero': numero,
            'pk': user.pk,
            'perfil': perfil,
            'ver': ver,
            'editar': editar,
            'elegivel': ver or editar or user.is_staff,
            'supervisor': supervisor,
        }

        contas.append(conta)
        perfis[perfil] += 1

        if conta['elegivel']:
            elegiveis[perfil] += 1

        if supervisor:
            emitir(
                f'SUPERVISOR conta {numero:03d} '
                f'elegivel={int(conta["elegivel"])}'
            )
            continue

        if not conta['elegivel']:
            continue

        # app/colaboradores/mixins.py:124-144,178-190,322-349
        chave = (
            perfil,
            user.is_staff,
            user.is_superuser,
            frozenset(user.get_all_permissions()),
            frozenset(competencias_do_user(user)),
        )
        grupos[chave].append(conta)

    for perfil in sorted(perfis):
        emitir(
            f'PERFIL {perfil} '
            f'ativas={perfis[perfil]} '
            f'elegiveis={elegiveis[perfil]}'
        )

    amostras = []

    for numero, grupo in enumerate(grupos.values(), 1):
        escolhidas = grupo[:AMOSTRA]
        amostras.extend(escolhidas)

        emitidas = ','.join(
            f'{c["numero"]:03d}' for c in escolhidas
        )

        emitir(
            f'GRUPO {numero:03d} {grupo[0]["perfil"]} '
            f'total={len(grupo)} '
            f'amostra={len(escolhidas)} '
            f'contas={emitidas}'
        )

    emitir(
        f'COBERTURA ativas={len(contas)} '
        f'telas={len(amostras)} '
        f'supervisores={sum(c["supervisor"] for c in contas)}'
    )

    return contas, sorted(amostras, key=lambda c: c['numero'])


def medir_juiz(conta, nome, juiz):
    # Usuario novo em cada chamada para evitar caches
    # de permissoes ou do perfil de outra medicao.
    user = User.objects.get(pk=conta['pk'])
    contador = ContarConsultas()

    with connection.execute_wrapper(contador):
        ids = pks(juiz(user))

    medir(nome, conta, ids, contador.n)


def medir_ia(conta):
    user = User.objects.get(pk=conta['pk'])
    contador = ContarConsultas()

    with connection.execute_wrapper(contador):
        permitido = pode_usar_a_ia(user)

    # Lista de uma entrada para permitido, vazia para recusado.
    medir(
        'pode_usar_a_ia',
        conta,
        [1] if permitido else [],
        contador.n,
    )


def medir_alcance(contas):
    # app/colaboradores/mixins.py:199-268
    # app/core/ia_acoes.py:69-71
    for conta in contas:
        medir_juiz(
            conta,
            'get_postos_visiveis',
            get_postos_visiveis,
        )

        medir_juiz(
            conta,
            'get_colaboradores_visiveis',
            get_colaboradores_visiveis,
        )

        medir_ia(conta)


def requisicao(conta, rota, args, parametros):
    caminho = reverse('escala:' + rota, args=args)

    request = RequestFactory().get(
        caminho,
        data=parametros,
        secure=True,
        HTTP_HOST=HOST,
    )

    request.user = User.objects.get(pk=conta['pk'])
    request.session = SessionStore()
    request.tenant = connection.tenant
    request.resolver_match = resolve(caminho)
    request._messages = FallbackStorage(request)

    return request


def ler_view(
    conta,
    rota,
    nome,
    extrair,
    *,
    args=(),
    parametros=None,
    acao='ver',
):
    request = requisicao(
        conta,
        rota,
        args,
        parametros or {},
    )

    contextos = []

    def capturar_render(
        request,
        template_name,
        context=None,
        *args,
        **kwargs,
    ):
        assert context is not None
        contextos.append(context)

        return HttpResponse(
            status=kwargs.get('status') or 200,
        )

    contador = ContarConsultas()

    # Inclui o decorador real da view, a montagem do contexto
    # e a avaliacao dos querysets necessarios a medicao.
    # buscar_escalas importa render dentro da propria funcao.
    # app/escala/views.py:549-568
    with connection.execute_wrapper(contador):
        with ExitStack() as pilha:
            for modulo in (shortcuts, views, plano, wizard):
                pilha.enter_context(
                    patch.object(
                        modulo,
                        'render',
                        capturar_render,
                    )
                )

            match = request.resolver_match
            resposta = match.func(
                request,
                *match.args,
                **match.kwargs,
            )

        if not conta[acao]:
            # app/colaboradores/mixins.py:335-349
            # app/core/respostas.py:165-193
            assert resposta.status_code == 302
            assert not contextos

            campos = [('recusa302', [], 0)]
            contexto = None

        else:
            assert resposta.status_code == 200
            assert len(contextos) <= 1

            contexto = contextos[0] if contextos else None
            campos = extrair(contexto, resposta)

    for sufixo, ids, total in campos:
        medir(
            f'{nome}.{sufixo}',
            conta,
            ids,
            contador.n,
            total=total,
        )

    return contexto


def campo(nome, ids, total=None):
    ids = list(ids)
    return nome, ids, len(ids) if total is None else total


def extrair_plano(ctx, resposta):
    # app/escala/views_plano_folgas.py:61-70,80-124
    assert ctx is not None

    linhas = ctx.get('linhas', [])

    return [
        campo('empresas', pks(ctx['empresas'])),
        campo('postos', pks(ctx.get('postos', []))),
        campo(
            'pessoas',
            [linha['ec'].colaborador_id for linha in linhas],
        ),
        campo(
            'vinculos',
            [linha['ec'].pk for linha in linhas],
        ),
    ]


def medir_plano(conta):
    # app/colaboradores/queries.py:78-86
    empresas = pks(empresas_visiveis())

    hoje = timezone.localdate()
    anterior = hoje.replace(day=1) - timedelta(days=1)

    for periodo, data in (
        ('atual', hoje),
        ('anterior', anterior),
    ):
        for numero, empresa in enumerate(
            [None, *empresas],
        ):
            nome = (
                f'plano_folgas.{periodo}.'
                f'empresa{numero:03d}'
            )

            dados = {'ano': data.year, 'mes': data.month}

            if empresa is not None:
                dados['empresa'] = empresa

            ctx = ler_view(
                conta,
                'plano_folgas',
                nome,
                extrair_plano,
                parametros=dados,
            )

            # Escolhe um posto realmente oferecido pela tela,
            # em ordem de pk, para cada empresa e mes.
            postos = (
                pks(ctx.get('postos', []))
                if ctx is not None else []
            )

            if postos:
                ler_view(
                    conta,
                    'plano_folgas',
                    nome + '.posto001',
                    extrair_plano,
                    parametros={
                        **dados,
                        'posto': postos[0],
                    },
                )
            elif empresa is not None and conta['ver']:
                emitir(
                    f'SEM_AMOSTRA {nome}.posto '
                    f'conta {conta["numero"]:03d}'
                )


def extrair_tipos(ctx, resposta):
    # app/escala/views.py:353-422
    assert ctx is not None

    tipos = {
        tipo.pk
        for grupo in ctx['arvore']
        for tipo in (grupo['tipo'], *grupo['filhas'])
    }

    tipos.update(
        grupo['tipo'].pk
        for grupo in ctx['grupos_inalcancaveis']
    )

    # A repeticao do pk do tipo codifica seu contador de uso.
    # Assim, uma troca de pessoas entre tipos altera o resumo
    # quando muda a distribuicao dos contadores.
    usos = [
        tid
        for tid, quantidade in ctx['uso'].items()
        for _ in range(quantidade)
    ]

    assert len(usos) == ctx['fu']['n']

    pessoas_painel = [
        pessoa['colab'].pk
        for grupo in ctx['grupos_painel']
        for pessoa in grupo['pessoas']
    ]

    return [
        campo('catalogo', tipos),
        campo('uso', usos, ctx['fu']['n']),
        campo('populacao', usos, ctx['fu']['total']),
        campo('pessoas_painel', pessoas_painel),
        campo(
            'postos',
            [pk for pk, _ in ctx['fu']['postos']],
        ),
        campo(
            'pracas',
            [pk for pk, _ in ctx['fu']['pracas']],
        ),
    ]


def extrair_json_pessoas(ctx, resposta):
    # app/escala/views.py:454-466
    assert ctx is None

    dados = json.loads(resposta.content)
    ids = [pessoa['id'] for pessoa in dados['colaboradores']]

    assert dados['total'] == len(ids)

    return [
        campo('pessoas', ids, dados['total']),
    ]


def extrair_busca_escalas(ctx, resposta):
    # app/escala/views.py:549-568
    assert ctx is not None

    return [
        campo('tipos', pks(ctx['escalas'])),
    ]


def extrair_candidatos(ctx, resposta):
    # app/escala/views.py:573-595
    assert ctx is None

    dados = json.loads(resposta.content)

    return [
        campo(
            'pessoas',
            [pessoa['id'] for pessoa in dados['colabs']],
        ),
    ]


def medir_tipos(conta, escolhas):
    ctx = ler_view(
        conta,
        'lista_tipos',
        'lista_tipos',
        extrair_tipos,
    )

    tid = escolhas['tipo']

    if tid is not None:
        ler_view(
            conta,
            'lista_tipos',
            'lista_tipos.painel',
            extrair_tipos,
            parametros={'painel': tid},
        )

    # JSON de TODOS os tipos ocupados no contexto da lista.
    # Acrescenta o tipo escolhido, mesmo que esteja vazio.
    # Isso confere as identidades individuais por tipo.
    tipos_json = {tid} if tid is not None else set()

    if ctx is not None:
        tipos_json.update(
            pk
            for pk, quantidade in ctx['uso'].items()
            if quantidade
        )

    for pk in sorted(tipos_json):
        numero = escolhas['ordem_tipos'][pk]

        ler_view(
            conta,
            'colaboradores_escala',
            f'json_pessoas_tipo.tipo{numero:03d}',
            extrair_json_pessoas,
            args=(pk,),
        )

    for nome, busca in (
        ('sem_q', ''),
        ('com_q', '12x36'),
    ):
        ler_view(
            conta,
            'buscar_escalas',
            f'buscar_escalas.{nome}',
            extrair_busca_escalas,
            parametros={'q': busca},
        )

    if tid is None:
        emitir(
            f'SEM_AMOSTRA buscar_candidatos '
            f'conta {conta["numero"]:03d}'
        )
        return

    for nome, busca in (
        ('sem_q', ''),
        ('com_q', 'a'),
    ):
        ler_view(
            conta,
            'escala_buscar_colabs',
            f'buscar_candidatos.{nome}',
            extrair_candidatos,
            args=(tid,),
            parametros={'q': busca},
        )


def extrair_calendarios(ctx, resposta):
    # app/escala/views.py:641-669
    assert ctx is not None

    itens = sorted(
        ctx['itens'],
        key=lambda item: item['cal'].pk,
    )

    campos = [
        campo(
            'calendarios',
            [item['cal'].pk for item in itens],
        ),
    ]

    for numero, item in enumerate(itens, 1):
        # Usa os vinculos efetivamente carregados pela view,
        # inclusive seu recorte, sem consultar EscalaColaborador
        # por fora do objeto retornado.
        ids = {
            ec.colaborador_id
            for ec in item['cal'].vinculos.all()
        }

        # A view conta nomes distintos. Com homonimos, o
        # contador apresentado pode diferir do numero de pks.
        campos.append(
            campo(
                f'calendario{numero:03d}.pessoas',
                ids,
                item['n_colabs'],
            )
        )

    return campos


def extrair_editor_calendario(ctx, resposta):
    # app/escala/views.py:728-740
    assert ctx is not None
    assert ctx['cal'] is not None

    return [
        campo('calendario', [ctx['cal'].pk]),
        campo('tipos', pks(ctx['tipos'])),
    ]


def extrair_wizard(ctx, resposta):
    # app/escala/views_wizard.py:85-122
    assert ctx is not None
    assert ctx['tipo'] is not None
    assert not ctx['criar']

    return [
        campo('tipo', [ctx['tipo'].pk]),
        campo(
            'calendarios',
            pks(ctx['folga_calendarios']),
        ),
    ]


def medir_calendarios_e_wizard(conta, escolhas):
    ler_view(
        conta,
        'lista_folga_calendarios',
        'lista_calendarios',
        extrair_calendarios,
    )

    cid = escolhas['calendario']

    if cid is not None:
        ler_view(
            conta,
            'editar_folga_calendario',
            'editor_calendario',
            extrair_editor_calendario,
            args=(cid,),
            acao='editar',
        )
    else:
        emitir(
            f'SEM_AMOSTRA editor_calendario '
            f'conta {conta["numero"]:03d}'
        )

    tid = escolhas['editavel']

    if tid is not None:
        ler_view(
            conta,
            'wizard_tipo_editar',
            'wizard_editar',
            extrair_wizard,
            args=(tid,),
            acao='editar',
        )
    else:
        emitir(
            f'SEM_AMOSTRA wizard_editar '
            f'conta {conta["numero"]:03d}'
        )


def primeiro(ids):
    return ids[0] if ids else None


def escolher_objetos():
    # Selecao deterministica. Procura objetos ocupados para
    # que a amostra nao seja somente de cadastros vazios.
    # app/escala/models.py:1127-1149
    tipos = list(
        TipoEscala.objects.order_by('pk')
        .values_list('pk', 'editavel')
    )

    ocupados = set(
        EscalaColaborador.objects.filter(ativa=True)
        .order_by()
        .values_list('tipo_escala_id', flat=True)
        .distinct()
    )

    editaveis = [
        pk for pk, editavel in tipos if editavel
    ]

    tipo = primeiro(
        [pk for pk, _ in tipos if pk in ocupados]
        or [pk for pk, _ in tipos]
    )

    editavel = primeiro(
        [pk for pk in editaveis if pk in ocupados]
        or editaveis
  

[truncado em 20000 de 25290 caracteres]

## 27/12 15:35 · sessao 6e3a54366314 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 6 | fila 3 | commit ec24740e7d2fb099a3e81e97e8583db533c87194 | proximo: segunda volta do construtor | onde: app/escala/escopo.py:35

## BLOQUEIOS

**B1 — Contorno pela mesma permissão de escala.** O supervisor com `editar_escalas` pode forjar três POSTs que alcançam pessoas de outros postos, sem precisar de permissão adicional.

- `/colaboradores/<cid>/vincular/escala/` com tipo e vigência válidos. `app/colaboradores/views.py:485-535`
- `/colaboradores/<cid>/vincular/folga/` com calendário válido. `app/colaboradores/views.py:242-270`
- `/ponto/celula/feriado-vira-trabalho/` com pessoa alheia, feriado elegível e motivo. `app/ponto/views.py:3711-3739`
- RED: repetir os três POSTs como supervisor de A contra pessoa de B, exigindo recusa e retrato intacto. Ampliar `app/escala/tests/test_escopo_do_supervisor.py:257`.

**B2 — Folga de vínculo visível pode alcançar célula de vínculo invisível.** Pessoa cadastrada em A, dois vínculos sobrepostos A e B, célula gerada pelo B. O POST de toggle sobre A retorna os marcos e minutos da célula de B. Confirmado, pode substituir sua geradora. `app/escala/views_plano_folgas.py:145-177`, `app/escala/folgas.py:938-980`, `app/ponto/portas/celula.py:371-378`

- RED: acrescentar essa célula à base cruzada e exigir recusa na prévia e confirmação, com célula intacta. `app/escala/tests/test_escopo_do_supervisor.py:214`. Existência desse estado na frota atual [nao verificado].

**B3 — Recusa revela existência pelo bloqueio de linha.** Enquanto DP edita um tipo exclusivo de B, supervisor de A pede sua exclusão. A requisição espera a trava do tipo antes de conferir alcance. ID inexistente dispensa essa espera. O mesmo desenho existe nos calendários e wizard. `app/escala/views.py:495-498,680-686,762-769`, `app/escala/views_wizard.py:134-145`

- RED concorrente: manter a linha ocupada por uma edição legítima e exigir que a consulta alheia seja recusada independentemente da liberação. `app/escala/tests/test_cadastro_tipo_service.py:146`

**B4 — Oráculo de nome de calendário.** Supervisor envia ao mini-cadastro do wizard o nome de calendário oculto e depois um nome inexistente. Recebe, respectivamente, confirmação de existência com HTTP 400 e criação com HTTP 200. `app/escala/views_wizard.py:235-245`, `app/escala/folgas.py:784-797,911-920`

- RED: reproduzir com o calendário oculto da porta 5, sem permitir confirmação de sua existência. `app/escala/tests/test_escopo_do_supervisor.py:176`

**B5 — Ciclo calendário/entrega.** DP inicia `vincular/folga/`, segura Empresa e vínculo, escreve FK para calendário C. Supervisor inicia edição de C, trava C e espera Empresa. O commit do primeiro pode esperar a FK de C, fechando o ciclo. `app/colaboradores/services/vinculo.py:507-526`, `app/escala/views.py:680-687`, `app/escala/escopo.py:44-51`

- RED: duas conexões, POSTs concorrentes e barreiras de aquisição, exigindo conclusão sem deadlock. Usar o molde de `app/escala/tests/test_cadastro_tipo_service.py:146`.

**B6 — Plano descumpre consultas fixas.** Cada dia sem foto chama `eh_dia_trabalho`, que consulta a célula e eventualmente as folgas. O novo acesso sem empresa abre essa grade imediatamente. `app/escala/views_plano_folgas.py:65-69,94-119`, `app/escala/models.py:1354-1362,1552-1557`

- RED: incluir `plano_folgas` na medição antes/depois de acrescentar cinco pessoas. Hoje está ausente. `app/escala/tests/test_escopo_do_supervisor.py:350-378`

## FILA

- **ESMERIL:** excluir variante legada sem vínculos próprios, mas com filha oculta, denuncia a filha pela mensagem. A existência desse cadastro legado hoje [nao verificado]. `app/escala/views.py:510-515`, `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:806`
- **ESCOPO-POR-BASE:** importação de `mixins` antes de `models` pode alcançar `Setor` antes da definição de `COMPETENCIAS`. A ordem configurada carrega colaboradores primeiro. `app/colaboradores/mixins.py:9,32`, `app/colaboradores/services/estrutura.py:14`, `app/colaboradores/models.py:602`
- **ESCOPO-POR-BASE:** fortalecer prova dos perfis amplos, incluindo ordem, totais da lista de tipos e plano sem empresa. `app/escala/tests/test_escopo_do_supervisor.py:331-348`

## RESPOSTAS 1 A 11

1. **13 portas:** plano (1), tipos (2), JSON (3), busca (4) e calendários (5) recortam seus vínculos diretos. O plano tem B2/B6. `app/escala/views_plano_folgas.py:50`, `app/escala/views.py:359,458,578,643`
   - Excluir (6), toggle (7), lote (8), remover (9), aplicar calendário (10), editar calendário (11) e wizard (12) possuem conferência, com as ressalvas dos bloqueios. `app/escala/views.py:498,617,770,686`, `app/escala/views_plano_folgas.py:156,226`, `app/escala/views_wizard.py:145`
   - IA (13) fecha antes da sessão. Busca de tipos, cópia, preview e mini-cadastro receberam filtros. As três portas da régua fecham. `app/core/views_ia.py:886`, `app/escala/views.py:477,552,826,868`, `app/escala/views_wizard.py:243,266`
2. **Recusa:** toggle/lote e remove equiparam JSON de ID ausente e alheio. Busca retorna lista vazia. Exclusão confere antes das contagens. Persistem B3/B4 e a ressalva da fila. `app/escala/views_plano_folgas.py:148,222`, `app/escala/views.py:498-515,580-583,623`
3. **Perfis amplos:** plano sem empresa conserva o ramo antigo. `select_related` não restringe o universo. `_pessoas_por_tipo` prioriza posto do vínculo. O fallback cadastral é inalcançável pelo esquema atual, cujo posto é obrigatório. `tem_filha` e `tem_vinculo` conservam o universo amplo. `app/escala/views_plano_folgas.py:65-87`, `app/escala/views.py:148-153,246-254`, `app/escala/models.py:1129`
4. **Atomic:** recusas de vigência e nome repetido antecedem escritas. Tela velha e motivo obrigatório continuam protegidos pelo atomic interno do serviço. A nova transação estende a duração das travas até montar a resposta e posterga callbacks de commit. `app/colaboradores/services/vinculo.py:932-940`, `app/escala/folgas.py:806`, `app/escala/services/cadastro_tipo.py:388-425`, `app/escala/views_wizard.py:146-159`
   - O best-effort da regeneração e da auditoria já existia. A auditoria usa savepoint próprio. `app/escala/services/cadastro_tipo.py:430-444`, `app/core/observ.py:129-137`
5. **Travas:** postos, empresas, colaboradores e vínculos são adquiridos em ordem crescente. Tipo e calendário antecedem essa sequência. Há inversão com a porta de calendário individual, B5. `app/escala/escopo.py:35-51`, `app/escala/views.py:762-770`
6. **Reconferência:** relê o proprietário efetivo e o cadastro dos atingidos. Gestão de Campo usa a mesma trava do posto, serializando a troca de dono. `app/escala/escopo.py:54-74`, `app/colaboradores/mixins.py:221-231`, `app/colaboradores/services/estrutura.py:210-222`
7. **Consumidores:** a mudança alcança dashboard, troca de plantão, rescisões, resolver, par relâmpago, gaveta e botão de cadastro x realidade. Supervisor com vínculo duplicado perdedor ou desligado perde alcance. Perfis amplos conservam seus ramos. `app/core/views.py:356`, `app/ponto/views_troca_de_plantao.py:49`, `app/folha/views_rescisao.py:30`, `app/chamados/services/resolver.py:113`, `app/ponto/services/par_relampago_na_lista.py:434`, `app/colaboradores/views.py:3247`, `app/escala/views.py:914`, `app/colaboradores/mixins.py:209-231`
8. **IA:** POST, proposta, intake e botão compartilham o predicado. Qualquer supervisor de posto que antes tivesse uma ação da união perde acesso, conforme decidido. Contas reais nessa situação [nao verificado]. `app/core/ia_acoes.py:69-71`, `app/core/views_ia.py:886-924`, `app/core/context_processors_ia.py:30-31`, `app/templates/base.html:300`
9. **Consultas:** B6. As quatro outras leituras possuem medição de crescimento por pessoa, ainda sem resultado observado. `app/escala/tests/test_escopo_do_supervisor.py:350-378`
10. **Testes:** reconferências usam mocks de retirada de posto, sem concorrência entre conexões. Perfis amplos são comparados entre si. Navegador abre HTML em disco e confere o endereço forjado pelo cliente Django. O teste C5 conserva suas asserções e adapta os dublês ao ramo amplo. `app/escala/tests/test_escopo_do_supervisor.py:238-255,331-348,396-449`, `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:99-106,151-192`
11. **Escopo:** nenhuma concessão nova de RBAC, alteração direta de motor, folha ou batida no diff fornecido. Os bloqueios decorrem dos caminhos alcançados pela autorização. Órfão novo específico [nao verificado]. `app/colaboradores/mixins.py:193-196`, `app/escala/escopo.py:13-74`

## NAO VERIFICADO

- RED, 22 mutantes, suíte, navegador com navegação HTTP real, tempos medidos e igualdade da frota antes/depois [nao verificado]. [nao verificado]
- Ferramentas do Haiku ausentes da implementação examinada. A obra está registrada como encerrada sem pouso. `app/docs/BACKLOG.md:3082`
- Confirmação independente do hash por Git indisponível nesta cópia [nao verificado].

## 27/12 15:33 · sessao db76a2824afc · COPILOTO-CONVERSA-POR-SESSAO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | commit 5a1a8ecff3a6fba61e6569fcb3bf131518a54cbb | proximo: certificar r_c3 e conferir teto com Ronald | onde: app/core/tests/test_copiloto_nao_guarda.py:185

**BLOQUEIOS**

Nenhum defeito no código certo demonstrado por porta de produção, conforme CLAUDE.md:166-173.

**FILA**

1. ESMERIL — permanece o retorno tardio após encerramento pelo ícone. app/templates/core/_copiloto.html:179-192
2. PROVA — recuperar a cobertura do histórico e do aviso no próprio documento restaurado. app/core/tests/test_copiloto_nao_guarda.py:195-210
3. Ronald — conferir a contagem do teto e atualizar o registro para duas voltas. app/docs/CORTES.md:2745; app/docs/BACKLOG.md:3076

**1. Delta.** Somente R6, conforme x_6. Todas as asserções foram mantidas textualmente, mas duas ficaram semanticamente mais fracas. O histórico e `respondeu` agora são conferidos após recarga, que reinicializa ambos. Uma falha isolada nessa limpeza durante `pageshow` fica mascarada. app/core/tests/test_copiloto_nao_guarda.py:190-210; app/templates/core/_copiloto.html:143-149,195

**2. Medição.** Sim. A leitura de `volta` ocorre imediatamente após o despacho síncrono. Sem o ouvinte, deve cair `assertFalse` da linha 203. Sem `limpar()`, deve cair a igualdade com texto vazio da linha 204. app/core/tests/test_copiloto_nao_guarda.py:195-204; app/templates/core/_copiloto.html:194-196. Execução dos mutantes [nao verificado].

**3. Término.** Sem PWA, a recarga explícita assegura o caminho para a segunda fase. Com PWA, são pedidas duas recargas na mesma tarefa. O código não demonstra que o Chromium sempre as consolida. Caso uma terceira carga ocorra após a remoção da chave, a sonda recomeça. app/static/pwa.js:431; app/core/tests/test_copiloto_nao_guarda.py:187-199. Ocorrência efetiva [nao verificado]. Há prazo externo de 120 segundos. app/core/tests/smoke_processo.py:14-34

**4. Isolamento.** Cada execução tem perfil próprio. R6 remove a chave antes de medir a segunda carga, e R3 compara suas próprias chaves em outra execução. app/core/tests/test_smoke_chromium.py:169-176; app/core/tests/test_copiloto_nao_guarda.py:125-139,187-191

**5. Corte.** Os requisitos funcionais e proibidos estão respeitados no x_7. Porém, somando inserções e remoções de produto, são 46 linhas, 19 inseridas e 27 removidas, diante do teto de 40. A divergência literal exige decisão de Ronald antes do pouso. app/templates/core/_copiloto.html:130-218; app/core/views_ia.py:893-899; app/docs/CORTES.md:2745; app/docs/LEIS.md:62

**NAO VERIFICADO**

Identidade Git independente, consolidação das recargas pelo Chromium, certificação do código certo, dezessete defeitos plantados, suíte e produção [nao verificado]. [nao verificado]

_7569 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
