# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 02:45** · publicado em **20/12/2026 02:45** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 02:45 · sessao d883df70724c · BO-ROTULO-FILA-DO-VERIF-RF2 · censo · origem=Code

RESUMO: achado | proximo: completar alcance por dia do fato e decidir o movimento GLPI | onde: app/api/views.py:1116

# Dossiê BO-ROTULO-FILA-DO-VERIF-RF2

## 1. Mapa

### Item 5 — Rótulo contextual na API

**Já faz parcialmente.** A cópia cb2 já consome o vocabulário compartilhado. O mapa literal mencionado em `medida.md` foi substituído por `rotulo_para_pessoa`. Persiste a omissão do contexto da pergunta. `app/api/views.py:988,1113-1116`.

Consequentemente, a divergência textual adicional dos 8.787 chamados relatada no anexo não pode ser atribuída à implementação atual. A equivalência entre a produção sondada e cb2 é [nao verificado].

| Caminho | Autoridade consultada |
|---|---|
| Detalhe local e GLPI | `app/chamados/views.py:223-240,291,584` |
| Meu Atendimento | `app/chamados/views.py:601-604` |
| Carga das perguntas por chamado | `app/chamados/services/fio.py:298-349` |
| Pergunta esperando texto | `app/chamados/services/fio.py:226-252` |
| Vitalidade C6 | `app/chamados/juizes.py:1595-1687,1707-1720` |
| Apresentação do rótulo | `app/chamados/services/verbos.py:162-167` |
| API | `app/api/views.py:989-1013,1090,1116` |

A API já carrega dois universos:

- `perguntas_do_fio`, produzido pela mesma carga dos detalhes web, utilizado pela disponibilidade de correção. `app/api/views.py:1005,1151`.
- `perguntas_por_chamado`, produzido da partição `pendentes + historico`, restringido a disputas abertas e agrupado pela âncora canônica. Suas perguntas já passaram pelo C6. `app/api/views.py:1006-1013`, `app/chamados/services/pergunta_no_app.py:65-79,106-118`.

**Por que o predicado ficou de fora?** O comentário registra a preocupação com as consultas à tranca e ao dia da pergunta. Essa preocupação possui fundamento no caminho frio do C6, que consulta competência, toque administrativo, classificação de falta e, conforme o caso, testemunha de materialização. `app/api/views.py:1114-1115`, `app/chamados/juizes.py:1092-1120,1595-1687`.

#### Contagem de consultas

| Alternativa | Consultas adicionais do rótulo |
|---|---:|
| Implementação atual | 0 |
| Chamar `aguarda_o_colaborador` sobre `perguntas_do_fio` ainda frias | Variável, podendo crescer por pergunta. |
| Chamar a mesma função sobre as instâncias já julgadas por `consulta_do_app`, com memo válido | 0, pela leitura estática do caminho. |

Fundamento: `app/chamados/juizes.py:936-976`, `app/chamados/models.py:5024-5056,5150-5163`, `app/chamados/services/pergunta_no_app.py:50-79`.

A carga das decisões já usa prefetch. O selo existente de memoização exige zero consultas na segunda e terceira avaliações da mesma pergunta. Outro selo exige exatamente **10 consultas para uma ou cinco perguntas**, no cenário de competência trancada e memo frio. `app/chamados/tests/test_selo_memo_pergunta_viva.py:170-181`, `app/chamados/tests/test_e3_v4_orm.py:86-99`.

Há uma diferença importante de universo. O fio carrega perguntas das disputas abertas eleitas por container. A consulta do app parte das perguntas vivas do colaborador, inclusive de disputas que podem ficar fora daquela eleição. `app/chamados/services/fio.py:137-183,260-349`, `app/chamados/services/pergunta_no_app.py:50-79`.

**Encaixe proposto:** usar a identidade das perguntas do cartão web e aproveitar as instâncias correspondentes já julgadas pela consulta do app. Assim, o predicado continua sendo `aguarda_o_colaborador`, com expectativa de **0 → 0 consultas adicionais** em uma mesma fotografia de leitura. A contagem integral do GET antes/depois e a equivalência em execução são [nao verificado].

#### Resolvido e fechado

**DECIDIDO PELA LEI: devem mostrar a espera quando existe pergunta viva, sem resposta, no universo visível do titular.**

A pergunta tem vida própria, julgada pelo C6. O corte FIO-LE-O-JUIZ determina que sua vitalidade depende do fato. A disputa fechada possui tratamento específico e suas perguntas ficam fora do fio do colaborador. `app/docs/CORTES.md:530,536`, `app/chamados/services/fio.py:321-344`.

O web já aplica essa regra:

- O rótulo contextual prevalece sobre qualquer `status_local`. `app/chamados/services/verbos.py:162-167`.
- Os dois detalhes apresentam a espera e o link de resposta ao titular. `app/templates/chamados/detalhe.html:38-51`, `app/templates/chamados/detalhe_local.html:45-58`.
- Meu Atendimento apresenta o formulário pela vitalidade da pergunta. O selo existente cobre inclusive destino cancelado com pergunta viva. `app/templates/chamados/partials/_card_atendimento.html:84-91`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:366-393`.

Portanto, os **425 resolvidos e 258 fechados, totalizando 683 chamados**, entram no alcance da cura contextual, conforme a medição fornecida em `medida.md`, item 5 (referência `mede.py:22-32`).

A autorização para responder ao questionário tem porta própria, independente do campo `pode_responder` do chamado. `app/api/views.py:1122,2540-2594`.

### Item 4 — Movimento oferecido e recusado

**Já faz no servidor.** `pode_transicionar` delega a geometria de estados ao motor. O seletor compartilha apenas os nomes dos movimentos. `app/chamados/models.py:133-165`, `app/chamados/templatetags/chamados_tags.py:98-108`.

O caminho local atravessa:

1. Perfil e autorização por área. `app/colaboradores/mixins.py:154-179`, `app/chamados/utils.py:68-81`.
2. Resposta livre do detalhe ou resposta rápida do fio/modal. `app/chamados/services/acoes_chamado.py:292-339`, `app/chamados/services/fio.py:980-1005`.
3. `transicionar_com_pauta`. `app/chamados/services/fecho_runtime.py:146-190`.
4. Matriz humana, guardas do model e escritor único. `app/chamados/catalogo/motor.py:100-108,140-155`, `app/chamados/models.py:143-289`.

As guardas adicionais incluem justificativa pendente, disputa viva, pergunta ancorada viva e premissa do furo ainda irregular. A oferta obtida apenas da matriz resolve a divergência de estado/perfil, preservando a necessidade dessas guardas. `app/chamados/models.py:168-231`.

A mensagem pode ser gravada antes de a transição ser recusada. `app/chamados/services/acoes_chamado.py:297-337`, `app/chamados/services/fio.py:990-1002`.

**GLPI:** o formulário anuncia quatro movimentos. Seu POST consome `conteudo` e chama exclusivamente `adicionar_followup`, cuja requisição ao GLPI contém comentário. Há ainda uma divergência de identidade a cobrir no RED: o formulário passa o PK local, enquanto a rota recebe `ticket_id`. `app/templates/chamados/detalhe.html:127-140`, `app/chamados/urls.py:13`, `app/chamados/views.py:304-339`, `app/chamados/glpi_client.py:219-230`.

## 2. Censo fechado

### Produtores e consumidores de `status_display`

| Papel | Arquivo e linha |
|---|---|
| Produtor de chamados v2 | `app/api/views.py:1116` |
| Produtor de ausências | `app/api/views.py:1846` |
| Produtor de histórico de justificativas | `app/api/views.py:2019` |
| Produtor de férias | `app/api/views.py:2171` |
| Produtor de benefícios | `app/api/views.py:2204` |
| Consumidor, teste dos sete estados e mutação do vocabulário | `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:72-90` |
| Consumidor, contrato AST do serializador | `app/folha/tests/test_os6_botao_do_dia_c6.py:300-325` |
| Consumidor, contrato de ausências | `app/api/tests/test_a4_ausencia_aberta_api.py:92-103` |

A varredura por `status_display`, `statusDisplay` e `StatusDisplay`, incluindo arquivos ocultos e ignorados, encontrou esses produtores e consumidores diretos. O contrato HTTP dos chamados está em `app/api/urls.py:73`. A v1 retorna 410 e redirecionamento informativo para a v2. `app/api/views.py:867-872`.

Código-fonte nativo Android/iOS e contrato OpenAPI contendo esse campo não foram encontrados na cópia. Existe referência a repositório nativo separado. O consumo efetivo e a apresentação do campo nos clientes distribuídos são [nao verificado]. `app/docs/[nome]-IOS-PASSO6.md:383-386`.

### Todos os seletores `novo_status`

| Arquivo | Destinos fixos atuais | Condição de apresentação |
|---|---|---|
| `app/templates/chamados/detalhe_local.html:374-404` | 4 | Gestor autorizado pela área |
| `app/templates/chamados/detalhe.html:122-145` | 4 | Gestor, chamado diferente de fechado |
| `app/templates/chamados/fio_colaborador.html:256-280` | 3 | Local, diferente de fechado, área autorizada |
| `app/templates/chamados/partials/modal_fio.html:693-719` | 3 | Local, diferente de fechado, área autorizada e fora do modo benefício |
| `app/templates/chamados/partials/painel_chamado_turno.html:64-86` | 3 | Diferente de fechado, em painel restrito a gestor |

Os quatro destinos são `em_analise`, `resolvido`, `fechado`, `aberto`. Os seletores de três omitem `aberto`. Todos consomem `opcao_mover`. `app/chamados/services/verbos.py:125-146`, `app/chamados/templatetags/chamados_tags.py:98-108`.

Existem ainda dois exemplares históricos em fixtures:

- `app/chamados/tests/fixtures/rota_b_legacy/detalhe_local.html:393-398`.
- `app/chamados/tests/fixtures/rota_b_legacy/modal_fio.html:696-701`.

O selo atual fixa os conjuntos e a ordem dos cinco seletores e inspeciona o DOM após JavaScript, inclusive GLPI disponível/indisponível, Central, turnos abertos e modo benefício. Precisará acompanhar a mudança da regra de oferta. `app/chamados/tests/test_bo_rotulo_encerrado.py:72-80,136-143,369-417`.

### Demais arquivos de contratos lidos

| Arquivo | Contrato relevante |
|---|---|
| `app/api/tests/test_chamados_v2_destino.py:55-81` | Destino, fallback para pai e correção em terminal |
| `app/api/tests/test_api_chamado_anexo_pendente.py:42-54` | Oferta de anexo |
| `app/api/tests/test_f2_teto_consultas_app.py:48-61` | Teto de consultas das perguntas |
| `app/chamados/tests/test_e3_v4_orm.py:42-99` | Partição C6 e custo |
| `app/chamados/tests/e3_mutantes.py:44-51` | Mutações que retiram C6 ou respondidas da API |
| `app/chamados/tests/test_e3_leitores_fio_disputa.py:149-170` | Disponibilidade de correção |
| `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:395-479,552-566,728-737` | Eleição, titularidade, disputa externa e ordem |
| `app/chamados/tests/test_c1_janela_colab.py:1-7` | Janela única |
| `app/chamados/tests/test_c2_endpoints_janela.py:59-84` | Contrato AST da janela |
| `app/chamados/tests/test_o318_dia_misto_projecao_por_marco.py:235-248` | Projeção compartilhada |
| `app/chamados/tests/test_rotulo_do_estado_um_nome.py:144-164,350-447` | Rótulo contextual, destino e porta |
| `app/chamados/tests/test_e3_item1b.py:90-103` | Instante sem texto |
| `app/chamados/tests/test_f6_u7b_aguardando_so_vivas.py:25-42` | Pergunta morta |
| `app/chamados/tests/test_motor_invariantes.py:27-35` | Paridade model/motor |
| `app/chamados/tests/test_transicoes.py:57-92` | Matriz humana |
| `app/chamados/tests/test_paridade_fio_modal_f8.py:38-54` | POST efetivo nos gêmeos |
| `app/folha/tests/test_os6_botao_do_dia_c2.py:98-103` | Disponibilidade do formulário |
| `app/ponto/tests/test_contract_no_batida_date.py:151-152` | Data usada para ordenação |

## 3. Leis herdadas

| Lei | Obrigação nesta obra |
|---|---|
| L-001, L-002 | Cura na origem e leitura da mesma autoridade. `CLAUDE.md:11-16` |
| L-003 | Medição pela autoridade real. `CLAUDE.md:28-29` |
| L-007 | Escritor único e trilha do ato. `CLAUDE.md:23-26` |
| LEIS-UI L2 | Oferta e ação consultam a mesma função. `app/docs/LEIS-UI.md:23-27` |
| LEIS-UI L4 | Sem ação disponível, sem controle que a prometa. `app/docs/LEIS-UI.md:39-54` |
| LEIS-UI L7 | Vocabulário compartilhado. `app/docs/LEIS-UI.md:77-85` |
| L-130 | Resposta exige instante e texto não vazio. `app/docs/LEIS.md:153` |
| FIO-LE-O-JUIZ | Vida pelo C6, com tratamento distinto entre acervo administrativo e fio do titular. `app/docs/CORTES.md:530,536` |
| Âncora única | Destino primeiro, container na ausência de destino. `app/chamados/services/fio.py:98-119` |
| Tranca C7 | Tranca viva cala a pergunta, ressalvado toque humano posterior. `app/chamados/juizes.py:1092-1120,1220-1227` |
| Entrada de obra | Necessidade da cura, colaboradores e dias medidos e insuficiência da saída simples. `CLAUDE.md:233-239` |

## 4. Contrato de entrada e alcance

| Dimensão | Item 5 | Item 4 |
|---|---|---|
| Fonte | C6, espera do titular, âncora e janela. `app/chamados/services/fio.py:98-119,226-252` | Motor, perfil efetivo e autorização contextual. `app/chamados/models.py:133-165`, `app/chamados/utils.py:68-81` |
| Unidade | Chamado distinto, colaborador distinto e par colaborador/dia do fato | Chamado, gestor, superfície e destino oferecido/recusado |
| Universo | Chamados visíveis do colaborador, com perguntas ancoradas. `app/chamados/services/janela_colab.py:43-73` | Seletores efetivamente renderizados, conforme condições do censo |
| Exclusões | Silenciados, módulos internos, chamados fora da janela sem exceção de pergunta e perguntas de disputas fechadas. `app/chamados/services/janela_colab.py:29-73`, `app/chamados/services/fio.py:321-325` | Destinos ausentes na superfície, áreas sem autorização e controles suprimidos |

**Medição fornecida:**

- Item 5 — 380 de 501 colaboradores, 3.687 de 8.787 chamados, incluindo 683 resolvidos/fechados. Os 3.434 pares medidos utilizam criação, e o total por dia do fato permanece [nao verificado]. `medida.md`, item 5 (referência `mede.py:22-32`).
- Item 4 — 39.306 de 45.031 chamados com divergência potencial para gestor comum. A sonda exclui o próprio estado e inclui acervo que pode ficar fora dos seletores. Colaboradores distintos, dias, cliques recusados e alcance GLPI [nao verificado]. `medida.md`, item 4 (referência `mede.py:17-19`).

O dia deve ser obtido por `dia_do_fato`, com ausência de data declarada quando indeterminável. `app/chamados/juizes.py:90-139`.

Dinheiro errado já exportado [nao verificado].

**Entrada:** item 5 ultrapassa o limiar de dez colaboradores. Ambos permanecem condicionados à medição exigida pela lei de entrada. `CLAUDE.md:233-239`.

## 5. Matriz RED — resposta da regra antes do código

### Item 5

| RED | Caso | Resposta esperada pela lei |
|---|---|---|
| 5.1 | Aberto ou em análise, pergunta viva sem resposta | `Falta a sua resposta`. `app/chamados/services/verbos.py:162-167` |
| 5.2 | Resolvido ou fechado, mesma pergunta | `Falta a sua resposta`, com código de estado preservado. `app/chamados/services/fio.py:602-604`, `app/chamados/services/verbos.py:162-167` |
| 5.3 | Viva com instante e texto | Rótulo normal do estado. `app/chamados/juizes.py:1745-1755` |
| 5.4 | Viva com instante e texto vazio, ou texto sem instante | Espera contextual. `app/chamados/services/fio.py:240-252` |
| 5.5 | Duas vivas, apenas uma respondida | Espera até a última resposta. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:350-364` |
| 5.6 | Morta, validada ou absolvida pelo C6 | Rótulo normal. `app/chamados/juizes.py:1595-1665` |
| 5.7 | Trancada sem toque / após toque, ainda viva | Primeiro sem espera, segundo com espera. `app/chamados/juizes.py:1092-1120,1220-1227` |
| 5.8 | Destino distinto do container | Espera somente no cartão de destino. `app/chamados/services/fio.py:98-119` |
| 5.9 | Pergunta sem destino | Espera no container. `app/chamados/services/fio.py:117-119` |
| 5.10 | Pergunta viva de disputa fechada | Fora da espera do titular. `app/chamados/services/fio.py:321-325` |
| 5.11 | Disputas concorrentes ou eleição externa | Rótulo conforme o universo real do cartão e titularidade preservada. `app/chamados/services/fio.py:137-183,260-349` |
| 5.12 | Uma e cinco perguntas, mesma fotografia | Acréscimo de zero consultas pela reutilização do memo válido. `app/chamados/tests/test_selo_memo_pergunta_viva.py:170-181` |

### Item 4

A matriz geométrica esperada para gestor comum, considerando os destinos do detalhe local, é a seguinte. `app/chamados/catalogo/motor.py:100-108,140-155`.

| RED | Origem | Destinos permitidos |
|---|---|---|
| 4.1 | Aberto | Em análise, resolvido, fechado |
| 4.2 | Em análise | Resolvido, fechado, aberto |
| 4.3 | Resolvido | Em análise, fechado |
| 4.4 | Fechado | Nenhum |
| 4.5 | Cancelado ou superado | Nenhum |
| 4.6 | Registrado | Em análise, fechado |

Para fio, modal e painel de turno, aplicar a interseção com os três destinos dessas superfícies. `app/templates/chamados/fio_colaborador.html:269-274`, `app/templates/chamados/partials/modal_fio.html:707-712`, `app/templates/chamados/partials/painel_chamado_turno.html:75-79`.

| RED | Caso | Resposta esperada pela lei |
|---|---|---|
| 4.7 | [nome] em fechado | Destinos distintos permitidos pela matriz, sujeitos às guardas. `app/chamados/catalogo/motor.py:148-155` |
| 4.8 | Mesmo estado, inclusive admin TI | Opção ausente. POST direto recusado. `app/chamados/catalogo/motor.py:148-149` |
| 4.9 | Gestor de outra área | Movimento indisponível. `app/chamados/utils.py:68-81`, `app/docs/LEIS-UI.md:39-54` |
| 4.10 | Justificativa pendente, disputa viva ou furo irregular | Recusa pela guarda existente. `app/chamados/models.py:168-231` |
| 4.11 | Movimento permitido e premissas satisfeitas | POST efetivamente altera o estado pela porta canônica. `app/chamados/services/fecho_runtime.py:146-190` |
| 4.12 | Assumir apuração | Continua em `COBRANCA`. Manual deve ensinar esse resultado. `app/chamados/catalogo/motor.py:29`, `app/templates/core/manual.html:209-210` |
| 4.13 | GLPI com PK local diferente do ID externo | Comentário chega ao ticket correto. Qualquer movimento anunciado possui efeito autorizado. `app/chamados/urls.py:13`, `app/chamados/glpi_client.py:219-230`, `app/docs/LEIS-UI.md:39-54` |

Execução dos REDs [nao verificado].

## 6. Padrões

- **Item 5 — Single Source of Truth / Aggregate Root**, associado a **Identity Map** para aproveitar as instâncias já julgadas. `app/docs/GLOSSARIO.md:11,31`, `app/docs/PLANO-PADROES.md:44-49`.
- **Item 4 — Policy Enforcement Point / Policy Decision Point**, com **Single Writer Principle** no movimento efetivo. `app/docs/GLOSSARIO.md:12,33`.

## 7. Arquivos que o construtor tocaria

**Item 5:**

- `app/api/views.py:989-1013,1116`.
- `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:72-90`.
- `app/folha/tests/test_os6_botao_do_dia_c6.py:300-325`, cujo ambiente AST precisa fornecer qualquer nova dependência do serializador.
- Selo de consultas específico do GET v2, seguindo `app/chamados/tests/test_e3_v4_orm.py:86-99`.

**Item 4:**

- `app/chamados/templatetags/chamados_tags.py:98-108`.
- Os cinco templates enumerados no censo.
- `app/chamados/views.py:304-339,377-386`, pela porta GLPI e preparação do painel de turno.
- `app/templates/core/manual.html:209-210`.
- `app/chamados/tests/test_bo_rotulo_encerrado.py:72-80,136-143,404-417`.

A necessidade de alterar o cliente GLPI depende da decisão abaixo.

**Fatias sem arquivo em comum: sim.** O item 5 consegue consumir o serviço existente pela API. O item 4 concentra a oferta dos movimentos nos templates, tag e portas web. O teste compartilhado do vocabulário pode conservar sua prova do manual se os quatro nomes continuarem documentados com as condições corretas. `app/api/views.py:1005,1116`, `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:159-173`.

## 8. Perguntas de lei

**Item 5: 0. Item 4 local: 0.**

**Item 4 GLPI: 1**, caso se mantenha o requisito do anexo de efetivar o movimento anunciado.

