# CODEX-ESTADO

> Ultima resposta processada: **22/12/2026 13:02** · publicado em **22/12/2026 13:03** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 22/12 13:02 · sessao e9db9a23c0ea · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | proximo: registrar V3, seguir dossies e reancorar a sonda | onde: app/docs/RELATO.md:1005

1. **Correções de fundo resolvidas.** O diário permite que D–H prossigam enquanto A e B esperam. A causa E condiciona corretamente a baixa à prova pela regra. As substituições, preservações e restituições dos donos anteriores são coerentes. (CLAUDE.md:191, app/docs/LEIS.md:138, app/docs/CORTES.md:813-819,878,950, app/docs/PROMPTS.md:3545,3609)

2. **Números conferem.** Inclusive os 26/39 sem resposta do oráculo, a parcialidade da medida do motor e a repetição inválida das 07:32. A correção financeira dos normalizadores permanece [nao verificado]. (x_3_medida_fora.txt:1-26, app/docs/RELATO.md:1136,1179,1267)

3. **Ordem viável.** D, E e C compartilham `fechamento.py`. G consulta a grade de F, mas seu piso é independente. C depende do mapa publicado pelo motor e do tratamento dos casos sem resposta. Na O121, E tem interferência direta nas guardas, D/C são candidatos pela passagem do fechamento e G/H possuem leitores das guardas abrangidas pelo censo. F não apresenta conflito direto identificado. A interseção definitiva dos arquivos da O121 está [nao verificado]. Todas compartilham a catraca. (app/ponto/services/fechamento.py:255,1279,1480, app/ponto/services/cartorio.py:1388,1437, app/chamados/services/disputa_emissao.py:1231, app/docs/CORTES.md:960, app/docs/RELATO.md:1297,11723)

4. **Pronto alcançável condicionalmente.** **29 = 23 + 2 + 1 + 3.** A gd `9a3d7bc21` está documentada como aprovada em cópia, pendente de pouso e responsável pela baixa de um J. `data_de_adesao` está fora do contador. O saldo final será 3 mais eventuais J sem cura ou prova. O círculo do 20/20 continua corretamente remetido ao chat. (app/ponto/tests/test_contract_no_batida_date.py:173-344,390-409, app/docs/RELATO.md:1012,1818,1879, app/core/contratos_estruturais.py:225-231, app/docs/BACKLOG.md:2425)

5. **Motor e exportada.** Nenhuma ampliação do `!`. Permanecem o portão V4, os 15 casos RED, as quatro invariantes e a proibição de tocar o gravado exportado. (app/docs/CORTES.md:878-879,950, app/docs/PROMPTS.md:3700, app/docs/LEIS.md:160-161)

6. **Divergências novas de fundo: zero.** Voltam ao chat a medida e os avais específicos de A/B, a solução do círculo da VAO e eventual lei ainda necessária sobre o período sem dia conhecido. H deve preservar o contraexemplo que barrou jga6. (app/docs/RELATO.md:38,1297,1301, app/docs/BACKLOG.md:2425)

**Citações:** nesta cópia, MOTOR-14-VOLTA está em `app/docs/CORTES.md:950`, a chamada em `app/ponto/motor_calculo_v2.py:2877-2878` e o pouso do último dia em `app/docs/RELATO.md:1022`.

Hash, execução da sonda reancorada, conteúdo dos logs ausentes e declarações de PROCUREI, OMITI e ATALHO [nao verificado].

## 22/12 12:59 · sessao 5a5b370f4d5c · DIA-DA-BATIDA-JUIZ-UNICO · censo · origem=Code

RESUMO: achado | proximo: construir D em uma volta após o pouso da O121, com RED histórico da cl1d e DIFF conjunto | onde: app/ponto/services/fechamento.py:396

# Dossiê — causa D da DIA-DA-BATIDA-JUIZ-UNICO

## 1. Mapa e diagnóstico

Os três lugares da causa D continuam presentes na cópia, registrados como J na catraca. As linhas atuais são diferentes das linhas dos anexos antigos. (`app/ponto/tests/test_contract_no_batida_date.py:337-342`)

| Lugar | Local atual | Decisão |
|---|---|---|
| 12 — Fatia | `app/ponto/services/fechamento.py:255,396-398` | Seleciona as batidas que o motor de cada vínculo recebe. Usa o dia civil local. |
| 13 — Descoberta | `app/ponto/services/fechamento.py:1044-1048` | Descobre dias com batida que nenhuma fatia cobriu. Usa o dia civil local. |
| 14 — Apropriação | `app/ponto/services/fechamento.py:1090-1095` | Apropria os minutos dos períodos órfãos pelo dia civil da entrada. |

O lugar 12 é compartilhado pelo fechamento mensal e pela autoridade do espelho. Os lugares 13 e 14 pertencem ao escritor mensal e alimentam também a lavratura diária. (`app/ponto/services/fechamento.py:1004-1012,1262-1264,1467,1530`; `app/ponto/services/espelho.py:1224-1236`)

### Alcance fornecido

| Lugar | Comp. 11 — pessoas/dias/min | Comp. 12 — pessoas/dias/min |
|---|---:|---:|
| 12 | 0/0/0 | 0/0/0 |
| 13 | 1/1/0 | 1/1/0 |
| 14 | 0/0/0 | 1/1/63,07 |
| 13 + 14 | 1/1/0 | 2/2/63,07 |

Universo de 601 pessoas, sem erros nas duas competências, conforme o anexo 3 e `app/docs/RELATO.md:1059`.

**Veredito.** A fatia já atende os casos medidos nas duas competências. A alternância A/B/A continua estruturalmente vulnerável. Os órfãos apresentam divergência efetivamente observada, incluindo 63,07 minutos na competência 12. O DIFF monetário depois da cura permanece [nao verificado]. (`app/ponto/services/fechamento.py:396-398,1044-1048,1090-1095`; `app/docs/RELATO.md:1059`)

## 2. Censo de leitores e escritores

### 2.1. Pertencimento à fatia

| Valor | Escritor | Leitores |
|---|---|---|
| `_batidas_do_dia` | `fechamento.py:255` | Geometria e seleção, `:256,389-398` |
| `batidas_geometria_com_dia` | `fechamento.py:256-259` | Agrupamento físico e reinclusão do envelope, `:262-263,395` |
| `batidas_por_dia` | `fechamento.py:261-263` | Julgamento das duas bordas de troca de vínculo, `:361-383` |
| `_dias_da_fatia` | `fechamento.py:332-334` | Cobertura, régua, bordas, seleção e filtro de anomalias, `:335,352-356,398,434` |
| `batidas_fatia` | `fechamento.py:396-398` | `motor.calcular_mes`, `:419-424` |
| `resultado` composto | `fechamento.py:425-445` | Mensal `:1008` e espelho `espelho.py:1234` |

Os dois chamadores diretos de produção de `apurar_por_fatia` são:

- `recalcular_fechamento_mes`, em `app/ponto/services/fechamento.py:1004`.
- `autoridade_do_periodo`, pelo alias `_apurar_por_fatia`, em `app/ponto/services/espelho.py:1224,1231`.

### 2.2. Descoberta e apropriação órfã

| Valor | Escritor | Leitores |
|---|---|---|
| `_dias_cobertos` | `fechamento.py:247,335` | `_Apuracao.dias_cobertos`, `:446`, consumido em `:1012,1048` |
| `_com_batida` | `fechamento.py:1045-1046` | Descoberta dos órfãos, `:1047` |
| `_dias_orfaos` | `fechamento.py:1042,1047` | Guarda, alvo, consulta, construção do motor, janela da passada e log, `:1049-1081,1098` |
| `_alvo` | `fechamento.py:1050` | Apropriação, `:1092` |
| `_r_orfa` | `fechamento.py:1079-1081` | Períodos normais e FT, `:1090` |
| `_d_orf` | `fechamento.py:1091` | Pertencimento e chave do agrupamento, `:1092-1094` |
| `_orfaos_por_dia` | `fechamento.py:1043,1093-1094` | Total e duas lavraturas, `:1095,1467,1530` |
| `_min_orfaos` | `fechamento.py:1041,1095` | Log e horas trabalhadas mensais, `:1096-1098,1262-1264` |

Referências da tabela relativas a `app/ponto/services/fechamento.py`.

A busca pelos símbolos das variáveis locais encontrou esses escritores e consumidores no fechamento. A chave persistida `o85_dia_sem_vinculo_min` tem escritor em `app/ponto/services/dia_pago.py:303`. O mapa também alimenta `DiaPago.horas_trabalhadas`, em horas, na linha 302.

### 2.3. Escrita persistente e leitores de dinheiro

- `FechamentoMensal` recebe as rubricas calculadas pela porta de fechamento, mediante `save()` ou atualização dirigida pela identidade. (`app/ponto/services/fechamento.py:1399,1420-1454`)
- `DiaPago.lavrar` recebe os mesmos períodos, o mapa da jornada e os órfãos. Escreve as linhas em transação, por colaborador, competência e versão. (`app/ponto/services/fechamento.py:1465-1480,1528-1537`; `app/ponto/services/dia_pago.py:300-303,377-395`)
- A versão `oraculo` também recebe os órfãos. Sua substituição posterior de rubricas precisa entrar no DIFF, pois pode substituir o valor inicialmente acumulado. (`app/ponto/services/dia_pago.py:348-361`)
- As portas de leitura do DiaPago incluem `soma_da_competencia`, `soma_do_periodo`, `linhas_do_periodo`, `pago_do_dia` e `rubricas_do_dia`. (`app/ponto/services/dia_pago.py:634,849,930,977,1007`)
- O retrato da exportada e o complemento de furo são escritores de escopos próprios. (`app/ponto/services/dia_pago.py:491,682,761-763`)

### 2.4. Portas indiretas, aliases e rotinas

| Consumidor | Referência atual |
|---|---|
| Recalcular frota | `app/ponto/services/fechamento.py:575-588` |
| Fechamento lido | `app/ponto/services/fechamento.py:2259-2268` |
| Evento, lavra no ato e revisão | `app/ponto/services/fechamento.py:2334,2375,2416,2488` |
| Reconciliação de chamados | `app/chamados/reconciliador.py:1760` |
| Folgas, inclusive passagem da função por argumento | `app/escala/folgas.py:998,1013,1049` |
| Regeneração exportada | `app/ponto/portas/regen_exportada.py:286` |
| Botão de fechamento | `app/ponto/views.py:1278` |
| Folha, alias `_recalc` | `app/folha/views.py:203-204` |
| DIFF da frota | `app/ponto/services/diff_frota.py:58,84-87` |
| Espelho, autoridade e resumo | `app/ponto/services/espelho.py:396,1309-1311,1376` |
| Gestão de HE | `app/ponto/services/autorizacao_he_periodo.py:96` |
| Porta do export | `app/folha/porta_export.py:77,273,394,540` |
| Classificação e exportação mensal | `app/folha/export.py:948,1030,1212` |
| Cartão | `app/relatorios/cartao_pela_celula.py:65,105,167` |
| PDF | `app/relatorios/pdf_espelho.py:176-180` |
| Extrato | `app/relatorios/views.py:559-570` |
| Calendário | `app/colaboradores/services/calendario.py:26-27` |
| App | `app/api/views.py:1314,1430` |
| Ranking de HE | `app/folha/services/ranking_he.py:213` |
| Foto do chamado | `app/chamados/services/foto_e4b.py:339` |

Chamadores por comando, com caminho relativo a `app/ponto/management/commands/`:

- `recalcular_fechamento.py:130`
- `lavrar_dias_pagos.py:108`
- `apurar_furo_da_exportada.py:111`
- `aplicar_09_corte_b.py:230`
- `plano_b_no_dinheiro.py:110`
- `folga_que_sumiu.py:70`
- `celula_veredito_velho.py:176`
- `diff_reclassificar_partido.py:194,256`
- `medir_p95_juiz_unico.py:62`
- `desvio_o68b.py:94`
- `diff_calculador.py:128,150`
- `diff_janela_he.py:59`
- `aplicar_09_he_intra.py:87`
- `mapa_divergencia.py:70`

Simulação da folha em `app/folha/management/commands/simular_folha.py:123,130`. Instrumentos adicionais em `app/scripts/medir_custo_frota_razao.py:58` e `bin/ensaio_reversao_o263_sombra.sh:196`.

O cron `pre_fechamento` está registrado às 05:35, mas seu comando declara que a atuação consiste em conferência e alerta. A periodicidade efetiva das chamadas indiretas da causa D está [nao verificado]. (`app/config/crons.py:447`; `app/folha/management/commands/pre_fechamento.py:9`)

Templates que recebem os valores ou oferecem o ato:

- `app/templates/ponto/_fech_linha.html:49`
- `app/templates/ponto/partials/painel_fechamento.html:32,116`
- `app/templates/ponto/fechamento.html:102,204`
- `app/templates/relatorios/horas_mes.html:67`
- `app/templates/chamados/fio_colaborador.html:52`

### 2.5. Testes com dependência direta da fatia [nao verificado]

Censo dos módulos que nomeiam, chamam, substituem ou fiscalizam diretamente `apurar_por_fatia` ou sua devolução, sob `app/ponto/tests/`.

| Arquivo | Linhas relevantes |
|---|---|
| `test_composicao_de_fatias_e_total.py` | 86, 104, 127, 165, 197, 284 |
| `test_premarcacao_sem_marcos.py` | 58, 71, 255, 271 |
| `test_ramo2_heranca_vao.py` | 142, 160, 183, 248, 334, 392, 417, 522, 743, 758, 837, 841, 905, 937, 943, 958, 977 |
| `test_feriado_um_juiz.py` | 109, 374, 1109, 1169, 1253 |
| `test_feriado_um_juiz_porta.py` | 410, 421, 1084, 1092, 1185, 1193 |
| `test_ultimo_dia_da_competencia.py` | 179, 199 |
| `test_razao_sobra_fechamento.py` | 143-145 |
| `test_razao_sobra_c11_sem_banco.py` | 271 |
| `test_ramo2b_c2u_export.py` | 16 |
| `test_he_pendente_identity_map.py` | 53, 117-129 |
| `test_o116_lavratura_le_o_dia_do_motor.py` | 140 |
| `test_selo_turnos_abertos_gravados.py` | 31 |
| `feriado_um_juiz_mutantes.py` | 408-409, 507-508, 541-542, 854-857 |

Catracas adicionais em `app/escala/tests/test_contract_juiz_escala.py:81,249`, `app/folha/tests/test_e4_parte5_dinheiro.py:124` e `app/core/tests/test_medida_turno_do_par.py:298-299`.

O censo está fechado lexicalmente para os três locais e seus valores intermediários. A enumeração transitiva de todos os consumidores de todas as rubricas persistidas, inclusive referências dinâmicas, permanece [nao verificado].

## 3. Leis herdadas

| Lei | Aplicação |
|---|---|
| L-001, L-002 | Cura na origem e leitura da autoridade existente. (`app/docs/LEIS.md:59-60`) |
| L-003, L-004 | Medir pela função real e respeitar o escopo literal do aval. (`app/docs/LEIS.md:61-62`) |
| L-006, L-007 | Cadastro determina a régua, estado tem escritor declarado. (`app/docs/LEIS.md:64-65`) |
| L-020, L-021 | DNA da célula e vigência do vínculo. (`app/docs/LEIS.md:71-72`) |
| L-024, L-025 | Previsto pela grade e universo apurável sem retratadas. (`app/docs/LEIS.md:75-76`) |
| L-026, L-085, L-090 | Competência pelo corte da empresa e jornada pelo dia de início. (`app/docs/LEIS.md:77,119,125`) |
| L-030, L-031, L-032 | Preservar batida de chão, intervalo e pré-assinalação. (`app/docs/LEIS.md:78-82`) |
| L-084, L-086, L-093, L-097 | Preservar a régua vigente de pontualidade, feriado, folga, teto e HE. (`app/docs/LEIS.md:113,117-120`) |
| L-088, L-103 | Distinguir furo, falta e dia sem par. (`app/docs/LEIS.md:122,131`) |
| L-099 | Cadastro e batida têm donos próprios. Estrutura deve ser determinística e idempotente. (`app/docs/LEIS.md:124`) |
| L-092, L-094, L-113 | Respeitar gravado protegido, DIFF e rito de impacto financeiro. (`app/docs/LEIS.md:114,127,160`) |
| L-095 | Dinheiro diário lavrado, com procedência. (`app/docs/LEIS.md:115`) |
| L-110 | Gabarito escrito pela regra aplicada ao cadastro e às batidas. (`app/docs/LEIS.md:138`) |
| L-132 | Jornada nova após troca de vínculo, com o alerta de descanso existente. (`app/docs/LEIS.md:155`) |

Cortes aplicáveis:

- `PDF-SEM-REGRA-PROPRIA`, autoridade do dia da marca. (`app/docs/CORTES.md:430`)
- `LEIS-AGRUPA-87-0612-1900`, reconhecimento do dia sem reclamante pela própria autoridade. (`app/docs/CORTES.md:759`)
- `DIA-DA-BATIDA-DIVIDA-A-ZERO`, proibidos de juiz novo, afrouxamento da catraca e mudança simultânea de regra. (`app/docs/CORTES.md:809-814`)
- `MOTOR-14-VOLTA`, teto de uma volta e proibição de dia desconhecido derrubar mensal ou reter TXT. (`app/docs/CORTES.md:946`)
- `DIA-POR-CAUSA-V2`, conforme anexo 1, reúne os três lugares em uma construção, depois da O121. Sua inscrição literal na cópia está [nao verificado].

O corte O85 conserva o trabalho cru de quem possui vínculo na janela e tem um trecho descoberto. Cadastro sem vínculo nem célula na janela inteira segue para tratamento humano. (`app/ponto/services/fechamento.py:1019-1040`)

## 4. Contrato de entrada

### 4.1. Dia da batida

A autoridade atual é `ponto/turnos.py::dia_das_batidas`, que devolve `{PK: date}`. A marca reclamada recebe `data_turno`. A marca viva apresentada e sem turno reclamante recebe, pela própria autoridade, o dia em que aconteceu. (`app/ponto/turnos.py:3041-3068,3119-3128`)

**Atenção à evolução desde a cl1d.** O juiz atual carrega o histórico apurável do colaborador. A janela informada seleciona as PKs e os turnos apresentados na resposta. Reduzir a alimentação ao pad mensal pode mudar a resposta de uma PK cujo efeito vem de uma jornada anterior. (`app/ponto/turnos.py:3060-3068,3165-3207,3239-3245`)

| Aspecto | Contrato |
|---|---|
| Identidade | PK da batida, inclusive em instantes coincidentes. (`turnos.py:3057-3059`) |
| Universo | `batidas_apuraveis`, filtragem de `retratada_em`, com ordem temporal. (`turnos.py:2997-3028`) |
| Janela de trabalho | Datas da competência da empresa e busca física com pad. (`ponto/janelas.py:12`; `fechamento.py:885-889`) |
| Vínculo | `vinculo_do_dia` com geradora vigente e candidatos carregados. (`escala/alimentacao.py:240-299`) |
| DNA | Células históricas, inclusive geradoras do pad. (`turnos.py:3209-3238`) |
| Cobertura | Dias efetivamente visitados pela fatia. (`fechamento.py:332-335`) |

Referências relativas a `app/`.

### 4.2. Carga e custo

A solução mínima recomendada é obter uma resposta histórica por colaborador/intervalo, compartilhada entre a seleção de fatias e a descoberta de órfãos. As duas portas de produção devem receber a mesma semântica, com uma carga por ato. (`app/ponto/turnos.py:3041-3068,3154-3246`; `app/ponto/services/fechamento.py:1004,1045`; `app/ponto/services/espelho.py:1231`)

A porta singular, numa carga fria, realiza estruturalmente:

- Uma consulta de marcas históricas.
- Uma consulta de células históricas.
- Uma consulta de vínculos, com eventual consulta complementar de geradoras.

O DNA é extraído das células fornecidas, em memória. (`app/ponto/turnos.py:3165-3177,3209-3238`; `app/escala/alimentacao.py:54-80,107-163`; `app/escala/utils.py:85-108`)

Existe também a `CargaDaJanela.dia_das_batidas`, compartilhando a resposta histórica com os leitores de turnos. Sua construção dispõe de vínculos e células em lote. O uso e o momento de carregamento precisam preservar o selo de fatos intercalados entre pessoas da última fatia. (`app/ponto/turnos.py:3309-3359,3366-3409`; `app/ponto/tests/test_ultimo_dia_da_competencia.py:153-209`)

Quantidade total de consultas, latência e memória adicional nas 601 pessoas [nao verificado]. A sonda deve medir por pessoa, quantidade de fatias e quantidade de dias, com `CaptureQueriesContext`, exigindo ausência de consulta por PK e por dia.

### 4.3. Dia do período órfão

A fonte é `_r_orfa.dia_da_jornada`, consultada pelo `id()` do próprio período, incluindo FT. O motor publica o dia antes de inserir o período na lista e entrega o mapa no resultado. (`app/ponto/motor_calculo_v2.py:2876-2879,2911-2913,3146`)

Essa publicação ainda contém as decisões de fallback e herança do motor, pertencentes a outras construções. (`app/ponto/motor_calculo_v2.py:2798,2800-2828`)

## 5. Matriz pela regra, antes do código

Considero D = 09/12/2026, salvo indicação, empresa com corte 21, cadastro sem intervalo descontado e régua que preserve os minutos de relógio indicados. Rubricas legais de noturno, HE e tolerâncias dependem da configuração explícita da fixture. (`app/docs/LEIS.md:77,117,119,125`)

A coluna atual apresenta dedução pela leitura. A execução das fixtures nesta árvore está [nao verificado].

| Caso | Cadastro e batidas | Regra / RED obrigatório | Resposta atual |
|---|---|---|---|
| D1 — madrugada | Vínculo único, plantão D 23:50–07:50. E00:02/S07:50 em D+1. | 468 min em D. L-085. | O pad e o motor permitem o par em D. Controle de igualdade. (`fechamento.py:396-424`; `motor_calculo_v2.py:2798,2847-2850`) |
| D2 — A/B/A | A nas células D e D+2, B em D+1. Batidas de D1. | A recebe 468, B recebe 0; um par. L-020/L-085. | A exclui as duas marcas pelo dia civil interno de B. B pode receber o par e excluí-lo pelo dia da jornada. RED para a recuperação de 468 min. (`fechamento.py:240-245,332-335,396-398`; `motor_calculo_v2.py:2847-2850`) |
| D3 — B real | Cadastro de D2, mais E09:00/S13:00 em D+1, com pausa entre jornadas suficiente na fixture. | B mantém 240 min próprios. L-085/L-132. | A seleção civil entrega as marcas de D+1 a B. O valor integral com as quatro marcas depende do julgamento de borda. [nao verificado]. (`fechamento.py:356-398`) |
| D4 — troca | A até D, B desde D+1, plantão de A como D1. | 468 em A e zero em B. L-085/L-132. | O pad das duas fatias e o corte interno do motor existem. Controle da virada. (`fechamento.py:319-320,396-424`; `motor_calculo_v2.py:2847-2850`) |
| D5 — L-132 | D sem marcos, A termina em D, B começa D+1. E22/S02, E06/S11. | D=240, D+1=300, alerta de descanso de 4 h. L-132. | Há dois juízos da troca e condição de confirmação pelas duas pontas. Resultado exato [nao verificado]. (`fechamento.py:356-388`; `motor_calculo_v2.py:2813-2827`) |
| D6 — competência | Plantão de 20/12, E21/12 00:02/S07:50. | 468 na 12, zero na 01. L-085/L-090. | Motor possui guarda dos dois extremos. A descoberta órfã ainda candidata o dia civil se estiver descoberto. (`motor_calculo_v2.py:2847-2850`; `fechamento.py:1044-1048`) |
| D7 — falso órfão | Vínculo termina D, batidas de D1. | D+1 sai dos candidatos órfãos. 468 em D. | D+1 entra em `_dias_orfaos`. O valor produzido pela segunda passada depende do seu mapa. (`fechamento.py:1045-1081`) |
| D8 — órfãos espaçados | 06/12 descoberto E07/S11. Vínculo 07–09/12, plantão D1. Dia 10 descoberto. | 240 órfãos + 468 da fatia = 708 brutos. L-085/O85. | Alvo civil inclui 06 e 10. Se a passada devolver a noite em D, a apropriação civil admite novamente seus 468: total potencial 1176. (`fechamento.py:1045-1095`) |
| D9 — órfão verdadeiro colado | Vínculo acaba D. E08/S12 em D+1 como jornada independente. | 240 órfãos, sem HE, faltas ou DSR novos pelo O85. | A segunda passada tem consulta própria e admite o par pelo dia civil. Controle de preservação. (`fechamento.py:1024-1033,1064-1095`) |
| D10 — os dois consertos | Caso D8, mais jornada verdadeiramente órfã em 10/12, com separação suficiente. | D permanece coberto, 10 permanece órfão. O período de D fica fora da apropriação. | Curar somente a descoberta conserva a possibilidade de incluir o período civil de D em 10. (`fechamento.py:1047-1094`) |
| D11 — sem cadastro | Nenhum vínculo nem célula na janela, E07/S11. | Encaminhamento pelo corte de cadastro, sem pagamento automático O85. L-006/L-099. | A guarda `escalas_periodo` impede a passada. (`fechamento.py:1034-1044`) |
| D12 — retratada | Uma marca viva e outra retratada. | Retratada fora da apuração. L-025. | Consulta `_bap` e seleção de geometria excluem retratadas. (`fechamento.py:254-259,888,1064`; `turnos.py:3020-3028`) |
| D13 — sem reclamante | Marca viva, apresentada, sem turno que a reclame. | O dia sai da própria resposta do juiz. Zero de par quando não existe trabalho fechado. L-103. | A seleção usa civil diretamente. O resultado esperado do dia vem de `turnos.py:3119-3128`. |
| D14 — PK ausente | Marca apresentada cuja PK falta efetivamente no mapa. | Declarar ausência de resposta e provar que a PK não é apropriada por um dia inventado. | Os lugares 12 e 13 presumem o dia pelo instante. (`fechamento.py:255,1045`) |
| D15 — FT | Período FT da passada órfã com dia publicado pertencente ao alvo. | Seus minutos entram crus no O85. | O laço inclui FT, porém verifica a entrada civil. (`fechamento.py:1090-1094`) | [nao verificado]
| D16 — nada muda | Um vínculo, pares diurnos completos, dias civis e julgados iguais. | Mesmas rubricas, faltas, carimbos, pares, dias e totais nas duas portas. | As três seleções coincidem nesse cadastro. (`fechamento.py:396-398,1045-1048,1090-1095`) |

