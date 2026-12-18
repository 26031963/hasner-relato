# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 01:50** · publicado em **18/12/2026 01:55** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 01:50 · sessao 6179e07d5495 · O122-ETAPA-2 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 9 | proximo: preservar os termos pesquisáveis restantes | onde: app/core/templatetags/hasner_filters.py:212

## 1. B1 — Cura parcial

A c9 recuperou as duas composições canônicas, o descritor do desenho e os horários das duas pausas. Lista, fragmento e JSON compartilham esse leitor. `app/core/templatetags/hasner_filters.py:219-242` · `app/escala/views.py:152-157` · `:284`

**Ainda existem regressões contra a main.**

| Contraexemplo | Resultado na c9 |
|---|---|
| Apelido de 12 caracteres `ABCDEFGHIJKL` | A raiz exibe `ABCDEFGHIJK…`, mas pesquisar esse texto literal falha. O leitor textual conserva os 12 caracteres originais. |
| `sistema` | Continua visível na raiz de sistema, mas deixou de integrar o texto pesquisável. |
| `Equipe Semanal` | A main aceitava os dois termos separados. A c9 exige uma substring contínua, embora o nome canônico contenha `Equipe · Semanal`. |

Fontes: `app/escala/models.py:113` · `app/core/templatetags/hasner_filters.py:93-94` · `:227` · `app/templates/escala/_tipos_resultado.html:20` · `app/static/js/hasner-filter.js:37-39` · `app/escala/views.py:96-98` · `app/core/filtro.py:200-203`.

O último contraexemplo alcança também as filhas. A mudança da busca textual para comparação contínua e sensível a acentos já estava identificada na c8. Os dois primeiros contraexemplos independem dessa diferença de semântica. `x_7_laudo_c8.md:1` · `app/static/js/hasner-filter.js:4-5` · `:39`

**O legado também conserva uma perda específica de busca.** Uma raiz semanal com dia `7` e jornada contínua ainda exibe o descritor do desenho na pílula do cabeçalho. Entretanto, `rotulo_escala_texto()` retorna antecipadamente o nome cadastrado ao capturar o erro do dia, sem chegar ao desenho. A consulta `Jornada continua` pode perder essa raiz e suas pessoas nas três leituras. `app/escala/models.py:434` · `app/core/templatetags/hasner_filters.py:219-223` · `:239` · `app/templates/escala/_tipos_resultado.html:17`

### Legado e 500

- **Plano, fragmento e JSON:** o acesso inválido a `_WD[7]` permanece protegido. O quadro DP também utiliza um caminho que trata erros de interpretação do CSV. `app/core/templatetags/hasner_filters.py:79-82` · `:219-223` · `app/relatorios/pendencias.py:144-162`
- **Fora do Plano:** `buscar_escalas()` ainda chama `nome_canonico_dropdown()` diretamente. Um template semanal legado com dia `7` pode provocar `IndexError` nessa rota. `app/escala/views.py:387` · `app/escala/models.py:544` · `:434` · `app/escala/urls.py:32`
- A chamada desprotegida em `TipoEscala.__str__()` também permanece. `app/escala/models.py:937-940`

A sonda fornecida registra 408 tipos, 573 colaboradores no universo e zero ocorrências cadastrais investigadas. Incidência dos demais contraexemplos na frota [nao verificado]. `x_4_sonda_c8.md:3-11`

## 2. B2 — Curado quanto à L1

O contador fecha para qualquer combinação de praça, posto, `q` e `so_em_uso`, considerando o universo de pessoas distintas.

- Praça, posto e `q` recortam a população antes do agrupamento. `app/escala/views.py:135-161`
- `uso` é o tamanho desses grupos e `fu.n` é sua soma. `app/escala/views.py:199-201` · `:232`
- Todo tipo com uso positivo ausente da árvore entra no aviso, inclusive com `so_em_uso` ligado. `app/escala/views.py:236-241`
- O contador do aviso é o comprimento da própria lista de pessoas que ele renderiza. `app/templates/escala/_tipos_resultado.html:72-76`

Assim, a soma dos contadores da árvore e do aviso corresponde a `fu.n`. `fu.total` conserva o universo anterior aos filtros. `app/escala/views.py:163` · `:232`

**Ressalva de apresentação:** quando `q` encontra uma pessoa de tipo inalcançável, ela aparece tanto no aviso quanto no painel automático. As duas apresentações usam a mesma pessoa e preservam os respectivos contadores. Fica em fila a duplicação visual. `app/escala/views.py:157` · `:204-208` · `:238` · `app/templates/escala/_tipos_resultado.html:75` · `:100`

## 3. Censo de `rotulo_escala_texto`

| Leitor localizado | Efeito do novo default |
|---|---|
| `app/escala/views.py:17` · `:98` | Importa e utiliza o texto expandido na busca das três leituras. |
| `app/templates/escala/_wizard_preview.html:12` | Passa explicitamente `para_busca=False`. Conserva a descrição compacta. |
| `app/escala/views_wizard.py:229` · `:266` | Menciona a função no docstring e renderiza o preview acima. |
| `app/escala/tests/test_leitores_segundo_intervalo.py:229` · `:236` | Recebe o texto expandido, mas verifica somente que o retorno é verdadeiro. |

**Nenhuma passagem do texto expandido para a tela foi identificada.** As fichas do Plano continuam utilizando `rotulo_escala`, e o preview mantém a opção compacta. `app/templates/escala/_tipos_resultado.html:11` · `:36` · `app/templates/escala/_wizard_preview.html:4` · `:12`

## 4. MENOS-E-MAIS

Atendido pelo aviso. Ele lê a árvore pronta, identifica os IDs ausentes e recupera suas pessoas do agrupamento existente. Existe uma repetição da condição de visibilidade de `so_em_uso`, necessária para distinguir os zeros suprimidos. A decisão de alcançabilidade continua concentrada na árvore, sem segunda travessia da hierarquia. `app/escala/views.py:168-184` · `:236-241` · `CLAUDE.md:175-180`

## 5. RED e mutantes

| RED | O que efetivamente prende |
|---|---|
| `test_o122_etapa2_filtro_em_tipos.py:398` | Cinco consultas nas três leituras. O m18 elimina os termos acrescentados pela c9, fazendo falhar o destaque ou o recorte de pessoas. |
| `test_o122_etapa2_filtro_em_tipos.py:251` | Aviso, pessoa, contador individual e soma global. O m19 elimina o aviso conservando o total, provocando falha na primeira asserção de presença do aviso. |

`app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:411-428` · `:259-271` · `app/core/templatetags/hasner_filters.py:235-242` · `app/escala/views.py:237-241`

O recorte fornecido registra **49 testes verdes na candidata e 19 falhas sem a cura**, distribuídas em 15 do primeiro teste e quatro do segundo. Isso corresponde aos cenários esperados. `x_9_red.txt:1-21` [nao verificado]

Os mutantes devem morrer pelos motivos indicados na leitura do código. Execuções individuais de m18/m19 e mensagens completas das asserções [nao verificado].

Limitações dos selos:

- O RED de busca usa somente raízes. Ademais, `painel=` pode produzir o destaque por si próprio quando existe pessoa no grupo. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:399-428` · `app/escala/views.py:209`
- O RED de hierarquia cobre ausência de filtro e posto com `so_em_uso`. Praça, `q` e o caso de zero pessoas inalcançáveis ficaram sem exercício nesse selo. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:260`

## Bloqueios (1)

1. **B1 residual.** Preservação incompleta do texto anteriormente pesquisável, inclusive termos literalmente exibidos na raiz e o descritor do legado inválido. `app/core/templatetags/hasner_filters.py:93-94` · `:219-242` · `app/templates/escala/_tipos_resultado.html:17-20`

## Fila (9)

Os sete itens da c8 permanecem em fila.

1. Juiz duplicado da lixeira e controles sem elegibilidade de ação. `app/escala/views.py:195-198` · `:319-334` · `app/templates/escala/_tipos_resultado.html:37-50`
2. Comportamento sem JS do `+` e da exclusão. `app/templates/escala/_tipos_resultado.html:27` · `:50`
3. Legenda embarcada e emojis. `app/templates/escala/_tipos_resultado.html:42-50` · `:83-88`
4. Relógio legado no desvínculo. `app/escala/views.py:428`
5. Leitores divergentes do CSV, correção cadastral difícil pelo wizard e leitor externo vulnerável ao dia legado. `app/escala/models.py:410-415` · `:969` · `app/templates/escala/wizard_tipo_escala.html:21` · `app/escala/views.py:387`
6. Derivação paralela dos nomes canônicos. A c9 passou a consumir ambas as versões, cuja divergência permanece. `app/escala/models.py:449-452` · `:515-518` · `app/core/templatetags/hasner_filters.py:220-221`
7. Opções de praça e posto sobrevivem à exclusão concorrente do último tipo que lhes fornecia pessoa. `app/escala/views.py:118-133`

Dois itens adicionais:

8. Trava cadastral contra hierarquia autorreferente, destinada ao cadastro conforme a redução de escopo. `app/escala/models.py:383-400` · `CLAUDE.md:168-177`
9. Pessoa de tipo inalcançável repetida visualmente no aviso e no painel, quando a busca abre ambos. `app/templates/escala/_tipos_resultado.html:75` · `:100`

---

Verificação em série, somente leitura. Identidade criptográfica do HEAD, execução independente dos testes e incidência real dos contraexemplos adicionais [nao verificado]. [nao verificado]

## 18/12 01:50 · sessao efc3a0a9361a · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 3 | proximo: corrigir os bloqueios e repetir o RED | onde: app/ponto/motor_calculo_v2.py:2773

## 1. Os quatro invariantes do aval

**(a) PASSA na alteração da c58.** Existe uma única seleção da geradora pelo carimbo. `para_dna=True` permite consultar sua proveniência histórica antes da verificação de vigência. Nenhum segundo predicado de vigência foi implementado. `app/escala/alimentacao.py:285-305`

**(b) BLOQUEIA.**

- **B1 — Data civil alimentando a pausa.** O cálculo mensal usa `entrada_local.date()` quando o mapa do juiz não contém a entrada. Esse resultado alimenta a nova apuração diária de intervalo, contrariando o aval de que sem dia julgado a resposta é desconhecida. `app/ponto/motor_calculo_v2.py:2773,2855,2920`
- **B2 — Default de indenização fora do juiz.** `do_dia` declara `intervalo_indenizavel=True` e utiliza essa entrada para calcular indenização quando falta a apuração do motor. A releitura dos períodos legados também calcula indenização sem consultar a flag. `app/ponto/calculador/regras.py:691,773-781` e `app/ponto/calculador/periodo.py:307-331,747-764`

**(c) PASSA parcialmente.**

- A pré-assinalação sem batida depende da flag. O déficit da pausa batida é indenizado independentemente dela, conforme o complemento da L-031. `app/ponto/motor_calculo_v2.py:2052-2057,2128-2158` e `app/docs/LEIS.md:79-82`
- A tolerância de HE conserva a fronteira de 10 minutos. O teste atualizado exige zero aos 10 e 11 minutos integrais aos 11. `app/ponto/calculador/regras.py:852` e `app/ponto/tests/test_o280_bateria_da_lei.py:5724-5741`
- O corte do turno curto está implementado sobre a soma das pontas efetivas, incluindo exatamente quatro horas. Existem testes de fronteira, soma dos pares e recorte das pontas. `app/ponto/motor_calculo_v2.py:2124-2129` e `app/ponto/tests/test_intervalo_pre_assinalado.py:85-134`

**(d) PENDENTE DE POUSO — F1.** O anexo `x_9_red.txt:1-2` informa o resultado de 207 testes da candidata e do RED. DIFF final na sombra e opus final [nao verificado]. [nao verificado]

## 2. Quem mais chama `vinculo_do_dia`

Tomadores diretos encontrados fora dos testes: [nao verificado]

| Arquivo | Linhas das chamadas |
|---|---|
| `app/escala/alimentacao.py` | 376 |
| `app/escala/servico_jornada.py` | 63, 66 |
| `app/escala/utils.py` | 1084, 1442, 2355 |
| `app/escala/services/cadastro_realidade.py` | 595, 861 |
| `app/escala/services/propositor.py` | 448 |
| `app/ponto/motor_calculo_v2.py` | 2080, 2093 |
| `app/ponto/calculador/alimentacao.py` | 201, 487 |
| `app/ponto/services/fechamento.py` | 147, 239, 274 |
| `app/ponto/services/espelho.py` | 281, 743, 1115 |
| `app/ponto/services/cadastro_futuro.py` | 88 |
| `app/ponto/services/vigia_cadastro_futuro.py` | 67 |
| `app/ponto/turnos.py` | 1926, 2139, 2448, 3390 |
| `app/ponto/supra_juiz.py` | 185 |
| `app/ponto/juiz_batida.py` | 304 |
| `app/ponto/precedencia.py` | 349 |
| `app/ponto/portas/celula.py` | 1448 |
| `app/colaboradores/services/ficha.py` | 129 |
| `app/colaboradores/services/feriado_do_posto.py` | 106 |
| `app/colaboradores/services/calendario.py` | 509 |
| `app/chamados/juizes.py` | 2265 |
| `app/core/feriados.py` | 161 |
| `app/relatorios/pdf_espelho.py` | 249 |

Chamadas em comandos:

| Arquivo | Linhas |
|---|---|
| `app/ponto/management/commands/censo_fase_12x36.py` | 161 |
| `app/ponto/management/commands/censo_col900.py` | 111 |
| `app/ponto/management/commands/diff_col900.py` | 69 |
| `app/ponto/management/commands/diff_calculador.py` | 386 |
| `app/ponto/management/commands/dna_x_batida_real.py` | 77 |
| `app/ponto/management/commands/aplicar_col900.py` | 177, 231 |
| `app/ponto/management/commands/tripwire_celulas.py` | 107 |
| `app/ponto/management/commands/reconciliar_grade.py` | 196 |
| `app/chamados/management/commands/auditar_invariantes_chamados.py` | 393 |
| `app/relatorios/management/commands/vinculo_do_dia_divergentes.py` | 115 |

**Somente a chamada do motor passa `para_dna=True`.** Os demais conservam a recusa da geradora com `data_fim` anterior ao dia ou `data_inicio` posterior. Os carregadores singular e plural também conservam essa semântica. `app/ponto/motor_calculo_v2.py:2086` e `app/escala/alimentacao.py:240,298-305,338-376`

O selo E1 permanece e a c58 acrescenta o controle que exige `None` para a geradora vencida na consulta normal. `app/ponto/tests/test_vinculo_do_dia_pela_celula.py:324-333` e `app/ponto/tests/test_intervalo_pre_assinalado.py:322-325`

## 3. Geradora ausente e tipo presente no DNA

| Informação | Fonte efetivamente lida |
|---|---|
| Identificador do tipo | DNA da célula. `app/ponto/juiz_batida.py:180` |
| Janelas | Marcos congelados do DNA. `app/ponto/juiz_batida.py:186-188` |
| Modo duração | `dna['intervalo_livre']`. `app/ponto/juiz_batida.py:189` |
| Flag de indenização | Cadastro atual do tipo identificado. `app/ponto/juiz_batida.py:184,222` |
| Minutos por duração | `intervalo_duracao_min` do cadastro atual. `app/ponto/juiz_batida.py:145-147,225-227` |

**F2 — Soberania parcial.** A célula governa a geometria. A flag e os minutos por duração permanecem sujeitos ao cadastro consultado na reapuração. O produtor do DNA congela identificador, modalidade e marcos, porém não inclui esses dois valores. `app/ponto/management/commands/gerar_celulas.py:104-113`

A consulta usa a autoridade central de intervalo. A possibilidade de modificar retroativamente o valor da pausa por duração existe porque o cadastro permite alterar `intervalo_duracao_min`. A L-020 protege expressamente dia e marcos. O congelamento histórico dos demais valores precisa de esclarecimento. `app/escala/services/cadastro_tipo.py:240-248,309` e `app/docs/LEIS.md:71`

Há ainda uma reserva pelo tipo do chamador quando a consulta de vínculo devolve `None`. Esse caminho merece atenção particular em células legadas sem identificador do tipo. `app/ponto/motor_calculo_v2.py:2091-2095` e `app/ponto/calculador/alimentacao.py:544-562`

## 4. B3 — O raise restante pode interromper a frota

Dispara quando coexistem estas condições:

- Existe uma célula com `escala_geradora_id` preenchido.
- A candidata carimbada está indisponível para a consulta de proveniência.
- O DNA também não contém identificador verdadeiro de tipo.

`app/ponto/motor_calculo_v2.py:2076-2090`

Existe um segundo `ValueError` quando o tipo nomeado pelo DNA precisa ser consultado e não existe no cadastro. `app/ponto/juiz_batida.py:180-185`

A exclusão normal da geradora usa `SET_NULL`, portanto o primeiro erro exige uma referência ainda presente cuja candidata esteja indisponível. Existência desse cenário em produção [nao verificado]. `app/escala/models.py:1831-1835`

**Sim, a exceção pode interromper o fechamento do mês da frota**, inclusive com `propagar_falha=False`.

A apuração por fatia e a passada órfã são executadas antes do `try` por colaborador. O tratamento que deveria registrar a falha e continuar o laço começa depois delas. `app/ponto/services/fechamento.py:965,1039-1041,1073,1530-1540`

O fechamento da frota chama o mensal sem capturar essa exceção entre empresas. `app/ponto/services/fechamento.py:569-584`

## 5. RED e porta real

**Os dois testes próprios mordem pelo motivo correto, por inspeção estática.** [nao verificado]

- `test_cadastro_da_pausa_obedece_ao_vinculo_julgado` exercita três subcasos fora da vigência. Reverter a c58 faz a juíza devolver `None` e o motor levantar o `ValueError` da c57 antes da asserção. Também cobra a chamada à juíza. `app/ponto/tests/test_intervalo_pre_assinalado.py:312-336`
- `test_desligado_com_celula_le_pausa_congelada_no_dia_orfao` exercita dois subcasos, com a geradora vencida presente e ausente. Ambos chegam ao mesmo erro ao retirar a cura. `app/ponto/tests/test_intervalo_pre_assinalado.py:338-366`

**Os quatro D1 passam pela porta real.** As quatro subclasses herdam o mesmo teste, variando o kernel e a janela. `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:753-801`

O percurso é `_confere_barrado` → `_caso` → `_medir` → `_apurar` → `recalcular_fechamento_mes`, com leitura de `DiaPago` e `FechamentoMensal`. `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:669-678,660-663,614-647,597-605`

O anexo `x_9_red.txt:1-11` confirma 207 verdes na candidata e nove erros no RED, correspondentes aos quatro D1 e aos cinco subcasos próprios. O traceback individual dos nove erros [nao verificado].

## 6. Escritores e leitores dos campos

| Campo | Quem escreve | Quem lê |
|---|---|---|
| `escala_geradora_id` | Geração, regeneração, edição e reversão. `app/ponto/portas/celula.py:320,344,350,737,741,1353,1455` | Juíza, motor e julgamento da ata. `app/escala/alimentacao.py:286`, `app/ponto/motor_calculo_v2.py:2076`, `app/ponto/juiz_batida.py:266,297` |
| `dna['tipo_escala_id']` | `montar_dna`. `app/ponto/management/commands/gerar_celulas.py:83,107` | Guarda do motor e leitor do cadastro diário. `app/ponto/motor_calculo_v2.py:2089`, `app/ponto/juiz_batida.py:180-185` |
| `data_inicio`, `data_fim`, `ativa` | Abertura e reabertura, fechamento, absorção, encerramento, retroatividade e reversão. `app/colaboradores/services/vinculo.py:278-294,639,728,797,841-843,977-988,1038,1119,1144,1153-1154` | Predicados de vigência em memória e SQL e seleção da geradora. `app/escala/alimentacao.py:197-237,300-305` |