1. **O movimento do chamado GLPI deve existir como transição local, transição também no ticket externo, ou a superfície deve oferecer somente comentários?**

   Leis candidatas lidas:

   - LEIS-UI L2 e L4 determinam que a oferta corresponda à ação real. Resolvem a retirada do controle inoperante, mas não instituem uma ação de alteração externa. `app/docs/LEIS-UI.md:23-54`.
   - L-007 determina escritor único para o estado local. Não define a coordenação com um segundo sistema. `CLAUDE.md:23-26`.
   - O motor define os estados e movimentos locais. O cliente GLPI possui vocabulário próprio de seis estados externos. `app/chamados/catalogo/motor.py:19-32,100-108`, `app/chamados/glpi_client.py:126-153`.
   - O backlog registro BO-ROTULO-GLPI-SELETOR-MORTO assinala aval próprio para a mudança da oferta. `ap

[truncado em 20000 de 20822 caracteres]

## 20/12 02:37 · sessao 3b31fda9a4ed · BO-ROTULO-FILA-DO-VERIF-RF2 · sonda · origem=Code

RESUMO: achado | proximo: completar medição por colaborador e dia do fato | onde: CLAUDE.md:233

### Item 1 — Estado desconhecido

**Zero** chamados fora de `ESTADOS`, entre 45.031 chamados examinados. Todos pertencem aos sete estados oficiais. `mede.py:15-16` (anexo), `app/chamados/catalogo/motor.py:19-20`.

**Subestimação:** filtros desconhecidos utilizados em PDFs já emitidos ficaram fora da sonda. `app/relatorios/views.py:946-975`, `app/relatorios/models.py:59-63`. Ocorrências em produção [nao verificado].

### Item 4 — Destinos oferecidos e recusados

Resultado para gestor comum, excluindo o próprio estado, conforme `mede.py:17-19` (anexo) e `app/chamados/catalogo/motor.py:140-155`.

| Estado | Destinos recusados | Chamados |
|---|---|---:|
| Aberto | Nenhum | 3.762 |
| Em análise | Nenhum | 1.963 |
| Resolvido | aberto | 23.877 |
| Fechado | em_analise, resolvido, aberto | 13.368 |
| Cancelado | em_analise, resolvido, fechado, aberto | 957 |
| Registrado | resolvido, aberto | 997 |
| Superado | em_analise, resolvido, fechado, aberto | 107 |
| **Total com divergência** | | **39.306** |

- **Superestimação:** o censo inclui todo o acervo desses estados. A exposição ao seletor depende da superfície, da área autorizada e do perfil. O fio e o modal oferecem três destinos, e o detalhe oferece quatro. `app/templates/chamados/detalhe_local.html:374-397`, `app/templates/chamados/fio_colaborador.html:258-274`, `app/templates/chamados/partials/modal_fio.html:693-712`.
- **Subestimação:** a sonda exclui a transição para o próprio estado, também oferecida e recusada, e ignora as guardas adicionais de transição do model. `mede.py:18` (anexo), `app/chamados/catalogo/motor.py:148-149`, `app/chamados/models.py:143-203`.
- O formulário GLPI também oferece mudança de estado, mas seu endpoint consome somente a mensagem. `app/templates/chamados/detalhe.html:127-140`, `app/chamados/views.py:304-339`.

Colaboradores distintos, dias do fato e tentativas efetivamente recusadas [nao verificado].

### Item 5 — Divergência API/web

**380 colaboradores e 3.687 chamados** com espera contextual omitida pela API, entre 501 colaboradores sondados e 8.787 chamados visíveis. `mede.py:22-32` (anexo).

| Estado | Chamados divergentes |
|---|---:|
| Aberto | 2.026 |
| Em análise | 978 |
| Resolvido | 425 |
| Fechado | 258 |
| **Total** | **3.687** |

Colaboradores distintos por estado [nao verificado].

**Achado adicional na cópia:** a API ainda utiliza um mapa literal em `status_display`. Os sete estados apresentam diferenças textuais em relação ao vocabulário web, mesmo sem pergunta pendente. Portanto, a comparação literal dos rótulos alcançaria os **8.787 chamados** sondados, dos quais 3.687 perdem especificamente a espera contextual. `app/api/views.py:1113-1116`, `app/chamados/services/verbos.py:114-122,162-167`.

- **Subestimação:** os outros 5.100 chamados do recorte também apresentam divergência textual pela implementação da cópia. O universo de colaboradores sem disputa aberta ficou fora da sonda. `mede.py:22-30` (anexo), `app/api/views.py:993-1004,1113-1116`.
- Os **3.434 pares colaborador/dia** utilizam a data de criação. A quantidade de dias do fato pode estar subestimada ou superestimada. `mede.py:30` (anexo), `app/chamados/juizes.py:90-134`.

Exibição efetiva pelos aplicativos nativos e equivalência da versão servida em produção com a cópia [nao verificado].

### Item 9 — Dois relógios

Às 02:34:49, havia **5.523** chamados na fila, **zero entradas e zero saídas** no minuto seguinte e **202** chamados em cobrança com silêncio futuro. `mede.py:20-21` (anexo).

Se um silêncio vencer entre os dois relógios, o chamado pode receber aviso na mesma passada, caso o SLA já esteja vencido no instante inicial. Na passada seguinte será novamente avaliado, desde que permaneça na fila. O aviso depende de vencimento, ausência de aviso anterior, corte do passivo e teto de 20 escaladas. `app/chamados/services/painel.py:188-190`, `app/chamados/services/sla.py:13-45`, `app/chamados/management/commands/alertar_chamados_sla.py:25-52`.

**Limitação:** um minuto superestima a janela da corrida entre as duas leituras e uma única fotografia subestima a exposição acumulada. A sonda tampouco aplica as guardas do aviso. Ocorrência real dessa corrida [nao verificado].

### Decisão pela ENTRADA-DE-OBRA

| Item | Decisão | Número decisório |
|---|---|---|
| 1 | Saída simples | 0 estados desconhecidos no acervo. |
| 4 | Obra condicionada | 39.306 chamados. Colaboradores distintos [nao verificado]. |
| 5 | Obra pelo alcance medido, entrada condicionada à medição dos dias do fato | 380 colaboradores, acima do limiar de 10. |
| 9 | Saída simples no recorte observado | 0 entradas em um minuto. Alcance acumulado [nao verificado]. |

Fundamento das decisões: `CLAUDE.md:233-239`, `mede.py:15-32` (anexo).

Dinheiro errado já exportado, para os quatro itens [nao verificado]. Nenhuma entrada de obra reúne ainda todas as provas exigidas por `CLAUDE.md:233-239`.

## 20/12 02:33 · sessao 8c0aec19697e · BO-ROTULO-FILA-DO-VERIF-RF2 · leitura · origem=Code

RESUMO: achado | proximo: medir alcance e registrar as saidas simples, sem abrir construtor | onde: CLAUDE.md:233

## 1. Entrada de obra

A lei exige três condições cumulativas. O sistema ainda precisa da cura, o impacto precisa estar medido e uma solução simples na origem precisa ser insuficiente. Abaixo de 10 colaboradores, sem dinheiro errado já exportado, cabe saída simples. `CLAUDE.md:233-239`.

O dado fornecido não contém contagens de colaboradores, dias afetados ou diferenças financeiras em produção. **Nenhuma entrada de obra está demonstrada neste momento.** [nao verificado]

Para as sondas abaixo, contar colaboradores distintos, pares colaborador/dia do fato e chamados distintos. O dia deve vir de `dia_do_fato`, sem inventar uma data quando ela for desconhecida. `app/chamados/juizes.py:90-134`, `CLAUDE.md:28-29`.

## 2. Exame dos nove itens, agrupados pela origem

### Grupo A — Vocabulário e apresentação (1, 3, 6, 7 e 8)

**FILA 1 — Estado desconhecido vira Encerrado**

- **Já faz?** Parcialmente. O motor recusa estados desconhecidos, mas o rótulo apresenta `Encerrado` para estado vazio ou fora do mapa. A API pode entregar esse texto acompanhado de `pode_responder=True`. `app/chamados/catalogo/motor.py:125-138`, `app/chamados/services/verbos.py:162-176`, `app/api/views.py:1113-1122`.
- **Quanto afeta?** Titular do chamado, leitor do histórico HTML e PDF. O filtro GET do PDF aceita inclusive código desconhecido sem chamado correspondente. `app/templates/relatorios/historico_chamados.html:122`, `app/relatorios/views.py:946-975`, `app/relatorios/pdf_chamados.py:88`.
- **Sonda:** levantar estados fora de `ESTADOS`, contar chamados, colaboradores e dias alcançados pela janela do aplicativo. Conferir também PDFs emitidos com filtros desconhecidos, pelo `filtros_json`. `app/chamados/services/janela_colab.py:67-73`, `app/relatorios/models.py:59-63`. Resultado [nao verificado].
- **Cabe na origem?** Sim. Rótulo explícito de estado desconhecido em `verbos.py` e validação do filtro na entrada do relatório. O motor já contém a autoridade dos estados válidos. `app/chamados/services/verbos.py:162-176`, `app/chamados/catalogo/motor.py:125-138`.

**FILA 3 — Manual mistura as superfícies**

- **Já faz?** A Central distingue o verbo administrativo, o detalhe apresenta a espera do colaborador e o registro apresenta o desfecho. O manual ainda mistura esses públicos e anuncia um seletor retirado da Central. `app/chamados/services/verbos.py:149-176`, `app/templates/core/manual.html:202,275-290`, `app/templates/chamados/painel_gestao.html:145-156`.
- **Quanto afeta?** Usuários autenticados que consultam o manual, especialmente DP e supervisão. `app/core/views.py:329-331`. Sonda de acessos ao manual e colaboradores/dias dos chamados posteriormente atendidos por esses usuários. Exposição efetiva [nao verificado].
- **Cabe na origem?** Sim. Corrigir a descrição das três superfícies e dos filtros existentes no manual. `app/templates/core/manual.html:199-202,249-260,275-295`.

**FILA 6 — Carimbo e rodapé do detalhe local**

- **Já faz?** O detalhe GLPI já apresenta `Encerrado em` e `Este chamado está encerrado.`. A casca local conserva as duas expressões antigas. `app/templates/chamados/detalhe.html:61,153`, `app/templates/chamados/detalhe_local.html:68,414`.
- **Quanto afeta?** Quem abre o detalhe local de chamados encerrados. O carimbo representa a saída da vida e pode ser preservado na passagem de resolvido para fechado. `app/chamados/models.py:233-280`. Sonda dos chamados com `resolvido_em` e dos fechados que alcançam o rodapé, por colaborador e dia do fato. Acessos efetivos [nao verificado].
- **Cabe na origem?** Sim. Acerto dos dois textos. `app/templates/chamados/detalhe_local.html:68,414`.

**FILA 7 — Código cru no calendário**

- **Já faz?** O produtor ainda entrega `status_local` diretamente ao tooltip. Também existe o valor especial `cadastro` para chamados agrupados. `app/colaboradores/services/calendario.py:547-567`, `app/templates/colaboradores/partials/_calendario_grade.html:120`.
- **Quanto afeta?** Gestores que consultam calendário e gaveta de diagnóstico. `app/colaboradores/views.py:2082-2117`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:37`. Sonda das grades que efetivamente apresentam `ticket_falta`, contando colaboradores e datas das células. Resultado [nao verificado].
- **Cabe na origem?** Sim. O tooltip pode consumir o vocabulário existente, preservando o significado específico de `cadastro`. `app/chamados/services/verbos.py:149-176`, `app/colaboradores/services/calendario.py:560-567`.

**FILA 8 — Tooltips literais**

- **Já faz?** Ainda existem três ocorrências de `Em analise` associadas à data de uma mensagem, à área responsável e à distância do posto. `app/templates/chamados/detalhe.html:106`, `app/templates/chamados/fio_colaborador.html:229`, `app/templates/chamados/partials/_relatorio_geo.html:22`.
- **Quanto afeta?** Leitores do detalhe GLPI, gestores no fio e leitores do relatório geográfico. O último componente atende também ao modal. `app/templates/chamados/detalhe_local.html:258`, `app/templates/chamados/partials/modal_fio.html:540`. Sonda dos chamados e dias que renderizam cada uma dessas três condições. Exposição efetiva [nao verificado].
- **Cabe na origem?** Sim. Retirar o estado indevido dos tooltips ou descrever o próprio dado apresentado. `app/docs/LEIS-UI.md:77-85`.

**Lei do grupo:** L-001 e L-002, fonte única e testemunha leitora. LEIS-UI § L7, vocabulário compartilhado. `CLAUDE.md:11-16`, `app/docs/LEIS-UI.md:77-85`.

### Grupo B — Movimentos e instruções operacionais (4)

**FILA 4 — Movimento oferecido diverge do permitido**

- **Já faz?** O servidor já valida transições pela matriz central. Entretanto, os seletores oferecem destinos fixos, inclusive `aberto` como Reabrir. Para gestor comum, a transição de `resolvido` para `em_analise` é permitida e a transição para `aberto` é recusada. `app/chamados/models.py:133-165`, `app/chamados/catalogo/motor.py:102-108,140-155`, `app/templates/chamados/detalhe_local.html:392-397`.
- O manual também promete saída da fila ao assumir a apuração, embora `em_analise` continue em `COBRANCA`. `app/templates/core/manual.html:209-210`, `app/chamados/catalogo/motor.py:29`.
- **Achado adicional da mesma classe:** o formulário GLPI oferece os movimentos, mas seu endpoint apenas envia followup ao GLPI. O POST de `novo_status` não é consumido nesse caminho. `app/templates/chamados/detalhe.html:127-140`, `app/chamados/urls.py:13`, `app/chamados/views.py:304-339`.
- **Quanto afeta?** DP, gestores e titulares dos atendimentos cuja transição esperada não ocorreu. A resposta livre local pode gravar mensagem e realizar a tentativa de transição em seguida. `app/chamados/services/acoes_chamado.py:296-339`. Sonda dos destinos oferecidos versus `pode_transicionar`, por perfil, chamado, colaborador e dia. Medir separadamente tentativas recusadas e uso do formulário GLPI. Resultado [nao verificado].
- **Cabe na origem?** A instrução do manual admite acerto simples. A divergência operacional exige que a oferta consulte a autoridade da transição e que o formulário execute a ação prometida. `app/docs/LEIS-UI.md:23-37,39-54`.

**Lei do grupo:** LEIS-UI L2 e L4, tela e ação consultam a mesma função e botão só existe quando age. L-007, escritor único. `app/docs/LEIS-UI.md:23-54`, `CLAUDE.md:23-26`.

### Grupo C — Contexto da pergunta pendente (5)

**FILA 5 — API perde a espera específica**

- **Já faz?** O detalhe web e Meu Atendimento já usam a espera contextual. A API continua chamando `rotulo_para_pessoa` apenas com o estado. `app/chamados/views.py:223-240`, `app/chamados/services/fio.py:602-604`, `app/api/views.py:1116`.
- A API já recebe tanto `perguntas_do_fio` quanto a partição `pendentes/historico`. O juiz de vitalidade e a autoridade da resposta também existem. `app/api/views.py:989-1013,1151`, `app/chamados/services/pergunta_no_app.py:65-79,106-118`, `app/chamados/juizes.py:1707-1720,1745-1753`.
- **Quanto afeta?** Titulares de chamados visíveis com pergunta viva ainda aguardando texto. Sonda de divergência entre os rótulos produzidos pela API e pelo detalhe para o mesmo chamado, agrupando pela âncora canônica e contando colaboradores e datas das perguntas. `app/chamados/services/fio.py:98-117,226-252`. Quantidade e apresentação nos clientes nativos [nao verificado].
- **Cabe na origem?** Cadastro e texto fixo são insuficientes. Cabe reutilizar o contexto já carregado e a autoridade existente. Equivalência integral dos universos e custo em consultas [nao verificado].

**Lei do grupo:** L-002 e L-130. Uma autoridade para vitalidade e uma para resposta composta por instante e texto. `CLAUDE.md:14-16`, `app/chamados/juizes.py:1707-1720,1745-1753`.

### Grupo D — SLA (2 e 9)

**FILA 2 — Referência temporal implícita**

- **Já faz?** Sim, quanto à conta. O prazo parte da última resposta do DP ou da abertura, se nunca houve resposta. A reabertura limpa `resolvido_em` e restaura a urgência. `app/chamados/services/sla.py:17-39`, `app/chamados/models.py:281-286`.
- A frase permanece ambígua na nota e no push. `app/chamados/management/commands/alertar_chamados_sla.py:40-52`.
- **Quanto afeta?** DP, [nome] e setores com competência DP que recebem o push. `app/chamados/push_utils.py:64-83`. Sonda dos avisos persistidos, separando referência na abertura e referência na última resposta, com colaboradores e dias dos chamados. `app/chamados/services/sla.py:17-23,42-45`. Resultado [nao verificado].
- **Cabe na origem?** Sim. Explicitar na frase qual instante inicia a contagem, preservando a chave da ocorrência e a deduplicação. `app/chamados/services/nota.py:62-65,96-109`.

**FILA 9 — Dois relógios no SLA**

- **Já faz?** O parâmetro `agora` já existe em `qs_na_fila`, porém o cron não o repassa. `app/chamados/services/painel.py:158-190`, `app/chamados/management/commands/alertar_chamados_sla.py:25-32`.
- A mesma omissão está em `vencidos_na_fila`. A Central também seleciona a fila antes de capturar `agora_sla`. `app/chamados/services/sla.py:56-65`, `app/chamados/services/painel.py:212,345,375-378`.
- **Quanto afeta?** DP, destinatários do push e leitores dos contadores. O candidato é o chamado cujo silêncio vence entre a captura do primeiro instante e a seleção da fila. Sonda comparando os universos de `qs_na_fila` nos dois instantes e aplicando `sla.vencido` e `sla.ja_avisado`, inclusive corte do passivo e teto da passada. `app/chamados/management/commands/alertar_chamados_sla.py:25-39`. Colaboradores, dias e ocorrências reais [nao verificado].
- **Cabe na origem?** O parâmetro existente resolve a inconsistência quando recebe o instante da borda. Aviso textual não resolve a corrida temporal. `app/chamados/services/painel.py:188-190`.

**Lei do grupo:** L-002 e L-128, Clock Injection. O relógio é lido uma vez na borda e entregue ao julgamento. `app/docs/PLANO-PADROES.md:97-104`.

## 3. Dinheiro e documentos já emitidos

Para os **nove itens**, dinheiro errado já exportado em produção [nao verificado].

Os itens puramente textuais têm efeito direto de apresentação nos caminhos examinados. Os itens 4, 5 e 9 podem interferir no atendimento, na percepção da cobrança ou no momento do aviso. `app/chamados/services/verbos.py:162-176`, `app/chamados/services/acoes_chamado.py:296-339`, `app/api/views.py:1116`, `app/chamados/management/commands/alertar_chamados_sla.py:25-52`.

A sonda financeira deve cruzar os colaboradores/dias atingidos com as competências exportadas e o conteúdo preservado do TXT, apurando eventual diferença pela regra vigente. O PDF de histórico possui registro auditável próprio. `app/folha/models.py:75-86`, `app/relatorios/models.py:12-63`.

## 4. Tabela de decisão

**Obra condicionada** significa candidata técnica cuja entrada depende da medição exigida em `CLAUDE.md:233-239`.

| Item | Veredito | Sítio da origem | Quem mais lê | Caso RED proposto |
|---|---|---|---|---|
| 1 | Saída simples | `verbos.py:162-176`, `relatorios/views.py:946` | API, histórico HTML/PDF, tags e pauta de resposta tardia (`resposta_tardia.py:61-64`) | Vazio e código desconhecido recebem identificação honesta. Filtro inválido recebe tratamento explícito. Sete estados válidos preservados. |
| 3 | Saída simples | `templates/core/manual.html:202,275-295` | Central `painel.py:383-384`, histórico `historico_chamados.html:122` | Manual descreve corretamente Registro, Encerrado e Encerrado · Resolvido nas respectivas superfícies. |
| 6 | Saída simples | `detalhe_local.html:68,414` | Casca GLPI `detalhe.html:61,153` | Fechado com carimbo apresenta os mesmos textos de encerramento nas duas cascas. |
| 7 | Saída simples | `calendario.py:556-567` | Calendário e gaveta `_calendario_grade.html:120`, `_drawer_diagnostico.html:37` | Chamado em análise ganha rótulo humano. Agrupamento de cadastro preserva seu significado. |
| 8 | Saída simples | `detalhe.html:106`, `fio_colaborador.html:229`, `_relatorio_geo.html:22` | Detalhe local e modal `modal_fio.html:540` | Tooltips de data, área e distância deixam de afirmar um estado indevido. |
| 4 | Obra condicionada; manual com saída simples | `catalogo/motor.py:125-155`, `models.py:133-165` | Detalhes, fio, modal e painel de turno (`chamados_tags.py:98-108`) | Gestor comum pode retomar apuração de resolvido pela opção correta. Destino recusado não é oferecido. POST GLPI cumpre a ação anunciada. |
| 5 | Obra condicionada | `services/fio.py:226-252`, `api/views.py:1116` | Meu Atendimento `fio.py:602-604`, detalhe `views.py:236`, partição do app `pergunta_no_app.py:106-118` | API e web concordam para pergunta viva sem resposta, respondida, morta, trancada e ancorada por destino. Conferir teto de consultas. |
| 2 | Saída simples | `alertar_chamados_sla.py:40-52` | Central `painel.py:375-379`, dedup `sla.py:42-45` | Chamado de 72h, última resposta há 26h e reabertura há 1h. Nota e push identificam a referência de 26h, com uma só ocorrência. | [nao verificado]
| 9 | Obra condicionada | `alertar_chamados_sla.py:25-32`, `sla.py:56-65` | `marcar_corte_sla.py:23`, `sla_vencido_sem_aviso.py:17`, painel `painel.py:212,345` | Silêncio expira entre duas leituras simuladas. Seleção e cálculo respeitam o instante da borda, com caso de controle no instante seguinte. |

## 5. Fecho para o BACKLOG

**DECIDIDO PELA LEI ENTRADA-DE-OBRA, seção 7b:** seis itens admitem saída simples (1, 2, 3, 6, 7 e 8). Três permanecem candidatos a obra (4, 5 e 9), sujeitos à medição de alcance e dinheiro exportado. `CLAUDE.md:233-239`.

Manter a entrada **sem construtor**, acrescentando à sonda já solicitada dos itens 1 e 5 o alcance operacional de 4 e a divergência temporal de 9.

Identidade Git do comboio, impacto efetivo em produção e execução dos REDs propostos [nao verificado].

## 20/12 02:33 · sessao f8735e9bd4b4 · UI-PILULA-FILA-DO-VERIF-UH1 · sonda · origem=Code

RESUMO: verde | proximo: registrar saida simples | onde: CLAUDE.md:235-238 [nao verificado]

**1. Resultado da sonda:** 16 retratos, zero com `erros > 0` e zero sem o campo `erros`. (Saída fornecida, `mede.py:14-20`.)

| Empresa PK | Competências de 2026 | Trava export | Retratos com erros |
|---|---|---|---:|
| 1 | 09 a 12 | Desligada | 0/4 |
| 2 | 09 a 12 | Ligada | 0/4 |
| 3 | 09 a 12 | Ligada | 0/4 |
| 4 | 09 a 12 | Ligada | 0/4 |

Empresas 20, 21 e 29 sem retratos e com trava desligada. (Saída fornecida, `mede.py:12-20`.)

**2. Competências entregues:** três, todas de 09/2026, empresas 2, 3 e 4. Todas com zero erros. (Saída fornecida, `mede.py:19-20`.)

**3. Limite da prova:** o defeito existe no código. Uma falha de medição incrementa `erros` e omite o colaborador do retrato. O export monta a retenção a partir dos colaboradores presentes, sem consultar `erros`. (`app/ponto/services/he_pendente_lavrado.py:147-162`, `app/folha/export.py:1109-1145`.)

O lote seguinte sobrescreve o retrato anterior via `update_or_create`. (`app/ponto/services/he_pendente_lavrado.py:253-257`.)

Erros em lotes anteriores, colaboradores e dias efetivamente afetados ou dinheiro errado já exportado: [nao verificado].

