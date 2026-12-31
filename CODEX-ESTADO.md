# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 03:05** · publicado em **31/12/2026 03:08** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 03:05 · sessao d0423579f3da · VINCULAR-UI · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e verificador conferir o diff | onde: app/colaboradores/tests/test_vincular_ui_gaveta.py:156

Cura e testes escritos na cópia. **Teto respeitado, 82/120 linhas de produto e 199/200 de teste.** [nao verificado]

## Decisões atendidas

| Decisão | Implementação | Onde |
|---|---|---|
| G-1 | Abertura pela gaveta da casa, nome por `data-col` e execução dos scripts do painel. | `app/templates/colaboradores/vincular.html:91` |
| G-2 | Painel fixo retirado. Tabela em largura integral. | `app/templates/colaboradores/vincular.html:44` |
| G-3 | Releitura da gaveta e da barra após os três POSTs. Descarte de respostas antigas. | `app/templates/colaboradores/vincular.html:110` e `:129` |
| G-4 | Releitura das linhas ao fechar após gravação, com tratamento de falha de rede. | `app/templates/colaboradores/vincular.html:125` e `:144` |
| G-5 | As três respostas usam `dados_vinculo` e consultam push ativo. | `app/colaboradores/views.py:450`, `:461`, `:495` |
| G-6 | Camadas 11000 e 11001. | `app/templates/colaboradores/partials/agenda_modal.html:8` e `agenda_edit_dia.html:8` |
| G-7 | Esc em captura, respeitando a ordem das camadas. Proteção contra reabertura da agenda por resposta atrasada. | `app/templates/colaboradores/vincular.html:152`, `agenda_modal.html:186`, `agenda_modal.html:263` e `agenda_edit_dia.html:145` |
| G-8 | Rolagem interna da tabela e prova de geometria nas três larguras. | `app/templates/colaboradores/vincular.html:6` e `app/colaboradores/tests/test_vincular_ui_gaveta.py:186` |

As provas antigas tiveram a abertura adaptada à gaveta em `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:369` e `app/colaboradores/tests/test_smoke_data_digitada.py:51`.

## Contagem do teto

| Arquivo | Linhas adicionadas |
|---|---:|
| `app/templates/colaboradores/vincular.html:91` | 62 |
| `app/colaboradores/views.py:450` | 7 |
| `app/templates/colaboradores/partials/agenda_modal.html:186` | 7 |
| `app/templates/colaboradores/partials/agenda_edit_dia.html:145` | 6 |
| **Produto** | **82/120** |
| `app/colaboradores/tests/test_vincular_ui_gaveta.py:1` | 196 |
| `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:298` | 2 |
| `app/colaboradores/tests/test_smoke_data_digitada.py:51` | 1 |
| **Testes** | **199/200** | [nao verificado]

O arquivo novo foi contado pelo `git diff --no-index --numstat`.

## Dez defeitos a plantar

Os testes indicados pertencem a `app/colaboradores/tests/test_vincular_ui_gaveta.py`. A queda de cada mutante é prevista, **[nao verificado]**.

| Nº | Arquivo e trecho literal | Troca | Teste que deve cair | [nao verificado]
|---:|---|---|---|
| 1 | `vincular.html:94` — `mostrarVinculo(vinculoAberto);` | Apagar a chamada. | `test_a_origem_posto_barra_linha_ate_fechar:156` |
| 2 | `vincular.html:140` — `relerVinculos(false);` | `relerVinculos(true);` | `test_a_origem_posto_barra_linha_ate_fechar:156` |
| 3 | `vincular.html:133` — `['posto', 'escala', 'folga']` | `['posto', 'escala']` | `test_b_escala_equivale_ao_post_folga_e_recusa:166` |
| 4 | `vincular.html:147` — `if (vinculoAberto.gravou) relerVinculos(true);` | Apagar a linha. | `test_a_origem_posto_barra_linha_ate_fechar:156` |
| 5 | `vincular.html:147` — `if (vinculoAberto.gravou) relerVinculos(true);` | `relerVinculos(true);` | `test_f_larguras_e_fechar_sem_gravar:186` |
| 6 | `views.py:450` — `tem_push = PushSubscription.objects.filter(colaborador=colaborador, ativa=True).exists()` | `tem_push = False` | `test_b_escala_equivale_ao_post_folga_e_recusa:166` | [nao verificado]
| 7 | `agenda_modal.html:8` — `z-index:11000` | `z-index:9000` | `test_e_camadas_e_escape:182` |
| 8 | `agenda_edit_dia.html:149` — `e.stopImmediatePropagation();` | Apagar a chamada. | `test_e_camadas_e_escape:182` |
| 9 | `vincular.html:6` — `overflow:auto` | `overflow:visible` | `test_f_larguras_e_fechar_sem_gravar:186` |
| 10 | `vincular.html:116` — `leitura !== leituraVinculos \|\| url !== location.href` | `url !== location.href` | `test_h_resposta_antiga_nao_apaga_a_barra_nova:193` |

**Pendência de certificação:** execução dos RED, mutantes e suíte pela sessão. Resultado no navegador [nao verificado]. [nao verificado]

## 31/12 02:51 · sessao 755adcbea0e9 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: sessão executar RED, mutantes, suíte e verificação opus | onde: app/core/tests/test_modelo_da_casa.py:81

Construção entregue na cópia, sem commit. **Produto 87/88 linhas. Testes 150/150 linhas.** Teto conferido pelo `git diff --numstat` e pela contagem do arquivo novo. [nao verificado]

## M-1 a M-9

| Decisão | Implementação |
|---|---|
| M-1 | Âncora opcional com paleta compartilhada. `app/templates/core/_barra_gestao.html:69` |
| M-2 | Campo de filtro comum às três telas. `app/static/css/hasner-ponto.css:342` |
| M-3 | Tabela modelo com medidas compartilhadas. `app/static/css/hasner-ponto.css:427` |
| M-4 | Sete contadores em dois quadros, com endereços e seleção preservados. `app/ponto/views.py:2363`, `app/templates/ponto/ausencias.html:40` |
| M-5 | Tabela do Painel, medição da linha visível, GPS e empresa com reticências. `app/templates/colaboradores/partials/painel_situacional.html:80`, `:286`, `app/templates/colaboradores/partials/_ps_linha.html:9` |
| M-6 | Título na inicial da equipe. `app/templates/core/dashboard2.html:99` |
| M-7 | Quatro filtros da Central. `app/templates/chamados/painel_gestao.html:147`, `:176`, `:189`, `:199` |
| M-8 | Guarda da L13 e provas das três candidatas. `app/core/tests/test_modelo_da_casa.py:27`, `:81`, `:140` |
| M-9 | Métodos de prova próprios para cada tela. `app/core/tests/test_modelo_da_casa.py:81-88` |

## Teto por arquivo

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/static/css/hasner-ponto.css:342` | 18 | |
| `app/templates/core/_barra_gestao.html:17` | 3 | |
| `app/ponto/views.py:2363` | 19 | |
| `app/templates/ponto/ausencias.html:31` | 8 | |
| `app/templates/colaboradores/partials/painel_situacional.html:80` | 20 | |
| `app/templates/colaboradores/partials/_ps_linha.html:5` | 10 | |
| `app/templates/core/dashboard2.html:99` | 1 | |
| `app/templates/chamados/painel_gestao.html:147` | 8 | |
| `app/core/tests/test_modelo_da_casa.py:1` | | 145 |
| `app/core/tests/test_smoke_clique_ausencia_efeito.py:48` | | 3 |
| `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:42` | | 2 |
| **Total** | **87** | **150** |

## Dez defeitos a plantar

Os resultados abaixo são os RED esperados. A execução está [nao verificado].

| Nº | Arquivo e troca literal | Teste que deve cair | [nao verificado]
|---:|---|---|
| 1 | `_barra_gestao.html:69` — `elif it.pilula_link and it.href` → `elif False` | `test_teclado_e_destinos`, `test_barra_opt_in` |
| 2 | `_barra_gestao.html:69` — no ramo `span`, `{{ it.rotulo }} <b` → `{{ it.rotulo }}  <b` | `test_barra_opt_in` |
| 3 | `hasner-ponto.css:344` — `padding: 5px 8px;` → `padding: 4px 8px;` | `test_painel`, `test_ausencias`, `test_central` |
| 4 | `ponto/views.py:2370` — apagar `+ q_efeito` | `test_enderecos_com_universo` |
| 5 | `ponto/views.py:2375` — apagar `+ q_status` | `test_enderecos_com_universo` |
| 6 | `painel_situacional.html:286` — `class="hx-table-modelo"` → `class="hx-table"` | `test_titulo_e_gaveta` |
| 7 | `_ps_linha.html:15` — restaurar `padding:8px 10px;` na célula GPS | `test_paginacao_e_lote` |
| 8 | `painel_situacional.html:121` — `window.__psResetPage=false;` → `window.__psResetPage=true;` no recebimento do lote | `test_paginacao_e_lote` |
| 9 | `dashboard2.html:99` — `<h1>Painel Situacional</h1>` → `<h2>Painel Situacional</h2>` | `test_painel`, `test_titulo_e_gaveta` |
| 10 | `test_modelo_da_casa.py:31` — acrescentar `if nome in PROVAS` à compreensão da lista | `test_guarda_da_lei` |

Todos os métodos acima estão em `app/core/tests/test_modelo_da_casa.py:81-145`.

**Conferência pendente:** dimensões efetivas no Chromium, RED, mutantes, retrato O122 e suíte [nao verificado]. A prova de teclado captura a ativação real por Enter e confere o destino com GET do Django. A navegação integral no navegador permanece [nao verificado]. `app/core/tests/test_modelo_da_casa.py:90-98`

LEI-AKITA: origem=`app/static/css/hasner-ponto.css:342`, testemunha=`app/templates/core/_barra_gestao.html:69`, RED=`app/core/tests/test_modelo_da_casa.py:81`, quem-mais-le=onze telas da barra e três gavetas conforme dossiê fornecido, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 31/12 02:48 · sessao a2f8f74f0df1 · NUNCA-BATEU-NA-FOLHA · construtor · origem=Code

RESUMO: achado | proximo: validar o censo na sessão | onde: app/folha/views_retrato.py:210

N-1 aplicada. `emp` está livre como variável na função. [nao verificado]

```diff
-    _linhas = marcar_c5(_linhas, [e.pk for e in _emps], _hoje)
+    _linhas = marcar_c5(_linhas, [emp.pk for emp in _emps], _hoje)
```

- Diff conferido, somente uma linha alterada.
- Mutante: restaurar `e` na linha 210, nome reconhecido pelo censo em `app/core/medida_turno_do_par.py:28`.
- RED e suíte reservados à sessão. Resultado [nao verificado]. [nao verificado]

Diff entregue sem commit. [nao verificado]

## 31/12 02:25 · sessao cdc80627ac92 · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: B1 B devolver ao dono pela volta esgotada; B2 B completar a prova sem nova construção; B3 A registrar na fila | onde: app/templates/core/config/contas_setores.html:45

## 1. MESMA CLASSE? SIM.

| Classe | Primeiro laudo | Segundo laudo |
|---|---|---|
| Forma | “Mudança de forma.” `x_2_leitura_1.md:5` | “Mudança de forma — parcialmente curado.” `x_1_leitura_2.md:5` |
| Medida | “testemunha em janela diferente da origem.” `x_2_leitura_1.md:7` | “Janela errada — curado na origem da janela.” `x_1_leitura_2.md:9` |
| Guarda | “guarda incompleta.” `x_2_leitura_1.md:9` | “Guarda incompleta — parcialmente curado.” `x_1_leitura_2.md:11` |

Dispara o LACO por CLASSE, mesmo com a queda de cinco para três bloqueios e a mudança do arquivo indicado no resumo. A lei diz “sim = mesmo rito antes de qualquer construtor novo, mesmo com arquivo diferente”. `CLAUDE.md:222-226`

O impacto declarado pelo dono é de **0 colabs, 0 minutos, nenhuma competência**, com mudança de aparência expressamente solicitada. A medição independente do impacto em produção permanece [nao verificado]. `x_3_avais.txt:3`, `x_3_avais.txt:10`

## 2. B1 — Contas e setores

**(a) Folga lateral: autorizada.** O item (1) manda literalmente “folga lateral de 10 px”. A passagem de 12 para 10 px cumpre a medida única. A exceção do item (2) preserva o comportamento dos textos que precisam quebrar linha. `x_3_avais.txt:5-6`, `x_6_trechos.txt:2`, `app/static/css/hasner-ponto.css:538`

**(b) Gaveta de módulo: autorizada.** Bloqueada e Acesso integral são pílulas comuns naquele contexto. Estavam fora do seletor da exceção anterior e recebem a medida geral. Em largura insuficiente, continuam podendo quebrar linha e crescer pela regra central. `x_6_trechos.txt:6`, `app/templates/core/config/_contas_setores_modulo.html:4`, `:30-31`, `app/static/css/hasner-ponto.css:538`

**(c) Aviso superior: há mudança de alinhamento.** A regra nova acrescenta `align-items:center` ao aviso, que já era `inline-flex` com altura mínima de 30 px. `app/templates/core/config/contas_setores.html:45`, `app/static/css/hasner-ponto.css:538`

- Uma linha de 11 px com `line-height:1.3` ocupa 14,3 px. Descontada a borda, a centralização pode deslocar verticalmente a linha em aproximadamente 6,85 px.
- Duas linhas ocupam 28,6 px. A altura automática absorve o conteúdo e praticamente elimina a diferença de alinhamento.

São consequências calculadas das declarações CSS. A diferença efetivamente renderizada permanece [nao verificado]. `x_6_trechos.txt:2-8`, `app/templates/core/config/contas_setores.html:45`

**Decisão B1 — B, restrito ao alinhamento do aviso.** O aval determinou que aquele texto “segue como esta”. A L12 também determina “Obra que nao pediu mudanca de aparencia nao muda letra, tamanho nem cor”. A preservação específica do aviso prevalece nesse ponto. `x_3_avais.txt:6`, `app/docs/LEIS-UI.md:203-206`

Cura mínima proposta:

- `app/templates/core/config/contas_setores.html:45` — acrescentar `align-items:stretch;` ao estilo existente. Uma linha de produto substituída.
- `app/core/tests/test_pilula_uma_medida.py:23` — acrescentar a mesma declaração ao literal `EXCECAO_AVISO`. Uma linha de teste substituída.

A cura exige nova volta, portanto depende do dono. `x_3_avais.txt:13`

## 3. B2 — Medida a 1.900 px

A conta fornecida é consistente:

| Medida | Resultado |
|---|---:|
| Razão antes da obra, dono/máquina | 1.866 / 2.002 = 0,9321 |
| Estimativa depois, na tela do dono | 1.826 × 0,9321 ≈ 1.702 px |
| Espaço disponível na tela do dono | 1.826 px |
| Folga estimada | 124 px |
| Folga medida com Liberation Sans na máquina | 119 px |
| Déficit medido com a pilha original na máquina | 5 px |

Fonte: `x_5_medida.txt:2-11`.

A substituição tipográfica está declarada expressamente no teste. Ela produz uma aproximação coerente com a medida do dono. A alegação de ocultação do verificador fica afastada por essa transparência e pela conta apresentada. `app/core/tests/test_pilula_uma_medida.py:109`, `x_5_medida.txt:11`

**A tela do dono depois da obra ainda está [nao verificado].** A proporção obtida antes da obra estima o resultado depois dela. A confirmação com Segoe UI e a geometria efetiva exige sua própria medição. `x_5_medida.txt:11`

**Decisão B2 — B, exclusivamente de certificação.** O aval exige “o caso de origem no navegador”. A LEI-AKITA estabelece que o caso de origem é “portao ate o pouso”, e o PRINCÍPIO determina “Duvida bloqueia”. `x_3_avais.txt:15`, `CLAUDE.md:46-49`, `CLAUDE.md:171` [nao verificado]

Cura mínima: repetir a medição do anexo `x_5_medida.txt:6-9` em navegador com Segoe UI, usando a pilha original da aplicação. Conferir as 14 peças, três quadros, 26 px e uma fileira a 1.900 px. A 1.366 px, conferir a integridade das peças. **Zero linhas de produto e zero de teste.** As condições já estão escritas no instrumento. `app/core/tests/test_pilula_uma_medida.py:110-118`

Cabe sem nova volta de construção. Se a medição falhar, o achado volta ao dono pelo teto consumido. `x_3_avais.txt:13`

## 4. B3 — Guarda de medida

As três limitações apontadas são reais por inspeção do teste. [nao verificado]

| Forma | O que existe na cópia |
|---|---|
| Seletor pelo ID | Os IDs das pílulas existem. A Central os usa para atualizar `aria-pressed`. Não localizei regra de medida própria pelos IDs pesquisados. `app/templates/chamados/painel_gestao.html:46-51`, `:443` |
| `style.cssText` | Existe, inclusive na criação de botões de busca e no painel de popover. Nos sítios encontrados, as atribuições dizem respeito a outros elementos. `app/templates/chamados/form_abertura.html:285`, `app/static/js/popover-acao.js:120`, `:156` |
| Variável arbitrária | A Resolver obtém a pílula pela variável `pilula` e atualiza número, texto e atributos. No trecho examinado, não escreve medida. `app/templates/chamados/partials/_js_resolver.html:408-440` |

A busca foi feita em `app/templates` e `app/static`. A ausência semântica exaustiva em todos os caminhos de execução permanece [nao verificado].

A guarda entregue examina estilos inline, descendentes, regras CSS e atribuições JavaScript, além de conferir a existência da regra única. As cinco limitações do primeiro laudo receberam tratamento na volta. `app/core/tests/test_pilula_uma_medida.py:17-66`, `x_4_so_a_volta.patch:5-58`

**Decisão B3 — A, fila da mesma obra.** O aval pede literalmente “um teste que fica vermelho se alguem escrever de novo medida propria numa pilula ou num atalho”. Existe essa guarda, com cobertura das formas examinadas na primeira volta. O alcance sobre expressões JavaScript arbitrárias permanece limitado. `x_3_avais.txt:15`, `app/core/tests/test_pilula_uma_medida.py:37-66`

O PRINCÍPIO dispõe que “Reproducao so em memoria, com ausencia de produtor nas portas de producao pertinentes demonstrada, segue o destino do saldo”. As três novas escritas são mutações propostas, sem ocorrência identificada como medida própria de pílula na cópia. A execução dessas mutações permanece [nao verificado]. `CLAUDE.md:170-171`, `x_1_leitura_2.md:56-65`

## 5. Aplicação do PRINCÍPIO

A lei determina literalmente:

> “Bloqueia o achado que grava dinheiro errado, mexe em competencia exportada, corrompe ou mistura dado em silencio ou nao tem volta. Bloqueiam a regressao criada pela volta, o bug provado no caminho da fatia e a entrega obrigatoria ou o PRONTO da fatia nao cumpridos”.

`CLAUDE.md:166-168`

| Causa de bloqueio | B1 | B2 | B3 |
|---|---|---|---|
| Dinheiro errado, exportada, corrupção silenciosa | Não demonstrada | Não demonstrada | Não demonstrada |
| Regressão criada pela própria volta | Não | Não demonstrada | Não demonstrada |
| Bug provado por porta de produção ou dado real | [nao verificado] | [nao verificado] na tela do dono | [nao verificado] |
| Entrega obrigatória ou PRONTO pendente | Sim, alinhamento | Sim, certificação | Limitação residual da guarda |

Fundamentos: `x_3_avais.txt:3-15`, `x_4_so_a_volta.patch`, `x_5_medida.txt:6-11`, `app/core/tests/test_pilula_uma_medida.py:37-66`.

## 6. Decisão e teto

**DECIDIDO PELA LEI CLAUDE.md 7b — B1 B, B2 B, B3 A | contestável.**

O teto dos três avais soma 95 linhas de produto e 175 de teste. Com a contagem informada de 62 e 175, há saldo de 33 linhas de produto e zero de teste. A contagem independente permanece [nao verificado]. `x_3_avais.txt:13`, `:27`, `:40` [nao verificado]

O aval diz “Estourou, volta a mim”. O LACO também determina que, com o teto esgotado, se decide “so entre reduzir ao que cabe no teto ou encerrar pela saida do item (3) da ENTRADA-DE-OBRA”. `CLAUDE.md:231-233`, `x_3_avais.txt:13`

- **B1:** devolver ao dono a cura de uma linha de produto e uma de teste. A volta está consumida. [nao verificado]
- **B2:** completar a prova do caso de origem, sem alteração de código.
- **B3:** registrar o saldo da guarda, sem abrir outra volta.

A autorização de nova volta é decisão de escopo e teto. A lei que rege os achados está escrita. `CLAUDE.md:201-207`, `:278-282`

PERGUNTAS DE LEI: 0

## 31/12 02:13 · sessao db683add316a · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 3 | fila 2 | proximo: devolver os tres bloqueios a sessao, com a volta unica ja utilizada | onde: app/templates/core/config/contas_setores.html:20

## Os cinco bloqueios anteriores

1. **Mudança de forma — parcialmente curado.** A gaveta da conta recuperou a disposição inline, mas a exceção ainda deixa diferenças de aparência e não alcança a gaveta de módulo. Continua como bloqueio B1. `app/templates/core/config/contas_setores.html:20`

   A leitura da sessão sobre Limpar e Mensagens está **correta**. O primeiro aval manda literalmente: “pilula e atalho com 26 px de altura”. A disposição flexível permite cumprir a altura, mantendo os elementos e suas ações. `x_2_avais.txt:5`, `app/templates/colaboradores/partials/_vinculo_barra.html:3`, `app/templates/chamados/painel_gestao.html:46`

2. **Janela errada — curado na origem da janela.** A prova passou a usar o Dashboard verdadeiro. Entretanto, a substituição da fonte esconde o descumprimento do caso de origem. Continua como bloqueio B2. `app/core/tests/test_pilula_uma_medida.py:102`, `:109`

3. **Guarda incompleta — parcialmente curado.** Os cinco exemplos anteriores foram contemplados. Ainda existem três formas corriqueiras de escrever medidas próprias sem acusação. Continua como bloqueio B3. `app/core/tests/test_pilula_uma_medida.py:17`, `:29`, `:51`, `:54`

4. **Letra do Situacional — curado.** A prova inclui o painel aberto e exige pílulas e atalhos visíveis, com família, tamanho e peso conferidos. `app/core/tests/test_pilula_uma_medida.py:139`, `:145`, `:149`

5. **Emoji no título — retirado o bloqueio.** A leitura da sessão está correta. O trecho literal é “A janela que ele abre nao muda.” Está no segundo aval, item (3). O botão recebeu SVG e o título conservou seu conteúdo. `x_2_avais.txt:25`, `app/templates/colaboradores/partials/botao_painel_situacional.html:4`, `:26`

## 1. Gaveta de Contas — B1

A volta recuperou parte do desenho anterior.

| Propriedade | Resultado |
|---|---|
| Disposição e altura da pílula da conta | Recuperadas por `display:inline;min-height:0;height:auto`. `contas_setores.html:20` |
| Quebra de linha | As regras anteriores de quebra continuam presentes. `contas_setores.html:19` |
| Folga lateral | Continua alterada de 12 para 10 px pela regra geral. `app/static/css/hasner-ponto.css:538`, `x_1_diff.patch`, alteração da antiga regra `.hx-stat` |
| Botão dentro da praça | Recupera o fluxo interno anterior. Suas medidas próprias continuam em `.hx-btn-sm`. `app/templates/core/config/_contas_setores_conta.html:21`, `app/static/css/hasner-ponto.css:398` |

Há uma omissão adicional. A gaveta de **módulo** possui pílulas Bloqueada e Acesso integral dentro de `data-modulo-corpo`. A exceção exige `data-conta-corpo`. Portanto, essas pílulas continuam recebendo `inline-flex` e altura mínima de 26 px. `app/templates/core/config/_contas_setores_modulo.html:4`, `:30`, `app/templates/core/config/contas_setores.html:20`

O aviso superior conserva os 30 px mínimos, a cor e a borda. Recebe, porém, a nova folga lateral e o alinhamento vertical central da regra geral. `app/templates/core/config/contas_setores.html:45`, `app/static/css/hasner-ponto.css:538`

**Bloqueia B1:** a preservação determinada para os textos da gaveta e do aviso permanece incompleta. `x_2_avais.txt:6`

## 2. Medida a 1.900 px — B2

| Fonte da prova | Janela | Pede | Cabe | Faltam | Fileiras |
|---|---:|---:|---:|---:|---:|
| Pilha da casa | 1900 | 1826 | 1821 | 5 | 2 |
| Liberation Sans | 1900 | 1702 | 1821 | 0 | 1 |
| Pilha da casa | 1366 | 1826 | 1287 | 539 | 2 |
| Liberation Sans | 1366 | 1702 | 1287 | 415 | 2 |

Fonte: `x_6_medida.txt:1-4`.

A substituição vale exclusivamente para `test_fileira_e_caixas`, nas três combinações de rota e largura. Ela reduz em 124 px a largura necessária medida a 1900. `app/core/tests/test_pilula_uma_medida.py:106`, `:109`, `x_6_medida.txt:1`, `:3`

A equivalência entre Liberation Sans e Segoe UI permanece [nao verificado].

O `fetch` fingido devolve HTML efetivamente renderizado pela rota Django, com contadores preparados pelo teste. O Dashboard usa sua própria rotina de abertura, seu contêiner e seu CSS. A geometria medida é a da tela real, com dados controlados e fonte substituída. `app/core/tests/test_pilula_uma_medida.py:96`, `:102`, `app/templates/core/dashboard2.html:13`, `:48`, `:94`

**Bloqueia B2:** o dado fornecido demonstra duas fileiras com a pilha tipográfica da aplicação na máquina de prova. A fonte substituta permite passar na asserção de uma fileira ocultando essa diferença. O resultado com Segoe UI instalada permanece [nao verificado]. `app/core/tests/test_pilula_uma_medida.py:116`, `x_6_medida.txt:1`, `:3`

## 3. Guarda — B3

Três defeitos ainda passariam, por inspeção estática:

| Escrita | Por que passa |
|---|---|
| `#pilula-mensagens{padding:0 20px}` | O identificador existente não consta da expressão `CLASSES`. `app/templates/chamados/painel_gestao.html:46`, `app/core/tests/test_pilula_uma_medida.py:17`, `:51` |
| `document.querySelector('.hx-stat').style.cssText += ';padding:0 20px'` | A busca de atribuições JavaScript não contempla `cssText`. `app/core/tests/test_pilula_uma_medida.py:54` |
| `pilula.style.padding = '0 20px'` durante a atualização da Resolver | A identificação da peça depende de uma classe literal nos 240 caracteres anteriores. A Resolver já trabalha com uma variável `pilula` obtida por atributo de dados. `app/templates/chamados/partials/_js_resolver.html:408`, `:423`, `app/core/tests/test_pilula_uma_medida.py:55` |

