# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 05:49** · publicado em **12/12/2026 05:51** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 05:49 · sessao 9899e4e0ac8f · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 1 | proximo: devolver ao chat a ambiguidade das 26 h no R1 antes da proxima volta | onde: x_verif_c24_r.md:16

# Conferência de CONFERE-RESPOSTAS-1112-0105 — ORACULO-E6-43-DEFEITOS

**Os dois achados da conferência anterior estão RESOLVIDOS.** Há uma ambiguidade de alcance no contrato conferido com o laudo c24. Os quatro bloqueios técnicos do verificador permanecem distintos da contagem de divergências do aval. `x_avais.txt:6–7` · `x_confere_noite_r.md:7,9` · `x_verif_c24_r.md:1,5–16`

## 1. DIVERGENCIA 1 — Alcance das 26 h no R1

**Texto do aval:** “colhe verif_c24 e segue a esteira normal”. O aval incorpora os quatro invariantes do COMBOIO-PELA-REGRA-1012-2130. `x_avais.txt:1,6`

**Texto do contrato e do corte:** o dossiê entrega o teto ao juiz `turnos_do_colab` / `parear_turnos`. O corte posterior PAR-PELO-TURNO-V6 determina que o teto previsto + 4 h deixa de cortar e que “26h segue cortando”. `x_logs_ORACULO-E6-43-DEFEITOS_dossie_c1_r.md:17` · `app/docs/PROMPTS.md:2852`

**Texto do laudo:** “O R1 usa `HI + 26 h` para recolher marcas da véspera e 26 h entre marcas selecionadas consecutivas.” Na escala 24x48, `18:45 / +21:00` cai no corte. Com as duas marcas da pausa, as mesmas pontas produzem **1.575 minutos brutos e 1.515 líquidos**. `x_verif_c24_r.md:16`

**Conferência:** o código da cópia declara `ENVELOPE_FECHO_SEGUNDOS = 26 * 3600` e compara a saída com a entrada do turno. O registro do juiz atribui o pertencimento da batida a `turnos_do_colab`. `app/ponto/turnos.py:390,1437–1453` · `app/core/juizes.py:215–216`

O corte V6 não explicita os dois critérios próprios do R1. O aval 0105 tampouco declara se a independência do instrumento os admite. A resposta específica para esses dois usos permanece [nao verificado]. É a decisão de alcance que ficaria com o construtor. `x_avais.txt:6` · `x_verif_c24_r.md:16` · `app/docs/PROMPTS.md:2852` · `x_leis_vivo.md:62,138`

## 2. Conferência dos itens do aval

| Item | Classificação e evidência |
|---|---|
| Hierarquia | **CONFERE.** O índice vivo reconhece que corte posterior pode mudar a lei ainda escrita na coluna original. A PISTA registra literalmente “mais novo vence”. `x_avais.txt:1` · `x_leis_vivo.md:24–25` · `app/docs/PISTA.md:9–12` |
| Substituição dos avais anteriores | **CONFERE.** A substituição integral alcança expressamente ORACULO-RETOMA-1012-2345. O despacho antigo e a exigência de pouso conjunto deixam de governar a retomada. `x_avais.txt:1,6` · `x_backlog_linha.txt:1` | [nao verificado]
| Colheita da c24 | **CONFERE.** O BACKLOG registra `verif_c24 bloqueia 4`, e o laudo identifica os quatro bloqueios. A colheita administrativa efetiva fica [nao verificado]. `x_avais.txt:6` · `x_backlog_linha.txt:1` · `x_verif_c24_r.md:1–11` |
| Classificação da obra | **CONFERE.** A GRADE registra literalmente `INSTRUMENTO`. A classificação em mão única permanece aplicável ao diff em `ponto/`. `x_avais.txt:6` · `app/docs/GRADE-MESTRA.md:303` · `CLAUDE.md:153–160` |
| Pouso próprio posterior | **CONFERE.** L-105 determina “produto pousa primeiro, instrumento em pouso proprio”. O corte e a PISTA confirmam a separação. `x_avais.txt:6` · `x_leis_vivo.md:133` · `app/docs/CORTES.md:389` · `app/docs/PISTA.md:33–38` |
| Independência do R1 | **CONFERE** quanto à finalidade. O mapa registrado separa o cálculo pelas batidas, cadastro e regra da comparação com o espelho. A L-114 atribui ao R1 o papel de termômetro. A fronteira das 26 h permanece na divergência 1. `app/docs/RELATO.md:24,1255` · `x_leis_vivo.md:156` · `x_verif_c24_r.md:16,28` |
| Série histórica | **CONFERE.** O corte DOIS-DO-TOPO exige comparação na mesma versão, recálculo da série na versão nova e preservação do número antigo carimbado. O aval 0105 não revoga essa decisão. `app/docs/PROMPTS.md:3609` · `x_brief_c23.md:24` · `x_avais.txt:1,6` |
| Fila e parada | **CONFERE.** A 7b estaciona somente a obra dependente da resposta de lei ou de `!`, mantendo a fila independente. `x_avais.txt:7` · `CLAUDE.md:168–184` · `x_leis_vivo.md:66,140` |

## 3. Quatro invariantes do 2130

O texto integral de COMBOIO-PELA-REGRA-1012-2130 fica [nao verificado]. O anexo `x_cortes_obra.txt` está vazio. A conferência abaixo alcança os quatro assuntos identificados no laudo c24, sem atribuir ao 2130 redação literal ausente. `x_avais.txt:1` · `x_verif_c24_r.md:17`

| Invariante | Conferência |
|---|---|
| Juiz único e célula soberana | **CONFERE** a preservação dessas autoridades pelo aval. L-020 determina “dia + marcos sao DADO com DNA congelado”. L-002 exige leitura da mesma autoridade. O registro nomeia `realizado_do_dia`, `turnos_do_colab` e `intervalos_do_turno`. A c24 ainda apresenta decisões próprias de atribuição e piso. `x_leis_vivo.md:60,71` · `app/core/juizes.py:202,216,224` · `x_verif_c24_r.md:7,9,17` |
| Defaults e abstenções | **CONFERE** a distinção entre cadastro insuficiente e zero decidido. A janela usa `janela_fechamento`, com o 21 localizado na fonte compartilhada. O laudo ainda aponta abstenção indevida em folga explícita e pausa única. `x_brief_c23.md:22` · `app/ponto/janelas.py:48–69` · `x_leis_vivo.md:77,125,131` · `x_verif_c24_r.md:11,17` |
| Guarda e escritor único | **CONFERE.** A L-007 exige “1 escritor canonico + tripwire”. O instrumento permanece fora do recorte de escrita do motor. A guarda da cópia contém somente 09/2026. `x_leis_vivo.md:65,158` · `x_brief_c23.md:25` · `app/ponto/services/fechamento.py:39–53,747–749` · `x_verif_c24_r.md:17` |
| Exceções | **CONFERE** o contrato de propagação. O laudo relata zero `except` acrescentado e propagação das falhas de TXT e espelho. Na cópia, o E6 antigo ainda captura ambas. A autópsia converte erro do previsto em `0.0`. `x_brief_c23.md:24` · `x_verif_c24_r.md:17` · `app/ponto/management/commands/e6_oraculo.py:307–319` · `app/ponto/management/commands/e6_piso_autopsia.py:112–115` |

## 4. Regra (d) e intervalo

### Dia sem julgamento — CONFERE

O aval determina preservação do colaborador no universo mensal e do TXT, com “nao sei” e bloqueio pela porta do export com lista. `x_avais.txt:2–3`

A L-103 trata especificamente do dia **julgado sem turno pareado**, para o qual exige zero declarado no fechamento. A L-102 determina palavra sem número na apresentação do dia com ata e sem par. O código grava explicitamente `0 if _real.sem_turno else _real.minutos`. São hipóteses distintas da ausência de julgamento descrita pelo aval. `x_leis_vivo.md:130–131` · `app/escala/utils.py:2210–2216`

**Estado da cópia:** o caminho atual ainda registra `sem_celula` para situações sem decisão, classifica a retenção como `fora/furo_espelho` e exclui quem não integra `entra_set`. A porta também percorre os classificados como `entra`. A implementação integral da regra (d) permanece [nao verificado]. `app/folha/export.py:819–833,1084–1089,1425–1434,1439–1445` · `app/folha/porta_export.py:530–536`

No E6 da cópia, `--so-txt` também filtra pelo resultado de `classificar_export`. O alcance efetivo da regra (d) na candidata c24 fica [nao verificado]. `app/ponto/management/commands/e6_oraculo.py:281–282,303–313`

### Furo exclusivamente de intervalo — CONFERE

A L-033 diz literalmente “dia com entrada E saida batidas e so a batida de intervalo faltando e PAGAVEL”. A implementação consulta `periodos_do_dia`, exige ausência de outros impedimentos e isenta a hipótese de `FURO_PARCIAL` exclusivamente da pausa. `x_avais.txt:2` · `x_leis_vivo.md:83,197` · `app/folha/export.py:1274–1281,1297–1299,1368–1375`

### Cadastro, flag e par curto — CONFERE

- **Batida a menor.** A L-031 complemento estabelece “SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia”. A referência `LEIS.md:80` corresponde ao índice vivo. O motor da cópia ainda usa `max` e zera o suprimido dentro da tolerância. `x_avais.txt:2` · `x_leis_vivo.md:80` · `app/ponto/motor_calculo_v2.py:2077–2084,3080–3092`
- **Não batido.** A linha 195 registra a dívida `PELA-METADE`. O adiamento literal da leitura da flag está na linha 79. A L-032 estabelece que “o intervalo CADASTRADO sempre sai da jornada”. `x_avais.txt:2` · `x_leis_vivo.md:79,82,195` · `app/ponto/motor_calculo_v2.py:925–930`
- **SDF.** A linha 81 existe e exige reconhecimento por cadastro, vedando a decisão do motor pelo nome textual. `x_avais.txt:2` · `x_leis_vivo.md:81`
- **Pausa S01:00/E01:02.** O caso existe no selo BUG100, com indenização esperada de 60 minutos. O juiz mantém a geometria da pausa e aplica o piso de 15 minutos ao descanso reconhecido. `x_avais.txt:2` · `app/ponto/tests/test_bug100_intra_da_autoridade.py:81–98` · `app/ponto/turnos.py:482–485,503–529`
- **Par de trabalho curto.** O316 determina “par de 0 ou 1 min e marco sobrando, nao par”. A fonte de duração possui 60 segundos e `_par_degenerado` usa `<=`. O primeiro bloqueio da c24 pertence a essa hipótese. `app/docs/PROMPTS.md:1259` · `app/ponto/turnos.py:124–138` · `app/ponto/management/commands/detectar_par_relampago.py:13` · `x_verif_c24_r.md:5`

## 5. DINHEIRO, ESPELHO-ONLINE e Pronto

**CONFERE — Guarda.** A linha viva 158 distingue competência guardada da exportada fora da guarda. O corte posterior ESPELHO-ONLINE registra literalmente “Medir impacto ANTES do pouso nao e portao” e lista no ato ao DP, sem TXT de reposição. A guarda continua separada. A flag `--motivo-exportada` existe no comando de recálculo. `x_avais.txt:5` · `x_leis_vivo.md:158` · `app/docs/CORTES.md:663` · `app/ponto/management/commands/recalcular_fechamento.py:87–88,127–132` · `app/ponto/services/fechamento.py:39–53`

**CONFERE — “Pronto em cada uma”.** A sequência verificador sem bloqueio → DIFF sombra da competência 11 por empresa 2, 3 e 4 → opus final é compatível com a esteira de mão única. A L-114 conserva a bateria como certificado, o DIFF como impacto e o R1 como termômetro. A suíte verde continua obrigatória antes do pouso. `x_avais.txt:7` · `x_leis_vivo.md:138,156` · `CLAUDE.md:153–160` · `app/core/placar_estrutural.py:47–58,75–79,126`

O contrato do instrumento exige tabela, CSV e `rc_sombra` da mesma rodada, limite de 2.400 segundos, conciliação com diferença zero e quatro RED pela lei. `app/docs/RELATO.md:707` · `x_logs_ORACULO-E6-43-DEFEITOS_dossie_c1_r.md:57–61`

**CONFERE — B3.** O aval não declara liberação automática do merge. A via de desenho respondido exige resposta válida no topo e aprovação posterior de outra árvore pelo opus final. A liberação efetiva fica [nao verificado]. `x_avais.txt:6–7` · `bin/disjuntor.py:21–24,1168–1185,1952–1963`

## 6. Cada achado da conferência anterior

| Achado anterior | Estado | Trecho decisivo do novo aval |
|---|---|---|
| 1. Retomada pela c22m já ultrapassada. `x_confere_noite_r.md:7` | **RESOLVIDO** | “colhe verif_c24 e segue a esteira normal”. `x_avais.txt:6` · `x_backlog_linha.txt:1` |
| 2. Pouso no mesmo pacote do produto. `x_confere_noite_r.md:9` | **RESOLVIDO** | “pouso proprio, fora do pacote do comboio e depois dele (L-105)”. `x_avais.txt:6` · `x_leis_vivo.md:133` | [nao verificado]

**Total anterior: 2 RESOLVIDOS, 0 SEGUE ABERTO.** `x_confere_noite_r.md:7,9` · `x_avais.txt:6`

Os demais itens anteriormente classificados como CONFERE foram confrontados com a c24. `x_confere_noite_r.md:15–18,22–26`

- **Item 1 da c8 — CONFERE.** A tupla de quatro marcos e as duas guardas `len(mi)>2` estão presentes. O laudo registra 780 minutos brutos com as guardas e zero pares fechados ao liberá-las. `app/ponto/turnos.py:1513–1523` · `app/ponto/motor_calculo_v2.py:515–522,975–984` · `x_verif_c24_r.md:15`
- **Item 4 da c8 — DIVERGENCIA 1 desta conferência.** O novo contraexemplo do R1 consta no laudo c24. `x_verif_c24_r.md:16`
- **Item 5 da c8 — CONFERE quanto ao desenho documentado.** A independência integral da candidata e o texto literal da decisão anterior sobre o desenho ficam [nao verificado]. `app/docs/RELATO.md:24,1255` · `x_brief_c23.md:25` · `x_verif_c24_r.md:28`
- **Item 6 da c8 — CONFERE quanto à exigência de testes pela regra.** O laudo identifica a asserção que deixa escapar `09:30 / 09:31`. A sequência histórica do `3 → 2` permanece [nao verificado]. `x_leis_vivo.md:99,138` · `x_verif_c24_r.md:27,30` [nao verificado]

## 7. Estado da próxima volta

O verificador c24 registra quatro bloqueios. `x_backlog_linha.txt:1` · `x_verif_c24_r.md:1`

| Nº | Bloqueio registrado |
|---|---|
| 1 | Par curto de 60 segundos fecha em 1 minuto e par de 1 segundo fecha em zero. `x_verif_c24_r.md:5` |
| 2 | Atribuição por posição civil produz 360 minutos para `05:00 / 11:00` sem alcance dos marcos. `x_verif_c24_r.md:7` |
| 3 | Piso calculado localmente e motivo ausente do CSV e dos contadores. `x_verif_c24_r.md:9` |
| 4 | Abstenção em pausa única de 40 minutos e em folga intermitente explicitamente declarada. `x_verif_c24_r.md:11` |

