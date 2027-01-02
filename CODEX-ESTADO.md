# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 03:54** · publicado em **02/01/2027 03:54** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 03:54 · sessao 224e163e8637 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: RED, mutantes, suíte e sombra | onde: app/folha/export.py:91

## 1. Decisões do pedido

| Decisão | Resultado | Prova |
|---|---|---|
| A-1 | Cumprida. Oito delegações, autoridade intacta conforme x_3. | `app/ponto/turnos.py:3012` |
| A-2 | Cumprida. Filtros particulares, efeitos e ordenações preservados. | `app/ponto/turnos.py:2733,2752,2771,2973,3084,3615` |
| A-3 | Cumprida. A seleção adicional produz expansão vazia. | `app/folha/export.py:91,113,115` |
| A-4 | Cumprida. Tipo sem permissão de permanecer aberto continua valendo pelo dia inicial. | `app/ponto/turnos.py:3016` |
| A-5 | Cumprida pelo diff fornecido. Nenhum juiz novo. | `app/core/juizes.py:199,200` |
| A-6 | Cumprida. Preservado o corte Ronald sobre desempate. | `app/ponto/turnos.py:2748,2758,2761,3610` |

## 2. Equivalência dos oito leitores

Sejam `S` o início da ausência, `E` seu fim, `I` e `F` as pontas da janela, e `O` a condição de ausência indeterminada sem fim.

O predicado central é:

`S <= F AND (S >= I OR E >= I OR O)`

Sete predicados antigos são algebricamente equivalentes a ele. A Folha exigia adicionalmente fim nulo no ramo `S >= I`. A diferença ocorre exatamente quando **`I <= S <= F` e `E < I`**, conforme x_3 e `app/ponto/turnos.py:3016`, `app/folha/export.py:91`.

Na tabela, `=` significa resposta preservada, `Δ` significa seleção nova, e `—` indica janela incompatível com a interface do leitor.

| Leitor | Dia único | Fim válido | Indeterminado | Invertida | Janela de um dia | Janela invertida |
|---|---|---|---|---|---|---|
| `ausencias_do_periodo` | = | = | = | = | = | = |
| `ausencia_cobre` | = | = | = | = | = | — |
| `afastamentos_no_dia` | = | = | = | = | = | — |
| `ausencias_sobrepostas` | = | = | = | = | = | = |
| `ausencias_vigentes` | = | = | = | = | = | = |
| `ausencias_na_janela` | = | = | = | Δ | Δ se `S=I=F` e `E<I` | = |
| `_ausencias_da_janela` | = | = | = | = | = | = |
| `absenteismo` | = | = | = | = | = | — |

Provas das linhas e respectivos consumidores:

| Consulta | Consumidor |
|---|---|
| `app/ponto/turnos.py:2752` | Efeito da ausência, `app/ponto/services/efeito_ausencia.py:47` |
| `app/ponto/turnos.py:2771` | Cobrança, `app/chamados/juizes.py:566` |
| `app/ponto/turnos.py:2973` | Afastados, `app/colaboradores/services/situacao_exibida.py:49` |
| `app/ponto/turnos.py:3084` | Portas de lançamento, `app/ponto/services/ausencia.py:578` |
| `app/ponto/turnos.py:3615` | Lista e robô, `app/ponto/views.py:2244`, `app/api/views_mensageria.py:754` |
| `app/folha/export.py:91` | Parcelas e dias da Folha, `app/folha/export.py:151,225` |
| `app/ponto/precedencia.py:295` | Calendário e recusas, `app/ponto/precedencia.py:321,348` |
| `app/relatorios/views.py:206` | Agregação do absenteísmo, `app/relatorios/views.py:212-224` |

Particularidades verificadas:

- Sem fim, `afastamento_inss` pertence ao conjunto indeterminado do catálogo padrão. Os demais tipos seguem sua classificação vigente, inclusive maternidade. `app/ponto/catalogo/ausencias.py:89-104,435`
- Na janela invertida (`I>F`), um intervalo fechado ainda pode ser selecionado se `S<=F` e `E>=I`. Um indeterminado pode ser selecionado se `S<=F`. Isso já ocorria antes. `app/ponto/turnos.py:3016`
- A Folha já selecionava registros invertidos cujo fim fosse igual ou posterior ao início da janela. A mudança alcança somente o subconjunto demonstrado acima. `app/folha/export.py:91`, x_3.

## 3. Caminho da Folha

Existem dois consumidores diretos de `ausencias_na_janela`. Ambos passam por `datas_no_periodo`. `app/folha/export.py:151,155,225,226`

| Destino | Prova de que a ausência invertida nada acrescenta |
|---|---|
| TXT | A expansão vazia não produz parcelas nem datas para o bloco de falta. `app/folha/export.py:115,236,924-929` |
| Fechamento | O mapa de minutos permanece vazio. `app/ponto/services/fechamento.py:1182-1184` |
| Espelho | Os dias decididos e faltas saem das parcelas expandidas. `app/relatorios/cartao_pela_celula.py:335,339,430` |
| PDF | Consome o espelho e seus totais. `app/relatorios/pdf_espelho.py:240,292,479` |
| Prévia | Consome a classificação do export, cujo teste de falta usa `datas_falta`. `app/folha/previa.py:45`, `app/folha/export.py:1174,1253` |
| Telas | O espelho aplica os mesmos totais da Folha. `app/ponto/services/espelho.py:1402`, `app/ponto/views.py:166` |
| DSR | O fechamento recebe o DSR do resultado do motor. `app/ponto/services/fechamento.py:1381-1383` |

Nenhum consumidor direto encontrado transforma a nova linha selecionada em um dia, minutos, DSR ou texto adicional. A expansão termina vazia em `app/ponto/turnos.py:3051-3057`.

## 4. Consultas, ordem e efeitos

A construção de `Q` continua composável. A chamada singular mantém `first()` e desempate por `-data,-pk`. A sobreposição mantém `data,pk`. A Folha e a precedência mantêm `data`. Nenhum `distinct` foi removido no diff fornecido. `app/ponto/turnos.py:2751,2772,3084`, `app/folha/export.py:91`, `app/ponto/precedencia.py:296`

Os efeitos de aprovação para folha e de ausência não rejeitada para cobrança continuam em `app/ponto/turnos.py:2733-2742`.

Não há consulta adicional introduzida pela delegação. A quantidade efetivamente executada permanece [nao verificado].

## 5. Plano da consulta

O índice `ausencia_data_idx` continua disponível, assim como a restrição parcial de unicidade por colaborador, tipo e data. O limite `data__lte` permanece presente e passa a ser uma conjunção explícita fora do `OR`. `app/ponto/models.py:867-876`, `app/ponto/turnos.py:3016`

Índice efetivamente escolhido, custo e tempo de execução [nao verificado].

## 6. Os três lugares fora da conta

| Lugar | Pergunta |
|---|---|
| `app/ponto/services/cartorio.py:414` | Houve fato novo na ausência dentro de determinado intervalo de tempo? O recorte ignora indeterminadas iniciadas anteriormente. **Fila 1**, divergência preexistente na seleção. |
| `app/ponto/services/dia_decidido.py:618` | Houve decisão humana naquele dia, inclusive rejeitada? A expansão considera o fim ou o próprio dia inicial. Pergunta distinta. `app/ponto/services/dia_decidido.py:598,624-629` |
| `app/ponto/services/vigia_ausencia_veredito.py:48` | Pré-seleção de candidatas para auditoria. Aceita qualquer ausência sem fim e depois confirma pelo juiz. Exclui uma invertida no próprio dia inicial. **Fila 2**, divergência preexistente na pré-seleção. `app/ponto/services/vigia_ausencia_veredito.py:48,53-55` |

Os três ficaram fora dos nove endereços enumerados expressamente no aval x_2.

## 7. RED e relógio

| Teste | Motivo esperado da falha na BASE | [nao verificado]
|---|---|
| Sete leitores | Os filtros antigos ignoram o juiz substituído por `Q(pk__in=[])`. `app/ponto/tests/test_ausencias_vigentes.py:96-104` |
| Absenteísmo | A consulta antiga continua encontrando a ocorrência com o juiz substituído. `app/folha/tests/test_falta_coberta_por_abono.py:279-287` |
| Registro invertido | A BASE exclui a linha de 25/12 com fim em 20/12 da competência iniciada em 21/12. `app/folha/tests/test_r8_datas_invariantes.py:57-67`, `app/colaboradores/models.py:46` |
| Matriz | Caracterização das respostas preservadas e das duas bordas inclusivas. `app/ponto/tests/test_ausencias_vigentes.py:106-132` |

Os testes de relatório e de registro invertido congelam o relógio. O teste de delegação usa datas fixas. A preparação preexistente da classe ainda aciona sinais que consultam o relógio, sem dependência demonstrada nas asserções novas. `app/folha/tests/test_falta_coberta_por_abono.py:28`, `app/folha/tests/test_r8_datas_invariantes.py:55`, `app/ponto/tests/test_ausencias_vigentes.py:20,96,106`, `app/ponto/signals.py:158`

Resultados reais dos RED e mutantes [nao verificado].

## 8. Mensagem do commit [nao verificado]

Nenhuma frase falsa demonstrada no escopo dos oito leitores. A exceção descrita corresponde à seleção adicional da Folha, cuja expansão é vazia. `app/folha/export.py:91,113-115`, `app/ponto/turnos.py:3051-3057`