São formas plausíveis no cotidiano da casa. A Central já usa identificadores individuais, a Resolver manipula suas pílulas por variáveis e há atribuições `style.cssText` em código existente. `app/templates/chamados/painel_gestao.html:443`, `app/templates/chamados/partials/_js_resolver.html:408`, `app/templates/chamados/form_abertura.html:285`

**Bloqueia B3 pela entrega obrigatória da guarda.** Os exemplos são defeitos propostos para certificação. Sua execução permanece [nao verificado]. `x_2_avais.txt:15`

## 4. Teste do Retrato da Folha [nao verificado]

A sonda continua medindo exatamente os mesmos dois eixos de `amassadas`. O que mudou foi o defeito plantado, agora com largura máxima de 1 px, e a asserção, que exige aumento de `amassadas` especificamente. `app/folha/tests/test_retrato_folha_smoke_chromium.py:143`, `:169`, `:369`

A prova ficou mais exigente para esse indicador. A sensibilidade do instrumento propriamente dito permanece igual. A mordida efetiva ainda está [nao verificado].

**Fila 1:** a mensagem de falha continua falando em nenhum dos três números se mover, embora a asserção agora cobre somente `amassadas`. `app/folha/tests/test_retrato_folha_smoke_chromium.py:369`

## 5. Regressão da volta

A única alteração de produto em `x_3` está na regra da gaveta de conta. Ela recupera parte da disposição anterior. As outras alterações são de teste. Não identifiquei outra regressão visual criada especificamente pela volta. `x_3_so_a_volta.patch`, `app/templates/core/config/contas_setores.html:20`

**Fila 2:** a compatibilidade visual durante a troca entre HTML e CSS de versões diferentes permanece [nao verificado]. `app/static/css/hasner-ponto.css:538`, `:543`

## 6. O proibido dos três avais sobre x_1 inteiro

| Proibição literal | Veredito pela leitura |
|---|---|
| “mudar numero, cor, filtro, destino ou direito” | Preservados nos caminhos examinados. Uniformes conserva o dicionário do serviço. `app/colaboradores/views.py:2874`, `:2909`, `app/colaboradores/services/uniformes.py:251` |
| “mexer em botao comum, tabela, menu do alto ou no aplicativo do colab” | A família geral dos botões e campos foi autorizada pelo terceiro aval. A retirada da família própria do contêiner Situacional também alcança sua tabela por herança. Diferença visual da tabela [nao verificado]. `app/static/css/hasner-ponto.css:56`, `app/templates/colaboradores/partials/painel_situacional.html:2`, `:285` |
| “tamanho proprio por tela” | Regra centralizada. A substituição tipográfica de teste é o bloqueio B2. `app/static/css/hasner-ponto.css:538`, `app/core/tests/test_pilula_uma_medida.py:109` |
| “migration” | Ausente dos arquivos alterados apresentados em `x_1_diff.patch`. |
| “voltar botao a span, porque o teclado precisa dele” | Botões preservados. `app/templates/chamados/painel_gestao.html:46`, `app/templates/chamados/partials/_lista_resumo.html:62` |
| “mudar cor, numero, filtro ou direito” | Nenhuma alteração indevida identificada nesses atributos. `app/colaboradores/views.py:2874`, `:3053` |
| “trocar botao tela por tela” | Herança da família centralizada. `app/static/css/hasner-ponto.css:56` |
| “mudar o botao de bater ponto alem da letra” | Declarações próprias preservadas. Igualdade efetiva da caixa [nao verificado]. `app/templates/ponto/bater_ponto_v2.html:26`, `:111` |
| “mexer no app nativo” | Ausente dos arquivos alterados apresentados em `x_1_diff.patch`. |

A L12 foi registrada com a redação requerida. `app/docs/LEIS-UI.md:203`

