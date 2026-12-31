# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 01:28** · publicado em **31/12/2026 01:33** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 31/12 01:20 · sessao 6652cac8c790 · - · - · origem=Ronald (tmux)

**Item 2.** Censo da barra e dos leitores de `.hx-table` enviado ao agente principal. A proposta é `.hx-campo-filtro` e `.hx-table-modelo`, compartilhando as propriedades visuais da tabela e mantendo as regras interativas no seletor existente. O `h1` e `--hp-blue` já existem, enquanto `.hx-title` tem medidas próprias em `app/static/css/hasner-ui.css:1386`. Referências principais em `app/static/css/hasner-ponto.css:296-335,368-385,418-455`.

**Item 10.** A sobreposição identificada da CENTRAL-DE-ACAO-LISTA-F5 está em `app/templates/chamados/painel_gestao.html`, conforme `app/docs/CORTES.md:3832-3835,3986-3993`. VINCULAR-UI usa a barra e a janela compartilhada, conforme `app/docs/CORTES.md:4105-4114` e `app/templates/colaboradores/vincular.html:24-33`. A fatia 1 lista quatro arquivos de produto em comum, o teste O122 e futura alteração em LEIS-UI.md no anexo x_4. Diffs concorrentes e cortes posteriores ao fim desta cópia [nao verificado].

**Item 11.** Os 23 destinos do menu estão em `app/templates/base.html:129-199,220-223,238-251,268-269`. O registro das outras 20 telas, com as diferenças verificáveis e referências individuais, foi enviado ao agente principal. A rota de Holerites renderiza `app/templates/holerite/matriz_dp.html`, conforme `app/holerite/views.py:96`. Medidas computadas em navegador [nao verificado].

Nenhum arquivo alterado.

## 31/12 01:18 · sessao d95442597147 · - · - · origem=Ronald (tmux)

**Painel Situacional**

- Barra compartilhada incluída em `app/templates/colaboradores/partials/painel_situacional.html:228`. As listas de período, empresa e praça já atendem integralmente ao item (c), assim como a busca com folga lateral de 10 px. `app/templates/colaboradores/partials/painel_situacional.html:233,238,244,250-251`.
- Tabela sem classe, fonte 12 px, bordas colapsadas, cabeçalho cinza `#f1f5f9`, texto `#475569`, peso 600 e padding 5×10. Corpo com padding 8×10, ícones GPS de até 20 px e sem altura fixa. Altura real [nao verificado]. `app/templates/colaboradores/partials/painel_situacional.html:285-299`, `app/templates/colaboradores/partials/_ps_linha.html:5-20`.
- Proposta de classe `.hx-table-situacional` para compartilhar as medidas visuais da `.hx-table`, excluindo os seletores de cursor e realce interativo dos cabeçalhos. Remover medidas inline dos `td` e `th`, mantendo alinhamentos, cores e eventos particulares. `app/static/css/hasner-ponto.css:418-461`.
- `.hx-table` dispararia a inicialização genérica no carregamento. `app/static/js/hasner-table.js:359-367`.
- A paginação existente mede primeira linha, cabeçalho, `clientHeight` e posição da tabela, divide o espaço pela altura da linha e arredonda para baixo, com mínimo de cinco. O rótulo acompanha os índices e informa o total disponível, incluindo o universo do servidor durante a chegada dos lotes. `app/templates/colaboradores/partials/painel_situacional.html:78-92,125-155`.
- A tabela reaparece nos lotes pelo mesmo partial `_ps_linha.html`, com reaplicação do filtro e conservação da página. `app/templates/colaboradores/partials/painel_situacional.html:114-123,302`, `app/templates/colaboradores/partials/_ps_lote.html:11`.
- Central, Vincular e Painel Operacional incluem o mesmo botão/modal, cujo corpo busca a mesma rota do Painel. `app/templates/chamados/painel_gestao.html:111`, `app/templates/colaboradores/vincular.html:25`, `app/templates/core/painel_operacional.html:139`, `app/templates/colaboradores/partials/botao_painel_situacional.html:23-32`, `app/colaboradores/views.py:3054`.
- O `h1` cabe dentro de `#painel-aninhado`, antes de `#painel-aninhado-corpo`, no ramo staff. O grid mantém sua altura e o título consome espaço interno do corpo flexível, medido pelo paginador. A gaveta carrega apenas o partial, e o colaborador tem template próprio. Ausência efetiva de rolagem nova [nao verificado]. `app/templates/core/dashboard2.html:76,94-106`, `app/core/views.py:281-282`.
- Preservar literalmente `class="ps-row"` exigida pelos testes de lote, usando a classe nova na tabela. `app/colaboradores/tests/test_selo_lotes_x_paginador.py:79-103`.

**Central**

- `h1.hx-title` recebe efetivamente a regra geral de 18 px, peso 600 e margem inferior 4 px. A classe `.hx-title` está em outro CSS, que esta casca não carrega. `app/templates/chamados/painel_gestao.html:13`, `app/static/css/hasner-ponto.css:7,35,296`, `app/static/css/hasner-ui.css:1386`, `app/templates/base.html:17`.
- Busca `q` com 12 px, 6×12, canto 8, borda `#e2e8f0`. Urgência, empresa e praça com 12 px, 6×10, canto 8 e mesma borda. Todos requerem correção de folga, canto e borda. `app/templates/chamados/painel_gestao.html:147-153,176-182,189-195,199-205`.
- Os filtros hidden conservam estado e os demais botões da toolbar são controles de ação. `app/templates/chamados/painel_gestao.html:154-175,209-255`.
- Barra com quadros copiados de padding 6×10, canto 8 e gap 5. Pílulas recebem `.hx-stat` de 30 px/11 px/600 e padding horizontal 12, com gap 5 particular. `app/templates/chamados/painel_gestao.html:41-53,94-110,104-105,122-142`, `app/static/css/hasner-ponto.css:535`.
- Resumo por pessoa é grid, com nome 12 e empresa 10 nesta cópia. A lista detalhada é `.hx-table`, porém sobrescreve o cabeçalho com 11 px, peso 600, cor `#64748b` e padding 4×8, salvo Msgs 5×10. Altura real [nao verificado]. Ambas ficam fora dessa intervenção conforme aval (4). `app/templates/chamados/partials/_lista_resumo.html:30-46,66`, `app/templates/chamados/partials/_lista_chamados.html:15-27,45-69`, `app/templates/chamados/painel_gestao.html:263`.
- Azul principal `+ Nova` usa `--hp-blue`, `#0078d4`. Links genéricos seguem a regra `a` da folha. `app/templates/chamados/painel_gestao.html:15`, `app/static/css/hasner-ponto.css:18,302,368-382`.

**Cascas**

As três telas têm `base.html`, pelas declarações explícitas em `app/templates/core/dashboard2.html:1`, `app/templates/ponto/ausencias.html:1` e `app/templates/chamados/painel_gestao.html:1`. Os demais hospedeiros da gaveta também estendem `base.html` nas linhas 1 de `app/templates/core/painel_operacional.html` e `app/templates/colaboradores/vincular.html`. A rota do Painel retorna fragmento independente. `app/colaboradores/views.py:3054`.

Ambas as cascas carregam o CSS comum na linha 17 e o JS de tabela em `app/templates/base.html:84`, `app/templates/base_app.html:78`. A escolha dinâmica pelo `base_tpl` existe em `app/core/context_processors.py:216`, porém essas telas não a usam. Prova de navegador nas duas cascas [nao verificado].

## 31/12 01:18 · sessao b5e2fe1bcf72 · - · - · origem=Ronald (tmux)

**Ausências** — os sete contadores permanecem links reais, com universo e filtros cumulativos já calculados em `app/ponto/views.py:2250–2265,2280–2330`. A alteração proposta usa os mesmos números, destinos e condições de seleção em dois quadros da peça compartilhada. `app/templates/ponto/ausencias.html:50–69`.

**Peça compartilhada** — acrescentar opção booleana `pilula_link` condicionada a `href`, com elemento `<a>` completo, preservando o HTML emitido pelos ramos existentes. `app/templates/core/_barra_gestao.html:42–49,68`.

**Achado de CSS** — o cabeçalho de Ausências tem fundo branco e `z-index:5`, definidos pelo estilo local, que vence o fundo `#f4f7fc` e `z-index:2` da classe comum. O hover global ainda é mais específico. `app/templates/ponto/ausencias.html:13`, `app/static/css/hasner-ponto.css:440–456`.

**Testes afetados** — localizadores dos três números de efeito, número aprovado e efeito ativo em `app/core/tests/test_smoke_clique_ausencia_efeito.py:48–50`; identificação das âncoras pelo parser em `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:57–79`. As asserções de contagem e identidade do universo permanecem pertinentes. `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:432–449`.

**O122** — igualdade exata nos contextos Holerite e exaustivo, mais caracterização histórica dos bytes e comparação de estilo computado no Painel. A opção de link exige caso positivo próprio, pois os contextos existentes não a exercitam. `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:225–289,404–441,475–535`.

Estimativa de 23–28 linhas de produto em Ausências, 4–8 na opção da peça e cinco alterações de localizador nos testes existentes [nao verificado]. Medidas reais do navegador e dados de produção [nao verificado]. [nao verificado]

Relatório detalhado, incluindo referências individuais dos sete contadores e dos testes, enviado à sessão principal. [nao verificado]

## 31/12 01:17 · sessao e86b8ef7d3bf · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: registrar saldo e seguir os portoes do PRONTO | onde: app/chamados/services/painel.py:235

## 1. MESMA CLASSE? Sim.

- **x_1, B1:** “O resultado combina o verbo anterior, por exemplo Validar, com o estado novo, Resolvido.” A divergência acontecia dentro do cartão. `app/chamados/services/painel.py:506-513` (versão anterior).
- **x_2, B1:** “A resposta entrega a contagem anterior na pílula e a lista posterior.” A divergência acontece entre o placar e os cartões. `app/chamados/services/painel.py:235-236,474-491,530-540`.

A classe é a inconsistência temporal entre leituras. Dispara o LAÇO por classe, mesmo com a redução de três bloqueios para um. `CLAUDE.md:222-225`.

## 2. O ACHADO É VERDADE? Sim.

| Instante | O que acontece | Código |
|---|---|---|
| T1 | A partição contabiliza o chamado em Decidir. | `painel.py:235-237`, `verbos.py:44-62` |
| T2 | Outro gestor encerra o chamado pela conversa, com autorização. | `views.py:1107-1110`, `fio.py:1269-1300` |
| T3 | A consulta dos cartões exclui o chamado encerrado, pois exige estado de cobrança. | `painel.py:332,474-475` |
| T4 | A resposta conserva a contagem de T1 e entrega a lista de T3. | `painel.py:530-540` |

Se era o único chamado, a pílula mostra **Decidir 1** e a lista mostra **Nenhum chamado nos filtros atuais**. `app/templates/chamados/painel_gestao.html:94-96,391-393`, `app/templates/chamados/partials/_lista_resumo.html:7,103`.

No histórico, o mesmo encerramento aparece corretamente como Registro, com estado Resolvido. `app/chamados/services/painel.py:318-319,478,520-525`.

Ocorrência efetiva dessa corrida em produção [nao verificado].

## 3. É REGRESSÃO DESTA PEÇA? Não.

| Comparação | Código no ar, x_5 | Código da peça |
|---|---|---|
| Partição | `painel.py:235` | `painel.py:235` |
| Consulta dos grupos | `painel.py:474`, quatro colunas | `painel.py:474-475`, sete colunas |
| Tratamento de nascimento concorrente | Entrava como Registro | Aguarda a próxima leitura, `painel.py:476-477` |

O intervalo lógico entre partição e agrupamento **foi mantido**. A volta eliminou a terceira leitura que buscava os detalhes separadamente e passou a usar os mesmos dados para contador individual e expandido. `x_3_diff.patch`, trecho de `painel.py:471-526`. [nao verificado]

A duração do intervalo em milissegundos [nao verificado].

A lista detalhada também lê a partição antes de contar e materializar os chamados. Conserva, inclusive, a possibilidade de combinar o verbo anterior com o estado posteriormente lido. `app/chamados/services/painel.py:235,359-380,399-400`.

## 4. O QUE A PESSOA VÊ E POR QUANTO TEMPO?

**A pílula pode se corrigir sozinha.** O navegador consulta o placar a cada 120 segundos, quando a aba está visível, e aceita as contagens de uma leitura mais recente. `app/templates/chamados/painel_gestao.html:332-363,376-382`.

- Com filtro que exige recálculo, a correção pode chegar no próximo ciclo de **120 segundos**. `app/chamados/views.py:993-1016`.
- Sem esses filtros, pode depender também da lavra periódica de **300 segundos**. A espera nominal é de até 420 segundos, desconsiderando atrasos de execução ou comunicação. `app/config/crons.py:436-437`, `app/chamados/views.py:995-1004`.

A lista é refeita por uma solicitação própria. No cenário específico do encerramento, ela já está correta. `app/templates/chamados/painel_gestao.html:430-445`.

Nenhum número errado é gravado pela montagem dessa resposta. A inconsistência fica no contexto renderizado. `app/chamados/services/painel.py:530-545`.

## 5. PELO PRINCÍPIO, SEGURA?

| Critério de `CLAUDE.md:166-170` | Veredito |
|---|---|
| Grava dinheiro errado | **Não.** A alteração monta dados de apresentação. `painel.py:474-545` |
| Mexe em competência exportada | **Não.** O caminho examinado é de consulta. `painel.py:474-545` |
| Corrompe ou mistura dado em silêncio | **Não.** Há uma contagem temporalmente defasada na tela. Contador individual, titular e detalhes provêm da mesma consulta. `painel.py:474-526` |
| Não tem volta | **Não.** Nova leitura atualiza a indicação. `painel_gestao.html:332-363,430-445` |
| Regressão criada pela volta | **Não.** As duas consultas já existiam em x_5. `painel.py:235,474` |
| Bug provado no caminho da fatia | **Prova insuficiente.** Existe escritor em porta de produção (`fio.py:1297-1300`), mas o teste apresentado injeta diretamente um UPDATE e verifica o histórico, sem verificar a divergência da pílula. `test_resumo_so_a_pagina.py:63-75`. Reprodução do achado pela porta ou por dado real [nao verificado]. | [nao verificado]
| Entrega obrigatória não cumprida | **Nenhum descumprimento demonstrado.** Existem provas escritas para o caso dos 47 chamados, gestos, estilos e foco. `test_smoke_central_limpa.py:23-79,176-219,226-258`. Execução, fotos, medidas de desempenho e suíte verde [nao verificado]. | [nao verificado]

O achado é procedente como possibilidade demonstrada pelo código. Sua classificação como bloqueio, feita em x_2, não satisfaz a prova exigida pelo corte. `CLAUDE.md:169-174`.

Colaboradores efetivamente atingidos pela corrida em produção [nao verificado]. O caminho examinado não altera minutos de folha. `app/chamados/services/painel.py:474-545`.

## 6. DESTINO

**DECIDIDO PELA LEI CLAUDE.md:166-174: opção (a), saldo na fila e a peça segue pelos portões obrigatórios | contestável.**

Nenhuma nova volta de produto ou teste é necessária por este achado. `CLAUDE.md:231-235`. [nao verificado]

**Linha de fila:** Unificar temporalmente a partição das pílulas e a leitura da lista, cobrindo encerramento concorrente nos modos resumo e detalhado. `app/chamados/services/painel.py:235,359-380,474`.

Os outros três itens de fila permanecem:

- F1 — Arquivado contado como Registro no cartão. `painel.py:478-491,521`.
- F2 — Resposta obsoleta do fio solicita atualização da lista. `painel_gestao.html:519-520`.
- F3 — Preservação do `scrollTop` numérico pode deslocar o cartão visível. `painel_gestao.html:308-318`.

## 7. ALGUM BLOQUEIO NOVO?

**Nenhum identificado na leitura.** A expansão é local, o juiz é reutilizado e a interceptação dos títulos foi removida. `app/templates/chamados/painel_gestao.html:385-389`, `app/chamados/services/painel.py:520-526`, `app/templates/chamados/partials/_lista_resumo.html:61-98`.

Os portões de desempenho, prova visual e suíte continuam exigíveis antes do pouso. Seu cumprimento efetivo está [nao verificado]. `CLAUDE.md:168,174-176`. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 01:14 · sessao dd159dc0e575 · TROCA-DE-POSTO-SEM-VINCULO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar RED, mutante e suíte | onde: app/colaboradores/services/vinculo.py:1252