Igualdade financeira em produção [nao verificado].

## 9. Tetos

Recontagem das entradas do diff x_3:

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/ponto/turnos.py:2745` | 9 | |
| `app/folha/export.py:86` | 3 | |
| `app/ponto/precedencia.py:43` | 2 | |
| `app/relatorios/views.py:203` | 2 | |
| `app/ponto/tests/test_ausencias_vigentes.py:86` | | 56 |
| `app/folha/tests/test_r8_datas_invariantes.py:55` | | 21 |
| `app/folha/tests/test_falta_coberta_por_abono.py:279` | | 11 |
| `app/ponto/tests/test_cadastro_futuro_sem_banco.py:154` | | 1 |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:1266` | | 1 |
| **Total** | **16/40** | **90/90** |

**Fila 3.** O x_4 apresenta contagem detalhada inexata e omite dois arquivos de suporte de testes, adicionais à lista do pedido. As duas alterações preservam a avaliação dos predicados nos simuladores, sem retirar asserções. O total permanece dentro do teto. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:154`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1266`

**Pendente para o pouso:** suíte, mutantes, comparação em sombra e quantidade de registros invertidos em produção [nao verificado]. [nao verificado]

## 02/01 03:54 · sessao a163ef6a52de · - · - · origem=Ronald (tmux)

- **FERI-06 — FECHAR.** A opção ainda grava `Ausencia.hora_extra_100`, sem leitor de cálculo da ausência. Exemplo hipotético, 01/01/2027, 06h–18h, ciclo 12x36: checkbox marcado grava `True`, juiz da dobra responde `False`. Dano financeiro [nao verificado]. `app/ponto/views.py:2562,2614`, `app/core/juizes.py:324,515`, `app/ponto/motor_calculo_v2.py:1028,4118,4189`. Teto 0 voltas.
- **FERI-07 — JA FAZ.** A cópia sem clamp existe, mas os três chamadores passam pelo clamp do juiz. Em 28/12/2026 às 09h, corte bruto 31, a função isolada daria 12/2026, juiz e porta real dão 01/2027. `app/chamados/management/commands/arquivar_competencia_encerrada.py:75,178,234,255,283`, `app/ponto/janelas.py:48–74`. Teto 0.
- **FERI-08 — JA FAZ no caso declarado.** Os dois endpoints entregam o fallback civil explicitamente rotulado, preservado pelo consumidor. `app/docs/LEIS.md:186`, `app/api/views_mensageria.py:739–770,900–946`, `mensageria/nucleo/ferramentas.py:1095–1106,1127–1138`. Borda possível com corte bruto zero, ou empresa inativa de corte divergente incluída no agregado. Caso real [nao verificado]. Teto 0 até medida.

As sondas ORM de leitura, modelos e distinção entre datas de início e dias cobertos foram enviadas ao responsável pela consolidação. Todos os impactos de dezembro e janeiro permanecem [nao medido].

## 02/01 03:54 · sessao 010cb257c5f7 · - · - · origem=Ronald (tmux)

- **934 — QUARENTENA:** desenho vigente permanece pendente. O código silencia chamados individualmente por 30 dias, sem janela de quarentena por colaborador. Vencido o véu, o badge inclui o chamado e a lista pode excluí-lo como histórico. FATIA DA CENTRAL/PIRÂMIDE, com ESPERA ! para entidade e migration. `app/docs/CORTES.md:855-859`, `app/chamados/services/painel.py:192-194`, `app/chamados/services/verbos.py:43-51`, `app/chamados/services/silencio_isentos.py:20-58`.
- **1257 — JA FAZ:** o dia inteiro passa pela guarda de geometria e sofre rollback se aumentarem turnos sem par. A recusa indica a porta existente de lançar o par completo. `app/chamados/services/passivo_validado.py:584-669`, `app/chamados/catalogo/recusa.py:78-84`.
- **1306 — JA FAZ:** prévia e envio consultam a mesma função, que exclui competência paga e chamado sem data. `app/chamados/views_cobrar.py:173-237`, `app/chamados/services/cobranca_folha.py:39-76`.
- **1309 — JA FAZ:** ambas as ferramentas existem e consultam os juízes. Os grupos atuais incluem E, sem leitura; comparar diretamente com os quatro grupos históricos produziria números incompatíveis. `app/folha/fora_da_folha.py:100-119`, `:200-316`, `:327-390`.

Sondas detalhadas e medidas históricas encaminhadas ao agente principal. Produção 12/2026 e 01/2027 [nao medido].

## 02/01 03:54 · sessao 1c7530f29dfa · - · - · origem=Ronald (tmux)

- **FERI-09 — FECHAR.** Cópia viva em `app/colaboradores/views.py:602-606`. POST inválido `0`, em 02/01 às 10h, grava corte 2. O juiz devolveria 21, logo 02/01 seria competência 01/2027 em vez de 02/2027 (`app/ponto/janelas.py:48-75`). A tela só aceita 1–28 (`app/templates/colaboradores/empresa_form.html:53-55`). A porta protege competências entregues (`app/colaboradores/services/estrutura.py:30-61,88-105`). Cura já descrita em 24/09 (`app/docs/RELATO-ARQUIVO.md:16280`). Impacto [nao medido], POST original não é recuperável depois do clamp. Triagem `Colaborador.objects.filter(empresa__dia_inicio_competencia=0)` (`app/colaboradores/models.py:46,323`). Teto 0. Cruza PIRÂMIDE e arquivo da PILULA (`app/core/juizes.py:518`, `app/docs/CORTES.md:5130`, `app/colaboradores/views.py:1513`).
- **FERI-10 — JA FAZ.** O SLA segue o juiz e o cron também (`app/ponto/views.py:1748-1760`, `app/ponto/management/commands/alertar_justificativas_sla.py:10,18-20`). O trecho restante conta outro indicador, Backlog +7d (`app/ponto/views.py:1765-1768`, `app/templates/ponto/fila_justificativas.html:52-55`). Justificativa de esquecimento de entrada de 31/12 às 10h, em 02/01 às 10h, tem SLA estourado=1 e backlog=0, ambos corretos (`app/ponto/catalogo/justificativas.py:21-41`). Cura de 23/09 deixou expressamente o backlog como pendência TT3 (`app/docs/RELATO-ARQUIVO.md:16362`). Impacto [nao medido]. Sonda `Justificativa.objects.filter(status='pendente').select_related('colaborador__empresa')`, estratificando pela `janela_atual(j.data_turno,j.colaborador.empresa)[1]`, contando pessoas e pares pessoa-data em cada conjunto de prazo e backlog (`app/ponto/models.py:162-205`). Teto 0.
- **FERI-11 — FATIA DE PIRÂMIDE / ESPERA PALAVRA.** Ainda vivo e decide sozinho, `app/ponto/management/commands/escalonar_chamados_supervisao.py:24-26,33,166-180`. F9 segue SEM_JUIZ (`app/core/juizes.py:378,520`). Cura documentada em 24/09: hora local e feriados nacionais pelo juiz `eh_feriado`, sem município (`app/docs/RELATO-ARQUIVO.md:16279`, `app/core/feriados.py:101-105`). Cura física no lote 3 [nao verificado]. Em 25/12 às 10h local, 240 minutos de atraso, hoje N4=1, cura=0 se feriado nacional cadastrado. Em 28/12 às 16h local, se não feriado, hoje N4=0, cura=1, pois UTC=19h (`app/config/settings/base.py:95-97`). Impacto [nao medido]. Sonda `ChamadoColaborador.objects.filter(area='supervisao',modulo_origem='disputa_supervisao',contexto_json__has_key='escalado_n4_comercial').select_related('colaborador__empresa')`; converter o carimbo com `timezone.localtime(datetime.fromisoformat(...))`, selecionar competência por `janela_atual`, contar pessoas e pares pessoa-data cujo carimbo não satisfaz `weekday()<5 and 8<=hour<18 and not eh_feriado(date())` (`app/chamados/models.py:52-83`). Atrasos sem carimbo histórico não são integralmente verificáveis. Corte PIRAMIDE-VOLTA-3112-0750 mantém P4 fechada e exige palavra para consertos (`app/docs/CORTES.md:4693-4714`), emenda só retira data do reset da P3 (`app/docs/CORTES.md:4828`). Pergunta: autoriza integrar a cura já descrita de janela comercial à PIRÂMIDE? Teto 0 até palavra.

## 02/01 03:54 · sessao 2431615d7cda · - · - · origem=Ronald (tmux)

- **O131 — JA FAZ.** Carregador único, singular e lote, com seleção pelo vínculo do dia. `app/escala/alimentacao.py:111-195`, `app/ponto/turnos.py:2557-2584`. 
- **O191 — JA FAZ.** Palavra sem número e zero declarado. O caso col250 de 29/09 foi posteriormente corrigido na geometria para 240 minutos. `app/ponto/services/dia_decidido.py:232-241`, `app/escala/utils.py:2230-2248`, `app/escala/tests/test_montador_realizado_pela_autoridade.py:175-205`.
- **O207 — JA FAZ.** Terceira opção declarada, idempotência e fechamento de sobreposição pela porta existente. A tranca deixou de barrar o ato de cadastro, permanecendo o piso e a guarda da regeneração lavrada. `app/colaboradores/views_fase.py:79-98`, `app/colaboradores/services/vinculo.py:75-98`, `:149-166`, `:263-304`, `app/ponto/portas/celula.py:255-258`.