Os três bloqueios recaem sobre entregas obrigatórias do aval, conforme o PRINCÍPIO da seção 7b. Pista, fotos novas e suíte inteira permanecem pendências de certificação, fora da contagem de bloqueios. `CLAUDE.md:166-170` [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 02:07 · sessao fd7741ab4a67 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | fila 0 | proximo: rodar os dois censos e a suite | onde: app/chamados/services/painel.py:476

## 1. Equivalência das cinco situações

Todos os resultados permanecem iguais aos anteriores a x_1.

| Situação | `verbo` antes e depois | Efeito na soma |
|---|---|---|
| Vivo no mapa com verbo | Valor do mapa | +1 na categoria correspondente |
| Vivo no mapa sem verbo | `None` | +1 em Registro |
| Vivo fora do mapa | `continue` | Não soma |
| Encerrado no mapa | `None` | +1 em Registro |
| Encerrado fora do mapa | `None` | +1 em Registro |

`app/chamados/services/painel.py:474-493`, comparado ao trecho removido em x_1.

Arquivado e Histórico conservam o verbo original na linha e entram em Registro no contador do cartão. A escolha do chamado de destino, a ordenação e o peso de ação permanecem iguais. `app/chamados/services/painel.py:481-502,520-528`.

**Nenhum `KeyError` novo.** O mapa é um dicionário local. Cada chave recebe explicitamente um valor, inclusive `None`. O acesso por colchetes vem depois da verificação de pertencimento. `app/chamados/services/verbos.py:36-62`, `app/chamados/services/painel.py:478-480`.

## 2. Clique no espaço livre

**Encontra exatamente o mesmo botão.** O botão era o primeiro elemento filho e é o único descendente com a classe `.hx-resumo-grid`. Telefone, Abrir fio e chamados expandidos possuem classes próprias. `app/templates/chamados/partials/_lista_resumo.html:61-100`.

A condição do clique e a função de expansão permanecem iguais. `app/templates/chamados/partials/_lista_resumo.html:61`, `app/templates/chamados/painel_gestao.html:385-389`.

## 3. Segundo censo

**A correção é legítima quanto ao novo apontamento.**

O censo seguia as atribuições de `g` até `chave_fio`, `v` e `verbo`, encontrando `VIVOS` na expressão condicional anterior. Essa dependência dizia respeito à classificação e ordenação do cartão. `app/core/tests/test_tripwire_contagem_de_pendencia.py:197-251`, `app/chamados/services/painel.py:476-490`.

O total vem dos chamados efetivamente agrupados após:

- Filtros de urgência, busca, colaborador, empresa e praça. `app/chamados/services/painel.py:114-132`.
- Filtros de estado, verbo e mensagens. `app/chamados/services/painel.py:318-357`.
- Exclusão do vivo ausente da partição. `app/chamados/services/painel.py:477-479`.

A soma é `sum(g['n'] for g in lista)`, abrangendo todas as páginas. `app/chamados/services/painel.py:492,499-504,539`.

A divergência herdada entre o recorte da lista e `qs_na_fila` continua expressamente declarada no próprio censo. x_1 não altera esse recorte. `app/core/tests/test_tripwire_contagem_de_pendencia.py:132-142`.

## 4. Proibido de x_2, exclusivamente sobre x_1

| Proibição | Conferência |
|---|---|
| mudar regra de validar, cobrar ou decidir | Preservada. `app/chamados/services/painel.py:476-481,523`. |
| segunda conta das pilulas ou da palavra da linha | Nenhuma introduzida. `app/chamados/services/painel.py:476-493,523,532-539`. |
| direito novo | Nenhum introduzido. `app/templates/chamados/partials/_lista_resumo.html:61-62`. |
| tirar informacao da linha | Nenhuma retirada. `app/templates/chamados/partials/_lista_resumo.html:61-62`. |
| na lista, cor, canto ou tamanho de letra que nao esteja no arquivo antigo ou neste texto | Nenhum valor visual alterado. `app/templates/chamados/partials/_lista_resumo.html:61`. |
| mexer em app/static/js, ponto/, folha/ ou migration, salvo arquivo de teste em folha/ e ponto/ que recorta a tela da Central ou o montador da conversa | Nenhum desses arquivos consta em x_1, cujos trechos são `app/chamados/services/painel.py:476-480` e `app/templates/chamados/partials/_lista_resumo.html:61`. |
| mudar o que mostram o aplicativo, a Resolver, a Gestao de Campo, o copiloto e a pagina da conversa | Nenhuma alteração identificada em x_1. `app/chamados/services/painel.py:467-480`, `app/templates/chamados/partials/_lista_resumo.html:61`. |

**Zero bloqueios e zero novos itens de fila nesta volta.** Os quatro saldos decididos em x_5 permanecem. `app/chamados/services/painel.py:235,481-493`, `app/templates/chamados/painel_gestao.html:308-318,519-520`.

Execução dos censos e da suíte após x_1 [nao verificado]. [nao verificado]

## 31/12 02:06 · sessao 5f362f68687b · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: Code verificar RED e mutante | onde: app/core/tests/test_pilula_uma_medida.py:109

- **F-1:** Liberation Sans aplicada com o comentário solicitado, na linha 109. [nao verificado]
- **F-2:** Nenhum outro teste ou valor esperado foi alterado. [nao verificado]
- **Diff:** 1 inserção, 1 remoção. Saldo zero.

**Mutante:** retirar o `.replace()` da linha 109. O anexo x_2 prevê duas fileiras a 1.900 px.

Suíte e mutante [nao verificado], conforme solicitado. [nao verificado]

## 31/12 02:04 · sessao c0cb7733a2f9 · TROCA-DE-POSTO-SEM-VINCULO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: colher as provas na pista | onde: app/escala/folgas.py:767 (anexo x_5)

1. **Aval:** não achei divergência com regra viva. O corte Ronald emenda expressamente a borda (2)c. `CLAUDE.md:31,214`, `app/docs/CORTES.md:4421`
2. **Peça:** não achei caso em que a migração altere a sequência dos dias de um vínculo.
   - Folga a 31 dias ou menos: recusa. Folga futura fora do sucessor: também recusa. `app/escala/folgas.py:767-769` (x_5)
   - Nos demais casos, o sucessor herda a âncora e recebe a fotografia pertinente. `app/colaboradores/services/vinculo.py:1260-1267` (x_6), `app/escala/folgas.py:771-777` (x_5)
   - Uma folga distante deixada do outro lado do corte não altera a fase: havendo fotografia no próprio mês, existe referência a no máximo 30 dias. Sem fotografia mensal, vale a âncora ou o ciclo. `app/escala/models.py:1553-1640`

**Observações**
- Registrar no BACKLOG o conselho dos 31 dias, sem construir, conforme x_1.
- A peça foi conferida pelos anexos. O commit fd9459bac e o registro dos avais de 31/12 na cópia [nao verificado].
- Resultado dos 24 defeitos, suite, selos e leitura final [nao verificado]. [nao verificado]

O rito proposto confere com as regras. `app/docs/CORTES.md:4087,4428`, `.claude/skills/paradas-e-avais/SKILL.md:20-29`, `.claude/skills/raias-e-pouso/SKILL.md:42-48`

Os 71 continuam protegidos pelo ! do Ronald. `app/docs/CORTES.md:4431-4432`

## 31/12 02:03 · sessao 73e82845d875 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: sessão executar os dois censos | onde: app/chamados/services/painel.py:476

- **Z-1.** O cartão localiza o mesmo botão por `.hx-resumo-grid`. O restante do atributo permanece idêntico. `app/templates/chamados/partials/_lista_resumo.html:61`
- **Z-2.** A atribuição de `verbo` segue exatamente o código solicitado. `app/chamados/services/painel.py:476`
- **Z-3.** Total, ordem e rótulos preservados. `app/chamados/services/painel.py:492`, `:502`, `:523`, `:539`

**Prova de equivalência** (`painel.py:476–480`)

| Caso | Verbo antes → depois | `continue` antes → depois |
|---|---|---|
| Vivo no mapa com verbo | valor → valor | não → não |
| Vivo no mapa sem verbo | `None` → `None` | não → não |
| Vivo fora do mapa | — | sim → sim |
| Encerrado no mapa | `None` → `None` | não → não |
| Encerrado fora do mapa | `None` → `None` | não → não |

**Mutantes para o Code**

- Restaurar `firstElementChild` em `_lista_resumo.html:61`. Deve reproduzir o primeiro RED de x_2.
- Restaurar as três linhas originais de `painel.py:476`. Deve reproduzir o segundo RED de x_2.

**Entrega:** 6 linhas adicionadas, 4 removidas, exclusivamente nos dois arquivos. `git diff --check` passou. Nenhum teste alterado. Sem commit. [nao verificado]

Resultado dos censos e execução dos mutantes [nao verificado], conforme instrução de execução pela sessão.

## 31/12 02:01 · sessao 25a3fe30ad10 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: sessão medir o painel no Chromium e certificar RED-CERTO | onde: app/core/tests/test_pilula_uma_medida.py:106

### Entrega V-1 a V-7

| Item | Resultado |
|---|---|
| V-1 | Gaveta com `display:inline;min-height:0;` e exceção literal correspondente. `app/templates/core/config/contas_setores.html:20`, `app/core/tests/test_pilula_uma_medida.py:22`. |
| V-2 | Limpar e Mensagens conservam a caixa flexível, conforme aval PILULA-26, item (1). O emoji permanece conforme LETRA-DA-CASA, item (3), “A janela que ele abre nao muda.” |
| V-3 | Inicial a 1900 e 1366 px, gaveta a 1366 px. A sonda informa largura necessária, disponível e faltante. `app/core/tests/test_pilula_uma_medida.py:106`. Medidas efetivas [nao verificado]. |
| V-4 | Guarda ampliada. Leitura de 345 templates e três CSS retornou zero desvios. `app/core/tests/test_pilula_uma_medida.py:39`. |
| V-5 | Situacional aberto incluído na prova tipográfica, exigindo pílula e atalho visíveis. `app/core/tests/test_pilula_uma_medida.py:136`. |
| V-6 | Campos sem tipo explícito, `time` e `file` conferidos. `app/core/tests/test_pilula_uma_medida.py:143`. |
| V-7 | Lastro aperta a largura das pílulas e a asserção exige aumento de `amassadas`. `app/folha/tests/test_retrato_folha_smoke_chromium.py:169`, `:369`. Mordida no Chromium [nao verificado]. |

### Teto do diff

| Arquivo | Entram | Saem |
|---|---:|---:|
| `app/templates/core/config/contas_setores.html` | 1 | 1 |
| `app/core/tests/test_pilula_uma_medida.py` | 32 | 32 |
| `app/folha/tests/test_retrato_folha_smoke_chromium.py` | 2 | 2 |

Teto cumprido conforme `git diff --numstat` contra a base indicada. Saldo do teste principal igual a zero. [nao verificado]

### Seis grupos de defeitos a plantar

1. **V-1** — Em `app/templates/core/config/contas_setores.html:20`, retirar `display:inline;min-height:0;`. Cai `test_medida_e_letra_so_na_regra`.
2. **V-3** — Em `app/templates/core/dashboard2.html:94`, trocar `data-cols-aberto="1fr"` por `data-cols-aberto="600px"`. Deve cair `test_fileira_e_caixas`.
3. **V-4** — Cinco variantes independentes. Todas foram acusadas na leitura estática em memória por `test_medida_e_letra_so_na_regra`.

   | Arquivo e linha | Trecho → troca |
   |---|---|
   | `app/templates/chamados/painel_gestao.html:46` | `style="border-radius` → `style="FONT-SIZE:12px;border-radius` |
   | Mesmo local | `style="border-radius` → `style="/* comentário */ padding:20px;border-radius` |
   | `app/templates/core/_barra_gestao.html:68` | `class="rot-parado">` → `class="rot-parado" style="font-size:12px">` |
   | `app/templates/holerite/_drawer_celula.html:60` | `.rot-parado { display:` → `.rot-parado { font-size:12px; display:` |
   | `app/templates/chamados/partials/_js_resolver.html:52` | Acrescentar `clicado.querySelector('.rot-parado').style.setProperty('padding','20px');` |

   Foram acusadas também as variantes no botão interno da praça (`app/templates/core/config/_contas_setores_conta.html:21`) e no seletor `.rot-correndo` (`app/templates/holerite/_drawer_celula.html:59`).

4. **V-5** — Em `app/templates/core/dashboard2.html:54`, antepor a `.atalho-item {` a regra `#painel-aninhado-corpo .hx-atalho-fx{font-weight:400!important;}`. Deve cair `test_familia_nas_telas`.
5. **V-6** — Em `app/static/css/hasner-ponto.css:56`, trocar `button, input` por `button, input:not([type="time"]):not([type="file"])`. Deve cair `test_familia_nas_telas`.
6. **V-7** — Em `app/folha/tests/test_retrato_folha_smoke_chromium.py:145`, retirar `e.scrollWidth > e.offsetWidth + 1 ||` da sonda. Deve cair `test_MORDE_o_instrumento_SABE_acusar_barra_ESTRANGULADA`.

A certificação dos REDs e mutantes pelo Code e a medição dos 1900 px permanecem [nao verificado].

**LEI-AKITA:** origem=app/static/css/hasner-ponto.css:538, testemunha=caixa medida no navegador, RED=V-1/V-3/V-4/V-5/V-6/V-7, quem-mais-le=telas da obra, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 31/12 01:57 · sessao f5e9dac5dca8 · NUNCA-BATEU-NA-FOLHA · leitura · origem=Code

RESUMO: achado | proximo: A — encerrar B1 e conferir os demais portões | onde: app/folha/views_retrato.py:171

## 1. MESMA CLASSE? Sim.

- **Primeiro laudo:** “A lista pode publicar a C5 de empresa excluída do universo visível.” `x_2_leitura_1.md:5`
- **Segundo laudo:** “A volta fechou a consulta da C5 às empresas invisíveis, mas deixou um caminho para publicar a marca numa foto de empresa invisível.” `x_1_leitura_2.md:5`

A classe permanece a mesma, embora a cobertura C5 agora venha da empresa visível. O LACO foi corretamente disparado pela regra “sim = mesmo rito antes de qualquer construtor novo, mesmo com arquivo diferente”. `CLAUDE.md:222-227`

## 2. O que a pessoa vê?

**A linha de A já aparecia antes da obra.** A seleção por URL ou preferência consulta diretamente a empresa pelo identificador. A foto é buscada pela empresa selecionada. A obra acrescenta a marca C5 depois da leitura das linhas. `app/folha/views_retrato.py:163-174,202-210`

Há uma inconsistência anterior no seletor. A foto de A pode aparecer enquanto A está ausente das opções do menu, cuja primeira opção é Todas as empresas. `app/templates/folha/_gestao_empresa.html:6-7`

**Admin é o responsável verdadeiro**, nas condições de cobertura do caso descrito. A C5 encontra os dias da pessoa pelo cadastro atual em B. A marca exige que todos os dias passados sem porta estejam cobertos e utiliza a ação da própria C5. `app/escala/services/cadastro_realidade.py:166-176`; `app/folha/retrato_folha.py:519-528`

A frase é literalmente “Fazer a adesao ao app ou lancar a ausencia do dia”, com endereço `/colaboradores/%d/detalhe/` da própria pessoa. `app/escala/services/cadastro_realidade.py:19,829-831`

A função `empresas_visiveis` declara literalmente:

> Fonte unica de UI: dropdowns/filtros de empresa.
>
> Esconde empresas de diagnostico (CNPJ 11222333*) e inativas.
> Export, integracoes e logica interna NAO usam isto de proposito.

`app/colaboradores/queries.py:83-88`

É um filtro de apresentação. O direito de acesso à Folha é `ver_folha`, e o endereço da ficha exige `ver_cadastro`. `app/folha/views_gestao.py:31-34,342`; `app/colaboradores/views.py:566-571`

A ausência do bloco **O que fazer** na gaveta quando a linha existe exclusivamente na foto de A também precede a obra. A gaveta procura a foto da empresa atual da pessoa. `app/colaboradores/views.py:1217-1224`; `app/colaboradores/tests/test_retrato_no_drawer.py:240-254`

## 3. O PRINCÍPIO segura a subida?

A lei determina literalmente:

> O bloqueio do pouso se julga por achado. Bloqueia o achado que grava dinheiro errado, mexe em competencia exportada, corrompe ou mistura dado em silencio ou nao tem volta. Bloqueiam a regressao criada pela volta, o bug provado no caminho da fatia e a entrega obrigatoria ou o PRONTO da fatia nao cumpridos [nao verificado]

`CLAUDE.md:166-168`

| Critério | B1 residual |
|---|---|
| Dinheiro errado | **Não.** Marca transitória de apresentação. `app/folha/retrato_folha.py:513-529` |
| Competência exportada | **Não.** O trecho lê células e fotos. `app/escala/services/cadastro_realidade.py:166-176` |
| Dado corrompido ou misturado em silêncio | **Não.** A cobertura pertence à própria pessoa e as linhas são copiadas. `app/folha/retrato_folha.py:515,526-528` |
| Regressão criada pela volta | **Não.** A seleção de A já existia. A mudança de responsável é expressamente autorizada. `app/folha/views_retrato.py:163-210`; `x_3_aval.txt:5-6` |
| Bug provado no caminho | **Não.** As portas demonstram a possibilidade de transferência, desativação e leitura da foto antiga. O responsável publicado continua correto. `app/colaboradores/views.py:600,640,1681-1682`; `app/folha/retrato_folha.py:526-528` |
| Entrega obrigatória descumprida por B1 | **Não.** O predicado autorizado está implementado e o caso de origem tem teste escrito. `x_3_aval.txt:4-6`; `app/folha/tests/test_gestao_folha.py:120-134` |

A exigência de “reproducao por porta de producao ou por dado real” pressupõe a demonstração de um bug. A existência do caminho, por si, não demonstra erro da nova classificação. `CLAUDE.md:169-171`

Suite verde, fotografias do aceite e PRONTO após o pouso [nao verificado]. [nao verificado]

## 4. DECISÃO A — Não segura

**DECIDIDO PELA LEI CLAUDE.md:166-174 — encerrar B1 | contestavel**

Nada a corrigir nesta obra quanto a B1. O aval manda publicar Admin quando a C5 cobre os dias da pessoa. `x_3_aval.txt:5`

Restringir a seleção à empresa visível faria a tela abrir outra empresa quando A estivesse guardada na preferência. O próprio fallback escolheria `_emps[0]`. Essa alteração extrapola a entrega autorizada. `app/folha/views_retrato.py:171-174`; `x_3_aval.txt:5-8`

Aplica-se “ESCOPO DO AVAL E' LITERAL” (`CLAUDE.md:31`) e, para eventual correção independente do seletor, “Achado fora do marco segue o ESMERIL” (`CLAUDE.md:172`).

## 5. LACO-MEDE-IMPACTO

A medida de hoje demonstra ausência do caso residual no universo observado:

| Competência | Linhas | Transferidos | Transferidos na C5 |
|---|---:|---:|---:|
| 01/2027 | 606 | 0 | 0 |
| 12/2026 | 625 | 0 | 0 |

`x_5_medida_de_hoje.txt:7-14`

Além disso, existem **zero fotos de empresas invisíveis em todas as competências**. Portanto, zero pessoas atingidas pelo B1 residual no dado fornecido. `x_5_medida_de_hoje.txt:3-5`

**A medida basta para dimensionar o residual, mas não certifica integralmente a LACO-MEDE-IMPACTO.** A lei exige “pela funcao real, em colabs e minutos por competencia” (`CLAUDE.md:250-253`) e “Colabs e dias medidos pela funcao real, e minutos por comp” (`CLAUDE.md:263`).

As 26 pessoas na C5 não representam necessariamente 26 mudanças de responsável. A execução do predicado completo, os dias e minutos por competência [nao verificado]. O impacto original de 19 colaboradores e zero minutos consta do aval anterior. `x_3_aval.txt:3`

PERGUNTAS DE LEI: 0

## 31/12 01:53 · sessao 8764378c6f20 · NUNCA-BATEU-NA-FOLHA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: restringir a empresa escolhida ao universo visível | onde: app/folha/views_retrato.py:169

## 1. B1 e B2

**B1 — Ainda bloqueia.** A volta fechou a consulta da C5 às empresas invisíveis, mas deixou um caminho para publicar a marca numa foto de empresa invisível.

- A pessoa foi transferida de A para B, conservando temporariamente sua linha na foto de A. `app/colaboradores/views.py:1681-1682`
- A torna-se inativa. `app/colaboradores/views.py:600,640`
- A URL ou preferência ainda seleciona A diretamente, fora de `empresas_visiveis()`. `app/folha/views_retrato.py:162-174`
- A foto de A entra na lista e recebe a cobertura C5 da empresa B, que continua visível. A marca cruza pelo identificador da pessoa. `app/folha/views_retrato.py:203-210`; `app/folha/retrato_folha.py:524-528`

Esse caminho permanece aberto pela volta. Ocorrência em produção [nao verificado].

**B2 — Curado.** Com A escolhida ou Todas, a mesma linha coberta pela C5 diz Admin. O teste passou a exigir precisamente isso. `app/folha/views_retrato.py:210`; `app/folha/tests/test_gestao_folha.py:151-159`

A gaveta procura a foto de B. Se a pessoa ainda consta exclusivamente na foto de A, o bloco **O que fazer** não aparece. Não publica um responsável contraditório. É comportamento anterior, expressamente coberto pelo contrato da gaveta. `app/colaboradores/views.py:1217-1224`; `app/templates/colaboradores/partials/painel_colaborador.html:26`; `app/colaboradores/tests/test_retrato_no_drawer.py:239-256`

## 2. Custo da leitura

Com quatro empresas visíveis e pelo menos uma candidata:

| Operação | Consultas adicionais |
|---|---:|
| Empresas | 1 |
| Células | 4 |
| Desligados em lote | Até 4 |
| **Total C5** | **Até 9** |

São até **6 consultas a mais** em relação à leitura de uma única empresa. O aumento pesa especialmente na Folha com empresa individual selecionada, inclusive nas cargas dos fragmentos. `app/escala/services/cadastro_realidade.py:166-176`; `app/colaboradores/services/desligamento.py:48-56`; `app/folha/views_gestao.py:260-262,355-373`

`linhas_do_retrato` permanece com uma leitura por foto, e `marcar_c5` com uma chamada por carga. A C5 é consultada uma vez quando há candidatas e zero quando não há. `app/folha/views_retrato.py:204-210`; `app/folha/retrato_folha.py:513-529`

Quantidade efetiva de consultas e latência [nao verificado].

## 3. A volta

Além da mudança do recorte, houve três alterações nos testes. [nao verificado]

- Condensação das asserções do teste B/C, preservando os resultados esperados. `app/folha/tests/test_gestao_folha.py:136-140`
- Teste de transferência com A e Todas, conferindo responsáveis e leitura única. `app/folha/tests/test_gestao_folha.py:151-162`
- Correção de `abrir_gaveta`, que recebe `rf.marcar_c5`. `app/folha/tests/test_os6_botao_do_dia_c5.py:31`

A função é verdadeira. `rf` é construído executando a fonte de `retrato_folha.py`. O teste C6 reutiliza o auxiliar corrigido. `app/folha/tests/test_os6_botao_do_dia_c2.py:54`; `app/chamados/tests/test_e3_r3_c4_sem_banco.py:27-30`; `app/folha/tests/test_os6_botao_do_dia_c6.py:128`

## 4. Fila

| Item anterior | Situação |
|---|---|
| F1 — Discriminação dos avisos cadastrais no resumo | Fila. Os avisos permanecem no detalhamento diário. `app/folha/retrato_folha.py:1282-1290,1346-1363` |
| F2 — Auxiliar sem `marcar_c5` | Curado. `app/folha/tests/test_os6_botao_do_dia_c5.py:31` |
| F3 — Cobertura insuficiente dos testes | Fila. A transferência ganhou cobertura, restando os demais defeitos apontados. `app/folha/tests/test_gestao_folha.py:92-185` |

A medida fornecida indica **18 saem, 1 fica**. Fica `col304`, com quatro dias fora da cobertura e motivo `furo_espelho`. `x_6_medida.txt:8-29`

Pista, fotos, suíte e resultado após o pouso [nao verificado]. [nao verificado]

## 5. Proibido do aval, literalmente

> Proibido: gravar decisao; criar pergunta para quem nunca usou o app; mexer em resolver_dia_oferecido; motor.

`x_2_aval.txt:12`

- **Gravar decisao:** marca transitória em cópia. `app/folha/retrato_folha.py:515-529`
- **Criar pergunta para quem nunca usou o app:** somente leitura da C5. `app/escala/services/cadastro_realidade.py:166-176`
- **Mexer em resolver_dia_oferecido:** fora do diff fornecido. `app/colaboradores/services/calendario.py:101`
- **Motor:** leitura dos vereditos lavrados. `app/escala/services/cadastro_realidade.py:169-171`

O bloqueio residual de B1 enquadra-se no bug pelo caminho da fatia, conforme `CLAUDE.md:166-171`.

Nota de leitura — excedi a janela solicitada em `app/folha/tests/test_gestao_folha.py:28-180`, sem justificativa prévia.

PERGUNTAS DE LEI: 0

## 31/12 01:47 · sessao 08e91f30ed6f · NUNCA-BATEU-NA-FOLHA · construtor · origem=Code

RESUMO: achado | proximo: certificar suíte, RED e mutantes | onde: app/folha/views_retrato.py:210

Correções entregues na cópia.

- **V-1.** A C5 consulta todas as empresas visíveis. `app/folha/views_retrato.py:210`
- **V-2.** `abrir_gaveta` recebe `rf.marcar_c5`. O C6 reutiliza esse auxiliar. Nenhum outro auxiliar que precise da correção foi encontrado. `app/folha/tests/test_os6_botao_do_dia_c5.py:31`, `app/folha/tests/test_os6_botao_do_dia_c6.py:128`
- **V-3.** O teste cobre transferência de A para B, seleção de A e Todas, responsável Admin e leitura única. `app/folha/tests/test_gestao_folha.py:151`
- **V-4.** O resumo dos avisos cadastrais permanece na fila. `app/folha/retrato_folha.py:1362`

**Teto da obra inteira**, conferido pelo `git diff --numstat` contra a base indicada.

| Categoria | Linhas | Teto |
|---|---:|---:|
| Produto | 41 | 50 |
| Testes | 100 | 100 | [nao verificado]

**Defeitos a plantar**

1. `app/folha/views_retrato.py:210`
   - Trecho: `[e.pk for e in _emps]`
   - Troca: `[r.empresa_id for r in _retratos if r.linhas]`
   - Cai `test_f_leitura_unica_por_carga_e_zero_sem_candidatas`, pelo responsável incorreto após a transferência. `app/folha/tests/test_gestao_folha.py:157`

2. `app/folha/tests/test_os6_botao_do_dia_c5.py:31`
   - Trecho: `marcar_c5=rf.marcar_c5,`
   - Troca: remover o trecho.
   - Cai `test_RED_o_que_destrava_le_o_mesmo_cartao_da_lista_vigente`, por `NameError`. `app/folha/tests/test_os6_botao_do_dia_c5.py:59`

`git diff --check` passou. Suíte, RED e morte dos mutantes [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 01:47 · sessao a8f57de7e6ff · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 3 | proximo: devolver ao construtor os cinco achados | onde: app/static/css/hasner-ponto.css:538

## Achados que bloqueiam

1. **P-1 e P-5 — mudança de forma.** A regra transforma elementos anteriormente inline em flex, inclusive o atalho Limpar de Vínculos e as pílulas de praça da gaveta de Contas e setores, que contêm outro botão. Muda o modelo de disposição dos elementos, contrariando a preservação de forma. `app/static/css/hasner-ponto.css:538`, `app/templates/colaboradores/partials/_vinculo_barra.html:3`, `app/templates/core/config/_contas_setores_conta.html:21`.

2. **P-15 — testemunha em janela diferente da origem.** O teste dos 1.900 px usa a janela de Vínculos, limitada a 1.400 px. O painel aninhado do Dashboard tem outro contêiner. A prova exigida para os 1.826 px disponíveis fica sem testemunha correspondente. `app/core/tests/test_pilula_uma_medida.py:103`, `app/templates/colaboradores/partials/botao_painel_situacional.html:24`, `app/templates/core/dashboard2.html:95`.

3. **P-11 — guarda incompleta.** Há maneiras diretas de escrever novamente medida própria sem que a guarda acuse. Cinco exemplos estão no item 8. `app/core/tests/test_pilula_uma_medida.py:18`, `:29`, `:46`, `:50`, `:54`.

4. **P-12 — falta a prova de letra do próprio Situacional.** O teste de família percorre quinze rotas, mas nenhuma contém o Situacional aberto. O teste específico dele mede altura, fileira e integridade, sem verificar família, tamanho ou peso. `app/core/tests/test_pilula_uma_medida.py:106`, `:135`.

5. **L10 — emoji permanece no título da janela aberta pelas três telas.** O botão recebeu SVG, mas o título continua imprimindo `&#x1F4CA;`. A violação está no próprio caminho visual da obra. `app/templates/colaboradores/partials/botao_painel_situacional.html:26`, `app/docs/LEIS-UI.md:121`.

## 1. A regra e a forma

A especificidade de todos os ramos de `:is()` é **(0,1,1)**. A regra supera seletores simples como `.hx-btn` e empata com `button[type="submit"]`, vencendo pela posição posterior. Ela não declara canto, cor ou borda. As declarações importantes dos submits continuam prevalecendo. `app/static/css/hasner-ponto.css:344`, `:370`, `:538`.

Inventário dos pontos de uso encontrados em `app/templates/`:

| Peças | Efeito sobre a forma | Local |
|---|---|---|
| Barra comum, links, botões e contadores | Conservam inline-flex, alinhamento e canto. Nova quebra e largura máxima. | `core/_barra_gestao.html:68` |
| Central, Mensagens | Passa a inline-flex. | `chamados/painel_gestao.html:46` |
| Central, Validar, Cobrar, Decidir, Arquivados, Cobrar TODOS, Comunicados e HE | Conservam disposição e canto. Nova quebra e largura máxima. | `chamados/painel_gestao.html:48`, `:94`, `:107`, `:122` |
| Painel Situacional | Conserva inline-flex e canto. | `colaboradores/partials/botao_painel_situacional.html:3` |
| Dashboard e TV | Conservam inline-flex e canto. | `core/painel_operacional.html:120`, `:140` |
| Sem supervisor e De outro | Conservam flex e canto de `.hx-btn`. | `core/partials/_supervisores_quadros.html:48` |
| Todos e filtros por estado | Conservam inline-flex e canto. | `core/_filtro_estados.html:17`, `:21` |
| Holerite, Sem dono | Conserva inline-flex e canto. | `holerite/_drawer_celula.html:36` |
| Fechamento, sete contadores e cinco atalhos | Conservam inline-flex e canto. | `ponto/fechamento.html:67`, `:75`, `:86`, `:95`, `:106` |
| Furos, nove contadores | Conservam inline-flex e canto. | `relatorios/ranking_furos.html:35`, `:42` |
| Vínculos, Limpar | Muda de inline para inline-flex. | `colaboradores/partials/_vinculo_barra.html:3` |
| Contas, filtros de atividades e retirada de filtro | Mudam para inline-flex. | `core/config/_contas_setores_atividades.html:5` |
| Contas, estados, praça e acesso integral | Passam a ter disposição interna flex. Praça possui botão interno. | `core/config/_contas_setores_conta.html:21`, `:44`, `_contas_setores_contas.html:19`, `:31`, `_contas_setores_modulo.html:30` |
| Contas, aviso superior | Preserva altura mínima de 30 px, canto e quebra. Ganha alinhamento central. | `core/config/contas_setores.html:45` |

A gaveta de Contas conserva `height:auto` e `line-height:normal` pela maior especificidade. A nova altura mínima e disposição flex continuam aplicáveis. `app/templates/core/config/contas_setores.html:19`, `:20`.

A regra de tela estreita, a ocultação de impressão e as regras de scrollbar examinadas continuam independentes. `app/static/css/hasner-ponto.css:510`, `app/templates/holerite/comprovante.html:19`, `app/templates/ponto/espelho.html:101`.

## 2. CSS retirado e largura

As duas cascas carregam apenas `hasner-ponto.css`. O login carrega `hasner-ui.css`. A retirada da duplicação é coerente com essas cargas. `app/templates/base.html:17`, `app/templates/base_app.html:17`, `app/templates/login.html:8`.

`max-width:100%` limita a largura, enquanto `overflow-wrap:anywhere` reduz a largura mínima intrínseca do texto. Podem, portanto, modificar o refluxo de elementos em caixas flex. O resultado em células estreitas e a existência de cortes visuais permanecem [nao verificado]. `app/static/css/hasner-ponto.css:428`, `:538`.

## 3. Família dos botões e campos

O seletor de tipo tem especificidade baixa. As regras posteriores para texto, email, senha, data, número, busca, select, textarea e submit já declaram `font-family:inherit`. `app/static/css/hasner-ponto.css:307`, `:322`, `:334`, `:381`.

Há campos de hora com largura de 90 px e campos de arquivo com largura definida. São candidatos à comparação visual, porque passam a receber a família explicitamente. `app/templates/colaboradores/partials/_form_regularizar.html:19`, `app/templates/holerite/_drawer_modo_lote.html:30`.

No botão de bater ponto, os 132 px, canto circular, tamanho, cor e clique continuam declarados no mesmo lugar. A igualdade efetiva da caixa permanece [nao verificado]. `app/templates/ponto/bater_ponto_v2.html:26`, `:111`.

Nenhuma quebra efetiva de data, hora, número, teclado de senha, código, calendário ou campo de arquivo foi demonstrada [nao verificado]. A quantidade de exceções de select e textarea também fica [nao verificado].

## 4. Situacional

**Conferência estática favorável.**

- Uniformes permanece com o dicionário do serviço, acrescentando somente o ícone e mudando para o fim dos Atalhos. O serviço conserva número, atraso, destino e tratamento da permissão. `app/colaboradores/views.py:2909`, `app/colaboradores/services/uniformes.py:251`.
- APK legado e PWA-A são os dois únicos produtores de `hx-stat-zero`, condicionados a zero. As demais pílulas continuam presentes. `app/colaboradores/views.py:2874`, `:2890`, `:2893`.
- Barra e legenda recebem os mesmos contadores. A comparação anterior continua exigida. `app/colaboradores/views.py:3067`, `app/colaboradores/tests/test_situacional_um_montador.py:251`.
- O JavaScript utiliza os atributos `data-*`. A legenda pode desligar o filtro mesmo quando a pílula correspondente está oculta. `app/templates/colaboradores/partials/painel_situacional.html:70`, `:209`, `:269`.

A igualdade dos números em produção permanece [nao verificado].

## 5. Botão Painel Situacional

Central e Painel Operacional consomem o mesmo partial. Vínculos produz o botão pelo montador da barra, com o mesmo ícone e `abrirPainelSit()`. A cor, a borda e o canto coincidem. `app/templates/chamados/painel_gestao.html:111`, `app/templates/core/painel_operacional.html:139`, `app/colaboradores/views.py:135`, `app/templates/core/_barra_gestao.html:68`.

O modal e suas funções de abertura e fechamento continuam presentes. O emoji remanescente no título é o bloqueio 5. `app/templates/colaboradores/partials/botao_painel_situacional.html:23`, `:26`, `:39`.

## 6. Fechamento

Os dois formulários preservam ação, método POST, CSRF, competência, empresa, texto e confirmação. A rotina de confirmação continua chamando o envio após aceite. `app/templates/ponto/fechamento.html:89`, `:100`, `app/templates/core/_dialogo.html:237`.

A execução pelo navegador permanece [nao verificado].

## 7. Testes recalibrados [nao verificado]

O122 conserva comparações de bytes, DOM, atributos de filtro e estilo calculado. A comparação continua usando uma origem congelada independente. `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:79`, `:84`, `:239`, `:262`, `:404`.

O defeito plantado em Tipos passou a alterar a altura mínima e exige que a comparação acuse `height`. `app/escala/tests/test_o122_etapa1_barra_em_tipos.py:203`, `:210`.

**Fila 1.** No Retrato da Folha, a prova de estrangulamento aceita que apenas a altura da barra aumente. Com a altura mínima nova, esse caso pode deixar de demonstrar a sensibilidade de `amassadas`. A asserção continua existente, mas sua mordida isolada permanece [nao verificado]. `app/folha/tests/test_retrato_folha_smoke_chromium.py:361`, `:454`.

## 8. Teste novo [nao verificado]

A guarda percorre os HTML de `templates` e os CSS de `static/css`. As duas exceções declaradas são identificadas nominalmente. `app/core/tests/test_pilula_uma_medida.py:20`, `:21`, `:42`, `:54`.

Cinco defeitos que passariam pela guarda, por leitura do código:

| Defeito plantado | Brecha |
|---|---|
| `FONT-SIZE:12px` numa pílula | Regex sensível a maiúsculas. |
| `/* comentário */ padding:20px` em estilo inline | Regex exige início ou ponto e vírgula seguido de espaços. |
| `font-size:12px` no `span.rot-parado` interno | Leitor verifica a peça e descendentes `b`, mas não esse descendente. |
| `.rot-parado{font-size:12px}` | Seletor sem uma das classes procuradas. |
| `elemento.style.setProperty('padding','20px')` | Busca JavaScript restrita a atribuições `.style.propriedade =`. |

`app/core/tests/test_pilula_uma_medida.py:17`, `:18`, `:29`, `:46`, `:50`.

As cinco telas exigidas estão na lista. A prova exige pelo menos um botão visível em cada uma e informa os botões divergentes. `app/core/tests/test_pilula_uma_medida.py:135`, `:140`, `:143`.

**Fila 2.** O teste do input acrescenta um campo sem tipo explícito, que já recebia a família pela regra anterior de texto. Falta uma testemunha para a ampliação efetiva a tipos como hora e arquivo. `app/core/tests/test_pilula_uma_medida.py:140`, `app/static/css/hasner-ponto.css:307`.

## 9. Subida

- HTML antigo com CSS novo mantém as medidas inline que tinham precedência.
- HTML novo com CSS antigo mantém destinos e manipuladores. APK legado e PWA-A em zero ficam temporariamente visíveis.
- O novo ícone é um ramo de comparação de string em template Django. Nenhuma tag, filtro ou URL nova foi acrescentada por ele.

`app/static/css/hasner-ponto.css:538`, `:543`, `app/templates/core/_barra_gestao.html:68`, `app/templates/core/_icone_barra.html:8`, `app/colaboradores/views.py:2890`.

**Fila 3.** A compatibilidade visual das combinações temporárias, especialmente em largura estreita, ainda precisa da medição prevista. [nao verificado]

## 10. Proibido dos três avais

Transcrição literal das proibições do anexo `x_2`, com conferência do código:

| Proibição | Verificação |
|---|---|
| mudar numero, cor, filtro, destino ou direito | Preservados nos caminhos examinados. `app/colaboradores/views.py:2874`, `:2909`. |
| mexer em botao comum, tabela, menu do alto ou no aplicativo do colab | A herança geral de família é autorizada pelo terceiro aval. Há mudança de forma nas peças apontadas no bloqueio 1. `app/static/css/hasner-ponto.css:56`, `:538`. |
| tamanho proprio por tela | Há as duas exceções autorizadas em Contas. `app/templates/core/config/contas_setores.html:20`, `:45`. |
| migration | Ausente do diff fornecido. |
| voltar botao a span, porque o teclado precisa dele | Botões preservados. `app/templates/chamados/painel_gestao.html:46`, `app/templates/chamados/partials/_lista_resumo.html:62`. |
| mudar cor, numero, filtro ou direito | Preservados nos caminhos examinados. `app/colaboradores/services/uniformes.py:251`, `app/templates/ponto/fechamento.html:67`. |
| trocar botao tela por tela | Família centralizada. `app/static/css/hasner-ponto.css:56`. |
| mudar o botao de bater ponto alem da letra | Declarações próprias preservadas. Medição [nao verificado]. `app/templates/ponto/bater_ponto_v2.html:26`. |
| mexer no app nativo | Ausente do diff fornecido. |

**L12 cumprida.** O texto contém precisamente a regra de preservação de letra, tamanho e cor e a exigência de foto de antes e depois quando a troca obriga mudança de aparência. `app/docs/LEIS-UI.md:203`.

A cópia não possui metadados Git acessíveis. A certificação independente do hash e da contagem de linhas permanece [nao verificado]. Pista, fotografias e suíte inteira permanecem pendências de certificação, sem integrar os cinco bloqueios. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 01:45 · sessao a8d9673b7ba9 · TROCA-DE-POSTO-SEM-VINCULO · leitura · origem=Code

RESUMO: achado | proximo: C — decidir com o dono a preservação da fase além dos 31 dias | onde: app/escala/folgas.py:767

## 1. Mesma classe?

**Não, quanto aos achados que bloquearam as três leituras.**

| Laudo | Trecho |
|---|---|
| x_1 | “O bloqueio é de aderência à borda expressamente aprovada.” `app/escala/folgas.py:767-769` |
| x_2 | “B2 — Manual — Curado pela recusa conservadora autorizada na opção 1.” `app/escala/folgas.py:765-769` |
| x_3 | “B1 [...] classe ESTRUTURA; regressão criada pela volta 2.” Refere-se aos homônimos na gaveta. `app/colaboradores/services/vinculo.py:1252` |

O F1 de x_3 e o bloqueio de x_1 tratam **da mesma condição**. A divergência passou de fila a bloqueio após a emenda do dono. `app/escala/folgas.py:767-769`

## 2. O que protege a segunda condição?

Protege contra a migração de uma referência manual para fora do sucessor recém-criado, inclusive para outro vínculo futuro que tenha sua própria fase. `app/escala/folgas.py:767-777`

Retirada somente essa condição, para uma folga distante e sem outros vetos:

| Cenário | Resultado |
|---|---|
| Futuro existente cobre o dia | Migra o mesmo PK para esse futuro, se o destino estiver livre. `app/escala/folgas.py:725-748` |
| Nenhum vínculo cobre | Recusa com “Folga sem vínculo de destino disponível.” `app/escala/folgas.py:731-742,776-777` |
| `novo` é `None` e futuro cobre | Migra igualmente para o futuro existente. `app/colaboradores/services/vinculo.py:1257-1267`, `app/escala/folgas.py:775-777` |
| Destino já possui folga | Recusa por destino ocupado, desfazendo o ato. `app/escala/folgas.py:729-742,776-777` |

A folga conserva data, tipo e PK. A recusa desfaz inclusive a mudança da ficha. `app/escala/folgas.py:746-755`, `app/colaboradores/views.py:444-457,842-875,1702-1725`

### A sequência de dias pode mudar

**Sim.** Existe um contraexemplo aritmético à retirada isolada da condição.

Considere o início da troca em 29/12, manual em 15/02 e vínculo futuro 12x36 cobrindo fevereiro, com âncora em 27/12 e sem fotografia própria em fevereiro.

| Dia | Futuro antes da migração | Futuro após receber a manual |
|---|---|---|
| 14/02 | Folga | Trabalho |
| 15/02 | Trabalho | Folga |
| 16/02 | Folga | Trabalho |

A derivação decorre da fotografia mensal vencer a âncora. A regeneração utiliza essa resposta para gravar as células geradas. `app/escala/models.py:1553-1568,1624-1637`, `app/ponto/portas/celula.py:362-383`

Isso independe de nascer um sucessor. O futuro pode receber diretamente a folga quando `novo` é `None`. `app/escala/folgas.py:770-777`

O contraexemplo é de leitura estática. Execução do cenário e ocorrência em produção [nao verificado].

## 3. A lei responde?

### Primeiro aval, borda (2) integral

> a) O vinculo novo herda a data de fim do atual, se houver. b) Vinculo que ja comeca amanha ou depois so troca o posto, e o novo termina na vespera dele; duas trocas no mesmo dia dao um vinculo so. c) Dia editado a mao, de amanha em diante, guarda o conteudo e passa a apontar para o vinculo novo; folga lancada a mao tambem segue a pessoa. d) Falhou um lado, nada grava, nem a ficha. e) Sem vinculo, grava so a ficha, como hoje. f) Tirar a pessoa do posto nao mexe no vinculo e mantem o aviso de hoje. g) Um relogio so, o dia local, para a ficha, o vinculo e o historico.