**4. ENTRADA-DE-OBRA (2): saída simples.** Zero retratos atualmente com erros e nenhum colaborador ou dia prejudicado demonstrado pela sonda. O impacto necessário para justificar obra não foi demonstrado. (`mede.py:14-20`, `CLAUDE.md:235-238`.)

## 20/12 02:32 · sessao edd4b58fd0ad · UI-PILULA-FILA-DO-VERIF-UH1 · leitura · origem=Code

RESUMO: achado | proximo: registrar saidas simples e medir fila 3 antes de fechar | onde: app/folha/export.py:1126

**Nenhuma obra nova demonstrou passar pelos três critérios da ENTRADA-DE-OBRA.** A fila 3, porém, merece medição prioritária porque o retrato incompleto também influencia a classificação de quem entra no TXT. `CLAUDE.md:233–238`, `app/folha/export.py:1126–1147`

## Grupo A — Contrato residual do contador

### FILA 1 — `sem_retrato` e `recortes`

- **JÁ FAZ?** A interface já consome `atalhos`. Os dois campos permanecem publicados, mas `recortes` ainda participa internamente da soma de `pendentes`. `app/ponto/services/gestao_he.py:513–526`
- **QUANTO AFETA?** Sem efeito funcional demonstrado pela publicação excedente. Os testes continuam exigindo esses campos. A sonda deve comparar links, números e pares colaborador/dia antes e depois de eventual limpeza do contrato. Impacto numérico em produção [nao verificado]. `app/ponto/tests/test_tela_gestao_he_filtros.py:333–355`
- **CABE NA ORIGEM?** Sim. Limpeza eventual do retorno de `pendentes_na_central`. Preservar a soma e migrar as asserções para os campos efetivamente consumidos. Aplicam-se a LEI-AKITA, itens 1 e 11, e ENTRADA-DE-OBRA. `CLAUDE.md:11–13,35–36,233–238`

## Grupo B — Card de HE em Relatórios

### FILA 2 — Selo agregado e título com destino individual

- **JÁ FAZ?** Parcialmente. O comboio corrigiu os links individuais. O teste atual exige selo 3, título abrindo A com 1 dia e link de B com 2 dias. A divergência permanece no título. `app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:108–128`
- **QUANTO AFETA?** Supervisão e DP com `ver_relatorios` e alguma ação de HE. O efeito direto é de navegação e interpretação do número. A sonda deve contar colaboradores distintos e pares colaborador/dia pendentes fora do primeiro destino, por empresa e competência. Contagens reais e eventual repercussão financeira indireta [nao verificado]. `app/relatorios/views.py:21–24,39–51`, `app/templates/relatorios/index.html:115–131`
- **CABE NA ORIGEM?** Sim. Exibir o agregado fora do link individual, com indicação explícita de seu universo. A lei L1 de UI e a LEI-AKITA 8 já exigem correspondência entre contador e universo. `app/docs/LEIS-UI.md:12–21`, `CLAUDE.md:29–30`

### FILA 4 — Área clicável reduzida

- **JÁ FAZ?** O título e as linhas com pendência possuem links. A descrição e o texto de ausência de pendências ficam fora deles. `app/templates/relatorios/index.html:115–133`
- **QUANTO AFETA?** Os mesmos usuários da fila 2. A sonda deve testar o clique e o toque na descrição, no título e nas mensagens de zero, registrando o universo de colaboradores e dias dos destinos afetados. Frequência real de uso, prejuízo de navegação e geometria renderizada [nao verificado].
- **CABE NA ORIGEM?** Sim. Ampliar a área do link principal, preservando os destinos específicos. A L4 de UI orienta a correspondência entre controle e ação. Obrigatoriedade de toda a superfície do card ser clicável [nao verificado]. `app/docs/LEIS-UI.md:39–54`, `app/templates/relatorios/index.html:115–133`

## Grupo C — Retrato incompleto

### FILA 3 — Zero sem aviso de erro

- **JÁ FAZ?** A lavratura registra `erros` e exclui o colaborador cuja leitura falhou. A Gestão de HE já apresenta o aviso. Central e Relatórios ignoram esse campo, podendo transmitir uma situação de fila limpa. `app/ponto/services/he_pendente_lavrado.py:147–183`, `app/templates/ponto/gestao_he.html:57–58`, `app/ponto/services/gestao_he.py:483–493`

- **QUANTO AFETA?** Além dos gestores que consultam os atalhos, existe um efeito possível sobre colaboradores elegíveis ao TXT. `classificar_export` extrai do mesmo retrato os dias que determinam a retenção individual. Um colaborador omitido pode escapar desse critério de retenção. `app/folha/export.py:1109–1147`

- **Proteção existente.** A conferência do export mede os espelhos e atualiza o retrato antes de concluir o carimbo. O risco residual merece verificação quando uma lavratura parcial posterior substitui o retrato usado nessa conferência. Dinheiro errado efetivamente exportado [nao verificado]. `app/folha/porta_export.py:532–543,1377–1407`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:40–60,253–257`, `app/ponto/services/he_pendente_lavrado.py:238–258`

- **CABE NA ORIGEM?** O aviso cabe no contador compartilhado, propagando a informação de erro já lavrada. A causa da falha de medição precisa ser identificada antes de decidir por validação de cadastro ou cura estrutural. Aplicam-se MENOS-E-MAIS, L-099 e L-097, emendada em 17/12 para retenção individual. `CLAUDE.md:175–179`, `app/docs/LEIS.md:117,124`

**Sonda prioritária proposta para a fila 3**

1. Ler os snapshots `he_pendente` por empresa e competência, identificando os que possuem `erros > 0`. `app/ponto/services/he_pendente_lavrado.py:29,238–258`
2. Repetir a medição em leitura, identificando colaboradores cuja leitura falha, dias omitidos, minutos e decisões vigentes. O campo `erros` contém somente uma contagem e não identifica os colaboradores. `app/ponto/services/he_pendente_lavrado.py:147–183`
3. Contar colaboradores distintos, pares colaborador/dia omitidos e, dentre eles, os dias acima do limite sem decisão. `app/folha/porta_export.py:205–242`
4. Confrontar os casos com o TXT vigente e o carimbo da conferência. Se houver divergência financeira em competência exportada, encaminhar devido versus exportado ao DP, conforme L-092. `app/folha/export.py:1119–1137`, `app/docs/LEIS.md:127`

Todos esses resultados de produção permanecem [nao verificado].

## Vereditos e RED propostos

| Item | Veredito | Sítio da origem | Quem mais lê | Caso RED proposto |
|---|---|---|---|---|
| 1 | **Sem efeito** | `app/ponto/services/gestao_he.py:513–522` | Testes de Central e Gestão de HE (`app/chamados/tests/test_atalho_he_na_central.py:171–175`) | A sem retrato e B com dois dias. Preservar travessão, total e links após retirada dos campos públicos residuais. |
| 2 | **Saída simples** | `app/templates/relatorios/index.html:115–119` | Central consome os atalhos individuais (`app/templates/chamados/painel_gestao.html:108–112`) | A com 1 dia e B com 2. Agregado identificado como 3 e cada link abrindo seu próprio universo. |
| 4 | **Saída simples**, junto da 2 | `app/templates/relatorios/index.html:115–133` | Mesmo card de Relatórios | Clicar na descrição e na mensagem de zero abre o destino anunciado. Links específicos permanecem independentes. |
| 3 | **Saída simples para o aviso**, medição da retenção pendente | `app/ponto/services/gestao_he.py:484–493` | Gestão de HE, classificador do TXT e recusa de ponta pequena (`app/ponto/views.py:943–945`, `app/folha/export.py:1126–1137`, `app/ponto/management/commands/recusar_ponta_pequena.py:63–80`) | Lavratura com `colabs=[]`, `erros=1` exibe aviso nas duas origens. Caso adicional com colaborador elegível, dia acima do limite omitido e carimbo vigente verifica a retenção pela L-097. |

REDs propostos, sem execução [nao verificado].

## Linha proposta para `backlog.md`

| Obra | Encaminhamento | Estado |
|---|---|---|
| UI-PILULA-FILA-DO-VERIF-UH1 | F1 sem efeito demonstrado. F2+F4 saída simples no card de Relatórios. F3 aviso de retrato incompleto e sonda prioritária sobre retenção individual no TXT. | ENTRADA-DE-OBRA lida. Abertura condicionada à medição da F3 conforme `CLAUDE.md:233–238`. Dinheiro exportado [nao verificado]. |

Nenhum arquivo criado, editado ou apagado.

## 20/12 02:22 · sessao 3f424da91495 · VINCULO-DE-HOJE-FORA-DO-CENSO · sonda · origem=Code

RESUMO: vermelho | proximo: conferir o corpo de mede.py | onde: app/escala/services/furos_diarios.py:28

**1. Medição fornecida:** 1.198 chamadas colaborador × janela, abrangendo 35.940 dias.

| Volta | Antes | Depois | Acréscimo | Sobre 69 s |
|---|---:|---:|---:|---:|
| 1 | 1,06 s | 10,82 s | 9,75 s | 14,13% |
| 2 | 1,42 s | 10,40 s | 8,98 s | 13,01% |
| 3 | 1,38 s | 9,62 s | 8,23 s | 11,93% |

Fonte: saída raspada fornecida. Reprodução independente [nao verificado].

**2. Funções reais e possíveis vieses**

- A seleção antiga consulta o vínculo ativo e sua régua. `app/escala/services/furos_diarios.py:28-30`.
- A função nova existe e executa duas consultas, com possibilidade de uma terceira para geradoras faltantes. A amostra fornecida de 60 chamadas apresentou exatamente duas. `app/escala/alimentacao.py:367-370`, `app/escala/alimentacao.py:150-162`.
- O corpo de `mede.py` não foi localizado na cópia. Fidelidade das chamadas, universo, deduplicação dos donos e efeito do cache [nao verificado].
- Possível subestimação: a seleção antiga pode dispensar toda a leitura da grade quando a régua é suspeita. O custo dessa eventual diferença [nao verificado]. `app/escala/services/furos_diarios.py:28-36`.

**3. Folga do cron: sim, no orçamento declarado.**

- A cópia registra orçamento de **81 s**. Somando o maior acréscimo aos 69 s fornecidos, chega-se a 78,75 s. `app/config/crons_duracao.json:9`.
- O apurador espera o cartório, e `disparar_perguntas_competencia` espera o apurador terminar. `app/config/crons.py:1650-1664`.
- Há 300 s de folga no prazo acumulado dos carimbos. `app/config/orcamento_cron.py:8,45-50`.

O vermelho decorre da impossibilidade de auditar `mede.py`. A folga efetiva em produção permanece [nao verificado].

## 20/12 02:18 · sessao 0d1d569fdcdc · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: verde | proximo: registrar FURO-DIARIO-SEGUE-V2-2012-0215 e devolver fd1 à fila de pouso | onde: app/escala/services/furos_diarios.py:67-71

## DIVERGÊNCIA

**Nenhuma.** O V2 resolve a divergência de x_8 e corresponde à opção (a1) do RELATO vivo. A autorização preserva as fronteiras existentes de reapuração. (x_1, primeiro parágrafo; x_2, RELATO.md:4.)

## NOTAS

### 1. Fronteira da tranca e «nada a construir»

Conferência independente de x_8, com as linhas da cópia deste hash.

| Caminho | Fronteira efetiva | Prova |
|---|---|---|
| Cron, anterior | Inclui somente se estiver sem tranca | `app/escala/services/furos_diarios.py:67-71` |
| Cron, corrente | Inclusão incondicional, apuração até ontem | `app/escala/services/furos_diarios.py:25,61-66,89-102` |
| Pós-vínculo | Reapura o trecho solicitado, inclusive hoje, independentemente da entrega e da tranca | `app/colaboradores/services/pos_vinculo.py:62-63,86-93` |
| Porta `gravar_furos` | Cria, atualiza e apaga conforme os intervalos recebidos | `app/ponto/portas/celula.py:1877-1905` |

**«Nada a construir» se cumpre.** O diff fd1 altera a seleção dos dias pela régua de seu respectivo vínculo e conserva essas quatro fronteiras. (x_6, hunk de `apurar_colab`.)

### 2. Outros caminhos de escrita

Há dois chamadores adicionais da rotina pós-vínculo que merecem ficar explícitos no registro.

- **Resolver dia.** Após pelo menos um veredito bem-sucedido, reapura o intervalo entre a primeira e a última data solicitada. O ato individual do Resolver respeita a tranca. `app/ponto/views.py:3565-3579`, `app/ponto/services/veredito_celula.py:372-374`.
- **Correção retroativa de escala.** Com `--apply`, chama `reconciliar_apos_vinculo` a partir do piso escolhido. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:158-168,223-239`.

Ambos atravessam a mesma porta contemplada pelo aval. Nenhum escritor explícito adicional foi encontrado, em consonância com o contrato estrutural. A decisão permanece verde. `app/ponto/portas/celula.py:1877-1905`, `app/core/contratos_estruturais.py:113-125`.

Existe ainda a exclusão em cascata caso o próprio colaborador seja apagado. O ocorrer desse ato por caminho de produção permanece [nao verificado]. O admin de colaboradores recusa exclusão. `app/escala/models.py:2044`, `app/colaboradores/admin.py:47-48`, `app/core/admin.py:65-66`.

### 3. Precedentes citados

| Referência | Conferência |
|---|---|
| L-113 | Confere. Revoga a guarda de regeneração como trava. Sua implementação permanece parcial. `app/docs/LEIS.md:160`, `app/docs/PROMPTS.md:1077` |
| LEI-EXPORTADA-B-2511 | Confere como precedente específico da recusa de ampliar a guarda para 06, 07 e 08/2026. `app/docs/PROMPTS.md:2957`, `app/docs/BACKLOG.md:2163,2181` |
| MENOS-E-MAIS-1112-1615 | Confere. Mecanismo novo para casuísmo exige corte Ronald e custo escrito. `CLAUDE.md:175-179`, `app/docs/PROMPTS.md:3759` |
| K6 | Confere quanto à parada com número. O corte original tratava da migração dos seis leitores em 08/2026. `app/docs/CORTES.md:86,489` |
| RELATO:4 | O V2 escolhe exatamente (a1), corrigida após x_8. x_2, trecho RELATO:4. |
| LEI-AKITA 2 | Confere. A apuração lê a ata e pode ficar desatualizada caso seja congelada antes de uma correção que altere os marcos. `app/docs/LEIS.md:60`, `app/escala/services/furos_diarios.py:31-50` |

As duas omissões declaradas são pertinentes. COBPARC trata da elegibilidade do dia, com exceção expressa para a ausência parcial que cobra o resto. O104 trata da entrada sem par antiga. `app/docs/BACKLOG.md:933,1427`, `app/escala/services/furos_diarios.py:39-50`.

### 4. Compatibilidade com as leis e o K9

**K9 conferido.** Seu predicado é competência entregue OU holerite publicado para o colaborador. Sua finalidade é proteger a geração e regeneração da célula. A porta `gravar_furos` constitui operação própria de carimbar a projeção. K9 não estabelece congelamento de FuroDiario. `app/docs/CORTES.md:87,490`, `app/folha/export.py:709-740`, `app/ponto/management/commands/gerar_celulas.py:155-183`, `app/ponto/portas/celula.py:248-251,1877-1905`.

