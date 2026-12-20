# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 21:14** · publicado em **19/12/2026 21:15** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 21:14 · sessao 87bfb9d6468e · VINCULO-DE-HOJE-FORA-DO-CENSO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: medir o alcance e perguntar a lei ao Ronald | onde: app/escala/services/furos_diarios.py:76

## 1. O alcance antes e depois

**A escrita na competência entregue sem tranca já existia. O delta altera quais dias serão gravados e apagados dentro desse alcance.** A seleção das janelas e a chamada ao escritor permaneceram iguais. `app/escala/services/furos_diarios.py:67-108`, anexo `x_2_delta.patch:23-56`.

Para empresa com corte 21, cron em 22/08, a competência anterior abrange 21/07 a 20/08. `app/ponto/janelas.py:22-45`.

| Estado da competência anterior | Antes | Depois |
|---|---|---|
| Aberta | Reapura | Reapura |
| Entregue sem tranca | Reapura | Reapura |
| Trancada, com ou sem TXT | Pula | Pula |
| TXT revogado sem tranca | Reapura | Reapura |

Fonte da tabela: `app/escala/services/furos_diarios.py:72-77`, `app/ponto/services/fechamento.py:1844-1851`.

Considerando os cinco dias com ata positiva da fixture, dois do vínculo anterior e três do atual:

| Régua anterior | Régua atual | Antes | Depois |
|---|---|---|---|
| Confiável | Confiável | Grava cinco | Grava cinco |
| Confiável | Suspeita | Apaga cinco | Grava dois, apaga três |
| Suspeita | Confiável | Grava cinco | Apaga dois, grava três |
| Suspeita | Suspeita | Apaga cinco | Apaga cinco |

Fonte: anexo `x_2_delta.patch:23-56`, `app/escala/services/furos_diarios.py:34-57`, `app/escala/tests/test_furos_diarios_vinculo_do_dia.py:83-119`.

Há duas bordas adicionais:

- Sem vínculo ativo, o veto anterior não incidia. Agora um dono histórico suspeito pode vetar seu dia. Anexo `x_2_delta.patch:27-29`, `app/escala/services/furos_diarios.py:36-52`.
- Sem dono do dia, uma ata positiva pode passar pelo veto novo, inclusive quando o vínculo atual é suspeito. `app/escala/alimentacao.py:281-298`, `app/escala/services/furos_diarios.py:50-56`.

Gravar significa `update_or_create`, inclusive renovação de `avaliada_em`. Apagar significa excluir o estoque existente dos dias ausentes da apuração. `app/ponto/portas/celula.py:1890-1904`.

O laudo acerta o contraexemplo de escrita. A distinção importante é que a janela já era alcançável, mas o delta introduz novas possibilidades de criação e exclusão de linhas nela. `app/escala/services/furos_diarios.py:72-108`, anexo `x_2_delta.patch:23-56`.

## 2. FuroDiario é GRAVADO no sentido da PARADA 2?

**No sentido específico de DINHEIRO 2, não.** A lei identifica expressamente o GRAVADO como `FechamentoMensal` e delimita sua proteção pela `GUARDA_COMPETENCIA`. `FuroDiario` é uma projeção persistente de acompanhamento da frota. `CLAUDE.md:189-192`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-39`, `app/escala/models.py:2040-2053`.

### Censo dos leitores de produção

| Leitor | Destino | Fonte |
|---|---|---|
| `apurar` | Recupera colaboradores com furos fora do universo operacional | `app/escala/services/furos_diarios.py:79-92` |
| `ranking` | Agregação por colaborador, posto ou template | `app/escala/services/furos_diarios.py:122-163` |
| `ranking_colabs` | Ranking individual | `app/escala/services/furos_diarios.py:166-243` |
| `universo_empresa` | Classificação do universo, indiretamente | `app/escala/services/furos_diarios.py:246-314` |
| Quem cobrar | Lista, CSV, PDF e último carimbo | `app/relatorios/views.py:1704-1758` |
| Pendências | Cadastro e cobrança de furos | `app/relatorios/views_pend.py:23-31,75-96` |
| Pós-vínculo | Placar antes/depois e trilha | `app/colaboradores/services/pos_vinculo.py:86-102` |
| Auditoria A4 | Contagem de divergências | `app/chamados/management/commands/auditar_invariantes_chamados.py:1410-1430,1452-1536` |
| Deslogados | Candidatos, retrato e pautas de supervisão | `app/ponto/services/deslogados.py:92-194`, `app/ponto/services/pautas_dos_deslogados.py:56-85` |

O censo acrescenta ao laudo dois leitores diretos omitidos, a recuperação do universo do cron e o placar do pós-vínculo. `app/escala/services/furos_diarios.py:88-91`, `app/colaboradores/services/pos_vinculo.py:86-93`.

**Nenhum caminho financeiro direto identificado.**

- Espelho material lê a grade da célula. `app/ponto/services/espelho.py:529-553`.
- Fechamento alimenta o motor com célula e batidas. `app/ponto/services/fechamento.py:961-990`.
- TXT lê fechamento e retenções da célula. `app/folha/export.py:824-855,1096-1101,1493-1499`.
- Holerite é documento publicado. `app/holerite/models.py:103-125`.

A própria cadeia de crons declara que `furo_espelho` sai da célula e independe de `FuroDiario`. `app/config/crons.py:1743-1751`.

O BACKLOG menciona `supra_juiz` e `mapa_divergencia` como consumidores. Seus corpos atuais consultam outras fontes. `app/docs/BACKLOG.md:933`, `app/ponto/management/commands/supra_juiz.py:119-126,149-157`, `app/ponto/management/commands/mapa_divergencia.py:55-114`.

Efeito financeiro efetivo em produção ou decorrente de decisão humana motivada pela cobrança: [nao verificado].

## 3. Lei da competência entregue sem tranca

**Lacuna quanto ao congelamento dessa projeção operacional na entrega.**

| Candidata lida | Por que não resolve a pergunta |
|---|---|
| PARADA 2 — `CLAUDE.md:189-192` | Disciplina atos que exigem aval, com o GRAVADO especificado em DINHEIRO 2. |
| L-092 e L-052 — `app/docs/LEIS.md:127,95` | Disciplinam alteração do fechamento e regeneração da célula. |
| L-113 — `app/docs/LEIS.md:160-161` | Autoriza recálculo fora da guarda. Não define o horizonte de reapuração do indicador. |
| ESPELHO-ONLINE — `.claude/skills/dinheiro-e-exportacao/SKILL.md:25-44` | Disciplina cálculo, folha e entrega do TXT. |
| L-099 — `app/docs/LEIS.md:124` | Exige coerência entre leitores. Não determina quando a projeção histórica vira fotografia. |
| L-121 e L-124 — `app/docs/LEIS.md:144,147` | Disciplinam reconstrução de projeções no pouso e horizonte das regras do cartório. |
| K6 — `app/docs/CORTES.md:481` | Define o que significa entregue, sem determinar o que o cron de furos deve fazer. |
| K9 — `app/docs/CORTES.md:482` | Define a guarda da geração de células, incluindo holerite publicado. |

O BACKLOG registra a independência entre entrega e tranca e mantém os demais sítios da obra como saldo ainda não medido. `app/docs/BACKLOG.md:1595,1953`.

O contrato anterior do cron testa precisamente a transição pela tranca. O teste usa universo vazio e não certifica a escrita diante de TXT vigente. `app/escala/tests/test_apurar_janela_anterior.py:12-26`.

A PARADA 5 permite escolher a cura mais restritiva quando existe bug provado. Aqui falta a definição da regra de negócio que distinguiria uma reapuração legítima de uma alteração indevida do indicador. `.claude/skills/paradas-e-avais/SKILL.md:43-46`, `CLAUDE.md:193-203`.

## 4. Cura, caso a lei determine congelamento

O juiz adequado é **`competencia_entregue` (K6)**. Ele responde pela existência de TXT vigente, incluindo corretamente revogação sem substituta. K9 acrescenta holerite publicado do colaborador, ampliando a fronteira da pergunta. `app/folha/export.py:668-740`.

Se o congelamento valer para toda escrita de `FuroDiario`, o sítio único é `gravar_furos`, que atende cron e pós-vínculo. A competência deve ser obtida pela janela oficial do dia. A proteção precisa alcançar tanto `linhas` quanto `apagar_em`, pois filtrar apenas as linhas permitiria apagar o estoque protegido. `app/ponto/portas/celula.py:1877-1905`, `app/ponto/janelas.py:72-84`.

Nesse desenho, conserva-se a guarda de tranca existente no cron. O pós-vínculo passa pela mesma proteção da porta, mantendo seu teto temporal próprio, que inclui hoje. `app/escala/services/furos_diarios.py:72-77,106-108`, `app/colaboradores/services/pos_vinculo.py:62-63,86-95`.

Se Ronald determinar uma política exclusiva do cron, o sítio será `app/escala/services/furos_diarios.py:76`, acrescentando K6 ao veto da tranca. Nesse caso, o pós-vínculo continuará podendo gravar no trecho entregue. `app/colaboradores/services/pos_vinculo.py:89-93`.

Ambos os desenhos utilizam autoridades existentes e dispensam novo `except`.

## 5. RED e mutantes

Prova proposta, condicionada à lei de congelamento. Fixar 22/08, corte 21, e preparar estoque anterior com uma linha a atualizar, uma a apagar e uma data cuja linha seria criada. Conferir PK, valores e `avaliada_em`. `app/escala/tests/test_furos_diarios_vinculo_do_dia.py:83-119`, `app/ponto/portas/celula.py:1890-1904`.

| RED | Resultado esperado | Mutante que deve morrer |
|---|---|---|
| Entregue sem tranca | Preserva estoque integral | Remover K6 ou exigir entrega **E** tranca |
| Trancada sem TXT | Cron preserva estoque | Substituir tranca por K6 |
| Aberta | Cria, atualiza e apaga | Vetar toda competência anterior |
| TXT revogado sem substituta, sem tranca | Reapura normalmente | Usar existência de qualquer exportação |
| Holerite publicado sem TXT nem tranca | Reapura normalmente | Usar K9 com colaborador | [nao verificado]
| Anterior protegida e corrente aberta | Corrente continua sendo apurada | Vetar ambas as janelas |

Precedentes para as fixtures reais dos estados: `app/folha/tests/test_k6_competencia_entregue.py:43-83`, `app/folha/tests/test_k6_fechada_para_celula.py:74-96`, `app/escala/tests/test_apurar_janela_anterior.py:12-26`.

Se a proteção for comum, acrescentar RED pelo pós-vínculo com trecho dividido entre competências, matando o mutante que protege somente o cron e os mutantes que protegem somente criação ou somente exclusão. `app/colaboradores/services/pos_vinculo.py:86-95`, `app/ponto/portas/celula.py:1892-1904`.

Execução dessas provas propostas: [nao verificado].

## 6. ENTRADA — medida necessária

A medida deve reproduzir, em leitura, o universo do próximo cron por empresa e competência anterior, utilizando os juízes reais de entrega e tranca. Para cada competência entregue sem tranca, contar:

- Colaboradores distintos e dias distintos em que a apuração anterior e a nova divergem.
- Linhas a criar, atualizar, apagar e preservar.
- Estoque que deixaria de ser atualizado se a entrega passasse a bloquear a escrita.

Fontes do universo e das operações: `app/escala/services/furos_diarios.py:67-108`, `app/ponto/portas/celula.py:1890-1904`.

A ENTRADA exige colaboradores e dias medidos. A PARADA exige números e custos das opções para pergunta de lei. `CLAUDE.md:219-221,233-238`.

Quantidades de produção para essa interseção: [nao verificado].

## Decisão final

**PERGUNTA DE LEI AO RONALD.**

O PRINCÍPIO bloqueia alterações em competência exportada e determina que a dúvida bloqueie. A PARADA 2, isoladamente, não demonstra que essa projeção de acompanhamento deva ser congelada. `CLAUDE.md:162-170,189-203`.

A pergunta é se `FuroDiario` deve continuar acompanhando a ata até a tranca ou virar fotografia quando houver TXT vigente.

- Manter a reapuração permite atualizar os indicadores operacionais e seus consumidores. `app/escala/services/furos_diarios.py:68-77`, `app/ponto/services/deslogados.py:92-194`.
- Congelar na entrega preserva o estoque histórico, com o custo de possível divergência posterior entre indicador e ata, além da alteração do contrato do pós-vínculo. `app/escala/services/furos_diarios.py:29-34`, `app/colaboradores/services/pos_vinculo.py:86-95`.

A escolha deve ser submetida com a contagem do item 6, pela PARADA 3. `CLAUDE.md:193-203,219-221`.

## 19/12 21:13 · sessao 1d3c2532c002 · - · - · origem=Ronald (tmux)

**Item 2.** FuroDiario é agregado persistente de acompanhamento por colaborador/dia, com carimbo próprio. Sua finalidade operacional não elimina o fato de ser gravado. A PARADA item 2 exige aval explícito para tocar gravado de competência exportada, mesmo sem movimento financeiro. `app/escala/models.py:2040-2053`, `CLAUDE.md:189-192`.

| Leitor de produção | Finalidade |
|---|---|
| `app/escala/services/furos_diarios.py:79-92` | Inclui colaboradores fora de operação com furos gravados no universo do cron. |
| `app/escala/services/furos_diarios.py:122-163` | Ranking agregado. |
| `app/escala/services/furos_diarios.py:166-243` | Ranking por colaborador. |
| `app/escala/services/furos_diarios.py:246-314` | Consumidor indireto, classificação do universo. |
| `app/relatorios/views.py:1704-1713` | Quem cobrar e data da última apuração. |
| `app/relatorios/views_pend.py:23-31,75-96` | Pendências de cadastro e acompanhamento de furos no espelho. |
| `app/colaboradores/services/pos_vinculo.py:86-102` | Placar antes/depois e trilha. |
| `app/chamados/management/commands/auditar_invariantes_chamados.py:1410-1430,1452-1536` | Auditoria A4, excluindo competências exportadas da acusação. |
| `app/ponto/services/deslogados.py:92-102,105-194` | Candidatos a deslogamento, retrato e pautas de supervisão. `app/ponto/management/commands/lavrar_deslogados.py:66-82`, `app/ponto/services/pautas_dos_deslogados.py:56-85`. |

O relatório de espelho é uma lista de cobrança. A coluna FOLHA recebe diretamente os resultados de `classificar_export`. O espelho material lê a célula, o fechamento alimenta o motor com as atas e batidas, e o TXT usa rubricas do fechamento e retenções da célula. O holerite é documento publicado. `app/relatorios/pendencias.py:169-191`, `app/relatorios/views.py:1714-1738`, `app/ponto/services/espelho.py:529-553`, `app/ponto/services/fechamento.py:961-990`, `app/folha/views.py:198-210`, `app/folha/export.py:824-855,1096-1101,1493-1499`, `app/holerite/models.py:103-125`.

O BACKLOG afirma que FuroDiario alimenta supra_juiz e mapa_divergencia. O código corrente mostra ambos consultando outras fontes. `app/docs/BACKLOG.md:933`, `app/ponto/management/commands/supra_juiz.py:119-126,149-157`, `app/ponto/management/commands/mapa_divergencia.py:55-74,88-114`.

Nenhum caminho financeiro direto identificado. Efeito em produção ou decorrente de ação humana motivada pela cobrança [nao verificado].

## 19/12 21:13 · sessao eee2e4257cb7 · - · - · origem=Ronald (tmux)

**4. Cura, caso autorizada pela lei**

A autoridade adequada é `competencia_entregue` (K6). Ela verifica TXT vigente e não invalidado. K9 acrescenta holerite publicado do próprio colaborador, fronteira distinta estabelecida para a célula. `app/folha/export.py:668-740`, `app/docs/CORTES.md:481-482`.

- Se a regra proteger exclusivamente a janela anterior do cron, acrescentar K6 ao veto existente em `app/escala/services/furos_diarios.py:72-77`, preservando o juiz da tranca. Pós-vínculo continua reapurando o trecho até hoje, inclusive competências entregues. `app/colaboradores/services/pos_vinculo.py:62-63,86-95`.
- Se a regra proteger toda escrita de FuroDiario em entregue, o sítio comum é `gravar_furos`. Recortar tanto as linhas graváveis quanto as faixas de exclusão pela competência do dia, consultando K6 uma vez por tripla. Filtrar somente as linhas causaria exclusões indevidas. Ambos os chamadores passam pela porta. `app/ponto/portas/celula.py:1877-1905`, `app/ponto/janelas.py:72-84`, `app/core/portas.py:108-114`.
- Pós-vínculo recebe o trecho completo, mesmo com dias recusados pela regeneração. `app/colaboradores/services/vinculo.py:350-374`. Também recebe o intervalo integral de um lote de resolução parcialmente bem-sucedido. `app/ponto/views.py:3564-3576`.
- Uma eventual garantia concorrente de imutabilidade precisa observar a serialização existente da entrega e a ordem Empresa antes do colaborador. `app/folha/export.py:599-618`, `app/folha/views.py:155-158`.

**5. RED e mutantes propostos**

Fixar 22/08, corte 21, competência anterior 21/07–20/08. Semear uma linha que seria atualizada, uma que seria apagada e uma data cujo furo seria criado. Comparar PKs, valores, `avaliada_em` e ausência de linhas novas na competência protegida. `app/ponto/janelas.py:22-45`, `app/ponto/portas/celula.py:1890-1905`.

| Caso | Resultado esperado se a proteção for autorizada | Mutante morto |
|---|---|---|
| Entregue sem tranca | Preserva os três casos | Remover K6 ou exigir entrega E tranca |
| Trancada sem TXT | Cron preserva | Substituir tranca por K6 |
| Aberta | Cria, atualiza, apaga | Vetar incondicionalmente |
| Revogada sem substituta e sem tranca | Cria, atualiza, apaga | Usar existência de ED |
| Holerite publicado sem TXT/tranca | Apura | K9 com colaborador | [nao verificado]
| Anterior protegida, corrente aberta | Corrente continua apurada | Vetar ambas as janelas |

Autoridades para os estados: `app/folha/export.py:668-740`, `app/ponto/services/fechamento.py:1844-1851`. Precedentes reais de fixtures judicializadas em `app/folha/tests/test_k6_competencia_entregue.py:43-83`, `app/folha/tests/test_k6_fechada_para_celula.py:62-96`. O teste da transição da janela cron já existe, com universo vazio e sem verificar escrita ou entrega, em `app/escala/tests/test_apurar_janela_anterior.py:12-26`. A porta já tem prova de gravação e exclusão em `app/ponto/tests/test_porta_celula.py:169-179`. Se a guarda for comum, repetir o cenário misto pelo pós-vínculo e pela porta. Execução dessas provas propostas [nao verificado].

Minha leitura favorece **pousa com item na fila**, condicionada à confirmação do censo de leitores pelo outro explorer. DINHEIRO 2 identifica explicitamente o gravado como `FechamentoMensal` da competência guardada. O cron de acompanhamento possui política anterior de tranca, com comportamento expressamente testado. Instituir proteção de FuroDiario por entrega modifica essa política preexistente e, na versão comum, modifica também pós-vínculo. `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-39`, `app/escala/tests/test_apurar_janela_anterior.py:12-26`, `app/colaboradores/services/pos_vinculo.py:86-95`.

## 19/12 21:13 · sessao 44d813921ec0 · - · - · origem=Ronald (tmux)

**PARADA 2:** `FuroDiario` é agregado persistido de acompanhamento da frota (`app/escala/models.py:2040-2053`). O sentido específico de GRAVADO em DINHEIRO 2 é `FechamentoMensal` de competência abrangida pela `GUARDA_COMPETENCIA` (`.claude/skills/dinheiro-e-exportacao/SKILL.md:30-39`, `app/docs/LEIS.md:160-161`).

**Lacuna sobre o comportamento específico do cron.** Candidatas conferidas:

- L-092 e L-052, `app/docs/LEIS.md:127,95`, parcialmente revogadas pela L-113, `:160-161`. Regulam dinheiro e regeneração de células.
- L-121, `app/docs/LEIS.md:144` e `app/docs/CORTES.md:494`, determina reconstrução de projeções no pouso de cura de juiz e remete exportadas à L-092/L-113.
- L-124, `app/docs/LEIS.md:147`, determina horizonte de regra do cartório.
- L-050/L-051, `app/docs/LEIS.md:93-94`, disciplinam perguntas e passivo.
- `app/docs/CORTES.md:481-482` define os juízes K6 e K9. K6 significa TXT vigente, K9 inclui holerite publicado e responde à guarda de geração de células.
- `app/docs/CORTES.md:627,637,653` disciplina materialização e destino de perguntas específicas.
- `app/docs/BACKLOG.md:1595,1707` registra que gerar TXT não tranca, pela lei da fotografia. `:1737` trata revogação sem substituta no K6. `:1953` deixa os demais leitores de vínculo para saldo ainda não medido.
- `app/escala/tests/test_furos_diarios.py:26-43` documenta apuração da competência anterior enquanto a folha não fechou, mas não prepara o caso entregue sem tranca.

A lei autoriza correções em exportadas fora da guarda de dinheiro (`.claude/skills/dinheiro-e-exportacao/SKILL.md:25-44`), porém não estabelece se o indicador de acompanhamento deve permanecer atualizado ou congelar na entrega.

**Decisão sugerida:** pergunta de lei ao Ronald sobre essa fronteira, porque o delta muda concretamente as linhas possíveis no escritor e o PRINCÍPIO determina bloquear dúvida sobre alteração em competência exportada (`CLAUDE.md:162-170`). Duas opções são congelar o indicador na entrega ou mantê-lo atualizado até tranca, com custos distintos de divergência da ata e alteração dos indicadores.

A medida anterior à decisão deve contar colaboradores/dias e criações, atualizações e remoções diferenciais em competências entregues vigentes, sem tranca, usando as autoridades reais. Quantidades de produção [nao verificado]. O rito exige números, candidatas e custo de duas opções (`CLAUDE.md:193-203,219-221,233-238`).

## 19/12 21:12 · sessao c1be64c71034 · BO-ROTULO-FILA-DO-VERIF-C6 · construtor · origem=Code

RESUMO: verde 0 | proximo: Code validar os dois testes e os mutantes M7/M8 | onde: app/folha/tests/test_os6_botao_do_dia_c6.py:325, app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:175

## Decisões cumpridas

- **D1.** Função real importada e incluída no ambiente AST. Asserções anteriores preservadas e acrescentada a comparação de `status_display` com a fonte. `app/folha/tests/test_os6_botao_do_dia_c6.py:303,319,323-325`.
- **D2.** Lookbehind negativo para `turno `, preservando `(?i)`, os seis estados e a asserção entre tags. `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:174-175`.
- **D3.** O diff contém exclusivamente os dois testes autorizados. Censo abaixo. [nao verificado]

## Censo D3

Outros executores de trechos AST de `app/api/views.py` com ambientes montados pelos testes:

| Arquivo:linha | Trecho |
|---|---|
| `app/api/tests/test_dia_batida_c1.py:30-39,73-83` | `api_bater_ponto` |
| `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:15-21` | Espelho e justificativas |
| `app/chamados/tests/test_ordem_historico_resolver.py:43` | `api_disputa_perguntas` |
| `app/ponto/tests/test_resolver_passa_na_frente.py:221-224` | Perguntas e resposta de disputa |
| `app/colaboradores/tests/test_ui_painel_mostra_o_app.py:160-165` | `api_me` |
| `app/ponto/tests/test_dedup_retratada_c1.py:141-171` | Deduplicação de batida |
| `app/ponto/tests/test_dedup_retratada_c2.py:130-175` | Registro e resposta de batida |

Consumidores indiretos do executor de deduplicação:

- `app/ponto/tests/test_dedup_retratada_c3.py:64,84`
- `app/ponto/tests/test_dedup_retratada_c4.py:42,63,94`
- `app/ponto/tests/test_dia_batida_leitores_c4.py:65,93`
- `app/chamados/tests/test_cef_c2_sem_banco.py:65,86`
- `app/chamados/tests/test_cef_c3_sem_banco.py:65,96-99`

A busca não localizou executores AST com ambiente fixo para PDF ou alerta SLA. Os testes localizados usam as respectivas portas em `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:67,129`.

## Prova

`python3 -m py_compile` concluiu com código 0 para ambos os arquivos, com cache temporário na pasta auxiliar autorizada. `git diff --check` também passou. Ambos os patches de mutantes passaram em `git apply --check --recount --unidiff-zero`. [nao verificado]

Execução dos testes, confirmação dos REDs e morte dos mutantes [nao verificado]. Certificação pendente pelo Code e opus verificador. [nao verificado]

## Diff entregue

```text
diff --git a/app/chamados/tests/test_rotulo_do_estado_nos_leitores.py b/app/chamados/tests/test_rotulo_do_estado_nos_leitores.py
--- a/app/chamados/tests/test_rotulo_do_estado_nos_leitores.py
+++ b/app/chamados/tests/test_rotulo_do_estado_nos_leitores.py
@@ -172,4 +172,4 @@
         espera = verbos.rotulo_para_pessoa('em_analise', aguarda_resposta_do_titular=True)[0]
         self.assertIn(f'<em>{espera}</em>', secao)
         self.assertNotRegex(secao, r'(?i)>(Aberto|Em análise|Resolvido|Fechado|Cancelado|Superado)<')