- V-1. Substituído `None` por `""` em `app/colaboradores/services/vinculo.py:1252`.
- V-2. Igualados os nomes das duas pessoas no teste, em `app/colaboradores/tests/test_gaveta_do_posto.py:230`.
- Conferidos os três leitores, sem comparação do aviso por `is None` (`views.py:494`, `views.py:497`, `views.py:876`, `views.py:1728`).

**Teto conferido por `git diff --numstat HEAD`**

```text
1  1  app/colaboradores/services/vinculo.py
1  0  app/colaboradores/tests/test_gaveta_do_posto.py
```

**Defeito a plantar**

- Arquivo `app/colaboradores/services/vinculo.py:1252`.
- Trecho literal `else ""`.
- Troca para `else None`.
- Teste que deve cair `test_o_aviso_da_escala_diz_o_nome_de_cada_pessoa` (`test_gaveta_do_posto.py:225`). [nao verificado]
- RED esperado por `TypeError` em `sorted(avisos)` (`views.py:876`).

Diff entregue na cópia, sem commit. RED, mutante e suíte [nao verificado], conforme solicitado. [nao verificado]

## 31/12 01:14 · sessao 2cd11bba3b1b · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: dossie curto | onde: .claude/skills/fila-e-dossie/SKILL.md:33

(1) **Verde.** As seis medidas respeitam os avais anteriores e a emenda expressa. app/docs/CORTES.md:4355,4374,4387.

(2) **Verde.** Os sete links preservam os contadores e filtros cumulativos, conforme L1, L2 e L6. app/templates/ponto/ausencias.html:50,67; app/docs/LEIS-UI.md:12,23,68.

(3) **Verde.** A paginação própria já mede a altura da linha. Evitar hx-table preserva o paginador existente. app/templates/colaboradores/partials/painel_situacional.html:78; app/static/js/hasner-table.js:361.

(4) **Verde.** A Central já tem h1. A emenda autoriza os campos de filtro, preservando os cartões. app/templates/chamados/painel_gestao.html:13; app/docs/CORTES.md:4484.

(5) **Verde.** O corte literal permite a nova lei. O registro junto do código atende L-106 e L-117. app/docs/LEIS.md:134,140.

(6) **Verde.** O registro das demais telas respeita o QUADRO-DAS-TELAS, que exige novo aval por bloco. app/docs/CORTES.md:4144.

**Rito:** compatível com mão única, dependências, certificação e pouso. CLAUDE.md:163,175; .claude/skills/raias-e-pouso/SKILL.md:40,44.

**Observações:**

1. Ausências sobrescreve o cabeçalho da tabela. O dossiê precisa distinguir a medida da classe e o estilo efetivamente aplicado. app/templates/ponto/ausencias.html:12.
2. Coordenar a gaveta compartilhada com VINCULAR-UI. app/docs/CORTES.md:4126,4129.
3. Preservar também CENTRAL-TUDO-DE-ANTES-3012-2300, complemento posterior ao V2. app/docs/CORTES.md:4510.
4. Todo selo de front exige prova das duas cascas, inclusive pelo grafo de includes. .claude/skills/front-ui/SKILL.md:15.
5. Aval de 31/12 no repositório, anexos físicos e medidas no navegador [nao verificado].

**Referências:** nenhum dos três arquivo:linha citados no aval principal está deslocado. app/static/css/hasner-ponto.css:296,418; app/templates/colaboradores/partials/painel_situacional.html:233.

## 31/12 01:12 · sessao 6bb9a3765c03 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: fechar a divergencia entre a pilula e os cartoes na mesma resposta | onde: app/chamados/services/painel.py:235

## Bloqueios da leitura anterior

### B1 — Curado dentro do cartão, mas resta uma inconsistência

A consulta única efetivamente eliminou a divergência entre o contador individual, o titular, o assunto, o estado e os chamados expandidos. `app/chamados/services/painel.py:474-526`.

| Evento entre a partição e o agrupamento | Resultado |
|---|---|
| Nasce chamado vivo | Fica para a próxima leitura. `painel.py:476-477` |
| Reabre chamado ausente do mapa | Também fica para a próxima leitura. `painel.py:476-477` |
| Fecha chamado | Sai da lista ativa. No histórico, recebe Registro e o estado atualizado. `painel.py:318-333,478,520` |
| Troca de titular | O agrupamento e os detalhes usam o titular da mesma leitura. Escritor de produção para essa transferência [nao verificado]. `painel.py:474-489` |

**Bloqueio restante:** a partição dos verbos continua sendo uma consulta anterior à leitura dos cartões. Existe o seguinte caminho pela Central:

1. A partição contabiliza um chamado em Decidir. `app/chamados/services/painel.py:235-237`.
2. Outro gestor encerra esse chamado pela resposta do fio. `app/chamados/views.py:607`, `app/chamados/services/acoes_chamado.py:463-468`.
3. O agrupamento exclui o chamado encerrado pelo filtro de ativos. `app/chamados/services/painel.py:333-339,474`.
4. A resposta entrega a contagem anterior na pílula e a lista posterior. `app/chamados/services/painel.py:532-540`, `app/templates/chamados/partials/_lista_resumo.html:6-8`.

Com um único chamado nesse cenário, a pílula diz Decidir 1 e a lista apresenta zero chamados. A divergência é demonstrável pelo caminho do código. Sua ocorrência em produção [nao verificado].

O novo teste de encerramento verifica somente o cartão histórico. Ele não compara a contagem global com a lista. `app/chamados/tests/test_resumo_so_a_pagina.py:63-75`.

### B2 — Curado

A camada que interceptava os títulos saiu. O cartão externo só aciona a expansão quando o alvo é ele próprio ou o travessão do telefone vazio. O botão interno executa uma única expansão. `app/templates/chamados/partials/_lista_resumo.html:30-34,61-62`.

O novo teste verifica a acessibilidade dos títulos ao ponteiro e a abertura e o fechamento pelo clique nesses elementos. `app/chamados/tests/test_smoke_central_limpa.py:226-239`.

### B3 — Continua curado

O alinhamento usa duas grades com a mesma definição de colunas. Não depende de `subgrid`. `app/templates/chamados/partials/_lista_resumo.html:30-33`.

### B4 — Curado conforme E-6

As verificações de estilo agora incluem posto, mensagem, hora, peso da seta, círculo, dimensões dos chamados e contorno de foco. A segunda casca foi dispensada expressamente em x_4. `app/chamados/tests/test_smoke_central_limpa.py:56-79`.

Resultado da execução [nao verificado].

## 1. O clique

A expansão altera apenas `hidden`, `aria-expanded` e a seta. Não dispara requisição nem marca leitura. Telefone, Abrir fio e chamados são controles irmãos do botão principal, sem aninhamento de controles interativos. `app/templates/chamados/painel_gestao.html:385-389`, `app/templates/chamados/partials/_lista_resumo.html:61-98`.

A propagação do clique também não provoca uma segunda expansão, pois o alvo original não satisfaz a condição do cartão externo. `app/templates/chamados/partials/_lista_resumo.html:61-62`.

## 2. Os chamados de dentro

Os detalhes usam o queryset filtrado e o mapa existente. O rótulo passa pelo juiz, inclusive quando o estado é terminal. `app/chamados/services/painel.py:318-359,474-525`, `app/chamados/services/verbos.py:149-159`.

- **Histórico:** o encerrado aparece como Registro, com o estado no título. `app/chamados/services/painel.py:318-319,478,520`.
- **Registro:** `verbo=registro` seleciona os valores `None` do mapa. `status=registrado` é outro filtro, que permite consultar os registros fora da cobrança. Com estado explícito, o filtro de verbo é ignorado. `app/chamados/services/painel.py:322-339`.
- **F1, herdada:** o cartão da busca por `verbo=arquivado` contabiliza Registro, enquanto a linha diz Arquivado. A pílula Arquivados da interface abre uma busca própria. `app/chamados/services/painel.py:478-490`, `app/templates/chamados/painel_gestao.html:416-419`.
- Assunto vazio usa o título. Aspas e sinais de menor passam pela interpolação normal do template, com escape HTML. `app/chamados/services/painel.py:487`, `app/templates/chamados/partials/_lista_resumo.html:90`.

Lista detalhada e Haiku permanecem nos caminhos já conferidos em x_5. `app/chamados/views.py:867-870`, `app/templates/core/_copiloto.html:347-349`.

## 3. O salto

Sem alteração nesta volta. A conversa administrativa carrega todos os chamados da pessoa, e cada cartão possui seu ID. A abertura procura o destino após receber a resposta, rola até ele e aplica destaque de 3 px por 1,4 segundo. `app/chamados/services/fio.py:583-607,798-801`, `app/templates/chamados/partials/modal_fio.html:69-77`, `app/templates/chamados/painel_gestao.html:518-536`.

Uma nova abertura da mesma pessoa invalida a resposta anterior pelo elemento carregador. Se o destino não existir, aparece o aviso de indisponibilidade no fio. `app/templates/chamados/painel_gestao.html:284,510-529`.

**F2, herdada:** a resposta descartada ainda pode solicitar uma atualização da lista. `app/templates/chamados/painel_gestao.html:519-520`.

## 4. O desenho

Conferência literal contra x_3 e os avais.

| Elemento | Valores encontrados | Arquivo e linha |
|---|---|---|
| Cartão | Branco, borda 1 px `#e2e8f0`, canto 8 px, intervalo 6 px, folga 7 × 10 px | `app/templates/chamados/partials/_lista_resumo.html:30-33` |
| Borda esquerda | 3 px, vermelho `#dc2626`, azul `#0078d4`, neutro `#e2e8f0` | `_lista_resumo.html:30,61` |
| Seta | 12 px, peso 700, azul `#0078d4` | `_lista_resumo.html:64` |
| Círculo | 24 px, 50%, azul, inicial branca 11 px peso 700 | `_lista_resumo.html:65` |
| Nome e empresa | 12 px peso 600 `#0f172a` e 10 px `#94a3b8` | `_lista_resumo.html:66` |
| Telefone | 11 px, azul, coluna 110 px, ausência em `#cbd5e1` | `_lista_resumo.html:30,43,84` |
| Pílulas | 10 px, folga 1 × 8 px, canto 999 px, cores e pesos de x_3 | `_lista_resumo.html:69-75` |
| Proposta | Borda 1 px `#93c5fd` | `_lista_resumo.html:70` |
| Mais antigo | `mais antigo DD/MM/AA`, 10 px `#94a3b8` | `_lista_resumo.html:42,82` |
| Abrir fio | 11 px, peso 600, borda `#bfdbfe`, fundo `#eff6ff`, azul, canto 6 px, folga 2 × 10 px | `_lista_resumo.html:44` |
| Chamados | Recuo 44 px, intervalo 8 px, separador `#f8fafc`, quatro frases, cores e tamanhos de x_3 | `_lista_resumo.html:46,88-97` |

Valores de disposição introduzidos fora da especificação literal de x_2 e x_3:

- Proporções `23fr`, `17fr`, `21fr`, `29fr`, `10fr`, `1fr`, mínimos zero e coluna de 80 px. `_lista_resumo.html:30,48`.
- Margens −10 px, `z-index:1`, contorno de foco 2 px com deslocamento −2 px. `_lista_resumo.html:32-45`.
- Intervalo de 5 px da mensagem, posições das grades, margem inferior móvel de 7 px e recuo móvel de 10 px. `_lista_resumo.html:40-54`.
- `line-height:inherit`, nome e empresa em blocos, `flex-wrap:wrap` e `flex:1 1 min-content`, conforme E-4 e E-5. `_lista_resumo.html:34-37,49-50`.

Nenhuma cor, canto ou tamanho de letra proibido foi identificado nos valores acima. O peso do botão diante do texto integral da LETRA-DA-CASA [nao verificado].

## 5. A lista que se refaz

O estado dos cartões é capturado imediatamente antes da substituição. A reabertura, a recuperação do foco e do `scrollTop` acontecem depois dela. Uma pessoa removida pelo filtro volta fechada. `app/templates/chamados/painel_gestao.html:303-318`, `app/chamados/tests/test_smoke_central_limpa.py:208-219`.

A atualização periódica atualiza o placar. A troca de pílula e `atualizarListaCentral` solicitam a lista. `app/templates/chamados/painel_gestao.html:320-381,430-445`.

**F3, herdada:** preservar o `scrollTop` numérico pode deslocar o cartão visível quando a altura dos cartões anteriores muda. `app/templates/chamados/painel_gestao.html:308-318`.

## 6. O peso

A volta eliminou a consulta adicional dos detalhes. Uma consulta traz as colunas necessárias de todos os chamados filtrados, e somente os chamados das 25 pessoas da página recebem os rótulos destinados ao HTML. `app/chamados/services/painel.py:474-525`.

Não existe limite de chamados por pessoa. Uma página pode conter todos os 6.000 chamados do cenário de medição. `app/chamados/services/painel.py:487-502`.

Há aumento de memória porque assunto, estado e título são lidos também para as pessoas das páginas seguintes. `app/chamados/services/painel.py:474-489`.

Tamanho efetivo da resposta, compressão e tempos [nao verificado].

## 7. Tela estreita

O telefone e Abrir fio ocupam posições distintas na última linha. Os chamados usam três colunas e a explicação passa para baixo. O assunto admite quebra. `app/templates/chamados/partials/_lista_resumo.html:48-54`.

A correção do nome permite que ele desça sob o círculo. Uma palavra isolada maior que a largura disponível ainda pode quebrar por `overflow-wrap:break-word`. `app/templates/chamados/partials/_lista_resumo.html:49-50`.

O funcionamento por toque e a ausência de rolagem lateral no navegador [nao verificado].

## 8. Outros consumidores

Os leitores conhecidos continuam atendidos, inclusive o teste de folha que procura `.hx-grp[data-colab]`, a consulta de propostas e a abertura direta do fio. `app/folha/tests/test_os6_botao_do_dia_c6.py:207-226`, `app/templates/chamados/partials/_lista_resumo.html:108-117`, `app/templates/chamados/painel_gestao.html:458-461`.

Consumidor externo ou aplicativo dependente da estrutura anterior [nao verificado].

## 9. O proibido

| Proibição de x_2 | Resultado |
|---|---|
| Mudar regra de validar, cobrar ou decidir | Juiz existente reutilizado. `painel.py:520` |
| Segunda conta das pílulas ou da palavra | Mapa e juiz reutilizados. Resta a divergência temporal de B1. `painel.py:235-237,474-525` |
| Direito novo | Guarda de gestor preservada. `app/chamados/views.py:846-850,1024-1029` |
| Tirar informação da linha | Títulos recuperados, informações existentes preservadas nos cartões. `_lista_resumo.html:63-85` |
| Cor, canto ou letra proibidos | Valores conferidos no item 4. `_lista_resumo.html:30-103` |
| Mexer em `app/static/js`, ponto, folha ou migration | Ausentes do diff x_1. Identidade integral da cópia [nao verificado]. |
| Mudar aplicativo, Resolver, Gestão de Campo, copiloto ou conversa | Ausentes do diff x_1. Identidade integral da cópia [nao verificado]. |

A remoção dos títulos das colunas e o retorno da data de espera são expressamente autorizados por x_2. `app/templates/chamados/partials/_lista_resumo.html:58-82`.

## 10. Os testes mordem? [nao verificado]

Cinco defeitos que as provas desta fatia ainda deixariam passar, por inspeção:

1. Pílula conservar um chamado encerrado durante a montagem da resposta. `app/chamados/tests/test_resumo_so_a_pagina.py:63-75`.
2. Chamado reaberto aparecer indevidamente sem o verbo atualizado. O teste concorrente insere um chamado novo. `app/chamados/tests/test_resumo_so_a_pagina.py:28-61`.
3. Titular incorreto após transferência concorrente. Nenhuma transferência é exercitada nessa prova. `app/chamados/tests/test_resumo_so_a_pagina.py:28-75`.
4. Impedir o salto para outro chamado quando a conversa da mesma pessoa já está aberta. O cenário dos 47 fecha a gaveta antes da abertura seguinte. `app/chamados/tests/test_smoke_central_limpa.py:46-48`.
5. Perder a rolagem após substituir a lista, conservando expansão e foco. O teste de atualização não compara a posição da rolagem. `app/chamados/tests/test_smoke_central_limpa.py:208-219`.

A execução desses mutantes [nao verificado].

## Veredito

Um bloqueio de consistência permanece, pelo princípio do dado contraditório no caminho da fatia. Os três itens de fila são F1, F2 e F3. A antiga F4, relativa à divergência entre agrupamento e detalhes, foi eliminada pela leitura única. `CLAUDE.md:166-173`, `app/chamados/services/painel.py:474-526`.