A `GUARDA_COMPETENCIA` de setembro protege o gravado financeiro, incluindo precisamente a competência das três empresas entregues sem tranca da medida histórica. FuroDiario está fora dessa proteção. `app/ponto/services/fechamento.py:39-53`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-39`, x_5, seção 3.

Entrega e tranca possuem autoridades independentes. A permissão agora expressa resolve a dúvida que motivou a parada pelo PRINCÍPIO 7b. Está dentro do rito de resposta à pergunta de lei. `app/folha/export.py:668-706`, `app/ponto/services/fechamento.py:1844-1851`, `CLAUDE.md:162-167,193-203`, x_1 e x_2.

Nenhuma contrariedade demonstrada a lei escrita ou corte vivo.

### 5. Leitores e custo aceito

| Leitor | Prova |
|---|---|
| Ranking agregado e individual | `app/escala/services/furos_diarios.py:116-179` |
| Quem Cobrar | `app/relatorios/views.py:1704-1713` |
| Pendências | `app/relatorios/views_pend.py:23-26` |
| Auditoria A4 | `app/chamados/management/commands/auditar_invariantes_chamados.py:1411-1430` |
| Deslogados | `app/ponto/services/deslogados.py:92-102` |
| Universo do próprio cron | `app/escala/services/furos_diarios.py:74-85` |
| Placar e trilha pós-vínculo | `app/colaboradores/services/pos_vinculo.py:86-100` |

Os cinco consumidores citados no aval conferem. Os dois leitores internos completam o censo.

Nenhum consumidor financeiro foi identificado. O fechamento utiliza batidas e células, o TXT utiliza a apuração do fechamento e a retenção consulta a célula. O holerite tem seu próprio caminho de publicação. `app/ponto/services/fechamento.py:961-993`, `app/folha/views.py:203-210`, `app/folha/export.py:1432-1454,1493-1499`, `app/holerite/views.py:1192-1202`.

O custo escrito em x_1 pode ser explicitado com outros efeitos visíveis:

- Pendência de cadastro suspeito pode desaparecer quando o colaborador ganha classe `apurado`. `app/escala/services/furos_diarios.py:271-276,294-308`, `app/relatorios/pendencias.py:123-133`.
- A4 pode mudar seus contadores, inclusive o recorte de exportadas. `app/chamados/management/commands/auditar_invariantes_chamados.py:1411-1430,1480-1489,1528-1530`.
- Deslogados pode alterar o retrato lavrado e abrir ou encerrar pautas automaticamente. `app/ponto/management/commands/lavrar_deslogados.py:69-82`, `app/ponto/services/pautas_dos_deslogados.py:63-84`.

São notas porque x_1 identifica esses consumidores e autoriza expressamente a reapuração do indicador. A enumeração do custo é incompleta, mas compatível com a decisão.

### 6. Bloqueios e retorno à fila

**Bloqueios restantes dos dois verificadores contra a volta da fd1 à fila de pouso: zero.** A escrita de FuroDiario em competência entregue era o único bloqueio de ambos. O V2 a permite expressamente e resolve também a fronteira da tranca. (x_3, BLOQUEIA 1; x_7, BLOQUEIA 1; x_4, seção 5; x_1.) [nao verificado]

Os demais achados permanecem classificados como filas nos respectivos laudos. (x_3 e x_7.)

A medida confere entre os anexos, com sete empresas, 6.941 linhas na anterior, 6.502 na corrente, zero entregues sem tranca nessas duas janelas e três competências históricas entregues sem tranca. (x_2, RELATO:4; x_5, seções 1–3.)

Quantidade efetiva de linhas criadas, alteradas ou apagadas pela fd1 em produção [nao verificado]. Certificação independente dos placares de testes fornecidos [nao verificado]. [nao verificado]

**Aval V2 aprovado para registro e retorno à fila de pouso**, pelos termos de x_1 e da opção (a1) de x_2, RELATO:4. [nao verificado]

## 20/12 02:15 · sessao 252bed7fbc24 · UI-PILULA-HE-CENTRAL-SALDO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: liberar a volta e registrar a fila | onde: app/ponto/services/gestao_he.py:514

## 1. Escritores e leitores

O escritor de todo o resumo é `pendentes_na_central`. A Central recebe o resultado em `he_central` e Relatórios em `he`. `app/ponto/services/gestao_he.py:459`, `app/chamados/views.py:800`, `app/relatorios/views.py:51`

| Campo | Escritor (`gestao_he.py`) | Leitor |
|---|---|---|
| `pendentes` | :520 | `templates/relatorios/index.html:118,128` |
| `recortes` | :513,522 | Soma interna em :520 e testes | [nao verificado]
| `atalhos` | :517,525 | `templates/chamados/painel_gestao.html:108`, `templates/relatorios/index.html:129` |
| `url` | :516–517 | `templates/chamados/painel_gestao.html:109`, `templates/relatorios/index.html:115,130,131` |
| `sem_retrato` | :514,521 | Testes | [nao verificado]
| `todas_entregues` | :524 | `templates/relatorios/index.html:127` |
| `tem_retrato` | :474,485,523 | `templates/relatorios/index.html:128` |
| `mostrar_empresa` | :526 | Ambos os templates, respectivamente :112 e :131 |

**FILA 1 — Campos residuais.** `sem_retrato` perdeu seu leitor de interface e `recortes` perdeu o consumidor externo de produção identificado. Permanecem testes que exigem ambos. Exemplo: empresa A sem retrato e B com dois dias pendentes. A interface inteira pode ser construída pelos atalhos, mas o serviço ainda publica as duas estruturas adicionais. `app/ponto/services/gestao_he.py:513–525`, `app/ponto/tests/test_tela_gestao_he_filtros.py:329,332,368`

## 2. Universo do número anunciado e do destino

Para cada atalho individual, a igualdade é demonstrável pelo código.

| Dimensão | Resultado |
|---|---|
| Empresa | O serviço publica o PK que a tela procura. `gestao_he.py:516`, `ponto/views.py:930` |
| Competência | Mês e ano publicados explicitamente e lidos pelos sanitizadores. `gestao_he.py:516`, `ponto/views.py:937–938` |
| Dias | Ambos percorrem `colabs[].dias[]` do mesmo retrato. `gestao_he.py:487–493,302–305` |
| Situação do colaborador | Ambos preservam as pessoas presentes no retrato. O enriquecimento consulta cadastro por PK, independentemente da situação atual. `gestao_he.py:61–66,286–305` |
| Decisão revogada | Ambos consultam exclusivamente decisões vigentes. `gestao_he.py:92–95,272,491` |
| Relavra parcial | Ambos leem o retrato atualizado pelo mesmo `ler`. `he_pendente_lavrado.py:303–319` |

O produtor do lote seleciona colaboradores ativos. Se col01 for desligado após a lavratura, seu dia continua nos dois números enquanto permanecer no retrato. `app/ponto/services/he_pendente_lavrado.py:156–183`

**FILA 2 — Divergência entre o selo agregado e o destino do título.** O próprio teste constrói A com um dia e B com dois. O selo mostra três e o título abre A, cuja tela mostra um. Também é possível o primeiro atalho ser zero e uma competência posterior ter pendências. Isso decorre da combinação expressamente prevista em D3. Os links individuais correspondem aos seus números. `app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:115–128`, `app/templates/relatorios/index.html:115–119`, `app/ponto/services/gestao_he.py:506–517`

**FILA 3 — Retrato incompleto sem aviso nos atalhos.** Contraexemplo produzido pelo caminho real de lavratura:

- Um colaborador levanta exceção durante a medição e fica fora do retrato. `app/ponto/services/he_pendente_lavrado.py:147–163`
- O retrato corrente termina com `colabs=[]`, `erros=1`, e é publicado. `app/ponto/services/he_pendente_lavrado.py:181–183,228–235`
- A Central anuncia zero e Relatórios informa ausência de dias sem decisão nos retratos. O destino mostra zero acompanhado do aviso de um colaborador que não pôde ser lido. `app/ponto/services/gestao_he.py:484–487`, `app/templates/chamados/painel_gestao.html:112`, `app/templates/relatorios/index.html:128`, `app/templates/ponto/gestao_he.html:57–58`

A omissão precede a volta. O produtor está configurado com `--apply`. A existência de retratos parciais na produção efetiva permanece [nao verificado]. `app/config/crons.py:1696`, `app/ponto/management/commands/lavrar_he_pendente.py:43–45`

## 3. Estados do dia

| Estado | Conta como sem decisão no atalho e no destino? |
|---|---|
| `sem_decisao` | Sim |
| `autorizado` | Não |
| `nao` | Não |
| Decisão revogada | Sim, pela ausência de decisão vigente |

O modelo armazena os dois estados de decisão. O acessor acrescenta `sem_decisao` quando falta uma linha vigente. Ambos os consumidores comparam exatamente com `sem_decisao`. `app/ponto/models.py:1315–1319,1339–1340`, `app/ponto/services/gestao_he.py:98–107,305,493`

Duas pontas de oito minutos constituem um dia com 16 minutos, contado uma vez nos dois leitores. `app/ponto/services/he_pendente_lavrado.py:60–73,98–109`

## 4. Permissões

As três telas usam o mesmo juiz de ação, cujo resultado é verdadeiro quando pelo menos uma das ações é concedida. `app/colaboradores/mixins.py:322–331`

| Pessoa | Destino HE | Central | Relatórios |
|---|---|---|---|
| Staff sem ações de HE, com `ver_relatorios` | 404 | Sem pílula | Sem card |
| Staff com `ver_folha` e `ver_relatorios` | Abre para leitura | Pílula | Card |
| Staff com `autorizar_he` e `ver_relatorios` | Abre para decidir | Pílula | Card |
| Staff com ação de HE, sem `ver_relatorios` | Abre | Pílula | Redireciona ao dashboard |

Fundamento: `app/ponto/views.py:922–924,983`, `app/chamados/views.py:38–41,758–760,795–805`, `app/relatorios/views.py:21–24,39–42`.

Quem perde o atalho era o gestor sem ações de HE na Central ou o titular de `ver_relatorios` sem ações de HE em Relatórios. O destino já recusava essas pessoas. A retirada é a correção D4. Em condições estáveis, desaparece essa classe de clique com 404. `app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:146–161`

Quantas pessoas reais perdem o atalho [nao verificado]. O anexo não fornece a distribuição das permissões das 26 pessoas mencionadas.

## 5. Recorte de empresas

As duas origens e o destino consultam `empresas_visiveis()`. Essa função seleciona empresas ativas, exclui CNPJ de diagnóstico e ordena pela razão social. Seu recorte é global dentro do cadastro consultado, sem parâmetro de pessoa. `app/colaboradores/queries.py:78–87`, `app/chamados/views.py:800`, `app/relatorios/views.py:51`, `app/ponto/views.py:925–932`

Em condições estáveis, toda empresa publicada pelo serviço pertence à lista aceita pelo destino. Restrições adicionais por pessoa em produção [nao verificado]. [nao verificado]

## 6. Segurança do acesso a `correntes`

O acesso de `app/ponto/services/gestao_he.py:515` está protegido por duas condições. Com destaques, o lado direito do `or` não é avaliado. Sem destaques, a ausência da chave em `correntes` provoca `continue` antes do acesso. `app/ponto/services/gestao_he.py:508–515`

| Caso | Resultado |
|---|---|
| Corrente sem retrato | Atalho com `pendentes=None` |
| Somente anterior aberta com pendência | Atalho da anterior |
| Somente anterior aberta e zerada | Competência omitida |
| Corrente entregue e anterior entregue | Lista sem atalhos, `todas_entregues=True` |
| Lista de empresas vazia | Lista sem atalhos, `todas_entregues=False` |

Fundamento: `app/ponto/services/gestao_he.py:477–527`. A lista de competências sempre começa pela corrente, e a anterior depende do K6. `app/ponto/services/he_pendente_lavrado.py:330–346`

Não há contraexemplo de `KeyError` nesse acesso.

## 7. HTML

- As âncoras da Central são independentes. Em Relatórios, a âncora do título fecha antes dos links de recorte. `app/templates/chamados/painel_gestao.html:108–119`, `app/templates/relatorios/index.html:115–132`
- O endereço nasce de `reverse` e `urlencode`. Os templates usam interpolação normal, com autoescape do Django e sem `safe`. Os testes recuperam os endereços com `unescape` e seguem os links. `app/ponto/services/gestao_he.py:505–517`, `app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:58–75`
- Central, Relatórios e destino estendem literalmente `base.html`. Mesmo que o processador entregue `base_app.html` em `base_tpl`, esses templates continuam na casca administrativa. `app/templates/chamados/painel_gestao.html:1`, `app/templates/relatorios/index.html:1`, `app/templates/ponto/gestao_he.html:1`, `app/core/context_processors.py:210`

**FILA 4 — Área clicável reduzida em Relatórios.** Antes, a âncora envolvia o card inteiro (anexo `x_3_brief.md`, `app/templates/relatorios/index.html:113–135`). Agora, tocar na descrição ou em “Nenhum dia sem decisão” não navega. Ícone, título e linhas de pendência são clicáveis. É uma consequência da divisão de destinos autorizada por D3, com redução demonstrável da área de toque. `app/templates/relatorios/index.html:114–134`

No celular, a grade possui largura mínima de 260px por card e as pílulas da Central admitem quebra de linha. A geometria efetivamente renderizada e a usabilidade por toque estão [nao verificado]. `app/templates/relatorios/index.html:100`, `app/templates/chamados/painel_gestao.html:94`

## 8. Custo

**Zero consultas adicionais no contador de HE.** O diff substitui o acesso ao mapa em memória e acrescenta a construção dos endereços. `app/ponto/services/gestao_he.py:491–517`

O teste existente verifica o orçamento SQL por empresa: [nao verificado]

| Cenário do teste | K6 | Retratos | Decisões | Total | [nao verificado]
|---|---:|---:|---:|---:|
| Sem registro de exportação | 2 | 2 | 2 | 6 |
| Corrente entregue | 3 | 1 | 1 | 5 |
| Corrente entregue e anterior com TXT revogado | 4 | 1 | 1 | 6 |

`app/chamados/tests/test_atalho_he_na_central.py:279–309`

- **Central:** acrescenta uma chamada a `tem_acao` somente na página cheia. Superuser acrescenta zero consultas. Para outros usuários, a estimativa com o backend padrão do Django é zero com cache aquecido ou duas consultas com cache frio [nao verificado]. `app/chamados/views.py:777–800`, `app/colaboradores/mixins.py:328–331`
- **Relatórios:** acrescenta uma chamada ao mesmo juiz já consultado por `_requer_staff`. Estimativa de zero consultas incrementais pelo reaproveitamento do cache de permissões [nao verificado]. `app/relatorios/views.py:24,41`
- Sem permissão de HE, ambas economizam a consulta das empresas e todo o custo do contador. `app/chamados/views.py:796–800`, `app/relatorios/views.py:41–51`

## 9. RED, mutantes e classes de reprovação

O placar informa controle verde com 205 testes, RED com nove falhas e os seis mutantes mortos. A volta informa 20.951 testes, zero vermelhos, zero fora da catraca e Ruff zero. `x_4_placar.txt:1–8`, `x_5_volta.txt:1` [nao verificado]

| Mutante | Motivo de morte compatível com o teste e o placar | [nao verificado]
|---|---|
| M1 | A leitura manual deixa de chamar o acessor exigido pelo teste de revogação. `test_atalho_he_abre_o_que_anuncia.py:210,214` | [nao verificado]
| M2 | A Central perde a marca introduzida exclusivamente na URL do serviço. `test_atalho_he_abre_o_que_anuncia.py:133–144` |
| M3 | Os links genéricos perdem empresa/competência, quebrando a correspondência e os endereços esperados. `test_atalho_he_abre_o_que_anuncia.py:97,124–128,192` |
| M4 | A ausência das guardas permite chamar indevidamente o contador. `test_atalho_he_abre_o_que_anuncia.py:150,159,167–168` |
| M5 | O card desaparece após falha do contador e perde a mensagem obrigatória. `test_atalho_he_abre_o_que_anuncia.py:172` |
| M6 | O zero de novembro nomeia A em vez de B. `test_atalho_he_abre_o_que_anuncia.py:186–189` |

As falhas nominais são compatíveis com as mutações. A asserção efetivamente registrada em cada execução, inclusive no RED, permanece **[nao verificado]**, pois o placar omite os tracebacks.

O RED também contém duas falhas estruturais dos testes existentes de Relatórios, que passam a exigir a nova estrutura do card. Essas falhas isoladas não demonstram a divergência antiga de competência. `app/relatorios/tests/test_index_enxuto.py:89–122`

### Testes existentes alterados [nao verificado]

- Central: mudou somente o cenário, concedendo `ver_folha` ao usuário. Preservou as três asserções de falha do contador. `app/chamados/tests/test_atalho_he_na_central.py:263–277`
- Relatórios: mudou asserções e cenário. Retirou a exigência de link único, passou a fornecer atalhos e acrescentou a comparação dos três endereços. O teste de competências entregues ganhou uma asserção de endereço. Alterações coerentes com D3. `app/relatorios/tests/test_index_enxuto.py:89–122`

### Classes que já reprovaram obras

| Classe | Veredicto |
|---|---|
| Segundo juiz | Curado o acesso duplicado ao estado. Permissão e competência continuam delegadas aos respectivos juízes. `gestao_he.py:493`, `he_pendente_lavrado.py:339–346`, `colaboradores/mixins.py:322` |
| Segundo escritor fora da porta | Nenhuma escrita nova de decisão ou dinheiro no caminho produtivo. A escrita direta da revogação pertence à fixture do teste. `gestao_he.py:459–527`, `test_atalho_he_abre_o_que_anuncia.py:197–206` | [nao verificado]
| Relógio fora da borda | A volta preserva a captura de hoje na view e seu repasse ao serviço. `chamados/views.py:800`, `relatorios/views.py:46–51` |
| Derivação paralela | Endereços produzidos uma vez por atalho. A soma do contador e a soma da tela usam o mesmo acessor e predicado. `gestao_he.py:305,493,516–517` |
| Selo sem mordida | Os seis mutantes têm falha registrada. O teste de delegação do M1 utiliza uma espionagem deliberada da chamada ao acessor. `x_4_placar.txt:3–8`, `test_atalho_he_abre_o_que_anuncia.py:207–214` | [nao verificado]
| Campo com dois significados | `None` significa retrato ausente e zero significa nenhum dia sem decisão no retrato lido. Permissão e falha do contador possuem respostas distintas em Relatórios. `gestao_he.py:483–486`, `relatorios/views.py:41–42,58–59` |

**Parecer:** nenhum bloqueador demonstrado na volta. A igualdade dos números individuais está sustentada pelo código. Permanecem os quatro pontos classificados como FILA.

Verificação somente por leitura. A cópia não possui metadados Git acessíveis, portanto a confirmação independente do HEAD permanece [nao verificado]. Nenhum arquivo foi criado ou alterado.

## 20/12 02:14 · sessao f182c1f00063 · BO-ROTULO-FILA-DO-VERIF-C6 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 9 | proximo: registrar os achados na fila | onde: app/api/views.py:1116

**OBRA BO-ROTULO-FILA-DO-VERIF-C6**

A volta informa 20.950 testes, zero vermelhos, zero fora da catraca e ruff zero. Os oito mutantes morreram. `x_5_volta.txt:1`, `x_4_placar.txt:3-10`. [nao verificado]

Verificação realizada somente por leitura. A identidade Git da cópia não pôde ser confirmada porque ela não contém `.git`. [nao verificado]

## 1. Escritores e leitores

| Superfície | Caminho conferido |
|---|---|
| API do aplicativo | `app/api/urls.py:73`, `app/api/views.py:1113-1122` |
| Detalhes web | `app/templates/chamados/detalhe.html:38-46`, `app/templates/chamados/detalhe_local.html:45-53` |
| Meu Atendimento | `app/templates/chamados/partials/_card_atendimento.html:18-24` |
| Central do DP | `app/chamados/services/painel.py:383-384`, `app/templates/chamados/partials/_lista_chamados.html:80-88` |
| Histórico HTML | `app/templates/relatorios/historico_chamados.html:57-59`, `:122` |
| Histórico PDF | `app/relatorios/pdf_chamados.py:88`, `:117`, `:123` |

O JavaScript da Central compara `dataset.status` com o código do filtro. O atributo recebe `status_local`. Portanto, a substituição de `status_display` não interfere nessa comparação. `app/templates/chamados/painel_gestao.html:395-401`, `app/templates/chamados/partials/_lista_chamados.html:34`.

Os consumidores Android e iOS não foram localizados na cópia. A existência de comparação pelo texto nesses aplicativos permanece [nao verificado].

## 2. Autoridade dos rótulos

Os resultados das duas funções são:

| Estado | Colaborador | Registro |
|---|---|---|
| `aberto` | Com o DP | Com o DP |
| `em_analise` | Em apuracao | Em apuracao |
| `registrado` | Registrado | Registrado |
| `resolvido` | Encerrado | Encerrado · Resolvido |
| `fechado` | Encerrado | Encerrado · Fechado |
| `cancelado` | Encerrado | Encerrado · Cancelado |
| `superado` | Encerrado | Encerrado · Superado |

Fonte: `app/chamados/services/verbos.py:100-122`, `:162-176`, `app/chamados/catalogo/motor.py:29-31`.

A API emprega a função adequada ao colaborador. O PDF emprega a função adequada ao registro forense. A Central possui vocabulário próprio para ações do DP, fornecido por `rotulo_de_linha`. `app/api/views.py:1116`, `app/relatorios/pdf_chamados.py:88`, `:117`, `app/chamados/services/verbos.py:149-159`.

**FILA 1 — Estado desconhecido apresentado como encerrado.** As duas funções devolvem `Encerrado` para `None`, vazio e código desconhecido. A API descarta o título que permitiria identificar o desconhecido. Contraexemplo concreto: `em_atendimento`, anteriormente exibido como “Em atendimento”, agora produziria `Encerrado` junto de `pode_responder=True`. O PDF também aceita um filtro GET desconhecido e pode imprimir “Encerrado” enquanto guarda o código desconhecido em `filtros_json`. `app/chamados/services/verbos.py:166-176`, `app/api/views.py:1113-1122`, `app/relatorios/views.py:946`, `:974-975`, `:998`, `app/relatorios/pdf_chamados.py:88`. Ocorrência desses estados em produção [nao verificado].

## 3. PDF, hash e documento já emitido

- O conteúdo canônico passa a conter as palavras novas. Uma nova emissão calcula o SHA-256 sobre esses bytes. `app/relatorios/pdf_chamados.py:88`, `:117`, `app/relatorios/pdf_base.py:159-161`.
- Os filtros persistidos continuam recebendo os códigos e os IDs dos chamados. A conversão ocorre durante a montagem do conteúdo visível. `app/relatorios/pdf_chamados.py:166-174`.
- Cada emissão cria um novo `RegistroPDFAuditavel`. O caminho examinado não atualiza o registro anterior. `app/relatorios/pdf_base.py:95`, `:164-174`.
- A consulta pelo código antigo continua procurando o hash completo ou seu prefixo no banco. Ela devolve os metadados existentes, sem gerar novamente o PDF. `app/chamados/views.py:1248-1259`, `app/templates/chamados/verificar_pdf.html:37-50`.

O histórico de chamados não entrega os bytes do PDF para armazenamento em `arquivo_pdf`, embora o modelo disponha desse campo. A emissão pelo relatório é uma nova geração. Não localizei uma porta de reemissão do histórico pelo hash antigo. `app/relatorios/models.py:58`, `app/relatorios/pdf_base.py:164-188`, `app/relatorios/views.py:1005-1017`.

Verificação de um documento efetivamente emitido antes da obra [nao verificado].

## 4. SLA

A referência é o nascimento do chamado quando nunca houve resposta do DP. Havendo resposta, é o instante do último followup `dp_rh`. `app/chamados/services/sla.py:17-23`.

O cron conserva essa referência, o limite e a identificação `sla_estourado`. `app/chamados/management/commands/alertar_chamados_sla.py:40-46`.

**FILA 2 — Referência temporal implícita na frase.** “Sem resposta há Xh” é compatível com o tempo desde a última resposta do DP, mas omite qual resposta inicia a contagem. Contraexemplo: chamado criado há 72 horas, respondido pelo DP há 26 horas e reaberto há uma hora. Sem novo followup do DP, a conta permanece em 26 horas. A reabertura limpa `resolvido_em` e restaura a urgência. `app/chamados/services/sla.py:17-23`, `app/chamados/models.py:281-286`, `:1545-1547`.

A deduplicação reconhece a palavra `SLA` em followup de sistema. Ambas as frases satisfazem esse critério. A chave da ocorrência depende de chamado, tipo, objeto e autor. `app/chamados/services/sla.py:42-45`, `app/chamados/services/nota.py:62-64`, `:96-109`. Outro consumidor externo dependente da frase antiga [nao verificado].

## 5. Manual e duas cascas

As tags aceitam os argumentos empregados no manual. `espera` aceita estado textual ou objeto preparado. `estado_no_registro` recebe o estado textual. Ambas devolvem a dupla texto e título, corretamente acessada por `.0`. `app/chamados/templatetags/chamados_tags.py:72-85`, `app/templates/core/manual.html:199`.

As quatro opções de movimento existem nos dois detalhes e são produzidas por `MOVER_PARA`. `app/chamados/services/verbos.py:132-146`, `app/templates/chamados/detalhe.html:137-140`, `app/templates/chamados/detalhe_local.html:394-397`.

Também existem os controles de resposta, validação, aprovação de exceção e regularização mencionados pelo manual. `app/templates/chamados/detalhe_local.html:240`, `:299-306`, `:377`, `:406`, `app/templates/chamados/partials/_pergunta_card.html:110`.

**FILA 3 — Manual mistura as superfícies.** A seção 10.6 promete pílulas exatamente como aparecem na tela da administração. Contraexemplo: um chamado resolvido aparece como `Registro` na Central, `Encerrado` no detalhe e `Encerrado · Resolvido` no histórico. A tabela demonstra apenas o último rótulo. Ainda anuncia filtro de status no topo, embora a Central tenha substituído esse seletor pelas ações da fila. `app/templates/core/manual.html:202`, `:275`, `:290`, `app/chamados/services/verbos.py:149-176`, `app/templates/chamados/painel_gestao.html:152-156`.

**FILA 4 — Movimentos oferecidos e permitidos divergem.** Contraexemplos:

- Escolher “Assumir a apuração” move para `em_analise`, que continua em `COBRANCA`. O passo seguinte afirma que o chamado sai da fila. `app/templates/core/manual.html:209-210`, `app/chamados/catalogo/motor.py:29`, `:132-136` de `app/chamados/services/verbos.py`.
- “Reabrir” envia `aberto`. Para gestor comum, a matriz de um chamado `resolvido` permite retorno a `em_analise`, mas recusa `aberto`. O detalhe GLPI também esconde o seletor quando `fechado`. `app/chamados/catalogo/motor.py:102-108`, `:150-155`, `app/templates/chamados/detalhe.html:122`, `:140`.

A correspondência integral das demais instruções narrativas do manual com todos os cenários operacionais [nao verificado].

## 6. Divergência entre aplicativo e detalhe web

**FILA 5 — Pergunta pendente perde o rótulo específico na API.**

Contraexemplo: chamado `em_analise`, visível ao titular, com pergunta viva de disputa aberta ainda sem resposta.

- API: `Em apuracao`. `app/api/views.py:1116`.
- Detalhe web: `Falta a sua resposta`. `app/chamados/views.py:223-240`, `app/chamados/services/verbos.py:162-165`.

Para uma pergunta já respondida com texto, o predicado web deixa de indicar espera do colaborador. Também exclui perguntas mortas e as caladas pela tranca, conforme C6. `app/chamados/services/fio.py:226-252`, `app/chamados/juizes.py:1603-1604`, `:1720`.

A alternativa de passar somente o estado está prevista no brief. Entretanto, a API já carrega `consulta['pendentes']`, calculada pelo C6, e agrupa perguntas pela mesma âncora. Existe insumo previamente carregado para investigar a equivalência sem novas consultas. `app/api/views.py:989`, `:1005-1013`, `app/chamados/services/pergunta_no_app.py:65-79`, `:106-118`. A equivalência integral dos dois universos e a necessidade de consultas adicionais [nao verificado].

## 7. Leitores restantes fora do diff

**FILA 6 — Carimbo e rodapé do detalhe local.** Um chamado fechado continua mostrando “Resolvido em” e “Este chamado está fechado.” nessa casca. `app/templates/chamados/detalhe_local.html:68`, `:414`. Arquivo expressamente excluído da obra. `x_3_brief.md`, decisão D6.

**FILA 7 — Código cru no calendário.** Um chamado `em_analise` aparece no tooltip como `Chamado #… (em_analise)`. O produtor entrega `status_local` diretamente. `app/colaboradores/services/calendario.py:556`, `:559`, `app/templates/colaboradores/partials/_calendario_grade.html:120`. Área expressamente excluída da obra. `x_3_brief.md`, decisão D6.

**FILA 8 — Tooltips literais de estado.** Um followup de chamado encerrado ainda pode apresentar “Em analise” ao passar o cursor sobre sua data. O mesmo texto literal aparece no rótulo de área e na distância do posto. `app/templates/chamados/detalhe.html:106`, `app/templates/chamados/fio_colaborador.html:229`, `app/templates/chamados/partials/_relatorio_geo.html:22`.

Outros contratos identificados:

- GLPI mantém seu mapa de estados externos, consumido pela tabela GLPI. `app/chamados/glpi_client.py:126-143`, `app/templates/chamados/partials/tabela_chamados.html:43`.
- Mensageria expõe os códigos em `status_local` e `situacao`. `app/api/views_mensageria.py:430`, `:1101`.
- Histórico estruturado expõe o código em `estado`. `app/chamados/services/historico.py:158`.
- O modelo mantém os nomes de `STATUS_CHOICES`. `app/chamados/models.py:42-49`.

Consumo humano direto desses últimos códigos em produção [nao verificado].

## 8. RED, mutantes e classes de reprovação

O placar é compatível com as asserções encontradas:

| Mutante | Falhas | Mordida esperada |
|---|---:|---|
| M1 | 10 | Rótulo API desconectado da fonte. `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:80`, `:89`, `app/folha/tests/test_os6_botao_do_dia_c6.py:325` |
| M2 | 8 | Código cru na linha do PDF. `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:93`, `:108` |
| M3 | 8 | Código cru no filtro impresso. Mesmo arquivo, `:94`, `:111` |
| M4 | 1 | Frase antiga do SLA. Mesmo arquivo, `:131-132` |
| M5 | 1 | Textos antigos do detalhe. Mesmo arquivo, `:150-153` |
| M6 | 4 | Movimentos, tabelas e vocabulário do manual. Mesmo arquivo, `:164`, `:171`, `:174` |
| M7 | 10 | Retorno ao estado cru na API. Mesmo arquivo, `:80`, `:89`, `app/folha/tests/test_os6_botao_do_dia_c6.py:325` |
| M8 | 1 | Estado antigo entre aspas fora da exceção. `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:175` |