**Limites da conferência.** A cópia apresenta o E6 anterior, com `minutos_do_oraculo(ts)` e capturas das exceções. Os resultados específicos da c24 são os declarados no laudo anexo. O vínculo Git independente da cópia com `effbd15e44a89011d33a5620407b7ad195525e00`, a árvore integral da c24, a incidência em produção e o DIFF sombra da competência 11 ficam [nao verificado]. `app/ponto/management/commands/e6_oraculo.py:152–153,307–319` · `x_verif_c24_r.md:32`

## 12/12 05:45 · sessao faf117555dc2 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 3 | proximo: levar as divergencias ao chat antes da proxima volta do construtor | onde: x_avais.txt:1

# Conferência do aval CONFERE-RESPOSTAS-1112-0105

Base: os anexos fornecidos e o código da cópia. Identidade Git independente, conteúdo não mostrado e resultados de produção ficam [nao verificado]. `x_confere_noite_r.md` registra dois achados anteriores; o aval atual substitui o aval anterior, mas isso, por si só, não resolve as divergências de andamento. `x_avais.txt:1` · `x_confere_noite_r.md:1–6`

## Itens do aval

| Item | Classificação e conferência |
|---|---|
| **Hierarquia: LEIS vivo > dossiê/BACKLOG; corte mais novo > mais velho** | **CONFERE** como declaração de hierarquia; a instrução aparece literalmente no aval. A lei citada, L-031 complemento, existe no índice fornecido e define devido pelo cadastro, suprimido sem tolerância, indenização do suprimido e flag limitada ao intervalo não batido. `x_avais.txt:1` · `x_leis_vivo.md: L-031 (complemento)` |
| **Intervalo batido a menor — L-031 complemento** | **CONFERE** quanto ao texto da lei: devido cadastrado, diferença sem tolerância e indenização do suprimido. O aval também diz que o dossiê que prevê zero para 5 minutos cede à lei. **[nao verificado]** se o dossiê citado contém essa previsão e se o código atual implementa a regra; os trechos de código da obra não foram fornecidos integralmente. `x_avais.txt:1` · `x_leis_vivo.md: L-031 (complemento)` |
| **Intervalo não batido — flag adiada; pré-assinalado pela L-032** | **CONFERE** que o índice identifica a leitura da flag como adiada até cadastro com trilha e que a L-032 manda descontar o intervalo cadastrado. **[nao verificado]** se a referência `LEIS.md:195` contém o texto alegado e se o código já aplica essa regra. `x_avais.txt:1` · `x_leis_vivo.md: L-031; L-032` |
| **Pergunta da batida faltante não muda** | **[nao verificado]**: o conteúdo de L-033 e do corte do miolo não está reproduzido integralmente nos anexos fornecidos para conferir essa afirmação. `x_avais.txt:1` |
| **SDF — L-031 SDF** | **CONFERE** quanto ao índice: a L-031 (SDF) define zero de intrajornada indenizada e reconhecimento por cadastro. **[nao verificado]** se `LEIS.md:81` é a localização literal e se o motor já se limita ao cadastro, pois o índice fornecido declara que o cadastro SDF ainda está em leitura. `x_avais.txt:1` · `x_leis_vivo.md: L-031 (SDF)` |
| **Mão única: dia sem julgamento permanece no mensal/TXT; furo só de intervalo é pagável** | **CONFERE** quanto ao texto fornecido para a L-033: dia com entrada e saída batidas e apenas intervalo ausente é pagável e a pergunta não bloqueia. **DIVERGENCIA 1:** o índice vivo ainda descreve a retenção como pendente de selo ponta a ponta; a afirmação operacional do aval de que a porta de export barra com a lista e não barra furo só de intervalo não é validada pelo código fornecido. `x_avais.txt:1` · `x_leis_vivo.md: L-033` · `x_brief_c23.md: leitores` |
| **Par: tudo de intervalo volta à base** | **DIVERGENCIA 2:** o aval manda devolver “tudo de intervalo” à base, mas a L-031 complemento fixa indenização do suprimido sem tolerância e a L-032 manda descontar o intervalo cadastrado. A instrução ampla do aval não delimita quais casos de intervalo ficam fora nem como preserva essas regras. `x_avais.txt:1` · `x_leis_vivo.md: L-031 (complemento); L-032` |
| **Tolerância 01–07** | **CONFERE** que o aval cita L-031 complemento para a regra do não batido e corte 529 para DIFF sem lei. **[nao verificado]** se existem literalmente as referências `LEIS.md:195`, `L-031 PELA-METADE` e corte 529, e se os itens 03–06 correspondem ao código: os trechos de implementação dessas flags não foram incluídos. `x_avais.txt:1` · `x_leis_vivo.md: L-031` |
| **Folha: competência não exportada; exportada fora da guarda segue caminho genérico** | **CONFERE** quanto à hierarquia declarada: o índice inclui a regra “L-113 x DINHEIRO 2”, segundo a qual DINHEIRO 2 vale só para competências na `GUARDA_COMPETENCIA`, e fora dela há caminho genérico, TXT novo, versão anterior guardada e DIFF antes do ato de frota. **[nao verificado]** se a guarda contém apenas 09/2026 na cópia atual e se flags, comando e apply correspondem ao código. `x_avais.txt:1` · `x_leis_vivo.md: L-113 x DINHEIRO 2` · `x_confere_noite_r.md: DIFF, autoridades e portões` |
| **Oráculo como instrumento, pouso próprio, fora do pacote e depois do comboio** | **CONFERE** quanto à separação do pacote: L-105 diz que instrumento não entra no mesmo pacote de pouso que produto e tem pouso próprio. A ordem “depois do comboio” é compatível se entendida como dependência de sequência. O próprio aval explicita que o pouso é próprio e posterior ao comboio. `x_avais.txt:1` · `x_leis_vivo.md: L-105` | [nao verificado]
| **“Pronto em cada uma”: verificador sem bloqueio → DIFF sombra comp. 11 → opus final** | **DIVERGENCIA 3:** o aval declara verificador sem bloqueio como etapa de prontidão, mas o verificador c24 fornecido bloqueia quatro itens, incluindo atribuição do dia, abstenção e piso; portanto a cadeia declarada não está pronta para avançar ao DIFF. O BACKLOG também registra `verif_c24 bloqueia 4`. `x_avais.txt:1` · `x_verif_c24_r.md:1–17` · `x_backlog_linha.txt:1` |

## Achados da conferência anterior

1. **Etapa de retomada já passou — SEGUE ABERTO.** O aval atual manda conferir antes da próxima volta e lista o verificador sem bloqueio como primeiro passo de “Pronto”. O resultado c24 fornecido bloqueia quatro itens. O texto atual de `PROXIMO.md`, topo vivo do RELATO e resultado de produção ficam [nao verificado]. `x_confere_noite_r.md:5` · `x_avais.txt:1` · `x_verif_c24_r.md:1` [nao verificado]

2. **Pouso no mesmo pacote — RESOLVIDO pelo aval.** O aval atual chama a ORACULO de instrumento, diz que tem pouso próprio, fora do pacote do comboio e depois dele. Isso satisfaz L-105, que separa o pouso de instrumento do pouso de produto. `x_confere_noite_r.md:7` · `x_avais.txt:1` · `x_leis_vivo.md: L-105` [nao verificado]

## Autoridades e portões comuns

**CONFERE** que a L-020 protege a célula soberana e a L-007 exige escritor canônico; o aval não autoriza alterar essas autoridades. **[nao verificado]** se o juiz único da pergunta mencionada na conferência anterior e a composição efetiva da `GUARDA_COMPETENCIA` permanecem como descritos, pois os arquivos de código citados não foram incluídos por inteiro. `x_confere_noite_r.md:13` · `x_leis_vivo.md: L-007; L-020; L-113 x DINHEIRO 2`

**Resultado:** 3 divergências; 1 achado anterior segue aberto. A árvore permanece em leitura; não gravei `r.md`.

## 12/12 05:44 · sessao bf282da6267e · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 1 | proximo: devolver a divergencia ao chat; manter ORACULO parado antes da proxima volta | onde: app/docs/CORTES.md:529

**DIVERGÊNCIA 1 — A referência ao corte 529 não sustenta a regra atribuída a ele.** O aval diz que, no DIFF sombra, “diferença explicada por lei escrita segue com a lista” e diferença sem lei causa PAREI, citando o corte 529. O corte efetivamente localizado diz: “diferença > 0 = PAREI com número”, após DIFF sombra da competência 11, sem essa distinção. O aval é posterior e declara que corte mais novo vence o mais velho; essa hierarquia explica a prevalência que ele pretende dar à nova instrução, mas não faz o corte 529 dizer o que lhe é atribuído. `x_avais.txt:1` · `app/docs/CORTES.md:529`

**CONFERE — Hierarquia e intervalo.** O próprio aval declara a hierarquia solicitada. A L-031 complemento fornecida determina devido pelo cadastro, suprimido sem tolerância e indenização da pausa batida a menor independentemente da flag; portanto, o trecho mais restritivo do dossiê cede à lei na extensão indicada pelo aval. A L-031 também registra que a leitura da flag foi adiada, e a L-032 determina a pré-assinalação do cadastrado. A L-031 SDF exige cadastro com leitor para o motor; o aval separa disso a lista de homologação. `x_avais.txt:1` · `x_leis_vivo.md:79` · `x_leis_vivo.md:80` · `x_leis_vivo.md:81` · `x_logs_ORACULO-E6-43-DEFEITOS_dossie_c1_r.md:1`

**CONFERE — Regra (d), no ponto expressamente coberto pela L-033.** Entrada e saída batidas com furo somente de intervalo são pagáveis, sem bloquear, e a pergunta permanece aberta. A regra geral do aval para dia sem julgamento está expressa no próprio aval; sua implementação e interação com todos os demais portões permanecem [nao verificado]. A L-103 trata especificamente do zero declarado pelo juiz de fechamento em dia sem turno pareado; o material não demonstra que esse estado seja idêntico ao “dia sem julgamento” da regra (d). `x_avais.txt:1` · `x_leis_vivo.md:83` · `x_leis_vivo.md:131` · [nao verificado]

**CONFERE — Par curto, no exemplo dado.** O corte O316 trata par de zero ou um minuto como sobra; a fonte do pareador registra que par de 120 segundos continua formando turno. Isso é compatível com preservar o caso `01:00–01:02`; a consequência numérica integral no motor candidato permanece [nao verificado]. `x_avais.txt:1` · `app/docs/PROMPTS.md:1259` · `app/ponto/turnos.py:121` · [nao verificado]

**CONFERE — Guarda e ESPELHO-ONLINE.** A cópia declara apenas `09/2026` em `GUARDA_COMPETENCIA`. O corte ESPELHO-ONLINE diz que impacto prévio não é portão, que a lista do que mudou vai ao DP no ato e que não há TXT de reposição. A opção `--motivo-exportada` existe no comando genérico e é repassada ao serviço quando preenchida; isso não comprova, por si só, que o comando gere automaticamente a lista ao DP. `app/ponto/services/fechamento.py:39` · `app/docs/CORTES.md:663` · `app/ponto/management/commands/recalcular_fechamento.py:87` · `app/ponto/management/commands/recalcular_fechamento.py:127` · [nao verificado]

**CONFERE — ORÁCULO e “Pronto em cada uma”, quanto ao texto disponível.** O aval manda colher `verif_c24`, seguir a esteira, fazer DIFF sombra da competência 11 por empresa e depois opus final; o verificador fornecido registra quatro bloqueios, portanto a condição “verificador sem bloqueio” ainda não está demonstrada. O pouso próprio depois do produto confere com a L-105. A bateria certifica pela regra e o DIFF mede impacto, conforme L-114; o aval não apresenta o DIFF como certificado. `x_avais.txt:1` · `x_verif_c24_r.md:1` · `x_leis_vivo.md:133` · `x_leis_vivo.md:156` [nao verificado]

**Achados da conferência anterior:**