Teto zero para os três. Medições atuais de produção [nao verificado]. Consultas e referências detalhadas encaminhadas ao agente principal.

## 02/01 03:54 · sessao dc18eafd30fe · - · - · origem=Ronald (tmux)

- **O166 — JA FAZ.** L-101 e corte do papel prazo (`app/docs/LEIS.md:129`, `app/docs/CORTES.md:743`). Dívida histórica 27, tupla atual vazia (`app/config/crons.py:2193-2258`). Sonda `len(juizes_por_varredura())` (`:2520`), pessoas/dias inaplicáveis. Prazo de arquivo de 30 dias é carimbo futuro (`app/chamados/catalogo/motor.py:84`, `app/chamados/services/arquivo.py:118`).
- **O168(1) — FECHAR.** Guarda ainda específica de pais `disputa_supervisao` (`app/chamados/models.py:755-765`), sem dano novo provado. Sonda de pais de outras categorias com `perguntas_que_seguram_csf(ch)` (`app/ponto/supra_juiz.py:785`) e disputa vinculada.
- **O168(2) — LISTA AO DP.** Guarda mantém `ignorar_tranca=True` (`app/ponto/supra_juiz.py:759`). Quatro casos históricos, lista vazia em 20/12 pelo anexo. Sonda real `competencia_trancada.medir(empresa_id,mes,ano)['decidir_pelo_dp']` (`app/chamados/services/competencia_trancada.py:66-139`).
- **O168(3) — JA FAZ.** L-130 exige instante e texto (`app/docs/LEIS.md:153`), juiz `app/chamados/juizes.py:1772`, validadores `app/chamados/services/validacao.py:785,1046`. Sonda de `PerguntaDisputa` com `respondida_em__isnull=True`, `not texto_vazio(p.resposta_colab)` e `data_evento` no mês (`app/chamados/models.py:3047-3077`).
- **O168(4) — LISTA AO DP.** Fix A permanece (`app/chamados/reconciliador.py:657-663`). 345 julgadas em 13/11, nominal col566 29/11 #42052/justificativa #3938 no anexo. Aviso antes do ato. Sonda chamados vivos de `FURO_MODULES` com célula do fato, `pode_executar_csf(...)` e `pendentes_do_vinculo([ch])` (`app/chamados/reconciliador.py:1813-1846`, `app/ponto/services/justificativa.py:501-531`). Horário [nao verificado].
- **O168(5–8) — FECHAR.** Função removida (`app/chamados/juizes.py:3041`, L-111); referência documental antiga (`app/docs/CORTES.md:880`), leitor atual (`app/colaboradores/services/desligamento.py:310`); aval item4 no relato (`app/docs/RELATO-ARQUIVO.md:46406`), linha própria em CORTES [nao verificado]; autoridade do veredito registrada (`app/core/juizes.py:319`) e citada em `app/docs/JUIZES.md:118`.
- **O170 — absorvida.** C1 admin somente leitura (`app/core/admin.py:72-79`, `app/ponto/admin.py:38`, `app/escala/admin.py:32`, `app/colaboradores/admin.py:58,73`). C2 atomic e trava por pessoa (`app/chamados/models.py:930-1005`); 04/10, quatro grupos e 13 chamados em até 1s. C3 cartório antes do reconciliador (`app/ponto/signals.py:169,246-257`). C4 outbox (`app/escala/models.py:2149-2175`, `app/chamados/reconciliador.py:1654`), corte `app/docs/CORTES.md:858`. Sonda pendências `EventoCelula.objects.filter(data__range=(a,b),processado_em__isnull=True).values_list('colaborador_id','data').distinct()`. Os 12 ganchos foram absorvidos na migração de varredura (`app/docs/BACKLOG.md:1644,1725`, `app/config/crons.py:2193-2258`), ordem literal individual [nao verificado].
- **O249 — JA FAZ.** Corte corrigido 12/10 (`app/docs/CORTES.md:758`), juiz declarado (`app/core/juizes.py:248-253`), ambas as portas delegam (`app/ponto/management/commands/detectar_par_relampago.py:178,245`). Retratação automática aposentada (`:215-218`), lista do admin reconfere pelo juiz (`app/ponto/services/par_relampago_na_lista.py:229-255`). Sonda `pares_relampago(c,b,(b-a).days)` com `par_completo(...,com_dia=True)` e união com `varrer_pares_embutidos(c,b,(b-a).days,agora=agora)` (`detectar_par_relampago.py:18,153-192`), distinguindo pessoas/dias. Número atual e horário [nao verificado].

Nenhuma obra independente desses itens abre. Teto zero voltas, cruzamentos de eventual cura com PIRAMIDE-DOS-JUIZES em `app/core/juizes.py`, `app/chamados/juizes.py`, `app/ponto/turnos.py` e AEJ/turnos. Corte de arquivo 18/12 determina retorno dos sem prova apenas com caso real (`app/docs/CORTES.md:1094`).

## 02/01 03:54 · sessao 05906d2f004f · - · - · origem=Ronald (tmux)

- **835 — FECHAR.** Risco plausível de cookie de mensagem sobreviver ao logout, sem reprodução em produção. `app/core/views.py:86-91`, `app/core/respostas.py:184`, `app/templates/base.html:328`. Auditoria registra IP, usuário e hora, sem identificação de navegador (`app/core/models.py:349-373`).
- **1259 — JA FAZ.** POST de anexo próprio pendente existente (`app/api/urls.py:83`, `app/api/views.py:3052-3110`). PWA ainda pode devolver HTTP 200 para exceção genérica (`app/ponto/views.py:2774`, `app/core/respostas.py:204`); falha atual e impacto [nao verificado].
- **1322(1) — JA FAZ no histórico e lista.** A gaveta Dados mantém decisão parcial por extensão (`app/templates/ponto/partials/painel_ausencia.html:110`), sobra que espera palavra para AUSENCIAS-UI (`app/docs/CORTES.md:4180`).
- **1322(2) — ESPERA PALAVRA.** HEIC renomeado, sem conversão (`app/ponto/services/ausencia.py:893-927`). Dependência de rebuild registrada (`app/docs/BACKLOG.md:1322`).
- **1326(1–5) — ESPERA PALAVRA**, corte QUADRO-DAS-TELAS de 30/12 (`app/docs/CORTES.md:4180`). Os cinco comportamentos atuais estão em `app/chamados/views_regularizacao.py:26-136`, `app/templates/chamados/regularizacao_editar.html:43-73`, `app/chamados/services/regularizacao_ext.py:61-64`, `:117-126`, `:184-189`, `app/chamados/models.py:5501`. Sonda e exemplos enviados à consolidação.
- **O59 — JA FAZ na emissão e histórico.** Período correto, PDF gravado e recuperável (`app/folha/services/rescisao.py:14-18`, `:89-106`, `app/folha/views_rescisao.py:359-383`). Ficha corrente continua lendo cálculo da competência atual (`app/colaboradores/services/ficha.py:200-210`), dossiê da ficha corrida [nao verificado]. Hash depende do parecer jurídico O58 (`app/docs/BACKLOG.md:1542-1543`).

## 02/01 03:50 · sessao 9102e87f45de · ENTRADA-LOTE76-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma confirmada | onde: [nao verificado]

A leitura da cópia não foi realizada. Os estados, medidas históricas e referências fornecidos no anexo precisam ser confrontados com o código do commit indicado. [nao verificado]

As consultas de produção e as decisões de entrada de obra permanecem [nao verificado].

## 02/01 03:50 · sessao 5f791010a71d · ENTRADA-LOTE73-0201 · leitura · origem=Code

RESUMO: [nao verificado] | proximo: nenhuma confirmada | onde: BACKLOG.md:3405-3415

Recebi as onze linhas do censo. A leitura da cópia e das leis não foi executada. Não há base verificada para classificar as ocorrências, formular sondas com campos reais ou abrir uma obra.

O anexo registra os trechos históricos, mas não contém a contagem de pessoas e dias em produção. Para todos os itens, o impacto permanece [nao medido].

## 02/01 03:00 · sessao 560430d4060a · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: fechar o registro do corte e fixar o fuso do teste | onde: app/docs/PENDENTES_RONALD.json:622, app/chamados/tests/test_porta_chamado_ciclo.py:494

## 1. Decisões do pedido

| Decisão | Veredito | Prova |
|---|---|---|
| U-1 | Cumprida | `app/core/feriados.py:108` |
| U-2 | Cumprida | `app/colaboradores/models.py:1152`, `app/colaboradores/services/uniformes.py:214` |
| U-3 | Cumprida | `app/ponto/management/commands/escalonar_chamados_supervisao.py:25` e `:53` |
| U-4 | Cumprida | `app/core/feriados.py:57` e `:101` |
| U-5 | Condições e carimbos preservados, com ressalva na questão 7. | `app/ponto/management/commands/escalonar_chamados_supervisao.py:100`, `:114`, `:149`, `:188` |
| U-6 | Registro de código cumprido. Fechamento documental pendente. | `app/core/juizes.py:329`, `app/docs/PENDENTES_RONALD.json:622` |
| U-7 | Literal no código cumprido. | `app/core/juizes.py:329` |