Placar: `x_4_placar.txt:3-10`.

O RED tem 24 falhas, distribuídas pelos sete testes esperados. `x_4_placar.txt:2`. O ponto exato da primeira asserção que falhou em cada execução, individualmente, permanece [nao verificado], pois o anexo contém os nomes dos testes e a contagem de falhas. [nao verificado]

O teste existente de disputa externa conserva os dois asserts anteriores e acrescenta uma asserção de `status_display`, utilizando a função real no ambiente AST. `app/folha/tests/test_os6_botao_do_dia_c6.py:303`, `:319`, `:323-325`.

A correção do teste do manual preserva a proibição entre tags e introduz a exceção específica para `turno ` no regex entre aspas. `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:174-175`, anexo `x_7_delta.patch`.

**FILA 9 — Dois instantes na seleção do SLA.** Defeito anterior à volta. O cron captura `agora`, mas chama `qs_na_fila()` sem repassá-lo. Contraexemplo: o silêncio expira entre as duas leituras do relógio e o chamado passa na seleção da fila com um instante posterior ao empregado na conta do SLA. `app/chamados/management/commands/alertar_chamados_sla.py:25-40`, `app/chamados/services/painel.py:188-190`.

Quanto às demais classes:

- **Segundo juiz e derivação paralela:** os leitores alterados delegam a palavra a `verbos.py`. A divergência contextual da API está registrada na FILA 5. `app/api/views.py:1116`, `app/relatorios/pdf_chamados.py:88`, `:117`.
- **Segundo escritor:** a escrita de estado permanece no modelo, a ocorrência SLA passa pela porta `nota` e o PDF pela criação do registro auditável. `app/chamados/models.py:233-261`, `app/chamados/services/nota.py:75-109`, `app/relatorios/pdf_base.py:95`.
- **Selo sem mordida:** todos os mutantes informados morreram. A cobertura comprova vocabulário e preservação dos códigos. A validade operacional dos movimentos do manual e a recuperação de PDFs antigos têm cobertura insuficiente nesses testes. `x_4_placar.txt:3-10`, `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:97-116`, `:155-175`.
- **Campo com dois significados:** `status` conserva o código e `status_display` entrega o texto. O desfecho desconhecido está registrado na FILA 1. `app/api/views.py:1113-1116`.

**Parecer:** nenhum bloqueio comprovado no diff examinado. Os nove achados ficam na fila. A execução em produção dos contraexemplos e a compatibilidade dos consumidores nativos permanecem [nao verificado].

## 20/12 02:12 · sessao a9547ec18e1f · A4-PUSH-E-BOTAO-DA-ESPERA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 6 | proximo: colher a volta e registrar a fila | onde: app/ponto/services/ausencia.py:987

## 1. Chamadores e estados

Há dois chamadores de produção no código.

- PWA, `submeter_ausencia`. Cria ou reabre a ausência e chama o serviço. `app/ponto/views.py:2682`, `:2693`.
- API, `api_ausencias`. Chama o serviço somente após criação nova. Reenvios e reaberturas com `_criada=False` saem antes. `app/api/views.py:1784`, `:1819`, `:1827`.

Ambos deixam a escolha do estado inicial para `estado_inicial`. `app/ponto/services/ausencia.py:618`, `:629`, `:1087`.

| Estado | Corpo do push | Veredito | [nao verificado]
|---|---|---|
| `aguardando_documento` | Aguardando documento. | Verdadeiro. Documento exigido e ausente. |
| `aguardando_decisao` | Aguardando decisao do DP. | Verdadeiro. Documento presente ou dispensado. |
| `aprovada` | Aprovada. | Fallback coerente. |
| `rejeitada` | Rejeitada. | Fallback coerente. |
| `pendente` | Pendente. | Fallback legado coberto pelo teste. | [nao verificado]

Fontes: `app/ponto/services/ausencia.py:987`, `:1098`, `app/ponto/services/dia_decidido.py:146`, `app/ponto/models.py:695`, `app/ponto/tests/test_push_diz_a_espera.py:65`.

Os dois primeiros são os estados alcançáveis pelos chamadores examinados. Na PWA, até a reabertura consulta `estado_inicial`. `app/ponto/services/ausencia.py:1542`. A presença de estados legados no banco atual é [nao verificado].

O título, a URL, a chave de deduplicação e o gate `if criado` conferem com o código anterior fornecido. `app/ponto/services/ausencia.py:955`, `:965`, `:986`.

## 2. Censo da palavra de espera

| Leitor ou escritor | Origem | Evidência |
|---|---|---|
| Push do DP | `ESPERA` | `app/ponto/services/ausencia.py:987` |
| Palavra do dia | `ESPERA` | `app/ponto/services/dia_decidido.py:479` |
| Linha do tempo | `ESPERA` | `app/ponto/services/dia_decidido.py:674` |
| Histórico do drawer | Linha do tempo | `app/ponto/views.py:2013`, `app/templates/ponto/partials/painel_ausencia.html:198` |
| Relatório em lote | Linha do tempo | `app/ponto/services/atestados_lote.py:54`, `app/templates/relatorios/atestados_lote.html:79` |
| Grade | Palavra do dia | `app/colaboradores/services/calendario.py:669` |
| Espelho e PDF | Palavra do dia | `app/ponto/services/espelho.py:314`, `app/relatorios/pdf_espelho.py:641` |
| Cabeçalho e irmãos do drawer | `get_status_display` | `app/templates/ponto/partials/painel_ausencia.html:24`, `:112` |
| API do app | `status`, `status_display`, `palavra_dia` | `app/api/views.py:1499`, `:1845` |
| Service worker | `data.body` recebido | `app/static/sw.js:92` |

O transporte do push serializa o corpo recebido diretamente. `app/chamados/push_utils.py:28–32`. O service worker o exibe. `app/static/sw.js:88–99`. A busca pelo texto antigo na cópia não encontrou comparador ou leitor dependente dele. Código do aplicativo nativo fora da cópia e comportamento de versões instaladas [nao verificado].

**FILA 1 — Rótulo paralelo na reversão de rejeição.** Uma falta rejeitada, sem documento, pode voltar para `aguardando_decisao` e receber a mensagem «o DP (o anexo ja esta la)». O anexo pode continuar ausente, pois o tipo dispensa documento. Defeito anterior à obra. `app/ponto/catalogo/ausencias.py:88`, `app/ponto/services/ausencia.py:1105`, `:1542`, `app/ponto/views.py:2738`.

**FILA 2 — Rótulo paralelo na materialização de disputa.** Uma resposta `ATESTADO` materializada sem anexo pode nascer em `aguardando_documento`, embora a descrição gravada diga «Aguarda aprovacao do DP.». `app/chamados/models.py:4676`, `app/chamados/services/materializacao.py:1087–1095`, `app/ponto/services/ausencia.py:1103`. Ocorrência desse caminho em produção [nao verificado].

## 3. Autoridade e import

`ESPERA` é a autoridade da **frase curta**. A autoridade do estado é `estado_inicial` e a máquina de transições. O rótulo completo pertence a `STATUS_CHOICES`. `app/ponto/services/dia_decidido.py:144–149`, `app/ponto/services/ausencia.py:1073–1105`, `app/ponto/models.py:695–710`.

O import reverso de `ABERTAS` em `dia_decidido` também é local. Não há ciclo de inicialização demonstrado. O novo import lê um módulo de apresentação e o acesso ao mapa não acrescenta consulta ORM. `app/ponto/services/ausencia.py:953`, `app/ponto/services/dia_decidido.py:146`, `:506`. Custo cronometrado [nao verificado].

## 4. Histórico

O escritor da chave é `_historico_do_colab`, consumido pelo painel. O leitor HTML é o link da linha 258. O selo passou a conferir precisamente o destino e o rótulo. `app/ponto/views.py:2034`, `:2110`, `app/templates/ponto/partials/painel_ausencia.html:258`, `app/ponto/tests/test_drawer_ausencia_no_molde.py:137–143`.

A rota devolve HTML com os atestados médicos aprovados do ano selecionado. `app/ponto/urls.py:75`, `app/ponto/views.py:3000–3015`, `:3054`, `app/templates/ponto/historico_atestados.html:1–6`.

O selo de PDF verifica botões que anunciam PDF. O smoke da ausência cobre edição e atualização de efeito, sem prova específica do clique em Histórico. `app/core/tests/test_contract_btn_pdf.py:59–90`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:210–219`. Nenhuma referência residual a `pdf_historico_url` foi localizada na cópia.

**FILA 3 — Perda do formulário na navegação.** Alterar `dias_corridos`, trocar para Histórico e clicar no link navega na mesma aba. A troca de guia apenas oculta o formulário, e o link não salva seus valores. O retorno pelo navegador ainda pode recarregar a página. Este comportamento já existia no ramo `pdf_href` do partial. `app/templates/ponto/partials/painel_ausencia.html:148–156`, `:258`, `app/templates/core/_drawer_generico.html:135–149`, `app/templates/core/_btn_pdf.html:35–38`, `app/static/pwa.js:431`. Clique em navegador real [nao verificado].

## 5. Outros avisos ao DP

**FILA 4 — Push paralelo na PWA.** Um atestado novo sem anexo dispara «Aguardando documento.» pelo serviço e também «Nova ausência» com tipo e período pela view. O segundo push tem URL genérica e não atravessa o gate de deduplicação do primeiro. Ambos já existiam antes da obra. `app/ponto/services/ausencia.py:986–989`, `app/ponto/views.py:2693–2698`.

O cron de SLA também pode notificar o DP sobre o chamado de ausência, com texto próprio de prazo estourado. `app/chamados/catalogo/natureza.py:36`, `app/chamados/services/painel.py:188–190`, `app/chamados/management/commands/alertar_chamados_sla.py:48–52`. A cobrança do documento envia push ao colaborador, enquanto o vencimento cria pauta ao DP. `app/ponto/services/ausencia.py:1424–1439`, `:1462–1480`.

**FILA 5 — Reabertura pela API pode deixar o chamado encerrado.** Um atestado anteriormente rejeitado, cujo chamado foi resolvido, pode ser reenviado. `_reabrir` devolve `_criada=False` e a API responde `ja_recebido` antes de chamar `abrir_chamado_ausencia_colab`. É uma assimetria anterior à obra. `app/ponto/services/ausencia.py:1000–1007`, `:1556–1558`, `app/api/views.py:1819–1827`. Ocorrência em produção [nao verificado].

## 6. RED e mutantes

O controle passou e todos os resultados observados são compatíveis com as respectivas asserções. [nao verificado]

| Prova | Resultado fornecido | Motivo conferido no código |
|---|---|---|
| RED | 6 falhas | Cinco corpos incorretos e o botão PDF antigo. `x_4_placar.txt:2` |
| M1 | 5 falhas | Corpo fixo viola as expectativas de espera e do legado. `app/ponto/tests/test_push_diz_a_espera.py:25`, `:34`, `:43`, `:59`, `:68` |
| M2 | 1 falha | Segunda chamada viola `call_count == 1`. `app/ponto/tests/test_push_diz_a_espera.py:49` |
| M3 | 1 falha | O partial devolve rótulo diferente de `Historico`. `app/ponto/tests/test_drawer_ausencia_no_molde.py:139–143` |
| M4 | 2 falhas | Classe incorreta viola a expectativa do link e a allowlist. `app/ponto/tests/test_drawer_ausencia_no_molde.py:142`, `:194–204` |

Os tracebacks individuais das falhas são [nao verificado]. O placar contém os nomes dos testes e as quantidades. `x_4_placar.txt:1–6`. [nao verificado]

O teste alterado do drawer ganhou precisão, preservando as demais verificações históricas e a allowlist. `app/ponto/tests/test_drawer_ausencia_no_molde.py:133–153`, `:194–204`.

**FILA 6 — Selo da autoridade ainda incompleto.** Uma cópia literal das duas entradas de `ESPERA` dentro de `abrir_chamado_ausencia_colab` satisfaria as cinco novas expectativas. Os selos antigos já demonstram a técnica de mutar o mapa original e exigir que seus leitores acompanhem a mudança. `app/ponto/tests/test_push_diz_a_espera.py:21–71`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:52–56`, `:131–142`. Execução desse mutante adicional [nao verificado].

## 7. Fecho

- **Segundo juiz e derivação paralela:** a implementação nova consulta `ESPERA`. Os rótulos paralelos anteriores estão nas filas 1 e 2. `app/ponto/services/ausencia.py:987`.
- **Import circular:** nenhum ciclo de inicialização identificado. `app/ponto/services/dia_decidido.py:506`.
- **Selo sem mordida:** os quatro mutantes morreram. A fidelidade à autoridade merece a fila 6. `x_4_placar.txt:3–6`.
- **Órfão:** escritor e leitor do histórico correspondem. A assimetria anterior da API está na fila 5. `app/ponto/views.py:2034`, `app/templates/ponto/partials/painel_ausencia.html:258`.
- **Dinheiro e exportação:** as alterações examinadas atingem apresentação, testes e chave de contexto. `x_7_delta.patch`. [nao verificado]
- **Volta fornecida:** 20.949 testes, zero vermelhos, zero fora da catraca e Ruff zero. `x_5_volta.txt:1`. [nao verificado]

O resultado autoriza colher a volta pelo material apresentado. Banco, logs, entrega efetiva dos pushes e confirmação independente do hash Git [nao verificado]. [nao verificado]

## 20/12 02:09 · sessao 355cf8572168 · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o aval quanto ao limite da tranca e reconferir | onde: app/colaboradores/services/pos_vinculo.py:89-93

## DIVERGÊNCIA

**1. A escrita não termina necessariamente quando a competência tranca.** O aval promete essa fronteira e afirma que nada precisa ser construído. O código demonstra o contrário.

| Caminho | Respeita a tranca? | Prova |
|---|---|---|
| Cron, competência anterior | Sim | `app/escala/services/furos_diarios.py:67-71` |
| Cron, competência corrente | Não | `app/escala/services/furos_diarios.py:61-71` |
| Pós-vínculo | Não | `app/colaboradores/services/pos_vinculo.py:86-93` |
| Porta compartilhada | Não | `app/ponto/portas/celula.py:1877-1905` |

O próprio vínculo admite alteração dentro do piso temporal em competência trancada, conforme o corte O44, e chama o pós-vínculo mesmo quando a regeneração devolve dias barrados. `app/colaboradores/services/vinculo.py:64-80,355-374`.

A fd1 preserva essas fronteiras. Portanto, manter literalmente **«até a competência trancar»** exige adequação do código. A afirmação **«nada a construir»** não se cumpre. `x_1`, `x_6`, hunk de `apurar_colab`.

## NOTAS

### 1. Conferência dos precedentes

| Referência | Conferência |
|---|---|
| L-113 | Confere. Revoga a guarda de regeneração como trava. Sua implementação permanece parcial. `app/docs/LEIS.md:160` |
| LEI-EXPORTADA-B-2511 | Confere como precedente. Recusou ampliar a guarda para 06/07/08. `app/docs/PROMPTS.md:2957` |
| MENOS-E-MAIS-1112-1615 | Confere. Mecanismo novo para casuísmo exige corte Ronald e custo escrito. `CLAUDE.md:175-179`, `app/docs/PROMPTS.md:3759` |
| K6 | Confere no sentido da parada. O alcance literal era a migração dos seis leitores em 08/2026. `app/docs/CORTES.md:86,489` |
| RELATO:4 vivo | Confere com a opção (a) e os custos apresentados. `x_2`, trecho RELATO:4 |
| Verif_j3, seção 2 | Confere a mudança da seleção pelo vínculo ativo para o dono do dia. `x_3`, seção 2, `x_6` |

Os números também conferem entre os anexos. São sete empresas, zero entregues sem tranca nas duas janelas medidas, 6.941 linhas na anterior e 6.502 na corrente. Historicamente, três das sete competências com TXT estão entregues sem tranca. `x_4`, seção 3, `x_5`, seções 1–3.

### 2. Escrita existente e efeito da fd1

Os dois caminhos de escrita já existem na base da fd1. A porta executa `update_or_create` e exclui os dias ausentes da apuração. `app/escala/services/furos_diarios.py:89-102`, `app/colaboradores/services/pos_vinculo.py:89-93`, `app/ponto/portas/celula.py:1892-1904`.

A mudança da seleção produz efeitos concretos no estoque.

| Régua do ativo | Régua do dono | Efeito da fd1 |
|---|---|---|
| Suspeita | Confiável | Pode criar linha antes ausente |
| Confiável | Suspeita | Pode apagar linha existente |
| Suspeita | Sem dono | Pode incluir dia pela ata |

`x_3`, seção 2, `x_6`, hunk de `apurar_colab`.

O aval acerta quanto à mudança de seleção. Convém explicitar que ela também altera quais linhas são criadas e apagadas pela porta existente.

### 3. GUARDA_COMPETENCIA

A guarda contém setembro de 2026. Ela alcança justamente as três competências entregues sem tranca da medida, das empresas 2, 3 e 4. `app/ponto/services/fechamento.py:39-53`, `x_5`, seção 3.

Seu objeto é o recálculo financeiro de `FechamentoMensal` e `DiaPago`. A LEIS.md:161 disciplina essa proteção, conforme DINHEIRO 2. `app/ponto/services/fechamento.py:30-34,773-775`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-39`.

A guarda é independente da escrita de FuroDiario. Sua existência em setembro não altera a decisão sobre reapuração do indicador. `app/ponto/portas/celula.py:1877-1905`.

### 4. Compatibilidade com as leis e K6

A permissão de reapurar depois da entrega é compatível com as leis examinadas. K6 determina a parada com números e define entrega pela existência de TXT vigente. K9 disciplina a geração da célula. Nenhum deles estabelece congelamento de FuroDiario. `app/docs/CORTES.md:489-490`, `app/folha/export.py:668-724`.

O K6 admite a decisão expressa de Ronald como resposta à parada, conforme o rito de pergunta de lei. `CLAUDE.md:193-203`, `x_2`, RELATO:4.

A ressalva material permanece na fronteira da **tranca**, conforme a divergência acima.

### 5. Leitores de FuroDiario

| Leitor | Sítio |
|---|---|
| Universo do próprio cron | `app/escala/services/furos_diarios.py:82-85` |
| Ranking agregado | `app/escala/services/furos_diarios.py:126-155` |
| Ranking por colaborador | `app/escala/services/furos_diarios.py:171-179` |
| Quem Cobrar | `app/relatorios/views.py:1704-1713` |
| Pendências | `app/relatorios/views_pend.py:23-26` |
| Auditoria A4 | `app/chamados/management/commands/auditar_invariantes_chamados.py:1411-1430` |
| Deslogados | `app/ponto/services/deslogados.py:92-102` |
| Placar do pós-vínculo | `app/colaboradores/services/pos_vinculo.py:86-93` |

Nenhum caminho financeiro consumidor de FuroDiario foi identificado. O fechamento usa batidas e células, o TXT usa a apuração do fechamento e sua retenção consulta a célula. `app/ponto/services/fechamento.py:961-993`, `app/folha/views.py:203-210`, `app/folha/export.py:1356-1392`.

Há efeito operacional demonstrável na abertura e no encerramento de pautas de supervisão. `app/ponto/services/pautas_dos_deslogados.py:63-83`.

### 6. Reabertura e limite temporal

Reabrir remove a tranca vigente e permite novamente que a competência anterior entre no cron, enquanto ainda estiver nessa janela. `app/ponto/services/fechamento.py:1803-1812,1844-1851`, `app/escala/services/furos_diarios.py:67-71`.

A corrente e o pós-vínculo já permitem a escrita independentemente da reabertura. Competências mais antigas ficam fora do cron ordinário mesmo sem tranca. `app/escala/services/furos_diarios.py:61-71`, `app/colaboradores/services/pos_vinculo.py:86-93`.

### 7. Bloqueios restantes

O verif_j3 e o verif_fd1 têm um único bloqueio cada, da mesma classe. A decisão de permitir escrita após a entrega responde à lacuna que os originou. `x_3`, seção 2, `x_7`, seção 3, `x_4`, seção 5.

O que permanece é o descumprimento do limite temporal escrito no aval. As filas dos verificadores continuam classificadas como filas nos próprios laudos. `x_3`, `x_7`.

**Não demonstrado** — quantos colaboradores, dias e linhas de uma competência entregue seriam efetivamente criados, atualizados ou apagados pela fd1 em produção. A sonda contém contagens de estoque, sem esse delta. `x_5`, seções 1–3.

**Veredito:** devolver o aval ao chat para decidir se a tranca deve realmente impedir toda reapuração de FuroDiario ou se permanece o comportamento existente. Essa decisão determina se cabe afirmar «nada a construir». `app/ponto/portas/celula.py:1877-1905`, `CLAUDE.md:193-203`.

## 20/12 02:02 · sessao 0c36c6edb54b · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte | onde: app/core/mapa/contrato.py:197

**Diff:** dois arquivos modificados, 98 inserções e 5 remoções.

- Leitura AST restrita aos valores das duas formas de declaração de `JUIZES` (`app/core/mapa/contrato.py:167`).
- Formas desconhecidas acusam arquivo e linha (`app/core/mapa/contrato.py:157`).

**Universo medido**

| | Antes | Depois |
|---|---:|---:|
| Arquivos de juiz | 43 | 42 |
| Arquivos de porta | 39 | 39 |
| Total distinto | 76 | 75 |

O único excedente eliminado foi `holerite/views.py`, citado no passivo de `app/core/juizes.py:1706`.

**RED-CERTO — mutantes propostos**

| Teste | Mutante | [nao verificado]
|---|---|
| R1, linha 78 | Restaurar a varredura integral do AST. |
| R2, linha 96 | Voltar a colher referências de tabelas externas. |
| R3, linha 104 | Remover o reconhecimento de cada forma de declaração, individualmente. |
| R4, linha 113 | Remover a guarda de escritas desconhecidas. |

Referências em `app/core/tests/test_selo_mapa_contrato.py`. Execução dos REDs e dos mutantes [nao verificado].

**Prova e limites**

`py_compile` retornou 0 para os dois arquivos modificados. Cache temporário descartado. O teste original permanece em `app/core/tests/test_selo_mapa_contrato.py:44`, com resultado esperado verde [nao verificado].

Comando exato para o Code, a partir de `app/`:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest core.tests.test_selo_mapa_contrato
```

Certificação da suíte e dos mutantes pendente pelo Code [nao verificado]. [nao verificado]