Os leitores indiretos da seleção da geradora estão enumerados no item 2. A c58 lê os três campos e altera o caminho de consulta, sem acrescentar escrita neles. `app/escala/alimentacao.py:285-305` e `app/ponto/motor_calculo_v2.py:2076-2095`

## 7. Achado adicional no diff inteiro

**B4 — A apuração de intervalo do R3 se perde no calculador.**

O motor grava os campos da pausa inclusive no período aberto creditado. `app/ponto/motor_calculo_v2.py:2983-2988`

`segmentos_do_motor` descarta o período aberto antes de recolher `intra_devida`, `intra_suprimida` e a indenização. `app/ponto/calculador/alimentacao.py:95-104,127-135`

Existe um caso próprio que espera precisamente dez minutos indenizados no período aberto. O transporte desse valor até o calculador fica sem cobertura nesse teste. `app/ponto/tests/test_intervalo_pre_assinalado.py:174-190`

**F3 — Indenização da jornada órfã.** Mesmo quando a nova leitura do DNA permite calcular indenização, a passada órfã transporta somente minutos trabalhados. A eventual indenização fica fora do mapa entregue ao `DiaPago` e da soma mensal. Cabe conferir o alcance da L-031 sobre essa jornada. `app/ponto/services/fechamento.py:1050-1055,1244` e `app/ponto/services/dia_pago.py:300-303`

Impacto em colaboradores ou dinheiro de produção [nao verificado].

---

Conferência entregue em leitura. Houve janelas acima do limite solicitado e sobreposição de leitura. Nenhum arquivo foi gravado.

## 18/12 01:41 · sessao 2b070b47800b · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 6 | proximo: executar os 32 mutantes | onde: app/folha/tests/test_volta_do_fechamento.py:275

## BLOQUEIO — 0

**O bloqueio da s10 está curado por leitura estática.** O teste novo confirma o ramo sem empresa, parte de 09/2025 e percorre independentemente as duas setas renderizadas. Confere a competência resultante, a ausência de empresa selecionada e a volta ao Retrato inteiro com os filtros originais. `app/folha/tests/test_volta_do_fechamento.py:275-288`

| Mutante isolado | Primeira asserção que deve cair |
|---|---|
| `s11_m_seta_ant`, retirada de `herdar=True` da linha 39 | Subcaso `← 8/2025`, `self.assertEqual(len(hrefs), 1, ...)`. `app/folha/tests/test_volta_do_fechamento.py:89` |
| `s11_m_seta_prox`, retirada de `herdar=True` da linha 40 | Subcaso `10/2025 →`, mesma asserção. `app/folha/tests/test_volta_do_fechamento.py:89` |

Em ambos, `origem=''` sem herança produz envelope vazio. A competência continua correta, mas o cabeçalho passa a apresentar “Painel de Gestão”. A procura por “Voltar” retorna zero links e a asserção da linha 89 cai com `0 != 1`. `app/core/templatetags/nav_extras.py:63-72`, `:98-102`, `app/templates/ponto/fechamento.html:6-11`, `:39-40`

O x_9 registra 57 testes verdes na candidata e quatro falhas no RED sem a cura da volta, duas em cada teste de troca de competência. A execução individual dos mutantes e a asserção efetivamente atingida em cada execução ficam [nao verificado]. [nao verificado]

## 1. Cobertura das combinações

| Combinação | Prova |
|---|---|
| Empresa selecionada, ambas as setas | `app/folha/tests/test_volta_do_fechamento.py:263-273` |
| Todas as empresas, ambas as setas | `app/folha/tests/test_volta_do_fechamento.py:275-288` |
| Filtros adicionais `q` e `f` na origem | Ambos os testes, com igualdade da query completa em `app/folha/tests/test_volta_do_fechamento.py:107-108` |

Os quatro sítios de herança estão exercitados. A troca encadeada, a virada de ano e parâmetros adicionais soltos na URL do Fechamento ficam sem prova específica nesses testes. A composição da seta conserva o envelope e os parâmetros explícitos da nova competência. `app/templates/ponto/fechamento.html:35-46`, `app/folha/tests/test_volta_do_fechamento.py:266-288`

## 2. Relógio, fixture, ordem e main

- **Relógio.** Na candidata, as competências são explícitas e válidas. Os saneadores só usam os valores correntes como padrão. `app/folha/views_retrato.py:183-184`, `app/ponto/views.py:1129-1130`, `app/core/sanitiza.py:30-35`
- **Fixture e ordem.** Empresa e gestor são criados em `setUpTestData`. Cada `setUp` cria novamente o dicionário da competência. O teste monta uma cópia com `empresa='todas'`, escolha explícita que prevalece sobre a preferência anteriormente gravada. Os dois subcasos partem da mesma resposta inicial. `app/folha/tests/test_volta_do_fechamento.py:72-79`, `:276-284`, `app/folha/views_retrato.py:155-160`
- **Main.** Transplantado para a main descrita no x_1, o teste pode cair antes, na igualdade da competência da linha 280, pois o atalho original era nu. Se a competência corrente coincidir com 09/2025, a volta falhará na linha 89 pela ausência do envelope. Ambas são curas da obra. O RED isolado da herança é mais preciso. `app/templates/folha/_retrato_barra.html:93`, `app/folha/tests/test_volta_do_fechamento.py:89`, `:280`. Execução na main [nao verificado].

## 3. Delta s10 → s11

**Confirmado.** Os 18 hashes de conteúdo da cópia coincidem com os identificadores finais do x_1. As primeiras 273 linhas do teste reproduzem o blob `e3e32463e` da s10. A adição das 15 linhas produz `67cb8deba`, conforme o x_6. `app/folha/tests/test_volta_do_fechamento.py:275-288`

A s11 acrescentou exclusivamente a prova de navegação. Nenhuma nova ocorrência das classes de regressão foi demonstrada pelo delta. `app/folha/tests/test_volta_do_fechamento.py:275-288`

A identidade Git do commit solicitado fica [nao verificado]. [nao verificado]

## FILA — 6

Nenhum dos seis itens da s10 virou bloqueio com a s11.

1. Falta de `Referer` válido. `app/core/respostas.py:83-84`
2. Formulário Filtrar perde o envelope. `app/templates/ponto/fechamento.html:48`
3. L4 na exportação legada e volta para Rubricas. `app/templates/folha/index.html:120`, `app/templates/folha/exportar.html:6`
4. Pendências da Inteligência. `app/templates/inteligencia/index.html:255`, `:315`
5. Reabertura do drawer, PDF legado e emojis. `app/templates/holerite/matriz_dp.html:29`, `app/templates/holerite/meus.html:22`, `app/templates/folha/index.html:21`
6. K8, período civil na escolha manual da empresa. `app/core/juizes.py:837`, `app/templates/folha/index.html:38`

As duas lacunas de selo já apontadas na s10 também permanecem, referentes ao campo de texto adicional no formulário TXT e à contagem de atalhos no parcial do Retrato. `app/folha/tests/test_volta_do_fechamento.py:36`, `:122`, `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:374-379`

**Parecer:** liberada a etapa de execução dos mutantes. O resultado integrado dos 32 permanece [nao verificado].

## 18/12 01:38 · sessao 95c79d9c36af · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado | proximo: cadeia t7 | onde: app/ponto/turnos.py:1075

### Entrega

[Diff completo da t7](recorte/t7.patch) · [Comandos e resultados](recorte/execucao.txt) · [Patches dos seis mutantes](recorte/mutantes/)

- O68b e O95 fecham pelo mesmo `_mk` do laço e consultam os marcos do dia definitivo. `app/ponto/turnos.py:1075`, `:1163`.
- A consulta à véspera exclui o próprio turno aberto. A guarda dos demais turnos foi preservada e recebeu teste específico. `app/ponto/turnos.py:1269`, `app/ponto/tests/test_teto_vira_aviso.py:146`.
- Nenhuma expectativa anterior foi invertida nesta volta. Foram retirados dois registros obsoletos da catraca de data civil. `app/recorte/t7.patch:261`.

### RED e GREEN

A execução isolada utilizou os métodos reais dos testes e adaptadores para as dependências Django indisponíveis. Os comandos completos estão em `app/recorte/execucao.txt:7` e `:62`.

| Caso | T6 | T7 |
|---|---|---|
| O95, 13h e 11h | FAIL | OK |
| O68b, 13h e 11h | FAIL | OK |
| Ambos, 09h30 | OK | OK |
| Dia definitivo sem teto | FAIL | OK |

`app/ponto/tests/test_teto_vira_aviso.py:100`, `:121`, `:169`.

- **RED isolado:** 7 testes, 8 falhas de asserção, zero ERROR. `app/recorte/execucao.txt:56`.
- **GREEN isolado:** 95 testes, OK. `app/recorte/execucao.txt:111`.
- **RED Django:** bloqueado pela ausência de `django.test`. Execução oficial e identidade independente do HEAD [nao verificado]. `app/recorte/execucao.txt:2`.

### Prova da véspera ocupada

Com E às 00h, E às 02h e S às 05h42, a primeira entrada ocupa D em aberto. O segundo par pertence a D+1. Apagar a guarda de ocupação por turno aberto faria o segundo par herdar D. `app/ponto/tests/test_teto_vira_aviso.py:146`, `app/ponto/turnos.py:1278`.

A mutação específica seria substituir `t.saida is None or ...` por `t.saida is not None and ...`. Execução [nao verificado].

### Mutantes para a cadeia final

Os seis patches passaram em `git apply --check`. A execução individual fica para a cadeia final, conforme x_1. `app/recorte/execucao.txt:113`.

**(a) Retenção do dia provisório.** Caem os testes O95 e O68b em `app/ponto/tests/test_teto_vira_aviso.py:100`, `:121`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1071,8 +1071,8 @@
             _declara_degenerado(t.entrada, _sai)
             i += 1
             continue
-        cur = {"entrada": t.entrada, "batidas": tuple(t.batidas) + tuple(o.batidas)}
-        fechado = _mk(cur, _sai, vespera(cur, turnos_atuais=out, excluir=t), cont_max_s)
+        fechado = t._replace(saida=_sai, batidas=tuple(t.batidas) + tuple(o.batidas),
+                             aberto=False, cross_meianoite=data_local(_sai.timestamp) != t.data_turno)
         marcos = (marcos_por_dia or {}).get(fechado.data_turno)
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
         # A recusa já decidida na absorção conserva a guarda anterior para essa candidata.
@@ -1159,8 +1159,8 @@
         if _par_degenerado(dur_s):
             _declara_degenerado(t.entrada, _last)
             continue
-        cur = {"entrada": t.entrada, "batidas": t.batidas}
-        fechado = _mk(cur, _last, vespera(cur, turnos_atuais=out, excluir=t), cont_max_s)
+        fechado = t._replace(saida=_last, aberto=False,
+                             cross_meianoite=data_local(_last.timestamp) != t.data_turno)
         marcos = (marcos_por_dia or {}).get(fechado.data_turno)
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
         if _excede_envelope_de_fecho(dur_s) or (not do_dia and dur_s > teto_s):
```

**(b) Supressão da L-084.** Deve cair `test_C_L084_duas_pontas_longe_fecha_e_nao_entra`. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:56`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -183,8 +183,7 @@
 
     # L-084: o cadastro não descreve o dia quando as duas pontas se afastam.
     limite = MotorBase.CADASTRO_NAO_DESCREVE_MIN
-    if (_dist_marco(entrada.timestamp, [marcos[0]]) > limite
-            and _dist_marco(saida.timestamp, [marcos[1]]) > limite):
+    if False:
         return
     saida._excesso_do_teto = (entrada, marcos, teto_s, dur_s)
 
```

**(c) Supressão da recusa pela absorção.** Deve cair `test_G_teto_da_absorcao_nao_declara`. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:98`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1076,7 +1076,7 @@
         marcos = (marcos_por_dia or {}).get(fechado.data_turno)
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
         # A recusa já decidida na absorção conserva a guarda anterior para essa candidata.
-        recusada_na_absorcao = (id(t.entrada), id(_sai)) in separadas_na_absorcao
+        recusada_na_absorcao = False
         if _excede_envelope_de_fecho(dur_s) or ((not do_dia or recusada_na_absorcao) and dur_s > teto_s):
             i += 1
             continue
```

**(d) Supressão do limite subsidiário.** Devem cair os testes de 15 h sem teto, com controles de 12 h. `app/ponto/tests/test_teto_vira_aviso.py:156`, `:169`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1077,7 +1077,7 @@
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
         # A recusa já decidida na absorção conserva a guarda anterior para essa candidata.
         recusada_na_absorcao = (id(t.entrada), id(_sai)) in separadas_na_absorcao
-        if _excede_envelope_de_fecho(dur_s) or ((not do_dia or recusada_na_absorcao) and dur_s > teto_s):
+        if _excede_envelope_de_fecho(dur_s) or (recusada_na_absorcao and dur_s > teto_s):
             i += 1
             continue
         out[i] = fechado
@@ -1163,7 +1163,7 @@
         fechado = _mk(cur, _last, vespera(cur, turnos_atuais=out, excluir=t), cont_max_s)
         marcos = (marcos_por_dia or {}).get(fechado.data_turno)
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
-        if _excede_envelope_de_fecho(dur_s) or (not do_dia and dur_s > teto_s):
+        if _excede_envelope_de_fecho(dur_s):
             continue
         out[i] = fechado
     return out
```

**(e) Igualdade indevidamente carimbada.** Deve cair o teste de 732 minutos, cujo controle de 733 minutos recebe aviso. `app/ponto/tests/test_teto_vira_aviso.py:193`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -177,7 +177,7 @@
     marcos = (marcos_por_dia or {}).get(turno.data_turno)
     teto_s, do_dia = _teto_da_jornada(marcos, ENVELOPE_FECHO_SEGUNDOS)
     dur_s = (saida.timestamp - entrada.timestamp).total_seconds()
-    if not do_dia or dur_s <= teto_s:
+    if not do_dia or dur_s < teto_s:
         return
     from ponto.motor_calculo_v2 import MotorBase
 
```

**(f) Supressão da deduplicação.** Deve cair o teste que exige uma única publicação para `[turno, turno]`. `app/ponto/tests/test_teto_vira_aviso.py:201`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -195,7 +195,7 @@
         pk = getattr(b, 'pk', None)
         return ('pk', pk) if pk is not None else ('id', id(b))
 
-    out, vistos = [], set()
+    out = []
     for t in turnos:
         if t.aberto or t.entrada is None or t.saida is None:
             continue
@@ -204,9 +204,8 @@
             continue
         entrada, marcos, teto_s, vao_s = carimbo
         par = (_k(t.entrada), _k(t.saida))
-        if _k(entrada) != par[0] or par in vistos:
+        if _k(entrada) != par[0]:
             continue
-        vistos.add(par)
         out.append({'data_turno': t.data_turno, 'entrada': t.entrada, 'saida': t.saida,
                     'hi': marcos[0], 'hf': marcos[1],
                     'teto_min': int(teto_s // 60), 'vao_min': int(vao_s // 60)})
```

**Pendente da cadeia t7:** RED-CERTO no ambiente Django e execução dos seis mutantes [nao verificado].

## 18/12 01:26 · sessao 3cfb8881b98b · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: corrigir a atribuicao definitiva do dia nos pos-passes e completar os mutantes | onde: app/ponto/turnos.py:1080

## BLOQUEIOS

### B1 — O carimbo foi corrigido, mas os pós-passes podem conservar o dia provisório do turno

O contraexemplo da t3 está corrigido. Os três fechos convergem para `_declara_excesso_do_teto`, que consulta os marcos de `turno.data_turno`. O leitor publica esses mesmos marcos e valores carimbados. `app/ponto/turnos.py:172`, `:192`, `:1485`.

Entretanto, O68b e O95 fecham mediante `_replace`, conservando a data atribuída enquanto o turno estava aberto. A atribuição original distingue o turno aberto do fechado pela saída efetiva. `app/ponto/turnos.py:301`, `:1080`, `:1172`.

**Contraexemplo adicional, derivado estaticamente:**

| Insumo | Valor |
|---|---|
| Cadastro D | 21:30–05:42 |
| Cadastro D+1 | 21:00–23:00 |
| Entrada D+1 | 00:00 |
| Saída D+1, declarada `Xi` | 13:00 |
| Fato posterior | E às 12:00 de D+2 |
| Vão | 780 min |

Derivação pela árvore:

- A entrada do turno aberto é atribuída a D. `app/ponto/turnos.py:301`.
- O envelope da véspera termina às 09:42. Uma saída definitiva às 13:00 faria `_data_do_turno` atribuir o par a D+1. `app/ponto/turnos.py:73`, `:225`, `:302`.
- O95 aceita os 780 minutos e conserva D, publicando o teto de 732 minutos. O cadastro de D+1 produziria 360 minutos. `app/ponto/turnos.py:1161`, `:1172`, `:177`.
- A base recusava esse fecho por ultrapassar o teto diário. Portanto, a ampliação do fecho introduz uma nova classe de jornadas fechadas com atribuição provisória de dia. `x_1_diff.patch`, `app/ponto/turnos.py:1169`.

A mesma retenção da data existe na O68b. `app/ponto/turnos.py:1080`.

Execução do contraexemplo e incidência na frota [nao verificado].

### B4 — A certificação por mutantes ainda tem lacunas

Os doze patches conservam a interface pública utilizada pelos testes. Entretanto, a coleção inclui perturbações de fronteira e identidade que diferem do comportamento da base. `app/ponto/turnos.py:172`, `:192`, `:386`.

| Mutante | Conferência estática |
|---|---|
| M1 | Restaura o erro da data civil da t3. O RED cobra a ausência do carimbo. `app/ponto/tests/test_teto_vira_aviso.py:39` |
| M2–M4 | Restauram isoladamente a admissão acima de 26 h causada pelo teto cadastrado maior. `app/ponto/tests/test_teto_vira_aviso.py:61`, `:69`, `:84` |
| M5 | Introduz corte inclusivo nas 26 h. Controle de fronteira. `app/ponto/turnos.py:386` |
| M6 | Restaura o veto diário, conservando o limite absoluto e consultando o dia atribuído. Regressão dirigida. `app/ponto/turnos.py:1078`, `:1169`, `:1436` |
| M7–M8 | Suprimem a publicação nova ou restauram a figura aberto + órfã. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:36` |
| M9 | Introduz comparação por instância. A base já reconhecia por PK. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:84` |
| M10 | Retira a limpeza do carimbo. `app/ponto/tests/test_teto_vira_aviso.py:137` |
| M11 | Reinterpreta incorretamente o snapshot histórico. `app/ponto/tests/test_col129_teto_vira_lista.py:150` |
| M12 | Restaura a ajuda e o resumo antigos. `app/ponto/tests/test_col129_teto_vira_lista.py:90` |

Faltam mutantes isolados para:

- A exceção L-084 no carimbo. Já existe teste negativo que pode mordê-la. `app/ponto/turnos.py:184`, `app/ponto/tests/test_col129_par_separado_pelo_teto.py:56`.
- A preservação da recusa pela absorção. `app/ponto/turnos.py:1077`, `app/ponto/tests/test_col129_par_separado_pelo_teto.py:98`.
- O limite subsidiário sem teto diário nos pós-passes. O teste de 12 h sem marcos pode fechar diretamente pelo fluxo E→S. `app/ponto/tests/test_o68b_fecha_aberto_com_saida_seguinte.py:141`, `app/ponto/turnos.py:1078`, `:1169`.
- A igualdade com o teto diário e a deduplicação isolada do leitor. `app/ponto/turnos.py:180`, `:207`.