**Bloqueio 1.** O item (3) do aval exige retirar o registro aberto em 24/09. Ele continua aberto, assim como FERI-11. Também falta inscrever o corte autorizado em `CORTES.md`, exigido pela trava de juiz novo. O construtor corretamente reservou essa tarefa à sessão, mas o lote ainda precisa dela para pousar. `app/docs/PENDENTES_RONALD.json:622`, `app/docs/BACKLOG.md:3413`, `bin/tests/test_juiz_novo_tem_corte.sh:47` e `:81`.

## 2. Números do mês e do uniforme

A fórmula anterior e a atual são equivalentes para as datas dos dois consumidores. Procurei um contraexemplo nos casos pedidos. `app/core/feriados.py:110`, `app/colaboradores/models.py:1158`, `app/colaboradores/services/uniformes.py:214`.

| Caso | Resultado antes e depois |
|---|---|
| Setembro de 2026, sem feriado | 22 |
| Com feriado nacional em segunda | 21 |
| Feriado no sábado | 22 |
| Dezembro, feriado municipal sem município | 23 |
| Município correspondente | 22 |
| Município diferente | 23 |

Prova dos números esperados em `app/colaboradores/tests/test_dia_util_pelo_feriado.py:27`.

- Estadual desconta somente quando a UF corresponde. `app/core/feriados.py:62`.
- Calendário vazio continua válido e não provoca nova consulta. `app/core/feriados.py:82` e `:111`.
- Uniforme conserva o intervalo `(pedido_em, hoje]` e reutiliza o calendário carregado pelo chamador. `app/colaboradores/services/uniformes.py:215` e `:240`.
- VA exibido no financeiro é calculado pelo valor mensal multiplicado pelos ativos. Sua fórmula também permanece intacta. `app/inteligencia/views.py:83`.

Nenhuma divergência numérica encontrada por leitura. Resultado em produção [nao verificado].

## 3. Fuso do aviso

O único chamador de `_em_janela_comercial` fornece `timezone.now()`. Com `USE_TZ=True`, o instante possui fuso. Não encontrei caminho ativo que entregue `dt` sem fuso. `app/config/settings/base.py:95`, `app/ponto/management/commands/escalonar_chamados_supervisao.py:35` e `:53`.

O cron pertence ao host e dispara nos minutos 02, 07, ..., 57, durante todas as horas. O código registra que o horário local do host correspondia ao de São Paulo em 17/11. O fuso efetivo atual do host é [nao verificado]. `app/config/crons.py:425`, `:2115`, `bin/gerar_estado.py:250`.

A janela comercial agora depende da zona padrão do Django, independentemente do fuso do agendador. `app/ponto/management/commands/escalonar_chamados_supervisao.py:27`.

## 4. Outros leitores

Não encontrei outro consumidor que reproduza integralmente o predicado comercial de `dia_util`. Os candidatos encontrados respondem a outras perguntas.

| Local | Pergunta |
|---|---|
| `app/escala/models.py:1093`, `:1100`, `:1117`, `:1120`, `:1125` | Dia de trabalho conforme a escala. Outra. |
| `app/escala/models.py:1662` | Feriado transforma o dia em folga daquele vínculo. Outra. |
| `app/ponto/motor_calculo_v2.py:1081` | Folga semanal da jornada. Outra. |
| `app/ponto/management/commands/gerar_batidas_smoke_motor.py:143` | Dia de trabalho numa escala simulada. Outra. |
| `app/escala/services/meio_periodo.py:91`, `:172` | Meio período no sábado ou domingo. Outra. |
| `app/ponto/management/commands/fechar_chamados_meio_periodo.py:69` | Seleção de chamados de fim de semana. Outra. |
| `app/config/crons.py:2506` | Compatibilidade com o agendamento do cron. Outra. |
| `app/core/management/commands/pipeline_placar.py:34` | Disparos esperados do cron. Outra. |
| `bin/trava.sh:29` | Janela de deploy financeiro, distinguindo sábado e domingo. Outra. |
| `app/templates/escala/wizard_tipo_escala.html:290` | Cadastro de horários por dia da semana. Outra. |
| `app/templates/escala/plano_folgas.html:288` | Conferência de folga no domingo. Outra. |
| `app/templates/colaboradores/partials/_calendario_grade.html:69` | Separação visual da semana. Outra. |
| `app/templates/core/exclusao_dados.html:43` | Informação textual sobre prazo LGPD. Nenhuma contagem. |

A mensageria delega a pergunta sobre meio período ao core. `mensageria/nucleo/ferramentas.py:2081`, `mensageria/nucleo/core_client.py:202`, `app/api/views_mensageria.py:1390`.

Ocorrências de `date__week_day` ou `__week_day` no código de produto não foram localizadas [nao verificado por execução].

## 5. Registro e mapas

O registro está coerente. A composição declarada existe na chamada `dia_util → eh_feriado`. Ambas são autoridades de camada 1, combinação permitida para perguntas distintas. `app/core/juizes.py:1532`, `:1606`, `:1657`, `app/core/feriados.py:111`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:62`.

Os três documentos derivados concordam quanto às famílias alteradas. Feriado/prazo tem 7 juízes, 1 pergunta sem juiz e 10 pendentes. Tela tem 13, 1 e 104. `app/docs/MAPA-JUIZES.md:202`, `app/docs/MAPA.md:101`, `app/docs/ARQUITETURA.mmd:377` e `:388`.

O fechamento do corte continua sendo o bloqueio 1.

## 6. Testes [nao verificado]

| Teste | Resultado previsto contra a BASE | [nao verificado]
|---|---|
| Janela comercial | Falha em 05h, 07h59, 16h, 17h59 e feriado nacional. |
| Duas disputas | Falha por realizar zero consultas de feriado. |
| Mês | Falha porque a autoridade simulada não controla a contagem. |
| Uniforme | Falha pelo mesmo motivo. |
| Contrato e pirâmide | Falham pela ausência da delegação, inscrição e camada. |

Provas em `app/chamados/tests/test_porta_chamado_ciclo.py:488` e `:514`, `app/colaboradores/tests/test_dia_util_pelo_feriado.py:43`, `app/colaboradores/tests/test_uniformes.py:140`, `app/ponto/tests/test_contract_juiz_feriado.py:89`, `app/core/tests/test_piramide_dos_juizes.py:132`. Execução [nao verificado].

**Bloqueio 2.** O teste fixa UTC-3, mas deixa livre `settings.TIME_ZONE`. A régua de relógio desloca essa configuração para `Pacific/Kiritimati`. [nao verificado]

Exemplo determinístico. O subcaso de 04/01 às 08h de Brasília congela 11h UTC. Na zona da sonda, corresponde a 05/01 às 01h, fechando a janela quando o teste espera aberta. O teste precisa fixar a configuração de fuso junto do instante. `app/chamados/tests/test_porta_chamado_ciclo.py:490` e `:494`, `bin/regua_relogio.sh:19` e `:37`.

Os instantes dos testes novos estão congelados. Não identifiquei dependência da data real de execução nas suas asserções. `app/chamados/tests/test_porta_chamado_ciclo.py:495` e `:513`, `app/colaboradores/tests/test_uniformes.py:141`, `app/colaboradores/tests/test_dia_util_pelo_feriado.py:45`.

08h, 18h e a independência do N5 já eram verdes na BASE e servem como controles. `app/chamados/tests/test_porta_chamado_ciclo.py:490` e `:506`.

## 7. Mensagem do commit [nao verificado]

- **Das 5h às 15h de Brasília** — correta para UTC-3. O limite superior é exclusivo. `app/ponto/management/commands/escalonar_chamados_supervisao.py:28` e regra anterior fornecida em x_3.
- **Fila 1.** A frase «há mais de quatro horas» é imprecisa. Exatamente quatro horas já habilitam N4. `app/chamados/catalogo/motor.py:79`, `app/ponto/management/commands/escalonar_chamados_supervisao.py:172`.
- **Fila 2.** Os demais níveis mantêm seus horários na execução normal. Entretanto, a nova consulta de feriado ocorre antes do laço inteiro. Uma falha nessa consulta interromperia também os outros quatro níveis. Ocorrência efetiva [nao verificado]. `app/ponto/management/commands/escalonar_chamados_supervisao.py:53`, `app/core/feriados.py:82`.

## 8. Tetos

Pela primeira coluna do numstat fornecido em x_3:

| Categoria | Entradas | Teto |
|---|---:|---:|
| Produto | 24 | 35 |
| Teste | 70 | 70 | [nao verificado]

Dentro do teto, excluídos os documentos derivados. Numstat independente [nao verificado].

**Saldo:** os dois bloqueios são de fechamento do aval e certificação do teste. Nenhum erro novo de número, direito ou gravação foi demonstrado pela leitura do caminho de produto. `app/colaboradores/models.py:1152`, `app/colaboradores/services/uniformes.py:214`, `app/ponto/management/commands/escalonar_chamados_supervisao.py:172`.

## 02/01 02:56 · sessao df2fd6229fa7 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED na BASE, mutantes e suíte | onde: app/folha/export.py:91

Construção entregue na cópia, sem commit. Os sete arquivos passaram na análise sintática e o `git diff --check` passou. [nao verificado]

## Decisões

| Decisão | Entrega | Referência |
|---|---|---|
| A-1 | Oito delegações para `_q_cobertura`, cujo texto permanece idêntico à BASE. | `app/ponto/turnos.py:3012` |
| A-2 | Preservados efeitos, tipos, recortes, exclusões, ordenação e desempate. Mantida a avaliação das consultas. | `app/ponto/turnos.py:2752,2771,2973,3084,3615` |
| A-3 | A Folha passa a selecionar a ausência invertida, cuja expansão produz zero dia e zero minuto. | `app/folha/export.py:91,115,155` |
| A-4 | Ausência sem fim de tipo não indeterminado continua ocupando somente o dia inicial. | `app/ponto/turnos.py:3016` |
| A-5 | Zero juízes novos. | `app/core/juizes.py:199,200,266` |
| A-6 | Três explicações de datas encurtadas, preservando os registros históricos e o corte de desempate. | `app/ponto/turnos.py:2748,2758,3610` |

## Teto

Medido por `git diff --numstat HEAD`.

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/ponto/turnos.py` | 9 | |
| `app/folha/export.py` | 3 | |
| `app/ponto/precedencia.py` | 2 | |
| `app/relatorios/views.py` | 2 | |
| `app/ponto/tests/test_ausencias_vigentes.py` | | 57 |
| `app/folha/tests/test_r8_datas_invariantes.py` | | 22 |
| `app/folha/tests/test_falta_coberta_por_abono.py` | | 11 |
| **Total** | **16/40** | **90/90** |