-        self.assertNotRegex(secao, r'(?i)"(Aberto|Em análise|Resolvido|Fechado|Cancelado|Superado)"')
+        self.assertNotRegex(secao, r'(?i)(?<!turno )"(Aberto|Em análise|Resolvido|Fechado|Cancelado|Superado)"')
diff --git a/app/folha/tests/test_os6_botao_do_dia_c6.py b/app/folha/tests/test_os6_botao_do_dia_c6.py
--- a/app/folha/tests/test_os6_botao_do_dia_c6.py
+++ b/app/folha/tests/test_os6_botao_do_dia_c6.py
@@ -300,6 +300,7 @@
 
     def test_API_preserva_disputa_id_nulo_quando_a_eleita_e_externa(self):
         import ast
+        from chamados.services.verbos import rotulo_para_pessoa
 
         arquivo = 'api/views.py'
         arvore = ast.parse(fonte_real(arquivo))
@@ -315,11 +316,13 @@
                 ambiente = dict(colab=COLAB, chamados=[chamado], disputa_por_chamado={41: eleita},
                                 perguntas_por_chamado={}, _proj_por_chamado={}, _anexo_por_chamado={},
                                 perguntas_do_fio={}, ENCERRADOS=('fechado',), resultado_chamados=[],
+                                rotulo_para_pessoa=rotulo_para_pessoa,
                                 _assunto_publico=lambda c: 'Fixture', pode_solicitar_correcao=lambda d, p: d is not None)
                 exec(codigo, ambiente)
                 resultado, = ambiente['resultado_chamados']
                 self.assertEqual(esperado, resultado['disputa_id'])
                 self.assertEqual(esperado is not None, resultado['pode_solicitar_correcao'])
+                self.assertEqual(resultado['status_display'], rotulo_para_pessoa('aberto')[0])
 
 
 class PainelAusenciaTest(TestCase):
```

## Mutantes

### M7 — retorno ao código cru

```diff
diff --git a/app/api/views.py b/app/api/views.py
--- a/app/api/views.py
+++ b/app/api/views.py
@@ -1116 +1116 @@
-            'status_display': rotulo_para_pessoa(c.status_local)[0],
+            'status_display': c.status_local,
```

Teste que deve matar M7: `test_API_preserva_disputa_id_nulo_quando_a_eleita_e_externa`. O RED esperado é a divergência entre `aberto` e `Com o DP`, em ambos os subtestes. `app/folha/tests/test_os6_botao_do_dia_c6.py:325`, `app/chamados/services/verbos.py:114-115`. [nao verificado]

### M8 — estado antigo entre aspas na seção 10

```diff
diff --git a/app/templates/core/manual.html b/app/templates/core/manual.html
--- a/app/templates/core/manual.html
+++ b/app/templates/core/manual.html
@@ -200 +200,2 @@
     <h2 id="s10">10. Chamados</h2>
+    <p>O estado inicial do chamado é "Aberto".</p>
```

Teste que deve matar M8: `test_RED_manual_ensina_espera_registro_e_movimentos_da_fonte`. O RED esperado é a última `assertNotRegex` encontrar `"Aberto"` fora da exceção `turno `. `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:175`. [nao verificado]

## 19/12 21:12 · sessao 89c08b744086 · ROTULO-APLICADA-SEM-BATIDA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: corrigir a afirmacao de ausencia de batida e conferir o motivo no modal | onde: app/chamados/services/desenlace.py:71

## Achados

**B1 — BLOQUEIA — O resumo pode negar uma batida que existe.**

A ausência de testemunha no ramo retornado virou afirmação de ausência de batida no espelho. `app/chamados/services/explicador.py:124-128`, `app/chamados/services/desenlace.py:70-72`.

Contraexemplo pelo produtor real:

- O colaborador confirma a primeira entrada. O materializador grava a batida E e registra a pergunta que lhe deu origem. `app/chamados/services/materializacao.py:1795-1859`.
- O gestor calibra a âncora enquanto a disputa permanece aberta por outro motivo. O signal chama `remover_motivo`. `app/escala/signals.py:157-180`.
- A pergunta anteriormente materializada recebe `motivo_retratado`, preservando seu carimbo. A operação altera a pergunta e sua trilha, sem retratar a batida correspondente. `app/chamados/models.py:2541-2568`, `app/chamados/models.py:3974-3982`.
- O juiz passa a devolver `via_identidade_ou_sem_dia` antes de consultar o slot. O explicador produz `prova_batida=False` e o resumo afirma «sem batida desta resposta». `app/chamados/juizes.py:776-789`, `app/chamados/services/desenlace.py:70-91`.

A classificação dos ramos está correta quanto à **prova disponível**. A frase precisa respeitar essa limitação. Ocorrência desse contraexemplo no banco atual [nao verificado].

**B2 — BLOQUEIA — A tela promete um motivo que oculta.**

O novo resumo termina em «motivo por pergunta abaixo». O template exclui precisamente os itens com `estado='resolvida'`, que incluem as perguntas encerradas por outra via. `app/chamados/services/desenlace.py:71`, `app/templates/chamados/partials/modal_fio.html:480-487`.

Contraexemplo: a própria pergunta absolvida pela célula do teste novo produz um item resolvido com motivo correto. O teste termina no dicionário do desenlace. No modal, esse motivo fica oculto. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:97-105`, `app/chamados/services/explicador.py:125-128`.

O caminho real do modal consome esse resultado. `app/chamados/views.py:924`, `app/chamados/views.py:962`, `app/chamados/services/fio.py:572-573`, `app/chamados/services/fio.py:663-664`.

**F1 — FILA — Zero itens ainda afirma gravação.**

`explicacao={'pode_fechar': True, 'itens': []}` produz «Tudo validado e gravado.». A disputa vazia é condição expressamente reconhecida pelo C7 e pelo vigia. `app/chamados/services/desenlace.py:67-93`, `app/chamados/models.py:2137-2152`, `app/chamados/services/vigia_fio.py:742-748`.

Defeito anterior à volta. Existência de disputa vazia atualmente exibida na Central [nao verificado].

**F2 — FILA — Escolha legítima perde sua distinção semântica.**

Uma confirmação de presença, com resposta «Confirma», normalmente resolve sem plantar ponto. A nova frase a contabiliza como encerrada por outra via. A ausência de batida é verdadeira, mas a resolução ocorreu pela via normal prevista para aquela pergunta. `app/chamados/catalogo/perguntas.py:88-96`, `app/chamados/services/materializacao.py:1866-1885`, `app/chamados/juizes.py:803-806`.

O teste de consultas cristaliza essa apresentação. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:171-185`.

**F3 — FILA — Falta mordida específica para `lampada_espelho`.**

Os testes novos comprovam `slot` e `slot_vinculada`. Nenhum deles exige `prova_batida=True` para o ramo `lampada_espelho`. Retirar somente esse ramo da constante preservaria os cenários novos apresentados. `app/chamados/juizes.py:752`, `app/chamados/juizes.py:826-842`, `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:87-185`. Sobrevivência desse mutante na suíte inteira [nao verificado].

## 1. Censo dos ramos verdadeiros

| Ramo | Testemunha retornada | Prova de batida viva |
|---|---|---|
| `slot` | PK de batida do colaborador, no tipo e na janela esperados | Sim. `app/chamados/juizes.py:241-253`, `:887-890` |
| `slot_vinculada` | PK de batida vinculada à pergunta, viva e na janela | Sim. `app/chamados/juizes.py:256-287`, `:816-821` |
| `lampada_espelho` | PK ou conjunto de PKs vinculados às luzes dos marcos | Sim. `app/chamados/juizes.py:826-842` |
| `escolha_carimbo` | Carimbo | Não exigida. `app/chamados/juizes.py:803-806` |
| `via_identidade_ou_sem_dia` | Via | Indeterminada. `app/chamados/juizes.py:789` |
| `via_fora_da_janela` | Via | Indeterminada. `app/chamados/juizes.py:791` |
| `via_lei_sem_acusacao_ou_indisponivel` | Via | Indeterminada. `app/chamados/juizes.py:792-802` |
| `destino_encerrado` | PK do chamado | Indeterminada. `app/chamados/juizes.py:865-871` |
| `turno_saida` | Turno fechado | Há completude do turno, sem identificação de batida da resposta. `app/chamados/juizes.py:437-460`, `:893-894` |
| `retratacao_com_trilha` | PK do ato de auditoria | Indeterminada. `app/chamados/juizes.py:294-306`, `:744-748` |

Os dez ramos foram contemplados, inclusive a retratação alcançada indiretamente por quatro retornos. `RAMOS_COM_BATIDA` contém exatamente os três ramos que entregam identidade de batida viva. `app/chamados/juizes.py:752,812,872,891,895`.

O ramo `slot` admite reaproveitamento de uma batida existente, inclusive sem vínculo de origem com a pergunta. Esse comportamento está expressamente coberto pelo teste positivo. `app/chamados/juizes.py:241-253`, `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:87-94`.

## 2. Censo dos leitores

| Leitor | Consumo |
|---|---|
| Explicador | Consulta `ESTADOS_DE_RECUSA`. `app/chamados/services/explicador.py:132-136` |
| Desenlace | Consulta `gravou`, `prova_batida` e estado do item. `app/chamados/services/desenlace.py:67-92` |
| Fio | Encaminha a testemunha, aplica a guarda de validação e entrega a explicação ao desenlace. `app/chamados/services/fio.py:362-387,572-573,599,663-664` |
| Materializador | Consulta os estados da testemunha para paridade e espera. `app/chamados/services/materializacao.py:360-378,837-838` |
| Calendário | Compara com `aplicavel` e `ja_satisfeita`. `app/colaboradores/services/calendario.py:126-132` |
| Template | Imprime a frase, seleciona badges pelo estado e filtra itens resolvidos. `app/templates/chamados/partials/modal_fio.html:118-121,237-281,477-487` |

O censo estático dos consumidores acima confirma ausência de comparação com o antigo literal `aplicada`. Os homônimos encontrados pertencem a outras operações. `app/core/intake_conversa.py:18`, `app/core/views_ia.py:892`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:191,263,275`.

Nos caminhos examinados, o explicador é acionado pelo modal administrativo mediante `com_explicacao=True`. Leitores diretos da frase ou do item em JS, API, e-mail e app externo [nao verificado]. `app/chamados/services/fio.py:557-572`.

## 3. Matriz do que a tela diz

Considerando chamado vivo, explicação presente, C7 favorável e ausência da precedência de filhos vivos. `app/chamados/services/desenlace.py:48-63`.

| Combinação | Resultado |
|---|---|
| Tudo com prova | Tudo validado e gravado. `:92-93` |
| Uma com prova, outra sem | Tudo resolvido com 1 batida no espelho e 1 encerrada por outra via. `:87-91` |
| Somente outra via | Tudo resolvido, com a contagem por outra via e a afirmação de ausência de batida. `:70-72,87-91` |
| Recusa | Contagem de encerradas pela recusa da porta. `:73-84` |
| Validada sem gravar | Contagem de validadas e não gravadas. `:73-84` |
| Recusa ou validada sem gravar mais outra via | Acrescenta a contagem por outra via, sem duplicar recusas. `:68-85` |
| Sem itens | Tudo validado e gravado. `:67-93` |
| Escolha carimbada | Entra na contagem por outra via. `:70-91` |

Referências da tabela em `app/chamados/services/desenlace.py`.

Há ainda uma divergência de apresentação quando uma pergunta sem carimbo sai da fila pela tranca. C7 permite fechar, o explicador pode devolver `sem_resposta`, e o desenlace a inclui na contagem das outras vias. O modal pode simultaneamente mostrar «Aguardando o COLABORADOR responder». `app/chamados/tests/test_c7_red_minimos.py:362-368`, `app/chamados/models.py:3714-3722`, `app/chamados/services/explicador.py:102-105`, `app/templates/chamados/partials/modal_fio.html:480-483`. Integra o problema de apresentação de B2.

## 4. Escolha e confirmação

A testemunha `carimbada` continua restrita à pergunta de hora respondida, ressalvadas as precedências de desligamento e recusa. Uma escolha ordinária retorna `None` nessa testemunha. `app/chamados/services/materializacao.py:958-976`.

Para escolha, a frase deveria transmitir a conclusão regular da resposta, conforme F2. O escritor resolve esse tipo deliberadamente sem criar batida. `app/chamados/services/materializacao.py:1866-1885`.

## 5. Custo

| Medição | Antes | Depois |
|---|---:|---:|
| Carregamento da disputa na fixture | 3 consultas | 3 |
| Pergunta data/hora com prova pelo slot | 2 consultas | 2 |
| Escolha carimbada na mesma fixture | 0 consultas adicionais | 0 |
| Total | 5, por inspeção estática | 5, conforme teste do controle | [nao verificado]

`app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:171-185`, `app/chamados/services/explicador.py:169-188`, `x_4_placar.txt:1`.

O booleano anterior já executava o juiz detalhado. A volta aproveita seu retorno na mesma chamada. Acréscimo estático de consultas por pergunta igual a zero. `app/chamados/juizes.py:738-741`, `app/chamados/services/explicador.py:122-124`.

A testemunha conserva o custo do atalho do carimbo. `app/chamados/services/materializacao.py:969-976`. Medição executada na base e em todos os demais ramos [nao verificado].

## 6. RED, mutantes e testes alterados [nao verificado]

O placar fornecido registra controle verde, 15 falhas no RED e morte dos quatro mutantes. `x_4_placar.txt:1-6`. [nao verificado]