O RED adicional do bloqueio B1 também precisa distinguir o dia provisório do definitivo. `app/ponto/turnos.py:301`, `:1172`.

Execução individual dos mutantes [nao verificado].

## CONFERÊNCIA DAS CURAS

### B1 — Contraexemplo original

**Curado.** D recebe o par de 480 minutos, cujo teto é 732. O M1 consultaria o cadastro civil de 360 minutos e produziria indevidamente um carimbo, derrubando a asserção da linha 48 pelo motivo esperado. `app/ponto/tests/test_teto_vira_aviso.py:39`, `:48`, `app/ponto/turnos.py:177`.

As consultas civis remanescentes servem à geometria, à elegibilidade dos marcos e à atribuição da véspera. A consulta civil removida do cálculo do aviso desapareceu. `app/ponto/turnos.py:997`, `:1221`, `:1229`, `:1253`, `:1490`.

### B2 — Comando de lavra

**Curado.** Ajuda e resumo descrevem jornadas fechadas acima do teto, para conferência. `app/ponto/management/commands/lavrar_teto_do_dia.py:19`, `:28`, `app/ponto/services/teto_na_lista.py:89`.

O comentário do cron ainda descreve a regra antiga. `app/config/crons.py:556`.

### B3 — Comercial

**A fixture adicional passa pela porta real.** Usa `TipoEscala.objects.create`, `montar_dna`, cartório, espelho, Gestão de HE e exige uma instância de `MotorComercial`. `app/ponto/tests/test_teto_vira_aviso.py:190`, `:217`, `:232`, `:272`, `:311`.

O validador verifica os horários escalares 08:00–17:00, enquanto o horário dominical 22:00–06:00 entra pelo cadastro por dia. O `save()` executa `full_clean()`. `app/escala/models.py:370`, `:676`, `:926`.

A UI também oferece horário por dia para 6x1 e serializa o override para o serviço de cadastro. `app/templates/escala/wizard_tipo_escala.html:266`, `:438`, `app/escala/services/cadastro_tipo.py:267`.

**A folga da fixture é segunda-feira**, `folga_dia_semana='0'`. Domingo é trabalhado e recebe o override `'6'`. `app/ponto/tests/test_teto_vira_aviso.py:192`, `app/escala/models.py:964`.

O tipo-base efetivamente cadastrado nos dez domingos da HJ026 permanece [nao verificado]. A fixture desses dez casos utiliza `TIPO_BASE_TURNO_PARTIDO`. `app/ponto/tests/test_teto_vira_aviso.py:184`.

## O95 — Fixture da t5

**O ajuste das 14:00 alcança a guarda pretendida.**

- Às 10:00, a candidata completa 26 h.
- Às 10:01, completa 26 h e 1 minuto.
- A posterior às 14:00 fica respectivamente 240 e 239 minutos depois, fora das 3 h de absorção da volta. O pós-passe recebe uma pausa sem volta e encontra o fato posterior.

`app/ponto/tests/test_teto_vira_aviso.py:84`, `app/ponto/turnos.py:1156`, `:1169`, `:1420`.

Existe cobertura da volta dentro das 3 h, inclusive para volta deslocada do marco, em `app/ponto/tests/test_parear_intervalo_deslocado.py:23` e `app/ponto/tests/test_o95_pausa_so_absorve_quem_voltou.py:89`.

Cobertura específica da posterior às 12:00 na mesma fixture de 26 h [nao verificado].

## QUEM MAIS LÊ

| Leitor | Efeito conferido |
|---|---|
| Lavra C9 | Lê o par carimbado, atribui competência e consulta o dono existente. `app/ponto/services/teto_na_lista.py:56` |
| Cadastro x Realidade | Publica o aviso e preserva a descrição histórica dos snapshots antigos. `app/escala/services/cadastro_realidade.py:431` |
| Espelho | Recebe a geometria fechada e publica as pontas pelas regras vigentes. `app/ponto/services/espelho.py:746`, `:760` |
| Gestão de HE | Consome as pontas e consulta a decisão vigente. `app/ponto/services/he_pendente_lavrado.py:96`, `app/ponto/services/gestao_he.py:302` |
| Motor | Recebe os períodos do pareador e aplica a janela existente. `app/ponto/motor_calculo_v2.py:578`, `:1950` |
| Vigia do fio | Consome o dia e o dono da lista. `app/chamados/services/vigia_fio.py:197` |

Nenhum consumidor direto encontrado converte o carimbo em HE, desconto ou falta. Os efeitos financeiros passam pela geometria e pelos critérios existentes do motor. A atribuição incorreta do dia descrita em B1 pode, entretanto, selecionar cadastro, decisão e competência diferentes. `app/ponto/services/teto_na_lista.py:57`, `app/ponto/motor_calculo_v2.py:1736`.

A guarda financeira continua restrita à competência 09/2026. `app/ponto/services/fechamento.py:39`, `:747`.

## FILA

1. **Substituição de períodos pela ata no motor.** Caminho preexistente que insere o período reconhecido pela ata sem consultar diretamente o envelope de 26 h. Alcance integrado [nao verificado]. `app/ponto/motor_calculo_v2.py:678`, `:736`.
2. **HE fora da aplicação da janela.** A apuração existente admite as pontas cruas quando a janela está desligada ou a L-084 a afasta. Os novos pares passam por esse comportamento. Incidência financeira na frota [nao verificado]. `app/ponto/motor_calculo_v2.py:1748`, `:1877`, `:1927`.

## T6 — Contrato `no_batida_date`

**Retirada correta.** A expressão `timezone.localdate(cur['entrada'].timestamp)` desapareceu de `parear_turnos`. Os quatro registros dos escopos internos `_ivm_de`, `_bm_de` e `_vespera` correspondem às expressões remanescentes. `app/ponto/turnos.py:1221`, `:1229`, `:1253`, `:1286`, `app/ponto/tests/test_contract_no_batida_date.py:397`.

O contrato identifica o sítio por arquivo, escopo, expressão AST e ordinal local. A retirada da expressão independente dispensa renumerar os demais registros. `app/ponto/tests/test_contract_no_batida_date.py:110`, `:124`.

Execução integral da catraca [nao verificado].

**Limites do laudo.** A cópia não contém metadados Git acessíveis, portanto a identidade independente do hash fica [nao verificado]. A execução Django, a rodada dos mutantes e a lista nominal de impacto ao DP permanecem [nao verificado]. Conferência realizada exclusivamente por leitura.

## 18/12 01:24 · sessao 9d7d689a4637 · B3-SOLTA-INSTAVEL · verificador · origem=Code

RESUMO: verde | proximo: fechar os censos, registrar a conferencia e abrir os construtores opus pelo rito integral | onde: CLAUDE.md:207-211 [nao verificado]

## 1. Construtor — VERDE [nao verificado]

O CURAS-PELO-OPUS-1812-0120 constitui **corte Ronald específico**, autorizado pela LEI-PELO-CODEX, que reconhece esses cortes como ordem nos seus limites. (Anexo x_1, `PROMPTS.md:3983`; `CLAUDE.md:207-211`; `app/docs/LEIS.md:140`).

A conferência anterior das 20:20 aplicava corretamente a regra geral da pétrea. O corte de 01:20 autoriza excepcionalmente as duas construções pelo Opus antes do pouso do wrapper. (`CLAUDE.md:297-305`; `app/docs/CORTES.md:698-699`; anexo x_1).

**A guarda mecânica admite os três arquivos.**

| Arquivo | Enquadramento | Prova |
|---|---|---|
| `bin/disjuntor.py` | JUIZ-FECHADA, diretamente | `bin/codex_pergunta.sh:297` |
| `test_b3_solta_sozinho.sh` | Selo que nomeia o disjuntor | `bin/tests/test_b3_solta_sozinho.sh:13` |
| `test_censo_antes_da_vaga.sh` | Selo que nomeia o disjuntor | `bin/tests/test_censo_antes_da_vaga.sh:16` |

O próprio disjuntor executa a definição do JUIZ-FECHADA extraída do wrapper. Com `PAPEL: construir`, modelo correto, cópia `wt-*` e linha `ARQUIVOS:` correspondente, o construtor passa pela guarda de modelo. (`bin/disjuntor.py:4097-4110,4156-4207`; `CLAUDE.md:243-248`).

## 2. Rito — VERDE, com portões obrigatórios [nao verificado]

O aval preserva mão única, inteira verde, Opus final e APROVA-DIFF. Está de acordo com a cláusula pétrea. (`CLAUDE.md:301-302`). [nao verificado]

A sequência completa continua exigindo:

1. Dossiê, censo fechado e mapa de arquivos em comum com obras em voo. (`.claude/skills/fila-e-dossie/SKILL.md:34`).
2. RED-CERTO e testes da fatia. (`CLAUDE.md:171-174`). [nao verificado]
3. Volta intermediária verde, incluindo os selos de host. (`CLAUDE.md:146-150`). [nao verificado]
4. Verificador Codex e triagem dos achados. (`.claude/skills/cura-e-selos/SKILL.md:38-49`).
5. Mutantes completos verdes na cadeia que abre o Opus final, conforme o corte MUTANTE-SO-NO-FIM. (`app/docs/CORTES.md:709`).
6. Inteira verde, Opus final independente e APROVA-DIFF de cada obra sobre o diff que pousará. (`.claude/skills/cura-e-selos/SKILL.md:50-57`; `.claude/skills/codex-e-agentes/SKILL.md:28-35`).

O aval não contém dispensa desses portões. O topo fornecido ainda registra ambos os censos pendentes. A aprovação efetiva dos briefs e o recibo da conferência estão [nao verificado]. (Anexo x_2, `RELATO.md:1-4`; `bin/disjuntor.py:3868-3926`).

## 3. Tetos e integridade dos selos — VERDE [nao verificado]

- **Censo: 420 s.** A exceção é exclusiva de `test_censo_antes_da_vaga.sh`. (`bin/suite_impacto_host.sh:15-17`; `app/docs/PROMPTS.md:3873`).
- **B3: 300 s.** Vale o teto geral da bateria. (`bin/suite_impacto_host.sh:8-9`).
- A redução para 300 s depende de folga medida. Uma das rodadas barateadas levou 310,5 s, apesar da média de 285,4 s. (`app/docs/BACKLOG.md:1528`; `app/docs/PROMPTS.md:3981`).
- Os 168 mutantes do censo devem ser preservados integralmente, conforme o corte anterior e o contrato da obra. (`app/docs/BACKLOG.md:1527-1528`; `app/docs/CORTES.md:709`).
- A cura de `_norm` pode corrigir a canonicalização dos temporários preservando a comparação da exceção, das funções internas e de `#W`. (`bin/tests/test_b3_solta_sozinho.sh:1698-1721,1784-1835`).

Tempo e resultado dos selos após as curas [nao verificado].

## 4. Colisões e ordem de pouso [nao verificado]

| Obra | Situação conferida |
|---|---|
| PETREA-CODEX | Colisão de escopo confirmada em `bin/disjuntor.py`. Fatia wrapper aberta. (`app/docs/BACKLOG.md:2966`; `app/docs/PROMPTS.md:3940`). |
| DIETA-CODEX | Suas duas regras já constam no wrapper da cópia. Colisão direta com as curas [nao verificado]. (`bin/codex_pergunta.sh:902-903`). |
| HOOK-STOP-9G | Fatia v15 registrada no ar, obra ainda aberta. Diff da próxima fatia [nao verificado]. (`app/docs/BACKLOG.md:2961`). |
| ACORDA-NA-PORTA-USO | Registrada no ar em `77853afbf`; saldo encaminhado à ESMERIL 3b. (`app/docs/BACKLOG.md:2546`). |
| SELO-B3-SOLTA-MASCARA-0X | Achado já registrado sobre o mesmo `_norm` da B3. Construtor em voo [nao verificado]. (`app/docs/BACKLOG.md:1197`). |

A ordem resultante dos cortes é:

**Duas curas → relançamento da n9 → pouso da SELOS → ESMERIL fatia 1 → PETREA wrapper → ESMERIL fatias 2 a 4.** (Anexo x_1, `PROMPTS.md:3983`; `app/docs/BACKLOG.md:2965-2966`; `app/docs/CORTES.md:700`).

A ordem relativa entre as duas curas fica a cargo da sessão. Arquivo em comum exige serialização dos construtores e certificação da árvore que efetivamente pousará. (`.claude/skills/raias-e-pouso/SKILL.md:36-45`).

**Conclusão:** aval compatível com a lei viva pelo caráter explícito de corte Ronald. Pode prosseguir após os portões de entrada. (`CLAUDE.md:207-228`).

A linha 3983 foi conferida pelo anexo fornecido. Sua presença na cópia local e a confirmação independente do HEAD estão [nao verificado].

## 18/12 01:22 · sessao ca4f6f7915f5 · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

RESUMO: B1–B4 e F4 implementados. Certificação RED-CERTO pelo Code e verificação pelo opus pendentes [nao verificado].

## Entrega

| Item | Cura | RED |
|---|---|---|
| B1 | `auditar_invariantes_chamados.py:51` | `test_desligamento_liquida_fio.py:376` |
| B2 | `models.py:1109`, `models.py:1442`, `adesao.py:94` | `test_desligado_porta_do_chamado.py:135` e `:147` |
| B3 | `disputa_emissao.py:423`, `:444`, `:755` | `api/tests/test_desligado_recusa_chamado.py:46` |
| B4 | `colaboradores/views.py:318` | `test_desligamento_liquida_fio.py:305` |
| F4 | `declaracao_texto.py:291`, `juizes.py:774`, `materializacao.py:978`, `models.py:3428` | Limpeza conforme brief |

Ajustei também os dublês exigidos pelas novas chamadas e pelo argumento da emissão. `duble_pergunta.py:45`, `e3_c8b_apoio.py:199`, `test_cef_c1_sem_banco.py:236`.

A checagem de sintaxe dos 18 arquivos passou. Na execução local sem banco, dois recortes passaram com 77 e 11 testes. Outra execução encontrou dois erros de importação por ausência de Django em `test_e3_r3_c7_sem_banco.py:222` e `test_e3_tarefa_admin_sem_banco.py:215`. GREEN integrado e morte dos quatro mutantes [nao verificado]. [nao verificado]

## Mutantes

**B1** — Retirar a via própria do piso deve fazer o I6 acusar as perguntas liquidadas. `test_desligamento_liquida_fio.py:377`.

```diff k10_piso_i6
--- a/app/chamados/management/commands/auditar_invariantes_chamados.py
+++ b/app/chamados/management/commands/auditar_invariantes_chamados.py
@@ -49,5 +49,5 @@
     """
     from chamados.models import PerguntaDisputa, VIAS_SEM_LASTRO, VIAS_SEM_TESTEMUNHA
-    return frozenset(VIAS_SEM_TESTEMUNHA) | frozenset(VIAS_SEM_LASTRO) | {PerguntaDisputa.VIA_DESLIGAMENTO}
+    return frozenset(VIAS_SEM_TESTEMUNHA) | frozenset(VIAS_SEM_LASTRO)
 
 
```

**B2** — Reintroduzir o veto central deve impedir a reabertura automática legítima do ativo. `test_desligado_porta_do_chamado.py:147`.

```diff k10_cascade_na_porta
--- a/app/chamados/models.py
+++ b/app/chamados/models.py
@@ -1436,9 +1436,11 @@
         # FECHAMENTO DE ADMIN SO SE DESFAZ POR FATO NOVO NA CELULA (aval 25/10 18:0x): a autoridade do "fato novo" e
         # `ponto/services/cartorio.py::houve_fato_novo`, a MESMA que o contador `trocas_de_estado_em_loop` le.
-        from chamados.catalogo.motor import VIA_ADMIN
+        from chamados.catalogo.motor import VIA_ADMIN, VIA_CASCADE
         from colaboradores.services.desligamento import esta_desligado
         if esta_desligado(self.colaborador) and not assinatura:
             return 'desligado', None
         if not humano and self.status_local in ENCERRADOS:
+            if self.via_encerramento == VIA_CASCADE:
+                return 'cascade', None
             _veto = type(self)._veto_da_regua(self)
             if _veto is not None:
```

**B3** — Retirar o acumulador da emissão deve restaurar o rollback indevido diante de D1 recusado e D2 deduplicado. `api/tests/test_desligado_recusa_chamado.py:111` e `:116`.

```diff k10_sem_identidades_vivas
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -745,13 +745,11 @@
     # dia repetido nao vira notificacao, mas VIRA pergunta.
     identidades_recusadas = []
-    identidades_vivas = []
     perguntas = gerar_perguntas_disputa(
-        disputa, motivos_lista, contexto_emissao=contexto or {}, identidades_recusadas=identidades_recusadas,
-        identidades_vivas=identidades_vivas)
+        disputa, motivos_lista, contexto_emissao=contexto or {}, identidades_recusadas=identidades_recusadas)
     # HX-ENTRADAS-PENDENTES: liga a lista de dias em furo (que o contexto
     # ja carregava e ninguem lia) ao fio de perguntas.
     pendentes = perguntar_entradas_pendentes(
-        disputa, motivos_lista, identidades_recusadas=identidades_recusadas, identidades_vivas=identidades_vivas)
-    if identidades_recusadas and not (perguntas or pendentes or identidades_vivas):
+        disputa, motivos_lista, identidades_recusadas=identidades_recusadas)
+    if identidades_recusadas and not (perguntas or pendentes):
         transaction.set_rollback(True)
         return None
```

**B4** — Retirar `_is_gestor` deve expor a resposta integral ao leitor exclusivamente cadastral. `test_desligamento_liquida_fio.py:324`.

```diff k10_sem_guarda_gestor
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -316,5 +316,5 @@
     efetivacoes = {h.pk: h for h in recentes if h.motivo == 'desligamento'}
     from chamados.views import _is_gestor
-    if efetivacoes and _is_gestor(request.user):
+    if efetivacoes:
         from core.models import LogAuditoria
 
```

## Mensagem para o commit único pela sessão [nao verificado]

Conforme a proibição de commit pelo construtor. Padrão obtido da mensagem k9 (`72313e643`).

```text
DESLIGADO-PORTA-DO-CHAMADO k10: cura B1-B4 e limpeza F4

OBRA: DESLIGADO-PORTA-DO-CHAMADO

LEI-AKITA: origem=piso_i6_da_lei, recusa_da_reabertura, criar_ou_atualizar_disputa e painel_vinculo, testemunha=juizes.pergunta_viva e chamados.views._is_gestor, RED=k10_piso_i6, k10_cascade_na_porta, k10_sem_identidades_vivas, k10_sem_guarda_gestor, quem-mais-le=app/chamados/services/adesao.py:94, app/api/views.py:759, app/colaboradores/views.py:318, juizes novos=0, padrao=n/a (instrumento)
```

## 18/12 01:22 · sessao edd4f52179b6 · SELOS-LENTOS-CENSO-300 · censo · origem=Code

RESUMO: achado | proximo: construtor opus | onde: bin/disjuntor.py:1498, bin/tests/test_b3_solta_sozinho.sh:431

## CENSO FECHADO

leitores:

- bin/disjuntor.py:1526 (`_difere_da_solta`: `None`, 124, 126, 127 e qualquer rc diferente de zero devolvem `None`. No merge, isso resulta em rc 4, conforme bin/disjuntor.py:2517).
- bin/disjuntor.py:1568 (`_arvore_e_tree`: rc 0 = `True`, rc 1 = `False`, `None`, 124, 126, 127 e demais rc = `None`. O desconhecido veta a solta em bin/disjuntor.py:1587).
- bin/disjuntor.py:1640 (`_tree_da_obra`: `None`, 124, 126, 127 e demais rc diferentes de zero devolvem `False`. A prova fica recusada).
- bin/disjuntor.py:3459 (`_pouso_conferido.git`: quarto chamador direto. `None` ou rc diferente de zero vira `ValueError`. OSError tem conversão própria, preservando classe e mensagem. O juiz registra `FONTE ILEGIVEL git do pouso`, sem negar, conforme bin/disjuntor.py:3786).
- bin/disjuntor.py:1602 (`_solta_vale`: consumidor dos três leitores B3. Mantém os vetos antes do único `git log --all`. `_prova_solta` devolve `None` quando a prova falha, em bin/disjuntor.py:2115).
- bin/disjuntor.py:2037 (primeira transação grava reprovações, prova git fora da trava, segunda transação condicionada à prova. Exceção de criação do processo chega a `julga_b3`, com diagnóstico, em bin/disjuntor.py:2145).
- bin/tests/test_b3_solta_sozinho.sh:401 (`c_git_falha_nao_perde_outra`: PATH somente com Python. PreToolUse calado, Y gravada e parada, X parada).
- bin/tests/test_b3_solta_sozinho.sh:425 (`c_git_exec_levanta`: **quebra certa pela troca ingênua**. O executável inválido é hoje `timeout`, enquanto `git` é legítimo. Exige Y gravada e X parada. Retirado o intermediário, X pode soltar).
- bin/tests/test_b3_solta_sozinho.sh:481 (`_pretool_oserror`: injeta ENOMEM em qualquer argv contendo git, portanto alcança também o lançamento direto. O caso exige PreToolUse calado, Y gravada, X parada, recusa do commit com trava ocupada e passagem com trava livre, com Z gravada).
- bin/tests/test_b3_solta_sozinho.sh:809 (`c_oid_inexistente_nao_veta`: OID inexistente permite solta válida. Sem git, a reprovação e sua árvore precisam ser gravadas, e o commit passa).
- bin/tests/test_b3_solta_sozinho.sh:842 (`_shim`: git falso pelo PATH, com contagem, ação intercalada e rc 128. Preservar argv, PATH e ordem das consultas).
- bin/tests/test_b3_solta_sozinho.sh:907 (`c_merge_reprova_envelhecida`: ação no `diff-tree` comprovada, merge rc 4).
- bin/tests/test_b3_solta_sozinho.sh:937 (`c_merge_disparo_no_meio`: ação no `log --all` comprovada, merge rc 3).
- bin/tests/test_b3_solta_sozinho.sh:951 (`c_merge_rearme_no_meio`: ação comprovada, merge rc 4, seguinte rc 0).
- bin/tests/test_b3_solta_sozinho.sh:1012 (`c_rearme_intercalado_nao_readmite`: ação no `rev-parse`, varredura rc 0, merge rc 3).
- bin/tests/test_b3_solta_sozinho.sh:1033 (`c_revparse_128_nao_solta`: rc 128 veta, dois commits passam calados, git restaurado permite solta).
- bin/tests/test_b3_solta_sozinho.sh:1046 (`c_t2_le_transcript_fresco`: git intercalado traz reprovação nova, merge rc 3).
- bin/tests/test_b3_solta_sozinho.sh:1096 (`c_merge_x_dispara_no_git_de_z`: controle rc 0, disparo de W durante git de X, merge rc 3).
- bin/tests/test_b3_solta_sozinho.sh:1217 (`c_merge_w_rearmada_no_git_de_x`: rc 0, depois 4, depois 0).
- bin/tests/test_b3_solta_sozinho.sh:1235 (`c_merge_w_nasce_no_git_de_x`: ação e volta de W comprovadas, rc 4, depois 0).
- bin/tests/test_b3_solta_sozinho.sh:1687 (instrumentação registra rc não zero de `subprocess.run`. `_cmd` encontra git em qualquer posição do argv, inclusive diretamente, em bin/tests/test_b3_solta_sozinho.sh:1701).
- bin/tests/test_b3_solta_sozinho.sh:1770 (comparador c19 exige `END`, crash correspondente, classe, mensagem, ponto da exceção, escritas anteriores `#W` e eventos de falha conhecidos. A morte exige o passo nomeado, conforme bin/tests/test_b3_solta_sozinho.sh:1865).
- bin/tests/test_b3_solta_sozinho.sh:1972 (`prova-sob-a-trava`: mutante deve morrer no passo 3, com ENOMEM no ponto especificado e somente a trava em `#W`. Capturar indiscriminadamente OSError compromete essa mordida).
- bin/tests/test_b3_solta_sozinho.sh:2000 (`reprovada-inexistente-veta`, `nao-sei-a-favor`, `oid-inexistente-e-tree`: preservam distinção entre rc 1 e desconhecido).
- bin/tests/test_b3_solta_sozinho.sh:2229 (`C7-git124`: git falso retorna 124 no `log --all`. c19 deve recusar a morte espúria no passo 2. A reversão c18 deve aceitá-la, conforme bin/tests/test_b3_solta_sozinho.sh:2272).
- bin/tests/test_b3_solta_sozinho.sh:2249 (`C7-fork-antes` e `C7-fork-mesmo-sitio`: ENOMEM antes da gravação de Y. c19 deve recusar ambas as mortes espúrias. c18 aceita ambas e c19a aceita a segunda, conforme bin/tests/test_b3_solta_sozinho.sh:2276).
- bin/tests/test_censo_antes_da_vaga.sh:1293 (diagnóstico obrigatório de fonte ilegível, sem NEGOU nem PAREI. Git restaurado volta a negar pelo ID, em bin/tests/test_censo_antes_da_vaga.sh:1330).
- bin/tests/test_censo_antes_da_vaga.sh:1423 (CLI com ENOMEM e PermissionError no cwd exige rc 0, injeção comprovada, ausência de Traceback e FalhaNoJuizAval, diagnóstico contendo a classe original, sem NEGOU nem PAREI).
- bin/tests/test_censo_antes_da_vaga.sh:1497 (injetor identifica git pela presença no argv. Continua alcançando a chamada direta).
- bin/tests/test_censo_antes_da_vaga.sh:1608 (Agent com ENOMEM exige saída vazia, rc 0, fonte ilegível diagnosticada, injeção comprovada, sem NEGOU nem PAREI. Controle restaurado volta a negar).
- bin/tests/test_censo_antes_da_vaga.sh:2487 (`git-oserror-escapa` e `git-oserror-escapa-agent`: ambos precisam continuar mortos. Capturar todo OSError em `_git_b3` torna suas âncoras potencialmente equivalentes).
- bin/tests/test_disjuntor.sh:538 (caso `b3`: solta da árvore aprovada, merge dela passa, árvore reprovada recebe rc 3, trilha LIBERA presente).
- bin/tests/test_disjuntor.sh:1855 (`b3cx_naosei_solta`: desconhecido local impede solta, merge rc 3, restauração da fonte permite solta e registra LIBERA. Executado pela parte 2, bin/tests/test_disjuntor_b3cx.sh:4).
- bin/tests/test_suite_impacto.py:957 (selo do executor, com timeout simulado, cobra 420 s exclusivamente para o censo, 300 s para os demais, e rc 71 quando o timeout externo interrompe a bateria em bin/tests/test_suite_impacto.py:975).

escritores:

- bin/disjuntor.py:1495 (`B3_GIT_PRAZO_S = 10`, prazo exclusivo da consulta).
- bin/disjuntor.py:1509 (único uso encontrado de `shutil.which('timeout')` e, na linha seguinte, de `os.access('/bin/sh', os.X_OK)`. Ambos pertencem exclusivamente a `_git_b3`).
- bin/disjuntor.py:1512 (filtragem de `GIT_*`, lançamento e contrato de retorno).
- bin/disjuntor.py:2970 (reconhecimento de prefixo `timeout` em comandos do wrapper, independente da consulta B3).
- bin/disjuntor.py:4020 (comando de espera única usa timeout externo próprio, conferido em bin/disjuntor.py:4267).
- bin/disjuntor.py:2582 (git de `digest_guardado`, contrato próprio para APROVA-DIFF. Outra consulta independente em bin/disjuntor.py:2645).

DECISOES:

- 1. Aplicar somente o barateamento do lado B em `_git_b3`. Remover `tmo` e a guarda de `/bin/sh`. Preservar `which('git')`, validação de cwd, ambiente sem `GIT_*`, captura textual e retorno `(rc, stdout)`. Usar `subprocess.run([git] + list(args), cwd=cwd, env=env, capture_output=True, text=True, timeout=B3_GIT_PRAZO_S)`. `TimeoutExpired` devolve `(124, '')`. Atualizar a docstring. bin/disjuntor.py:1495.
- 2. Distinguir falha do **exec** de falha do **fork/cwd**. Git ausente na busca ou cwd inexistente/inválido devolve `None`. Para erro identificado como do exec do git, mapear `FileNotFoundError` para `(127, '')`, `PermissionError` e demais OSError do exec, como ENOEXEC, para `(126, '')`. Preservar propagação das falhas de criação do processo e de acesso ao cwd existente, incluindo ENOMEM e a injeção de PermissionError do censo. A classificação pode utilizar `errno` e o executável identificado em `OSError.filename`, cujo comportamento deve ser provado no RED/GREEN [nao verificado]. Isso preserva o diagnóstico v8e e os mutantes c19. bin/disjuntor.py:1503, bin/disjuntor.py:1828, bin/disjuntor.py:3460, bin/tests/test_censo_antes_da_vaga.sh:1502.
- 3. RED determinístico no HEAD, git válido em PATH sem `timeout`, exigindo rc 0 e stdout conhecido. O HEAD devolve `None` pela guarda. Acrescentar controle com `timeout` inválido e git válido, exigindo a mesma resposta. Provar também argv direto, cwd, remoção de `GIT_*`, `TimeoutExpired` real com prazo curto na fixture, rc 124 exato, git ausente, cwd inválido e exec inválido. bin/disjuntor.py:1510, bin/tests/test_b3_solta_sozinho.sh:425. RED previsto por leitura, execução [nao verificado].
- 4. Adaptar `c_git_exec_levanta` para colocar o ELF inválido no próprio `git`. Manter as duas asserções de X e Y e cobrar retorno 126 diretamente, evitando verde por exceção engolida acima. Preservar a fixture ENOMEM distinta. bin/tests/test_b3_solta_sozinho.sh:431, bin/tests/test_b3_solta_sozinho.sh:481.
- 5. Mutantes novos devem morder a dependência antiga de timeout/sh, a retirada do prazo, a retirada do tratamento de `TimeoutExpired`, o escape do erro de exec e seu retorno incorreto como rc 0 ou 1. Manter `prova-sob-a-trava`, `retorno-descartado`, os dois `git-oserror-escapa`, as auto-provas C7 e o comparador integral, inclusive `#W` e passo nomeado. bin/tests/test_b3_solta_sozinho.sh:1865, bin/tests/test_b3_solta_sozinho.sh:1972, bin/tests/test_b3_solta_sozinho.sh:2276, bin/tests/test_censo_antes_da_vaga.sh:2487.
- 6. Rodar na cópia os selos integrais `test_b3_solta_sozinho.sh`, `test_censo_antes_da_vaga.sh`, `test_disjuntor.sh`, `test_disjuntor_b3cx.sh` e `test_suite_impacto.sh`. A bateria `bin/suite_impacto_host.sh <copia>` aplica os tetos efetivos. Cobrar os 168 mutantes existentes do censo, oito origens e oito controles, sem amostragem. bin/tests/test_censo_antes_da_vaga.sh:34, bin/tests/test_censo_antes_da_vaga.sh:158, bin/suite_impacto_host.sh:9.
- 7. Manter o teto de 420 s do censo e 300 s dos demais. O A/B fornecido mede média de 336,8 para 285,4 s, com uma rodada B de 310,5 s. A folga da cura final permanece [nao verificado]. bin/suite_impacto_host.sh:15, x_3_tempos.txt:1-4.
- 8. Mão única, construção integral pelo opus e opus final com APROVA-DIFF, conforme corte Ronald informado. O digest permanece sujeito ao juiz de bin/disjuntor.py:2572 e bin/disjuntor.py:2640.

perguntas de lei: 0

## 18/12 01:21 · sessao b7ba04719089 · B3-SOLTA-INSTAVEL · censo · origem=Code

RESUMO: achado | proximo: construtor opus | onde: bin/tests/test_b3_solta_sozinho.sh:1698–1701

## CENSO FECHADO

leitores:

- bin/disjuntor.py:375–395 (`_com_estado` lê o JSON sob trava exclusiva).
- bin/disjuntor.py:419–431 (`ler_estado` lê e valida o JSON).
- bin/disjuntor.py:725,1864,4745 (chamadores diretos de `ler_estado`, para B1, pré-varredura B3 e contadores).
- bin/disjuntor.py:2143,2163,2184 (leitores da decisão B3, passando pelo escritor transacional).
- bin/tests/test_b3_solta_sozinho.sh:812,824,1087,1185–1189,1311,1324,1373 (leituras diretas do estado pelas fixtures).
- bin/tests/test_b3_solta_sozinho.sh:1698–1721 (`_norm` canonicaliza mensagem de exceção e caminhos de `#W`).
- bin/tests/test_b3_solta_sozinho.sh:1753–1763 (coleta stderr, trecho novo da trilha, rc e rastro da porta).
- bin/tests/test_b3_solta_sozinho.sh:1784–1835 (`_compara` lê controle e mutante, confrontando crash, mensagem, três funções internas, `#W` e eventos esperados).

escritores:

- bin/disjuntor.py:140,375–386 (caminho do estado, criação do diretório e abertura de `.lock`, com aquisição de `flock`).
- bin/disjuntor.py:396–418 (`_com_estado` executa a decisão, cria `.disjuntor_estado.*` por `mkstemp`, grava JSON, publica por `os.replace`, trata falha, entrega recibo e fecha a trava).
- bin/disjuntor.py:721,1720,1795,2037,2042,2304,2947,4293 (todos os chamadores de `_com_estado`, respectivamente B1, triagem, nascimento da triagem, duas transações B3, rearme, B4 e polling).
- bin/tests/test_b3_solta_sozinho.sh:58–69 (esqueleto e reconstrução da árvore de cada caso).
- bin/tests/test_b3_solta_sozinho.sh:442–444,548–550,718,721,724 (retirada e restituição da escrita em `logs/sessao`).
- bin/tests/test_b3_solta_sozinho.sh:691–699,762–769 (permissões dos arquivos `meta.json`).
- bin/tests/test_b3_solta_sozinho.sh:508,555,583,745 (injeções por ocupação de trava do estado, RELATO e sombra).
- bin/tests/test_b3_solta_sozinho.sh:706–709,731–735,743,791–795,832–835,964–970,1192,1386–1419 (adulterações deliberadas do JSON do estado).
- bin/tests/test_b3_solta_sozinho.sh:1273–1281,1294–1301 (falsos PreToolUse que escrevem estado, autoria ou simulam efeito de outra chamada).
- bin/tests/test_b3_solta_sozinho.sh:401–408,425–433,815–824 (fixtures de Git ausente e executável inválido).
- bin/tests/test_b3_solta_sozinho.sh:481–495 (substitui `subprocess.run` por injeção de `ENOMEM` para argv contendo Git).
- bin/tests/test_b3_solta_sozinho.sh:566–570,843–858,1120–1138,2228–2230 (shims de `ps`, Git intercalado, subprocesso intercalado e Git retornando 124).
- bin/tests/test_b3_solta_sozinho.sh:1648–1695 (instrumentação das exceções, auditoria das tentativas de escrita e retornos de subprocessos).
- bin/tests/test_b3_solta_sozinho.sh:1710–1740,1763 (publicação do rastro, `END` e registro das chamadas).
- bin/tests/test_b3_solta_sozinho.sh:1844–1865,1889 (cópias dos controles e mutantes, substituição da âncora e armazenamento do rastro de referência).

DECISOES:

- 1. **Causa imediata provada.** A chamada 4 é o `_commit` do passo 3, após `_armada` executar PreToolUse e merge, e após o rearme. O próprio caso retira a escrita do diretório imediatamente antes dessa chamada. O `.lock` existente pode ser aberto, mas a criação do temporário do estado recebe `EACCES`. É a falha que a fixture pretende provocar. bin/tests/test_b3_solta_sozinho.sh:136–138,684–686,714–719; bin/disjuntor.py:377–399.

- 2. **O controle também teve o crash.** Para chegar à mensagem registrada no anexo, `_compara` precisou encontrar na chamada correspondente do controle exatamente o mesmo campo `crash`. A divergência apareceu na comparação seguinte, do ponto da exceção incluindo `#W`. Os dois mutantes compartilham o controle previamente gravado. bin/tests/test_b3_solta_sozinho.sh:1816–1831,1861–1865; x_3_falha_0056.txt:7–8 (anexo).

- 3. **Intermitência explicada por defeito reproduzível em `_norm`.** Com a ordem atual, `.disjuntor_estado.ab0x1cdz` vira `.disjuntor_estado.ab0x*z`, enquanto `.disjuntor_estado.abcdefgh` vira `.disjuntor_estado.*`. Existe ainda o mesmo defeito com `.disjuntor_estado.mut_abcd`, que vira `.disjuntor_estado.mut_*`. Conferidos os três exemplos pela aplicação das expressões regulares. A mesma transformação afeta a mensagem e `#W`. bin/tests/test_b3_solta_sozinho.sh:1698–1721.

- 4. **Atribuição da rodada de 00:56.** Um sufixo mal canonicalizado no controle comum explica simultaneamente as duas quedas do anexo. O sufixo original e o rastro integral desse controle estão [nao verificado]. Vazamento de permissão, umask alterada e corrida também estão [nao verificado]. O fluxo escrito contém chmod deliberado, restauração síncrona e reconstrução da árvore. bin/tests/test_b3_solta_sozinho.sh:65–69,714–725,1889.

- 5. **Cura na origem, no selo.** Canonicalizar o sufixo temporário completo antes das máscaras de `0x` e `mut_`. Preservar a identidade do arquivo, classe, mensagem, cadeia de funções e conjunto `#W`. Observar que `#W` registra destinos de tentativas de escrita, inclusive o `open` que recebe `EACCES`. Preservar a transação e o recibo existentes do disjuntor. bin/tests/test_b3_solta_sozinho.sh:1648–1661,1698–1721,1784–1835; bin/disjuntor.py:396–418,2046–2054.

- 6. **Fechar as fixtures.** Confinar as injeções de escrita aos pontos previstos da operação do estado, verificar preparação e restauração e conservar a prova da falha de gravação. Restringir o `ENOMEM` ao argv de `rev-parse ... ^{tree}` da prova. Preservar as autoprovas que distinguem a exceção antes e depois de gravar Y. bin/tests/test_b3_solta_sozinho.sh:438–447,481–516,548–553,718–725,2249–2281; bin/disjuntor.py:1561–1571.

- 7. **RED determinístico.** Alimentar o `_norm` real com os sufixos fixos `ab0x1cdz`, `mut_abcd` e `abcdefgh`. Construir dois rastros com o mesmo `PermissionError`, mesma chamada, mesma cadeia e mesmos destinos lógicos, diferindo apenas no sufixo. Exigir aceitação pelo `_compara` c19 real. A expressão atual produz valores diferentes, portanto o RED independe de sorteio, permissões do usuário e carga do host. Acrescentar contraprova com `#W` efetivamente diferente, exigindo rejeição. bin/tests/test_b3_solta_sozinho.sh:1698–1721,1816–1835.