## RED entregues

- `test_sete_leitores_perguntam_ao_juiz` — cada leitor encontra o registro com o juiz real e deve retornar vazio com `Q(pk__in=[])`. `app/ponto/tests/test_ausencias_vigentes.py:97`.
- `test_absenteismo_pergunta_ao_juiz_de_datas` — a mesma prova pela rota do relatório. `app/folha/tests/test_falta_coberta_por_abono.py:279`.
- `test_invertida_na_janela_sem_dias_nem_minutos` — competência 01/2027, ausência invertida por `QuerySet.update`, seleção esperada e nenhuma parcela de falta. `app/folha/tests/test_r8_datas_invariantes.py:58`.
- `test_matriz_de_datas_por_leitor` — 14 combinações de datas e tipos, verificadas nos oito leitores por `subTest`, incluindo as duas bordas e os dois controles externos. `app/ponto/tests/test_ausencias_vigentes.py:108`.

## Dez defeitos a plantar

Nas oito restaurações, acrescentar o import local de `Q` quando necessário.

| Nº | Trecho literal atual e substituição | Teste que deve morder | [nao verificado]
|---:|---|---|
| 1 | `app/ponto/turnos.py:2752` — `_q_cobertura(ini, fim)` → `Q(data__lte=fim) & (Q(data__gte=ini) \| Q(data_fim__gte=ini) \| Q(data_fim__isnull=True, tipo__in=Ausencia.TIPOS_EM_ABERTO))` | Sete leitores, subcaso `ausencias_do_periodo`. |
| 2 | `app/ponto/turnos.py:2771` — `_q_cobertura(data_ref, data_ref)` → `Q(data=data_ref) \| Q(data__lte=data_ref, data_fim__gte=data_ref) \| Q(data__lte=data_ref, data_fim__isnull=True, tipo__in=Ausencia.TIPOS_EM_ABERTO)` | Sete leitores, subcaso `ausencia_cobre`. |
| 3 | `app/ponto/turnos.py:2973` — `_q_cobertura(dia, dia)` → `Q(data=dia) \| Q(data__lte=dia, data_fim__gte=dia) \| Q(data__lte=dia, data_fim__isnull=True, tipo__in=Ausencia.TIPOS_EM_ABERTO)` | Sete leitores, subcaso `afastamentos_no_dia`. |
| 4 | `app/ponto/turnos.py:3084` — `_q_cobertura(ini, fim)` → `Q(data__gte=ini, data__lte=fim) \| Q(data__lte=fim, data_fim__gte=ini) \| Q(data__lte=fim, data_fim__isnull=True, tipo__in=Ausencia.TIPOS_EM_ABERTO)` | Sete leitores, subcaso `ausencias_sobrepostas`. |
| 5 | `app/ponto/turnos.py:3615` — `_q_cobertura(de, ate)` → `Q(data__lte=ate) & (Q(data__gte=de) \| Q(data_fim__gte=de) \| Q(data_fim__isnull=True, tipo__in=Ausencia.TIPOS_EM_ABERTO))` | Sete leitores, subcaso `ausencias_vigentes`. |
| 6 | `app/folha/export.py:91` — `_q_cobertura(ini, fim)` → `Q(data__lte=fim) & (Q(data_fim__gte=ini) \| Q(data_fim__isnull=True, data__gte=ini) \| Q(data_fim__isnull=True, tipo__in=Ausencia.TIPOS_EM_ABERTO))` | Sete leitores, subcaso `ausencias_na_janela`, e teste da invertida. |
| 7 | `app/ponto/precedencia.py:294` — `_q_cobertura(ini, fim)` → `Q(data__gte=ini, data__lte=fim) \| Q(data__lte=fim, data_fim__gte=ini) \| Q(data__lte=fim, data_fim__isnull=True, tipo__in=Ausencia.TIPOS_EM_ABERTO)` | Sete leitores, subcaso `_ausencias_da_janela`. |
| 8 | `app/relatorios/views.py:206` — `_q_cobertura(_ini, _fim)` → `Q(data__lte=_fim) & (Q(data__gte=_ini) \| Q(data_fim__gte=_ini) \| Q(data_fim__isnull=True, tipo__in=Ausencia.TIPOS_EM_ABERTO))` | `test_absenteismo_pergunta_ao_juiz_de_datas`. |
| 9 | `app/ponto/turnos.py:3016` — `Q(data__lte=fim)` → `Q(data__lt=fim)` | Matriz, início igual ao fim da janela. |
| 10 | `app/ponto/turnos.py:3016` — `Q(data_fim__gte=ini)` → `Q(data_fim__gt=ini)` | Matriz, término igual ao início da janela. |

Os resultados dos RED, dos mutantes, da suíte e da sombra permanecem **[nao verificado]**. Cabem à sessão e ao verificador. [nao verificado]

**LEI-AKITA:** origem=app/ponto/turnos.py::_q_cobertura, testemunha=_q_cobertura, RED=app/ponto/tests/test_ausencias_vigentes.py:97, quem-mais-le=folha/cobrança/calendário/absenteísmo/robô, juizes novos=0, padrao=Single Source of Truth.

**AVISO AO RONALD:** a consulta da Folha passa a reconhecer o registro antigo invertido, com zero dia e zero minuto pela regra de expansão existente. `app/folha/export.py:91,115`. Impacto efetivo em produção [nao verificado].

## 02/01 02:52 · sessao cf285cf04474 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: seguir para a guarda e suíte do comboio | onde: mensageria/nucleo/ferramentas.py:182-187

**1. Bloqueio fechado**

- Porta indisponível ou antiga, sem `lote`: ambas devolvem somente `fonte`, `refs: []` e `erro`. Nenhum número. `mensageria/nucleo/ferramentas.py:182-187`.
- A view tolera as chaves ausentes e não arma proposta. `mensageria/nucleo/views.py:154-158`.
- O copiloto serializa o contexto e tem instrução explícita para dizer que a informação está indisponível quando recebe `erro`. A frase efetivamente produzida pelo modelo está [nao verificado]. `mensageria/nucleo/copiloto.py:133-136,367-381`.

**2. Testes** [nao verificado]

- Voltar com os zeros faz falhar a comparação do dicionário inteiro. `mensageria/nucleo/tests/test_contagem_do_lote.py:26-28`.
- O teste de ausência de gravação em `MensagemSaida` voltou a exercer uma proposta com `refs=[10]`. `mensageria/nucleo/tests/test_proposta_lote.py:81-84`.

**3. Mensagem do commit** [nao verificado]

- Mesma lista, corte de 200, número e rótulo da Central: correto. `app/chamados/services/validacao.py:1608-1617`, `app/chamados/tests/test_fila_validar_lote.py:489-503`.
- Contagem pelo tamanho do lote e separação dos casos sem classificação na proposta: correto. `mensageria/nucleo/ferramentas.py:197-199,1510-1514`.
- Ausência de números quando falta a resposta: correto. `mensageria/nucleo/ferramentas.py:182-187`.
- Uma classificação por pergunta: correto. `app/api/views_mensageria.py:556-561`, `app/chamados/services/validacao.py:1594-1601`.
- Opções do aplicativo filtradas pela regra da resposta, preservando objeto e ordem nos formatos usuais: correto. `app/api/views.py:2529-2531`, `app/api/tests/test_hx_api_chamado_vivo.py:81-97`.
- Código do Domínio formado por espaços conta como vazio: correto. `app/api/views_mensageria.py:1291-1293`, `app/colaboradores/services/cadastro.py:84-96`.

**4. Tetos**

- Recontagem do x_4 fornecido: produto **39/40**, testes **90/90**. Ambos dentro do teto. [nao verificado]
- HEAD e `git numstat` independentes [nao verificado]. A cópia não contém `.git`.

**5. Segunda volta**