| Mutante | Mordida correspondente ao defeito |
|---|---|
| M1, 6 falhas | Célula absolvida indevidamente conta como prova. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:97-105` |
| M2, 7 falhas | Desaparece a contagem por outra via, inclusive no item legado. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:107-114`, `app/chamados/tests/test_desenlace.py:40-45` |
| M3, 2 falhas | Recusa ou validada sem gravar entra duas vezes na contagem. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:138-159` |
| M4, 6 falhas | Testemunha volta a afirmar `aplicada` com mero carimbo. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:187-191` |

O RED também tem mordidas correspondentes às mudanças. Os testes positivos exigem o novo campo, os negativos exigem as novas frases, e os testes migrados exigem o novo estado. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:87-191`, `app/chamados/tests/test_estado_aplicacao.py:72-78`.

Os nomes das falhas coincidem com os mecanismos esperados. A asserção exata que falhou em cada execução [nao verificado], pois o placar não contém tracebacks.

**Testes alterados:** os dois testes de ordem continuam conferindo a gravação real do par e a idempotência. O teste do passivo continua exigindo ausência de escrita indevida. `app/chamados/tests/test_bug_par_projetado.py:108-116,1150-1173,1212-1220`. O dublê positivo foi atualizado e ganhou a contraparte do item legado sem prova. `app/chamados/tests/test_bug_par_projetado.py:310-313`, `app/chamados/tests/test_desenlace.py:40-45`.

Não identifiquei enfraquecimento dessas asserções. A cobertura transitiva dos dublês antigos [nao verificado].

## 7. Classes de reprovação

| Classe | Resultado |
|---|---|
| Segundo juiz | Não identificado. O explicador consome o juiz existente. `app/chamados/services/explicador.py:98,122-124` |
| Derivação paralela | Não identificada na volta. `app/chamados/juizes.py:752`, `app/chamados/services/explicador.py:124` |
| Import circular | A importação nova é local à função. `app/chamados/services/explicador.py:96-98` |
| Consulta adicional por pergunta | Zero por inspeção estática. `app/chamados/juizes.py:738-741`, `app/chamados/services/explicador.py:122-124` |
| Selo sem mordida | Quatro mutantes mortos. Cobertura específica faltante conforme F3. `x_4_placar.txt:3-6` |
| Órfão | O novo campo tem produtor e leitor. `app/chamados/services/explicador.py:126`, `app/chamados/services/desenlace.py:70` |
| Rótulo que mente para o outro lado | B1 e B2. `app/chamados/services/desenlace.py:70-91` |

A volta registra 20.954 testes verdes e zero ocorrências na catraca e no Ruff. `x_5_volta.txt:1`. A inspeção do diff fornecido não identifica mudanças nos escritores de batida ou nos mecanismos de exportação. `x_7_delta.patch`. [nao verificado]

Os dois bloqueios são de apresentação demonstráveis pelo código. A incidência atual em produção e os efeitos financeiros [nao verificado].

## 19/12 21:10 · sessao b77ccc638abd · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: vermelho 1 | proximo: levar a prova real do R18 para a medicao de MUNDO existente | onde: bin/tests/test_registro_job.sh:606

## 1. O R18 já executa dentro de um bwrap?

**Sim.** A cadeia da volta relatada é:

- `volta_intermediaria.sh` → `suite.sh --volta`. `bin/volta_intermediaria.sh:102`
- `suite.sh` → `vizinhos_da_volta.py` → `suite_impacto.executar(host=True)`. `bin/suite.sh:314`, `bin/vizinhos_da_volta.py:33`
- `executar()` → `volta_intermediaria.sh --somente-host` → `_roda_host()` → `suite_impacto_host.sh`. `bin/suite_impacto.py:300-306`, `bin/volta_intermediaria.sh:38-59`
- `isolamento()` → `selos_host()` → `timeout` → `bash test_registro_job.sh`. `bin/suite_impacto_host.sh:452-458`, `bin/suite_impacto_host.sh:35-67`
- R18 → `test_suite_impacto_host_mundo.sh --prova-git-montagem` → `_git_na_montagem()` → segundo bwrap real. `bin/tests/test_registro_job.sh:606-615`, `bin/tests/test_suite_impacto_host_mundo.sh:189-194`, `bin/tests/test_suite_impacto_host_mundo.sh:132`

O bwrap externo usa:

```text
--die-with-parent --unshare-net --unshare-pid
--ro-bind / / --proc /proc --dev /dev
--tmpfs /tmp --tmpfs /run
--chdir "$copia" --setenv TMPDIR /tmp
--unsetenv VOLTA_PORQUE --unsetenv SUITE_IMPACTO_VOLTA
```

Acrescenta as montagens da candidata, do Git, das worktrees registradas e do MUNDO somente leitura. `bin/suite_impacto_host.sh:208-239`, `bin/suite_impacto_host.sh:321-393`, `bin/suite_impacto_host.sh:450`

## 2. A ausência de `registro_job.py` também reprovaria?

**Pela lógica do código, não.**

- **Esperado pelo R18:** copiar a porta sem instalar o escritor ao seu lado. A fixture simula a indisponibilidade do escritor usando a porta atual. `bin/tests/test_registro_job.sh:607-614`
- **Esperado pela porta:** a abertura falha, emite o aviso, esvazia `_JOB_ID` e prossegue. `bin/suite_impacto_host.sh:16-33`
- **Esperado pela prova:** as verificações do registro são condicionadas a `tem_registro == 1`. O resultado final exige montagem verde e um selo aprovado. `bin/tests/test_suite_impacto_host_mundo.sh:113-116`, `bin/tests/test_suite_impacto_host_mundo.sh:141-164`
- **Defeito observado:** a tentativa de criar o namespace interno falha e impede o cumprimento dessa última asserção. `bin/tests/test_suite_impacto_host_mundo.sh:132`, `bin/tests/test_suite_impacto_host_mundo.sh:164`

O resultado avulso do R18, com criação de namespaces disponível, é [nao verificado].

## 3. Outros selos que exercitam bwrap

| Selo | Tratamento |
|---|---|
| `test_suite_impacto_host_mundo.sh` | Abre bwrap real avulso. Na bateria, consome `SELOS_MUNDO_DIR` e julga saída, rc e SHA-256 da prova realizada previamente no host. `bin/tests/test_suite_impacto_host_mundo.sh:570-575`, `bin/tests/test_suite_impacto_host_mundo.sh:166-185` |
| `test_suite_impacto.sh` | Chama o teste Python, que instala um dublê de bwrap no PATH. `bin/tests/test_suite_impacto.sh:4`, `bin/tests/test_suite_impacto.py:92-104` |
| `test_registro_job.sh` | R7 simula bwrap indisponível. R11, R12 e R17 utilizam as fixtures com dublê. R18 escapa desse padrão e chama o real. `bin/tests/test_registro_job.sh:248-254`, `bin/tests/test_registro_job.sh:377-386`, `bin/tests/test_registro_job.sh:420-447`, `bin/tests/test_registro_job.sh:587-615` |

O próprio `test_suite_impacto_host_mundo.sh` também usa um dublê para seus testes de contrato. `DENTRO_BWRAP=1` é uma marca desse dublê. O executor real entrega `SELOS_MUNDO_DIR`. `bin/tests/test_suite_impacto_host_mundo.sh:250-264`, `bin/suite_impacto_host.sh:450`

## 4. A classe do defeito

A classe é **prova que depende de recurso do host e tenta medi-lo novamente dentro do isolamento**. Já existe tratamento para essa classe em seis selos. `bin/suite_impacto_host.sh:394-450`

- `test_ensaio_fora_do_postgres_de_prod.sh:39-42`
- `test_publicacao_sem_nome.sh:38-45`
- `test_cpuset_de_teste.sh:52-68`
- `test_inventario_pessoal_no_commit.sh:38-54`
- `test_prepush_testa_o_commit.sh:84-106`
- `test_suite_impacto_host_mundo.sh:570-575`

O caminho equivalente de `test_suite_impacto_host_mundo.sh` já está adaptado. R18 contorna esse despacho ao chamar diretamente `--prova-git-montagem`. `bin/tests/test_registro_job.sh:612-614`, `bin/tests/test_suite_impacto_host_mundo.sh:189-194`

Outros casos efetivamente verdes avulsos e vermelhos na bateria são [nao verificado]. O anexo registra R1–R17 verdes.

## 5. Cura na origem

**Reaproveitar a medição de montagem que já existe.**

- Em `bin/tests/test_suite_impacto_host_mundo.sh:189-194`, incluir na prova realizada no host a variante sem escritor, em fixture descartável própria, fazendo o rc da medição depender também dela.
- Em `bin/tests/test_registro_job.sh:606-615`, fazer R18 consumir, quando presente `SELOS_MUNDO_DIR`, a evidência dessa variante, com validação de rc, saída e hash pela lógica de `_julgar_git_montagem()`. Avulso, continua executando a prova real. `bin/tests/test_suite_impacto_host_mundo.sh:166-185`
- O transporte existente já entrega `git_montagem.rc`, `git_montagem.out` e `git_montagem.sha256` somente leitura. O sítio de medição é `bin/suite_impacto_host.sh:443-450`.

É indispensável que a evidência identifique a execução sem escritor. O resultado verde atual pode corresponder exclusivamente à variante com registro. `bin/tests/test_suite_impacto_host_mundo.sh:113-164`

**Prova da correção:**

- Avulso: `bash bin/tests/test_registro_job.sh R18`. `bin/tests/test_registro_job.sh:617-620`
- Dentro do bwrap: bateria normal por `bin/suite_impacto_host.sh <copia>`. `bin/suite_impacto_host.sh:452-458`
- Os casos `git_ok`, `git_falhou` e `_leitor_git` existentes devem também cobrar a evidência da variante sem escritor. `bin/tests/test_suite_impacto_host_mundo.sh:566-567`, `bin/tests/test_suite_impacto_host_mundo.sh:591-624`

A medição usa o helper da árvore do executor. A disponibilidade da versão corrigida nesse executor é [nao verificado]. `bin/suite_impacto_host.sh:446-447`

Se a correção ficar restrita à forma do R18, cabe reutilizar o dublê de `portas_verdes()` para provar que a ausência do escritor preserva o veredito do selo. Perde-se a prova de integração com namespaces reais, worktrees registradas e montagens somente leitura especificamente nessa variante. `bin/tests/test_registro_job.sh:355-386`, `bin/tests/test_suite_impacto_host_mundo.sh:61-110`

## 6. Pétrea

| Arquivo | Pétrea pelo texto da cópia |
|---|---|
| `bin/tests/test_registro_job.sh` | Não |
| `bin/tests/test_suite_impacto_host_mundo.sh` | Não |
| `bin/suite_impacto_host.sh` | Não |

A lista fechada e sua expressão de reconhecimento foram conferidas contra esses arquivos. Nenhum deles satisfaz o juiz pelo conteúdo atual. `bin/codex_pergunta.sh:345-358`

O juiz considera também o conteúdo da base, inclusive de arquivos apagados. A classificação pela base é [nao verificado]. `bin/codex_pergunta.sh:406-410`

## 19/12 21:07 · sessao ebe31490cae8 · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code provar RED, mutantes e suite | onde: app/ponto/services/ausencia.py:1667

## Decisoes

- **D1.** Savepoint implantado abrangendo as leituras de Pauta e User e a chamada de `escrever`. O `except` permanece fora, preservando o registro da falha e o retorno booleano. `app/ponto/services/ausencia.py:1663-1704`.
- **D2.** Nenhum outro caso diretamente destrutivo identificado nos tres escritores examinados. `criar_ausencia` possui atomic proprio, e a invalidacao do fechamento possui savepoints. `app/ponto/services/ausencia.py:499-516,1641-1659,1707-1773`; `app/ponto/services/fechamento.py:2054-2056`.
  - Risco preexistente no julgamento de Ausencia pelos signals, cujo `engolir` pode operar sem savepoint proprio. `app/ponto/signals.py:102-113,179-188`.
  - Falha da trilha na rejeicao provoca rollback deliberado. `app/ponto/services/ausencia.py:1761-1769`.
- **D3.** A alteracao de producao esta restrita a `_pauta_de_ferias_recusada`. `app/ponto/services/ausencia.py:1663-1704`.

## RED

Os tres testes usam a classe `TransactionTestCase` existente, com Postgres e relogio congelado. O cenario parte de um agendamento com duas linhas ausentes do espelho e um atestado no segundo dia. `app/ponto/tests/test_abono_a4_portas.py:356-364,534-546`.

| Teste | Prova esperada | [nao verificado]
|---|---|
| R1, linha 589 | Erro real no SELECT da Pauta. Preserva o dia aceito. |
| R2, linha 592 | Erro real no SELECT do autor. Preserva o dia aceito. |
| R3, linha 595 | Controle sem erro. Preserva o dia aceito e cria uma Pauta. |

A injecao executa `SELECT 1 / 0` no Postgres, verifica uma ocorrencia e exige SQLSTATE `22012` na excecao entregue ao `registrar_engolido` real. `app/ponto/tests/test_abono_a4_portas.py:550-578`.

A testemunha verifica o agendamento persistido, a linha aprovada do dia livre, a preservacao do atestado e a quantidade de Pautas. `app/ponto/tests/test_abono_a4_portas.py:580-587`.

## Mutantes

### M1 — Remove o savepoint

R1 e R2 devem morrer pela perda da ausencia aceita, pois o erro de banco contamina a transacao do espelho. `app/ponto/tests/test_abono_a4_portas.py:582` [nao verificado].

```diff
diff --git a/app/ponto/services/ausencia.py b/app/ponto/services/ausencia.py
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -1663,41 +1663,39 @@
 def _pauta_de_ferias_recusada(agendamento, recusadas):
     """A1-ferias: o veto recusou dia de ferias -> UMA Pauta ao DP. -> bool (True = escreveu)."""
     try:
-        # O savepoint isola a falha da Pauta dos dias de ferias ja aceitos pelo espelho.
-        with transaction.atomic():
-            from django.contrib.auth.models import User
-
-            from pautas.models import Pauta
-            from pautas.services import escrever
-            colab = agendamento.periodo_aquisitivo.colaborador
-            marcador = '[A1-FERIAS/AG#%s]' % agendamento.pk
-            ja = Pauta.objects.filter(
-                ancora_tipo='colab', ancora_id=str(colab.pk),
-                destinatario_departamento='dp', texto__startswith=marcador,
-                feito_em__isnull=True, cancelado_em__isnull=True)
-            if ja.exists():
-                return False
-            autor = User.objects.filter(is_superuser=True, is_active=True).order_by('pk').first()
-            if autor is None:
-                from core.observ import registrar_engolido
-                registrar_engolido('ferias.a1', 'pauta_sem_autor',
-                                   RuntimeError('nenhum superuser ativo para assinar '
-                                                'a Pauta do A1-ferias'))
-                return False
-            dias = ', '.join(d.strftime('%d/%m/%Y') for d, _m in recusadas[:5])
-            if len(recusadas) > 5:
-                dias += ' (+%d)' % (len(recusadas) - 5)
-            escrever(autor_user=autor, destinatario_departamento='dp',
-                     ancora_tipo='colab', ancora_id=str(colab.pk),
-                     texto=('%s Ferias de %s (%s a %s): %d dia(s) NAO lancado(s) como '
-                            'ferias porque o dia ja tem outro fato -- %s. %s O sistema '
-                            'nao grava por cima: decidir qual fato vale e do DP.'
-                            % (marcador, colab.nome,
-                               agendamento.data_inicio.strftime('%d/%m/%Y'),
-                               agendamento.data_fim.strftime('%d/%m/%Y'),
-                               len(recusadas), dias, recusadas[0][1])),
-                     remetente_informado='ti')
-            return True
+        from django.contrib.auth.models import User
+
+        from pautas.models import Pauta
+        from pautas.services import escrever
+        colab = agendamento.periodo_aquisitivo.colaborador
+        marcador = '[A1-FERIAS/AG#%s]' % agendamento.pk
+        ja = Pauta.objects.filter(
+            ancora_tipo='colab', ancora_id=str(colab.pk),
+            destinatario_departamento='dp', texto__startswith=marcador,
+            feito_em__isnull=True, cancelado_em__isnull=True)
+        if ja.exists():
+            return False
+        autor = User.objects.filter(is_superuser=True, is_active=True).order_by('pk').first()
+        if autor is None:
+            from core.observ import registrar_engolido
+            registrar_engolido('ferias.a1', 'pauta_sem_autor',
+                               RuntimeError('nenhum superuser ativo para assinar '
+                                            'a Pauta do A1-ferias'))
+            return False
+        dias = ', '.join(d.strftime('%d/%m/%Y') for d, _m in recusadas[:5])
+        if len(recusadas) > 5:
+            dias += ' (+%d)' % (len(recusadas) - 5)
+        escrever(autor_user=autor, destinatario_departamento='dp',
+                 ancora_tipo='colab', ancora_id=str(colab.pk),
+                 texto=('%s Ferias de %s (%s a %s): %d dia(s) NAO lancado(s) como '
+                        'ferias porque o dia ja tem outro fato -- %s. %s O sistema '
+                        'nao grava por cima: decidir qual fato vale e do DP.'
+                        % (marcador, colab.nome,
+                           agendamento.data_inicio.strftime('%d/%m/%Y'),
+                           agendamento.data_fim.strftime('%d/%m/%Y'),
+                           len(recusadas), dias, recusadas[0][1])),
+                 remetente_informado='ti')
+        return True
     except Exception as _e:
         from core.observ import registrar_engolido
         registrar_engolido('ferias.a1', 'pauta_ferias_recusada_falhou', _e)
```

### M2 — Engole a excecao dentro do savepoint

R1 e R2 devem morrer na saida do savepoint abortado, propagando erro pelo `ag.save()`. `app/ponto/tests/test_abono_a4_portas.py:567` [nao verificado].

```diff
diff --git a/app/ponto/services/ausencia.py b/app/ponto/services/ausencia.py
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -1662,9 +1662,8 @@
 
 def _pauta_de_ferias_recusada(agendamento, recusadas):
     """A1-ferias: o veto recusou dia de ferias -> UMA Pauta ao DP. -> bool (True = escreveu)."""
-    try:
-        # O savepoint isola a falha da Pauta dos dias de ferias ja aceitos pelo espelho.
-        with transaction.atomic():
+    with transaction.atomic():
+        try:
             from django.contrib.auth.models import User
 
             from pautas.models import Pauta
@@ -1698,10 +1697,10 @@
                                len(recusadas), dias, recusadas[0][1])),
                      remetente_informado='ti')
             return True
-    except Exception as _e:
-        from core.observ import registrar_engolido
-        registrar_engolido('ferias.a1', 'pauta_ferias_recusada_falhou', _e)
-        return False
+        except Exception as _e:
+            from core.observ import registrar_engolido
+            registrar_engolido('ferias.a1', 'pauta_ferias_recusada_falhou', _e)
+            return False
 
 
 @transaction.atomic
```

### M3 — Deixa a leitura de User fora do savepoint

R2 deve morrer pela perda da ausencia aceita. R1 deve continuar passando, pois sua leitura ainda esta protegida. `app/ponto/tests/test_abono_a4_portas.py:582,589-593` [nao verificado].

```diff
diff --git a/app/ponto/services/ausencia.py b/app/ponto/services/ausencia.py
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -1677,27 +1677,27 @@
                 feito_em__isnull=True, cancelado_em__isnull=True)
             if ja.exists():
                 return False
