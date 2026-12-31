# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 07:47** · publicado em **31/12/2026 07:47** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 07:47 · sessao e1e232cf3c10 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e medir as 40 conversas | onde: app/chamados/services/fio.py:464

Diff entregue na cópia, sem commit. AST dos quatro arquivos e `git diff --check` passaram. Suite, mutantes, consultas efetivas e tempos [nao verificado]. [nao verificado]

## Decisões

| Decisão | Implementação |
|---|---|
| C-1 | Alimentação condicionada a `com_explicacao`. `app/chamados/services/fio.py:647` |
| C-2 | Uma chamada ao C6 em lote, incluindo disputas fechadas e externas. As instâncias recebem o memo do juiz. `app/chamados/services/fio.py:436`, `:464`, `:466` |
| C-3 | Memo com chave `(estado, None, None)`. Paridade individual preparada para os casos pedidos. `app/chamados/tests/test_conversa_em_lote.py:79` |
| C-4 | Batidas cruas alimentam o explicador. A apuração conserva sua autoridade existente. `app/chamados/services/explicador.py:179`, `app/ponto/turnos.py:3126` |
| C-5 | Eleição existente reaproveitada, com até duas consultas. `app/chamados/services/fio.py:137`, `:165`, `:437` |
| C-6 | Teste do GET inteiro, comparando `response.content` sob relógio congelado. `app/chamados/tests/test_conversa_em_lote.py:149`. Comparação efetiva entre BASE e diff [nao verificado]. |

**Achado C-2:** a contagem do botão Reabrir ainda consulta instâncias próprias pelo juiz `perguntas_corrigiveis`. Essa leitura pertence ao render e permanece fora dos arquivos autorizados neste corte. `app/chamados/templatetags/chamados_tags.py:253`, `app/chamados/juizes.py:1989`.

Casos conservados no avulso, conforme C-3:

- Projeção atual divergente da projeção no instante consultado.
- Conversa com data civil.
- Pergunta materializada cujo colaborador possui batida apurável posterior ao instante.

`app/chamados/services/fio.py:451`, `:459`. A incidência desses casos na amostra fornecida é [nao verificado].

## Teto

| Arquivo | Adições | Exclusões |
|---|---:|---:|
| `fio.py` | 53 | 32 |
| `explicador.py` | 39 | 8 |
| `test_conversa_em_lote.py` | 169 | 0 |
| `test_smoke_central_limpa.py` | 1 | 1 |

**Produto: 92/150. Testes: 170/170.** [nao verificado]

A correção da resposta atrasada está em `app/chamados/tests/test_smoke_central_limpa.py:279`.

## Consultas por juiz

Contagens anteriores das 20 conversas de cada grupo, fornecidas em `x_3_medida_de_antes.txt:9` e `:22`.

| Juiz | Pesadas antes | Comuns antes | Depois |
|---|---:|---:|---|
| `pergunta_viva` | 5.143 | 1.073 | [nao verificado] |
| `classificar_falta` | 476 | 405 | [nao verificado] |
| `turnos_do_colab` | 971 | 683 | [nao verificado] |
| `por_que_nao_fecha` | 2.541 | 1.310 | [nao verificado] |
| `motivo_fora_da_fabrica` | 498 | 153 | [nao verificado] |
| `estado_aplicacao_pergunta` | 818 | 237 | [nao verificado] |
| `classificar_resposta_validacao` | 107 | 26 | [nao verificado] |

Pela estrutura do diff, as batidas datadas do explicador passam a uma consulta conjunta, e a relação de perguntas usada pelo juiz de órfãos recebe uma carga compartilhada. `app/chamados/services/explicador.py:161`, `app/chamados/services/fio.py:643`.

## Mutantes para o RED-CERTO

Todos os testes abaixo estão em `app/chamados/tests/test_conversa_em_lote.py`. A execução dos mutantes cabe ao Code.

| Decisão | Defeito a plantar | Teste que deve cair | [nao verificado]
|---|---|---|
| C-1 | Trocar `agora=timezone.now() if com_explicacao else None` por `agora=timezone.now()` | `test_RED_um_lote_inclui_fechada_e_externa_so_no_admin:45` |
| C-2 | Trocar `juizes.perguntas_vivas_em_lote(lote, agora=agora, julgadas=julgadas)` por `julgadas.update({p.pk: juizes.pergunta_viva(p) for p in lote})` | Mesmo teste, linha 45 | [nao verificado]
| C-3 | Retirar `atual != no_instante or` da guarda de elegibilidade | `test_RED_ato_posterior_conserva_o_avulso:109` |
| C-3, memo | Trocar `(juizes._chave_memo_pv(p), None, None)` por `(juizes._chave_memo_pv(p), None, agora)` | `test_RED_paridade_pergunta_a_pergunta_no_relogio_local:79` |
| C-4 | Trocar `Batida.objects.filter(alvo)` por `Batida.objects.filter(alvo, retratada_em__isnull=True)` | `test_RED_eleicao_e_batidas_cruas_em_lote:120` |
| C-5 | Substituir a chamada única de `disputas_do_chamado_em_lote(chamado_ids, ...)` por chamadas individuais de `disputas_do_chamado_em_lote([cid], ...)` | Mesmo teste, linha 120 | [nao verificado]
| C-6 | Trocar `perguntas=perguntas_por_disputa.get(d.pk)` por `perguntas=perguntas_por_disputa.get(d.pk) if d.aberta else []` | `test_RED_modal_inteiro_mesmo_html_do_avulso:149` |

A certificação dos REDs, a igualdade byte a byte contra a BASE e o alcance da meta de 1 s/2 s permanecem [nao verificado].

LEI-AKITA: origem=app/chamados/services/fio.py:436, testemunha=pergunta_viva pela carga da vida, RED=app/chamados/tests/test_conversa_em_lote.py:45, quem-mais-le=gaveta da conversa e Resolver, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0.

## 31/12 07:45 · sessao 90d2d1c72189 · VINCULAR-UI · leitura · origem=Code

RESUMO: a linha tem montador único, seis chaves de ordenação preserváveis e ficha de escala extensível por opção | proximo: brief do construtor | onde: app/templates/colaboradores/partials/vinculo_row.html:2, app/colaboradores/views.py:65, app/core/templatetags/hasner_filters.py:76

# A. MAPA

## Quem monta a linha

A fonte comum é `dados_vinculo`. Ela entrega o colaborador, posto, escala ativa, presença de geolocalização, estado do aplicativo e as duas marcas de vínculo incompleto. O HTML é produzido pelo mesmo partial em todas as respostas examinadas. (app/colaboradores/views.py:65-73,453-497)

| Resposta | Montagem |
|---|---|
| Página inteira | `vincular_colaboradores` → `vincular.html` → `vinculos_tabela.html` → `vinculo_row.html`. (app/colaboradores/views.py:156, app/templates/colaboradores/vincular.html:62, app/templates/colaboradores/partials/vinculos_tabela.html:3) |
| Busca HTMX | `vinculos_tabela.html`, com atualização da barra e endereço canônico. (app/colaboradores/views.py:151-155, app/templates/colaboradores/partials/vinculos_tabela.html:24) |
| Posto gravado | `dados_vinculo` e `resposta_render`, com eventual aviso. (app/colaboradores/views.py:458-463) |
| Posto recusado | Relê o colaborador gravado, monta a linha e devolve o toast de erro. (app/colaboradores/views.py:439-455) |
| Escala gravada | `_render_row`, inclusive no aceite e no caso idempotente. (app/colaboradores/views.py:492-519,538-541) |
| Escala recusada | Mesmo `_render_row`, com toast da recusa. (app/colaboradores/views.py:527-534) |
| Folga gravada | Resposta com mensagem, sem substituição da linha. (app/colaboradores/views.py:288-311) |

**Regra das marcas atuais:**

- Sem posto significa posto inexistente ou nome contendo `definir`, em minúsculas.
- Sem escala significa ausência de escala ativa.
- App OK exige usuário, onboarding e push ativo. Parcial exige usuário ou onboarding, nos demais casos é Pendente. [nao verificado]

Fonte única dessas três definições em app/colaboradores/views.py:65-73.

## Consultas

A lista carrega posto, empresa, praça e escalas antecipadamente. Há prefetch dos blocos de ciclo dos tipos de escala e duas consultas coletivas para geolocalização e push. Os recortes e contadores operam sobre `todos`. (app/colaboradores/views.py:110-134)

Há uma prova específica do custo constante, incluindo tipos personalizados distintos, com no máximo uma consulta à tabela de blocos. (app/colaboradores/tests/test_vincular_ui_filtros.py:134-146)

A forma curta pode ser feita **sem consulta adicional por linha**. Já estão disponíveis:

- `nome_canonico_partes()`, que usa os blocos antecipadamente carregados.
- `_estado_intervalo()` e `_horarios_pausas()`, que consultam atributos do tipo.
- `desenho_do_turno()`, que delega ao leitor do desenho.
- `data_inicio`, presente no objeto da escala.

(app/escala/models.py:552-596, app/core/templatetags/hasner_filters.py:82-95,187-235, app/escala/servico_jornada.py:167-205, app/templates/colaboradores/partials/vinculo_row.html:29)

Nas respostas individuais, escala e tipo são carregados sem prefetch de blocos. Hoje, um personalizado com horário pode consultar blocos em `nome_canonico()` e novamente em `nome_canonico_partes()`. A forma curta deve aproveitar essas mesmas leituras. (app/colaboradores/views.py:448-450,459-461,493-495, app/escala/models.py:507,572)

Quantidade efetiva de consultas em execução e em produção [nao verificado].

# B. CENSO

## Escritores de `data-value`

Todas as seis chaves são escritas por `vinculo_row.html`.

| Coluna | Valor que deve permanecer |
|---|---|
| `matricula` | `d.colaborador.matricula_hasner`. Linha 6. |
| `colab` | `d.colaborador.nome`. Linha 9. |
| `posto` | `d.posto_atual.nome`, com `default:'zzz'`. Linha 16. |
| `escala` | `d.escala_atual.tipo_escala.nome_canonico`, com `default:'zzz'`. Linha 24. |
| `status` | `1` quando incompleto, `0` quando completo. Linha 32. |
| `app` | `d.app_status`. Linha 39. |

Arquivo das seis linhas: app/templates/colaboradores/partials/vinculo_row.html.

Atenção ao posto denominado A DEFINIR. A célula mostra a pílula `A definir`, mas sua chave de ordenação continua sendo o nome do posto cadastrado. (app/templates/colaboradores/partials/vinculo_row.html:16-22)

## Leitores de `data-value`

- **Ordenação:** `getVal()` prefere `data-value` e converte texto para minúsculas. O clique ordena as linhas existentes no `tbody`. Matrícula, colaborador, posto e escala são ordenáveis como texto. Ok e App têm `data-fixed`. (app/static/js/hasner-table.js:193-218, app/templates/colaboradores/vincular.html:54-59)
- **Ajuste de largura:** `fitContent()` também prefere `data-value`. É chamado no duplo clique do redimensionador, que existe nas quatro colunas ordenáveis. (app/static/js/hasner-table.js:24-42,131-147)
- **Busca:** a desta tela é server-side. Lê nome, as duas matrículas, posto, CEP e razão social. O motor genérico só ativa sua busca quando encontra `#hx-search`, cuja ausência nesta tela é testada. (app/colaboradores/views.py:76-88,119, app/static/js/hasner-table.js:232-246, app/colaboradores/tests/test_vincular_ui_filtros.py:195)
- **Exportação:** a página examinada oferece a tabela e o painel, sem controle de exportação. Não foi localizado consumidor de exportação das seis chaves nessa tela. (app/templates/colaboradores/vincular.html:48-74) Consumidor externo à cópia [nao verificado].
- **Teste:** o leitor explícito de `data-value` da linha é `test_linha_htmx_preserva_estado_do_app_ao_vincular`, nas três respostas de posto gravado, posto recusado e escala gravada. (app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:84-114)

## Escritores e leitores das classes

| Marca | Escritor | Leitores |
|---|---|---|
| `vinc-pendente` | Partial da linha | Regra local da tarja. (app/templates/colaboradores/partials/vinculo_row.html:3, app/templates/colaboradores/vincular.html:15) |
| `vinc-row` | Partial da linha | CSS, remoção da seleção anterior e sonda da tabela. (app/templates/colaboradores/vincular.html:12-14,106, app/colaboradores/tests/test_vincular_ui_filtros.py:168) |
| `ativo` | `abrirPainelVinculo` | CSS de seleção da linha. (app/templates/colaboradores/vincular.html:14,105-109) |
| `row-<pk>` | Partial da linha | Alvo HTMX de posto e escala, recarga do painel, âncora de retorno e testes. (app/templates/colaboradores/partials/vinculo_row.html:2, app/templates/colaboradores/partials/painel_vinculo.html:129,153, app/templates/colaboradores/vincular.html:136, app/colaboradores/tests/test_vincular_ui_filtros.py:67,197, app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:31) |

A marca `ativo` é visual. A condição `ativa=True` da escala pertence à leitura do vínculo no servidor. (app/templates/colaboradores/vincular.html:105-109, app/colaboradores/views.py:110,448,459,493)

## Censo de `rotulo_escala`

A forma curta deve ser pedida exclusivamente pelo partial da linha. Estas são todas as chamadas encontradas nos templates da cópia.

| Arquivo | Linha | Argumentos atuais |
|---|---:|---|
| app/templates/colaboradores/partials/vinculo_row.html | 28 | `d.escala_atual.tipo_escala size='sm'` |
| app/templates/colaboradores/partials/painel_vinculo.html | 44 | `escala_ativa.tipo_escala size='sm'` |
| app/templates/colaboradores/partials/painel_colaborador.html | 73 | `escala_ativa.tipo_escala size='sm'` |
| app/templates/colaboradores/partials/painel_posto.html | 58 | `c.escala_hoje size='sm'` |
| app/templates/colaboradores/partials/agenda_modal.html | 25, 154 | `escala_ativa.tipo_escala size='sm'` |
| app/templates/core/gestao_campo.html | 24 | `pessoa.escala_hoje "sm"` |
| app/templates/escala/_tipos_resultado.html | 12 | `t linha=True as rotulo` |
| app/templates/escala/_tipos_resultado.html | 43 | `f size="sm" linha=True as rotulo` |
| app/templates/escala/_wizard_preview.html | 4 | `tipo` |
| app/templates/escala/wizard_tipo_escala.html | 56, 61 | `pai` e `tipo` |
| app/templates/escala/minha_escala.html | 24 | `escala.tipo_escala` |
| app/templates/ponto/_fech_linha.html | 42 | `r.escala.tipo_escala size='sm'` |
| app/templates/folha/_gestao_colunas.html | 38 | `r.escala.tipo_escala size='sm'` |

O preview também usa a função irmã `rotulo_escala_texto`, que conserva seu contrato. (app/templates/escala/_wizard_preview.html:16, app/core/templatetags/hasner_filters.py:239-259)

## Testes encontrados que alcançam os sítios da peça [nao verificado]

**Vincular e sua casca**

- Filtros, contadores, identificadores, paginação, custo e navegador. (app/colaboradores/tests/test_vincular_ui_filtros.py:67-220)
- Posto, recusa e estado App. (app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:74-114)
- Clique da linha para trocar posto. (app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:29-45)
- Ausência do calendário de fase na lista. (app/colaboradores/tests/test_fase_12x36_tela.py:320-325)
- Hospedeira do painel e calendário de folgas. (app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:298-369,389-481)
- Data digitada nas duas cascas. (app/colaboradores/tests/test_smoke_data_digitada.py:89-108)
- Barra do Painel Situacional hospedada no Vincular. (app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:354-374, app/escala/tests/test_o122_etapa1_barra_em_tipos.py:131-145)

**Ficha da escala**

- Uma e duas pausas. (app/escala/tests/test_leitores_segundo_intervalo.py:227-243)
- Partes canônicas e texto do dropdown. (app/escala/tests/test_nome_canonico.py:74-108,137-161)
- Personalizadas e horários por dia. (app/escala/tests/test_rotulo_hpd.py:14-36)
- Desenho calculado na lista de tipos. (app/escala/tests/test_o74_pilula_le_desenho.py:59-72)
- Busca pelo conteúdo da ficha, apelido e desenho, inclusive raízes e filhas. (app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:486-615)
- Horário de sábado na Minha Escala, painel do vínculo e agenda. (app/escala/tests/test_horarios_por_dia.py:264-289)

**CSS da casa**

- Medida única das pílulas e família tipográfica. (app/core/tests/test_pilula_uma_medida.py:39-66,106-156)
- Medidas do modelo, paginação e Painel Situacional hospedado no Vincular. (app/core/tests/test_modelo_da_casa.py:64-94,117-166)
- Consumidores que examinam expressamente o CSS compartilhado, e cujas regras devem permanecer verdes: app/core/tests/test_relogio_riscado_tamanho.py:29,115; app/ponto/tests/test_contract_espelho_sem_emoji.py:194; app/ponto/tests/test_smoke_gestao_he_cascata.py:269; app/colaboradores/tests/test_chip_ausencia_duas_linhas.py:195; app/colaboradores/tests/test_feriado_botao_cortado.py:227.

Execução e resultado desses testes [nao verificado]. [nao verificado]

# C. DESENHO PARA O CONSTRUTOR

## (1.1) Colaborador — 9 linhas de produto estimadas

Alterar app/templates/colaboradores/partials/vinculo_row.html:9-15.

- Bolinha azul de 24 × 24 px, letra branca 11 px, peso 700, primeira letra do nome e `aria-hidden="true"`.
- Nome 12 px, peso 600, empresa 10 px, cinza `#94a3b8`, em duas linhas de altura controlada.
- Alfinete SVG de 12 px ao lado do nome, conservando a condição `d.tem_geo` e a cor verde. Retirar o fundo e enchimento da pílula. [nao verificado]
- Preservar `aria-label="Geolocalização"` e acrescentar `title="Geolocalização"` ao ícone.
- Manter o texto completo do nome e da empresa nos respectivos `title`.

O modelo exato da bolinha, peso do nome e medida da empresa está em app/templates/chamados/partials/_lista_resumo.html:63-66. O alfinete atual está em app/templates/colaboradores/partials/vinculo_row.html:12. SVG com título é exigido por app/docs/LEIS-UI.md:121-124.

A empresa mostrada continua sendo a representação atual do objeto, que prefere nome fantasia à razão social. (app/colaboradores/models.py:165-166)

## (1.2) Matrícula, Posto, Ok e App — 13 linhas estimadas

Alterar app/templates/colaboradores/partials/vinculo_row.html:6-8,16-23,32-47.

| Elemento | Desenho proposto |
|---|---|
| Matrícula | 11 px, peso normal, `#64748b`. |
| Posto | 12 px, peso normal, `#0f172a`. Praça embaixo, 10 px e cinza. |
| Posto indefinido | Pílula `A definir`, amarela. |
| Ok completo | Ícone verde existente dentro da pílula pequena verde-clara. | [nao verificado]
| Ok incompleto | Ícone de aviso existente dentro da pílula pequena amarela. |
| App | Pílula pequena com OK, Parcial ou Pendente. |

Espécies e cores existentes em app/templates/colaboradores/partials/vinculo_row.html:6-7,17-22,32-45. A medida da pílula pequena de referência é 10 px, peso 600, enchimento vertical de 1 px e horizontal de 8 px. (app/templates/chamados/partials/_lista_resumo.html:71-75)

**Ok permanece visualmente um ícone.** Dentro da pílula, usar texto acessível `Vínculo completo` ou `Vínculo incompleto`, com `.sr-only`, SVG decorativo e `title` correspondente. Isso preserva a leitura da coluna de 50 px. A classe de texto acessível já existe. (app/static/css/hasner-ponto.css:507, app/templates/colaboradores/vincular.html:58)

App conserva os pares de cores `#dcfce7/#166534`, `#fef3c7/#92400e` e `#fee2e2/#991b1b`, já disponíveis nos tokens da casa. (app/static/css/hasner-ponto.css:11-13, app/templates/colaboradores/partials/vinculo_row.html:41-45)

## (1.3) Ficha curta da escala — 23 linhas estimadas

Alterar app/core/templatetags/hasner_filters.py:76-98 e app/templates/colaboradores/partials/vinculo_row.html:24-30.

Assinatura proposta:

```python
def rotulo_escala(tipo, size='md', linha=False, curta=False, desde=''):
```

A chamada exclusiva da linha será equivalente a:

```django
{% rotulo_escala d.escala_atual.tipo_escala size='sm' curta=True desde=d.escala_atual.data_inicio|date:"d/m/Y" %}
```

### Contrato da forma curta

Reutilizar `partes`, `est`, `pausas` e `desenho`, calculados pela ficha existente. Introduzir o ramo curto antes da montagem do HTML longo, mantendo os ramos padrão e `linha=True` com suas saídas originais. (app/core/templatetags/hasner_filters.py:76-109)

| Caso | Primeira linha | Segunda linha |
|---|---|---|
| 12x36 com pausa | `12x36 pausa 02:00-03:00` | `19:00-07:00` |
| Duas pausas | Tipo e os dois pares, na ordem cadastrada | Horário |
| INT | Tipo e `INT` | Horário |
| Sem horário | Tipo, eventual estado existente | Vazia ou travessão |
| Intermitente | `intermitente` | Vazia quando não há horário |
| Autogerenciada | Tipo e eventual pausa/INT | Horário canônico |
| Sem escala ativa | Pílula `A definir` | — |

Essas são saídas propostas para o aval. As fontes dos valores são app/escala/models.py:462-488,552-596,627-649 e app/core/templatetags/hasner_filters.py:187-235. A condição da pílula sem escala permanece a de app/templates/colaboradores/partials/vinculo_row.html:25-27.

A ficha curta deve colocar no `title` o tipo, apelido integral, dias, horário, pausas/INT, desenho e `desde DD/MM/AAAA`. Incluir também os pares completos quando houver reticências. O painel conserva a ficha longa e a data visível. (app/core/templatetags/hasner_filters.py:100-109,121-184, app/templates/colaboradores/partials/painel_vinculo.html:44-45)

Casos que merecem tratamento explícito:

- `_horarios_pausas()` reúne todos os pares com ` e `. Aproveitá-lo integralmente, com hífen simples na apresentação curta do caso de origem. (app/core/templatetags/hasner_filters.py:187-191)
- Uma personalizada pode trazer horários por dia dentro de `p['dias']`, com `p['horario']` vazio. Conservar esses horários completos na dica. (app/escala/models.py:562-566,572-592)
- Escala intermitente sem horário continua sendo escala vinculada. A representação canônica prevê o tipo intermitente e horário flexível. (app/escala/models.py:90-99,462-465,561-568)
- `AUTO-GERENCIADA` vem das partes canônicas e passa à dica na forma curta. (app/escala/models.py:569-570)
- Quando a leitura das partes lança exceção, o ramo atual usa `template_nome` ou `descricao` escapado. A opção curta deve apresentar esse texto em bloco truncável, com texto integral e data na dica. A saída padrão desse caso continua exatamente a do ramo existente. (app/core/templatetags/hasner_filters.py:81-87)
- Escapar texto e atributos por `format_html`, seguindo o tratamento da ficha atual. (app/core/templatetags/hasner_filters.py:78,113-126)

### Assinatura guardada literalmente

Alterar somente a impressão textual da assinatura em **app/core/juizes.py:1032**. Preservar `_TT3`, classe C, descrição do pendente e demais registros. O aval permite acompanhar a assinatura.

### Prova byte a byte

Antes da alteração, capturar a saída da ficha real com os quatro contratos usados no censo:

1. `size='md'`, padrão.
2. `size='sm'`, inclusive argumento posicional.
3. `linha=True`, tamanho padrão.
4. `size='sm', linha=True`.

A prova compara os bytes completos do HTML, inclusive espaços, estilos e atributos, e os três valores do dicionário `html`, `nome` e `desenho` nas chamadas do catálogo. Usar casos com uma e duas pausas, INT, apelido extenso, personalizada, autogerenciada, flexível e exceção das partes. Os quatro contratos cobrem todos os argumentos da tabela B. (app/core/templatetags/hasner_filters.py:76-109,112-184)

A captura anterior à alteração é indispensável para que a prova compare com a representação existente. A igualdade efetiva ainda está [nao verificado].

## (1.4) Tarja, seleção e teclado — 12 linhas estimadas

### Por que a tarja atual desaparece

A tarja é escrita duas vezes como borda esquerda do `tr`: inline e na classe `vinc-pendente`. A `.hx-table` utiliza `border-collapse: separate`, com espaçamento zero. Nesse modelo, as células recebem as bordas e os fundos desenhados individualmente, e a borda do grupo da linha não produz a tarja desejada. (app/templates/colaboradores/partials/vinculo_row.html:3-5, app/templates/colaboradores/vincular.html:15, app/static/css/hasner-ponto.css:427-449)

**Cura proposta:** aplicar `box-shadow: inset 3px 0 #f59e0b` na primeira célula de `.vinc-pendente`. O sombreado fica acima do fundo da própria célula, inclusive quando selecionada, e preserva a largura da matrícula. Retirar as duas bordas antigas. (Sítios: app/templates/colaboradores/partials/vinculo_row.html:5, app/templates/colaboradores/vincular.html:15)

### Precedência da seleção

O CSS da casa coloca o fundo nas células das linhas pares e das linhas sob o mouse. Seus seletores têm especificidade superior à regra atual `.vinc-row.ativo td`. O CSS local vem depois da folha da casa, mas essa ordem resolve apenas empates de especificidade. (app/static/css/hasner-ponto.css:472-475, app/templates/base.html:17, app/templates/colaboradores/vincular.html:12-15)

Usar seletor local de especificidade suficiente:

```css
#tbody-vinculos .vinc-row.ativo td { background:#eff6ff; }
```

A seleção deve vencer o fundo da linha par e o hover. Testar ambos e a coexistência da tarja. (Sítios: app/static/css/hasner-ponto.css:472-475, app/templates/colaboradores/vincular.html:14)

### Teclado e clique único

Colocar um botão nativo `type="button"` no nome, com fundo transparente, sem borda ou enchimento, fonte herdada e foco visível. Conservar o `onclick` existente no `tr`.

O clique do botão, inclusive quando gerado por Enter ou Espaço, propaga ao mesmo `onclick` da linha. O botão dispensa segundo manipulador de abertura. O clique nas demais células continua passando pela mesma função. (app/templates/colaboradores/partials/vinculo_row.html:4, app/templates/colaboradores/vincular.html:105-116)

Em `abrirPainelVinculo`, dar foco ao botão do nome, com `preventScroll`, antes de chamar `carregarPainel` uma única vez. Usar `type="button"` evita a regra global do botão de submit. (app/static/css/hasner-ponto.css:377-391)

**Cuidado pós-swap:** a linha devolvida pelo servidor nasce sem `ativo`. O manipulador atual recarrega o painel após troca, porém não reaplica a classe à nova linha. Restaurar a marca usando `_painelAtualCid` e o id da linha, sem adicionar outro pedido de painel. (app/templates/colaboradores/partials/vinculo_row.html:2-3, app/templates/colaboradores/vincular.html:134-139)

## (1.5) Colunas, reticências e vão branco — 12 linhas

[truncado em 20000 de 38614 caracteres]

## 31/12 07:41 · sessao f24055602a55 · GESTAO-DE-CAMPO-PAGINA-UNICA-F4 · leitura · origem=Code

RESUMO: mesma classe | proximo: a, guarda geral e Enter | onde: app/templates/core/partials/_supervisores_script.html:462

**1. Mesma classe? Sim.**

- Leitura 1: “O segundo clique atrasado recolhe os postos da lista nova” — x_3_laco_1.md, anexo fornecido.
- Leitura 2: “A repetição do Enter pode então vincular Q” — x_1_leitura_2.md, B1.
- Leitura 3: “ele grava outro posto, mesmo com `detail=2`” — x_2_leitura_3.md, B1.

A mesma ativação repetida encontra novos postos após o redesenho. `_supervisores_script.html:97,379,460–466`.

**2. QUANTO AFETA.** Aval de 29/12: 216 postos ativos, cinco com dono, 211 sem dono por diferença. Zero colaboradores, zero minutos, nenhuma competência. `app/docs/CORTES.md:3953`. Incidência efetiva dos gestos involuntários em produção [nao verificado].

**3. As duas frases do aval.**

- UI Events define `detail` como contagem de cliques consecutivos. Tempo e tolerância espacial dependem da implementação. A afirmação de que mudar de botão necessariamente reinicia a contagem é forte demais. Comportamento concreto dos dois navegadores nesta tela [nao verificado].
- Volta c: bloqueia o segundo clique com `detail>1`, protegendo o dono. Se houve intenção deliberada de acionar o posto que acabou de chegar àquela posição, perde-se esse clique. `x_5_obra_antes_da_ultima_volta.diff`, anexo.
- Volta d: admite o segundo clique sobre outro posto ou praça. Se involuntário, fere “posto que muda de dono sem alguém mandar”. `_supervisores_script.html:460–466`.
- A guarda geral favorece a integridade da gravação. O clique intencional descartado pode ser repetido. A transferência indevida exige Desfazer, sujeito a recusas. `estrutura.py:341–355`.

**4. Decisão: (a), redução do desenho.**

O teto estourado admite reduzir ou encerrar. A guarda geral elimina o mecanismo de identidade coletiva e protege os três botões. A opção (b) conserva o caminho de gravação indevida. O próprio aval declara que o caso exige solução de produto. `CLAUDE.md:231–234,277–281`; `app/docs/CORTES.md:3968,3971`.

**5. Alterações exatas propostas.**

Produto — `app/templates/core/partials/_supervisores_script.html`
- Linha 8: retirar `, ultimoColetivo: null`.
- Linhas 459–463: substituir por `if (evento.detail > 1) return;` seguido da declaração existente de `quadro`.
- Linhas 762–765: conservar o cancelamento do Enter repetido.
- Saldo projetado sobre as 44 linhas informadas: −4 adições, **40/45**. Contagem Git [nao verificado].

Testes — `app/core/tests/test_smoke_supervisao_campo.py`
- Linha 293: trocar o `detail` de 2 para 1 na ativação distinta de Vincular.
- Linhas 549–551: extrair os três botões já enumerados para `botoes`, disparar `detail=2` em cada um, exigir ausência de novo POST e conservar a comparação do Enter. Quatro linhas substituindo três.
- Linhas 1520–1521: reunir os quatro acionamentos com `detail=1`, inclusive o Sul duplicado. Preservar todas as expectativas das três gravações e da fila.
- Volta a afirmação original: três ativações independentes gravam três postos em ordem. O teste sintético com contagens 1, 2, 3 não demonstra três gestos físicos independentes. `app/docs/CORTES.md:3960`.
- Saldo projetado: +1−1 = **120/120**. Execução e contagem efetiva [nao verificado].

**6. Fila.**

- Repetição involuntária com `detail=1` ou `0`, inclusive outras tecnologias de ativação. `_supervisores_script.html:457–466`.
- Prova específica de Enter segurado após recusa concorrente. `test_smoke_supervisao_campo.py:550–562`.
- Limites civis de férias, sobreposição com afastamento e realce do arrasto sem escolhido. `test_supervisao_campo.py:804–851`; `test_smoke_supervisao_campo.py:565–585`.

O pouso continua condicionado à prova real dos três cliques distintos, do clique repetido após redesenho e aos demais portões do aval. `app/docs/CORTES.md:3960,3971–3973`; `CLAUDE.md:166–171`.

DECIDIDO PELA LEI `CLAUDE.md:277–281`: reduzir pela opção (a) | contestável.

PERGUNTAS DE LEI: 0

## 31/12 07:41 · sessao ec4f25e5e37b · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: fechar os briefs e seguir a ordem autorizada | onde: app/docs/CORTES.md:1069

As três escolhas correspondem à pergunta respondida pelo Ronald nos anexos x_1:1 e x_2:1.

- **1a:** respeita a prioridade do trecho diurno e resolve a ordem entre os dois trechos. O corte literal tem autoridade pela L-117. `app/docs/CORTES.md:1069`, `app/docs/LEIS.md:140`.
- **2a:** recorte de 93/164, dentro de 120/170 e duas voltas, com o dia misto declarado como dúvida. Compatível com `CLAUDE.md:277-281`.
- **3a:** teto de produto passa a 170, conservando 180 de teste e três voltas. Preserva o caso de origem. `app/docs/BACKLOG.md:1136`, anexo x_3:14.
- O rito e as restrições continuam válidos. `app/docs/CORTES.md:3901-3908`, `CLAUDE.md:175-179`.

**Observações**
1. Depois das 05h, a classificação depende da prorrogação aplicável. Preservar a prioridade diurna conforme `app/docs/LEIS.md:85` e `app/docs/CORTES.md:1069`.
2. A opção integral da fatia 7 aparece como B no estudo fornecido e como A na pergunta respondida. Prevalece x_2:1.
3. Registro local dos avais novos, medidas de produção, estado final das fatias 3 e 4 e tamanho efetivo dos diffs [nao verificado].

Nenhuma nova parada de lei identificada. Seguir as condições de abertura do anexo x_3:7.

## 31/12 07:38 · sessao c62abc58354a · GESTAO-DE-CAMPO-PAGINA-UNICA-F4 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: proteger o segundo clique quando a lista muda sob o mouse | onde: app/templates/core/partials/_supervisores_script.html:460

**B1 — Posto pode mudar de dono sem intenção.** Dois postos consecutivos na mesma praça: o primeiro é vinculado, sua linha desaparece e o segundo ocupa seu lugar. Se o segundo clique atingir esse botão, ele grava outro posto, mesmo com `detail=2`. A proteção também falha se outra praça ocupar o lugar da primeira. `app/templates/core/partials/_supervisores_script.html:45–47,97,378,460–466`.

A ocorrência desse gesto no navegador real está [nao verificado]. O caminho de gravação está aberto e se enquadra no critério de bloqueio de `app/docs/CORTES.md:3971`.

**1. Clique perdido.** Dois postos, duas praças distintas, posto→lote e lote→posto passam pela guarda. A fila elimina pares posto/dono já pedidos ao mesmo destinatário. Em caso de recusa, cancela pedidos conflitantes com aviso explícito. `app/templates/core/partials/_supervisores_script.html:341–358,380–385,460–466`.

O teste dos três postos conserva a quarta ativação duplicada e exige as três gravações. `app/core/tests/test_smoke_supervisao_campo.py:1520–1548`.

**2. Clique a mais.** O segundo clique com `detail>1` no mesmo lote ou na mesma praça fica barrado antes de recolher a lista nova. Para outro botão que passe a ocupar a mesma posição, permanece B1. `app/templates/core/partials/_supervisores_script.html:460–466`.

**3. Identidade.** Correta para a mesma praça em quadros diferentes, pela chave `quadro:pracaDe`. Após releitura ou Desfazer, `detail=1` passa pela guarda, sujeito às validações normais de gravação. `app/templates/core/partials/_supervisores_script.html:279–288,341–344,460–476`.

**4. Enter.** Os três tipos de botão têm o `keydown` repetido cancelado. O Enter seguinte com `repeat=false` passa. A guarda não altera o foco. `app/templates/core/partials/_supervisores_script.html:761–769`. A ativação nativa efetiva está [nao verificado].

**5. Compactação.** As três mudanças preservam as condições anteriores, conferidas contra o anexo.

- Cancelada e futura continuam verificadas individualmente pelos respectivos identificadores. `app/core/tests/test_supervisao_campo.py:828`.
- Busca e página continuam exigindo uma consulta de férias cada. `app/core/tests/test_supervisao_campo.py:836`.
- Continuam exigidos oito achados e ausência de Ana. `app/core/tests/test_supervisao_campo.py:848`.

**6. Demais critérios.** A conferência do dono e da elegibilidade permanece no servidor. A criação continua vinculada à pessoa, em transação e restrita ao superusuário. `app/colaboradores/services/estrutura.py:323–337`, `app/colaboradores/services/contas_setores.py:224–235,408–428`.

**Fila**

1. Repetição involuntária do mesmo coletivo que chegue com `detail=1` permanece indistinguível de nova ativação. Incidência [nao verificado]. `app/templates/core/partials/_supervisores_script.html:462`.
2. Completar a prova do Enter com teclado real, recusa concorrente, contagem de POSTs e nova ativação após soltar. A prova atual verifica apenas o cancelamento de eventos sintéticos. `app/core/tests/test_smoke_supervisao_campo.py:550–562`.

Execução dos testes, números em produção e equivalência integral com o que está no ar [nao verificado]. [nao verificado]

## 31/12 07:38 · sessao 2c092c665e29 · VINCULAR-UI · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: dossie da peca 1 | onde: app/docs/LEIS-UI.md:68

**Peça 1**

- (1.1) Conforme. A Central já apresenta a bolinha, o nome e a empresa nas medidas pedidas. `app/templates/chamados/partials/_lista_resumo.html:65`
- (1.2) Conforme. As pílulas da linha são distintas das pílulas da barra. `app/docs/CORTES.md:4359`
- (1.3) Conforme. Observação 1: preservar todas as pausas, a saída padrão e o registro da assinatura em `PENDENTES`. `app/core/templatetags/hasner_filters.py:76,187` e `app/core/juizes.py:1032`
- (1.4) Conforme. A condição da tarja já existe. `app/templates/colaboradores/partials/vinculo_row.html:5`
- (1.5) Conforme. Preservar também a busca sem paginação. `app/colaboradores/views.py:123`
- (1.6) Conforme. Observação 2: classes novas no CSS compartilhado não obrigam mudança de JavaScript, service worker ou template base. O deploy já trata o manifesto dos estáticos. `app/config/settings/saas.py:109` e `bin/deploy.sh:249`

**Peça 2**

- Conforme à L1 e à L6. Praça e Posto já pertencem ao contrato universal. Lista e contadores usam o mesmo aplicador. `app/docs/LEIS-UI.md:12,68` e `app/colaboradores/views.py:121,132`
- Aguardar a grade da Central conforme o anexo x_5, cujo pouso está [nao verificado]. [nao verificado]

**Peça 3**

- (3.1) Conforme. Observação 3: aproveitar o callback da gaveta para inicializar os scripts do painel que hoje são executados na abertura fixa. `app/templates/core/_drawer_generico.html:13,40` e `app/templates/colaboradores/vincular.html:124`
- (3.2) Conforme. Observação 4: a gaveta atual não tem trava de fechamento. Os três caminhos chamam `fecharDrawer`, permitindo proteção local. `app/templates/core/_drawer_generico.html:3,7,87,94`
- (3.3) Conforme. Observação 5: HTTP 200 também acompanha recusas, e sucesso sem aviso pode vir sem mensagem. A confirmação precisa ser inequívoca na porta. `app/colaboradores/views.py:451,470,549` e `app/core/respostas.py:208`
- (3.4) Conforme. A recarga única pode usar o evento de fechamento existente. `app/templates/core/_drawer_generico.html:92`
- (3.5) Conforme. Observação 6: a gaveta tem camada 10999, a agenda 9000 e o editor 9500. É possível resolver as camadas e o Esc localmente, sem tocar a casca. Preservar o editor usado pela Folha. `app/templates/core/_drawer_generico.html:4,94`, `app/templates/colaboradores/partials/agenda_modal.html:8,186`, `app/templates/colaboradores/partials/agenda_edit_dia.html:8,145` e `app/folha/portas_retencao.py:55`
- (3.6) Observação 7: referência de rescaldo e subida isolada do estado do aplicativo [nao verificado].
- Observação 8: a troca de posto recebeu emendas posteriores sobre folga manual. O Pronto deve considerar essas recusas. `app/docs/CORTES.md:4532,4561`

**Fechamento**

- Se a solução exigir tocar a casca ou seus partials, parar e voltar ao Ronald. A L-072 exige smoke de clique dele nas duas cascas. `.claude/skills/front-ui/SKILL.md:15` e `app/docs/LEIS.md:101`
- Nenhuma contradição interna identificada. O timeout do (3.2) e a busca cancelada do (3.1) são exceções expressas à recarga do (3.4), conforme anexo x_1.
- Rito compatível com `CLAUDE.md:162` e `.claude/skills/raias-e-pouso/SKILL.md:41`.
- Avais ausentes da cópia, situação em produção e hash Git [nao verificado].

## 31/12 07:35 · sessao b09952b363b1 · VINCULAR-UI · verificador · origem=Code

RESUMO: verde | fila 2 | proximo: seguir ao comboio | onde: app/colaboradores/views.py:450

1. **Linha completa.** As três portas usam `dados_vinculo`, que fornece todos os campos consumidos pelo template. A escala compartilha o montador entre sucesso, recusa, aceite e reaplicação. `app/colaboradores/views.py:65,450,461,495,507,515,532,539` e `app/templates/colaboradores/partials/vinculo_row.html:39`.
   - A busca no código encontrou somente esses três renderizadores e a inclusão pela tabela. `app/templates/colaboradores/partials/vinculos_tabela.html:3`.
   - A gaveta do posto devolve seu próprio painel, a transferência usa `resposta_acao` e a tela de escala devolve JSON. `app/colaboradores/views.py:835,1690` e `app/escala/views.py:556,702`.

2. **Mesma definição de aplicativo.** A tabela reúne os IDs com `PushSubscription.ativa=True`. A linha pergunta se existe uma inscrição ativa para aquele colaborador. Ambas classificam pelo mesmo `dados_vinculo`. Com os mesmos dados, o resultado será igual. `app/colaboradores/views.py:65,116,450,461,495`.
   - Divergência por alteração concorrente dos dados em produção é [nao verificado].

3. **Comportamento preservado.** Pelo diff fornecido, direitos, transações, juiz, executor, perguntas de aceite, mensagens e códigos de resposta permanecem iguais.
   - Posto mantém `editar_postos`, gravação atômica e recusa com toast de erro. `app/colaboradores/views.py:399,429,454,463`.
   - Escala mantém `editar_escalas`, julgamento, execução e tratamento das recusas. `app/colaboradores/views.py:482,501,513,528,540`.
   - Folgas e painel estão fora do diff apresentado. `app/colaboradores/views.py:226,314`.

4. **Custo adicional.** Uma consulta `exists()` por linha devolvida. Os demais campos já estavam carregados. `app/colaboradores/views.py:65,450,461,495`.
   - A catraca geral mede GETs. A específica de Vincular mede crescimento das consultas da listagem. Nenhuma delas cobre diretamente esses POSTs. `app/core/tests/test_selo_performance.py:353` e `app/colaboradores/tests/test_vincular_ui_filtros.py:134`.

5. **Teste correto por leitura.** Sem a cura, faltava `app_status`, deixando `data-value` vazio e exibindo Pendente. As nove verificações de estado nas três portas detectariam a ausência. `app/templates/colaboradores/partials/vinculo_row.html:39` e `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:101,114`.
   - Relógio congelado e fuso explícito. A ordem interna é intencional, com gravação da escala em OK e reaplicações idempotentes nos estados seguintes. `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:20,25,93,111` e `app/colaboradores/services/vinculo.py:165`.
   - Execução RED/GREEN [nao verificado].

6. **Teto.** Pelo diff anexado, são 7 linhas adicionadas de produto e 33 de teste, dentro de 8/40. Todas atendem ao aval. `app/colaboradores/views.py:450,461,495` e `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:17,83`.
   - `git diff --numstat HEAD^ HEAD` falhou porque a cópia não contém metadados Git. Conferência independente do commit [nao verificado]. [nao verificado]

**Fila**

1. Selar o custo das portas POST. `app/colaboradores/views.py:450,461,495`.
2. Exercitar gravação efetiva de escala também em Parcial e Pendente. `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:93,111`.

Nenhum bloqueio identificado pelo critério de `CLAUDE.md:166`.

## 31/12 07:34 · sessao 8c2a8a13fac8 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 4 | proximo: corrigir e repetir as provas | onde: app/templates/chamados/painel_gestao.html:319

**1. Conferência do aval**