Nenhum defeito novo identificado nas três alterações do x_3. `mensageria/nucleo/ferramentas.py:182-187`, `mensageria/nucleo/tests/test_contagem_do_lote.py:28`, `mensageria/nucleo/tests/test_proposta_lote.py:83`.

**Fila remanescente**

1. Confirmação do chat usa colaboradores visíveis e a Central usa a fila global. Divergência anterior à peça. `app/core/views_ia.py:152-162`, `app/chamados/views_cobrar.py:465-468`.
2. Lista de escolha iniciada por dicionário e seguida de texto pode derrubar a consulta. Existência desse formato no acervo [nao verificado]. `app/chamados/services/disputa_emissao.py:1620-1625`, `app/api/views.py:2529-2531`.

RED, mutantes, suíte e impacto em produção [nao verificado]. [nao verificado]

## 02/01 02:52 · sessao 6a2a29859b84 · PORTA-SEM-LOGIN · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: r1 | onde: app/core/tests/test_rota_pede_sessao.py:250

### Decisões

- **D-1 cumprida.** Decoradores nas duas views, conforme pedido. `app/ferias/views.py:416`, `:470`.
- **D-2 cumprida.** As três recusas passam diretamente por `resposta_acao`, com `ok=False`.
  - «Voce nao tem permissao para desfazer ferias (acao editar_ferias). Peca ao responsavel pelo DP.» `app/ferias/views.py:383`.
  - «Voce nao tem permissao para corrigir ferias concluidas (acao editar_ferias).» `app/ferias/views.py:433`.
  - «Voce nao tem permissao para corrigir datas de ferias (acao editar_ferias).» `app/ferias/views.py:501`.
- **D-3 cumprida.** Frases idênticas ao x₂, mesma ação exigida e mesma volta `/ferias/<cid>/saldo/`. Sucessos e demais recusas preservados no patch. `app/ferias/views.py:377`, `:427`, `:494`; `app/ferias/urls.py:13`.
- **D-4 cumprida.** Escape aplicado, frase e HTTP 400 preservados. `app/core/live_cell.py:27`.
- **D-5 cumprida.** GET 405 ou redirecionamento 301/302 sem consulta ao usuário provoca POST. Nenhuma acusação anterior é descartada pela condição nova. `app/core/tests/test_rota_pede_sessao.py:248`.
- **D-6 cumprida pelo x₂.** Somente os dois arquivos de produto autorizados. A comparação independente com o pai do commit ficou indisponível porque a cópia não contém `.git` [nao verificado]. [nao verificado]

### Respostas

- Sem ação, com HTMX, antes vinha HTML da seção e aviso. Agora vem 204 vazio e o mesmo aviso. Os formulários usam `outerHTML`, mas o HTMX não troca conteúdo em 204. A seção permanece inteira. `app/ferias/views.py:873`; `app/core/respostas.py:176`; `app/templates/ferias/_secao_colab.html:146`, `:162`, `:166`; `app/static/js/htmx-1.9.10.min.js:1`.
- Sem HTMX, permanece o redirecionamento com mensagem Django. A tela de saldo ainda exige `ver_ferias` ou ser o próprio colaborador. `app/core/respostas.py:184`; `app/ferias/views.py:119`.
- A recusa HTMX agora também registra o aviso no log de recusas críticas, conforme o contrato de `resposta_acao`. `app/core/respostas.py:164`; `app/core/recusa_critica.py:88`.

### Sonda e testes [nao verificado]

- GET 401/403 continua aceito, inclusive nas rotas do robô protegidas por token. Rotas opacas, públicas cadastradas e métodos diferentes de GET/POST continuam fora da sondagem. `app/api/views_mensageria.py:93`, `:104`; `app/core/tests/test_rota_pede_sessao.py:91`, `:134`, `:242`.
- Os quatro subtestes de visitante devem cair pelo redirecionamento incorreto na BASE. Os três de falta de ação devem cair pelo HTTP 200 em vez de 204. `app/ferias/test_corrigir_concluida.py:64`, `:72`.
- O teste do escape deve cair pela diferença literal no corpo. A sonda deve acusar cada decorador removido, pois a busca do agendamento antecede a consulta ao usuário. `app/core/tests/test_live_cell_exige_acao.py:72`; `app/ferias/views.py:424`, `:489`; `app/core/tests/test_rota_pede_sessao.py:101`, `:252`.
- Execução dos RED e mutantes [nao verificado].

### Fila — quatro achados

1. **Sessão expirada com HTMX.** As novas views agora seguem as vizinhas, com 302 para o login. Existe risco de o HTML do login substituir a seção. Navegação inteira no navegador [nao verificado]. `app/ferias/views.py:365`, `:416`, `:470`; `app/config/settings/base.py:108`; `app/templates/ferias/_secao_colab.html:146`.
2. **Outras três views sem decorador.** `cancelar_admin_massa`, `agendar_lote` e `vender_dias` têm guarda por ação e redirecionam na recusa. Nenhuma dessas recusas redesenha a seção. `app/ferias/views.py:576`, `:640`, `:1025`.
3. **Acusação anterior à mudança da sonda.** `core:live_cell` devolve 400 para tipo desconhecido antes de consultar o usuário. A regra antiga já a acusaria. Resultado efetivo da sonda [nao verificado]. `app/core/live_cell.py:25`; `app/core/tests/test_rota_pede_sessao.py:252`.
4. **Imprecisões na mensagem do commit.** A antiga renderização podia gravar a sincronização do período, contrariando «Nada se gravava». O título também generaliza a exigência de entrada. O caso de origem recebia diretamente a seção apenas com HTMX. `app/ferias/views.py:839`, `:377`, `:1025`; `app/ferias/services.py:396`. As demais afirmações conferem com D-1 a D-5.

**Teto pelo numstat fornecido no x₂** — produto **13/15**, testes **43/45**. Os 45 do x₃ antecedem o ajuste da sonda. Numstat independente [nao verificado]. [nao verificado]

## 02/01 02:49 · sessao 0f92679616b1 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: achado | proximo: sessão conferir RED, mutantes e suíte | onde: app/chamados/tests/test_porta_chamado_ciclo.py:488

**Construção entregue na cópia, dentro do teto.** `git diff --numstat HEAD` registrou 24/35 linhas de produto e 70/70 linhas de teste. Os dez arquivos passaram pela análise sintática e pelo `git diff --check`. [nao verificado]

### Decisões atendidas

| Decisão | Entrega |
|---|---|
| U-1 | `dia_util` respeita o alcance do feriado e aceita conjunto vazio. `app/core/feriados.py:108` |
| U-2 | Mês e Uniformes delegam ao juiz, preservando intervalos e carregamento. `app/colaboradores/models.py:1152`, `app/colaboradores/services/uniformes.py:214` |
| U-3 | Janela das 08h às 18h de Brasília, calculada uma vez por execução. `app/ponto/management/commands/escalonar_chamados_supervisao.py:25,53,172` |
| U-4 | Feriados municipais e estaduais não impedem N4. `app/core/feriados.py:57,101,108` |
| U-5 | N1, N2, N3 e N5 preservam condições e carimbos. `app/ponto/management/commands/escalonar_chamados_supervisao.py:100,114,149,188` |
| U-6 | Novo juiz registrado em camada 1, com composição declarada e retirada das inscrições antigas. `app/core/juizes.py:329,376,517,768,1606,1657` |
| U-7 | Literal do corte registrado no código. Atualização documental reservada à sessão. `app/core/juizes.py:329` |

### RED preparado

- Horários, feriados, fim de semana, envio N4 e preservação dos demais níveis. `app/chamados/tests/test_porta_chamado_ciclo.py:488`
- Duas disputas com uma consulta SQL de feriados. `app/chamados/tests/test_porta_chamado_ciclo.py:514`
- Delegação efetiva e reaproveitamento do calendário mensal e do uniforme. `app/colaboradores/tests/test_dia_util_pelo_feriado.py:43`, `app/colaboradores/tests/test_uniformes.py:140`
- Delegação dos três leitores, registro e camada. `app/ponto/tests/test_contract_juiz_feriado.py:84,93`, `app/core/tests/test_piramide_dos_juizes.py:127`

Na BASE, 08h, 18h e a independência do N5 já obedecem à regra. Permanecem como controles de regressão. `app/ponto/management/commands/escalonar_chamados_supervisao.py:25,188` (comparação esperada [nao verificado] por execução).

### Oito defeitos a plantar

Mutantes propostos para certificação pela sessão, com os respectivos testes de captura esperada. [nao verificado]