-            autor = User.objects.filter(is_superuser=True, is_active=True).order_by('pk').first()
-            if autor is None:
-                from core.observ import registrar_engolido
-                registrar_engolido('ferias.a1', 'pauta_sem_autor',
-                                   RuntimeError('nenhum superuser ativo para assinar '
-                                                'a Pauta do A1-ferias'))
-                return False
-            dias = ', '.join(d.strftime('%d/%m/%Y') for d, _m in recusadas[:5])
-            if len(recusadas) > 5:
-                dias += ' (+%d)' % (len(recusadas) - 5)
-            escrever(autor_user=autor, destinatario_departamento='dp',
-                     ancora_tipo='colab', ancora_id=str(colab.pk),
-                     texto=('%s Ferias de %s (%s a %s): %d dia(s) NAO lancado(s) como '
-                            'ferias porque o dia ja tem outro fato -- %s. %s O sistema '
-                            'nao grava por cima: decidir qual fato vale e do DP.'
-                            % (marcador, colab.nome,
-                               agendamento.data_inicio.strftime('%d/%m/%Y'),
-                               agendamento.data_fim.strftime('%d/%m/%Y'),
-                               len(recusadas), dias, recusadas[0][1])),
-                     remetente_informado='ti')
-            return True
+        autor = User.objects.filter(is_superuser=True, is_active=True).order_by('pk').first()
+        if autor is None:
+            from core.observ import registrar_engolido
+            registrar_engolido('ferias.a1', 'pauta_sem_autor',
+                               RuntimeError('nenhum superuser ativo para assinar '
+                                            'a Pauta do A1-ferias'))
+            return False
+        dias = ', '.join(d.strftime('%d/%m/%Y') for d, _m in recusadas[:5])
+        if len(recusadas) > 5:
+            dias += ' (+%d)' % (len(recusadas) - 5)
+        escrever(autor_user=autor, destinatario_departamento='dp',
+                 ancora_tipo='colab', ancora_id=str(colab.pk),
+                 texto=('%s Ferias de %s (%s a %s): %d dia(s) NAO lancado(s) como '
+                        'ferias porque o dia ja tem outro fato -- %s. %s O sistema '
+                        'nao grava por cima: decidir qual fato vale e do DP.'
+                        % (marcador, colab.nome,
+                           agendamento.data_inicio.strftime('%d/%m/%Y'),
+                           agendamento.data_fim.strftime('%d/%m/%Y'),
+                           len(recusadas), dias, recusadas[0][1])),
+                 remetente_informado='ti')
+        return True
     except Exception as _e:
         from core.observ import registrar_engolido
         registrar_engolido('ferias.a1', 'pauta_ferias_recusada_falhou', _e)