Pista, medidas, fotos, suíte e confirmação independente do teto [nao verificado]. Não entram na contagem do bloqueio. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 01:12 · sessao 32f6276cb987 · TROCA-DE-POSTO-SEM-VINCULO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: abrir construtor Codex | onde: CLAUDE.md:214 [nao verificado]

1. B1 — A cura na origem respeita a LEI-AKITA. RED dos homônimos antes da correção. CLAUDE.md:11-24.
2. Teto — 15/20 de produto e 40/40 de teste cabem no aval fornecido. CLAUDE.md:277-281. [nao verificado]
3. F1 — A emenda expressa da borda (2)c autoriza a recusa sem gravar, preservando a atomicidade. app/docs/CORTES.md:4421.
4. Frase insuficiente — Registrar na fila está expressamente autorizado. A regra anterior sobre recusas trata de ausências. app/docs/CORTES.md:809.
5. Rito — Cópia própria, mutantes e opus independente estão conformes. CLAUDE.md:175-178.
6. B3 — Se armado, exige liberação pela porta própria. .claude/skills/paradas-e-avais/SKILL.md:20-31.
7. Comboio — Conferência elo a elo, certificação, selos e merge com deploy no mesmo ato estão conformes. app/docs/CORTES.md:4087; .claude/skills/suite-e-pistas/SKILL.md:18-23; .claude/skills/raias-e-pouso/SKILL.md:46-49.
8. Proibido e Pronto — Mantidos integralmente, inclusive o ! dos 71. app/docs/CORTES.md:4431-4432.
9. Observação 1 — Aval de 31/12, teto da noite e árvore reprovada conferidos pelo texto fornecido. Presença deles na cópia [nao verificado].
10. Observação 2 — F1 também menciona folga fora do vínculo novo. Alcance dessa recusa além dos 31 dias [nao verificado]. Vale o limite literal da emenda.
11. Observação 3 — Manter a nova verificação Codex e a suíte inteira verde antes do opus final. .claude/skills/cura-e-selos/SKILL.md:38-51.

## 31/12 00:44 · sessao 81ff2b8774d5 · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/ponto/calculador/cadastro.py:37,79

## Cura entregue

- **F-1:** janela ampliada em 31 dias de cada lado, mantendo uma única carga de folgas. `app/ponto/calculador/cadastro.py:36-37`, `app/escala/alimentacao.py:98-108`.
- **F-2:** intervalo declarado obtido pela diferença entre jornada bruta e previsto julgado, com as quatro guardas solicitadas. Reutiliza `_jornada_bruta_cadastro` e preserva a virada da meia-noite. `app/ponto/calculador/cadastro.py:79-86`, `app/escala/models.py:769-775`.
- **F-3:** folga sem célula e fase indefinida recebem régua `(0,0,170)`. `app/ponto/tests/test_v3_cadastro_por_dia.py:90-102`.

Diff restrito aos dois arquivos autorizados. `git diff --check` passou. [nao verificado]

## Teto medido

Por `git diff --numstat 890db2ce38`:

| Categoria | BASE | Atual | Teto |
|---|---:|---:|---:|
| Produto | 140 | 147 | 165 |
| Testes | 100 | 140 | 140 | [nao verificado]

## Seis RED

Resultados previstos por inspeção da BASE. Execução [nao verificado].

| Caso | BASE → exigido | Motivo do RED | Teste | [nao verificado]
|---|---|---|---|
| 01/03 | `(False,0)` → `(True,720)` | Janeiro excluído da janela | `app/ponto/tests/test_v3_cadastro_por_dia.py:122` |
| Folga sem célula | `(0,170,170)` → `(0,0,170)` | Soma indevida das pausas | `app/ponto/tests/test_v3_cadastro_por_dia.py:93` |
| Fase indefinida | `(0,170,170)` → `(0,0,170)` | Soma indevida das pausas | `app/ponto/tests/test_v3_cadastro_por_dia.py:95` |
| Trabalho sem saída | `(0,170,170)` → `(0,0,170)` | Intervalo declarado com previsto zero | `app/ponto/tests/test_v3_cadastro_por_dia.py:96` |
| Segundo par no DNA | `(635,0,85)` → `(635,85,85)` | Leitura exclusiva do primeiro par | `app/ponto/tests/test_v3_cadastro_por_dia.py:104` |
| Saldo insuficiente | `(30,75,75)` → `(30,30,75)` | Soma ignora a guarda do previsto | `app/ponto/tests/test_v3_cadastro_por_dia.py:105` |

Fundamento dos RED: `app/ponto/calculador/cadastro.py:36-37,79` na BASE e `app/escala/utils.py:2413-2424,2463-2517`.

## Quatro defeitos a plantar

Todos em `app/ponto/calculador/cadastro.py`.

| Linha | Trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|---|
| 37 | `inicio - timedelta(days=31), fim + timedelta(days=31)` | `inicio.replace(day=1) - timedelta(days=1), fim.replace(day=28) + timedelta(days=4)` | 01/03 |
| 86 | `regua = Regua(previsto, declarado, cad)` | `regua = Regua(previsto, cad if len(pausas) > 1 else declarado, cad)` | Folga, fase indefinida e saída ausente |
| 83 | `declarado = bruto - previsto` | `declarado = cad` | Saldo insuficiente |
| 80 | `and pausas and` | `and len(pausas) > 1 and` | Segundo par no DNA |

Execução dos mutantes, suíte, preservação financeira e desempenho [nao verificado]. [nao verificado]

**PERGUNTAS DE LEI: 0**

## 31/12 00:42 · sessao ea2c05da18ba · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: sessão certificar RED-CERTO, mutantes e suíte | onde: app/chamados/services/painel.py:474

## Entrega

- **E-1:** consulta única para agrupamento e detalhes, com verbo condicionado ao estado vivo. Rótulos produzidos somente para a página. `app/chamados/services/painel.py:474-526`.
- **E-2:** títulos acessíveis ao mouse e clique no espaço livre ou telefone vazio. `app/templates/chamados/partials/_lista_resumo.html:34-62`.
- **E-3:** mantido o acionamento nativo do botão. `_lista_resumo.html:62`.
- **E-4:** altura de linha herdada, nome e empresa em blocos. `_lista_resumo.html:34-37,66`.
- **E-5:** nome desce quando seta e círculo disputam espaço, conforme a composição móvel de x_1. `_lista_resumo.html:48-54`.
- **E-6:** conferência ampliada dos valores visuais e do contorno de foco. `app/chamados/tests/test_smoke_central_limpa.py:56-78`.

## Teto conferido

Contra `6bbaa7a6d9cac655c3d3cc1a542cac205c144e9e`, contando somente linhas que entram:

| | Utilizado | Teto | Saldo |
|---|---:|---:|---:|
| Produto | 86 | 130 | 44 |
| Teste | 220 | 220 | 0 | [nao verificado]

`git diff --numstat` conferido. `git diff --check` sem apontamentos.

## REDs — motivo esperado na BASE

| Caso | Motivo do vermelho | Teste | [nao verificado]
|---|---|---|
| Nascimento concorrente | Cartão conta dois chamados antes de conhecer o verbo do novo. | `test_resumo_so_a_pagina.py:28` |
| Encerramento concorrente | Verbo Decidir permanece associado ao estado Resolvido. | `test_resumo_so_a_pagina.py:63` |
| Títulos | Pseudo-elemento intercepta o mouse. | `test_smoke_central_limpa.py:235` |
| Alturas | Medidas divergem da referência construída com os valores antigos. | `test_smoke_central_limpa.py:243-245` |
| Nome a 375 px | Palavra fragmentada entre linhas. | `test_smoke_central_limpa.py:248-254` |

Execução dos REDs [nao verificado].

## Seis defeitos a plantar

| Arquivo e linha | Trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|---|
| `painel.py:476` | `if status in VIVOS and c_id not in _part['mapa']:` | `if False:` | `test_MORDE_40_colabs_25_linhas_zero_chamados_materializados` |
| `painel.py:478` | `_part['mapa'].get(c_id) if status in VIVOS else None` | `_part['mapa'].get(c_id)` | `test_fecho_entre_particao_e_resumo_historico` |
| `_lista_resumo.html:34` | `.hx-resumo-grid, .hx-resumo-chamado { line-height:inherit; }` | Acrescentar após essa regra `.hx-resumo-grid::after { content:""; position:absolute; inset:0; }` | `test_titulos_alturas_e_palavras`, títulos |
| `_lista_resumo.html:34` | `line-height:inherit` | `line-height:normal` | `test_titulos_alturas_e_palavras`, alturas |
| `_lista_resumo.html:49` | `flex-wrap:wrap; overflow-wrap:break-word` | `flex-wrap:nowrap; overflow-wrap:anywhere` | `test_titulos_alturas_e_palavras`, palavras |
| `_lista_resumo.html:32` | `outline:2px solid #0078d4` | `outline:none` | `test_estilo_do_cartao_de_antes` |

Diff entregue na cópia, sem commit. Mutantes, suíte, fotos e medição de desempenho ficam para certificação da sessão [nao verificado]. [nao verificado]

**PERGUNTAS DE LEI: 0**

## 31/12 00:40 · sessao 2c59fe798a46 · ACABAMENTO-DO-LAUDO-3012 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO, mutantes e suite | onde: app/ponto/services/espelho.py:813

Diff entregue na cópia.

### Decisões

- **M-1, M-2 e M-3:** `marco_vencido` recebe a régua do vínculo do dia, protegido por `escala_ok` e pela validade da régua. A consulta acontece somente quando há marco faltante. `app/ponto/services/espelho.py:813-821`.
- **M-4:** horário ainda não vencido aparece neutro, sem palavra, interrogação ou link. O calendário conserva o comportamento anterior dos marcos vencidos. `app/templates/ponto/espelho.html:158,250-252`.
- **M-5:** a classificação visual acrescenta apenas `ainda_nao` ao marco. `missing` permanece intacto. `app/ponto/services/espelho.py:799,820-821`.

### Teto medido

| Arquivo | Entram | Saem |
|---|---:|---:|
| `app/ponto/services/espelho.py` | 10 | 0 |
| `app/templates/ponto/espelho.html` | 2 | 2 |
| `app/ponto/tests/test_impar_tela.py` | 14 | 7 |
| `app/ponto/tests/test_razao_sobra_c11_sem_banco.py` | 6 | 5 |

**Produto 12/12. Teste 20/20.** Conforme `git diff --numstat HEAD`. [nao verificado]

### RED-CERTO

Casos incorporados ao teste das duas cascas em `app/ponto/tests/test_impar_tela.py:82-124`.

| Caso | Resultado esperado na BASE, por leitura |
|---|---|
| Origem, 10:00 | VERMELHO. Quatro alertas no cartão e ausência dos horários futuros no calendário. |
| Noturno, 03:00 | VERMELHO. Os marcos das 04:00 e 07:00 aparecem com interrogação. |
| Jornada de 24 horas | Controle de preservação. |
| Escala sem hora de fim | Controle que morde a retirada de `escala_ok`. |
| Ontem | Controle de preservação. |

### Quatro defeitos a plantar

Todos devem derrubar `test_RED_os_dois_desenhos_leem_hora_prevista_e_palavra`, em `app/ponto/tests/test_impar_tela.py:82`.

| Local | Trecho literal | Troca | Caso que cai |
|---|---|---|---|
| `app/ponto/services/espelho.py:816` | `and escala_ok(_ec_marco.tipo_escala)` | Remover | Escala sem fim, linha 98 |
| `app/ponto/services/espelho.py:813` | `if _falta_marcos and not _isento:` | `if _falta_marcos and not _isento and data == hoje:` | Noturno, linha 96 |
| `app/templates/ponto/espelho.html:158` | `c.ainda_nao and not d.isencao` | `c.ainda_nao and d.data < hoje and not d.isencao` | Origem, linha 95 |
| `app/templates/ponto/espelho.html:250` | `c.missing and c.ainda_nao and not dia.isencao` | `c.missing and c.ainda_nao and dia.isencao` | Origem, linha 95 |

LEI-AKITA: origem=app/ponto/services/espelho.py, testemunha=marco_vencido e escala_ok, RED=test_impar_tela, quem-mais-le=calendário e cartão do espelho, juizes novos=0, padrao=Single Source of Truth

RED executado, mutantes, suíte, compilação e produção [nao verificado]. Certificação pendente pelo Code e opus, conforme o rito solicitado. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 00:36 · sessao fa07bfeeb6c1 · O280 · leitura · origem=Code

RESUMO: achado | bloqueia 2 | fila 6 | proximo: cabe em 25 e 40 | onde: app/ponto/calculador/cadastro.py:36,79

A leitura sustenta a volta adicional autorizada em x_5. O conserto cabe no teto informado. Hash, contagem pelo Git e execução dos testes [nao verificado]. [nao verificado]

## 1. Mesma classe?

| Bloqueio | Veredito | x_1 | x_2 |
|---|---|---|---|
| B1 | **Sim** | «A fase do 12x36 pode divergir da consulta diária» | «A propriedade de invariância ao recorte continua violada» |
| B3 | **Sim** | «intervalo descontado incorreto quando existem duas pausas» | «A correção introduziu uma resposta incorreta em dia de folga» |

B1 continua sendo uma alimentação incompleta do mesmo juiz. B3 continua violando a igualdade entre intervalo declarado e intervalo efetivamente descontado do previsto. `app/escala/models.py:1624-1638`, `app/escala/utils.py:2394-2402`.

B2 permanece resolvido nos casos apontados. `app/ponto/calculador/cadastro.py:55-70`.

## 2. B1 — A margem de 31 dias é suficiente

**Sim, com prova pelo código.**

- O juiz verifica primeiro se existe folga no próprio mês da data julgada. `app/escala/models.py:1553-1564`.
- Sem foto mensal, usa a âncora ou a resposta do ciclo. `app/escala/models.py:1565-1571,1639-1641`.
- A busca pela folga mais próxima de todo o histórico acontece dentro do ramo `_tem_foto_mes`. `app/escala/models.py:1572-1638`.
- Havendo uma folga no próprio mês, existe necessariamente uma candidata a distância de até 30 dias. A vencedora global terá distância menor ou igual a essa. O desempate favorece a anterior. `app/escala/models.py:1624-1638`.

Portanto, nenhuma folga escolhida nesse ramo pode estar a mais de 30 dias. Carregar 31 dias de cada lado é suficiente, inclusive para preservar empates e fevereiro. O arredondamento para meses inteiros ainda preserva a existência da foto mensal. `app/escala/alimentacao.py:97-108`.

No RED de 01/03/2026, 31/01 está a 29 dias e 31/03 a 30. O resultado obrigatório é trabalho, previsto 720. A janela atual exclui janeiro. `app/ponto/calculador/cadastro.py:36-37`, `app/escala/models.py:1638`.

## 3. B3 — A condição proposta

`cad if trabalha and len(pausas) > 1 else intervalo_declarado_do_dia(...)` resolve os quatro casos de x_2 por leitura. `app/ponto/calculador/cadastro.py:76-79`, `app/escala/utils.py:2405-2424`.

| Caso | Previsto | Declarado | Cadastrado |
|---|---:|---:|---:|
| Jornada de 720, pausa de 60 | 660 | 60 | 60 |
| Jornada de 720, duas pausas de 85 | 550 | 170 | 170 |
| Jornada de 720, duração livre de 60 | 720 | 0 | 60 |
| Folga sem célula, duas pausas de 85 | 0 | 0 | 170 |
| Fase indefinida, duas pausas de 85 | 0 | 0 | 170 |

Resultados decorrentes de `app/escala/utils.py:2413-2424,2463-2517` e `app/ponto/juiz_batida.py:151-160`.

A folga trabalhada conserva o intervalo cadastrado. Ele participa da indenização, cuja base legal passa a ser a jornada efetiva quando o previsto é zero. O intervalo declarado continua zero, e o excesso diário recebe `sem_previsto=True`. `app/ponto/calculador/regras.py:843-853`, `app/ponto/calculador/periodo.py:196-209,411-419`.

**Existe, porém, outra manifestação de B3 que exige completar a condição.**

## 4. A última varredura

O contrato de B3 ainda escapa em três situações sintéticas demonstráveis pelo código:

- Trabalho com duas pausas e horário de entrada ou saída ausente. O previsto retorna zero, mas a condição proposta ainda entregaria 170 de intervalo declarado. `app/escala/utils.py:2466-2468`, `app/ponto/calculador/cadastro.py:74-79`.
- Duas pausas cuja soma ultrapassa o tempo disponível. O previsto aplica sua guarda a cada pausa contra o saldo restante. `intervalo_cadastrado` soma ambas integralmente. `app/escala/utils.py:2501-2515`, `app/ponto/juiz_batida.py:157-160`.
- DNA com somente o segundo par de pausa completo. `pausas_do_dia` o devolve, o previsto o desconta, mas o intervalo declarado consulta o primeiro par vazio. `app/escala/models.py:1394-1401,1463-1469`, `app/escala/utils.py:2415-2424,2501-2509`.

A ocorrência desses cadastros em produção [nao verificado].

O ajuste mais completo é obter o desconto efetivo pela diferença entre a jornada bruta dos marcos e o previsto já julgado, quando existem pausas em dia de trabalho determinado. Isso aproveita todas as guardas da autoridade existente. `app/escala/utils.py:2466-2517`.

| Propriedade restante | Resultado da leitura |
|---|---|
| Previsto | B1 e B3 abrangem os desvios encontrados. `app/ponto/calculador/cadastro.py:71-79` |
| Marcos em folga | O fallback ao template é parte expressa do contrato. `app/escala/models.py:1365-1371,1414-1426` |
| Feriado | O lugar é resolvido pelo vínculo de cada data. `app/core/feriados.py:161-168` |
| Régua CCT | Vigência inclusiva e mesma autoridade de seleção. `app/core/regua_cct.py:272-294,392-447` |
| Carga semanal | A resposta individual usa o mesmo carregador coletivo. `app/core/regua_cct.py:316-355` |
| Causas | As correções de B2 independem do recorte quando a foto mensal está completa. `app/ponto/calculador/cadastro.py:55-75`, `app/escala/models.py:1508-1521` |

Não encontrei um terceiro bloqueio demonstrável. Os casos adicionais de intervalo são manifestações do próprio B3.

## 5. DIFF proposto

### Produto

A alteração fica em `app/ponto/calculador/cadastro.py:36-79`.

```diff
--- a/app/ponto/calculador/cadastro.py
+++ b/app/ponto/calculador/cadastro.py
@@ -36,2 +36,2 @@
     folgas = folgas_do_periodo([ec.pk for vs in vinculos.values() for ec in vs],
-                             inicio.replace(day=1) - timedelta(days=1), fim.replace(day=28) + timedelta(days=4))
+                             inicio - timedelta(days=31), fim + timedelta(days=31))
@@ -76,5 +76,11 @@
             pausas = ec.pausas_do_dia(dia, celulas=celulas) if te else ()
             livre = (cel.dna or {}).get('intervalo_livre') if cel else getattr(te, 'intervalo_modo', None) == 'duracao'
             cad, _ = intervalo_cadastrado(te, dia, cadastro=True, pausas=None if livre and not pausas else pausas)
-            regua = Regua(minutos_previstos_do_dia(c, dia, **alim), cad if len(pausas) > 1 else intervalo_declarado_do_dia(c, dia, **alim), cad)
+            previsto = minutos_previstos_do_dia(c, dia, **alim)
+            declarado = intervalo_declarado_do_dia(c, dia, **alim)
+            if trabalha is True and pausas and all(marcos[:2]):
+                hi, hf = marcos[:2]
+                bruto = ((hf.hour - hi.hour) * 60 + hf.minute - hi.minute) % 1440 or 1440
+                declarado = bruto - previsto
+            regua = Regua(previsto, declarado, cad)
             fer = frozenset() if intermitente_do_tipo(te) else frozenset({dia} & calendario)
```

A expressão de jornada bruta preserva inclusive a virada da meia-noite e a duração de 1440 minutos quando os marcos coincidem. `app/escala/utils.py:2469-2472`.

### Teste [nao verificado]

Aproveita a fixture existente de duas pausas e a prova de consultas em lote. `app/ponto/tests/test_v3_cadastro_por_dia.py:41,50-63,77-89`.

```diff
--- a/app/ponto/tests/test_v3_cadastro_por_dia.py
+++ b/app/ponto/tests/test_v3_cadastro_por_dia.py
@@ -63,2 +63,22 @@
                     lote = cadastro.cadastro_dos_dias(pessoas, dia, fim)
+                    if nome.startswith('20 '):
+                        f = lote[1, data(1)]
+                        self.assertEqual((f.trabalha, f.regua, intra_indenizada_do_dia(720, 0, f.regua, 720), excesso_do_dia(720, 170, f.regua).sem_previsto), (False, cadastro.Regua(0, 0, 170), 170, True))
+                        ec = vs[1][0]
+                        for alvo, mudanca, esperado in (
+                            (ec, {'data_ancora_colaborador': None}, (None, cadastro.Regua(0, 0, 170), ('escala do dia indeterminada',))),
+                            (ec.tipo_escala, {'hora_fim': None}, (True, cadastro.Regua(0, 0, 170), ('escala do dia indeterminada',))),
+                            (ec.tipo_escala, {'intervalo_modo': 'duracao', 'intervalo_duracao_min': 60}, (True, cadastro.Regua(720, 0, 60), ())),
+                            (ec.tipo_escala, {'hora_fim_intervalo': time(11), 'hora_inicio_intervalo2': None, 'hora_fim_intervalo2': None}, (True, cadastro.Regua(660, 60, 60), ())),
+                        ):
+                            with patch.multiple(alvo, **mudanca):
+                                a = cadastro.cadastro_dos_dias(pessoas[:1], dia, dia)[1, dia]
+                                self.assertEqual((a.trabalha, a.regua, a.causas), esperado)
+                        for marcos, esperado in (
+                            ({'hi': '07:00', 'hf': '19:00', 'hii2': '15:00', 'hfi2': '16:25'}, cadastro.Regua(635, 85, 85)),
+                            ({'hi': '07:00', 'hf': '08:00', 'hii': '07:10', 'hfi': '07:40', 'hii2': '08:00', 'hfi2': '08:45'}, cadastro.Regua(30, 30, 75)),
+                        ):
+                            with patch.dict(cs, {(1, dia): SimpleNamespace(escala_geradora_id=1, trabalha=True, dna={'marcos': marcos})}):
+                                a = cadastro.cadastro_dos_dias(pessoas[:1], dia, dia)[1, dia]
+                                self.assertEqual(a.regua, esperado)
                     for cid, n, _, real, noturno, dobra, previsto, intervalo, vinculo, fonte, causa in obs:
@@ -81,6 +101,11 @@
-        for col, d, folgas in ((pessoas[0],dia,(date(2026,11,30),date(2026,12,3))), (pessoas[1],date(2026,11,30),(date(2026,11,28),dia))):
+        for col, d, folgas in ((pessoas[0],dia,(date(2026,11,30),date(2026,12,3))), (pessoas[1],date(2026,11,30),(date(2026,11,28),dia)), (pessoas[2],date(2026,3,1),(date(2026,1,31),date(2026,3,31)))):
             ec = EscalaColaborador.objects.get(colaborador=col)
+            if col == pessoas[2]:
+                EscalaColaborador.objects.filter(pk=ec.pk).update(data_inicio=date(2026,1,1))
             FolgaDia.objects.bulk_create([FolgaDia(escala_colaborador=ec,data=f) for f in folgas])
             with self.assertNumQueries(6): a = cadastro.cadastro_dos_dias([col],d,d)[col.pk,d]
             self.assertEqual((a.trabalha,a.regua.previsto_min,ec.eh_dia_trabalho(d),cadastro.celulas_do_periodo([col.pk],d,d)),(True,720,True,{}))
+            if col == pessoas[2]:
+                with self.assertNumQueries(6): amplo = cadastro.cadastro_dos_dias([col],folgas[0],folgas[-1])
+                self.assertEqual(a, amplo[col.pk,d])
         for ps, dias in ((pessoas[:1],0),(pessoas,0),(pessoas[:1],27),(pessoas,27),(pessoas[::-1],27)):
```

### RED previstos

| Caso | Resposta atual | Resposta exigida |
|---|---|---|
| 01/03, folgas 31/01 e 31/03 | `False, 0` | `True, 720` |
| Folga sem célula | `0,170,170` | `0,0,170` |
| Fase indefinida | `0,170,170` | `0,0,170` |
| Trabalho sem saída cadastrada | `0,170,170` | `0,0,170` |
| Somente segundo par no DNA | `635,0,85` | `635,85,85` |
| Pausa maior que saldo restante | `30,75,75` | `30,30,75` |

Resultados por inspeção de `app/ponto/calculador/cadastro.py:36-37,72-79` e `app/escala/utils.py:2413-2424,2463-2517`. RED executado [nao verificado].

### Três defeitos a plantar

Todos em `app/ponto/calculador/cadastro.py:36-79`.

| Trecho literal proposto | Troca | Teste que deve cair | [nao verificado]
|---|---|---|
| `inicio - timedelta(days=31), fim + timedelta(days=31)` | `inicio.replace(day=1) - timedelta(days=1), fim.replace(day=28) + timedelta(days=4)` | 01/03, previsto 720 |
| `regua = Regua(previsto, declarado, cad)` | `regua = Regua(previsto, cad if len(pausas) > 1 else declarado, cad)` | Folga sem célula, declarado zero |
| `declarado = bruto - previsto` | `declarado = cad` | Pausa maior que saldo, declarado 30 |

Execução dos três mutantes [nao verificado].

### Teto

Contagem textual, considerando a ocupação de partida informada.

| | Entram | Saem | Total estimado | Teto |
|---|---:|---:|---:|---:|
| Produto | 8 | 2 | 146 | 165 |
| Teste | 26 | 1 | 125 | 140 | [nao verificado]

Ambos os arquivos são novos no diff de x_3. Mesmo pela contagem bruta conservadora, seriam 148 e 126. A contagem independente contra `890db2ce38` [nao verificado].

## 6. Os seis da fila

**Nenhum acrescenta bloqueio demonstrável à volta proposta.**

1. Guarda do resolvedor. A brecha existe, mas os chamadores encontrados continuam encaminhando as aplicações à autoridade única. `app/ponto/calculador/cadastro.py:39,51-52`, `app/core/regua_cct.py:274`, `app/core/tests/test_regua_pela_empresa.py:402-420`.
2. Histórico cadastral. Continua dívida dos parâmetros vivos. `app/core/regua_cct.py:419-432`, `app/ponto/juiz_batida.py:156`.
3. Empate idêntico de vínculos. O modelo possui unicidade de colaborador e data de início, reduzindo o caso ao estado sintético ou à ausência da restrição no banco [nao verificado]. `app/escala/models.py:1271`, `app/escala/migrations/0004_alter_escalacolaborador_unique_together.py:16`.
4. PK numérico em texto. A porta diária usa a praça do vínculo. `app/ponto/calculador/cadastro.py:51-52`, `app/core/regua_cct.py:277,393`.
5. Cobertura adversarial. Parcialmente atendida pelo patch proposto. Restam as propriedades independentes de repetição, ordem e alteração de batida. `app/ponto/tests/test_v3_cadastro_por_dia.py:86-89`.
6. Empresa ausente. A FK persistida é obrigatória. Resta distinguir a causa na entrada sintética. `app/colaboradores/models.py:323`, `app/core/regua_cct.py:419-432`.

**Veredito:** cabe a volta pequena. A aprovação do pouso continua condicionada aos RED, mutantes, suíte, provas financeiras e desempenho exigidos pelo aval x_4, todos [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 00:34 · sessao e94643f1d0ee · TROCA-DE-POSTO-SEM-VINCULO · construtor · origem=Code

RESUMO: achado | proximo: certificar RED, mutantes e suite | onde: app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:122

Patch aplicado na cópia, sem commit. [nao verificado]

## Decisões

- **T-1:** recusa de vigências sobrepostas antes do retorno antecipado. `app/colaboradores/services/vinculo.py:1248`
- **T-2:** recusa do vínculo absorvido antes da criação do sucessor. `app/colaboradores/services/vinculo.py:1262`
- **T-3:** propagação de defeitos e preservação do rollback. `app/colaboradores/views.py:455,862,1721`
- **T-4:** frase substituída literalmente, com a condição preservada. `app/escala/folgas.py:769`
- **T-5:** publicação concorrente permanece como saldo. `app/holerite/management/commands/processar_lote_holerite.py:124`

## Teto

Contagem por `git diff --numstat HEAD`.

| Arquivo | Entram | Saem |
|---|---:|---:|
| `services/vinculo.py:1247` | 7 | 1 |
| `views.py:434` | 6 | 1 |
| `escala/folgas.py:769` | 1 | 1 |
| **Produto — teto 20** | **14** | **3** |
| `test_troca_de_posto_leva_a_escala.py:122` | 25 | 1 |
| `test_troca_de_posto_avisa_o_vinculo.py:203` | 5 | 6 |
| `test_gaveta_do_posto.py:243` | 9 | 3 |
| **Teste — teto 39** | **39** | **10** | [nao verificado]

## Quatro defeitos a plantar

1. `app/colaboradores/services/vinculo.py:1248`

   `if any(ec != atual` → `if cinde and any(ec != atual`

   Teste esperado: `test_vigencias_recusam_sem_gravar`, caso `fim=HOJE`, pela ausência da recusa. [nao verificado]

2. `app/colaboradores/services/vinculo.py:1262`

   `and not tem_vigencia_declarada(ec)` → `and tem_vigencia_declarada(ec)`

   Teste esperado: `test_vigencias_recusam_sem_gravar`, caso `fim=None`, pela colisão com o absorvido. [nao verificado]

3. `app/colaboradores/views.py:862`

   `except (ValueError, EntregaNaoTravada) as e:` → `except Exception as e:`

   Teste esperado: `test_uma_recusa_no_meio_nao_grava_nenhuma`, pela captura indevida do `RuntimeError`. [nao verificado]

4. `app/colaboradores/views.py:455`

   `if levando_escala and not isinstance(e, (ValueError, EntregaNaoTravada)):` → `if False and levando_escala and not isinstance(e, (ValueError, EntregaNaoTravada)):`

   Teste esperado: `test_falha_do_carregador_propaga_sem_gravar_posto_nem_historico`, na porta individual. [nao verificado]

**Certificação pendente:** RED, quatro mutantes, navegador e suíte [nao verificado]. A execução fica com a sessão, conforme o brief. O caso do absorvido sozinho é o controle positivo previsto em x_1. [nao verificado]

LEI-AKITA: origem=app/colaboradores/services/vinculo.py:1239, testemunha=app/escala/alimentacao.py::vinculo_do_dia, RED=test_troca_de_posto_leva_a_escala, quem-mais-le=juíza do dia, feriado e fechamento, juizes novos=0, padrao=Single Source of Truth

PERGUNTAS DE LEI: 0

## 31/12 00:33 · sessao 03832142b0d8 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: mesma classe, cinco correções | bloqueia 5 | fila 4 | proximo: cabe no teto | onde: app/chamados/services/painel.py:506

## 1. Mesma classe?

**Sim.**

- x_1, B1: “Contagem e conteúdo podem divergir.”
- x_2, B1: “O expandido apresenta informação internamente contraditória.”

A primeira volta fixou o conjunto de IDs, porém deixou o estado sujeito à segunda leitura. Continua sendo uma mistura silenciosa de informações de instantes diferentes. A classificação permanece a mesma. `app/chamados/services/painel.py:474-513`, `CLAUDE.md:166-173`.

## 2. Os cinco achados

| Achado | Verdade no código? | Decisão |
|---|---|---|
| B1 — palavra e estado | Sim. O verbo vem da partição anterior e o estado de outra consulta. | **Bloqueia.** `painel.py:475,506-513` |
| B2 — títulos encobertos | Sim. O pseudo-elemento ocupa o cartão inteiro e intercepta os textos. | **Bloqueia.** ` _lista_resumo.html:34,67,79` |
| B4 — prova visual incompleta | Sim, quanto aos valores ainda ausentes. | **Bloqueia.** `test_smoke_central_limpa.py:50-77` |
| (i) — nome partido | Sim. A primeira coluna perde espaço para a seta e o círculo, enquanto permite quebra entre quaisquer letras. | **Bloqueia.** `_lista_resumo.html:35-36,47,60-63` |
| (ii) — altura menor | Sim. O botão recebe a família tipográfica, mas deixa de herdar a altura de linha. | **Bloqueia.** `_lista_resumo.html:31-33,45`, `app/static/css/hasner-ponto.css:48-53` |

Os cinco enquadram-se no PRINCÍPIO como regressão ou entrega obrigatória incompleta. `CLAUDE.md:166-173`.

### B1 — Uma leitura para agrupar e detalhar

A consulta de agrupamento já traz ID, colaborador, urgência e data. Faltam assunto, título e estado. `app/chamados/services/painel.py:474`.

Os dois campos de texto têm limite de 200 caracteres cada. `app/chamados/models.py:54-55`.

| Em 6.000 chamados | Limite teórico |
|---|---:|
| Assunto e título | 2,4 milhões de caracteres |
| Texto ASCII | 2,4 MB |
| Texto UTF-8 de quatro bytes por caractere | 9,6 MB |
| Consumo efetivo e tempo adicional | [nao verificado] |

**Escolho completar a consulta de agrupamento e eliminar a consulta posterior de detalhes.** O juiz continua sendo chamado somente para os cartões da página. `app/chamados/services/painel.py:474-513,527`.

Existe ainda uma sutileza. A própria partição dos verbos acontece antes do agrupamento. Convém guardar o estado naquela partição para obter palavra e estado do mesmo instante. Quando uma mudança de estado já retirou o chamado do recorte, ele não entra no agrupamento. Os contadores existentes continuam sendo produzidos uma única vez. `app/chamados/services/painel.py:234-237,319-357`, `app/chamados/services/verbos.py:30-62`.

O custo adicional precisa passar pela medição obrigatória do item f) de x_4. [nao verificado]