Fonte: `x_4_avais.txt:6`, anexo fornecido. Registro desse aval na cópia [nao verificado].

| Lei | Responde à decisão? |
|---|---|
| Primeiro aval, itens (1) e (2) | **Não.** Exige preservar a fase, transportar a manual e conservar os futuros declarados. O contraexemplo mostra conflito entre essas exigências. `x_4_avais.txt:5-6`, `app/escala/models.py:1553-1637` |
| Emenda — “quando ha folga a mao a 31 dias ou menos” | **Não resolve o conflito de fase.** Autoriza expressamente a recusa dentro dos 31 dias. `x_4_avais.txt:22` |
| LEI-AKITA 9 — “ESCOPO DO AVAL E' LITERAL” | **Sim, quanto ao limite da autorização.** A segunda condição ultrapassa a emenda. `CLAUDE.md:31-32` |
| PRINCÍPIO — “Bloqueiam a regressao criada pela volta [...] Duvida bloqueia.” | **Sim, quanto ao pouso.** Retirar a condição sem preservar a fase pode introduzir outra regressão. `CLAUDE.md:166-171` | [nao verificado]
| PARADA 2 — “regra de negocio fora do pedido” | **Sim, quanto à necessidade de palavra nova.** Estender a recusa ou aceitar mudança de fase exige decidir qual obrigação prevalece. `CLAUDE.md:193-196` |
| PARADA 5 — “Bug PROVADO com mais de uma cura: aplica a mais RESTRITIVA [...] `!` so se cair no item 2.” | **Não.** A autonomia técnica tem o limite expresso da PARADA 2. `.claude/skills/paradas-e-avais/SKILL.md:33-39`, `app/docs/LEIS.md:110` |
| Folga da pessoa-dia — “A folga lancada A MAO [...] vale sempre -- e da pessoa” | **Não.** Determina a titularidade da folga, mas não resolve a preservação da sequência do vínculo que a recebe. `app/ponto/precedencia.py:254-269` |
| L-020, célula soberana | **Não.** Protege o dia e seus marcos gravados. A própria troca regenera células futuras pela fotografia alterada. `app/docs/LEIS.md:71`, `app/ponto/portas/celula.py:362-383` |
| L-022 — “a PARIDADE DA FOTO vence a ancora” | **Não.** Confirma precisamente o risco de mudança de fase. `app/docs/LEIS.md:73` |
| LACO-MEDE-IMPACTO — “Abaixo de 10 colabs e sem dinheiro errado ja exportado [...] respeitados [...] os bloqueios e portoes vigentes” | **Não.** Permite reduzir alcance pelo impacto, subordinado aos bloqueios e ao escopo literal. `CLAUDE.md:250-253` |