Referências da matriz relativas a `app/ponto/`, salvo LEIS.

### Controle adicional indispensável da cl1d

Geradora da véspera encerrada em 20/10, célula do pad fora da competência, marcas E22:00/S06:00 e outra S18:00. A ata da véspera tem precedência na reivindicação disputada de 06:00. A alimentação explícita do motor mantém sua própria carga e seu teto. O RED deve observar papéis e recusas nos dois julgamentos. 

[truncado em 20000 de 32138 caracteres]

## 22/12 12:59 · sessao b39eb01ddc1c · DIA-DA-BATIDA-JUIZ-UNICO · censo · origem=Code

RESUMO: achado | proximo: construir causa E em 1 volta apos D e pouso da O121 | onde: app/ponto/registro_batida.py:208

# Dossiê — causa E — DIA-DA-BATIDA-JUIZ-UNICO

**Veredito: abre com zero perguntas de lei.** A O121 resolveu parte da proteção das competências atingidas pelo ato humano. Restam plantios que chegam à guarda F6 sem o dia do turno, dois ramos de normalização civil a selar e código morto de adesão a retirar pela L-111. (`app/ponto/services/fechamento.py:2026-2092`, `app/ponto/services/justificativa.py:420-432`, `app/ponto/services/adesao.py:31-46`, `app/docs/LEIS.md:139`)

## 1. Mapa dos lugares

| Lugar | Decisão atual | Estado |
|---|---|---|
| `competencia_fechada` | Recusa ajuste quando encontra mensal aprovado ou exportado, consultando a competência física e, quando informado, o dia do turno. | Correto com os dois dias. Incompleto quando o escritor omite o turno. (`app/ponto/janelas.py:87-104`) |
| `_so_a_data`, aware | Localiza o instante no fuso e extrai a data civil. | Projeção legítima para a guarda física e normalização de entradas. (`app/ponto/services/fechamento.py:1949-1962`) |
| `_so_a_data`, naive | Extrai a data contida no datetime. | Projeção legítima quando a entrada é uma data administrativa declarada. (`app/ponto/services/fechamento.py:1949-1962`) |
| `data_de_adesao` | Retorna o dia civil da primeira batida viva, ordenada por timestamp. | Zero chamador de produção localizado. Ainda responde por meio de quatro testes. (`app/ponto/services/adesao.py:31-46`, `app/chamados/tests/test_orfa_sem_candidato.py:49`, `app/chamados/tests/test_emissao_reata_orfa.py:65`, `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:57`, `app/ponto/tests/test_cobparc_v4_procedentes.py:237`) |

**Uso estático na cópia:** quatro sítios produtivos chamam diretamente F6 e onze chamam `_so_a_data`. A frequência de execução de cada sítio em produção está [nao verificado]. O censo nominal segue abaixo.

## 2. Censo dos leitores e escritores

### 2.1 F6 — `competencia_fechada`

Os quatro leitores diretos são estes.

| Leitor | Entrada entregue hoje |
|---|---|
| `app/ponto/registro_batida.py:208` | Timestamp e `data_turno` opcional. |
| `app/ponto/services/flip_batida.py:72` | Timestamp e dia obtido de T1. |
| `app/chamados/services/materializacao.py:958` | Timestamp e dia da pergunta, que admite `None`. |
| `app/ponto/services/fechamento.py:2089` | Instante representativo de uma competência já selecionada pela composição da O121. |

A F6 é a autoridade registrada em `app/core/juizes.py:324`. O valor retornado é texto de recusa ou string vazia. O catálogo traduz a assinatura textual `competencia` + `reabra antes de ajustar` em `COMPETENCIA_APROVADA`. (`app/ponto/janelas.py:101-104`, `app/chamados/catalogo/recusa.py:50-58`)

**Censo dos escritores de batida alcançados pela guarda**

| Porta | Situação na cópia |
|---|---|
| Aprovação de exceção | Monta o instante pela data do chamado, calcula sequência e registra sem `data_turno`. (`app/chamados/services/acoes_chamado.py:36-55`) |
| Aprovação individual de justificativa | Entrega o dia do turno ao escritor somente quando encontra TXT. A porta avulsa já faz a consulta dupla antecipadamente. (`app/ponto/services/justificativa.py:378-382`, `:420-432`) |
| Materialização retroativa de saída | Mesmo comportamento da aprovação individual. (`app/ponto/services/justificativa.py:751-771`) |
| Lote de justificativas | Possui `j.data_turno`, porém registra a saída sem entregá-lo à F6. (`app/ponto/views.py:1791-1824`) |
| Resolver/trabalhou | Entrega o dia quando há motivo ou ato humano. O ramo legado admite `None`. (`app/ponto/services/veredito_celula.py:580-592`) |
| Resposta de hora da disputa | Entrega `_dia_de_turno_da_pergunta(p)`, cujo contrato admite ausência. (`app/chamados/services/materializacao.py:1730-1752`, `app/chamados/juizes.py:346-351`) |
| Resposta de primeira entrada com data e hora | Valida `_dia_do_plantio`, mas deixa de transportar esse dia ao escritor. (`app/chamados/services/materializacao.py:1865-1881`) |

A regularização externa entra pelo default que dispensa F6, pois passa `autoridade_humana=False`. As duas APIs e a triagem de marcação também chegam ao escritor de chão. São controles da fronteira da cura. (`app/chamados/services/regularizacao_ext.py:67-74`, `app/ponto/registro_batida.py:203-210`, `app/api/views.py:659`, `app/api/views_core.py:648`, `app/ponto/services/triagem_batida.py:715`)

O flip tem três portas produtivas: POST avulso, Resolver e comando automático. (`app/ponto/views.py:3497`, `app/ponto/services/veredito_celula.py:574`, `app/ponto/management/commands/flip_automatico.py:72`)

**Leitores da composição criada pela O121**

A composição `motivo_que_barra_ato_humano` torna obrigatório conservar as distinções entre o veto F6, o K6 da entrega, o holerite da pessoa, a tranca e a guarda de competência. (`app/ponto/services/fechamento.py:2026-2092`)

Censo dos consumidores produtivos da composição, incluindo os administrativos:

- `app/ponto/portas/celula.py:283,767`
- `app/ponto/views.py:1678,3351`
- `app/escala/folgas.py:143,305,447,529,862`
- `app/escala/management/commands/lavrar_foto_folgas.py:92`
- `app/chamados/services/tarefa_do_dia.py:621`
- `app/ponto/services/veredito_celula.py:283,529,564,608`
- `app/chamados/services/materializacao.py:902,955`
- `app/ponto/services/flip_batida.py:48,92`
- `app/ponto/services/fechamento.py:2109,2323,2470`
- `app/ponto/services/par_relampago_na_lista.py:339`
- `app/ponto/services/justificativa.py:380,754`
- `app/ponto/services/cartorio.py:1111`
- `app/ponto/services/declarar_dia.py:111`
- `app/colaboradores/services/pos_vinculo.py:74`
- `app/colaboradores/services/calendario.py:201,214,942`

**Testemunhas, comandos e cron**

- A oferta do flip usa `impedimento_flip_avulso` na fila e no calendário. (`app/ponto/views.py:3570`, `app/colaboradores/services/calendario.py:162,182`, `app/templates/ponto/flip_fila.html:17`)
- O painel de justificativa recebe `veto_aprovacao` e publica o impedimento. (`app/ponto/views.py:1678-1688`, `app/templates/ponto/partials/painel_justificativa.html:51-52`)
- A testemunha de materialização e a escrita consultam `_competencia_que_barra`. (`app/chamados/services/materializacao.py:1035,1052-1056,1080,1607,1723-1726`)
- A foto automática de folgas consulta as duas pontas do mês civil pela composição da O121, seguida da guarda de entrega. (`app/escala/management/commands/lavrar_foto_folgas.py:85-99`)
- Cron da foto às 05:47 e do flip automático às 07:49. (`app/config/crons.py:466,756`)

**Achado adicional da recusa:** a aprovação de exceção tenta acessar `_batida.justificativa` quando o escritor devolve conflito com `_batida=None`. O RED pela porta deve cobrar recusa declarada, sem anunciar sucesso nem encerrar o chamado. (`app/chamados/services/acoes_chamado.py:44-68`)

### 2.2 `_so_a_data` — onze chamadas produtivas

| Arquivo e linha | Finalidade |
|---|---|
| `app/ponto/services/fechamento.py:1986,1987` | Normalizar as pontas do intervalo de invalidação. |
| `app/ponto/services/fechamento.py:1999` | Converter a entrada antes de consultar a autoridade de competência. |
| `app/ponto/services/fechamento.py:2360` | Normalizar cada dia do evento antes da deduplicação por competência. |
| `app/ponto/services/fechamento.py:2465` | Acrescentar o instante físico à união dos dias da revisão C13. |
| `app/ponto/registro_batida.py:48` | Conferir distância física da célula para coalescer o disparo mensal. |
| `app/ponto/services/flip_batida.py:102` | Acrescentar a competência física à relavra avulsa. |
| `app/ponto/services/veredito_celula.py:657` | Acrescentar instantes dos plantios à relavra do Resolver. |
| `app/ponto/services/par_relampago_na_lista.py:110` | Conferir vínculos do dia físico e do turno. |
| `app/ponto/services/par_relampago_na_lista.py:361` | Delimitar faixa consultada pela oferta de restauração. |
| `app/ponto/services/par_relampago_na_lista.py:536` | Compor os dias cuja porta será reaberta após restauração. |

O retorno do normalizador apenas alimenta variáveis locais. Seus efeitos indiretos incluem seleção de competências, invalidação do carimbo, agendamento de relavra e viabilidade da revisão. (`app/ponto/services/fechamento.py:1986-2000,2151-2163,2355-2395,2465-2488`)

**Censo dos produtores de eventos**

- Criação e anotação de batida usam `_fechamento_por_evento`, que entrega `dias_da_jornada` obtidos do salvamento. Exclusão entrega a união dos dias atingidos. (`app/ponto/registro_batida.py:267-277,444-447`)
- Restauração C13 tem entrada específica com o timestamp e a união dos dias julgados. (`app/ponto/registro_batida.py:412-420`)
- HE e célula entregam datas declaradas. (`app/ponto/portas/he.py:250,549`, `app/ponto/portas/celula.py:1462,1628`)
- Aceite de folga e validação entregam o dia do fato. (`app/chamados/services/validacao.py:638,865`)
- Flip avulso e Resolver entregam representantes de competências previamente selecionadas. (`app/ponto/services/flip_batida.py:101-108`, `app/ponto/services/veredito_celula.py:655-664`)
- Justificativa avulsa pode entregar o próprio timestamp como representante da competência física com TXT. Esse consumidor requer normalização explícita antes da chamada se o contrato de evento passar a exigir `date` sem `dias_da_jornada`. (`app/ponto/services/justificativa.py:334-354`)
- A revisão do par chama o caminho síncrono para cada competência distinta. (`app/ponto/services/fechamento.py:2477-2488`)

**Achado:** há uma entrada genérica que ainda aceita implicitamente um instante sem dias julgados. A seleção `(quando,)` ocorre quando `dias_da_jornada is None`. O ramo síncrono também resolve diretamente a competência de `quando`. (`app/ponto/services/fechamento.py:2321-2335,2355-2365`)

Leitores produtivos de `invalidar_fechamento`, que passam pela normalização de intervalo: `app/ponto/services/ausencia.py:273`, `app/ponto/services/justificativa.py:452,793`, `app/ponto/views.py:1802` e `app/ponto/portas/celula.py:132`.

A autoridade de competência que esses adaptadores consomem é `competencias_do_intervalo`, que percorre as janelas da empresa. (`app/ponto/services/dia_pago.py:799-817`)

### 2.3 `data_de_adesao` e `primeira_batida`

Censo estático fechado dos chamadores encontrados:

| Função | Chamadores produtivos | Chamadores de teste | [nao verificado]
|---|---:|---|
| `data_de_adesao` | 0 | `app/chamados/tests/test_orfa_sem_candidato.py:49`, `app/chamados/tests/test_emissao_reata_orfa.py:65`, `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:57`, `app/ponto/tests/test_cobparc_v4_procedentes.py:237` |
| `primeira_batida` | 1, exclusivamente `data_de_adesao` | Mock em `app/ponto/tests/test_os6_turno_aberto_saida.py:514` |

A dependência interna está em `app/ponto/services/adesao.py:42`. Nos quatro testes, as chamadas conferem a preparação da fixture de outra regra. Os respectivos cenários de emissão, protesto e cobertura permanecem necessários. (`app/chamados/tests/test_orfa_sem_candidato.py:43-59`, `app/chamados/tests/test_emissao_reata_orfa.py:59-73`, `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:57-83`, `app/ponto/tests/test_cobparc_v4_procedentes.py:231-255`)

`ids_com_adesao` continua vivo. Seus leitores produtivos são `app/api/views_mensageria.py:1254`, `app/escala/services/furos_diarios.py:231` e `app/colaboradores/services/situacional.py:115,150`. A função inteira permanece pela consulta coletiva de existência de batida viva. (`app/ponto/services/adesao.py:48-65`)

Nenhuma chamada adicional por alias nominal, comando, cron ou template foi localizada. Invocação dinâmica externa à cópia está [nao verificado].

### 2.4 Testes e instrumentos que conhecem os contratos [nao verificado]

Além da bateria de adesão já enumerada, o censo das referências diretas encontrou:

- **F6:** `app/ponto/tests/test_f4e_ordem_batida.py:241-242`, `test_resolver_f1a.py:197,379,436,765,792,819,837,978,998,1084,1125`, `test_resolver_f1a_grade.py:170-177`, `test_resolver_passa_na_frente.py:484`, `test_e5_evento_mantem_o_gravado.py:108`, `test_dedup_retratada_c2.py:110`, `test_dia_batida_c1.py:49`, `test_juiz_unico_eventos.py:804` e `test_o121_gerar_txt_nao_fecha.py:333-351`.
- **F6 em chamados:** `app/chamados/tests/test_bug_par_projetado.py:813-855,946-950`, `test_bug_par_volta.py:134`, `test_bug_par_sem_banco.py:162`, `test_fila_validar_lote.py:171` e `test_dia_batida_c1.py:420`.
- **Normalizador:** `app/ponto/tests/test_resolver_f1a.py:158`, `test_resolver_passa_na_frente.py:142,214`, `test_razao_sobra_c15n_sem_banco.py:78,86`, `test_e5_evento_mantem_o_gravado.py:172`, `par_relampago_mutantes.py:300,359` e `app/chamados/tests/test_fila_validar_lote.py:177`.
- **Catracas:** `app/ponto/tests/test_contract_no_batida_date.py:257,343-344` e `app/core/tests/test_medida_turno_do_par.py:217,239,275,297`.

Os campos persistentes consultados incluem `Batida.timestamp`, `Batida.retratada_em`, `Justificativa.data_turno`, `Justificativa.saida_informada`, `Empresa.dia_inicio_competencia` e a tripla de competência com `FechamentoMensal.status`. O desenho proposto altera argumentos e decisões da guarda, sem alteração de esquema. (`app/ponto/models.py:28,72,149,154,413-415`, `app/colaboradores/models.py:46`)

## 3. Leis herdadas e cortes

| Lei | Consequência nesta causa |
|---|---|
| L-001, L-002 | Origem única do julgamento e testemunha consumindo a decisão da mesma autoridade. (`app/docs/LEIS.md:59-60`) |
| L-003 | Medir pela função real chamada pelo sistema. (`app/docs/LEIS.md:61`) |
| L-007 | Preservar escritor único e trilha. (`app/docs/LEIS.md:65`) |
| L-025 | Excluir retratadas da apuração. (`app/docs/LEIS.md:76`) |
| L-030 | Preservar a passagem do fato de chão pelo escritor. (`app/docs/LEIS.md:78`) |
| L-085, L-090 | Dia da jornada pelo turno e competência pelo corte da empresa. (`app/docs/LEIS.md:119,125`) |
| L-088, L-103 | Turno incompleto permanece em aberto e recebe zero declarado na apuração sem par. (`app/docs/LEIS.md:122,131`) |
| L-092, L-113 | Preservar o regime vigente do gravado, da fotografia TXT e das exceções autorizadas. (`app/docs/LEIS.md:127,160-161`) |
| L-099, L-110 | Coerência, idempotência e casos definidos pela regra antes do código. (`app/docs/LEIS.md:124,138`) |
| L-111 | Apagar as funções sem chamador produtivo e retirar as dependências de testes correspondentes. (`app/docs/LEIS.md:139`) |
| L-117 | Perguntas de lei sobem numeradas. (`app/docs/LEIS.md:140`) |
| L-121 | Reconstrução de projeções de competência aberta pela porta, com DIFF e reversão. (`app/docs/LEIS.md:144`) |
| L-132 | Respeitar a mudança de vínculo no julgamento do dia. (`app/docs/LEIS.md:155`) |

O aval novo substitui a ordem e o pronto anteriores. Para E, autoriza três transições J→P, guarda separada e retirada de adesão pela L-111. (`x_1_aval.txt:2,10,13,17`)

Valem as proibições de juiz novo, alteração conjunta da regra de cálculo, afrouxamento de catraca e toque no gravado exportado. (`app/docs/CORTES.md:814,946`, `x_1_aval.txt:15`)

## 4. Contrato de entrada e custo

### Guarda da marca

- **Unidade:** colaborador, instante físico, tipo da marca e dia julgado do turno.
- **Marca existente:** `dia_do_turno_da_batida(colab, batida)`.
- **Tentativa ainda sem PK:** `dia_do_turno_da_batida(colab, tentativa=(timestamp, tipo))`.
- **Plantio de marco de célula:** `dia_do_turno_da_celula(data)`.
- **Pergunta e justificativa:** transportar o dia já declarado na autoridade da pergunta ou do turno que a justificativa identifica. (`app/ponto/turnos.py:3084-3117`, `app/chamados/juizes.py:346-351`, `app/ponto/models.py:149`)

A marca viva sem turno reclamante recebe o dia físico **pelo próprio juiz**. `None` significa ausência do universo julgado, por exemplo uma marca retratada. São duas respostas distintas. (`app/ponto/turnos.py:3084-3109,3119-3128`)

### Carga

T1 consulta o histórico apurável da pessoa, ordenado por colaborador, timestamp e PK, incluindo as células, vínculos e DNA necessários. O pad limita a apresentação do resultado. (`app/ponto/turnos.py:3041-3068,3154-3251`)

A carga prevê:

- Uma leitura do histórico vivo de batidas.
- Uma leitura de células.
- Carga de vínculos em lote, declarada em duas consultas.
- DNA em memória quando as células já foram fornecidas.

(`app/ponto/turnos.py:3168-3179,3212-3247`, `app/escala/alimentacao.py:54,107`, `app/escala/utils.py:85-106`)

O custo completo de T1 por tentativa, incluindo todo o julgamento da ata, está [nao verificado].

**Cuidado de implementação:** aproveitar o julgamento transportado pelo chamador. Para listas, usar a carga histórica compartilhada, cujo exemplo já existe no calendário da O121. (`app/colaboradores/services/calendario.py:155-185`)

A guarda F6 consulta o corte e, no máximo, dois mensais distintos para um par de dias. Com empresa informada por PK, a leitura do corte pode realizar uma consulta adicional. (`app/ponto/janelas.py:47-60,96-104`)

Para `_so_a_data`, ambas as conversões são operações em memória. As consultas de competência e de fechamento pertencem a seus consumidores. (`app/ponto/services/fechamento.py:1949-1962,1993-2000`)

## 5. Matriz de casos

### 5.1 Guarda F6

Todos os casos de virada abaixo usam corte 21 e jornada de 20/11, 19:00, até 21/11, 02:00, salvo indicação. São 420 minutos brutos se o par for materializado. A jornada pertence a 20/11, pela L-085, e as datas alcançam as competências 11 e 12 pela L-090. (`app/docs/LEIS.md:119,125`)

| Caso | Resposta pela regra | Código atual e RED |
|---|---|---|
| E1. Comp. 11 aprovada, 12 aberta, ajuste legado de saída | Recusar pela F6 da competência do turno. | Com `data_turno=None`, consulta apenas 12. RED pelo lote e pelas portas legadas de plantio. (`app/ponto/views.py:1812-1820`, `app/ponto/janelas.py:98-104`) |
| E2. Comp. 11 aberta, 12 aprovada | Recusar pela competência física. | Já recusa. Controle contra mutante que elimina o dia físico. (`app/ponto/janelas.py:98-104`) |
| E3. Ambas aprovadas ou exportadas, sob F6 | Recusar antes de criar marca. | Já correto quando recebe ambos os dias. O teste atual varia a competência que recusa. (`app/ponto/tests/test_dia_batida_leitores_c4.py:19-39`) |
| E4. Ambas abertas | Autorizar pela guarda. Jornada em 20/11. | Guarda permite. RED cobra ausência de veto falso e conservação do destino do evento. (`app/ponto/janelas.py:104`, `app/ponto/registro_batida.py:267-277`) |
| E5. Comp. 11 com TXT, 12 aprovada sem TXT, ato avulso O121 | Preservar F6 em dezembro, mesmo havendo autorização da entrega em novembro. | Já composto pela O121. Controle obrigatório de GET e POST. (`app/ponto/services/fechamento.py:2075-2092`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:879-912,1017-1043`) |
| E6. TXT vigente e tranca, holerite próprio ou guarda que barra o ato | Recusar, conservando a fotografia e o gravado segundo o contrato da O121. | Já protegido pela composição. Manter os três casos separados. (`app/ponto/services/fechamento.py:2052-2074`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1656-1672`) |
| E7. Saída de chão em qualquer uma das competências | Registrar o fato conforme L-030 e realizar o evento pelo dia julgado. | F6 dispensada pelo caminho de chão. Controle existente. (`app/ponto/registro_batida.py:203-210,267-277`, `app/ponto/tests/test_ajuste_retroativo_folha_fechada.py:36-41,66-73`) |
| E8. A até 20/11, B desde 21/11. Par A de 19:00–02:00, novo par B de 06:00–08:50 | A recebe 420 minutos brutos em 20/11; B recebe 170 em 21/11. Guarda considera turno e instante de cada ajuste. L-132. | O escritor sem dia julgado conhece somente a competência física. Resultado monetário atual do caso inteiro [nao verificado]. RED cobra o dia entregue por T1 e os dois conjuntos de competências. (`app/docs/LEIS.md:155`, `app/ponto/turnos.py:3084-3109`, `app/ponto/registro_batida.py:208`) |
| E9. Marca viva que nenhum turno reclama | Dia físico atribuído por T1. Permite quando a competência consultada está livre. | T1 já fornece essa resposta. Controle contra r

[truncado em 20000 de 34664 caracteres]

## 22/12 12:58 · sessao 220d79601a4f · DIA-DA-BATIDA-JUIZ-UNICO · censo · origem=Code

RESUMO: achado | proximo: construir G depois do pouso da O121, D e E | onde: app/ponto/services/cartorio.py:1446

## 1. Mapa do lugar

**Dívida confirmada.** O cartório escolhe a primeira batida viva de toda a vida do colaborador, mas toma seu dia pela data civil. O piso correto já é respondido pelo juiz T1. (`app/ponto/services/cartorio.py:1444-1446`, `app/ponto/turnos.py:3041-3068`)

O piso alimenta `em_operacao_desde`, que determina a pré-adoção no supra-juiz. Pode alterar a classificação de furo e a acusação de cadastro, com consequências para cobrança e retenção. (`app/ponto/services/cartorio.py:1754-1759`, `app/ponto/supra_juiz.py:344,415-449,535-537`, `app/folha/export.py:1416-1423`)

Três consumidores irmãos já usam corretamente o histórico do juiz:

| Consumidor | Leitura |
|---|---|
| Supra-juiz, comando | Primeira ocorrência do mapa histórico. `app/ponto/management/commands/supra_juiz.py:110-115` |
| Emissor retroativo | Mesma leitura. `app/ponto/management/commands/emitir_furo_retroativo.py:60-65` |
| Reconciliador da grade | Primeira ocorrência por colaborador, em lote. `app/ponto/management/commands/reconciliar_grade.py:104-107` |

O cartório é acionado diariamente por empresa, pela vigia de hora a cada dez minutos e por eventos. (`app/config/crons.py:402,671`, `app/ponto/signals.py:114`, `app/chamados/signals.py:241`)

**Alcance medido:** zero pessoas e zero dias divergentes nas competências 11 e 12, no universo informado de 601 pessoas. Sítio 9, anexo fornecido `x_3_medida.txt:5,18`. Frequência efetiva das chamadas em produção [nao verificado].

## 2. Censo de leitores e escritores

### Superfície diretamente atingida

| Valor ou função | Escritor | Leitor |
|---|---|---|
| `_p` | Consulta da primeira batida viva | Conversão civil na linha seguinte. `app/ponto/services/cartorio.py:1444-1446` |
| `adesao` | `_julgar_colab_corpo` | Guarda de histórico vazio e argumento do classificador. `app/ponto/services/cartorio.py:1446,1452,1758` |
| `em_operacao_desde` | Argumento fornecido pelo consumidor | `classificar_dia`. `app/ponto/supra_juiz.py:257,344` |
| `pre_adocao` | `classificar_dia` | Ramo de furo e ramo de cadastro sem vínculo. `app/ponto/supra_juiz.py:344,415,535` |
| Dia por PK | `_dia_das_batidas_puro`, alimentado por T1 | `dia_das_batidas`. `app/ponto/turnos.py:3119-3128,3238-3247,3064-3068` |