1. **RESOLVIDO pelo aval — etapa de retomada.** A divergência era mandar lançar `verif_c22m` quando a fila já havia chegado à c24. O novo texto manda expressamente: “colhe verif_c24”. O resultado fornecido é “bloqueia 4”; a correção desses bloqueios permanece [nao verificado]. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_verif_c24_r.md:1`
2. **RESOLVIDO pelo aval — pacote de pouso.** A ambiguidade anterior entre mesmo pacote e dependência de ordem foi respondida por “pouso próprio, fora do pacote do comboio e depois dele”, em acordo com a L-105. `x_confere_noite_r.md:1` · `x_avais.txt:1` · `x_leis_vivo.md:133` [nao verificado]

**Limites da conferência.** Os quatro invariantes completos do `COMBOIO-PELA-REGRA-1012-2130`, o corte do miolo, o conteúdo da c36 e a c27 não foram fornecidos integralmente: sua conferência item a item fica [nao verificado]. O leitor existente `intervalo_cadastrado` considera pausas do dia e overrides, mas soma múltiplas pausas; a existência de um julgamento independente para cada pausa no candidato fica [nao verificado]. `x_avais.txt:1` · `x_cortes_obra.txt:1` · `app/ponto/juiz_batida.py:136` · `app/ponto/juiz_batida.py:153` · [nao verificado]

A cópia disponível não apresentou metadados Git no diretório de trabalho, e os arquivos `oraculo_r1.py` e `oraculo_r1_dados.py` da candidata descrita no laudo não estavam nela. Assim, o vínculo independente com o hash solicitado, as funções da c24 e a verificação do delta dessa candidata ficam [nao verificado]; os resultados da c24 acima são os declarados no anexo. Nenhum arquivo foi criado, editado ou apagado. `x_verif_c24_r.md:1` · [nao verificado]

## 12/12 05:43 · sessao 76a7eea27b7e · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 5 | proximo: devolver ao chat antes da proxima volta da obra | onde: x_avais.txt:1

Os **dois achados da conferência anterior foram resolvidos no texto do aval**. A `verif_c24` anexada registra **quatro bloqueios próprios da candidata**. O “Pronto” exige verificador sem bloqueio antes do DIFF em sombra. `x_confere_noite_r.md:7,9` · `x_avais.txt:6,7` · `x_verif_c24_r.md:1`

## Divergências

| Nº | Texto do aval | Contrato ou código confrontado |
|---|---|---|
| **1 — Invariantes do 2130** | “vale com os 4 invariantes do COMBOIO-PELA-REGRA-1012-2130”. `x_avais.txt:1` | O laudo remete ao “COMBOIO b” para abstenção, enumera guardas de juízes, defaults, competência e exceções, e registra dois usos de 26 h no R1 cujo aval específico ficou **[nao verificado]**. O literal dos quatro invariantes também fica **[nao verificado]**. Sem ele, o construtor teria de inferir quais condições sobreviveram e se o teto operacional do pareador autoriza os dois critérios próprios do R1. O corte disponível autoriza `_teto_s_da_jornada(marcos do dia, 26 h)` em `turnos.py`. `x_verif_c24_r.md:16,17,23` · `app/docs/PROMPTS.md:1484,2852` |
| **2 — Leitor do devido por pausa** | “devido = o cadastrado do dia pelo leitor existente (overrides inclusive)” e “cada pausa cadastrada e julgada sozinha”. `x_avais.txt:2` | A L-031 complemento diz “O DEVIDO e o do CADASTRO” e “SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia”. O leitor `intervalo_cadastrado` consulta as pausas do dia, mas **soma** as durações quando há mais de uma. Quando há uma só, o caminho segue para `hora_inicio_intervalo`/`hora_fim_intervalo` ou para a duração declarada, sem usar o par retornado na consulta. O aval deixa indeterminado qual saída existente é o insumo por pausa, inclusive para um override único. `x_leis_vivo.md:80` · `app/ponto/juiz_batida.py:136,147,159,162,169,177` |
| **3 — Regra (d), universo e porta** | “dia sem julgamento nunca tira o colab do mensal nem do TXT; vira ‘nao sei’ e a porta do export barra com a lista”. PAR remete à mesma regra para o universo do TXT. `x_avais.txt:2,3` | O código marca `furo_espelho` como `status='fora'`, monta o TXT com `status='entra'` e usa esse mesmo status para filtrar o E6 em `--so-txt`. O aval deixa duas decisões ao construtor: se “TXT” significa o universo antes da emissão ou as linhas emitidas, e se “sem julgamento” é ausência de veredito da célula ou abstenção do R1. Uma trava geral também alcançaria o desligado, embora o corte determine que ele “NAO retem a folha em NENHUM dia da competencia”. Para o caso específico sem turno pareado no fechamento, a L-103 manda zero declarado. `app/folha/export.py:819,832,1084,1302,1322,1421` · `app/ponto/management/commands/e6_oraculo.py:307` · `app/docs/CORTES.md:525` · `x_leis_vivo.md:129` |
| **4 — TOLERÂNCIA 05, ausência de quê** | “ausencia = ‘nao sei’, nunca 0”. `x_avais.txt:4` | Para **valor ausente no cadastro de tolerância**, o corte escrito manda “Sindicato sem valor = lei (5/10), nunca zero nem 10/20”. Para **insumo insuficiente para julgar o dia**, a c24 documenta abstenção por falta de bordas. Para **folga explícita**, o mesmo laudo registra que a c24 devolveu `None` indevidamente. O item 05 deixa em aberto qual dessas condições aciona “não sei”. `app/docs/PROMPTS.md:3635` · `x_verif_c24_r.md:7,11` |
| **5 — TOLERÂNCIA 07, condição do PAREI** | “diferenca explicada por lei escrita segue com a lista, diferenca sem lei = PAREI (corte 529)”. `x_avais.txt:4` | O corte citado existe e diz **“diferenca > 0 = PAREI com numero”**. Ele também exige descrever o corpo atual no RELATO e medir o DIFF em sombra na comp. 11. A exceção para diferença explicada consta do aval novo, enquanto a linha invocada como fundamento manda parar com qualquer diferença positiva. O texto deixa ao construtor decidir se 07 pretende substituir essa condição do corte. `app/docs/CORTES.md:529` |

## Itens que conferem

| Item | Conferência |
|---|---|
| **Hierarquia e escopo** | **CONFERE.** A referência é a regra escrita aplicada ao cadastro e às batidas, pela L-110. A L-004 exige escopo literal. Para a etapa da ORÁCULO, a linha viva anexada já traz c22m e c23 superadas e aponta para c24. A substituição dos três avais está expressa no novo aval. O inteiro teor dos dois avais de outras obras fica **[nao verificado]**. `x_avais.txt:1,6` · `x_backlog_linha.txt:1` · `app/docs/LEIS.md:62,136` |
| **INTERVALO (a), fórmula e precedência** | **CONFERE.** A L-031 complemento fixa devido cadastrado, suprimido por diferença e ausência de tolerância, qualquer que seja a flag. A célula da lei identifica `max(cadastro, piso)` e a tolerância de 10 min como alvos da cura, ambos visíveis na cópia. O dossiê cede à lei quanto ao zero por tolerância. A divergência 2 é sobre a interface para aplicar a fórmula por pausa. `x_avais.txt:2` · `x_leis_vivo.md:80` · `app/ponto/motor_calculo_v2.py:2084,3084` |
| **INTERVALO (b) e TOLERÂNCIA 01** | **CONFERE.** `LEIS.md:195` no anexo vivo registra a dívida da flag. A suspensão literal aparece na linha 79, na L-031: “leitura da flag adiada ate virar cadastro com trilha”. O complemento circunscreve a flag ao não batido quando aplicável. A L-032 manda descontar o cadastrado, a L-033 preserva a pergunta, e o motor declara que a flag fica fora do cálculo. A referência precisa ao “corte do miolo” fica **[nao verificado]**. `x_avais.txt:2,4` · `x_leis_vivo.md:79,80,82,83,195` · `app/ponto/motor_calculo_v2.py:925` · `app/ponto/juiz_batida.py:430` |
| **INTERVALO (c), SDF** | **CONFERE.** A L-031 SDF existe na linha 81 do vivo: “reconhecido por CADASTRO da escala com nome e leitor, nunca por nome de texto; sem esse cadastro a regra nao entra”. O aval reserva o nome à lista de homologação e o cadastro ao motor. A composição da lista da comp. 11 fica **[nao verificado]**. `x_avais.txt:2` · `x_leis_vivo.md:81` |
| **INTERVALO (d), exceção L-033 e piso do par curto** | **CONFERE.** A L-033 diz que E/S batidas com furo só de intervalo é pagável e a pergunta segue aberta. A porta consulta `periodos_do_dia` pela isenção e exige `FURO_PARCIAL` como protesto único. O piso de par curto é **60 s** na fonte, inclusive para a rejeição no limite. `01:00` a `01:02` distam 120 s. O limiar de 60 s, sozinho, deixa a atribuição concreta dessas marcas **[nao verificado]**. `x_avais.txt:2` · `x_leis_vivo.md:83` · `app/folha/export.py:1284,1296,1299` · `app/docs/PROMPTS.md:1259` · `app/ponto/turnos.py:124,137` · `app/ponto/management/commands/detectar_par_relampago.py:13` |
| **PAR e TOLERÂNCIA 03/04/06, autoridades** | **CONFERE.** A L-085 dá a jornada ao dia do início, inclusive para DSR, e a L-088 mantém furo em aberto. O registro aponta `turnos_do_colab` para pertencimento e `intervalos_do_turno` para pausa. O corte QUATRO manda ler o C9 do juiz, e `MotorBase.calcular_mes` existe na cópia. A célula soberana e a porta `lavrar_veredito` continuam sendo as referências para dia e veredito. Os três deltas da c36, a volta byte a byte e o escritor efetivo de C9 na candidata ficam **[nao verificado]**. `x_avais.txt:3,4` · `app/docs/LEIS.md:65,71,117,120` · `app/docs/PROMPTS.md:3658` · `app/core/juizes.py:215,216,224` · `app/ponto/motor_calculo_v2.py:2518` · `app/ponto/portas/celula.py:1203` |
| **FOLHA, guarda e exportada** | **CONFERE.** A linha 158 do vivo e o mapa da cópia identificam apenas **09/2026** na guarda. Para exportada fora dela, o ESPELHO-ONLINE, posterior à redação de novembro, manda lista no ato, sem TXT de reposição e sem DIFF antecipado como portão. É a precedência que o aval aplica. `--motivo-exportada` existe em `recalcular_fechamento` e chega ao serviço como texto de trilha. O serviço tem chamada para publicar movimento ao DP. Resultado da c27, escopo por empresa e execução em produção ficam **[nao verificado]**. `x_avais.txt:5` · `x_leis_vivo.md:158` · `app/docs/CORTES.md:663` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25,29,31` · `app/ponto/management/commands/recalcular_fechamento.py:87,127,132` · `app/ponto/services/fechamento.py:39,747,1521` |
| **ORÁCULO, contrato do instrumento** | **CONFERE.** “Segue a esteira normal” preserva o contrato publicado: REMEDE, tabela/CSV/`rc_sombra` da mesma rodada, teto de 2.400 s, conciliação de donos com o total e quatro REDs pela regra. O dossiê inicial apontava para os juízes da casa. Para o valor esperado do R1, o QUATRO posterior pede independência após a reprovação por tautologia. A série histórica tem decisão escrita: mesma versão na comparação, recálculo na versão nova e número anterior guardado com o carimbo antigo. `x_avais.txt:6` · `app/docs/RELATO.md:24,707,758` · `app/docs/PROMPTS.md:3609,3658` · `x_leis_vivo.md:156` |
| **“Pronto em cada uma” e andamento** | **CONFERE como sequência de portões.** Verificador sem bloqueio → DIFF sombra comp. 11, empresas 2, 3 e 4 → opus final. A L-114 atribui a certificação à bateria e o impacto ao DIFF. A 7b exige suíte verde para pousar e opus final em mão única para diffs em `ponto/`. Divergência volta ao chat e a fila independente segue. A soltura de B3, a execução do DIFF e o opus final ficam **[nao verificado]**. `x_avais.txt:7` · `x_leis_vivo.md:156` · `CLAUDE.md:153,156,159,160,168,174` · `bin/disjuntor.py:16,21,23` |

## Achados da conferência anterior

| Achado | Estado |
|---|---|
| **1 — A etapa c22m já passou.** `x_confere_noite_r.md:7` | **RESOLVIDO** por “colhe verif_c24 e segue a esteira normal”. A linha viva registra `verif_c24 bloqueia 4` e o laudo já está no anexo. Os bloqueios são par curto, atribuição de dia/posição, leitor do piso e abstenção indevida. `x_avais.txt:6` · `x_backlog_linha.txt:1` · `x_verif_c24_r.md:1,5,7,9,11` | [nao verificado]
| **2 — Pouso no mesmo pacote.** `x_confere_noite_r.md:9` | **RESOLVIDO** por “pouso proprio, fora do pacote do comboio e depois dele”. A GRADE classifica a obra como INSTRUMENTO. A L-105 diz “produto pousa primeiro, instrumento em pouso proprio”, e a PISTA repete o pouso próprio. `x_avais.txt:6` · `app/docs/GRADE-MESTRA.md:303` · `x_leis_vivo.md:133` · `app/docs/CORTES.md:389` · `app/docs/PISTA.md:38` |

**Limite da conferência de código.** A cópia disponível contém o caminho legado: `InsumosDoDono` chama `minutos_do_oraculo(ts)`, e `Command.handle` ainda captura as falhas de TXT e de espelho. O brief e o laudo descrevem outra árvore, com módulos `oraculo_r1*` e propagação das duas exceções. O vínculo Git da cópia ao hash informado, os bytes da c24 e a identidade das exceções nessa candidata ficam **[nao verificado]**. Nenhum arquivo foi criado, editado ou apagado. `app/ponto/management/commands/e6_oraculo.py:153,307,311,316,317,328` · `x_brief_c23.md:5` · `x_verif_c24_r.md:17`

## 12/12 05:40 · sessao 4517217d56b6 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 4 | proximo: devolver as divergencias ao chat antes da proxima volta da ORACULO | onde: x_avais.txt:2

## Divergências

1. **DIVERGENCIA 1 — Regra (d), universo e bloqueio do TXT.** O aval diz “dia sem julgamento nunca tira o colab do mensal nem do TXT” e “a porta do export barra com a lista”. Na cópia, `classificar_export` marca como `fora` o colaborador retido por `furo_espelho`, e `montar_linhas_export` só emite para `entra`. A view recolhe os retidos e ainda chama a montagem para os demais. O aval deixa em aberto se o bloqueio é da emissão inteira por empresa ou do colaborador, e se “TXT” designa o universo candidato ou o arquivo emitido. Isso também muda o universo de `e6_oraculo --so-txt`, que filtra por `entra`. A exceção expressa **CONFERE**: entrada e saída batidas com furo só de intervalo são pagáveis e a pergunta segue aberta pela L-033. `x_avais.txt:2` · `x_avais.txt:3` · `app/folha/export.py:819` · `app/folha/export.py:831` · `app/folha/export.py:1084` · `app/folha/views.py:226` · `app/folha/views.py:237` · `app/ponto/management/commands/e6_oraculo.py:307` · `x_leis_vivo.md:83`

2. **DIVERGENCIA 2 — Leitor do intervalo com override.** O aval diz “devido = o cadastrado do dia pelo leitor existente (overrides inclusive)” e “cada pausa cadastrada e julgada sozinha”. O leitor nomeado pela L-032, `intervalo_cadastrado`, só aproveita a lista de pausas do dia quando há mais de uma, e nesse ramo devolve a soma. Para uma única pausa de override, volta aos campos-base do template. Já `EscalaColaborador.pausas_do_dia` devolve as janelas do DNA da célula quando ele existe. A fórmula do aval **CONFERE** com a L-031 complemento. A referência ao leitor é ambígua justamente no caso de pausa que a ORACULO precisa medir, pois as interfaces da cópia devolvem resultados diferentes. `x_avais.txt:2` · `x_leis_vivo.md:71` · `x_leis_vivo.md:80` · `x_leis_vivo.md:82` · `app/ponto/juiz_batida.py:136` · `app/ponto/juiz_batida.py:159` · `app/ponto/juiz_batida.py:162` · `app/ponto/juiz_batida.py:169` · `app/escala/models.py:298` · `app/escala/models.py:1177` · `app/escala/models.py:1200`

3. **DIVERGENCIA 3 — Remissão ao corte 529 no DIFF.** O item 07 de TOLERÂNCIA diz “diferenca explicada por lei escrita segue com a lista, diferenca sem lei = PAREI (corte 529)”. O corte citado diz literalmente “diferenca > 0 = PAREI com numero”, no recorte de `aplicar_tolerancia`. Existe uma divergência de remissão mesmo com o aval mais novo. O corte 529 trata de TOLERÂNCIA e sua extensão ao DIFF da ORACULO fica [nao verificado]. `x_avais.txt:4` · `x_avais.txt:7` · `app/docs/CORTES.md:529`

4. **DIVERGENCIA 4 — “Pronto em cada uma”, objeto do DIFF da ORACULO.** O aval fixa “verificador sem bloqueio -> DIFF sombra comp 11 por empresa (2, 3, 4) -> opus final”. O contrato do instrumento exige “donos x total x CSV, diferenca 0; 4 RED pela lei” e tabela, CSV e `rc_sombra` da mesma rodada. O corte da série histórica admite comparação apenas dentro da mesma versão, com recálculo da série e preservação do número antigo carimbado. O aval deixa em aberto quais referências entram no DIFF da ORACULO e se a entrega mede a série R1, o impacto no produto ou ambos. A ferramenta de DIFF de frota e o E6 respondem a perguntas diferentes no código da cópia. A ordem das etapas **CONFERE** como rito, com a bateria como certificado pela L-114 e o opus final exigido em mão única. `x_avais.txt:7` · `app/docs/RELATO.md:707` · `app/docs/PROMPTS.md:3609` · `app/ponto/services/diff_frota.py:3` · `app/ponto/management/commands/e6_oraculo.py:425` · `x_leis_vivo.md:156` · `CLAUDE.md:153` · `CLAUDE.md:159`

## Itens que conferem