### B2 — Retirar a camada

Subir os títulos acima do pseudo-elemento funcionaria para os respectivos alvos. Há uma cura menor em comportamento. Retirar o pseudo-elemento e tratar o clique diretamente no espaço livre do cartão externo, mantendo o botão nativo do cabeçalho. `_lista_resumo.html:30-44,58-83`.

O desenho antigo utilizava elementos comuns com clique no ancestral, permitindo seleção textual pela estrutura do HTML. No atual, o botão nativo e a camada sobreposta prejudicam essa seleção. O gesto efetivo ainda está [nao verificado]. `x_5_desenho_antigo.html.txt`, `_lista_resumo.html:34,59-63`.

A correção inclui seleção explícita do texto e evita que terminar uma seleção abra o cartão.

### B4 — A segunda casca sai da exigência

A Central declara literalmente `base.html`. A resposta HTMX entrega diretamente o fragmento. `app/templates/chamados/painel_gestao.html:1`, `app/chamados/views.py:867-880`.

O Pronto de x_4 exige três larguras, mouse, teclado e os valores visuais do cartão. A segunda casca não consta dessa exigência.

Ainda faltam conferências como:

- Peso da seta, tamanho e peso da inicial, formato do círculo.
- Posto, mensagem e hora da mensagem.
- Peso do número do chamado e larguras mínimas das colunas internas.
- Contorno de foco, sua cor, espessura e deslocamento.

`app/chamados/tests/test_smoke_central_limpa.py:50-77`, `app/templates/chamados/partials/_lista_resumo.html:32,61-63,74-77,86-93`.

### (i) e (ii) — Recuperar a composição anterior

Em tela estreita, deixar a composição interna do nome ocupar a largura inteira de sua coluna quando a seta e a inicial disputarem espaço. As palavras passam a quebrar prioritariamente nos espaços. Mantêm-se as posições de nome, posto, espera, casos e mensagem de x_7. `_lista_resumo.html:35-36,47-49`.

Para a altura, restaurar `line-height:inherit` no cabeçalho e nos chamados, com nome e empresa em blocos separados, conforme x_5. As medidas de 46/41 e 28/24 px são as fornecidas pelo solicitante. Sua reprodução no navegador da cópia está [nao verificado].

## 3. Diff proposto

Patch em texto contra a cópia atual. A base Git está indisponível nesta cópia, portanto a conta contra `6bbaa7a6d` utiliza os totais fornecidos e as linhas identificáveis em x_3. [nao verificado]

### Produto — Leitura coerente

`app/chamados/services/verbos.py:30-62`

```diff
-def particionar_verbos(vivo_qs, *, agora=None, lidas=None, perguntas_ids=None):
+def particionar_verbos(vivo_qs, *, agora=None, lidas=None, perguntas_ids=None, estados=None):
@@
     _linhas = vivo_qs.prefetch_related(None).values_list(
-        'id', 'modulo_origem', 'silenciado_ate', 'criado_em', 'urgencia')
-    for ch_id, modulo_origem, silenciado_ate, criado_em, urgencia in _linhas:
+        'id', 'modulo_origem', 'silenciado_ate', 'criado_em', 'urgencia',
+        *(['status_local'] if estados is not None else []))
+    for ch_id, modulo_origem, silenciado_ate, criado_em, urgencia, *estado in _linhas:
+        if estados is not None:
+            estados[ch_id] = estado[0]
```

`app/chamados/services/painel.py:235,474-527`

```diff
-    _part = particionar_verbos(qs_vivos(_base=chamados_qs), agora=lido_em)
+    estados = {} if f_modo == 'resumo' and not so_placar else None
+    _part = particionar_verbos(qs_vivos(_base=chamados_qs), agora=lido_em, estados=estados)
@@
-    for c_id, cid, urgencia, criado_em in chamados_qs.values_list('id', 'colaborador_id', 'urgencia', 'criado_em'):
-        v = v if (v := _part['mapa'].get(c_id)) in ORD else 'registro'
+    for c_id, cid, urgencia, criado_em, status, assunto, titulo in chamados_qs.values_list(
+            'id', 'colaborador_id', 'urgencia', 'criado_em', 'status_local', 'assunto', 'titulo'):
+        verbo = _part['mapa'].get(c_id)
+        estado = base['estados'].get(c_id, status)
+        if (status in VIVOS and c_id not in _part['mapa']) or (
+                estado != status and (base['f_status'] or estado not in COBRANCA or status not in COBRANCA)):
+            continue
+        v = verbo if verbo in ORD else 'registro'
@@
-                'chave_fio': chave_fio, 'urgencia_ord': urg, 'recente': criado_em, 'ids_chamados': [],
+                'chave_fio': chave_fio, 'urgencia_ord': urg, 'recente': criado_em, 'linhas': [],
             }
-        g['ids_chamados'].append(c_id)
+        g['linhas'].append((c_id, assunto or titulo, criado_em, estado, verbo))
@@
-    for cid in ids:
-        grupos[cid]['chamados'] = []
-    # A pagina detalha exatamente os IDs que a primeira leitura contou.
-    por_chamado = {c_id: g for g in page_obj for c_id in g['ids_chamados']}
-    for c_id, assunto, titulo, criado_em, status in ChamadoColaborador.objects.filter(pk__in=por_chamado).values_list(
-            'id', 'assunto', 'titulo', 'criado_em', 'status_local'):
-        verbo = _part['mapa'].get(c_id)
-        rotulo, estado_title = _rotulo_de_linha(status, verbo)
-        por_chamado[c_id]['chamados'].append({
-            'id': c_id, 'assunto': assunto or titulo, 'criado_em': criado_em,
-            'verbo': verbo, 'rotulo_linha': rotulo, 'estado_title': estado_title,
-        })
@@
         g['fio_id'] = g['chave_fio'][-1]
+        g['chamados'] = []
+        for c_id, assunto, criado_em, estado, verbo in g.pop('linhas'):
+            rotulo, estado_title = _rotulo_de_linha(estado, verbo)
+            g['chamados'].append({
+                'id': c_id, 'assunto': assunto, 'criado_em': criado_em,
+                'verbo': verbo, 'rotulo_linha': rotulo, 'estado_title': estado_title,
+            })
         g['chamados'].sort(key=lambda it: (ORD.get(it['verbo'], ORD['registro']), it['criado_em']))
```

### Produto — Cartão

`app/templates/chamados/partials/_lista_resumo.html:29-63`

```diff
-  /* Duas grades com a mesma largura util; o botao cobre tambem a linha do telefone. */
@@
-  .hx-resumo-grid::after { content:""; position:absolute; inset:0; }
+  .hx-resumo-grid, .hx-resumo-chamado { line-height:inherit; }
+  .hx-resumo-grid { user-select:text; }
@@
   .hx-resumo-nome { grid-column:1; display:flex; align-items:center; gap:8px; }
+  .hx-resumo-nome b, .hx-resumo-nome small { display:block; }
@@
   @media(max-width:600px) {
     #lista-resumo .hx-grp { --resumo-colunas:minmax(0,1fr) minmax(0,1fr) 80px; }
+    .hx-resumo-grid > .hx-resumo-nome { flex-wrap:wrap; overflow-wrap:break-word; }
+    .hx-resumo-nome > span:last-child { flex:1 1 min-content; }
@@
-  <div class="hx-grp" data-colab="{{ g.colab.pk|unlocalize }}" data-nome="{{ g.colab.nome }}" style="border-left-color:{% if g.urgente %}#dc2626{% elif g.acao %}#0078d4{% else %}#e2e8f0{% endif %};">
-  <button type="button" class="hx-resumo-grid" id="resumo-colab-{{ g.colab.pk|unlocalize }}" aria-expanded="false" aria-controls="resumo-corpo-{{ g.colab.pk|unlocalize }}" onclick="toggleGrp(this)">
+  <div class="hx-grp" data-colab="{{ g.colab.pk|unlocalize }}" data-nome="{{ g.colab.nome }}" style="border-left-color:{% if g.urgente %}#dc2626{% elif g.acao %}#0078d4{% else %}#e2e8f0{% endif %};" onclick="if(event.target===this || event.target.matches('span.hx-resumo-tel')) toggleGrp(this.firstElementChild)">
+  <button type="button" class="hx-resumo-grid" id="resumo-colab-{{ g.colab.pk|unlocalize }}" aria-expanded="false" aria-controls="resumo-corpo-{{ g.colab.pk|unlocalize }}" onclick="if(event.detail===0 || getSelection().isCollapsed || !this.contains(getSelection().anchorNode)) toggleGrp(this)">
@@
-      <span style="min-width:0;"><b style="font-size:12px;font-weight:600;color:#0f172a;">{{ g.colab.nome }}</b><br><small style="font-size:10px;color:#94a3b8;">{{ g.colab.empresa }}</small></span>
+      <span style="min-width:0;"><b style="font-size:12px;font-weight:600;color:#0f172a;">{{ g.colab.nome }}</b><small style="font-size:10px;color:#94a3b8;">{{ g.colab.empresa }}</small></span>
```

A guarda do clique externo preserva a independência do telefone, do Abrir fio e dos chamados. `_lista_resumo.html:81-95`.

### Teste — Intercalação das leituras [nao verificado]

`app/chamados/tests/test_resumo_so_a_pagina.py:25-55`

```diff
         r = self.client.get(url := reverse('chamados:painel_gestao'))
+        esperado = r.context['grupos'][0]['chamados'][0]
+        alvo = esperado['id']
@@
             if '."assunto"' in sql and '."titulo"' in sql:
-                detalhes.append(params)
-                if novo.pk is None: ChamadoColaborador.objects.bulk_create([novo])
+                detalhes.append(sql)
+            if novo.pk is None and 'FROM "colaboradores_colaborador"' in sql and 'JOIN "colaboradores_posto"' in sql:
+                ChamadoColaborador.objects.bulk_create([novo])
+                ChamadoColaborador.objects.filter(pk=alvo).update(status_local='resolvido')
@@
-        self.assertEqual([sorted(p) for p in detalhes], [sorted(it['id'] for g in r.context['grupos'] for it in g['chamados'])])
+        self.assertEqual(len(detalhes), 1)
+        self.assertEqual(g['chamados'], [esperado])
@@
-        self.assertCountEqual([(grupo['cid'], it['id']) for grupo, it in pares], ChamadoColaborador.objects.values_list('colaborador_id', 'pk'))
-        self.assertEqual(next((grupo['n'], sum(grupo['cont'].values()), it['rotulo_linha']) for grupo, it in pares if it['id'] == novo.pk), (2, 2, 'Decidir'))
+        self.assertCountEqual([(grupo['cid'], it['id']) for grupo, it in pares], ChamadoColaborador.objects.exclude(pk=alvo).values_list('colaborador_id', 'pk'))
+        self.assertEqual(next((grupo['n'], sum(grupo['cont'].values()), it['rotulo_linha']) for grupo, it in pares if it['id'] == novo.pk), (1, 1, 'Decidir'))
+
+    def test_fecho_entre_particao_e_resumo_historico(self):
+        self.client.force_login(self.adm)
+        url = reverse('chamados:painel_gestao')
+        alvo = ChamadoColaborador.objects.values_list('pk', flat=True).first()
+        mudou = False
+        def fechar(execute, sql, params, many, context):
+            nonlocal mudou
+            if not mudou and '."assunto"' in sql and '."titulo"' in sql:
+                mudou = True
+                ChamadoColaborador.objects.filter(pk=alvo).update(status_local='resolvido')
+            return execute(sql, params, many, context)
+        with connection.execute_wrapper(fechar):
+            r = self.client.get(url, {'status': 'historico'})
+        self.assertTrue(mudou)
+        self.assertEqual(r.context['total'], 0)
+        it = self.client.get(url, {'status': 'historico'}).context['grupos'][0]['chamados'][0]
+        self.assertEqual((it['rotulo_linha'], it['estado_title']), ('Registro', 'Resolvido'))
```

### Teste — Navegador [nao verificado]

Aproveitar `ESTILO`, `ATIVAR` e as três larguras já disponíveis. `app/chamados/tests/test_smoke_central_limpa.py:50-77,95-118,190-216`.

```diff
@@ ESTILO
-        mede(cab, {padding:'7px 10px'}); mede(seta, {width:'12px',fontSize:'12px',color:rgb('#0078d4')});
-        mede(q('.hx-resumo-inicial'), {width:'24px',height:'24px',backgroundColor:rgb('#0078d4'),color:rgb('#ffffff')});
+        mede(cab, {padding:'7px 10px'}); mede(seta, {width:'12px',fontSize:'12px',fontWeight:'700',color:rgb('#0078d4')});
+        mede(q('.hx-resumo-inicial'), {width:'24px',height:'24px',borderRadius:'50%',fontSize:'11px',fontWeight:'700',backgroundColor:rgb('#0078d4'),color:rgb('#ffffff')});
@@
+        mede(q('.hx-resumo-posto'), {fontSize:'12px'});
+        mede(q('.hx-resumo-fala .hx-resumo-texto'), {fontSize:'12px',fontWeight:'700',color:rgb('#374151')});
+        mede(q('.hx-resumo-fala small'), {fontSize:'10px',color:rgb('#94a3b8')});
+        mede(q('.hx-resumo-casos'), {gap:'4px',flexWrap:'wrap'});
+        await esperar('Proposta visível', () => q('[data-proposta]').checkVisibility());
+        for (const el of [q('[data-proposta]'), q('.hx-resumo-dias')]) {
+          el.scrollIntoView({block:'center'}); const r=el.getBoundingClientRect();
+          confere(el.title && el.contains(document.elementFromPoint(r.x+r.width/2,r.y+r.height/2)), 'Título alcançável pelo mouse');
+          await ativar(el); confere(!q('.hx-grp-corpo').hidden, 'Título abre pessoa');
+          await ativar(el); confere(q('.hx-grp-corpo').hidden, 'Título fecha pessoa');
+        }
+        const nome=q('.hx-resumo-nome b'), texto=nome.firstChild;
+        for (const palavra of texto.data.matchAll(/\S+/g)) {
+          const r=document.createRange(); r.setStart(texto,palavra.index); r.setEnd(texto,palavra.index+palavra[0].length);
+          confere(r.getClientRects().length===1, 'Palavra inteira: '+palavra[0]);
+        }
         confere(q('.hx-grp-corpo').hidden && seta.textContent === '▸', 'Seta fechada'); clique(cab,'Abrir'); confere(!q('.hx-grp-corpo').hidden && seta.textContent === '▾', 'Seta aberta');
+        cab.focus(); await tecla('Tab',9);
+        for (const el of [cab,q('a[href^="tel:"]'),q('.hx-abrir-fio'),q('.hx-resumo-chamado')]) {
+          el.focus(); mede(el,{outlineStyle:'solid',outlineWidth:'2px',outlineColor:rgb('#0078d4'),outlineOffset:'-2px'});
+        }
@@
-          mede(linha.children[0], {fontSize:'11px',color:rgb('#0078d4')}); mede(linha.children[1], {fontSize:'12px',color:rgb('#374151')}); mede(linha.children[2], {fontSize:'10px',color:rgb('#94a3b8')});
+          mede(linha.children[0], {minWidth:'52px',fontSize:'11px',fontWeight:'600',color:rgb('#0078d4')}); mede(linha.children[1], {fontSize:'12px',color:rgb('#374151')}); mede(linha.children[2], {minWidth:'60px',fontSize:'10px',color:rgb('#94a3b8')});
@@
+        if (innerWidth===1920) {
+          const ref=document.createElement('div'); ref.style.cssText='position:absolute;visibility:hidden;border:1px solid #e2e8f0;padding:7px 10px';
+          ref.innerHTML='<div style="font-size:12px">Bia Resolver</div><div style="font-size:10px">Resolver Sul</div>'; document.body.append(ref);
+          confere(Math.abs(grupos[1].getBoundingClientRect().height-ref.getBoundingClientRect().height)<1,'Altura do cartão antigo');
+          ref.style.cssText='position:absolute;visibility:hidden;font-size:12px;padding:5px 10px 5px 44px;border-bottom:1px solid #f8fafc'; ref.textContent='Assunto';
+          confere(Math.abs(q('.hx-resumo-chamado').getBoundingClientRect().height-ref.getBoundingClientRect().height)<1,'Altura do chamado antigo'); ref.remove();
+        }
         clique(cab,'Fechar'); confere(q('.hx-grp-corpo').hidden && seta.textContent === '▸', 'Seta fechou');
+        if (innerWidth===1920) {
+          nome.scrollIntoView({block:'center'}); const r=document.createRange(); r.setStart(texto,0); r.setEnd(texto,7); const p=r.getBoundingClientRect();
+          for (const [type,x,buttons] of [['mousePressed',p.left+1,1],['mouseMoved',p.right-1,1],['mouseReleased',p.right-1,0]])
+            await enviar('Input.dispatchMouseEvent',{type,x,y:p.top+p.height/2,button:'left',buttons,clickCount:1});
+          confere(getSelection().toString().includes('Gustav') && q('.hx-grp-corpo').hidden,'Nome selecionável'); getSelection().removeAllRanges();
+        }
@@
-    def test_estilo_do_cartao_de_antes(self):
-        self.chamado(self.ana, 'chamados', urgencia='urgente')
+    @patch('escala.services.propositor.propostas')
+    def test_estilo_do_cartao_de_antes(self, propostas):
+        propostas.return_value = {'propostas': [{'colaborador_id': self.ana.pk}]}
+        self.chamado(self.ana, 'chamados', urgencia='urgente').followups.create(conteudo='Por ler', autor_tipo='colaborador')
@@
-        type(self.ana).objects.filter(pk=self.ana.pk).update(telefone='(00) 0000-0000 ramal')
+        type(self.ana).objects.filter(pk=self.ana.pk).update(nome='Gustavo Lima de Albuquerque Neto', telefone='(00) 0000-0000 ramal')
@@
-            self.navegar(ESTILO, dados, largura)
-        self.navegar(ESTILO + r"""
+            self.navegar(self.ATIVAR + ESTILO, dados, largura)
+        self.navegar(self.ATIVAR + ESTILO + r"""
```