- **1.1 — Em parte.** “Na lista por pessoa, sai o pedido da lista na abertura da conversa; na Detalhada ele continua.” Cumprido. O desconto imediato apresenta a falha B1 abaixo. `painel_gestao.html:313-321,571`.
- **1.2 — Em parte.** “Elas ficam enquanto tiverem chamado no filtro, e saem quando eu trocar de filtro, de pagina ou de busca.” A retenção existe, mas tem duas situações de perda indevida, B2. `painel_gestao.html:299-301`, `services/painel.py:350,501-506`.
- **1.3 — Cumprido no código.** “O cartao da pessoa da gaveta fica com o fundo #eff6ff, e o chamado clicado tambem; pelo Abrir fio, so o cartao.” Seleção, transferência, fechamento e restauração implementados. `painel_gestao.html:426,518-530,613`.
- **1.4 — Em parte.** “O que eu cliquei fica na mesma altura da tela quando a gaveta abre e quando fecha, ate onde a rolagem da lista permitir.” Compensação e foco implementados. Medição efetiva dos 2 px [nao verificado]. `painel_gestao.html:520,608-613`.
- **1.5 — Cumprido no código.** “A linha dela, com nome, telefone e Abrir fio, fica presa no alto da lista, com fundo cheio”. Cabeçalho comum, sticky e clique preservado. `_lista_resumo.html:47-48,63-87`.
- **1.6 — Em parte.** “Se faltar espaco, a parte cinza do quadro Equipe, a do robo, se recolhe e o numero dela vai para a dica do quadro”. Implementado. Déficit real a 1920 e número no AVISO [nao verificado]. `painel_gestao.html:522-526`.

**2. Mensagens e concorrência**

- A e B não lidas, número 2. B responde primeiro: 1. A responde depois: 0. A resposta atrasada não substitui B. `painel_gestao.html:313-321,571-572`.
- Placar antigo durante a abertura fica retido. Lista antiga tem o indicador corrigido. Decisão posterior solicita a lista com contagens atuais. `painel_gestao.html:305-306,321,405,424-427`.
- **B1 — Duas abas.** A e B não lidas, número 2. Outra aba lê A. O placar atualiza para 1, mas A continua em negrito na primeira aba. Abrir A nela desconta novamente: mostra **0, certo 1**. Viola o desconto condicionado à leitura. `painel_gestao.html:307,318-319,373`.
- Outra sequência de B1: A lida, número 0. A recebe mensagem nova com a gaveta aberta. Placar mostra 1, cartão continua sem negrito. Reabrir A lê a mensagem, mas mostra **1, certo 0**. A prova existente refaz a lista antes de conferir o negrito, ocultando essa sequência. `painel_gestao.html:310-319,531`, `test_smoke_central_limpa.py:241-243`.
- Ambos os números podem se corrigir na próxima fotografia suficientemente recente. Nesta cópia, o intervalo é **120 segundos**, condicionado à visibilidade da página. `painel_gestao.html:305,410-413`.

**3. Retenção e direitos**

- **B2 — Pessoa desaparece sem trocar página.** A tem dois chamados de decisão e aparece na primeira página. Há outras 25 pessoas com um chamado cada, mais antigo que o restante de A. Resolver um chamado de A reduz sua prioridade e pode deslocá-la para a página 2, embora ainda pertença ao filtro. `services/painel.py:501-506`.
- Também após 100 aberturas sucessivas, os IDs antigos ocupam o limite mesmo quando seus chamados já saíram do recorte. A 101ª pessoa pode desaparecer após uma decisão. `painel_gestao.html:301,314`, `views.py:863`.
- Caminho: `abertos` → IDs positivos deduplicados → `ids_abertos` → união exclusivamente em Mensagens/Resumo, sobre o queryset previamente filtrado. `views.py:863-866`, `services/painel.py:113-132,332-350`.
- Outra empresa ou praça fora do filtro, encerrados e arquivados continuam excluídos. Usuário sem direito de gestor recebe 404. Restrição individual adicional por empresa [nao verificado]. `views.py:51-54,848-849`, `services/painel.py:127-130,332-350`.

**4. Outros leitores**

- `montar_contexto_painel` também é chamado pelo placar JSON, pelo lavrador da navbar e pelo backfill do fio. Nenhum passa os IDs. `views.py:1007`, `lavrar_badge_navbar.py:40`, `backfill_fio_morto_e4b.py:75`.
- Raio-X e PDF de histórico consultam universos próprios. Exportações não aparecem entre os chamadores do serviço. `views.py:1678-1694`, `relatorios/views.py:929-970`.
- `X-Fio-Lido-Em`: leitor de produto em `painel_gestao.html:569` e prova em `test_central_rapida.py:181`. `.hx-resumo-cab`: uso exclusivo do Resumo. `_lista_resumo.html:47-63`.
- O sexto parâmetro é opcional. Detalhada, endereço direto, Raio-X e simulador de folha continuam com cinco. `_lista_chamados.html:44`, `painel_gestao.html:495,539,668`, `test_os6_botao_do_dia_c6.py:207`.

**5. Detalhada, celular e gaveta fechada**

- **B3 — Detalhada alterada.** Continua pedindo a lista ao abrir, mas agora passa pela nova guarda temporal de Mensagens, inclusive sem abrir conversa. Antes, uma lista atrasada escrevia sua contagem; agora pode ser descartada. O aval proíbe essa mudança. `painel_gestao.html:303-307,424,529,571`.
- Até 600 px, o novo wrapper existe e a marca e a compensação também são executadas. O sticky fica acima de 600 px. Equivalência visual do arranjo estreito [nao verificado]. `_lista_resumo.html:47-56`, `painel_gestao.html:518-556`.
- Sem gaveta, o cabeçalho continua sticky quando expandido, e o Resumo desliga a ancoragem automática de rolagem. `_lista_resumo.html:48`.

**6. Decisão na gaveta**

- Mensagens conserva a pessoa enquanto houver chamado elegível, ressalvada B2. Validar recalcula a pertença pela regra anterior e retira quem ficou sem chamados daquele verbo. A marca reaparece nos elementos sobreviventes. `services/painel.py:335-350`, `painel_gestao.html:341,405,426`. Prova preparada em `test_smoke_central_limpa.py:266-289`.

**7. Falhas e sessão**

- Redirecionamento do GET passa a mostrar falha da conversa. Login em HTMX cancela o swap e mostra toast. Erros HTTP e de conexão continuam tratados. `painel_gestao.html:331,569,591`, `_dialogo.html:61-77`.

**8. As seis emendas dos testes** (antes conforme diff fornecido, depois na cópia) [nao verificado]

- `test_smoke_central_limpa.py:155` — Ana desaparecia → Ana permanece lida.
- `:193` — seis pedidos à Central → cinco.
- `:46` — espera lista refeita e Mensagens 0 → cartão conectado, Mensagens 24 e leitura local.
- `:212` — três pedidos à Central → um.
- `:413` — resposta velha provocava um ou dois pedidos → zero.
- `:431` — metadados desconectados → metadados continuam conectados.
- As seis correspondem à emenda. Existe ainda alteração de sincronização fora delas, registrada na fila 3. `test_smoke_central_limpa.py:387`.

**9. Proibido e demais entregas**

- Desenho novo: wrapper e marca correspondem ao aval. `_lista_resumo.html:47-48`, `painel_gestao.html:519`.
- Filtro, conta, ordem e direito novos: recortes, conta do servidor e ordenação conservados, com a união autorizada. `services/painel.py:113-132,238-242,350,502`.
- Pedido na abertura do Resumo: retirado. Detalhada: violação B3. `painel_gestao.html:424,571`.
- Outra tela, menu superior, `app/static/js`, `ponto/`, `folha/`, migrations: nenhuma alteração no diff fornecido. Confirmação pelo Git [nao verificado].
- **B4 — Emenda obrigatória esquecida.** Os dois pontos que o aval manda retirar continuam escritos no `BACKLOG.md:3595`.

**Fila**

1. Carimbo emitido após renderizar o fio pode encobrir mensagem nascida entre a escrita de leitura e o retorno. `views.py:1036-1046,1113-1114`.
2. Requisição de fio que permanece pendente congela as fotografias de Mensagens daquele recorte, mesmo após fechar a gaveta. Não há prazo próprio de cancelamento. Duração real [nao verificado]. `painel_gestao.html:306,567-591`.
3. A prova da Detalhada ficou mais fraca na ordem de entrega. Antes liberava Validar após o placar solicitado depois de Decidir. Agora libera junto ao pedido de Decidir. `test_smoke_central_limpa.py:387`, `navegador_com_portas.py:167-175`.
4. Legibilidade: `leituraFio` mistura carimbo, memória, DOM e desconto em uma condição extensa. Facilita novos erros de concorrência. `painel_gestao.html:313-321`.

**10. Teto.** O diff fornecido soma 75 linhas de produto e 150 de teste. `git diff --numstat HEAD^ HEAD` falhou porque a cópia não contém o histórico Git. Teto do commit e resultado dos 14 defeitos plantados [nao verificado]. [nao verificado]

## 31/12 07:34 · sessao 4c6241e1ad40 · GESTAO-DE-CAMPO-PAGINA-UNICA-F4 · construtor · origem=Code

RESUMO: achado | proximo: sessão rodar RED-CERTO | onde: app/templates/core/partials/_supervisores_script.html:459

**Cura entregue na cópia, sem commit.** [nao verificado]

- **D-1:** guarda limitada ao mesmo botão coletivo. Praça identificada pelo quadro e pelo ID da praça. O botão individual recolhe somente seu próprio posto, e a fila filtra pedidos duplicados. `_supervisores_script.html:459–466,342–343`.
- **D-2:** identidade guardada no estado existente, sem prazo. Outro botão de gravação atualiza essa identidade. `_supervisores_script.html:8,463`.
- **D-3:** Enter repetido cancelado nos três tipos de botão. Espaço segurado só ativa ao soltar no navegador [nao verificado]. `_supervisores_script.html:762–765`.
- **D-4:** `devolverFoco` preservado. `_supervisores_script.html:321–327`.

**Saldo medido por `git diff --numstat HEAD`**

| Arquivo | Entradas | Saídas | Saldo |
|---|---:|---:|---:|
| `_supervisores_script.html:8` | 9 | 2 | +7 |
| `test_smoke_supervisao_campo.py:100` | 19 | 16 | +3 |
| `test_supervisao_campo.py:828` | 3 | 6 | −3 |
| **Total dos testes** | **22** | **22** | **0** | [nao verificado]

**Dois defeitos a plantar**

1. Restaurar a guarda indiscriminada `if (evento.detail > 1) return`. Deve cair `test_gravacao_espera_a_releitura_mais_nova_e_recebe_o_resultado_dela`, pelos cliques legítimos descartados. `test_smoke_supervisao_campo.py:1520–1549`.
2. Retirar o cancelamento do Enter repetido. Deve cair `test_vincular_tardio_nao_transfere_posto_de_outro`, pelo resultado de `dispatchEvent`. `test_smoke_supervisao_campo.py:550–564`.

A ausência da guarda coletiva também deve derrubar as provas do segundo clique no lote e na mesma praça. `test_smoke_supervisao_campo.py:290,549`.