Os quatro fornecimentos produtivos de `em_operacao_desde` encontrados são o ramo nunca bateu, o ramo normal do cartório e os dois comandos irmãos. (`app/ponto/services/cartorio.py:1523,1758`, `app/ponto/management/commands/supra_juiz.py:197`, `app/ponto/management/commands/emitir_furo_retroativo.py:110`)

### Chamadores produtivos

`_julgar_colab_corpo` tem três entradas diretas dentro de `julgar_colab`, correspondentes à primeira passada, ao rejulgamento após reconciliação e à releitura após emissão. (`app/ponto/services/cartorio.py:1131,1166,1223`)

Entradas de `julgar_colab` encontradas:

- `app/ponto/management/commands/processar_cartorio.py:69`
- `app/ponto/management/commands/celula_veredito_velho.py:172`
- `app/ponto/management/commands/lavrar_status_competencia.py:56`
- `app/escala/regua_defesa.py:690`
- `app/ponto/services/cartorio.py:2516`

Pela porta unitária `julgar_celula`, incluindo chamadas qualificadas pelo módulo:

- `app/ponto/signals.py:114`
- `app/chamados/signals.py:241`
- `app/chamados/reconciliador.py:899,901`
- `app/chamados/services/cobrar_dia.py:41`
- `app/ponto/portas/celula.py:569`
- `app/colaboradores/services/pos_vinculo.py:89`
- `app/ponto/services/veredito_celula.py:295,660`
- `app/ponto/services/justificativa.py:351`
- `app/ponto/services/flip_batida.py:105`
- `app/ponto/services/fechamento.py:2477`
- `app/ponto/services/furos_sem_cobranca.py:128`
- `app/ponto/services/vigia_de_hora.py:183`
- `app/ponto/management/commands/rejulgar_ausencia_em_folga.py:78`
- `app/ponto/management/commands/curar_residuo_bug115.py:146`

A passagem adiada após commit também retorna pela porta unitária. (`app/ponto/services/cartorio.py:2461-2469`)

### Valores derivados e persistência

O piso é uma variável local. Os possíveis efeitos persistidos seguem pelas portas existentes:

- Classificação, `out['cods']`, emissão e fábrica de perguntas. (`app/ponto/services/cartorio.py:1784-1787,2098-2144,1177-1192`)
- `CelulaDia.protestos`, `veredito`, `veredito_via`, `veredito_em`, ata e status, pela porta de lavratura. (`app/ponto/portas/celula.py:1753-1790`)
- Carimbo e insumos pela porta `carimbar`. (`app/ponto/portas/celula.py:1868-1889`)
- `FURO_PRE_ADOCAO` integra a lista de protestos isentos de cobrança do colaborador. (`app/ponto/supra_juiz.py:49-51`)
- Retenção do TXT, prévia e lista fora da folha leem a consequência lavrada. (`app/folha/export.py:1416-1423,1478`, `app/folha/previa.py:180`, `app/folha/fora_da_folha.py:125`)
- Reconciliador de chamados e vigia de furos leem os protestos que autorizam cobrança. (`app/chamados/reconciliador.py:1082`, `app/ponto/services/furos_sem_cobranca.py:35,56`)

Nenhuma referência direta ao piso foi encontrada em templates ou JavaScript. Chamadas dinâmicas externas à cópia [nao verificado].

### Código sem chamador produtivo — pertence à E

`data_de_adesao` chama `primeira_batida`; ambas conservam a derivação civil. (`app/ponto/services/adesao.py:31-45`)

O censo estático encontrou apenas estes consumidores de teste: [nao verificado]

- `app/chamados/tests/test_orfa_sem_candidato.py:27,49`
- `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:27,57`
- `app/chamados/tests/test_emissao_reata_orfa.py:21,65`
- `app/ponto/tests/test_cobparc_v4_procedentes.py:221,237`
- Dublê de `primeira_batida` em `app/ponto/tests/test_os6_turno_aberto_saida.py:514`.

O mesmo módulo contém `ids_com_adesao`, com consumidores produtivos em `app/api/views_mensageria.py:1233`, `app/escala/services/furos_diarios.py:230` e `app/colaboradores/services/situacional.py:114`. A retirada pela L-111 cabe à causa E, conforme anexo 1, item (2). (`app/docs/LEIS.md:139`)

## 3. Leis e cortes herdados

| Lei | Aplicação em G |
|---|---|
| L-001, L-002, L-011 | Leitura da autoridade existente, sem derivação paralela nem juiz novo. `app/docs/LEIS.md:59-60,69` |
| L-007 | Escrita pelos pontos canônicos de lavratura. `app/docs/LEIS.md:65` |
| L-025 | Universo apurável exclui retratadas. `app/docs/LEIS.md:76` |
| L-073, L-088 | Respeitar o encerramento do turno e o significado de furo. `app/docs/LEIS.md:102,122` |
| L-085 | Jornada pertence ao dia de início. `app/docs/LEIS.md:119` |
| L-026, L-090 | Competência pela janela do cadastro da empresa. `app/docs/LEIS.md:77,125` |
| L-099 | Coerência entre os leitores, determinismo e idempotência. `app/docs/LEIS.md:124` |
| L-101 | Cron de prazo delega ao juiz existente. `app/docs/LEIS.md:129` |
| L-110 | Casos pela regra antes do código. DIFF mede impacto. `app/docs/LEIS.md:138` |
| L-111 | Extinção das funções sem chamador produtivo. `app/docs/LEIS.md:139` |
| L-112, L-132 | Início declarado do vínculo e separação das jornadas na troca. `app/docs/LEIS.md:162,155` |
| L-123, L-124 | Padrão declarado e horizonte de relavratura. `app/docs/LEIS.md:146-147` |
| L-092, L-094, L-113 | Proteções do gravado, DIFF e trilha, observadas as emendas. `app/docs/LEIS.md:114,127,160-161` |

Cortes aplicáveis:

- PDF-SEM-REGRA-PROPRIA estabelece o juiz como fonte do dia e o tratamento da marca sem turno reclamante. (`app/docs/CORTES.md:430`)
- LEIS-AGRUPA-87-0612-1900 reforça o universo apurável e o dia dado pelo juiz. (`app/docs/CORTES.md:759`)
- DIA-DA-BATIDA-DIVIDA-A-ZERO mantém as proibições de juiz novo, afrouxamento da catraca e mudança concomitante de cálculo. (`app/docs/CORTES.md:814`)
- MOTOR-14-VOLTA mantém a proibição de tocar gravado exportado e o encerramento ao estourar o teto. (`app/docs/CORTES.md:946`)
- DIA-POR-CAUSA-V2 determina G isolada, depois de D, E e do pouso da O121 nos arquivos envolvidos. Fonte: anexo 1, item (2). Registro independente desse novo aval na cópia [nao verificado]. [nao verificado]

## 4. Contrato de entrada e custo

**Autoridade:** `ponto.turnos.dia_das_batidas(c, None, None)`. O resultado é um mapa `{PK da batida: date}`, produzido pelo julgador histórico T1. (`app/ponto/turnos.py:3041-3068`, `app/core/juizes.py:408`)

| Dimensão | Contrato |
|---|---|
| Unidade | Um colaborador, uma PK como identidade da marca. `app/ponto/turnos.py:3057,3064` |
| Universo | Vida inteira, inclusive anterior à janela de células julgadas. `app/ponto/turnos.py:3172-3177,3181,3200-3207` |
| Exclusões | Retratadas. Batida pendente de aprovação integra o universo. `app/ponto/turnos.py:2997-3029` |
| Ordem | Instante crescente, desempate pela PK. `app/ponto/turnos.py:3176` |
| Cadastro | Células, DNA, vínculos históricos e geradoras da janela histórica. `app/ponto/turnos.py:3209-3239` |
| Seleção | Valor da primeira chave na ordem do mapa. `app/ponto/management/commands/supra_juiz.py:114-115` |
| Marca sem turno reclamante | O próprio juiz publica o dia local dela. `app/ponto/turnos.py:3119-3128,52-55` |
| Histórico vazio | Mapa vazio; piso ausente. `app/ponto/turnos.py:3200-3207,3065-3068` |

**Custo estático da troca:**

- Hoje, uma consulta `first()` por passada do corpo. (`app/ponto/services/cartorio.py:1444-1446`)
- A carga histórica tem uma consulta de batidas, uma de células, uma de vínculos e eventual complemento de geradoras. São três ou quatro consultas explícitas de alimentação com histórico não vazio. (`app/ponto/turnos.py:3172-3177,3216,3229-3231`, `app/escala/alimentacao.py:75-80,150-162`)
- Sem histórico, a saída ocorre depois da consulta de batidas. (`app/ponto/turnos.py:3206-3207`)
- O DNA aproveita as células carregadas. (`app/ponto/turnos.py:3237`, `app/escala/utils.py:91-109`)
- A grade já consulta T1, porém retorna turnos da janela e pode fornecer células próprias à carga. Isso exige cuidado ao tentar aproveitar essa leitura para obter o piso da vida inteira. (`app/escala/utils.py:1604-1611`, `app/ponto/turnos.py:1864-1884`)

Custo SQL total, consultas indiretas, memória e tempo de pareamento [nao verificado]. A escala da carga cresce com o histórico. O orçamento deve ser medido por ato e por passada, incluindo as releituras do cartório. (`app/ponto/turnos.py:3199-3247`, `app/ponto/services/cartorio.py:1131,1166,1223`)

## 5. Matriz pela regra antes do código

D = dia de início declarado da jornada. Para a jornada noturna, considerar 23:50–07:50, sem pausa declarada. Os minutos da matriz são minutos brutos de relógio. A referência da jornada noturna está na fixture existente. (`app/ponto/tests/test_pisos_adesao_f5.py:38-61,71-76`)

As respostas atuais abaixo são deduções da leitura. Execução dos casos novos e RED efetivo [nao verificado].

| Caso e cadastro/batidas | Resposta pela regra | Código atual | RED exigido |
|---|---|---|---|
| G1. Primeira jornada diurna, E07:00/S19:00 em D | Piso D. Dias anteriores elegíveis são pré-adoção. L-085. | Piso D. | Controle de igualdade com os irmãos. `app/ponto/tests/test_pisos_adesao_f5.py:169-185` |
| G2. Primeira jornada noturna, E00:02/S07:50 em D+1 | Piso D, 468 min brutos. L-085. | Piso D+1. Com fato corretamente reconhecido, o ramo de furo total fica fora. | Capturar `em_operacao_desde=D` e duas marcas em D pela porta real. `app/ponto/services/cartorio.py:1446,1706-1708,1758`, `app/ponto/supra_juiz.py:394-397` |
| G3. Mesma escala, apenas E00:02 em D+1 | Piso D; jornada aberta, zero minuto de par fechado. L-085/L-088/L-103. | Piso D+1. | Piso correto e tratamento existente da ponta. `app/ponto/supra_juiz.py:519-531`, `app/docs/LEIS.md:131` |
| G4. Mesma escala, apenas S07:50 em D+1 reclamada por T1 | Piso D; entrada faltante segue pela regra da ponta. | Piso D+1. | Conferir primeiro o dia pelo juiz real e depois o argumento da lavra. `app/ponto/turnos.py:3084-3110`, `app/ponto/services/cartorio.py:1446` |
| G5. Primeira marca retratada em D−2; primeira viva diurna em D+2 | Piso D+2; D continua pré-adoção quando elegível. L-025. | Já acerta a exclusão. | Nenhuma retratada pode definir o piso. `app/ponto/tests/test_pisos_adesao_f5.py:142-167` |
| G6. Sem marca viva, inclusive quando a única marca foi retratada | Piso ausente; conservar a precedência do ramo nunca bateu, inclusive cobertura e folga. | Entra nesse ramo. | Controle de trabalho, folga, cobertura e ausência de emissão. `app/ponto/services/cartorio.py:1452-1576` |
| G7. Primeira PK é pausa solta S00:01 de D+1; par posterior pertence a D | Piso D+1, conforme a primeira marca. | Piso D+1. | Mutante `min(mapa.values())` deve morrer. `app/ponto/tests/test_pisos_adesao_f5.py:292-305` |
| G8. Virada da competência, D=20/12, E00:02/S07:50 de 21/12, corte 21 | Piso 20/12; jornada de 468 min brutos pertence à comp. 12. L-085/L-090. | Piso 21/12, comp. 01 pela data civil. | Piso em dezembro; preservar as duas consultas de competência da O121. `app/docs/LEIS.md:119,125`, `app/ponto/services/fechamento.py:2026-2048` |
| G9. A contém a jornada noturna de D; B diurno desde D+1 | Jornada reclamada por A dá piso D. Jornada nova de B pertence a B. L-085/L-132. | Primeira marca após meia-noite dá piso D+1. | Fixture com os dois vínculos, validando pela resposta de T1 e sem transferir par novo. `app/ponto/turnos.py:1927-1966`, `app/docs/LEIS.md:155` |
| G10. A/B, par 22:00–02:00 e novo par 06:00–11:00 depois da troca | Piso D; 240 min em D e 300 em D+1. L-132. | Piso D pela primeira entrada civil. | Controle da primeira PK e da separação das jornadas. `app/docs/LEIS.md:155` |
| G11. Primeira marca viva sem turno reclamante | Piso é o dia que T1 publica para a marca sem reclamante. | Coincide quando o juiz publica o civil. | Proibir fallback próprio e preservar a marca espúria. `app/ponto/turnos.py:3044-3046,3119-3128` |
| G12. Falha técnica da carga histórica | Propagar a falha. Histórico vazio é uma resposta válida distinta. L-001/L-002. | A consulta civil pode responder sem executar o julgamento histórico. | Interpor exceção na autoridade e verificar ausência de lavratura fundada em piso inventado. `app/ponto/services/cartorio.py:1259-1286` |
| G13. Primeira marca de jornada antiga, fora da janela atual | Piso continua o da primeira marca de toda a vida. | A consulta sem corte já conserva essa propriedade. | Julgar janela distante; matar mutante com mapa limitado a `d0,d1`. `app/ponto/services/cartorio.py:1444-1446`, `app/ponto/turnos.py:3181,3241-3245` |
| G14. D−1 era dia previsto sem marca, antes da primeira jornada de G2 | Continua pré-adoção, quando satisfeitos os demais portões. | Mesmo resultado. | Controle de ausência de cobrança anterior à adesão. `app/ponto/supra_juiz.py:394-418` |
| G15. Registro retroativo anterior à primeira marca ou retratação da primeira | A próxima carga deve escolher a nova primeira PK viva. | Reconsulta a primeira viva civil. | Interpor alterações antes/depois da leitura e exigir uma única fotografia ordenada para a escolha. `app/ponto/tests/test_pisos_adesao_f5.py:196-237,239-276` |

**Distinção importante em G11/G12:** o mapa histórico integral começa com todas as PKs apuráveis e substitui os dias das reclamadas. Uma PK viva sem reclamante possui resposta do juiz; uma PK retratada fica fora da apuração. Uma falha técnica deve seguir a propagação existente. (`app/ponto/turnos.py:3172-3177,3201,3119-3128`, `app/ponto/services/cartorio.py:1259-1286`)

### Ressalva à conclusão do laudo antigo

O efeito do piso não fica limitado ao furo por ausência de fato. O supra-juiz também lê `not pre_adocao` no ramo de trabalho sem vínculo e previsto zero. É necessário um controle adversarial desse segundo leitor, inclusive com os portões da O121. Existência produtiva de uma combinação que altere seu resultado [nao verificado]. (`app/ponto/supra_juiz.py:535-537`, `app/ponto/services/cartorio.py:1314-1331`)

## 6. Desenho mínimo da cura

Substituir as linhas 1444–1446 pelo consumo do mapa histórico, seguindo os comandos irmãos:

```python
from ponto.turnos import dia_das_batidas

dias_por_batida = dia_das_batidas(c, None, None)
adesao = next(iter(dias_por_batida.values()), None)
```

Proposta fundada em `app/ponto/management/commands/supra_juiz.py:110-115` e `app/ponto/turnos.py:3064-3068,3119-3128,3176`.

A leitura fica fora do laço das células. Retirar o parâmetro `Batida` do corpo privado e sua passagem por `_kw`, pois essa consulta é o uso vivo desse parâmetro. (`app/ponto/services/cartorio.py:1045,1114-1117,1289,1444-1446`)

### Arquivos e testes [nao verificado]

| Arquivo | Intervenção proposta |
|---|---|
| `app/ponto/services/cartorio.py:1444-1446` | Migrar a fonte do piso. |
| `app/ponto/tests/test_pisos_adesao_f5.py:89-110,121-167,292-305` | Acrescentar a porta real do cartório à prova de igualdade dos pisos, mais casos G da matriz. |
| `app/ponto/tests/test_contract_no_batida_date.py:319` | Retirar a entrada J quando sua expressão tiver desaparecido. |

Dublês que executam o corpo real e precisam receber a nova fronteira de leitura, conforme necessário:

- `app/chamados/tests/test_o66_classe_c_memoria.py:109,173,177`
- `app/chamados/tests/test_e3_pos_suite_sem_banco.py:165,181,185`
- `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:123,138-141`
- `app/ponto/tests/test_ausencia_ata_dispensa.py:151,159-163`
- `app/ponto/tests/test_e3_nb_impressao_memoria.py:161,196-201`
- `app/ponto/tests/test_e4b_c5_sem_banco.py:1246,1279`
- `app/ponto/tests/test_os6_turno_aberto_saida.py:504,528-529`

A necessidade exata de ajuste de cada dublê será confirmada pela execução [nao verificado].

Testes de proteção do entorno: [nao verificado]

- Nunca bateu e readesão. `app/ponto/tests/test_cartorio_nb_readesao.py:11`, `app/ponto/tests/test_x1_folga_sem_adesao.py:83,254-323`.
- Impressão, cobertura e status. `app/ponto/tests/test_selo_b5u_nunca_bateu_ve_ausencia.py:53-70`, `app/ponto/tests/test_e3_nb_impressao_memoria.py:250-293`.
- Competência entregue e ato humano. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:631-660,1460-1498,1571-1672`.
- Custo no caminho da batida. `app/ponto/tests/test_selo_chokepoint_escrita.py:343-354,491-534`.

### Impressão e relavratura

A impressão atual inclui as marcas vizinhas, cadastro e demais insumos, mas o piso absoluto não integra o hash. Existe saída por impressão igual antes da classificação. A sonda deve comparar a classificação forçada e a passagem ordinária, para verificar eventual estoque com classificação anterior. (`app/ponto/services/cartorio.py:504-594,1663-1691`)

Proposta de escopo: conservar o mecanismo de impressão e tratar eventual estoque divergente pela relavratura autorizada e pelo horizonte existente. Necessidade de alterar o hash [nao verificado]. (`app/docs/LEIS.md:147`, `app/ponto/services/cartorio.py:1017-1021`)

### Catracas e mutantes

- Remover **somente o J** da linha 319. O P da carga civil vizinha continua legítimo. (`app/ponto/tests/test_contract_no_batida_date.py:318-320`, `app/ponto/services/cartorio.py:1619-1620`)
- A catraca compara sítios efetivos com o registro e acusa registros obsoletos. (`app/ponto/tests/test_contract_no_batida_date.py:416-446`)
- O registro da cópia contém 29 ocorrências J, consideradas as ordens múltiplas. G quita uma ocorrência. A célula estrutural continua vinculada ao saldo real. (`app/ponto/tests/test_contract_no_batida_date.py:298-344,390-409,599-605`, `app/core/contratos_estruturais.py:225-231`)
- Mutantes obrigatórios: retorno ao civil; `min()` dos dias; primeira PK por ordem de inserção; recorte pela competência; inclusão de retratada; exceção transformada em histórico vazio; leitura por célula; perda das guardas de entrega. (`app/ponto/tests/test_pisos_adesao_f5.py:121-167,196-339`, `app/ponto/services/cartorio.py:1107-1119,1427-1435`)

Nenhuma baixa de teto de consultas pode ser numericamente proposta com a evidência disponível. O próprio selo exige justificativa escrita para aumento. (`app/ponto/tests/test_selo_chokepoint_escrita.py:343-354`)

## 7. Impacto em minutos e pessoas

| Competência | Pessoas divergentes | Dias

[truncado em 20000 de 24972 caracteres]

## 22/12 12:54 · sessao 274cc6be2af5 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: vermelho | proximo: acertar o alcance do PAREI e a condicao de baixa da causa E no chat | onde: bin/hook_stop_fila1.py:1774

1. **Conferência anterior.** Resolvidos os dois bloqueios originais. A substituição do OBJETIVO e do PRONTO da DIVIDA-A-ZERO agora é expressa. As preservações do MOTOR-14-VOLTA, o portão V4 e a restauração dos donos anteriores conferem. A execução da sonda reancorada permanece [nao verificado]. (CORTES.md:814-817,877-878,949; PROMPTS.md:3545,3609)

2. **Números.** Conferem integralmente com o anexo 3 e o RELATO. Ressalva: o oráculo teve 26 e 39 pessoas sem resposta, respectivamente. A medida externa antecede os pousos de hoje. (RELATO.md:1173,1261,1130,1007; x_3_medida_fora.txt:2,15)

3. **Ordem.** D–E–G–F–C é tecnicamente viável. D, E e C compartilham `fechamento.py`. G lê a grade de F, mas seu piso de adesão é independente. C deve consumir o mapa publicado pelo motor, respeitando os casos sem resposta. (fechamento.py:255,1960,1279,1480; cartorio.py:1388,1437) [nao verificado]

   A O121 interfere diretamente nas guardas relacionadas a E. Há também conflito potencial de todas as construções na catraca, cujo teste de registro por sítio já falhou na O121. A interseção definitiva dos arquivos de produção da O121 está [nao verificado]. (RELATO.md:1242,11717,1291; test_contract_no_batida_date.py:430) [nao verificado]

4. **Pronto.** A conta fecha em **29 = 23 + 3 + 3**. Alvo 6 se os três a situar ficarem fora; 5 se a gd baixar seu J. Os dois de disputa constituem causa própria. A gd está aprovada em cópia, pendente de pouso. O círculo da VAO permanece corretamente remetido ao chat. (RELATO.md:1006,1009,1873; BACKLOG.md:2425; contratos_estruturais.py:225-231) [nao verificado]

5. **Motor e exportada.** Nenhum `!` novo. A, B e a entrada única exigem autorização própria. O proibido de tocar o gravado permanece, observada a L-113 para recálculo por evento já autorizado. (RELATO.md:38; CLAUDE.md:194-196; CORTES.md:786,949; LEIS.md:160)

6. **Divergências de fundo:**

   - O `PAREI` prescrito estaciona **toda a DIA**, inclusive D–E–G–F–C ainda pendentes. O hook reconhece o ID da obra inteira. Isso contraria a suspensão restrita a A e B. (CLAUDE.md:191; bin/hook_stop_fila1.py:1767-1784)
   - E precisa condicionar J→P à prova de que a normalização civil preserva a decisão correta. `_so_a_data` participa da escolha da competência efetivamente recalculada. Zero diferença observada na guarda não prova ausência de efeito financeiro. (fechamento.py:2241-2277,2366-2369; CLAUDE.md:15-16,30-32)

**Erros de citação:** MOTOR-14-VOLTA está em CORTES.md:949 nesta cópia. A chamada de `calcular_periodo` está em motor_calculo_v2.py:2877-2878. O último dia já consta pousado às 12:15 (RELATO.md:1016).

Hash da cópia, sondas literais, PROCUREI, OMITI e ATALHO [nao verificado].

## 22/12 12:50 · sessao e7cbba78d7a8 · DIA-DA-BATIDA-JUIZ-UNICO · censo · origem=Code

RESUMO: achado | proximo: rodar as duas sondas na sombra depois da O121 | onde: app/ponto/tests/test_contract_no_batida_date.py:173

## 1. Censo das âncoras

Os 14 lugares do motor continuam registrados. A numeração das linhas mudou desde o laudo.

| Lugar | Causa | Âncora no motor desta cópia |
|---|---|---|
| M01 | B | `localizar(b.timestamp).date()` — app/ponto/motor_calculo_v2.py:631 |
| M02 | B | `_dmap.get(localizar(e), localizar(e).date())` — app/ponto/motor_calculo_v2.py:743 |
| M03 | B | `_dmap.get(localizar(k), localizar(k).date())` — app/ponto/motor_calculo_v2.py:744 |
| M04 | A | `_dia_t or _ent.date()` — app/ponto/motor_calculo_v2.py:1060 |
| M05 | A | `quando.date()` — app/ponto/motor_calculo_v2.py:1470 |
| M06 | A | `quando.date()` — app/ponto/motor_calculo_v2.py:1556 |
| M07 | A | `_md(e.date())` — app/ponto/motor_calculo_v2.py:2441 |
| M08 | A | `datetime.datetime.combine(e.date(), hora_prev)` — app/ponto/motor_calculo_v2.py:2481 |
| M09 | A | `e.date()` em `cumpriu_a_volta_do_intervalo` — app/ponto/motor_calculo_v2.py:2506 |
| M10 | A | `data_inicio_previsto = e.date() - datetime.timedelta(days=1)` — app/ponto/motor_calculo_v2.py:2586 |
| M11 | A | `data_inicio_previsto = e.date()` — app/ponto/motor_calculo_v2.py:2588 |
| M12 | A | `data_ref = localizar(entrada).date()` — app/ponto/motor_calculo_v2.py:2598 |
| M13 | B | `data_jornada = _dia_turno_juiz.get(entrada_local, entrada_local.date())` — app/ponto/motor_calculo_v2.py:2798 |
| M14 | Sai da obra | `data_jornada = _prev_dj` — app/ponto/motor_calculo_v2.py:2826 |

Os lugares externos ficam assim, conservando os números do segundo laudo e acrescentando F17–F19.

| Lugar | Causa | Arquivo e linha |
|---|---|---|
| F03 | F | app/escala/utils.py:1990 |
| F06 | Sai da obra | app/ponto/calculador/nucleo.py:220 |
| F07 | E | app/ponto/janelas.py:96 |
| F08 | Sai da obra | app/ponto/propositor.py:365 |
| F09 | G | app/ponto/services/cartorio.py:1437 |
| F10 | C | app/ponto/services/credito_parcial.py:77 |
| F11 | C | app/ponto/services/dia_pago.py:130 |
| F12 | D | app/ponto/services/fechamento.py:255 |
| F13 | D | app/ponto/services/fechamento.py:1045 |
| F14 | D | app/ponto/services/fechamento.py:1091 |
| F15/F16 | E | app/ponto/services/fechamento.py:1960 |
| F17/F18 | A situar | app/chamados/services/disputa_emissao.py:807,808 |
| F19 | A situar | app/folha/export.py:514 |

**Fecham 29 lugares**, sendo 14 do motor, 12 externos dos laudos e três externos acrescentados. O registro desdobra as cinco ocorrências de `e.date()` em cinco lugares distintos. (app/ponto/tests/test_contract_no_batida_date.py:173,174,238,244,254,257,298-344,390-409)

### Três correções importantes

- **F09** passa a observar o piso efetivamente lido pelo cartório. A sondagem anterior chamava `data_de_adesao`, cujo único resultado no censo textual de chamadas Python desta cópia foi a própria definição. (app/ponto/services/adesao.py:39; app/ponto/services/cartorio.py:1437)
- **F17/F18** entram pela guarda real de emissão dos chamados. **F19** entra pelo gate real de férias do TXT. São os três lugares ausentes das duas sondas originais. (app/chamados/services/disputa_emissao.py:786-812,845-884; app/folha/export.py:478-530)
- A comparação usa o dia respondido por PK pela autoridade já existente. Instantes iguais com múltiplas PKs ficam sem identidade inequívoca. (app/ponto/turnos.py:3041-3076,3154-3238)

## 2. Sondas

As duas sondas são independentes. Conferem as expressões por AST dentro da função real antes da primeira apuração. A linha informada na saída é descoberta durante essa conferência. A instrumentação em memória devolve o próprio valor produzido pela expressão original. Compatibilidade da instrumentação com o interpretador da sombra [nao verificado].

A exposição diária inclui o dia usado e o dia respondido pelo juiz que estiverem dentro da competência. Os minutos publicados são consultados em `DiaPago`, pela função `pago_do_dia`. A ausência de número publicado aparece como `null`. (app/ponto/services/dia_pago.py:930-954,977-1004)

### sonda_motor.py

```python
import sys
sys.dont_write_bytecode = True