A referência de altura reproduz as propriedades do desenho antigo no próprio navegador. Assim, alterações de métricas da fonte do ambiente não tornam a prova dependente de uma altura arbitrariamente fixada. `x_5_desenho_antigo.html.txt`, `app/static/css/hasner-ponto.css:48-53`.

### Conta do teto

| | Produto | Teste | [nao verificado]
|---|---:|---:|
| Peça atual, informado | 82 | 160 |
| Acréscimo líquido estimado pelo patch e x_3 | Até 34 | Até 58 |
| **Limite superior proposto** | **116** | **218** |
| Teto autorizado | 130 | 220 |

A conferência definitiva de linhas contra a base, a aplicação do patch e a execução permanecem [nao verificado]. Há espaço dentro do teto autorizado por x_6 para este desenho.

## 4. Casos e defeitos plantados

| Dados | Ação | Resposta certa |
|---|---|---|
| 40 pessoas, uma criação e um encerramento concorrentes | Intercalar após agrupamento | Cartão mantém palavra, estado e contagem da leitura original. `painel.py:474-513` |
| Chamado vivo durante a partição | Encerrar antes da consulta histórica | Entrada íntegra no histórico na leitura seguinte, com Registro e Resolvido. `painel.py:319-357`, `verbos.py:149-159` |
| Proposta e data completa | Mouse sobre os títulos, abrir e fechar | Alvo alcançável, expansão local. `_lista_resumo.html:67,79` |
| Nome longo, largura de 375 

[truncado em 20000 de 22015 caracteres]

## 31/12 00:32 · sessao 572f6c468d6c · O280 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 8 | proximo: devolver ao dono com a volta extra esgotada | onde: app/ponto/calculador/pausa_janela.py:88

## 1. B1, B2 e B3

**Os três casos específicos foram curados. B2 ainda tem uma situação de cadastro em que a dúvida fica calada.** `app/ponto/calculador/pausa_janela.py:79-88,121-127`

| Caso | Conta refeita | Resultado |
|---|---|---|
| B1 curta | 210 min, piso 0 | Sem pendência |
| B1 exatas | 240 min, piso 0 | Sem pendência |
| B1 controle | 300 min, piso 15 | 300 provisórios, com pendência |
| B2 ata vazia, nula ou incompleta | 540 min, piso 60 | 540 provisórios, com pendência |
| B2 ata confirmada | 540 − 60 | 480 min, sem pendência |
| B3 exatas | (3000,014 + 11399,986) / 60 | 240 min, sem desconto |
| B3 acima | (3000,014 + 11400,986) / 60 − 60 | 180,0166667 min |

`app/escala/models.py:20-24`, `app/ponto/calculador/pausa_janela.py:34-41,79-88,121-137`, `app/ponto/tests/test_o280_bateria_da_lei.py:6668-6678`.

## 2. Bloqueio remanescente de B2 — célula sem geradora

A célula sem geradora é admitida pelo modelo. Quando existe vínculo vigente, o juiz resolve seu dono pelo fallback. O produtor de papéis também admite essa célula pelo próprio DNA. `app/escala/models.py:1973-1977`, `app/escala/alimentacao.py:289-306`, `app/ponto/turnos.py:1665`.

Reprodução pela leitura:

- Escala 08–17, DNA com pausa 12–13, célula `trabalha=True`, geradora nula, ata nula.
- Batidas E08–S17, total de 540 minutos.
- `_ata_fecha` devolve `False`.
- `devida=60`, mas a comparação `None == ec.pk` devolve `False`. A pendência desaparece.

`app/ponto/calculador/pausa_janela.py:34-36,74-88`.

O pareador também deixa passar a ata vazia sem publicar recusa. O vínculo foi resolvido, portanto não aparece `sem vinculo`. `app/ponto/turnos.py:1745-1752`, `app/ponto/calculador/dia_e_pares.py:44-45`.

**Resultado:** 540 minutos provisórios sem aviso sobre a pausa. A mesma dúvida de B2 continua calada nessa configuração. Existe precedente de teste com célula de trabalho, DNA com marcos e geradora nula. `app/escala/tests/test_e4_parte5_copias.py:150-169`.

Ocorrência individual em produção e execução desse caso pela porta completa [nao verificado].

## 3. Situações de fronteira

| Situação | Resultado pela leitura |
|---|---|
| Dois blocos fechados, 120 + 180 min, ata vazia | Piso 15. Pendência em ambos os blocos. `pausa_janela.py:121-126` |
| Um bloco aberto | Impede desconto cadastral e preserva a pendência de aberto. `pausa_janela.py:64,80-81,95,97` |
| Folga trabalhada | Excluída da confirmação de pausa. Continua submetida à classificação da HE. `pausa_janela.py:70-72,80,110-114` |
| Célula de outra geradora | Controle da pausa fixa preservado. Pela porta real, a geradora vigente determina o vínculo. `pausa_janela.py:88`, `app/escala/alimentacao.py:289-306` |
| Hoje com turno aberto | A ausência de saída impede a confirmação prematura. `pausa_janela.py:64,80` |
| Pausa livre com horário declarado | A janela declarada tem precedência e a duração não se soma. `pausa_janela.py:75-76`, `app/ponto/juiz_batida.py:153-160` |
| `devida=0` | Sem nova pendência nem desconto. `pausa_janela.py:85-88,119-120` |
| Vínculo em memória sem posto | A composição utiliza o tipo de escala, o DNA e os marcos. `pausa_janela.py:52-76` |
| Ausência de vínculo | `devida=0`, com indicação de cadastro indisponível e pendência de vínculo. `app/ponto/juiz_batida.py:151-152`, `pausa_janela.py:60`, `dia_e_pares.py:44-45` |

## 4. Precisão e `continue`

O núcleo divide cada trecho por 60 antes da soma. O limiar novo soma os mesmos trechos em `timedelta` e divide uma vez. A diferença é de arredondamento, suficiente para corrigir B3. Os minutos publicados continuam vindo do núcleo. `app/ponto/calculador/nucleo.py:126-128`, `app/ponto/calculador/pausa_janela.py:27-32,121-122`.

O `continue` acontece depois de todos os resultados e pendências dos blocos serem publicados. A única operação restante seria o tratamento da pausa cadastral. `app/ponto/calculador/pausa_janela.py:116-138`.

## 5. Bateria e isolamento

Os novos valores esperados são escritos pela regra. B1 passa pelo juiz de turnos. B2 e B3 recebem blocos sintéticos, exercitando diretamente a composição. `app/ponto/tests/test_o280_bateria_da_lei.py:6668-6678,6717-6727`.

Os casos antigos mantêm seus valores esperados no diff fornecido. A execução fornecida relata 46 de 48 defeitos derrubados. `x_2_volta.patch`, `x_4_defeitos.txt:1-51`. Execução independente [nao verificado].

O caso de origem continua em 364 + 290 = **654 minutos**, com 60 de pausa batida e 651 de base. Os três minutos anteriores ao marco geram pendência de HE no cenário de teste, conforme L-097. `app/ponto/tests/test_o280_bateria_da_lei.py:6627,6741`, `app/ponto/calculador/pausa_janela.py:114`.

O diff fornecido respeita os dois arquivos autorizados. A busca dos chamadores encontrou a composição em `dia_e_pares.py:99` e a carga no comando de leitura em `app/ponto/management/commands/diff_calculador.py:75-81`. O selo também verifica a exclusividade da porta. `app/ponto/tests/test_s5b_porta_unica.py:49-75`.

Hash e teto independentes [nao verificado]. A cópia disponível não contém metadados Git. Identidade dos valores pagos, desempenho e suíte inteira [nao verificado]. [nao verificado]

## 6. Fila — oito itens

**Cinco lacunas de teste:** [nao verificado]

1. H7, pendência contaminada pelo dia vizinho. Sobrevivente informado. `pausa_janela.py:58,123-126`, `x_4_defeitos.txt:34`.
2. Suprimir a pendência de classificação indisponível. `pausa_janela.py:60`.
3. Suprimir o aviso de pausa abaixo do piso, preservando seus minutos. `pausa_janela.py:98`.
4. Corromper os campos `fonte` e `pausa_devida` da pausa fixa. `pausa_janela.py:99,117`.
5. Suprimir a pendência de HE quando existir exclusivamente `fora_dia`. `pausa_janela.py:113-114`.

Sobrevivência dos quatro últimos inferida pelas assertivas existentes. Execução [nao verificado]. `app/ponto/tests/test_o280_bateria_da_lei.py:6730-6752`.

**Outros três itens:**

6. G2 e B3 precisam de cobertura pela porta completa. `app/ponto/tests/test_o280_bateria_da_lei.py:6717-6721`.
7. G1 exige compensação de 0,5 minuto escrita no teste, sem campo próprio para o tempo degenerado descartado. `app/ponto/tests/test_o280_bateria_da_lei.py:6732`.
8. Pendências do dia aparecem repetidas em todos os blocos. `pausa_janela.py:97,126`.

D14 permanece sem efeito conhecido, conforme o dado fornecido. `x_4_defeitos.txt:6`.

PERGUNTAS DE LEI: 0

## 31/12 00:31 · sessao 8811c82d362f · TROCA-DE-POSTO-SEM-VINCULO · leitura · origem=Code

RESUMO: mesma classe, três correções de código e uma pendência de entrega | bloqueia 4 | fila 11 | proximo: cabe em 20 e 40 | onde: app/colaboradores/services/vinculo.py:1246

## 1. MESMA CLASSE? SIM

- **x_1, B4:** “Célula futura pode sobreviver sem vínculo que a cubra.” `app/colaboradores/services/vinculo.py:1273-1280`.
- **x_2, B1:** “Após seu término, o vínculo aberto volta a responder em A. A ficha permanece em B.” `app/colaboradores/services/vinculo.py:1244-1266`.

Ambos descrevem perda de coerência da vigência a partir do corte. Cabe a volta adicional autorizada em x_5, conforme `CLAUDE.md:230-254`.

## 2. Os cinco achados

| Achado | Procede? | Produtor | Incidência fornecida em x_6 | Decisão |
|---|---|---|---|---|
| 1. Sobreposição | Sim | `corrigir_escala_retroativa --novo-trecho`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:195` | Uma pessoa com sobreposição hoje, zero com duas vigências amanhã, zero com célula de hoje apontando para o trecho finito | **Segura** |
| 2. Absorvido | Sim | Vinculação normal, `app/colaboradores/services/vinculo.py:300` e `:907` | 40 vínculos de 32 pessoas, um com início futuro. Colisão exatamente amanhã [nao verificado] | **Segura** |
| 3. Holerite concorrente | Sim | Publicação pelo DP, `app/holerite/views.py:1705-1717` | Quantidade e competência dos publicados [nao verificado] | **Saldo anterior à peça** |
| 4. Exceção engolida | Sim | Gaveta do posto, `app/colaboradores/views.py:857` | Ocorrências reais [nao verificado] | **Segura** |
| 5. PRONTO | Parcialmente cumprido | `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:219` | x_6 apresenta 1.603 testes e 19 mutantes detectados | **Segura o encerramento da obra** |

Os achados 1, 2 e 4 têm produtor existente e atingem diretamente o caminho alterado. A incidência pequena favorece trava e aviso simples, conforme `CLAUDE.md:166-180,250-273`.

### 1 — Vigências sobrepostas

A condição exata é existir outro vínculo iniciado antes do corte, diferente daquele selecionado para a cisão, que satisfaça `vinculo_cobre_a_data(ec, inicio)`. Deve ser conferida também quando o vínculo selecionado termina hoje, pois o retorno antecipado poderia deixar o outro vínculo em A. `app/escala/alimentacao.py:221-232`, `app/colaboradores/services/vinculo.py:1246-1248`.

A recusa deve preservar operações em que todos os vínculos relevantes já estão no destino. A correção do cadastro sobreposto exige decidir qual vigência preservar. A troca de posto pode recusar o ato por inteiro, conforme a borda 2(d) de x_4 e `CLAUDE.md:176-180`.

**Quem passa a ser recusado hoje:** zero pessoas no contraexemplo específico da célula apontando para o trecho finito, segundo x_6. A única pessoa com sobreposição hoje ainda precisaria ser examinada pelo juiz, inclusive pelo desempate quando inexiste célula. A identidade e a incidência exata da guarda proposta estão [nao verificado]. `app/escala/alimentacao.py:289-307`.

### 2 — Absorvido iniciado amanhã

O absorvido inativo sem fim não declara vigência. Mesmo assim, ocupa a chave única `(colaborador, data_inicio)`. `app/escala/alimentacao.py:205-211`, `app/escala/models.py:1271`.

A condição exata, dentro do ramo que precisa criar o sucessor, é:

```python
any(ec.data_inicio == inicio and not tem_vigencia_declarada(ec)
    for ec in vinculos)