```

## Verificacao

- Sintaxe Python dos dois arquivos e dos tres mutantes conferida por AST.
- Os tres diffs passaram em `patch --dry-run`.
- R3 e o controle solicitado e deve passar tambem nos mutantes. `app/ponto/tests/test_abono_a4_portas.py:595-596` [nao verificado].
- Suite, motivo efetivo dos RED, morte dos mutantes e comparacao historica com a base anterior a a9 [nao verificado]. Certificacao reservada ao Code e ao opus verificador. [nao verificado]

## 19/12 21:01 · sessao 4ff9ed04ea65 · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 7 | proximo: tratar as pendencias e medir o contador no acervo | onde: bin/placar_code.sh:261

## 1. Autoridade de cada dia

Os três leitores passaram a consultar `vinculos_dos_dias`, que alimenta e chama a juíza registrada em `core/juizes.py:1339`. A geradora da célula prevalece dentro de sua vigência. Geradora fora da vigência devolve `None`. Na ausência de geradora, decide a vigência declarada. `app/escala/alimentacao.py:281-298`, `:362-370`.

Na fixture dos testes novos, a troca ocorre em 22/10/2026. `app/escala/tests/test_leituras_vinculo_do_dia.py:21-29`, `:54-72`.

| Dia | Geradora da célula | Dono |
|---|---|---|
| 19/10 | Sem célula | Anterior |
| 20/10 | Anterior | Anterior |
| 21/10 | Sem célula | Anterior |
| 22/10 | Atual | Atual |
| 23/10 | Sem geração na fixture | Atual |
| 24/10 | Sem célula | Atual |
| 25/10 | Atual | Atual |

Fonte da tabela: `app/escala/tests/test_leituras_vinculo_do_dia.py:61-80`, `app/escala/alimentacao.py:281-298`.

**Modal.** Resultado deduzido do código anterior em x_7 e da fixture atual:

| Dia | Antes | Depois |
|---|---|---|
| Segunda | Folga | 07:00–15:00 |
| Terça | 07:00–15:00 | 07:00–15:00 |
| Quarta | 10:00–18:00 | 07:00–15:00 |
| Quinta | 10:00–18:00 | 10:00–18:00 |
| Sexta | AgendaDia 12:15–13:45 | AgendaDia 12:15–13:45 |
| Sábado e domingo | 10:00–18:00 | 10:00–18:00 |

A célula congelada já protegia a resposta de terça. Os dias sem célula expõem o erro anterior. `app/escala/models.py:1234-1243`, `:1264-1280`, `app/colaboradores/views.py:2382-2399`, `app/escala/tests/test_leituras_vinculo_do_dia.py:93-104`.

No segundo teste, o vínculo anterior termina em 20/10. Quarta, 21/10, fica sem dono e passa de 10:00–18:00 para **sem escala**. Segunda conserva dono, mas passa a responder **sem âncora**, após a alteração para 12x36. `app/escala/tests/test_leituras_vinculo_do_dia.py:106-111`, `app/templates/colaboradores/partials/agenda_modal.html:127-142`.

**Impacto.** Encurtando a vigência anterior até segunda, terça conserva uma geradora que já não cobre o dia e quarta permanece sem dono.

- Antes da cura: furos em 20, 21, 22, 24 e 25/10.
- Depois da cura: furos em 19, 22, 24 e 25/10.
- Previsão posterior à troca: 21, 22, 24 e 25/10.

`app/escala/tests/test_leituras_vinculo_do_dia.py:113-120`, `app/escala/services/impacto_troca.py:42-56`, `app/escala/models.py:1241-1243`.

**Contador.** Na fixture da contradição, a versão anterior acusava 12, 13 e 20/10 contra o template atual. A nova acusa somente 14/10, conforme o template da geradora daquele dia. Encerrar também o vínculo atual mantém a contradição de 14/10 visível. `app/escala/tests/test_leituras_vinculo_do_dia.py:61`, `:122-130`, `app/escala/management/commands/celulas_contra_o_template.py:33-48`, x_7.

No caso órfão de 20/10, a contradição anterior passa para `celulas_sem_dono=1`, com `celulas_contra_o_template=0`. `app/escala/tests/test_leituras_vinculo_do_dia.py:132-138`.

Ocorrências individuais dessas classes em produção [nao verificado].

## 2. Impacto, veredito, aviso e histórico

A contagem corrigida entra em `julgar_vinculo`, alcança o aviso do modo direto e a observação do histórico. Também chega à prévia de confirmação pelo chat. A contagem é informativa, sem decisão de veto baseada no número de furos. `app/colaboradores/services/vinculo.py:167-177`, `:380-386`, `app/colaboradores/views.py:478`, `:505`, `app/core/views_ia.py:965-980`.

No exemplo do teste, a frase muda de **5 furos antes -> 4 depois** para **4 furos antes -> 4 depois**. `app/escala/tests/test_leituras_vinculo_do_dia.py:113-120`, `app/escala/services/impacto_troca.py:54`.

**FILA 1 — Âncora herdada pode divergir da escrita. Defeito herdado.**

Contraexemplo: vínculo anterior 12x36 iniciado em 19/10, âncora 19/10. Vínculo ativo do mesmo template iniciado em 22/10, âncora 22/10. Reativar o anterior sem informar âncora é uma atualização admitida pela porta. O impacto herda 22/10, mas o executor preserva 19/10 no objeto reaproveitado. A previsão conta 20, 22 e 24, enquanto a fase reaproveitada prevê 19, 21, 23 e 25. `app/escala/services/impacto_troca.py:37-40`, `app/colaboradores/services/vinculo.py:129-132`, `:148-159`, `:289-313`, `app/escala/utils.py:2273-2280`.

Ocorrência em produção [nao verificado].

**FILA 2 — Derivação paralela do 24x48. Defeito herdado.**

`_previsto_do_template` usa módulo 2 tanto para 12x36 quanto para 24x48. O vínculo usa módulo 3 no 24x48. Com âncora em 19/10 e ausência de batidas, a previsão posterior aponta 19, 21, 23 e 25, enquanto a fase do vínculo aponta 19, 22 e 25. `app/escala/services/propositor.py:103`, `:218-221`, `app/escala/models.py:1439-1445`.

Ocorrência em produção [nao verificado].

**FILA 3 — A frase pode desaparecer do aviso ou do histórico. Defeito herdado.**

- No modo `aceite`, o toast utiliza uma mensagem fixa, descartando `acao_msg`. `app/colaboradores/views.py:478-484`.
- Um `confirm_txt` de 400 caracteres ocupa toda a observação. A frase do impacto é concatenada depois dele e cortada na gravação. `app/colaboradores/services/vinculo.py:175`, `:381-382`, `app/colaboradores/services/historico_vinculo.py:17`.

Ocorrências em produção [nao verificado].

## 3. Contador e consumidores

O universo passa a incluir todas as células `gerada` com `trabalha=True`, inclusive de colaboradores sem vínculo ativo. O filtro opcional `--desde` permanece. `app/escala/management/commands/celulas_contra_o_template.py:26-48`, `:68-76`.

O consumidor operacional é `bin/placar_code.sh`. Ele espera zero contradições e zero folgas com marcos, ambos fora do TOTAL do Code. `app/config/crons.py:1250-1257`, `bin/placar_code.sh:256-265`.

**FILA 4 — O novo contador de órfãs fica invisível no placar.**

Contraexemplo já construído pelo teste: `celulas_contra_o_template=0` e `celulas_sem_dono=1`. O placar publica somente as contradições e as folgas com marcos. A irregularidade transferida para a nova linha desaparece da observação operacional. `app/escala/tests/test_leituras_vinculo_do_dia.py:132-138`, `bin/placar_code.sh:261-265`.

A existência de órfãs reais no acervo [nao verificado].

**FILA 5 — Custo do universo ampliado.**

O contador materializa a lista de células de trabalho e depois o carregador busca novamente todas as células dos colaboradores entre a menor e a maior data, incluindo folgas e células editadas. Também materializa os pares, os vínculos candidatos e o mapa dos donos. `app/escala/management/commands/celulas_contra_o_template.py:33-37`, `app/escala/alimentacao.py:75-80`, `:150-162`, `:362-370`.

Contraexemplo: um colaborador com duas células de trabalho separadas por centenas de células de outras origens faz o carregador trazer toda a janela intermediária para responder por dois pares.

A chamada do placar utiliza o acervo inteiro, sem `--desde` e sem timeout explícito. O selo de queries mede quantidade de consultas, enquanto o volume de linhas pode crescer nessas mesmas consultas. `bin/placar_code.sh:261`, `app/escala/tests/test_leituras_vinculo_do_dia.py:140-164`.

Tempo, memória e eventual estouro de limite em produção [nao verificado].

## 4. Tupla e modal

A tupla ganhou um sexto elemento, `dono`. O partial foi atualizado para desempacotar os seis elementos. Os testes existentes acessam a posição zero e o comprimento da lista de dias. `app/colaboradores/views.py:2399`, `app/templates/colaboradores/partials/agenda_modal.html:87`, `app/colaboradores/tests/test_agenda_modal.py:62-80`.

O JavaScript abre e fecha pelo identificador `agenda-modal`, navega pela URL e reinsere os scripts. Os botões de editar, enviar para aceite e fechar conservam suas chamadas. `app/templates/colaboradores/vincular.html:175-197`, `app/templates/colaboradores/partials/agenda_modal.html:146-174`, `:188-219`, `:244-274`.

O cabeçalho recebe o rótulo e a indicação do modo da escala ativa. O texto literal `Escala:` desaparece, sem dependência identificada nos consumidores examinados. `app/templates/colaboradores/partials/agenda_modal.html:25-34`, `:158-175`, `app/colaboradores/tests/test_agenda_modal.py:50-80`, x_7.

Execução em navegador [nao verificado].

## 5. RED, mutantes e selos

A fixture congela o relógio, gera pela porta real e afirma geradora, origem e trabalho de cada célula produzida. O encerramento artificial por `update` permite construir os dias sem célula e a órfã. `app/escala/tests/test_leituras_vinculo_do_dia.py:35-80`.

| Teste novo | Porta exercitada | Mordida esperada | [nao verificado]
|---|---|---|
| `:93` | Rota do modal | M1 perde o horário anterior |
| `:106` | Rota do modal | M1 perde o rótulo sem escala |
| `:113` | Serviço real de impacto | M2 troca a lista de furos |
| `:122` | Função real do contador | M3 acusa dias coerentes e perde 14/10 |
| `:132` | Comando de management | M3 perde a conta própria da órfã |
| `:166` | Impacto e carregador real instrumentado | M2 deixa de realizar a carga em lote |
| `:169` | Contador e carregador real instrumentado | M3 deixa de realizar a carga em lote |

Referências da tabela: `app/escala/tests/test_leituras_vinculo_do_dia.py:82-170`.

O placar fornecido confirma os nomes esperados:

- Controle: 54 testes verdes. `x_4_placar.txt:1`. [nao verificado]
- RED: sete testes novos e dois estruturais falham. `x_4_placar.txt:2`. [nao verificado]
- M1: dois testes do modal falham. `x_4_placar.txt:3`. [nao verificado]
- M2: dois testes do impacto falham. `x_4_placar.txt:4`. [nao verificado]
- M3: três testes do contador e dois estruturais falham. `x_4_placar.txt:5`. [nao verificado]

As falhas estruturais de M3 são coerentes com o retorno de `ativa=True` a um sítio CURADO e a retirada da chamada à juíza. `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:44`, `:349-371`.

O motivo exato de cada traceback [nao verificado]. O placar traz somente os nomes das falhas.

**FILA 6 — Falta testemunha de sobreposição e da mensagem completa após troca de vínculo na mesma janela.**

Contraexemplo para o selo: dois vínculos cobrem 20/10, mas a célula declara o anterior. Uma implementação que escolhesse o ativo na sobreposição poderia passar pelos sete testes novos, pois as vigências construídas são disjuntas ou têm lacuna. `app/escala/tests/test_leituras_vinculo_do_dia.py:54-72`, `:107`, `:116`, `:133`.

A implementação entregue respeita a autoridade da geradora. O teste existente do histórico e aviso exerce a porta completa, mas utiliza somente um vínculo anterior. `app/escala/alimentacao.py:281-298`, `app/colaboradores/tests/test_troca_escala_porta.py:36-38`, `:63-75`.

A volta apresentada informa 20.951 testes, zero vermelhos, zero fora da catraca e ruff zero. `x_5_volta.txt:1`. [nao verificado]

## 6. Classes de reprovação e dinheiro

**FILA 7 — Relógio lido em momentos diferentes. Defeito herdado.**

`julgar_vinculo` lê a data para o piso, o impacto lê novamente e o executor possui outra leitura. Contraexemplo: uma solicitação atravessa a meia-noite entre o julgamento do piso e o cálculo dos furos, fazendo a janela ganhar um dia. `app/colaboradores/services/vinculo.py:99`, `:171`, `:224`, `app/escala/services/impacto_troca.py:30-35`.

Ocorrência em produção [nao verificado].

| Classe | Veredito |
|---|---|
| Segundo juiz do vínculo do dia | Nenhum novo. Os três leitores delegam à autoridade registrada. `app/escala/alimentacao.py:362-370` |
| Derivação paralela | Herdada na previsão do 24x48, FILA 2. `app/escala/services/propositor.py:218-221` |
| Relógio fora da borda | FILA 7. `app/colaboradores/services/vinculo.py:99`, `:171`, `:224` |
| Selo sem mordida | Mutantes pedidos morreram. Lacuna adicional na FILA 6. `x_4_placar.txt:3-5` |
| Órfão | Tratado pelo comando, com publicação pendente na FILA 4. `app/escala/management/commands/celulas_contra_o_template.py:40-44`, `:82` |
| Campo com dois significados | `escala_ativa` representa o cadastro corrente e `dono` representa o dia. `app/colaboradores/views.py:2364-2366`, `:2386-2399` |

**Dinheiro e competência exportada.** A troca continua executando a regeneração e reconciliação pelas portas existentes. O impacto alimenta a frase do aviso e do histórico. A guarda da regeneração continua barrando dias de competências protegidas antes da escrita da célula. Nenhuma alteração desse caminho aparece em x_7. `app/colaboradores/services/vinculo.py:355-386`, `app/ponto/portas/celula.py:248-251`, `:336-346`.

Movimento monetário ou alteração efetiva de competência exportada em produção [nao verificado].

**Conclusão.** As três correções centrais atendem ao brief por inspeção do código e pelos resultados fornecidos em `x_4_placar.txt:1-5`. Nenhum bloqueio novo foi demonstrado. As sete pendências acima ficam em FILA.

Verificação realizada somente por leitura. Validação independente do hash Git e reexecução das provas [nao verificado].

## 19/12 20:59 · sessao 3c67df12e9b6 · ABONO-LE-O-CATALOGO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: isolar as leituras da Pauta em savepoint e repetir o RED | onde: app/ponto/services/ausencia.py:1663

## 1. Bloqueios anteriores

- **Ordem das travas: curada na origem.** As três portas reutilizam `_travar_donos` antes da primeira escrita de ausência. `app/ponto/services/ausencia.py:1623,1717,1746`.
- **Semente incompatível: curada.** A migration 0082, o catálogo e a recomposição dos testes passam os dois tipos para DESCONTA parcial. `app/ponto/migrations/0082_semente_desconta_parcial.py:14`, `app/ponto/catalogo/ausencias.py:90-91`, `app/ponto/tests/semente_tipos_ausencia.py:11-16`.

## 2. Ordem das travas

| Chamador | Ordem encontrada |
|---|---|
| Save | Agendamento, entrega, colaborador, ausência, fechamento. `app/ferias/models.py:444-449`, `app/ponto/services/ausencia.py:1623-1657` |
| Delete | Entrega, colaborador, ausência, fechamento, exclusão do agendamento. `app/ferias/models.py:451-454`, `app/ponto/services/ausencia.py:1717-1723` |
| Remarcação | Agendamento, período, entrega, colaborador, ausência, fechamento. `app/ferias/services.py:724,742-748` |
| Cancelamento admin | Agendamento, período, entrega, colaborador, ausência, fechamento. `app/ferias/services.py:696-706` |
| Cancelamento DP | Agendamento, período, entrega, colaborador, ausência, fechamento. `app/ferias/services.py:669-674` |

O ciclo específico de x_8 fica interrompido. Os serviços de férias já chegam com agendamento ou período travado. Outro ciclo introduzido pelo delta, envolvendo esses serviços e o lançamento comum, [nao verificado].

A ressalva de `_travar_donos` permanece. Se já houver colaborador travado, a aquisição da entrega pode ser omitida. `app/ponto/services/ausencia.py:120-125`.

## 3. Fronteira transacional

A recusa de negócio por dia continua isolada pelo `atomic` de `criar_ausencia`. O `IntegrityError` da constraint conhecida também sai do savepoint antes de virar `AusenciaInvalida`. A escrita da Pauta possui seu próprio `atomic`. `app/ponto/services/ausencia.py:499-514,731-750,1650-1651`, `app/pautas/services.py:175-176`.

### BLOQUEIA 1 — Erro engolido na leitura da Pauta pode desfazer os dias aceitos

Contraexemplo pela porta `AgendamentoFerias.save()`, em autocommit:

1. Um dia livre é materializado e outro é recusado.
2. O `SELECT` de `ja.exists()` da Pauta sofre erro de banco que aborta a transação.
3. A exceção é engolida dentro de `_pauta_de_ferias_recusada`.
4. O novo `atomic` do espelho pode desfazer os dias aceitos, enquanto o agendamento já foi gravado e o chamador ignora o retorno.

`app/ferias/models.py:444-449`, `app/ponto/services/ausencia.py:1586,1643-1651,1658-1660,1676-1702`.

Na base, pelo save em autocommit, cada dia aceito já havia sido confirmado antes dessa consulta. Para os chamadores que já possuíam transação externa, o risco de envenenamento da transação era anterior. `x_7_delta.patch`, bloco de `espelhar_ferias`; `app/ferias/services.py:526,574,668,691,723,772,968`.

O próprio projeto documenta esse mecanismo de rollback silencioso e sua correção por savepoint em `app/ponto/services/fechamento.py:2046-2056`. A reprodução dinâmica no espelho está [nao verificado].

## 4. Retorno sem trava

A equivalência em execução sequencial está preservada. O espelho compara os mesmos conjuntos de dias que governavam criação e exclusão. Havendo escrita, ocorre releitura depois dos donos. `app/ponto/services/ausencia.py:1612-1657,1714-1720,1743-1750`.

### FILA 1 — Retorno antecipado de apagar pode mudar o resultado concorrente

Contraexemplo na chamada avulsa. A consulta encontra zero linhas. Um vínculo concorrente é gravado pelo backfill imediatamente depois. A porta nova retorna zero. A base ainda executava `qs.delete()`, que poderia alcançar essa linha.

`app/ponto/services/ausencia.py:1714-1720,1931-1955`, `x_7_delta.patch`, bloco de `apagar_ausencias_de_ferias`.

Os chamadores de alteração da janela já protegem o agendamento contra esse backfill. Regressão efetiva por chamador operacional [nao verificado]. `app/ferias/services.py:646-650,724,742`.

## 5. Migration e leitores

A 0082 restringe corretamente código, efeito e parcialidade. Altera exclusivamente `efeito`, possui a dependência solicitada e reversão `noop`. `app/ponto/migrations/0082_semente_desconta_parcial.py:8-21`.

| Leitor | Resultado que muda em cadastro recém-migrado |
|---|---|
| Admissão | Aceita os minutos anteriormente recusados. `app/ponto/services/ausencia.py:75-103` |
| Grade e mapas | Conserva o previsto, com abono zero, em lugar da supressão. `app/escala/utils.py:1310-1338`, `app/ponto/services/dia_pago.py:420-430` |
| Fechamento e espelho | Retira o dia do conjunto de suprimidos. `app/ponto/services/fechamento.py:934-938`, `app/ponto/services/efeito_ausencia.py:58-65` |
| Aprovação com documento | Passa a exigir confirmação do desconto. `app/ponto/services/ausencia.py:925-947` |
| Veredito, calendário e status | Passam a reconhecer desconto. `app/ponto/services/dia_decidido.py:527-533`, `app/colaboradores/services/calendario.py:792`, `app/ponto/status_dia.py:325` |
| Vigia | Desaparece a divergência código × cadastro para esses tipos, quando ambos forem DESCONTA. `app/ponto/services/vigia_ausencia.py:177-184` |
| Folha | Inclui a data entre faltas. Uma saída de 60 minutos pode produzir quantidade de um dia na rubrica 8792. `app/folha/export.py:169-181,215-221,851-855` |

A consequência da 8792 e os leitores históricos permanecem reservados pela D10, conforme `x_3_brief.md`. Se produção já possui DESCONTA parcial, a migration atualiza zero linhas. A confirmação desse estado no cadastro de produção está [nao verificado].

## 6. RED e mutantes

As corridas usam duas conexões, portas reais, observação do bloqueador, ordem SQL e conferência das escritas persistidas. `app/ponto/tests/test_abono_a4_portas.py:484-586,589-627`.

| Mutantes | Avaliação |
|---|---|
| M1–M3 | Mortes coerentes com a perda das guardas de cada porta. `x_4_placar.txt:3-5` |
| M4–M6 | Mordem os três filtros e a idempotência. `app/ponto/tests/test_abono_le_catalogo.py:139-160`, `x_4_placar.txt:6-8` |
| M7–M8 | Mordem a regressão individual de cada código do catálogo. `x_4_placar.txt:9-10` |
| M9 | Mordem a admissão recém-migrada e a escrita da migration. `x_4_placar.txt:11` |
| M10 | Morde a recomposição da semente. `app/ponto/tests/test_abono_a4_portas.py:364-379`, `x_4_placar.txt:12` |

### FILA 2 — Limite da certificação concorrente

O cartório está habilitado, mas as férias da corrida estão no futuro, quando o juiz retorna antes da lavra. O teste prova a ordem pertinente ao ciclo de x_8. Uma corrida com lavra efetiva das células de férias permanece [nao verificado]. `app/ponto/tests/test_abono_a4_portas.py:354,519-529`, `app/ponto/services/cartorio.py:2438-2442`.

O placar registra os dez mutantes mortos, controle de 326 testes verde e volta de 20.935 testes sem vermelhos. Os tracebacks e SQLSTATE de M1 e M2 estão [nao verificado]. `x_4_placar.txt:1-12`, `x_5_volta.txt:1`. [nao verificado]

## 7. Classes de reprovação

Segundo juiz, segundo escritor, derivação paralela, campo com dois significados e órfão novo [nao verificado]. A ordem reclamada em x_8 foi corrigida e os selos do delta apresentam mortes no placar. `app/ponto/services/ausencia.py:1623,1717,1746`, `x_4_placar.txt:3-12`.

**Veredito:** permanece bloqueante a regressão transacional do espelho na leitura best-effort da Pauta. `app/ponto/services/ausencia.py:1586,1676-1702`.

## 19/12 20:55 · sessao 2e34cddef989 · PISTA-PESO · leitura · origem=Code

RESUMO: verde | proximo: construir os RED da V4 e seguir o rito da petrea | onde: bin/suite.sh:496-654

O aval fecha a escolha e a segunda tentativa nas rotas comuns. A separação necessária é entre **pista viva** e **pista elegível pelo limite de espera**. Hoje essas duas perguntas recebem a mesma resposta de `_rp_estima`. `bin/suite.sh:496-549,596,641`, `x_1_aval_v4.txt:3-7`.

A conferência abaixo usa os arquivos da cópia fornecida. A correspondência independente do HEAD com `a49e05ccb2b03c7d53e789ff1ef61cd9e53c8f68` está [nao verificado], pois a cópia não apresenta metadados Git acessíveis.

## 1. Mapa curto do caminho de um job

| Etapa | Função ou trecho | Comportamento e rc |
|---|---|---|
| Entrada | `bin/suite.sh:191-220` | Lê argumentos, inclusive `--espera` em segundos. Argumento inválido sai 2. |
| Seleção efetiva | `bin/suite.sh:255-347` | Resolve volta, labels e motivo. Inteira sem motivo permitido sai 2. |
| Pré-rota | `bin/suite.sh:349-365` | `--seco` sai 0. Cópia sem `app/` sai 71. Cópia recusada pela guarda sai 2. |
| Classificação | `bin/suite.sh:813-832` | Identifica inteira certificável de pouso, recorte, volta e pre-opus. Pouso pela raiz errada sai 3. |
| Guardas de compatibilidade | `_rota_pista`, `bin/suite.sh:551-588` | Impedimentos da cópia produzem queda de rota. Pouso sujo sai 3, ACORDA suja sai 71. |
| Medição de cada pista | `_rp_estima`, `bin/suite.sh:496-549` | Escreve `vaga` ou estimativa numérica pelo terceiro argumento. Hoje rc 0 significa elegível e rc 1 agrega todas as causas de inelegibilidade. |
| Escolha | `_rota_pista`, `bin/suite.sh:589-606` | Percorre `pista3`, `pista`. Primeira vaga vence. Entre cheias elegíveis, menor estimativa vence. Sem candidata, chama `_rota_vm`. |
| Foto | `bin/suite.sh:607-636` | Usa HEAD ou foto temporária de `app/`, publica `refs/pista/<sha>`. Falha encaminha pela queda de rota. |
| Pedido | `_pede_pista`, `bin/suite.sh:417-430` | SSH com timeout de 60 s. ACORDA confere SHA, geração e pausa sob flock. |
| Aceite | `_rp_executa`, `bin/suite.sh:659-679` | ID de dez dígitos mais prefixo do SHA significa aceite, inclusive com rc SSH diferente de zero. Sem ID grava `_RP_SEM_ID` e retorna 71. |
| Segunda tentativa | `_rota_pista`, `bin/suite.sh:637-654` | Reconsulta a outra pista com `_rp_estima`. Hoje só tenta se elegível pelo limite. Também trata a recuperação de infra específica do pouso. |
| Coleta | `_rp_executa`, `bin/suite.sh:688-788` | `espera` e `log` no host do aceite, até três tentativas de transporte. Infra devolve 71. |
| Resultado | `bin/suite.sh:790-810` | Verde certificado do pouso sai 0, vermelho real sai 1. Nas comuns, rc remoto 3 e 75 viram 1, demais seguem o rc apurado. |
| Queda na VM | `_rota_vm`, `bin/suite.sh:399-410,824-832` | Comum imprime `ROTA VM`, marca `_RP_VM=1` e libera o caminho da trava. Pouso retorna 71. ACORDA registra interrupção e termina 71 antes da trava. |
| Trava | `bin/suite.sh:886-897,942-943` | Executa pela `trava_teste.sh`, repassando `ESPERA`. |
| Vez na trava | `bin/trava_teste.sh:22-38` | Default 3600 s. Vencimento de `flock -w` sai 75. |

### Onde está o transbordo

A sequência atual é esta. `bin/suite.sh:539-547,589-606,641-650`.

1. Sem duração histórica positiva, `_rp_estima` retorna 1.
2. Estimativa acima do limite retorna 1.
3. `_rota_pista` descarta toda pista que retornou 1.
4. Sem candidata restante, encaminha à VM.
5. Na segunda tentativa reaplica o mesmo critério.

A V4 muda os passos 3 a 5 nas rotas comuns, preservando a medição histórica e o critério protegido de pouso e ACORDA. `x_1_aval_v4.txt:3-7`. [nao verificado]

---

## 2. Censo de escritores e leitores

### 2.1 Funções, variáveis e rc

**M** = muda pela V4. **I** = fica igual. **D** = depende da forma escolhida pelo construtor.

| Elemento | Escritor ou definição | Leitores e chamadas | Situação |
|---|---|---|---|
| `_rp_estima` | `bin/suite.sh:496-549` | `bin/suite.sh:596,641` | **M**. Os leitores comuns precisam distinguir viva, vaga, medida e ocupação. O critério protegido fica. |
| `espera_dobro` / `estimativa` | Nameref em `bin/suite.sh:498`, atribuições em 515 e 543 | `bin/suite.sh:596-603,641` | **M**. O resultado precisa permitir escolha comum mesmo sem medida positiva. A representação adicional depende da construção. |
| `n_rod`, `n_fila` | `bin/suite.sh:499,509-510` | `bin/suite.sh:514-516,539,543,546` | **M**. A soma passa a decidir entre cheias quando faltar medida. |
| `id_fim`, `ini_rod` | `bin/suite.sh:500,507-509` | `bin/suite.sh:520-523,540-542` | **M** quanto ao momento de conferir `ini_rod` na comum. Universo histórico igual. |
| `ping`, `agora_txt`, `agora`, `est` | `bin/suite.sh:501-505` | `bin/suite.sh:504,506-513,542,546` | **I**. Continuam fontes da saúde, estado e relógio da pista. |
| `_rp_ts` | `bin/suite.sh:431-434` | `bin/suite.sh:503,534-535,540` | Função **I**, momento da leitura da data de rodando **M** na comum. |
| `di`, `df`, `dd`, `d_max`, `rest`, `espera_s` | `bin/suite.sh:519-545` | `bin/suite.sh:536-547` | Fórmula **I**. Uso do limite **M** na comum. |
| `hosts`, `host`, `candidato`, `melhor` | `bin/suite.sh:552-553,594-604,639-647` | `bin/suite.sh:595-606,637-654` | **M**. Nova ordem de decisão, com empate preservado em pista3. |
| `lim` | `bin/suite.sh:589-593` | `bin/suite.sh:596,641,497,516,546-547` | **M** na comum. **I** em pouso e ACORDA. |
| `ESPERA` | `bin/suite.sh:191,205-206` | `bin/suite.sh:352,589-593,888` | Parse, seco e repasse à trava **I**. Efeito sobre escolha comum **M**. |
| `_rota_pista` | `bin/suite.sh:551-654` | `bin/suite.sh:825` | **M**, escritor da decisão de rota. |
| `_rota_vm` | `bin/suite.sh:399-410` | `bin/suite.sh:554-555,558,562,567,569,574,584,586,588,606,614-615,634,636,650,824` | **M** nos motivos produzidos por 606 e 650. Demais guardas e rc **I**. |
| `_RP_VM` | Inicialização em `bin/suite.sh:395`, marca em 408 | `bin/suite.sh:827` | **I**. Continua autorizando a passagem para o trecho da VM. |
| `_RP_SEM_ID` | `bin/suite.sh:396,664,673` | `bin/suite.sh:638,643,649-650,674` | **M**. Os motivos das duas pistas precisam sobreviver ao segundo pedido. |
| `_RP_REFAZ_INFRA` | `bin/suite.sh:396,664,768,773,795,804` | `bin/suite.sh:638,651` | **I**. Recuperação específica do pouso. |
| `_RP_POUSO` | `bin/suite.sh:396,814` | `bin/suite.sh:402,470,578,680,689,726,735,745,751,757,768,772,775,790,803,817,824` | **I**. |
| `_rp_executa` | `bin/suite.sh:659-810` | `bin/suite.sh:637,647` | Pedido, aceite, coleta e veredito **I**. A conservação dos motivos é **D**, conforme a implementação do chamador. |
| `_pede_pista` | `bin/suite.sh:417-430` | `bin/suite.sh:669` | **I**. |
| `_RP_SSH` | `bin/suite.sh:394` | `bin/suite.sh:429,501,505,523,690,716,758,761` | **I**. |
| `_rota_infra` / rc 71 | `bin/suite.sh:403,410` | `bin/suite.sh:413,571,652,674,682,694,698,702,709,718-721,739,741,743-748,753,769,773,776,782,785,795,805,830` | **I**. |
| rc 75 da trava | `bin/trava_teste.sh:35-38` | `bin/suite.sh:888,942-943`, `bin/volta_intermediaria.sh:89-103` | **I**. Diminui a possibilidade de alcançá-lo por saturação da pista comum. |
| rc 3/75 remoto | `bin/suite.sh:807-809` | `bin/tests/test_suite_rota_pista.sh:444-445,805` | Tradução para 1 **I**. |

O aval não determina novas assinaturas, nomes de variáveis ou números de rc internos para representar pista viva sem medida. A exigência é distinguir as causas hoje agregadas em rc 1. `bin/suite.sh:504-547`, `x_1_aval_v4.txt:3-5`.

### 2.2 Escritores das saídas

| Saída | Escritor | Situação |
|---|---|---|
| `ROTA ESTIMATIVA: ... pista fora (ping...)` | `bin/suite.sh:504` | **I** quanto à causa. |
| `ROTA ESTIMATIVA: ... pista fora (estado...)` | `bin/suite.sh:505` | **I** quanto à causa. |
| `ROTA ESTIMATIVA: ... estado da pista ilegivel` | `bin/suite.sh:511` | **I** quanto à causa. |
| `ROTA ESTIMATIVA: ... ha vaga` | `bin/suite.sh:516` | **M** na condição de emissão para data inválida. |
| `ROTA ESTIMATIVA: ... fila da pista sem medida` | `bin/suite.sh:539` | Diagnóstico **I**, efeito sobre rota comum **M**. |
| `ROTA ESTIMATIVA: ... data ilegivel` | `bin/suite.sh:541` | **M** no momento e universo da conferência comum. |
| `ROTA ESTIMATIVA: ... D=... restante_em_voo=...` | `bin/suite.sh:546` | Medição **I**, apresentação do limite na comum **D**. |
| `ROTA ESTIMATIVA: ... acima do limite` | `bin/suite.sh:547` | **I** na protegida, **M** como motivo impeditivo na comum. |
| `ROTA VM: <motivo>` | `bin/suite.sh:406` | **M** no conteúdo das quedas por escolha e recusa. |
| `ROTA PISTA: host=... -> host=... (...)` | `bin/suite.sh:644` | Formato **I**, universo de segundas tentativas **M**. |
| `ROTA PISTA: host=... job=... sha=...` | `bin/suite.sh:678` | **I**, prova do aceite. |
| `ROTA PISTA: coleta ...` | `bin/suite.sh:737` | **I**, pouso. |
| `ROTA PISTA: fim ...` | `bin/suite.sh:793,801,808` | **I**, término. |
| `ACORDA: rota interrompida (...)` | `bin/suite.sh:401` | **I**. |
| `ERRO-INFRA PISTA` | `bin/suite.sh:410` | **I**. |

A linha 673 atualmente guarda apenas a recusa do pedido que acabou de ocorrer. O reset da linha 664 explica por que a segunda recusa pode apagar a primeira na mensagem final. `bin/suite.sh:649-650,664,673`.

### 2.3 Chamadores operacionais

| Chamador | Classificação | Situação |
|---|---|---|
| `bin/volta_intermediaria.sh:71` | Volta comum com `--dir`, inclusive volta que se torna inteira | Chamada **I**, comportamento **M**. |
| `bin/volta_intermediaria.sh:76-78` | Inteira pre-opus comum ou inteira de pouso pela própria cópia | Chamada **I**, somente pre-opus comum muda. |
| `bin/volta_intermediaria.sh:85-104` | Leitor do rc da suite | **I**. Mantém classificação de sem vez, vermelho e infra. |
| `bin/acorda.py:238-244` | Lançador com `ACORDA_GERACAO` e SHA | **I**. |
| `bin/acorda.py:5-14,81-82,94-105` | Encadeamento pelo rc, incluindo pre-opus de ACORDA | **I**. |
| `bin/rc_sem_colher.py:76-86,314-315` | Leitor indireto de rc consumido pelo encadeamento | **I**. |
| `bin/suite_impacto.py:302-306` e `bin/suite.sh:269` | Volta com `--somente-host` | **I**, fora da escolha da pista. |
| `bin/regua.sh:165` | Trava direta | **I**. |
| `bin/pre-push.sh:142,149-150` | Trava direta, inclusive rc 75 | **I**. |
| `bin/sombra.sh:587-591,620-623` | Trava própria | **I**. |
| `bin/molde_fatia/rodar.sh:40` | Trava direta, espera de 5400 s | **I**. |
| `.claude/skills/suite-e-pistas/SKILL.md:12-19` | Comando canônico e documentação das rotas | **M** na descrição da escolha comum. |
| `CLAUDE.md:85,101,146-150` | Remissão à skill e volta intermediária | **I**. |

Pre-opus é rota comum quando chega à escolha sem `ACORDA_GERACAO`. Pre-opus de ACORDA é protegido. Recorte com motivo de pouso segue hoje pela VM. A inteira certificável de pouso usa a pista e jamais alcança a trava. `bin/suite.sh:399-410,417-425,813-832`.

### 2.4 Chamadores e leitores nos selos

| Arquivo | Chamadas ou leituras | Situação |
|---|---|---|
| `bin/tests/test_suite_rota_pista.sh` | Comuns 188,208,223,232,240,249,280,304,323,593,647,654. VM 257-269,356. Pouso 333,348,529. ACORDA 697. | **M** nos casos de transbordo e motivos. Demais provas **I**. |
| `bin/tests/test_suite_pista_c16.sh` | Lançador em 177-180. Pre-opus comum em 207,211,225. Demais modos predominantemente pouso. | **M** em 210-217,224-229,303-304,354,366. |
| `bin/tests/test_suite_pouso_na_pista.sh` | Pouso 357,363,804. Comuns 591,601,873. Guardas VM 837,855,870. | **I**. |
| `bin/tests/test_suite_impacto.py` | Executor dublê 682-689, voltas 1049,1086, seco 1095. Leitor `ROTA VM` em 1090. | **I**. |
| `bin/tests/test_acorda.sh` | Pre-opus ACORDA 424-425, leitura de término 476, recusa 480-492. | **I**. |
| `bin/tests/test_suite_motivo.sh` | Parse 82,126,194-195. Viva/VM 157-161,218. Compatibilidade 228,237,240,246,258. Na vez 272-280. | **I**. |
| `bin/tests/test_rm_com_guarda.sh` | VM 145-166,253,313,324,332,339. Limpa-montagens 171,243,246,300,303,307. Na vez 346. | **I**. |
| `bin/tests/test_volta_intermediaria_rc.sh` | Dublê de suite 20-28, provas de rc 39-89. | **I**. |
| `bin/tests/test_suite_sh.sh` | Leitura do comando canônico e da estrutura da suite 39-96. | **I**. |
| `bin/tests/test_trava_teste.sh` | Leitura do comportamento de `--espera` 120,133. | **I**. |
| `bin/tests/test_pista_certifica.sh` | Cópia da suite para leitura da lista de flags 65-66. | **I**. |

Leitores literais adicionais das saídas, incluindo âncoras de mutantes, precisam ser considerados no diff:

- `bin/tests/test_suite_rota_pista.sh:197,215,225,227,294,307,309,341,358,369,424,447,537-538,564,574,588,594,655,704,751,824-839`.
- `bin/tests/test_suite_pista_c16.sh:215-216,257-258,267,273,342-354,365-376,392-405,422,432`.
- `bin/tests/test_suite_pouso_na_pista.sh:378,381,392,428,480,500,582,593,623,637,654,661,701,706,766,777,824,940,944,952,958,965,1034,1087-1106,1139-1162,1177-1183`.

Leitores documentais do contrato de coleta ficam em `bin/pista_certifica.sh:4,21-23`, `bin/gerar_inventario.py:12-15` e `.claude/skills/suite-e-pistas/SKILL.md:46`.

O censo lexical no universo solicitado não revelou outro consumidor operacional da linha `ROTA VM` por saturação. Lançadores e leitores de logs externos a esse universo estão [nao verificado].

---

## 3. Leis herdadas

| Lei | Obrigação nesta fatia | Fonte |
|---|---|---|
| LEI-AKITA | Curar a classe na origem, RED adversarial, escritor único, medir o universo e seguir o aval literal | `CLAUDE.md:8-45` |
| ROTA-PISTA3 | Ordem preferencial e preservação da coleta no host do aceite | `app/docs/PROMPTS.md:3253` |
| ROTA-PISTA-PRIMEIRO | Prioridade da vaga, possibilidade de espera com ambas cheias | `app/docs/PROMPTS.md:3425-3426` |
| DESENHO-SEIS, item 2 | Escolha dinâmica, tentativa na outra pista, vermelho real e atualização da skill | `app/docs/PROMPTS.md:3435` |
| ROTA-E-COLHEITA | ACORDA sem VM | `app/docs/PROMPTS.md:3431` |
| TRES-B | Inteira de pouso pela própria cópia, certificação na pista | `app/docs/PROMPTS.md:3453` |
| CINCO, item 5 | Vermelho real, inclusive Chromium, sai 1 sem repetir | `app/docs/PROMPTS.md:3462` |
| PECA-E-PISTA | Conduta de lançamento de pre-opus, obra nova e cancelamento da volta superada | `app/docs/PROMPTS.md:3906`, `app/docs/BACKLOG.md:3389` |
| PISTA-PESO | Admissão por peso, parallel de certificação, medidas da obra-mãe | `app/docs/CORTES.md:801` |
| Pouso B de PISTA-PESO | Estimativa por peso, posterior a esta fatia | `app/docs/BACKLOG.md:2919` |
| ORDEM-VIVA | Precedência da PISTA-PESO quando houver passo andável | `app/docs/CORTES.md:829-830` |
| ENTRADA-DE-OBRA | A fatia pertence à obra dona registrada | `CLAUDE.md:233-238`, `app/docs/CORTES.md:854-855` |
| AGENTE-NAO-ESPERA | Sessão livre enquanto o job espera | `app/docs/PISTA.md:63-66`, `.claude/skills/raias-e-pouso/SKILL.md:58-63` |
| CONTRATO-DE-INSTRUMENTO | Cinco campos no RELATO e verificação do contrato | `app/docs/PISTA.md:174-179` |
| Efeito real | Evidência depois do pouso | `.claude/skills/raias-e-pouso/SKILL.md:67-72` |
| L-117 | Lei nova exige corte Ronald | `app/docs/LEIS.md:140` |
| Cláusula pétrea | Mão única, opus final completo, APROVA-DIFF | `CLAUDE.md:293-305` |

---

## 4. Contrato de entrada

### 4.1 O que a escolha recebe

| Dado | Fonte | Unidade e universo | Exclusões |
|---|---|---|---|
| Saúde e relógio | `ssh <host> ping` | Data convertida em segundos epoch do próprio host | rc diferente de zero, ping ilegível ou data não convertida. `bin/suite.sh:501-504` |
| Estado | `ssh <host> estado` | Linhas do estado de cada pista | Falha da consulta torna a pista fora. `bin/suite.sh:505` |
| Rodando | Linhas `ID rodando desde DATA` | Quantidade de jobs | Linha fora da forma reconhecida torna o estado ilegível. `bin/suite.sh:508-511` |
| Fila | Linhas `ID na fila` | Quantidade de jobs | Jobs terminados ficam fora da ocupação. `bin/suite.sh:507-510` |
| Histórico | Linhas `ID fim rc=N` | Últimos até cinco IDs, conforme a ordem recebida | Sem filtro por obra, SHA, peso ou rc do job. `bin/suite.sh:507,518-523` |
| Duração histórica | Recibo de `espera ID` | Segundos entre início e fim | Recibo ambíguo, datas inválidas, campos duplicados, fim anterior ao início. `bin/suite.sh:524-538` |
| Estimativa | Relógio, rodando, fila e histórico | Segundos, representados internamente em meias unidades | Ausência de duração máxima positiva torna a fila sem medida. `bin/suite.sh:539-547` |

Linhas brancas do estado são ignoradas. A contagem atual considera as linhas reconhecidas, sem deduplicação de IDs. `bin/suite.sh:506-513`.

A fórmula herdada é:

- Ocupação = rodando + fila.
- Vaga imediata = ocupação menor que 2.
- D = maior duração válida entre os últimos até cinco jobs terminados.
- R = soma do restante estimado dos jobs rodando.
- Espera estimada = `(R + fila × D) / 2`.

`bin/suite.sh:514-546`.

A V4 conserva essa fórmula nesta fatia. Entre cheias, a ocupação passa a ser o critério quando pelo menos uma estiver sem medida. A estimativa por peso pertence ao pouso B. `x_1_aval_v4.txt:4,10`, `app/docs/BACKLOG.md:2919`.

### 4.2 A classe especial da data inválida

Há três situações diferentes escondidas na categoria **data que não converte**:

| Estado | Hoje | V4 comum |
|---|---|---|
| Data tem forma aceita, ocupação < 2 | Retorna vaga antes de converter | Fora |
| Data tem forma aceita, cheia sem histórico válido | Retorna sem medida antes de converter | Fora |
| Data tem forma aceita, cheia com histórico válido | Descobre data inválida e retorna 1 | Fora antes da escolha |

`bin/suite.sh:431-434,508-516,539-541`, `x_1_aval_v4.txt:3`.

Essas três variantes precisam de provas próprias.

### 4.3 Universo da mudança

Recorte efetivo, volta recortada, volta inteira e pre-opus inteira com `--dir` que passam pelas guardas de compatibilidade e chegam a `_rota_pista`. `bin/suite.sh:331-337,551-588,821-825`.

Continuam as exclusões por `EXTRA`, `REGUA_DB`, ambiente Git incompatível, raiz Git inválida, repositório diferente, status ilegível, montagem recusada, ignorados em `app/`, submódulo, checkout esparso e falhas de foto/ref. `bin/suite.sh:554-588,614-636`.

A admissão real pelo daemon da pista e sua implementação em produção estão [nao verificado].

---

## 5. Matriz fechada de decisões

### 5.1 Convenções

| Símbolo | Estado |
|---|---|
| F | Fora por ping ou estado |
| I | Estado com linha ilegível |
| D | Data de rodando com forma reconhecida, porém não conversível |
| V | Vaga válida |
| M | Cheia com estimativa válida |
| S | Cheia sem medida |

A distinção decorre de `bin/suite.sh:501-547` e `x_1_aval_v4.txt:3-4`.

Na matriz:

- **B** significa nenhuma pista elegível. Na comum resulta em VM, no pouso resulta em rc 71 e na ACORDA resulta em rc 71, ambos sem trava. `bin/suite.sh:399-410,606,824-832`.
- **d3/d2** significa que a data inválida escapou pela vaga imediata no código atual. `bin/suite.sh:508-516`.
- **m3/m2** significa estimativa dentro do limite atual. `bin/suite.sh:547,589-593`.
- **Emin** escolhe a menor estimativa, com empate em pista3.
- **Nmin** escolhe a menor ocupação, com empate em pista3. `x_1_aval_v4.txt:4`.
- **R** identifica RED de decisão.
- **Rm** identifica RED de motivo da `ROTA VM`.
- **—** indica nenhum selo específico localizado no censo dos casos de `bin/tests/test_suite_rota_pista.sh:361-407,631-714`, `bin/tests/test_suite_pista_c16.sh:206-267`, `bin/tests/test_suite_pouso_na_pista.sh:615-695` e `bin/tests/test_acorda.sh:409-492`.

Referências abreviadas exclusivamente nas tabelas:

- **RP** = `bin/tests/test_suite_rota_pista.sh`.
- **C16** = `bin/tests/test_suite_pista_c16.sh`.
- **PP** = `bin/tests/test_suite_pouso_na_pista.sh`.
- **AC** = `bin/tests/test_acorda.sh`.

### 5.2 Cruzamento com `--espera`

Cada linha da matriz seguinte é executável nas três rotas com os seguintes grupos de entrada.

| Entrada | Hoje, todas as rotas | V4 comum | V4 pouso e ACORDA | [nao verificado]
|---|---|---|---|
| Flag ausente | Limite 1800 s | Escolha sem limite de estimativa | Limite 1800 s |
| `--espera 0` | Limite 0 s | Escolha sem 

[truncado em 20000 de 39091 caracteres]

## 19/12 20:50 · sessao 64710b6026c5 · PISTA-PESO · verificador · origem=Code

RESUMO: verde | proximo: registrar SEM-TRANSBORDO-VM-V4-1912-2045 e abrir a fatia pelo rito da petrea | onde: bin/suite.sh:496-654

## DIVERGENCIA

**Nenhuma.** A mudança de rota está delimitada, preserva as rotas protegidas e é compatível com a escolha autorizada em `app/docs/PROMPTS.md:3426` e com a obra PISTA-PESO (`app/docs/CORTES.md:801`, x_2).

## NOTAS

### 1. Conferência do x_1

| Item | Resultado |
|---|---|
| Lei respondida e versão substituída | Conferem com x_5, RELATO:2. |
| Conferência prévia verde às 20:38 | Consta expressamente em x_5, RELATO:2. | [nao verificado]
| Sítio da cura | Correto. `bin/suite.sh:594-606`. |
| Fatia da PISTA-PESO | Correta. `app/docs/BACKLOG.md:2919`. |
| Dois selos nomeados | Corretos. `bin/tests/test_suite_rota_pista.sh:368-369,654-657` e `bin/tests/test_suite_pista_c16.sh:210-233`. |
| PECA-E-PISTA preservada | Expressamente preservada em x_2, conforme `app/docs/PROMPTS.md:3906` e `app/docs/CORTES.md:870`. |

As quatro omissões são pertinentes ao recorte da conferência.

- SMOKE-PRAZO-CURTO-DEMAIS trata do prazo de nascimento de processo Chromium, já pousado. `app/docs/BACKLOG.md:2972`.
- V3-RETOMA e V3-RETOMA-PERIODOS-DA-CELULA tratam do transbordo de HE e períodos. `app/docs/BACKLOG.md:1122-1123`.
- ESCREVER-CORTA-PAUTA-EM-SILENCIO trata do truncamento de texto de pauta. `app/docs/BACKLOG.md:1837`.

### 2. Fatos do x_2 contra o código

| Afirmação | Prova |
|---|---|
| Fila cheia pode desviar para a VM | `bin/suite.sh:547,594-606` |
| Fila sem medida também desvia | `bin/suite.sh:539,596-606` |
| Data inconversível pode contar como vaga | `bin/suite.sh:509-516` |
| Data inconversível pode resultar em fila sem medida | `bin/suite.sh:539-541` |
| Pedido sem ID tenta outra pista elegível | `bin/suite.sh:637-654,664-678` |
| Erro de transporte após aceite, na rota comum, retorna 71 | `bin/suite.sh:399-410,735-770` |
| REGUA_DB e cópias incompatíveis seguem pela VM nas rotas comuns | `bin/suite.sh:554-587` |
| Régua e pre-push usam diretamente a trava | `bin/regua.sh:165`, `bin/pre-push.sh:142` |

Os fatos conferem, com duas precisões para o construtor.

- O teto atual de 1800 s é reduzido quando `--espera` for menor. Essa redução continua valendo para pouso e ACORDA. `bin/suite.sh:589-593`, x_2, FICA COMO ESTA.
- O pouso protegido é a inteira certificável. O recorte com motivo de pouso tem encaminhamento próprio à VM e deve conservar esse comportamento. `bin/suite.sh:813-825`, `bin/tests/test_suite_rota_pista.sh:354-359`.

### 3. Leis e cortes vivos

- **ROTA-PISTA-PRIMEIRO e DESENHO-SEIS.** A decisão anterior admite expressamente esperar quando ambas estão cheias. A V4 escolhe essa alternativa e preserva a prioridade da vaga. `app/docs/PROMPTS.md:3425-3426,3435`.
- **TRES-B e CINCO.** Permanecem a certificação pela própria cópia, a proteção do pouso e o vermelho real sem repetição, inclusive Chromium. `app/docs/PROMPTS.md:3453,3462`, `bin/suite.sh:799-818`.
- **PISTA-PESO.** A admissão por peso e o parallel da certificação continuam sujeitos ao corte original. O pouso B de estimativa por peso está previsto no BACKLOG. `app/docs/CORTES.md:801`, `app/docs/BACKLOG.md:2919`, x_2.
- **PECA-E-PISTA.** Continuam valendo as retenções anteriores ao despacho e o cancelamento de volta superada. `app/docs/PROMPTS.md:3906`, `app/docs/BACKLOG.md:3389`, x_2.
- **L-074 e L-117.** Preservadas a trava por banco e a autoridade do corte literal do Ronald. `app/docs/LEIS.md:103,140`, x_1 e x_2.
- **ORDEM-VIVA.** A PISTA-PESO tem precedência quando possuir passo andável. `app/docs/CORTES.md:829-830`.

### 4. Cobertura da ESCOLHA

Matriz derivada dos seis itens da ESCOLHA de x_2. Ilegível inclui data de job rodando inconversível.

| Pista3 ↓ / Pista 2 → | Fora | Ilegível | Vaga | Cheia medida | Cheia sem medida |
|---|---|---|---|---|---|
| Fora | VM | VM | 2 | 2 | 2 |
| Ilegível | VM | VM | 2 | 2 | 2 |
| Vaga | 3 | 3 | 3 | 3 | 3 |
| Cheia medida | 3 | 3 | 2 | Menor estimativa | Menor ocupação |
| Cheia sem medida | 3 | 3 | 2 | Menor ocupação | Menor ocupação |

Ocupação é rodando + fila. Empates favorecem pista3. As 25 combinações têm decisão única pela ordem expressa dos itens 1–6 de x_2.

### 5. SEGUNDA TENTATIVA

| Primeiro pedido | Outra pista | Decisão |
|---|---|---|
| ID válido | Qualquer estado | Coletar no host do aceite |
| Sem ID válido | Fora ou ilegível | VM, com os motivos |
| Sem ID válido | Viva, em qualquer dos três estados | Pedir na outra |
| Segundo pedido com ID válido | — | Coletar na segunda |
| Segundo pedido sem ID válido | — | VM, com ambas as recusas |

Fundamento em x_2, SEGUNDA TENTATIVA e CONTRATO, e `bin/suite.sh:637-678`. Continua valendo a definição de aceite por ID válido, inclusive quando o SSH devolve rc diferente de zero (`bin/suite.sh:670-678`).

**Nenhuma combinação fica sem decisão ou com duas decisões.** (x_2, ESCOLHA e SEGUNDA TENTATIVA).

### 6. Obrigações da fatia e limites da prova

- Registrar o contrato de cinco linhas no RELATO antes da construção. `app/docs/PISTA.md:174-179`. Seu registro efetivo está [nao verificado].
- Preservar os casos protegidos, inclusive nas reancoragens dos mutantes. `bin/tests/test_suite_rota_pista.sh:692-713,824-839`, `bin/tests/test_suite_pouso_na_pista.sh:680-695`.
- Cumprir mão única, opus final completo e APROVA-DIFF pela alteração da skill. `CLAUDE.md:293-305`.
- A sonda mostra 413 linhas ROTA, 356 PISTA, 57 VM, 52 esperadores da trava e uma pista com dois jobs rodando e cinco na fila (x_4). A distribuição das 57 rotas por causa, o estado simultâneo das duas pistas e a base discriminada das duas horas estão [nao verificado].
- O primeiro efeito real continua obrigatório para fechar a fatia. `.claude/skills/raias-e-pouso/SKILL.md:67-72`.
- Os laudos originais da V2 e da V3, a identidade byte a byte do texto referenciado pelo x_1 e a confirmação independente do HEAD da cópia estão [nao verificado]. O hash declarado no vivo confere com o solicitado (x_5, cabeçalho).

Nenhum desses pontos comprova divergência do aval.

## 19/12 20:50 · sessao 0d22acca1509 · - · - · origem=Ronald (tmux)

Censo fechado no universo solicitado, por busca literal com `rg --hidden --no-ignore`, sem modificações. [nao verificado]

### Arquivos e cláusula pétrea

| Arquivo | Situação |
|---|---|
| `bin/suite.sh` | Muda. Fora da lista pétrea. `bin/codex_pergunta.sh:345` |
| `bin/tests/test_suite_rota_pista.sh` | Muda. Pétrea por nomear `pista_certifica.sh`. `bin/tests/test_suite_rota_pista.sh:15,44,92`; `bin/codex_pergunta.sh:345-350` |
| `bin/tests/test_suite_pista_c16.sh` | Muda. Fora da pétrea pelo texto atual, que divide o nome do certificador em duas strings. `bin/tests/test_suite_pista_c16.sh:16`; `bin/codex_pergunta.sh:346-358` |
| `.claude/skills/suite-e-pistas/SKILL.md` | Muda. Pétrea. `bin/codex_pergunta.sh:357-358` |

O diff completo exige mão única, opus final e APROVA-DIFF. `CLAUDE.md:293-305`.

### Chamadores operacionais

- Volta comum, pre-opus comum e pouso pela própria cópia, respectivamente em `bin/volta_intermediaria.sh:71-78`. Mantém chamadas e classificação dos rc. `bin/volta_intermediaria.sh:85-104`.
- ACORDA exporta geração e SHA ao lançador. Mantém. `bin/acorda.py:238-244`.
- Régua e pre-push chamam diretamente a trava. Mantêm. `bin/regua.sh:165`; `bin/pre-push.sh:142,149-150`.
- Skill apresenta comando canônico sem `--dir`, portanto VM, e documenta as demais rotas. `.claude/skills/suite-e-pistas/SKILL.md:12-24`.
- CLAUDE.md remete à skill e à volta intermediária. Mantém. `CLAUDE.md:85,101,146-150`.
- Chamadores operacionais exteriores ao universo pesquisado [nao verificado].

### Texto atual da skill atingido

`.claude/skills/suite-e-pistas/SKILL.md:16-17`

> (com recorte -- `--only` ou `--volta` -- ou com a INTEIRA `--motivo "pre-opus <OBRA>"` VAI A PISTA3 e depois a pista 2 (ROTA-PISTA3-2811-1625; ordem pela lei DESENHO-SEIS-0312-1750 (2)), `ROTA PISTA: host=<h> job=<id> sha=<40>`, e a coleta fica no host do aceite; VM so com as duas fora (fora ou fila
> acima de 30 min) = `ROTA VM: <motivo>` pela trava; pedido sem id tenta a outra pista; depois do aceite nunca cai na VM: falha de transporte = `ERRO-INFRA PISTA`

A linha 18 contém a continuidade do rc 71 e a regra protegida de pouso. A linha 19 documenta o repasse de `--espera`, cujo significado precisa acompanhar o aval. A linha 46 documenta certificação de pouso e fica. `.claude/skills/suite-e-pistas/SKILL.md:18-19,46`.

Os levantamentos internos, leitores de saída, âncoras de mutantes e chamadores dos selos foram enviados à consolidação. [nao verificado]

## 19/12 20:50 · sessao 327f7bb9af2d · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/colaboradores/services/drawer.py:74

**Entrega:** diff nos dois arquivos autorizados. `python3 -m py_compile` e `git diff --check` retornaram zero. Suite e REDs [nao verificado]. [nao verificado]

## Decisões

- **D1** — Selos preservados. Diff restrito aos dois arquivos do brief.
- **D2** — Uma chamada ao juiz das marcações cruas, com recorte histórico e mapa por PK. Presença preservada. `app/colaboradores/services/drawer.py:50`, `:73–75`.
- **D3** — PK ausente ou dia sem dono resulta em `'-'`. Ordem de substituição mantém precedência. `app/colaboradores/services/drawer.py:86–91`.
- **D4** — Carga conjunta dos vínculos. O teste compara duas e seis batidas, em diferentes dias, e exige uma chamada por autoridade. Contagem efetiva [nao verificado]. `app/colaboradores/services/drawer.py:78`, `app/colaboradores/tests/test_drawer_caracterizacao.py:362–412`.
- **D5** — Grade restrita às duas competências, inclusive quando uma marca pertence a dia exterior à janela. `app/colaboradores/services/drawer.py:67–81`, `:130–143`, `app/colaboradores/tests/test_drawer_caracterizacao.py:337–360`.
- **D6** — REDs da retratada na madrugada da troca e da saída sem turno reclamante, incluindo ausência de PK no mapa. `app/colaboradores/tests/test_drawer_caracterizacao.py:192–239`.

## Mutantes

Os três blocos passaram em `git apply --check --recount --unidiff-zero` contra o arquivo novo. Falhas dos testes esperadas [nao verificado]. [nao verificado]

### M1 — Início da grade pelo vínculo ativo

Teste que deve falhar `test_RED_troca_escala_grade_comeca_no_vinculo_anterior`, na asserção do início histórico. `app/colaboradores/tests/test_drawer_caracterizacao.py:145`.

```diff
diff --git a/app/colaboradores/services/drawer.py b/app/colaboradores/services/drawer.py
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -136 +136,4 @@
-        _ini = min(_hoje, min(dia for (_, dia), v in vinculos_grade.items() if v is not None))
+        if esc:
+            _ini = min(_hoje, max(_ini, esc.data_inicio))
+        else:
+            _ini = min(_hoje, min(dia for (_, dia), v in vinculos_grade.items() if v is not None))
```

### M2 — Posto da batida pelo posto de hoje

Teste que deve falhar `test_RED_batidas_antes_e_depois_da_troca_mostram_seus_postos`, na comparação dos postos históricos. `app/colaboradores/tests/test_drawer_caracterizacao.py:165`.

```diff
diff --git a/app/colaboradores/services/drawer.py b/app/colaboradores/services/drawer.py
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -91 +91 @@
-            posto_b = vinculo.posto.nome if vinculo else '-'
+            posto_b = posto_nome or '-'
```

### M3 — Dia civil da batida

Testes que devem falhar: [nao verificado]

- `test_RED_batida_retratada_da_madrugada_mostra_posto_do_turno_anterior` — a saída retratada recebe o posto novo. `app/colaboradores/tests/test_drawer_caracterizacao.py:210`.
- `test_RED_saida_sem_turno_ouve_o_dia_publicado` — a PK ausente do mapa recebe um posto por derivação civil. `app/colaboradores/tests/test_drawer_caracterizacao.py:239`.
- `test_RED_batida_da_madrugada_da_troca_mostra_posto_do_turno` — a saída viva recebe o posto novo. `app/colaboradores/tests/test_drawer_caracterizacao.py:187`.

```diff
diff --git a/app/colaboradores/services/drawer.py b/app/colaboradores/services/drawer.py
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -86 +86 @@
-        dia = dias_das_marcas.get(b.pk)
+        dia = local.date()
```

A certificação permanece a cargo do Code e do opus verificador.

## 19/12 20:49 · sessao b04c1ea49e85 · REABRIR-QUESTIONARIO-DESTRUTIVO · construtor · origem=Code

RESUMO: verde | proximo: Code aferir RED, M5, M6 e teto | onde: app/chamados/services/fio.py:504

Cura entregue na cópia de trabalho. Sintaxe dos cinco arquivos alterados conferida com `python3 -m py_compile`.

[Diff completo da volta 2](</tmp/tmp.9GAIAUfx0i/REABRIR-QUESTIONARIO-DESTRUTIVO-volta2.diff>)

## Decisões

- **D1.** Teto mantido em 1238 e selo intacto (`app/chamados/tests/test_selo_teto_modal.py:187`).
- **D2.** O anúncio recebe as instâncias carregadas pelo fio. A composição permanece em `pendentes_a_cobrar`, usando `pergunta_respondida` e `pergunta_viva` (`app/chamados/services/acoes_disputa.py:105`, `app/chamados/juizes.py:1745`). `q_nao_respondida` documenta sua equivalência à negação do juiz em memória (`app/chamados/juizes.py:1791`).
- **D3.** A consulta abrange a disputa inteira. A inclusão em `perguntas_por_disputa` antecede o agrupamento por chamado destino (`app/chamados/services/fio.py:331-347`). A carga complementar usa os IDs eleitos cujo universo ainda falta, incluindo disputas sem container, de outro colaborador ou preteridas no container próprio (`app/chamados/services/fio.py:486-495`). A explicação e o anúncio recebem as mesmas instâncias (`app/chamados/services/fio.py:504`, `:577`).
- **D4.** A releitura sob a trava continua pelo caminho SQL (`app/chamados/services/acoes_disputa.py:114`, `:143-149`). O POST e `recobrar_questionario` continuam invocando esse caminho (`app/chamados/views.py:1483`, `app/chamados/services/disputa_emissao.py:2009`). O detalhe usa a mesma etiqueta com ausência da carga (`app/templates/chamados/detalhe_local.html:324`, `app/chamados/templatetags/chamados_tags.py:270`).
- **D5.** Preservada a precedência da cobrança e a seleção das corrigíveis (`app/chamados/services/acoes_disputa.py:130-134`). A memoização pertence ao render (`app/chamados/templatetags/chamados_tags.py:267`). Textos e formulários preservados (`app/templates/chamados/partials/modal_fio.html:405-414`).
- **D6.** Seis testes HTTP novos, com relógio congelado, conferem identidade das instâncias, zero consultas na seleção das pendentes durante o anúncio e concordância com o POST (`app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:20`, `:233-340`).

Ajuste complementar fora da lista nominal de arquivos. O selo existente de memoização por disputa passa a conferir também a lista entregue à função, preservando sua exigência de uma única chamada (`app/chamados/tests/test_e4c_f5_voltaC3_reabrir.py:123`).

## Mutantes

Ambos passaram na conferência de aplicabilidade com `git apply --check --recount --unidiff-zero`.

### M5 — Retorno à releitura pelo banco

```diff
diff --git a/app/chamados/templatetags/chamados_tags.py b/app/chamados/templatetags/chamados_tags.py
--- a/app/chamados/templatetags/chamados_tags.py
+++ b/app/chamados/templatetags/chamados_tags.py
@@ -270,2 +270,1 @@
-        pendentes = pendentes_a_cobrar(
-            chamado.disputa_obj, perguntas=getattr(chamado, 'perguntas_da_disputa_no_fio', None))
+        pendentes = pendentes_a_cobrar(chamado.disputa_obj)
```

Deve derrubar os seis testes novos (`app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:283-340`). O RED esperado é o julgamento de instâncias externas à carga ou a consulta SQL durante o anúncio (`:264-266`). Execução [nao verificado].

### M6 — Perda da pendente de outro chamado destino

```diff
diff --git a/app/chamados/services/fio.py b/app/chamados/services/fio.py
--- a/app/chamados/services/fio.py
+++ b/app/chamados/services/fio.py
@@ -343,1 +343,2 @@
-            perguntas_por_disputa.setdefault(p.disputa_id, []).append(p)
+            if p.chamado_destino_id in (None, p.disputa.chamado_id):
+                perguntas_por_disputa.setdefault(p.disputa_id, []).append(p)
```

Deve derrubar `test_RED_modal_pendente_de_outro_destino_anuncia_o_que_o_post_cobra` (`app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:306`). O RED esperado é o anúncio incorreto de uma retirada, detectado na contagem do formulário (`:272`). Execução [nao verificado].

**LEI-AKITA** — origem=`app/chamados/templatetags/chamados_tags.py:263`, testemunha=`app/chamados/juizes.py:936`, RED=`app/chamados/tests/test_selo_teto_modal.py:88`, juízes novos=0.

Certificação do RED, morte dos mutantes, teto de consultas e suíte inteira [nao verificado]. [nao verificado]

## 19/12 20:49 · sessao fe507e3210b7 · - · - · origem=Ronald (tmux)

**Selos que mudam**

- `bin/tests/test_suite_rota_pista.sh:368-369` — pista3 cheia com estimativa de 2940 s, outra fora. Hoje VM. V4 pede na pista3 e conserva diagnóstico da estimativa.
- `bin/tests/test_suite_rota_pista.sh:654-657` — ambas cheias, estimativas de 4140 s e 2040 s. Hoje VM. V4 pede na pista 2. Valores derivados das fixtures nas linhas 469-484,499-501 e de `bin/suite.sh:539-547`.
- `bin/tests/test_suite_rota_pista.sh:591-597` — dupla recusa continua fazendo dois pedidos e uma ida à VM. A asserção precisa exigir ambos os motivos.
- `bin/tests/test_suite_pista_c16.sh:210-217,303` — pre-opus, pista3 sem medida, outra fora. V4 exige aceite na pista3.
- `bin/tests/test_suite_pista_c16.sh:224-229,304` — pre-opus, estimativa de 1800,5 s. V4 exige aceite na pista3. A prova de limite exato no pouso, linhas 230-233, permanece.
- `bin/tests/test_suite_pista_c16.sh:351-354` — preservar rejeição da amostra ambígua e exigir aceite comum mesmo sem medida. O mutante de truncamento das linhas 365-366 deve ser morto pelo pouso com 1800,5 s.
- `bin/tests/test_suite_rota_pista.sh:824-839` — âncoras literais de escolha e segunda tentativa dependem da implementação. As provas existentes são de pouso/ACORDA e permanecem.

**Cobertura preservada**

- Pouso V/V → pista3, linhas 635-645. Pouso medida/medida → menor estimativa, linhas 658-659. Pouso medida/vaga → vaga, linhas 661-663. Comum V/V → pista3, linhas 647-651. (`bin/tests/test_suite_rota_pista.sh`)
- ACORDA medida/vaga → pista2 com `flock`, linhas 675-688. ACORDA duas acima do limite → rc71 sem pedido nem VM, pelos motivos pouso e pre-opus, linhas 692-713. (`bin/tests/test_suite_rota_pista.sh`)
- Pouso fora/vaga, ambas fora, recusa sem ID, infra após aceite e vermelho real preservados em `bin/tests/test_suite_rota_pista.sh:544-590,599-630`.
- Pouso sem medida, estado ilegível, ping inválido, fila acima do limite, sem ID → rc71 e zero VM. `bin/tests/test_suite_pouso_na_pista.sh:615-630,678-695`.
- ACORDA sem ID → rc71, zero VM. `bin/tests/test_acorda.sh:480-492`.
- Volta com SSH indisponível → VM. `bin/tests/test_suite_impacto.py:1073-1093`.

Não foi localizado outro selo de transbordo por saturação comum mediante busca em `bin/tests`. Os únicos casos `--espera` encontrados são validação e apresentação do argumento em `bin/tests/test_suite_motivo.sh:126,194-195` e trava em `bin/tests/test_trava_teste.sh:120,133`.

**Mutantes necessários**, conforme o aval e os pontos atuais de decisão em `bin/suite.sh:496-547,589-606,637-678`.

| Mutante | Caso que mata |
|---|---|
| Reintroduzir limite ou exigir estimativa no comum | Única pista viva cheia acima do limite ou sem medida, nos dois hosts |
| Escolher estimativa antes de vaga | Vaga versus cheia com estimativa zero |
| Inverter precedência de pista3 | V/V |
| Escolher ocupação quando ambas têm medida | Menor estimativa com maior ocupação |
| Ignorar ocupação quando uma não tem medida | M/S, S/M e S/S com ocupações diferentes |
| Favorecer pista2 no empate | M/M com estimativas iguais e M/S ou S/S com ocupações iguais |
| Tratar resposta ilegível como viva | I/F, I/M e espelhos |
| Validar data somente após estimativa | Data inválida com vaga, sem medida e com amostra válida |
| Conservar limite na segunda tentativa | Primeira recusa, segunda cheia com estimativa acima do limite ou sem medida |
| Tentar outra pista fora | Recusa seguida de fora, ilegível ou data inválida |
| Descartar primeiro motivo | Dupla recusa com motivos distintos |
| Coletar no host antigo | Segunda tentativa com ID válido, inclusive rc255 |
| Reusar sondagem antiga | Outra pista muda de disponibilidade entre pedidos |
| Aplicar regra comum ao pouso/ACORDA | Selos preservados de ambas acima do limite | [nao verificado]

Os mutantes existentes de ID/rc SSH, host, repetição do vermelho e queda após aceite permanecem em `bin/tests/test_suite_rota_pista.sh:753-756,806-809,830-858` e `bin/tests/test_suite_pista_c16.sh:341-350,388-405`. Nenhum selo foi executado, conforme a restrição de somente leitura.

## 19/12 20:49 · sessao 42ee7d7eeb1f · - · - · origem=Ronald (tmux)

**Leis herdadas:** LEI-AKITA 1–11 e 13, `CLAUDE.md:8-45`; ROTA-PISTA3, ROTA-PISTA-PRIMEIRO e DESENHO-SEIS, `app/docs/PROMPTS.md:3253,3425-3426,3435`; proteção de pouso, ACORDA e vermelho real, `app/docs/PROMPTS.md:3431,3453,3462`; PECA-E-PISTA e cancelamento de volta superada, `app/docs/PROMPTS.md:3906`, `app/docs/BACKLOG.md:3389`; PISTA-PESO, `app/docs/CORTES.md:801`, `app/docs/BACKLOG.md:2919`; precedência, `app/docs/CORTES.md:829-830`; ENTRADA-DE-OBRA, `CLAUDE.md:233-238`, `app/docs/CORTES.md:854-855`; espera em fundo, `app/docs/PISTA.md:63-66`, `.claude/skills/raias-e-pouso/SKILL.md:58-63`; contrato e efeito real, `app/docs/PISTA.md:174-179`, `.claude/skills/raias-e-pouso/SKILL.md:67-72`; pétrea, `CLAUDE.md:293-305`.

**Contrato de entrada:** ping e estado do próprio host, timestamps em segundos epoch, ocupação em quantidade de jobs rodando + fila. Linhas vazias são ignoradas. Linhas não reconhecidas derrubam a elegibilidade. Histórico dos últimos até cinco IDs terminados conforme a ordem retornada pelo estado, sem filtro por obra, SHA, peso ou rc. Só mede recibo inequívoco e datas conversíveis, fim ≥ início. Duração máxima positiva em segundos. Estimativa conservada em meias unidades de segundo. `bin/suite.sh:433-452,496-547,589-606`. Guardas de elegibilidade da cópia permanecem nas rotas comuns. `bin/suite.sh:552-588,607-636,813-832`.

**Perguntas de lei: 0 = abre.** O reforço de ROTA-PISTA-PRIMEIRO admite espera ou VM quando ambas cheias, e o aval V4 fecha a escolha. `app/docs/PROMPTS.md:3426`; `x_1`. Pouso, ACORDA, vermelho real, admissão e conduta de lançamento possuem regras específicas preservadas. `app/docs/PROMPTS.md:3431,3453,3462,3906`, `app/docs/CORTES.md:801`; `x_1`. A espera de 30 minutos do comboio trata da prontidão da outra raia. `app/docs/PISTA.md:33-44`. A espera sem prazo vedada na B3 trata de um lançador específico. `app/docs/CORTES.md:805`. O V4 define expressamente ausência de teto na fila comum. `x_1`. Formato das mensagens, reconsulta e obtenção das métricas são decisões técnicas conforme `.claude/skills/paradas-e-avais/SKILL.md:40-46`. Lacunas de evidência não constituem perguntas de lei. `CLAUDE.md:193-203,219-221`.

Informações consolidadas e enviadas ao agente principal. Nenhum arquivo alterado.

## 19/12 20:47 · sessao f56a95a7d182 · HAIKU-OPERADOR · verificador · origem=Code

RESUMO: verde | proximo: registrar o aval V2 | onde: app/ponto/views.py:1585

## DIVERGÊNCIA (0)

A V2 corrige a divergência apontada na V1. As condições de acesso e a oferta de turnos das últimas 48 horas conferem com o código. Anexo x_3, `app/ponto/views.py:1585-1614`.

## NOTAS

- **HAIKU-OPERADOR:** nome, linha 2917, aval de 18/12, raia PRODUTO, estado registrado e espera pelo 20/20 conferem. `app/docs/BACKLOG.md:2917`, `app/docs/CORTES.md:355`, `app/docs/PROMPTS.md:4019`.
- **Insumo:** caminho, data de 19/12, 24 OPs, 9 casos, 30 perguntas e plano de homologação conferem pelas contagens do anexo x_2. Autoria e conteúdo integral [nao verificado].
- **MSG-0:** pouso em 19/12 às 14:12, commit `e3b107e69`, deploy às 14:12:41 e 21 arquivos conferem. `app/docs/RELATO.md:1649`, `app/docs/BACKLOG.md:2708`, anexo x_2. Confirmação efetiva no aplicativo [nao verificado].
- **Justificar:** ambos os dashboards do colaborador apontam para `abrir_justificativa`. O V2 é o template padrão. `app/templates/core/dashboard_colaborador.html:97`, `app/templates/core/dashboard_colaborador_v2.html:82`, `app/core/views.py:269`.
- **Precisão do formulário:** a justificativa pendente habilita o acesso à tela, mas seu dia não é incluído automaticamente na lista. Se não houver opções, aparece o aviso com link para Abrir chamado. Dias com turno aberto aparecem uma única vez. `app/ponto/views.py:1585-1614`, `app/templates/ponto/justificativa_form.html:17-36`, `app/ponto/tests/test_envio_justificativa_unico.py:648-663`.
- **Avisos/Chamados:** o novo layout pertence à MSG-2 (web-view) e à MSG-3 (Android/iOS). A porta única pertence à MSG-1. O corte permanece registrado, com implantação futura. `app/docs/BACKLOG.md:2708-2709`, `app/docs/CORTES.md:811-816`.
- **RELATO:4:** a linha correspondente na cópia trata da PIRÂMIDE-DOS-JUIZES. O anexo x_2 não apresenta o topo atualizado. A localização viva da pergunta sobre a V1 fica [nao verificado].

## Leis e cortes

Nenhuma incompatibilidade identificada no escopo do registro. O aval preserva o desenho original da HAIKU-OPERADOR, a ordem da fila e a moratória até 20/20. `app/docs/CORTES.md:797`, `app/docs/LEIS.md:140`, `CLAUDE.md:31`.

## PRONTO × PROIBIDO

**Cumprível integralmente.**

- Acrescentar somente o ponteiro e a data à linha existente. `app/docs/BACKLOG.md:2917`, anexo x_1.
- Criar o `PROXIMO.md` informativo. Sua ausência consta do anexo x_2, e a linha proposta não arma execução automática. `bin/acorda.py:44-58`.
- Registrar no PROMPTS e no RELATO, marcando a pergunta anterior como respondida pela V2 quando localizada. `CLAUDE.md:271-275`, `.claude/skills/paradas-e-avais/SKILL.md:52-54`.
- Manter o pacote no caminho já existente, ignorado pelo Git, e incluir os registros documentais no próximo marco. Anexo x_2, `.gitignore:53`, `app/docs/LEIS.md:134`.

## 19/12 20:47 · sessao 3dae9ee28297 · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: resolver o alcance da escrita em competencia entregue | onde: app/escala/services/furos_diarios.py:76

## 1. Dono do dia

A correção consulta a autoridade declarada. `vinculos_dos_dias` carrega inclusive as geradoras que estão fora da janela e delega a escolha a `vinculo_do_dia`. `app/escala/alimentacao.py:362-370`.

No cenário dos testes: [nao verificado]

| Dia | Dono |
|---|---|
| 03 e 04/08 | Vínculo anterior |
| 05 a 07/08 | Vínculo atual |

A premissa confere os IDs das geradoras efetivamente gravadas. `app/escala/tests/test_furos_diarios_vinculo_do_dia.py:83-89`.

**FILA 1 — Órfão de vínculo com ata positiva.** Contraexemplo: célula de 05/08 cuja geradora encerrou em 04/08. A juíza devolve `None`, mesmo existindo outro vínculo vigente. A grade pode continuar apresentando a ata como trabalho. `app/escala/alimentacao.py:281-298`, `app/escala/services/leitor_celula.py:515-553`.

Se o vínculo ativo estiver suspeito, antes o furo desaparecia. Depois, o dia sem dono passa pelo veto e pode ganhar FuroDiario. A passagem está expressamente autorizada pela D2, mas merece prova específica para a geradora fora da vigência, cuja responsabilidade é de cadastro. `x_7_delta.patch:26-28`, `app/escala/services/furos_diarios.py:50-56`, `app/escala/tests/test_escala_vigente_pergunta_a_celula.py:80-86`.

O teste existente cobre 12/08 sem vínculo cadastrado. O caso com geradora inválida e vínculo atual suspeito permanece sem prova dedicada. `app/escala/tests/test_hx_furos_diarios_celula.py:13-30`.

Dias e colaboradores efetivamente sem dono em produção: [nao verificado].

## 2. Escritores e leitores

| Papel | Sítio |
|---|---|
| Escritor único | `app/ponto/portas/celula.py:1877` |
| Chamador do cron | `app/escala/services/furos_diarios.py:98` |
| Chamador pós-vínculo | `app/colaboradores/services/pos_vinculo.py:89-93` |
| Ranking agregado | `app/escala/services/furos_diarios.py:132` |
| Ranking por colaborador | `app/escala/services/furos_diarios.py:177` |
| Quem cobrar | `app/relatorios/views.py:1704-1713` |
| Relatório de pendências | `app/relatorios/views_pend.py:23-26` |
| Auditoria A4 | `app/chamados/management/commands/auditar_invariantes_chamados.py:1411-1430` |
| Lista de deslogados | `app/ponto/services/deslogados.py:92-102` |

**FILA 2 — Classe `apurado` esconde cadastro suspeito.** Contraexemplo: vínculo atual suspeito e dois dias confiáveis do anterior. O colaborador passa a ter classe `apurado`. A classificação da régua atual fica reservada a quem não possui apuração. O relatório de pendências cadastrais pula justamente a classe `apurado`. `app/escala/services/furos_diarios.py:277-282`, `:300-314`, `app/relatorios/pendencias.py:123-133`.

O campo passa a representar também apuração parcial de uma janela com cadastro suspeito. O brief exclui a revisão desse sítio desta fatia. `x_3_brief.md:15`.

**FILA 3 — Ranking por template continua atribuindo o passado ao ativo.** Os furos recuperados de 03 e 04/08 serão agrupados pelo template atual, caso os vínculos tenham templates distintos. Dívida declarada no selo. `app/escala/services/furos_diarios.py:119`, `:155-159`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:221`.