## 20/12 01:54 · sessao a69289cf4cef · VINCULO-DE-HOJE-FORA-DO-CENSO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: reduzir escopo da juncao e resolver a lacuna de lei | onde: app/escala/services/furos_diarios.py:76

## 1. O que o diff muda

A janela de escrita já existia na main. O diff muda **quais dias entram e quais dias são excluídos dentro dela**. Na main, pelo lado removido de x_4, a régua do vínculo ativo mais recente vetava o colaborador inteiro. Na junção, cada dia responde pela régua do seu dono. `app/escala/services/furos_diarios.py:25-57`, `app/escala/alimentacao.py:362-370`, `x_4_diff.patch`, hunk de `app/escala/services/furos_diarios.py:25`.

Para um dia elegível com previsão positiva:

| Régua do ativo | Régua do dono do dia | Main | Junção |
|---|---|---|---|
| Suspeita | Confiável | Exclui | Cria ou atualiza |
| Confiável ou ausente | Suspeita | Grava | Exclui |
| Suspeita | Suspeita | Exclui | Exclui |
| Confiável | Confiável | Grava | Grava |
| Suspeita | Sem dono | Exclui | Grava |

`app/escala/services/furos_diarios.py:35-57`, `app/ponto/portas/celula.py:1890-1904`.

A porta executa `update_or_create`, renovando `avaliada_em`, e apaga as linhas ausentes da apuração no intervalo solicitado. Ambas as operações já existiam. `app/ponto/portas/celula.py:1877-1905`.

Também já existiam três fronteiras:

- O cron inclui a competência corrente incondicionalmente e a anterior quando estiver sem tranca. `app/escala/services/furos_diarios.py:67-77`.
- Entrega e tranca são estados independentes. `app/folha/export.py:668-705`, `app/ponto/services/fechamento.py:1844-1851`.
- O pós-vínculo chama a mesma porta, inclusive para hoje, sem consultar K6 nessa escrita. `app/colaboradores/services/pos_vinculo.py:62-63,86-95`.

Portanto, existe uma mudança efetiva nas possibilidades de criação e exclusão em competência entregue, embora o alcance temporal da escrita anteceda o diff. `app/escala/services/furos_diarios.py:35-57,67-108`.

A ancestralidade Git da main apresentada em x_4 permanece [nao verificado].

## 2. A proteção da competência exportada alcança FuroDiario?

**FuroDiario está fora do significado específico de GRAVADO financeiro. Seu regime de congelamento na entrega permanece indefinido.** DINHEIRO 2 identifica o GRAVADO como `FechamentoMensal`, enquanto FuroDiario é uma projeção de acompanhamento. `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-39`, `app/escala/models.py:2040-2053`.

| Lei candidata | Resultado da leitura |
|---|---|
| PARADA 2 | Exige `!` para tocar o GRAVADO exportado. Seu objeto financeiro está delimitado em DINHEIRO 2. `CLAUDE.md:189-192` |
| L-092 e L-113 | Disciplinam o fechamento, a guarda, o TXT entregue e a pauta DP. Silenciam sobre o congelamento do indicador. `app/docs/LEIS.md:127,160-161` |
| L-020 e L-052 | Protegem a célula e disciplinam sua regeneração. `app/docs/LEIS.md:71,95` |
| L-050 e L-051 | Disciplinam perguntas e suas fronteiras. `app/docs/LEIS.md:93-94` |
| L-026 | Determina a janela oficial da empresa. `app/docs/LEIS.md:77` |
| L-099 | Exige coerência e tratamento das divergências. Não fixa o término da reapuração operacional. `app/docs/LEIS.md:124` |
| L-121 | Determina a reconstrução de projeções no pouso em competência não exportada e remete as exportadas a L-092/L-113. Não resolve a reapuração rotineira do indicador. `app/docs/LEIS.md:144` |
| L-124 | Disciplina o horizonte das regras do cartório. `app/docs/LEIS.md:147` |
| ESPELHO-ONLINE | Disciplina cálculo, guarda e entrega do TXT. `.claude/skills/dinheiro-e-exportacao/SKILL.md:25-44` |
| K6 e K9 | Definem respectivamente entrega por TXT vigente e proteção da geração da célula. Falta determinar qual fronteira o indicador deve obedecer. `app/docs/CORTES.md:489-490` |
| PRINCÍPIO 7b | Protege o pouso contra achado que mexe em competência exportada. A redação é mais abrangente que a proteção específica do GRAVADO. `CLAUDE.md:162-167` | [nao verificado]

O caminho financeiro consultado lê célula, batidas e fechamento. O próprio encadeamento declara a independência entre `furo_espelho` e `FuroDiario`. `app/ponto/services/fechamento.py:961-993`, `app/folha/views.py:203-210`, `app/config/crons.py:1743-1751`.

Há consequências operacionais possíveis, inclusive alteração da lista de deslogados e abertura ou encerramento de pautas de supervisão. `app/ponto/services/deslogados.py:92-186`, `app/ponto/services/pautas_dos_deslogados.py:59-89`.

Efeito financeiro efetivo em produção [nao verificado].

## 3. Bloqueio ou fila? A decisão de 19/12 se sustenta?

**A liberação de x_6 é insuficiente perante o PRINCÍPIO 7b.** Ele exige reprodução por porta de produção ou dado real, admite encaminhar ao saldo quando demonstrada a ausência de produtor pertinente e determina que a dúvida bloqueie. A ENTRADA-DE-OBRA disciplina a abertura de obra nova. `CLAUDE.md:158-170,233-238`.

O dado fornecido estabelece:

| Medida | Resultado |
|---|---:|
| Empresas examinadas | 7 |
| Competências anteriores entregues sem tranca | 0 |
| Competências correntes entregues sem tranca | 0 |
| Linhas de FuroDiario na anterior | 6.941 |
| Linhas de FuroDiario na corrente | 6.502 |
| Competências históricas entregues sem tranca | 3 |

`x_5_medida_hoje.md:7-35`, dado fornecido. Sonda original [nao verificado].

O zero sustenta a interseção vazia **no instante e universo medidos**. As três competências históricas de setembro demonstram que o estado entregue sem tranca existe no dado fornecido. A ocorrência de alterações de FuroDiario nesse estado permanece [nao verificado].

A virada é determinada pela janela oficial:

| Data da execução | Anterior | Corrente |
|---|---|---|
| 19 e 20/12/2026 | 21/10–20/11 | 21/11–20/12 |
| **21/12/2026** | **21/11–20/12** | 21/12–20/01/2027 |

`app/ponto/janelas.py:22-45`.

O cron de 21/12 pode reapurar a competência que acaba de se tornar anterior, incluindo o dia 20/12, enquanto estiver sem tranca. Uma entrega da corrente também pode ser alcançada antes da virada, pois sua inclusão independe de K6. `app/escala/services/furos_diarios.py:26,67-108`.

Estado das competências após a sonda e quantidade de dias efetivamente alterados [nao verificado].

A condição de reabertura registrada em x_6, limitada à competência anterior entregue sem tranca, deixa descoberta a corrente. A existência anterior da escrita e a possibilidade de `git revert` tampouco eliminam o delta de criação e exclusão. `x_6_decisao_1912.md:3`, `app/escala/services/furos_diarios.py:35-57,67-108`, `CLAUDE.md:162-170`.

**Veredito:** manter um bloqueio por dúvida sobre a fronteira protegida. A escrita indevida efetivamente ocorrida em produção [nao verificado]. `CLAUDE.md:162-167`.

## 4. LACO

**Reduzir escopo da junção, retirando fd1 enquanto se resolve a fronteira.** Os dois verificadores apontam o mesmo arquivo com contagem 1 → 1, situação prevista no LACO. `x_1_verif_fd1.md:1`, `x_2_verif_j3.md:1`, `CLAUDE.md:212-221`.

O corte posterior exige medir o impacto pela função real, e o corte de 19/12 amplia o gatilho do LACO para reprovações da mesma classe. `app/docs/CORTES.md:744,854-859`.

A fatia lt2 pode ser candidata a pouso independente, condicionada aos seus próprios portões. A certificação dessa junção reduzida permanece [nao verificado]. [nao verificado]

A lei escrita sustenta consultar o dono do dia, como faz fd1. A questão temporal do indicador permanece em aberto. `app/escala/alimentacao.py:281-298,362-370`, `app/escala/services/furos_diarios.py:35-56`.

Se a decisão de lei for congelar **toda escrita** na entrega, o sítio adequado será `gravar_furos`, alcançando criação, atualização e exclusão pelo cron e pós-vínculo, mediante K6 e a janela oficial. Uma guarda somente em `furos_diarios.py:76` seria insuficiente. `app/ponto/portas/celula.py:1877-1905`, `app/folha/export.py:668-705`, `app/ponto/janelas.py:72-84`, `app/colaboradores/services/pos_vinculo.py:86-95`.

**RED condicionado a essa decisão:**

- Competência entregue sem tranca, com linhas a criar, atualizar e apagar. Exigir preservação integral do estoque, inclusive PK e `avaliada_em`. `app/ponto/portas/celula.py:1890-1904`.
- Competência aberta e TXT revogado sem substituta devem permitir reapuração. A anterior trancada deve continuar sendo pulada pelo cron. `app/folha/export.py:668-705`, `app/escala/services/furos_diarios.py:72-77`.
- Exercitar a corrente entregue e o pós-vínculo atravessando competências. `app/escala/services/furos_diarios.py:67-108`, `app/colaboradores/services/pos_vinculo.py:86-95`.

Os novos testes de fd1 exercitam a competência corrente em 20/08. O teste anterior existente certifica a seleção pela tranca usando universo vazio. A fronteira da entrega permanece sem RED demonstrado. `app/escala/tests/test_furos_diarios_vinculo_do_dia.py:25-41,91-119`, `app/escala/tests/test_apurar_janela_anterior.py:12-26`.

## 5. Lacuna de lei

**lei: FuroDiario permanece uma projeção operacional reapurável nas janelas vigentes após a entrega do TXT, ou vira fotografia enquanto houver TXT vigente?**

A PARADA 3 exige resolver essa lacuna mediante as candidatas lidas, números e custos. A cura mais restritiva da PARADA 5 pressupõe bug provado. `CLAUDE.md:193-203,219-221`, `.claude/skills/paradas-e-avais/SKILL.md:38-46`.

| Opção | Custo |
|---|---|
| A — Manter reapuração nas janelas vigentes | Preserva a atualização operacional. Indicadores históricos e pautas podem mudar após a entrega. `app/escala/services/furos_diarios.py:67-108`, `app/ponto/services/pautas_dos_deslogados.py:59-89` |
| B — Congelar na entrega pelo K6 | Preserva o indicador entregue. Pode deixar divergência posterior entre a ata e o indicador, além de exigir proteção comum ao cron e pós-vínculo. `app/escala/services/furos_diarios.py:29-57`, `app/ponto/portas/celula.py:1877-1905` |

Custo quantitativo de cada opção em colaboradores, dias e operações de escrita [nao verificado].

A decisão de 19/12 pode permanecer como registro da medida pontual e subsídio à ENTRADA-DE-OBRA. Para liberar fd1, falta resolver a lacuna e certificar a fronteira exigida pelo portão do pouso. `CLAUDE.md:162-167,193-221,233-238`. [nao verificado]

## 20/12 01:54 · sessao 1db20d5734fa · - · - · origem=Ronald (tmux)

**Lacuna de lei sobre o congelamento de FuroDiario na entrega.**

| Lei candidata | Alcance |
|---|---|
| L-020 e L-052 | Protegem a célula e disciplinam sua regeneração. `app/docs/LEIS.md:71,95` |
| L-092 e DINHEIRO 2 | Protegem expressamente `FechamentoMensal` nas competências cadastradas na guarda. `app/docs/LEIS.md:127,161`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-39` |
| L-113 e ESPELHO-ONLINE | Autorizam recálculo fora da guarda, conservando o histórico do TXT. `app/docs/LEIS.md:160-161`, `app/docs/CORTES.md:726` |
| L-099 | Exige coerência e idempotência dos leitores, sem definir congelamento temporal do indicador. `app/docs/LEIS.md:124` |
| L-121 | Disciplina reconstrução de projeções no pouso e remete exportadas à L-092/L-113. `app/docs/LEIS.md:144` |
| L-124 | Disciplina horizonte das regras do cartório. `app/docs/LEIS.md:147` |
| K6 e K9 | Definem entrega e guarda da geração de células, respectivamente. `app/docs/CORTES.md:489-490` |

A L-110 determina que a referência seja a lei e que sua lacuna origine pergunta antes da construção. A existência da escrita anterior serve à medida de impacto. `app/docs/LEIS.md:138`.

O LACO deve ser aplicado pela repetição do bloqueio. O corte de 19/12 exige decisão de continuar, reduzir ou redesenhar antes de novo construtor, inclusive quando o arquivo diverge e a classe coincide. `app/docs/CORTES.md:854-859`.

A redução por impacto inferior a dez colaboradores exige medida pela função real e ausência de exportada errada. `app/docs/CORTES.md:744,751`. O alcance futuro após a virada permanece [nao verificado].

A cura mais restritiva da PARADA 5 pressupõe bug provado. A escolha de congelar esse indicador constitui decisão de negócio ainda pendente. `.claude/skills/paradas-e-avais/SKILL.md:38-46`, `app/docs/LEIS.md:140`.

## 20/12 01:54 · sessao f651b441a735 · - · - · origem=Ronald (tmux)

- **Bloqueia 1 pelo estado de dúvida.** O PRINCÍPIO julga por achado, abrange alteração de competência exportada independentemente de dinheiro errado, exige reprodução por porta de produção ou dado real e determina que dúvida bloqueia. A ENTRADA-DE-OBRA restringe a abertura de obras novas, sem revogar esse portão. `CLAUDE.md:158-170,233-238`.

- A decisão x_6 sustenta o alcance instantâneo vazio das duas janelas, conforme x_5, cuja fonte original permanece [nao verificado]. Não demonstra a invariância desse alcance. Em 21/12/2026, a competência 21/11–20/12 vira anterior e a corrente passa a 21/12–20/01/2027. A corrente entra incondicionalmente no cron, a anterior entra enquanto estiver sem tranca. Nenhuma dessas escolhas consulta entrega. `app/ponto/janelas.py:22-45,72-84`, `app/escala/services/furos_diarios.py:67-77`. Estado após a virada e diferenças efetivas por colaborador/dia [nao verificado].

- A prova de execução combinando exportação vigente, ausência de tranca e delta pelo cron permanece [nao verificado]. O teste específico da janela anterior usa `colabs=[]` e `PeriodoFechado`, certificando a seleção de janelas. `app/escala/tests/test_apurar_janela_anterior.py:13-26`. O teste de escrita do diff certifica preservação de PKs e exclusão de dias suspeitos, sem estabelecer a fronteira da entrega. `app/escala/tests/test_furos_diarios_vinculo_do_dia.py:109-119`.

- O LAÇO dispara pela repetição do arquivo e da contagem de bloqueios. `CLAUDE.md:212-221`. O corte posterior LACO-MEDE-IMPACTO exige medida pelo juiz real antes da decisão, por competência, e reduz alcance inferior a dez colaboradores sem exportação errada a lista ou aviso. `app/docs/CORTES.md:744`. O corte de 19/12 amplia o LAÇO por classe e acrescenta a quarta pergunta de entrada, sobre dependência de juiz em processo de unificação, com aplicação imediata às obras vivas. `app/docs/CORTES.md:854-859`. O vínculo do dia já possui juiz declarado. `app/docs/CORTES.md:498`. Dependência atual de outra obra [nao verificado].

- **Reduzir o escopo**, mantendo a fatia fd1 estacionada até resolver a fronteira e permitindo seguir as fatias independentes, observados seus portões. Lei escrita que responda autoriza decisão contestável, enquanto lacuna real exige pergunta com números, candidatas, duas opções e custos. `CLAUDE.md:193-203,212-228`. A cura mais restritiva por decisão técnica pressupõe bug provado. `.claude/skills/paradas-e-avais/SKILL.md:40-46`.

## 20/12 01:53 · sessao 00fc5105f077 · - · - · origem=Ronald (tmux)

**A prova de código confirma a alteração de quais linhas podem ser escritas ou excluídas, dentro de janelas já alcançadas antes do diff.**

- O cron inclui sempre a corrente e inclui a anterior enquanto não trancada. A porta utiliza `update_or_create`, renova `avaliada_em` e exclui os dias ausentes do resultado. O pós-vínculo também chama essa porta, inclusive para hoje. `app/escala/services/furos_diarios.py:67-108`, `app/ponto/portas/celula.py:1877-1905`, `app/colaboradores/services/pos_vinculo.py:86-95`.
- Entrega e tranca são predicados independentes. `app/folha/export.py:668-705`, `app/ponto/services/fechamento.py:1844-1851`.
- Em 21/12/2026, para corte 21, a competência 21/11–20/12 vira anterior. Seu estado futuro de entrega/tranca permanece [nao verificado]. `app/ponto/janelas.py:22-45,72-84`.
- FuroDiario é agregado de acompanhamento. O cálculo financeiro recebe célula e batidas, o TXT recebe fechamento e classificação. `app/escala/models.py:2040-2053`, `app/ponto/services/fechamento.py:961-993`, `app/folha/views.py:203-210`, `app/folha/export.py:824-855,1096-1101`, `app/config/crons.py:1743-1751`.
- Há consequências operacionais possíveis no ranking, pendências, auditoria e abertura/fechamento de pautas de deslogados. `app/escala/services/furos_diarios.py:122-177,246-314`, `app/relatorios/views_pend.py:23-31`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1410-1430`, `app/ponto/services/deslogados.py:92-186`, `app/ponto/services/pautas_dos_deslogados.py:59-89`. Consequências efetivas em produção [nao verificado].
- Os novos testes exercitam competência corrente. O teste anterior de seleção por tranca usa universo vazio. A preservação do estoque diante de TXT vigente permanece [nao verificado]. `app/escala/tests/test_furos_diarios_vinculo_do_dia.py:25-41,91-119`, `app/escala/tests/test_apurar_janela_anterior.py:12-26`.

## 20/12 01:51 · sessao 468daa758cab · VINCULO-DE-HOJE-FORA-DO-CENSO · sonda · origem=Code

RESUMO: achado 3 | proximo: [nao verificado] | onde: sonda/anexos:20,22,25

As referências correspondem às linhas do bloco fornecido, contando `sonda_leitura` como linha 1. Arquivo original [nao verificado].

### 1. Por empresa

- Anterior — 2026-10-21 a 2026-11-20.
- Corrente — 2026-11-21 a 2026-12-20. (`sonda/anexos:4-17`)

| Empresa PK | Anterior entregue | Trancada | Furos | Corrente entregue | Trancada | Furos | Fonte |
|---:|---|---|---:|---|---|---:|---|
| 1 | False | False | 25 | False | False | 0 | `sonda/anexos:4-5` |
| 2 | False | False | 5513 | False | False | 5319 | `sonda/anexos:6-7` |
| 3 | False | False | 1166 | False | False | 962 | `sonda/anexos:8-9` |
| 4 | False | False | 237 | False | False | 221 | `sonda/anexos:10-11` |
| 20 | False | False | 0 | False | False | 0 | `sonda/anexos:12-13` |
| 21 | False | False | 0 | False | False | 0 | `sonda/anexos:14-15` |
| 29 | False | False | 0 | False | False | 0 | `sonda/anexos:16-17` |

### 2. Empresas entregues sem tranca

- Anterior — **0**. (`sonda/anexos:4-17`)
- Corrente — **0**. (`sonda/anexos:4-17`)

### 3. Histórico de TXT

Total de triplas com TXT — **7**. (`sonda/anexos:26`)

Entregues sem tranca — **3**. (`sonda/anexos:19-25`)

| Empresa PK | Competência | Primeiro TXT | Entregue | Trancada | Fonte |
|---:|---|---|---|---|---|
| 2 | 09/2026 | 2026-09-28 | True | False | `sonda/anexos:20` |
| 3 | 09/2026 | 2026-09-28 | True | False | `sonda/anexos:22` |
| 4 | 09/2026 | 2026-09-28 | True | False | `sonda/anexos:25` |

## 20/12 01:49 · sessao 157bde265865 · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 17 | proximo: resolver a escrita de FuroDiario em competencia entregue e provar a fronteira | onde: app/escala/services/furos_diarios.py:76

A inteira da junção está verde, com 20.973 testes, 95 pulados e 28 falhas esperadas. O bloqueio identificado em fd1 permanece demonstrável pelo código. A sonda fornecida não demonstra sua ocorrência no estoque atual. `x_4_inteira.txt:1-5`, `x_5_placares.txt:15-17`, `app/escala/services/furos_diarios.py:72-108`.

## 1. Escritores, leitores e significado dos campos

| Campo ou valor | Escritor ou fonte | Leitor |
|---|---|---|
| `EscalaColaborador.data_inicio`, `data_fim`, `ativa` | Porta de vínculo, incluindo encerramento e absorção | Juíza de vigência e dona do dia. `app/colaboradores/services/vinculo.py:227-322`, `:609-669`, `:816-827`, `app/escala/alimentacao.py:207-298` |
| `CelulaDia.escala_geradora_id` | Porta da célula, na geração e regeneração | `vinculo_do_dia`, alimentada por `vinculos_dos_dias`. `app/ponto/portas/celula.py:346-352`, `:1470`, `app/escala/alimentacao.py:281-298`, `:367-370` |
| `data`, `tipo_dia`, lâmpadas, órfãs e cobertura parcial | Célula e ata do cartório | `grade_da_celula`, `contagem_de_marcos`, `apurar_colab`. `app/ponto/services/cartorio.py:763-807`, `app/escala/services/leitor_celula.py:515-574`, `app/relatorios/furos.py:53-59` |
| `isento_ponto` | Tela Passe Livre pela porta de cadastro | Juiz de isenção e apuração de furos. `app/colaboradores/views.py:181-184`, `app/core/constants.py:13-18`, `app/escala/services/furos_diarios.py:28` |
| `regua_confianca`, `regua_classe`, `regua_avaliada_em` | Termômetro e atos de corroboração pela porta `gravar_regua` | `rotulo_regua_para_espelho`, apuração de furos, universo da empresa e juiz de chamados. `app/escala/regua_defesa.py:660-666`, `:728-767`, `app/colaboradores/services/vinculo.py:1086-1121`, `app/chamados/juizes.py:579-581` |
| `FuroDiario.data`, `marcos_previstos`, `marcos_furados`, `orfas`, `avaliada_em` | `gravar_furos`, chamada pelo cron e pelo pós-vínculo | Rankings, Quem Cobrar, pendências, auditoria A4 e deslogados. `app/ponto/portas/celula.py:1877-1904`, `app/escala/services/furos_diarios.py:107-108`, `:132-186`, `app/colaboradores/services/pos_vinculo.py:89-93`, `app/ponto/services/deslogados.py:94-102` |
| `rbac_ver_painel_situacional` | Migration, semente de grupos e edição de permissões | `tem_acao`, tela, lote e célula viva. `app/colaboradores/migrations/0035_catalogo_acoes_rbac_2.py:12-38`, `app/colaboradores/signals.py:25-31`, `app/core/views_quadro.py:37-45`, `app/colaboradores/mixins.py:322-331`, `app/colaboradores/views.py:2726`, `:2918`, `app/colaboradores/painel_cell.py:74` |