- 8. **Mutantes obrigatórios.** `arquivada-pede-gravar` morre no passo 3; `nova-nao-pede-gravar` no passo 7; `foto-perdida` no passo 3; `retorno-descartado` no passo 5; `rearma-sem-ok` no passo 3. O controle conserva os commits de arquivada liberados e a nova reprovada recusada com `B3-NAO-GRAVOU`. Preservar a rejeição de mortes alheias pelo executor e todas as autoprovas existentes. bin/tests/test_b3_solta_sozinho.sh:714–725,1870–1886,1962,1975,2008–2012,2056,2243–2281.

- 9. **Entrega inteira.** Ganhar margem consolidando a coleta auxiliar do rastro, preservando as portas em subprocessos, `END`, `#W`, códigos de saída e passos nomeados. Rodar todos os casos, controles, mutantes e autoprovas dentro dos 300 s. Tempo após a cura [nao verificado]. bin/tests/test_b3_solta_sozinho.sh:1742–1764,1844–1889; bin/suite_impacto_host.sh:9–25. Construtor Opus, mão única, inteira verde, Opus final e APROVA-DIFF conforme corte CURAS-PELO-OPUS-1812-0120 fornecido na ordem.

perguntas de lei: 0

## 18/12 01:05 · sessao e85ff94cd183 · DESLIGADO-PORTA-DO-CHAMADO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 5 | proximo: corrigir o I6 e distinguir o encerramento por desligamento dos demais fechamentos por cascade | onde: app/chamados/management/commands/auditar_invariantes_chamados.py:539

## BLOQUEIO

**1. O I6 passa a acusar desligamentos corretamente executados.**

A via `desligamento` produz deliberadamente `False` no juiz de materialização de fato. O I6 seleciona perguntas de disputas fechadas sem `recusa_motivo` que recebem esse veredito. A via nova também está ausente dos dois conjuntos que determinam o piso do I6.

Consequentemente, uma liquidação bem-sucedida pode aumentar o número de violações. O próprio teste da liquidação exige o veredito `False`, fornecendo o cenário necessário para a contraprova. [nao verificado]

`app/chamados/juizes.py:774` · `app/chamados/models.py:4690` · `app/chamados/models.py:4726` · `app/chamados/management/commands/auditar_invariantes_chamados.py:49` · `:539` · `:745` · `app/colaboradores/tests/test_desligamento_liquida_fio.py:305`

**2. O veto central de `VIA_CASCADE` impede reaberturas legítimas de colaboradores ativos.**

A via `cascade` possui produtores além do desligamento:

- Ajuste retroativo de turno, inclusive `batida_ausente`. `app/ponto/services/justificativa.py:71` · `:583`
- Liberação de bloqueio de entrada por justificativa. `app/ponto/services/justificativa.py:108`
- Materialização de regularização externa. `app/chamados/services/regularizacao_ext.py:209`
- Substituição de aceite de escala. `app/colaboradores/services/vinculo.py:417`
- Liquidação do desligamento. `app/colaboradores/services/desligamento.py:252`

Todos convergem para `encerrar`, cujo evento grava `cascade`. A nova recusa automática trata igualmente essas origens. `app/chamados/reconciliador.py:547` · `app/chamados/models.py:1844` · `app/chamados/catalogo/motor.py:95` · `app/chamados/models.py:1440`

Há consumidor real que precisa dessa distinção. Se a grade volta a acusar um dia anteriormente regularizado por saída retroativa, ela reutiliza o chamado `batida_ausente` encerrado e tenta `reabrir()`. O novo veto impede essa recuperação mesmo quando a premissa voltou a ser verdadeira. `app/ponto/management/commands/reconciliar_grade.py:507` · `:530`

A troca das fixtures para `VIA_LEGADO` preserva as asserções genéricas de visibilidade, mas retira precisamente essa combinação de via e reabertura dos testes. `app/chamados/tests/test_b2d_resposta_visivel.py:22` · `:80` · `app/chamados/tests/test_o261e_f1_porta_encerramento.py:269`

**3. A emissão confunde identidade recusada com identidade viva deduplicada.**

Considere dois dias do mesmo motivo após readmissão. O primeiro tem identidade encerrada por desligamento. O segundo já possui pergunta viva na disputa atual.

- O primeiro retorna `None` e entra em `identidades_recusadas`.
- O segundo é pulado pelo dedup anterior à porta e fica ausente da lista `perguntas`.
- Se a leitura dos pendentes encontra novamente essas mesmas identidades, a condição final desfaz a atualização e devolve `None`.

`app/chamados/services/disputa_emissao.py:434` · `:471` · `:739` · `:747`

O detector entrega vários dias no mesmo motivo. A API interpreta esse retorno como `em_disputa=False` e esvazia os motivos da resposta, embora exista disputa viva com pergunta daquele dia. `app/chamados/detector_anomalias.py:35` · `:50` · `app/api/views.py:759` · `:813`

Falta distinguir o dedup bem-sucedido da recusa da identidade para cumprir a condição de desfazer **somente quando todas foram recusadas**. Incidência em produção [nao verificado].

**4. O painel amplia a autorização de leitura das respostas.**

O informativo integral passou a ser renderizado por um endpoint que exige apenas `ver_cadastro`. A tela anterior de auditoria exige `ver_saude_sistema`. O fio de chamados exige perfil gestor, enquanto o detalhe restringe o acesso do usuário comum ao próprio chamado. [nao verificado]

`app/colaboradores/views.py:272` · `:320` · `app/templates/colaboradores/partials/painel_vinculo.html:66` · `app/core/views.py:684` · `app/chamados/views.py:37` · `:371` · `:674`

As permissões podem ser concedidas individualmente por setor. Portanto, existe combinação autorizada pelo código para leitura cadastral sem acesso anterior às respostas daqueles colaboradores. A existência de usuários de produção nessa combinação permanece [nao verificado]. `app/colaboradores/mixins.py:322` · `:352`

## FILA

1. **Cronologia desconhecida invisível no auditor.** A k8 exclui do I5a os chamados cuja efetivação não possui instante comprovado. O dry continua contando essas linhas. Essa distribuição está prevista no recorte x_4, mas o auditor isolado perde a cobertura anterior dos casos incertos. `app/chamados/services/trilha_reabertura.py:60` · `:84` · `app/chamados/management/commands/auditar_invariantes_chamados.py:662` · `app/chamados/management/commands/reparar_passivo_desligamento.py:52`

2. **Escritores manuais com fotografia antiga.** `encerrar_perguntas_com_fato` seleciona o lote antes da escrita, e sua porta pode substituir a via sem reler sob C. `relavrar_via_i6` também entrega instâncias previamente carregadas ao escritor. A sobreposição com a cascata exige verificação. A primeira deficiência já consta no backlog da base. `app/chamados/management/commands/encerrar_perguntas_com_fato.py:41` · `:67` · `app/chamados/models.py:4112` · `app/chamados/management/commands/relavrar_via_i6.py:102` · `app/docs/BACKLOG.md:3333`

3. **Ampliação tardia do conjunto de travas na reabertura.** O resolver pode chegar à reabertura depois de travar D e Ch. A nova releitura amplia o conjunto por `fecho_do_repasse`, inclusive para disputas históricas. A ocorrência de ciclo efetivo com outro dono permanece [nao verificado]. `app/chamados/services/disputa_emissao.py:2158` · `:2336` · `app/chamados/models.py:1564` · `app/chamados/services/disputa_emissao.py:1074`

4. **Sobras de documentação e de predicado.** A docstring de `abrir` ainda promete devolver intacta a pergunta encerrada, embora a porta devolva `None`. A declaração em texto também conserva uma comparação própria de via, equivalente ao método `encerrada_no_desligamento`. `app/chamados/models.py:3427` · `:3581` · `:3079` · `app/chamados/services/declaracao_texto.py:290`

5. **Limitação dos selos textuais.** O selo F3 da k9 verifica a existência da chamada ao juiz, mas não o efeito da guarda. O selo de saída identifica as duas guardas pela expressão AST, sem demonstrar semanticamente que elas foram executadas sob a trava correta. `app/chamados/tests/test_selo_f3_celula_soberana.py:128` · `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:142`

## 1–2. Retorno aos seis bloqueios da k4

| Bloqueio k4 | Resultado na k8/k9 | Evidência |
|---|---|---|
| B1. Retomada confirmada | Resolvido por cura | `app/chamados/signals.py:133` |
| B2. Identidade encerrada com dia divergente | Resolvido por volta do reuso à base, com recusa explícita | `app/chamados/models.py:3468` · `:3581` |
| B3. Costura e rechaveamento | Resolvido por cura | `app/chamados/services/fio.py:1184` · `:1344` |
| B4. Recusa por motivo e repasse vazio | Parcialmente resolvido por volta à base. Resta o bloqueio 3 deste laudo | `app/chamados/services/disputa_emissao.py:739` · `:1397` |
| B5. Mensagem descartada | Resolvido por volta à base | `app/chamados/services/acoes_chamado.py:298` · `app/chamados/services/fio.py:987` |
| B6. Informativo truncado | Conteúdo integral resolvido por cura. Resta o bloqueio 4 deste laudo | `app/colaboradores/services/desligamento.py:264` · `app/colaboradores/views.py:325` |

No recorte da emissão, `identidades_recusadas` tem leitor efetivo. O `encerrados` restante pertence à consulta de estoque usada pela trava. O catálogo de `desligamento_revisao` conserva utilidade na apresentação do acervo histórico. `app/chamados/services/disputa_emissao.py:261` · `:669` · `:747` · `app/chamados/services/janela_colab.py:36`

A sobra concreta relativa à identidade encerrada é a documentação apontada na fila 4. A confirmação integral dos imports, argumentos e hunks retirados contra a base fica [nao verificado].

## 3–9. Portas e execução

**3. Emissão e repasse.** Quando o segundo dia ainda precisa nascer, a primeira recusa executa `continue`, e a leitura dos dias pendentes continua. Se o segundo retorna uma pergunta, o agregado confirma. O caso em que o segundo já existe apresenta o bloqueio 3. `app/chamados/services/disputa_emissao.py:284` · `:471` · `:743`

`RepasseSemPerguntas` sai do atomic antes de registrar `repasse_recusado`, com `estrito=True`. A estrutura assegura uma trilha por execução recusada, sujeita ao eventual rollback do atomic externo. `app/chamados/services/disputa_emissao.py:1204` · `:1400` · `:1423`

Para ativo que jamais sofreu desligamento, as duas guardas de nascimento recusado exigem situação desligada ou identidade com a via própria. Não encontrei produtor ordinário dessa via para o ativo sem desligamento. `app/chamados/models.py:3503` · `:3581` · `:3830` · `app/colaboradores/services/desligamento.py:244`

**4. Consumidores de `None`.** Os chamadores diretos encontrados tratam a recusa.

| Chamador | Tratamento | Onde |
|---|---|---|
| `abrir` e `abrir_conversa` | Propagam o par | `app/chamados/models.py:3437` · `:3449` |
| Emissão | Acumula a identidade e continua | `app/chamados/services/disputa_emissao.py:471` |
| `_criar_pergunta_se_couber` | Retorna indicador falso | `app/chamados/services/disputa_emissao.py:904` · `:915` |
| Declaração e aplicação em texto | Recusa declarada | `app/chamados/services/declaracao_texto.py:407` · `:714` |
| Âncora | Desfaz a operação | `app/chamados/services/disputa_emissao.py:1517` |
| Reabertura administrativa | Levanta recusa no atomic | `app/chamados/services/acoes_disputa.py:284` |
| Selfie retroativa | Incrementa apenas com disputa devolvida | `app/ponto/management/commands/marcar_foto_ausente_retro.py:96` |
| Foto recebida | Confere via relida | `app/api/foto_recebida.py:71` |

**5. N5.** Os caminhos de silêncio, ausência coberta, nascimento recusado e follow-up já existente continuam saindo sem push ou incremento. A urgência ainda é examinada antes do dedup diário. O nascimento e a atualização efetiva continuam incrementando `processados`. O push fica depois do atomic local, seguido pelo repasse de órfãos no ramo de nascimento. `app/ponto/management/commands/processar_alertas_avancados.py:102` · `:120` · `:150` · `:163` · `:179` · `:206`

**6. Retomada pós-commit.** O receiver volta a agendar a retomada quando a última disputa fecha pela cascata. O materializador exige lote confirmado, procura disputa aberta e registra somente os horários dos itens confirmados, passando pelo chokepoint da batida. `app/chamados/signals.py:133` · `app/chamados/services/regularizacao_ext.py:53` · `:64` · `:121` · `:214`

Assim, a batida anteriormente confirmada pode entrar depois do desligamento. A origem continua `reg_externa`. O teste exige a materialização somente depois do callback e exatamente uma batida. `app/chamados/tests/test_reg_externa_disputa_beco.py:184` · `:201` · `app/ponto/registro_batida.py:171`

**7. Releitura da costura.** A guarda agora antecede a preparação do dia, inclusive na volta para destino nulo. O rechaveamento relê a linha e recusa a mesma via. `app/chamados/services/fio.py:1183` · `:1343`

Os chamadores examinados entregam dia e destino por argumentos ou usam instâncias carregadas do banco. O agrupamento grava seu contexto antes da costura. Não encontrei mudança ainda não gravada de pergunta que precise sobreviver ao novo `refresh_from_db`. `app/chamados/services/declaracao_texto.py:399` · `app/chamados/services/limbo_folgas.py:245` · `:277` · `app/chamados/reconciliador.py:1144` · `:2003` · `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:135`

**8. Painel.** Há uma consulta adicional a `LogAuditoria` quando existe desligamento entre as seis linhas recentes do histórico. Sem essas linhas, são zero consultas adicionais. O acesso aos textos é em lote, sem consulta por pergunta. A ampliação de autorização constitui o bloqueio 4. `app/colaboradores/views.py:314` · `:320` · `:337`

**9. Passivo.** O comando usa `fecho_do_repasse` e `universo_da_liquidacao`, as mesmas funções usadas pelo executor. O dry emprega um retrato de leitura, o executor recalcula e confirma o universo sob trava. `--apply` levanta `CommandError` antes de consultar ou escrever. `app/chamados/management/commands/reparar_passivo_desligamento.py:22` · `:37` · `app/colaboradores/services/desligamento.py:172` · `:225`

O teste exige ausência de `INSERT`, `UPDATE`, `DELETE` e `FOR UPDATE`, além de zero consultas no apply recusado. `app/chamados/tests/test_reparar_passivo_desligamento.py:50` · `:69`

## 10–19. Selos, auditor e deltas

**10. Testes retirados ou ajustados.** As asserções da retomada, da costura, do informativo integral, do repasse e do POST combinado permanecem representadas na árvore. `app/chamados/tests/test_reg_externa_disputa_beco.py:172` · `app/chamados/tests/test_raiz_disputa_costura.py:178` · `app/colaboradores/tests/test_desligamento_liquida_fio.py:282` · `app/chamados/tests/test_desligado_porta_do_chamado.py:293` · `:398`

A perda relevante está nas fixtures que deixaram de testar a via `cascade` com reabertura automática, conforme bloqueio 2. O inventário completo de todas as afirmações removidas no x_2 fica [nao verificado].

**11. Classes que já reprovaram a obra.**

| Classe | Achado |
|---|---|
| Juiz duplicado | A declaração conserva comparação equivalente ao método da pergunta. Fila 4. `app/chamados/services/declaracao_texto.py:290` |
| Escritor fora da porta | Comandos manuais da fila 2. `app/chamados/models.py:4107` |
| Relógio fora da borda | Tela e cron entregam `hoje`; o executor passa o instante do fecho. `app/colaboradores/views.py:1574` · `app/colaboradores/services/desligamento.py:181` |
| Derivação paralela | Dry e cascata leem a mesma seleção. `app/chamados/management/commands/reparar_passivo_desligamento.py:37` |
| Selo sem mordida | Limitações textuais na fila 5. Os mutantes desta volta ainda estão [nao verificado]. |
| Campo com dois significados | `via_encerramento='cascade'` ainda significa encerramentos de naturezas distintas. Bloqueio 2. `app/chamados/catalogo/motor.py:95` |
| Ordem de trava invertida | Ampliação tardia descrita na fila 3. `app/chamados/services/disputa_emissao.py:2336` |

**12. Auditor.** I23 está publicado na árvore. I5b–I5d permanecem, I5f conta automáticos e I5g é apresentado como informativo. `app/chamados/management/commands/auditar_invariantes_chamados.py:675` · `:680` · `:1136` · `:1871`

O caso de cronologia desconhecida sai de I5a/I5f/I5g e é contabilizado no dry. A alteração indireta de contagem do I6 é bloqueante, mesmo com seu bloco textual preservado. `app/chamados/services/trilha_reabertura.py:84` · `app/chamados/management/commands/reparar_passivo_desligamento.py:56` · `app/chamados/management/commands/auditar_invariantes_chamados.py:539`

**13. Contrato de saída.** O selo continua exigindo dia do ponto único para as demais saídas e rejeita uma tupla literal sem linha fora das duas guardas. Também conserva o mutante que troca a guarda da canônica por materialização genérica. `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:142` · `:155` · `:214`

O que o selo deixa passar é uma implementação incorreta do predicado invocado, ou uma localização indevida da guarda com a mesma expressão AST. O contrato runtime continua conferindo as saídas com linha. `app/chamados/models.py:3471` · `app/chamados/services/fio.py:1472`

**14. Fixture do repasse parcial.** A inclusão do par anterior preserva a prova. Os dois dias continuam com os dois marcos faltantes. O teste exige via própria nas perguntas antigas, recusa do primeiro repasse com a trilha `identidades_recusadas`, ausência de disputa nova vazia e nascimento dos dois marcos exclusivamente no outro dia. `app/chamados/tests/test_desligado_porta_do_chamado.py:310` · `:325` · `:349` · `:376` · `:389`

O caso de repetição quando a pergunta do outro dia **já existe** permanece descoberto por essa fixture, conforme bloqueio 3.

**15. Troca de vias nas fixtures.** A alteração do helper efetivamente alcança testes herdados de visibilidade, pendências, projeção, disputa muda e entradas pendentes. `app/chamados/tests/test_b2d_resposta_visivel.py:22` · `app/chamados/tests/test_relatorio_pendencias_lei.py:12` · `app/chamados/tests/test_b5_pergunta_projecao.py:8` · `app/chamados/tests/test_hx_disputa_muda.py:14` · `app/chamados/tests/test_hx_entradas_pendentes.py:15`

A troca para `VIA_SISTEMA` conserva o teste da travessia terminal→terminal e do receiver. A cobertura de `cascade` nesse percurso diminui. Há produtores reais da via para ativos, enumerados no bloqueio 2. `app/chamados/tests/test_o261e_f1_porta_encerramento.py:260` · `:269`

**16. F4e.** A testemunha conserva a verificação pelo PID bloqueador e exige que o comando observado seja o mesmo antes e depois da consulta. O classificador passa a consumir o SQL registrado pelo wrapper em execução. `app/ponto/tests/test_f4e_ordem_batida.py:133` · `:270` · `:284`

A prova de ordem permanece nas asserções reais: trava de C antes do `UPDATE` no flip e conclusão do `INSERT` do app enquanto a correção segura C. `app/ponto/tests/test_f4e_ordem_batida.py:326` · `:334` · `:395` · `:422`