## 4. Decisão C

Nenhuma das leis examinadas decide qual das duas obrigações deve prevalecer quando transportar a folga distante altera a fase do futuro. Manter a condição excede o corte literal. Retirá-la isoladamente pode alterar a sequência já declarada. `CLAUDE.md:31-32,166-171`, `app/escala/models.py:1553-1637`

A medida fornecida é de **0 em 561 pessoas** hoje. Impacto financeiro efetivo [nao verificado]. `x_6_medida_de_hoje.txt:3-4`

**Pergunta ao dono**

> Hoje são 0 de 561 pessoas atingidas.  
> Mantemos a recusa distante, ao custo de impedir uma troca que poderia seguir?  
> Ou retiramos a recusa, aceitando que a folga migrada possa mudar a sequência de trabalho do vínculo futuro?  
> A segunda opção exige nova volta e prova da fase. `app/escala/folgas.py:767-777`, `app/escala/models.py:1624-1637`

PERGUNTAS DE LEI: 1

## 31/12 01:41 · sessao 3198dfaf2fcf · NUNCA-BATEU-NA-FOLHA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: corrigir o recorte empresarial da C5 | onde: app/folha/views_retrato.py:169

## Achados que bloqueiam

**B1 — A lista pode publicar a C5 de empresa excluída do universo visível.**

A empresa escolhida é consultada diretamente por `Empresa.objects.filter(pk=_eid)`, sem passar por `empresas_visiveis()`. Se possuir foto anterior, suas linhas e sua C5 entram no recorte. A gaveta, por sua vez, exige empresa visível. A nova informação pode aparecer na lista sem aparecer na gaveta da mesma pessoa. `app/folha/views_retrato.py:155,169,203,210`; `app/colaboradores/views.py:1127,1221`; `app/colaboradores/queries.py:83`.

Existe produtor para esse estado. Uma empresa pode ser desativada pelo cadastro depois da lavra da foto. Ocorrência em produção [nao verificado]. `app/colaboradores/views.py:600,640`; `app/colaboradores/services/estrutura.py:88-103`.

**B2 — Após transferência, o responsável da mesma linha pode mudar conforme a seleção de empresas.**

A transferência modifica a empresa atual do colaborador. A foto anterior continua pertencendo à empresa de origem até ser refeita. A C5 consulta a empresa atual, e a marca procura cobertura somente pelo identificador da pessoa. `app/colaboradores/views.py:1681-1682`; `app/folha/management/commands/lavrar_retrato_folha.py:85-110`; `app/escala/services/cadastro_realidade.py:166-176`; `app/folha/retrato_folha.py:526`.

Consequência demonstrável pelo caminho de produção, considerando uma transferência de A para B com foto ainda em A:

- Recorte A: Sem ação disponível.
- Recorte Todas, incluindo B com linhas: Admin.
- Gaveta: procura exclusivamente a foto de B.

A responsabilidade da mesma linha passa a depender da presença de outra empresa no recorte. O caso de transferência antes da relavra já é contemplado por teste existente. `app/folha/views_retrato.py:203-210`; `app/colaboradores/views.py:1220-1224`; `app/folha/tests/test_retrato_por_fato.py:243-251`. Ocorrência no dado raspado [nao verificado].

## 1. O predicado

Cumpre literalmente o item (1) para a foto regularmente produzida.

| Caso | Resultado |
|---|---|
| Sem ação disponível, com dias passados integralmente cobertos | Admin. `app/folha/retrato_folha.py:519-528` |
| Um dia passado fora da cobertura | Sem ação disponível. `app/folha/retrato_folha.py:526` |
| Sem datas ou sem dias passados em `dias_sem_porta` | Sem marca. `app/folha/retrato_folha.py:519-522` |
| Parte dos dias com o colaborador | Fica no grupo da ação publicada. `app/folha/fora_da_folha.py:100-117` |
| Sem porta e com dias sem leitura | Grupo E, Sem leitura (sistema), portanto sem marca. `app/folha/fora_da_folha.py:117`; `app/folha/retrato_folha.py:235-236,519` |
| Desligado | Excluído pela C5. `app/escala/services/cadastro_realidade.py:171-176` |

A comparação das datas é textual. Uma data não ISO pode ser ignorada ou impedir indevidamente a cobertura. O produtor usa ISO, inclusive na documentação do formato gravado. Dado antigo fora desse formato [nao verificado]. `app/folha/retrato_folha.py:500-520`; `app/folha/portas_retencao.py:411`; `app/folha/models.py:439`.

## 2. O dono gravado

| Consumidor | Resultado da conferência |
|---|---|
| Lavra da noite | Produz o fio original. `app/folha/retrato_folha.py:1489-1513` |
| Vigia | Lê linha sem marca e continua reconhecendo o encaminhamento pela C5. `app/folha/vigia_retido_calado.py:71-91` |
| Fechamento mensal antigo | Lê o fechamento e seu juiz próprio. `app/ponto/views.py:993-1030` |
| Central | Lê o contexto dos chamados. `app/chamados/views.py:846-875` |
| Resolver | Lê sua fila lavrada ou viva. `app/chamados/views_resolver.py:433-449` |
| Folha | Admin, com frase e endereço autorizado. `app/folha/views_gestao.py:38-44`; `app/templates/folha/_gestao_lista.html:41` |
| Retrato antigo | LED Admin pela carga marcada. `app/folha/views_retrato.py:313-344` |
| PDF do Retrato | Admin na ordenação e na coluna do responsável. `app/folha/views_retrato.py:435-439,479-490` |
| Raio-X | LED Admin e recorte comum. `app/folha/views_retrato.py:559-579` |
| Cartões da Gestão de Campo | Continuam lendo o fio dos chamados e suas exigências. `app/core/views_gestao_campo.py:95-107,203-205` |
| Gaveta | Admin pela marca recalculada, sujeito aos achados B1 e B2. `app/colaboradores/views.py:1224-1229` |

A divergência entre Admin na lista e fio `ninguem` na foto é a emenda expressamente autorizada. O juiz diário conserva sua resposta. `x_2_aval.txt:5-8`; `app/folha/retrato_folha.py:481-495,552-562`.

## 3. O vazamento

A marca é escrita em um novo dicionário e contém lista de dias também nova. As estruturas internas da foto são somente lidas no caminho acrescentado. `app/folha/retrato_folha.py:515,520,528`.

Os rótulos da gaveta modificam o dicionário `dias` recém-montado. `app/folha/retrato_folha.py:1233-1245,1285-1290`.