import ast
import inspect
import io
import json
import logging
import os
import textwrap
import time

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import datetime
from unittest.mock import patch

ANO = 2026
MESES = (11, 12)
LUGARES = tuple("M%02d" % n for n in range(1, 15))

# Configuração da cópia entregue ao container.
os.environ.setdefault("SONDA_EMPRESAS", "")

SAIDA = sys.stdout


class Falha(BaseException):
    pass


class Silencio(io.TextIOBase):
    def write(self, s):
        return len(s)


def emitir(**dados):
    print(json.dumps(dados, ensure_ascii=False, allow_nan=False),
          file=SAIDA, flush=True)


def col(cid):
    return "col%03d" % cid


def forma(n):
    return ast.dump(n, include_attributes=False)


def analisar(s):
    n = ast.parse(s).body[0]
    return n.value if isinstance(n, ast.Expr) else n


def unico(arvore, expr, lugar):
    candidatos = [
        n for n in ast.walk(arvore)
        if forma(n) == forma(analisar(expr))
    ]
    if len(candidatos) != 1:
        raise Falha("ancora %s ocorrencias=%d" %
                    (lugar, len(candidatos)))
    return candidatos[0]


def instalar(fn, especificacoes, observar, contagens=()):
    linhas, inicio = inspect.getsourcelines(fn)
    arvore = ast.parse(textwrap.dedent("".join(linhas)))
    raiz = arvore.body[0]
    trocas = {}

    for expr, esperado in contagens:
        n = sum(forma(x) == forma(analisar(expr))
                for x in ast.walk(raiz))
        if n != esperado:
            raise Falha("ancora %s %s ocorrencias=%d" %
                        (fn.__qualname__, expr, n))

    for lugar, ancora, alvo, identidade in especificacoes:
        contexto = unico(raiz, ancora, lugar)
        no = unico(contexto, alvo, lugar)

        if id(no) in trocas:
            raise Falha("ancora sobreposta " + lugar)

        emitir(tipo="ANCORA", lugar=lugar,
               arquivo=inspect.getsourcefile(fn).split("/app/")[-1],
               funcao=fn.__qualname__,
               linha=inicio + no.lineno - 1)

        chamada = ast.Call(
            func=ast.Name(id="_sonda_evento", ctx=ast.Load()),
            args=[ast.Constant(lugar), no,
                  ast.parse(identidade, mode="eval").body],
            keywords=[],
        )
        trocas[id(no)] = ast.copy_location(chamada, no)

    class Instrumentar(ast.NodeTransformer):
        def visit(self, no):
            if id(no) in trocas:
                return trocas[id(no)]
            return super().visit(no)

    arvore = Instrumentar().visit(arvore)

    # Os defaults, as anotações e o objeto função original são
    # preservados. Compila-se somente para obter seu corpo.
    raiz.decorator_list = []
    raiz.returns = None
    raiz.args.defaults = []
    raiz.args.kw_defaults = [None] * len(raiz.args.kwonlyargs)
    for arg in ast.walk(raiz.args):
        if isinstance(arg, ast.arg):
            arg.annotation = None

    ast.fix_missing_locations(arvore)
    ast.increment_lineno(arvore, inicio - 1)

    ns = {}
    gs = fn.__globals__
    gs["_sonda_evento"] = observar
    exec(compile(arvore, inspect.getsourcefile(fn), "exec"), gs, ns)

    codigo = ns[fn.__name__].__code__
    if codigo.co_freevars != fn.__code__.co_freevars:
        raise Falha("closure " + fn.__qualname__)
    fn.__code__ = codigo


def log_seguro(logger, registro):
    if registro.levelno < logging.ERROR:
        return

    if (registro.msg == "best-effort falhou: operacao=%s %s causa=%r"
            and registro.args
            and registro.args[0] == "tipo_marco_divergente"):
        return

    raise Falha("log " + registro.name + "." + registro.funcName)