`git diff --check HEAD` passou. Suíte, RED e mutantes aguardam execução pela sessão [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 07:31 · sessao 2756fccb53f9 · VINCULAR-UI · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e os mutantes | onde: app/colaboradores/views.py:450

Diff entregue na cópia, sem commit. Teto respeitado pelo `git diff --numstat HEAD`. [nao verificado]

- Produto, 7 inserções de 8 permitidas. `app/colaboradores/views.py:450`.
- Teste, 33 inserções de 40 permitidas. `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:84`.

### C-1 — Cura

Os três caminhos passaram a usar `dados_vinculo` com a assinatura push ativa. [nao verificado]

- Recusa de posto — `views.py:450`.
- Sucesso de posto — `views.py:461`.
- Linha da escala — `views.py:495`.

### C-2 — Escopo

As portas de gravação, permissões e mensagens foram preservadas. `views.py:397-541`.

Nenhum outro montador manual de `vinculo_row.html` encontrado. A tabela inteira usa `dados_vinculo` em `views.py:117`.

### C-3 — Contrato do template

Todas as sete chaves consumidas estão presentes.

| Chave | Origem em `views.py` | Leitura em `vinculo_row.html` |
|---|---|---|
| `colaborador` | Objeto recebido, linha 68 | 2–14 |
| `posto_atual` | `c.posto`, linha 68 | 16–21 |
| `escala_atual` | Escala ativa, linha 68 | 24–29 |
| `sem_posto` | Ausência ou posto a definir, linha 69 | 17 |
| `sem_escala` | Ausência de escala ativa, linha 70 | 25 |
| `tem_geo` | Existência de batida geolocalizada, linha 70 | 12 |
| `app_status` | Conta, onboarding e push ativo, linhas 66–72 | 39–45 | [nao verificado]

### RED e dois defeitos a plantar

O teste HTTP/HTMX cobre as três respostas com aplicativo `ok`, `parcial` e `pendente`, usando a fixture existente. `test_troca_de_posto_avisa_o_vinculo.py:84-114`. [nao verificado]

1. Restaurar o dicionário manual em cada um dos três caminhos. A resposta perde `app_status` e exibe Pendente.
2. Retirar `ativa=True` das consultas de push. A assinatura inativa passa a produzir `ok` onde se espera `parcial`. [nao verificado]

Ambos devem falhar na asserção da linha 114. **Execução do RED, mutantes e suíte delegada ao Code — [nao verificado].** [nao verificado]

LEI-AKITA: origem=app/colaboradores/views.py:450, testemunha=dados_vinculo, RED=colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:84, quem-mais-le=linha parcial e lista inteira, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 31/12 07:27 · sessao 4cea20eb091f · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e verificação no navegador | onde: app/chamados/tests/test_smoke_central_limpa.py:196

Peça 1 construída na cópia, sobre o HEAD `3681ae37f25f431491584aed3efe471d8df58d28`. O `git diff --check HEAD` passou. Suíte, RED, mutantes e medições no navegador [nao verificado].

## C-1 a C-9

| Corte | Implementação |
|---|---|
| C-1 | Leitura local, carimbo do servidor após as escritas e atualização da pessoa antes da guarda da conversa atual. `app/chamados/views.py:1114`, `app/templates/chamados/painel_gestao.html:569` |
| C-2 | Regra compartilhada de frescor de Mensagens, com proteção durante leituras pendentes. `painel_gestao.html:303`, `:313`, `:372`, `:424` |
| C-3 | Retenção por filtro, busca e página, limitada a 100 IDs válidos e subordinada ao queryset existente. `painel_gestao.html:299`, `:397`, `app/chamados/views.py:863`, `app/chamados/services/painel.py:350` |
| C-4 | Marca da pessoa e do chamado, restaurada após troca da lista. `painel_gestao.html:426`, `:518` |
| C-5 | Compensação da rolagem pela diferença de altura e recuperação do foco. `painel_gestao.html:520`, `:556`, `:607` |
| C-6 | Cabeçalho único, sticky em desktop, com telefone e Abrir fio independentes. `app/templates/chamados/partials/_lista_resumo.html:47`, `:48`, `:63` |
| C-7 | Recolhimento do robô, dica atualizada e publicação do déficit em `data-faltam`. `painel_gestao.html:522`, `:525`, `:526` |
| C-8 | Seis afirmações emendadas e liberação da resposta atrasada condicionada a `verbo=decidir`. `app/chamados/tests/test_smoke_central_limpa.py:149`, `:196`, `:368`, `:387`, `:420` |
| C-9 | Acomodação síncrona, proteção por carimbos e reconciliação de atualização explícita por microtask. `painel_gestao.html:298`, `:427`, `:518` |

## Corridas do dossiê

Comportamento previsto pela implementação. Execução [nao verificado].

| Sequência | Resultado |
|---|---|
| A aberta antes de B, B responde primeiro | B conserva a seleção. Ambas as leituras produzem efeitos. `painel_gestao.html:571` |
| A responde depois do fechamento | Efeito de leitura preservado, gaveta fechada. `painel_gestao.html:572`, `:607` |
| Placar durante a abertura | Fotografia retida enquanto houver leitura pendente relevante. `painel_gestao.html:306` |
| Lista antiga após leitura | Indicadores corrigidos pelos carimbos confirmados. `painel_gestao.html:426` |
| Decisão em Mensagens | Pedido inclui abertos e restaura marca. `painel_gestao.html:397`, `:426` |
| Decisão em Validar | Recorte existente recalculado e marca restaurada. `painel_gestao.html:404`, `:426` |
| Recusa HTML 200 | Atualização normal da ação preservada. `painel_gestao.html:404` |
| Falha do GET | Indicadores e desconto preservados. `painel_gestao.html:591` |
| Sessão vencida | Redirecionamento recusado no GET e swap de login impedido na ação HTMX. `painel_gestao.html:331`, `:569` |
| Pessoa sai do recorte | Retenção subordinada aos filtros existentes. `app/chamados/services/painel.py:350` |
| Mensagem nova | Fotografia posterior pode restaurar indicador e número. `painel_gestao.html:305`, `:426` |
| Troca de filtro durante leitura | Memória reiniciada e desconto condicionado ao recorte correspondente. `painel_gestao.html:300`, `:319` |

## Teto

Medido por `git diff --numstat HEAD`.

| Arquivo | Linhas adicionadas |
|---|---:|
| `app/chamados/views.py` | 4 |
| `app/chamados/services/painel.py` | 2 |
| `app/templates/chamados/painel_gestao.html` | 64 |
| `app/templates/chamados/partials/_lista_resumo.html` | 5 |
| **Produto** | **75/75** |
| `app/chamados/tests/test_smoke_central_limpa.py` | 124 |
| `app/chamados/tests/test_central_rapida.py` | 26 |
| **Testes** | **150/150** | [nao verificado]

## Dez defeitos para plantar

Cada mutante deve ser aplicado individualmente pelo Code. Os vermelhos abaixo são previstos, com execução [nao verificado]. [nao verificado]

| # | Onde | Trecho literal → troca | Teste que deve cair | [nao verificado]
|---:|---|---|---|
| 1 | `painel_gestao.html:571` | `else atualizarListaCentral();` → `atualizarListaCentral();` | `test_origem_25_pessoas_47_chamados` |
| 2 | `painel_gestao.html:571` | Mover `if (_fioAberto !== id \|\| !abertura.isConnected) return;` para antes de `leituraFio(leitura, leitura.carimbo)` | `test_leituras_em_ordem_inversa_e_fotografias` |
| 3 | `painel_gestao.html:305` | `em <= ultimaLeitura \|\|` → remover | `test_leituras_em_ordem_inversa_e_fotografias` |
| 4 | `services/painel.py:350` | `pessoas_nao_lidas \| (set(ids_abertos) if f_modo == 'resumo' else set())` → `pessoas_nao_lidas` | `test_abertos_so_no_resumo_mensagens_e_no_recorte` e `test_decisoes_restauram_retencao_e_marca` |
| 5 | `painel_gestao.html:426` | `marcarFio();` → remover de `aplicarFiltros` | `test_decisoes_restauram_retencao_e_marca` |
| 6 | `painel_gestao.html:520` | `scrollTop += origem.getBoundingClientRect().top - topo` → `scrollTop += 0` | `test_origem_25_pessoas_47_chamados` |
| 7 | `_lista_resumo.html:48` | `position:sticky;` → `position:static;` | `test_origem_25_pessoas_47_chamados` |
| 8 | `painel_gestao.html:525` | `if (barra.scrollWidth > barra.clientWidth)` → `if (false)` | `test_origem_25_pessoas_47_chamados` |
| 9 | `painel_gestao.html:569` | `if (!r.ok \|\| r.redirected)` → `if (!r.ok)` | `test_leituras_em_ordem_inversa_e_fotografias` |
| 10 | `painel_gestao.html:300` | `if (memoriaFio?.chave !== chave)` → `if (!memoriaFio)` | `test_abertos_esquecidos_na_pagina_e_na_pilula` |

## AVISO AO RONALD

- Caso de origem preparado para 31/12/2026, com 25 pessoas, 47 chamados e matriz de mouse e teclado. `app/chamados/tests/test_smoke_central_limpa.py:196`
- Déficit real da barra a 1920 e diferença real de altura em pixels [nao verificado]. A prova coleta o déficit publicado pela Central. `painel_gestao.html:526` [nao verificado]
- O relógio dos testes distingue os carimbos das fotografias e permite testar empates controlados. `test_smoke_central_limpa.py:109`, `:217` [nao verificado]

**LEI-AKITA:** origem=`painel_gestao.html:303`, testemunha=carimbo do servidor, RED=`test_smoke_central_limpa.py:196`, quem-mais-le=gaveta, placar e Raio-X, juízes novos=0, padrão=Single Source of Truth.

**PERGUNTAS DE LEI: 0.**

## 31/12 07:27 · sessao d927a1ecb47c · O280 · leitura · origem=Code

RESUMO: achado | proximo: fechar a entrada diurna e a classificação da folga, abrir a 5 e devolver os tetos da 6 e da 7 com uma pergunta de lei | onde: app/ponto/calculador/pausa_janela.py:112-118

Os anexos foram recebidos no texto raspado. A conferência do código foi feita somente por leitura. Os números dos casos são contas de papel. O impacto atual em produção e o tamanho dos futuros diffs permanecem [nao verificado].

## A. As dez perguntas

### F5-1 — Compensação de saldo de outra jornada

**DECIDIDO PELA LEI L-093 e pelo corte O271, para a fatia 5.**

A L-093 determina que o desconto corresponde ao tempo faltante do dia. O O271 estabelece expressamente: “Banco de horas segue como esta (sem lei; nao exportado)”. `app/docs/LEIS.md:113`, `app/docs/PROMPTS.md:1223`.

As cláusulas convencionais de compensação exigem acordo ou ajuste. A existência de saldo anterior, por si só, não comprova esse ajuste. `app/docs/LEIS.md:963,1004,1066`.

**B16 entrega 30 minutos de atraso.** Os 20 minutos de saldo anterior pertencem à futura conta de banco da fatia 9. F5-1 não segura a abertura da 5. `app/docs/LEIS.md:113`, `app/ponto/services/credito_parcial.py:86-97`.

### F6-1 — Dois blocos de cinco horas

**DECIDIDO PELA LEI O270, L-131 e L-132.**

O O270 determina: “jornada entre 4h e 6h sem pausa indeniza o suprimido do minimo [...] com o mesmo max(cadastro, piso) e a tolerancia de 10 min”. A unidade é a jornada julgada. `app/docs/PROMPTS.md:1221`.

A L-131 manda que “todo o deficit de intra indenizada vai no periodo apos o ultimo vao reconhecido”. A L-132 determina que “jornada nao atravessa troca de vinculo”. `app/docs/LEIS.md:154-155`.

No B15, sendo duas jornadas independentes já julgadas:

- Primeira jornada de 300 minutos: devido 15.
- Segunda jornada de 300 minutos: devido 15.
- Total indenizado: **30 minutos**.

Se os dois blocos constituírem uma única jornada julgada de 600 minutos, o piso será 60. O juiz do vão determina qual situação existe. `app/escala/models.py:10-24`, `app/core/juizes.py:217`.

### F6-2 — Bruto ou líquido no 12x36

**DECIDIDO PELA LEI O270 e L-032.**

O O270 inclui expressamente a folga curta e o caso de quem “saiu cedo em dia de 12h”. O corte INTERVALO-TURNO-CURTO estabelece que “nao se desconta pausa que a pessoa nao teve como tirar”. `app/docs/PROMPTS.md:1222`, `app/docs/CORTES.md:1008`.

O piso decorre da duração do trabalho. A pausa gozada é excluída dessa duração pela L-032. `app/docs/LEIS.md:82`, `app/escala/models.py:10-24`.

B12:

- Trabalho: 390 − 30 = 360.
- Pausa devida: 15.
- Pausa gozada: 30.
- Supressão e indenização: **0 minuto**.

Aplicar o bruto produziria indevidamente 30 minutos de indenização. `app/docs/PROMPTS.md:1221-1222`.

### F6-3 — Previsto ou trabalho efetivo autorizado

**DECIDIDO PELA LEI O270 e L-097.**

O complemento do O270 exclui especificamente os minutos além do marco “que a L-097 ja corta”. A razão da exclusão é o corte daqueles minutos pela janela. `app/docs/PROMPTS.md:1222`.

A L-097 estabelece que “Autorizar e porta propria” e que os minutos autorizados passam a contar. `app/docs/LEIS.md:117`.

B04 tem duração autorizada de 360 minutos e um segundo, superior a seis horas. O devido é 60 e, sem pausa gozada, a indenização é **60 minutos**. `app/escala/models.py:17-24`, `app/docs/LEIS.md:80`.

### F6-4 — Cadastro de dois blocos da mesma data

**CADASTRO OU AVISO.**

A autoridade existente é `vinculo_do_dia`, que responde pelo vínculo da célula e pela vigência da data. A L-132 e o O271 também mandam receber do juiz a separação da jornada e a identificação da sua cabeça. `app/escala/alimentacao.py:248-307`, `app/docs/LEIS.md:155`, `app/docs/BACKLOG.md:1776`.

O problema do B14 é a falta de atribuição comprovada de dois vínculos diferentes na mesma data. A fatia 4 entrega um cadastro por pessoa e dia. `app/ponto/calculador/cadastro.py:40-48,91`.

Enquanto essa atribuição faltar, o motor novo conserva o trabalho comprovado e declara a indenização indeterminada. Aplicar arbitrariamente a pausa de 60 ao segundo bloco acrescentaria 30 minutos de supressão no B14. `app/docs/LEIS.md:80`, `app/ponto/calculador/cadastro.py:76-91`.

### F6-5 — Tolerância de supressão em duas jornadas

**DECIDIDO PELA LEI L-031 (complemento) e pelo corte de 21/12.**

A L-031 determina: “suprimido de ate 10 min NAO indeniza; acima de 10 min indeniza o suprimido INTEIRO”. `app/docs/LEIS.md:80`.

O corte esclarece a unidade: “Da sonda so interessa se algum dia com MAIS de 10 min ficou sem indenizar: ai sim e defeito”. `app/docs/CORTES.md:1209`.

No B14, uma vez comprovados os dois cadastros, 5 + 6 = 11 minutos suprimidos no dia. Indenização de **11 minutos**. A L-131 determina a atribuição ao último período dentro de cada jornada. `app/docs/LEIS.md:80,154`.

### F6-6 — Comprovação da redução convencional para 30 minutos

**CADASTRO OU AVISO.**

A L-031 determina: “O DEVIDO e o do CADASTRO (30 min por ajuste entre empregado e empregador, cl. 35, ou 60 min)”. A cláusula 35 exige ajuste individual. `app/docs/LEIS.md:80,961`.

A L-034 determina a convenção aplicável pela empresa, praça declarada e vigência. `app/docs/LEIS.md:84`.

No B14:

- Com redução válida: 30 − 24 = **6 minutos** suprimidos no segundo bloco.
- Sem redução aplicável: 60 − 24 = **36 minutos**.

A existência do campo convencional de mínimo está confirmada. Sua capacidade de comprovar o ajuste individual está [nao verificado]. `app/core/models.py:66-67`, `app/core/regua_cct.py:82`.

Cabe ao cadastro e ao DP confirmar o ajuste exigido. O mecanismo já autorizado para esses casos é validação e aviso simples. `app/docs/PROMPTS.md:3758-3759`.

### F7-1 — Retorno da pausa dentro da tolerância

**DECIDIDO PELA LEI VOLTA-DA-PAUSA-NA-TOLERANCIA e RESPOSTA-LEI-NOTURNO-RAMO2.**

O corte de 13/10 diz: “volta da pausa dentro da tolerancia de conformidade [...] NAO desconta do adicional noturno”. O de 23/11 determina: “tolerancia art. 58 par. 1 igual para os dois ou nenhum”. A régua atual é a cadastrada, com 5/10 na ausência de valor. `app/docs/PROMPTS.md:1205,2841,2846,3636`.

B03:

- Trabalho comprovado pelas batidas: 240 + 115 = 355.
- Retorno cinco minutos depois do marco, dentro da tolerância.
- Realizado valorado e noturno: **360 minutos**.
- Noturno legal: 360 × 8/7 = **411,428571 minutos**.

O estudo recomendou 355 para ambos, contrariando a decisão expressa sobre a volta da pausa. `app/docs/PROMPTS.md:1205,2841`.

### F7-2 — Posição da pausa cadastrada somente por duração

**PERGUNTA DE LEI.**

As candidatas lidas são:

- INTERVALO-DUAS-LACUNAS determina que “o desconto sai primeiro da base e do trecho diurno”. Não estabelece a ordem entre dois trechos diurnos disponíveis. `app/docs/CORTES.md:1069`.
- V3-HE-ANCORA manda ancorar a HE no fim de cada período, com transbordo em ordem reversa. Não dá um horário à pausa cuja duração é conhecida. `app/docs/PROMPTS.md:344,1744,1754`.
- L-031 define a pausa e sua indenização. Não determina o instante da pausa por duração. `app/docs/LEIS.md:79-80`.
- V3-P5 determina a mesma janela noturna para a jornada e o intervalo. Não escolhe entre os dois trechos diurnos. `app/docs/PROMPTS.md:1759`.
- O corte do oráculo admite faixa para escala sem horário de intervalo. Resolve a apresentação da dúvida, sem escolher o número definitivo da HE noturna. `app/docs/PROMPTS.md:3629`.

**Situação:** uma pessoa trabalhou das 20h às 6h, tem uma hora de pausa confirmada sem horário, e os seus 60 minutos extras podem cair na parte diurna ou noturna conforme onde se descontar essa pausa.

| Opção | Resultado no B16 |
|---|---:|
| A. Descontar primeiro do diurno mais antigo | HE noturna 0 min |
| B. Descontar primeiro do diurno mais recente | HE noturna 60 min |

Em ambas, trabalho de 540 minutos, noturno de 420 e adicional de 480 minutos legais, sob as premissas cadastrais do caso. Diferença de **60 minutos de HE noturna**. `app/docs/CORTES.md:1069`, `app/docs/PROMPTS.md:1744`.

**Recomendação:** opção A, preservando a cauda extraordinária. Até a decisão, publicar os totais determinados e declarar a HE noturna indeterminada, entre 0 e 60 minutos. Incidência atual em produção [nao verificado].

### F7-3 — Folga-feriado no 12x36 com cláusula de dobra

**CADASTRO OU AVISO.**

A L-086 remete a dobra ao ciclo. A emenda da L-097 libera o feriado pela escala certa, ressalvando os cortes do 12x36. `app/docs/LEIS.md:117,120`.

O BACKLOG responde expressamente como encaminhar o caso: “aviso no cadastro do sindicato ao ligar a clausula, e so ai a pergunta vai ao Ronald”. A linha registra zero pessoas nas sondas de 02/11, 20/11, 08/12 e 25/12. `app/docs/BACKLOG.md:3468`.

No B20, permanecem determinados 660 minutos trabalhados e 420 noturnos. A eventual dobra de 660, dos quais 420 noturnos, fica indeterminada até o fato cadastral que dispara o aviso. Ocorrências posteriores às sondas [nao verificado].

---

## B. Contradições entre os estudos e seus donos

| Sobreposição | Dona e encaminhamento |
|---|---|
| Pausa marcada como indenizável nas três fatias | A **3** julga existência, recorte e desconto. A **6** calcula indenização. A **8** consome a devolução ao limite da HE. A 5 e a 7 leem esses resultados. `app/docs/LEIS.md:79-82`, `app/docs/PROMPTS.md:215`, `app/ponto/calculador/pausa_janela.py:80-118`. |
| Trabalho anterior à janela | A **3** entrega o trabalho da rubrica, o trabalho real e a base da HE. A **5** usa o real no teto. A **7** aplica o noturno ao trabalho admitido pela regra. `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:14`. |
| Retorno da pausa | A **5** entrega a decisão de tolerância da marcação e do dia. A **7** consome essa mesma decisão na valoração noturna. A tolerância de supressão da pausa continua sendo da **6**. `app/docs/PROMPTS.md:1205,2841,3636`, `app/docs/LEIS.md:80`. |
| `pausa_e_janela_dos_julgados` proposta para alterações pelas três fatias | A **3** é dona dos fatos. Corrigir uma vez o contrato de trabalho, pausa e janela antes dos cálculos consumidores. `app/ponto/calculador/pausa_janela.py:44-139`. |
| Cadastro alterado nas três propostas | A **4** é dona do vínculo, previsto, convenção e feriado. A atribuição de dois vínculos na mesma data permanece uma limitação do contrato. `app/ponto/calculador/cadastro.py:15,40-91`. |
| Identidade da jornada pedida pelas fatias 6 e 7 | A **2** já consulta a autoridade, mas ainda perde a identidade na saída. Transportar o julgamento existente uma vez. `app/ponto/turnos.py:1569-1592`, `app/ponto/calculador/dia_e_pares.py:14,41,49`. |
| Formação da quantidade de HE na fatia 7 | A **8** é dona da quantidade e das classes 50%/100%. A **7** é dona da interseção das peças de HE com a janela noturna. `app/docs/BACKLOG.md:1136,1784`, `app/docs/PROMPTS.md:1744,1754`. |

**A pausa indenizada precisa de uma conta única:** 60 minutos trabalhados durante a pausa podem gerar indenização de 60. A devolução ao limite da HE é limitada ao que o previsto já retirou. A fatia 5 trata separadamente a dedução do previsto do teto nas condições do corte de 22/12. `app/docs/PROMPTS.md:215`, `app/docs/CORTES.md:1221-1222`.

## C. Tetos das fatias 6 e 7

### Fatia 6

Conta do estudo fornecido:

- Produto: 84 + 9 + 28 + 24 + 9 = **154/120**.
- Teste: 148 + 14 + 14 + 16 = **192/170**. [nao verificado]
- Excesso: 34 linhas de produto e 22 de teste. Tamanho efetivo [nao verificado]. [nao verificado]

| Caminho | Produto | Teste | [nao verificado]
|---|---:|---:|
| A. Recorte da conta única | 93/120 | 164/170 |
| B. Fatia integral | 154 | 192 |

Estimativas do estudo, sem diff construído [nao verificado].

**Caminho A.** Entregar as regras 7–13 e 35 do mapa. Adiar o fechamento completo da regra 46, dia misto, para a classificação da folga na fatia 8 e a composição por vínculo na 11. As parcelas cujo cadastro estiver determinado são calculáveis. O total misto e seu efeito no limite da HE ficam indeterminados quando faltar atribuição de bloco. `app/docs/PROMPTS.md:299`, `app/ponto/calculador/cadastro.py:40-48,91`.

A conta de 93 resulta de 84 + 9. A de 164, de 148 + 16. Saem as linhas destinadas à alimentação específica por bloco. [nao verificado]

**Caminho B.** Pedir teto de **154/192**, condicionado à identificação de uma fonte válida para a atribuição por bloco. Aumentar o teto por si só não resolve a falta dessa fonte. `app/escala/alimentacao.py:248-307`, `app/ponto/calculador/cadastro.py:40-48`.

**Recomendo A.** Permite entregar a conta única usando as autoridades existentes, com a limitação do dia misto escrita para aprovação do dono. `CLAUDE.md:11-25,74-76`.

### Fatia 7

Conta do estudo fornecido:

- Produto: 118 + 30 + 6 + 8 + 8 = **170/150**.
- Teste: 151 + 12 + 8 + 5 = **176/180**. [nao verificado]
- Excesso: 20 linhas de produto. Tamanho efetivo [nao verificado].

| Caminho | Produto | Teste | [nao verificado]
|---|---:|---:|
| A. Núcleo noturno com cotas de HE recebidas | 140/150 | Até 176/180 |
| B. Fatia integral | 170 | 176 |

Estimativas [nao verificado].

**Caminho A.** Entregar as regras 19–23, consumindo também os fatos das regras 5, 6, 47 e 48. Retirar as 30 linhas de formação autônoma da cota de HE. O fechamento em produto das regras 24 e 25 fica para a fatia 8, embora sua interseção possa ser provada na 7 com cotas expressas nos testes. Sem cota julgada, o DIFF publica adicional noturno e declara a HE noturna indeterminada. `app/docs/BACKLOG.md:1136,1142`, `app/docs/PROMPTS.md:1744,1759`.

**Caminho B.** Pedir teto de **170 linhas de produto**, conservando as 180 de teste autorizadas, para uma estimativa de 176. Recontar antes a alimentação ainda ausente. `app/ponto/calculador/dia_e_pares.py:14,49`, `app/ponto/calculador/cadastro.py:88-91`.

**Recomendo B.** O caso de origem exige que o motor novo entregue os 60 minutos de HE noturna. Adiar a formação da cota para a 8 deixaria esse resultado sem prova completa pela porta real neste bloco. `app/docs/BACKLOG.md:1136`. Exigência do segundo aval fornecido no anexo [nao verificado como arquivo local].

### O que as fatias 3 e 4 já entregaram

| Fato conferido na cópia | Resultado da conferência |
|---|---|
| Dia, pares, abertos e pendências | Existem. A identidade inicial da jornada é consultada, porém descartada na resposta. `app/ponto/calculador/dia_e_pares.py:14,37-69`. |
| Trabalho, base, pausas e minutos fora da janela | Existem. A correção do trabalho da entrada diurna continua faltando. `app/ponto/calculador/pausa_janela.py:112-118`. |
| Pausa marcada para indenização | A guarda que impede o desconto presumido existe. A intenção de indenizar ainda precisa ser lida do cadastro pela 6. `app/ponto/calculador/pausa_janela.py:76-89,117-118`. |
| Célula sem geradora | A causa de pausa não confirmada já contempla geradora nula. `_ata_fecha` ainda exige identidade da geradora para confirmar. `app/ponto/calculador/pausa_janela.py:34-41,87-89`. |
| Pausa por duração sem instante | O desconto escalar já existe. A janela usada para identificar o diurno ainda passa `prorrogacao_pos5h=False`. `app/ponto/calculador/pausa_janela.py:128-138`. |
| Previsto, pausa declarada, vínculo, ciclo e parâmetros | Já disponíveis por dia. Reformar toda essa alimentação duplicaria trabalho da 4. `app/ponto/calculador/cadastro.py:15,48-54,72-91`. |
| Classificação completa da folga | Falta a certeza da escala e o repasse ao carregador. `app/ponto/calculador/cadastro.py:15,91`, `app/ponto/management/commands/diff_calculador.py:77-82`. |
| Hora de 60 minutos fora do 12x36 | A cláusula está escrita, mas a representação efetiva ainda é limitada ao 12x36. `app/docs/LEIS.md:990`, `app/core/regua_cct.py:501-503`. |

Portanto, é possível reduzir linhas de transporte já existente. Seria incorreto descontar todas as 61 linhas de alimentação da fatia 6 ou as oito de `pausa_janela.py` da 7 e afirmar que o contrato integral está pronto. `app/ponto/calculador/cadastro.py:40-48`, `app/ponto/calculador/dia_e_pares.py:14,49`.

As provas de carga já escritas exigem sete consultas para pares, seis para cadastro e zero para a composição em memória. A aprovação foi informada pelo usuário. `app/ponto/tests/test_o280_bateria_da_lei.py:6609,6727`, `app/ponto/tests/test_v3_cadastro_por_dia.py:121-129`.

## D. A fatia 5 pode abrir?

**A conta da fatia 5 ainda precisa de dois acertos prévios.** O estudo cabe no teto nominal e F5-1 não a segura. `app/docs/LEIS.md:113`, `app/docs/PROMPTS.md:1223`, `app/ponto/management/commands/diff_calculador.py:77-82`.

### A conta de linhas

- Produto: 138 + 19 + 7 + 11 = **175/180**.
- Teste: 174 + 12 + 8 = **194/200**. [nao verificado]
- Margem disponível: cinco linhas de produto e seis de teste. [nao verificado]

Estimativas do estudo fornecido [nao verificado].

A carga já elimina a repetição de uma mesma batida por PK, e a pausa/janela já une trechos sobrepostos. Isso permite reaproveitamento, com uma prova específica de que a duplicação de par não altera a pontualidade. `app/ponto/calculador/dia_e_pares.py:18`, `app/ponto/calculador/pausa_janela.py:20-24,96`.

### Ordem de execução

1. **Fechar o item 1 da fila da fatia 3.** O caso 08 continua esperando 540 minutos trabalhados e 520 de base. Pela L-097, naquele turno diurno o trabalho da rubrica deve ser 520. Os 540 continuam sendo o real para o teto da pontualidade. `app/ponto/tests/test_o280_bateria_da_lei.py:6634`, `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:14`.
2. **Fechar F4 antes da soma.** O DIFF carrega `cadastros`, mas chama `carga_dia_e_pares` sem `classificacao`. A porta já aceita essa informação. O cadastro fornece dia de trabalho e feriado, e a certeza da escala tem juiz existente. `app/ponto/management/commands/diff_calculador.py:77-82`, `app/ponto/calculador/dia_e_pares.py:71,99`, `app/escala/services/escala_certa.py:19-51`.
3. **Abrir a pontualidade.** Resolver os dois pontos acima e recontar se a composição cabe nas margens de 175/194. A alimentação da certeza precisa ter sua quantidade de consultas provada. `app/escala/services/escala_certa.py:31-47`, `app/docs/CORTES.md:3903`.
4. **F1 segue para a fatia 6.** É ela que decide quanto da pausa devida será efetivamente indenizado e devolvido ao limite da HE. `app/docs/LEIS.md:79-80`, `app/docs/PROMPTS.md:215`.

O primeiro aval registrado já permite abrir a fatia seguinte depois da prova verde da anterior, sem esperar o pouso. O segundo aval fornecido estende essa autorização às fatias 5–7. `app/docs/CORTES.md:3903`. Segundo aval [nao verificado como arquivo local].

### Quatro casos refeitos à mão

**B07 — Par repetido**

- 08:09–12:00 = 231.
- 13:30–17:00 = 210.
- Trabalho real = 441.
- Teto = 480 − 441 = 39.
- Atraso correto = **9 minutos**.

O resultado esperado está certo. Há um erro na descrição do mutante. Se duplicar o par inteiro, R = 231 + 231 + 210 = 672, o teto cai para zero e o atraso desaparece. Os 18 minutos do estudo só ocorreriam num mutante que duplicasse exclusivamente o atraso. `app/docs/LEIS.md:113`, `app/docs/BACKLOG.md:1813`.

**B09 — Parciais sobrepostas e crédito solto**

- Trabalho real = 215 + 200 = 415.
- Atraso após cobertura = 25 − 15 = 10.
- Cobertura da saída = 16:20–16:50 = 30.
- Antecipada após cobertura = 40 − 30 = 10.
- Teto = 480 − 415 = 65.
- Crédito solto utilizado = 8.
- Resultado: **atraso 2, antecipada 10**.

Correto. As duas parciais de saída cobrem 30 minutos distintos, e o crédito sem período abate o atraso do próprio dia. `app/docs/PROMPTS.md:3031`, `app/ponto/services/credito_parcial.py:34-69,86-97`.

**B11 — Entrada antecipada diurna**

- Bruto real trabalhado = 260 + 205 = 465.
- Trabalho da rubrica = 240 + 205 = 445.
- Entrada bloqueada = 20.
- Antecipada bruta = 35.
- Teto = 480 − 465 = 15.
- Resultado: **antecipada 15 minutos**.

Correto pelo estudo. O produtor ainda precisa entregar esses dois totais sem duplicar os 20 minutos. `app/docs/LEIS.md:113,117`, `app/docs/PROMPTS.md:14`, `app/ponto/calculador/pausa_janela.py:112-118`.

**B14 — Pausa batida cadastrada por duração**

- Trabalho real = 230 + 250 = 480.
- Previsto elegível para o teto = 540 − 60 = 480.
- 

[truncado em 20000 de 24789 caracteres]

## 31/12 07:23 · sessao 5b645bc3434b · - · - · origem=Ronald (tmux)

**F5-1 — DECIDIDO PELA LEI O271.** “Banco de horas segue como esta (sem lei; nao exportado)” (`app/docs/PROMPTS.md:1223`). A L-093 limita as pontas pelo déficit daquele dia (`app/docs/LEIS.md:113`). B16 deve entregar 30 minutos de atraso. A compensação de banco pertence à fatia 9. As cláusulas convencionais exigem acordo ou ajuste e não autorizam consumo automático do saldo (`app/docs/LEIS.md:963,1004,1066`).

**Abertura da fatia 5:** os totais estimados 175/180 e 194/200 deixam margens de 5 e 6 linhas, respectivamente [nao verificado]. Ainda é necessário fechar a entrada antecipada diurna, pois a pausa/janela publica trabalho anterior ao marco e a bateria conserva 540 trabalhados contra 520 de base (`app/ponto/calculador/pausa_janela.py:112-118`, `app/ponto/tests/test_o280_bateria_da_lei.py:6634`). É necessário passar a classificação do cadastro ao carregador (`app/ponto/management/commands/diff_calculador.py:77-82`, `app/ponto/calculador/dia_e_pares.py:71,99`). O juiz da escala certa já existe e usa vínculo e assinaturas por competência (`app/escala/services/escala_certa.py:19-51`).

**Contas conferidas:**

- B07: R = 231 + 210 = 441, teto 39, atraso 9. O mutante que duplica o par inteiro produz R = 672 e teto zero. Os 18 minutos alegados pelo estudo só ocorreriam se duplicasse exclusivamente o atraso (`app/docs/LEIS.md:113`).
- B09: R = 415, teto 65, atraso após parcial = 25 − 15 = 10, antecipada = 40 − 30 = 10. Crédito solto de 8 reduz atraso a 2 (`app/docs/PROMPTS.md:3031`, `app/ponto/services/credito_parcial.py:86-97`).
- B11: trabalho real 260 + 205 = 465, trabalho da rubrica 445, teto 480 − 465 = 15. Antecipada = 15 (`app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:14`).
- B14: R = 230 + 250 = 480, previsto elegível 540 − 60 = 480, teto zero. Deve explicitar geradora compatível ou nula com vínculo vigente, ausência de feriado e pausa efetivamente descontada (`app/docs/CORTES.md:1221-1222`, `app/ponto/tests/test_teto_pausa_batida.py:476-572`).

**Saldo já registrado:** a questão da folga trabalhada no teto da L-093 permanece anotada em `app/docs/PROMPTS.md:4215` e `app/docs/BACKLOG.md:2976`. A diferença é teto zero ou 30 minutos. O dado histórico registra zero dias mistos em 950 examinados. Deve ser mencionada como dúvida anterior, fora da numeração das dez perguntas.

## 31/12 07:23 · sessao 73b07aba2f13 · - · - · origem=Ronald (tmux)

**F7-1 — DECIDIDO PELA LEI.** A volta dentro da tolerância conserva o adicional pelo marco previsto, aplicando-se a mesma tolerância ao realizado. B03 resulta em 360 minutos valorados, 360 noturnos e 411,428571 legais. As batidas físicas comprovam 355 minutos. `app/docs/PROMPTS.md:1205,2841,2846,3636`.

**F7-2 — PERGUNTA DE LEI.** O desconto por duração sai primeiro da base e do diurno. A HE ancora na cauda dos períodos, com transbordo reverso. Nenhuma dessas regras escolhe entre dois trechos diurnos disponíveis. A faixa admitida pelo oráculo permite declarar a incerteza, mas não fixa o valor da futura rubrica definitiva. B16 conserva 420 minutos noturnos e 480 legais, com HE noturna entre 0 e 60 minutos. Recomendo a primeira opção, condicionada à decisão do dono. `app/docs/CORTES.md:1069`, `app/docs/PROMPTS.md:344,1744,1754,3629`.

A combinação convencional usada em B16 exige cláusula cadastrada. A PR000573/2026 concede hora de 60 minutos junto à janela estrita, portanto não comprova a combinação sintética de redução mantida com prorrogação afastada. `app/docs/LEIS.md:85,990`, `app/docs/PROMPTS.md:1361`.

**F7-3 — CADASTRO OU AVISO.** A própria fila determina aviso ao ligar a cláusula e encaminhamento da pergunta somente nesse momento. O levantamento registrado encontrou zero pessoas nas quatro datas. B20 conserva 660 trabalhados e 420 noturnos, com a eventual dobra e sua parcela noturna indeterminadas. `app/docs/BACKLOG.md:3468`, `app/docs/LEIS.md:117,120`.

**Teto da fatia 7.** Recorte estimado em 140/176, retirando as 30 linhas de formação da cota de HE, entregues pela fatia 8. As regras 24–25 podem ser provadas com cotas sintéticas, mas o DIFF informa a ausência da cota real até a integração. A fatia inteira pede 170/176, sujeito à recontagem dos fatos já entregues pela 3 e 4 e das lacunas cadastrais. Recomendo o teto integral para cumprir o caso de origem pela porta real. Estimativas [nao verificado].

Os campos de trabalho, pausa, base e pontas já existem. Faltam a identidade estável da jornada, o consumo da prorrogação efetiva para a pausa por duração, a classificação completa da escala e a representação convencional da hora de 60 minutos fora da 12x36. `app/ponto/calculador/pausa_janela.py:15-17,112-138`, `app/ponto/calculador/dia_e_pares.py:14,41,49`, `app/ponto/calculador/cadastro.py:15,40,72,88-91`, `app/ponto/management/commands/diff_calculador.py:77-82`, `app/core/regua_cct.py:495-507`.

## 31/12 07:22 · sessao f69f2e546ea5 · - · - · origem=Ronald (tmux)

F6-1, F6-2, F6-3 e F6-5 estão decididas pela lei escrita. F6-4 e F6-6 dependem de cadastro, dos juízes existentes e da declaração de dúvida quando a informação faltar. Nenhuma das seis exige lei nova. `app/docs/PROMPTS.md:1221-1222,3706,3759`; `app/docs/LEIS.md:80,84,154-155,961`; `app/docs/CORTES.md:1008,1209`.

A fatia 6 pode ser recortada para uma estimativa de 93 linhas de produto e 164 de teste, deixando a composição do dia misto, regra 46, para a classificação da fatia 8 e a composição por vínculo da 11. A conta integral permanece estimada em 154/192. [nao verificado] [nao verificado]

A fatia 3 já entrega os recortes da pausa, trabalho e base da HE. A 4 entrega previsto, pausa declarada, vínculo e convenção por dia. A atribuição por bloco permanece ausente. `app/ponto/calculador/pausa_janela.py:112-138`; `app/ponto/calculador/cadastro.py:40-48,76-91`.

O estudo da 6 omitiu um caso específico da escala SDF, cuja indenização é zero quando seu cadastro estiver reconhecido. `app/docs/LEIS.md:81`.

PERGUNTAS DE LEI: 0

## 31/12 07:18 · sessao 507d21e6adb5 · O280 · leitura · origem=Code

RESUMO: achado | proximo: resolver as perguntas de lei, conferir as fatias 3 e 4 e acertar o teto da 7 | onde: app/ponto/calculador/pausa_janela.py:117-138 — estimativa de 170 linhas de produto e 176 de teste; produto excede o teto em 20 linhas [nao verificado]

# O280 — Dossiê da fatia 7

## A. Regras que a fatia fecha

O caso de origem tem uma resposta determinada: **480 minutos trabalhados, 480 minutos noturnos de relógio, 548,571428 minutos legais de adicional e 60 minutos de HE50 noturna de relógio.** A prorrogação pertence à jornada inteira, inclusive quando a pausa divide a hora extra em duas partes. `app/docs/BACKLOG.md:1136`, `app/docs/LEIS.md:85`, `app/docs/PROMPTS.md:1937`.

Para facilitar a leitura das referências:

- `C/` = `app/ponto/calculador/`.
- `M` = `app/ponto/motor_calculo_v2.py`.
- `T/` = `app/ponto/tests/`.
- `B` = `app/ponto/tests/test_o280_bateria_da_lei.py`.
- `S/` = `app/ponto/services/`.
- `L` = `app/docs/LEIS.md`.
- `P` = `app/docs/PROMPTS.md`.
- `BL` = `app/docs/BACKLOG.md`.

### A.1. Matriz das regras

A numeração abaixo é a do mapa fornecido no anexo x_2.

| Mapa | Lei e lugar | Calculador atual | Entrega da fatia 7 |
|---|---|---|---|
| 5 | L-097, emenda de 28/12. Entrada antecipada em turno que cruza a meia-noite integra trabalho e noturno. `L:117` | A porta nova já recebe `trabalho` e `trabalho_base`, com diferenças entre ambos. `C/pausa_janela.py:103-118` [confere na 3] | Medir adicional sobre os trechos de trabalho admitidos pela lei. Usar a base autorizada para o recorte da HE. |
| 6 | L-097, emenda de 25/11. A cauda permanece no trabalho e no noturno. Autorização classifica a HE. `L:117` | Os campos da cauda existem. `C/pausa_janela.py:113-118` [confere na 3] | Preservar a prorrogação inclusive quando a cauda está excluída da base da HE. |
| 19 | CLT art. 73, §§ 2 e 5, L-035. Janela 22h–05h e prorrogação conforme regime. `L:85`; `app/core/regua_cct.py:159-174` | `noturnas_do_dia` importa a conta antiga. `C/regras.py:35-36,63-89` | Uma janela por jornada julgada, interseccionada com seus trechos trabalhados. |
| 20 | Súmula 60, II. Pausa julgada preserva a prorrogação da mesma jornada. `P:1937` | A releitura utiliza o envelope do par, enquanto outros caminhos recebem segmentos separados. `C/periodo.py:487-512`, `C/alimentacao.py:156-185` | A janela acompanha a jornada inteira e chega intacta a cada bloco, pausa e HE. |
| 21 | CLT art. 73, §1. Hora de 52min30s. L-036 e cláusula 38-d afastam a redução na 12x36 abrangida. `L:86` | Fator aplicado pela função antiga. `C/regras.py:88-89` | Relógio e minutos legais publicados separadamente, com fator do vínculo vigente no dia. |
| 22 | L-032 e corte V3-P5. A pausa consome a mesma janela de prorrogação da jornada. `L:82`, `P:1759` | Desconto por função importada. `C/regras.py:63,85-86` | Interseção com trabalho já líquido de pausas julgadas, preservando a janela da jornada. |
| 23 | CLT art. 73 e propriedade de que cada minuto conta uma vez. `BL:1142`, `P:1759` | Herda o zero acima de 26h e a dupla contagem da faixa 22h–24h em recortes longos. `M:94-118` | União das janelas, sem dupla contagem. Validade temporal recebida do juiz da jornada. |
| 24 | Súmula 264. A HE noturna recebe os adicionais cumulativos. Corte de 02/10 fixa a cauda de cada período, com transbordo reverso decidido em 31/10. `P:344,1744,1754` | Recebe quantidades e pontas da HE produzidas pelo motor antigo. `C/alimentacao.py:128-135`, `C/regras.py:956-971` | Interseccionar a janela da jornada com as peças de HE, conservando sua classificação 50%/100%. |
| 25 | Súmula 60, II. A HE depois das 05h integra a prorrogação devida. `L:85`, `BL:1136` | A HE isolada perde o trabalho anterior às 05h. `M:473-478` | O recorte da HE recebe a janela já determinada pela jornada completa. |
| 47 | L-034, L-035 e L-036. Empresa determina o regime, aplicação vigente determina a convenção. `L:84-86` | Existe alimentação cadastral por dia. `C/cadastro.py:48-55,88-91` [confere na 4] | Consumir a régua efetiva recebida, inclusive suas causas de cadastro. |
| 48 | L-021, L-034 e L-132. A vigência acompanha o dia do vínculo e a troca separa jornadas. `L:72,84,155` | A porta nova resolve vínculo e CCT por data. `C/cadastro.py:40,48-55,88-91` [confere na 4] | Aplicar o fator e a prorrogação do dia julgado, inclusive em competência com mudança de vínculo. |

As regras 43–45, sobre classificação de folga e dobra, fornecem a classe da HE que a fatia 7 precisa decompor em noturna e diurna. O fechamento integral dessas regras permanece na fatia 8 do mapa. `C/regras.py:418-475`, `x_2_mapa.md` fornecido, seção 6.1.

### A.2. Os dois abertos expressos

- **V3-HE-NOTURNA-POR-PECA**. A HE de 05h–07h perde o contexto anterior às 05h quando interrogada isoladamente. Cura pela interseção com a janela da jornada. `BL:1136`, `M:442-484`.
- **V3-NOTURNO-RECORTE-LONGO**. O recorte de 24h pode produzir 1.560 minutos em apenas 1.440 minutos disponíveis. Cura pela união dos intervalos noturnos. O limite de formação da jornada continua pertencendo ao juiz. `BL:1142`, `app/ponto/turnos.py:393-404`.

### A.3. Verificação preliminar

O aval fornecido autoriza somente a porta nova durante este bloco. O primeiro aval também está escrito em `app/docs/CORTES.md:3894-3902`. A exigência de prova pela lei, propriedades fixas e impacto separado está em `CLAUDE.md:39-60` e `.claude/skills/validacao-do-calculo/SKILL.md:14-16`.

O anexo x_5 registra reprovação da fatia 3. Na cópia examinada, já aparece a guarda de `intervalo_indenizavel`, mas permanece a exigência de geradora idêntica ao vínculo em `_ata_fecha`. A prova dessas correções continua pendente. `C/pausa_janela.py:34-41,80-89` [confere na 3].

Os arquivos x_1 a x_4 pedidos no início não existem como arquivos locais nesta cópia. Usei os respectivos textos fornecidos no pedido. A identidade Git da cópia também ficou [nao verificado].

---

## B. Casos pela regra

### B.0. Cadastro comum das provas

Todos os casos abaixo são sintéticos. As batidas são expressas em horário local. Salvo indicação específica, o cadastro da prova será:

- Empresa CLT declarada, escala comercial comum, Sindicato sem tolerância própria, portanto 5 minutos por marcação e 10 por dia. Vínculo vigente de 01/12/2026 a 31/01/2027. Corte da competência no dia 21. HE autorizada quando houver excedente. `L:84-85,117`, `P:3636`, `app/ponto/janelas.py:22-45`.
- Dia de trabalho, escala certa, pausa efetivamente julgada, nenhuma ausência ou crédito. A classe 50% decorre do piso legal nos casos simples. `L:82,84,117`, `app/escala/services/escala_certa.py:1-14`.

Abreviaturas:

- **T**: minutos trabalhados.
- **BH**: minutos da base da HE.
- **N**: minutos noturnos de relógio.
- **NL**: minutos legais de adicional noturno.
- **HN50/HN100**: minutos de relógio da respectiva HE noturna.

Conversão, quando há redução legal: `NL = N × 8/7`. Quando afastada pela convenção: `NL = N`. `L:86`, `M:1121-1123`.

### B01. Caso de origem — pausa dentro da HE prorrogada

Cadastro: 31/12/2026, competência 01/2027, escala comum, marcos 22h–06h, previsto 420, pausa declarada de 60 minutos por duração. HE autorizada. O envelope realizado termina às 07h. Cadastro comum de B.0. `BL:1136`, anexo x_1, caso de origem.

Batidas:

- 31/12/2026 22:00 — entrada.
- 01/01/2027 05:30 — saída para pausa.
- 01/01/2027 06:30 — volta.
- 01/01/2027 07:00 — saída final.

Conta:

- 22h–05h = 420 minutos normais.
- 05h–05h30 = 30 minutos extras.
- 05h30–06h30 = 60 minutos de pausa.
- 06h30–07h = 30 minutos extras.
- T = BH = 420 + 30 + 30 = **480**.
- HE50 = 480 − 420 = **60**.
- N = 420 + 30 + 30 = **480**.
- NL = 480 × 8/7 = **548,571428**.
- HN50 = 30 + 30 = **60**; HN100 = **0**.

Os 60 extras aparecem depois das 05h porque os primeiros 420 minutos efetivamente trabalhados se completam exatamente às 05h. A pausa consome tempo de relógio e obriga a cauda extraordinária a alcançar as 07h. `L:85,117`, `P:344,1937`, `BL:1136`.

### B02. Mesmo caso, pausa antes das 05h

Cadastro idêntico a B01, inclusive vínculo, sindicato, competência e autorização. Pausa julgada às 02h–03h.

Batidas: 31/12/2026 22:00; 01/01/2027 02:00, 03:00, 07:00.

Conta:

- 22h–02h = 240.
- 02h–03h = pausa de 60.
- 03h–05h = 120, acumulado normal 360.
- 05h–06h = 60, completando os 420 normais.
- 06h–07h = 60 extras.
- T = BH = N = **480**; NL = **548,571428**.
- HE50 = HN50 = **60**.

Muda a localização da HE. Ela passa a ser a peça contínua 06h–07h. O total permanece igual. `L:85`, `P:344,1759,1937`.

### B03. Saída exatamente às 05h e volta da pausa dentro da tolerância

Cadastro comum, 04/01/2027, marcos 22h–05h, pausa fixa 02h–03h, previsto 360.

Batidas: 04/01 22:00; 05/01 02:00, 03:05, 05:00.

Conta factual:

- 22h–02h = 240.
- Pausa = 65.
- 03h05–05h = 115.
- T real = **355**; HE = **0**.
- N sobre o trabalho efetivo = **355**; NL = **405,714285**.

O corte de 13/10 permitiria conservar os cinco minutos de adicional pela volta prevista. O corte de 23/11 exige o mesmo trecho para realizado e noturno. A aplicação conjunta desses cortes está na pergunta 1 da seção I. Em qualquer resposta, a saída às 05h exatas contém zero minuto prorrogado. `P:1205,2841`, `L:85`.

### B04. Cinco minutos numa marcação

Cadastro comum, 06/01/2027, 22h–06h, pausa 02h–03h, previsto 420.

Batidas: 06/01 22:00; 07/01 02:00, 03:00, 06:05.

- T = 240 + 185 = **425**.
- Variação da saída = 5; total diário = 5.
- HE50 = HN50 = **0**.
- N = **425**; NL = **485,714285**.

`P:3636`, `L:85,117`.

### B05. Seis minutos numa marcação

Mesmo cadastro de B04, dia 07/01/2027.

Batidas: 07/01 22:00; 08/01 02:00, 03:00, 06:06.

- T = 240 + 186 = **426**.
- Uma marcação excede a tolerância de 5.
- HE50 = **6**, integralmente.
- Peça HE = 06h–06h06, portanto HN50 = **6**.
- N = **426**; NL = **486,857142**.

`P:3636`, `C/periodo.py:393-400`, `L:85`.

### B06. Dez minutos no dia

Cadastro comum, 08/01/2027, 22h–06h, pausa 02h–03h, previsto 420.

Batidas: 08/01 21:55; 09/01 02:00, 03:00, 06:05.

- T = 245 + 185 = **430**.
- Desvios = 5 + 5 = 10, ambos dentro da tolerância.
- HE50 = HN50 = **0**.
- 21h55–22h são cinco minutos diurnos.
- N = 430 − 5 = **425**; NL = **485,714285**.

`P:3636`, `L:85,117`.

### B07. Onze minutos no dia

Mesmo cadastro de B06, dia 09/01/2027.

Batidas: 09/01 21:55; 10/01 02:00, 03:00, 06:06.

- T = 245 + 186 = **431**.
- Desvios = 5 + 6 = 11.
- HE50 = **11**, integralmente.
- Pelo ancoramento escrito, os 11 minutos extras ocupam 05h55–06h06.
- HN50 = **11**.
- N = 431 − 5 = **426**; NL = **486,857142**.

`P:344,1744,3636`, `L:85`.

### B08. Entrada e saída excedentes recusadas

Cadastro comum, 10/01/2027, marcos 23h–06h, pausa 02h–03h, previsto 360. Decisão de HE = não.

Batidas: 10/01 22:30; 11/01 02:00, 03:00, 07:00.

- 22h30–02h = 210.
- 03h–07h = 240.
- T = **450**.
- BH = 180 + 180 = **360**.
- Fora da base: 30 na entrada e 60 na saída.
- HE50 = HN50 = **0**.
- N = **450**; NL = **514,285714**.

A entrada antecipada e a cauda integram trabalho e noturno porque o turno cruza a meia-noite. `L:117`, `app/docs/CORTES.md:1015` [confere na 3].

### B09. Entrada depois das 22h e HE com uma peça no meio

Cadastro comum, 11/01/2027, marcos 23h–05h, pausa por duração de 60, previsto 300. HE autorizada, pausa efetiva julgada.

Batidas: 11/01 23:00; 12/01 06:00, 07:00, 08:00.

- 23h–04h = 300 normais.
- 04h–06h = 120 extras.
- 06h–07h = pausa de 60.
- 07h–08h = 60 extras.
- T = BH = **480**.
- HE = **180**, toda noturna.
- N = **480**; NL = **548,571428**.

Uma parte da HE está antes das 05h e outra depois. Cortar somente após o marco ou exigir entrada exatamente às 22h perderia minutos devidos. A classificação final dos 180 minutos pela régua da HE cabe à fatia 8. Para a prova da fatia 7, uma cota de 180 a 50% deve produzir HN50 = 180. `L:85,117`, `P:344,1744`, `C/periodo.py:375-400`.

### B10. Feriado previsto, 12x36 CLT

Cadastro: empresa CLT, escala 12x36, vínculo vigente 01/12/2026–31/01/2027, 19h–07h, pausa fixa 21h–22h, previsto 660. Feriado de 25/12 consta do calendário da prova.

Batidas: 25/12 19:00, 21:00, 22:00; 26/12 07:00.

- T = 120 + 540 = **660**.
- N = 22h–05h = **420**.
- NL = **480**.
- 05h–07h = 120 minutos diurnos.
- HE50 = HE100 = HN50 = HN100 = **0**.

CLT art. 59-A, parágrafo único, e L-035 compensam a prorrogação nesse regime. O feriado previsto da 12x36 fica simples pelo piso do ciclo. `L:85,120`, `app/core/regua_cct.py:159-174,504-507`.

### B11. Feriado previsto, 12x36 com cláusula de dobra

Cadastro: empresa CCT, aplicação vigente 01/12/2026–31/01/2027, vínculo e batidas iguais a B10. Sindicato da prova tem `hora_reduzida_afastada_12x36=True`, `prorrogacao_noturna_pos5h=False` e `feriado_12x36_em_dobra=True`.

- T = **660**.
- HE100 de feriado = **660**, conforme cláusula concedida.
- N = **420**; NL = **420**.
- HN100 = **420**; parte diurna da dobra = 240.
- HN50 = **0**.

`L:85-86,120`, `app/core/regua_cct.py:495-507`.

### B12. CCT que concede prorrogação e hora de 60 minutos

Cadastro: empresa CCT, aplicação e vínculo vigentes em 20/01/2027, escala 12x36, 19h–07h, pausa 01h–02h, previsto 660. Flags de hora simples e prorrogação ligadas. HE autorizada, dia comum.

Batidas: 20/01 19:00; 21/01 01:00, 02:00, 08:00.

- T = 780 − 60 = **720**.
- HE50 = 720 − 660 = **60**, de 07h–08h.
- N = 22h–08h − 60 = **540**.
- NL = **540**.
- HN50 = **60**.

Toda a jornada pertence a 20/01 e à competência 01/2027 quando o corte é 21, mesmo terminando em 21/01. `L:85-86,119`, `B:4511-4525`, `app/ponto/janelas.py:22-45`.

### B13. CCT de hora normal fora da 12x36

Cadastro: empresa CCT, aplicação vigente de PR000573/2026, escala 6x1, vínculo 01/12/2026–31/01/2027, 21h–05h, pausa 21h–22h, previsto 420. Origem e ocupação dos marcos julgadas no dado sintético.

Batidas: 12/01 21:00, 22:00; 13/01 05:00. Pausa confirmada de 21h–22h.

- T = **420**.
- N = **420**.
- NL pela cláusula 10 = **420**.
- HE = HN = **0**.

A cláusula vale de 01/03/2026 a 28/02/2028. A representação atual restrita à flag de 12x36 poderia entregar NL = 480, diferença de **60 minutos legais**. `L:982,990`, `P:1293`, `app/core/regua_cct.py:501-503` [confere na 4].

### B14. Recorte de 24h cruzando duas janelas

Cadastro sintético para a conta temporal: plantão 24x48, empresa CLT, vínculo vigente, marcos 00h–23h, pausa fixa 12h–13h, previsto 1.320, HE autorizada. O juiz entrega o envelope trabalhado até 00h do dia seguinte. A conformidade trabalhista desse modelo de escala específico está [nao verificado].

Batidas: 13/01 00:00, 12:00, 13:00; 14/01 00:00.

- 00h–05h = 300.
- 05h–22h = 1.020 prorrogados.
- 22h–24h = 120, já dentro da extensão.
- União antes da pausa = 1.440.
- T = N = 1.440 − 60 = **1.380**.
- NL = **1.577,142857**.
- HE = 1.380 − 1.320 = **60**, na peça 23h–24h.
- Com cota HE50 = 60, HN50 = **60**.

A faixa 22h–24h entra uma vez. O contrato temporal continua sendo julgado por `vao_da_jornada`, cujo limite de 26h está em `app/ponto/turnos.py:389-404`. A soma de recortes julgados pode ultrapassar 26h sem autorizar a função noturna a zerá-la. `BL:1142`, `P:1759`.

### B15. Dia sem pausa batida, escala marcada para indenizar

Cadastro comum, 14/01/2027, 22h–07h, pausa fixa cadastrada de 60 minutos, previsto 480, `intervalo_indenizavel=True`. Turno fechado.

Batidas: 14/01 22:00; 15/01 07:00.

- Trabalho efetivo = 540.
- Pausa gozada = 0.
- Pausa suprimida = 60.
- T = N = **540**; NL = **617,142857**.
- Limite da HE = 480 + 60 = 540.
- HE = HN = **0**.
- Intrajornada indenizável = 60.

A pausa marcada indenizável permanece no trabalho quando suprimida. É a guarda correspondente ao B1 do laudo anexo x_5. `L:79-80`, `C/regras.py:726-730`, `C/pausa_janela.py:80-85` [confere na 3].

### B16. Pausa confirmada somente por duração

Cadastro: empresa CCT, aplicação e vínculo vigentes, escala comum, prorrogação desligada, fator reduzido mantido, marcos 20h–05h, pausa cadastrada de 60 por duração, previsto 480. Ata confirma a pausa e as pontas; HE autorizada.

Batidas: 15/01 20:00; 16/01 06:00.

- Bruto = 600.
- Pausa sem instante = 60.
- T = BH = **540**.
- Janela noturna 22h–05h = 420.
- Trecho diurno disponível = 120 antes das 22h + 60 depois das 05h.
- Corte manda descontar primeiro da base diurna.
- N = **420**; NL = **480**.
- HE50 = **60**.

Se o desconto consumir 20h–21h, a cauda extraordinária 05h–06h é diurna, HN50 = 0. Se consumir 05h–06h, a cauda dos últimos 60 minutos trabalhados fica 04h–05h, HN50 = 60. Ambas obedecem à prioridade escrita. A escolha residual é a pergunta 2. `app/docs/CORTES.md:1069`, `P:344`, `C/pausa_janela.py:128-138` [confere na 3].

### B17. Jornada em dúvida

Cadastro comum, 16/01/2027, 22h–06h, pausa 02h–03h, previsto 420.

Batida única: 16/01 22:00.

- Existe entrada.
- Saída inexistente.
- Minutos de trecho fechado = 0.
- T, N, NL e HE da jornada completa: **não decididos**, com causa de turno aberto.

A autoridade pode informar que nada ficou fechado. A duração integral da jornada permanece desconhecida. `L:122`, `C/dia_e_pares.py:58-68`, `C/periodo.py:350-354`.

### B18. Troca de vínculo no meio da competência

Cadastro: empresa CCT. Vínculo A, 12x36 com hora de 60 minutos e janela estrita, termina em 14/01/2027. Vínculo B, comum, hora reduzida legal, começa em 15/01/2027. Aplicações convencionais vigentes nas respectivas datas.

Batidas:

- 14/01 22:00; 15/01 02:00, primeiro turno interrompido, sem pausa.
- 15/01 06:00, 08:00, 08:15, 11:00, segundo turno, marcos 06h–11h e pausa 15, previsto 285.
- 19/01 22:00; 20/01 02:00, 03:00, 05:00, jornada seguinte do vínculo B, previsto 360.

Conta:

- Primeiro turno: T = N = NL = **240**, com fator do vínculo A.
- Segundo: T = 120 + 165 = **285**; N = NL = **0**.
- Terceiro: T = N = **360**; NL = **411,428571**.
- HE = HN = **0** nos três.

O vão de quatro horas entre os dois primeiros turnos não autoriza herança de jornada através da troca de vínculo. `L:155`, `C/cadastro.py:40,48-55,89-91`, `T/test_v3_fator_noturno_vinculo.py:50-61` [confere na 4].

### B19. Guarda contra prorrogação inventada

Cadastro: empresa CCT, vínculo vigente, 12x36, prorrogação concedida, fator reduzido mantido, marcos 19h–07h, previsto 660. Os dois blocos pertencem ao mesmo dia julgado, com vão reconhecido sem trabalho.

Batidas: 17/01 19:00, 23:30; 18/01 05:00, 07:00.

- Primeiro bloco = 270 minutos; noturno 22h–23h30 = 90.
- Vão 23h30–05h = 330 sem trabalho.
- Segundo bloco = 120 minutos diurnos.
- T = **390**.
- N = **90**; NL = **102,857142**.
- HE = HN = **0**.

O gatilho da prorrogação exige trabalho efetivo na faixa 00h–05h. Usar somente o envelope produziria prorrogação indevida. `B:1765-1781`, `L:85`.

### B20. Folga-feriado da 12x36 com cláusula de dobra

Cadastro: igual a B11, mas o calendário declara **folga em feriado**, sem autorização humana de HE e com escala certa.

Batidas: 25/12 19:00, 21:00, 22:00; 26/12 07:00.

- T = **660**.
- N = NL = **420**.
- Opção de aplicar diretamente a cláusula: HE100 = 660 e HN100 = 420.
- Opção de exigir autorização da folga: HE100 = HN100 = 0 enquanto ausente a autorização.

O próprio BACKLOG registra que a lei desse encontro entre cláusula ligada e folga-feriado permanece aberta. `BL:3468`, `L:117`, `app/docs/CORTES.md:1004`.

---

## C. Onde se mexe e quem mais lê

### C.1. Contratos atuais de escrita e leitura

Há três caminhos diferentes no código atual.

| Caminho | Escritor ou produtor | Leitores imediatos |
|---|---|---|
| Noturno do v2 | `MotorBase.calcular_noturnas` e `MotorBase._escrever_noturnas`. `M:1100-1136` | `Motor12x36`, `MotorTurnoPartido`, `MotorComercial`; selo `T/test_noturno_sitio_unico.py:107-155`. |
| HE noturna do v2 | `he_noturna` e `MotorBase._aplicar_he_noturna`. `M:442-484,1138-1162` | `C/regras.py:411-415,957-971`, inclusive import local com apelido `_he_not`. |
| Calculador lateral | `noturnas_do_dia`, `noturno_no_par`, `reler`, `do_dia`, `particionar_ft`. `C/regras.py:63-89,418-475,834-841,976-983`, `C/periodo.py:487-512,801-804` | Alimentação, releitura do espelho, c

[truncado em 20000 de 47311 caracteres]

## 31/12 07:17 · sessao 5763b63e2f90 · GESTAO-DE-CAMPO-PAGINA-UNICA-F4 · leitura · origem=Code

RESUMO: achado | proximo: continuar com guarda por identidade do lote ou da praça e bloqueio do Enter repetido | onde: app/templates/core/partials/_supervisores_script.html:459

## 1. Mesma classe?

**Sim.** As duas leituras encontram a possibilidade de uma ativação repetida atingir postos diferentes após a atualização da tela.

- Primeira leitura, B1. “O segundo clique atrasado recolhe os postos da lista nova”. 
- Segunda leitura, B1. “A repetição do Enter pode então vincular Q”.

Nos dois casos, o pedido nasce com os donos da lista nova e passa pela conferência do servidor. `app/templates/core/partials/_supervisores_script.html:461–463`, `app/colaboradores/services/estrutura.py:331`.

## 2. Quanto afeta?

O dado disponível registra 216 postos ativos e cinco com dono em 29/12. O impacto declarado no aval é de zero colaboradores e zero minutos por competência. A incidência efetiva dos três restos em produção está [nao verificado]. `app/docs/CORTES.md:3953`.

| Resto | Quem e quando | Dano e volta |
|---|---|---|
| Enter segurado após recusa concorrente | Operador com permissão de edição, quando outro operador altera os donos durante a gravação. Frequência [nao verificado]. | Pode vincular os novos postos sem intenção. Desfazer depende de o ato continuar reversível. |
| Clique legítimo descartado | Operador que vincula postos nomeados sucessivamente e recebe `detail > 1`. Frequência [nao verificado]. | Perde uma gravação solicitada, silenciosamente. Resolve-se repetindo o clique. |
| Clique atrasado com `detail=1` | Operador que volta a ativar o botão após a releitura. Frequência e intenção efetiva [nao verificado]. | Pode gravar a lista nova. Desfazer sujeito às mesmas recusas. |

Fontes: `app/core/views_supervisao_campo.py:200`, `app/templates/core/partials/_supervisores_script.html:307–325`, `:459–463`, `app/colaboradores/services/estrutura.py:341–355`.

## 3. O que segura?

**Dois seguram. Um fica em fila.**

A frase decisiva do aval é:

> Seguram o pouso: posto que muda de dono sem alguem mandar; [...] clique perdido; o que funciona no ar e a obra quebrou. [nao verificado]

`app/docs/CORTES.md:3971`.

- **Enter repetido — segura.** Já possível no ar, segundo o dado fornecido. Permanece no caminho da cura do segundo Vincular. `app/templates/core/partials/_supervisores_script.html:321–325`, `:459`.
- **Clique legítimo perdido — segura.** Regressão introduzida pela guarda indiscriminada da volta. Contraria expressamente o item 6 do aval. `app/docs/CORTES.md:3960`, `app/templates/core/partials/_supervisores_script.html:459`.
- **Ativação com `detail=1` — fila.** A prova existente exige que uma nova ativação com essa contagem grave a lista nova. A ocorrência de um gesto involuntário indistinguível dessa ativação está [nao verificado]. `app/core/tests/test_smoke_supervisao_campo.py:549`.

O PRINCÍPIO confirma os dois primeiros bloqueios ao mencionar “a regressao criada pela volta, o bug provado no caminho da fatia”. `CLAUDE.md:166–171`.

## 4. Menor desenho

A proposta precisa contemplar também o botão da praça. Ele recolhe vários postos, cuja composição pode mudar sem mudar o nome da praça. `app/templates/core/partials/_supervisores_script.html:132`, `:461–463`.

Proponho:

- Retirar a guarda indiscriminada da linha 459.
- Guardar a identidade do último botão coletivo acionado. Para Vincular N, o próprio lote. Para praça, o quadro e o identificador da praça.
- Recusar `detail > 1` quando repetir esse mesmo botão coletivo. Os cliques em postos individuais e em praças distintas seguem normalmente.
- Na escuta de teclado existente, cancelar `Enter` com `repeat` sobre os três tipos de botão de gravação.

Locais de alteração: `app/templates/core/partials/_supervisores_script.html:12`, `:457–463`, `:758`.

Estimativa de sete adições, substituindo a linha de guarda já contabilizada. **41 de 45 linhas de produto**. Medição do desenho implementado [nao verificado].

### Prova dentro das 120 linhas

- Parametrizar a prova existente para executar tanto o sucesso quanto a recusa concorrente. Na recusa, manter o foco, emitir Enter repetido pelo adaptador Chromium e exigir ausência de novo POST. Soltar e apertar novamente deve gravar. `app/core/tests/test_smoke_supervisao_campo.py:549–563`, `:135–159`.
- Na prova dos três postos enfileirados, usar contagens de clique consecutivas, preservando a quarta ativação duplicada e a conferência dos três pedidos. `app/core/tests/test_smoke_supervisao_campo.py:1518–1525`.

Há oito linhas aproveitáveis mediante junções, preservando as afirmações:

| Arquivo e linhas | Economia |
|---|---:|
| `test_smoke_supervisao_campo.py:536–537`, `:539–540` | 2 |
| `test_smoke_supervisao_campo.py:545–546`, `:547–548` | 2 |
| `test_smoke_supervisao_campo.py:554–555` | 1 |
| `test_supervisao_campo.py:828–829`, `:837–838`, `:850–851` — reunir as verificações em comparações de resultados | 3 |

Arquivos em `app/core/tests/`. Saldo projetado de **120 de 120**. RED, prova nova e contagem efetiva [nao verificado].

## 5. Decisão

**CONTINUAR**, com essa volta curta. Reduzir retirando toda a guarda deixaria aberto o segundo Vincular demonstrado na primeira leitura. `app/core/tests/test_smoke_supervisao_campo.py:549–559`.

DECIDIDO PELA LEI `CLAUDE.md:166–171` e `:277–281` | contestável.

Os quatro anexos pedidos por `cat` foram consultados pelo texto fornecido. A existência dos arquivos na cópia e a execução independente das provas estão [nao verificado]. Permanecem registrados os dois mutantes sobreviventes, g2 e n3, conforme o dado fornecido.

PERGUNTAS DE LEI: 0

## 31/12 07:16 · sessao a6e5804c715a · O280 · leitura · origem=Code

RESUMO: achado | proximo: fechar a prova da 3 e da 4, acertar o trabalho da entrada diurna e abrir a fatia 5 com teto estimado de 175/180 produto e 194/200 teste | onde: app/ponto/calculador/pausa_janela.py:112-118

# O280 — Dossiê da fatia 5

**Cópia:** 9468c4fed54be46851d4104917f0ebfe9e6a2b7c, conforme identificação recebida. Os anexos foram lidos pelo texto fornecido. A cópia não contém os arquivos de anexo nem metadados Git que permitam certificar o hash. [nao verificado]

**Limite da obra:** cálculo independente da pontualidade no caminho novo, exercitado pela bateria e pelo DIFF. A autorização está no aval V3-SEGUNDO-BLOCO-3112-0705, combinado com o item 5 do V3-PRIMEIRO-BLOCO-2912-2135. `x_1_aval.txt:5-9`, `x_4_primeiro_bloco.txt:9`, `app/ponto/management/commands/diff_calculador.py:64-86`.

Para encurtar as referências neste dossiê:

- `C/` = `app/ponto/calculador/`
- `M` = `app/ponto/motor_calculo_v2.py`
- `T/` = `app/ponto/tests/`
- `S/` = `app/ponto/services/`
- `L` = `app/docs/LEIS.md`
- `CT` = `app/docs/CORTES.md`
- `P` = `app/docs/PROMPTS.md`
- `BL` = `app/docs/BACKLOG.md`
- `B` = `app/ponto/tests/test_o280_bateria_da_lei.py`

## A. Regras que a fatia fecha

A referência é a lei aplicada aos fatos. A prova do v2 serve para verificar a conservação do caminho que paga. `CLAUDE.md:39-60`, `L:138`. [nao verificado]

### A.1. Regras do mapa

| Nº | Regra e lastro | Motor novo hoje | Entrega da fatia 5 |
|---:|---|---|---|
| 26 | Art. 58 §1 da CLT, tolerância por marcação conforme cadastro. `P:3636` | Empresta a função do v2, com limite de 10 minutos. `C/regras.py:113-116`, `M:2431-2435` | Ler a tolerância vigente do Sindicato. |
| 27 | L-084, duas pontas a mais de 180 minutos recusam o cadastro. `L:118` | Empresta a decisão do v2. `C/regras.py:114,289` | Receber a decisão sobre o dia inteiro e identificar Cadastro x Realidade. |
| 28 | L-085, marcos pertencem à jornada. `L:119` | Ancora pelo dia publicado pelo motor antigo. `C/alimentacao.py:327-337` | Usar diretamente o dia julgado pela fatia 2. |
| 29 | O73/O271, a ida e a volta da pausa comum não são pontas externas do turno. `BL:1579,1776` | Usa proximidade, ocupação de marco e carimbo financeiro herdado. `C/regras.py:274-293` | Usar os papéis julgados, com as pontas próprias de cada período quando a jornada é efetivamente partida. |
| 30 | L-084 e T8, entrada distante sem marco de intervalo tem tratamento específico. `BL:1471-1472` | Retira o marco previsto de entrada. `C/regras.py:278-283` | Conservar a decisão de marco e declarar a causa da impossibilidade de julgar. |
| 31 | L-093, atraso e antecipada limitados ao tempo faltante, com proporção conservada. `L:113`, `P:14` | Empresta o método do v2. `C/regras.py:116,300-304` | Aplicar a conta sobre trabalho real e previsto próprios. |
| 32 | TETO-PAUSA-BATIDA, retirar do previsto a duração cadastrada da pausa elegível que já saiu do trabalhado. `CT:1218-1223` | Recebe a dedução carimbada no período antigo. `C/alimentacao.py:341-346` | Calcular a elegibilidade a partir dos fatos e cadastro das fatias 3 e 4. |
| 33 | Teto temporal, turno aberto e par relâmpago não se julgam por pontualidade. `L:102,122` | A guarda vem do teto importado. `C/regras.py:297-302`, `M:1282-1345` | Propagar o aberto e o par relâmpago julgados, conservando o trabalho fechado. |
| 34 | O304, cópia do mesmo par só conta uma vez. `BL:1813` | A alimentação antiga emite uma tupla por período, inclusive cópias. `C/alimentacao.py:295-347` | Eliminar a cópia antes de calcular trabalho, desvios, tolerância e créditos. |
| 41 | Crédito parcial abate atraso no próprio dia. `S/credito_parcial.py:1-10,86-97` | O cálculo da pontualidade deixa o crédito sem período à lavratura. `C/regras.py:203-208` | Entregar atraso bruto julgado, crédito utilizado e atraso líquido. |
| 63 | O316 item 4, par de zero ou um minuto é marca sobrando. `BL:1825` | A fatia 2 já chama a autoridade de formação. `C/dia_e_pares.py:53-68` | Completar a prova de ponta a ponta, inclusive a ausência de desconto indevido. |
| 64 | Art. 58 §1 e Súmula 366, tolerância diária conforme cadastro. `P:3636`, `B:3435-3443` | O teto diário antigo está declarado, sem leitor financeiro. `T/test_f0_conformidade.py:163-213` | Somar as variações das marcações julgadas do dia e aplicar o limite diário cadastrado. |

As regras 38, 39 e 40 fornecem condições para o abono e a justificativa. A fatia 5 consome somente fatos aprovados e seus efeitos sobre as pontas. A lavratura completa do abono fica na fatia 10. `S/dia_pago.py:386-421`, `CT:890`, `x_2_mapa.md:266-415`.

As regras 47 e 48 fornecem a régua vigente ao cálculo da tolerância. [confere na 4] `C/cadastro.py:40-54,86-91`.

### A.2. Os seis lugares do contrato

| Lugar | Origem atual | Resposta no motor novo |
|---|---|---|
| 304.1 | Consulta de marcos pela data da entrada efetiva. `M:2478` | Marcos do cadastro do dia julgado. `C/cadastro.py:48-74` [confere na 4] |
| 304.2 | Entrada prevista construída pela data civil. `M:2518` | Marco absoluto encadeado no dia da jornada. `app/escala/utils.py:331-354` |
| 304.3 | Volta do intervalo consultada pela data civil. `M:2543` | Papel da marca e ocupação do marco daquela jornada. `app/escala/utils.py:400-441` |
| 304.4 | Escolha da véspera pela hora da entrada. `M:2623` | Dia já atribuído pelo juiz. `C/dia_e_pares.py:37-43` |
| 304.5 | Escolha da data civil da entrada. `M:2625` | Mesmo dia julgado, com encadeamento dos marcos. `app/escala/utils.py:331-354` |
| 305 | Saída prevista ancorada pela data civil da entrada. `M:2635-2637` | Fim previsto da jornada, inclusive quando a hora final coincide com a inicial em plantão de 24 h. `app/escala/servico_jornada.py:104-111` |

### A.3. Tolerância e vigência

Os dois campos são:

- `Sindicato.tolerancia_marcacao_min`. `app/core/models.py:62-63`.
- `Sindicato.tolerancia_dia_min`. `app/core/models.py:64-65`.

**O caminho de leitura está praticamente pronto na fatia 4.**

1. Eleger o vínculo do dia pela célula e pela vigência. `C/cadastro.py:34-40`.
2. Ler a praça do posto desse vínculo. `app/core/regua_cct.py:391-402`.
3. Resolver a aplicação de convenção da empresa, praça e vigência da data, com a precedência já estabelecida. `app/core/regua_cct.py:240-249,276-294`.
4. Receber os dois campos em `CadastroDia.parametros`. `C/cadastro.py:51-54,91`. [confere na 4]

Empresa CLT, empresa sem regime declarado ou CCT sem aplicação aplicável recebe a régua legal. Empate de convenções também recebe o piso legal e a causa cadastral. `app/core/regua_cct.py:419-440`, `C/cadastro.py:69-70`. [confere na 4]

O valor ausente ou vazio usa `REGUA_LEGAL`, cujos valores são 5 e 10. A normalização precisa ocorrer no caminho novo, pois a leitura atual com `getattr` preserva um eventual zero ou `None` no objeto. `app/core/regua_cct.py:51-52,441`, `P:3636`.

O corte de 07/12 substitui o teto de 20 minutos do O316. Um valor maior expressamente cadastrado e válido segue a convenção aplicável. `P:3636`, `BL:1825`, `app/core/models.py:62-65,84-87`.

### A.4. O73 — quem produz o valor emprestado

O produtor é `MotorBase.calcular_mes`. Agrupa os períodos normais por dia, ordena as entradas e, quando o cadastro não declara marcos internos, conserva o atraso do primeiro período e a antecipada do último. `M:3129-3184`.

O teto grava o resultado financeiro final em `_pontas_parcial`. A alimentação transporta esse par de valores, inclusive os abatimentos já realizados. O calculador reconhece o caso O73 e utiliza esses valores prontos. `M:1437-1440`, `C/alimentacao.py:338-346`, `C/regras.py:234-236,289-302`.

A pergunta é **qual batida responde pela entrada do trabalho e qual responde pela saída**. O corte O73 responde pelas pontas externas quando o meio é pausa sem horário declarado. O turno partido tem marcos próprios para seus dois períodos. `BL:1579`, `M:3138-3141,3476-3549`.

O caminho novo tem os blocos, pares, abertos, marcas e dia julgado. A pontualidade deverá receber essa geometria, usar a ocupação dos marcos e calcular o desconto desde o começo. `C/dia_e_pares.py:14,37-69`, `app/escala/utils.py:617-659`.

### A.5. Créditos e ordem da conta

| Fonte existente | O que representa | Uso na pontualidade |
|---|---|---|
| Ausência integral aprovada | Dia explicado por ausência que abona. `app/ponto/turnos.py:2946-2963` | Zera o desconto do dia. |
| Parcial com período | `Ausencia.hora_ini/hora_fim`, além da situação aprovada. `app/ponto/models.py:765-781,819-830` | Abate a ponta efetivamente coberta, pela união dos períodos. `P:3031` |
| Parcial sem período | Minutos declarados em ausência parcial paga. `S/credito_parcial.py:14-50` | Abate exclusivamente o atraso restante do próprio dia. `S/credito_parcial.py:86-97` |
| Ata | Papéis das batidas, períodos e confirmação de fatos. `C/dia_e_pares.py:34-37`, `C/pausa_janela.py:34-41` | Alimenta a geometria e o trabalho comprovado. [confere na 3] |
| HE autorizada | Decisão vigente por dia, com distinção entre recusa, silêncio e consulta indisponível. `C/dia_e_pares.py:85-99` | Alimenta a janela e a base efetiva. Os minutos trabalhados participam uma vez do teto. [confere na 3] |
| Compensação pelo próprio trabalho | Tempo efetivamente trabalhado que reduz o déficit diário. `L:113`, `P:14` | Disso resulta o teto da L-093. |
| Compensação convencional | Campos de acordo e janela semanal/mensal no Sindicato. `app/core/models.py:68-72` | Estão declarados sem implementação de compensação. `app/core/regua_cct.py:83-84` |

A ordem da conta é:

1. Definir dia, previsto, papéis, fechamento dos pares e ausência integral. `L:75,119,121-122`.
2. Eliminar cópias e apurar as pontas que podem ser julgadas. `BL:1579,1813`.
3. Aplicar L-084 e tolerância por marcação e dia. `L:118`, `P:3636`.
4. Abater das pontas a união da cobertura dos abonos parciais com período. `P:3031`, `M:486-510`.
5. Limitar o resultado pelo teto da L-093, considerando a dedução específica da pausa por duração. `L:113`, `CT:1221`.
6. Abater o crédito sem período do atraso residual. `S/credito_parcial.py:86-97`, `S/dia_pago.py:278-285`.

Uma parcial com período fica excluída do crédito solto. A sobreposição de dois períodos de abono cobre cada minuto uma vez. `S/credito_parcial.py:34-69`, `M:486-510`.

A parcial da madrugada deve ser lida pelos instantes da sua data civil e aplicada à jornada que o juiz publicou. O corte já respondeu essa questão. `P:3074`, `BL:1358`. [nao verificado]

### A.6. Achado da fatia 3 que precede a soma

O caso 08 da bateria contém atualmente:

- Marco 08:00–17:00.
- Trabalho apresentado de 540 minutos.
- Base de 520 minutos.
- Entrada bloqueada de 20 minutos.

`B:6634`, `C/pausa_janela.py:112-118`. [confere na 3]

Pela L-097, o trabalho do turno previsto que não cruza a meia-noite começa no marco aplicável da janela. O resultado desse caso deve ser **520 minutos de trabalho**, com 20 minutos fora da entrada registrados separadamente. `L:117`.

Há uma distinção indispensável para a fatia 5. O teto da L-093 usa o **trabalho real anterior à janela**, por força do corte de 01/10. Nesse exemplo, são 540 minutos para o teto. `P:14`, `CT:1015`.

A correção fica no produtor `pausa_e_janela_dos_julgados`, nos segmentos e minutos publicados em `C/pausa_janela.py:112-138`. É preciso conferir também a distribuição da pausa sem instante, para conservar as somas.

Cabe no orçamento estimado da fatia 5. Preferencialmente, a fatia 3 entrega essa correção antes da sua prova final. Se a receber ainda aberta, a primeira alteração da fatia 5 será nesse produtor, antes da pontualidade. [confere na 3] [nao verificado]

---

## B. Casos escritos pela regra

São casos sintéticos. Os resultados abaixo são contas de papel, ainda sem execução. [nao verificado]

**Cadastro comum N**, salvo indicação diferente:

- Dia D = 15/12/2026.
- Escala 5x2, trabalho declarado das 08:00 às 17:00, pausa das 12:00 às 13:00.
- Previsto líquido de 480 minutos.
- Vínculo vigente de 01/12/2026 a 31/01/2027.
- Empresa CLT, sem Sindicato aplicável, tolerância 5/10.
- Janela de HE ativa, sem autorização, ausência ou crédito.

A fonte do previsto e dos marcos é o cadastro da jornada. `L:75,119`, `C/cadastro.py:72-86`. [confere na 4]

Nas contas, **A** é atraso, **S** é saída antecipada e **R** é trabalho real para o teto.

### B01 — Cinco minutos

Cadastro N. Batidas D: 08:05, 12:00, 13:00, 17:00.

- R = 235 + 240 = 475.
- A bruto = 5.
- 5 está dentro da tolerância.
- **A = 0, S = 0.**

`P:3636`, `B:3438-3443`.

### B02 — Seis minutos

Cadastro N. Batidas D: 08:06, 12:00, 13:00, 17:00.

- R = 234 + 240 = 474.
- A bruto = 6.
- Teto = 480 − 474 = 6.
- **A = 6, S = 0.**

`P:3636`, `L:113`.

### B03 — Dez minutos no dia

Cadastro N. Batidas D: 08:05, 12:00, 13:00, 16:55.

- R = 235 + 235 = 470.
- Variações = 5 + 5 = 10.
- As duas condições da tolerância são atendidas.
- **A = 0, S = 0.**

`P:3636`, `B:3438-3443`.

### B04 — Onze minutos no turno partido

Cadastro D: escala partida 5x2, marcos 08:00–12:00 e 15:00–19:00, vão declarado de 180 minutos, previsto 480. Sindicato e vínculo do cadastro comum.

Batidas D: 08:03, 11:57, 15:03, 18:58.

- R = 234 + 235 = 469.
- Variações = 3 + 3 + 3 + 2 = 11.
- Cada marcação está dentro de 5. O dia ultrapassa 10.
- Teto = 480 − 469 = 11.
- **A = 6, S = 5.**

`P:3636`, `B:3438-3443`, `app/escala/servico_jornada.py:130-156`, `M:3476-3549`.

### B05 — Virada do mês e 05:00 exatas

Escala noturna 22:00–05:00, pausa 01:00–02:00, previsto 360, vínculo e Sindicato do cadastro comum.

Batidas: 31/12/2026 22:06, 01/01/2027 01:00, 02:00, 05:00.

- Jornada = 31/12/2026.
- R = 174 + 180 = 354.
- A = 6.
- Teto = 360 − 354 = 6.
- Saída exatamente no marco.
- **A = 6, S = 0 no dia 31/12.**

`L:113,119`, `P:3636`.

### B06 — Mudança de vínculo dentro do mês

Empresa CCT. Escala 08:00–12:00, previsto 240, sem pausa.

- Vínculo V1 de 01/12 a 15/12, sem convenção aplicável, tolerância 5/10.
- Vínculo V2 a partir de 16/12, outra praça, convenção aplicável com tolerância expressa 8/12.

Batidas 15/12 e 16/12: 08:06, 12:00 em cada dia.

- R = 234 em cada dia.
- 15/12: 6 excede 5. **A = 6.**
- 16/12: 6 está dentro de 8. **A = 0.**
- S = 0 nos dois dias.

`app/core/models.py:62-65`, `app/core/regua_cct.py:276-294,391-441`, `L:155`. [confere na 4]

### B07 — Cópia do par e teto que mascara defeito

Cadastro N. Batidas D: 08:09, 12:00, 13:30, 17:00. O mesmo par 08:09–12:00 chega duas vezes pela alimentação.

- R = 231 + 210 = 441.
- A bruto de uma única entrada = 9.
- Teto = 480 − 441 = 39.
- **A = 9, S = 0.**

Uma implementação que some a cópia gera 18 de atraso, ainda abaixo do teto de 39. O caso distingue a eliminação da cópia do simples exercício do teto. `BL:1813`, `L:113`.

### B08 — Um minuto, relâmpago e sua fronteira

Escala 08:00–12:00, previsto 240, sem pausa, Sindicato e vínculo comuns. Três variações da mesma fronteira:

- D, 08:00–08:01: não forma par, **R = 0**, pendência de marca sobrando.
- D, 08:00–08:06: R = 6, **pontualidade não julgada**.
- D, 08:00–08:07: R = 7, teto = 233, **A = 0, S = 233**.

`BL:1825`, `app/ponto/turnos.py:111-138`, `app/ponto/management/commands/detectar_par_relampago.py:13-15`, `T/test_par_relampago_nao_se_julga.py:46-96`, `L:113`.

### B09 — Três parciais e crédito solto

Cadastro N. Batidas D: 08:25, 12:00, 13:00, 16:20.

Parciais aprovadas:

- 08:00–08:15.
- 16:20–16:40.
- 16:30–16:50.
- Mais 8 minutos de parcial sem período.

Conta:

- R = 215 + 200 = 415.
- Pontas brutas = A25 e S40.
- Cobertura de entrada = 15. Restam 10.
- União da cobertura de saída = 30. Restam 10.
- Teto = 480 − 415 = 65.
- Crédito solto utilizado = 8, exclusivamente sobre o atraso.
- **A = 2, S = 10.**

`P:3031`, `S/credito_parcial.py:34-69,86-97`, `L:113`.

### B10 — Cauda trabalhada e HE autorizada

Cadastro N. Batidas D: 08:20, 12:00, 13:00, 17:20.

- R = 220 + 260 = 480.
- A bruto = 20.
- Teto = 480 − 480 = 0.
- **A = 0, S = 0.**

Sem autorização, a base da janela é 460 e há 20 minutos de cauda fora dela. Com autorização, a base é 480. O trabalho real para a pontualidade é 480 nas duas condições. `L:117`, `P:14`.

### B11 — Entrada antecipada diurna: caso contra a cura ingênua

Cadastro N. Batidas D: 07:40, 12:00, 13:00, 16:25. Os 20 minutos antes do marco estão bloqueados pela janela.

- Trabalho da rubrica = 240 + 205 = 445.
- Entrada fora da janela = 20.
- R para a L-093 = 445 + 20 = 465.
- S bruto = 35.
- Teto = 480 − 465 = 15.
- **A = 0, S = 15.**

Somar novamente os 20 minutos a R produziria 485 e apagaria indevidamente o desconto. Usar somente a base produziria desconto de 35. `L:113,117`, `P:14`, `CT:1015`.

### B12 — Dia com dúvida e turno aberto

Cadastro N. Batidas D: 08:00, 12:00, 13:00. Sem saída final.

- Trabalho fechado comprovado = 240.
- A última entrada permanece aberta.
- **Pontualidade pendente, sem desconto julgado.**

`L:102,122`, `C/dia_e_pares.py:58-68`.

### B13 — Duas pontas distantes

Cadastro N. Batidas D: 12:00, 16:00, 17:00, 21:00. Pausa factual de 60 minutos reconhecida.

- Distância da entrada = 240.
- Distância da saída = 240.
- R = 240 + 240 = 480.
- **A = 0, S = 0, com causa Cadastro x Realidade.**

`L:118`. A existência da causa é parte da resposta esperada, mesmo com teto zero.

### B14 — Pausa por duração que altera o teto

Escala contínua 08:00–17:00, pausa por duração de 60 minutos, sem marcos internos. Grade fornece previsto bruto de 540, DNA com intervalo livre, jornada normal única fechada, pausa efetivamente descontada. Sindicato e vínculo comuns.

Batidas D: 08:10, 12:00, 12:30, 16:40.

- R = 230 + 250 = 480.
- Pontas brutas = A10 e S20.
- Previsto para o teto = 540 − 60 = 480.
- Teto = 480 − 480 = 0.
- **A = 0, S = 0.**

O mutante que esquecer a dedução cobrará 30. `CT:1218-1223`. [confere na 3] [confere na 4]

### B15 — Ausência integral com trabalho registrado

Cadastro N. Ausência de tipo abonador integral aprovada para D. Batidas D: 08:30, 12:00, 13:00, 17:00.

- R = 210 + 240 = 450.
- Pontualidade dispensada pela ausência integral.
- **A = 0, S = 0.**
- Trabalho conservado = 450. Parcela descobrindo o previsto = 30.

`app/ponto/turnos.py:2946-2958`, `P:1512`, `CT:890`.

### B16 — Crédito de outro dia e compensação convencional

Cadastro N, salvo empresa CCT com acordo de compensação declarado e tolerância 5/10.

Batidas D: 08:30, 12:00, 13:00, 17:00. Parcial sem período de 50 minutos aprovada para 16/12.

- R = 450.
- A = 30.
- Teto = 30.
- Crédito utilizado de outro dia = 0.
- **A = 30, S = 0.**

Se existir saldo autorizado de compensação de 20 minutos de outra jornada, seu uso como abatimento autônomo depende da pergunta I.1. A alternativa daria A = 10. `S/credito_parcial.py:86-97`, `app/core/regua_cct.py:83-84`. [nao verificado]

### B17 — Uma ponta distante

Escala contínua 08:00–18:00, pausa declarada 15:00–16:00, previsto 540. Sindicato e vínculo comuns.

Batidas D: 12:00, 15:00, 16:00, 18:00.

- R = 180 + 120 = 300.
- A bruto = 240, saída no horário.
- Teto = 540 − 300 = 240.
- **A = 240, S = 0.**
- Cadastro x Realidade pela L-084 = ausente.

`L:113,118`, `BL:1471-1472`.

### B18 — Dia sem pausa gozada

Cadastro N, com intervalo indenizável. Batidas D: 08:11, 17:00, jornada fechada.

- R = 529.
- A bruto = 11.
- Teto = max(0, 480 − 529) = 0.
- **A = 0, S = 0.**

A pausa devida permanece para a conta de intrajornada da fatia 6. `L:79-82,113`, `C/pausa_janela.py:80-82`. [confere na 3]

### B19 — Abono na madrugada de outra data civil

Escala 20:00–08:00, pausa prevista 04:00–05:00, indenizável, previsto 660. Vínculo de 01/12/2026 até 31/01/2027, tolerância 5/10.

Batidas 31/12/2026 20:00 e 01/01/2027 02:00. Parcial aprovada datada de 01/01, das 02:00 às 04:00.

- Jornada = 31/12/2026.
- R = 360.
- S bruto = 360.
- Parcial cobre 120.
- S restante = 240.
- Teto = 660 − 360 = 300.
- **A = 0, S = 240.**

`P:3031,3074`, `BL:1358`, `L:113,119`.

### B20 — O73 sem marcos internos de pausa

Escala contínua 08:00–17:00, pausa por duração cadastrada de 60 minutos, previsto bruto 540, pausa elegível para a dedução do teto

[truncado em 20000 de 39400 caracteres]

## 31/12 07:15 · sessao 079706bc714e · O280 · leitura · origem=Code

RESUMO: achado | proximo: responder as perguntas de lei e conferir a alimentação das fatias 3 e 4; estimativa integral de 154 linhas de produto e 192 de teste, acima do teto | onde: app/ponto/calculador/pausa_janela.py:49-77

# O280 — Dossiê da fatia 6

O principal impedimento é que a fatia 3 entrega pausas por bloco, mas escolhe o cadastro uma vez por dia. A fatia 4 também entrega um único vínculo e uma única convenção por pessoa e dia. Assim, falta a atribuição necessária para calcular dois blocos sujeitos a cadastros diferentes na mesma data. `app/ponto/calculador/pausa_janela.py:49-77`, `app/ponto/calculador/cadastro.py:40-48` [confere na 3] [confere na 4].

Os anexos foram lidos do texto fornecido, pois seus arquivos não existem na cópia. A identidade Git da cópia, a aprovação dos testes e os números atuais de produção permanecem [nao verificado]. [nao verificado]

## A. Regras que a fatia fecha

As abreviações abaixo identificam arquivos da cópia.

- **P** — `app/ponto/calculador/periodo.py`
- **R** — `app/ponto/calculador/regras.py`
- **PJ** — `app/ponto/calculador/pausa_janela.py`
- **CD** — `app/ponto/calculador/cadastro.py`
- **L** — `app/docs/LEIS.md`
- **PR** — `app/docs/PROMPTS.md`
- **Bateria** — `app/ponto/tests/test_o280_bateria_da_lei.py`

| Regra do mapa | Lei escrita | Motor novo na cópia | Entrega da fatia |
|---|---|---|---|
| **7. Recorte da pausa** | L-032 e DOIS-DAS-OITO, descontar somente o pedaço alcançado. L:82, PR:3990 | PJ:27-32,112-118 já separa a pausa integral da pausa dentro da base da HE. [confere na 3] | Consumir os dois recortes julgados. |
| **8. Pausa batida em jornada curta** | Art. 71, §2, e L-032. Bateria:3708-3730, L:82 | P:353-358 retira a pausa pelos segmentos. PJ:91-116 também fornece trabalho sem pausa reconhecida. [confere na 3] | Conservar o desconto independentemente da família de escala e do gatilho da indenização. |
| **9. Pré-assinalada** | L-031, L-032 e INTERVALO-RESPONDE-DESENHO. L:79-82, PR:4175,4201 | P:345-361 e R:884-894 ainda recebem indenização pronta. PJ:80-88 já prepara a pausa fixa. [confere na 3] | Fixa confirmada, não marcada, desconta e indeniza zero. Marcada sem batida conserva trabalho e indeniza o devido. |
| **10. Pausa devida** | Cadastro e piso do art. 71, ressalvada a cláusula própria da CCT. `app/docs/BACKLOG.md:1775`, PR:1221-1222, L:80,961 | P:196-210 e R:889-893 calculam o máximo. CD:76-86 já recebe o intervalo pelo leitor cadastral com data. [confere na 4] | Uma determinação do devido por jornada, usando o cadastro aplicável e a faixa legal correta. |
| **11. Duração que determina a pausa** | O270, art. 71, §§1 e 4. PR:1221-1222 | P:329-332 e R:891 impedem indenização quando a base líquida não supera 360 minutos. | Cumprir também a faixa acima de 240 até 360. Resolver as bases concorrentes explicitadas em I. |
| **12. Tolerância da supressão** | L-031, complemento de 21/12. Até 10 minutos, zero. Acima de 10, todo o suprimido. L:80, `app/docs/CORTES.md:1209` | P:332 e R:852,892 aplicam o limiar em corpos distintos. | Uma conta na porta nova, conservando segundos até depois da comparação. |
| **13. Devolução ao limite da HE** | BUG-HE-INTRA-DOBRADA manda devolver a pausa suprimida **indenizada** que o previsto líquido retirou. PR:215 | P:390-420 e R:898-902 já aplicam `previsto + min(indenizado, declarado)`. | Entregar essa devolução como resultado da conta única, para a fatia 8 consumir. |
| **35. Cadastro que não descreve o dia** | L-084 conserva o trabalho e acusa Cadastro x Realidade. L:118 | PJ:65-68,80 impede a pré-assinalação nesse cenário. [confere na 3] | Conservar o trabalho e a pendência. A ausência de confirmação precisa chegar explicitamente à indenização. |
| **46. Dia misto** | FOLGA-TRABALHADA-NAO-APAGA-RUBRICA garante intra na folga trabalhada. PR:299 | R:845-895 calcula a intra em ramos que podem apagar a parcela da folga. | Calcular as parcelas com seus respectivos cadastros e conservar a soma. |

### A.1. Decisões já escritas

- **DECIDIDO PELA LEI L-031 e O49:** a pausa de escala marcada como indenizável, ausente das batidas, permanece no trabalho e gera indenização. A opção de 19/12 foi revogada em 21/12, conforme o anexo x_5. O texto vigente encontra respaldo em L:79-80, PR:4175 e `app/docs/BACKLOG.md:1529`. O registro antigo em `app/docs/CORTES.md:1072` está desatualizado frente à revogação fornecida.

- **DECIDIDO PELA LEI O270:** até 240 minutos, piso zero. Acima de 240 até 360 inclusive, piso de 15. Acima de 360, piso de 60, observada a CCT aplicável. `app/escala/models.py:10-24`, PR:1221-1222.

- **DECIDIDO PELA LEI O270 e BLOCO-CONFERIDO-ITENS-1-2-4:** uma duração declarada de 60 minutos em jornada de seis horas continua valendo 60 enquanto o administrador não corrige o cadastro. O leitor `intervalo_cadastrado` determina o valor. PR:1222,3698.

- **DECIDIDO PELA LEI L-031:** a redução convencional para 30 minutos, mediante o ajuste exigido pela cláusula, produz devido de 30 minutos. A CCT PR000251/2026, cláusula 35, está registrada em L:80,961. A comprovação operacional desse ajuste permanece [nao verificado].

- **DECIDIDO PELA LEI L-131:** numa jornada dividida por vários intervalos reconhecidos, o déficit indenizado acompanha o período posterior ao último vão. L:154.

- **DECIDIDO PELA LEI INTERVALO-DUAS-LACUNAS:** na pausa declarada por duração, sem instante determinado, o desconto sai primeiro da base e do trecho diurno. `app/docs/CORTES.md:1069`.

### A.2. Precisão dos segundos

A soma dos segmentos usa `total_seconds()/60`. O limiar de dez minutos deve receber o valor integral dessa conta. `app/ponto/calculador/nucleo.py:123-136`, L:80.

| Pausa devida | Pausa gozada | Supressão | Indenização |
|---:|---:|---:|---:|
| 60 | 50min00s | 10 | 0 |
| 60 | 49min59s | 10min01s | 10min01s |

Arredondar 49min59s para 50 antes de aplicar a tolerância apaga toda a indenização da segunda linha. L:80.

Há também uma fronteira na escolha do piso. O v2 converte a duração bruta sem previsto para inteiro, enquanto a tabela do art. 71 aceita minutos fracionários. Uma duração de 360min01s pode, assim, cair indevidamente na faixa de 360. `app/ponto/motor_calculo_v2.py:2188`, `app/escala/models.py:17-24`.

## B. Os casos pela regra

Todos os casos abaixo são sintéticos. Os minutos esperados são contas de papel. A execução permanece [nao verificado].

**Cadastro comum**, salvo alteração expressa em cada caso

- Data 14/12/2026, horário local, vínculo de 01/12/2026 sem data final, posto A.
- Empresa CLT, sem CCT aplicável, sindicato com tolerâncias de 5 por marcação e 10 por dia.
- Comercial 5x2, marcos 08:00–17:00, pausa fixa 12:00–13:00, previsto 480, intervalo descontado no previsto 60, marca de indenizável desligada.
- Célula e ata confirmadas, dia de trabalho, HE autorizada quando necessária.

Esse cadastro de referência segue as fontes de `app/escala/models.py:10-24,159-166`, `app/core/models.py:62-67` e `app/docs/PROMPTS.md:3636`.

Nas contas, **T** é trabalho, **G** é pausa gozada ou pré-assinalada descontada, **D** é pausa devida, **S** é supressão e **I** é indenização. A devolução ao limite da HE é `min(I, pausa já descontada no previsto)`. PR:215, L:80, `app/escala/utils.py:2395-2427`.

### B01 — Quatro horas exatas

Cadastro comum, alterado para marcos 08:00–12:00, sem pausa declarada, previsto 240.

Batidas de 14/12: E 08:00, S 12:00.

- T = 240.
- D = 0.
- I = 0.

`app/escala/models.py:17-24`, PR:1221-1222.

### B02 — Seis horas exatas, sem pausa declarada

Cadastro comum, marcos 08:00–14:00, previsto 360, modo fixo sem intervalo declarado, marca indenizável ligada.

Batidas de 14/12: E 08:00, S 14:00.

- T = 360.
- D = 15.
- G = 0.
- S = 15.
- I = 15.

Este caso derruba tanto o portão antigo de seis horas quanto a leitura indiscriminada do valor padrão de 60. PR:1221-1222, `app/ponto/juiz_batida.py:136-164`, Bateria:3732-3777.

### B03 — Seis horas com duração expressamente cadastrada de 60

Cadastro B02, alterado para intervalo por duração de 60, indenizável.

Batidas de 14/12: E 08:00, S 14:00.

- T = 360.
- D = máximo de 60 cadastrado e 15 de piso = 60.
- G = 0.
- I = 60.
- O cadastro de 60 minutos segue para confirmação.

PR:1222,3698, `app/docs/BACKLOG.md:1775`.

### B04 — Duração real acima de seis horas por um segundo

Cadastro B01, previsto 240, HE expressamente autorizada, marca indenizável ligada.

Batidas de 14/12: E 08:00:00, S 14:00:01.

- T = 360min01s.
- Pela duração efetiva autorizada, D = 60 e I = 60.
- Pelo previsto de 240 minutos, D = 0 e I = 0.

A tabela legal está decidida. A escolha da base neste cenário vai à pergunta I.3. `app/escala/models.py:17-24`, PR:1222, P:199-203.

### B05 — Pré-assinalada fixa parcialmente alcançada

Cadastro comum, alterado para marcos 10:00–20:00, pausa 18:00–19:00, previsto 540, ata confirmando as pontas efetivamente trabalhadas.

Batidas de 14/12: E 10:00, S 18:20.

- Envelope = 500.
- Pausa alcançada = 20.
- T = 500 − 20 = 480.
- I = 0 pela pré-assinalação elegível.

PR:3990,4201. Há caso correspondente da alimentação da fatia 3 na Bateria:6636-6640. [confere na 3].

### B06 — Fixa marcada como indenizável, sem batida

Cadastro comum, marca indenizável ligada.

Batidas de 14/12: E 08:00, S 17:00.

- T = 540.
- G = 0.
- D = 60.
- I = 60.
- Limite da HE = 480 + 60 = 540.
- Excedente = 0.

L:79-80, PR:215, anexo x_5.

### B07 — Pausa batida de 20 minutos

Cadastro comum, marca indenizável desligada.

Batidas de 14/12: E 08:00, S 12:00, E 12:20, S 17:00.

- T = 540 − 20 = 520.
- D = 60.
- S = 60 − 20 = 40.
- I = 40.
- Limite da HE = 480 + 40 = 520.

A flag não impede a indenização da pausa efetivamente batida a menor. L:80, PR:215.

### B08 — Duas pausas, cinco minutos suprimidos em cada uma

Cadastro comum, duas pausas fixas de 11:00–11:30 e 14:00–14:30, previsto 480.

Batidas de 14/12: E 08:00, S 11:00, E 11:25, S 14:00, E 14:25, S 17:00.

- G = 25 + 25 = 50.
- T = 540 − 50 = 490.
- S = 5 + 5 = 10.
- I = 0.
- Devolução ao limite da HE = 0. Excedente aritmético antes da tolerância da HE = 10.

L:80,154, `app/docs/CORTES.md:1209`, PR:215.

### B09 — Duas pausas, cinco e seis minutos suprimidos

Cadastro B08.

Batidas de 14/12: E 08:00, S 11:00, E 11:25, S 14:00, E 14:24, S 17:00.

- G = 25 + 24 = 49.
- T = 491.
- S = 5 + 6 = 11.
- I = 11, atribuída ao período posterior ao último intervalo.
- Limite da HE = 480 + 11 = 491.

Este caso quebra uma conta que tolera cada intervalo isoladamente. L:80,154.

### B10 — Um segundo acima da tolerância

Cadastro comum.

Batidas de 14/12: E 08:00:00, S 12:00:00, E 12:49:59, S 17:00:00.

- G = 49min59s.
- T = 490min01s.
- S = 10min01s.
- I = 10min01s, ou 10,016666… minutos.

L:80, `app/ponto/calculador/nucleo.py:123-136`.

### B11 — 12x36 trabalhado somente em parte

Cadastro comum, alterado para 12x36, marcos 07:00–19:00, pausa 12:00–13:00, previsto 660.

Batidas de 14/12: E 09:30, S 12:00, E 13:00, S 15:00.

- Envelope = 330.
- G = 60.
- T = 270.
- I = 0.

A pausa deve sair mesmo nessa duração curta. L:82, Bateria:3708-3730.

### B12 — 12x36, bruto maior que seis horas e líquido de seis horas

Cadastro de 12x36, marcos normais 07:00–19:00, escala sem pausa expressamente declarada, indenizável, dia julgado como folga trabalhada. Previsto zero.

Batidas de 14/12: E 07:00, S 10:00, E 10:30, S 13:30.

- Bruto = 390.
- G = 30.
- T = 360.
- Pelo bruto, D = 60, S = 30, I = 30.
- Pelo líquido, D = 15, S = 0, I = 0.

Pergunta I.2. L:79-80,85,964, PR:299, P:199-203.

### B13 — Dia misto, normal pré-assinalado e folga trabalhada

Cadastro normal 6x1, marcos 07:00–14:00, pausa 11:00–12:00, previsto 360, não indenizável. Segundo bloco julgado como folga trabalhada, sem pré-assinalação.

Batidas de 14/12: E 07:00, S 14:00; E 15:00, S 22:00.

- Normal: T = 420 − 60 = 360, I = 0.
- Folga: T = 420, D = 60, G = 0, I = 60.
- T total = 780.
- I total = 60.

O vão de 14:00–15:00 separa os blocos julgados. PR:299, `app/ponto/tests/test_v3_intra_dia_misto.py:3-7,50-79`.

### B14 — Dia misto com dois postos e duas convenções

Cadastro hipotético por bloco. Empresa CCT, posto A com convenção vigente de intervalo de 60 e posto B com PR000251/2026, ajuste de 30 minutos válido na data. Marcos do primeiro bloco 07:00–14:00, pausa 10:00–11:00. Segundo bloco 15:00–22:00, pausa 18:00–18:30. Ambos em 14/12, atribuição de vínculo confirmada por bloco como premissa do teste. [nao verificado]

Batidas de 14/12: E 07:00, S 10:00, E 10:55, S 14:00; E 15:00, S 18:00, E 18:24, S 22:00.

- Bloco A: T = 420 − 55 = 365, S = 60 − 55 = 5.
- Bloco B: T = 420 − 24 = 396, S = 30 − 24 = 6.
- T total = 761.
- S total = 11.
- Pela tolerância diária conjunta, I = 11. Pela tolerância separada por jornada, I = 0.

Caso de lei I.4–I.6. A possibilidade de entregar essa atribuição pelos cadastros da cópia permanece [nao verificado]. L:80,961, CD:40-48,91.

### B15 — Dois blocos de cinco horas

Cadastro comercial, dois blocos distintos já julgados, com marcos 07:00–12:00 e 14:00–19:00, sem pausa declarada, indenizáveis. Posto A e posto B, com piso legal aplicável.

Batidas de 14/12: E 07:00, S 12:00; E 14:00, S 19:00.

- T = 300 + 300 = 600.
- Pela duração de cada jornada, D = 15 + 15 = 30, I = 30.
- Pela soma diária, D = 60, I = 60.

O vão de duas horas entre jornadas independentes não constitui gozo de intrajornada pelo próprio fato de existir. Bateria:3865-3882. A escolha do piso agregado é a pergunta I.1.

### B16 — Pausa por duração, virada do ano e 05:00 exatas

Cadastro 6x1, marcos 21:00–05:00, pausa de 60 por duração, não indenizável, ata confirmada, corte da competência no dia 21.

Batidas: 31/12/2026 E 21:00; 01/01/2027 S 05:00.

- Envelope = 480.
- Desconto por duração = 60.
- T = 420.
- I = 0.
- Dia da jornada = 31/12/2026, competência 01/2027.
- Todo o desconto pertence à mesma jornada. Nenhum minuto nasce novamente às 05:00.

L:77,82,119, `app/docs/CORTES.md:1069`, `app/ponto/janelas.py:22-46`. A valorização noturna pertence à fatia 7.

### B17 — Mudança de vínculo no meio do mês

Vínculo A vigente até 14/12/2026, escala 22:00–02:00, sem pausa. Vínculo B vigente a partir de 15/12/2026, outro posto, escala 06:00–11:00, sem pausa declarada, indenizável. Empresa CLT.

Batidas: 14/12 E 22:00; 15/12 S 02:00, E 06:00, S 11:00.

- Dia 14: T = 240, D = 0, I = 0.
- Dia 15: T = 300, D = 15, I = 15.
- Descanso entre jornadas = 240 minutos, sujeito ao alerta de interjornada existente.

L:72,119,155, PR:1221. A fatia 4 possui teste de troca nessa família. `app/ponto/tests/test_v3_cadastro_por_dia.py:29` [confere na 4].

### B18 — Cadastro que não descreve o dia

Cadastro comum, alterado para marcos 14:40–23:00, pausa fixa 18:00–19:00, previsto 440, não indenizável.

Batidas de 14/12: E 10:01, S 18:21.

- Distância das duas pontas superior a três horas.
- T = 500.
- Desconto de pausa presumida = 0.
- I = 0 pela ausência de pausa batida e pela classificação não indenizável.
- Pendência Cadastro x Realidade.

L:79,118, `app/ponto/tests/test_v3_pausa_l084.py:124-148`.

### B19 — Par de intervalo abaixo do piso

Cadastro comum, marca indenizável ligada. O juiz reconhece a continuidade do turno, mas classifica as marcas intermediárias abaixo do piso financeiro.

Batidas de 14/12: E 08:00, S 12:00, E 12:14:59, S 17:00.

- Pausa reconhecida financeiramente = 0.
- T = 540.
- D = 60.
- I = 60.
- Pendência de pausa abaixo do piso.

O juiz existente distingue a geometria do gozo financeiro de pelo menos 15 minutos. `app/ponto/turnos.py:493-563`, L:79-80, PJ:91-102 [confere na 3].

### B20 — A cura ingênua que apagaria HE verdadeira

Cadastro 12x36, marcos 07:00–19:00, sem pausa declarada, indenizável, previsto bruto de 720, HE autorizada.

Batidas de 14/12: E 07:00, S 20:00.

- T = 780.
- D = 60.
- I = 60.
- Pausa que o previsto descontou = 0.
- Limite = 720 + mínimo de 60 e 0 = 720.
- Excedente = 780 − 720 = 60.

Somar toda a indenização ao limite apagaria os 60 minutos de HE verdadeira. PR:215, `app/escala/utils.py:2395-2427`, `app/ponto/motor_calculo_v2.py:2153-2164`.

## C. Onde se mexe e quem mais lê

### C.1. Censo da porta exclusiva

Censo textual dos símbolos na cópia, incluindo referências por atributo, importações e testes. A execução dinâmica permanece [nao verificado]. [nao verificado]

| Símbolo | Escritor | Leitores encontrados |
|---|---|---|
| `DiaEPares` | `app/ponto/calculador/dia_e_pares.py:14,41` | Bateria:6620,6726 |
| `dia_e_pares_dos_juizes` | `app/ponto/calculador/dia_e_pares.py:16` | Mesmo arquivo:95, Bateria:83,6581,6595,6723, `test_v3_cadastro_por_dia.py:12,63` |
| `carga_dia_e_pares` | `app/ponto/calculador/dia_e_pares.py:71` | `diff_calculador.py:25,80`, Bateria:83,6576,6610 |
| `PausaJanela` | PJ:15-17,117-118,135-138 | `diff_calculador.py:82`, Bateria:6578,6612-6613,6730-6759 |
| `pausa_e_janela_dos_julgados` | PJ:44 | `dia_e_pares.py:10,99`, Bateria:6619,6728-6729 |
| `CadastroDia` | CD:15,91 | `diff_calculador.py:78-79`, `test_v3_cadastro_por_dia.py:64-128` |
| `cadastro_dos_dias` | CD:27 | `diff_calculador.py:26,77`, `test_v3_cadastro_por_dia.py:64,92,101,108,121,124,128` |
| `_dia_e_pares_v3` | `app/ponto/management/commands/diff_calculador.py:66` | Mesmo arquivo:85-86, pela opção da linha 64. |

Nos testes, `cadastro.cadastro_dos_dias` é uma chamada por atributo. Os quatro símbolos da alimentação exclusiva têm importação direta nas ocorrências acima. `app/ponto/tests/test_v3_cadastro_por_dia.py:11-12,64`, `app/ponto/management/commands/diff_calculador.py:25-26`.

Os outros usos encontrados do comando `diff_calculador` estão em `app/ponto/tests/test_instrumentos_dia_do_turno.py:89` e `app/ponto/tests/test_feriado_um_juiz_porta.py:350`, pela via anterior. Agendamento da porta nova em produção [nao verificado].

### C.2. Caminho da versão lateral

O fechamento chama `insumos_do_calculador` e `rubricas_por_dia`, que chega a `regras.do_dia` e grava `versao='oraculo'`. `app/ponto/services/fechamento.py:1525-1554`, `app/ponto/calculador/alimentacao.py:445,638-645`.

As funções antigas `periodo.intra_indenizada_do_dia`, `Regua.minimo_de_intervalo`, `periodo_do_dia`, `excesso_do_dia` e `regras.do_dia` conservam seus contratos até a troca. Os novos cálculos entram pela porta exclusiva autorizada no primeiro bloco. P:196-210,308-361,390-420, R:700-903, `app/docs/CORTES.md:3894` e anexo x_4.

Isso inclui os testes antigos de caracterização do dia misto, que ainda passam pela versão lateral e contêm gêmeos esperando zero. As provas da conta nova devem usar a nova porta. `app/ponto/tests/test_v3_intra_dia_misto.py:50-90`.

### C.3. Selos que leem código ou contam consultas

| Selo | O que guarda |
|---|---|
| `app/ponto/tests/test_s5b_porta_unica.py:33-74` | Exclusividade da porta, chamadas aos juízes, chamadas das cargas, retorno inicial do comando e conservação da porta lateral. |
| `app/ponto/tests/test_janela_he_regra.py:120-161` | Leitura da fonte e aplicação da autoridade da janela. |
| `app/ponto/tests/test_janela_he_saida.py:195-202` | Importação e uso da autoridade de saída efetiva. |
| `app/ponto/tests/test_dia_da_jornada_e_legivel.py:53-87` | Dia da jornada e distinção entre erro e ausência de períodos. |
| `app/ponto/tests/test_chamador_do_calculador_aplica_a_janela.py:64,125-175` | Chamadores que montam pares, inclusive aliases. |
| `app/core/tests/test_medida_turno_do_par.py:313-321` | Classificação dos leitores de períodos. |
| Bateria:6604-6613,6727 | Sete consultas da carga da fatia 3 e zero consultas na composição julgada. [confere na 3] |
| `app/ponto/tests/test_v3_cadastro_por_dia.py:121-128` | Seis consultas do lote de cadastro, independentemente da quantidade de pessoas e dias. [confere na 4] |
| `app/core/tests/test_contract_parametro_nao_mente.py:48-70,166-172` | Campos efetivos e ainda sem efeito na conta atual. |

O selo da porta única recolhe nomes de funções e atributos em AST, mas não resolve aliases de importação. A inclusão da fatia 6 deve cobrir também `from ... import intrajornada_dos_julgados as outra_coisa`. `app/ponto/tests/test_s5b_p

[truncado em 20000 de 37372 caracteres]

## 31/12 07:11 · sessao 72b319a49346 · - · - · origem=Ronald (tmux)

**Achados para o dossiê**

- A cópia já contém as duas correções aparentes aos bloqueios do laudo da fatia 3, em `pausa_janela.py:80,88-89`, com casos em `test_o280_bateria_da_lei.py:6642,6672-6675`. Aprovação [nao verificado] [confere na 3].
- A chegada antecipada diurna continua incorreta no caso 08, que espera 540 de trabalho e 520 de base. Pela L-097, são 520 de trabalho e 20 minutos fora da entrada, registrados como testemunha. A correção pertence ao produtor `pausa_janela.py:112-138`, antes da pontualidade. `LEIS.md:117`, `test_o280_bateria_da_lei.py:6634`.
- O caso discriminante é 08:00–17:00, pausa de 60 minutos, batidas 07:40, 12:00, 13:00, 16:45, HE antecipada sem autorização. Trabalho legal 465, previsto 480, antecipada 15. Somar a entrada bloqueada produziria 485 de trabalho e extinguiria indevidamente o desconto. `LEIS.md:113,117`.
- A dedução da pausa por duração exige conhecer sua modalidade cadastral e seu desconto efetivo. `PausaJanela.fonte` informa “batida”, perdendo a modalidade cadastral. `pausa_janela.py:74-76,100-118`, `CORTES.md:1221-1222`, `motor_calculo_v2.py:1164-1218` [confere na 3].
- A parcial registrada na madrugada D+1 precisa ser associada ao intervalo real da ponta pertencente a D. O defeito já consta em `BACKLOG.md:1358`. O carregador atual indexa pela data de lançamento em `credito_parcial.py:29-31,61-69`.
- O juiz da ocupação de marcos admite reaproveitamento, mas o adaptador de volta do intervalo conserva tolerância legada de dez minutos. `escala/regua_defesa.py:457-493`. Para duas pausas, a autoridade da ata já distingue seis marcos. `juiz_batida.py:225-234,261-271`.

Encaminhei ao agente principal 19 casos sintéticos, dez defeitos plantados, dependências, endereços dos juízes e detalhes da carga em lote. A leitura foi somente estática.

_2431 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