### Fronteiras do dia

- A vigência inclui `data_inicio` e `data_fim`. A troca em 05/08 encerra o anterior em 04/08. `app/escala/alimentacao.py:227-235`, `app/colaboradores/services/vinculo.py:227`.
- Grade, carga dos donos e exclusão de FuroDiario usam intervalo inclusivo. A apuração ordinária termina em ontem. `app/escala/services/leitor_celula.py:515-574`, `app/escala/alimentacao.py:76-80`, `app/escala/services/furos_diarios.py:26-28`, `app/ponto/portas/celula.py:1900-1904`.
- O pós-vínculo inclui hoje mediante `hoje + 1 dia`. Deslogados também lê até hoje, inclusive. Essas diferenças de fronteira são anteriores ao diff. `app/colaboradores/services/pos_vinculo.py:62-63`, `:89-93`, `app/ponto/services/deslogados.py:98-102`.
- A régua é o estado gravado do vínculo no momento da leitura. O termômetro ordinário percorre vínculos ativos. Uma avaliação histórica específica para cada data apurada permanece [nao verificado]. `app/escala/regua_defesa.py:618-631`, `app/escala/management/commands/termometro_regua.py:33-43`.

## 2. Diferenças entre main e junção

A main fornecida veta o colaborador inteiro pela régua do vínculo ativo mais recente. A junção veta individualmente os dias segundo a régua do respectivo dono. `x_1_diff_que_pousa.patch`, trecho de `app/escala/services/furos_diarios.py:25`, `app/escala/services/furos_diarios.py:35-56`.

Para um dia elegível com previsão positiva, a partição completa é:

| Régua consultada pela main | Régua do dono do dia | Main | Junção e efeito na próxima rodada |
|---|---|---|---|
| Confiável ou ausente | Confiável | Inclui | Inclui e atualiza |
| Suspeita | Suspeita | Exclui | Exclui e apaga |
| Suspeita | Confiável | Exclui | Inclui, cria ou recupera |
| Confiável ou ausente | Suspeita | Inclui | Exclui e apaga |
| Suspeita | Sem dono | Exclui | Inclui pela ata |
| Confiável ou ausente | Sem dono | Inclui | Inclui pela ata |

`app/escala/services/furos_diarios.py:35-56`, `app/ponto/portas/celula.py:1890-1904`, `x_1_diff_que_pousa.patch`, trecho removido de `apurar_colab`.

Nos quatro primeiros casos, a junção segue a autoridade do vínculo do dia. Nos dois últimos, a regra geral de cobrança para uma geradora inválida merece a ressalva da FILA 1. `app/escala/alimentacao.py:281-298`, `app/escala/services/furos_diarios.py:50-56`.

O termo «suspeita» nesse quadro abrange qualquer retorno diferente de `None` do leitor da régua, inclusive faixa incerta. A regra já era essa na main. `app/escala/regua_defesa.py:581`, `:597-631`.

A troca testada produz os seguintes resultados, considerando dois marcos furados por dia.

| Cenário | Main | Junção |
|---|---|---|
| Atual suspeito | Nenhum dia | 03 e 04/08 |
| Anterior suspeito | Cinco dias | 05, 06 e 07/08 |
| Vínculo único suspeito | Nenhum dia | Nenhum dia |

`app/escala/tests/test_furos_diarios_vinculo_do_dia.py:91-119`.

Isenção, ausência integral, ausência parcial, folga e previsão zero continuam sujeitos aos mesmos filtros. `app/escala/services/furos_diarios.py:26-28`, `:45-56`.

### BLOQUEIA 1 — Escrita em competência entregue

**Já estava em x_2, bloqueio 1. A sonda de x_5 não o encerra.**

Contraexemplo concreto de código:

1. Empresa com corte 21, execução em 22/08, competência de agosto entregue e ainda sem tranca.
2. O juiz `competencia_entregue` responde verdadeiro diante de TXT vigente. `competencia_trancada` consulta outro registro.
3. O cron inclui 21/07–20/08 porque verifica somente a tranca.
4. Com o vínculo atual suspeito e o anterior confiável, a junção cria ou recupera os FuroDiario de 03 e 04/08 nessa competência.

`app/ponto/janelas.py:22-45`, `app/folha/export.py:668-705`, `app/ponto/services/fechamento.py:1844-1851`, `app/escala/services/furos_diarios.py:72-108`, `app/ponto/portas/celula.py:1892-1904`.

O estado entregue sem tranca tem produtor no código. A geração do TXT registra `ExportacaoDominio` e devolve o arquivo, independentemente do ato de trancar. `app/folha/views.py:279-320`, `app/folha/models.py:174-188`.

Há ainda duas fronteiras a considerar na resolução:

- A janela corrente entra incondicionalmente no cron. `app/escala/services/furos_diarios.py:67-77`.
- O pós-vínculo grava o trecho inteiro solicitado, sem consultar K6 nessa escrita. `app/colaboradores/services/pos_vinculo.py:86-93`.

**Alcance medido:** sete empresas aparecem com `entregue=False trancada=False`. Nenhuma entregue sem tranca está listada. O estoque de criações, exclusões e alterações permanece [nao verificado]. `x_5_placares.txt:15-17`.

Pelo critério solicitado de escrita em exportada, mantenho o bloqueio. Alteração efetiva de dinheiro, do TXT entregue ou de FuroDiario de uma competência entregue em produção permanece [nao verificado]. O TXT é montado pela apuração do fechamento, enquanto FuroDiario é a projeção de acompanhamento. `app/folha/views.py:203-210`, `app/escala/models.py:2040-2052`.

## 3. Segurança da chave `donos[(colab.pk, dt_)]`

**Nenhum `KeyError` demonstrado para a grade real.**

O leitor produz uma lista de dias com datas dentro da janela. O carregador recebe todos os pares que poderão chegar ao acesso indexado e devolve uma entrada para cada par, inclusive quando a resposta é `None`. `app/escala/services/leitor_celula.py:515-574`, `app/escala/services/furos_diarios.py:35-50`, `app/escala/alimentacao.py:362-370`.

| Caso | Resposta da autoridade |
|---|---|
| Dia sem dono | Chave presente, valor `None` |
| Inativo com término válido | Continua dono das datas que cobre |
| Inativo sem término, sem geradora | Fica fora da candidatura |
| Inativo sem término, nomeado pela célula | A geradora prevalece, conforme o teste existente | [nao verificado]
| Dois vínculos sobrepostos | A geradora válida prevalece. Sem geradora, usa atividade e início |
| Geradora fora da vigência | Carregada pelo `mais`, mas juíza responde `None` |
| Dia sem célula | Grade responde `sem_celula`, sem apuração |

`app/escala/alimentacao.py:207-298`, `:362-370`, `app/escala/tests/test_o142_morto_sem_fim_nao_e_dono.py:151-157`, `app/escala/services/leitor_celula.py:521-523`.

### FILA 1 — Ata positiva com geradora inválida

**Já estava em x_2, fila 1.**

Contraexemplo: ata de trabalho em 05/08 apontando para geradora encerrada em 04/08, com vínculo atual suspeito. A main exclui o dia. A junção pode criar FuroDiario porque a juíza devolve `None` e a ata continua positiva. `app/escala/alimentacao.py:281-298`, `app/escala/services/leitor_celula.py:525-553`, `app/escala/services/furos_diarios.py:50-56`.

O teste antigo prova ata positiva sem vínculo cadastrado. O caso específico da geradora inválida está sem prova dedicada de apuração. A autorização D2 citada por x_2 [nao verificado], pois seu documento de origem não foi anexado. `app/escala/tests/test_hx_furos_diarios_celula.py:13-30`, `app/escala/tests/test_escala_vigente_pergunta_a_celula.py:80-86`.

## 4. Consultas do cron

### FILA 13 — Custo adicional por colaborador e janela

**Achado novo, ausente de x_2 e x_3.**

A carga dos donos executa duas consultas, mais uma quando precisa buscar geradoras ausentes da seleção inicial. O leitor da régua usa campos já carregados, sem consulta adicional por dia. `app/escala/alimentacao.py:54-80`, `:107-163`, `:362-370`, `app/escala/regua_defesa.py:618-631`.

Para cada janela não vazia de um colaborador anteriormente aceito e com vínculo ativo encontrado, a carga substitui uma consulta pelo ativo por duas ou três consultas. O aumento isolado é de uma ou duas consultas.

Contraexemplo de escala: 100 colaboradores, duas janelas não vazias, todos com vínculo ativo anteriormente aceito. São 200 cargas, com acréscimo de 200 a 400 consultas somente nessa substituição. `app/escala/services/furos_diarios.py:72-98`, `app/escala/alimentacao.py:362-370`.

Para colaboradores antes vetados integralmente, também passam a executar a leitura da grade e possíveis escritas dos dias confiáveis. `x_1_diff_que_pousa.patch`, trecho de `apurar_colab`, `app/escala/services/furos_diarios.py:35-56`, `:98-108`.

O teste comprova igualdade entre cinco e trinta dias para um colaborador com dois vínculos. Ele executa as autoridades reais mediante `wraps`. Não mede o cron inteiro de uma empresa. Tempo, SQL total e impacto no orçamento de produção [nao verificado]. `app/escala/tests/test_furos_diarios_vinculo_do_dia.py:121-144`.

## 5. Leitores de FuroDiario afetados

### FILA 2 — `apurado` esconde cadastro suspeito

**Já estava em x_2, fila 2.**

Dois dias confiáveis recuperados antes de uma troca para vínculo suspeito fazem o colaborador receber `classe='apurado'`. O relatório de pendências cadastrais exclui essa classe e deixa de apresentar a suspeita atual. `app/escala/services/furos_diarios.py:277-282`, `:300-314`, `app/relatorios/pendencias.py:123-133`.

### FILA 3 — Ranking por template atribui o passado ao ativo

**Já estava em x_2, fila 3.**

Se os dias 03 e 04/08 pertencem ao template A e o vínculo atual usa template B, os furos recuperados entram agrupados em B. A dívida permanece expressamente em `ABERTO`. `app/escala/services/furos_diarios.py:119`, `:155-159`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:221-222`.

### FILA 4 — Deslogados e pauta de supervisão

**Já estava em x_2, fila 4.**

Dois plantões integralmente furados, recuperados antes da troca para vínculo suspeito, podem formar uma corrida de deslogamento. Satisfeitos os demais predicados, o comando encadeado grava o retrato e abre pauta. A exclusão dos dias suspeitos também pode retirar um colaborador da lista e fechar a pauta existente. `app/ponto/services/deslogados.py:64-65`, `:94-186`, `app/ponto/management/commands/lavrar_deslogados.py:69-82`, `app/ponto/services/pautas_dos_deslogados.py:63-89`, `app/config/crons.py:1680-1682`.

A necessidade de modificar a regra de deslogados permanece [nao verificado].

A auditoria A4 também muda seu universo quando um par ganha ou perde FuroDiario furado. Ela consulta o dia do fato pelo juiz e cruza os pares com `marcos_furados__gt=0`. `app/chamados/management/commands/auditar_invariantes_chamados.py:1379-1389`, `:1411-1430`.

## 6. Lote situacional

O diff contra a main altera somente o corpo da resposta de recusa. O predicado de autorização já estava presente no lado removido do patch.

| Usuário | Main | Junção |
|---|---|---|
| Anônimo | Redirecionamento para login | Igual |
| Staff sem ação | 403 | 403 |
| Pessoa autorizada sem staff | 200 | 200 |
| Superusuário | 200 | 200 |

`x_1_diff_que_pousa.patch`, trecho de `app/colaboradores/views.py:2917`, `app/colaboradores/views.py:2716-2728`, `:2903-2920`, `app/colaboradores/mixins.py:322-331`.

O consumidor HTMX trata 403 pelo status e apresenta recado próprio. O texto antigo não participa dessa decisão. Dependência externa do texto antigo [nao verificado]. `app/templates/core/_dialogo.html:56-73`.

### Filas confirmadas de x_3

| Achado | Contraexemplo conferido | Origem |
|---|---|---|
| **FILA 5 — Interrupção do lote** | Revogação entre lotes mantém a sentinela de carregamento e apresenta mensagem de sessão expirada. Inserção de página de login após 302 no navegador [nao verificado]. `app/templates/core/_dialogo.html:56-73`, `app/templates/colaboradores/partials/_ps_lote.html:12` | x_3 F01 |
| **FILA 6 — Botão por staff** | Pessoa sem staff e com ação recebe 200 nas rotas, mas não recebe o botão. `app/colaboradores/tests/test_lote_situacional_exige_acao.py:61-68`, `app/templates/colaboradores/partials/botao_painel_situacional.html:2` | x_3 F02 |
| **FILA 7 — Busca divergente** | 31 resultados exclusivamente por matrícula. A tela inclui os primeiros 30 e o lote perde o restante. `app/colaboradores/views.py:2784-2787`, `:2947-2949` | x_3 F03 |
| **FILA 8 — Praça móvel** | Tela aberta na praça A sem parâmetro explícito, preferência alterada para B em outra aba. O próximo lote consulta B. `app/colaboradores/views.py:2733-2737`, `:2895-2900`, `:2930-2931` | x_3 F04 |
| **FILA 9 — Célula viva com universo ampliado** | Um leitor autorizado consulta diretamente colaborador desligado por PK, excluído do universo operacional da tela. `app/colaboradores/painel_cell.py:74-81`, `app/colaboradores/queries.py:25-29`, `:50-63` | x_3 F05 |
| **FILA 10 — Derivação paralela da linha viva** | Device ativo e última batida há dois dias. O painel de sete dias apresenta atividade e a atualização individual pode pintar «sem device ativo». `app/colaboradores/painel_cell.py:27-71`, `app/colaboradores/services/situacional.py:176-180`, `app/templates/colaboradores/partials/_ps_linha.html:12` | x_3 F06 |
| **FILA 11 — Semente DP divergente** | Dois grupos DP, um anterior à migration e outro criado posteriormente, sem edição manual. Recebem permissões diferentes. `app/colaboradores/migrations/0035_catalogo_acoes_rbac_2.py:18-20`, `app/colaboradores/mixins.py:363-369` | x_3 F07 |
| **FILA 12 — Selo de paginação incompleto** | Lote que devolve apenas uma linha distinta das primeiras 30 satisfaz a asserção de não interseção. `app/core/tests/test_selo_placar_situacional.py:246-261` | x_3 F08 |

Todos esses caminhos antecedem a alteração do recado demonstrada em x_1. Ocorrência concreta em produção [nao verificado].

## 7. Junção, órfãos e classes de reprovação

A cópia contém os cinco testes de fd1, os dois de lt2, a alteração de `apurar_colab`, a mensagem equiparada à tela e a transferência do sítio para `CURADOS`. `app/escala/tests/test_furos_diarios_vinculo_do_dia.py:91-144`, `app/colaboradores/tests/test_lote_situacional_exige_acao.py:48-68`, `app/escala/services/furos_diarios.py:35-56`, `app/colaboradores/views.py:2920`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:44`.

A equivalência integral com os commits `a37f8a695` e `0495b28fb`, seus ancestrais e a main permanece [nao verificado]. A cópia não disponibiliza o histórico Git.

### FILA 14 — Relógio fora da borda

**Achado novo, ausente de x_2 e x_3.**

`apurar` aceita `hoje` explícito, mas `colaboradores_em_operacao` consulta novamente `timezone.localdate()`. Contraexemplo: reexecutar apuração para 20/08 no dia seguinte, quando um vínculo já deixou de cobrir hoje. Um colaborador sem FuroDiario prévio pode ficar fora do universo. `app/escala/services/furos_diarios.py:66-94`, `app/colaboradores/queries.py:59-63`.

É anterior ao diff. Os dois novos testes congelam o relógio. `app/escala/tests/test_furos_diarios_vinculo_do_dia.py:37`, `app/colaboradores/tests/test_lote_situacional_exige_acao.py:15`.

### FILA 15 — Documentação de autoridade envelhecida

**Achado novo, ausente de x_2 e x_3.**

- O modelo FuroDiario declara `apurar` como escritor único, embora o pós-vínculo também chame a porta. `app/escala/models.py:2040-2043`, `app/colaboradores/services/pos_vinculo.py:89-93`.
- A docstring da tela declara DP/RH bloqueado, embora DP possa receber a ação. `app/colaboradores/views.py:2718-2728`, `app/colaboradores/mixins.py:363-369`.

Ambas as divergências são anteriores à junção. Import morto ou função tornada órfã pelo diff [nao verificado].

### FILA 16 — Proveniência do RED de lt2

**Achado novo da comparação de x_1 com x_5.**

O RED de lt2 informa duas falhas compatíveis com o retorno ao juiz por staff. Contra a main exibida em x_1, a autorização por ação já existe. A diferença diretamente demonstrável é a igualdade do corpo de 403, testada na linha 59. `x_5_placares.txt:8-11`, `app/colaboradores/tests/test_lote_situacional_exige_acao.py:55-68`, `app/colaboradores/views.py:2918-2920`.

O RED fornecido comprova o recorte informado. Sua execução contra a base exata de x_1 [nao verificado].

### FILA 17 — Duas leituras temporais da mesma célula

**Achado novo, ausente de x_2 e x_3.**

Contraexemplo de intercalação: a apuração lê a ata antiga, uma regeneração muda a geradora, e a carga seguinte lê a geradora nova. A decisão resultante combina marcos da primeira leitura com a régua da segunda. O `atomic` da escrita começa posteriormente. `app/escala/services/furos_diarios.py:34-39`, `app/escala/services/leitor_celula.py:497-500`, `app/ponto/portas/celula.py:346-352`, `:1892-1904`.

Uma ocorrência concorrente em produção e seu impacto persistente [nao verificado].

### Catraca das classes recorrentes

| Classe | Resultado |
|---|---|
| Segundo juiz | Nenhum novo demonstrado. A carga delega ao juiz existente. `app/escala/alimentacao.py:370` |
| Segundo escritor fora da porta | Nenhum novo demonstrado. `app/escala/services/furos_diarios.py:106-108`, `app/ponto/portas/celula.py:1877` |
| Relógio fora da borda | FILA 14 |
| Derivação paralela | FILA 10, anterior à junção |
| Selo sem mordida | O selo estrutural e os novos comportamentais têm mordida informada. FILAS 12 e 16 permanecem |
| Ordem de trava | BLOQUEIA 1 e FILA 17 |
| Pouso antes do pré-requisito | Guarda RBAC presente na main fornecida. Ancestralidade dos commits [nao verificado] | [nao verificado]
| Campo com dois significados | FILA 2 |

## 8. Certidão das provas

| Recorte | Controle | RED | Mutantes |
|---|---|---|---|
| fd1 | 28 verdes | 8 falhas | M1: 8, M2: 7, M3: 6 |
| lt2 | 43 verdes | 2 falhas | M1: 2, M2: 1 |

`x_5_placares.txt:1-11`.

A inteira informa `rc=0`, hash solicitado e 20.973 testes. Não há regressão de suíte informada. Os tracebacks individuais dos mutantes, Ruff da junção e confirmação independente do hash [nao verificado]. `x_4_inteira.txt:1-5`

[truncado em 20000 de 20376 caracteres]

## 20/12 01:38 · sessao 1e2070c6d599 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: rodar as duas sondas de leitura | onde: app/colaboradores/services/colaborador.py:160, app/chamados/models.py:1442

## Resultado da ENTRADA-DE-OBRA

| Obra | (1) Já faz? | (2) Quanto afeta? | (3) Cabe na origem? | (4) Depende de juiz em obra viva? |
|---|---|---|---|---|
| CDV-D3-SAVE-INTEGRAL | Parcialmente. Desligamento corrigido. Quatro portas ainda integrais. | Dano [nao verificado]. | Sim, na porta de gravação. Requer código. | Nenhuma dependência demonstrada. |
| VETO-ATO-HUMANO-MOSTRA-E-TRILHA | Parcialmente. Já registra assinatura humana em alguns atos. Falta registrar o veto ultrapassado. | Dano histórico [nao verificado]. | Sim, na porta de reabertura. Requer código. | Nenhuma dependência demonstrada para esse recorte. |

Fundamentos: `app/colaboradores/services/colaborador.py:126-201`, `app/colaboradores/services/desligamento.py:157-230`, `app/chamados/models.py:327-337,1227-1246,1442-1547`.

A pergunta (2) continua pendente para ambas. A abertura de obra depende da medida de dano, conforme `CLAUDE.md:233-238` e `app/docs/CORTES.md:855`.

## 1. CDV-D3-SAVE-INTEGRAL

### 1.a. O que mudou e quais rastros existem

| Porta | Código atual | Rastro |
|---|---|---|
| Vincular | Integral | Histórico de posto, omitido quando o anterior e o destino são iguais. `app/colaboradores/views.py:350,377-379` |
| Transferir | Integral | Histórico com posto de destino. `app/colaboradores/views.py:1496,1515-1529` |
| Editar | Integral | Sem antes/depois cadastral. `app/colaboradores/views.py:1428-1478` |
| Reativar | Integral | Histórico de reativação. `app/colaboradores/services/colaborador.py:184-201`, `app/colaboradores/services/desligamento.py:318-339` |
| Desligar | Campos específicos após releitura sob trava | Histórico e auditoria. `app/colaboradores/services/desligamento.py:157-185,201-205,230,260-266` |

A trava de `salvar_inteiro` protege a situação contra retorno indevido de desligado. As demais colunas continuam vindo da instância carregada anteriormente. `app/colaboradores/services/colaborador.py:55-91,152-161`.

**Rastros disponíveis:**

| Rastro | Escritor | Conteúdo útil |
|---|---|---|
| `HistoricoVinculo` | `app/colaboradores/services/historico_vinculo.py:7-27` | Colaborador, posto, motivo, destino e carimbo. |
| `LogAuditoria` | `app/core/observ.py:95-152`, `app/core/auditoria.py:8-21` | Objeto, ação, antes/depois, autor e carimbo, conforme o chamador. |
| Carimbos cadastrais | `app/colaboradores/models.py:380-381,415-426` | Criação e última atualização da linha. |
| Access log | `app/gunicorn.conf.py:48-49`, `app/gunicorn.core.conf.py:40-41`, `app/core/middleware.py:111-162` | Rota, método, status, duração e ator. Retenção configurada de sete dias. `app/core/management/commands/rotacionar_access_log.py:31-32,67-83` |

O `codigo_dominio` tem somente seu valor cadastral corrente. A edição integral não registra sua sucessão de valores nem o instante em que carregou a instância. `app/colaboradores/models.py:311-314`, `app/colaboradores/views.py:1356,1451-1478`.