def executar():
    from django.db import connection, transaction
    from django.utils import timezone

    from core import observ
    from ponto import motor_calculo_v2 as motor
    from ponto import turnos
    from ponto.janelas import janela_fechamento
    from ponto.models import DiaPago
    from ponto.services import fechamento as fech
    from ponto.services.dia_pago import pago_do_dia
    from ponto.services.espelho import somar_periodos

    agora = timezone.now()
    if os.environ.get("SONDA_AGORA"):
        agora = datetime.fromisoformat(os.environ["SONDA_AGORA"])
    if timezone.is_naive(agora):
        raise Falha("SONDA_AGORA sem fuso")

    ctx = {}
    cont = defaultdict(Counter)
    dias = defaultdict(set)
    sem = defaultdict(set)
    minutos = {}
    tempos = Counter()
    antigos = Counter()

    # Contador real: app/core/observ.py:60-84.
    def chamar(op, func):
        antes = observ.engolidos()["por_operacao"]
        t0 = time.monotonic()
        try:
            return func()
        except Falha:
            raise
        except Exception as exc:
            raise Falha(op + " " + type(exc).__name__) from None
        finally:
            tempos[op] += time.monotonic() - t0
            depois = observ.engolidos()["por_operacao"]
            for chave, total in depois.items():
                delta = total - antes.get(chave, 0)
                if not delta:
                    continue
                if chave.endswith(".tipo_marco_divergente"):
                    antigos[op] += delta
                else:
                    raise Falha(op + " engolido " + chave)

    def cid_da_apuracao(frame):
        while frame:
            if frame.f_code is fech.recalcular_fechamento_mes.__code__:
                return frame.f_locals["colab"].pk
            frame = frame.f_back
        raise Falha("identidade colaborador motor")

    def entrada_original(frame, quando):
        while frame:
            x = frame.f_locals
            p = x.get("p_atual")
            if p is not None and p.saida is not None:
                if motor.localizar(p.saida) == motor.localizar(quando):
                    return p.entrada

            if (frame.f_code.co_name == "calcular_periodo"
                    and frame.f_code.co_filename.endswith(
                        "/ponto/motor_calculo_v2.py")):
                return x.get("entrada")
            frame = frame.f_back
        return None

    def observar(s, usado, bruto):
        if s == "RESULTADO":
            cid, resultado, orfaos = bruto
            ctx["resultados"][cid] = (resultado, dict(orfaos))
            return usado

        frame = sys._getframe(1)
        cid = cid_da_apuracao(frame)
        chave = (ctx["mes"], s)
        cr = cont[chave]
        cr["passagens"] += 1

        if s == "M04" and not frame.f_locals["_dia_t"]:
            cr["passagens_ramo_civil"] += 1

        if s in ("M05", "M06"):
            bruto = entrada_original(frame.f_back, bruto)

        pk = getattr(bruto, "pk", None)

        if pk is None:
            candidatos = ctx["instantes"].get(
                (cid, motor.localizar(bruto)), set()
            ) if isinstance(bruto, datetime) else set()

            if len(candidatos) != 1:
                cr["sem_identidade"] += 1
                cr["sem_resposta"] += 1
                sem[chave].add(cid)
                return usado

            pk = next(iter(candidatos))

        julgado = ctx["mapas"].get(cid, {}).get(pk)
        if julgado is None or usado is None:
            cr["juiz_sem_resposta"] += 1
            cr["sem_resposta"] += 1
            sem[chave].add(cid)
            return usado

        cr["comparaveis"] += 1

        if usado != julgado:
            cr["passagens_divergentes"] += 1
            ds = {d for d in (usado, julgado)
                  if ctx["ini"] <= d <= ctx["fim"]}
            dias[chave].update((cid, d) for d in ds)
            if not ds:
                cr["divergencias_fora_da_janela"] += 1

        return usado

    # app/ponto/motor_calculo_v2.py:631,743-744
    instalar(motor._periodos_pelo_marco, [
        ("M01", "localizar(b.timestamp).date()",
         "localizar(b.timestamp).date()", "b"),
        ("M02", "_dmap.get(localizar(e), localizar(e).date())",
         "_dmap.get(localizar(e), localizar(e).date())", "e"),
        ("M03", "_dmap.get(localizar(k), localizar(k).date())",
         "_dmap.get(localizar(k), localizar(k).date())", "k"),
    ], observar)

    M = motor.MotorBase

    # app/ponto/motor_calculo_v2.py:1060,1470,1556
    instalar(M._dia_do_turno_do_par, [
        ("M04", "_dia_t or _ent.date()",
         "_dia_t or _ent.date()", "_ent"),
    ], observar)

    instalar(M._previsto_do_dia, [
        ("M05", "quando.date()", "quando.date()", "quando"),
    ], observar)

    instalar(M._intervalo_descontado_no_dia, [
        ("M06", "quando.date()", "quando.date()", "quando"),
    ], observar)

    # app/ponto/motor_calculo_v2.py:2441,2481,2506,2586-2598
    instalar(M._julgar_pontualidade, [
        ("M07", "_md(e.date())", "e.date()", "entrada"),
        ("M08", "datetime.datetime.combine(e.date(), hora_prev)",
         "e.date()", "entrada"),
        ("M09",
         "cumpriu_a_volta_do_intervalo("
         "e.date(), (_hi_d, _hf_d, _hii_d, _hfi_d), "
         "localizar(entrada), localizar(saida) if saida else None)",
         "e.date()", "entrada"),
        ("M10",
         "data_inicio_previsto = e.date() - datetime.timedelta(days=1)",
         "e.date() - datetime.timedelta(days=1)", "entrada"),
        ("M11", "data_inicio_previsto = e.date()",
         "e.date()", "entrada"),
        ("M12", "data_ref = localizar(entrada).date()",
         "localizar(entrada).date()", "entrada"),
    ], observar, contagens=[("e.date()", 5)])

    # app/ponto/motor_calculo_v2.py:2798,2826
    inicial = "_dia_turno_juiz.get(entrada_local, entrada_local.date())"
    instalar(M.calcular_mes, [
        ("M13", "data_jornada = " + inicial, inicial, "entrada_local"),
        ("M14", "data_jornada = _prev_dj", "_prev_dj", "entrada_local"),
    ], observar, contagens=[("entrada_local.date()", 2)])

    # Resultado produzido pelo fechamento real, sem segunda apuração.
    # app/ponto/services/fechamento.py:1391
    retorno = "_forma_da_leitura(fechamento, retornar_objeto)"
    instalar(fech.recalcular_fechamento_mes, [
        ("RESULTADO", "leitura[colab.pk] = " + retorno,
         retorno, "(colab.pk, resultado, _orfaos_por_dia)"),
    ], observar)

    def carregar(ids):
        historicos = defaultdict(list)
        instantes = defaultdict(set)

        qs = turnos.batidas_apuraveis(None).filter(
            colaborador_id__in=ids
        ).order_by("colaborador_id", "timestamp", "pk")

        for b in qs.iterator(chunk_size=5000):
            historicos[b.colaborador_id].append(b)
            instantes[(b.colaborador_id,
                       motor.localizar(b.timestamp))].add(b.pk)

        julgados = turnos._carregar_dias_das_batidas(
            list(ids), batidas_lidas={None: historicos}
        )
        return instantes, {cid: par[1] for cid, par in julgados.items()}

    def medir_publicacao(mes, ids):
        publicados = { [nao verificado]
            (linha.colaborador_id, linha.data): pago_do_dia(linha)
            for linha in DiaPago.objects.filter(
                colaborador_id__in=ids, ano=ANO, mes=mes,
                versao="motor", tipo=DiaPago.TIPO_DIA
            )
        }

        expostos = set().union(*(dias[(mes, s)] for s in LUGARES))
        for cid, dia in expostos:
            if cid not in ids:
                continue

            r, orfaos = ctx["resultados"][cid]
            publico = publicados.get((cid, dia)) [nao verificado]
            apurado = somar_periodos(r, dentro=(dia, dia))
            minutos[(mes, cid, dia)] = (
                None if publico is None else round(publico * 60, 6),
                round(apurado["total_trabalhadas"] * 60
                      + orfaos.get(dia, 0), 6)
            )

    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL "
                "REPEATABLE READ, READ ONLY"
            )
            cursor.execute(
                "SELECT current_database(), current_user, "
                "current_schema(), current_setting('transaction_read_only')"
            )
            if tuple(cursor.fetchone()) != ("sombra", "leitor", "juliani", "on"):
                raise Falha("guarda sombra leitura")

        empresas = chamar("universo_empresas", lambda: sorted(set().union(*[
            set(fech.universo_da_competencia(m, ANO)
                .order_by().values_list("empresa_id", flat=True))
            for m in MESES
        ])))

        filtro = os.environ["SONDA_EMPRESAS"].strip()
        if filtro:
            escolhidas = {int(x) for x in filtro.split(",")}
            if not escolhidas.issubset(empresas):
                raise Falha("SONDA_EMPRESAS desconhecida")
            empresas = [e for e in empresas if e in escolhidas]

        emitir(tipo="INICIO", sonda="motor", agora=agora.isoformat())

        for emp in empresas:
            emitir(tipo="PROGRESSO", empresa=emp, etapa="carga")

            pessoas = chamar("universo", lambda: {
                m: list(fech.universo_da_competencia(m, ANO, emp)
                        .select_related("empresa").order_by("pk"))
                for m in MESES
            })
            ids = {c.pk for ps in pessoas.values() for c in ps}
            instantes, mapas = chamar("juiz_lote", lambda: carregar(ids))

            for mes in MESES:
                ps = pessoas[mes]
                cids = {c.pk for c in ps}
                if not cids:
                    continue

                ini, fim = janela_fechamento(mes, ANO, ps[0].empresa)
                ctx.update(mes=mes, ini=ini, fim=fim,
                           instantes=instantes, mapas=mapas,
                           resultados={})

                emitir(tipo="PROGRESSO", empresa=emp, comp=mes,
                       etapa="apuracao", pessoas=len(cids))

                objs = chamar("recalcular_fechamento_mes", lambda:
                    fech.recalcular_fechamento_mes(
                        mes, ANO, empresa_id=emp,
                        colaborador_ids=sorted(cids),
                        somente_leitura=True,
                        lavrar_dias_pagos=False,
                        calcular_devido=True,
                        retornar_objeto=True,
                        propagar_falha=True,
                        agora=agora,
                    )
                )
                if set(objs) != cids or set(ctx["resultados"]) != cids:
                    raise Falha("recalcular_fechamento_mes retorno incompleto")

                chamar("publicacao", lambda: medir_publicacao(mes, cids))

                emitir(tipo="PROGRESSO", empresa=emp, comp=mes,
                       etapa="concluida")

        transaction.set_rollback(True)

    for mes in MESES:
        for s in LUGARES:
            k = (mes, s)
            cr = cont[k]
            ds = sorted(dias[k])
            linhas = []
            for cid, d in ds:
                pub, ap = minutos[(mes, cid, d)]
                linhas.append(dict(pessoa=col(cid), dia=d.isoformat(),
                                   minutos_publicados=pub,
                                   minutos_apurados=ap))

            conhecidos = [x["minutos_publicados"] for x in linhas
                          if x["minutos_publicados"] is not None]
            hits = cr["passagens"]
            emitir(
                tipo="EXPOSICAO", comp=mes, lugar=s,
                estado="EXERCIDO" if hits else "NAO EXERCIDO",
                passagens=hits,
                comparaveis=cr["comparaveis"],
                passagens_divergentes=cr["passagens_divergentes"],
                passagens_ramo_civil=cr["passagens_ramo_civil"]
                    if s == "M04" else None,
                sem_resposta=cr["sem_resposta"],
                juiz_sem_resposta=cr["juiz_sem_re

[truncado em 20000 de 46989 caracteres]

## 22/12 12:48 · sessao 546568248d44 · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: conferir REDs e certificar as inteiras no host | onde: bin/tests/test_rc_sem_colher.sh:1531

## 1. Correções solicitadas

- **B1 — FECHADO.** O RC usa `python3 -B` somente no guarda. As unidades voltam a herdar a política de bytecode do chamador. O pouso mantém a exportação existente na base. `bin/tests/test_rc_sem_colher.sh:1548,1599`; `bin/tests/test_suite_pouso_na_pista.sh:106`.
- **B2 — FECHADO por leitura estática.** Os dois handlers substituíram a sinalização por PID numérico pela sinalização do job identificado na tabela do Bash. `bin/tests/test_rc_sem_colher.sh:1531-1543`; `bin/tests/test_suite_pouso_na_pista.sh:82-92`.
- **F1 — FECHADO.** Os nove casos acrescentados à série levam consigo controles e mutantes, pois a classificação usa o nome do caso exercitado. A contagem estática resulta em 148 unidades em série e 349 em paralelo. `bin/tests/test_rc_sem_colher.sh:1262,1272-1489,1615-1627,1678-1684`.

A política de bytecode corresponde à base nos dois selos. O ambiente completo difere em `HOME` e `TMPDIR` privados, além do cwd e stdin das unidades do RC. `bin/tests/test_rc_sem_colher.sh:1595-1606`; `bin/tests/test_suite_pouso_na_pista.sh:113-118`.

A régua herda o ambiente chamador. O executor de host já fornece `PYTHONDONTWRITEBYTECODE=1`. `bin/regua.sh:140`; `bin/suite_impacto_host.sh:47`.

## 2. Regressões do delta

| Situação | Resultado da leitura |
|---|---|
| Sinal antes de guardar o PID | O fallback por `$!` cobre essa janela. RC:1532; pouso:84. | [nao verificado]
| Guarda com job diferente de `%1` | Nenhum produtor desse cenário encontrado no fluxo externo normal. RC:1529-1548; pouso:81-98. | [nao verificado]
| `wait` dentro do handler | Os sinais tratáveis são ignorados durante a espera pela limpeza. RC:1533-1542; pouso:83-92. | [nao verificado]
| Alteração do rc normal | Ambos capturam e preservam o rc do guarda. RC:1731-1735; pouso:99-103. | [nao verificado]
| Processo residual | Os guardas mantêm o recolhimento dos descendentes. RC:1578-1592,1716-1721; pouso:59-72. | [nao verificado]

Referências RC correspondem a `bin/tests/test_rc_sem_colher.sh` e pouso a `bin/tests/test_suite_pouso_na_pista.sh`.

Comportamento efetivo nas janelas de sinal, reciclagem de PID e limpeza sob KILL [nao verificado].

## 3. Outros prazos reais

- **RC:** `caso_proxima_espera` e `caso_ociosa_espera` continuam em paralelo, mas verificam a testemunha `LACO.entrou`. O teto de quatro segundos existe na forma da espera. O veredito depende da entrada no laço, da saída e do rc. `bin/tests/test_rc_sem_colher.sh:183-189,867-871,913`.
- **Pouso:** existem timeouts reais dos comandos e pausas de três segundos nas releituras. Os casos conferem quantidade, ordem, conteúdo e rc das chamadas. `bin/suite.sh:148-152,501-523,733,764`; `bin/tests/test_suite_pouso_na_pista.sh:498-549`.

Nenhum outro caso com comparação de duração em segundos, equivalente aos corrigidos em F1, foi identificado.

## 4. Fila remanescente

- **B3 — FILA.** O produtor normal cria a pasta e fornece os argumentos internos. O caminho forjado exigiria outro chamador, não identificado na cópia. O escritor potencial continua sendo o mutador Python. `bin/tests/test_rc_sem_colher.sh:89-93,1499-1506,1595-1606,1637-1638,1655-1656`.
- **F2 — FILA.** Sustenta-se. O produtor real do sinal de prazo é o executor de host, cujo `timeout --foreground` captura a saída do selo. Os guardas continuam com limpeza sem teto próprio. Travamento efetivo da limpeza [nao verificado]. `bin/suite_impacto_host.sh:47-48`; `bin/tests/test_rc_sem_colher.sh:1578-1592`; `bin/tests/test_suite_pouso_na_pista.sh:59-69`.
- **F3 — FILA.** Permanece o `mkdtemp` implícito do RC. O host fornece `/tmp` explicitamente. Produtor real de `TMPDIR` inválido [nao verificado]. `bin/tests/test_rc_sem_colher.sh:1710`; `bin/suite_impacto_host.sh:219`.
- **F4 — FILA.** Certificação dinâmica e resultados dos REDs narrados em x_4 [nao verificado].

Mantidos F3 e F4 do laudo anterior, pois continuam pendentes.

## 5. Preservação da cobertura

| Selo | Casos | Controles | Mutantes | Total |
|---|---:|---:|---:|---:|
| RC | 156 | 156 | 185 | 497 |
| Pouso | 53 | 0 separados | 65 | 118 | [nao verificado]

`bin/tests/test_rc_sem_colher.sh:1262-1489,1670`; `bin/tests/test_suite_pouso_na_pista.sh:982-991,1180,1187-1206,1410`.

Pelo x_1 e x_2 fornecidos, os inventários e as mutações foram preservados, inclusive os dois mutantes de bytecode e a mutação do certificador na cópia própria. `bin/tests/test_rc_sem_colher.sh:1398-1399`; `bin/tests/test_suite_pouso_na_pista.sh:1210-1223,1356-1357`.

Identidade independente do hash e da base, mordida integral e tempos efetivos abaixo de 300 segundos [nao verificado].

**Conclusão:** nenhum bloqueante adicional identificado na leitura da correção. Laudo entregue em texto, sem gravação de `r.md`.

## 22/12 12:45 · sessao ed938a863efb · DIA-DA-BATIDA-JUIZ-UNICO · censo · origem=Code

RESUMO: achado | proximo: decidir os 3 a situar e o circulo do 20/20 no chat | onde: app/core/contratos_estruturais.py:225

## 1. Censo do registro J

**29 lugares confirmados na cópia.** O registro contém 25 entradas J, uma delas com cinco ordinais. `_registro()` expande cada ordinal em uma chave independente e `DIVIDA_DIA_DA_BATIDA` seleciona as chaves J. `app/ponto/tests/test_contract_no_batida_date.py:304,390-409`.

A identificação do HEAD pelo hash informado ficou [nao verificado], pois a cópia não contém metadados Git.

Na tabela, **R** designa `app/ponto/tests/test_contract_no_batida_date.py`.

| Nº | Arquivo e linha viva | Função | Expressão | Causa | Por quê | Registro |
|---:|---|---|---|---|---|---|
| 1 | app/chamados/services/disputa_emissao.py:810 | `_orfao_resolvido_cross_meianoite` | `_tz.localtime(t.entrada.timestamp).date()` | A SITUAR | Dia civil da entrada participa da supressão da cobrança. | R:173 |
| 2 | app/chamados/services/disputa_emissao.py:811 | `_orfao_resolvido_cross_meianoite` | `_tz.localtime(t.saida.timestamp).date()` | A SITUAR | Dia civil da saída participa da mesma decisão. | R:174 |
| 3 | app/escala/utils.py:1990 | `montar_grade_prevista_periodo_por_turno` | `locs[_k][0].date()` | F | Escolhe a linha que recebe a sobra. | R:238 |
| 4 | app/folha/export.py:518 | `dias_ferias_com_batida` | `_tz.localdate(b.timestamp)` | A SITUAR | Determina presença física dentro das férias e retenção no TXT. | R:244 |
| 5 | app/ponto/calculador/nucleo.py:220 | `minutos_do_oraculo` | `tu[0].date()` | SAI | Chave do agrupamento de minutos do oráculo. | R:254 |
| 6 | app/ponto/janelas.py:96 | `competencia_fechada` | `_tz.localtime(timestamp).date()` | E | Escolhe competência civil para a guarda. | R:257 |
| 7 | app/ponto/motor_calculo_v2.py:635 | `_periodos_pelo_marco` | `localizar(b.timestamp).date()` | B | Seleciona dias candidatos pela data civil. | R:298 |
| 8 | app/ponto/motor_calculo_v2.py:743 | `_periodos_pelo_marco` | `localizar(e).date()` | B | Fallback civil no filtro de períodos. | R:299 |
| 9 | app/ponto/motor_calculo_v2.py:744 | `_periodos_pelo_marco` | `localizar(k).date()` | B | Fallback civil no filtro de intervalos. | R:300 |
| 10 | app/ponto/motor_calculo_v2.py:1060 | `MotorBase._dia_do_turno_do_par` | `_ent.date()` | A | Fallback de dia utilizado pela janela do par. | R:301 |
| 11 | app/ponto/motor_calculo_v2.py:1470 | `MotorBase._previsto_do_dia` | `quando.date()` | A | Deriva do instante o dia do previsto. | R:302 |
| 12 | app/ponto/motor_calculo_v2.py:1556 | `MotorBase._intervalo_descontado_no_dia` | `quando.date()` | A | Deriva do instante o dia do intervalo descontado. | R:303 |
| 13 | app/ponto/motor_calculo_v2.py:2441 | `MotorBase._julgar_pontualidade` | `e.date()` | A | Consulta marcos do dia. | R:304, ordinal 1 |
| 14 | app/ponto/motor_calculo_v2.py:2481 | `MotorBase._julgar_pontualidade` | `e.date()` | A | Monta o instante previsto da entrada. | R:304, ordinal 2 |
| 15 | app/ponto/motor_calculo_v2.py:2506 | `MotorBase._julgar_pontualidade` | `e.date()` | A | Julga a volta do intervalo pelos marcos do dia. | R:304, ordinal 3 |
| 16 | app/ponto/motor_calculo_v2.py:2586 | `MotorBase._julgar_pontualidade` | `e.date()` | A | Deriva início previsto na véspera. | R:304, ordinal 4 |
| 17 | app/ponto/motor_calculo_v2.py:2588 | `MotorBase._julgar_pontualidade` | `e.date()` | A | Deriva início previsto no próprio dia. | R:304, ordinal 5 |
| 18 | app/ponto/motor_calculo_v2.py:2598 | `MotorBase._julgar_pontualidade` | `localizar(entrada).date()` | A | Define a data do marco de saída. | R:305 |
| 19 | app/ponto/motor_calculo_v2.py:2798 | `MotorBase.calcular_mes` | `entrada_local.date()` | B | Fallback civil na ausência de chave no mapa. | R:306 |
| 20 | app/ponto/motor_calculo_v2.py:2826 | `MotorBase.calcular_mes` | `data_jornada = _prev_dj` | SAI | Herança por vão de até seis horas. | R:309 |
| 21 | app/ponto/propositor.py:364 | `dia_posicional_completo` | `_tzp.localdate(b.timestamp)` | SAI | Seleciona marcas para julgar completude posicional. | R:313 |
| 22 | app/ponto/services/cartorio.py:1437 | `_julgar_colab_corpo` | `_tz.localdate(_p.timestamp)` | G | Estabelece o piso de adesão pela primeira marca viva. | R:319 |
| 23 | app/ponto/services/credito_parcial.py:77 | `dia_do_periodo` | `timezone.localtime(p.entrada).date()` | C | Agrupa atraso para abatimento do crédito no próprio dia. | R:323 |
| 24 | app/ponto/services/dia_pago.py:132 | `_dia_de` | `timezone.localtime(p.entrada).date()` | C | Fallback civil sem resposta do mapa do motor. | R:326 |
| 25 | app/ponto/services/fechamento.py:255 | `apurar_por_fatia` | `_data_local(b.timestamp)` | D | Atribuição das batidas à fatia do vínculo. | R:337 |
| 26 | app/ponto/services/fechamento.py:1045 | `recalcular_fechamento_mes` | `timezone.localtime(b.timestamp).date()` | D | Descobre dias com batida fora dos dias cobertos. | R:341 |
| 27 | app/ponto/services/fechamento.py:1091 | `recalcular_fechamento_mes` | `timezone.localtime(_p_orf.entrada).date()` | D | Atribui minutos do período órfão ao dia. | R:342 |
| 28 | app/ponto/services/fechamento.py:1960 | `_so_a_data` | `timezone.localtime(quando).date()` | E | Normalização de datetime com fuso. | R:343 |
| 29 | app/ponto/services/fechamento.py:1960 | `_so_a_data` | `quando.date()` | E | Normalização de datetime sem fuso. | R:344 |

### Fechamento da contagem

| Grupo | Lugares | Quantidade |
|---|---|---:|
| A | 10–18 | 9 |
| B | 7–9, 19 | 4 |
| C | 23–24 | 2 |
| D | 25–27 | 3 |
| E | 6, 28–29 | 3 |
| F | 3 | 1 |
| G | 22 | 1 |
| SAI | 5, 20, 21 | 3 |
| A SITUAR | 1, 2, 4 | 3 |
| **Total** | | **29** |

Contagem derivada de `app/ponto/tests/test_contract_no_batida_date.py:173-344,390-409`.

A separação entre A e B confere. `calcular_mes` já entrega `dia_jornada` a `calcular_periodo`, enquanto `_dia_do_turno` limita as chaves do mapa às batidas gravadas como E. São os dois mecanismos descritos pelo aval. `app/ponto/motor_calculo_v2.py:993-1003,2877-2878`.

## 2. Sobras, duplicatas e lugar estranho ao registro

- **Fora do agrupamento completo:** zero. Todos os 29 lugares estão contemplados, incluindo SAI e A SITUAR. R:173-344.
- **Contado duas vezes:** zero. Os dois ramos de `_so_a_data` ocupam a mesma linha física, mas possuem expressões e chaves distintas. `app/ponto/services/fechamento.py:1960` e R:343-344,399-404.
- **Citado pelo aval e ausente do registro:** `data_de_adesao`, cuja expressão viva é `(tz or timezone).localdate(b.timestamp)`. `app/ponto/services/adesao.py:39-45`.

A ausência de `data_de_adesao` se explica pelo detector. `_dotted()` resolve nomes e atributos encadeados, enquanto o receptor `(tz or timezone)` é uma expressão booleana. Essa forma também está ausente de `FORMAS_LEGADAS`. `app/core/medida_turno_do_par.py:86-92`, R:15,21-24,65-69,134-140.

## 3. Os três lugares a situar

### Chamados — dois lugares, uma decisão

| Lugar | Estado no código | Obra dona e corte |
|---|---|---|
| app/chamados/services/disputa_emissao.py:810 | J vivo, dia civil da entrada. | DIA, antigo grupo (a). |
| app/chamados/services/disputa_emissao.py:811 | J vivo, dia civil da saída. | DIA, antigo grupo (a). |

A função já consulta `turnos_do_colab`, mas determina a supressão mediante `de != ds and dref in (de, ds)`. O consumidor devolve `turno_fechado_na_virada`. `app/chamados/services/disputa_emissao.py:801-814,877-882`.

**Estado documentado da construção:** o grupo (a) chegou à construção, recebeu a exceção de última volta de DIA-GA-GB-ULTIMA-VOLTA-2112-1135 e terminou com a disputa excluída pelo verificador jga6. O bloqueio era calar um turno aberto quando outro turno do mesmo dia estivesse fechado na virada. `app/docs/RELATO.md:1712,1285` e `app/docs/PROMPTS.md:4178`.

A obra correlata `BUG-ORFAO-COM-PAR` passou a fatia da própria DIA em 20/12. Seu contrato trata da prevenção da pergunta órfã pelo emissor. `app/docs/BACKLOG.md:3476` e `app/docs/RELATO.md:2650`.

**Encaixe:** os dois ficam A SITUAR. Compartilham uma causa própria, a decisão de cobrança do turno na fábrica de perguntas. D trata da orfandade na apuração financeira por vínculo, comprovada em `app/ponto/services/fechamento.py:1045-1048,1090-1094`.

### Folha — um lugar

`app/folha/export.py:518`, `dias_ferias_com_batida`.

- **Código:** a data civil identifica a batida fisicamente ocorrida durante férias. Depois, `dia_das_batidas` identifica os dias dos turnos das marcas retidas. `app/folha/export.py:517-528`.
- **Efeito:** `classificar_export` usa esse resultado para atribuir `status='fora'` e `motivo='ferias_com_batida'`. `app/folha/export.py:910,999-1009`.
- **Obra dona:** DIA, antigo grupo (d), liberado pelo item (1) de RESPOSTAS-DA-MANHA-2112-0745 após o encerramento da COMPETENCIA-PAGA-UM-JUIZ. `app/docs/CORTES.md:951`.
- **Estado documentado:** construção gd, commit `9a3d7bc21` em cópia, verificador limpo e Opus final aprovado. A alteração do código de produção era comentário com AST igual. Faltavam junção, DIFF, inteira e pouso. `app/docs/RELATO.md:1802,1858,1863`.
- **Estado da catraca desta cópia:** ainda J. R:244. Pouso posterior da gd [nao verificado]. [nao verificado]

**Encaixe:** aproxima-se de E quanto à reclassificação J → P, preservando a operação civil. Entretanto, E foi delimitada como sem dinheiro, enquanto este lugar decide retenção no TXT. Seu estado documental é gd aprovado em cópia, com baixa ainda pendente no registro vivo. `app/docs/RELATO.md:1863` e `app/folha/export.py:999-1009`.

## 4. Censo de `data_de_adesao`

**Zero chamadores de produção encontrados na busca estática da cópia.**

Os chamadores encontrados são quatro módulos de teste. [nao verificado]

| Arquivo | Importação | Chamada |
|---|---:|---:|
| app/chamados/tests/test_c2_le_o_protesto_que_cobra.py | 27 | 57 |
| app/chamados/tests/test_emissao_reata_orfa.py | 21 | 65 |
| app/chamados/tests/test_orfa_sem_candidato.py | 27 | 49 |
| app/ponto/tests/test_cobparc_v4_procedentes.py | 221 | 237 |

A busca abrangeu a ocorrência literal do símbolo, importações do módulo, aliases, `getattr`, templates e comandos. Nenhum chamador adicional foi localizado. Nomes construídos dinamicamente em execução [nao verificado].

Os consumidores de produção encontrados do módulo `ponto.services.adesao` importam `ids_com_adesao`.

- `app/api/views_mensageria.py:1233`
- `app/colaboradores/services/situacional.py:114`
- `app/escala/services/furos_diarios.py:230`

A função `data_de_adesao` continua existente, com os quatro chamadores de teste acima. Enquadra-se na L-111 pelo censo estático. `app/ponto/services/adesao.py:39-45`, `app/docs/LEIS.md:139`.

Sua saída teria impacto **zero no contador J atual**, pois ela está ausente do registro. R:148-386,409.

## 5. Pronto (c) — como a célula conta os três que saem

| Lugar | Chave da dívida J | Dono pelo aval fornecido |
|---|---|---|
| Herança | R:309 | VAO-DA-JORNADA-JUIZ |
| Agrupador do oráculo | R:254 | APOSENTA-ORACULO |
| Completude posicional | R:313 | V3-BATERIA-DE-CASOS-PELA-REGRA |

Os donos constam do anexo `x_1_aval.txt:13` fornecido na solicitação. Os históricos das obras estão em `app/docs/BACKLOG.md:2425,2951,1774`, respectivamente.

O encadeamento do contador é este.

1. `_registro()` insere os três lugares como chaves independentes. `DIVIDA_DIA_DA_BATIDA` contém todas as entradas J. R:390-409.
2. A célula `('turno/marcos', 'um juiz por pergunta')` declara duas exceções, `PENDENTES_TURNO` e `DIVIDA_DIA_DA_BATIDA`, e `verde=False`. `app/core/contratos_estruturais.py:225-231`.
3. `PENDENTES_TURNO` aponta para a tupla vazia existente em `PENDENTES['turno/marcos']`. `app/core/juizes.py:417-439,1397`.
4. `_vazio()` importa a exceção e testa sua vacuidade. `test_celula_verde_tem_TODA_excecao_vazia` exige todas vazias. `test_celula_com_excecao_cheia_NAO_pode_estar_verde` recusa verde com qualquer exceção cheia. `app/core/tests/test_selo_contratos_estruturais.py:23-25,81-97`.
5. `verdes()` soma uma unidade por célula declarada verde. `total()` calcula o denominador da matriz, e `linha_do_placar()` apresenta ambos. `app/core/contratos_estruturais.py:1043-1069`.

**O círculo está confirmado.** Mesmo com os outros 26 lugares quitados, os três J restantes conservam a exceção cheia e impedem o verde dessa célula. A VAO, pelo seu registro e pelo novo aval, tem vez somente após o 20/20. `app/core/tests/test_selo_contratos_estruturais.py:90-97`, `app/docs/BACKLOG.md:2425`, anexo `x_1_aval.txt:13`.

A contagem fecha, e a dependência circular permanece como decisão do chat.

Pessoas, dias, minutos publicados e impacto financeiro de cada lugar [nao verificado]. Nenhum arquivo criado, editado ou apagado. [nao verificado]

## 22/12 12:43 · sessao ef91bb355f44 · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs e opus verificar o diff | onde: bin/tests/test_rc_sem_colher.sh:1531

**D1–D3 implementadas nos dois selos.**

- **D1:** guarda do RC usa `python3 -B`. O pouso conserva a exportação de bytecode nas unidades, conforme sua base. (`bin/tests/test_rc_sem_colher.sh:1548`, `bin/tests/test_suite_pouso_na_pista.sh:106`)
- **D2:** handlers consultam os jobs vivos do Bash, sinalizam pelo jobspec e limpam o PID após o `wait`. (`bin/tests/test_rc_sem_colher.sh:1537,1733`, `bin/tests/test_suite_pouso_na_pista.sh:87,101`)
- **D3:** além dos cinco casos pedidos, passaram à série `caso_espera_encadeado`, `caso_espera_pendente`, `caso_quebrado_laco` e `caso_vinculo_lease_acorda`, com seus controles e mutantes. (`bin/tests/test_rc_sem_colher.sh:1621`)

### REDs executados

| Decisão | Mutante | Resultado observado |
|---|---|---|
| D1 | Importar `codex_admissao` antes de desligar bytecode | Delta anterior rc 0, cura rc 2, cura intacta rc 0. O juiz retornou 3 nos três cenários, mas produziu bytecode com o mutante após a cura. (`bin/tests/test_rc_sem_colher.sh:873`) |
| D2 | Restaurar sinalização incondicional pelo PID armazenado | Ambos os handlers antigos chamaram `kill` após o recolhimento. Os corrigidos registraram zero chamadas. O controle com filho vivo sinalizou e saiu com rc 143. (`bin/tests/test_rc_sem_colher.sh:1537`, `bin/tests/test_suite_pouso_na_pista.sh:87`) |
| D3 | Remover a inclusão dos nove casos na série | As 33 unidades correspondentes voltaram ao paralelo. (`bin/tests/test_rc_sem_colher.sh:1621`) |

A sonda D1 utilizou cópias descartáveis, inventário reduzido ao caso e controle de bytecode, e ambiente chamador sem `PYTHONDONTWRITEBYTECODE`. (`/tmp/tmp.ZBhk0K4wJo/red-62555oqa/cura-antecipada.prova:1`)

### Inteiras observadas

| Selo | Série | Paralelo | Tempo | Carga de 1 min, início → fim | RC |
|---|---:|---:|---:|---:|---:|
| RC | 148 | 349 | 221,13 s | 5,59 → 8,25 | 0 |
| Pouso | 0 | 118 | 89,07 s | 7,43 → 6,13 | 0 | [nao verificado]

Quatro CPUs disponíveis. O RC também passou na primeira execução em 190,59 s e foi repetido após os REDs. Evidências em `/tmp/tmp.ZBhk0K4wJo/selos-execucao/rc-pos-red.err:1`, `rc-pos-red.carga:1`, `pouso.err:1` e `rc.err:1`. [nao verificado]

Inventários preservados em 497 e 118 unidades. (`bin/tests/test_rc_sem_colher.sh:1670`, `bin/tests/test_suite_pouso_na_pista.sh:1180,1410`)

Certificação pelo Code e verificação opus pendentes. [nao verificado]

## 22/12 12:43 · sessao a14239c5f826 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: vermelho | proximo: acertar o aval no chat e conferir as sondas | onde: app/docs/CORTES.md:813

1. **Substituição:** confere a preservação do !, teto, DIFF, itens (2), (5), PROIBIDO e portão do V4 (CORTES.md:948,876). A referência correta é :948, não :944. Os avais restaurados e suspensos conferem (PROMPTS.md:3545,3609,4209; CORTES.md:951).

2. **Código:** confere. O dia é entregue a `calcular_periodo` em motor_calculo_v2.py:2877-2878. A entrega da última batida existe em :563 e o pouso está registrado em RELATO.md:1006. Hash da cópia [nao verificado]. [nao verificado]

3. **Contagem:** fecha **29 = 23 + 3 + 3**, sem duplicidade. Referências abaixo de `test_contract_no_batida_date.py`:

   - A = 9 (:301-305).
   - B = 4 (:298-300,306).
   - C = 2 (:323,326).
   - D = 3 (:337,341-342).
   - E = 3 (:257,343-344).
   - F = 1 (:238).
   - G = 1 (:319).
   - Saem 3 (:254,309,313).
   - A situar 3 (:173-174,244), respectivamente cobrança cross-meia-noite e retenção do TXT por férias. Encaixe nas sete causas [nao verificado].

4. **Medição:** a premissa de ausência de medidas precisa ser corrigida. Há medida anterior fora do motor e medida parcial do motor, além de uma execução invalidada pelo deslocamento das linhas (RELATO.md:1163,1251,1120). As duas sondas literais e suas âncoras estão [nao verificado]. A vez na sombra está clara (CORTES.md:1127; RELATO.md:1020). É possível medir exposição com os juízes existentes e o mapa publicado pelo motor (turnos.py:3041; motor_calculo_v2.py:3146), sem alterar seu código. [nao verificado]

5. **! e exportada:** o aval preserva os limites vigentes (CLAUDE.md:194-196; LEIS.md:127). A entrada única e as alterações externas aos 14 sítios exigem seus avais próprios (RELATO.md:37).

6. **Divergência a resolver:** o DIA-DA-BATIDA-DIVIDA-A-ZERO ainda exige um sítio por vez e catraca zerada (CORTES.md:813-815). Deve ser expressamente ajustado. Os três retirados continuam impedindo o verde, inclusive pelo círculo da VAO (BACKLOG.md:2425; contratos_estruturais.py:225-231; test_selo_contratos_estruturais.py:90-96). A solução desse círculo permanece para o chat, conforme o novo aval. [nao verificado]

**Antes do item (1):** corrigir a premissa das medidas anteriores, explicitar a substituição do corte de dívida zero e conferir as sondas reancoradas.

## 22/12 12:31 · sessao 85b7cd0a40fe · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | proximo: corrigir a cobertura e a guarda dos dois selos | onde: bin/tests/test_rc_sem_colher.sh:1544

## Achados bloqueantes

**B1 — BLOQUEIA — Cobertura de bytecode enfraquecida.**

O produtor novo exporta `PYTHONDONTWRITEBYTECODE=1` para o guarda, que transmite esse ambiente às unidades. Assim, `caso_bytecode` pode passar mesmo se o juiz começar a importar módulos antes de desabilitar a gravação de bytecode. A âncora dos mutantes pode continuar presente e os mutantes continuarem mordendo. A execução direta pela régua perde essa cobertura da base. `bin/tests/test_rc_sem_colher.sh:873-876,1398-1399,1544,1595-1602`; `bin/rc_sem_colher.py:150-153`; `bin/regua.sh:140`.

**B2 — BLOQUEIA — Sinalização por PID potencialmente reciclado nos dois selos.**

Os handlers externos sinalizam o PID armazenado do guarda sem verificar sua identidade. Existe uma janela entre o recolhimento do guarda pelo Bash e a desativação dos handlers ou saída do selo. Se houver reciclagem nesse intervalo, o sinal pode alcançar outro processo. Ocorrência efetiva [nao verificado]. `bin/tests/test_rc_sem_colher.sh:1531-1538,1721-1724`; `bin/tests/test_suite_pouso_na_pista.sh:83-98`.

**B3 — BLOQUEIA — A propriedade da pasta das unidades do RC não é comprovada.**

O modo interno aceita uma pasta preexistente que satisfaça o padrão textual e as variáveis de ambiente. Uma chamada direta pode executar `_arvore`, que apaga a subpasta `arvore`, ou entregar ao mutador um caminho com componentes `..`. O produtor da escrita é o Python que abre `"$M/$arquivo"` para gravação. O fluxo normal entrega caminhos próprios, mas o despacho interno não comprova essa propriedade. `bin/tests/test_rc_sem_colher.sh:87-93,108-109,1493-1506,1514-1522`.

## Inventário e raiz

Contagem estática independente sobre as declarações da cópia e o diff fornecido.

| Selo | Base pelo x_1 | Cópia | Onde |
|---|---:|---:|---|
| RC — casos | 156 | 156 | `test_rc_sem_colher.sh:1262,1272` |
| RC — controles | 156 | 156 | `test_rc_sem_colher.sh:1273` |
| RC — mutantes | 185 | 185 | `test_rc_sem_colher.sh:1274-1489` |
| Pouso — casos | 53 | 53 | `test_suite_pouso_na_pista.sh:976-985` | [nao verificado]
| Pouso — controles separados | 0 | 0 | `test_suite_pouso_na_pista.sh:1171-1181` | [nao verificado]
| Pouso — mutantes | 65 | 65 | `test_suite_pouso_na_pista.sh:1220-1401` | [nao verificado]

As chamadas, corpos, âncoras e trocas foram preservados segundo o x_1. Há uma alteração no argumento de destino de `sha_do_log_ignorado`, correspondente ao novo caminho relativo dentro da fixture própria. `bin/tests/test_suite_pouso_na_pista.sh:1204,1350-1351`.

- **RC.** Os casos primários recebem `$R`. Controles e mutantes recebem uma cópia dos mesmos seis instrumentos. `bin/tests/test_rc_sem_colher.sh:96-97,1492-1511`.
- **Pouso.** Cada unidade recebe sua própria cópia de `suite.sh` e do certificador. O caso de outra raiz preserva a criação e execução da segunda árvore. `bin/tests/test_suite_pouso_na_pista.sh:109-144,441,896-906,1133-1134`.

A execução efetiva das 497 e 118 unidades e a identidade independente do commit-base permanecem [nao verificado]. [nao verificado]

## Veredito

| Condição | RC | Pouso | [nao verificado]
|---|---|---|
| Unidade vermelha | Reprova pelo conteúdo do veredito | Reprova pelo conteúdo do veredito |
| Unidade ausente | SEM VEREDITO | Veredito ausente |
| Trabalhador morto após publicar verde | Reprova pelo rc do trabalhador | Reprova pelo `wait` | [nao verificado]
| Inventário vazio ou truncado | Reprova por formato ou cardinalidade | Reprova por cardinalidade ou divergência |

Produtores e leitores dessas decisões em `bin/tests/test_rc_sem_colher.sh:1518-1522,1630-1637,1651-1663,1677-1697`; `bin/tests/test_suite_pouso_na_pista.sh:1117-1124,1135-1168`.

Uma unidade travada impede o fechamento verde. Os leitores externos e a duração da limpeza têm a pendência F2 abaixo. `bin/tests/test_rc_sem_colher.sh:1624-1640`; `bin/tests/test_suite_pouso_na_pista.sh:1119,1149`.

## Paralelismo

**RC.** São 115 unidades em série e 382 elegíveis ao paralelo. Os produtores explícitos de censo, ESPERANDO, PID, jobs e classes entram na série, incluindo seus controles e mutantes. `bin/tests/test_rc_sem_colher.sh:483-507,800-857,985-1013,1611-1617,1668-1674`.

O juiz também consulta `ps` e `pwdx` nas demais passagens, filtrando pela raiz da fixture. Os casos de lease usam travas sobre arquivos das respectivas árvores privadas. `bin/rc_sem_colher.py:465-484,900`; `bin/tests/test_rc_sem_colher.sh:397-405,618-635`.

**Pouso.** Os arquivos de eventos, pedidos, recibos e provas são próprios de cada unidade. Git, SSH, Docker e trava são exercitados pelos dublês já existentes. `bin/tests/test_suite_pouso_na_pista.sh:109-175,178-242,406-441`.

Compartilhamento concreto de porta de rede ou escrita concorrente em `logs/` da raiz julgada [nao verificado]. O executor de host também estabelece isolamento de PID e rede. `bin/suite_impacto_host.sh:218-220`.

**F1 — FILA — Casos dependentes de tempo de parede ficaram em paralelo.** `caso_espera`, `caso_rename`, `caso_espera_pendente_vence`, `caso_espera_rc1` e `caso_dois_rc` conservam limites absolutos de segundos. O mutador do RC considera qualquer falha do caso uma morte do mutante. A contenção concorrente pode contribuir para essa falha. Ocorrência efetiva [nao verificado]. `bin/tests/test_rc_sem_colher.sh:902-922,1085-1098,1109-1116,1508,1611-1617`.

## Limpeza e sinais

Os guardas recolhem filhos diretos e descendentes adotados, sinalizando-os com SIGKILL quando necessário. Apagam a raiz temporária criada por cada guarda. O RC também aplica `chmod -R u+rwX` nessa raiz. `bin/tests/test_rc_sem_colher.sh:1574-1588,1700-1714`; `bin/tests/test_suite_pouso_na_pista.sh:19-22,59-72`.

Os escapes encontrados estão em B2 e B3. A limpeza efetiva sob TERM e KILL narrada pelos construtores permanece [nao verificado].

**F2 — FILA — Limpeza sem prazo próprio.** Os guardas podem permanecer recolhendo descendentes indefinidamente. O executor usa `timeout --foreground` e captura a saída por substituição de comando. A régua chama diretamente o selo. Travamento da própria limpeza e fechamento dentro do teto nessas condições [nao verificado]. `bin/tests/test_rc_sem_colher.sh:1579-1588`; `bin/tests/test_suite_pouso_na_pista.sh:61-69`; `bin/suite_impacto_host.sh:47-48`; `bin/regua.sh:138-144`.

## Escritores e leitores do novo estado

| Arquivo | Escritor | Leitor |
|---|---|---|
| RC `declaracao/inventario` | `_declara`, `:1265-1273` | Guarda, `:1651-1663` |
| RC `declaracao/confere` | `_inventario`, `:1268-1269` | Guarda e unidade, `:1664,1628,1517` |
| RC `declaracao/saida` | Redirecionamento de `_lanca`, `:1598-1602` | Guarda, `:1648-1650` |
| RC `itens/N/saida` | Redirecionamento de `_lanca`, `:1598-1602` | Guarda, `:1688-1690` |
| RC `itens/N/veredito` | Bash da unidade, `:1519-1522` | Guarda, `:1677-1697` |
| Pouso `V/N.novo` | Trabalhador, `:1141` | `ln` e `rm`, `:1142` |
| Pouso `V/N.ver` | `ln` do trabalhador, `:1142` | `_confere`, `:1156-1167` |
| Pouso `V/N.out` | Redirecionamento do trabalhador, `:1143` | `_confere`, `:1163` |

As referências RC pertencem a `bin/tests/test_rc_sem_colher.sh` e as referências Pouso a `bin/tests/test_suite_pouso_na_pista.sh`.

O nome do recibo CONTINUA vindo do escritor real `disjuntor.py`, que grava `confere.rc` e cujo resultado é descoberto pelo selo. `bin/disjuntor.py:3727-3741`; `bin/tests/test_rc_sem_colher.sh:1166-1171,1194-1200`.

## Leitores e classes de reprovação

- **RC novo sem leitor.** Os retornos normais são compatíveis com os três leitores. O executor de host normaliza vermelhos para 1 e reconhece o disparo do timeout como 71. A volta lê essa classificação e a régua testa o rc. `bin/suite_impacto_host.sh:45-67`; `bin/volta_intermediaria.sh:16-32`; `bin/regua.sh:138-145`.
- **Texto.** O RC acrescenta a linha de inventário e diagnósticos de trabalhadores. O pouso reapresenta a saída das unidades em ordem declarada. Nenhum dos três leitores conta mutantes ou casos pelo texto antigo. `bin/tests/test_rc_sem_colher.sh:1636,1695-1696`; `bin/tests/test_suite_pouso_na_pista.sh:1161-1167`; `bin/suite_impacto_host.sh:49-67`; `bin/volta_intermediaria.sh:20-28`; `bin/regua.sh:140-144`.
- **Segundo juiz.** A certificação continua delegada ao instrumento original. O wrapper de fixture já existia na base fornecida. `bin/tests/test_suite_pouso_na_pista.sh:144-160`.
- **Selo sem mordida.** Achado B1.
- **Teto subido.** O teto nominal dos dois selos continua em 300 s. `bin/suite_impacto_host.sh:19-27`.

**F3 — FILA — Seleção implícita do diretório temporário no RC.** O RC usa `tempfile.mkdtemp` sem `dir` explícito. O pouso fornece o diretório resolvido ao guarda. O comportamento diante de TMPDIR indisponível e eventual fallback permanece [nao verificado]. `bin/tests/test_rc_sem_colher.sh:1700`; `bin/tests/test_suite_pouso_na_pista.sh:6-7,22,95`.

**F4 — FILA — Certificação dinâmica pendente.** Tempos abaixo de 300 s, mordida integral, RED de omissão e morte de trabalhador, limpeza real e execução na VM vazia constam como alegações nos anexos x_2 a x_4. [nao verificado].

**Conclusão.** O inventário estático foi preservado. Os três bloqueios impedem avançar ao APROVA-DIFF. `bin/tests/test_rc_sem_colher.sh:87-93,1544,1721-1724`; `bin/tests/test_suite_pouso_na_pista.sh:83-98`.

Laudo entregue em texto, respeitando a restrição de escrita. Uma consulta solicitou a janela 785–938 acima do limite da dieta, com saída recortada. `bin/tests/test_rc_sem_colher.sh:785`.

## 22/12 12:23 · sessao a2bea4d50955 · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e opus verificador | onde: bin/tests/test_rc_sem_colher.sh:1495

- **D1:** `caso` voltou a executar sobre `$R`, com diagnóstico apontando para essa raiz. Controle e mutante usam cópias próprias (`bin/tests/test_rc_sem_colher.sh:1495-1510`).
- **D2:** nenhum caso adicional precisou entrar na fila em série. Os casos sensíveis a processos do host já estão contemplados (`bin/tests/test_rc_sem_colher.sh:1611-1617`).
- **RED:** um `bin/typing.py` defeituoso na raiz descartável produziu caso OK antes da correção e VERMELHO depois. O controle passou nas duas execuções (`bin/rc_sem_colher.py:148`, `bin/tests/test_rc_sem_colher.sh:97,1495-1499`).
- **Mutante descrito:** retirar o ramo antecipado de `caso` e voltar a executá-lo com `$M`, reproduzindo o defeito demonstrado pelo RED (`bin/tests/test_rc_sem_colher.sh:1495-1498`).

**Execução integral observada:** rc 0 em **136,24 s**, sob o teto de 300 s. Foram 497 vereditos, correspondentes a 156 casos, 156 controles e 185 mutantes. Carga de 7,46 no início e 7,23 no fim, com quatro CPUs. [Log](/tmp/tmp.Z2vWxaqy5N/rc-sem-colher-inteiro.log:1) · [Medição](/tmp/tmp.Z2vWxaqy5N/rc-sem-colher-inteiro.tempo:1) · `/proc/loadavg:1`.

Único arquivo alterado: `bin/tests/test_rc_sem_colher.sh:1492-1511`.

## 22/12 12:17 · sessao 883b9d97f62d · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

RESUMO: verde | proximo: Code validar suite e opus final APROVA-DIFF | onde: bin/tests/test_rc_sem_colher.sh:1642

**Resultado local: 116,85 s, rc 0.** Margem de 83,15 s sobre o teto de 200 s. (`rc-provas.f3ylRd/final/tempo:1`)

### Inventário preservado

| Unidades | Antes | Depois |
|---|---:|---:|
| Casos da raiz | 156 | 156 |
| Controles | 156 | 156 |
| Mutantes | 185 | 185 |
| **Total** | **497** | **497** |

Comparação literal confirmou os corpos dos casos e todas as âncoras e trocas dos mutantes. Foram executadas 382 unidades em paralelo e 115 em série, com até quatro trabalhadores. (`bin/tests/test_rc_sem_colher.sh:1262-1489,1609-1674`)

### Medições

Quatro núcleos disponíveis. Carga expressa pelos três valores de `loadavg`.

| Execução | Duração | Carga inicial | Carga final |
|---|---:|---|---|
| Base fornecida | 207 s | [nao verificado] | [nao verificado] |
| Base local | 233,33 s | 7,22 / 7,27 / 5,67 | 6,37 / 6,77 / 5,80 |
| Cura final | **116,85 s** | 4,75 / 6,31 / 5,71 | 5,13 / 5,99 / 5,67 |

Fontes: `x_2_tempos.txt:4-5`, `rc-antes.Us3Fn3/tempo-corrigido:1`, `rc-antes.Us3Fn3/carga-corrigida:1-3`, `rc-provas.f3ylRd/final/tempo:1`, `rc-provas.f3ylRd/final/carga:1-3`.

A primeira medição local da base foi invalidada pela dependência ausente na fixture de medição. Repeti-a com a dependência presente e obtive rc 0. (`bin/disjuntor.py:216`, `rc-antes.Us3Fn3/saida:1-4`)

### RED do próprio selo

Três mutações em cópias temporárias independentes.

| Mutação | Resultado |
|---|---|
| Forçar falha de `caso_orfao` na passagem da raiz | rc 2, 497 vereditos, unidade VERMELHO |
| Suprimir o lançamento de `caso_orfao` após sua declaração | rc 2, 496 vereditos, SEM VEREDITO |
| Matar o trabalhador com SIGKILL após publicar seu veredito verde | rc 2, 497 vereditos, trabalhador rc -9 | [nao verificado]

Provas: `rc-provas.f3ylRd/falha/saida:1-4`, `some/saida:1-4`, `morto/saida:1-3` no mesmo diretório.

### Fecho

- TERM e KILL ensaiados com zero sobras nas raízes temporárias do selo. (`rc-provas.f3ylRd/sinal-TERM/prova:1`, `sinal-KILL/prova:1`)
- `bash -n` e `git diff --check` verdes. Único arquivo alterado: `bin/tests/test_rc_sem_colher.sh`. (`rc-provas.f3ylRd/verificacao:1-6`)
- Evidências em `/tmp/tmp.Ge3C97JL04/`. A remoção adicional das pastas de medição foi recusada pelo ambiente por falha na solicitação de aprovação.
- Medição na VM vazia, suite integral e certificação Code/opus: [nao verificado]. [nao verificado]

LEI-AKITA: origem=bin/tests/test_rc_sem_colher.sh:1262, testemunha=x_2_tempos.txt:4-5, RED=bin/tests/test_rc_sem_colher.sh:1508,1519,1625, quem-mais-le=bin/suite_impacto_host.sh:16-67 e bin/volta_intermediaria.sh:16-32 e bin/regua.sh:138-146, juizes novos=0, padrao=n/a (instrumento)

## 22/12 12:17 · sessao 236f837ea7c5 · RESOLVER-F1 · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda dos dois dias | onde: app/ponto/services/veredito_celula.py:387

## 1. Tela e GET

O admin abre o **Calendário de Ponto** do colaborador e encontra a opção **Resolver dia** na célula correspondente. Para dezembro, o GET é:

`GET /colaboradores/502/calendario/?mes=12&ano=2026&modo=mes`

Referências: `app/config/urls.py:26`, `app/colaboradores/urls.py:24`, `app/colaboradores/views.py:2082`.

O drawer de diagnóstico também utiliza esse componente, pelo GET `/colaboradores/colab/502/diagnostico-drawer/`. `app/colaboradores/urls.py:86`, `app/colaboradores/services/drawer.py:141–143`.

Antes do clique:

- **Trabalhou no horário da escala** apresenta uma explicação genérica. Os horários que serão materializados são calculados dentro do ato. `app/templates/ponto/partials/_veredito_dia.html:39–54`, `app/ponto/services/veredito_celula.py:387–476`.
- Havendo perguntas de horário elegíveis, o painel também apresenta a pergunta, a hora declarada, a previsão de aplicação e, quando permitido, o botão **Validar**. `app/colaboradores/services/calendario.py:107–139`, `app/templates/ponto/partials/_veredito_dia.html:9–35`.
- Quem monta o conteúdo é `contexto_calendario`, que chama `_ligar_resolver_f1a` e `_opcoes_resolver_f1a`. `app/colaboradores/services/calendario.py:142–165`, `app/colaboradores/services/calendario.py:898–904`.

## 2. O GET escreve?

| Estado | Constatação |
|---|---|
| Batidas, veredito e materialização | Os caminhos examinados do calendário são leitores. `app/colaboradores/views.py:2082–2117`, `app/ponto/services/dia_pago.py:930–953` |
| Auditoria do Resolver | Gravada pelo ato de resolução. `app/ponto/services/veredito_celula.py:545–548` |
| Sessão | A aplicação utiliza sessões em banco. A view do calendário não altera explicitamente a sessão. `app/config/settings/base.py:143`, `app/colaboradores/views.py:2082–2117`. Comportamento completo em produção [nao verificado]. |
| Contadores | O resumo do calendário é calculado em memória. `app/colaboradores/services/calendario.py:906–925` |
| Efeitos laterais | O render pode preencher caches de IA e pautas. Falhas capturadas por middlewares podem incrementar o contador de engolidos. Há configuração de access log. `app/core/context_processors_ia.py:22–29`, `app/pautas/context_processors.py:24–33`, `app/core/middleware.py:117–122`, `app/core/observ.py:73–84`, `app/gunicorn.conf.py:42` |

## 3. Limite da conferência

Existem testes especificamente para os dois resultados esperados. [nao verificado]

| Dia | Batidas da fixture | Materialização esperada |
|---|---|---|
| 09/12/2026 | E 06:00, S 18:02 | S 14:00, E 15:00 |
| 13/12/2026 | E 06:01, S 13:01, S 18:11 | E 14:01, com ausência de E 15:00 |

`app/ponto/tests/test_veredito_view.py:386–396`.

A segunda situação utiliza a saída real do intervalo somada à duração da pausa cadastrada. `app/ponto/services/veredito_celula.py:442–455`.

**Sem clique**, é possível conferir a oferta da tela, as batidas existentes, os marcos e a combinação vencedora em memória, utilizando `grade_dia` e `dia_perfeito`. `app/ponto/services/veredito_celula.py:395–479`, `app/ponto/services/simular_dia.py:5–25`.

O clique autorizado do admin e a leitura posterior comprovam a execução dos escritores, a criação efetiva das batidas, o encerramento do fio, a auditoria e o resultado apresentado no retorno. `app/ponto/services/veredito_celula.py:489–548`, `app/ponto/views.py:3613–3638`.

O anexo fornecido contém o código da sonda, sem registros dos dois dias de col502. Resultado efetivo em produção [nao verificado].

## 4. Script de leitura

A sonda chama `contexto_calendario` e renderiza o próprio template do Resolver, sem requisição HTTP. Para calcular o plano de **Trabalhou**, reproduz a seleção de candidatos que está dentro do escritor, utilizando os juízes reais de escala e simulação. `app/colaboradores/views.py:2097`, `app/ponto/services/veredito_celula.py:395–479`.

```python
import datetime as dt
import html
import logging
import re
from types import SimpleNamespace

from django.db import connection, transaction
from django.template.loader import render_to_string
from django.utils import timezone
from django.utils.html import strip_tags

from colaboradores.models import Colaborador
from colaboradores.services.calendario import contexto_calendario
from chamados.juizes import (
    dia_da_pergunta_trancado,
    pergunta_respondida,
    pergunta_viva,
    um_colaborador_por_identidade,
)
from chamados.models import DecisaoPergunta
from ponto.catalogo.ausencias import choices_vigentes
from ponto.services.veredito_celula import (
    ORIGENS_INTOCAVEIS,
    _abs_marcos,
    _marcos_do_dia,
    _perguntas_do_dia,
)
from ponto.services.simular_dia import (
    grade_dia,
    dia_perfeito,
    com_flips,
)
from ponto.turnos import batidas_apuraveis, decidir_tipo_estrito

CID = 502
DIAS = {
    dt.date(2026, 12, 9): [('S', '14:00'), ('E', '15:00')],
    dt.date(2026, 12, 13): [('E', '14:01')],
}

# Evita imprimir dados pessoais presentes em mensagens de diagnóstico.
logging.disable(logging.CRITICAL)


def hora(ts):
    return timezone.localtime(ts).strftime('%H:%M')


def marca(b):
    return b.tipo, hora(b.timestamp)


def texto_sem_identidade(texto, col):
    texto = html.unescape(strip_tags(texto))
    if col.nome:
        texto = re.sub(
            re.escape(col.nome), 'col502', texto, flags=re.I
        )
    texto = re.sub(
        r'(?<!\d)\d{3}\.?\d{3}\.?\d{3}-?\d{2}(?!\d)',
        '[CPF removido]',
        texto,
    )
    return ' '.join(texto.split())


def plano(col, dia, agora):
    # app/ponto/services/veredito_celula.py:386-414
    _, marcos, pausas = _marcos_do_dia(col, dia)
    j0 = timezone.make_aware(dt.datetime.combine(dia, dt.time.min))
    j1 = j0 + dt.timedelta(days=2)

    reais = list(
        batidas_apuraveis(col, j0).filter(timestamp__lt=j1)
    )

    def grade(bs):
        return grade_dia(
            col, bs, dia,
            agora=agora,
            janela_ensaio=(j0, j1),
        )

    m0, d0 = grade(reais)

    if d0.get('tipo_dia') != 'trabalho':
        return 'escala sem trabalho', [], []

    if dia_perfeito(m0, d0):
        return 'dia ja completo', [], []

    if not marcos or not marcos[0]:
        return 'sem marcos', [], []

    absolutos = _abs_marcos(dia, marcos, pausas=pausas)
    indices = {
        (tipo, ts.strftime('%H:%M')): (i, ts)
        for i, (tipo, ts) in enumerate(absolutos)
    }

    print('Marcos:', [(tipo, hora(ts)) for tipo, ts in absolutos])

    duracao = (
        absolutos[2][1] - absolutos[1][1]
        if len(absolutos) == 4 else None
    )

    # app/ponto/services/veredito_celula.py:418-426
    flips = []
    for b in reais:
        if b.origem in ORIGENS_INTOCAVEIS or b.aprovada_por_id:
            continue
        tipo = decidir_tipo_estrito(
            marcos, timezone.localtime(b.timestamp), b.tipo
        )
        if tipo != b.tipo:
            flips.append((b, tipo))

    # app/ponto/services/veredito_celula.py:428-460
    def preenchimentos(ms, dd):
        faltantes = []
        ocupantes = {}

        for i, c in enumerate(dd.get('celulas') or []):
            if c is None or i >= len(ms):
                continue

            marco = indices.get((ms[i]['tipo'], ms[i]['hora']))
            if marco is None:
                continue

            if c.get('missing'):
                faltantes.append(marco)
            elif i in dd['_ocupantes_ensaio']:
                ocupantes[marco[0]] = dd['_ocupantes_ensaio'][i]

        faltam = {i for i, _ in faltantes}
        novas = []

        for i, ts in faltantes:
            tipo = absolutos[i][0]

            if duracao is not None and i in (1, 2):
                vizinho = 2 if i == 1 else 1
                if vizinho not in faltam:
                    b = ocupantes.get(vizinho)
                    if b is None or b.tipo != absolutos[vizinho][0]:
                        return None
                    ts = (
                        b.timestamp - duracao if i == 1
                        else b.timestamp + duracao
                    )

            if not j0 <= ts < j1:
                return None

            novas.append(SimpleNamespace(
                pk=-(i + 1),
                colaborador_id=col.pk,
                tipo=tipo,
                timestamp=ts,
                is_intervalo=len(absolutos) == 4 and i in (1, 2),
                origem='sim',
                aprovada_por_id=None,
                criado_em=None,
                retratada_em=None,
            ))
        return novas

    # app/ponto/services/veredito_celula.py:461-479
    for fl in ([flips] if flips else []) + [[]]:
        base = com_flips(reais, fl)
        m1, d1 = grade(base)

        if dia_perfeito(m1, d1):
            return 'simulacao perfeita', fl, []

        novas = preenchimentos(m1, d1)

        if novas and dia_perfeito(*grade(base + novas)):
            return 'simulacao perfeita', fl, novas

    return 'recusa: dia ambiguo', [], []


def conferir(col, d, agora):
    dia = d['data']
    print('\ncol502', dia.isoformat())

    # app/colaboradores/services/calendario.py:849-865
    print('Status:', d['status'])
    print('Batidas exibidas:', [marca(b) for b in d['batidas']])
    print('Oferta:', d['resolver_dia_oferecido'])
    print('Impedimento:', d.get('resolver_f1a_impedimento'))

    # app/templates/colaboradores/partials/_calendario_grade.html:151-158
    if d['resolver_dia_oferecido'] and not d.get(
        'resolver_f1a_impedimento'
    ):
        painel = render_to_string(
            'ponto/partials/_veredito_dia.html',
            {
                'colab_pk': col.pk,
                'data': dia,
                'volta': '/colaboradores/502/detalhe/',
                'opcoes_f1a': d.get('resolver_f1a_opcoes', []),
                'tipos_ausencia': [
                    (k, r) for k, r in choices_vigentes()
                    if k != 'falta'
                ],
                'csrf_token': 'NOTPROVIDED',
            },
        )
        print('Painel:', texto_sem_identidade(painel, col))
    else:
        print('Painel Resolver indisponivel na grade.')

    # app/ponto/services/veredito_celula.py:375-385
    print(
        'Competencia trancada:',
        dia_da_pergunta_trancado(colaborador=col, dia=dia),
    )

    perguntas = um_colaborador_por_identidade(
        _perguntas_do_dia(col, dia), {col.pk: col}
    )
    abertas = sum(
        1 for p in perguntas
        if pergunta_viva(p, agora=agora)
        and not pergunta_respondida(
            DecisaoPergunta.composta(p, agora=agora)
        )
    )
    print('Motivo obrigatorio:', bool(abertas))

    estado, flips, novas = plano(col, dia, agora)
    previstas = [marca(b) for b in novas]

    print('Plano:', estado)
    print('Flips:', [
        (b.tipo, tipo, hora(b.timestamp)) for b, tipo in flips
    ])
    print('Novas batidas propostas:', previstas)
    print('Esperado:', DIAS[dia])
    print(
        'Concorda com esperado:',
        estado == 'simulacao perfeita'
        and not flips
        and previstas == DIAS[dia],
    )
    print('Escrita efetiva: [nao verificado]')


def executar():
    # bin/sonda_leitura.sh:235-240
    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute(
                'SET TRANSACTION ISOLATION LEVEL '
                'REPEATABLE READ, READ ONLY'
            )
            cursor.execute(
                "SELECT current_user, current_database(), "
                "current_setting('transaction_read_only')"
            )
            role, banco, leitura = cursor.fetchone()

        if (
            role != 'leitor'
            or banco != 'saas_hasner'
            or leitura != 'on'
            or connection.schema_name != 'juliani'
        ):
            raise RuntimeError('Porta de leitura inesperada')

        col = Colaborador.objects.select_related(
            'posto__praca'
        ).get(pk=CID)
        agora = timezone.now()

        # Mesma entrada da tela para administrador habilitado.
        # app/colaboradores/views.py:2096-2097
        ctx = contexto_calendario(
            col,
            {'mes': '12', 'ano': '2026', 'modo': 'mes'},
            agora=agora,
            com_resolver_f1a=True,
        )

        for d in ctx['dias']:
            if d['data'] in DIAS:
                conferir(col, d, agora)


try:
    executar()
except Exception as exc:
    print('col502: leitura falhou:', type(exc).__name__)
    print('[nao verificado]')
```

**Limites da sonda**

- A porta executa Django no schema `juliani`, com a role `leitor` e acesso ao PostgreSQL por rede própria. `bin/sonda_leitura.sh:23–25`, `bin/sonda_leitura.sh:235–240`.
- O escritor real exige trava de linha e operações de gravação. A sonda calcula a proposta, enquanto a aceitação definitiva pelo escritor continua pendente, incluindo deduplicação e guardas de competência. `app/chamados/models.py:3304`, `app/ponto/registro_batida.py:171–235`.
- O próprio wrapper mantém credenciais, GRANTs e trilha operacional. Sua execução também produziria esses efeitos administrativos previstos. `bin/sonda_leitura.sh:117–181`, `bin/sonda_leitura.sh:248–250`.

Script entregue em texto. Execução em produção e resultados dos dois casos [nao verificado].

## 22/12 12:06 · sessao c867c03202f4 · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

RESUMO: verde | proximo: certificacao pelo Code e opus verificador na VM vazia | onde: bin/tests/test_suite_pouso_na_pista.sh:1126

## Inventário e tempo

| Medida | Antes | Depois |
|---|---:|---:|
| Casos verdes | 53 | 53 |
| Mutantes mortos | 65 | 65 |
| Tempo local | 254,84 s | **86,59 s** |
| Rc | 0 | 0 |

Inventário original na BASE, linhas 879-888 e 1034-1216. Inventário entregue em `bin/tests/test_suite_pouso_na_pista.sh:976,1181,1404`.

- Referência fornecida pelo anexo x_2, 239 s.
- Medição local com quatro núcleos disponíveis. Carga de um minuto antes da cura, 4,48 → 15,41. Depois da cura, 12,72 → 7,58.
- Economia local medida de 168,25 s. Cumprimento na VM vazia [nao verificado].

## Cura

- Até quatro trabalhadores, com fixture, HOME, TMPDIR e resultados próprios (`:109-144,1112-1143`).
- Conferência de nomes, cardinalidade, vereditos individuais e rc dos trabalhadores (`:1117-1175,1404`).
- Certificador original restaurado por unidade. Os 12 mutantes posteriores a `sha_do_log_ignorado` morreram pelo critério original (`:144,987-996,1350-1404`).
- Guarda subreaper responsável pela coleta dos descendentes e limpeza da raiz (`:12-99`).

## RED do próprio selo

Mutações executadas em cópias temporárias descartadas.

| Mutante introduzido | Resultado | Onde |
|---|---|---|
| Trocar o rc esperado de `caso_rota` de 0 para 99 | Rc 1, caso vermelho | `:479` |
| Retornar antes de lançar `caso_rota` | Rc 1, 52 vereditos de 53 | `:1130` |
| Matar o trabalhador com SIGKILL após publicar seu veredito | Rc 1, trabalhador rc 137 | `:1142` |

**Limpeza medida:** SIGTERM, rc 143, 16 descendentes observados. SIGKILL, rc -9, 13 descendentes observados. Ambas terminaram com zero descendentes observados vivos e zero pastas temporárias restantes (`:12-99`).

Diff restrito a `bin/tests/test_suite_pouso_na_pista.sh`. `bash -n` e `git diff --check` passaram. HEAD permaneceu na BASE informada.

LEI-AKITA: origem=bin/tests/test_suite_pouso_na_pista.sh:976,1181, testemunha=conferencia dos vereditos:1146, RED=falha/omissao/morte do trabalhador, quem-mais-le=bin/suite_impacto_host.sh:46-59, bin/volta_intermediaria.sh:16-32, bin/regua.sh:138-146, juizes novos=0, padrao=test_suite_motivo.sh:28-50 e test_codex_n_vagas.sh:31-111.

## 22/12 12:03 · sessao f0c6985df0c5 · PORTA-MEDE-A-QUE-VAI-SAIR · leitura · origem=Code

RESUMO: verde | proximo: rodar na vez da sombra | onde: bin/sombra.sh:618

```python
# OITO-DA-01-TEM-DONO-V2-2212-1155 — somente leitura, rollback.
#
# Comando real: app/relatorios/management/commands/cartao_x_txt_divergentes.py:20
# Comparador real: app/relatorios/cartao_pela_celula.py:207
# Juiz real: app/ponto/services/fechamento.py:2083
# Unicidade por pessoa e competencia: app/ponto/models.py:490
# Carimbos: app/ponto/models.py:458,469,484
# Horario local: app/config/settings/base.py:94
# Banco e servidor: app/config/settings/sombra.py:49
# Tenant e porta: bin/sombra.sh:625
#
# A porta repoe a lavra na sombra antes deste roteiro (bin/sombra.sh:624).
# A prova de rollback cobre a transacao deste roteiro.
# A porta imprime um echo depois do Python (bin/sombra.sh:628).
# O sinal verde da leitura e CONTAGEM status=verde seguido de FIM_OK. [nao verificado]
#
# [nao verificado] Execucao, total desta rodada, IDs, classificacoes,
# carimbos, igualdade efetiva dos fechamentos e mascara da sombra.
# [nao verificado] Excecoes internas engolidas sem propagacao ou log.

import io
import logging
import re
import sys
from collections import Counter
from contextlib import redirect_stdout, redirect_stderr
from unittest.mock import patch
from zoneinfo import ZoneInfo

fora = sys.stdout
MES, ANO = 1, 2027

erros = []
erros_log = set()
ids = []
respostas = []
total = None
antes = depois = None
rollback_ok = False

# Bloqueia inclusive os handlers com streams previamente abertos.
# O logger de fechamento recebe nome e excecao:
# app/ponto/services/fechamento.py:1561-1568.
# Handlers de console e arquivo: app/config/settings/saas.py:133-181.
def log_mudo(self, record):
    if record.levelno >= logging.ERROR:
        tipo = (record.exc_info or sys.exc_info())[0]
        erros_log.add(tipo.__name__ if tipo else "ERROR")


# Formato publicado pelo comando: [nao verificado]
# app/relatorios/management/commands/cartao_x_txt_divergentes.py:40-41,71-78.
# Chaves e pares numericos: app/relatorios/cartao_pela_celula.py:240-268.
NUMERO = r"-?(?:[0-9]+(?:\.[0-9]+)?(?:e[+-]?[0-9]+)?|inf|nan)"
CHAVE = (
    r"(?:total_extras_50|total_extras_100|total_extras_100_feriado|"
    r"total_noturnas|total_intra_indenizada|dias_falta|"
    r"total_extras|atraso_diurno)"
)
PAR = rf"'{CHAVE}': \({NUMERO}, {NUMERO}\)"
LINHA_COL = re.compile(
    r"  col([0-9]+) \{" + PAR + r"(?:, " + PAR + r")*\}"
)
LINHA_TOTAL = re.compile(r"cartao_x_txt_divergentes=([0-9]+|\?)")
LINHAS_GERAIS = (
    re.compile(
        r"competencia 01/2027: [0-9]+ colaborador\(es\) "
        r"elegiveis ao TXT, [0-9]+ divergente\(s\)"
    ),
    re.compile(
        r"dias em aberto \(furo sem decisao\): "
        r"[0-9]+ dia\(s\) em [0-9]+ colaborador\(es\)"
    ),
    re.compile(r"dias_em_aberto=[0-9]+"),
    re.compile(r"sem lavra da certificacao: sem competencia de referencia"),
)


def publicar_saida(texto):
    encontrados = []
    numeros = []

    for linha in texto.splitlines():
        col = LINHA_COL.fullmatch(linha)
        numero = LINHA_TOTAL.fullmatch(linha)

        if col:
            encontrados.append(int(col.group(1)))
        elif numero:
            numeros.append(numero.group(1))
        elif not any(p.fullmatch(linha) for p in LINHAS_GERAIS):
            erros.append("saida_do_comando_fora_do_formato")
            continue

        print(linha, file=fora, flush=True)

    if len(numeros) != 1:
        erros.append("numero_do_comando_ausente_ou_repetido")
        return None, encontrados

    if numeros[0] == "?":
        erros.append("comando_devolveu_?")
        return None, encontrados

    return int(numeros[0]), encontrados


def carimbo_local(valor):
    if valor is None:
        return "NULL"
    return timezone.localtime(valor, ZoneInfo("America/Sao_Paulo")).isoformat()


def classificar(cid):
    classe = "INDETERMINADO"
    carimbos = "? ? ?"

    try:
        # Savepoint para preservar a leitura das demais pessoas.
        with transaction.atomic():
            linhas = list(
                fechamentos.filter(colaborador_id=cid)
                .order_by("pk")
                .values_list("derivado_em", "previsto_em", "atualizado_em")[:2]
            )

            if not linhas:
                motivo = "fechamento_ausente"
            elif len(linhas) != 1:
                motivo = "fechamento_multiplo"
            else:
                carimbos = " ".join(carimbo_local(v) for v in linhas[0])

                # A classificacao consulta exclusivamente o juiz real.
                # app/ponto/services/fechamento.py:2111-2114.
                vencido = projecoes_vencidas_qs(
                    mes=MES, ano=ANO
                ).filter(colaborador_id=cid).exists()

                if vencido:
                    classe = "GRAVADO VENCIDO"
                    motivo = "presente_no_juiz"
                else:
                    classe = "CONTA DIFERENTE"
                    motivo = "ausente_do_juiz_e_divergente_no_comando"

    except Exception as exc:
        classe = "INDETERMINADO"
        motivo = type(exc).__name__

    derivado, previsto, atualizado = carimbos.split()

    print(
        f"col{cid} {classe} motivo={motivo} "
        f"derivado_em={derivado} previsto_em={previsto} "
        f"atualizado_em={atualizado}",
        file=fora,
        flush=True,
    )
    return cid, classe


etapa = "inicializacao"

with (
    redirect_stdout(io.StringIO()),
    redirect_stderr(io.StringIO()),
    patch.object(logging.Logger, "callHandlers", log_mudo),
):
    try:
        from django.conf import settings
        from django.core.management import call_command
        from django.db import connection, transaction
        from django.utils import timezone
        from ponto.models import FechamentoMensal
        from ponto.services.fechamento import projecoes_vencidas_qs

        etapa = "guarda_sombra"
        banco = settings.DATABASES["default"]

        if banco["HOST"] != "sombra_db" or banco["NAME"] != "sombra":
            raise RuntimeError

        if connection.in_atomic_block or not connection.get_autocommit():
            raise RuntimeError

        fechamentos = FechamentoMensal.objects.filter(mes=MES, ano=ANO)

        def foto():
            # Todas as colunas concretas, inclusive textos e carimbos,
            # mantidas em memoria e jamais publicadas. [nao verificado]
            return list(fechamentos.order_by("pk").values())

        with transaction.atomic():
            try:
                # Barreira adicional de leitura, como bin/sombra.sh:257.
                with connection.cursor() as cursor:
                    cursor.execute(
                        "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
                    )
                    cursor.execute("SELECT current_database(), current_schema()")

                    if cursor.fetchone() != ("sombra", "juliani"):
                        raise RuntimeError

                    cursor.execute("SHOW transaction_read_only")

                    if cursor.fetchone() != ("on",):
                        raise RuntimeError

                etapa = "foto_antes"
                antes = foto()

                etapa = "comando"
                buf = io.StringIO()
                comando_ok = True

                try:
                    call_command(
                        "cartao_x_txt_divergentes",
                        mes=MES,
                        ano=ANO,
                        ids=True,
                        stdout=buf,
                        stderr=io.StringIO(),
                    )
                except BaseException as exc:
                    erros.append(f"comando_excecao={type(exc).__name__}")
                    comando_ok = False

                total, ids = publicar_saida(buf.getvalue())

                etapa = "classificacao"
                if comando_ok and total is not None:
                    for cid in sorted(set(ids)):
                        respostas.append(classificar(cid))

            finally:
                etapa = "rollback"
                transaction.set_rollback(True)

        rollback_ok = True

    except BaseException as exc:
        erros.append(f"{etapa}_excecao={type(exc).__name__}")

    finally:
        if antes is not None:
            try:
                # Consulta nova, depois da saida do atomic e do rollback.
                depois = foto()
            except BaseException as exc:
                erros.append(f"foto_depois_excecao={type(exc).__name__}")

for tipo in sorted(erros_log):
    erros.append(f"logger_erro={tipo}")

iguais = antes is not None and depois is not None and antes == depois

print(
    f"FECHAMENTOS fonte=sombra competencia=01/2027 "
    f"antes={len(antes) if antes is not None else '?'} "
    f"depois={len(depois) if depois is not None else '?'} "
    f"iguais={'sim' if iguais else 'nao'} "
    f"rollback={'sim' if rollback_ok else 'nao'}",
    file=fora,
    flush=True,
)

if not iguais or not rollback_ok:
    erros.append("prova_de_leitura_falhou")

contagens = Counter(classe for _, classe in respostas)
vencidos = contagens["GRAVADO VENCIDO"]
diferentes = contagens["CONTA DIFERENTE"]
indeterminados = contagens["INDETERMINADO"]
soma = vencidos + diferentes + indeterminados

if len(ids) != len(set(ids)):
    erros.append("id_repetido_no_comando")

if Counter(cid for cid, _ in respostas) != Counter(ids):
    erros.append("respostas_por_pessoa_inconsistentes")

if total is None or len(ids) != total or soma != total:
    erros.append("contagem_inconsistente")

for erro in erros:
    print(f"ERRO {erro}", file=fora, flush=True)

verde = not erros [nao verificado]

print(
    f"CONTAGEM status={'verde' if verde else 'vermelho'} " [nao verificado]
    f"comando={total if total is not None else '?'} "
    f"gravado_vencido={vencidos} "
    f"conta_diferente={diferentes} "
    f"indeterminado={indeterminados} soma={soma}",
    file=fora,
    flush=True,
)

if verde: [nao verificado]
    print("FIM_OK", file=fora, flush=True)
else:
    raise SystemExit(1)
```

## 22/12 11:59 · sessao 7abd936e7737 · PORTA-MEDE-A-QUE-VAI-SAIR · verificador · origem=Code

RESUMO: verde | proximo: roteiro Codex e sonda na vez da sombra | onde: app/ponto/services/fechamento.py:2111

1. **Sim.** A V2 acrescenta INDETERMINADO e adia corretamente a atribuição de dono por dia. `app/docs/CORTES.md:1112`, `app/ponto/management/commands/e6_oraculo.py:54–57`.

2. **Sim.** O juiz seleciona fechamentos com `derivado_em` nulo. A ligação é `FechamentoMensal.colaborador_id = Colaborador.pk`. A restrição de unicidade permite zero ou um fechamento por pessoa e competência. `app/ponto/services/fechamento.py:2111–2114`, `app/ponto/models.py:410–414,490`.

3. **Sim.** Os argumentos selecionam janeiro de 2027 e imprimem cada ID divergente com as chaves e os valores mensais do cartão e do gravado. `app/relatorios/management/commands/cartao_x_txt_divergentes.py:20–76`, `app/relatorios/cartao_pela_celula.py:240–268`.

4. **Sim**, para cada pessoa devolvida pelo comando.

   - GRAVADO VENCIDO: carimbo nulo.
   - CONTA DIFERENTE: carimbo preenchido e divergência constatada.
   - INDETERMINADO: fechamento indisponível ou leitura inconclusiva, com motivo registrado.

   O carimbo preenchido, isoladamente, não prova frescor cronológico. `app/ponto/models.py:459–469`, `app/ponto/services/fechamento.py:2094–2114`.

5. **Leitura somente.** O recálculo usa `somente_leitura=True` e o juiz apenas filtra. A saída normal contém IDs, rubricas e valores. Há uma ressalva: o caminho de erro registra `colab.nome`, mascarado na sombra pelo mecanismo existente. A máscara efetiva dessa rodada está [nao verificado]. `app/ponto/services/fechamento.py:1371–1377,1567,2172–2174`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:73–78`, `bin/sombra_mascara.py:65–67`.

6. **Sem divergência de lei para esta leitura.** A lista deve voltar ao chat antes da atribuição de dono ou construção, conforme L-099 e FOLHA-ESTRATIFICA. `app/docs/LEIS.md:124`, `.claude/skills/estrutural/SKILL.md:14`, `CLAUDE.md:263–269`, `app/docs/CORTES.md:784`.

O anexo 3 confirma os oito divergentes na 01 e zero na 12, por competência (`x_3_medida_sombra.txt:11–16`, `app/docs/RELATO.md:1037`, `app/docs/BACKLOG.md:1788`). Identidades, classificação efetiva e declarações do ATALHO [nao verificado].

## 22/12 11:54 · sessao e4354f0b2687 · SELOS-LENTOS-CENSO-300 · censo · origem=Code

RESUMO: achado | proximo: paralelizar os casos e mutantes do pouso e sobrepor casos e controles do RC, com isolamento e medida | onde: bin/tests/test_suite_pouso_na_pista.sh:1010, bin/tests/test_rc_sem_colher.sh:1257

## 1. Ordem de custo

### Medição fornecida

| Selo | Duração medida | Excesso sobre 200 s | Fonte |
|---|---:|---:|---|
| `test_suite_pouso_na_pista.sh` | 239 s | 39 s | x_1_tempos.txt:2 |
| `test_rc_sem_colher.sh` | 207 s | 7 s | x_1_tempos.txt:4 |
| `test_rc_sem_colher.sh` | 207 s | 7 s | x_1_tempos.txt:5 |

Considerando o erro de até 4 s informado na sonda, convém buscar economias superiores a 43 s e 11 s, respectivamente. Tempo individual dos casos, carga da VM, resultado de cada execução e duração por fase estão [nao verificado]. O anexo 2 veio vazio.

### A. `test_suite_pouso_na_pista.sh`

**Inventário da execução normal:** 53 casos e 65 mutantes, contando as expansões dos laços. Os casos verdes antecedem os mutantes. (bin/tests/test_suite_pouso_na_pista.sh:879-888,1010-1218)

#### Casos em ordem de execução

Os nomes abaixo omitem o prefixo comum `caso_`, salvo `c_255_com_saida_contraditoria`. Cada chamada a `pouso` ou `roda` abre outro processo Bash de `suite.sh`, limpa os recibos anteriores e restaura a fixture. (bin/tests/test_suite_pouso_na_pista.sh:347-363)

| Ordem | Casos | Trabalho ou espera | Fonte |
|---|---|---|---|
| 1 | `rota` | Dois pousos certificados | bin/tests/test_suite_pouso_na_pista.sh:373-386 |
| 2–6 | `recibo_parcial`, `imagem_com_tab`, `recibo_antes_da_queda`, `recibo_sem_sucesso`, `recibo_mais_novo` | Coleta, releitura e preservação dos recibos. Até três esperas | bin/tests/test_suite_pouso_na_pista.sh:388-449 |
| 7–10 | `c_255_com_saida_contraditoria`, `perde_oom`, `releitura_rc71`, `releitura_sha` | Duas esperas, contradição ou julgamento do OOM | bin/tests/test_suite_pouso_na_pista.sh:450-512 |
| 11–13 | `releitura_identica`, `releitura_identica_2x`, `releitura_retorna` | Três esperas nas duas primeiras e duas na última | bin/tests/test_suite_pouso_na_pista.sh:518-532 |
| 14–17 | `releitura_duplicada`, `releitura_cr`, `releitura_vt`, `releitura_ff` | Duas leituras, recusa da contradição | bin/tests/test_suite_pouso_na_pista.sh:514-543 |
| 18–23 | `cabecalho_cr`, `cabecalho_vt`, `cabecalho_ff`, `cabecalho_legado`, `oom_contraditorio`, `parcial_255` | Duas esperas, validação das duplicidades e do transporte | bin/tests/test_suite_pouso_na_pista.sh:545-576 |
| 24–27 | `legado_cabecalho`, `legado_oom`, `legado_imagem_de_outro`, `legado_rc_contraditorio` | Julgamento do recibo legado, inclusive imagem ausente e rc contraditório | bin/tests/test_suite_pouso_na_pista.sh:578-605 |
| 28–31 | `estimativa_brancos`, `estimativa_duplicada`, `estimativa_inicio_repetido`, `estimativa_fim_repetido` | Consulta ao histórico simulado da fila | bin/tests/test_suite_pouso_na_pista.sh:607-630 |
| 32 | `certificacao` | Certificador real sobre provas da fixture | bin/tests/test_suite_pouso_na_pista.sh:632-641 |
| 33 | `fora` | Laço de oito modos de indisponibilidade | bin/tests/test_suite_pouso_na_pista.sh:678-695 |
| 34–35 | `vermelho`, `raiz_limpa` | Laços de dois e três modos | bin/tests/test_suite_pouso_na_pista.sh:697-719 |
| 36–38 | `sha_log`, `sha_vm`, `infra` | SHA divergente, troca de HEAD, duas execuções de infra | bin/tests/test_suite_pouso_na_pista.sh:721-741 |
| 39 | `limites` | Sete chamadas de `suite.sh`, incluindo recorte, `--seco`, `REGUA_DB`, flags extras e pre-opus | bin/tests/test_suite_pouso_na_pista.sh:851-876 |
| 40–45 | `recibo_misto`, `imagem_de_outro`, `verde_outro_job`, `vermelho_outro_job`, `ignorado_no_log`, `ignorado_na_trava` | Recibos, identidade do log e alteração física da árvore | bin/tests/test_suite_pouso_na_pista.sh:743-796 |
| 46–49 | `recorte_por_metodo`, `edicao_ao_montar`, `esparsa`, `ignorado_fora_pouso` | Rota VM simulada, montagem, checkout esparso e guarda de alteração | bin/tests/test_suite_pouso_na_pista.sh:812-849 |
| 50–53 | `sem_ok_verde`, `sem_ok_vermelho`, `oom_no_cabecalho`, `outra_raiz` | Veredito do certificador e cópia de `bin/` para outra raiz | bin/tests/test_suite_pouso_na_pista.sh:643-676,799-810 |

#### Mutantes em ordem de execução

Cada mutante restaura `suite.sh`, executa Python para substituir uma âncora única, verifica a sintaxe com `bash -n` e repete o caso indicado. A morte exige o diagnóstico específico esperado. (bin/tests/test_suite_pouso_na_pista.sh:890-898,1015-1032)

| Ordem | Mutantes e casos exercitados | Fonte |
|---|---|---|
| 1–8 | `inteira_na_vm` → rota; `coleta_para_no_primeiro_bloco` → recibo parcial; `imagem_so_sem_recuo` e `/legado` → TAB e OOM legado; `sobrescreve_recibo_com_leitura_vazia`; `guarda_recibo_sem_sucesso`; `ignora_recibo_novo`; `contradicao_medida_no_bloco_isolado` | bin/tests/test_suite_pouso_na_pista.sh:1034-1055 |
| 9–11 | `preserva_guardado_ao_perder_oom`, `/rc71`, `ignora_sha_da_releitura` | bin/tests/test_suite_pouso_na_pista.sh:1066-1071 |
| 12–17 | Para CR, VT, FF, nesta ordem, `separa_so_espaco_tab` e `cabecalho_awk_campo_1` | bin/tests/test_suite_pouso_na_pista.sh:1072-1078 |
| 18–23 | `legado_ignora_cabecalho_duplicado`, `legado_le_resposta_inteira`, `legado_ignora_contradicao`, `aceita_primeiro_campo_contraditorio`, `coletor_exige_oom`, `/duplicado` | bin/tests/test_suite_pouso_na_pista.sh:1079-1090 |
| 24–29 | `255_aceita_bytes_novos`, `legado_so_espaco/cabecalho`, `/oom`, `estimativa_so_espaco`, `estimativa_awk_campo_1`, `historico_duplicado_vira_infra` | bin/tests/test_suite_pouso_na_pista.sh:1091-1103 |
| 30–33 | Para inicio, fim, `estimativa_aceita_campo_repetido` e `historico_data_vira_infra` | bin/tests/test_suite_pouso_na_pista.sh:1104-1109 |
| 34–40 | `rejeita_releitura_identica`, `grava_erc_normalizado`, `origem_sobrescrita_a_cada_leitura`, `reaproveita_pelo_rc_do_ssh`, `compara_pelo_rc_do_ssh`, `ignora_leitura_ssh_nao_zero`, `ignora_blocos_duplicados` | bin/tests/test_suite_pouso_na_pista.sh:1110-1129 |
| 41–44 | `sem_juiz`, `corta_saida_do_juiz`, `recibo_reconstruido`, `rota_vm_nao_segue` | bin/tests/test_suite_pouso_na_pista.sh:1130-1140 |
| 45–52 | `pouso_volta_a_vm`, `pouso_infra_apos_infra_na_vm/edicao`, `pouso_volta_a_vm/esparsa`, `/regua_db`, `sem_guarda_raiz`, `repete_teste_vermelho`, `aceita_suja`, `inclui_recorte` | bin/tests/test_suite_pouso_na_pista.sh:1143-1163 |
| 53 | `sha_do_log_ignorado`, mutação do próprio certificador | bin/tests/test_suite_pouso_na_pista.sh:1164-1165 |
| 54–56 | `recibo_sem_isolamento` para recibo misto, imagem de outro e verde de outro job | bin/tests/test_suite_pouso_na_pista.sh:1167-1175 |
| 57–61 | `log_sem_identidade/vermelho_outro_job`, `seco_rc7`, `ignora_extra_so_no_pouso`, `metodo_cobre_inteira`, `ignorado_com_aspas_fora_pouso` | bin/tests/test_suite_pouso_na_pista.sh:1176-1188 |
| 62–65 | `ok_antes_do_juiz/verde`, `/vermelho`, `oom_antes_do_juiz`, `job_antes_do_juiz` | bin/tests/test_suite_pouso_na_pista.sh:1197-1216 |

Os modos históricos `--red-base` são caminhos adicionais de prova contra versões anteriores. A execução normal da bateria chega ao inventário acima sem esses argumentos. (bin/tests/test_suite_pouso_na_pista.sh:900-1010, bin/suite_impacto_host.sh:46-47)

#### Ordem estimada de custo do pouso [nao verificado]

1. **Releituras de recibo.** O código real executa `/usr/bin/sleep 3` entre tentativas, com três tentativas no máximo. Duas leituras custam uma pausa de 3 s e três leituras custam duas pausas, totalizando 6 s. (bin/suite.sh:688-733)
2. **Só nos casos verdes**, três cenários com três esperas e dezesseis com duas esperas representam pelo menos 66 s de pausas programadas, pelos caminhos esperados nas asserções. Os mutantes repetem muitos desses cenários, inclusive os de três tentativas. A soma efetiva da fase de mutantes está [nao verificado]. (bin/tests/test_suite_pouso_na_pista.sh:388-576,1034-1129)
3. **Casos de vários disparos.** `fora`, `limites`, `vermelho`, `raiz_limpa`, `rota` e `infra` multiplicam a inicialização de Bash, os comandos externos e as verificações da árvore. (bin/tests/test_suite_pouso_na_pista.sh:373-386,678-741,851-876)
4. **VM simulada.** O executor real abre um filho, espera o arquivo de rc e dorme em intervalos de 0,5 s. Há ainda pausa de 0,1 s no tratamento de sinal. (bin/suite.sh:909-923)
5. **Timeouts e cópias.** Há tetos de Git, sondagem e pedido SSH de 20, 30 ou 60 s. Os executáveis são dublês locais. A árvore de aplicação tem dois pequenos arquivos de teste, e `arvore_do_push.sh` simulado copia essa árvore. O custo efetivo dessas operações está [nao verificado]. (bin/suite.sh:429,501-523,559-568, bin/tests/test_suite_pouso_na_pista.sh:19-35,83-345)

### B. `test_rc_sem_colher.sh`

**Inventário:** 156 casos na raiz original, os mesmos 156 controles em cópia sem mutação e 185 mutantes. Total de 497 chamadas de caso previstas. São 154 mutantes de `rc_sem_colher.py`, 23 de `hook_stop_fila1.py` e oito de `disjuntor.py`. (bin/tests/test_rc_sem_colher.sh:1257-1490)

#### Casos em ordem de execução

Prefixo `caso_` omitido. Nas listas seguintes, `ociosa_`, `raias_`, `proxima_` e `aval_` repetidos entre parênteses representam o prefixo de cada caso. A segunda passagem, dos controles, repete exatamente esta ordem. (bin/tests/test_rc_sem_colher.sh:1257-1274)

| Ordem | Casos | Trabalho ou espera | Fonte |
|---|---|---|---|
| 1–9 | `orfao`, `colhido`, `marca`, `refeita`, `prosa`, `velho`, `min_idade`, `ilegivel`, `vazio` | Recriam árvore, inicializam Git e executam juiz | bin/tests/test_rc_sem_colher.sh:103-127,872-895 |
| 10–13 | `espera`, `rename`, `quebrado`, `forma` | Espera real com teto 4 s, filho que publica após 1 s, falha do juiz e validação da forma | bin/tests/test_rc_sem_colher.sh:896-931 |
| 14–21 | `proxima`, `proxima_lancada`, `proxima_recente`, `proxima_encerrada`, `proxima_vazia`, `proxima_meia_noite`, `proxima_fracao`, `proxima_espera` | Árvores novas, relógio simulado ou prova de saída antes do laço | bin/tests/test_rc_sem_colher.sh:130-183 |
| 22–34 | `um_estado_troca`, `um_estado_ilegivel`, `um_relogio`, `misto`, `prazo_fim_do_minuto`, `leitura_removido`, `leitura_trocado`, `dia_da_marca`, `dia_da_marca_ontem`, `resumo`, `resumo_vazio`, `vencido_ilegivel`, `troca_stat_open` | Python, Git e relógio fixo; prazo e resumo executam três cenários cada | bin/tests/test_rc_sem_colher.sh:185-357 |
| 35–46 | `dst_dois_dias`, `dst_dois_dias_lista`, `dst_repetida`, `dst_repetida_1a`, `dst_repetida_2a`, `marca_so_real`, `caracas_cedo`, `caracas_tarde`, `moncton`, `moncton_cedo`, `perdedor_ilegivel`, `perdedor_ilegivel_antes` | Instantes absolutos e TZ por processo, sem espera de calendário real | bin/tests/test_rc_sem_colher.sh:358-390,401-407 |
| 47–48 | `vinculo_lease_acorda`, `sp_dia_mais_2` | `flock` com filho dormindo 3 s e `wait`; cenário de horário de verão | bin/tests/test_rc_sem_colher.sh:384,391-399 |
| 49–68 | `ociosa`, `ociosa_(parei, parei_bang, parei_censo, parei_censo_vivo, parei_fundo, parei_outra, parei_respondida, lease_troca, parei_censo_janela2, parei_censo_crase, parei_censo_crase_colada, parei_sep, lease, lease_residual, lease_outra, meta_ocupada, sem_pasta, velha, sem_linha)` | Git, Python, travas reais de fixture e wrappers vivos com pausa de 0,3 s | bin/tests/test_rc_sem_colher.sh:412-481,614-635,680-711 |
| 69–81 | `raias_(ausente, velhas, torta, suja, depois, ausente_rc, torta_rc, velhas_rc, resumo_defeito, sem_carimbo, carimbo_velho, reafirmada, carimbo_antes)` | Commits, alterações da árvore e comparação com HEAD | bin/tests/test_rc_sem_colher.sh:428-465,727-754,854-857 |
| 82–90 | `ociosa_(esperando, esperando_morto, esperando_outra, esperando_arquivo, esperando_outro_relato, parei_b3, parei_b3_colado, espera)`, `bytecode` | Produtores reais, prova de PID, pausas de 0,3 s, saída antes do laço e importação sem bytecode | bin/tests/test_rc_sem_colher.sh:484-490,755-759,853-871 |
| 91–112 | `ociosa_(esperando_arquivo_andou, esperando_arquivo_parado, esperando_so_arquivo, esperando_so_arquivo_outra, esperando_toctou)`, `raias_(carimbo_espaco, ponteiro_suja, ponteiro_ausente, ponteiro_parado)`, `ociosa_(esperando_divergente, esperando_so_arquivo_ponto, esperando_so_arquivo_dois, esperando_sem_pid, esperando_sem_pid_outra)`, `raias_ponteiro_parado_no_head`, `ociosa_(esperando_so_arquivo_link, esperando_so_arquivo_troca, esperando_so_arquivo_ausente, esperando_alias, esperando_so_arquivo_ponto_cala, esperando_so_arquivo_relativo)`, `raias_ponteiro_parado_na_arvore` | Processos vivos, symlinks, memória do Stop, Git e ganchos de troca de estado | bin/tests/test_rc_sem_colher.sh:484-490,518-574,641-675,760-784,851 |
| 113–116 | `prova_stop_caminho_ausente`, `pid_interprete_sem_script`, `pid_reciclado_cwd`, `pid_reciclado_controle` | Prova de arquivo e três provas de processo com pausas de 0,3 s | bin/tests/test_rc_sem_colher.sh:785-850 |
| 117–124 | `encadeado`, `trava_satisfeita`, `espera_encadeado`, `espera_pendente`, `espera_pendente_vence`, `espera_rc1`, `dois_rc`, `quebrado_laco` | Trilhas de ACORDA, dois casos que aguardam todo o teto de 4 s, filhos com pausa de 1 s e juiz que quebra no laço | bin/tests/test_rc_sem_colher.sh:936-973,1040-1119 |
| 125–137 | `ociosa_(pousada, pousada_antes, revertida, re_pouso, pouso_de_outra, proxima_encerrada, proxima_armada, proxima_encerrada_antes, job_abs, job_rel, job_rel_outro_cwd, job_wt, job_prefixo)` | Histórico Git, PROXIMO e cinco produtores filhos | bin/tests/test_rc_sem_colher.sh:463-475,492-501,712-726 |
| 138–142 | `classes_nenhuma_real`, `classes_uma_real`, `fim_colher`, `fim_proxima`, `fim_parada` | Duas fixtures com job e lease, pausa de 0,4 s, commits históricos | bin/tests/test_rc_sem_colher.sh:979-1038 |
| 143–145 | `colhe_proximo`, `colhe_lanca`, `colhe_guardas` | Árvores e trilha de colheita | bin/tests/test_rc_sem_colher.sh:1124-1153 |
| 146–156 | `aval_(hook9g, raiz, marca, confere, velho, min_idade, nao_cala_parada, movido, hospedeira, hhmm_outro, obra_intacta)` | Árvores de recibos, marcas e chamadas do juiz | bin/tests/test_rc_sem_colher.sh:1171-1255 |

#### Mutantes em ordem de execução

Todos passam por `_mutante`, que remove e recompõe `M`, copia os módulos, aplica a substituição e executa seu caso correspondente. O retorno diferente de zero do caso conta como morte. (bin/tests/test_rc_sem_colher.sh:1261-1273)

| Ordem no arquivo | Mutantes, na ordem declarada |
|---|---|
| bin/tests/test_rc_sem_colher.sh:1275-1288 | `espera-so-newer`, `espera-so-newer-forma`, `espera-mtime`, `espera-rc-do-find`, `marca-sem-hora`, `marca-sem-linha`, `marca-no-meio`, `marca-desligada`, `sem-criterio-vercodex`, `sem-24h`, `sem-min-idade`, `walk-engole`, `rc-sempre-zero`, `rc-sempre-achou` |
| bin/tests/test_rc_sem_colher.sh:1289-1318 | `proxima-desligada`, `proxima-ignora-etapa`, `proxima-sem-15min`, `prazo-do-inicio-do-minuto`, `dois-walks`, `dois-walks-ilegivel`, `dois-relogios`, `proxima-desligada-espera`, `proxima-vazia-espera`, `proxima-ignora-superado`, `proxima-sem-virada`, `proxima-piso-fracao`, `le-tarde-removido`, `le-tarde-trocado`, `marca-mais-recente`, `marca-mais-recente-caracas`, `marca-mais-recente-dia`, `marca-sem-teto`, `resumo-trocado`, `resumo-soma`, `resumo-sem-min-idade`, `marca-sem-dia-mais-2` |
| bin/tests/test_rc_sem_colher.sh:1319-1341 | `ociosa-limiar-estrito`, `ociosa-limiar-folgado`, `a-ociosa-sem-pasta-lista`, `a-ociosa-velha-lista`, `a-ociosa-sem-linha-lista`, `ociosa-parei-ignorado`, `ociosa-censo-ignorado`, `ociosa-parei-sem-bang-cala`, `ociosa-parei-do-corpo`, `ociosa-censo-sem-prova`, `ociosa-parei-janela-inteira`, `ociosa-parei-respondida-cala`, `ociosa-parei-linha-toda`, `ociosa-parei-sep-com-espaco`, `ociosa-parei-b3-fronteira`, `ociosa-sem-lease`, `ociosa-lease-sem-flock`, `ociosa-lease-qualquer-obra`, `ociosa-meta-ignorada`, `ociosa-json-antes-da-meta` |
| bin/tests/test_rc_sem_colher.sh:1342-1357 | `ociosa-raia-inteira`, `ociosa-pousada-conta`, `ociosa-sem-linha-esconde`, `ociosa-fora-do-rc`, `ociosa-relogio-proprio`, `ociosa-resumo-zero`, `raias-ausente-cala`, `raias-sem-frescor`, `raias-arvore-ignorada`, `raias-carimbo-ignorado`, `raias-carimbo-invertido`, `raias-sem-carimbo-aceito`, `raias-derruba-listas`, `raias-derruba-listas-velhas`, `raias-rc-do-achado`, `raias-resumo-inventa` |
| bin/tests/test_rc_sem_colher.sh:1358-1385 | `ociosa-esperando-ignorado`, `ociosa-esperando-qualquer-obra`, `ociosa-esperando-arquivo-qualquer-obra`, `ociosa-vinculo-so-produtor`, `ociosa-vinculo-literal`, `ociosa-vinculo-literal-ponto`, `ociosa-vinculo-qualquer-um`, `ociosa-vinculo-qualquer-um-dois`, `ociosa-vinculo-produtor-sem-pid`, `prova-chave-literal`, `prova-nao-estrita`, `prova-nao-estrita-stop`, `prova-segunda-resolucao`, `prova-relativo-ao-cwd`, `pid-identidade-declarada`, `pid-falso-vira-prova`, `pid-cwd-fora-da-janela`, `pid-identidade-perdida`, `ociosa-esperando-grava-memoria`, `ociosa-esperando-rele-relato`, `hook-consulta-grava`, `hook-consulta-trava`, `hook-consulta-ignora-memoria`, `hook-parado-andou` |
| bin/tests/test_rc_sem_colher.sh:1386-1412 | `raias-carimbo-so-palavra`, `raias-ponteiro-veredito-ignorado`, `raias-ponteiro-denylist`, `raias-ponteiro-so-head`, `raias-ponteiro-so-arvore`, `raias-ponteiro-da-arvore`, `raias-defeito-antes-das-listas`, `raias-cala-proxima`, `ociosa-esperando-sem-prova`, `ociosa-esperando-outro-relato`, `raias-torta-aceita`, `bytecode-grava`, `bytecode-sai-antes`, `abre-vencido`, `mtime-do-stat`, `marca-sem-dia-anterior`, `marca-por-mktime`, `marca-sem-piso`, `marca-piso-sem-minuto`, `marca-sem-conferir-hora`, `abre-so-candidato`, `relogio-de-parede`, `filtra-obra-com-lease`, `resumo-mudo-no-zero` |
| bin/tests/test_rc_sem_colher.sh:1413-1434 | `encadeado-desligado`, `encadeado-desligado-espera`, `encadeado-sem-zero`, `encadeado-sem-zero-espera`, `encadeado-sem-hora`, `encadeado-linha-parcial`, `parada-repete-colher`, `parada-sem-arquivo`, `parada-sem-encadeado`, `parada-sem-pendente`, `parada-caminho-desligado`, `pouso-desligado`, `pouso-sem-juiz`, `pouso-so-1o-id`, `parada-fora-do-rc`, `parada-fora-do-resumo` |
| bin/tests/test_rc_sem_colher.sh:1436-1446 | `espera-acorda-no-find`, `espera-acorda-no-find-pendente`, `espera-sem-recuo`, `espera-laco-engole-erro`, `a-lancar-desligado`, `pendente-sem-teto`, `escolhe-o-mais-novo`, `outro-conta-cadeia` |
| bin/tests/test_rc_sem_colher.sh:1448-1466 | `b-fim-desligado`, `b-fim-desligado-ociosa`, `b-fim-desligado-proxima`, `b-fim-sem-instante`, `b-fim-sem-instante-colher`, `b-fim-sem-instante-parada`, `b-fim-sem-instante-encerrada`, `b-revert-nao-reabre`, `b-revert-nao-reabre-colher`, `b-sem-re-pouso`, `b-proxima-ignorada`, `b-proxima-ignorada-classes`, `b-proxima-qualquer-estado`, `b-git-ignorado`, `b-colher-sem-fim`, `b-proxima-sem-fim`, `b-parada-sem-fim`, `b-parada-sem-fim-pouso`, `b-ociosa-sem-fim` |
| bin/tests/test_rc_sem_colher.sh:1467-1475 | `c-jobs-desligado`, `c-jobs-desligado-ociosa`, `c-relativo-ignorado`, `c-qualquer-raiz`, `c-qualquer-cwd`, `c-parada-sem-job`, `c-parada-sem-lease`, `c-ociosa-sem-job`, `d-pasta-de-aval-e-obra` |
| bin/tests/test_rc_sem_colher.sh:1477-1490 | `av-sem-avais`, `av-sem-v`, `av-sem-raiz`, `av-marca-ignorada`, `av-chave-caminho`, `av-sem-hospedeira`, `av-chave-so-id`, `av-hospedeira-conta-obra`, `av-hospedeira-colhe-obra`, `av-qualquer-rc`, `av-sem-janela`, `av-sem-min-idade`, `av-cala-parada` |

#### Ordem estimada de custo do RC

1. **Espera de relógio real.** `_forma` reduz o timeout de 300 para 4 s e a pausa de 5 para 1 s. `espera`, `espera_encadeado` e `espera_pendente` consomem aproximadamente 12 s em cada passagem íntegra. Somando caso e controle, são aproximadamente 24 s, antes dos mutantes. (bin/tests/test_rc_sem_colher.sh:896-908,1053-1066)
2. **Lease de 3 s.** `vinculo_lease_acorda` espera o término do detentor do flock, mesmo depois de o juiz responder. O caso, seu controle e dois mutantes o chamam, representando aproximadamente 12 s programados. (bin/tests/test_rc_sem_colher.sh:391-399,1278,1411)
3. **Preparação repetida.** São 341 reconstru

[truncado em 20000 de 31164 caracteres]

## 22/12 11:49 · sessao e1c49743aae5 · PORTA-MEDE-A-QUE-VAI-SAIR · verificador · origem=Code

RESUMO: vermelho | proximo: voltar ao chat para corrigir os itens (2) e (3) | onde: app/ponto/services/fechamento.py:2083

**1. Referências.** RELATO.md:1029, CORTES.md:1030, porta_export.py:693 e LEIS.md:124 conferem. O anexo 2, linhas 11–16, confirma 8 na 01 e 0 na 12, por competência. A referência ao O292 está deslocada para BACKLOG.md:1788. O arquivo original da medida e as declarações do ATALHO estão [nao verificado].

**2. `--ids`.** Existe e imprime `colID {rubrica: (cartão, TXT)}`. São chaves internas e valores mensais arredondados, calculados sobre o fechamento gravado. Faltam os códigos numéricos das rubricas caso sejam exigidos, e a leitura do TXT efetivamente emitido. Usar `--mes 1 --ano 2027` explicitamente. (app/relatorios/management/commands/cartao_x_txt_divergentes.py:20–43,73–76; app/relatorios/cartao_pela_celula.py:240–269).

**3. Frescor.** `FechamentoMensal.derivado_em` carimba a derivação inteira, `atualizado_em` o último toque e `previsto_em` somente o previsto (app/ponto/models.py:458–484). Os fatos relevantes incluem:

- Batida, sincronização, aprovação e retratação (app/ponto/models.py:28,72–84).
- Ausência, justificativa e decisão de HE (app/ponto/models.py:169–185,825–829,1368–1387).
- Disputa e validação (app/chamados/models.py:3051–3052,4854).
- Vínculo, escala, folga e célula (app/colaboradores/models.py:568–584; app/escala/models.py:1705–1756,1860–1903).

Já existe `projecoes_vencidas_qs`, que responde pelo carimbo `derivado_em` nulo. A prova cronológica do último fato exige investigação adicional, inclusive porque uma invalidação pode atualizar `atualizado_em` (app/ponto/services/fechamento.py:2069,2083–2114).

**4. Dono.** O juiz recebe insumos de um **dia-colaborador divergente**. O comando aceita competência aberta, porém compara minutos diários do espelho com o oráculo de batidas. A divergência mensal de rubricas precisa primeiro ser localizada por dia (app/ponto/management/commands/e6_oraculo.py:54–56,294–348,349–390).

**5. Terceira resposta possível.** INDETERMINADO. Um carimbo nulo pode significar projeção nunca derivada, invalidada ou restaurada. Também pode haver mudança de regra ou vencimento de prazo sem nova batida (app/ponto/services/fechamento.py:2094–2096; app/escala/models.py:2015–2017). Quantos dos oito estão nessa situação: [nao verificado].

**6. Volta ao chat.** Corrigir a classificação obrigatoriamente binária e a atribuição mensal de dono. A L-099 permanece aplicável aos dias com divergência demonstrada. O antecedente FOLHA-ESTRATIFICA também é pertinente (app/docs/LEIS.md:124; app/docs/CORTES.md:783; .claude/skills/estrutural/SKILL.md:14; CLAUDE.md:29–32).

## 22/12 11:41 · sessao 39df3dbee04e · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: LACO para fechar a validade da prova reutilizada | onde: bin/tests/test_censo_antes_da_vaga.sh:167

## 1. Chave da prova por entrada

**B1 — BLOQUEIA. A chave permite dispensar mutantes cuja execução teria falhado.**

A chave compara 17 arquivos:

- 11 arquivos de `bin/`, incluindo os imports tardios.
- Cinco arquivos de `app/core/`.
- O próprio selo.

Compara os bytes com os blobs do commit certificado, exige arquivos regulares e procura módulos concorrentes em cinco diretórios. `bin/tests/test_censo_antes_da_vaga.sh:133-219`

**Contraprova pela permissão.** Retirar a permissão de escrita de `hook_stop_fila1.py`, preservando leitura e conteúdo, satisfaz a comparação. Entretanto, o executor copia os arquivos preservando permissões e a mão precisa abrir o arquivo para escrita ao aplicar o mutante `faixa-some`. A dispensa pula justamente essa operação. Para um usuário comum, a execução integral pode cair enquanto a prova permanece elegível. Contraprova estática, execução [nao verificado]. `bin/tests/test_censo_antes_da_vaga.sh:204-219`, `:1125-1155`, `:3041-3066`, `:3152`

Também ficam fora da comparação as versões das ferramentas, a biblioteca padrão instalada, o `PATH` e as demais variáveis de ambiente além das quatro expressamente verificadas. O selo efetivamente executa Python, Git e ferramentas do sistema. `bin/tests/test_censo_antes_da_vaga.sh:145-150`, `:167-219`, `:1322`, `:1394-1398`

A busca ampla por `confere.rc` continua sendo executada, assim como as famílias de origem e controle. Existe proteção contra mudanças nessa entrada indireta. `bin/tests/test_censo_antes_da_vaga.sh:115-120`, `:945-946`, `:2276-2280`, `:3029-3052`

**Produtor e consumidor do defeito:** `entradas_iguais()` autoriza o SHA e `_mutante()` o consome antes de tentar a mutação. `bin/tests/test_censo_antes_da_vaga.sh:336-347`, `:3055-3065`

## 2. Origem e autoridade da prova

| Recibo | Produtor identificado |
|---|---|
| Resumo integral do censo | `bin/tests/test_censo_antes_da_vaga.sh:396-399` |
| Fecho verde da bateria | `bin/suite_impacto_host.sh:83-84` |
| Certificação Django | `bin/pista_certifica.sh:113-115` |
| Publicação da colheita no RELATO | `bin/colher_rc.py:155-167` |
| `r.rc` dos lançadores de host, inteira e pouso | [nao verificado] | [nao verificado]

O pai consulta os recibos, decide o SHA, publica-o na fila temporária e os quatro lotes o recebem. `bin/tests/test_censo_antes_da_vaga.sh:930-954`

**B2 — BLOQUEIA. O leitor aceita recibos editados ou desvinculados da execução que os produziu.**

Há três defeitos na validação:

- `rc_verde()` verifica somente o primeiro token. O SHA eventualmente presente no `r.rc` de host ou inteira fica sem conferência contra o SHA do log. `bin/tests/test_censo_antes_da_vaga.sh:222-249`
- `recibos()` aceita qualquer `.log` ou `.out` das etapas com prefixos `host`, `inteira` ou `pouso`. O certificado pode reunir as duas provas de etapas diferentes sem estabelecer o vínculo com a execução colhida. `bin/tests/test_censo_antes_da_vaga.sh:238-249`, `:323-333`
- A expressão que reconhece `CERTIFICA` aceita quaisquer três contagens decimais. O produtor verdadeiro exige a relação entre encontrados, podados e executados. `bin/tests/test_censo_antes_da_vaga.sh:327-331`, `bin/pista_certifica.sh:106-115`

**Contraprova já presente no instrumento:** a fixture escreve diretamente os recibos verdes, sem executar a bateria ou o certificador, e espera obter a dispensa. Isso demonstra que a coerência textual basta para o leitor. A edição efetiva de recibos reais está [nao verificado]. `bin/tests/test_censo_antes_da_vaga.sh:488-505`, `:507-562`, `:748`

Há ainda uma segunda interpretação da colheita. O produtor existente confere caminho, mtime e marca pelo juiz de colheita. O porteiro introduz sua própria expressão regular e ignora o mtime da marca. `bin/colher_rc.py:94-113`, `bin/rc_sem_colher.py:162`, `:190-198`, `bin/tests/test_censo_antes_da_vaga.sh:285-311`

As demais recusas funcionam assim:

| Situação | Resultado pela leitura |
|---|---|
| Prova antiga com entradas iguais | Aceita, conforme o aval. `:315-344` |
| Primeiro token do recibo vermelho | Recusa. `:222-226` |
| Ausência de uma das duas provas | Recusa. `:323-334` |
| Commit de pouso fora da main | Recusa. `:315-319` | [nao verificado]
| Árvores certificada e pousada divergentes fora de `app/docs` | Recusa. `:230-235`, `:261-263` |
| Erro de leitura ou Git | Volta integral. `:336-347`, `:948-954` |

Referências da tabela em `bin/tests/test_censo_antes_da_vaga.sh`.

**F1 — FILA.** Um commit histórico podado pode interromper a busca de um certificado aproveitável. O formato estrito do recibo de pouso também pode perder certificados legítimos. Ambos provocam execução integral. O formato concreto de `pouso_dl` mencionado em x₂ está [nao verificado]. `bin/tests/test_censo_antes_da_vaga.sh:295-347`, `x_2_laudo_p4.md:7`

## 3. Primeira volta e testemunhas RED

Os 168 executados e zero por prova de x₅ são compatíveis com a primeira volta. O porteiro exige que a versão do selo já esteja no histórico da main. A causa exata da ausência de dispensa em x₅ está [nao verificado]. `bin/tests/test_censo_antes_da_vaga.sh:280-284`, `x_5_volta_p2.txt:8`

Existe testemunha pela cadeia real de guarda, pai, lotes, `_vez`, `_mutante` e julgamento, com corpos leves de família e mão:

- Com `--volta-intermediaria`, exige 16 passagens e 168 dispensados.
- Sem argumento, exige 168 mutações e zero dispensados. `bin/tests/test_censo_antes_da_vaga.sh:865-902`

**F2 — FILA.** A cadeia completa ainda merece o RED intermediário com um byte alterado e, separadamente, comparação indisponível. Essas recusas são testadas diretamente em `decidir()`, enquanto a testemunha da cadeia integral usa ausência do argumento de ocasião. O encadeamento está implementado. `bin/tests/test_censo_antes_da_vaga.sh:728-755`, `:889-902`, `:948-954`

## 4. Contrato dos chamadores e cura do LAÇO

A regressão B2 de x₃ está fechada. O resumo fica retido até o último selo verde. Um selo posterior vermelho conserva o diagnóstico inicial que `_roda_host()` classifica como rc 1. `bin/suite_impacto_host.sh:54-84`, `bin/volta_intermediaria.sh:18-28`

O teste pela porta real exige precisamente rc 1, diagnóstico vermelho no início e ausência do resumo verde. `bin/tests/test_suite_impacto.py:743-761`

| Chamador | Contrato |
|---|---|
| `suite_impacto.py` | Passa a ocasião positiva e propaga rc. `bin/suite_impacto.py:301-306` |
| `volta_intermediaria.sh` | Preserva classificação dos retornos e contagem de labels. `bin/volta_intermediaria.sh:18-33`, `:87-106` |
| Pre-opus e pouso | Chamam a bateria sem a ocasião de dispensa. `bin/volta_intermediaria.sh:75-85`, `bin/suite.sh:266-269` |
| Régua | Executa cada selo sem argumento. `bin/regua.sh:138-145` |
| Pre-push | Mantém seus próprios portões e suite do commit. `bin/pre-push.sh:13-40`, `:184-200` |

A saída verde ganha o resumo do censo previsto no aval. O fecho `SELOS HOST: N verde(s)` permanece. `bin/suite_impacto_host.sh:83-84`, `x_4_aval.txt:2`

## 5. Inventário e teto

| Medida | Resultado |
|---|---:|
| Selos verdes em x₅ | 143 |
| Mutantes históricos executados | 168 |
| Origens | 8 |
| Controles | 8 |
| Teto do censo | 420 s |

`x_5_volta_p2.txt:8-9`, `bin/tests/test_censo_antes_da_vaga.sh:34`, `bin/suite_impacto_host.sh:27-28`

A leitura da lista confirma 168 declarações históricas. Entraram adicionalmente 29 mutantes do porteiro, executados em toda bateria do censo. Esses têm julgamento próprio e ficam fora do contador dos 168. `bin/tests/test_censo_antes_da_vaga.sh:760-862`, `:912`, `:947`, `:3075-3382`

O x₅ comprova uma passagem integral verde dentro do teto aplicado pelo runner. Tempo individual do selo, carga comparável e economia efetiva após o pouso estão [nao verificado]. [nao verificado]

## 6. Classes de reprovação

| Classe | Juízo |
|---|---|
| Segundo juiz | **BLOQUEIA — B2.** Leitura paralela da colheita. `bin/colher_rc.py:94-113`, `bin/tests/test_censo_antes_da_vaga.sh:285-311` |
| Segundo escritor | A tomada por `mkdir` continua exclusiva por unidade. `bin/tests/test_censo_antes_da_vaga.sh:1025-1027` |
| Selo sem mordida | Os mutantes novos exigem falha da testemunha. `bin/tests/test_censo_antes_da_vaga.sh:709-719` |
| Ordem de trava | A prova lê recibos sem a proteção de consistência empregada pela colheita. Incluído em B2. `bin/colher_rc.py:155-167`, `bin/tests/test_censo_antes_da_vaga.sh:238-249` |
| Instrumento sem leitor | O resumo integral tem consumidor em `host_integral()`. `bin/tests/test_censo_antes_da_vaga.sh:252-267` |
| Rc novo sem leitor | Pai mantém rc 0/2 e lotes rc 3. `bin/tests/test_censo_antes_da_vaga.sh:954-974` |
| Fallback | Execução integral autorizada pelo aval quando falta prova. `x_4_aval.txt:3`, `bin/tests/test_censo_antes_da_vaga.sh:948-954` |

**Veredito:** x₅ demonstra a execução integral verde. Os dois bloqueios afetam precisamente a dispensa futura, cuja validade ainda precisa ser fechada. `x_5_volta_p2.txt:8-10`, `bin/tests/test_censo_antes_da_vaga.sh:336-347`

Laudo em leitura estática, sem alterações. Comparação independente dos objetos Git da base e do hash informado [nao verificado].

_6496 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