| Item | Conferência |
|---|---|
| **Hierarquia e leis de intervalo** | **CONFERE.** A precedência declarada resolve o conflito com o dossiê sobre a pausa batida a menor. A L-031 complemento manda usar o devido cadastrado e indenizar o suprimido sem tolerância. A L-031 SDF dá zero indenizado e exige cadastro para o motor. A lista por nome está limitada à homologação. A linha 195 registra a dívida da flag. O adiamento literal consta no estado da L-031 à linha 79. L-032 sustenta o desconto cadastrado no não batido, e L-033 e o corte do miolo sustentam a pergunta. O pagamento do não batido segue a disposição expressa do aval mais novo. `x_avais.txt:1` · `x_avais.txt:2` · `x_leis_vivo.md:79` · `x_leis_vivo.md:80` · `x_leis_vivo.md:81` · `x_leis_vivo.md:82` · `x_leis_vivo.md:83` · `x_leis_vivo.md:195` · `app/docs/CORTES.md:424` · `app/docs/PISTA.md:12` |
| **Piso de par curto** | **CONFERE** a referência de 60 **segundos** para o piso do pareador da casa. O316 trata 0 ou 1 minuto como sobra, e o teste de 120 s exige que o par forme. A c24 ainda viola esse piso nos casos de `09:30` do laudo. `x_avais.txt:2` · `app/docs/PROMPTS.md:1259` · `app/ponto/turnos.py:137` · `app/ponto/management/commands/detectar_par_relampago.py:13` · `app/ponto/tests/test_o316_par_de_um_minuto_nao_e_par.py:121` · `x_verif_c24_r.md:5` |
| **Invariantes do 2130 e fronteira do instrumento** | **CONFERE** a preservação declarada no aval, com a exceção expressa da flag. O texto integral dos quatro invariantes [nao verificado]. Nas checagens registradas, a célula soberana e o escritor canônico têm base nas L-020 e L-007. O registro mantém `turnos_do_colab` e `realizado_do_dia` como autoridades de produto. O laudo confirma as duas guardas `len(mi)>2`, a janela compartilhada e a propagação dos erros de TXT e espelho na c24. O mesmo laudo aponta decisões locais de dia e piso, envelope próprio de 26 h e uma captura na autópsia que converte erro em `0.0`. Essas ressalvas impedem atestar cumprimento integral na candidata. `x_avais.txt:1` · `x_avais.txt:4` · `x_leis_vivo.md:65` · `x_leis_vivo.md:71` · `app/core/juizes.py:202` · `app/core/juizes.py:216` · `app/ponto/motor_calculo_v2.py:519` · `app/ponto/motor_calculo_v2.py:980` · `x_verif_c24_r.md:15` · `x_verif_c24_r.md:16` · `x_verif_c24_r.md:17` · `app/ponto/management/commands/e6_piso_autopsia.py:112` |
| **Guarda e ESPELHO-ONLINE** | **CONFERE** a remissão à lei viva. A `GUARDA_COMPETENCIA` da cópia contém só 09/2026 e sua proteção de escrita consulta as empresas exportadas. O caminho genérico aceita `--motivo-exportada` e repassa o motivo à trilha. Fora da guarda, o corte mais novo sustenta lista ao DP no ato, sem TXT de reposição e sem DIFF antecipado como portão do apply. A entrega efetiva da lista e a vez da c27 [nao verificado]. `x_avais.txt:5` · `x_leis_vivo.md:158` · `app/docs/CORTES.md:663` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:747` · `app/ponto/management/commands/recalcular_fechamento.py:87` · `app/ponto/management/commands/recalcular_fechamento.py:127` |
| **ORACULO e andamento** | **CONFERE.** A GRADE classifica a obra como `INSTRUMENTO`. A L-105 dá ao produto precedência e ao instrumento pouso próprio. A 7b sustenta parar só a obra afetada e seguir com as independentes. O B3 tem condição própria de liberação da árvore. A liberação efetiva [nao verificado]. `x_avais.txt:6` · `x_avais.txt:7` · `app/docs/GRADE-MESTRA.md:303` · `x_leis_vivo.md:133` · `app/docs/PISTA.md:38` · `CLAUDE.md:168` · `CLAUDE.md:174` · `bin/disjuntor.py:20` |

## Achados da conferência anterior

1. **RESOLVIDO pelo aval — etapa de retomada.** “Colhe verif_c24” substitui o passo da c22m. O BACKLOG fornecido e o laudo registram **quatro bloqueios na c24**: par curto, atribuição do dia, leitura do piso e abstenção indevida. O achado anterior era sobre qual rodada colher. Os quatro bloqueios continuam registrados no laudo. `x_confere_noite_r.md:7` · `x_avais.txt:6` · `x_backlog_linha.txt:1` · `x_verif_c24_r.md:1` · `x_verif_c24_r.md:5` · `x_verif_c24_r.md:7` · `x_verif_c24_r.md:9` · `x_verif_c24_r.md:11`
2. **RESOLVIDO pelo aval — pacote de pouso.** “Pouso proprio, fora do pacote do comboio e depois dele (L-105)” resolve o “pouso so no comboio” histórico do BACKLOG. `x_confere_noite_r.md:9` · `x_backlog_linha.txt:1` · `x_avais.txt:6` · `x_leis_vivo.md:133` · `app/docs/CORTES.md:389`

A cópia aberta contém o E6 legado, que ainda chama `minutos_do_oraculo(ts)`. As conclusões sobre o R1 da c24 vêm do laudo fornecido. O vínculo Git independente com `effbd15e44a89011d33a5620407b7ad195525e00`, a suíte integral da candidata, o DIFF da comp. 11 e o efeito em produção ficam [nao verificado]. `app/ponto/management/commands/e6_oraculo.py:149` · `app/ponto/management/commands/e6_oraculo.py:328` · `x_backlog_linha.txt:1` · `x_verif_c24_r.md:32`

## 12/12 05:36 · sessao 387836dd7212 · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | proximo: aguardar conclusao do pouso_f4 e reconferir o digest do merge das regras | onde: bin/disjuntor.py:2471-2483

## 1. Conferência do aval

**Nenhuma divergência factual encontrada.** (`x_aval.txt:1`, `x_laudo_1.md:1-10`, `x_relato_trechos.md:30-39`).

| Item | Conferência | Evidência |
|---|---|---|
| a. Commits | APROVADO exatamente `f5cc82e9b` + `5e828039e`, sobre `7f73a7391`, com guardado `fb1a5dc9…`. | `x_laudo_1.md:1-4`, `x_relato_trechos.md:33-34` (RELATO 2101 e 2103) |
| b. Escopo | Somente `CLAUDE.md`, `bin/tests/claude_md_linhas.ref` e `bin/tests/claude_md_regras.ref`. Nenhum código de produto ou alteração da HOOK-STOP-9G. | `x_diff_wt.patch:1-30,31-129,130-149`, `x_laudo_1.md:10` |
| c. Fila | O corte 1705 substitui 1235 e 1700, coloca a HOOK atrás do comboio e registra AVAL-CONFERIDO f2 com `pouso_f4` em voo. | `x_relato_trechos.md:37-39` (RELATO 2129-2132) |

As duas regras estão na cópia em `CLAUDE.md:162-167,220-225`. São duas disposições, com doze linhas físicas acrescentadas (`x_diff_wt.patch:5-30`).

A ordem anterior mandava esperar a HOOK (`x_relato_trechos.md:30-34`, RELATO 2097-2103). A nova ordem decorre do reposicionamento pelo corte 1705 e do aval agora conferido (`x_relato_trechos.md:39`, RELATO 2132, `x_aval.txt:1`).

Conclusão posterior do `pouso_f4` **[nao verificado]**.

## 2. Validade do APROVA-DIFF

**O merge anterior da f2 não invalida automaticamente o recibo.** O digest cobre o diff inteiro entre `HEAD` e a árvore candidata, excluindo `app/docs/`. A implementação calcula os registros de `git diff-tree`, incluindo os identificadores dos blobs anteriores e posteriores (`bin/disjuntor.py:2447-2456,2471-2483,2542`).

Recalculei em memória o digest original pelos três arquivos da cópia e pelas inclusões do patch. Coincide integralmente com o laudo (`x_diff_wt.patch:1-149`, `bin/disjuntor.py:2475-2483`, `x_laudo_1.md:3`).

`fb1a5dc99893b209f08af19f91070cffe8406ab5e2c41c593b9802419d89e463`

| Avanço da main | Consequência |
|---|---|
| Apenas `app/docs/` | Recibo preservado (`bin/disjuntor.py:2461,2478`, `bin/tests/test_wrapper2_lista_fechada.sh:146-156`). |
| f2 altera outros arquivos de `bin/`, sem modificar o diff das regras | Recibo preservado (`bin/disjuntor.py:2471-2483`). |
| f2 altera `CLAUDE.md` ou algum dos dois `.ref`, mudando os blobs do diff | Recibo invalidado, mesmo com merge limpo. Exige novo opus final (`bin/disjuntor.py:2475-2483,2556-2572`, `CLAUDE.md:280-287`). |

Os arquivos efetivamente alterados pela f2 `95746e717` e o digest resultante do futuro merge das regras estão **[nao verificado]**. O digest `82ffb732` registrado pertence à própria f2 (`x_relato_trechos.md:37`, RELATO 2129).

**Atenção adicional:** o laudo contém recibo somente para `MENOS-E-MAIS-1112-1615` (`x_laudo_1.md:3`). Se o merge declarar as duas identidades `OBRA:`, será necessário recibo próprio também para ENTRADA-DE-OBRA (`bin/disjuntor.py:2532-2535,2548-2572`, `bin/tests/test_wrapper2_lista_fechada.sh:135-143`). Existência desse segundo recibo **[nao verificado]**.

## 3. Lei viva contrária ao aval

**Nenhuma encontrada.** A L-105 exige pouso próprio de instrumento, separado de produto, coerente com o aval (`app/docs/LEIS.md:131`, `x_aval.txt:1`). A PARADA 3(b) exige conferir a ordem proposta pelo chat contra a lei e as dependências, respeitando o corte registrado (`CLAUDE.md:191-198`, `x_relato_trechos.md:39`).

Permanecem exigíveis a suíte verde e o recibo correspondente ao diff efetivo do pouso (`CLAUDE.md:158-161`, `bin/disjuntor.py:2556-2572`).

**Verde para a conferência do aval.** Liberação do merge futuro **[nao verificado]**. [nao verificado]

## 12/12 05:34 · sessao b8713c651b7e · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado | proximo: conferir o diff do merge f2 e renovar o opus final se mudar o digest | onde: x_laudo_1.md:3

1. **O aval não diverge nos pontos citados.** O laudo aprova o pouso de `f5cc82e9b` + `5e828039e` e registra recibo guardado iniciado por `fb1a5dc9` (x_laudo_1.md:1-3); o RELATO confirma os dois commits na cópia e a aprovação às 16:20 (app/docs/RELATO.md:2101, 2103). O patch fornecido altera `CLAUDE.md` e dois arquivos `.ref` de `bin/tests`; não mostra alterações em código de produto nem na HOOK-STOP-9G (x_diff_wt.patch: cabeçalhos dos três diffs; x_laudo_1.md:5). O RELATO põe a HOOK atrás do comboio e registra o pouso_f4 do AVAL-CONFERIDO em voo (app/docs/RELATO.md:2132). O aval também põe o pouso depois do pouso_f4 e deixa a HOOK para depois do comboio (x_aval.txt:1). **Não há divergência entre essas afirmações.**

2. **O recibo só permanece válido se o digest coberto não mudar.** O laudo identifica a árvore lida e o recibo guardado (x_laudo_1.md:3); segundo o dado fornecido, o digest cobre a árvore inteira, exceto `app/docs` [nao verificado]. Avanços da main apenas em `app/docs/` não alteram essa parte coberta [nao verificado]. Se o merge de f2 mudar `bin/` ou `CLAUDE.md`, o digest muda e é necessário novo opus final [nao verificado]. Não há no dado o diff de f2 para confirmar se ele altera esses caminhos [nao verificado].

3. **Lei viva que contrarie o aval:** nenhuma [nao verificado].

## 12/12 05:34 · sessao 1f7d9bce5186 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado bloqueia 0 | proximo: conferir digest do merge apos pouso_f4 | onde: bin/disjuntor.py:2471

1. **O aval confere com os anexos nos pontos perguntados.**

   - O laudo aprova o pouso de **f5cc82e9b + 5e828039e**, registra HEAD `5e828039e` e recibo iniciado por `fb1a5dc9`; o RELATO associa esses commits às duas obras e registra a aprovação. O aval cita a mesma aprovação e o mesmo prefixo do recibo. `x_laudo_1.md:1`, `x_laudo_1.md:3`, `x_laudo_1.md:4`, `x_relato_trechos.md:2101`, `x_relato_trechos.md:2103`, `x_aval.txt:1`.
   - O laudo diz que o diff toca somente `CLAUDE.md` e os dois `.ref` de `bin/tests`; o patch fornecido mostra esses três arquivos, sem código de produto nem mudança da HOOK-STOP-9G. Isso confere com a proibição do aval de misturá-los. `x_laudo_1.md:10`, `x_diff_wt.patch:1`, `x_aval.txt:1`.
   - O RELATO primeiro registra a espera pela HOOK, mas o corte posterior **HOOK-VOLTA-A-FILA-1112-1705** a coloca atrás do comboio e informa que o `pouso_f4` da AVAL-CONFERIDO f2 estava em voo. O aval posterior manda pousar depois desse `pouso_f4`, sem esperar a HOOK: não há divergência entre essas pontas. A conclusão efetiva do `pouso_f4` é **[não verificado]**. `x_relato_trechos.md:2103`, `x_relato_trechos.md:2132`, `x_aval.txt:1`.

2. **O recibo pode continuar válido, mas a validade após a f2 precisa ser conferida no diff real do merge.** O digest é do **diff entre a base e a árvore do merge**, excluindo `app/docs/`, e não de todos os arquivos presentes na árvore. Portanto, commits anteriores apenas em `app/docs/` não alteram esse digest; e a f2 tocar `bin/` ou `CLAUDE.md` na main **não invalida automaticamente** o recibo se o diff final desta obra, relativo à nova main, conservar os mesmos registros cobertos. `bin/disjuntor.py:2448`, `bin/disjuntor.py:2471`.

   Se a f2 ou a resolução do merge alterar esse diff coberto, o digest muda: `fb1a5dc9…` deixa de casar e será necessário **novo opus final com recibo para o digest que pousa**. O conteúdo e o resultado efetivo da f2, assim como o digest futuro, são **[não verificado]**. `bin/disjuntor.py:2542`, `bin/disjuntor.py:2556`, `bin/disjuntor.py:2566`.

3. **Lei viva que contrarie o aval: nenhuma encontrada.** A lei exige suite verde antes de cada pouso e recibo correspondente ao diff guardado; são condições para executar o pouso, compatíveis com a ordem dada pelo aval. A suite da árvore que vier a pousar está **[não verificado]**. `CLAUDE.md:159`, `bin/disjuntor.py:2532`, `x_aval.txt:1`.

A conferência ficou em leitura; não foi criado `r.md` nem alterado arquivo. [não verificado]

## 12/12 05:33 · sessao a6421ed3044b · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado bloqueia 0 | proximo: confirmar fim do pouso_f4 e conferir digest e recibos na nova base | onde: bin/disjuntor.py:2471

**1. O aval confere com o laudo e com o trecho mais recente do RELATO.** A ordem de pouso mudou no corte posterior. `x_aval.txt:1`, `x_laudo_1.md:1`, `x_relato_trechos.md:2132`. [nao verificado]

- **(a) Aprovação.** O laudo aprova exatamente `f5cc82e9b` e `5e828039e`. O `guardado` começa por `fb1a5dc9`, e o RELATO registra a aprovação às 16:20. `x_laudo_1.md:1`, `x_laudo_1.md:3`, `x_relato_trechos.md:2101`, `x_relato_trechos.md:2103`.
- **(b) Escopo.** O diff fornecido toca somente `CLAUDE.md` e os dois `.ref` em `bin/tests/`, `claude_md_linhas.ref` e `claude_md_regras.ref`. Zero código de produto e zero alteração da HOOK-STOP-9G nesse diff. Os dois blocos de regra estão na cópia em `CLAUDE.md:162` e `CLAUDE.md:220`. A identidade Git da cópia e a reprodução do diff pelos SHAs ficam `[nao verificado]`. `x_laudo_1.md:10`, `CLAUDE.md:162`, `CLAUDE.md:220`.
- **(c) Fila.** A diferença de ordem tem as duas pontas no RELATO. Às 16:20, o pouso ainda estava anotado para depois da HOOK-STOP-9G. Às 17:01, `HOOK-VOLTA-A-FILA-1112-1705` substituiu os cortes 1235 e 1700, botou a HOOK atrás do comboio e registrou `pouso_f4` da AVAL-CONFERIDO f2 em voo. O aval manda usar a próxima vaga depois desse pouso. O desfecho do `pouso_f4` está `[nao verificado]`. `x_relato_trechos.md:2103`, `x_relato_trechos.md:2129`, `x_relato_trechos.md:2132`, `x_aval.txt:1`. [nao verificado]

**2. O `APROVA-DIFF` vale enquanto o diff guardado for idêntico.** O código calcula o SHA-256 dos registros do **diff entre o `HEAD` atual da main e a árvore que o commit do merge gravará**, excluindo `app/docs/`. Um avanço só em `app/docs/` preserva o recibo se os demais registros do diff ficarem iguais. `bin/disjuntor.py:2460`, `bin/disjuntor.py:2471`, `bin/commit_msg.sh:36`.

- **Se a f2 pousar antes**, uma mudança dela em `bin/` ou `CLAUDE.md` que esteja igual na nova base e na árvore resultante fica fora do diff deste pouso. Portanto, tocar esses caminhos na f2, por si só, **não invalida** o recibo. Se a f2 mudar algum registro coberto do diff deste pouso, inclusive o blob de base do próprio `CLAUDE.md` ou de um `.ref` alterado, o `fb1a5dc9` deixa de valer. Com os `.ref` acionando a guarda, o novo digest exige novo opus final e recibo correspondente. `bin/disjuntor.py:2471`, `bin/disjuntor.py:2542`, `bin/disjuntor.py:2556`, `bin/disjuntor.py:2565`.
- **Neste caso**, o RELATO registra `95746e717` e o digest `82ffb732` da própria f2. Os caminhos exatos desse commit e o digest de MENOS-E-MAIS sobre a main após a f2 estão `[nao verificado]`. A porta exige recibo por identidade `OBRA:` declarada no merge. O anexo mostra o de MENOS-E-MAIS. Se ENTRADA-DE-OBRA também constar como identidade no merge, o recibo próprio dela está `[nao verificado]`. `x_relato_trechos.md:2129`, `x_laudo_1.md:3`, `bin/disjuntor.py:2373`, `bin/disjuntor.py:2545`.

**3. Lei viva que contrarie o aval de fila:** nenhuma encontrada. O pouso segue sujeito à suite verde, à separação de instrumento e produto e ao recibo do diff efetivo. `CLAUDE.md:159`, `.claude/skills/raias-e-pouso/SKILL.md:46`, `.claude/skills/codex-e-agentes/SKILL.md:28`, `x_aval.txt:1`.

## 12/12 05:32 · sessao 7cb10fef8116 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado | proximo: confirmar o fim do pouso_f4 e conferir o digest do merge sobre a main atual | onde: bin/disjuntor.py:2471

**1. Conferência do aval**

- **Aprovação confere.** O `laudo_1` aprova exatamente `f5cc82e9b` e `5e828039e`. O RELATO registra os dois commits e a aprovação às 16:20. Recalculei o digest com o patch e os arquivos da cópia. O valor bate integralmente com o laudo e começa por `fb1a5dc9`, como diz o aval. A identidade do HEAD e a ancestralidade dos commits via Git ficam [nao verificado]. (`x_aval.txt:1`, `x_laudo_1.md:1–4`, `x_relato_trechos.md:33–34`, `bin/disjuntor.py:2471–2483`)
- **Escopo confere.** O patch toca apenas `CLAUDE.md`, `bin/tests/claude_md_linhas.ref` e `bin/tests/claude_md_regras.ref`. As mudanças são os dois trechos de conduta e suas referências de teste, sem código de produto nem alteração da HOOK-STOP-9G. (`x_aval.txt:1`, `x_laudo_1.md:10`, `x_diff_wt.patch:1`, `x_diff_wt.patch:31`, `x_diff_wt.patch:130`, `CLAUDE.md:162–167`, `CLAUDE.md:220–225`)
- **A ordem mudou no RELATO.** Os registros da aprovação ainda diziam «depois da HOOK-STOP-9G». O registro posterior, `HOOK-VOLTA-A-FILA-1112-1705`, põe a HOOK atrás do comboio e registra o `pouso_f4` da AVAL-CONFERIDO f2 em voo. O aval 1735 segue essa ordem ao indicar a próxima vaga depois do `pouso_f4`. O desfecho do `pouso_f4` fica [nao verificado]. (`x_relato_trechos.md:30–34` e `:37–39`, correspondentes ao RELATO vivo `:2097–2103` e `:2129–2132`, `x_aval.txt:1`)

**2. Validade do APROVA-DIFF**

- **Avanço só em `app/docs/` preserva o recibo.** O código calcula o SHA-256 dos registros do **diff inteiro de `HEAD` até a árvore do merge**, excluindo `app/docs/`. O digest permanece igual se os registros dos demais caminhos forem os mesmos. (`bin/commit_msg.sh:20`, `bin/commit_msg.sh:33–41`, `bin/disjuntor.py:2460–2483`)
- **A f2 invalida o recibo se mudar esse diff.** Uma mudança da f2 em outro arquivo de `bin/`, já incorporada ao novo `HEAD` e preservada no merge seguinte, fica fora do diff desse merge e por si só mantém o digest. Se a f2 mudar o blob de base de `CLAUDE.md` ou de um dos `.ref` do patch, ou se a resolução alterar qualquer registro coberto, o digest muda. Nesse caso, com os `.ref` no diff, a porta recusa `fb1a5dc9…` e exige novo opus final para o diff que vai pousar. O patch da f2, o digest após seu pouso e os `OBRA:` do futuro merge ficam [nao verificado]. A porta exige um recibo por `OBRA:` declarado. (`x_relato_trechos.md:37–39`, `bin/disjuntor.py:2471–2483`, `bin/disjuntor.py:2532–2572`)

**3. Lei viva contrária ao aval**

Nenhuma identificada. A L-105 exige pouso próprio para instrumento e suite verde. A exigência de recibo para o diff que pousa segue aplicável aos `.ref` em `bin/`. (`app/docs/LEIS.md:131`, `CLAUDE.md:158–161`, `.claude/skills/codex-e-agentes/SKILL.md:28–32`)

## 12/12 05:30 · sessao 6c3caa5f08f4 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: devolver ao chat a divergencia da L-093 antes do c40 | onde: app/docs/LEIS.md:111

# Conferência do aval — INTERVALO-PRE-ASSINALADO-CONTRATO c39

**Veredito: DIVERGE no item 2.** O aval atribui à L-093 uma regra de tolerância que ela não contém. `x_aval.txt:1`, `app/docs/LEIS.md:111`.

A conferência considera a cópia fornecida pelo c39. Correspondência independente com o hash `2f3ae5bd2` e com o main `0cf69a849` [nao verificado].

## 1. Sítios do motor — CONFERE

**B — Guarda de pontualidade.** `app/ponto/motor_calculo_v2.py:1247`

```python
_aberto = any(getattr(p, 'turno_aberto', False) for p in ps)
```

A guarda consulta exclusivamente os períodos agrupados naquele dia. Quando identifica turno aberto ou par nulo, zera atraso e saída antecipada. `app/ponto/motor_calculo_v2.py:1194–1202,1272–1275`.

**C — Tolerância.** `app/ponto/motor_calculo_v2.py:2395–2399`

```python
if _de is not None and _de > TOLERANCIA_CONFORMIDADE_MIN:
    atraso = _de