**Conclusão do dano:** as 92 pessoas do dado fornecido representam exposição. Sobrescritas efetivas, colaboradores prejudicados e dinheiro errado exportado permanecem [nao verificado]. `app/docs/BACKLOG.md:2198`.

### 1.b. Outros escritores do mesmo cadastro

| Escritor | Campos | Evidência |
|---|---|---|
| Passe livre | `isento_ponto` | `app/colaboradores/views.py:184` |
| Vincular/desvincular pelo painel | `posto` | `app/colaboradores/views.py:710,737` |
| Onboarding individual e coletivo | `onboarding_pendente` | `app/colaboradores/views.py:1670,1692` |
| Credenciais administrativas | `deve_trocar_senha`, `perfil`, `foto`, `onboarding_completo`, `fcm_token` | `app/core/credenciais.py:57,73,135,165-166` |
| Login e dashboard | `plataforma_principal`, `atualizado_em` | `app/core/views.py:65-66,167-168` |
| Troca de senha web | `deve_trocar_senha` | `app/core/views.py:298` |
| Onboarding web | Flags, foto, carimbos de permissões, termos, telefone, email e confirmações | `app/core/views.py:484,1051,1067-1080,1096-1097,1116-1126` |
| App | `fcm_token`, `plataforma_principal`, `atualizado_em`, `deve_trocar_senha` | `app/api/views.py:2399,2417,2718-2730,2899`, `app/api/views_core.py:997,1053-1065,1234` |
| Sinais de batida e aparelho | `onboarding_completo` | `app/colaboradores/signals.py:86-119` |
| Cadastro de férias | `data_admissao` | `app/ferias/views.py:151-161` |
| Negativa de notificação | `notificacao_negada_em` | `app/ponto/views.py:1963-1964` |
| Lançamento INSS | `situacao` | `app/ponto/views.py:2548-2568` |
| Reversor INSS agendado | `situacao` | `app/ponto/management/commands/reverter_situacao_afastado.py:73`, `app/config/crons.py:489` |
| Agendamento e efetivação de desligamento | `data_demissao`, `motivo_desligamento`, `situacao` | `app/colaboradores/services/desligamento.py:201,230`, `app/config/crons.py:481` |
| Limpeza FCM | `fcm_token`, `fcm_removido_em`, `fcm_removido_motivo` | `app/colaboradores/fcm.py:61-62` |
| Importação Nexti | `telefone`, `email_pessoal` | `app/colaboradores/management/commands/importar_telefones_nexti.py:91-113` |
| Backfill de plataforma | `plataforma_principal` | `app/colaboradores/management/commands/backfill_plataforma_fossil.py:73` |
| Normalização de identificadores | `cpf` | `app/colaboradores/management/commands/normalizar_identificadores.py:109` |

O próprio `Colaborador.save` acrescenta os campos de onboarding a algumas gravações parciais. `app/colaboradores/models.py:415-426`.

A gravação de `codigo_dominio` e `matricula_nexti` na admissão pertence à criação de um colaborador. Para cadastro existente, o escritor encontrado é a edição integral. `app/colaboradores/views.py:1298-1334,1452-1461`.

**Pares possíveis de escritores:**

- Edição de código Domínio × vinculação, transferência ou reativação.
- Edição de cadastro × outra edição de cadastro.
- Qualquer gravação integral × os escritores parciais da tabela.
- Agendamento de desligamento × gravação integral que carregou os campos de demissão anteriormente.

A possibilidade decorre de `app/colaboradores/services/colaborador.py:84-91,126-161,184-201`. Ocorrência efetiva desses pares [nao verificado].

### 1.c. Limite do que a sonda consegue provar

Existem antes/depois declarados para:

- Isenção: `app/colaboradores/views.py:191-194`.
- Perfil: `app/core/credenciais.py:132-148`.
- Reversão de situação: `app/ponto/management/commands/reverter_situacao_afastado.py:73-80`.
- Desligamento efetivo: `app/colaboradores/services/desligamento.py:260-266`.
- Backfill de plataforma: `app/colaboradores/management/commands/backfill_plataforma_fossil.py:72-79`.

Há um defeito adicional na auditoria de plataforma da API. O valor anterior é lido depois que `gravar` já modificou a instância. `app/api/views.py:2729,2749-2751`, `app/api/views_core.py:1064,1084-1086`, `app/colaboradores/services/colaborador.py:134-136`.

A sonda abaixo conta apenas pares de rastros identificáveis e sequências de retorno registradas. As janelas de 1, 5, 30 e 60 segundos são parâmetros exploratórios. A duração da concorrência real permanece [nao verificado]. Mesmo uma sequência A→B→A pode corresponder a dois atos deliberados.

**Campos consultados:**

- `HistoricoVinculo`: `colaborador`, `tipo`, `motivo`, `posto`, `criado_em`. `app/colaboradores/models.py:565-584`.
- `LogAuditoria`: `modelo`, `objeto_id`, `acao`, `criado_em`, `valor_antes`, `valor_depois`. `app/core/models.py:296-307`.
- Chaves JSON conforme os escritores acima. Credenciais usam `colaborador_id` dentro de `valor_depois`. `app/core/credenciais.py:58-80,141-148,175-181`.

### Sonda 1 — CDV

Executar a partir de `app/`, no ambiente Django correspondente. No backend multitenant, fornecer `SONDA_SCHEMA` com o schema operacional. A escolha do backend e dos apps por tenant consta em `app/config/settings/saas.py:21-51,83-94`.

```bash
timeout -k 1s 79s env PYTHONDONTWRITEBYTECODE=1 \
  PGOPTIONS='-c default_transaction_read_only=on' \
  python -u - 2>/dev/null <<'PY' || echo 'aviso_interrompida=1'
import os
import signal
import logging
from collections import defaultdict
from contextlib import nullcontext
from datetime import timedelta

class Prazo(BaseException):
    pass

def parar(*_):
    raise Prazo()

signal.signal(signal.SIGALRM, parar)
signal.setitimer(signal.ITIMER_REAL, 74)
logging.disable(logging.CRITICAL)

def medir():
    from django.db.models import Q
    from django.utils import timezone
    from colaboradores.models import HistoricoVinculo
    from core.models import LogAuditoria

    fim = timezone.now()
    inicio = fim - timedelta(days=90)
    atos = defaultdict(list)
    postos = defaultdict(list)
    trans = defaultdict(list)

    hv = HistoricoVinculo.objects.filter(
        criado_em__gte=inicio, criado_em__lt=fim,
        tipo='posto',
        motivo__in=('admissao', 'vinculo', 'desvinculo',
                    'transferencia', 'desligamento', 'reativacao'),
    ).order_by('criado_em', 'pk').values_list(
        'colaborador_id', 'criado_em', 'motivo', 'posto_id'
    )

    for cid, t, motivo, posto in hv.iterator(chunk_size=500):
        integral = motivo in ('transferencia', 'reativacao')
        atos[cid].append((t, integral))

        if motivo in ('admissao', 'vinculo',
                      'desvinculo', 'transferencia'):
            destino = None if motivo == 'desvinculo' else posto
            postos[cid].append((t, destino))

        if motivo == 'reativacao':
            trans[cid, 'situacao'].append(
                (t, 'desligado', 'ativo')
            )

    qs = LogAuditoria.objects.filter(
        criado_em__gte=inicio, criado_em__lt=fim,
    ).filter(
        Q(modelo='Colaborador', acao__in=(
            'fcm_token_removido', 'notificacao_negada',
            'plataforma_mudanca', 'plataforma_backfill',
            'reverter_situacao_afastado'
        )) |
        Q(modelo='Colaborador', acao='editar',
          valor_depois__has_key='isento_ponto') |
        Q(modelo='Colaborador', acao='editar',
          valor_depois__has_key='historico_vinculo_id') |
        Q(modelo='User', acao__in=(
            'reset_senha_adm', 'alterar_perfil_adm',
            'reset_onboarding_adm'
        ), valor_depois__has_key='colaborador_id')
    ).order_by('criado_em', 'pk').values_list(
        'modelo', 'objeto_id', 'acao', 'criado_em',
        'valor_antes', 'valor_depois'
    )

    chaves = {
        'plataforma_backfill': ('plataforma_principal', 'plataforma'),
        'reverter_situacao_afastado': ('situacao', 'situacao'),
        'alterar_perfil_adm': ('perfil', 'perfil'),
    }

    for modelo, oid, acao, t, a, b in qs.iterator(chunk_size=500):
        a = a if isinstance(a, dict) else {}
        b = b if isinstance(b, dict) else {}
        cid = b.get('colaborador_id') if modelo == 'User' else oid

        if type(cid) is not int or cid <= 0:
            continue

        duplicado = (
            modelo == 'Colaborador' and acao == 'editar'
            and 'historico_vinculo_id' in b
        )
        if not duplicado:
            atos[cid].append((t, False))

        chave = chaves.get(acao)
        if acao == 'editar':
            chave = (
                ('situacao', 'situacao') if duplicado
                else ('isento_ponto', 'isento_ponto')
            )

        if chave:
            campo, k = chave
            if k in a and k in b:
                trans[cid, campo].append((t, a[k], b[k]))

        if acao == 'plataforma_mudanca':
            # Antes imprestável: interrompe a sequência.
            trans[cid, 'plataforma_principal'].append(
                (t, None, None)
            )

    print('rastros', sum(map(len, atos.values())),
          'colaboradores', len(atos))
    print('coleta_completa', 1)

    for segundos in (1, 5, 30, 60):
        pares = integrais = 0
        ids = set()
        ids_int = set()

        for cid, eventos in atos.items():
            eventos.sort()
            esquerda = n_int = 0

            for i, (t, integral) in enumerate(eventos):
                while (
                    t - eventos[esquerda][0]
                ).total_seconds() > segundos:
                    n_int -= eventos[esquerda][1]
                    esquerda += 1

                n = i - esquerda
                n2 = n if integral else n_int
                pares += n
                integrais += n2

                if n:
                    ids.add(cid)
                if n2:
                    ids_int.add(cid)

                n_int += integral

        print('segundos', segundos,
              'pares_rastros', pares,
              'pessoas', len(ids), 'ids', sorted(ids),
              'pares_com_integral_rastreada', integrais,
              'pessoas', len(ids_int), 'ids', sorted(ids_int))

        retornos = defaultdict(int)
        pessoas = defaultdict(set)

        for cid, eventos in postos.items():
            distintos = []
            for t, destino in eventos:
                if not distintos or distintos[-1][1] != destino:
                    distintos.append((t, destino))

            for (t0, a), (t1, b), (t2, c) in zip(
                distintos, distintos[1:], distintos[2:]
            ):
                if (
                    a == c and a != b and t0 < t1 < t2
                    and (t2 - t1).total_seconds() <= segundos
                ):
                    retornos['posto'] += 1
                    pessoas['posto'].add(cid)

        for (cid, campo), eventos in trans.items():
            eventos.sort(key=lambda x: x[0])

            for (t0, a, b), (t1, c, d) in zip(
                eventos, eventos[1:]
            ):
                if None in (a, b, c, d):
                    continue
                if (
                    a != b and a == d and b == c and t0 < t1
                    and (t1 - t0).total_seconds() <= segundos
                ):
                    retornos[campo] += 1
                    pessoas[campo].add(cid)

        for campo in (
            'posto', 'isento_ponto', 'situacao',
            'perfil', 'plataforma_principal'
        ):
            print('segundos', segundos,
                  'retorno_registrado', campo,
                  retornos[campo], len(pessoas[campo]),
                  sorted(pessoas[campo]))

try:
    modulo = os.environ.setdefault(
        'DJANGO_SETTINGS_MODULE', 'config.settings.saas'
    )
    if modulo in ('config.settings.saas', 'config.settings.prod'):
        if not os.path.isdir('/app/logs'):
            raise Prazo()

    import django
    from django.conf import settings
    settings.LOGGING_CONFIG = None
    django.setup()

    from django.db import connection, transaction

    contexto = nullcontext()
    if hasattr(connection, 'set_schema'):
        from django_tenants.utils import schema_context
        contexto = schema_context(os.environ['SONDA_SCHEMA'])

    with contexto, transaction.atomic():
        with connection.cursor() as cur:
            cur.execute(
                'SET TRANSACTION ISOLATION LEVEL '
                'REPEATABLE READ, READ ONLY'
            )
            cur.execute("SET LOCAL statement_timeout = '74000ms'")
        medir()

    print('completa', 1)
except BaseException:
    print('completa', 0, 'aviso_interrompida', 1)
finally:
    signal.setitimer(signal.ITIMER_REAL, 0)
PY
```

A sequência de posto utiliza três destinos registrados, com `desvinculo` interpretado conforme o escritor que grava `posto=None`. `app/colaboradores/views.py:737-743`. A reativação usa a transição exigida pela porta. `app/colaboradores/services/colaborador.py:195-201`.

A sonda não consegue recuperar a edição cadastral silenciosa nem o eventual retorno silencioso de `codigo_dominio`. Quantidade de sobrescritas efetivas desse campo [nao verificado].

## 2. VETO-ATO-HUMANO-MOSTRA-E-TRILHA

### 2.a. O que mudou em relação ao x_2

A reabertura atual aceita `autor` e `motivo`, produz uma assinatura validada e grava `reabertura_assinada` na auditoria da transição. `app/chamados/models.py:327-337,1468-1478,1492-1493,1547`, `app/chamados/services/trilha_reabertura.py:29-42`.

O veto continua consultado somente na guarda da reabertura automática. A assinatura permite a passagem humana, porém não contém o dia e o motivo do veto ultrapassado. `app/chamados/models.py:1442-1445,1492-1498,1547`.

| Rastro humano | O que permite identificar |
|---|---|
| `estado_chamado`, via `admin`, encerrado→vivo | Transição humana. `app/chamados/models.py:143-164,231,499-503` |
| `estado_chamado`, `reabertura_assinada` | Autor e motivo da reabertura assinada. `app/chamados/models.py:327-337,1547` |
| `reabrir_por_competencia_reaberta` | Reabertura da competência que retornou sucesso. `app/chamados/services/competencia_trancada.py:51,294-301` |
| Desarquivamento | Pode ser apenas levantamento do véu. `app/chamados/views_arquivar.py:77-101`, `app/chamados/services/arquivo.py:121-138,194-212` |
| Reabertura administrativa de disputa | A nota pode existir mesmo sem transição bem-sucedida do chamado. `app/chamados/services/acoes_disputa.py:275-293` |

O usuário gravado na auditoria, isoladamente, é insuficiente para classificar uma reabertura como humana, pois o escritor também recupera o ator da requisição. `app/core/observ.py:94-102,110-127`.

### 2.b. Juiz real e temporalidade

O juiz registrado é `ponto/services/furos_vetados.py::motivo_do_veto`, em `app/core/juizes.py:310`. A porta `_veto_da_regua` o consulta em `app/chamados/models.py:1227-1246`.

| Insumo | Autoridade | Campos nos models |
|---|---|---|
| Universo e dia do chamado | `app/ponto/services/furos_vetados.py:78-85`, `app/chamados/juizes.py:90-132` | `modulo_origem`, `contexto_json`, `celula`, `colaborador`, `status_local`. `app/chamados/models.py:52,60-66` |
| Vínculo do dia | `app/escala/servico_jornada.py:15-66`, `app/escala/alimentacao.py:240-296` | `CelulaDia.colaborador`, `data`, `escala_geradora`. `app/escala/models.py:1839-1854`. `EscalaColaborador.colaborador`, `tipo_escala`, `data_inicio`, `data_fim`, `ativa`. `app/escala/models.py:1008-1013` |
| Régua degenerada | `app/escala/regua_defesa.py:16-33`, `app/escala/models.py:335-354` | Horas previstas, `intervalo_modo`, `horarios_por_dia`. `app/escala/models.py:49-55,102,202` |
| Régua suspeita | `app/escala/regua_defesa.py:552-560,597-605,639-642` | `regua_confianca`, `regua_avaliada_em`, `regua_dias_baixo`. `app/escala/models.py:1018-1021` |

**O veto de hoje aplicado ao dia antigo pode divergir do veto no momento da reabertura.** Há atualização do escore por avaliação e corroboração e existe trilha parcial das alterações da régua, sem reconstituição integral dos seus insumos históricos. `app/escala/regua_defesa.py:664-667,720-722,762-767`, `app/colaboradores/services/vinculo.py:1081-1119`.

A trilha do veto propriamente dita registra recusas. `app/chamados/models.py:1256-1289`. Portanto:

| Contagem solicitada | Resultado pelo dado fornecido |
|---|---|
| Reaberturas humanas que efetivamente ultrapassaram veto no instante do ato | [nao verificado] |
| Pessoas e dias atingidos naquele instante | [nao verificado] |
| Chamados que ficaram vivos sob aquele veto | [nao verificado] |
| Reaberturas humanas documentadas cujo dia seria vetado pela régua atual | Sonda abaixo |
| Destas, chamados ainda vivos sob veto atual | Sonda abaixo |
| Todos os chamados atualmente vivos em dia vetado | Sonda abaixo |

### Sonda 2 — VETO

A sonda chama `motivo_do_veto`, `vinculo_do_emissor` e `dia_do_fato(fortes=True)`, seguindo precisamente o caminho de leitura do vigia. `app/ponto/services/furos_vetados.py:21-47,88-114`.

```bash
timeout -k 1s 79s env PYTHONDONTWRITEBYTECODE=1 \
  PGOPTIONS='-c default_transaction_read_only=on' \
  python -u - 2>/dev/null <<'PY' || echo 'aviso_interrompida=1'
import os
import signal
import logging
from collections import Counter, defaultdict
from contextlib import nullcontext
from datetime import timedelta

class Prazo(BaseException):
    pass

def parar(*_):

[truncado em 20000 de 29095 caracteres]

## 20/12 01:34 · sessao 5e87eba556d3 · - · - · origem=Ronald (tmux)

**CDV-D3-SAVE-INTEGRAL permanece aberto.** A porta grava a instância inteira após verificar apenas a situação gravada, inclusive na reativação. O desligamento já usa escrita restrita. Dano ocorrido e quantidade de pessoas efetivamente atingidas [nao verificado]. `app/colaboradores/services/colaborador.py:84-91,152-161,184-201`, `app/colaboradores/services/desligamento.py:201,230`.

### Outros escritores no cadastro

Cada escrita abaixo pode coincidir com a janela entre a carga da instância e a gravação integral.

| Escritor | Campos | Evidência |
|---|---|---|
| Passe livre | `isento_ponto` | `app/colaboradores/views.py:184` |
| Vincular/desvincular pelo painel | `posto` | `app/colaboradores/views.py:710,737` |
| Onboarding individual e coletivo | `onboarding_pendente` | `app/colaboradores/views.py:1670,1692` |
| Credenciais administrativas | `deve_trocar_senha`, `perfil`, `foto`, `onboarding_completo`, `fcm_token` | `app/core/credenciais.py:57,73,135,165-166` |
| Login e dashboard | `plataforma_principal`, `atualizado_em` | `app/core/views.py:65-66,167-168` |
| Troca de senha web | `deve_trocar_senha` | `app/core/views.py:298` |
| Onboarding web | Flags, foto, permissões, aceite dos termos, telefone/email e confirmações | `app/core/views.py:484,1051,1067-1080,1096-1097,1116-1126` |
| Aplicativo | `fcm_token`, `plataforma_principal`, `atualizado_em`, `deve_trocar_senha` | `app/api/views.py:2399,2417,2718-2719,2729-2730,2899`; `app/api/views_core.py:997,1053-1054,1064-1065,1234` |
| Sinais de batida/aparelho | `onboarding_completo` | `app/colaboradores/signals.py:86-102,105-119` |
| Cadastro de férias | `data_admissao` | `app/ferias/views.py:151-161` |
| Negativa de notificação | `notificacao_negada_em` | `app/ponto/views.py:1963-1964` |
| Lançamento INSS | `situacao` | `app/ponto/views.py:2548-2568` |
| Reversor INSS agendado | `situacao` | `app/ponto/management/commands/reverter_situacao_afastado.py:73`; `app/config/crons.py:489` |
| Desligamento agendado/efetivo | `data_demissao`, `motivo_desligamento`, `situacao` | `app/colaboradores/services/desligamento.py:201,230`; `app/config/crons.py:481` |
| Limpeza FCM | `fcm_token`, `fcm_removido_em`, `fcm_removido_motivo` | `app/colaboradores/fcm.py:61-62` |
| Importação Nexti | `telefone`, `email_pessoal` | `app/colaboradores/management/commands/importar_telefones_nexti.py:91-113` |
| Backfill de plataforma | `plataforma_principal` | `app/colaboradores/management/commands/backfill_plataforma_fossil.py:73` |
| Normalização identificadores | `cpf` | `app/colaboradores/management/commands/normalizar_identificadores.py:109` |

A escrita de `codigo_dominio` e `matricula_nexti` em `views.py:1331` pertence à admissão recém-criada. A edição de colaborador existente grava esses campos em `app/colaboradores/views.py:1452-1461`. O par relevante é essa edição com vincular, transferir ou reativar. `app/colaboradores/views.py:350,377,1496,1517`; `app/colaboradores/services/desligamento.py:327`.

### Rastros disponíveis

- Histórico de vínculo registra atos e alguns destinos de posto. As vinculações sem mudança textual são omitidas. `app/colaboradores/services/historico_vinculo.py:7-27`.
- Auditoria guarda `isento_ponto`, mudança de perfil, reversão da situação e backfill de plataforma com antes/depois declarados. `app/colaboradores/views.py:191-194`, `app/core/credenciais.py:141-146`, `app/ponto/management/commands/reverter_situacao_afastado.py:77-80`, `app/colaboradores/management/commands/backfill_plataforma_fossil.py:75-79`.
- Há um defeito adicional no rastro da plataforma da API. O valor anterior é lido depois de `gravar` modificar a instância. `app/api/views.py:2729,2749-2751`, `app/api/views_core.py:1064,1084-1086`, `app/colaboradores/services/colaborador.py:134-136`.
- O lançamento INSS cria ou reabre uma ausência e grava `situacao` no mesmo atomic. A auditoria da ausência não identifica inequivocamente esse escritor cadastral. `app/ponto/views.py:2548-2568`, `app/ponto/services/ausencia.py:576-577,732-740,1180-1183`.
- O access log registra ator, rota, status e duração, com retenção configurada de sete dias. `app/core/middleware.py:111-162`, `app/gunicorn.conf.py:48-49`, `app/gunicorn.core.conf.py:40-41`, `app/core/management/commands/rotacionar_access_log.py:31-32,67-83`.

É possível sondar proximidade entre atos registrados e retornos declarados de valor A→B→A em campos com trilhas suficientes. A janela efetiva de concorrência e a reversão silenciosa de `codigo_dominio` continuam retrospectivamente indeterminadas. `app/colaboradores/models.py:311-314,380-381`, `app/colaboradores/views.py:1451-1464`.

_5361 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