**FILA 4 — Deslogados ficou fora do censo do construtor.** Dois plantões confiáveis inteiramente furados, anteriores à troca para vínculo suspeito, podem agora tornar o colaborador candidato à lista. Satisfeitas as demais condições, o comando encadeado lavra o retrato e abre pauta de supervisão. `app/ponto/services/deslogados.py:105-186`, `app/ponto/management/commands/lavrar_deslogados.py:69-82`, `app/ponto/services/pautas_dos_deslogados.py:63-83`, `app/config/crons.py:1680-1682`.

A necessidade de alterar esse comportamento permanece [nao verificado].

## 3. O próximo cron e a competência exportada

Considerando a ata positiva de cinco dias dos testes: [nao verificado]

| Régua suspeita | Antes do diff | Depois do diff |
|---|---|---|
| Atual | Apaga os cinco dias | Mantém ou cria 03 e 04; apaga 05 a 07 |
| Anterior | Grava os cinco dias | Apaga 03 e 04; mantém ou cria 05 a 07 |

`x_7_delta.patch:26-28`, `app/escala/services/furos_diarios.py:36-56`, `app/ponto/portas/celula.py:1890-1904`.

**BLOQUEIA 1 — Alteração de FuroDiario em competência entregue.**

Contraexemplo concreto de código:

- Empresa com corte 21, cron em 22/08 e competência de agosto já exportada, ainda sem tranca. A entrega e a tranca possuem predicados independentes. `app/ponto/janelas.py:22-45`, `app/ponto/services/fechamento.py:1844-1851`, `app/folha/models.py:174-188`.
- O cron inclui a competência anterior porque consulta somente `competencia_trancada`. `app/escala/services/furos_diarios.py:72-77`.
- Nesse estado, o diff permite criar os furos confiáveis de 03 e 04/08 ou apagar os suspeitos de 03 e 04/08, conforme o cenário. A porta executa a alteração. `app/escala/services/furos_diarios.py:98-108`, `app/ponto/portas/celula.py:1892-1904`.

Classifico como bloqueio pelo critério explícito de alcance da escrita em competência exportada. O conteúdo do TXT é produzido pela apuração do fechamento, e a retenção consulta o espelho. `app/folha/views.py:203-210`, `app/folha/export.py:1096-1101`. Alteração efetiva de dinheiro ou do TXT já entregue: [nao verificado].

O dado fornecido contém apenas as contagens da sombra de outubro, novembro e dezembro. PKs, datas individuais, estado das exportações e estoque a apagar ou criar: [nao verificado]. `x_3_brief.md:9`.

## 4. Busca do dono