if _ds is not None and _ds > TOLERANCIA_CONFORMIDADE_MIN:
    antecipada = _ds
return atraso, antecipada
```

A constante vale 10 minutos. Cada ponta é filtrada individualmente antes do teto diário. `app/ponto/motor_calculo_v2.py:60,1332–1338,2395–2399`.

Os dois endereços correspondem ao diagnóstico do construtor. `x_r_c39.md:5–6`.

## 2. L-093 — DIVERGÊNCIA

O texto literal é:

> **TETO ARITMETICO DA PONTUALIDADE**: `atraso + saida antecipada` do DIA nunca passam de `(previsto do dia - trabalhado do dia)`. O desconto de pontualidade nunca cobra mais do que o tempo que de fato faltou.

`app/docs/LEIS.md:111`.

A L-093 disciplina o teto da soma e o rateio proporcional. **Não estabelece 5 minutos por marcação nem 10 minutos no dia.** `app/docs/LEIS.md:111`.

O motor implementa esse teto com `teto = max(0.0, float(prev) - trab)` e `fator = teto / soma`. `app/ponto/motor_calculo_v2.py:1350–1358`.

O próprio calculador distingue a tolerância do art. 58 e o teto da L-093 como etapas separadas. `app/ponto/calculador/regras.py:99–100`.

## 3. Fonte existente para 5/10 — CONFERE

Existe uma fonte comum com os dois valores. `app/core/regua_cct.py:39–46`.

```python
REGUA_LEGAL = {
    ...
    'tolerancia_marcacao_min': 5,
    'tolerancia_dia_min': 10,
```

| Fonte existente | Valor | Referência |
|---|---:|---|
| `REGUA_LEGAL['tolerancia_marcacao_min']` | 5 | `app/core/regua_cct.py:45` |
| `REGUA_LEGAL['tolerancia_dia_min']` | 10 | `app/core/regua_cct.py:46` |
| `TOLERANCIA_MINUTOS` | 5 | `app/ponto/motor_calculo_v2.py:47–50` |
| `TOLERANCIA_HE_MIN_DIA` | 10 | `app/ponto/motor_calculo_v2.py:48–51` |
| `TOLERANCIA_CONFORMIDADE_MIN` | 10 | `app/ponto/motor_calculo_v2.py:60` |
| `TOLERANCIA_CONFORMIDADE_DIA` | 20 | `app/ponto/motor_calculo_v2.py:61` |

**C pode consumir `REGUA_LEGAL` sem criar constante.** A própria documentação do motor identifica o art. 58, §1º, como origem do 5/10. `app/core/regua_cct.py:39–46`, `app/ponto/motor_calculo_v2.py:52–54`.

Há três ressalvas:

- Os parâmetros de tolerância da CCT ainda figuram em `SEM_EFEITO_NO_CALCULO`. `app/core/regua_cct.py:72–89`.
- O aval anterior da TOLERANCIA-SEM-LEITOR registra expressamente o 5/10 legal e reserva a ligação com o cadastro para depois do comboio. `app/docs/PROMPTS.md:3635`.
- Existe teste que proíbe o motor de usar `TOLERANCIA_MINUTOS` para julgar pontualidade e outro que fixa o comportamento atual de 10 minutos. `app/ponto/tests/test_f0_conformidade.py:29–36`, `app/ponto/tests/test_o271_pontualidade_no_comercial.py:89–96`.

A existência da fonte resolve a restrição de constante nova. A aplicação completa do limite diário somente no sítio `:2395` permanece [nao verificado].

## 4. B — Saída órfã sem juiz novo — CONFERE

O juiz existente já fornece a resposta por dia do turno. `app/ponto/turnos.py:241–252`.

```python
def datas_saida_orfa(turnos, ini=None, fim=None):
```

```python
return sorted({t.data_turno for t in (turnos or ())
               if t.entrada is None and t.saida is not None and t.data_turno is not None
               and (ini is None or ini <= t.data_turno) and (fim is None or t.data_turno <= fim)})
```

O caminho está disponível no motor:

| Etapa | Evidência |
|---|---|
| O motor obtém os turnos do juiz | `app/ponto/motor_calculo_v2.py:2726–2729` |
| Conserva os turnos em `self._turnos_juiz_calc` | `app/ponto/motor_calculo_v2.py:2778–2784` |
| O adaptador registra a saída órfã como anomalia e segue sem criar período | `app/ponto/adaptador_motor.py:61–70` |
| O espelho já publica `datas_saida_orfa` | `app/ponto/services/espelho.py:358–371` |
| O derivador já incorpora essas datas aos dias em aberto | `app/ponto/services/dia_decidido.py:351–354` |

A guarda pode consultar `datas_saida_orfa` sobre os turnos já carregados, usando o dia do juiz, sem criar outro julgador. `app/ponto/turnos.py:241–252`, `app/ponto/motor_calculo_v2.py:2783,1247`.

**Ressalva:** o calculador também empresta essa guarda, mas seu contexto não recebe os turnos do juiz na inicialização atual. A cobertura desse caminho precisa ser conferida antes da construção. `app/ponto/calculador/regras.py:114–123,274–282`.

## 5. Casos B/C do contrato V3 e competência exportada — [nao verificado]

| Evidência disponível | Resultado |
|---|---|
| `x_r_c39.md:1` | B curados 0/2 e C curados 0/3. |
| `x_r_c39.md:5` | Um exemplo B de 98,22 minutos, com referência a `x_classifica_c38.md`. |
| `x_r_c39.md:6` | Um exemplo C de 11,6188 + 5,1282 = 16,7470 minutos, com referência ao mesmo arquivo. |
| `x_classifica_c39.md:1,7–11` | Cinco casos A, nenhum B ou C. |
| `app/docs/PROMPTS.md:3667` | Aval DOIS-BANG-V3 existente, sem individualização dos cinco casos pedidos. |

Existem testes relacionados à saída órfã que preservam o parcial trabalhado. `app/ponto/tests/test_saida_orfa_dia_em_aberto.py:91–104`.

Não localizei a relação individualizada dos dois B e três C do contrato V3 na cópia ou nos anexos. O `x_classifica_c38.md` citado pelo construtor não foi fornecido. [nao verificado]

**Competência protegida:** a única entrada ativa de `GUARDA_COMPETENCIA` é `(9, 2026)`. A competência 10 foi retirada expressamente. `app/ponto/services/fechamento.py:39–53`.

A proteção efetiva considera também a exportação vigente da empresa. `app/ponto/services/fechamento.py:1866–1878`.

Se algum dos cinco casos B/C alcança competência exportada ou guardada [nao verificado].

## 6. Sombra — CONFERE

A opção existe, inclusive com despacho explícito. `bin/sombra.sh:9,596`.

```bash
bin/sombra.sh --cobre INI FIM
```

A função lê o carimbo da sombra, verifica a cobertura do intervalo e retorna `0` para cobertura suficiente ou `1` para insuficiente. `bin/sombra.sh:219–234`.

O `--cobre` verifica a cobertura necessária para o DIFF. A cobertura atual e o resultado do DIFF permanecem [nao verificado].

## Veredito final — DIVERGE

**Bloqueio 1 — item 2.** O aval atribui o 5/10 à L-093, cujo texto trata exclusivamente do teto aritmético da pontualidade. `x_aval.txt:1`, `app/docs/LEIS.md:111`.

**Redação sugerida para reconfirmação do aval:**

> C — tolerância de 5 minutos por marcação e 10 minutos no dia, conforme art. 58, §1º, pela fonte existente REGUA_LEGAL, sem constante nova, preservado o teto da L-093.

Fundamento na cópia em `app/core/regua_cct.py:39–46`, `app/docs/PROMPTS.md:3635`, `app/docs/LEIS.md:111`.

Permanece pendente a identificação dos cinco casos B/C e o cruzamento com a competência protegida. `x_r_c39.md:1,5–6` [nao verificado].

**PAREI antes do c40**, conforme a condição expressa do aval. `x_aval.txt:1`. Nenhum arquivo criado, editado ou apagado. Nenhum teste, DIFF ou recálculo executado. [nao verificado] [nao verificado]

## 12/12 05:28 · sessao ef044afccdc7 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | proximo: corrigir o aval contra o vivo | onde: app/ponto/motor_calculo_v2.py:1247

1. **Os dois sítios existem, mas o B descrito no aval diverge.** Em `:1247`, a guarda lê apenas `turno_aberto` [motor_calculo_v2.py:1245–1247](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/ponto/motor_calculo_v2.py:1245). A lista de saídas órfãs existe em `turnos.py:241–252`, e o teste a usa para marcar o dia em aberto [turnos.py:241–252](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/ponto/turnos.py:241), [test_saida_orfa_dia_em_aberto.py:37–53](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/ponto/tests/test_saida_orfa_dia_em_aberto.py:37). Não encontrei evidência de que a guarda de `:1247` consuma essa lista. Já `:2395` existe e descarta desvios até a constante de 10 minutos [motor_calculo_v2.py:2395–2399](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/ponto/motor_calculo_v2.py:2395).

2. **DIVERGÊNCIA:** L-093 não diz “5 min por marcação e 10 no dia”. Ela limita a soma da pontualidade pelo previsto menos trabalhado e mantém a proporção entre atraso e saída antecipada [LEIS.md:111](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/docs/LEIS.md:111).

3. **DIVERGÊNCIA:** há uma fonte de tolerância no código, mas os valores visíveis não correspondem ao aval. `regua_cct.py` define `tolerancia_marcacao_min: 5` e `tolerancia_dia_min: 10` como parte da régua legal [regua_cct.py:39–49](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/core/regua_cct.py:39). Porém, o motor usa `TOLERANCIA_CONFORMIDADE_MIN = 10` e `TOLERANCIA_CONFORMIDADE_DIA = 20`, explicitamente descritos como decisão de negócio [motor_calculo_v2.py:52–61](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/ponto/motor_calculo_v2.py:52). A régua CCT informa que seu leitor é `folha/export.py` [regua_cct.py:16–31](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/core/regua_cct.py:16); não há prova aqui de que o ponto possa consumi-la como fonte. **Se o C depender de constante nova, contraria a proibição do aval** [anexo x_aval.txt, dado fornecido].

4. **DIVERGÊNCIA no B:** a saída órfã já é identificada como estado de turno com `entrada=None` e `saida` presente [turnos.py:241–252](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/ponto/turnos.py:241), e o juiz já publica essa lista para o estado “em aberto” [test_saida_orfa_dia_em_aberto.py:5–13](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/ponto/tests/test_saida_orfa_dia_em_aberto.py:5). Mas o trecho da guarda mostrado só consulta `turno_aberto` [motor_calculo_v2.py:1245–1247](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/ponto/motor_calculo_v2.py:1245). O uso dessa lista pela guarda é [não verificado].

5. Os 2 casos B e 3 casos C do contrato V3 são [não verificado]: não localizei o contrato V3 correspondente na árvore listada. Se algum caso toca competência exportada, também é [não verificado]. A guarda de competência existente está descrita em `fechamento.py:37–45` e cobre a competência 09/2026 [fechamento.py:37–45](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/ponto/services/fechamento.py:37).

6. O script de sombra existe e documenta `--cobre` [sombra.sh:9–10](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/bin/sombra.sh:9).

**Veredito: DIVERGE — itens 1, 2, 3 e 4.** A correspondência desta cópia com o hash informado é [não verificado].

## 12/12 05:27 · sessao 46365646a021 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | proximo: voltar ao chat para esclarecer a L-093 e obter os casos V3 | onde: app/docs/LEIS.md:111

**Veredito: DIVERGE no item 2.** O aval atribui à L-093 a tolerância de 5 minutos por marcação e 10 no dia; o texto da lei na cópia trata do teto aritmético da pontualidade. A autoria dessa tolerância pela L-093 não confere. [app/docs/LEIS.md:111; dado fornecido, x_aval.txt, item 1]

1. **Os dois sítios existem e correspondem aos descritos por c39.** Em [motor_calculo_v2.py:1247](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/ponto/motor_calculo_v2.py:1247), a guarda lê `_aberto = any(getattr(p, 'turno_aberto', False) for p in ps)`; quando `_aberto` ou `_nulo`, zera as duas rubricas de pontualidade. Em [motor_calculo_v2.py:2395](/home/ronald/codex_ws/2f3ae5bd2493108a8e6add2ba076df5776d7190d/app/ponto/motor_calculo_v2.py:2395), o julgador só conserva cada desvio se ele for maior que `TOLERANCIA_CONFORMIDADE_MIN`, que vale 10. [app/ponto/motor_calculo_v2.py:60; app/ponto/motor_calculo_v2.py:1272; dado fornecido, x_r_c39.md, itens B e C]

2. **L-093: divergência.** O texto diz: “`atraso + saida antecipada` do DIA nunca passam de `(previsto do dia - trabalhado do dia)`”. Não diz 5 minutos por marcação e 10 no dia. [app/docs/LEIS.md:111]

3. **Há fonte existente para 5/10, sem exigir uma constante nova.** `REGUA_LEGAL` contém `tolerancia_marcacao_min: 5` e `tolerancia_dia_min: 10`; porém ambos estão declarados como sem efeito no cálculo atual. O motor também tem `TOLERANCIA_MINUTOS = 5` e `TOLERANCIA_HE_MIN_DIA = 10`, com usos descritos próprios. Assim, a existência dos valores confere, mas a escolha e ligação da fonte para C ainda precisam ser verificadas no desenho e no DIFF; não é demonstrado que a régua já alimente esse cálculo. [app/core/regua_cct.py:39; app/core/regua_cct.py:64; app/core/regua_cct.py:72; app/ponto/motor_calculo_v2.py:47; app/ponto/motor_calculo_v2.py:52; ligação para C: não verificado]

4. **B dispõe de juiz existente para a saída órfã.** `datas_saida_orfa` retorna os dias de turnos com `entrada is None` e saída presente; o espelho já consome essa função. A guarda de :1247, contudo, consulta apenas os períodos de `ps`, e o método retorna cedo se não houver períodos. Portanto, há sinal existente a integrar, sem demonstrar necessidade de juiz novo; o caminho concreto de entrega desse sinal à guarda ainda não está verificado. [app/ponto/turnos.py:241; app/ponto/services/espelho.py:371; app/ponto/motor_calculo_v2.py:1194; app/ponto/motor_calculo_v2.py:1247]

5. **Os cinco casos V3 e seu alcance sobre competência exportada: [não verificado].** O anexo c39 aponta `x_classifica_c38.md` para B e C, mas esse conteúdo não foi fornecido; o `x_classifica_c39.md` fornecido lista cinco casos de classe A, não os dois B e três C. O aval proíbe tocar competência exportada, mas os dados apresentados não permitem afirmar se algum dos cinco casos a alcança. [dado fornecido, x_r_c39.md, itens B e C; dado fornecido, x_classifica_c39.md, tabela; dado fornecido, x_aval.txt]

6. **`--cobre` existe.** O script documenta `bin/sombra.sh --cobre INI FIM` para verificar cobertura do período e despacha a opção para `cobre "$2" "$3"`. A cobertura real da sombra e a realização do DIFF estão [não verificados]. [bin/sombra.sh:9; bin/sombra.sh:596]

A cópia disponível não possui metadados Git acessíveis para confirmar o HEAD; sua correspondência com `2f3ae5bd2` e o estado do main vivo estão **[não verificados]**. Nenhum arquivo foi criado, editado ou apagado.

## 12/12 05:27 · sessao f7b1d163c4a6 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | proximo: voltar ao chat para corrigir a referência do 5/10 e trazer os cinco casos do V3 | onde: app/docs/LEIS.md:111

**Veredito: DIVERGE no item (1) do aval, na atribuição do 5/10 à L-093.** Os dois sítios conferem na cópia lida. A identidade Git da cópia como `2f3ae5bd2` e o estado do main `0cf69a849` ficam [nao verificado]. `app/docs/LEIS.md:111` · `app/ponto/motor_calculo_v2.py:1247,2395`

1. **Sítios B e C conferem.** Em B, `:1247` diz `_aberto = any(getattr(p, 'turno_aberto', False) for p in ps)`. O ramo zera atraso e saída antecipada. A saída órfã vira anomalia e o adaptador segue sem gerar período para ela. Em C, `:2395` diz `if _de is not None and _de > TOLERANCIA_CONFORMIDADE_MIN:` e `:2397` repete o teste para `_ds`. A constante vale **10 min por ponta**. `app/ponto/motor_calculo_v2.py:60,1247,1272–1275,2395–2399` · `app/ponto/adaptador_motor.py:61–72`

2. **L-093 — DIVERGÊNCIA.** O texto diz que “`atraso + saida antecipada` do DIA nunca passam de `(previsto do dia - trabalhado do dia)`”. É o teto aritmético do desconto, com rateio proporcional. O código calcula `teto = max(0.0, float(prev) - trab)`. A linha da L-093 não prescreve 5 min por marcação nem 10 min no dia. `app/docs/LEIS.md:111` · `app/ponto/motor_calculo_v2.py:1332–1353`

3. **C tem fonte existente para 5/10.** `REGUA_LEGAL` já contém `'tolerancia_marcacao_min': 5` e `'tolerancia_dia_min': 10`. O motor atribui esse par ao art. 58, § 1º, da CLT. C pode ler `REGUA_LEGAL` sem criar constante e deixar a ligação ao cadastro para a `TOLERANCIA-SEM-LEITOR`. Para aplicar o limite diário, é preciso conservar os desvios até o agrupamento por dia. `:2395` recebe um par por chamada. `app/core/regua_cct.py:39–51,72–89` · `app/docs/PROMPTS.md:3635` · `app/ponto/motor_calculo_v2.py:48–61,1194–1202,2340,2359–2365,2395–2399`

4. **B pode consumir o juiz existente.** O motor já guarda os turnos do juiz em `self._turnos_juiz_calc` antes de chamar o teto. `datas_saida_orfa` devolve o `data_turno` de cada turno com `entrada is None` e `saida is not None`. `datas_em_aberto_de` já inclui essas datas. A guarda pode usar o mesmo resultado por dia, sem novo pareamento ou juiz. O calculador também chama o teto compartilhado por um contexto que passa períodos com `turno_aberto`. O repasse da saída órfã por essa via fica [nao verificado]. `app/ponto/motor_calculo_v2.py:2726–2729,2778–2784,3137–3139` · `app/ponto/turnos.py:241–252` · `app/ponto/services/dia_decidido.py:351–360` · `app/ponto/calculador/regras.py:274–282`

5. **Casos V3 e competência exportada.** O relato c39 traz um exemplo B de **98,22 min** e um C de **16,75 min**, remetendo a `x_classifica_c38.md`. O placar c39 fornecido traz cinco casos **A**, com **B=0 e C=0**. A cópia registra o aval `DOIS-BANG-V3` e contém os dois testes `RED7` que ele nomeia para HE e indenização. A localização dos **2 B e 3 C** pedidos e se algum deles toca competência exportada ficam [nao verificado]. O cadastro da `GUARDA_COMPETENCIA` tem apenas **09/2026** e a proteção exige exportação vigente da empresa. A competência do fato segue o corte da empresa. `x_r_c39.md:5–6` · `x_classifica_c39.md:1` · `app/docs/PROMPTS.md:3667` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:275–278,310–322` · `app/ponto/services/fechamento.py:39–53,1866–1878` · `app/ponto/janelas.py:48–75`

6. **`bin/sombra.sh --cobre INI FIM` existe.** A opção chama `cobre`, que lê o carimbo e retorna `0` se a sombra cobre o período e `1` caso contrário. Cobertura atual e DIFF desta árvore [nao verificado]. `bin/sombra.sh:219–234,596`

A conferência ficou só na leitura da cópia e dos trechos fornecidos. Nenhum arquivo foi criado ou alterado, e nenhum teste ou DIFF foi rodado. [nao verificado] [nao verificado]

## 12/12 05:25 · sessao dea8aa9d30d0 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | proximo: voltar ao chat para corrigir a referencia do 5/10 e obter os cinco casos do V3 | onde: app/docs/LEIS.md:111

1. **Os dois sítios conferem.** Em B, a guarda testa `_aberto = any(getattr(p, 'turno_aberto', False) for p in ps)`. O ramo `if _aberto or _nulo` zera atraso e saída antecipada. A saída órfã fica fora desse teste porque o adaptador deixa a batida sem entrada fora da lista de períodos. `app/ponto/motor_calculo_v2.py:1247,1272–1275` · `app/ponto/turnos.py:241–249`

   Em C, `aplicar_tolerancia` testa `if _de is not None and _de > TOLERANCIA_CONFORMIDADE_MIN:` e repete a comparação para `_ds`. A constante vale **10**, então o filtro opera em cada ponta. `app/ponto/motor_calculo_v2.py:60,2340,2395–2399`

2. **DIVERGÊNCIA.** A L-093 diz que “`atraso + saida antecipada` do DIA nunca passam de `(previsto do dia - trabalhado do dia)`”. Ela define o teto aritmético do desconto. A referência a **5 min por marcação e 10 min no dia** aparece no código como **Art. 58, § 1º**, em `app/ponto/calculador/periodo.py:149–153`. `app/docs/LEIS.md:111`

3. **C tem fonte existente, sem constante nova.** `REGUA_LEGAL` já declara `tolerancia_marcacao_min = 5` e `tolerancia_dia_min = 10`. C pode ler essas duas chaves do piso legal. Os campos cadastráveis de CCT ainda estão em `SEM_EFEITO_NO_CALCULO`. `app/core/regua_cct.py:39–51,72–89`

4. **B tem dado existente, sem juiz novo.** O motor já retém os turnos julgados em `self._turnos_juiz_calc`. `datas_saida_orfa` extrai deles o `data_turno` quando existe saída sem entrada, e `datas_em_aberto_de` já incorpora essa lista. A guarda pode consumir esse resultado. O calculador também reutiliza a guarda, por um contexto que hoje recebe previsto e ausências. `app/ponto/motor_calculo_v2.py:2726–2729,2783–2784` · `app/ponto/turnos.py:241–252` · `app/ponto/services/dia_decidido.py:351–360` · `app/ponto/calculador/regras.py:114–123,274–282`

5. **Os dois B e os três C do V3 [nao verificado].** O relato c39 dá um exemplo por classe e remete a `x_classifica_c38.md`. O placar c39 lista cinco casos A. `x_r_c39.md:5–6` · `x_classifica_c39.md:1,7–11`  
   **Se algum dos cinco toca competência exportada [nao verificado].** Na cópia, `GUARDA_COMPETENCIA` lista apenas **09/2026** e atua nas empresas que exportaram a competência. `app/ponto/services/fechamento.py:29–53,747–749`

6. **`bin/sombra.sh --cobre INI FIM` existe.** O comando verifica se o carimbo da sombra cobre o período. Cobertura efetiva e DIFF desta árvore antes do opus final [nao verificado]. `bin/sombra.sh:9,219–234,596`

**Veredito final: DIVERGE no item 2.** O aval atribui o 5/10 à L-093, que define o teto do desconto. O item 5 segue [nao verificado]. A conferência foi estática na cópia local. A identidade Git dos SHAs `2f3ae5bd2` e `0cf69a849` ficou [nao verificado]. `app/docs/LEIS.md:111` · `app/ponto/calculador/periodo.py:149–153`

## 12/12 05:23 · sessao 9deb0bc6493e · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: confirmar cortes e exportações dos vínculos e ampliar o ! para a apuração diária e o transporte do sinal B | onde: app/ponto/motor_calculo_v2.py:1247,2395

**VEREDITO: DIVERGE no item (2) do 2120 quanto ao alcance da execução.** Os cinco casos estão identificados, a GUARDA está fora do alcance deles e os dois juízes existem. A autorização restrita aos dois pontos do motor é insuficiente para a correção completa. `x_aval.txt:2,5`, `app/ponto/motor_calculo_v2.py:1247,1332–1350,2395–2399`, `app/ponto/calculador/regras.py:112–123,274–282`.

## 1. Os cinco V3 e suas competências

**CONFERE a identidade dos cinco casos contratuais.** O 2120 identifica os casos medidos pela c39 como os cinco V3. A c39 remete às classes B e C da classificação c38, com os mesmos exemplos de 98,22 e 16,75 min. `x_aval.txt:2`, `x_x_confere_c40_x_r_c39.md:1,5–6`, `x_x_classifica_c38.md:18–19`.

A função real `competencia_do_fato` delega a `competencias_do_intervalo`, que utiliza o mês e o ano do fim de `janela_atual`. O corte vem de `Empresa.dia_inicio_competencia`, limitado a 2–28, com padrão 21. `app/ponto/services/fechamento.py:1917–1927`, `app/ponto/services/dia_pago.py:748–765`, `app/ponto/janelas.py:36–45,48–75`, `app/colaboradores/models.py:46`.

Conferi em memória os 27 cortes possíveis pelas funções da cópia, considerando 2026 como hipótese para as datas dos anexos. O ano individual dos registros está [nao verificado].

| Caso | Pontualidade depois → esperada (min) | Competência com corte 21 | Competência por corte efetivo | GUARDA | Exportada |
|---|---:|---|---|---|---|
| B col218 × 21/11 | 321,78 → 0 | 12/2026 | 2–21 → 12, 22–28 → 11 | Não | [nao verificado] |
| B col218 × 30/11 | 328,99 → 0 | 12/2026 | 2–28 → 12 | Não | [nao verificado] |
| C col1031 × 27/11 | 11,62 → 16,75 | 12/2026 | 2–27 → 12, 28 → 11 | Não | [nao verificado] |
| C col416 × 22/11 | 28,92 → 36,43 | 12/2026 | 2–22 → 12, 23–28 → 11 | Não | [nao verificado] |
| C col788 × 24/11 | 16,82 → 20,81 | 12/2026 | 2–24 → 12, 25–28 → 11 | Não | [nao verificado] |

Fontes da tabela — `x_x_classifica_c38.md:18–19`, `app/ponto/janelas.py:36–45,62–75`, `app/ponto/services/fechamento.py:39–53,1925–1927`.

- **GUARDA — conferida para os cinco.** A única linha ativa é `(9, 2026)`. Nenhum corte possível coloca esses dias em setembro. A proteção efetiva exige também exportação vigente. `app/ponto/services/fechamento.py:39–53,1866–1878`.
- **Competência efetiva — parcialmente conferida.** Existe registro histórico de corte 21 nas sete empresas da sombra para a competência 10. A manutenção desse corte nos vínculos da c39 está [nao verificado]. Apenas 30/11 determina dezembro independentemente do corte. `app/docs/RELATO-ARQUIVO.md:52356`, `app/ponto/janelas.py:36–45,62–63`.
- **Exportação — [nao verificado] nos cinco.** O juiz `competencia_entregue` exige a exportação vigente, sem invalidação, da respectiva empresa e competência. Os anexos não fornecem essas triplas nem os registros de exportação. `app/folha/export.py:661–675,685–699`, `x_x_classifica_c38.md:18–19`.

## 2. B — saída órfã e encanamento mínimo

**CONFERE a fonte. DIVERGE a suficiência de `:1247` isolada.**

O pareador já forma o turno com saída e sem entrada. `datas_saida_orfa` apenas seleciona os `data_turno` desses turnos. Inclusive a saída órfã noturna recebe o dia decidido pelo juiz. `app/ponto/turnos.py:241–252,292–305,1527–1528`.

O motor já obtém os turnos e os conserva em `self._turnos_juiz_calc`. A lista de datas é publicada pelo espelho, enquanto a guarda do motor consulta somente `turno_aberto`. `app/ponto/motor_calculo_v2.py:2726–2729,2783–2784,1247`, `app/ponto/services/espelho.py:356–371`.

### Encanamento mínimo proposto

1. **Motor:** obter uma única vez as datas mediante `datas_saida_orfa(self._turnos_juiz_calc)` e conservar o sinal do dia nos períodos correspondentes. Ampliar `_aberto` em `:1247` para consultar esse sinal. Reutilizar integralmente o ramo que zera atraso e antecipação e preserva o trabalho comprovado. `app/ponto/motor_calculo_v2.py:202–208,241,1194–1202,1247,1272–1285,2783`.
2. **Alimentação:** transportar o sinal junto às pontas já agrupadas pelo dia da jornada. O período fechado continua fechado, preservando os 98,22 e 91,01 min dos dois B. `app/ponto/calculador/alimentacao.py:248–269,311–326,608–612`, `x_x_classifica_c38.md:18`.
3. **V3:** conservar o sinal ao reconstruir as tuplas e entregá-lo a `pontualidade_do_dia`. `app/ponto/calculador/periodo.py:458–470,605–606,812–817`.
4. **Regra compartilhada:** fazer `_PeriodoPontualidade` transportar o sinal até a mesma guarda do motor. Assim `_ContextoPontualidade` continua dispensando os turnos completos e qualquer novo pareamento. `app/ponto/calculador/regras.py:112–123,160–174,222,274–282`, `app/ponto/tests/test_fronteira_pontualidade_completa.py:68–78,92–98`.

**Sim, toca arquivos fora do motor.** Essa proposta alcança `calculador/alimentacao.py`, `calculador/periodo.py` e `calculador/regras.py`. Os períodos já atravessam a composição de fatias do fechamento. `app/ponto/services/fechamento.py:118–124,419–439`.

Uma alternativa com campo novo em `ResultadoMes` exigiria também declarar sua composição em `fechamento.py`. O transporte pelo período evita essa alteração e mantém `GUARDA_COMPETENCIA` intocada. `app/ponto/motor_calculo_v2.py:285–310`, `app/ponto/services/fechamento.py:118–124,423–439`.

## 3. C — régua 5/10

**CONFERE a fonte, sem constante nova.** `REGUA_LEGAL` já fornece `tolerancia_marcacao_min = 5` e `tolerancia_dia_min = 10`. `app/core/regua_cct.py:39–46`.

**DIVERGE a suficiência de `:2395` isolada.** Hoje as duas pontas passam individualmente pelo filtro fixo de 10 min. O teto diário recebe os números já filtrados. `app/ponto/motor_calculo_v2.py:60–61,2359–2365,2395–2399,1332–1350`.

O caso decisivo é **col788 × 24/11**. Trocar somente 10 por 5 ainda descartaria a saída de 3,9967 min. Com os desvios brutos de 16,8166 e 3,9967, a soma diária ultrapassa 10 e alcança os 20,81 min classificados. `x_x_classifica_c38.md:19`.

A correção precisa conservar os desvios brutos, aplicar a régua por marcação e pelo conjunto do dia antes do teto L-093 e preservar a idempotência das chamadas. Há arredondamento antecipado no caminho compartilhado e reaplicação do teto nos motores Partido e Comercial. `app/ponto/motor_calculo_v2.py:1194–1202,1286–1298,1332–1358,1364–1368,2597–2606,3139,3503–3506,3615,3956`.

## 4. Contradições adicionais do vivo

- **Testes antigos ainda exigem a regra anterior.** F9 e V3-F9 esperam zero para sete minutos de atraso. O teste F0 exige que o motor continue lendo `TOLERANCIA_CONFORMIDADE_MIN`. Esses contratos de teste precisam acompanhar a mudança aprovada. `app/ponto/tests/test_o280_bateria_da_lei.py:3444–3447,4102–4103`, `app/ponto/tests/test_f0_conformidade.py:147–161`.
- **O aval anterior da tolerância já substituiu a decisão F0.** A fatia posterior prevê leitura pelo cadastro sindical e piso legal 5/10. O item (2) atual especifica expressamente `REGUA_LEGAL` para a c40. `app/docs/PROMPTS.md:3635`, `x_aval.txt:2,5`.

**Conclusão — DIVERGE para liberar a execução no alcance literal do item (2).** Os dois bloqueios são a confirmação das competências efetivas e exportações ausentes do raspado e a insuficiência do `!` limitado a `:1247` e `:2395` para transportar B e julgar C diariamente. A identidade dos cinco casos e a ausência de interseção com a GUARDA estão conferidas. `x_aval.txt:2,5`, `app/ponto/services/fechamento.py:39–53`, `app/ponto/motor_calculo_v2.py:1247,1332–1350,2395–2399`.

Nenhum arquivo criado, editado ou apagado. Execução da correção e bateria de testes [nao verificado]. [nao verificado]

## 12/12 05:20 · sessao a7f2ef93d38e · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 1 | proximo: obter vínculo/empresa e verificar as cinco competências | onde: app/ponto/services/fechamento.py:1925

**DIVERGE no item (2), subitem 1:** a cópia contém as datas e os códigos `colNN`, mas não os vínculos ou a empresa necessários para calcular as competências dos cinco fatos. A função real `competencia_do_fato` delega a `competencias_do_intervalo` usando a empresa do colaborador; por isso, as competências de cada caso e se coincidem com a guarda ou com competência exportada ficam **[nao verificado]**. A guarda tem entrada para 09/2026 e só protege empresas que exportaram aquela competência; não há dado para saber se algum dos cinco casos cai nela. `app/ponto/services/fechamento.py:39–49, 1872–1878, 1896–1929`

Casos fornecidos: B `col218 × 21/11` e `30/11`; C `col1031 × 27/11`, `col416 × 22/11` e `col788 × 24/11`. Para cada um, competência pela função real: **[nao verificado]**; linha na guarda ou exportada: **[nao verificado]**. `x_x_classifica_c38.md` (anexo fornecido, sem caminho/linha verificável na cópia)

**B — encanamento mínimo:** `calcular_mes` já guarda os turnos calculados em `self._turnos_juiz_calc`. `datas_saida_orfa` recebe esses turnos e retorna os dias julgados como saída órfã. Para a guarda em `:1247` usar o resultado sem novo pareamento, é preciso passar os dias da instância do motor ao `_ContextoPontualidade` e incorporar esse sinal ao teste de dia aberto; hoje o contexto recebe `previsto_min`, ausências e parciais, mas não turnos nem datas de saída órfã. Isso toca `app/ponto/calculador/regras.py`, fora do motor, além do caminho no motor que alimenta o contexto. `app/ponto/motor_calculo_v2.py:1247, 2783`; `app/ponto/turnos.py:241–252`; `app/ponto/calculador/regras.py:90–123, 274–282`

**C — tolerância:** os valores já existem em `REGUA_LEGAL`: `tolerancia_marcacao_min = 5` e `tolerancia_dia_min = 10`. Há, portanto, fonte no código para ler 5/10 sem criar constante nova. O filtro atual em `:2395` usa tolerância fixa de 10 minutos por ponta; o dado não mostra uma implementação revisada nem que ela leia `REGUA_LEGAL`. `app/core/regua_cct.py:45–46`; `app/ponto/motor_calculo_v2.py:2395–2399`

**Algo no aval contradito pelo vivo?** O caminho B descrito no item (2) não está completo: `_ContextoPontualidade` não recebe os turnos do juiz nem suas datas de saída órfã, então apenas alterar a guarda do motor não basta para esse caminho. `app/ponto/calculador/regras.py:90–123, 274–282`; `x_aval.txt` (anexo fornecido, sem caminho/linha verificável na cópia)

## 12/12 05:19 · sessao 1efe18b51fc2 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: obter corte das empresas e estado de exportacao dos cinco casos | onde: app/ponto/services/fechamento.py:1925

**DIVERGE para liberar a execução do item (2):** os cinco pares foram identificados no dado fornecido, mas a competência efetiva e a exportação de cada empresa continuam [nao verificado]. O código resolve a competência pelo ciclo da empresa, e a guarda só protege empresas com exportação vigente em competência listada; não há dados suficientes para completar essa conferência. [app/ponto/services/fechamento.py:1925](app/ponto/services/fechamento.py#L1925), [app/ponto/services/fechamento.py:1866](app/ponto/services/fechamento.py#L1866).

1. **Cinco casos e competência.** O anexo fornecido identifica exatamente dois pares B e três C como os medidos pela c39; o vínculo independente desses pares com os logs da c39 é [nao verificado]. A referência ao anexo é `x_x_classifica_c38.md`, classe B e classe C [nao verificado: o anexo foi fornecido no texto, sem numeração de linhas].

| Caso fornecido | Competência possível em 2026, conforme o corte | Linha na guarda | Exportação efetiva |
|---|---|---|---|
| B: col218 × 21/11 | 11/2026 ou 12/2026; efetiva [nao verificado] | Nenhuma das duas [app/ponto/services/fechamento.py:39](app/ponto/services/fechamento.py#L39) | [nao verificado] |
| B: col218 × 30/11 | 12/2026 | Não [app/ponto/services/fechamento.py:39](app/ponto/services/fechamento.py#L39) | [nao verificado] |
| C: col1031 × 27/11 | 11/2026 ou 12/2026; efetiva [nao verificado] | Nenhuma das duas [app/ponto/services/fechamento.py:39](app/ponto/services/fechamento.py#L39) | [nao verificado] |
| C: col416 × 22/11 | 11/2026 ou 12/2026; efetiva [nao verificado] | Nenhuma das duas [app/ponto/services/fechamento.py:39](app/ponto/services/fechamento.py#L39) | [nao verificado] |
| C: col788 × 24/11 | 11/2026 ou 12/2026; efetiva [nao verificado] | Nenhuma das duas [app/ponto/services/fechamento.py:39](app/ponto/services/fechamento.py#L39) | [nao verificado] |

`competencia_do_fato` delega à janela da empresa e usa o mês e ano do fim dessa janela; o corte é limitado a 2–28, com 21 como padrão. Assim, nenhum desses dias pode cair em 09/2026, que é a única linha da guarda na cópia. Usar 21 como corte efetivo de qualquer um deles sem o cadastro seria [nao verificado]. [app/ponto/services/fechamento.py:1896](app/ponto/services/fechamento.py#L1896), [app/ponto/services/dia_pago.py:748](app/ponto/services/dia_pago.py#L748), [app/ponto/janelas.py:48](app/ponto/janelas.py#L48), [app/ponto/services/fechamento.py:39](app/ponto/services/fechamento.py#L39).

2. **B — encanamento.** No motor, os turnos já calculados são guardados em `self._turnos_juiz_calc`; `datas_saida_orfa` extrai deles as datas do juiz. A guarda de `:1247` pode combinar a condição existente com a presença de `dia` nessa lista, preservando o tratamento que zera apenas a pontualidade. [app/ponto/motor_calculo_v2.py:2726](app/ponto/motor_calculo_v2.py#L2726), [app/ponto/motor_calculo_v2.py:2783](app/ponto/motor_calculo_v2.py#L2783), [app/ponto/turnos.py:241](app/ponto/turnos.py#L241), [app/ponto/motor_calculo_v2.py:1247](app/ponto/motor_calculo_v2.py#L1247).

No caminho V3 isso **exige arquivo fora do motor**: levar os turnos já disponíveis, ou as datas extraídas deles, pelo chamador de `pontualidade_do_dia` até `_ContextoPontualidade`, para que o método emprestado encontre o mesmo sinal. Hoje esse contexto não o recebe, e o chamador V3 passa apenas os pares e demais parâmetros mostrados. A origem exata desses turnos no chamador V3 e a lista completa de arquivos necessários ao encanamento ainda são [nao verificado]. [app/ponto/calculador/periodo.py:458](app/ponto/calculador/periodo.py#L458), [app/ponto/calculador/regras.py:117](app/ponto/calculador/regras.py#L117), [app/ponto/calculador/regras.py:177](app/ponto/calculador/regras.py#L177), [app/ponto/calculador/regras.py:274](app/ponto/calculador/regras.py#L274).

3. **C — régua 5/10.** `REGUA_LEGAL` já fornece 5 por marcação e 10 no dia; nenhuma constante nova é necessária. O código atual filtra cada ponta com a constante 10 antes de o teto receber a soma. Para aplicar também o limite diário, é necessário preservar os desvios até a avaliação do dia; alterar somente o número em `:2395` não realiza a regra diária. [app/core/regua_cct.py:39](app/core/regua_cct.py#L39), [app/ponto/motor_calculo_v2.py:60](app/ponto/motor_calculo_v2.py#L60), [app/ponto/motor_calculo_v2.py:2359](app/ponto/motor_calculo_v2.py#L2359), [app/ponto/motor_calculo_v2.py:2395](app/ponto/motor_calculo_v2.py#L2395), [app/ponto/motor_calculo_v2.py:1332](app/ponto/motor_calculo_v2.py#L1332).

4. **Contradição com o aval.** A necessidade de alimentar o contexto V3 não contradiz a instrução de ler o juiz já calculado, mas impede uma cura restrita à expressão de `:1247`. A identificação dos pares é compatível com o anexo fornecido; a condição sobre competências e exportações permanece pendente, não demonstrada como contraditória. [app/ponto/calculador/regras.py:117](app/ponto/calculador/regras.py#L117), [app/ponto/services/fechamento.py:1866](app/ponto/services/fechamento.py#L1866).

Nenhum arquivo foi criado ou alterado; o `r.md` solicitado foi apresentado nesta resposta.

## 12/12 05:18 · sessao 4b87d3f1ee21 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: confirmar os cortes e as exportações dos cinco pares e resolver o conflito com o contrato F0 | onde: app/ponto/services/fechamento.py:1922, app/ponto/tests/test_f0_conformidade.py:147

**DIVERGE no item (2) para liberar a execução.** Os anexos identificam os cinco V3 do aval, dois B e três C. A cópia permite excluir os cinco da `GUARDA_COMPETENCIA`. A exportação dos cinco e o corte efetivo de quatro deles ficam [nao verificado]. O 5/10 também conflita com dois testes que ainda exigem o comportamento F0. `x_aval.txt:2`, `x_x_classifica_c38.md:18–19`, `x_x_confere_c40_x_r_c39.md:5–6`, `app/ponto/services/fechamento.py:39–53,1874–1878`, `app/ponto/janelas.py:36–75`, `app/ponto/tests/test_f0_conformidade.py:147–161`, `app/ponto/tests/test_o280_bateria_da_lei.py:4098–4105`.

### Cinco casos e competência

`competencia_do_fato` passa `colaborador.empresa` a `competencias_do_intervalo`, que usa o mês e o ano do **fim** da janela da empresa. Avaliei a função da cópia com todos os cortes efetivos de 2 a 28, tomando as datas dos anexos como dias da jornada em novembro de 2026. O ano foi assumido, pois as linhas dos cinco casos trazem dia e mês [nao verificado]. `app/ponto/services/fechamento.py:1917–1927`, `app/ponto/services/dia_pago.py:748–765`, `app/ponto/janelas.py:22–45,48–75`, `x_x_classifica_c38.md:18–19`.

| V3 | Competência pela função real | Linha na guarda | Exportada |
|---|---|---|---|
| B · `col218 × 21/11` | **12/2026** com corte até 21; **11/2026** com corte de 22 a 28. Corte efetivo [nao verificado]. `x_x_classifica_c38.md:18`, `app/ponto/janelas.py:36–45` | Nenhuma. `app/ponto/services/fechamento.py:39–53` | [nao verificado] |
| B · `col218 × 30/11` | **12/2026** para qualquer corte efetivo. `x_x_classifica_c38.md:18`, `app/ponto/janelas.py:36–45` | Nenhuma. `app/ponto/services/fechamento.py:39–53` | [nao verificado] |
| C · `col1031 × 27/11` | **12/2026** com corte até 27; **11/2026** com corte 28. Corte efetivo [nao verificado]. `x_x_classifica_c38.md:19`, `app/ponto/janelas.py:36–45` | Nenhuma. `app/ponto/services/fechamento.py:39–53` | [nao verificado] |
| C · `col416 × 22/11` | **12/2026** com corte até 22; **11/2026** com corte de 23 a 28. Corte efetivo [nao verificado]. `x_x_classifica_c38.md:19`, `app/ponto/janelas.py:36–45` | Nenhuma. `app/ponto/services/fechamento.py:39–53` | [nao verificado] |
| C · `col788 × 24/11` | **12/2026** com corte até 24; **11/2026** com corte de 25 a 28. Corte efetivo [nao verificado]. `x_x_classifica_c38.md:19`, `app/ponto/janelas.py:36–45` | Nenhuma. `app/ponto/services/fechamento.py:39–53` | [nao verificado] |

Com o corte padrão 21, os cinco caem em **12/2026**. Em todas as combinações da tabela, a guarda devolve lista vazia. Já `competencia_entregue` consulta o TXT vigente por empresa, mês e ano. Os anexos fornecidos não trazem esse resultado para os cinco pares. `app/ponto/janelas.py:36–45,48–75`, `app/ponto/services/fechamento.py:39–53,1837–1845,1866–1878`, `app/folha/export.py:685–699`, `x_x_classifica_c38.md:18–19`.

### B · Encanamento mínimo

1. **`app/ponto/motor_calculo_v2.py`**. Logo após `:2783`, chamar uma vez o leitor existente `datas_saida_orfa(self._turnos_juiz_calc)` e carregar o conjunto também em `ResultadoMes`, disponível antes do teto de `:3139`. O leitor extrai `data_turno` dos turnos que o pareador já marcou como saída sem entrada. Em `:1247`, somar à condição existente a pertinência de `dia` ao conjunto. O ramo de `:1272–1285` já zera atraso e antecipação, preservando os minutos trabalhados. `app/ponto/motor_calculo_v2.py:285–310,1247,1272–1285,2726–2729,2783,3137–3142`, `app/ponto/turnos.py:241–252,1527–1528`.
2. **Fora do motor, tocar `app/ponto/calculador/alimentacao.py` e `app/ponto/calculador/regras.py`**. `rubricas_por_dia` já recebe o `ResultadoMes`. Passar o conjunto a `do_dia`, depois a `pontualidade_do_dia` e a `_ContextoPontualidade`, expondo ali o mesmo atributo que a guarda emprestada lê. Hoje o contexto recebe previsto e ausências, e o período sintético só sinaliza abertura quando `saida is None`. A lavratura do oráculo já entrega o resultado à alimentação. `app/ponto/calculador/alimentacao.py:423,612–641`, `app/ponto/calculador/regras.py:112–123,177,204–205,274–282,682–692,959–962`, `app/ponto/services/fechamento.py:1476–1487`.
3. **`app/ponto/calculador/periodo.py`** também precisa repassar o mesmo conjunto para cobrir a entrada V3 por `reler`. O resultado já está disponível nesse caminho. O repasse vai de `reler` a `pontualidade_no_dia` e daí ao mesmo `pontualidade_do_dia`. `app/ponto/calculador/periodo.py:428–470,537,594–606,812–817`.

### C · Régua legal e contratos vigentes

**CONFERE a fonte 5/10.** `REGUA_LEGAL` já oferece `tolerancia_marcacao_min = 5` e `tolerancia_dia_min = 10`. Hoje `:2395–2399` filtra cada ponta em 10 min e a soma de `:1335` recebe valores já filtrados. A mudança precisa preservar as variações brutas calculadas em `:2359–2365` até a decisão diária, antes do abatimento parcial e do teto L-093. O caso `col788` mostra por quê: **16,8166 + 3,9967 = 20,81 min**. `app/core/regua_cct.py:39–46`, `app/docs/CORTES.md:529`, `app/ponto/motor_calculo_v2.py:1286–1358,2359–2365,2395–2399`, `x_x_classifica_c38.md:19`.

**DIVERGE do contrato F0 vigente na cópia.** O teste F0 exige que o motor ainda consuma `TOLERANCIA_CONFORMIDADE_MIN`, e o F9 da V3 exige zero para 7 min de atraso. A troca direta para 5/10 exige revisar esses testes. Há impacto fora do motor também nos leitores que tratam o 10 como a tolerância da folha, entre eles o rótulo de consequência e o envelope do lote seguro. Assim, `:1247` e `:2395` identificam os pontos do defeito, mas o repasse do dado de B e a decisão diária de C exigem os demais pontos citados. `app/ponto/tests/test_f0_conformidade.py:147–161`, `app/ponto/tests/test_o280_bateria_da_lei.py:4098–4105`, `app/chamados/rotulos.py:125–139`, `app/chamados/services/validacao.py:1250–1253`, `app/ponto/motor_calculo_v2.py:1247,1286–1358,2395–2399`.

O hash foi tomado do enunciado. A identificação da cópia por `git rev-parse HEAD` ficou [nao verificado].

## 12/12 05:16 · sessao c35ac4de56dc · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: confirmar corte efetivo e exportacao vigente por empresa | onde: app/ponto/services/fechamento.py:1925

**DIVERGE para liberar o item (2).** Os anexos identificam os cinco V3 do contrato e o código exclui os cinco da `GUARDA_COMPETENCIA`. A competência exata de quatro pares e a exportação vigente dos cinco seguem [nao verificado]. `x_aval.txt:2`, `x_x_classifica_c38.md:18–19`, `app/ponto/janelas.py:36–63`, `app/ponto/services/fechamento.py:39–53,1840–1845,1917–1927`.

### 1. Casos e competências

**CONFERE a identidade pelo dado fornecido.** São os dois B e os três C da classificação. O relato c39 remete às duas classes e confirma os exemplos de **98,22 min** em B e **16,75 min** em C. A conferência independente com os logs originais da c39 fica [nao verificado]. `x_aval.txt:2`, `x_x_classifica_c38.md:18–19`, `x_x_confere_c40_x_r_c39.md:1,5–6`.

`competencia_do_fato` usa a empresa do vínculo e devolve mês e ano do fim da `janela_atual`. O corte efetivo fica entre 2 e 28, com padrão 21. A tabela usa as datas dos pares do anexo como dias da jornada. Com corte 21, todos caem em **12/2026**, na janela de 21/11 a 20/12. `app/ponto/services/fechamento.py:1917–1927`, `app/ponto/services/dia_pago.py:748–765`, `app/ponto/janelas.py:22–75`, `x_x_classifica_c38.md:18–19`.

| Caso V3 | Competência pelo corte efetivo | Linha na guarda | Exportação vigente |
|---|---|---|---|
| B · col218 × 21/11 | 11/2026 se corte 22–28. 12/2026 se corte 2–21. Efetiva [nao verificado]. | Fora | [nao verificado] |
| B · col218 × 30/11 | **12/2026** para todo corte válido. | Fora | [nao verificado] |
| C · col1031 × 27/11 | 11/2026 se corte 28. 12/2026 se corte 2–27. Efetiva [nao verificado]. | Fora | [nao verificado] |
| C · col416 × 22/11 | 11/2026 se corte 23–28. 12/2026 se corte 2–22. Efetiva [nao verificado]. | Fora | [nao verificado] |
| C · col788 × 24/11 | 11/2026 se corte 25–28. 12/2026 se corte 2–24. Efetiva [nao verificado]. | Fora | [nao verificado] |

A única linha da guarda é **09/2026**. A proteção exige também exportação vigente da empresa na competência; essa consulta passa por `competencia_entregue`. `app/ponto/services/fechamento.py:39–53,1840–1845,1866–1878`, `app/folha/export.py:661–672,685–696`.

### 2. B — CONFERE o desenho, com encanamento fora do motor

Em `calcular_mes`, logo após preencher `self._turnos_juiz_calc`, publicar em `ResultadoMes` o conjunto retornado por `datas_saida_orfa(self._turnos_juiz_calc)`. O leitor existente só coleta `data_turno` dos turnos que o juiz já marcou como saída sem entrada. Em **`:1247`**, acrescentar à condição `_aberto` a pertinência do dia a esse conjunto. O ramo existente em **`:1272–1285`** zera atraso e antecipada e preserva os minutos trabalhados. `app/ponto/motor_calculo_v2.py:286–310,1247,1272–1285,2726–2729,2783`, `app/ponto/turnos.py:241–252,1527–1528`.

O encanamento mínimo pode usar o próprio argumento `resultado` do teto. Em `calculador/periodo.py`, `reler` passa o sinal pela chamada de `pontualidade_no_dia`. Em `calculador/regras.py`, `pontualidade_do_dia` coloca o sinal no `_Resultado` que entrega ao teto emprestado. Isso resolve a lacuna de `_ContextoPontualidade` mantendo a mesma decisão em `:1247`. O outro leitor do teto, `regras.do_dia`, recebe o mesmo sinal de `calculador/alimentacao.py`, onde `rubricas_por_dia` já tem o `ResultadoMes`. Os arquivos de produção desse desenho são `motor_calculo_v2.py`, `calculador/periodo.py`, `calculador/regras.py` e `calculador/alimentacao.py`. `app/ponto/calculador/periodo.py:428–470,812–817`, `app/ponto/calculador/regras.py:112–123,177–205,274–294,957–962`, `app/ponto/calculador/alimentacao.py:423,612–641`.

### 3. C — CONFERE a fonte 5/10

`REGUA_LEGAL` já declara `tolerancia_marcacao_min = 5` e `tolerancia_dia_min = 10`. Em **`:2395–2399`**, o motor hoje descarta pontas de até 10 min, antes de reunir o dia. A mudança precisa conservar os desvios brutos de **`:2359–2365`** até avaliar os dois limites no agrupamento diário, antes do abatimento de parciais e do teto L-093. O `col788` demonstra a necessidade: a saída de **3,9967 min** entra na conta quando a variação diária passa de 10 min. `app/core/regua_cct.py:39–46`, `app/ponto/motor_calculo_v2.py:1194–1202,1286–1358,2359–2365,2395–2399`, `x_x_classifica_c38.md:19`.

### 4. Divergência no vivo

O F9 da bateria V3 ainda exige **zero para 7 min de atraso**, pela régua de 10 min hoje usada pelo motor. Essa expectativa diverge do 5/10 prescrito pelo aval e precisa acompanhar C. Em B, uma edição literal só em **`:1247`** deixa a V3 sem o sinal. Os dois pontos são compatíveis com o desenho do aval quando o construtor inclui o encanamento e a expectativa do teste. `x_aval.txt:2,5`, `app/ponto/tests/test_o280_bateria_da_lei.py:4086–4108`, `app/ponto/motor_calculo_v2.py:1247,2395–2399`, `app/ponto/calculador/regras.py:274–294`.

SHA da cópia e resultados de RED, verde e mutantes [nao verificado]. [nao verificado]

_12522 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