**17. C20.** A mudança pode afetar um colaborador ativo cuja instância carregada ainda contém empresa desatualizada. A releitura passa a acontecer também na entrada interna de declaração de falta. O caminho continua usando os juízes existentes. `app/ponto/services/veredito_celula.py:371` · `:501` · `app/ponto/services/declarar_dia.py:215` · `app/chamados/services/trava_do_colaborador.py:146`

Mudança concreta de veredito de dia ativo na frota [nao verificado].

**18. Relógio e inventário.** Os quatro arquivos possuem congelamento real:

- `app/chamados/tests/test_reg_externa_disputa_beco.py:184`
- `app/colaboradores/tests/test_desligar_guards.py:13`
- `app/colaboradores/tests/test_selo_bug95_vinculo_de_desligado.py:96`
- `app/colaboradores/tests/test_selo_bug96_demissao_no_futuro.py:139`

A retirada da lista corresponde ao critério por arquivo do selo. Isso não certifica congelamento de todos os métodos individuais. `app/core/tests/test_selo_teste_sem_relogio.py:34`

A entrada de `FORA_DE_PIPELINE` descreve corretamente JSON, dry padrão, apply recusado e ausência de agendamento. `app/config/crons.py:827` · `app/chamados/management/commands/reparar_passivo_desligamento.py:19`

**19. Delta do cursor F4e.** O teste injeta um cursor cujo `fetchone()` devolve o PID bloqueador e a fotografia SQL anterior. A asserção exige `('trava', COLABORADOR)` e verifica que o wrapper limpa `comando_em_execucao`. `app/ponto/tests/test_f4e_ordem_batida.py:158`

As chamadas concorrentes continuam omitindo `cursor`, o que executa `connection.cursor()`. A costura preserva esse caminho. `app/ponto/tests/test_f4e_ordem_batida.py:257` · `:316` · `:413` · `:459`

**K9:** a asserção textual agora corresponde à chamada real do juiz e preserva a proibição de `dia_em_competencia_exportada`. A correção é procedente. `app/chamados/tests/test_selo_f3_celula_soberana.py:128` · `app/chamados/services/disputa_emissao.py:1560`

## Censo dos campos e portas alcançados

| Campos | Quem escreve | Quem lê |
|---|---|---|
| `situacao`, `data_demissao`, `motivo_desligamento` | Agendamento, efetivação e reativação. `app/colaboradores/services/desligamento.py:201` · `:230` · `:322` | Juiz, cron, guarda sob C. `app/colaboradores/services/desligamento.py:34` · `:161` · `app/chamados/services/trilha_reabertura.py:8` |
| `empresa`, `empresa_id`, situação relida | Cadastro e entrega da instância relida. `app/colaboradores/services/colaborador.py:126` · `app/chamados/services/trava_do_colaborador.py:146` | Juízes de competência e C20. `app/chamados/juizes.py:1130` · `app/ponto/services/veredito_celula.py:371` |
| `statu

[truncado em 20000 de 25587 caracteres]

## 18/12 01:00 · sessao 855b0876ce33 · FOLHA-ESTRATIFICA-1712-1845 · leitura · origem=Code

RESUMO: vermelho | proximo: executar a rodada 5 na sombra e conferir as tres competencias | onde: app/escala/services/escala_certa.py:31

## 1. Causa dos 17 FN

O atributo causal encontrado para testar a régua é **`escala_certa_do_dia_alterada_apos_lavra`**. Sua incidência efetiva nos 17 FN permanece [nao verificado].

### Os nove candidatos da 10 e os quatro da 12

| Etapa | Evidência |
|---|---|
| Determinação da classe | `app/escala/regua_defesa.py:761-767` |
| Escrita com fotos antes/depois | `app/colaboradores/services/vinculo.py:1074-1089` |
| Resolução do vínculo dono do dia | `app/escala/alimentacao.py:281-298` |
| Consumo da classe pelo juiz | `app/escala/services/escala_certa.py:31-51` |
| Efeito no bloqueio da jornada | `app/ponto/motor_calculo_v2.py:1637-1667` |
| Efeito na classificação da folga | `app/ponto/calculador/regras.py:398-455` |
| Materialização mensal | `app/ponto/services/fechamento.py:1195-1223` |

A contraprova precisa reunir quatro condições.

- Foto aplicável da classe anterior à mudança posterior à lavra. `app/colaboradores/services/vinculo.py:1074-1089`.
- Vínculo efetivamente responsável pelo dia julgado. `app/escala/servico_jornada.py:37-66`.
- Mudança do booleano retornado por `escala_certa_no_dia`. As assinaturas A2/A8 podem conservar a resposta falsa mesmo quando o vínculo deixa LIMBO. `app/escala/services/escala_certa.py:31-51`.
- Efeito monetário mensal ao reapurar com a classe anterior em memória. `app/ponto/services/fechamento.py:627-651`.

A quantidade de FN recuperados e de FP produzidos por esse atributo é [nao verificado].

### Os demais insumos da 10

O resíduo contém divergências que exigem investigar outros caminhos do motor.

| Campo divergente | Colabs | Minutos absolutos |
|---|---:|---:|
| Banco de horas | 4 | 610,2 |
| Abonos | 2 | 1.014 |
| Saída antecipada | 2 | 570,6 |
| Atraso | 1 | 60,6 |

Fonte: `x_4_saida_estrat4.txt:3`, `2026-10.r4_residuo`.

Há três insumos adicionais concretos para testar.

| Atributo causal | Escrita e consumo |
|---|---|
| Alteração efetiva da previsão diária consumida no banco semanal | `app/ponto/portas/celula.py:731-752`; `app/escala/models.py:1208-1235`; `app/ponto/motor_calculo_v2.py:3713-3749` |
| Alteração efetiva das ausências parciais pagas consumidas pelo teto de pontualidade | `app/ponto/services/ausencia.py:1131-1142`; `app/ponto/services/credito_parcial.py:15-68`; `app/ponto/motor_calculo_v2.py:1283-1306` |
| Alteração efetiva dos insumos monetários da ata consumida pela grade | `app/ponto/services/cartorio.py:763-797`; `app/escala/services/leitor_celula.py:515-552`; `app/ponto/services/dia_pago.py:399-436` |

O banco semanal pergunta pelos sete dias da semana, inclusive os dias além dos limites da fatia mensal. A comparação diária da rodada 4 estava limitada à janela da competência. `app/ponto/motor_calculo_v2.py:3726-3749`, `x_2_roteiro_estrat4.py:19`.

A relação individual desses três atributos com os quatro FN restantes da 10 é [nao verificado]. As contagens por campo divulgadas são sobrepostas.

## 2. Impedimentos de fonte

| Impedimento observado na R4 | FN da 10 | FN da 12 |
|---|---:|---:|
| Referência histórica ausente | 1 | 0 |
| Com referência e sem par de fotos aplicável | 2 | 0 |
| Fora dessas faixas | 10 | 4 |

Fonte: `x_3_leitura_estrat4.md`, tabela da seção 2, e `x_4_saida_estrat4.txt:3`.

- **Um FN da 10** apresenta efeito contrafactual da cauda, mas falta provar que sua lavra antecedeu o pouso. A invalidação pode eliminar o carimbo da derivação. `x_4_saida_estrat4.txt:3`, `app/ponto/services/fechamento.py:2007`.
- **Dois FN da 10** apresentam fotos de vínculo inaplicáveis na leitura anterior. A existência de fonte alternativa e a interseção desses dois casos com os nove candidatos à régua são [nao verificado].
- A trilha da régua entrou em produção em 28/10. Uma lavra anterior pode ter sofrido mudanças de classe sem fotografia histórica. `app/docs/BACKLOG.md:877`.
- A relavratura ordinária da ata guarda o conteúdo atual, enquanto sua trilha registra veredito, via, protestos e status. O conteúdo monetário anterior pode estar perdido. `app/ponto/portas/celula.py:1633-1707`.

Portanto, existem **três FN com impedimento de fonte demonstrado na rodada 4**. O número de casos definitivamente irrecuperáveis após testar as fontes adicionais é [nao verificado].

## 3. Controle quantitativo

| Comp. | Universo comparável | VP R4 | FP R4 | FN R4 | VN R4 |
|---|---:|---:|---:|---:|---:|
| 10 | 653 | 148 | 0 | 13 | 492 |
| 11 | 614 | 0 | 0 | 0 | 614 |
| 12 | 591 | 0 | 0 | 4 | 587 |

Fonte: `x_3_leitura_estrat4.md:8-10`.

A tabela da rodada 5 e a atribuição individual dos 17 dependem da execução do roteiro abaixo. [nao verificado].

## 4. Roteiro completo

Roteiro autônomo, derivado dos predicados e contraprovas da R4. A execução mensal utiliza a mesma porta real de leitura, com as três competências e o corte temporal original. `app/ponto/services/fechamento.py:627-651`. Execução do roteiro [nao verificado].

```python roteiro_estrat5
# OBRA FOLHA-ESTRATIFICA-1712-1845
# RODADA 5
# HASH INFORMADO: a6537934bd648650c71d478a5e99dc91ce5e879f
# AVAL: x_1_aval.txt:1
# BASE: x_2_roteiro_estrat4.py
# Execucao: [nao verificado]

import sys

sys.dont_write_bytecode = True

import io
import json
import logging
import signal
from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from copy import copy
from datetime import datetime, timedelta
from decimal import Decimal
from unittest.mock import patch

ANO = 2026
MESES = (10, 11, 12)
AGORA = datetime.fromisoformat("2026-12-17T02:21:04.520076-03:00")
DIA = timedelta(days=1)
ZERO = Decimal(0)

CAUDA = "cauda_do_turno"
DOBRA = "dobra_de_feriado"
L097 = "liberacao_l097"
CLASSE = "escala_certa_do_dia_alterada_apos_lavra"
BANCO = "previsao_diaria_da_borda_semanal_alterada_apos_lavra"
PARCIAIS = "insumo_das_parciais_pagas_alterado_apos_lavra"
ATA = "insumo_monetario_da_ata_alterado_apos_lavra"

DONAS = (CAUDA, DOBRA, L097)
NOVAS = (CLASSE, BANCO, PARCIAIS, ATA)
CAUSAS = DONAS + NOVAS

# Pousos herdados de x2.
POUSOS = {
    CAUDA: ("2026-12-05T11:40:41", "2026-12-05T11:40:41"),
    DOBRA: ("2026-11-29T09:20:00", "2026-11-29T09:22:00"),
    L097: ("2026-11-29T20:30:00", "2026-11-29T21:02:00"),
}
POUSOS = {
    causa: tuple(datetime.fromisoformat(t + "-03:00") for t in tempos)
    for causa, tempos in POUSOS.items()
}

# Limite superior conservador da entrada da trilha.
# app/docs/BACKLOG.md:877
TRILHA_REGUA = datetime.fromisoformat(
    "2026-10-28T04:40:00-03:00"
)

# Mesmo juiz numerico do x2.
# app/ponto/management/commands/aplicar_09_corte_b.py:71-78
FATORES = {
    campo: 60
    for campo in (
        "horas_trabalhadas",
        "horas_noturnas",
        "horas_extras",
        "horas_extras_50",
        "horas_extras_50_noturna",
        "horas_extras_100",
        "horas_extras_100_feriado",
        "horas_extras_100_noturna",
        "horas_folga_trabalhada",
        "horas_atraso",
        "horas_saida_antecipada",
        "horas_falta",
        "horas_intra_indenizada",
        "horas_reflexo_dsr",
        "saldo_banco_horas",
    )
}
FATORES.update({
    "minutos_previstos": 1,
    "minutos_abonados": 1,
    "minutos_realizados": 1,
})

# Controle posterior ao rotulo, nunca filtro.
R4 = {
    10: (653, 148, 0, 13, 492),
    11: (614, 0, 0, 0, 614),
    12: (591, 0, 0, 4, 587),
}
DONAS_R4 = {
    10: (133, 8, 11),
    11: (0, 0, 0),
    12: (0, 0, 0),
}

ESTRUTURA_VINCULO = {
    "tipo_escala", "posto", "ativa",
    "data_inicio", "data_fim", "data_ancora_colaborador",
    "origem_ancora", "folga_calendario", "trabalha_em_feriado",
}

INDETERMINADO = object()


class Prazo(BaseException):
    pass


class Descartar(io.TextIOBase):
    def write(self, texto):
        return len(texto)


def dec(valor):
    return None if valor is None else Decimal(str(valor))


def publicar(valor):
    return float(round(valor, 6))


def por_pessoa(objetos):
    grupos = defaultdict(list)
    for obj in objetos:
        grupos[obj.colaborador_id].append(obj)
    return grupos


def posterior(instante, ref):
    return bool(ref and instante and ref < instante <= AGORA)


def toca_apos(obj, campos, ref):
    return any(
        getattr(obj, campo, None)
        and getattr(obj, campo) > ref
        for campo in campos
    )


def vetor(fechamento):
    return tuple(
        dec(getattr(fechamento, campo))
        for campo in FATORES
    )


def efeito(atual, anterior):
    return vetor(atual) != vetor(anterior)


def matriz(universo, selecionados, afetados):
    return {
        "VP": len(selecionados & afetados),
        "FP": len(selecionados - afetados),
        "FN": len(afetados - selecionados),
        "VN": len(universo - selecionados - afetados),
    }


def blocos_txt(linhas):
    from folha.export import partes_da_linha

    blocos = defaultdict(Counter)
    dono = rubrica = None
    for linha in linhas:
        p = partes_da_linha(linha)
        if p is None:
            raise ValueError("TXT ilegivel")
        if p["reg"] == "10":
            dono, rubrica = p["matricula"], p["rubrica"]
        elif dono is None or rubrica != "8792":
            raise ValueError("Bloco TXT sem dono")
        blocos[dono][linha] += 1
    return blocos


def referencia_txt(mes, gravados):
    # Recupera a referencia usada pelas donas do motor na R4.
    # app/folha/export.py:568,668,802,876
    from colaboradores.models import Colaborador
    from folha.models import ExportacaoDominio
    from folha import export as fx

    registros = list(
        ExportacaoDominio.objects.filter(
            mes=mes, ano=ANO, gerado_em__lte=AGORA
        ).select_related("empresa").order_by("gerado_em", "pk")
    )
    if not registros:
        return {}

    indices = defaultdict(lambda: defaultdict(set))
    for cid, empresa_id, codigo in Colaborador.objects.values_list(
        "pk", "empresa_id", "codigo_dominio"
    ):
        if codigo and codigo.strip():
            indices[empresa_id][codigo.strip().zfill(10)].add(cid)

    por_empresa = defaultdict(dict)
    for cid, f in gravados.items():
        por_empresa[f.colaborador.empresa_id][cid] = f

    projecoes = {}
    referencias = {}

    for reg in registros:
        emp = reg.empresa
        grupo = por_empresa[emp.pk]

        if not grupo or not reg.conteudo or not reg.hash_sha256:
            continue

        if fx.hash_do_txt(reg.conteudo) != reg.hash_sha256:
            continue

        if emp.pk not in projecoes:
            objetos = list(grupo.values())
            itens = fx.classificar_export(
                emp, mes, ANO,
                fechamentos=objetos,
                abertos_gravados={
                    cid: f.turnos_abertos for cid, f in grupo.items()
                },
            )
            linhas, _ = fx.montar_linhas_export(
                emp, mes, ANO, itens=itens, fechamentos=objetos
            )
            projecoes[emp.pk] = (
                None if fx.validar_layout_dominio(linhas)
                else blocos_txt(linhas)
            )

        atual = projecoes[emp.pk]
        if atual is None:
            continue

        entregue = blocos_txt(reg.conteudo.splitlines())

        for bloco, linhas in atual.items():
            candidatos = indices[emp.pk].get(bloco, set())
            if len(candidatos) != 1:
                continue

            cid = next(iter(candidatos))
            f = grupo.get(cid)
            if (
                f is not None
                and linhas
                and entregue.get(bloco) == linhas
                and f.criado_em <= reg.gerado_em
            ):
                referencias.setdefault(cid, reg.gerado_em)

    return referencias


def copiar_objeto(obj):
    novo = copy(obj)
    novo._state = copy(obj._state)
    novo._state.fields_cache = dict(obj._state.fields_cache)
    return novo


def valor_campo(obj, nome, valor):
    campo = obj._meta.get_field(nome)
    if campo.is_relation:
        return valor.get("id") if isinstance(valor, dict) else valor
    if campo.null and valor in ("", "None"):
        return None
    return campo.to_python(valor)


def campos_da_foto(log):
    a = log.valor_antes
    z = log.valor_depois
    return (
        set(a) if isinstance(a, dict) else set()
    ) | (
        set(z) if isinstance(z, dict) else set()
    )


def aconteceu(log, ref):
    return log.criado_em > ref


def retroceder(obj, logs, campos, ref):
    """
    Reverte cadeia de fotos aplicaveis, do estado vivo para a lavra.
    Reconhece apenas campos presentes nos dois lados.
    """
    anterior = copiar_objeto(obj)
    atos = []

    for log in logs:
        if not aconteceu(log, ref):
            continue

        presentes = campos & campos_da_foto(log)
        if not presentes:
            continue

        a, z = log.valor_antes, log.valor_depois

        if (
            log.criado_em > AGORA
            or not isinstance(a, dict)
            or not isinstance(z, dict)
            or not presentes <= a.keys() & z.keys()
        ):
            return INDETERMINADO, []

        try:
            for nome in presentes:
                campo = obj._meta.get_field(nome)
                atributo = campo.attname
                esperado = valor_campo(obj, nome, z[nome])

                if getattr(anterior, atributo) != esperado:
                    return INDETERMINADO, []

                setattr(
                    anterior, atributo,
                    valor_campo(obj, nome, a[nome])
                )
        except (ValueError, TypeError, KeyError):
            return INDETERMINADO, []

        atos.append(log.criado_em)

    return anterior, atos