```

A recusa preserva as bordas autorizadas, inclusive a pessoa sem vínculo declarado e o futuro válido que já começa amanhã. Reativar o absorvido significaria alterar um registro que nunca vigeu. `app/colaboradores/services/vinculo.py:876-881,1257-1264`.

**Quem passa a ser recusado hoje:** entre zero e uma pessoa, conforme o único início futuro de x_6. O dia exato desse início e a necessidade de cisão estão [nao verificado].

### 3 — Publicação concorrente

A corrida existe. O publicador trava o lote e carimba sua publicação, enquanto a troca trava empresas, pessoa e vínculos. Esses dois caminhos carecem de uma trava compartilhada com o publicador. `app/holerite/management/commands/processar_lote_holerite.py:124-147`, `app/colaboradores/views.py:795-802`.

- Existe holerite publicado alcançando amanhã? **[nao verificado]**. x_6 apresenta os campos dos modelos, sem contagem de holerites publicados por competência. [nao verificado]
- Quem publica? Usuário autorizado a editar folha, mediante confirmação manual da publicação. `app/holerite/views.py:1678-1717`.
- Em que dia? A competência 01/2027, pelo corte 21, termina em 20/01/2027. O código de publicação não exige que esse encerramento tenha ocorrido. O dia efetivo da publicação pelo DP está [nao verificado]. `app/ponto/janelas.py:23-35`, `app/holerite/views.py:1686-1733`.
- A mesma deficiência antecede a peça. A vinculação normal grava o vínculo e depois regenera as células. O suplemento futuro percorre somente as células existentes. `app/colaboradores/services/vinculo.py:307-350,370-385`, `app/ponto/services/cadastro_futuro.py:50-67`.

**Saldo do publicador compartilhado**, pelo limite de escopo do PRINCÍPIO. A troca nova já acrescenta a conferência antecipada mesmo sem célula. Resolver a serialização de todos os publicadores e escritores excede esse conserto pequeno. `app/colaboradores/services/vinculo.py:1249-1255`, `CLAUDE.md:170-180`.

### 4 — Exceção verdadeira engolida

A gaveta deve capturar a mesma tupla da transferência:

```python
except (ValueError, EntregaNaoTravada) as e:
```

`EntregaNaoTravada` deriva de `RuntimeError`. Precisa ser incluída expressamente por representar uma recusa da guarda existente. `app/folha/export.py:708-727`, `app/colaboradores/views.py:1716`.

O `_tx.set_rollback(True)` permanece indispensável. Ao capturar uma recusa no meio do lote, ele desfaz também as pessoas anteriores. Uma exceção verdadeira que escapa do `atomic` já provoca rollback. `app/colaboradores/views.py:837-870`.

A catraca estrutural não apanha o novo `break` seguido de retorno porque procura o retorno dentro do próprio handler. `app/core/tests/test_contract_excecoes_engolidas.py:25-70`.

**Atenção à porta individual.** `vincular_posto` já tinha captura ampla e consta do passivo permitido. Contudo, x_3 mostra que o carregador anteriormente ficava fora dessa captura. Proponho restaurar a propagação de defeitos do serviço novo, preservando o toast histórico da gravação da ficha e da trilha. `app/core/tests/test_contract_excecoes_engolidas.py:78-84`, `app/colaboradores/views.py:429-474`, `app/colaboradores/tests/test_lote3_c6_recusa_nada_gravado.py:230-264`.

O teste da linha 203 passa a exigir propagação de `RuntimeError` nas três portas de troca e recupera a mesma prova na retirada. Em todas, conserva a conferência de posto e histórico intactos. `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:198-212`.

### 5 — Certificação

Confirmado pelo dado fornecido em x_6:

- 373 + 841 + 389 = **1.603 testes**, sem falhas inesperadas, incluindo 23 falhas esperadas. [nao verificado]
- **19 de 19 mutantes detectados**.
- O teste de navegador existe para as três portas. O mutante d2 acusa especificamente essa prova. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:219-243`.

Ainda faltam evidências:

- RED na base, certificação individual do navegador e suíte após a volta adicional [nao verificado]. `CLAUDE.md:174-178`. [nao verificado]
- A lista individual dos 71 com valores financeiros antes e depois, no **AVISO AO RONALD** exigido pelo Pronto de x_4, item (4) [nao verificado].
- Leitura final e APROVA-DIFF [nao verificado].

A lista é exigência do encerramento integral. O próprio aval coloca seu tratamento depois de (1) estar no ar e reserva a gravação ao `!` do dono.

A medida original é de 71 pessoas, com 18 diferenças de cidade, praça ou marca de feriado, conforme x_4. A estratificação financeira exigida por `CLAUDE.md:264-270` permanece [nao verificado].

## 3. Diff proposto

Texto somente. **14 linhas adicionais de produto e 39 de teste**, contando conservadoramente todas as linhas acrescentadas, inclusive substituições. [nao verificado]

### Produto

```diff
--- a/app/colaboradores/services/vinculo.py
+++ b/app/colaboradores/services/vinculo.py
@@ -1246,3 +1246,7 @@
     cinde = atual is not None and vinculo_cobre_a_data(atual, inicio)
-    if (not cinde or atual.posto_id == posto.pk) and all(ec.posto_id == posto.pk for ec in futuros):
+    sem_troca = (not cinde or atual.posto_id == posto.pk) and all(ec.posto_id == posto.pk for ec in futuros)
+    if any(ec != atual and vinculo_cobre_a_data(ec, inicio) and ec.data_inicio < inicio
+           and (not sem_troca or ec.posto_id != posto.pk) for ec in vinculos):
+        raise ValueError('Há outro vínculo de escala vigente no início da troca. Revise as vigências de escala antes de trocar o posto.')
+    if sem_troca:
         return aviso_troca_posto(atual, posto, anterior, futuros[0].data_inicio) if futuros and atual and atual.posto_id != posto.pk else None
@@ -1256,3 +1260,5 @@
     novo, barrados = None, []
     if cinde and (not futuros or futuros[0].data_inicio > inicio):
+        if any(ec.data_inicio == inicio and not tem_vigencia_declarada(ec) for ec in vinculos):
+            raise ValueError('A data de início está ocupada por vínculo sem vigência. Revise o cadastro de escala antes de trocar o posto.')
         fim = min((d for d in (atual.data_fim, futuros[0].data_inicio - datetime.timedelta(days=1)
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -432,3 +432,4 @@
         nome_posto = posto.nome

+    levando_escala = False
     try:
@@ -443,5 +444,7 @@
         with _tx.atomic():
+            levando_escala = True
             colaborador = _travar_para_o_posto([cid], posto)[cid]
             _posto_antes = colaborador.posto
             aviso = levar_vinculo_para_posto(colaborador, posto, hoje + timedelta(days=1), hoje=hoje, autor=request.user)
+            levando_escala = False
             colaborador.posto = posto
@@ -450,3 +453,5 @@
                               autor=request.user, posto=posto, motivo='transferencia')
     except Exception as e:
+        if levando_escala and not isinstance(e, (ValueError, EntregaNaoTravada)):
+            raise
         if is_htmx:
@@ -856,3 +861,3 @@
                     avisos.append((colab.nome, levar_vinculo_para_posto(colab, posto, hoje + timedelta(days=1), hoje=hoje, autor=request.user)))
-                except Exception as e:
+                except (ValueError, EntregaNaoTravada) as e:
                     _tx.set_rollback(True)
--- a/app/escala/folgas.py
+++ b/app/escala/folgas.py
@@ -767,4 +767,4 @@
     if any(abs((f.data - inicio).days) <= 31 or
            (f.data >= inicio and (not novo or not vinculo_cobre_a_data(novo, f.data))) for f in manuais):
-        raise ValueError('Há folga lançada à mão perto da troca. Tire a folga no Plano de folgas e troque o posto de novo.')
+        raise ValueError('Há folga lançada à mão que impede a troca. Confira o Plano de folgas e corrija somente lançamentos incorretos. Se a folga passada foi real, preserve-a e tente novamente quando estiver a mais de 31 dias do início da troca.')
     yield
```

### Testes [nao verificado]

```diff
--- a/app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py
+++ b/app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py
@@ -121,2 +121,26 @@

+    def test_vigencias_recusam_sem_gravar(self):
+        for fim in (HOJE, FIM, None):
+            with self.subTest(fim=fim), transaction.atomic():
+                self.ec()
+                if fim is None:
+                    self.ec(AMANHA, ativa=False)
+                    frase = 'vínculo sem vigência'
+                else:
+                    finito = self.ec(HOJE, data_fim=fim, ativa=False)
+                    self.celula(finito, HOJE)
+                    frase = 'outro vínculo de escala vigente'
+                antes = self.retrato()
+                for porta in PORTAS:
+                    self.assertIn(frase, self.texto(self.trocar(porta)))
+                    self.assertEqual(self.retrato(), antes)
+                transaction.set_rollback(True)
+
+    def test_absorvido_sozinho_nao_cria_vinculo(self):
+        self.ec(AMANHA, ativa=False)
+        antes = list(EscalaColaborador.objects.values())
+        self.trocar()
+        self.assertEqual(Colaborador.objects.get(pk=self.pessoa.pk).posto_id, self.B.pk)
+        self.assertEqual(list(EscalaColaborador.objects.values()), antes)
+
     def test_foto_integral_conserva_fase(self):
@@ -196,3 +220,3 @@
                     self.ec(JANEIRO, data_fim=JANEIRO + timedelta(days=4))
-                frase = 'competência entregue' if empresa else 'Há folga lançada à mão perto da troca. Tire a folga no Plano de folgas e troque o posto de novo.'
+                frase = 'competência entregue' if empresa else 'Há folga lançada à mão que impede a troca. Confira o Plano de folgas e corrija somente lançamentos incorretos. Se a folga passada foi real, preserve-a e tente novamente quando estiver a mais de 31 dias do início da troca.'
                 if empresa:
--- a/app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py
+++ b/app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py
@@ -203,10 +203,9 @@
-    def test_falha_do_carregador_recusa_sem_gravar_posto_nem_historico(self):
+    def test_falha_do_carregador_propaga_sem_gravar_posto_nem_historico(self):
         for porta in ('vincular_posto', 'posto_add_colab', 'transferir_posto'):
             with self.subTest(porta=porta), patch('colaboradores.services.vinculo.vinculo_do_dia_carregado',
                                                  side_effect=RuntimeError('leitura falhou')):
-                if porta == 'transferir_posto':
-                    self.assertRaisesMessage(RuntimeError, 'leitura falhou', self._post, porta, self.posto_b, htmx=True)
-                else:
-                    resposta = self._post(porta, self.posto_b, htmx=True)
-                    self.assertIn('leitura falhou', resposta.content.decode() + resposta.get('HX-Trigger', ''))
+                self.assertRaisesMessage(RuntimeError, 'leitura falhou', self._post, porta, self.posto_b, htmx=True)
                 self._assert_posto_e_historico_intactos()
+        with patch.object(alimentacao, 'vinculo_do_dia_carregado', side_effect=RuntimeError('leitura falhou')):
+            self.assertRaisesMessage(RuntimeError, 'leitura falhou', self._post, 'posto_remove_colab', self.posto_a, htmx=True)
+        self._assert_posto_e_historico_intactos()
--- a/app/colaboradores/tests/test_gaveta_do_posto.py
+++ b/app/colaboradores/tests/test_gaveta_do_posto.py
@@ -20,2 +20,3 @@
 from escala.services.semana_do_posto import grade_do_posto
+from folha.export import EntregaNaoTravada
 from ponto.models import Batida
@@ -244,4 +245,9 @@
         antes = self.lugares()
-        with patch('colaboradores.views.levar_vinculo_para_posto', side_effect=['', ValueError('recusa do vínculo')]):
-            self.recusa(self.por(dora, elis), 'recusa do vínculo', elis, lugares=antes)
-        self.assertFalse(HistoricoVinculo.objects.filter(colaborador=dora).exists())
+        for erro in (ValueError, EntregaNaoTravada, RuntimeError):
+            with self.subTest(erro=erro), patch('colaboradores.views.levar_vinculo_para_posto', side_effect=['', erro('recusa do vínculo')]):
+                if erro is RuntimeError:
+                    self.assertRaisesMessage(RuntimeError, 'recusa do vínculo', self.por, dora, elis)
+                else:
+                    self.recusa(self.por(dora, elis), 'recusa do vínculo', elis, lugares=antes)
+            self.assertEqual(self.lugares(), antes)
+            self.assertFalse(HistoricoVinculo.objects.filter(colaborador=dora).exists())
```

### Conta do teto

| | Atual, informado | Adições | Limite superior proposto | Teto |
|---|---:|---:|---:|---:|
| Produto | 130 | 14 | **144** | 150 |
| Teste | 280 | 39 | **319** | 320 | [nao verificado]

A conta é conservadora. O total efetivo contra `890db2ce38` está [nao verificado], pois a cópia não disponibiliza metadados Git. Aplicação do patch e execução dos testes [nao verificado].

## 4. Casos de teste [nao verificado]

| Dados | Ação | Resposta certa |
|---|---|---|
| A aberto e trecho finito até 31/12, célula de hoje do finito | Trocar nas três portas | Recusa explícita e retrato integral intacto |
| A aberto e trecho finito terminando hoje, célula de hoje do finito | Trocar nas três portas | Mesma recusa, inclusive antes do retorno antecipado |
| A aberto e absorvido iniciando amanhã | Trocar nas três portas | Recusa de cadastro, sem colisão SQL |
| Somente absorvido iniciando amanhã | Trocar | Ficha B, vínculo absorvido integralmente preservado |
| Carregador lança `RuntimeError` | Três portas e retirada | Exceção propaga, ficha e histórico intactos |
| Segunda pessoa do lote lança `ValueError` ou `EntregaNaoTravada` | Adicionar lote | 409 e rollback integral |
| Segunda pessoa do lote lança `RuntimeError` | Adicionar lote | Exceção propaga e rollback integral |
| Folga manual passada verdadeira | Trocar | Recusa com orientação de preservar o fato |