| Nº | Trecho literal → troca | Teste | [nao verificado]
|---:|---|---|
| 1 | `dt = timezone.localtime(dt, timezone.get_default_timezone())` → remover a linha. | `app/chamados/tests/test_porta_chamado_ciclo.py:488` |
| 2 | `8 <= dt.hour < 18` → `8 <= dt.hour <= 18`. | Mesmo teste, subcaso 18h. | [nao verificado]
| 3 | `and dia_util(dt.date())` → `and dt.weekday() < 5`. | Mesmo teste, feriado nacional às 12h. `app/ponto/tests/test_contract_juiz_feriado.py:84` |
| 4 | `not eh_feriado(data, municipio)` → `not bool(_qs(data, data))`. | `app/chamados/tests/test_porta_chamado_ciclo.py:488`, subcasos municipal e estadual. |
| 5 | `janela_comercial = _em_janela_comercial(agora)` → mover para dentro do laço de chamados. | `app/chamados/tests/test_porta_chamado_ciclo.py:514` |
| 6 | `if idade_min >= ESCALONAMENTO_MIN_N5:` → acrescentar `and janela_comercial`. | `app/chamados/tests/test_porta_chamado_ciclo.py:488`, N5 em feriado e fim de semana. |
| 7 | `if feriados is None` → `if not feriados`. | `app/colaboradores/tests/test_dia_util_pelo_feriado.py:43`, `app/colaboradores/tests/test_uniformes.py:140` |
| 8 | `_F9: 'core/feriados.py::dia_util'` → devolver `_F9` a `SEM_JUIZ` e retirar `('feriado/prazo', 'o que e dia util?', 1)`. | `app/ponto/tests/test_contract_juiz_feriado.py:32,93`, `app/core/tests/test_piramide_dos_juizes.py:127` |

### Saldo para a sessão

- Registrar o corte em `CORTES.md`, fechar FERI-11 e o pendente Ronald, gerando os documentos derivados. `bin/tests/test_juiz_novo_tem_corte.sh:52`, `bin/tests/test_mapa_juizes.sh:53`, `app/docs/BACKLOG.md:3413`, `app/docs/PENDENTES_RONALD.json:622`.
- O leitor indicado em `app/core/views_campo_uniformes.py:23` não consta da BASE. [nao verificado]
- RED, GREEN, morte dos mutantes, suíte e APROVA-DIFF aguardam certificação. [nao verificado]

**Aviso ao Ronald:** o aviso comercial ao DP passa a seguir o horário de Brasília e o calendário nacional. Os resultados esperados de VT, VA e Uniformes permanecem iguais. `app/ponto/management/commands/escalonar_chamados_supervisao.py:25`, `app/inteligencia/views.py:83`, `app/colaboradores/tests/test_uniformes.py:118`. Impacto efetivo em produção [nao verificado].

## 02/01 02:48 · sessao b3f50e3c79f3 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: conferir REDs e medida na sombra | onde: app/ponto/services/adesao.py:49

**Decisões**

- F-1 cumprida. Uma chamada coletiva por recorte, antes do laço. `app/ponto/services/faltas_de_hoje.py:34`, `app/ponto/services/deslogados.py:156`
- F-2 cumprida. Batida retratada fica fora. Batida viva de qualquer idade conta. `app/ponto/services/adesao.py:42`
- F-3 cumprida. As duas pontas vêm do tipo da escala. `app/ponto/management/commands/gerar_celulas.py:128`
- F-4 cumprida pela leitura do código. Conversão e inclusão da chave equivalentes nos sete ciclos. `app/escala/models.py:91`, `app/escala/models.py:392`, `app/ponto/management/commands/gerar_celulas.py:129`
- F-5 cumprida. Catálogo carregado em conjunto e descrições julgadas pela mesma função. `app/folha/pdf_export.py:89`, `app/folha/rubricas.py:13`
- F-6 cumprida. Prioridade da empresa, tipo e valores preservados. FK antiga também recebe o aviso. `app/folha/pdf_export.py:93`, `app/folha/pdf_export.py:122`
- F-7 cumprida. O escritor conserva a consulta exata, a seleção da rubrica e a derivação da unidade. `app/folha/rubricas.py:11`, `app/folha/rubricas.py:25`
- F-8 cumprida pelo diff fornecido. Lista de passivos vazia em `app/core/juizes.py:2125`. Confirmação pelo Git [nao verificado].

**Quem já bateu**

- Com dados fixos, mesmos resultados antes e depois. Fora de operação e sem escala vigente ficam fora dos dois recortes. `app/colaboradores/queries.py:70`
- Faltas mantém a ordem por nome. Deslogados mantém a ordem por quantidade de plantões decrescente e ID. `app/colaboradores/models.py:405`, `app/ponto/services/deslogados.py:190`
- O `list()` acrescenta referências em memória. A iteração anterior do QuerySet já carregava os resultados. `app/ponto/services/faltas_de_hoje.py:34`
- Iguais sob alterações concorrentes de batidas [nao verificado]. A consulta de adesão agora acontece antes do laço. `app/ponto/services/faltas_de_hoje.py:35`

**Extra combinada**