class Evidencias:
    def __init__(self, mes, gravados, comuns, janelas):
        from django.db.models import Q
        from core.models import LogAuditoria
        from escala.models import CelulaDia, EscalaColaborador
        from ponto.models import Ausencia

        self.mes = mes
        self.gravados = gravados
        self.comuns = comuns
        self.janelas = janelas
        self.lacunas = defaultdict(set)
        self.dias = defaultdict(lambda: defaultdict(set))

        self.refs = {
            cid: gravados[cid].derivado_em
            for cid in comuns
            if gravados[cid].derivado_em
            and gravados[cid].derivado_em <= AGORA
        }

        txt = referencia_txt(mes, gravados)
        self.refs_motor = {
            cid: self.refs.get(cid) or txt.get(cid)
            for cid in comuns
        }

        for cid in comuns:
            if cid not in self.refs:
                self.lacunas[cid].add("sem_derivacao_mensal")
            if self.refs_motor[cid] is None:
                self.lacunas[cid].add("sem_referencia_da_lavra")

        ini = min(a for a, _ in janelas.values())
        fim = max(z for _, z in janelas.values())

        # Bordas efetivamente consumidas pelo banco da competencia.
        # app/ponto/motor_calculo_v2.py:3726-3749
        self.celulas = {
            (c.colaborador_id, c.data): c
            for c in CelulaDia.objects.filter(
                colaborador_id__in=comuns,
                data__range=(ini - 6 * DIA, fim + 6 * DIA),
            )
        }

        geradoras = {
            c.escala_geradora_id for c in self.celulas.values()
            if c.escala_geradora_id
        }

        ecs = list(
            EscalaColaborador.objects.filter(
                Q(colaborador_id__in=comuns) | Q(pk__in=geradoras)
            ).select_related("tipo_escala", "posto")
        )

        self.vinculos = por_pessoa(ecs)
        self.por_ec = {ec.pk: ec for ec in ecs}

        ausencias = list(Ausencia.objects.filter(
            colaborador_id__in=comuns,
            data__range=(ini, fim),
        ))
        self.ausencias = por_pessoa(ausencias)

        desde = min(self.refs.values(), default=AGORA)

        self.logs = defaultdict(list)
        auditoria = LogAuditoria.objects.filter(
            criado_em__gt=desde,
        ).filter(
            Q(modelo="EscalaColaborador", objeto_id__in=self.por_ec)
            | Q(modelo="CelulaDia", objeto_id__in=[
                c.pk for c in self.celulas.values()
            ])
            | Q(modelo="Ausencia", objeto_id__in=[
                a.pk for a in ausencias
            ])
        ).order_by("-criado_em", "-pk")

        for log in auditoria.only(
            "modelo", "objeto_id", "acao",
            "criado_em", "valor_antes", "valor_depois"
        ):
            self.logs[log.modelo, log.objeto_id].append(log)

    def dentro(self, cid, dia):
        return (
            cid in self.janelas
            and self.janelas[cid][0] <= dia <= self.janelas[cid][1]
        )

    def exposicao(self, cid, causa):
        ref = self.refs_motor.get(cid)
        inicio, fim = POUSOS[causa]

        if ref is None:
            self.lacunas[cid].add("efeito_sem_referencia_" + causa)
        elif inicio <= ref <= fim:
            self.lacunas[cid].add("lavra_na_faixa_do_pouso_" + causa)

        return bool(ref and ref < inicio and fim <= AGORA)

    def logs_ec(self, ec):
        return self.logs["EscalaColaborador", ec.pk]

    def dono_estavel(self, cid, dia, ec):
        ref = self.refs[cid]
        cel = self.celulas.get((cid, dia))

        if cel is not None and toca_apos(
            cel, ("gerada_em", "regenerada_em", "editada_em"), ref
        ):
            self.lacunas[cid].add("dono_do_dia_sem_foto_conjunta")
            return False

        relevantes = (
            [ec] if cel is not None and cel.escala_geradora_id
            else self.vinculos[cid]
        )

        for v in relevantes:
            for log in self.logs_ec(v):
                if aconteceu(log, ref) and (
                    log.acao in ("criar", "deletar", "excluir")
                    or ESTRUTURA_VINCULO & campos_da_foto(log)
                ):
                    self.lacunas[cid].add(
                        "vigencia_historica_do_dono_indeterminada"
                    )
                    return False

        return True


def recalcular(mes, universo):
    from ponto.services.fechamento import recalcular_fechamento_mes

    # app/ponto/services/fechamento.py:627-651
    apurado = recalcular_fechamento_mes(
        mes, ANO,
        somente_leitura=True,
        calcular_devido=True,
        retornar_objeto=True,
        propagar_falha=True,
        lavrar_dias_pagos=False,
        agora=AGORA,
    )

    if set(apurado) != universo:
        raise RuntimeError("Universo incompleto")

    return apurado