Os casos reutilizam os auxiliares e provas existentes em `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:71-121,186-204`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:198-212` e `app/colaboradores/tests/test_gaveta_do_posto.py:235-247`.

### Quatro defeitos a plantar

| Mutante | Trecho literal defeituoso |
|---|---|
| Ignora a sobreposição quando o selecionado termina hoje | `if cinde and any(ec != atual and vinculo_cobre_a_data(ec, inicio) and ec.data_inicio < inicio` |
| Deixa passar a colisão com absorvido | `if any(ec.data_inicio == inicio and tem_vigencia_declarada(ec) for ec in vinculos):` |
| Volta a engolir defeito na gaveta | `except Exception as e:` |
| Volta a engolir defeito do serviço novo na porta individual | `if False and levando_escala and not isinstance(e, (ValueError, EntregaNaoTravada)):` |

Sítios de mutação em `app/colaboradores/services/vinculo.py:1246-1258` e `app/colaboradores/views.py:451,857`. Resultado dos quatro mutantes propostos [nao verificado].

## 5. Frase da folga passada

Cabe trocar somente a frase.

> Há folga lançada à mão que impede a troca. Confira o Plano de folgas e corrija somente lançamentos incorretos. Se a folga passada foi real, preserve-a e tente novamente quando estiver a mais de 31 dias do início da troca.

Mantém a condição existente e evita orientar a eliminação de um fato histórico. `app/escala/folgas.py:765-769`.

## 6. Saldo após a volta proposta

1. Serialização do publicador de holerites com os escritores de vínculo. `app/holerite/management/commands/processar_lote_holerite.py:124-147`.
2. Contador C5 duplicado pela fotografia. `app/chamados/management/commands/auditar_invariantes_chamados.py:1564-1584`.
3. Corrida com o gerador de células. `app/ponto/portas/celula.py:1666-1696`.
4. Invalidação abrangente do previsto. `app/ponto/services/fechamento.py:2118-2135`.
5. Painel operacional antecipa o posto da ficha. `app/core/services/painel_op.py:250-255`.
6. Semana pode duplicar pessoa-dia entre postos. `app/escala/services/semana_do_posto.py:135-143`.
7. Supervisão, API e gaveta individual antecipam posto ou vínculo futuro. `app/colaboradores/mixins.py:263-265`, `app/api/views.py:917-929`, `app/colaboradores/services/drawer.py:28-38`.
8. Empresa relida divergente em outros escritores. `app/escala/views_plano_folgas.py:132-141`.
9. Trilha auxiliar tolerante a falha. `app/ponto/portas/celula.py:466-490`.
10. Resposta técnica da falha de ficha ou histórico no lote. `app/colaboradores/views.py:861-868`.
11. Captura ampla histórica da gravação individual, registrada no passivo. `app/core/tests/test_contract_excecoes_engolidas.py:84`.

**DECIDIDO PELA LEI:** prosseguir com a volta pequena, condicionada aos portões de certificação e ao Pronto de x_4. As recusas propostas aplicam a vigência existente, a unicidade do b

[truncado em 20000 de 20082 caracteres]

## 31/12 00:27 · sessao 7f67d0c2ab87 · RETRATO-POR-EVENTO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/folha/management/commands/lavrar_retrato_folha.py:58

Cura entregue na cópia, sem commit. [nao verificado]

### Decisões

- **E-1:** espera somente evento vivo com pedido de recálculo aberto. Seleção e releitura sob trava usam a mesma condição. `lavrar_retrato_folha.py:58,99,119`
- **E-2:** fechamento com `derivado_em` vazio continua bloqueando. `lavrar_retrato_folha.py:66`
- **E-3:** assinatura do fato preservada, inclusive na baixa posterior. `lavrar_retrato_folha.py:63-65`
- **E-4:** limite de tentativas preservado. Os dois campos adicionais vêm na consulta existente. `chamados/reconciliador.py:1582`, `lavrar_retrato_folha.py:52-59`

### Teto

Medido por `git diff --numstat HEAD`.

| Arquivo | Entram | Saem | Teto |
|---|---:|---:|---:|
| [lavrar_retrato_folha.py](folha/management/commands/lavrar_retrato_folha.py) | 6 | 4 | 10 |
| [test_retrato_por_fato.py](folha/tests/test_retrato_por_fato.py) | 20 | 3 | 20 |

`git diff --check HEAD` passou. [nao verificado]

### RED-CERTO

Motivos previstos do vermelho na BASE, por leitura.

| Teste | Motivo | [nao verificado]
|---|---|
| `test_origem_da_manha_ate_as_duas_barras` | Fato antigo sem pedido bloqueia a atualização das 09:25. `test_retrato_por_fato.py:86-89` |
| `test_pedido_baixado_na_fila_libera_retrato` | A baixa financeira ocorre e o fato ainda impede a atualização. `test_retrato_por_fato.py:219-220` |

Os controles de pedido aberto, tentativas esgotadas e `derivado_em` vazio estão em `test_retrato_por_fato.py:181-227`.

### Três defeitos a plantar

Todos em `app/folha/management/commands/lavrar_retrato_folha.py:58`, substituindo o trecho literal:

```python
conta_pendente = pendente and pedido is not None and recalculado is None
```

| Troca | Teste que deve cair | [nao verificado]
|---|---|
| `conta_pendente = pendente and recalculado is None` | `test_origem_da_manha_ate_as_duas_barras` |
| `conta_pendente = pendente and pedido is not None` | `test_pedido_baixado_na_fila_libera_retrato` |
| `conta_pendente = False` | `test_evento_na_fila_morto_e_antigo_processado_tarde` |

LEI-AKITA: origem=`lavrar_retrato_folha.py:58`, testemunha=`EventoCelula.pedido_recalculo` e `recalculado_em`, RED=`test_retrato_por_fato.py:89,220`, quem-mais-le=telas da Folha e frescor (`views_retrato.py:202,225`), juizes novos=0, padrao=Transactional Outbox.

**[nao verificado]** Execução dos REDs, mutantes e suíte. A certificação cabe ao Code e ao opus verificador. [nao verificado]

## 31/12 00:25 · sessao 64b987ed8bfb · O280 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 6 | proximo: devolver ao dono após a volta | onde: app/ponto/calculador/cadastro.py:36,79

## 0. Os três bloqueios da leitura anterior

### B1 — Continua bloqueando. Fevereiro quebra a correção.

A volta carrega integralmente o mês anterior e o seguinte. O juiz diário procura a folga mais próxima em todo o histórico do vínculo. As janelas ainda podem produzir respostas diferentes. `app/ponto/calculador/cadastro.py:36-37`, `app/escala/alimentacao.py:97-108`, `app/escala/models.py:1624-1638`.

Contraexemplo sintético, sem célula, em um vínculo 12x36 com folgas em **31/01/2026 e 31/03/2026** e jornada de 720 minutos.

| Consulta de 01/03/2026 | Folga escolhida | Distância | Previsto |
|---|---|---:|---:|
| Juiz diário | 31/01 | 29 dias | 720 |
| Lote restrito a 01/03 | 31/03 | 30 dias | 0 |
| Lote abrangendo janeiro e março | 31/01 | 29 dias | 720 |

Esses resultados decorrem da paridade aplicada pelo juiz. A janela do lote restrito começa em fevereiro e exclui janeiro. A propriedade de invariância ao recorte continua violada. `app/escala/models.py:1624-1638`, `app/escala/utils.py:2463-2472`.

Uma referência pertencente ao próprio mês está a, no máximo, 30 dias da data julgada. Carregar essa margem em ambas as extremidades permite preservar inclusive o desempate pela folga anterior. `app/escala/models.py:1626-1638`.

### B2 — Curado nos casos apontados.

| Caso | Resposta | Onde |
|---|---|---|
| Somente vínculo encerrado | Sem vínculo no dia | `app/ponto/calculador/cadastro.py:61-62` |
| Somente vínculo futuro | Sem vínculo no dia | `app/ponto/calculador/cadastro.py:61-62` |
| Encerrado e outro futuro | Buraco entre vínculos | `app/ponto/calculador/cadastro.py:61-62` |
| Vínculo sem posto | A causa de município ausente aparece. A FK posto é obrigatória no cadastro persistido | `app/ponto/calculador/cadastro.py:65-66`, `app/escala/models.py:1129` |
| Posto sem município | Causa explícita | `app/ponto/calculador/cadastro.py:65-66` |
| 6x1 sem folga semanal, com FolgaDia no mês | O juiz reconhece a folga cadastrada e dispensa a causa de ausência | `app/escala/models.py:1508-1521,1551-1584` |

### B3 — Continua bloqueando. A correção introduziu uma resposta incorreta em dia de folga.

| Caso | Previsto | Declarado | Cadastrado |
|---|---:|---:|---:|
| Jornada de 720 min, uma pausa de 60 | 660 | 60 | 60 |
| Jornada de 720 min, duas pausas de 85 | 550 | 170 | 170 |
| Jornada de 720 min, duração livre de 60 | 720 | 0 | 60 |
| **Folga sem célula, template com duas pausas de 85** | **0** | **170** | **170** |

As três primeiras respostas seguem os leitores para um dia de trabalho com cadastro correspondente. A quarta viola o contrato do intervalo declarado. `app/ponto/calculador/cadastro.py:72-79`, `app/escala/utils.py:2405-2424,2463-2468,2501-2517`, `app/ponto/juiz_batida.py:154-160`.

Na folga, o template continua fornecendo as duas pausas. O previsto desconta zero, mas a nova condição `len(pausas) > 1` devolve diretamente 170. O resultado correto para **intervalo já descontado do previsto** é zero. `app/escala/models.py:1469-1475`, `app/ponto/calculador/cadastro.py:79`, `app/escala/utils.py:2394-2414`.

A origem compartilhada também continua lendo somente a primeira pausa. Seus leitores incluem:

- Motor que paga — `app/ponto/motor_calculo_v2.py:1570-1592`.
- Espelho — `app/ponto/services/espelho.py:1214-1219`.
- Exportação — `app/folha/porta_export.py:595`.
- Calculador anterior — `app/ponto/calculador/alimentacao.py:643`, `app/ponto/calculador/periodo.py:518-522`.

A correção de 170 minutos no dia trabalhado funciona localmente. A autoridade compartilhada permanece divergente. `app/ponto/calculador/cadastro.py:79`, `app/escala/utils.py:2415-2424`.

## 1. Motor de hoje

A volta preservou o código de produção da régua apresentado em x_1. A comparação estática mantém os seguintes comportamentos.

| Ramo | Resultado | Onde |
|---|---|---|
| Praça nula, objeto ou PK inteiro | Preservado | `app/core/regua_cct.py:243-283` |
| Empate, inclusive com aplicação geral disponível | Preservado | `app/core/regua_cct.py:284-294` |
| Vigência inclusiva e precedência praça/empresa | Preservadas | `app/core/regua_cct.py:280-294` |
| Empresa nula | Sem aplicação. FK empresa obrigatória | `app/core/models.py:149-152`, `app/core/regua_cct.py:274` |
| Empresa CLT ou sem regime | Preservado | `app/core/regua_cct.py:419-432` |
| Kwargs explícitos | Mantida a sobrescrita da prorrogação e os demais `setdefault` | `app/core/regua_cct.py:495-508` |
| Interruptor desligado | Preservado | `app/core/regua_cct.py:525-540` |
| Impressão da régua | Preservada | `app/core/regua_cct.py:450-492` |

O teste dos três regimes verifica fonte e impressão com prorrogação explícita passada pelo chamador. `app/core/tests/test_regua_pela_empresa.py:148-153`.

Pessoa efetivamente recebendo parâmetro financeiro diferente, igualdade da folha, espelho e TXT nas quatro competências e desempenho individual **[nao verificado]**.

## 2. Lote contra consulta diária

A seleção continua delegada aos mesmos juízes.

| Situação | Veredito | Onde |
|---|---|---|
| Vínculo encerrado, futuro ou ausente | Preserva vigência e seleção | `app/escala/alimentacao.py:221-232,286-308` |
| Sobreposição de vínculos | Geradora válida vence, depois atividade e início | `app/escala/alimentacao.py:286-308` |
| Célula apagada | Usa o fallback aritmético | `app/escala/models.py:1354-1363` |
| Geradora vencida ou ausente | Devolve ausência | `app/escala/alimentacao.py:286-305` |
| Troca de posto, praça e município | Usa o vínculo do dia | `app/ponto/calculador/cadastro.py:40-54`, `app/core/feriados.py:161-168` |
| Convenção vencendo naquele dia | Inclui o último dia | `app/core/regua_cct.py:280-282` |
| Feriado municipal durante troca | Respeita o município diário | `app/core/feriados.py:57-67,161-168` |
| Foto de folgas do mês inteiro | Preservada | `app/escala/alimentacao.py:97-108` |
| Referência de fase fora dos meses carregados | **Diverge, B1** | `app/escala/models.py:1624-1638` |

## 3. Causas

- Entrada sem pessoas devolve mapa vazio, conforme o contrato da porta. `app/ponto/calculador/cadastro.py:27-33`.
- Pessoa sintética sem empresa recebe a causa genérica de regime ausente. A ausência de empresa é indistinguível nessa resposta e a FK persistida é obrigatória. `app/colaboradores/models.py:323`, `app/core/regua_cct.py:419-432`.
- Dia trabalhado sem hora inicial ou final recebe causa de escala indeterminada e previsto zero. `app/ponto/calculador/cadastro.py:74-75`, `app/escala/utils.py:2466-2468`.
- Ausência de carga semanal recebe fonte explícita em `parametros`, com minutos indeterminados. `app/core/regua_cct.py:344-348`, `app/ponto/calculador/cadastro.py:53-54`.

## 4. Madrugada

O cadastro é indexado por pessoa e dia da jornada. Os pares carregam a data julgada pela fatia 2, e a bateria usa essa mesma data para selecionar o cadastro. `app/ponto/calculador/cadastro.py:46-52,84`, `app/ponto/calculador/dia_e_pares.py:39-62`, `app/ponto/tests/test_v3_cadastro_por_dia.py:65-75`.

O caso de origem contém a expectativa de 654 minutos, pausa de 60 e indenização zero. `app/ponto/tests/test_v3_cadastro_por_dia.py:24,75`.

Execução do caso e cálculo dos segundos originais **[nao verificado]**.

## 5. Consultas

Seis carregamentos coletivos por empresa, com as pessoas previamente carregadas.

| Carga | Onde |
|---|---|
| Células | `app/escala/alimentacao.py:78-84` |
| Vínculos | `app/ponto/calculador/cadastro.py:21-22` |
| Folgas | `app/escala/alimentacao.py:104-108` |
| Feriados | `app/core/feriados.py:96-98` |
| Aplicações e sindicatos | `app/core/regua_cct.py:243-248` |
| Carga semanal | `app/core/regua_cct.py:327-332` |

Posto, praça, município, tipo de escala, empresa e sindicato são carregados por `select_related`. A seleção inicial das pessoas acrescenta uma consulta por empresa no comando. `app/ponto/calculador/cadastro.py:21-22`, `app/core/regua_cct.py:243`, `app/ponto/management/commands/diff_calculador.py:74`.

O teto de consultas é constante com o número de pessoas e dias. A confirmação executada das seis consultas e da ausência de N+1 **[nao verificado]**.

## 6. Decisões do pedido e aval

| Decisão | Veredito | Onde |
|---|---|---|
| C-1 | Incompleta, B1 e B3 | `app/ponto/calculador/cadastro.py:36-79` |
| C-2 | Carregamento coletivo implementado | `app/ponto/calculador/cadastro.py:34-41` |
| C-3 e C-4 | Preservadas por comparação estática | `app/core/regua_cct.py:272-294,392,495-553` |
| C-5 | Alimentação de feriados implementada | `app/escala/utils.py:2394,2412,2427,2462` |
| C-6 | Implementada, inclusive intermitente | `app/ponto/calculador/cadastro.py:80-83` |
| C-7 | Casos de B2 corrigidos | `app/ponto/calculador/cadastro.py:55-75` |
| C-8 | Mesmo modo do DIFF | `app/ponto/management/commands/diff_calculador.py:66-85` |
| C-9 | Respeitada conforme o diff fornecido. Conferência independente pelo Git [nao verificado] | |
| C-10 | Guarda direta preservada. Nova possibilidade de desvio descrita na fila | `app/core/tests/test_regua_pela_empresa.py:324-420` |

O item 3 do aval permanece incompleto devido à divergência temporal de B1 e à inconsistência da régua diária de B3. `app/ponto/calculador/cadastro.py:36-37,79`.

Teto informado de 140 linhas de produto e 100 de teste, RED anterior à implementação, mutantes executados, suíte inteira e provas de preservação exigidas pelo dono **[nao verificado]**. [nao verificado]

## 7. Testes [nao verificado]

As expectativas numéricas da tabela são explícitas. A volta acrescentou casos de virada de mês, causas, duas pausas e verificação dos quatro marcos da célula. `app/ponto/tests/test_v3_cadastro_por_dia.py:24-41,68-85`.

Cinco defeitos que escapam às novas asserções por inspeção:

1. Janela insuficiente quando fevereiro separa a data da folga mais próxima. `app/ponto/tests/test_v3_cadastro_por_dia.py:81-85`.
2. Declarar 170 minutos descontados em folga com duas pausas no template. O caso 20 verifica os dias trabalhados. `app/ponto/tests/test_v3_cadastro_por_dia.py:41,65-71`.
3. Zerar o intervalo cadastrado por duração livre. A tabela fixa o modo de intervalo e a propriedade coletiva compara a saída consigo mesma em outras janelas. `app/ponto/tests/test_v3_cadastro_por_dia.py:51,86-89`.
4. Apagar o ciclo devolvido em `CadastroDia`, mantendo os parâmetros calculados internamente. `app/ponto/tests/test_v3_cadastro_por_dia.py:68-75`.
5. Acusar folga indefinida num 6x1 que possui FolgaDia no mês. As folgas lançadas da propriedade pertencem a vínculos 12x36. `app/ponto/tests/test_v3_cadastro_por_dia.py:56,81-85`, `app/ponto/tests/test_selo_lotes_fechamento.py:42-45`.

Sobrevivência à suíte inteira **[nao verificado]**. [nao verificado]

## 8. Selos

A troca de nome mantém a guarda contra novas consultas diretas ao modelo. O selo da árvore continua exigindo os quatro arquivos declarados, e o controle positivo ainda cobra que `regua_para` leia `_aplicacao_vigente`. `app/core/tests/test_regua_pela_empresa.py:316-340,369-420`.

**A guarda semântica ficou mais fraca.** Um quinto arquivo pode usar `carregar_aplicacoes` e decidir pelas linhas brutas sem mencionar `AplicacaoConvencao`. A varredura atual deixa esse leitor passar. `app/core/regua_cct.py:240-249`, `app/core/tests/test_regua_pela_empresa.py:402-420`.

## Fila — 6 itens

1. Fechar a passagem de leitores paralelos por `carregar_aplicacoes`. `app/core/tests/test_regua_pela_empresa.py:402-420`.
2. Histórico dos parâmetros vivos, inclusive duração do intervalo livre. `app/core/models.py:149-166`, `app/ponto/juiz_batida.py:156-158`.
3. Desempate idêntico de vínculos continua sem critério final. `app/escala/alimentacao.py:308`.
4. Compatibilidade residual de identificadores numéricos em texto. `app/core/regua_cct.py:245,274-278`.
5. Completar a cobertura dos casos adversariais e isolar as propriedades de repetição, ordem e independência da batida. `app/ponto/tests/test_v3_cadastro_por_dia.py:81-89`.
6. Distinguir explicitamente ausência de empresa de ausência de regime na entrada sintética. `app/core/regua_cct.py:419-432`.

**Veredito:** a volta resolve B2 e o exemplo trabalhado de B3. Permanecem dois bloqueios demonstráveis por leitura. Ambos decorrem de contratos já escritos nos juízes. `app/escala/models.py:1624-1638`, `app/escala/utils.py:2394-2414`.

PERGUNTAS DE LEI: 0

_9062 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