Acesso por chave em `donos[(colab.pk, dt_)]` é seguro para a grade real. A carga inclui cada data que passa pelos mesmos limites usados no laço, e o carregador devolve uma entrada para cada par solicitado, inclusive com valor `None`. `app/escala/services/furos_diarios.py:36-50`, `app/escala/alimentacao.py:362-370`.

Nenhum `KeyError` demonstrado nesse caminho.

## 5. Portas e mutantes

Os cinco testes usam objetos reais, geração pela porta e lavra delegada à porta da célula. A ata e os valores da régua são preparados pela fixture. O teste de persistência chama `apurar(empresa)` e atravessa `gravar_furos`. As duas medições de SQL executam as funções reais por `wraps`. `app/escala/tests/test_furos_diarios_vinculo_do_dia.py:37-81`, `:109-144`, `app/escala/models.py:1979-1989`.

| Mutante | Mordida semântica conferida por leitura |
|---|---|
| M1 | Atual suspeito elimina indevidamente 03 e 04 |
| M2 | Vínculo único suspeito devolve cinco linhas |
| M3 | Anterior suspeito elimina indevidamente 05 a 07 |

`app/escala/tests/test_furos_diarios_vinculo_do_dia.py:91-107`.

O placar fornecido registra controle verde e morte dos três mutantes pelos testes esperados. `x_4_placar.txt:1-5`. Tracebacks e asserções exatas das falhas em execução: [nao verificado]. [nao verificado]

A volta fornecida registra 20.949 testes, zero vermelhos, zero fora da catraca e Ruff zero. `x_5_volta.txt:1`. [nao verificado]

## 6. Classes recorrentes de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | Nenhum novo no diff. `app/escala/alimentacao.py:370` |
| Derivação paralela | Contagem continua delegada. `app/escala/services/furos_diarios.py:12-16` |
| Relógio fora da borda | Teto de ontem preservado no cron. Pós-vínculo inclui hoje pela borda explícita existente. `app/escala/services/furos_diarios.py:26`, `:108`, `app/colaboradores/services/pos_vinculo.py:62-63`, `:89` |
| Selo sem mordida | Selo estrutural acusa M1 e os testes comportamentais acusam M1, M2 e M3. `x_4_placar.txt:3-5`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:362-371` |
| Órfão | FILA 1 |
| Campo com dois significados | FILA 2 |

**Condição para liberar:** resolver a escrita sobre competências entregues e certificar sua fronteira com a autoridade `competencia_entregue`. `app/folha/export.py:668`, `app/escala/services/furos_diarios.py:76`.

## 19/12 20:47 · sessao aa27f89be9c6 · APP-MENSAGENS-MSG-0 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: comprovar a montagem dos RED pelos produtores e medir consultas | onde: app/ponto/services/justificativa.py:228

### 1. Chamadores e retorno

| Chamador | Tratamento do retorno |
|---|---|
| Aprovação individual | Descarta o retorno. `app/ponto/services/justificativa.py:408` |
| Aprovação em lote | Descarta o retorno e incrementa a quantidade de justificativas aprovadas. `app/ponto/views.py:1826-1827` |
| Materialização | Soma o inteiro à cascata e publica o total na auditoria e na mensagem. `app/ponto/services/justificativa.py:754-763` |

O Resolver transmite a mensagem da materialização. Nenhum dos três chamadores reduz o inteiro a booleano. `app/ponto/services/veredito_celula.py:345-346`

### 2. Alcance do encerramento

O novo alcance compreende cobranças vivas `turno_aberto` e `batida_ausente`, do mesmo colaborador, dia canônico e justificativa, independentemente do módulo e estado da origem. `app/ponto/services/justificativa.py:16-26,224-232` e `app/chamados/catalogo/modulos.py:83`

- Outro dia, outra justificativa e envelope posterior ficam fora pelo filtro do laço.
- Irmã respondida sem consumo e justificativa alheia pendente continuam protegidas pela unidade de retratação. `app/chamados/reconciliador.py:442-468,591-606`
- A justificativa aprovada regulariza a premissa antes da inspeção dos marcos faltantes. Portanto, uma cobrança que ainda nomeia outra batida pode encerrar. Essa precedência já existe no juiz e na grade, que dispensa os marcos faltantes do dia justificado. `app/chamados/models.py:1367-1389` e `app/escala/utils.py:1382-1387`

**FILA 1 — Divergência de data na cascata preexistente.** O controle de R7 possui célula em D+1 e contexto em D. Se submetido à materialização de D, entraria na cascata pelo contexto, embora esteja corretamente excluído do novo laço pelo dia canônico. A existência desse formato em produção é [nao verificado]. `app/ponto/tests/test_aprovacao_alcanca_cobranca_viva.py:54-68` e `app/ponto/services/justificativa.py:235-247,742-754`

### 3. Duplicação e instância velha

A consulta do laço ocorre após a retratação da origem e seleciona somente vivos. Caso um signal encerre outro chamado depois de carregada a consulta, `reconciliar` relê seu estado no banco antes de decidir. O motor recusa nova retratação de terminal. `app/ponto/services/justificativa.py:22-26,224-232`, `app/chamados/models.py:727-730,788-808` e `app/chamados/catalogo/motor.py:111`

A cascata também relê o estado antes de encerrar. `app/chamados/models.py:1830-1846`

**FILA 2 — Tentativa redundante sobre a origem retida.** Uma origem `batida_ausente`, viva, apontando para J e retida por J2 pendente, recebe uma tentativa como origem e outra no laço. Ambas retornam falso. A auditoria deduplica a retenção, porém as consultas se repetem. `app/ponto/services/justificativa.py:225-231` e `app/chamados/reconciliador.py:591-596,509-513`

### 4. Travas

A ordem permanece Colaborador → Disputas abertas → Chamados → Justificativa na entrada das três portas. A trava inicial já abrange todos os vivos, incluindo os novos alvos do laço. `app/ponto/services/justificativa.py:281-335,689-691` e `app/ponto/views.py:1781-1784`

A retratação reutiliza o mesmo universo de travas antes de consultar a retenção. A rejeição de justificativas pendentes trava essas linhas depois dos chamados. `app/chamados/reconciliador.py:578-593,662-664` e `app/ponto/services/justificativa.py:478-484,572`

Deadlock novo demonstrado [nao verificado].

### 5. Folha

O abono já decorre do status aprovado da justificativa. O fechamento mensal consome `datas_justificadas`, e a grade preserva batidas reais. `app/ponto/services/fechamento.py:897-902` e `app/escala/utils.py:1382-1387`

O encerramento pode disparar julgamento da célula e, pela lavra, recálculo mensal. `app/chamados/signals.py:233-241` e `app/ponto/portas/celula.py:1557-1577`

A retratação conserva a cerca sobre escritas de perguntas de competências entregues. A proteção específica do recálculo mensal depende de `GUARDA_COMPETENCIA`. `app/chamados/reconciliador.py:599-603` e `app/ponto/services/fechamento.py:39-53,1106-1131`

Alteração efetiva de dinheiro ou competência exportada [nao verificado].

### 6. Custo no lote

| Situação da justificativa | Consultas adicionais |
|---|---|
| Sem origem | Zero. `app/ponto/services/justificativa.py:209-210` |
| Origem envelope | Zero consultas de seleção adicionais frente ao HEAD. `x_1_diff.patch`, primeiro hunk |
| Outra origem, sem cobrança elegível | Uma consulta de seleção, com célula carregada junto. `app/ponto/services/justificativa.py:22-26,228-231` |
| Outra origem, com cobrança elegível | Uma consulta de seleção mais as consultas de cada retratação. `app/chamados/reconciliador.py:578-599` |

Chamados sem data forte podem provocar consultas adicionais no juiz do dia. O total SQL por justificativa permanece [nao verificado]. `app/chamados/juizes.py:131-141`

### 7. RED e mutantes

**FILA 3 — Proveniência das montagens.** R1 e R5 injetam deliberadamente célula em D e contexto em D+1 para escapar da cascata. R7 cria diretamente uma justificativa com origem GPS e liga manualmente as cobranças. Os POSTs e a função observada são reais. A produção desses formatos pelos emissores permanece [nao verificado]. `app/ponto/tests/test_materializar_saida_caracterizacao.py:199-229,249-273,305-324` e `app/ponto/tests/test_aprovacao_alcanca_cobranca_viva.py:54-68`

R6 tem respaldo no caminho de reenvio que conserva a origem histórica e liga a nova cobrança. O teste anterior R13 já exercita esse caminho pelo envio real. `app/ponto/services/justificativa.py:128-183` e `app/ponto/tests/test_envio_justificativa_unico.py:387-428`

| Mutante | Falha esperada compatível com x_4 |
|---|---|
| M1 | Tipo booleano ou quantidade incorreta. `app/ponto/tests/test_materializar_saida_caracterizacao.py:271-273,323-324` |
| M2 | R1/R5, total reduzido a um. `app/ponto/tests/test_materializar_saida_caracterizacao.py:323,424` |
| M3 | R3/R7, tentativa retida contabilizada. `app/ponto/tests/test_materializar_saida_caracterizacao.py:380` |
| M4 | R2, cobrança sobrevivente ao envelope terminal. `app/ponto/tests/test_materializar_saida_caracterizacao.py:347-361` |
| M5/M6 | R4, total da cascata incorreto. `app/ponto/tests/test_materializar_saida_caracterizacao.py:397` |
| M7 | R6/R7, cobrança permanece viva. `app/ponto/tests/test_aprovacao_alcanca_cobranca_viva.py:26-104` |
| M8 | R7, origem GPS permanece viva ou falta a trilha de retenção. `app/ponto/tests/test_aprovacao_alcanca_cobranca_viva.py:85-104` |

O placar fornecido é compatível com essas previsões. A asserção exata que falhou em cada execução, particularmente o `ERROR` de M8, permanece [nao verificado].

### 8. Classes de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | A seleção reutiliza catálogo e juiz do dia. `app/ponto/services/justificativa.py:16-26` |
| Segundo escritor | Retratação delegada ao escritor existente. `app/chamados/reconciliador.py:647-670` |
| Relógio fora da borda | Testes congelam o instante antes do fim do turno. `app/ponto/tests/test_materializar_saida_caracterizacao.py:171-194` |
| Derivação paralela | Contagem proveniente do retorno de cada retratação. `app/ponto/services/justificativa.py:224-232` |
| Selo sem mordida | x_4 informa oito mutantes mortos. Motivos exatos [nao verificado]. |
| Campo com dois significados | Origem histórica e ponteiro de resposta conservam papéis distintos. A divergência entre data canônica e contexto consta na FILA 1. `app/ponto/services/justificativa.py:163-183,228-229,242-243` |

**Volta informada:** 20.954 testes, zero vermelhos, zero fora da catraca e ruff zero (`x_5_volta.txt:1`). Execução independente [nao verificado]. [nao verificado]

_5263 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