def apurar_donas(e, universo):
    from ponto import motor_calculo_v2 as m
    from ponto.models import DecisaoHE
    from escala.services.escala_certa import escala_certa_no_dia

    grupos = {causa: set() for causa in DONAS}
    alternativas = {}
    bloqueio_original = m.MotorBase._dia_sem_previsto_fora_da_janela

    def observar_l097(motor, dia, entrada, periodo):
        cid = (
            getattr(motor, "_colab_do_calculo", None)
            or getattr(getattr(motor, "_ec", None), "colaborador_id", None)
        )

        # Mesma exposicao R4.
        # app/ponto/motor_calculo_v2.py:1612-1653
        if (
            e.dentro(cid, dia)
            and entrada is not None
            and periodo.saida is not None
            and entrada < periodo.saida
            and float(periodo.minutos_trabalhados or 0) > 0
            and motor._empresa_da_janela_do_dia(dia) is not None
            and motor._previsto_do_dia(dia) == 0
        ):
            local = m.localizar(entrada)
            folga = bool(getattr(motor, "_folga_do_par", {}).get(local))

            if (
                folga
                and motor.eh_feriado(dia)
                and getattr(motor.escala, "tipo_ciclo", None)
                    not in m.CICLOS_FERIADO_SIMPLES
                and escala_certa_no_dia(
                    cid, dia, getattr(motor, "_escala_certa_cache", None)
                )
        

[truncado em 20000 de 42305 caracteres]

## 18/12 00:58 · sessao f6d70098e92d · PORTA-DO-EXPORT-SEM-BECO · construtor · origem=Code

**c8b concluída.** Os três arquivos foram restaurados integralmente e conferidos byte a byte contra `a6537934b`.

- `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:232`
- `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:118`
- `app/ponto/tests/test_juiz_unico_eventos.py:142`

Somente esses três arquivos apresentam alterações.

**Grep final**

Nenhum teste restante exige `relavrar_colaborador` pela batida (`app/ponto/registro_batida.py:261`).

Referências remanescentes nos testes: [nao verificado]

- `app/ponto/tests/test_juiz_unico_eventos.py:650`
- `app/ponto/tests/test_feriado_l097_c11.py:159,376,379,395`
- `app/ponto/tests/test_feriado_um_juiz_porta.py:995`
- `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:451,453`
- `app/ponto/tests/test_carimbo_acompanha_a_escrita.py:253`
- `app/ponto/tests/test_os6_ordem_trava_he_memoria.py:100`

**RED e mutante:** permanece o mutante c7, que retira o callback da batida (`app/ponto/registro_batida.py:254-262`). Execução dos testes [nao verificado].

**Mensagem proposta para o commit único**, cuja execução fica pendente pela proibição expressa de `git commit` ao construtor. [nao verificado]

```text
PORTA-DO-EXPORT-SEM-BECO c8b: retira os três órfãos do callback da batida

OBRA: PORTA-DO-EXPORT-SEM-BECO
L-111.
LEI-AKITA: origem=app/ponto/registro_batida.py::_fechamento_por_evento, testemunha=três testes restaurados à main a6537934b, RED=x_1_candidata.txt (mutante c7), quem-mais-le=recalcular_por_evento, juizes novos=0, padrao=Single Writer Principle
```

## 18/12 00:56 · sessao 3796a72e8e55 · PORTA-DO-EXPORT-SEM-BECO · construtor · origem=Code

**c8 interrompida conforme solicitado.**

Arquivo restaurado integralmente ao conteúdo de `a6537934b`. O diff confirma exatamente três exclusões. (`app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:85,252-253`, linhas da c7.)

Encontrei outras referências ao callback da batida.

- `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:121` — ainda exige `apos_lavra=relavrar_colaborador`.
- `app/ponto/tests/test_juiz_unico_eventos.py:143` — mantém o dublê no ambiente de testes de `registro_batida`.

O callback foi retirado em `app/ponto/registro_batida.py:261-262`.

Alteração restrita ao arquivo autorizado. Testes [não verificado]. Sem commit, conforme a ordem de parar. [nao verificado]

## 18/12 00:55 · sessao 7a048e9661f0 · - · - · origem=Ronald (tmux)

- Na comp. 10, **um FN tem efeito contrafactual da cauda comprovado, mas carece de referência temporal**. É o único caso sem `derivado_em`, necessariamente fora dos nove candidatos à alteração da régua, porque o leitor R4 pula vínculos sem referência. Dados `x_4_saida_estrat4.txt:3` e `x_2_roteiro_estrat4.py`, funções `ler_vinculos` e `confirmar_motor_mensal`.

- Dois FN têm referência, mas carecem de par de fotos aplicável. Sua interseção com os nove candidatos à régua permanece [nao verificado]. `HistoricoVinculo` guarda textos de/para e vigência, sem snapshots integrais. `app/colaboradores/models.py:548-587`. Existe uma fonte alternativa parcial através de `snapshot_ecs`, exclusivamente para atos com aceite, cuja ocorrência nesses casos é [nao verificado]. `app/colaboradores/services/vinculo.py:106-116`, `:408-424`.

- A régua isolada muda o tratamento da folga. Não explica diretamente os quatro FN com diferença de banco, os dois com saída antecipada ou os dois com abono. `app/ponto/motor_calculo_v2.py:1637-1653`, `:2725-2778`, `:368-382`, `:3620-3625`, `:3710-3749`; `app/ponto/services/dia_pago.py:425-435`. A correspondência desses campos com os quatro FN restantes é [nao verificado].

- Outros atributos causais testáveis incluem mudança efetiva das parciais pagas, contemplando todas as ausências consumidas pelo motor, e mudança de dia previsto na semana limítrofe para banco. `app/ponto/turnos.py:2611-2623`, `:2901-2918`; `app/ponto/services/credito_parcial.py:15-68`; `app/ponto/motor_calculo_v2.py:1283-1306`, `:1356-1372`, `:3710-3749`.

- A impressão histórica da CCT contém quatro insumos identificáveis do motor. A contraprova pode compará-los com os atuais, desde que o vínculo entre o DiaPago e a lavra mensal seja demonstrado. `app/core/regua_cct.py:396-425`; `app/ponto/services/fechamento.py:341-348`, `:1454-1462`. O carimbo `lavrado_em` também pode mudar por backfill de furo e não comprova isoladamente essa vinculação. `app/ponto/services/dia_pago.py:699-712`.

A distribuição do resíduo impede identificar individualmente os quatro colaboradores e provar a inexistência definitiva de fontes alternativas. [nao verificado]

## 18/12 00:54 · sessao cfddea1ef130 · - · - · origem=Ronald (tmux)

A contraprova correta da régua exige transição efetiva do booleano de `escala_certa_no_dia`, no vínculo que responde pelo dia, com fotos posteriores à derivação e efeito mensal demonstrado pela execução do motor. `app/colaboradores/services/vinculo.py:1074-1089`, `app/escala/alimentacao.py:281-298`, `app/escala/services/escala_certa.py:19-51`.

O efeito de `LIMBO` pode ser neutralizado pelas assinaturas A2/A8. A mera troca de classe permanece insuficiente. `app/ponto/services/esmeril_espelho.py:66-76,101-111`.

Outros caminhos causais para investigação dos quatro restantes da 10 são a mudança dos insumos da ata da célula usados no abono e a mudança da jornada proporcional semanal usada pelo banco de horas. `app/ponto/services/cartorio.py:763-797`, `app/ponto/services/dia_pago.py:399-431`, `app/ponto/motor_calculo_v2.py:3717-3749`. A incidência individual é [nao verificado].

A ata anterior não integra a trilha produzida nessa porta. O registro de julgamento guarda veredito, via, protestos e status. `app/ponto/portas/celula.py:1635-1669,1693-1707`. O outbox guarda identidade e carimbos, sem a fotografia histórica da ata. `app/escala/models.py:1987-2009`.

A sonda deve ser autossuficiente, dado que o executor monta somente a cópia do aplicativo e o roteiro escolhido. `bin/sonda_leitura.sh:235-240`. As orientações detalhadas de implementação e as fontes foram enviadas ao agente principal.

## 18/12 00:54 · sessao a74954e1d452 · - · - · origem=Ronald (tmux)

A causa testável é a alteração efetiva de `escala_certa_no_dia`, mediante reversão integral das fotos posteriores à lavra e contraprova mensal pelo motor real.

- Escrita da classe e auditoria: `app/escala/regua_defesa.py:761-767`, `app/colaboradores/services/vinculo.py:1056-1090`.
- Leitura do vínculo dono do dia e teste LIMBO/A2/A8: `app/escala/services/escala_certa.py:19-51`, `app/escala/alimentacao.py:281-298`, `app/ponto/services/esmeril_espelho.py:70-76`.
- Efeito no dinheiro: `app/ponto/motor_calculo_v2.py:1612-1667`, `app/ponto/calculador/regras.py:398-455`, `app/ponto/services/fechamento.py:1195-1223`.
- Histórico da classe anterior à introdução da trilha, em 28/10, fica indeterminado quando necessário. `app/docs/BACKLOG.md:877`.

Pelo menos quatro FN da comp. 10 apresentam alterações de banco de horas que exigem investigar outro insumo. A classe consumida pelo juiz da folga não altera diretamente o banco semanal, composto pelos períodos comuns. A interseção com os nove candidatos é [nao verificado]. `app/ponto/motor_calculo_v2.py:3620-3632`, `:3736-3749`, `x_4_saida_estrat4.txt:3`.

As duas pessoas com abono alterado exigem examinar a ata da célula que alimenta a grade. A trilha ordinária de relavratura guarda o veredito, mas não preserva o par de fotos do conteúdo monetário da ata. `app/ponto/portas/celula.py:1633-1707`, `app/escala/services/leitor_celula.py:515-550`, `app/ponto/services/dia_pago.py:399-440`.

Quantos dos 17 serão recuperados pelo novo predicado, sua incidência individual e FP/FN zero permanecem [nao verificado].

## 18/12 00:36 · sessao 6db8131b2404 · O317 · construtor · origem=Code

## O317 b7 — cura entregue

### Leitura da b6

- `_emitir_pedido_recalculo` ganhou uma leitura interna de `timezone.now()`, excedendo o teto zero da catraca. `app/ponto/portas/celula.py:1542` (b6), `app/ponto/tests/test_cadastro_futuro_c5e.py:597`.
- `baixar_pedido_recalculo` centralizou a escrita financeira, mas ficou fora das quatro operações declaradas. `app/ponto/portas/celula.py:1516` (b6), `app/ponto/tests/test_chokepoint_celula_gate.py:70`.

### Cura

O instante capturado pelo comando agora desce por parâmetro até o emissor. O escritor único da baixa pertence à operação `lavrar_veredito`. A catraca e a allowlist foram preservadas. `app/chamados/management/commands/materializar_passivo_validado.py:87`, `app/ponto/portas/regen_exportada.py:304`, `app/ponto/portas/celula.py:84`, `app/ponto/portas/celula.py:1544`.

### RED-CERTO

| Prova | b6 | b7 |
|---|---|---|
| Catraca (`test_cadastro_futuro_c5e.py:597`) | 59 FAIL | 0 FAIL |
| Chokepoint (`test_chokepoint_celula_gate.py:70`) | 1 FAIL | 0 FAIL |

Os 30 testes de `test_cadastro_futuro_c5e` passaram localmente. O chokepoint foi executado com o censo AST real e a declaração da porta extraída, pois o ambiente carece de Django completo. [nao verificado]

R13 ganhou a verificação do instante injetado. Sua execução integral permanece **[nao verificado]**, reservada ao Code. `app/chamados/tests/test_o317_b1_lavra_unica.py:572`.

### Mutantes

`b7_relogio_interior` reproduziu as 59 falhas.

```diff b7_relogio_interior
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1541,7 +1541,7 @@
         # A entrega da célula continua pendente, inclusive para a competência lavrada.
         if chave == chave_lavrada:
             # Chamadores que fornecem só `hoje` já têm o instante do INSERT no evento.
-            baixar_pedido_recalculo(evento, agora if agora is not None else evento.criado_em)
+            baixar_pedido_recalculo(evento, timezone.now())
 
 
 def _emitir_eventos_das_folgas_reescritas(colaborador_id, dias, *, hoje):
```

`b7_baixa_fora_da_operacao` reproduziu a falha do chokepoint.

```diff b7_baixa_fora_da_operacao
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -81,8 +81,7 @@
     # O-OUTBOX: o save do veredito/ata e o INSERT do evento moram juntos em `salvar_e_emitir` (mesmo atomic)
     # D1 (aval Ronald BUG-CADASTRO-D1-D3 item 1, 12/11): desfazer o julgamento da FUTURA e o avesso da lavra -- mesmos
     # campos, mesmo `salvar_e_emitir`, mesma trilha -- e por isso mora nesta operacao, nao numa quinta.
-    'lavrar_veredito': ('lavrar_veredito', 'salvar_e_emitir', 'emitir_evento_celula', 'desfazer_julgamento_da_futura',
-                        'baixar_pedido_recalculo'),
+    'lavrar_veredito': ('lavrar_veredito', 'salvar_e_emitir', 'emitir_evento_celula', 'desfazer_julgamento_da_futura'),
     'carimbar': ('carimbar', 'carimbar_precedencia', 'carimbar_insumos_em_lote',
                  'gravar_furos'),
     # O10-B (aval LEI-O10-B -> (A), 06/11): a edicao humana do dia e a troca de plantao, que e o par dela
```

Os diffs nomeados dos mutantes da b6 não foram fornecidos. Sua reaplicação permanece **[nao verificado]**. Os sítios alterados estão em `app/ponto/portas/celula.py:1544` e `app/ponto/portas/regen_exportada.py:304`.

### Mensagem para o commit único [nao verificado]

Entregue como texto, conforme a proibição de executar `git commit`. [nao verificado]

```text
O317 b7: injeta o instante da baixa pela borda e declara o escritor da etapa financeira

OBRA: O317
LEI-AKITA: origem=materializar_passivo_validado.py::handle, testemunha=celula.py::baixar_pedido_recalculo, RED=catraca+chokepoint+R13, juizes novos=0, padrao=Clock Injection + Single Writer Principle
```

Certificação integral pendente do Code e do Opus verificador.

## 18/12 00:21 · sessao dbe036986423 · PORTA-DO-EXPORT-SEM-BECO · construtor · origem=Code

**C7 construída na cópia autorizada.**

- B1: retidos por HE passam pelas testemunhas estruturais, inclusive cartão x TXT. `folha/porta_export.py:535`, `relatorios/management/commands/cartao_x_txt_divergentes.py:57`.
- B3: removido o callback da batida. `ponto/registro_batida.py:254`.
- Medição em passada única. `relatorios/management/commands/selo_leitores_no_mesmo_numero.py:252`.
- B8: asserção da docstring restaurada. `folha/tests/test_b1_portao_he_nasce_desligado.py:70`.
- L-111: documentação corrigida. `ponto/services/he_pendente_lavrado.py:14`.

O [r.md](./r.md) contém os seis mutantes nomeados, seus RED esperados, as expectativas antigas retiradas pelo corte e a mensagem do commit com `LEI-AKITA` e `OBRA`.

A sintaxe dos nove arquivos Python e a aplicabilidade dos seis diffs foram conferidas. Suíte, RED executado e morte dos mutantes: **[nao verificado]**, pendentes da certificação pelo Code. [nao verificado]

O commit fica a cargo do fluxo autorizado, conforme a proibição expressa do construtor. [nao verificado]

## 18/12 00:14 · sessao 6ef1b42b20b6 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

### c58 — cura construída

Na `main`, o dia órfão recebe cadastro nominal de zero minutos e aplica o piso pela jornada efetiva. (`ponto/services/fechamento.py:1030`, `ponto/motor_calculo_v2.py:2077`, na main.)

A L-020 determina que a pausa siga o DNA congelado da célula. A cura consulta a geradora histórica pela própria juíza de vínculo. (`docs/LEIS.md:71`, `escala/alimentacao.py:298`.)

O `ValueError` fica reservado à ausência simultânea da geradora e do tipo identificado pelo DNA. (`ponto/motor_calculo_v2.py:2089`.)

### RED-CERTO

- Dois testes próprios passaram com modelos simulados. Na c57 e sob o mutante, ambos reproduziram o `ValueError`. (`ponto/tests/test_intervalo_pre_assinalado.py:295`, `:338`.)
- Aplicabilidade dos 16 mutantes anteriores e suíte Django **[nao verificado]**. [nao verificado]

O [r.md](r.md) contém os quatro casos D1, o mutante `c58_sem_autoridade_da_celula`, o diff de compatibilidade e a mensagem LEI-AKITA para o commit único pelo Code. [nao verificado]

Certificação pendente do Code e do opus **[nao verificado]**.

## 18/12 00:07 · sessao a7b01ad9d05b · PORTA-DO-EXPORT-SEM-BECO · verificador · origem=Code

RESUMO: bloqueia 8 | fila 4 | proximo: corrigir as portas reais e repetir os mutantes individualmente | onde: app/folha/views.py:136

## Bloqueios

**B1. Uma decisão posterior à medição pode liberar quem não passou pelas testemunhas estruturais.** [nao verificado]

A c4 repete a medição quando a relavra altera o universo durante o comando. Entretanto, depois do carimbo, uma decisão de HE libera imediatamente o colaborador. O POST continua aceitando o carimbo anterior, embora aquela pessoa tenha sido excluída das testemunhas estruturais.

O contraexemplo combina dois testes existentes. O primeiro estabelece uma divergência de builder que fecha a porta caso o colaborador entre. O segundo demonstra que uma decisão posterior ao carimbo permite incluí-lo no TXT. `app/folha/porta_export.py:533`, `app/folha/porta_export.py:569`, `app/folha/views.py:136`, `app/folha/export.py:1134`, `app/folha/tests/test_he_retem_so_o_colab.py:168`, `app/folha/tests/test_he_retem_so_o_colab.py:199`.

Reprodução executada dessa combinação [nao verificado].

**B2. Existe uma corrida entre a batida e o POST, mesmo com a cura da c4.**

A batida agenda o recálculo em `on_commit`. A relavra de HE ocorre **depois de sair do contexto que serializa Empresa e Colaborador**. O POST pode adquirir a trava nesse intervalo, ler o retrato anterior e incluir o colaborador cuja batida criou HE pendente. `app/ponto/services/fechamento.py:2185`, `app/ponto/services/fechamento.py:2197`, `app/ponto/services/fechamento.py:2200`, `app/ponto/services/fechamento.py:2216`, `app/folha/views.py:136`.

O teste da c4 executa todos os callbacks antes de gerar o TXT. A concorrência permanece descoberta. A porta de exclusão de batida também continua chamando o recálculo sem fornecer a relavra. `app/folha/tests/test_he_retem_so_o_colab.py:399`, `app/ponto/registro_batida.py:433`.

**B3. O novo callback pode gravar retrato de competência exportada.**

A batida fornece `relavrar_colaborador` sem verificar entrega, cadastro de retenção ou janela ativa. A função chamada também não verifica entrega. Existindo retrato e linha de HE, grava novamente o snapshot. A guarda especial do fechamento alcança setembro de 2026, enquanto o recálculo das demais competências exportadas continua permitido pela L-113. `app/ponto/registro_batida.py:264`, `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:2200`, `app/ponto/services/he_pendente_lavrado.py:285`, `app/ponto/services/he_pendente_lavrado.py:306`.

É uma escrita adicional introduzida pela c4 em competência exportada, contrariando o aval. `app/docs/CORTES.md:690`.

**B4. O comando de regeração pode deixar passar HE quando o retrato está ausente ou desatualizado.**

`regerar_txt_dominio` monta o TXT diretamente pelo juiz, sem exigir a medição que garante o retrato conferido. Retrato ausente produz lista vazia de pendências. O comando pode inclusive registrar o novo TXT com `--aplicar`. `app/folha/management/commands/regerar_txt_dominio.py:90`, `app/folha/management/commands/regerar_txt_dominio.py:123`, `app/folha/export.py:1127`.

Além disso, depois da primeira entrega parcial, o comando de medição deixa de atualizar o retrato de toda a competência, inclusive dos colaboradores que ficaram fora. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:40`.

**B5. A dispensa por matrícula pode atingir outra pessoa da mesma empresa.**

O modelo permite códigos Domínio repetidos. Dois colaboradores com códigos `127` e `000127` compartilham a mesma matrícula normalizada. Se um deles estiver no TXT vigente, o outro pode escapar da retenção de HE pela comparação da c4. `app/colaboradores/models.py:311`, `app/folha/export.py:841`, `app/folha/export.py:1120`.

A ocorrência desses cadastros em produção [nao verificado].

**B6. O Retrato da Folha pode apresentar retenção antiga como atualizada.**

A tela lê `RetratoFolha.linhas` gravadas. Seu indicador de frescor confere somente a última atualização de `FechamentoMensal`. A medição agora altera o snapshot de HE sem atualizar necessariamente o mensal. Assim, o TXT e a prévia podem reclassificar uma pessoa enquanto o retrato continua mostrando o veredito anterior como atualizado. `app/folha/views_retrato.py:194`, `app/folha/retrato_folha.py:1434`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:50`.

O teste dos leitores chama `montar_linhas` diretamente, deixando a leitura do retrato persistido descoberta. `app/folha/tests/test_he_retem_so_o_colab.py:510`.

**B7. O PDF do ranking permanece sem os destinos de HE.**

O HTML recebeu o link exigido. O ramo `pdf=1` continua levando somente `folha_motivo` à coluna Folha, descartando os dias, minutos e destinos publicados pela própria view. `app/relatorios/views.py:1738`, `app/relatorios/views.py:1744`, `app/templates/relatorios/ranking_furos.html:79`.

O teste verifica o HTML do ranking e o PDF dos retidos, deixando o PDF do ranking descoberto. `app/folha/tests/test_he_retem_so_o_colab.py:530`.

**B8. Uma asserção independente foi removida do teste B1.** [nao verificado]

O diff fornecido elimina a exigência de existência da docstring de `conferir`. A substituição da recusa empresarial por retenção individual autoriza mudar as asserções sobre HE. A retirada da asserção sobre documentação permanece sem regra que a autorize. `app/folha/tests/test_b1_portao_he_nasce_desligado.py:64`, `app/folha/porta_export.py:828`, `app/docs/CORTES.md:690`.

A classificação dos oito achados segue o PRINCÍPIO e a exigência expressa de preservar os testes alheios à mudança de regra. `CLAUDE.md:162`. [nao verificado]

## Conferência das perguntas

### 1. Portas de geração

| Porta | Leitura encontrada |
|---|---|
| POST `gerar_txt` | Juiz e montagem pelos mesmos itens. Vulnerável aos B1–B2. `app/folha/views.py:188`, `app/folha/views.py:239`. |
| Prévia do export | Consome o juiz pelo universo dos retidos. `app/folha/views.py:338`, `app/folha/fora_da_folha.py:151`. |
| PDF de validação | Juiz e montador comuns. `app/folha/validacao_pdf.py:65`. |
| `simular_folha` | Juiz e montador comuns. `app/folha/management/commands/simular_folha.py:133`. |
| `regerar_txt_dominio` | Montador comum, com o problema de frescor do B4. `app/folha/management/commands/regerar_txt_dominio.py:90`. |
| TXT parcial de retificação | Montador comum sobre os fechamentos selecionados. `app/chamados/management/commands/materializar_passivo_validado.py:293`. |
| Download histórico | Entrega o conteúdo anteriormente registrado. `app/folha/views.py:576`. |

O montador efetivamente exclui todos os IDs classificados como `fora`. O problema está na validade do veredito que recebe. `app/folha/export.py:828`, `app/folha/export.py:839`.

### 2. Recusas estruturais

As cinco testemunhas continuam na soma, assim como `cartao_x_txt`. Permanecem as recusas por falha de medição, tentativa inválida e divergência. Carimbos antigos que somavam HE exigem nova conferência. `app/folha/porta_export.py:717`, `app/folha/porta_export.py:1248`, `app/folha/porta_export.py:1396`, `app/folha/porta_export.py:1405`.

A cobertura efetiva dessas testemunhas fica comprometida pelo B1.

### 3. Decisão viva e retrato

Os minutos vêm do retrato. O estado vem de `DecisaoHE.objects.vigentes()`. Sim e não liberam. Uma decisão revogada deixa de valer. O limite continua estrito. `app/folha/export.py:1127`, `app/ponto/services/gestao_he.py:90`, `app/folha/porta_export.py:234`.

As corridas identificadas estão nos B1–B2.

### 4. Leitores

| Leitor | Veredito |
|---|---|
| Prévia principal | Consome motivo e destino publicados. `app/folha/views.py:411`. |
| PDF dos retidos | Publica dias, minutos e links. `app/folha/retidos_pdf.py:96`. |
| Retrato | Mapeamento correto na montagem, com defeito de frescor B6. `app/folha/retrato_folha.py:1235`. |
| Lista do fechamento | Consome o juiz e apresenta links. `app/ponto/services/fechamento_lista.py:84`, `app/templates/ponto/_fech_linha.html:27`. |
| Ranking | HTML curado. PDF com B7. `app/templates/relatorios/ranking_furos.html:79`, `app/relatorios/views.py:1744`. |
| Tarefa do dia | `publicacao_do_bloqueio` transporta os dias, dono, minutos e destino do item. `app/chamados/services/tarefa_do_dia.py:1241`. |
| Prévia da proposta | Inclui o retido por HE mesmo com jornada completa. `app/folha/previa.py:117`. |

Nas projeções acima, o cálculo da retenção permanece concentrado em `classificar_export` e no predicado existente. `app/folha/export.py:1134`, `app/folha/portas_retencao.py:81`.

### 5. Cadastro desligado

**O comportamento integral difere da main.**

A classificação anterior é preservada quando o cadastro está desligado. A medição agora exclui desligados da coleta de HE, o comando pode atualizar o retrato mesmo com o cadastro desligado e a batida fornece o callback independentemente dele. `app/folha/export.py:1109`, `app/folha/porta_export.py:541`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:40`, `app/ponto/registro_batida.py:264`.

### 6. Escritas

Com todos retidos, a lista de aprovação fica vazia. A resposta específica antecede a trilha de exportação e `ExportacaoDominio.registrar`. `app/folha/views.py:217`, `app/folha/views.py:244`, `app/folha/views.py:270`, `app/folha/views.py:279`.

A nova escrita em competência exportada está no B3.

### 7. Teste `test_b1_portao_he_nasce_desligado` [nao verificado]

| Caso anterior | Conferência |
|---|---|
| Cadastro nasce desligado e tem descrição | Preservado. `app/folha/tests/test_b1_portao_he_nasce_desligado.py:11`. |
| Desligado soma zero | Coberto pela matriz de geração. `app/folha/tests/test_he_retem_so_o_colab.py:234`. |
| Ligado soma um | Inversão autorizada. A matriz exige zero falha empresarial e retenção individual. `app/docs/CORTES.md:690`, `app/folha/tests/test_he_retem_so_o_colab.py:168`. |
| Dia pequeno libera | Preservado. `app/folha/tests/test_o214_item3_trava_export.py:84`. |
| Decisão `nao` libera | Preservado. `app/folha/tests/test_o214_item3_trava_export.py:76`. |
| Fonte da medição | Preservada. `app/folha/tests/test_b1_portao_he_nasce_desligado.py:34`. |
| Identificação das pontas | Preservada. `app/folha/tests/test_b1_portao_he_nasce_desligado.py:74`. |
| Mensagem empresarial de HE | Inversão autorizada, com cobertura da mensagem individual. `app/folha/tests/test_he_retem_so_o_colab.py:154`. |
| Existência da docstring | Removida, B8. `app/folha/tests/test_b1_portao_he_nasce_desligado.py:64`. |

### 8. Multiempresa, dado pessoal e N+1

- O TXT vigente e o retrato de HE são consultados pela empresa e competência. As decisões são limitadas aos IDs candidatos. `app/folha/export.py:698`, `app/ponto/services/he_pendente_lavrado.py:262`, `app/ponto/services/gestao_he.py:94`.
- Os nomes são exibidos conforme o aval, com escape no HTML. O aviso novo do download informa quantidade de retidos. `app/folha/views.py:247`, `app/folha/views.py:290`.
- A lista de fechamento continua fazendo uma chamada ao juiz por empresa selecionada. A projeção de HE utiliza os itens carregados, sem consulta individual de HE. `app/ponto/services/fechamento_lista.py:81`, `app/folha/portas_retencao.py:96`.

### 9. Dublês e vocabulário

`nome` e `motivo` são inicializados na criação de cada item, antes das saídas antecipadas. O rótulo de HE é constante do módulo real. Os dublês corrigidos reproduzem esse contrato. `app/folha/export.py:876`, `app/folha/export.py:954`.

A c3 acrescenta o motivo coerente com a batida sem par. A c6 passa a cobrar o callback recebido nas duas chamadas. `app/ponto/tests/test_atela_pergunta_sem_par.py:329`, `app/ponto/tests/test_resolver_passa_na_frente.py:476`.

A mudança de oito para nove tipos é autorizada pela inclusão de Hora extra. A igualdade da soma de bloqueados continua exigida. `app/docs/CORTES.md:690`, `app/folha/tests/test_retrato_folha_quadros.py:1085`.

### 10. Os cinco bloqueios do laudo c3

| Bloqueio anterior | Cura na cópia | Teste que morde | Resultado | [nao verificado]
|---|---|---|---|
| B1 — Segunda geração | `app/folha/export.py:1119` | `test_segundo_txt_e_previa_ainda_retem_a_he_da_primeira_geracao`, linha 318 | Cura o caso nominal, sujeita aos atuais B4–B5. |
| B2 — Medição × retrato | `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:260` | `test_medicao_confere_o_builder_de_quem_sai_da_retencao_na_relavra`, linha 328 | Cura durante a medição. Permanece o atual B1. |
| B3 — Batida × POST | `app/ponto/registro_batida.py:264` | `test_relavra_por_evento_entre_medicao_e_post_retem_sem_novo_carimbo`, linha 372 | Cura sequencial. Permanece a corrida do atual B2. |
| B4 — Ranking sem link | `app/templates/relatorios/ranking_furos.html:79` | `test_leitores_publicam_titulo_dono_e_destino_da_gestao`, linha 530 | HTML curado. PDF com atual B7. |
| B5 — Prévia vazia | `app/folha/previa.py:117` | `test_previa_da_proposta_mostra_he_com_jornada_completa`, linha 409 | Cura presente no HTML e CSV. |

Os cinco testes estão em `app/folha/tests/test_he_retem_so_o_colab.py`. Morte individual dos mutantes [nao verificado].

### 11. Chave do registro 10

A normalização é a mesma. O juiz faz `strip()` e `zfill(10)`, o gerador escreve esse código e o parser devolve as posições 2 a 12. `app/folha/export.py:957`, `app/folha/export.py:1125`, `app/folha/export.py:841`, `app/folha/export.py:251`.

- Código vazio sai antes da HE por `sem_codigo_dominio`. `app/folha/export.py:989`.
- Matrícula repetida entre empresas fica isolada pela consulta do TXT vigente da empresa. `app/folha/export.py:698`.
- Repetição ou reutilização dentro da mesma empresa produz o B5.

### 12. Exceção e custo da relavra na batida

Uma exceção comum da relavra é capturada dentro do callback e convertida em warning. Falhas de importação, assinatura ou agendamento também são capturadas. Por esse caminho, a batida permanece gravada. `app/ponto/registro_batida.py:223`, `app/ponto/registro_batida.py:244`, `app/ponto/services/fechamento.py:2205`, `app/ponto/services/fechamento.py:2217`.

O acréscimo de custo inclui trava do snapshot, consulta das decisões, montagem de um espelho completo e atualização da coleção do retrato por competência efetivamente recalculada. `app/ponto/services/he_pendente_lavrado.py:292`, `app/ponto/services/he_pendente_lavrado.py:298`, `app/ponto/services/he_pendente_lavrado.py:82`.

Latência adicional medida e comportamento sob contenção [nao verificado].

### 13. Segunda mudança do retrato

O `RuntimeError` é capturado pelo comando. A tentativa passa a `FALHOU`, com o motivo registrado. Na tela, o usuário recebe a mensagem genérica de falha, com orientação de nova tentativa e suporte se repetir. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:270`, `app/folha/porta_export.py:1091`, `app/folha/porta_export.py:939`.

As duas atualizações do retrato podem ter sido efetivadas, pois cada `continue` sai normalmente do `atomic`. O novo carimbo não é gravado, porque `concluir` não é alcançado. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:262`.

### 14. Dublê da c5

O selo da c5 testa a agregação da saída do comando. A simulação de `atomic` e `_atualizar_retrato_he=False` evita a fronteira de escrita naquele `SimpleTestCase`. `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:111`, `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:134`.

Há cobertura com banco, comando, transação, medição e escritores reais nos testes das linhas 328, 348 e 364. Os fornecedores da apuração são simulados. `app/folha/tests/test_he_retem_so_o_colab.py:106`.

A c5 não constitui bloqueio independente. A falha de cobertura relevante está na liberação posterior ao carimbo, B1.

## Extra c6 — Censo de `recalcular_por_evento`

Encontrei uma definição de produção. Ela aceita `apos_lavra=None`. `app/ponto/services/fechamento.py:2145`.

Chamadores e wrappers de produção:

| Caminho | Local |
|---|---|
| Batida e alteração de batida, `_fechamento_por_evento` | `app/ponto/registro_batida.py:254` |
| Exclusão de batida | `app/ponto/registro_batida.py:433` |
| Decisão de HE | `app/ponto/portas/he.py:250` |
| Revogação da recusa do sistema | `app/ponto/portas/he.py:549` |
| Agenda mensal das células | `app/ponto/portas/celula.py:1387` |
| Lavra de célula | `app/ponto/portas/celula.py:1546` |
| Aceite de folga | `app/chamados/services/validacao.py:635` |
| Validação da pergunta | `app/chamados/services/validacao.py:816` |
| Wrapper do callback mensal | `app/ponto/services/fechamento.py:2214`, `app/ponto/services/efeito_mensal.py:6` |

Dublês e wrappers específicos encontrados:

- `app/ponto/tests/test_resolver_passa_na_frente.py:461` aceita `apos_lavra` e verifica o valor recebido.
- `app/ponto/tests/test_feriado_l097_c11.py:376` aceita `apos_lavra` no cenário específico de revogação.
- `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:80` carrega a função real.
- `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:178` carrega a função real.
- `app/chamados/tests/test_e4b_c4v7_memoria.py:212` carrega a função real.
- `app/ponto/tests/test_f4e_ordem_batida.py:483` utiliza `wraps` da função real.
- `app/ponto/tests/test_resolver_f1a.py:141` utiliza `Mock`, com efeito que aceita argumentos arbitrários na linha 268.

Nenhum incompatível de produção encontrado no censo da cópia. A assinatura nova da c6 está correta. Execução da inteira [nao verificado].

## Fila

1. Medir o custo adicional por batida, inclusive com o cadastro desligado. `app/ponto/services/he_pendente_lavrado.py:298`.
2. Conferir transferência concorrente entre empresas durante a relavra. A busca dos colaboradores desatualizados utiliza IDs sem confirmar novamente a empresa original. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:57`.
3. Conferir o DIFF da medição com cadastro desligado, especialmente a exclusão de colaboradores desligados. `app/folha/porta_export.py:541`.
4. Certificar a inteira, os mutantes individualmente e o PRONTO das três empresas com os 18 dias exigidos pelo aval. `app/docs/CORTES.md:690`. [nao verificado].

O recorte fornecido registra 101 testes verdes e RED combinado de 7 falhas e 24 erros. Esse resultado não individualiza a morte dos mutantes. A comprovação da suíte inteira e da sonda nominal de produção permanece [nao verificado]. [nao verificado]

**Veredito: devolver ao construtor pelos oito bloqueios.** `CLAUDE.md:162`.

_4041 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