Os escritores da foto continuam recebendo linhas de `montar_linhas`. A projeção marcada segue para contextos HTML e PDF. O PDF persiste sua trilha de emissão, com filtros e contagens, sem gravar `_c5`. `app/folha/management/commands/lavrar_retrato_folha.py:110,173-190`; `app/folha/views_retrato.py:515-519`; `app/relatorios/pdf_base.py:162-175`.

Não identifiquei reaproveitamento da marca entre pedidos pelos consumidores examinados. `app/folha/views_retrato.py:203-210`; `app/colaboradores/views.py:1220-1224`.

## 4. As empresas

O recorte Todas passa as empresas com fotos contendo linhas. A gaveta passa a empresa atual da pessoa. `app/folha/views_retrato.py:210`; `app/colaboradores/views.py:1224`.

Essa diferença produz os bloqueios B1 e B2. O dado fornecido não informa empresas invisíveis nem transferências [nao verificado].

## 5. A leitura única

- Uma chamada à autoridade C5 quando existe candidata, zero quando não existe. `app/folha/retrato_folha.py:518-524`.
- Zero consultas adicionais por chamada de `dono_da_linha`. Ela lê o fio e consulta mapas em memória. `app/folha/retrato_folha.py:552-562`; `app/chamados/services/tarefa_do_dia.py:1264-1269`.
- Para 750 linhas, há 750 avaliações no máximo, mais o custo de copiar e comparar as datas. A leitura da C5 custa até `1 + 2 × empresas`: empresas, células por empresa e desligados em lote por empresa. `app/folha/retrato_folha.py:515-528`; `app/escala/services/cadastro_realidade.py:166-176`; `app/colaboradores/services/desligamento.py:48-52`.

Com quatro empresas, o limite estrutural é de nove consultas adicionais. Latência e quantidade efetiva de consultas [nao verificado].

## 6. A gaveta

A frase substitui Sem porta nos dois lugares dos dias marcados. Hoje fica fora da marca. O link C5 é publicado uma vez, em O que destrava. `app/folha/retrato_folha.py:520,1285-1290,1362-1363`; `app/templates/folha/_retrato_o_que_fazer.html:37,46,91-95`.

Para linhas sem marca, os ramos anteriores conservam a ordem e os textos. `app/folha/retrato_folha.py:1278-1291`; `app/templates/folha/_retrato_o_que_fazer.html:46`.

Com aviso cadastral no mesmo dia, o texto detalhado do aviso permanece depois da frase C5. Entretanto, o resumo **O que destrava** perde a discriminação anterior dos avisos e das datas. É o item F1 da fila. `app/folha/retrato_folha.py:1282-1290,1346-1363`.

## 7. O direito

A lista condiciona o endereço a `ver_cadastro`. A frase permanece visível com `ver_folha`. `app/folha/views_gestao.py:31-33,342`; `app/templates/folha/_gestao_lista.html:41`.

A gaveta exige `ver_cadastro` para entrar e exige também `ver_folha` para apresentar o Retrato. A ficha cobra a mesma permissão cadastral. Portanto, o caminho normal autorizado não entrega um link proibido ao leitor. `app/colaboradores/views.py:1118-1127,1157-1162,564-568`.

A recusa dessas duas portas é, respectivamente, HTTP 404 e redirecionamento ao painel. `app/colaboradores/views.py:1160,567`.

## 8. O ciclo de import

A cadeia acrescentada termina em `cadastro_realidade.py`, cujo único import de topo é `BytesIO`. As dependências da C5 de modelos e janelas são locais às funções. `app/colaboradores/views.py:30`; `app/folha/retrato_folha.py:26-27`; `app/escala/services/cadastro_realidade.py:9,156-165`.

Não encontrei ciclo novo de importação estática pelos pontos de entrada examinados. Inicialização efetiva de `manage.py`, cron, saas_ui e saas_core [nao verificado].

Os templates verificam a presença de `c5` e `retrato_c5` antes de acessar seus campos. O processo Python anterior é compatível estaticamente com o template novo. HTTP 200 durante a troca [nao verificado]. `app/templates/folha/_gestao_lista.html:41`; `app/templates/folha/_retrato_o_que_fazer.html:37,46`.

## 9. Os contadores

A entrega enumera corretamente os grupos afetados. A precisão necessária é a seguinte:

- Admin ganha pessoas e Sem ação disponível perde as mesmas pessoas. A pílula Sem ação disponível pode desaparecer da Folha se zerar e estiver desligada. `app/folha/retrato_folha.py:1128-1133`.
- Falta resolver, Motivo, Dias, paginação e total filtrado podem mudar quando condicionados ao responsável. O universo total da competência permanece. `app/folha/retrato_folha.py:987-989,1118-1137`; `app/folha/views_gestao.py:103-138`.
- PDF, Raio-X e modo Colunas acompanham a composição do recorte. `app/folha/views_retrato.py:461-474,571-594`; `app/folha/services/gestao_fechamento.py:65-76`.
- A ordenação comum da Folha utiliza balde, saldo e identificador. A ordenação por responsável é a do PDF. `app/folha/retrato_folha.py:914-919`; `app/folha/views_retrato.py:432-439`.
- O vigia continua usando presença da pessoa na C5, com sua regra anterior de encaminhamento. `app/folha/vigia_retido_calado.py:71-91`.

**Medida fornecida:** 18 sairiam de Sem ação disponível, sendo 17 da emp2 e uma da emp3. Ficaria `col304`, com quatro dias fora da cobertura e motivo `furo_espelho`. A referência correta do anexo é `x_5_medida.txt:8-29`. Resultado depois do pouso [nao verificado]. [nao verificado]

## 10. O proibido e os testes [nao verificado]

| Proibido do aval | Conferência |
|---|---|
| Gravar decisão | Marca transitória. `app/folha/retrato_folha.py:515-529` |
| Criar pergunta para quem nunca usou o app | A mudança somente consulta a C5. `app/escala/services/cadastro_realidade.py:166-177` |
| Mexer em `resolver_dia_oferecido` | Função fora do diff. `app/colaboradores/services/calendario.py:101` |
| Motor | A C5 consulta vereditos lavrados. `app/escala/services/cadastro_realidade.py:169-170` |

**Cinco defeitos que escapariam dos testes novos, por inspeção estática:** [nao verificado]

| Defeito | Sítio |
|---|---|
| Admitir linha com dono Colab ou Sem leitura | `app/folha/retrato_folha.py:519` |
| Cruzar cobertura entre empresas após transferência | `app/folha/retrato_folha.py:526` |
| Remover a marca na projeção do Retrato antigo | `app/folha/views_retrato.py:337` |
| Remover a marca na projeção do Raio-X | `app/folha/views_retrato.py:571` |
| Consultar a C5 duas vezes na gaveta | `app/colaboradores/views.py:1224` |

Os testes acrescentados usam candidatas de uma única empresa, com fio `ninguem`, sem cobrir essas situações. `app/folha/tests/test_gestao_folha.py:98-185`. Mordida efetiva [nao verificado].

## Fila — 3 itens

1. Preservar a discriminação de avisos cadastrais no resumo O que destrava quando houver marca C5. `app/folha/retrato_folha.py:1346-1363`.
2. Corrigir a incompatibilidade do auxiliar de testes `abrir_gaveta`. Ele executa somente o bloco da view em um ambiente sem `marcar_c5`, produzindo um `NameError` previsível pela leitura. `app/folha/tests/test_os6_botao_do_dia_c5.py:24-35,64`; `app/folha/tests/test_os6_botao_do_dia_c6.py:128`; `app/colaboradores/views.py:1224`. Execução [nao verificado].
3. Ampliar a cobertura dos testes pelos cinco defeitos identificados acima. `app/folha/tests/test_gestao_folha.py:92-185`.