- Para os quatro casos, as pontas continuam iguais: somente antes, somente depois, ambas ou nenhuma. Em folga, a chave continua ausente. `app/escala/models.py:392`, `app/ponto/management/commands/gerar_celulas.py:129`
- Dublês localizados receberam o método. `app/escala/tests/test_t2_lampadas.py:22`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:264`
- Cadastro futuro, edição, geração, tripwire, censo e prévia usam o mesmo produtor. `app/ponto/portas/celula.py:364`, `app/ponto/portas/celula.py:786`, `app/ponto/portas/celula.py:1697`, `app/ponto/management/commands/tripwire_celulas.py:29`, `app/ponto/management/commands/censo_col900.py:115`, `app/escala/folgas.py:975`
- Sem vínculo, o retorno continua anterior à chamada nova. `app/ponto/management/commands/gerar_celulas.py:80`

**Nome da rubrica**

- Zeros à esquerda continuam normalizados. Código não numérico continua entre as linhas não interpretadas. `app/folha/pdf_export.py:90`, `app/folha/pdf_export.py:118`
- Descrições iguais com unidades diferentes continuam inequívocas. Uma descrição vazia isolada mantém o texto de ausência. Vazia mais preenchida conta como duas strings distintas. O importador rejeita descrições vazias. `app/folha/rubricas.py:13`, `app/folha/pdf_export.py:274`, `app/folha/catalogo_rubricas.py:25`
- Códigos `270` e `0270` com descrições diferentes formam o mesmo grupo na tradução, como pede o formato do TXT. `app/folha/pdf_export.py:90`
- A ligação antiga da empresa recebe o aviso quando o código é ambíguo, conforme o aval. `app/folha/pdf_export.py:100`, `app/folha/pdf_export.py:122`
- Também recebem a nova descrição o histórico da rescisão e o PDF de validação. `app/folha/views_rescisao.py:170`, `app/folha/validacao_pdf.py:126`
- Nenhum ciclo de import identificado. `app/folha/pdf_export.py:26`, `app/folha/rubricas.py:8`, `app/folha/models.py:1`

**Testes e entrega** [nao verificado]

- R1 e R2 devem falhar na BASE pelas zero chamadas ao juiz. `app/ponto/tests/test_faltas_de_hoje_adesao.py:44`, `app/ponto/tests/test_lista_viva_dos_deslogados.py:136`
- R3 deve falhar pela ausência de chamada à autoridade da escala. `app/ponto/tests/test_o146_extra_declarada_da_escala.py:422`
- R4 e R5 devem falhar pela falta do aviso, com valores conferidos. `app/folha/tests/test_pdf_export_conservacao.py:270`, `app/folha/tests/test_rescisao_gaveta_txt.py:102`
- A troca de 3 por 40 dias amplia a cobertura temporal. O caso recente continua conferido em `app/ponto/tests/test_vigia_falta_de_hoje.py:47` e `app/ponto/tests/test_vigia_falta_de_hoje.py:78`.
- Teto pelo patch fornecido, produto 25/25 e teste 60/60. Git indisponível na cópia, hash e numstat independente [nao verificado]. [nao verificado]

**Fila — 3 achados**

1. O `distinct()` do juiz mantém a ordenação de Batida, incluindo timestamp. Pode transportar muitas linhas repetidas antes de formar o conjunto de IDs. Custo real [nao verificado]. `app/ponto/services/adesao.py:49`, `app/ponto/models.py:110`
2. Código ambíguo sem RubricaDominio cadastrada pode receber simultaneamente o aviso de ambiguidade e a mensagem de fora do catálogo. `app/folha/pdf_export.py:122`, `app/folha/pdf_export.py:134`
3. A mensagem do commit é imprecisa ao dizer que a descrição anterior era escolhida ao acaso. Pelo patch, prevalecia a última entrada na ordenação do catálogo. `app/folha/models.py:383`

As demais afirmações funcionais do commit conferem por leitura. Igualdade da folha nas competências abertas, DNA na sombra, execução dos REDs e defeitos plantados [nao verificado]. [nao verificado]

## 02/01 02:48 · sessao 7af847432471 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: corrigir a resposta sem lote e conferir a segunda volta | onde: mensageria/nucleo/ferramentas.py:182-190

**Bloqueio**

- Sem a chave `lote`, `proposta_de_lote` entrega erro acompanhado de números zero. O prompt manda apresentar a quantidade e pedir confirmação mesmo nesse caso. O aval exige dizer que desconhece o número. A frase efetivamente produzida pelo modelo é [nao verificado]. `mensageria/nucleo/ferramentas.py:182-190`, `mensageria/nucleo/copiloto.py:219-223,328-336`.

**Decisões**

- R-1 cumprida. Uma chamada ao juiz e uma classificação por pergunta. `app/api/views_mensageria.py:556-559`, `app/chamados/services/validacao.py:1594-1601`.
- R-2 cumprida. Mesmos itens, ordenação por dia e PK, detalhes legados preservados. `app/api/views_mensageria.py:557-582`, `app/chamados/services/validacao.py:1596-1599`.
- R-3 cumprida. As oito chaves do lote vêm do juiz. `app/chamados/services/validacao.py:1614-1617`.
- R-4 cumprida. A Central continua usando a chamada padrão, sem detalhes adicionais. `app/chamados/views_cobrar.py:399,465`, `app/chamados/services/validacao.py:1584,1596-1599`.
- R-5 cumprida para os formatos usuais. Lista vazia retorna antes do import, julgamento pelo ID ou valor e preservação dos objetos aceitos. `app/api/views.py:2520-2531`.
- R-6 cumprida. Cinco tipos com controles positivos e negativos. `app/api/tests/test_hx_api_chamado_vivo.py:81-97`.
- R-7 cumprida. Mesmo recorte, ordenação e corte de 20. Espaços e tabulação são vazios. `" 9001 "` e `"ABC"` permanecem preenchidos. Sem consulta individual. `app/api/views_mensageria.py:1284-1293`, `app/colaboradores/services/cadastro.py:84-96`, `app/colaboradores/models.py:313-351`.
- R-8 cumprida pelo patch fornecido. Conferência independente do histórico Git [nao verificado].

**Lote, gravação e pouso** [nao verificado]

- Com 201 perguntas, o juiz entrega referências 1 a 200, enquanto a apresentação permanece de 201 a 1. Com menos de 200, entrega todas as referências A na ordem de chegada. Número e rótulo coincidem com os da Central. `app/chamados/services/validacao.py:1608-1617`, `app/chamados/juizes.py:1998-2003`, `app/chamados/tests/test_fila_validar_lote.py:464-503`.
- As duas ferramentas novas abandonaram a contagem própria. `contagem_do_lote` retorna somente erro quando falta `lote`. `mensageria/nucleo/ferramentas.py:186-202,1507-1516`.
- Robô velho com porta nova ainda pode informar 201 e sugerir o recorte antigo. A escrita permanece protegida porque o core recompõe a proposta antes de pedir confirmação. `app/core/views_ia.py:143-162`.
- Robô novo com porta velha retorna erro, sem referências para armar proposta. `mensageria/nucleo/ferramentas.py:182-190`, `mensageria/nucleo/views.py:154-157`.
- O sim aplica as referências guardadas na sessão, rechecando visibilidade e classe. Nenhuma gravação errada decorre exclusivamente da troca de versões. `app/core/views_ia.py:186-203,245-248`, `app/chamados/services/validacao.py:1305-1324`.
- Pelo patch fornecido, a conversa fora do lote permanece igual. Conferência independente [nao verificado].

**Aplicativo**

- A filtragem usa a mesma normalização e guarda do POST. Os cinco formatos testados preservam a opção boa. `app/api/views.py:2529-2531,2633-2642`, `app/chamados/services/disputa_emissao.py:1616-1644`.
- Uma pergunta sem opções continua no JSON, com `opcoes: []`. Antes, somente a filtragem de hora podia esvaziar a lista. Comportamento visual do aplicativo Android [nao verificado]. `app/api/views.py:2544,2580-2589`.

**Fila**

1. A confirmação do chat usa apenas colaboradores visíveis, enquanto a prévia indicada da Central usa a fila global. Divergência anterior à peça, possível para supervisão restrita. `app/core/views_ia.py:152-162`, `app/chamados/views_cobrar.py:465-468`, `app/colaboradores/mixins.py:256-263`.
2. Uma lista de escolha iniciada por dicionário e contendo posteriormente texto pode derrubar a consulta inteira, inclusive pelo histórico. Existência desse formato no acervo [nao verificado]. `app/chamados/services/disputa_emissao.py:1620-1625`, `app/api/views.py:2531,2556-2566`.
3. O teste de ausência de escrita perdeu o exercício de uma proposta com referências preenchidas. `mensageria/nucleo/tests/test_proposta_lote.py:36-40,81-84`.
4. A mensagem do commit generaliza a retirada de `d_sem_dado` de `fora_do_lote`. Isso vale para a proposta. Na contagem, continua entre os excluídos. `mensageria/nucleo/ferramentas.py:201-202,1514`.

**Testes, mensagem e teto** [nao verificado]

- Os oito defeitos indicados têm conferências adequadas por leitura. O teste das 201 preserva também as comparações entre Central, prévia e executor do chat. `app/chamados/tests/test_fila_validar_lote.py:489-522`, `app/api/tests/test_api_mensageria_validar.py:102-117`, `app/api/tests/test_hx_api_chamado_vivo.py:81-97`, `app/api/tests/test_api_mensageria_pend_cadastro.py:94-101`.
- Credencial, FALTA_DIA e igualdade de consultas permanecem cobertos. `app/api/tests/test_api_mensageria_validar.py:49-51`, `app/api/tests/test_hx_api_chamado_vivo.py:69-71`, `app/api/tests/test_f2_teto_consultas_app.py:54-61`.
- As demais frases técnicas da mensagem correspondem ao código, ressalvado o bloqueio e a fila acima.
- Pelo patch fornecido, produto **37/40**, testes **88/90**, total de 125 entradas. Ambos dentro do teto. `git numstat` e HEAD [nao verificado], pois a cópia não contém `.git`. [nao verificado]
- RED, mutantes, suíte e impacto em produção [nao verificado]. Nenhum arquivo alterado. [nao verificado]

## 02/01 02:47 · sessao fbe6da08e741 · PORTA-SEM-LOGIN · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED e mutantes | onde: app/ferias/views.py:416

Diff entregue na cópia, sem commit. Sintaxe dos cinco arquivos conferida. [nao verificado]

### Decisões

- **D-1** — `@login_required` acrescentado nas duas views (app/ferias/views.py:416 e :470).
- **D-2** — As três recusas usam `resposta_acao` (app/ferias/views.py:383, :433 e :501).
- **D-3** — Permissões, frases e destinos preservados nessas três recusas.
- **D-4** — Mensagem escapada, mantendo HTTP 400 (app/core/live_cell.py:27).
- **D-5** — Sonda repete POST quando o GET não consulta o usuário, preservando acusações anteriores (app/core/tests/test_rota_pede_sessao.py:249).
- **D-6** — Diff restrito aos cinco arquivos autorizados.

### Teto conferido

| Arquivo | Entradas |
|---|---:|
| app/ferias/views.py | 11 |
| app/core/live_cell.py | 2 |
| app/ferias/test_corrigir_concluida.py | 37 |
| app/core/tests/test_rota_pede_sessao.py | 4 |
| app/core/tests/test_live_cell_exige_acao.py | 4 |

**Produto 13/15. Testes 45/45.** Medidos por `git diff --numstat HEAD`. Nada ficou pendente por falta de espaço. [nao verificado]

### Cinco defeitos para o RED-CERTO

| Defeito | Trecho e mutação | Teste esperado | [nao verificado]
|---|---|---|
| 1. Sessão | `@login_required` → remover, individualmente nas linhas 416 e 470 de `app/ferias/views.py` | `test_visitante_precisa_de_sessao` (:64) e sonda de rotas (:257) |
| 2. Recusa ao desfazer | Restaurar o retorno `_resp(..., 'erro')` da BASE em `app/ferias/views.py:383` | Subteste `cancelar_agendamento_admin` (:72) |
| 3. Recusa ao corrigir | Restaurar o retorno `_resp(..., 'erro')` da BASE em `app/ferias/views.py:433` | Subteste `corrigir_concluida_admin` (:72) |
| 4. Recusa ao editar datas | Restaurar o retorno `_resp(..., 'erro')` da BASE em `app/ferias/views.py:501` | Subteste `editar_datas_admin` (:72) |
| 5. Texto sem escape | Regressão da interpolação escapada em `app/core/live_cell.py:27` | `test_tipo_desconhecido_sai_escapado` (app/core/tests/test_live_cell_exige_acao.py:72) |

RED, mutantes, suíte e eventual acusação de outras rotas aguardam execução pelo Code [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=app/ferias/views.py e app/core/live_cell.py, testemunha=login_required, tem_acao e resposta_acao, RED=app/ferias/test_corrigir_concluida.py e app/core/tests/, quem-mais-le=app/templates/ferias/_secao_colab.html:146, :162 e :166, juizes novos=0, padrao=Single Source of Truth.

## 02/01 02:42 · sessao 8cca6288b853 · PORTA-SEM-LOGIN · construtor · origem=Code

RESUMO: achado | proximo: revisar a correção defensiva | onde: app/ferias/views.py:421

Nenhuma alteração realizada. Os achados constam no censo fornecido, mas permanecem [nao verificado] no código da cópia.

## 02/01 02:42 · sessao 20a9278497dd · PORTA-SEM-LOGIN · construtor · origem=Code

RESUMO: achado | proximo: revisar as recusas e a cobertura de autenticação | onde: app/ferias/views.py:366

Nenhum arquivo alterado ou teste executado. Os achados permanecem [não verificado] na cópia local. [nao verificado]

## 02/01 02:42 · sessao c8a4bb8ce13c · PORTA-SEM-LOGIN · construtor · origem=Code

RESUMO: achado | proximo: revisão das recusas e cobertura de autenticação | onde: app/ferias/views.py:421

Nenhum arquivo alterado. Os achados constam no censo fornecido, mas permanecem [nao verificado] na cópia de trabalho.

_3387 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