A pista, as fotos, a medida após o pouso e a suíte inteira continuam pendentes [nao verificado]. A cópia não contém metadados Git acessíveis para confirmar o HEAD [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 01:39 · sessao a4b972b7d248 · TROCA-DE-POSTO-SEM-VINCULO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 9 | proximo: devolver a divergencia da emenda ao chat | onde: app/escala/folgas.py:767

## 1. B1 de x_4 — CURADO

As duas saídas normais de `levar_vinculo_para_posto` devolvem texto. As recusas levantam exceção. `app/colaboradores/services/vinculo.py:1238-1294`, `app/colaboradores/services/aviso_posto.py:27-29`.

| Entrada | Tratamento do texto vazio |
|---|---|
| Ficha/Vínculos | `app/colaboradores/views.py:494-499` |
| Gaveta individual e coletiva | `sorted(avisos)` seguido de `if aviso`, em `app/colaboradores/views.py:876` |
| Admissão inicial | Tem gravação e confirmação próprias, sem consumir esse retorno, em `app/colaboradores/views.py:1464-1510` |
| Transferência | `if aviso`, em `app/colaboradores/views.py:1727-1730` |

Nenhum dos consumidores compara o retorno com `None`. O envelope também só emite aviso quando existe mensagem. `app/core/respostas.py:195-206`.

## 2. O teste novo — MORDE [nao verificado]

Por leitura, cai pelo motivo certo ao restaurar o `None`.

- Dora tem escala no Sul e precisa levá-la ao Norte.
- Elis já tem escala no Norte. Tem vínculo, porém nenhum vínculo a levar.
- O `update(nome=dora.nome)` cria o empate real no banco. `app/colaboradores/tests/test_gaveta_do_posto.py:225-235`.

Sem a cura, a ordenação compara texto com `None` no segundo elemento dos pares e produz `TypeError`. `app/colaboradores/services/vinculo.py:1252`, `app/colaboradores/views.py:876`.

Execução do RED nesta árvore [nao verificado].

## 3. Homônimos com dois avisos — FILA 1

As duas frases aparecem, ambas com o mesmo nome. Mesmo quando os textos são diferentes, falta matrícula ou outro identificador que associe cada aviso à pessoa. A tabela possui matrícula, mas os avisos usam somente o nome. `app/colaboradores/views.py:861,876`, `app/templates/colaboradores/partials/painel_posto.html:57`.

É fila. Incidência em produção [nao verificado].

## 4. Emenda da folga à mão — BLOQUEIO 1

A recusa autorizada funciona para as folgas manuais da fotografia do vínculo atual, inclusive nos limites de 31 dias contados da data de início da troca. A guarda antecede as gravações. `app/escala/folgas.py:764-770`.

A exceção desfaz o ato inteiro nas três portas, inclusive a ficha e as pessoas anteriores do lote. `app/colaboradores/views.py:444-457,842-875,1702-1725`.

A frase orienta corrigir lançamento errado no Plano de folgas e preservar a folga verdadeira, aguardando o prazo. `app/escala/folgas.py:769`.

**Divergência comprovada.** Existe uma segunda condição:

```python
(f.data >= inicio and (not novo or not vinculo_cobre_a_data(novo, f.data)))
```

Ela recusa mesmo além de 31 dias. Pode inclusive recusar quando existe vínculo futuro apto, pois `novo` pode ser `None`. `app/escala/folgas.py:767-769`, `app/colaboradores/services/vinculo.py:1260-1267`.

O próprio teste exige a recusa de uma folga em 15/02/2027, a 48 dias do início da troca. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:212-227`.

A emenda autorizou somente a recusa a 31 dias ou menos. A segunda condição permanece fora desse corte. Além disso, a guarda examina somente folgas do vínculo atual, deixando de examinar aquelas vinculadas exclusivamente aos futuros. `app/escala/folgas.py:765-768`.

**Impacto:** x_4 informa uma pessoa em 561 para os vetos combinados. Para o veto excedente, entre zero e uma pessoa nesse universo. A incidência individualizada [nao verificado].

O aval manda devolver divergência ao chat. O bloqueio é de aderência à borda expressamente aprovada.

## 5. Escopo da última volta — CONFERIDO

Os oito hashes dos arquivos de x_1 coincidem com a cópia. Reverter em memória exclusivamente as linhas de `vinculo.py:1252` e `test_gaveta_do_posto.py:230` reproduz os dois hashes anteriores informados em x_2.

Alterações adicionais fora dos oito arquivos [nao verificado], pois a cópia não contém metadados Git.

## 6. Proibido de x_5

| Proibição literal | Veredito |
|---|---|
| gravar qualquer um dos 71 sem o meu ! | Nenhum tratamento coletivo dos 71 no diff. Gravação em produção [nao verificado]. |
| mexer em dia anterior a troca pelas tres portas | O corte é amanhã e a seleção de células começa nele. `app/colaboradores/services/vinculo.py:1253,1272,1285-1289` |
| juiz novo | Reutiliza o juiz de vigência e a chave de feriado. `app/colaboradores/services/vinculo.py:1243-1247,1279,1286` |
| lista nova | Ausente nos oito arquivos conferidos de x_1. |
| migration | Ausente nos oito arquivos conferidos de x_1. |
| motor | Ausente nos oito arquivos conferidos de x_1. |
| mensagem a colaborador ou ao DP | As frases são respostas ao administrador que executou o ato. `app/colaboradores/views.py:494,876,1730` |

## 7. Testes — lacunas [nao verificado]

As provas cobrem vigências, fotografia, fase, células, atomicidade, competência entregue e navegador. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:97-267`.

Cinco defeitos candidatos a passar pelas provas lidas:

1. Deduplicar pares idênticos de homônimos, deixando apenas um aviso. `app/colaboradores/views.py:876`.
2. Exibir também o prefixo de nome quando o aviso é vazio. `app/colaboradores/tests/test_gaveta_do_posto.py:231-235`.
3. Recusar somente até 30 dias no lado passado da janela. A prova cobre ontem e +31, mas não −31. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:212`.
4. Perder o tipo da folga de calendário durante a cópia. A prova compara datas. `app/escala/folgas.py:771-774`, `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:159-160`.
5. Omitir o identificador do vínculo fechado na trilha. A prova confere autor, vínculo anterior e início. `app/colaboradores/services/vinculo.py:1282-1284`, `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:241`.

Sobrevivência efetiva à suíte inteira [nao verificado]. [nao verificado]

## Saldo

Além dos homônimos, permanecem os oito itens herdados de x_4, F2–F9, sem nova alteração nos arquivos conferidos.

- Cisão desnecessária — `app/colaboradores/services/vinculo.py:1246-1267`.
- Recusas técnicas — `app/colaboradores/services/vinculo.py:1249,1292`.
- Ponto dobrado — `app/colaboradores/views.py:818`.
- Geradora fechada em dia editado — `app/ponto/portas/celula.py:330-358`.
- Ordem de travas — `app/colaboradores/services/vinculo.py:216`.
- Trilha incompleta do fechamento — `app/colaboradores/services/vinculo.py:1272,1282-1284`.
- Custo dos recálculos — `app/ponto/portas/celula.py:383-386`.
- Prova retirada de vínculo sem posto — `app/colaboradores/services/aviso_posto.py:7`.

Pista, suíte do comboio e leitura final do opus [nao verificado], sem bloqueio adicional nesta releitura. [nao verificado]

**Ao dono:** mantém-se a recusa fora dos 31 dias, estendendo expressamente a emenda, ou prevalece seu limite literal? `app/escala/folgas.py:767-769`.

PERGUNTAS DE LEI: 1

## 31/12 01:36 · sessao 5f20f0384bd2 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e medir no Chromium | onde: app/core/tests/test_pilula_uma_medida.py:105

Diff entregue na cópia, sem commit. A execução isolada da guarda encontrou 45 violações na BASE e nenhuma após a cura. Seis mutações em memória provocaram falhas na guarda. A certificação permanece com o Code. `app/core/tests/test_pilula_uma_medida.py:40`

## Decisões

| Decisão | Implementação |
|---|---|
| P-1, P-2 | Medida única de 26 px, altura mínima, letra 11, folga lateral 10 e 30 px com ponteiro principal de toque. `app/static/css/hasner-ponto.css:538` |
| P-3 | Especificidade suficiente para os dois submits do Fechamento. `app/templates/ponto/fechamento.html:95`, `:106` |
| P-4 | Retirada da duplicação. As duas cascas carregam o CSS ponto na linha 17. O login carrega somente o CSS UI e não usa as classes examinadas. `app/templates/login.html:8` |
| P-5 | Medidas locais retiradas. Preservadas as exceções de quebra em Contas e setores. `app/templates/core/config/contas_setores.html:19`, `:20`, `:45` |
| P-6 | Uniformes no fim de Atalhos, com o dicionário do serviço acrescido do ícone. `app/colaboradores/views.py:2909`, `app/templates/core/_icone_barra.html:8` |
| P-7 | APK legado e PWA-A permanecem no HTML, com classe condicional. A igualdade com a legenda continua exigida. `app/colaboradores/views.py:2890`, `:2893`, `app/colaboradores/tests/test_situacional_um_montador.py:251` |
| P-8, P-9 | Quebra exterior permitida e classe de ocultação definida no CSS. Compatibilidade visual no navegador [nao verificado]. `app/templates/colaboradores/partials/painel_situacional.html:228`, `app/static/css/hasner-ponto.css:543` |
| P-10 | Retratos O122 recalibrados nos dois lados. Novo defeito de altura mínima de 27 px. `app/escala/tests/test_o122_etapa1_barra_em_tipos.py:203` |
| P-11, P-12 | Guarda de medida, família e peso. Regra central com peso 600 no rótulo e 700 no número. `app/core/tests/test_pilula_uma_medida.py:40`, `app/static/css/hasner-ponto.css:538` |
| P-13 | A BASE já apresentava 12 px no nome e 10 px na empresa. Retirada a família duplicada do botão de linha. `app/templates/chamados/partials/_lista_resumo.html:31`, `:33`, `:66` |
| P-14, P-18 | Botão situacional com SVG e classe de atalho nas três superfícies. `app/templates/colaboradores/partials/botao_painel_situacional.html:3`, `app/colaboradores/views.py:135` |
| P-15 | Estimativa de 1.802 px para os 1.826 disponíveis, incluindo o acréscimo de aproximadamente 18 px das Últimas batidas. Medição real [nao verificado]. |
| P-16 | Seletor de tipo `button, input`, somente com `font-family: inherit`. As declarações posteriores examinadas também usam `inherit`. `app/static/css/hasner-ponto.css:56`, `:322`, `:334`, `:381` |
| P-17, P-19 | Provas das cinco telas, da precedência da classe e da caixa do botão de bater ponto escritas. Execução [nao verificado]. `app/core/tests/test_pilula_uma_medida.py:133`, `:136` |
| P-20 | Cascas próprias relacionadas abaixo. |
| P-21 | `app/docs/LEIS-UI.md` reservado à sessão. |

## Conta de linhas

|  | Acrescentadas | Teto |
|---|---:|---:|
| Produto | 61 | 95 |
| Testes, bruto | 197 | | [nao verificado]
| Testes, descontando 22 substituições exclusivamente de medida, números do retrato e comentários antigos | **175** | 175 | [nao verificado]

Contagem pelo `git diff --numstat` da BASE e pelas 162 linhas do novo arquivo `app/core/tests/test_pilula_uma_medida.py:1`.

Os testes antigos recalibrados foram os retratos O122, seus números de bytes e os comentários da prova do Retrato da Folha. `app/colaboradores/tests/o122_antes/painel_barra_bloco.html:6`, `app/colaboradores/tests/o122_antes/core/_barra_gestao.html:38`, `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:242`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:84`

## Nove defeitos a plantar

| Defeito | Caso que deve acusar |
|---|---|
| 1. Repetir padding ou peso correto dentro da peça | Guarda, `app/core/tests/test_pilula_uma_medida.py:40` |
| 2. Escrever `min-height:27px` no atalho | O122, `app/escala/tests/test_o122_etapa1_barra_em_tipos.py:203` |
| 3. Voltar à altura fixa de 30 px | Fileira e texto longo, `app/core/tests/test_pilula_uma_medida.py:105`, `:127` |
| 4. Trocar `pointer` por `any-pointer` | Guarda e toque, `app/core/tests/test_pilula_uma_medida.py:66`, `:127` |
| 5. Retirar a especificidade dos submits | Envios do Fechamento, `app/core/tests/test_pilula_uma_medida.py:157` |
| 6. Recolocar Uniformes em Operação | `app/colaboradores/tests/test_uniformes.py:339` |
| 7. Ocultar APK legado mesmo quando positivo | Ciclo 0→1→0, `app/core/tests/test_pilula_uma_medida.py:119` |
| 8. Apagar a herança geral de família | Cinco telas, `app/core/tests/test_pilula_uma_medida.py:136` |
| 9. Voltar a linha da Central para 13 px | Prova de estilo, `app/chamados/tests/test_smoke_central_limpa.py:197` |

## Cascas próprias

- `app/templates/login.html:2`
- `app/templates/core/painel_tv.html:2`
- `app/templates/core/gate_admin_mobile.html:2`
- `app/templates/core/gate_android.html:2`
- `app/templates/core/gate_apk.html:2`
- `app/templates/core/csrf_failure.html:2`
- `app/templates/core/landing.html:2`
- `app/templates/core/onboarding.html:2`
- `app/templates/core/privacidade.html:2`
- `app/templates/tenants/painel.html:2`
- `app/templates/chamados/verificar_pdf.html:2`
- `app/templates/holerite/verificar.html:7`
- `app/templates/holerite/comprovante.html:9`
- `app/templates/holerite/lista_entrega.html:9`

**Pendência de certificação:** Chromium e `django.template` indisponíveis neste ambiente. Medições, fotografias, RED de navegador e quantidade de eventuais exceções de `select` e `textarea` ficam [nao verificado]. A lista da Central já declarava os tamanhos solicitados na BASE, portanto seu RED dimensional anterior não pode ser afirmado. `app/templates/chamados/partials/_lista_resumo.html:33`, `:66`

A suíte não foi executada. O Fechamento exige a leitura final pelo rito de mão única, conforme o brief. [nao verificado]

## 31/12 01:28 · sessao dcbd191fa989 · NUNCA-BATEU-NA-FOLHA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/folha/retrato_folha.py:513

**Cura escrita na cópia, sem commit.** Conferência estática concluída. RED, mutantes e suíte [nao verificado], conforme o rito solicitado. [nao verificado]

## Entrega N-1 a N-10

| Decisão | Implementação |
|---|---|
| N-1 | `marcar_c5` anota `_c5` em cópias das linhas. `app/folha/retrato_folha.py:513-529` |
| N-2 | Exige dias passados, dono sem ação disponível e cobertura integral pela C5. `app/folha/retrato_folha.py:519-526` |
| N-3 | Uma leitura por carga quando existem candidatas, com empresas e dia recebidos da borda. `app/folha/retrato_folha.py:523-524` |
| N-4 | Frase e endereço retornados por `acao('C5', ...)`. `app/folha/retrato_folha.py:527-528` |
| N-5 | Marca aplicada antes do filtro. Admin passa pelo leitor comum do responsável, LED, pílulas, PDF e Raio-X. `app/folha/views_retrato.py:210`, `app/folha/retrato_folha.py:552` |
| N-6 | Frase abaixo do responsável, com link condicionado a `ver_cadastro`. `app/templates/folha/_gestao_lista.html:41` |
| N-7 | Gaveta reutiliza a função. Os dois rótulos diários recebem a frase nos dias cobertos, com um link C5 no bloco O que destrava. `app/colaboradores/views.py:1224`, `app/folha/retrato_folha.py:1285-1290,1362`, `app/templates/folha/_retrato_o_que_fazer.html:37,46` |
| N-8 | Lavra, vigia, retenção, TXT, oferta do Resolver dia, juiz diário e legenda preservados. `app/folha/management/commands/lavrar_retrato_folha.py:188`, `app/folha/vigia_retido_calado.py:71-91`, `app/colaboradores/services/calendario.py:101`, `app/chamados/services/tarefa_do_dia.py:1317`, `app/folha/retrato_folha.py:1385` |
| N-9 | Import no topo. A C5 importa somente `BytesIO` no escopo do módulo. As referências de retorno à Folha são locais a uma função, portanto não fecham ciclo durante o import. `app/folha/retrato_folha.py:26`, `app/escala/services/cadastro_realidade.py:9,650-652`. Verificação em execução [nao verificado]. |
| N-10 | Templates condicionam a apresentação à presença da marca. Compatibilidade estática com o processo anterior. `app/templates/folha/_gestao_lista.html:41`, `app/templates/folha/_retrato_o_que_fazer.html:37,46`. HTTP 200 [nao verificado]. |

## Teto

Medido por `git diff --numstat` contra `b3ceaa677c88de6fbe2fd4979fe822ad67e1a34d`.

| Categoria | Linhas acrescentadas | Teto |
|---|---:|---:|
| Produto | 41 | 50 |
| Testes | 100 | 100 | [nao verificado]

`git diff --check` sem apontamentos. HEAD conferido na base solicitada.

## Contadores da N-8

| Contador | Efeito |
|---|---|
| Responsável / Depende de | Admin ganha N. Sem ação disponível perde N. `app/folha/retrato_folha.py:1053-1059,1128-1129` |
| Pílulas condicionadas ao responsável | Números do recorte de Falta resolver, Motivo e Dias podem mudar. `app/folha/retrato_folha.py:1099-1137` |
| Lista, paginação e filtro universal | Quantidade de pessoas do recorte por responsável pode mudar. `app/folha/views_gestao.py:103-138`, `app/folha/views_retrato.py:289` |
| Colunas da Folha | Quantidade de pessoas no recorte por responsável. `app/folha/services/gestao_fechamento.py:65-76`, `app/folha/views_gestao.py:184-195` |
| PDF e Raio-X | Contadores de responsável, quantidade de pessoas e grupos do recorte. `app/folha/views_retrato.py:461-474,571-594` |

**Medida fornecida em produção**

18 pessoas sairiam de Sem ação disponível. Uma permaneceria, `col304`, com quatro de quatro dias fora da C5, motivo `furo_espelho`. `x_3_medida.txt:8-29`.

Resultado após pouso [nao verificado]. [nao verificado]

## Oito defeitos a plantar

Todos os testes estão em `app/folha/tests/test_gestao_folha.py:92-185`, com relógio congelado.

| # | Sítio e trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|---|
| 1 | `retrato_folha.py:552` — `return 'admin'` na condição da marca | `return 'sem_acao_disponivel'` | `test_a_origem_linha_pilula_filtro_gaveta_pdf` |
| 2 | `retrato_folha.py:526` — `passados <= {d.isoformat() for d in cobertura.get(linha['colab'], ())}` | Trocar `<=` por `&` | `test_b_c_fora_da_lista_e_sem_dias` |
| 3 | `retrato_folha.py:521` — `if passados:` | `if True:` | `test_b_c_fora_da_lista_e_sem_dias` |
| 4 | `retrato_folha.py:520` — `d < hoje_iso` | `d <= hoje_iso` | `test_d_e_passados_mais_hoje_so_hoje_e_desligado` |
| 5 | `retrato_folha.py:526` — `if passados <= ...` | Aceitar também `linha['colab'] not in cobertura` por `or` | `test_d_e_passados_mais_hoje_so_hoje_e_desligado` |
| 6 | `retrato_folha.py:524` — `cobertura = cadastro_realidade.colabs_nunca_bateu(empresas, hoje)` | Mover a chamada para dentro do laço de candidatas | `test_f_leitura_unica_por_carga_e_zero_sem_candidatas` |
| 7 | `retrato_folha.py:515` — `linhas = [dict(linha) for linha in linhas]` | `linhas = list(linhas)` | `test_g_h_vigia_e_foto_intactos` |
| 8 | `templates/folha/_gestao_lista.html:41` — `{% if abre_pessoa %}` dentro do bloco C5 | `{% if l.c5 %}` | `test_i_sem_ver_cadastro_frase_sem_endereco` |

Mordida efetiva dos oito mutantes [nao verificado].

**PERGUNTAS DE LEI: 0**

## 31/12 01:23 · sessao 17ee2626e2fb · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: achado | proximo: construir após as duas fatias antecedentes, com RED primeiro | onde: app/templates/ponto/ausencias.html:13

## 1. JÁ FAZ?

A leitura distingue os valores declarados no CSS dos estilos locais que vencem a cascata. As dimensões efetivamente medidas no navegador estão [nao verificado].

| Medida | Painel Situacional | Ausências | Central |
|---|---|---|---|
| (a) Barra | Peça da casa. Quadros com padding 6×10, canto 8, borda `#e2e8f0`. `app/templates/colaboradores/partials/painel_situacional.html:228`, `app/templates/core/_barra_gestao.html:63-68`. | Barra própria, gap 6, margem inferior 8, sem quadros. `app/templates/ponto/ausencias.html:20-27,49-69`. | Cópia dos quadros da casa, mesmas medidas. `app/templates/chamados/painel_gestao.html:41-53,94-142`. |
| (b) Pílula | 30 px, letra 11, peso 600, lateral 12, gap 6. Atalho com padding próprio 5×10. `app/static/css/hasner-ponto.css:535`, `app/templates/core/_barra_gestao.html:68`. | Letra 11, peso 600, padding 4×12, borda 2, canto 999, altura automática. `app/templates/ponto/ausencias.html:20-27`. | Pílula de 30 px da casa, mas gap local 5 vence o 6. `app/templates/chamados/painel_gestao.html:49-128`, `app/static/css/hasner-ponto.css:535`. |
| (c) Campo | Já atende integralmente. `app/templates/colaboradores/partials/painel_situacional.html:233-251`. | Letra correta, padding menor e borda diferente. `app/templates/ponto/ausencias.html:74-100`. | Letra correta, padding maior, canto e borda diferentes. `app/templates/chamados/painel_gestao.html:147-205`. |
| (d) Tabela | Letra 12, padding vertical 8 no corpo, altura variável. `app/templates/colaboradores/partials/painel_situacional.html:285-297`, `app/templates/colaboradores/partials/_ps_linha.html:5-20`. | `.hx-table`, letra 11, altura declarada 28. Cabeçalho sobrescrito, conforme abaixo. `app/templates/ponto/ausencias.html:13,131`. | Resumo em grid; lista detalhada usa `.hx-table` com medidas locais. `app/templates/chamados/painel_gestao.html:263`, `app/templates/chamados/partials/_lista_resumo.html:30-46`, `app/templates/chamados/partials/_lista_chamados.html:15-27,45-69`. |
| (e) Título | Falta na página inicial da equipe. `app/templates/core/dashboard2.html:94-102`. | `span`, 14 px, peso 700, `#0f172a`. `app/templates/ponto/ausencias.html:39`. | `h1`, efetivamente 18 px, peso 600, margem inferior 4. `app/templates/chamados/painel_gestao.html:13`, `app/static/css/hasner-ponto.css:296`. |
| (f) Azul | Pílulas seguem a barra; abas usam azul próprio e paginação também. `app/templates/core/_barra_gestao.html:68`, `app/templates/colaboradores/partials/painel_situacional.html:255-261`. | Lançar, Aprovar lote e Filtrar recebem `--hp-blue`. `app/templates/ponto/ausencias.html:45,95,120`, `app/static/css/hasner-ponto.css:368-382`. | Nova recebe `--hp-blue`, links genéricos também. `app/templates/chamados/painel_gestao.html:15`, `app/static/css/hasner-ponto.css:302,368-382`. |

O azul canônico é `#0078d4`. O título canônico usa `--hp-text`, que vale `#1a1a2e`. `app/static/css/hasner-ponto.css:18,35,296,302`.

**Cabeçalho de Ausências — achado da observação 1.**

| Propriedade | Regra `.hx-table` | Ausências |
|---|---|---|
| Fundo | `#f4f7fc` | `#fff` |
| Camada | 2 | 5 |
| Sombra inferior | Sem declaração própria | `0 1px 0 #e2e8f0` |
| Letra | 10, peso 700, maiúsculas | Herda da classe |
| Altura declarada | 28 px | Herda da classe |
| Hover | `#eaf0fb` | O seletor global com `:hover` ainda vence |

Fontes: `app/static/css/hasner-ponto.css:418-456`, `app/templates/ponto/ausencias.html:13`.

O Situacional deve receber a aparência declarada pela classe. O aval preserva expressamente a tabela de Ausências, incluindo seu tratamento local (x_1_aval.txt:9,12).

A fatia 1 ainda deverá fornecer a medida de 26 px e a família herdada. Sua implementação nesta cópia está [nao verificado].

## 2. QUEM MAIS LÊ

### CSS

Proponho duas classes novas, `.hx-campo-filtro` e `.hx-table-modelo`, compartilhando nesta última as declarações visuais necessárias de `.hx-table`. Manter os seletores de ordenação e paginação vinculados à classe existente. `app/static/css/hasner-ponto.css:306-339,418-456`, `app/static/js/hasner-table.js:359-366`.

Modificar os seletores globais de `input` e `select` alcançaria formulários fora das três telas. O título e o azul já têm regra central, portanto dispensam alteração de sua declaração. `app/static/css/hasner-ponto.css:296,302,306-339,368-382`.

**Censo de `.hx-table`**, caminhos relativos a `app/templates/`:

| Diretório | Arquivos e linhas |
|---|---|
| `chamados/partials/` | `tabela_chamados.html:5`, `_he_da_central.html:4`, `_lista_chamados.html:15` |
| `core/` | `log_auditoria.html:42`, `dashboard_supervisor.html:37,59,81,107` |
| `core/config/` | `contas_setores.html:8-12,36-39`, `_contas_setores_atividades.html:14`, `parametros.html:26`, `saude.html:25`, `feriados.html:32`, `sindicatos.html:11`, `carga_semanal.html:12`, `aplicacoes.html:75` |
| `ferias/` | `agendar_lote.html:32`, `cancelar_admin_massa.html:35`, `solicitacoes.html:7`, `saldo.html:54`, `_secao_colab.html:112` |
| `relatorios/` | `ferias_vencendo.html:28`, `inconsistencias.html:24`, `horas_mes.html:46`, `atestados_lote.html:58`, `ranking_furos.html:52`, `absenteismo.html:24`, `beneficios_consolidado.html:47`, `extrato_parcial.html:47`, `atestados.html:26`, `afastados.html:22` |
| `ponto/` | `fechamento.html:259`, `ausencias.html:131`, `flip_fila.html:7`, `motivos_retratacao.html:17`, `importar_aej.html:35`, `historico_atestados.html:32`, `batidas_offline_pendentes.html:39`, `gestao_he_periodo_previa.html:42`, `turnos_abertos.html:66`, `tipos_ausencia.html:29`, `fila_justificativas.html:86` |
| `colaboradores/` | `pracas.html:15`, `beneficios_colaborador.html:16`, `linhas_transporte.html:45`, `empresas.html:15`, `conta_bancaria_historico.html:16`, `gestao_usuarios.html:14`, `fila_solicitacoes_beneficio.html:39`, `configuracao_va.html:45`, `editar.html:185`, `vincular.html:52` |
| `colaboradores/partials/` | `_postos_tabela.html:2`, `_lista_tabela.html:2` |
| `colaboradores/uniformes/` | `_gaveta.html:8`, `_pecas.html:16`, `lista.html:15` |
| `folha/` | `_rescisao_lista.html:4`, `historico_exportacoes.html:7`, `_rescisao_emissoes.html:3`, `rubricas_quadro.html:35,68`, `_gestao_lista.html:22`, `_retrato_lista.html:23`, `integracoes_lista.html:15`, `_rescisao_posicao.html:46`, `_gestao_colunas.html:62`, `_gestao_txts.html:4` |
| `holerite/` | `confirmacao.html:20`, `lista_dp.html:46` |

Testes que nomeiam a classe: [nao verificado]

- `app/chamados/tests/test_atalho_he_na_central.py:629`.
- `app/folha/tests/test_smoke_gestao_folha.py:1160-1172`.

Todos esses consumidores podem receber mudanças indevidas se forem alterados os valores da classe existente. As sobrescritas efetivas de cada consumidor estão [nao verificado].

### Peça `_barra_gestao.html`

Includes encontrados, caminhos relativos a `app/templates/`:

- `chamados/resolver.html:34-35`.
- `colaboradores/partials/_vinculo_barra.html:2`.
- `colaboradores/partials/painel_situacional.html:228`.
- `colaboradores/uniformes/lista.html:6`.
- `core/config/_contas_setores_contas.html:37`.
- `core/config/contas_setores.html:47`.
- `core/painel_campo.html:16`.
- `escala/tipos_lista.html:20`.
- `folha/_gestao_barra.html:10`.
- `folha/_retrato_barra.html:121`.
- `holerite/_barra_holerite.html:7`.

Referências diretas à peça nos testes: [nao verificado]

- `app/chamados/tests/test_e3_r3_c6_sem_banco.py:425`.
- `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:3,85,510-512`.
- `app/colaboradores/tests/test_uniformes.py:319-320`.
- `app/escala/tests/test_o122_etapa1_barra_em_tipos.py:6`.
- `app/folha/tests/test_retrato_folha_duas_cascas.py:9,26`.
- `app/folha/tests/test_retrato_folha_quadros.py:1106`.
- `app/folha/tests/test_smoke_gestao_folha.py:1144`.
- `app/holerite/tests/test_selo_barra_drawer.py:315,374,386,396`.

## 3. A BARRA COM LINK

A peça percorre os quadros e itens recebidos. A pílula comum sai como `span`, com `hx-stat hx-stat-fx`, classe adicional opcional, `active` conforme seleção, atributos do montador, `title` e navegação por `onclick` quando há endereço. O número sai em `<b>`, peso 700. `app/templates/core/_barra_gestao.html:63-68`.

O ramo `resolver_controles` pode emitir `button type="button"` com `data-navegar-lista`, número, texto do número e os estados de espera. Atalhos já admitem link ou botão. `app/templates/core/_barra_gestao.html:12-56,68`.

| Cor | Fundo | Borda | Texto |
|---|---|---|---|
| Cinza | `#f8fafc` | `#e2e8f0` | `#475569` |
| Amarelo | `#fffbeb` | `#fde68a` | `#92400e` |
| Verde | `#f0fdf4` | `#bbf7d0` | `#166534` | [nao verificado]
| Vermelho | `#fef2f2` | `#fecaca` | `#b91c1c` |
| Azul | `#eff6ff` | `#bfdbfe` | `#1e40af` |

Fonte da paleta: `app/templates/core/_barra_gestao.html:68`.

**Menor alteração proposta:** aceitar `it.pilula_link` quando houver `it.href`. Acrescentar um ramo com `<a href="…">` completo, preservando atributos, classes, seleção, ícone, rótulo, número e estilo da pílula. O ramo existente fica literalmente como está quando a opção falta. A própria peça documenta a importância das tags completas. `app/templates/core/_barra_gestao.html:42-49,68`.

### O122

`app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py` tem várias provas distintas:

- Linhas 216-223, presença de 9 pílulas e 5 atalhos na fixture.
- Linhas 225-259, caracterização histórica dos bytes brutos e sem espaços entre tags.
- Linhas 262-289, comparação canônica do DOM.
- Linhas 382-402, presença de 10 pílulas e 6 atalhos na rota real desta base.
- Linhas 152-175,404-441, comparação no Chromium de geometria e 15 propriedades de estilo, além da tag.
- Linhas 444-535, contextos Holerite e exaustivo, com igualdade exata do HTML renderizado.
- Linhas 547-633, ramos adicionais de atributos, ícones e botões.

A opção nova ficará fora dos contextos atuais. O teste precisa exercitar explicitamente o link opt-in. O O122 também não guarda `font-family`, gap, line-height ou valores absolutos de CSS quando ambos os lados recebem a mesma folha modificada. `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:152-175,509-535`.

## 4. AUSÊNCIAS

A rota é `/ponto/ausencias/`. O universo comum contém mês, ano, datas válidas `de/ate`, registro normalizado, colaborador e tipo quando presentes. `app/ponto/urls.py:54`, `app/ponto/views.py:2222-2265,2379`.

Na tabela abaixo, `Q` representa `q_universo`, `E` o efeito válido escolhido e `S` o status válido escolhido.

| Contador | Endereço relativo | Número | Cor atual | Cor da casa pelo aval | Onde |
|---|---|---|---|---|---|
| Todos | `?Q[&efeito=E]` | `count_total` | Cinza `#f1f5f9` | Cinza | `app/templates/ponto/ausencias.html:50-52` |
| Pendente | `?Q&status=pendente[&efeito=E]` | `count_pendente` | Amarelo `#fef3c7` | Amarelo | `app/templates/ponto/ausencias.html:54-56` |
| Aprovada | `?Q&status=aprovada[&efeito=E]` | `count_aprovada` | Verde `#dcfce7` | Verde | `app/templates/ponto/ausencias.html:58-60` |
| Rejeitada | `?Q&status=rejeitada[&efeito=E]` | `count_rejeitada` | Vermelho `#fee2e2` | Vermelho | `app/templates/ponto/ausencias.html:62-64` |
| Abona | `?Q&efeito=abona[&status=S]` | `cnt.abona` | Verde `#dcfce7` | Verde | `app/templates/ponto/ausencias.html:67` |
| Desconta | `?Q&efeito=desconta[&status=S]` | `cnt.desconta` | Vermelho `#fee2e2` | Vermelho | `app/templates/ponto/ausencias.html:68` |
| Suprime | `?Q&efeito=suprime[&status=S]` | `cnt.suprime` | Cinza `#f1f5f9` | Cinza | `app/templates/ponto/ausencias.html:69` |

Cores atuais e seleção: `app/templates/ponto/ausencias.html:20-27`. Cores de destino: `app/templates/core/_barra_gestao.html:68`, x_1_aval.txt:12.

Os quatro contadores de Status são calculados sobre o recorte por Efeito. Os três de Efeito são calculados sobre o recorte por Status. A lista aplica ambos. Status e efeito desconhecidos são descartados antes dessa composição. `app/ponto/views.py:2271-2330,2375-2379`.

Todos fica ativo quando não existe status escolhido. Os demais ficam ativos pela igualdade da chave correspondente. O clique repetido em Efeito mantém sua seleção. `app/templates/ponto/ausencias.html:50-69`.

Os valores numéricos de produção estão [nao verificado].

### Teclado e navegação

Os sete elementos atuais são âncoras reais, com `href`, sem navegação JavaScript necessária. A mesma semântica permite Tab, Enter, menu de contexto e abertura em outra aba. `app/templates/ponto/ausencias.html:50-69`. Comprovação no navegador [nao verificado].

### Campos e título

| Campo | Letra | Padding | Canto | Borda |
|---|---:|---|---:|---|
| De, Até, Registro | 12 | 3×6 | 6 | `#e2e8f0` |
| Colaborador, Tipo | 12 | 3×6 | 6 | `#e2e8f0` |
| Busca local | 12 | 3×10 | 999 | `#e2e8f0` |

Fontes: `app/templates/ponto/ausencias.html:74-94,97-100`.

O título atual é `span` com texto Ausências. O mês aparece separadamente em `strong`, letra 13 e azul. Proposta de trocar somente o elemento do título por `h1`, preservando o mês. `app/templates/ponto/ausencias.html:39-41`, `app/static/css/hasner-ponto.css:296`.

### Testes que localizam os contadores [nao verificado]

`app/core/tests/test_smoke_clique_ausencia_efeito.py`:

| Linha | Localizador |
|---|---|
| 48 | `.chip-efeito strong`, três números em ordem |
| 49 | `.status-card.aprovada:not(.chip-efeito) strong`, número de Aprovada |
| 50 | `.chip-efeito.ativo`, lê primeira palavra do texto |
| 213-214 | Asserções dos números e efeito ativo |
| 222-224 | Asserções após retirada de linha pelo filtro |
| 251-256 | Formulário preserva Status e Efeito |

Localizadores novos devem ler os links da barra, o `<b>` e `.active`. As asserções existentes permanecem. `app/templates/core/_barra_gestao.html:68`.

`app/ponto/tests/test_ausencia_efeito_pelo_estado.py`:

| Linha | Leitura do contador |
|---|---|
| 57-58 | Parser exige tag `a`, classe `status-card` e captura `href` |
| 70-79 | Captura primeira palavra do texto e último inteiro |
| 114-125 | Faz GET no próprio endereço extraído |
| 150,185-186 | Localiza Abona e demais efeitos pelo rótulo |
| 191-201,208-209 | Confere número, endereço e lista, inclusive zero |
| 339-347 | Sete links e datas preservadas |
| 354-366 | Registro e descarte de data inválida |
| 385-424 | Combinação de Status e Efeito, partições e filtro inválido |
| 432-449 | 24 requisições, cada uma conferindo os sete links |
| 477-483 | Catálogo, chips e coluna |

Basta adaptar a identificação do elemento na linha 57. O parser já acumula texto dos descendentes. `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:57-79`.

Outro resultado encontrado foi o stub `chipAtivo`, sem seletor de contador, em `app/core/tests/test_smoke_chromium_interceptacao.py:29,212`. Outros localizadores específicos dos sete contadores [nao verificado].

## 5. PAINEL SITUACIONAL

A tabela principal sequer tem classe atualmente. Tem `border-collapse:collapse`, largura 100%, letra 12, cabeçalho `#f1f5f9`, texto `#475569`, peso 600 e padding 5×10. Cada célula do corpo escreve padding 8×10. `app/templates/colaboradores/partials/painel_situacional.html:285-299`, `app/templates/colaboradores/partials/_ps_linha.html:5-20`.

Os ícones de GPS chegam a 20 px. A altura da linha atual varia com o conteúdo. `app/templates/colaboradores/partials/_ps_linha.html:15-18`. Altura real [nao verificado].

A classe `.hx-table-modelo` deve entrar na tabela principal e compartilhar letra, altura, padding e aparência do cabeçalho. Retirar as medidas inline correspondentes das dez colunas e das respectivas células. Preservar os seletores `data-key`, alinhamentos, cores dos estados e a classe `ps-row`. `app/templates/colaboradores/partials/painel_situacional.html:285-302`, `app/templates/colaboradores/partials/_ps_linha.html:1-20`.

A classe `.hx-table` acionaria código genérico de inicialização, ordenação e potencial paginação. Os cabeçalhos do Situacional devem ficar sem os seletores de cursor e hover de ordenação. `app/static/js/hasner-table.js:54,199-215,359-366`, `app/static/css/hasner-ponto.css:440-456`.

### Paginação

A função já:

- Mede a primeira `tr.ps-row`, o cabeçalho, a altura disponível e o deslocamento da tabela.
- Divide o espaço disponível pela altura medida da linha, arredondando para baixo e respeitando mínimo de cinco pessoas.

`app/templates/colaboradores/partials/painel_situacional.html:78-92`.

O paginador utiliza essa quantidade para calcular o intervalo `1-N de total`. Durante a carga, distingue ainda o universo do servidor. Ao receber novos lotes, reaplica filtros preservando a página. `app/templates/colaboradores/partials/painel_situacional.html:114-155`.

Portanto, basta a altura nova passar a vencer. O número exato de pessoas que caberá a 1920 e 1366 está [nao verificado].

A carga inicial e os lotes usam `_ps_linha.html`, respectivamente em `app/templates/colaboradores/partials/painel_situacional.html:302` e `app/templates/colaboradores/partials/_ps_lote.html:11`.

### Gavetas

| Hospedeiro | Include |
|---|---|
| Central | `app/templates/chamados/painel_gestao.html:111` |
| Vínculos | `app/templates/colaboradores/vincular.html:25` |
| Painel Operacional | `app/templates/core/painel_operacional.html:139` |

Os três incluem `botao_painel_situacional.html`, cuja janela busca a rota do mesmo fragmento. `app/templates/colaboradores/partials/botao_painel_situacional.html:2,23-32`, `app/colaboradores/urls.py:91`, `app/colaboradores/views.py:3054`.

### Título e rolagem

Inserir `h1` com Painel Situacional dentro de `#painel-aninhado`, imediatamente antes de `#painel-aninhado-corpo`. Esse ponto está dentro do ramo staff. `app/templates/core/dashboard2.html:76,94-102`.

O grid conserva `height:calc(100vh - 66px)`. O cabeçalho ocupa espaço dentro do card flexível e o corpo mantém `flex:1;overflow-y:auto`. Essa estrutura evita adicionar altura externa ao grid. A prova de ausência de nova rolagem está [nao verificado]. `app/templates/core/dashboard2.html:94-102`.

O colaborador tem template próprio e a gaveta recebe diretamente o fragmento. Assim, nenhum deles recebe o novo título. `app/core/views.py:281-282`, `app/colaboradores/views.py:3054`.

## 6. CENTRAL

| Filtro | Hoje | Item (c) |
|---|---|---|
| Busca `q` | 12, 6×12, canto 8, `#e2e8f0` | 12, 5×10, canto 6, `#cbd5e1` |
| Urgência | 12, 6×10, canto 8, `#e2e8f0` | 12, 5×8, canto 6, `#cbd5e1` |
| Empresa | 12, 6×10, canto 8, `#e2e8f0` | Idem |
| Praça | 12, 6×10, canto 8, `#e2e8f0` | Idem |

Fontes: `app/templates/chamados/painel_gestao.html:147-153,176-182,189-205`, `app/templates/colaboradores/partials/painel_situacional.html:233-251`.

Os campos ocultos conservam estado, e os controles de ação e colunas ficam como estão. `app/templates/chamados/painel_gestao.html:154-175,209-255`.

O título já recebe o `h1` canônico. A classe `.hx-title` tem declaração em `hasner-ui.css`, que essa casca não carrega. `app/templates/chamados/painel_gestao.html:13`, `app/templates/base.html:17`, `app/static/css/hasner-ui.css:1386`.

## 7. AS DUAS CASCAS

| Tela | Casca | Prova |
|---|---|---|
| Painel na inicial | `base.html` | `app/templates/core/dashboard2.html:1` |
| Ausências | `base.html` | `app/templates/ponto/ausencias.html:1` |
| Central | `base.html` | `app/templates/chamados/painel_gestao.html:1` |
| Painel em gaveta | Fragmento, na casca do hospedeiro | `app/colaboradores/views.py:3054` |

Vincular e Painel Operacional também estendem `base.html`. `app/templates/colaboradores/vincular.html:1`, `app/templates/core/painel_operacional.html:1`.

As duas cascas carregam `hasner-ponto.css` na linha 17. Ambas carregam o JS de tabela. `app/templates/base.html:84`, `app/templates/base_app.html:78`.

A prova pelo grafo de includes atende ao rito de front, combinada com a ausência de mudanças nos consumidores antigos da peça. Execução da prova [nao verificado]. `.claude/skills/front-ui/SKILL.md:15-17`.

## 8. A TRAVA

A última lei da cópia é **L11**, sobre a medida única dos ícones de estado do espelho. `

[truncado em 20000 de 30502 caracteres]

_9080 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
