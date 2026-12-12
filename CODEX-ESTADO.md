# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 05:13** · publicado em **12/12/2026 05:13** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 05:13 · sessao 4544bd143bb4 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: recuperar a classificacao c38 dos cinco casos V3 e comparar com a main 0cf69a849 | onde: x_confere_c40_x_r_c39.md:5–6

## 1. B — CONFERE

A guarda atual é `_aberto = any(getattr(p, 'turno_aberto', False) for p in ps)`. Quando `_aberto or _nulo`, zera atraso e saída antecipada. `app/ponto/motor_calculo_v2.py:1247,1272–1275`.

O juiz existente é `parear_turnos`, chamado por `turnos_de_batidas`. Ele representa a saída órfã com `entrada=None`. A função `datas_saida_orfa` extrai o `data_turno` desses turnos. `app/ponto/turnos.py:241–252,1203,1527–1528,1552–1570`.

O motor já calcula e conserva esses turnos em `self._turnos_juiz_calc` antes de aplicar o teto. **Pode consumir `datas_saida_orfa` sem novo pareamento ou juiz.** A lista de datas ainda precisa ser obtida pelo leitor existente. `app/ponto/motor_calculo_v2.py:976–991,2726–2729,2783–2784,3137–3139`.

Ressalva de implementação: `_ContextoPontualidade` também utiliza essa guarda e não inicializa `_turnos_juiz_calc`. `app/ponto/calculador/regras.py:112–123,274–282`.

## 2. C — CONFERE

| Chave de `REGUA_LEGAL` | Valor | Fonte |
|---|---:|---|
| `tolerancia_marcacao_min` | 5 min | `app/core/regua_cct.py:45` |
| `tolerancia_dia_min` | 10 min | `app/core/regua_cct.py:46` |

A referência interna é **CLT art. 58, § 1º**, expressamente registrada em `app/docs/CORTES.md:529` e `app/ponto/motor_calculo_v2.py:53`.

A leitura direta de `REGUA_LEGAL` dispensa constante nova. Atualmente, o motor descarta individualmente desvios de até 10 minutos nas duas pontas. `app/core/regua_cct.py:39–52`, `app/ponto/motor_calculo_v2.py:60–61,2395–2399`.

**Ressalva de escopo.** Alterar exclusivamente a linha 2395 não implementa o julgamento diário completo. A saída também é filtrada na 2397, e o teto recebe valores previamente filtrados. `app/ponto/motor_calculo_v2.py:1332–1350,2359–2365,2395–2399,2595–2606,3503–3506`.

A divergência anterior sobre L-093 está superada pelo aval novo. L-093 rege o teto aritmético do desconto. `x_aval.txt:1`, `app/docs/LEIS.md:111`.

## 3. Cinco casos V3 — BLOQUEIA

O relatório c39 informa dois B e três C, exemplifica 98,22 e 16,75 minutos e remete a `x_classifica_c38.md`. A identificação individual dos cinco casos e suas competências permanece [nao verificado]. `x_confere_c40_x_r_c39.md:1,5–6`.

Localizei os seguintes testes relacionados, **sem comprovação de que sejam os cinco do contrato** [nao verificado]. [nao verificado]

| Classe relacionada | Caso | Competência da fixture | Arquivo:linha |
|---|---|---|---|
| B | `test_RED_o_dia_da_saida_orfa_esta_em_datas_em_aberto` | 10/2026 | `app/ponto/tests/test_saida_orfa_dia_em_aberto.py:29–30,91–99` |
| B | `test_RED_a_palavra_do_dia_e_em_aberto_e_o_parcial_continua` | 10/2026 | `app/ponto/tests/test_saida_orfa_dia_em_aberto.py:29–30,101–104` |
| C | `test_v3_F9_a_tolerancia_e_o_teto_pelo_juiz_IMPORTADO` | 09/2026 | `app/ponto/tests/test_o280_bateria_da_lei.py:4086–4108` |
| C | `test_i26_A2_as_duas_pontas_DENTRO_da_tolerancia` | 09/2026 | `app/ponto/tests/test_o280_bateria_da_lei.py:5670–5676` |
| C | `test_i26_B3_a_fronteira_da_tolerancia_nos_DOIS_lados` | 09/2026 | `app/ponto/tests/test_o280_bateria_da_lei.py:5753–5766` |

Os três testes C relacionados preservam expectativas da tolerância antiga. A bateria utiliza corte 21 e datas entre 01 e 20/09/2026. `app/ponto/tests/test_o280_bateria_da_lei.py:1139–1140,1280–1286,4102–4103,5673–5676,5761–5766`.

A `GUARDA_COMPETENCIA` contém somente `(9, 2026)`, com proteção condicionada à exportação vigente da empresa. `app/ponto/services/fechamento.py:39–53,747–749,1866–1878`.

Incidência dos cinco casos reais sobre a guardada ou outra competência exportada [nao verificado].

## 4. Comparação com a main — BLOQUEIA

| Linha | Texto na cópia | Igual à main `0cf69a849` |
|---|---|---|
| `app/ponto/motor_calculo_v2.py:1247` | `_aberto = any(getattr(p, 'turno_aberto', False) for p in ps)` | [nao verificado] |
| `app/ponto/motor_calculo_v2.py:2395` | `if _de is not None and _de > TOLERANCIA_CONFORMIDADE_MIN:` | [nao verificado] |

A cópia não apresenta histórico Git utilizável para comparar os commits [nao verificado]. [nao verificado]

## Veredito final — DIVERGE, item (2)

**B e C conferem quanto às fontes existentes e aos Proibidos.** O aval corrigiu a atribuição do 5/10. `x_aval.txt:1`, `app/ponto/turnos.py:241–252`, `app/core/regua_cct.py:39–52`, `app/docs/CORTES.md:529`.

A liberação integral permanece bloqueada pelos cinco casos sem identificação comprovada e pela comparação pendente com a main. `x_confere_c40_x_r_c39.md:5–6`, [nao verificado].

**Volta ao chat sem executar**, conforme `x_aval.txt:1`. Nenhum arquivo criado, editado ou apagado.

## 12/12 05:11 · sessao 20623608bb83 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | proximo: retomar a conferência do item 2 e localizar os cinco casos V3 | onde: app/ponto/motor_calculo_v2.py:1247

**Veredito: DIVERGE — itens 1 e 2.**

1. **B:** a guarda lê `turno_aberto` dos períodos em `motor_calculo_v2.py:1247`; essa linha não lê `datas_saida_orfa`. A função que obtém essas datas dos turnos julgados existe em `turnos.py:241–252`. Portanto, o vivo não confirma que a guarda possa ler ali o resultado do juiz sem derivá-lo de novo. `app/ponto/motor_calculo_v2.py:1247`; `app/ponto/turnos.py:241–252`.

2. **C:** `REGUA_LEGAL` contém tolerâncias de 5 minutos por marcação e 10 por dia em `regua_cct.py:39–46`, mas o filtro vivo compara com `TOLERANCIA_CONFORMIDADE_MIN` em `motor_calculo_v2.py:2395–2398`. A linha não lê essas chaves. A citação de CLT art. 58, § 1º para essas tolerâncias é [nao verificado] no código consultado; o anexo anterior aponta outra referência legal para L-093, mas isso não confirma a fonte das tolerâncias. `app/core/regua_cct.py:39–46`; `app/ponto/motor_calculo_v2.py:2395–2398`; `app/docs/LEIS.md:111`.

3. Os cinco casos V3, seus nomes e competências são [nao verificado]. A informação do anexo anterior de que há exemplos B e C não localiza os cinco casos; os caminhos pesquisados não forneceram essa lista. `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:9`; `app/docs/PROMPTS.md:2900–2901`.

4. A identidade desta cópia como commit `2f3ae5bd2` e a comparação textual com `main` são [nao verificado]: o diretório consultado não tem metadados Git. O vivo contradiz o aval nos itens 1 e 2: a guarda mostrada não lê `datas_saida_orfa`, e o filtro mostrado usa a constante de conformidade, não `REGUA_LEGAL`. `app/ponto/motor_calculo_v2.py:1247,2395–2398`.

Arquivos e linhas que o construtor tocará, caso prossiga: [nao verificado].

## 12/12 05:10 · sessao eadba945a866 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: obter os cinco casos V3 e a base main para concluir a conferencia | onde: app/ponto/motor_calculo_v2.py:1247

**Veredito: [nao verificado].** B e C são compatíveis com o aval nos pontos conferidos, e a divergência por L-093 apontada no parecer anterior não procede. Porém, não foi possível localizar os cinco casos V3 nem comparar os trechos com a main; portanto, não há base para declarar **CONFERE** ou afirmar uma divergência do aval nesses pontos. [app/ponto/motor_calculo_v2.py:1247, app/ponto/motor_calculo_v2.py:2395; anexo `x_aval.txt`, dado fornecido; não localização e comparação: nao verificado]

1. **B — juiz existente.** A guarda lê `turno_aberto` dos períodos e zera a pontualidade se o dia estiver aberto ou nulo. O cálculo obtém turnos de `_turnos_do_juiz`, guarda-os em `self._turnos_juiz_calc` e depois chama o teto. `datas_saida_orfa(turnos)` extrai as datas dos turnos já julgados que têm saída sem entrada. Assim, a guarda pode usar essa função sobre os turnos já disponíveis, sem novo pareamento; a lista de datas não está previamente materializada nesse ponto do motor. [app/ponto/motor_calculo_v2.py:1247, app/ponto/motor_calculo_v2.py:1272, app/ponto/motor_calculo_v2.py:2726, app/ponto/motor_calculo_v2.py:2783, app/ponto/motor_calculo_v2.py:3139; app/ponto/turnos.py:241]

2. **C — régua existente.** `REGUA_LEGAL` contém `tolerancia_marcacao_min = 5` e `tolerancia_dia_min = 10`; a referência interna cita CLT art. 58, § 1º, para 5 por marcação e 10 no dia. As chaves podem ser lidas sem criar constante, mas hoje estão declaradas como sem efeito no cálculo. O filtro atual usa 10 por ponta; aplicar também o limite diário exige conservar os desvios até a avaliação do dia, e não apenas trocar o limiar da linha 2395. [app/core/regua_cct.py:39, app/core/regua_cct.py:72; app/docs/CORTES.md:529; app/ponto/motor_calculo_v2.py:60, app/ponto/motor_calculo_v2.py:2359, app/ponto/motor_calculo_v2.py:2395, app/ponto/motor_calculo_v2.py:1332]

3. **Cinco casos V3.** Arquivo de contrato, nomes e competência de cada um: **[nao verificado]**. Também fica **[nao verificado]** se algum é de 09/2026 ou de outra competência exportada. A cópia coloca 09/2026 em `GUARDA_COMPETENCIA`; isso não identifica a competência dos casos nem comprova seu estado de exportação. [app/ponto/services/fechamento.py:39]

4. **Main e parecer anterior.** Os textos vivos são `_aberto = any(getattr(p, 'turno_aberto', False) for p in ps)` e `if _de is not None and _de > TOLERANCIA_CONFORMIDADE_MIN:`. Sua igualdade com a main `0cf69a849` e a identidade Git da cópia ficam **[nao verificado]**: a consulta Git informou que a cópia não é um repositório. [app/ponto/motor_calculo_v2.py:1247, app/ponto/motor_calculo_v2.py:2395; identidade e comparação: nao verificado]

   O aval literal fornecido atribui o 5/10 à CLT, não à L-093. A L-093 trata do teto aritmético da pontualidade; logo, a divergência atribuída ao aval no parecer anterior não se sustenta. [anexo `x_aval.txt` e anexo `x_confere_c40_r.md`, dados fornecidos; app/docs/LEIS.md:111; app/docs/CORTES.md:529]

Nenhum arquivo foi criado, editado ou apagado. **[nao verificado]**

## 12/12 05:10 · sessao aaedaff78289 · - · - · origem=Ronald (tmux)

Não localizei os cinco casos V3 de B e C nem suas competências; nomes, associação a 09/2026 e exportação ficam [nao verificado].

O teste relacionado de saída órfã descreve um caso de 15/10, mas sua inclusão entre os cinco está [nao verificado]. `app/ponto/tests/test_saida_orfa_dia_em_aberto.py:2-8`.

## 12/12 05:09 · sessao 13ff052ea788 · - · - · origem=Ronald (tmux)

A identidade Git da cópia e a comparação com a main `0cf69a849` ficam **[nao verificado]**: a cópia disponível não contém metadados Git, e os comandos de consulta retornaram “not a git repository”.

Na cópia, os textos são:

- `app/ponto/motor_calculo_v2.py:1247`: `_aberto = any(getattr(p, 'turno_aberto', False) for p in ps)`.
- `app/ponto/motor_calculo_v2.py:2395`: `if _de is not None and _de > TOLERANCIA_CONFORMIDADE_MIN:`.

O contrato histórico menciona competência 11 em diante e 09/10 somente por Pauta DP; isso não comprova a situação efetiva de exportação. `app/docs/BACKLOG.md:2863`.

## 12/12 05:09 · sessao bd0249598a7f · - · - · origem=Ronald (tmux)

Conferência de B e C enviada ao agente principal, com a distinção entre turnos já julgados e a lista de datas ainda não materializada no motor. `app/ponto/motor_calculo_v2.py:2726`, `app/ponto/motor_calculo_v2.py:2783`, `app/ponto/turnos.py:241`.

## 12/12 05:09 · sessao 3e7a72428333 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | proximo: confirmar o escopo do 5/10 diário e obter a matriz dos cinco casos V3 e a referência do main | onde: app/ponto/motor_calculo_v2.py:2395

**DIVERGE no item (2), C, quanto ao escopo do `!`.** A régua legal existe e pode ser lida diretamente. O ponto liberado recebe um par por chamada. Aplicar o limite de 10 min ao dia inteiro exige preservar os desvios brutos até a apuração diária, que hoje soma valores já filtrados. O aval nomeia `:1247` e `:2395`, e o próprio c39 descreve a necessidade dessa apuração diária. `x_aval.txt:1`, `x_confere_c40_x_r_c39.md:6`, `app/ponto/motor_calculo_v2.py:2340`, `app/ponto/motor_calculo_v2.py:2359`, `app/ponto/motor_calculo_v2.py:2395`, `app/ponto/motor_calculo_v2.py:2597`, `app/ponto/motor_calculo_v2.py:1335`

1. **B — fonte confirmada.** Em `:1247`, `_aberto = any(getattr(p, 'turno_aberto', False) for p in ps)`. A guarda zera atraso e saída antecipada quando `_aberto or _nulo`. O juiz é `parear_turnos`, chamado pelo motor via `turnos_de_batidas`. Ele forma a saída órfã com `entrada=None`, e `calcular_mes` guarda os turnos em `self._turnos_juiz_calc` antes de chamar a guarda. No motor, o dado disponível é a lista de turnos julgados. A guarda pode usar a função existente `datas_saida_orfa` para ler o `data_turno` dessas saídas, sem reparear nem criar juiz. A lista pronta `resumo['datas_saida_orfa']` é publicada pelo espelho. `app/ponto/motor_calculo_v2.py:1247`, `app/ponto/motor_calculo_v2.py:1272`, `app/ponto/motor_calculo_v2.py:991`, `app/ponto/motor_calculo_v2.py:2726`, `app/ponto/motor_calculo_v2.py:2783`, `app/ponto/motor_calculo_v2.py:3139`, `app/ponto/turnos.py:1528`, `app/ponto/turnos.py:1570`, `app/ponto/turnos.py:241`, `app/ponto/services/espelho.py:371`

2. **C — fonte e citação confirmadas.** `REGUA_LEGAL` já fornece `tolerancia_marcacao_min = 5` e `tolerancia_dia_min = 10`, sem necessidade de constante nova. A referência interna é **CLT art. 58, § 1º**. Na cópia, `:2395` e `:2397` ainda usam `TOLERANCIA_CONFORMIDADE_MIN = 10` para cada ponta. A L-093 limita o desconto a `max(0, previsto − trabalhado)`. A divergência de referência apontada no parecer anterior não se aplica ao aval literal de 21:10, que cita a CLT. `app/core/regua_cct.py:39`, `app/core/regua_cct.py:45`, `app/core/regua_cct.py:46`, `app/docs/CORTES.md:529`, `app/ponto/motor_calculo_v2.py:60`, `app/ponto/motor_calculo_v2.py:2395`, `app/ponto/motor_calculo_v2.py:2397`, `app/docs/LEIS.md:111`, `x_aval.txt:1`, `x_confere_c40_r.md:5`

3. **Cinco casos V3 — [nao verificado].** O c39 dá um exemplo B de **98,22 min** e um C de **16,75 min**. Arquivo de teste ou contrato, nome e competência de cada um dos dois B e dos três C [nao verificado]. A guarda lista **09/2026** e barra a escrita para empresas com exportação vigente nessa competência. Se algum dos cinco casos pertence à competência guardada ou a outra exportada [nao verificado]. `x_confere_c40_x_r_c39.md:5`, `x_confere_c40_x_r_c39.md:6`, `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:828`, `app/ponto/services/fechamento.py:1866`

4. **Comparação com `main` — [nao verificado].** Na cópia, `:1247` contém a guarda por `turno_aberto` e `:2395` contém `if _de is not None and _de > TOLERANCIA_CONFORMIDADE_MIN:`. O Git não reconheceu a cópia como repositório. A identidade do commit e a igualdade textual com `0cf69a849` ficam [nao verificado]. `app/ponto/motor_calculo_v2.py:1247`, `app/ponto/motor_calculo_v2.py:2395`

## 12/12 05:07 · sessao a5a345c698c4 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: conferir a lista dos cinco casos V3 e obter o motor do main 0cf69a849 | onde: x_aval.txt:1

1. **B — O juiz já classifica a saída órfã.** Em `:1247`, `_aberto = any(getattr(p, 'turno_aberto', False) for p in ps)`. A guarda zera atraso e saída antecipada quando `_aberto or _nulo`. `MotorBase.calcular_mes` já guarda em `self._turnos_juiz_calc` os turnos julgados por `turnos_de_batidas` → `parear_turnos`. `ponto.turnos.datas_saida_orfa` extrai o `data_turno` dos turnos com saída e sem entrada. B pode chamar esse leitor sobre os turnos já julgados, sem reparear nem repetir o predicado. A lista pronta é publicada no resumo do espelho. Para lê-la diretamente em `:1247`, seria preciso entregá-la à guarda. O contexto V3 também reutiliza a guarda e hoje recebe previsto e ausências. `app/ponto/motor_calculo_v2.py:976–991,1247,1272–1275,2726–2729,2783–2784,3137–3139`, `app/ponto/turnos.py:241–252,1552–1570`, `app/ponto/services/espelho.py:356–372`, `app/ponto/calculador/regras.py:112–123,274–282`.

2. **C — A fonte do 5/10 confere.** `REGUA_LEGAL` já fornece `tolerancia_marcacao_min = 5` e `tolerancia_dia_min = 10`. O aval cita **CLT art. 58, § 1º**, a mesma referência registrada no corte da casa. A L-093 trata do teto aritmético do desconto. A divergência apontada no laudo anterior veio de uma atribuição à L-093 que o aval literal não faz. C pode ler as duas chaves sem constante nova. Hoje `:2395` e `:2397` filtram cada ponta a 10 min, e a soma diária recebe os valores já filtrados. Aplicar o 5/10 completo exige levar os desvios brutos à avaliação do dia. `x_aval.txt:1`, `x_confere_c40_r.md:7,17`, `app/core/regua_cct.py:39–52`, `app/docs/CORTES.md:529`, `app/docs/LEIS.md:111`, `app/ponto/motor_calculo_v2.py:60,1332–1350,2359–2365,2395–2399,2595–2606`.

3. **Cinco casos V3 — arquivo, nome e competência de cada um [nao verificado].** O c39 registra 2 B e 3 C e dá um exemplo por classe, de **98,22 min** e **16,75 min**, sem identificar os cinco. A cópia tem testes de saída órfã e de tolerância V3, mas a correspondência deles com o contrato do c39 está [nao verificado]. `GUARDA_COMPETENCIA` lista **09/2026** e barra a escrita para empresas com exportação vigente. Se algum dos cinco pertence à guardada ou a outra competência exportada, [nao verificado]. `x_confere_c40_x_r_c39.md:1,5–6`, `app/ponto/tests/test_saida_orfa_dia_em_aberto.py:91–104`, `app/ponto/tests/test_o280_bateria_da_lei.py:4086–4108`, `app/ponto/services/fechamento.py:39–53,747–749,828–831,1866–1878`.

4. **Comparação com o main [nao verificado].** Na cópia, `:1247` contém a guarda citada em B e `:2395` contém `if _de is not None and _de > TOLERANCIA_CONFORMIDADE_MIN:`. A cópia não tem metadados Git para confirmar o SHA ou comparar o texto com `0cf69a849` [nao verificado]. `app/ponto/motor_calculo_v2.py:1247,2395`.

**Veredito: DIVERGE no item (2) por conferência incompleta.** Faltam a identificação dos cinco casos com suas competências e a comparação com o main. As fontes de B e C existem na cópia, e a divergência anterior sobre a L-093 não procede contra o aval literal. `x_aval.txt:1`, `x_confere_c40_x_r_c39.md:1,5–6`, `app/ponto/turnos.py:241–252`, `app/core/regua_cct.py:39–52`, `app/docs/CORTES.md:529`, `app/docs/LEIS.md:111`.

## 12/12 05:04 · sessao 9f77ce117b2c · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 14 | proximo: devolver as divergencias ao chat antes da proxima volta do construtor | onde: x_avais.txt:4

# CONFERE-NOITE-1112-0020 — INTERVALO-PRE-ASSINALADO-CONTRATO

**Resultado — 14 DIVERGENCIAS**, entre conflitos de regra, ambiguidades contratuais e diferenças perante o código da cópia. Os itens 1–14 abaixo são a contagem, sem duplicar achados comuns aos três avais. `x_avais.txt:1–8`

## 1. Vigência dos avais

| Aval | Classificação | Conferência |
|---|---|---|
| L031-ALINHA-1012-2335 | CONFERE — substituído | Substitui integralmente o 2310 e foi integralmente substituído pelo 0015. `x_avais.txt:1,3` |
| COMBOIO-ESCOPO-1112-0015 | CONFERE — vigente | Declara expressamente a substituição do 2335 e conserva as quatro invariantes do 2130. `x_avais.txt:3–6` |
| COMBOIO-PELA-REGRA-1012-2130 | CONFERE — vigente | Substitui os itens indicados dos blocos 2110/2120. O 0015 mantém sua vigência. `x_avais.txt:3,8` |

O BACKLOG fornecido ainda registra o 2335 e o lançamento do construtor c45. A substituição pelo 0015 está expressa no próprio aval. `x_backlog_linha.txt:1` · `x_avais.txt:3`

## 2. DIVERGENCIAS

### 1. Invariante 2130(c) × L-031 complemento

- **Aval** — “indenizacao SO pela flag intervalo_indenizavel”. `x_avais.txt:8`
- **Lei viva** — “qualquer que seja `TipoEscala.intervalo_indenizavel`; a flag decide so o intervalo NAO BATIDO”. `x_leis_vivo.md:80`
- **Outro aval vigente** — o 0015(a) determina indenização do suprimido na pausa batida a menor. `x_avais.txt:4`

A exclusividade da flag escrita no 2130(c) alcança literalmente um caso que o complemento exclui. Com cadastro 60, batido 59 e flag `False`, o complemento manda indenizar **1 minuto**. `x_leis_vivo.md:80` · `x_avais.txt:6,8`

### 2. Não batido com flag True × contrato V2

- **Aval 0015(b)** — “True indeniza o suprimido”. `x_avais.txt:4`
- **BACKLOG vivo** — “escala com intervalo cadastrado + dia sem batida de intervalo = deduz o cadastrado, intra 0, sem cobranca”. `x_backlog_linha.txt:1`
- **Dossiê** — B1 de 07:00–19:00 com pausa cadastrada de 60 resulta em 660 trabalhados e intra zero, sem distinção de flag. `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_DOSSIE-2611_r.md:49,58`

O 0015 substitui nominalmente o 2335. A substituição integral do contrato V2 pelo 0015 está [nao verificado]. `x_avais.txt:3–4`

### 3. Pergunta de intervalo × ausência de cobrança e corte do miolo

- **Aval 0015(b)** — `False` sem indenização e batida faltante vira pergunta. `x_avais.txt:4`
- **Contrato** — “sem cobranca”. `x_backlog_linha.txt:1`
- **Corte LEI-DO-MIOLO-CEDE-A-LAMPADA** — “sem resposta ou recusada, segue a politica decidida (Art. 71 par. 4, indeniza)” e “a pausa deslizante (intervalo_livre) segue sem pergunta”. `app/docs/CORTES.md:424`
- **L-031 viva** — `False` sem indenização e batida faltante vira pergunta. `x_leis_vivo.md:79`

Ficam incompatíveis ou sem delimitação expressa a cobrança do B1, a pergunta na modalidade livre e o efeito da resposta recusada com flag `False`. O registro diz que as quatro perguntas do dossiê foram respondidas, mas o teor integral dessas respostas está [nao verificado]. `app/docs/RELATO.md:4433` · `app/docs/PROMPTS.md:3026`

### 4. Leitura da flag × condição escrita da E3

- **Avais** — o 2130(c) e o 0015(b) exigem que a flag decida a indenização do não batido. `x_avais.txt:4,8`
- **Estado da L-031 viva** — “leitura da flag adiada ate virar cadastro com trilha”. `x_leis_vivo.md:79`
- **Contrato** — “SEM cadastro novo na UI”. `x_backlog_linha.txt:1`
- **Código** — a flag nasce com `default=False`; o motor declara que sua leitura só entra depois do cadastro declarado com trilha. O teste estrutural exige ausência dessa leitura. `app/escala/models.py:108` · `app/ponto/motor_calculo_v2.py:925–930` · `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:156–179`

O aval de 03/12 já reafirma a decisão pela flag. A satisfação da condição de cadastro com trilha ou sua revogação expressa está [nao verificado]. `app/docs/PROMPTS.md:3419`

### 5. Devido de 30/60 × cadastros e regimes existentes

- **Avais 2335(a) e 0015(a)** — “devido = cadastro (30 ou 60)”. `x_avais.txt:1,4`
- **L-031 complemento** — 30 por ajuste ou 60. `x_leis_vivo.md:80`
- **Código** — o perfil pode prevalecer e, fora dele, aplica-se `max(self.intrajornada_cadastrada, piso_intervalo_art71(previsto))`. `app/ponto/motor_calculo_v2.py:2082–2084`
- **Testes existentes** — exigem resultados de 75, 90, 45 e 160 minutos em configurações distintas. `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:56–65,110–113,131–135`

O 0015 ainda transfere à INTERVALO o esperado `600/0/90`. O alcance dos valores diferentes de 30/60 fica ambíguo. `x_avais.txt:5`

Há também diferença entre o ajuste de 30 e a validação cadastral de jornada superior a seis horas, que exige 60. A L-034 distingue regime empresarial e aplicação da convenção. `app/escala/models.py:17–20,593–601` · `x_leis_vivo.md:84` · `app/core/regua_cct.py:352–374`

### 6. Pausa curta sem tolerância × código e dossiê

- **Avais** — suprimido integral, sem tolerância, inclusive **60/59 → 1**. `x_avais.txt:1,4,6`
- **Lei viva** — “SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia”. `x_leis_vivo.md:80`
- **Dossiê** — cinco minutos suprimidos mantêm intra zero pela tolerância de dez. `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_DOSSIE-2611_r.md:62`
- **Código** — `TOLERANCIA_INTRA_MIN = 10`, com supressão do pagamento nos três corpos. `app/ponto/motor_calculo_v2.py:66–69,3084–3085,3289–3290,3541–3542`
- **Teste** — 59 minutos de intervalo exigem indenização zero. `app/ponto/tests/test_intra_tolerancia.py:34–37`

O calculador também conserva o corte de dez minutos em dois caminhos. `app/ponto/calculador/periodo.py:328–331` · `app/ponto/calculador/regras.py:856–865`

### 7. Piso do par interno curto × c44

- **Aval 0015** — “S01:00/E01:02 segue 60, nao 58”. `x_avais.txt:4`
- **Código da cópia** — piso de 15 minutos e teste que exige 60 indenizados para o par de dois minutos. `app/ponto/turnos.py:482,525–529` · `app/ponto/tests/test_bug100_intra_da_autoridade.py:81–99`
- **Verificador c44** — registra mudança do esperado de 60 para 58 e, no vão de oito minutos, realizado de 720 para 712. `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:23`

O mesmo laudo registra **52 indenizáveis** para pausa de oito minutos nas duas flags. O aval preserva o efeito financeiro do piso, enquanto o complemento determina subtrair a pausa batida reconhecida. A delimitação das duas categorias na c44 diverge do exemplo protegido. `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:5,23` · `x_leis_vivo.md:80`

### 8. Pendência que barra export × L-033

- **Aval 0015(d)** — pendência ou cadastro ausente vira “nao sei” e “a porta do export barra com a lista”. `x_avais.txt:4`
- **L-033** — “FURO SO DE INTERVALO NAO TRAVA A FOLHA”, com pergunta aberta sem bloquear. `x_leis_vivo.md:83`
- **Corte** — “furo_so_intervalo que bloqueia apto = 0”. `app/docs/CORTES.json:669`
- **Código** — reconhece o furo exclusivo de pausa e possui a exceção `nao_retem_pela_pausa`. `app/folha/export.py:1274–1299`

O termo “pendencia” do 0015 não delimita se inclui a pergunta de intervalo do próprio item (b). As consequências escritas para esse caso são diferentes. `x_avais.txt:4` · `x_leis_vivo.md:79,83`

### 9. Cadastro ausente × controle sem cadastro e zero declarado

- **Aval 0015(d)** — cadastro ausente vira “nao sei” e bloqueia o export. `x_avais.txt:4`
- **Dossiê** — controle sem cadastro, jornada de 12 horas, duração zero, 720 trabalhados e 60 indenizados pelo piso. `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_DOSSIE-2611_r.md:49,60`
- **Cadastro** — “0 = declarado SEM pausa”, expressamente legítimo para jornada curta. `app/escala/services/cadastro_tipo.py:240–248`
- **Juiz** — distingue `sem cadastro`, `sem intervalo declarado`, `dna sem modo de intervalo` e `dia sem pausa no dna`. `app/ponto/juiz_batida.py:151–152,177–180,410–419`

O verificador c44 registra o caso 07:00–10:00 com zero declarado convertido em pendência. A distinção entre ausência, zero declarado e DNA histórico está incompleta no aval. `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:13,26`

### 10. Permanência no mensal/TXT × mecanismo existente

- **Aval 0015(d)** — “nunca tira o colab do mensal nem do TXT”, com bloqueio pela porta. `x_avais.txt:4`
- **Código** — a porta é consultada antes da leitura dos mensais. A classificação e a montagem recebem os objetos devolvidos pelo recálculo. `app/folha/views.py:133–140,181–188,234–237`
- **Classificação** — há exclusão individual por `cadastro_zero` e `furo_espelho`. `app/folha/export.py:1075–1089`
- **Porta** — a soma de falhas existente não contém uma categoria explícita de pendência de intervalo. `app/folha/porta_export.py:723–727,798–800`
- **c44** — relata que os dois `continue` retiram o mensal inteiro e permitem TXT de B sem A. `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:7–11`

A referência `folha/views.py:182` confere como leitura dos mensais. O bloqueio com a lista descrito no aval não está nessa linha. `app/folha/views.py:181–188`

### 11. Sem dia julgado × fallback civil

- **2130(b)** — “nenhuma data civil como fallback (sem dia julgado = ‘nao sei’)”. `x_avais.txt:8`
- **L-085** — a jornada pertence ao dia de início. `x_leis_vivo.md:119`
- **Código avulso** — `return (_dia_t or _ent.date()), _dia_t`. `app/ponto/motor_calculo_v2.py:1052–1054`
- **Código mensal** — `_dia_turno_juiz.get(entrada_local, entrada_local.date())`. `app/ponto/motor_calculo_v2.py:2660–2663`

A cópia contém os dois retornos civis que a invariante exclui. O verificador c44 também aponta seleção civil herdada. `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:15`

### 12. Escritor de C9 × estrutura disponível

- **2130** — “PeriodoCalculo.c9 com um escritor”. `x_avais.txt:8`
- **L-007** — “campo de estado tem 1 escritor canonico + tripwire”. `x_leis_vivo.md:65`
- **Código** — a declaração de `PeriodoCalculo` da cópia não apresenta o campo `c9`. `app/ponto/motor_calculo_v2.py:207–279`
- **c44** — informa ausência do campo na INTERVALO e atribuição única `periodo.c9 = par.c9` na PAR c35. `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:19`

O resultado integrado com um escritor está [nao verificado]. O 0015 transfere as regras de intervalo, mas não nomeia expressamente o escritor integrado de C9. `x_avais.txt:4–5,8`

### 13. Art. 58 §1º × tolerância efetiva

- **2130(c)** — exige observância do art. 58 §1º. `x_avais.txt:8`
- **Régua cadastrada** — 5 minutos por marcação e 10 por dia, ambos declarados sem efeito no cálculo. `app/core/regua_cct.py:45–46,72–76`
- **Motor** — registra “Art.58 par.1 = 5/10”, mas usa constantes de conformidade 10/20. `app/ponto/motor_calculo_v2.py:52–61,2259–2261`
- **Aval anterior da TOLERANCIA** — atribui essa troca à TOLERANCIA-SEM-LEITOR, depois do comboio, e proíbe tocar `TOLERANCIA_INTRA_MIN` naquela obra. `app/docs/PROMPTS.md:3635`

Fica ambíguo se a exigência integral de 5/10 é condição de aprovação da INTERVALO antes do pouso da obra que responde por essa mudança. `x_avais.txt:5,8` [nao verificado]

### 14. Critério de pronto × L-114 e alcance do DIFF

- **2335** — pronto com DIFF sombra da competência 11, lista SDF e Opus. `x_avais.txt:1`
- **0015** — pronto com verificador sem bloqueio, integração, DIFF da 11 por empresas 2/3/4, lista SDF e Opus final. `x_avais.txt:6`
- **L-114** — bateria pela regra é “o unico criterio de PRONTO de obra de calculo, de contrato e de placar”; DIFF de frota “nunca e prova”. `x_leis_vivo.md:156`
- **Registro da própria obra** — exige “RED pela regra, DIFF 10/11/12 na sombra, reversao SHA, opus final”. `app/docs/PROMPTS.md:3419`
- **Regra de mão única** — suíte verde antes do pouso, revisão, Opus, mutante e censo. `CLAUDE.md:154–160` [nao verificado]

A redação de pronto dos avais não explicita a bateria nem conserva expressamente o alcance 10/11/12 do registro anterior. O 0015 também exige lista SDF mesmo na hipótese em que o cadastro identificador não exista. `x_avais.txt:4,6`

## 3. CONFERE — demais itens dos avais

| Aval e item | Conferência literal |
|---|---|
| **2335(a)** — existência da L-031 complemento | CONFERE. `x_leis_vivo.md:80` contém “SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia”. No commit, a linha 80 contém L-032. `x_avais.txt:1` · `app/docs/LEIS.md:79–81` |
| **2335(b) e 0015(c)** — SDF | CONFERE. A lei viva determina “0 min de intrajornada indenizada para ela, batida ou nao”, identificação cadastral e adiamento sem cadastro. `x_avais.txt:1,4` · `x_leis_vivo.md:81` |
| **2335** — gravação da lei SDF | CONFERE no índice vivo, imediatamente depois do complemento. `x_avais.txt:1` · `x_leis_vivo.md:80–82` |
| **2335** — proibição de mexer no não batido | CONFERE a revogação integral. O 0015 identifica expressamente a proibição anterior como erro. `x_avais.txt:1,3–4` |
| **0015(b)** — conteúdo da flag | CONFERE com a coluna LEI da L-031, inclusive pergunta e ausência de indenização com `False`. Permanecem os achados 2–4. `x_avais.txt:4` · `x_leis_vivo.md:79` |
| **0015** — escritor exclusivo das regras de intervalo | CONFERE como divisão de escopo entre obras. O registro de juízes já separa a pergunta sobre períodos/intervalo da valoração do par. `x_avais.txt:4–5` · `app/core/juizes.py:1219–1221` · `x_leis_vivo.md:60,65` |
| **0015** — sobreposição da integração | CONFERE a referência ao item 10 do verificador c44, inclusive o exemplo 60/59. `x_avais.txt:6` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:34–41` |
| **2335 e 0015** — reais e Domínio | CONFERE. O complemento atribui o valor em reais ao Domínio. O export lê a quantidade `horas_intra_indenizada`. `x_avais.txt:1,6` · `x_leis_vivo.md:80` · `app/folha/export.py:462` |
| **2130** — autorização do motor | CONFERE. Há `!` explícito e limitado ao escopo das três obras. A emenda da L-126 retirou o motor dos proibidos do construtor. `x_avais.txt:8` · `CLAUDE.md:119` · `x_leis_vivo.md:149` |
| **2130(a)** — nenhum juiz novo | CONFERE com L-002 e L-011. `x_avais.txt:8` · `x_leis_vivo.md:60,69` |
| **2130(b)** — vedação de defaults externos | CONFERE com a célula soberana, a grade como fonte e o papel da ata. O 60 persistido por duração tem decisão expressa própria. `x_avais.txt:8` · `x_leis_vivo.md:71,75,121` · `app/docs/PROMPTS.md:3651` |
| **2130(c)** — dedução da pausa pré-assinalada | CONFERE com “o intervalo CADASTRADO sempre sai da jornada”. `x_avais.txt:8` · `x_leis_vivo.md:82` |
| **2130(d)** — sombra e Opus | CONFERE como exigências de impacto e revisão de mão única. Permanece o achado 14 quanto ao pronto. `x_avais.txt:8` · `x_leis_vivo.md:149,156` · `CLAUDE.md:154–160` |
| **2130** — GUARDA_COMPETENCIA | CONFERE. A cópia declara 09/2026 e registra a retirada da 10. A lei viva limita DINHEIRO 2 à competência guardada. `x_avais.txt:8` · `app/ponto/services/fechamento.py:39–51` · `x_leis_vivo.md:158` |
| **2130** — ordem da TOLERANCIA | CONFERE com o registro que posiciona a obra depois do comboio PAR+INTERVALO. `x_avais.txt:8` · `app/docs/PROMPTS.md:3635` |

## 4. Limites da conferência

- **SDF** — a cópia lê dias fixos de trabalho e cita SDF como exemplo. A existência de cadastro próprio que identifique a parcela fixa da cláusula 25 está [nao verificado]. `app/ponto/motor_calculo_v2.py:2584–2592` · `x_leis_vivo.md:81`
- **CCT PR000251/2026 e CLT** — conferência restrita às transcrições fornecidas e ao código. O texto original integral das disposições está [nao verificado]. `x_leis_vivo.md:79–82`
- **AUDITA-252, lista SDF, DIFF integrado, homologação, suíte e Opus final** — [nao verificado]. `x_avais.txt:4,6` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:43` [nao verificado]
- **Cortes específicos adicionais, brief integral, contraprova do verif_c35 e árvore integrada da c45** — [nao verificado].
- **Identidade Git independente do hash informado** — [nao verificado]. A conferência considera o código disponibilizado na cópia e distingue os resultados atribuídos à c44 no anexo. `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:3`

**Veredito — achado 14.** A substituição do 2335 elimina a proibição anterior sobre o não batido. Permanecem divergências entre os dois avais vigentes, o contrato V2, as leis vivas e o código conferido. `x_avais.txt:3–8` · `x_backlog_linha.txt:1` · `x_leis_vivo.md:79–84`

## 12/12 04:59 · sessao 39bdbfec9a34 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 6 | proximo: devolver divergencias ao chat antes da proxima volta do construtor | onde: x_backlog_linha.txt:1

Não criei `r.md`: a regra do ambiente permite apenas leitura. O texto abaixo é o relatório solicitado. A conferência usa somente o dado raspado; arquivos ou fatos que ele não mostra ficam **[nao verificado]**.

## Aval 1 — L031-ALINHA-1012-2335

**CONFERE — regra para pausa batida a menor.** O aval diz que o devido vem do cadastro, o suprimido é devido menos batido e não há tolerância. Isso corresponde ao texto da L-031 (complemento), que também dá os casos 60/50 → 10 e 30/20 → 10. `x_avais.txt:1` · `x_leis_vivo.md:80`

**DIVERGENCIA — proibição sobre intervalo não batido.** O aval proíbe mexer no intervalo não batido fora do SDF. O aval posterior COMBOIO-ESCOPO substitui este texto inteiro e inclui a regra do intervalo não batido pela flag, inclusive `False = pre-assinalado, sem indenizacao, batida faltante vira pergunta`. Os dois textos divergem; o primeiro aval não está vigente por substituição expressa. `x_avais.txt:1-2`

**CONFERE — SDF por cadastro e fatia posterior.** O aval prevê zero de intrajornada indenizada no SDF e diz que, sem cadastro, a regra fica para a próxima fatia. A L-031 (SDF) contém esses mesmos termos. A aplicação a cadastros reais é **[nao verificado]**. `x_avais.txt:1` · `x_leis_vivo.md:81`

**DIVERGENCIA — referência literal do adendo SDF.** O aval cita `LEIS.md:80` para o complemento da L-031; no pacote, essa linha trata da L-031 (complemento), enquanto a regra SDF está em `x_leis_vivo.md:81`. A regra SDF está escrita, mas a referência de linha indicada não a localiza. `x_avais.txt:1` · `x_leis_vivo.md:80-81`

## Aval 2 — COMBOIO-ESCOPO-1112-0015

**CONFERE — escritor único e regras de intervalo declaradas.** O aval define o escopo da obra como regras de intervalo: pausa batida a menor conforme L-031 (complemento), pausa não batida conforme a flag e SDF sem indenização. Isso corresponde aos textos das duas entradas L-031 e à L-031 (SDF). `x_avais.txt:2` · `x_leis_vivo.md:80-81`

**DIVERGENCIA — pendência e inclusão no mensal/TXT.** O aval exige que pendência ou cadastro ausente nunca retire o colaborador do mensal nem do TXT, deixando “não sei” visível no dia e barrando o export com uma lista. O relatório da verificação c44 fornecido no pacote diz que a fatia e os órfãos pulam o mensal do colaborador e que ele pode sumir do TXT sem aviso ao DP. São afirmações incompatíveis; o dado não demonstra que essa diferença foi corrigida em c45. `x_avais.txt:2` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:1,7-11`

**DIVERGENCIA — escritor único de C9.** O aval requer `PeriodoCalculo.c9` com um escritor. O relatório c44 registra que esse campo ainda faltava naquela cópia e aponta escritor único na cópia PAR. O backlog informa que c45 foi lançado, mas não fornece seu código; conformidade do código atual é **[nao verificado]**. `x_avais.txt:2` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:25-27` · `x_backlog_linha.txt:1`

**DIVERGENCIA — pausa não batida fora do SDF.** O aval mantém o desconto da pausa não batida conforme a flag L-031. O relatório c44 aponta mudança nesse ramo fora do SDF: no controle 12×36 com flag `False`, a base dava 720 minutos trabalhados e 60 indenizáveis; c44 dava 660 trabalhados e zero indenizável. O dado não confirma a correção em c45. `x_avais.txt:2` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:34-36`

**DIVERGENCIA — piso do par interno curto.** O aval mantém o caso S01:00/E01:02 em 60 minutos e limita AUDITA-252 à medição. O relatório c44 registra mudança de efeito: 60 para 58 minutos indenizáveis, e 720 minutos na base contra 712 em c44. O dado não confirma a correção em c45. `x_avais.txt:2` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:37-39`

**DIVERGENCIA — cadastro ausente e resposta por default.** O aval inclui como invariantes que nenhum default fique fora do juiz e que dia sem julgamento resulte em “não sei”. O relatório c44 descreve célula sem marcos que deixou de herdar a janela do template nesse leitor, além de duração zero declarada tratada como ausência. Esses resultados divergem dos invariantes; o estado em c45 é **[nao verificado]**. `x_avais.txt:2-3` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:13-17`

## Aval 3 — COMBOIO-PELA-REGRA-1012-2130

**CONFERE — invariantes de processo e limites do escopo.** O aval exige nenhum juiz novo, nenhum default fora do juiz, nenhuma data civil como fallback e DIFF sombra mais opus antes do pouso. Os anexos não mostram conflito literal desses requisitos com a lei ou o contrato. A execução deles na cópia atual é **[nao verificado]**. `x_avais.txt:3` · `x_backlog_linha.txt:1` [nao verificado]

**DIVERGENCIA — flag de intervalo não batido.** O aval diz que o cadastro decide o desconto da pausa pré-assinalada e que a indenização ocorre somente pela flag `intervalo_indenizavel`. O relatório c44 descreve uma mudança no caso sem batidas fora do SDF, incompatível com a regra vigente da L-031 para intervalo não batido. Estado atual após c45: **[nao verificado]**. `x_avais.txt:3` · `x_leis_vivo.md:79` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:34-36`

**CONFERE — proibição sobre GUARDA_COMPETENCIA e ordem do pouso.** O aval proíbe tocar GUARDA_COMPETENCIA e pousar TOLERANCIA antes do comboio; o backlog registra a obra como comboio e não informa que essa ordem tenha sido contrariada. O diff da cópia c45 sobre esses pontos é **[nao verificado]**. `x_avais.txt:3` · `x_backlog_linha.txt:1` [nao verificado]

## Ambiguidades que o construtor teria de decidir sozinho

**DIVERGENCIA — significado de “não sei” na saída de mensal/TXT.** O aval 2 exige “não sei” visível e export barrado com lista; o relatório c44 descreve exclusão do mensal e possível omissão no TXT sem aviso. O aval não especifica, no texto fornecido, como reconciliar a visibilidade do dia com a permanência do colaborador no mensal durante uma falha de apuração. `x_avais.txt:2` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:7-11`

**DIVERGENCIA — ausência de marcos e duração zero.** O aval fixa as invariantes de default e “não sei”, mas não define como distinguir o 60 padrão de um 60 declarado, nem como interpretar DNA histórico sem modo ou duração zero declarada. O dossiê registra essas perguntas como abertas; respostas adicionais são **[nao verificado]**. `x_avais.txt:3` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_DOSSIE-2611_r.md:61-63,106-110`

**DIVERGENCIA — itens abertos do verificador.** O backlog diz que `verif_c44` bloqueou seis itens e que `construtor_c45` foi lançado. O pacote não inclui resultado de `verif_c45` nem código c45; portanto, quais divergências ainda persistem no código atual são **[nao verificado]**. `x_backlog_linha.txt:1`

## 12/12 04:58 · sessao 904bfb27026e · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 3 | proximo: devolver divergencias 1–3 ao chat | onde: x_avais.txt:8

O conteúdo abaixo é a entrega de leitura; `r.md` não foi criado, conforme a instrução de não escrever arquivos. A cópia não contém metadados Git, portanto a identidade dos arquivos com o hash informado está **[nao verificado]**. A conferência do LEIS vivo usa o texto fornecido como `x_leis_vivo.md`; ele difere do `app/docs/LEIS.md` da cópia nas linhas de intervalo. `app/docs/LEIS.md:79`, `app/docs/LEIS.md:80`

**DIVERGÊNCIA 1 — Citação de linha do complemento.** O aval `L031-ALINHA-1012-2335` aponta `LEIS.md:80` como L-031 complemento. Na cópia, `app/docs/LEIS.md:80` é a **L-032**; no texto vivo fornecido, `x_leis_vivo.md:80` é a **L-031 complemento**. O conteúdo citado existe no texto vivo, mas a referência sem distinguir a árvore não confere com o arquivo da cópia. `x_avais.txt:1`, `x_leis_vivo.md:80`, `app/docs/LEIS.md:80`

**DIVERGÊNCIA 2 — Alcance da flag na pausa batida a menor.** O aval `COMBOIO-PELA-REGRA-1012-2130` diz “indenizacao SO pela flag intervalo_indenizavel”. A L-031 complemento diz que a pausa batida a menor indeniza o suprimido **qualquer que seja a flag**, que decide só o intervalo não batido. O aval posterior de escopo também manda aplicar o complemento à batida curta e a flag ao não batido. `x_avais.txt:8`, `x_leis_vivo.md:80`, `x_avais.txt:4`

**DIVERGÊNCIA 3 — Bloqueio de exportação e furo só de intervalo.** O aval posterior diz que “pendencia ou cadastro ausente” gera “nao sei” e que “a porta do export barra com a lista”. A L-033 diz que o dia com entrada e saída batidas e somente a batida de intervalo faltante é pagável, com a pergunta aberta **sem bloquear**. A abrangência literal de “pendencia” inclui esse caso sem ressalva expressa. `x_avais.txt:4`, `x_leis_vivo.md:83`

**Conferência dos avais, item por item**

- **`L031-ALINHA-1012-2335` — substituído integralmente.** O aval `COMBOIO-ESCOPO-1112-0015` declara a substituição integral; portanto, a antiga proibição de mexer no não batido não é uma divergência entre dois avais vigentes. `x_avais.txt:1`, `x_avais.txt:3`, `x_avais.txt:4`
  - **CONFERE — batida curta.** Cadastro de 30 ou 60, diferença entre devido e batido e ausência de tolerância constam literalmente do complemento vivo. `x_avais.txt:1`, `x_leis_vivo.md:80`
  - **CONFERE — SDF.** A L-031 SDF viva registra zero minutos, batida ou não, por cadastro com nome e leitor, e adia a regra se o cadastro não existir. O texto original da CCT e a existência desse cadastro na produção estão **[nao verificado]**. `x_avais.txt:1`, `x_leis_vivo.md:81`
  - **CONFERE — piso e dinheiro.** A proibição de alterar a base em reais/Domínio e o piso aparece no aval; a comprovação de que uma construção futura os preserva está **[nao verificado]**. `x_avais.txt:1`

- **`COMBOIO-ESCOPO-1112-0015` — vigente segundo o texto fornecido.**
  - **CONFERE — batida curta e não batida.** O item reproduz a distinção do complemento e da L-031: a flag decide o não batido; `False` é pré-assinalado, sem indenização, com pergunta. A L-032 manda descontar da jornada o intervalo cadastrado. `x_avais.txt:4`, `x_leis_vivo.md:79`, `x_leis_vivo.md:80`, `x_leis_vivo.md:82`
  - **CONFERE — SDF condicional.** A regra e a condição de cadastro correspondem à L-031 SDF; a aplicação efetiva depende da existência do cadastro, **[nao verificado]**. `x_avais.txt:4`, `x_leis_vivo.md:81`
  - **CONFERE — referência ao código.** `folha/views.py:182` chama o recálculo em leitura e transforma seus valores em lista; a classificação usa essa lista em seguida. A linha, por si só, não comprova que uma pendência vá aparecer na lista nem que a porta a barre. `x_avais.txt:4`, `app/folha/views.py:182`, `app/folha/views.py:187`
  - **CONFERE — divisão com a PAR e integração.** O aval atribui as regras de intervalo à INTERVALO e reserva à PAR os demais assuntos listados; o estado e o resultado do merge são **[nao verificado]**. `x_avais.txt:4`, `x_avais.txt:5`, `x_avais.txt:6`
  - **CONFERE — pronto declarado, com limite.** O aval pede verificadores sem bloqueio, merge integrado, DIFF da competência 11 por empresas 2, 3 e 4, lista SDF e opus final. A L-114 também exige bateria de cenários pela regra como certificado de obra de cálculo; o texto do aval não declara que ela deixa de valer. A execução desses requisitos está **[nao verificado]**. `x_avais.txt:6`, `x_leis_vivo.md:156`

- **`COMBOIO-PELA-REGRA-1012-2130` — vigente no que não foi substituído.**
  - **CONFERE — juiz e escritor únicos.** “Nenhum juiz novo”, ausência de default fora do juiz e um escritor de `PeriodoCalculo.c9` são as condições expressas do aval; a L-002 exige leitores da mesma autoridade e a L-007 um escritor canônico por estado. A existência efetiva de um único escritor no resultado integrado está **[nao verificado]**. `x_avais.txt:8`, `x_leis_vivo.md:60`, `x_leis_vivo.md:65`
  - **CONFERE — guarda.** O aval proíbe tocar `GUARDA_COMPETENCIA`; a cópia contém a linha da competência 09/2026 e registra a retirada da 10. Preservação em uma futura integração está **[nao verificado]**. `x_avais.txt:8`, `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:46`
  - **CONFERE — DIFF e opus.** Ambos aparecem como condições antes do pouso; sua realização está **[nao verificado]**. As condições de dinheiro e de ato em frota continuam expressas nas leis, inclusive DIFF prévio e tratamento da competência guardada. `x_avais.txt:8`, `x_leis_vivo.md:157`, `x_leis_vivo.md:158` [nao verificado]

**Pontos ainda ambíguos para o construtor**

- **[nao verificado] — DNA histórico sem modo.** O aval de 11:15 declara que `intervalo_duracao_min`, inclusive o padrão 60, é pausa declarada sem janela fixa; o modelo tem `default=60`. O material de conferência fornecido registra que o tratamento do DNA histórico sem modo não tem resposta expressa. `app/docs/PROMPTS.md:3651`, `app/escala/models.py:110`, `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md: [nao verificado]`
- **[nao verificado] — testemunho parcial e múltiplas pausas.** O dossiê pergunta como enquadrar ida sem volta e dia com duas pausas, uma completa e outra ausente; os avais fornecidos não explicitam se a unidade de decisão é o dia ou cada pausa. `x_avais.txt:4`, `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_DOSSIE-2611_r.md: [nao verificado]`
- **[nao verificado] — duração sem janela em horário noturno.** O dossiê registra a pergunta sobre a distribuição da dedução entre minutos noturnos e diurnos; os avais fornecidos não especificam essa distribuição. `x_avais.txt:4`, `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_DOSSIE-2611_r.md: [nao verificado]`

A preservação da célula soberana e do dinheiro lavrado continua condicionada às leis escritas; os avais não descrevem uma alteração da célula ou da guarda que, isoladamente, comprove contradição. A aplicação concreta dessas condições no próximo diff está **[nao verificado]**. `x_leis_vivo.md:71`, `x_leis_vivo.md:115`, `x_avais.txt:8`

## 12/12 04:57 · sessao 7bdc51808f8c · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 17 | proximo: devolver as divergências ao chat antes da próxima volta do construtor | onde: x_avais.txt:4

**CONFERE-NOITE-1112-0020 — INTERVALO-PRE-ASSINALADO-CONTRATO**

O 0015 substitui o 2335 inteiro e também vale para a PAR. O 2130 continua sendo o texto das quatro invariantes. A conferência do 2335 abaixo é histórica. O verificador c44 declara ter aplicado o **2310** ao `471db49bd`. As observações dele sobre esse código são evidência anexada, com a interpretação do aval refeita aqui. `x_avais.txt:1,3,8` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:3`

A resposta é o conteúdo de `r.md`, em modo somente leitura. A identidade Git da cópia `effbd15e44a89011d33a5620407b7ad195525e00` está [nao verificado]. As referências `app/…` apontam para os arquivos lidos na cópia. O anexo `x_cortes_obra.txt` veio vazio. As citações a CORTES abaixo são da cópia.

### L031-ALINHA-1012-2335 — substituído

- **CONFERE — (a), referência literal.** `LEIS.md:80` confere **na lei viva**. A L-031 complemento diz “O DEVIDO e o do CADASTRO” e “SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia”, qualquer que seja a flag. Na cópia, a linha 80 contém a L-032. A contagem de duas divergências em `cct_2207` está [nao verificado]. `x_avais.txt:1` · `x_leis_vivo.md:80` · `app/docs/LEIS.md:80`
- **CONFERE — (b), SDF.** A lei viva já traz “0 min de intrajornada indenizada […] batida ou nao”, reconhecimento “por CADASTRO […] com nome e leitor” e adiamento se o cadastro faltar. Isso também atende à exigência de cadastro com leitor da L-006. O original da cláusula 25, o cadastro efetivo e o ADR da L-122 estão [nao verificado]. `x_avais.txt:1` · `x_leis_vivo.md:64,81` · `app/docs/LEIS.md:143`
- **DIVERGENCIA 1 — proibição histórica de tocar a pausa sem batida.** O 2335 diz “Proibido: mexer no intervalo nao batido fora do SDF”. O contrato manda “deduz o cadastrado, intra 0” nesse ramo, a L-032 manda que o cadastrado “sempre sai da jornada” e o 2130(c) remete a decisão à flag. O 0015 identifica expressamente a proibição como erro e a substitui. `x_avais.txt:1,4,8` · `x_backlog_linha.txt:1` · `x_leis_vivo.md:79,82`
- **DIVERGENCIA 2 — pausa curta no código da cópia.** O aval e a L-031 complemento exigem o devido cadastrado e o suprimido sem tolerância. A cópia retorna `max(self.intrajornada_cadastrada, piso_intervalo_art71(previsto))` e zera `suprimido <= TOLERANCIA_INTRA_MIN`, definida em 10. Assim, no ramo de 12×36 com mínimo de 60, **60 devidos / 59 batidos** resulta em **0** pela cópia e **1** pelo aval. O comercial e o partido também têm o corte de tolerância. A divergência vale para o 0015(a). `x_avais.txt:1,4,6` · `x_leis_vivo.md:80` · `app/ponto/motor_calculo_v2.py:69,2084,3080,3084,3289,3541`
- **DIVERGENCIA 3 — piso preservado no aval, efeito alterado no c44.** O 2335 reserva o piso ao `AUDITA-252` e o 0015 explicita **S01:00/E01:02 → 60**, como exige o teste da cópia. O laudo c44 relata **58** nesse caso, embora o par continue abaixo do piso. A medição do AUDITA-252 está [nao verificado]. `x_avais.txt:1,4` · `app/ponto/turnos.py:478,482,527` · `app/ponto/tests/test_bug100_intra_da_autoridade.py:81,87,95` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:23`
- **CONFERE — base em reais e entregas de impacto.** O aval veda mexer na base em reais e no Domínio. A L-031 complemento atribui o valor em reais ao Domínio. DIFF da 11 por empresa 2/3/4, lista SDF para homologação e Opus são entregas pedidas. A execução está [nao verificado]. O uso de DIFF como critério de pronto é o achado 16. `x_avais.txt:1` · `x_leis_vivo.md:80` · `app/docs/LEIS.md:154`

### COMBOIO-ESCOPO-1112-0015 — vigente

- **CONFERE — caput, escritor único e PAR.** O encaminhamento do 0015 a construtor e verificador corrige a referência usada no laudo, que declara ter recebido o 2310. A entrega do 0015 a ambos está [nao verificado]. A divisão escrita atribui as regras de intervalo à INTERVALO e deixa à PAR dia do par, falta/DSR, pendência no partido e publicação sem veredito. A divisão é compatível com a L-002, a L-007 e a autoridade de turno já registrada. O resultado integrado, o contraexemplo do `verif_c35` item 1 e as entradas do caso `600/0/90` estão [nao verificado]. `x_avais.txt:3–5` · `x_leis_vivo.md:60,65` · `app/core/juizes.py:216,1220` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:3,34`
- **CONFERE — (a), fórmula.** Devido cadastrado, suprimido pela diferença e tolerância zero conferem com a L-031 complemento. O conflito com a cópia é o achado 2. `x_avais.txt:4,6` · `x_leis_vivo.md:80`
- **DIVERGENCIA 4 — alcance de 30/60.** O 0015(a) escreve “cadastro (30 ou 60)” e a lei viva vincula os 30 min a ajuste da cláusula 35 da CCT. A cópia escolhe a régua por empresa e conserva cadastro acima do piso, inclusive o exemplo documentado de 160 min. O material deixa em aberto se “30 ou 60” delimita apenas os casos dessa CCT ou também restringe valores declarados em outros regimes e cadastros. O laudo c44 relata que o leitor admitiu 30 sem condição por empresa ou regime. `x_avais.txt:4` · `x_leis_vivo.md:80` · `app/docs/LEIS.md:82` · `app/core/regua_cct.py:297,428` · `app/ponto/motor_calculo_v2.py:2065–2068,2084` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:17`
- **CONFERE — (b), leitura da L-031 viva.** A redação principal diz `True` indeniza só o suprimido e `False` é pré-assinalado, sem HE e sem indenização, com pergunta pela batida faltante. O entendimento de que a flag decide esse ramo também consta no aval registrado em 03/12. A L-032 mantém o desconto cadastrado. `x_avais.txt:4` · `x_leis_vivo.md:79,82` · `app/docs/PROMPTS.md:3419`
- **DIVERGENCIA 5 — `True` e cobrança no contrato ainda escrito.** O 0015(b) diz “True indeniza o suprimido” e “batida faltante vira pergunta”. O BACKLOG ainda diz “intra 0, sem cobranca” para dia sem batida com cadastro, sem condição pela flag. O dossiê levou o sentido de “nenhuma cobrança” à seção 8. O corte manda perguntar quando há lâmpada apagada no miolo e mantém a pausa deslizante sem pergunta. O registro menciona resposta às quatro perguntas, mas o literal de `INTERVALO-LEIS-1-4-2611` está [nao verificado]. `x_avais.txt:4` · `x_backlog_linha.txt:1` · `app/docs/CORTES.md:424` · `app/docs/RELATO.md:4433` · `app/docs/PROMPTS.md:3026`
- **DIVERGENCIA 6 — flag sem efeito no cálculo da cópia.** O 0015(b) atribui o resultado ao cadastro da flag. Na cópia, a ata a devolve em `indenizavel`, mas o motor declara que não a lê e calcula o suprimido pela pausa real. No controle sintético anexado do c44, **12 h, duas batidas, cadastro de 30 e flag `True`** retorna **60 min indenizáveis**. A L-031 exige apenas o suprimido e a L-032 conserva o desconto cadastrado. `x_avais.txt:4` · `x_leis_vivo.md:79,82` · `app/ponto/juiz_batida.py:425–430` · `app/ponto/motor_calculo_v2.py:925,3072–3092` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:17`
- **DIVERGENCIA 7 — cadastro zero, DNA antigo e resposta diária.** O 0015(d) exige “nao sei” para cadastro ausente. O cadastro aceita **zero declarado** como ausência de pausa, e o corte de 10/12 reconhece **60 persistido**, inclusive o default, como pausa declarada sem janela. A cópia distingue “dna sem modo de intervalo” de “dia sem pausa no dna”. O c44 relata **660/60 → 720/0** no previsto para DNA só com bordas e que `if dur` trata o zero declarado como ausência. Fica em aberto a leitura de DNA antigo sem modo quando o tipo tem duração persistida. A L-020 protege o DNA congelado e a L-024 mantém a grade como fonte do previsto. `x_avais.txt:4,8` · `x_leis_vivo.md:71,75,82` · `app/escala/services/cadastro_tipo.py:240–248` · `app/docs/PROMPTS.md:3651` · `app/ponto/juiz_batida.py:399–419` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:13,26,28`
- **DIVERGENCIA 8 — testemunho parcial e base noturna.** “Batida a menor” e “nao batido” dão respostas distintas no 0015. Com uma só ponta da pausa, o trecho consultado entrega o cadastrado e pode emitir pergunta. O corte de 10/12 responde a dedução da segunda **janela fixa** nos casos de 480 e 510/90. Para pausa **só por duração**, a ata entrega minutos sem inventar janela, enquanto o desconto noturno usa interseção com instantes. O literal disponível ainda deixa em aberto o enquadramento da ida sem volta para indenização e a distribuição da dedução por duração entre minutos diurnos e noturnos. `x_avais.txt:4` · `x_leis_vivo.md:79,80,82` · `app/ponto/juiz_batida.py:390–409` · `app/docs/PROMPTS.md:3647` · `app/docs/RELATO.md:32,4433` · `app/ponto/motor_calculo_v2.py:121,2167`
- **DIVERGENCIA 9 — SDF, condição e lista.** O 0015(c) adia a regra quando falta cadastro, mas seu pronto pede “lista SDF” sem explicitar a mesma condição. A lei viva exige identidade em cadastro com leitor. A cópia lê `dias_trabalho_semana` para decidir folgas e tem seleção de motor por `tipo_base`, sem demonstrar nesses pontos um identificador da regra SDF. Fica em aberto se a lista integra a entrega quando o cadastro exigido falta e qual campo, se houver, identifica o SDF sujeito à cláusula 25. O cadastro e os colaboradores SDF reais estão [nao verificado]. `x_avais.txt:4,6` · `x_leis_vivo.md:64,81` · `app/ponto/motor_calculo_v2.py:2584–2592,3953–3956,3994`
- **DIVERGENCIA 10 — mensal e TXT no c44.** O 0015(d) manda manter o colaborador no mensal e no universo do TXT, mostrar “nao sei” no dia e barrar a emissão com lista. `folha/views.py:182` confere como endereço da leitura do recálculo. Na cópia, o carimbo é conferido antes dessa chamada, e classificação e montagem usam a lista retornada. No c44, o laudo relata o mensal inteiro pulado e o TXT emitido com B, omitindo A com pendência e verbas de outros dias. Ocorrência em produção [nao verificado]. `x_avais.txt:4` · `app/folha/views.py:133–140,181–188,226–237` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:7,9,11`
- **DIVERGENCIA 11 — o que barra na porta.** Lida literalmente para **toda** pendência, a frase “a porta do export barra com a lista” alcança o caso que a L-033 declara pagável: entrada e saída batidas, com furo só no intervalo. A cópia já usa `nao_retem_pela_pausa` para distinguir esse furo de ata sem resposta. O 0015 funde “pendencia ou cadastro ausente” e deixa implícito se a barra se restringe ao “não sei” de apuração ou inclui a pergunta de intervalo. `x_avais.txt:4` · `x_leis_vivo.md:83` · `app/folha/export.py:1258–1262,1274–1281,1284–1299`
- **CONFERE — proibição de mexer na base em reais.** A L-031 complemento atribui os reais ao Domínio, e a rubrica do TXT lê quantidade de horas indenizadas. Valor convertido, adicional e periculosidade efetivamente aplicados estão [nao verificado]. `x_avais.txt:6` · `x_leis_vivo.md:80` · `app/folha/export.py:462` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:24`

### COMBOIO-PELA-REGRA-1012-2130 — vigente

- **CONFERE — escopo do motor, (a) juiz único e fila.** O 2130 libera o motor dentro do escopo de cada obra e veda juiz novo. A L-011 exige corte para registrar nova autoridade, e a cópia já registra as autoridades de turno, de períodos/batida e de classificação do export. O 0015 atribui a mudança da pausa à INTERVALO. O aval da TOL veda a essa obra mexer em `TOLERANCIA_INTRA_MIN` e a põe depois de PAR+INTERVALO na fila do motor. A restrição de pouso do 2130 é compatível com essa fila. `x_avais.txt:4–5,8` · `x_leis_vivo.md:60,69` · `app/core/juizes.py:216,338,1220` · `app/docs/BACKLOG.md:1834` · `app/docs/PROMPTS.md:3635`
- **DIVERGENCIA 12 — (b), dia civil como fallback.** O 2130 exige “sem dia julgado = ‘nao sei’”, e a L-085 dá a jornada ao dia de início julgado. Na cópia, `_dia_do_turno_do_par` retorna `_dia_t or _ent.date()`, e o laço mensal usa `_dia_turno_juiz.get(entrada_local, entrada_local.date())`. O laudo c44 registra pendência no mensal sem mapa, mas ainda relata uma seleção civil herdada na alimentação da fatia. A invariante no integrado está [nao verificado]. `x_avais.txt:5,8` · `app/docs/LEIS.md:117` · `app/ponto/motor_calculo_v2.py:1047–1054,2663` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:15`
- **DIVERGENCIA 13 — (c), alcance de “SO pela flag”.** O 2130 diz “indenizacao SO pela flag `intervalo_indenizavel`”. A L-031 complemento diz “qualquer que seja” a flag para pausa batida a menor, e o 0015 põe a flag no item **(b), não batido**. A L-031 SDF acrescenta zero com ou sem batida quando há cadastro. A frase do 2130 só coincide com as três redações se “SO pela flag” for lido exclusivamente no alcance da pausa não batida fora de SDF. `x_avais.txt:4,8` · `x_leis_vivo.md:79–81`
- **CONFERE — (c), desconto cadastrado e tolerância de marcações.** A L-032 diz “o intervalo CADASTRADO sempre sai da jornada”. O aval da TOL associa o art. 58 §1 à tolerância de marcações e do dia para atraso/HE, e preserva a tolerância de intra fora de seu escopo. A lei viva cita a cláusula 37, VII, para distinguir essa tolerância da pausa batida a menor. O texto primário da CLT e da CCT está [nao verificado]. `x_avais.txt:8` · `x_leis_vivo.md:80,82` · `app/docs/PROMPTS.md:3635`
- **DIVERGENCIA 14 — escritor de `PeriodoCalculo.c9`.** O 2130 exige “`PeriodoCalculo.c9` com um escritor”, em linha com a L-007. O campo não aparece na classe da cópia. O laudo registra que o c44 também carece do campo e que a PAR c35 tem uma atribuição, `periodo.c9 = par.c9`. A presença de exatamente um escritor no integrado está [nao verificado]. `x_avais.txt:8` · `x_leis_vivo.md:65` · `app/ponto/motor_calculo_v2.py:208` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:19`
- **CONFERE — `GUARDA_COMPETENCIA` e DINHEIRO.** O 2130 proíbe tocar a guarda. A cópia tem apenas `(9, 2026)` na tabela e registra a retirada da 10. A L-113 × DINHEIRO 2 limita a proteção da guarda às competências que têm linha nela. “09/10 so Pauta DP” é recorte escrito **desta obra**, enquanto a regra geral permite recálculo fora da guarda. Os avais pedem DIFF na sombra e preservam a vedação sobre reais/Domínio. Apply, reversão e prova de frota estão [nao verificado]. `x_avais.txt:1,6,8` · `x_backlog_linha.txt:1` · `app/ponto/services/fechamento.py:39–53,747,766` · `app/docs/LEIS.md:156` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:20–39`
- **DIVERGENCIA 15 — (d), ordem do merge e do pouso.** O 0015 ordena “merge integrado […] → DIFF sombra […] → opus final”. O 2130 exige DIFF e Opus antes do pouso. A L-107 exige que o merge na árvore viva e o deploy ocorram no mesmo ato, sem etapa intermediária, e admite integração em cópia. O 0015 deixa implícito em qual árvore acontece esse merge. `x_avais.txt:6,8` · `app/docs/LEIS.md:131,133`
- **DIVERGENCIA 16 — (d), pronto de cálculo.** O 2335 lista DIFF, lista SDF e Opus como “Pronto”. O 0015 acrescenta verificadores e explicita o caso integrado de 60/59, mas a sequência ainda deixa implícita a bateria integrada. A L-114 diz que a bateria de cenários pela regra é o “unico criterio de PRONTO” e que DIFF é impacto. A L-110 exige casos com a resposta pela regra e propriedades fixas. Aprovação da bateria integrada está [nao verificado]. `x_avais.txt:1,6,8` · `app/docs/LEIS.md:136,154`
- **DIVERGENCIA 17 — (b), pendência convertida em número de HE no c44.** O 2130 veda default fora do juiz e o 0015(d) exige “nao sei” visível. O laudo c44 relata que, com o carimbo de intervalo `None`, `suprimido or 0` ainda alimenta o limite de HE. No cenário do laudo, o cálculo pode devolver **60 min de HE**, contra **0** quando o carimbo contém os 60 min de intra. A possibilidade de pagamento dessa parcela está [nao verificado]. `x_avais.txt:4,8` · `x_leis_vivo.md:60,75,82` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:28`

## 12/12 04:54 · sessao c35de7662701 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 19 | proximo: devolver os achados ao chat antes da proxima volta | onde: x_avais.txt:4

Usei `x_leis_vivo.md` como lei vigente e conferi o código nas cópias da c44 (`471db49bd`), PAR (`c7891b7c9`) e TOL (`06280a366`) identificadas no material. O anexo `x_cortes_obra.txt` veio vazio. Os cortes citados abaixo vêm da cópia local. Suíte, merge integrado, banco, logs de produção e alterações posteriores à c44 ficam [nao verificado]. A conferência segue nesta resposta em respeito à instrução de somente leitura.

## L031-ALINHA-1012-2335

O 2335 substitui o 2310 e foi integralmente substituído pelo 0015. Os achados 1–3 registram o que consta do 2335. O achado 3 também alcança o 0015. `x_avais.txt:1` · `x_avais.txt:3`

1. **DIVERGENCIA — referência ao complemento.** O 2335 aponta `LEIS.md:80`. A linha 80 do índice vivo contém o complemento citado. A linha 80 da c44 contém a L-032, sobre pré-assinalação. A citação confere no vivo, e o complemento ainda falta no arquivo da c44. `x_avais.txt:1` · `x_leis_vivo.md:80` · `471db49bd:app/docs/LEIS.md:80`

2. **DIVERGENCIA — proibição histórica no ramo sem batida.** O 2335 diz “proibido mexer no intervalo nao batido fora do SDF”. O contrato já trazia o desconto do cadastrado e intra zero nesse ramo, e o 0015 chama a proibição de erro e faz desse ramo o núcleo da obra. A L-031 e a L-032 escrevem a decisão pela flag e o desconto do cadastrado. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `x_avais.txt:4` · `x_leis_vivo.md:79` · `x_leis_vivo.md:82`

3. **DIVERGENCIA — critério de PRONTO.** O 2335 lista DIFF, lista SDF e Opus. O 0015 acrescenta verificador, integração e o caso 60/59. A L-114 exige a bateria de cenários pela regra, em banco de teste, como “o unico criterio de PRONTO” e dá ao DIFF o papel de medir impacto. A aprovação da bateria fica sem exigência expressa nos dois enunciados de PRONTO. `x_avais.txt:1` · `x_avais.txt:6` · `x_leis_vivo.md:156` [nao verificado]

- **CONFERE — pausa batida a menor.** O complemento vigente manda indenizar `devido − batido`, sem tolerância e para qualquer valor da flag. A função da c44 segue essa fórmula no ramo com pausa batida. A correção das duas divergências específicas atribuídas ao `cct_2207` fica [nao verificado]. `x_avais.txt:1` · `x_leis_vivo.md:80` · `471db49bd:app/ponto/motor_calculo_v2.py:78`
- **CONFERE — texto interno do SDF.** A L-031 (SDF) já está ao lado do complemento. Ela registra zero minuto indenizável com ou sem batida, reconhecimento por cadastro com nome e leitor e adiamento quando faltar esse cadastro. O corte literal do 2335 consta como origem, compatível com a L-117. O PDF da CCT, o ADR exigido pela L-122, a existência do cadastro com leitor e a lista para homologação ficam [nao verificado]. `x_avais.txt:1` · `x_leis_vivo.md:65` · `x_leis_vivo.md:81` · `x_leis_vivo.md:140` · `x_leis_vivo.md:145`
- **CONFERE — escopo em minutos.** O 2335 e o 0015 vedam mexer na base em reais e no Domínio. O complemento atribui o valor em reais ao Domínio, e o exportador da c44 recebe a quantidade de horas da rubrica. O valor efetivamente pago fica [nao verificado]. `x_avais.txt:1` · `x_avais.txt:6` · `x_leis_vivo.md:80` · `471db49bd:app/folha/export.py:462`

## COMBOIO-ESCOPO-1112-0015

4. **DIVERGENCIA — B1 no contrato e no aval.** O BACKLOG diz que dia sem batida de intervalo, com intervalo cadastrado, “deduz o cadastrado, intra 0, sem cobranca”. O 0015 manda indenizar o suprimido com flag `True` e abrir pergunta com flag `False`. O 0015 dá esse tratamento pela L-031, mas seu texto de substituição nomeia o 2335 e deixa sem explicitar o alcance da mudança sobre o B1 do BACKLOG. A palavra “cobranca” também deixa em aberto se o contrato se referia à apuração ou à pergunta. `x_backlog_linha.txt:1` · `x_avais.txt:3` · `x_avais.txt:4` · `x_leis_vivo.md:79`

5. **DIVERGENCIA — pergunta na pausa por duração.** O 0015 diz “batida faltante vira pergunta”. O corte `LEI-DO-MIOLO-CEDE-A-LAMPADA` manda perguntar pela lâmpada apagada do DNA e diz que `intervalo_livre` “segue sem pergunta”. Falta explicitar no aval se a frase alcança a pausa deslizante. A regra de 10/12 confirma que o 60 persistido também pode declarar uma pausa sem janela fixa. `x_avais.txt:4` · `app/docs/CORTES.json:772` · `app/docs/PROMPTS.md:3651`

6. **DIVERGENCIA — alcance do bloqueio do TXT.** O 0015 diz que a porta barra “pendencia ou cadastro ausente”. A L-033 diz que, com entrada e saída batidas e só o furo de intervalo, o dia é pagável e a pergunta segue aberta sem bloquear. O juiz de retenção da c44 tem essa isenção. O aval deixa em aberto se “pendencia” inclui a pergunta do furo isolado. `x_avais.txt:4` · `x_leis_vivo.md:83` · `471db49bd:app/folha/export.py:1238` · `471db49bd:app/folha/export.py:1369`

7. **DIVERGENCIA — o pendente some do universo do mensal e do TXT.** O 0015 manda manter o colaborador no universo, mostrar “nao sei” no dia e barrar o export com a lista. Na c44, o fechamento registra aviso e pula o colaborador inteiro, tanto na fatia regular como no ramo órfão. A referência `folha/views.py:182` confere. Ali o TXT recebe apenas o retorno desse fechamento e usa a mesma lista para classificar e montar. O teste exige retorno `{2}` quando o colaborador 1 fica pendente. `x_avais.txt:4` · `471db49bd:app/ponto/services/fechamento.py:642` · `471db49bd:app/ponto/services/fechamento.py:990` · `471db49bd:app/ponto/services/fechamento.py:1076` · `471db49bd:app/folha/views.py:182` · `471db49bd:app/folha/views.py:237` · `471db49bd:app/ponto/tests/test_intervalo_pre_assinalado_contrato_c44.py:220`

8. **DIVERGENCIA — par interno de dois minutos.** O 0015 escreve `S01:00/E01:02` → **60**, com AUDITA-252 só para medir. A base exige 60 no teste. A c44 mantém o piso geométrico de 15 minutos, mas inclui os pares abaixo dele no gozo usado para indenização e muda a asserção para **58**. O complemento usa “batido” sem definir essa borda no próprio texto. `x_avais.txt:1` · `x_avais.txt:4` · `x_leis_vivo.md:80` · `0cf69a849:app/ponto/tests/test_bug100_intra_da_autoridade.py:97` · `471db49bd:app/ponto/turnos.py:482` · `471db49bd:app/ponto/motor_calculo_v2.py:2142` · `471db49bd:app/ponto/tests/test_bug100_intra_da_autoridade.py:82`

9. **DIVERGENCIA — condição para usar 30 minutos.** O 0015 resume “devido = cadastro (30 ou 60)”. O complemento qualifica os 30 minutos como ajuste entre empregado e empregador, e a régua por empresa determina qual convenção se aplica. A c44 aceita diretamente qualquer cadastro a partir de 30 nesse leitor, sem consultar ajuste, empresa ou regime. O aval deixa sem identificar qual declaração comprova a condição do complemento. `x_avais.txt:4` · `x_leis_vivo.md:80` · `x_leis_vivo.md:84` · `app/core/regua_cct.py:19` · `471db49bd:app/ponto/motor_calculo_v2.py:2086`

10. **DIVERGENCIA — flag `True` no ramo sem batida da c44.** A L-031 dá à flag a decisão de indenizar o suprimido e a L-032 manda descontar o intervalo cadastrado da jornada. Na c44, a pré-assinalação retorna pelo ramo de apuração quando a flag é `True`, e o desconto do trabalhado naquele caminho usa a pausa real, vazia no caso. Para 12 h, duas batidas e cadastro de 30, o teste fixa **60 min indenizados** pelo piso. O aval deixa sem número expresso o suprimido desse caso sem batida. `x_avais.txt:4` · `x_leis_vivo.md:79` · `x_leis_vivo.md:82` · `471db49bd:app/ponto/motor_calculo_v2.py:2182` · `471db49bd:app/ponto/motor_calculo_v2.py:2222` · `471db49bd:app/ponto/motor_calculo_v2.py:3304` · `471db49bd:app/ponto/tests/test_intervalo_pre_assinalado_contrato_c44.py:119`

11. **DIVERGENCIA — regra e testes de intervalo ainda na PAR.** O 0015 manda devolver à base as alterações de intervalo na PAR e transferir os casos à INTERVALO. A PAR c35 ainda decide devido, flag, pré-assinalação e tolerância no motor. O teste comercial mantém as tuplas `(600, 0, 60)` e `(510, 90, 0)` para as duas flags. `x_avais.txt:4` · `x_avais.txt:5` · `c7891b7c9:app/ponto/motor_calculo_v2.py:3612` · `c7891b7c9:app/ponto/motor_calculo_v2.py:3628` · `c7891b7c9:app/ponto/tests/test_par_pelo_turno_c32.py:226`

12. **DIVERGENCIA — caso 60/59 no comboio.** O 0015 exige **1 min** indenizado. A c44 tem teste com essa asserção. A TOL ainda zera o suprimido de até 10 min no motor. O resultado do teste no merge integrado fica [nao verificado]. `x_avais.txt:6` · `x_leis_vivo.md:80` · `471db49bd:app/ponto/tests/test_intra_tolerancia.py:32` · `06280a366:app/ponto/motor_calculo_v2.py:3087`

13. **DIVERGENCIA — cadastro de 90 minutos.** A fórmula do item (a) enumera 30 ou 60, e o item da PAR transfere o caso com 90 à INTERVALO. A c44 mantém teste em que o devido é **90** pela janela cadastrada do dia. Fica sem resposta expressa se 30/60 enumera todos os devidos admitidos ou só os valores dos exemplos da CCT. `x_avais.txt:4` · `x_avais.txt:5` · `x_leis_vivo.md:80` · `471db49bd:app/ponto/tests/test_intervalo_pre_assinalado_contrato_c41.py:126` · `471db49bd:app/ponto/tests/test_intervalo_pre_assinalado_contrato_c41.py:132`

- **CONFERE — lei citada para a flag, SDF condicionado e escopo da PAR.** A L-031 confirma `True` → suprimido e `False` → pré-assinalado sem HE e sem indenização, com pergunta para a batida faltante. A L-031 (SDF) confirma a exceção por cadastro. Dia do par, falta/DSR e publicação da pendência cabem na PAR pelo escopo escrito, compatível com L-085, L-088 e a fonte única. O conteúdo do item 1 do `verif_c35` e o reenvio do 0015 aos dois papéis ficam [nao verificado]. O relato fornecido identifica o 2310 como o texto usado na c44. `x_avais.txt:3` · `x_avais.txt:4` · `x_avais.txt:5` · `x_leis_vivo.md:79` · `x_leis_vivo.md:81` · `x_leis_vivo.md:119` · `x_leis_vivo.md:122` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:3`
- **CONFERE — sobreposição citada.** O item 10 do laudo traz a tabela e o caso 60/59. O DIFF por empresa 2, 3 e 4, a lista SDF e o Opus final são entregas expressas do 0015. A realização dessas entregas fica [nao verificado]. `x_avais.txt:6` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:34`

## COMBOIO-PELA-REGRA-1012-2130

14. **DIVERGENCIA — “SO pela flag” tem alcance maior que a lei.** O invariante (c) diz “indenizacao SO pela flag”. A L-031 limita a flag ao intervalo sem batida. O complemento manda indenizar a batida a menor qualquer que seja a flag, e a L-031 (SDF) manda zerar nos dois casos quando o cadastro identifica SDF. O 0015 explicita as três situações. `x_avais.txt:8` · `x_leis_vivo.md:79` · `x_leis_vivo.md:80` · `x_leis_vivo.md:81` · `x_avais.txt:4`

15. **DIVERGENCIA — dia publicado para a entrada versus dia publicado para o par.** O 2130 exige dia julgado e o 0015 remete às duas pontas. Na c44 o mensal procura primeiro pela entrada e pode herdar a véspera por um vão de até seis horas. A PAR c35 consulta o mapa pela chave `(entrada, saída)`. A seleção civil das batidas na fatia também existe na c44, como filtro de entrada. Essa seleção, por si só, não comprova atribuição civil do dia ao par. `x_avais.txt:8` · `x_avais.txt:5` · `x_leis_vivo.md:119` · `471db49bd:app/ponto/motor_calculo_v2.py:2845` · `471db49bd:app/ponto/motor_calculo_v2.py:2873` · `471db49bd:app/ponto/services/fechamento.py:395` · `c7891b7c9:app/ponto/motor_calculo_v2.py:1079`

16. **DIVERGENCIA — a ausência de resposta vira números distintos.** O 2130 veda default fora do juiz, a L-020 protege o DNA congelado e a L-024 dá à grade a autoridade sobre o previsto. Na c44, a ata chama o leitor permissivo; a grade usa `exigir_modo=True` e pode devolver jornada bruta com desconto zero; o mensal marca pendência. O mesmo leitor estrito também trata `0` como ausência, embora o cadastro documente `0` como declaração válida sem pausa. O corte das 11:15 responde pelo 60 persistido em modo duração. Ele deixa sem regra expressa o DNA histórico sem modo. `x_avais.txt:8` · `x_leis_vivo.md:71` · `x_leis_vivo.md:75` · `app/docs/PROMPTS.md:3651` · `471db49bd:app/ponto/juiz_batida.py:166` · `471db49bd:app/ponto/juiz_batida.py:180` · `471db49bd:app/ponto/juiz_batida.py:400` · `471db49bd:app/escala/utils.py:2373` · `471db49bd:app/escala/utils.py:2391` · `471db49bd:app/escala/services/cadastro_tipo.py:240`

17. **DIVERGENCIA — o resultado parcial vira número.** O 2130 exige “nao sei” sem resposta do juiz. A c44 pode somar só as pontas na pontualidade quando a ata não publicou ocupação interna. O teste com ata exige **4 min de atraso** para desvios `4+4+4+0`. Com apenas `4+0`, a soma fica abaixo do limite e pode sair **zero**. No calculador diário, `suprimido or 0` ainda permite derivar HE quando o suprimido está sem resposta. `x_avais.txt:8` · `x_leis_vivo.md:60` · `471db49bd:app/ponto/motor_calculo_v2.py:1273` · `471db49bd:app/ponto/motor_calculo_v2.py:2954` · `471db49bd:app/ponto/tests/test_intervalo_pre_assinalado_contrato_c41.py:139` · `471db49bd:app/ponto/calculador/regras.py:855`

18. **DIVERGENCIA — C9 ainda aberto na c44.** O 2130 exige `PeriodoCalculo.c9` com um escritor, em linha com L-007. A classe da c44 carece do campo. A PAR c35 declara o campo, lê `ler_c9` e tem uma atribuição `periodo.c9 = par.c9`. A preservação do escritor único no comboio integrado fica [nao verificado]. `x_avais.txt:8` · `x_leis_vivo.md:65` · `471db49bd:app/ponto/motor_calculo_v2.py:221` · `c7891b7c9:app/ponto/motor_calculo_v2.py:220` · `c7891b7c9:app/ponto/motor_calculo_v2.py:2786` · `c7891b7c9:app/ponto/motor_calculo_v2.py:2797`

19. **DIVERGENCIA — horizonte da obra e proteção da competência 10.** O contrato da obra limita a cura à 11 em diante e reserva 09/10 à Pauta DP. A c44 chama o motor alterado no caminho genérico do fechamento, sem condição de competência nessa chamada. A `GUARDA_COMPETENCIA` contém 09 e registra a retirada da 10. O recorte da obra na 10 fica sem implementação demonstrada nesse caminho. Uma alteração efetiva na 10 fica [nao verificado]. `x_backlog_linha.txt:1` · `x_avais.txt:8` · `x_leis_vivo.md:147` · `x_leis_vivo.md:158` · `471db49bd:app/ponto/services/fechamento.py:39` · `471db49bd:app/ponto/services/fechamento.py:967` · `471db49bd:app/ponto/services/fechamento.py:985`

- **CONFERE — escopo, guarda e rito.** O 2130 libera o motor dentro de cada obra sob os quatro invariantes. A proibição de juiz novo é compatível com L-002 e L-011. O DIFF e o Opus antes do pouso são compatíveis com a sequência escrita no 0015. A declaração da `GUARDA_COMPETENCIA` da c44 confere com a base, e o aval veda alterá-la e pousar TOL antes do comboio. L-103 continua tratando de dia **sem turno pareado** no fechamento, enquanto o 2130 trata de **par sem dia julgado**. O texto legal externo do art. 58 §1 fica [nao verificado]. A cópia implementa uma régua de 5 min por marcação e 10 min no dia, em caminho distinto da indenização da pausa. `x_avais.txt:8` · `x_avais.txt:6` · `x_leis_vivo.md:60` · `x_leis_vivo.md:69` · `x_leis_vivo.md:131` · `0cf69a849:app/ponto/services/fechamento.py:39` · `471db49bd:app/ponto/services/fechamento.py:39` · `471db49bd:app/core/regua_cct.py:45` · `471db49bd:app/ponto/motor_calculo_v2.py:1273`

**Fronteiras ainda sem resposta literal no material fornecido.** A ida batida sem volta, o dia com uma de duas pausas faltando e a distribuição, na base noturna, de uma pausa cadastrada só por duração continuam [nao verificado]. O índice de prompts registra que houve um aval respondendo às quatro perguntas do dossiê, mas a linha disponível só registra o recebimento. O corte local dá o exemplo inverso, com volta batida e ida faltando. A lista de homologação SDF quando faltar o próprio cadastro com leitor também fica [nao verificado]. `app/docs/PROMPTS.md:3026` · `app/docs/BACKLOG.md:1688` · `471db49bd:app/ponto/motor_calculo_v2.py:2254` · `471db49bd:app/ponto/motor_calculo_v2.py:2268` · `x_avais.txt:4` · `x_avais.txt:6`

## 12/12 04:49 · sessao 37091d70c39b · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 2 | proximo: PAREI — devolver ao chat as duas divergências do aval antes da próxima volta do construtor | onde: x_avais.txt:3

# CONFERE-RESPOSTAS-1112-0115 · INTERVALO-PRE-ASSINALADO-CONTRATO

Conferência exclusivamente de leitura, restrita à classe AVAL. O 0115 substitui integralmente o 0105. A hierarquia aplicada foi LEIS vivo > corte > dossiê/BACKLOG/brief. `x_avais.txt:1–2` [nao verificado]

Usei as leis do anexo vivo, inclusive os dois acréscimos da L-031 ausentes na cópia. O anexo `x_cortes_obra.txt` veio vazio. Confirmação independente do hash Git, íntegra do aval 2130, execução dos testes e estado de produção ficam [nao verificado]. `x_leis_vivo.md:79–83` · `app/docs/LEIS.md:79–81`

## 1. Divergências da classe AVAL

### DIVERGÊNCIA 1 — (b) DNA histórico sem chave de modo

O 0115 determina que «zero declarado e DNA sem chave seguem L-020 e o corte das 11:15». `x_avais.txt:3`

- A L-020 determina «dia + marcos sao DADO com DNA congelado, irretroativo». `x_leis_vivo.md:71`
- O corte das 11:15 determina «DESCONTA -- TipoEscala.intervalo_duracao_min, inclusive o 60 padrao, e pausa declarada sem janela fixa». `app/docs/PROMPTS.md:3651`
- O produtor do DNA congela `intervalo_livre`, sem congelar o número de `intervalo_duracao_min`. A ata distingue expressamente o modo ausente do modo duração e do dia declarado sem pausa. Existe teste específico dessa distinção. `app/ponto/management/commands/gerar_celulas.py:104–132` · `app/ponto/juiz_batida.py:399–419` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:119–130`

**Ambiguidade que permanece.** Para o dia histórico com apenas `hi/hf`, sem chave de modo e com 60 persistido no tipo, nenhuma das duas referências explicita se a duração do tipo constitui declaração daquele dia congelado. O construtor ainda teria de decidir entre aplicar a duração e manter a ausência de resposta sobre o modo. A diferença já aparece na sonda da c44, com devido de 60 passando a pendente e previsto de 660/60 passando a 720/0. `x_avais.txt:3` · `x_leis_vivo.md:71` · `app/docs/PROMPTS.md:3651` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:13,26`

O **zero declarado** separadamente confere. O cadastro escreve «0 = declarado SEM pausa». O tratamento de zero como ausência na c44 é trabalho do construtor. `app/escala/services/cadastro_tipo.py:240–248` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:13`

### DIVERGÊNCIA 2 — (d) nome da função de montagem do TXT

O aval identifica a porta do export como «classificar_export/montar_linhas». `x_avais.txt:3`

| Referência do aval | Conferência na cópia |
|---|---|
| `classificar_export` | **CONFERE.** Classifica o universo recebido para o export. `app/folha/export.py:869–885` |
| `montar_linhas` | **DIVERGE.** Essa função existe em `retrato_folha.py` e produz o retrato por pessoa. `app/folha/retrato_folha.py:1175–1186` |
| Montagem efetiva do TXT | A função chamada é `montar_linhas_export`. `app/folha/export.py:795,819–836` · `app/folha/views.py:231–237` |

A divergência é a identificação literal do sítio protegido pelo aval. A ordem de preservar a porta e impedir o desaparecimento do colaborador está clara. A omissão registrada na c44 fica separada como trabalho do construtor. `x_avais.txt:2–3` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:7,11`

## 2. Conferência dos demais itens

### (a) Batida a menor — CONFERE

A referência `LEIS.md:80` corresponde ao complemento da L-031 no vivo. O literal é «O DEVIDO e o do CADASTRO» e «SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia», independentemente da flag. Os exemplos escritos são 60/20 → 40, 30/20 → 10 e 60/50 → 10. O valor em reais pertence ao Domínio. `x_avais.txt:3` · `x_leis_vivo.md:80` · `app/folha/export.py:462`

O esperado antigo de zero para 5 minutos suprimidos cede à lei viva. O cadastro de 90 minutos tem precedente escrito. `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_DOSSIE-2611_r.md:62` · `app/docs/BACKLOG.md:1499` · `x_leis_vivo.md:80`

A expressão «mesma lista que intervalo_cadastrado ja le» tem correspondência real. O leitor consulta `tipo_escala.pausas_do_dia`, que considera os overrides. A lista do vínculo preserva os marcos congelados da célula. A exigência de julgar cada pausa está expressa. As limitações atuais da soma e das chamadas sem data pertencem à implementação. `x_avais.txt:3` · `app/ponto/juiz_batida.py:136–180,253–263,366–395` · `app/escala/models.py:281–308,1177–1219` · `x_leis_vivo.md:71,75`

### (b) Ausência, testemunho parcial e noturno — CONFERE, ressalvada a divergência 1

- **Flag adiada.** A referência agora aponta para a linha correta, que contém «leitura da flag adiada ate virar cadastro com trilha». O campo existe com default `False`, e o motor tem teste estrutural dessa ausência de leitura. `x_avais.txt:3` · `x_leis_vivo.md:79` · `app/escala/models.py:108` · `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:156–175`
- **Sem batidas de pausa.** A L-032 determina que «o intervalo CADASTRADO sempre sai da jornada». A indenização zero está expressa no contrato B1 e no 0115. `x_leis_vivo.md:82` · `x_backlog_linha.txt:1` · `x_avais.txt:3` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_DOSSIE-2611_r.md:58`
- **Uma ponta batida.** O corte determina pergunta, registro após validação e «sem resposta ou recusada [...] indeniza». Preserva a exceção de `intervalo_livre`. O 0115 agora identifica expressamente essa situação. `app/docs/CORTES.md:424` · `app/docs/BACKLOG.md:1688` · `x_avais.txt:3`
- **Pergunta e folha.** A L-033 mantém o dia pagável e a pergunta aberta. O «sem cobranca» do BACKLOG cede à lei e ao corte nessa matéria. `x_leis_vivo.md:83` · `app/docs/CORTES.md:424` · `x_backlog_linha.txt:1`
- **Noturno por duração.** «Fica como na base» identifica o comportamento a preservar. A pausa por duração sem janela chega sem os instantes da pausa, e o desconto noturno da base opera sobre os pares recebidos. `x_avais.txt:3` · `app/ponto/juiz_batida.py:399–409,421–431` · `app/ponto/motor_calculo_v2.py:162–196,2167–2181`

### (c) SDF — CONFERE

A linha 81 do vivo determina «0 min de intrajornada indenizada» com ou sem batida, reconhecimento por cadastro com nome e leitor e adiamento da entrada da regra até existir esse cadastro. O 0115 limita o uso do nome à lista de homologação. `x_avais.txt:3` · `x_leis_vivo.md:81`

O cadastro citado na O277 trata do feriado. A existência do cadastro específico de intrajornada SDF e a composição real da lista da competência 11 ficam [nao verificado]. `app/docs/PROMPTS.md:1239` · `x_leis_vivo.md:81`

### (d) Export e piso — CONFERE, ressalvada a divergência 2

O 0115 preserva a porta existente e proíbe que o comboio produza ausência de colaborador por exceção ou `continue`. A L-033 isenta o furo exclusivamente de intervalo. O retentor consulta a ata e distingue esse caso de ponta aberta, desalinhamento e `nao_sei`. `x_avais.txt:3` · `x_leis_vivo.md:83` · `app/folha/export.py:1258–1281,1299` · `app/folha/tests/test_furo_so_intervalo_nao_retem.py:83–135`

**O316 e os dois limites conferidos.** A O316, item 4, diz «par de 0 ou 1 min e marco SOBRANDO, nao par». A constante do eco é 60 segundos, com comparação inclusiva na formação do turno. O par interno S01:00/E01:02 tem 120 segundos. `app/docs/BACKLOG.md:1787` · `app/ponto/management/commands/detectar_par_relampago.py:13` · `app/ponto/turnos.py:92–110,124–138,1488–1496`

A O316 fundamenta o limite do eco. O piso de gozo tem fundamento próprio no BUG 100, com `PISO_INTERVALO_SEGUNDOS = 15 * 60`. A geometria conserva a pausa interna e a valoração exclui o gozo abaixo do piso. O teste do caso citado exige precisamente 60 minutos indenizados. `app/ponto/turnos.py:478–482,503–529,781–783` · `app/ponto/tests/test_bug100_intra_da_autoridade.py:50–56,81–99` · `x_avais.txt:3`

### Hierarquia, invariantes do 2130 e integração

| Item | Veredito |
|---|---|
| Hierarquia e parada | **CONFERE.** A distinção entre divergência textual e implementação pendente está expressa. A parada alcança a obra correspondente. `x_avais.txt:1–2,8` · `x_leis_vivo.md:62,66` · `CLAUDE.md:162–169` |
| Juiz e escritor únicos | **CONFERE no alcance recuperável.** L-002, L-007 e L-011 protegem autoridade, escritor e nascimento de juiz. O registro atribui períodos e intervalo à ata, valor do par ao motor e dia do turno à autoridade de turno. `x_leis_vivo.md:60,65,69` · `app/core/juizes.py:1205–1221` |
| Default e cadastro | **CONFERE no alcance recuperável.** O corte das 11:15 reconhece o 60 persistido. A ressalva sobre o modo historicamente ausente é a divergência 1. `app/docs/PROMPTS.md:3651` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:26` |
| PAR e dia do turno | **CONFERE.** A L-085 atribui a jornada ao dia de início. A L-115 disciplina a saída posicional após pausa fechada. A L-097 emendada mantém trabalhado e noturno da cauda e disciplina a HE pendente. Os três deltas específicos da c36 ficam [nao verificado]. `x_avais.txt:4` · `x_leis_vivo.md:117,119,155` · `app/docs/PROMPTS.md:3667` |
| TOLERÂNCIA e lavrado | **CONFERE.** Um alinhamento pelo juiz, ausência de data civil e preservação do lavrado são compatíveis com as L-002, L-085 e L-095. A L-093 estabelece o teto aritmético. O caso sintético de 4 minutos aparece no laudo. `x_avais.txt:5` · `x_leis_vivo.md:60,113,115,119` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:15` |
| C9 | **CONFERE.** «Sem campo novo, C9 do juiz» identifica a origem exigida. O corte QUATRO determina o pareamento do juiz do turno. A integração da c35 permanece por comprovar. `x_avais.txt:5` · `app/docs/PROMPTS.md:3658,3667` · `app/ponto/turnos.py:172–197` · `x_leis_vivo.md:65` |

A íntegra dos quatro invariantes do 2130 e a correspondência integral, um a um, ficam [nao verificado]. Os anexos permitem conferir os fragmentos acima. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `x_confere_0105_r.md:9,27–33`

### FOLHA e ORÁCULO, nas interfaces desta obra

**CONFERE — guarda e caminho genérico.** A linha 158 do vivo identifica 09/2026 como guardada e permite o recálculo genérico fora da guarda. O cadastro da cópia confirma a retirada da 10. O alcance próprio da INTERVALO continua sendo competência 11 em diante, com 09/10 somente Pauta DP. `x_avais.txt:6` · `x_leis_vivo.md:157–158` · `x_backlog_linha.txt:1` · `app/ponto/services/fechamento.py:39–49,747–749`

O corte ESPELHO-ONLINE contém literalmente «a lista do que mudou, gerada no ato [...] vai ao DP (Pauta DP), sem TXT de reposicao». A preservação da versão anterior quando houver nova geração continua escrita. `app/docs/CORTES.md:663` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–33,40–44` · `x_leis_vivo.md:158`

**CONFERE — `--motivo-exportada`.** A opção existe e a ajuda diz «Sem ela, competencia exportada recusa». A implementação ainda permite a chamada sem motivo, situação classificada como trabalho do construtor pelo próprio critério do 0115. `x_avais.txt:2,6` · `app/ponto/management/commands/recalcular_fechamento.py:87–88,127–132` · `app/ponto/services/fechamento.py:733–739`

**CONFERE — ORÁCULO.** Existem as leis citadas sobre dia do turno, papel pela ata, saída posicional, regime da empresa, intervalo cadastrado e DNA congelado. A L-105 determina produto primeiro e instrumento em pouso próprio. A íntegra dos itens 3–5 do ORÁCULO fica [nao verificado]. `x_avais.txt:7` · `x_leis_vivo.md:71,82,84,119,121,133,155` [nao verificado]

### Pronto em cada uma — CONFERE

O 0115 acrescenta expressamente «bateria pela regra verde (L-114)» antes do verificador, DIFF sombra da competência 11 por empresa 2, 3 e 4 e Opus final. A L-114 define a bateria como certificado, o DIFF como impacto e o oráculo como termômetro. Permanecem exigidas a suíte verde para pouso e a revisão final de mão única. `x_avais.txt:8` · `x_leis_vivo.md:133,149,156` · `CLAUDE.md:154–161` [nao verificado]

O corte 529 existe e contém literalmente «diferenca > 0 = PAREI com numero». A nova atribuição está correta. `x_avais.txt:5` · `app/docs/CORTES.md:529`

## 3. Destino das 13 divergências do 0105

| Nº | Situação no 0115 | Fundamentação |
|---:|---|---|
| 1 | **RESOLVIDO** | «flag segue adiada (L-031, LEIS.md:79)». Endereço corrigido. `x_avais.txt:3` · `x_leis_vivo.md:79` |
| 2 | **RESOLVIDO no aval** | «cada pausa do dia julgada pela mesma lista que intervalo_cadastrado ja le». A lista existe. A adequação dos consumidores é construção. `x_avais.txt:3` · `app/ponto/juiz_batida.py:153–180` |
| 3 | **RESOLVIDO** | «uma ponta so batida segue o corte do miolo». O destino sem resposta ou com recusa está expresso. `x_avais.txt:3` · `app/docs/CORTES.md:424` |
| 4 | **RESOLVIDO no aval anterior quanto ao comportamento. Só construção.** | «nao pode criar colab sumido por excecao ou continue». O erro de nome no 0115 é a nova divergência 2. `x_avais.txt:3` · `x_confere_0105_r.md:20` |
| 5 | **RESOLVIDO. Só construção.** | «0 de gozo, 60 min indenizados». `x_avais.txt:3` · `app/ponto/tests/test_bug100_intra_da_autoridade.py:87–99` |
| 6 | **SEGUE ABERTO em parte** | Zero declarado possui significado escrito. A remissão conjunta para DNA sem chave ainda deixa a decisão descrita na divergência 1. `x_avais.txt:3` · `x_leis_vivo.md:71` · `app/docs/PROMPTS.md:3651` |
| 7 | **RESOLVIDO** | «Noturno da pausa por duracao: fica como na base». `x_avais.txt:3` · `app/ponto/motor_calculo_v2.py:2167–2181` |
| 8 | **RESOLVIDO. Só construção.** | «sem data civil» consta na PAR e na TOLERÂNCIA. `x_avais.txt:4–5` · `x_leis_vivo.md:119` |
| 9 | **RESOLVIDO. Só construção.** | «um alinhamento pelo juiz» e «nao sei so no periodo pendente, o lavrado fica». `x_avais.txt:5` · `x_leis_vivo.md:115` |
| 10 | **RESOLVIDO no alcance desta obra** | A indenização segue o complemento. O corte de marcação conserva sua fatia posterior ao comboio, sem antecipação expressa no 0115. `x_avais.txt:3,5` · `app/docs/PROMPTS.md:3635` · `app/docs/BACKLOG.md:1834` |
| 11 | **RESOLVIDO** | «corte 529 LITERAL: diferenca > 0 no DIFF = PAREI com numero». `x_avais.txt:5` · `app/docs/CORTES.md:529` |
| 12 | **RESOLVIDO no aval** | «sem campo novo, C9 do juiz». A autoridade está identificada e a prova do escritor único pertence à integração. `x_avais.txt:5` · `app/docs/PROMPTS.md:3658` · `x_leis_vivo.md:65` |
| 13 | **RESOLVIDO** | «bateria pela regra verde (L-114)». A suíte de pouso permanece obrigatória pela lei escrita. `x_avais.txt:8` · `x_leis_vivo.md:133,149,156` | [nao verificado]

## 4. TRABALHO DO CONSTRUTOR — fora da contagem

- **Cadastro por pausa e overrides** — o leitor ainda soma a lista somente quando há mais de uma pausa e a ata obtém `cadastrado_min` sem `dia`. `app/ponto/juiz_batida.py:159–180,367`
- **Devido e tolerância da intra** — permanecem `max(cadastro, piso)` e o corte de 10 minutos nos três corpos. `app/ponto/motor_calculo_v2.py:2082–2084,3080–3092,3286–3293,3538–3543`
- **RED de 59 minutos** — a cópia ainda exige zero para um minuto suprimido. `app/ponto/tests/test_intra_tolerancia.py:34–37`
- **B1 sem batidas** — a base ainda possui teste exigindo indenização positiva e cálculo pelo intervalo efetivamente recebido. `app/ponto/tests/test_bug100_intra_da_autoridade.py:128–136` · `app/ponto/motor_calculo_v2.py:2162–2165,3072–3084`
- **Zero declarado** — a c44 tratou a duração zero como ausência de dado. `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:13`
- **Piso do par interno** — a c44 registrou 58 onde o 0115 exige 60. `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:23` · `x_avais.txt:3`
- **Mensal e universo do TXT** — o cenário sintético da c44 omitiu o pendente, e a cópia monta o universo pelos valores devolvidos pelo recálculo. `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:7,11` · `app/folha/views.py:181–188,226–237` · `app/ponto/services/fechamento.py:1529–1537`
- **Dia do turno** — permanecem retornos pela data civil e seleção local na fatia. `app/ponto/motor_calculo_v2.py:732–735,1052–1054,2663` · `app/ponto/services/fechamento.py:252–256,393–396`
- **Alinhamento e pendência** — o Partido ainda remonta os marcos, e o laudo registra zero de atraso na rota sem ocupação publicada. `app/ponto/motor_calculo_v2.py:3324–3353` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:15`
- **Tolerância de marcação** — a cópia ainda utiliza 10/20, enquanto a régua legal declara 5/10. `app/ponto/motor_calculo_v2.py:60–61,2259–2262` · `app/core/regua_cct.py:39–46`
- **C9** — o laudo registra a diferença entre a c44 e a PAR c35. Escritor único na árvore integrada [nao verificado]. `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:19,34–38`
- **Motivo da exportada** — a chamada genérica ainda omite o argumento vazio e o serviço registra «sem motivo declarado». `app/ponto/management/commands/recalcular_fechamento.py:127–132` · `app/ponto/services/fechamento.py:733–739`
- **Aceite** — bateria, suíte integral, verificador sem bloqueio, DIFF sombra por empresa e Opus final da próxima árvore [nao verificado]. `x_avais.txt:8` · `x_leis_vivo.md:133,149,156` [nao verificado]

**Fecho — achado 2 na classe AVAL.** Uma ambiguidade remanescente do 0105 sobre o DNA histórico e uma referência incorreta à função de montagem do TXT. A parada desta conferência decorre exclusivamente desses dois pontos. `x_avais.txt:2–3` · `x_confere_0105_r.md:22` · `app/folha/views.py:231–237`

## 12/12 04:43 · sessao b4f56e988fa7 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 2 | proximo: construtor aplicar o aval e levar os itens de contrato ainda pendentes ao trabalho | onde: x_avais.txt:2

# Conferência do aval vigente

**2 divergências da classe AVAL:** uma citação de função que não confere com a cópia e uma decisão de tolerância que ficou sem resposta explícita. As demais divergências da conferência anterior foram resolvidas pelo texto do aval ou pertencem ao trabalho do construtor. `x_avais.txt:1–7` · `x_confere_0105_r.md:1–4`

## Divergências da classe AVAL

1. **Função de montagem do TXT citada com nome incorreto.** O aval nomeia a porta como `classificar_export/montar_linhas`; a cópia define `classificar_export` e `montar_linhas_export`. Existe uma `montar_linhas` em `folha/retrato_folha.py`, mas é outra função. Como o aval cita a função como parte da porta do export, o nome não confere com o código. `x_avais.txt:2` · `app/folha/export.py:795,869` · `app/folha/retrato_folha.py:1175`

2. **TOLERÂNCIA 10 ficou sem decisão identificável.** O aval enumera decisões para 01, 03–08, 11–13 e 07, mas não diz o que fazer com a tolerância 10. A conferência anterior registrou a questão como possível antecipação da regra de marcação; o aval atual não esclarece se ela está incluída, excluída ou fica para outra etapa. Isso deixa uma decisão para o construtor. `x_avais.txt:4` · `x_confere_0105_r.md:18–20,30–31` · `app/ponto/motor_calculo_v2.py:2259–2262`

## Checagem dos itens e referências

- **Hierarquia e 2130:** a hierarquia declarada no aval está clara. O texto integral da 2130 e seus quatro invariantes não estão presentes no dado fornecido; a conferência literal deles fica **[nao verificado]**. `x_avais.txt:1,6–7` · `x_confere_0105_r.md:4,28`

- **Intervalo (a):** a referência ao complemento L-031 na linha 80 corresponde à localização indicada no material; a lei diz que o devido vem do cadastro e que o suprimido é devido menos batido, sem tolerância. O aval também determina julgamento pausa a pausa pela lista que o leitor existente já consulta. A função aceita dia e soma mais de uma pausa; a alegação anterior sobre sua capacidade de lidar com overrides segue como **trabalho do construtor**, porque o aval manda curar usando o leitor. `x_avais.txt:2` · `x_leis_vivo.md:80` · `app/ponto/juiz_batida.py:136–180`

- **Intervalo (b):** a citação L-031/LEIS.md:79 existe e registra o adiamento da leitura da flag; a L-032 corresponde ao intervalo cadastrado que sai da jornada. O aval decide explicitamente que sem batidas há desconto cadastrado e zero indenização, e que uma ponta batida segue o corte do miolo, com indenização se não houver resposta ou se ela for recusada. `x_avais.txt:2` · `x_leis_vivo.md:79–80` · `x_confere_0105_r.md:17` · `app/docs/CORTES.md:424`

- **Intervalo (c), SDF:** a referência L-031 (SDF), linha 81, existe; o aval restringe o uso do nome da escala à lista SDF para homologação. `x_avais.txt:2` · `x_leis_vivo.md:81`

- **Intervalo (d):** o aval mantém a porta do export e proíbe que a exceção ou um `continue` façam o colaborador sumir. Isso responde à questão de regra; a omissão concreta observada no fluxo da cópia é trabalho do construtor, não divergência do aval. `x_avais.txt:2` · `x_confere_0105_r.md:12–13` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:7–11`

- **Piso do par S01:00/E01:02:** o aval fixa 0 minutos de gozo e 60 indenizados. A cópia define piso de 15 minutos; o laudo anterior reporta comportamento numérico diferente. Como o aval decide o resultado, a discrepância do código/laudo fica como trabalho do construtor. `x_avais.txt:2` · `app/ponto/turnos.py:478–482,527–529` · `x_confere_0105_r.md:14`

- **Zero declarado e DNA sem chave:** o aval remete ambos à L-020 e ao corte das 11:15. O dossiê fornecido registra que a duração persistida, inclusive o 60 padrão, vale como pausa declarada; não identifiquei contradição do aval com essa resposta. `x_avais.txt:2` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:8` · `x_confere_0105_r.md:15`

- **Noturno da pausa por duração:** “fica como na base” é uma decisão explícita do aval. Qualquer diferença de implementação é trabalho do construtor. `x_avais.txt:2` · `x_confere_0105_r.md:16`

- **PAR:** as referências L-085 e L-115 existem; o aval atribui o dia ao par e diz que o motor lê o D+1 do juiz. A compatibilidade dessa decisão com o literal integral da 2130 fica **[nao verificado]**, pois esse texto não foi fornecido. `x_avais.txt:3` · `x_leis_vivo.md:117,146` · `x_confere_0105_r.md:28`

- **Tolerâncias comuns:** L-031 complemento, um alinhamento pelo juiz, ausência de data civil, tratamento de “não sei”, C9, teto L-093 e DIFF com diferença maior que zero estão declarados no aval. L-093 existe e trata do teto aritmético; o corte 529 é citado no aval com o limite literal de diferença maior que zero. A atribuição ao corte 529, questionada antes, fica resolvida pelo critério que o aval declara. `x_avais.txt:4` · `x_leis_vivo.md:79–80,119,133` · `x_confere_0105_r.md:19–25`

- **Folha:** L-158 é indicada no material como a única competência guardada. O aval explicita o caminho genérico para exportada fora da guarda e a exigência de `--motivo-exportada`; o argumento existe e tem default vazio na cópia. A cópia fornecida não permite confirmar o resultado real do comando em produção, que fica **[nao verificado]**. `x_avais.txt:5` · `x_leis_vivo.md:158` · `app/ponto/management/commands/recalcular_fechamento.py:87` · `x_confere_0105_r.md:26`

- **ORÁCULO e “Pronto em cada uma”:** o aval exige bateria verde pela L-114, verificador sem bloqueio, DIFF sombra e Opus final. A L-114 identifica a bateria como critério de pronto; portanto, a dúvida anterior sobre se “verificador sem bloqueio” substituía a bateria está resolvida pelo próprio texto do aval. `x_avais.txt:6–7` · `x_leis_vivo.md:133` · `x_confere_0105_r.md:28,34` [nao verificado]

## Destino dos 13 achados anteriores

| Nº | Destino |
|---:|---|
| 1 | **Resolvido pelo aval:** a flag segue adiada pela L-031; a referência agora aponta para a linha 79. `x_confere_0105_r.md:8` · `x_avais.txt:2` |
| 2 | **Resolvido no contrato:** o complemento L-031 vence o piso/tolerância na pausa batida a menor. O leitor e sua aplicação ficam para o construtor. `x_confere_0105_r.md:9` · `x_avais.txt:2` |
| 3 | **Resolvido pelo aval:** a lista SDF para homologação pode usar o nome da escala. `x_confere_0105_r.md:11` · `x_avais.txt:2` |
| 4 | **Resolvido pelo aval:** intervalo sem batidas desconta o cadastrado e indeniza zero. `x_confere_0105_r.md:16` · `x_avais.txt:2` |
| 5 | **Resolvido pelo aval:** uma ponta batida segue o corte do miolo; sem resposta ou com recusa, indeniza. `x_confere_0105_r.md:17` · `x_avais.txt:2` |
| 6 | **Resolvido pelo aval:** a flag continua adiada; zero declarado e DNA sem chave seguem L-020 e o corte das 11:15. `x_confere_0105_r.md:18` · `x_avais.txt:2` |
| 7 | **Resolvido pelo aval:** o tratamento noturno da pausa por duração fica como na base. `x_confere_0105_r.md:24` · `x_avais.txt:2` |
| 8 | **Resolvido pelo aval; código é trabalho do construtor:** o aval proíbe que a exceção ou `continue` elimine o colaborador. `x_confere_0105_r.md:20` · `x_avais.txt:2` |
| 9 | **Resolvido pelo aval; código é trabalho do construtor:** o resultado do par de 2 minutos fica definido em zero de gozo e 60 indenizados. `x_confere_0105_r.md:21` · `x_avais.txt:2` |
| 10 | **Resolvido em parte:** o aval define julgamento pausa a pausa e o uso da lista já lida. A capacidade concreta do leitor para overrides permanece trabalho do construtor. `x_confere_0105_r.md:22` · `x_avais.txt:2` |
| 11 | **Resolvido pelo aval:** zero declarado e DNA sem chave seguem L-020 e o corte das 11:15. `x_confere_0105_r.md:23` · `x_avais.txt:2` |
| 12 | **Resolvido pelo aval:** o noturno da pausa por duração fica como na base. `x_confere_0105_r.md:24` · `x_avais.txt:2` |
| 13 | **Resolvido pelo aval:** “Pronto” começa por bateria verde segundo L-114; DIFF e Opus vêm depois. `x_confere_0105_r.md:34` · `x_avais.txt:7` | [nao verificado]

## Trabalho do construtor

- Corrigir a omissão do colaborador no fluxo do TXT. `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:7–11`
- Aplicar o resultado decidido para o par de 2 minutos. `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:23` · `x_avais.txt:2`
- Implementar e integrar o leitor/override de pausas conforme o aval e corrigir o comportamento medido da cópia. `x_confere_0105_r.md:9–10` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:8–9` · `x_avais.txt:2`
- Manter o campo C9 conforme decisão do juiz e resolver a integração PAR; o aval diz “sem campo novo, C9 do juiz”. `x_confere_0105_r.md:25` · `x_avais.txt:4`
- Corrigir data civil, alinhamento e tolerância de marcação conforme as decisões já expressas; verificar também os efeitos no código. `x_confere_0105_r.md:19–20,29–31` · `x_avais.txt:4`
- Fechar os demais itens de comportamento da cópia e produzir a evidência de pronto exigida pelo aval. `x_avais.txt:6–7` · `x_confere_0105_r.md:9–10,26–28`

## 12/12 04:41 · sessao 9a7913fca29b · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 4 | proximo: devolver os achados do aval ao chat antes da próxima volta do construtor | onde: x_avais.txt:2

A conferência abaixo usa os anexos fornecidos e a cópia disponível, em leitura. O diretório não contém metadados Git acessíveis; a identidade da cópia com o hash informado fica **[nao verificado]**. A execução de testes e o estado de produção também ficam **[nao verificado]**. [nao verificado]

## Divergências da classe AVAL

1. **DNA histórico sem chave de modo continua sem resposta explícita.** O aval remete “zero declarado e DNA sem chave” à L-020 e ao corte das 11:15, mas a L-020 protege o DNA congelado e o corte diz que a duração persistida, inclusive 60 padrão, é pausa declarada; nenhum dos dois trechos determina expressamente como escolher a fonte quando o DNA histórico omite o modo. Essa escolha continua para o construtor. `x_avais.txt:2` · `x_leis_vivo.md:71` · `app/docs/PROMPTS.md:3651` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:26`

2. **A afirmação de que motivo vazio é recusado não confere com o caminho genérico citado.** A ajuda diz que recusa, mas o comando remove espaços e omite o argumento quando vazio; o serviço tem motivo vazio como default e registra “sem motivo declarado”. O aval atribui a recusa ao comportamento do caminho existente, não apenas uma exigência a construir. `x_avais.txt:5` · `app/ponto/management/commands/recalcular_fechamento.py:87` · `app/ponto/management/commands/recalcular_fechamento.py:127` · `app/ponto/services/fechamento.py:628` · `app/ponto/services/fechamento.py:739`

3. **“Sem TXT de reposição” conflita com o texto da lei viva sob a hierarquia declarada.** O corte ESPELHO-ONLINE diz “sem TXT de reposição”, como o aval relata; porém a ficha viva L-113 × DINHEIRO 2 diz que, fora da guarda, “o TXT novo substitui e o anterior fica guardado”. O aval declara a lei viva acima do corte e não explica a convivência desses textos. `x_avais.txt:1` · `x_avais.txt:5` · `x_leis_vivo.md:158` · `app/docs/CORTES.md:663`

4. **“Pronto em cada uma” agora inclui a bateria, mas não explicita a suíte verde exigida para pouso.** A bateria pela regra resolve a parte correspondente da divergência anterior; a L-105 exige raia com suíte verde para pousar. A sequência do aval nomeia bateria, verificador, DIFF e opus, sem dizer se a suíte da árvore a pousar está incluída no verificador. `x_avais.txt:7` · `x_leis_vivo.md:133` · `x_leis_vivo.md:156` · `x_confere_0105_r.md:13` [nao verificado]

## Conferência dos demais itens

- **Hierarquia:** a ordem declarada está explícita; sua aplicação ao TXT tem a divergência 3 acima. `x_avais.txt:1` · `x_leis_vivo.md:158` · `app/docs/CORTES.md:663`
- **Quatro invariantes da 2130:** o aval afirma preservá-los, mas o literal integral da 2130 não consta dos anexos fornecidos; conferir cada um integralmente fica **[nao verificado]**. Os trechos recuperados na conferência anterior sustentam juiz e escritor únicos, divisão PAR/INTERVALO e ausência de default fora do juiz. `x_avais.txt:1` · `x_confere_0105_r.md:15` · `x_confere_noite_r.md:28` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:26`
- **(a):** a L-031 complemento existe na linha citada e estabelece devido cadastrado, suprimido pela diferença e ausência de tolerância. `intervalo_cadastrado` existe e consulta `pausas_do_dia`; seus limites atuais de leitura ficam como trabalho de construção, abaixo. `x_avais.txt:2` · `x_leis_vivo.md:80` · `app/ponto/juiz_batida.py:136` · `app/ponto/juiz_batida.py:158`
- **(b):** a ficha na linha 79 adia a leitura da flag; a L-032 determina a saída do cadastrado da jornada. Para uma ponta, a referência ao corte do miolo confere quanto à pergunta e à indenização sem resposta ou com recusa; o corte preserva a exceção da pausa livre. A ordem sobre noturno por duração passa a ser manter a base. `x_avais.txt:2` · `x_leis_vivo.md:79` · `x_leis_vivo.md:82` · `app/docs/CORTES.md:424`
- **(c):** a L-031 SDF está na linha 81 e exige cadastro com nome e leitor para a regra no motor; o aval autoriza uso do nome para a lista de homologação, não para o reconhecimento no motor. `x_avais.txt:2` · `x_leis_vivo.md:81`
- **(d):** `classificar_export` existe; o nome completo da outra função é `montar_linhas_export`. A instrução preserva a porta e proíbe sumiço no comboio; a ocorrência descrita na c44 é trabalho do construtor. `x_avais.txt:2` · `app/folha/export.py:795` · `app/folha/export.py:869` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:7`
- **Par de dois minutos:** O316 trata par de zero ou um minuto como marco sobrando; dois minutos estão acima desse limite. O piso de intervalo de 15 minutos está no código, e o aval fixa o resultado de 60 minutos indenizados para o caso dado. `x_avais.txt:2` · `app/docs/BACKLOG.md:1787` · `app/ponto/turnos.py:92` · `app/ponto/turnos.py:478`
- **PAR e TOLERÂNCIA:** a L-085 atribui a jornada ao dia de início; a L-115 trata da saída posicional após pausa fechada; a L-095 protege o dinheiro lavrado; a L-093 estabelece o teto de pontualidade. O corte 529 efetivamente manda parar com número para diferença maior que zero. O valor de quatro minutos citado pelo aval depende do cenário do dossiê, não é um número escrito na L-093. `x_avais.txt:3` · `x_avais.txt:4` · `x_leis_vivo.md:113` · `x_leis_vivo.md:117` · `x_leis_vivo.md:133` · `x_leis_vivo.md:109` · `app/docs/CORTES.md:529` · `x_confere_0105_r.md:10`
- **ORÁCULO e instrumento:** a L-114 distingue bateria, impacto e termômetro; a L-105 separa o pouso de instrumento do produto. `x_avais.txt:6` · `x_leis_vivo.md:133` · `x_leis_vivo.md:156` [nao verificado]

## Destino das 13 divergências da conferência 0105

| Nº | Situação nesta conferência |
|---:|---|
| 1 | **RESOLVIDO:** o aval cita a linha 79 para o adiamento da flag. `x_avais.txt:2` · `x_leis_vivo.md:79` |
| 2 | **RESOLVIDO no texto quanto à referência:** usa a mesma lista que o leitor já consulta; a capacidade atual do leitor e a aplicação por pausa ficam como trabalho do construtor. `x_avais.txt:2` · `app/ponto/juiz_batida.py:158` |
| 3 | **RESOLVIDO:** uma ponta segue o corte do miolo, com indenização sem resposta ou com recusa. `x_avais.txt:2` · `app/docs/CORTES.md:424` |
| 4 | **Trabalho do construtor:** o aval proíbe criar colaborador sumido por exceção ou `continue`; a c44 relatada ainda o omite. `x_avais.txt:2` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:7` |
| 5 | **Trabalho do construtor:** o aval fixa 60; o laudo da c44 relata 58. `x_avais.txt:2` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:23` |
| 6 | **SEGUE ABERTO:** DNA histórico sem chave; divergência 1 desta conferência. `x_avais.txt:2` · `app/docs/PROMPTS.md:3651` |
| 7 | **RESOLVIDO:** “noturno da pausa por duração: fica como na base”. `x_avais.txt:2` |
| 8 | **Trabalho do construtor:** o aval mantém “sem data civil”; a cópia ainda contém retornos pela data civil. `x_avais.txt:3` · `x_avais.txt:4` · `app/ponto/motor_calculo_v2.py:1052` |
| 9 | **Trabalho do construtor:** o aval determina um alinhamento pelo juiz e “não sei” no período pendente; o laudo descreve comportamento ainda fora da regra. `x_avais.txt:4` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:15` |
| 10 | **RESOLVIDO quanto ao texto:** o aval manda aplicar literalmente o corte 529; a implementação é trabalho do construtor. `x_avais.txt:4` · `app/docs/CORTES.md:529` |
| 11 | **RESOLVIDO:** o limiar atribuído ao corte agora é “diferença > 0 = PAREI com número”. `x_avais.txt:4` · `app/docs/CORTES.md:529` |
| 12 | **RESOLVIDO quanto à direção do aval:** “sem campo novo, C9 do juiz”; fazer a integração e provar o escritor único são trabalho do construtor. `x_avais.txt:4` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:19` |
| 13 | **SEGUE ABERTO em parte:** a bateria foi acrescentada, mas a inclusão da suíte verde no verificador não está explícita; divergência 4 desta conferência. `x_avais.txt:7` · `x_leis_vivo.md:133` · `x_leis_vivo.md:156` | [nao verificado]

## Trabalho do construtor, fora da contagem

- Aplicar o devido e julgar cada pausa usando a lista indicada, inclusive nos casos em que o leitor atual segue para janela geral ou duração. `app/ponto/juiz_batida.py:158`
- Impedir a omissão do colaborador pendente antes de classificar e montar o TXT, preservando a porta determinada pelo aval. `app/folha/views.py:182`
- Fazer o par `S01:00/E01:02` produzir o resultado fixado no aval. `app/ponto/turnos.py:482`
- Retirar as devoluções por data civil alcançadas pela regra do comboio. `app/ponto/motor_calculo_v2.py:1052`
- Integrar alinhamento, pendência por período e C9 conforme o juiz e o escritor únicos. `app/ponto/motor_calculo_v2.py:3324`
- Curar o uso de piso e tolerância na indenização de pausa batida a menor. `app/ponto/motor_calculo_v2.py:2082` · `app/ponto/motor_calculo_v2.py:3080`

## 12/12 04:40 · sessao f103ee0d4f37 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 6 | proximo: PAREI nesta obra e devolver os achados do aval ao chat antes da próxima volta do construtor | onde: x_avais.txt:3

# CONFERE-RESPOSTAS-1112-0115 · INTERVALO-PRE-ASSINALADO-CONTRATO

Conferência em leitura, entregue aqui em formato de `r.md`. Usei o `x_leis_vivo.md` fornecido para a lei vigente e o código da cópia para conferir as referências. O vínculo da cópia com o hash informado, o texto integral do 2130, a suíte, a sombra e os efeitos em produção ficam [nao verificado]. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `x_leis_vivo.md:79` · `app/docs/LEIS.md:80`

## Divergências da classe AVAL

| Nº | Achado | Evidência |
|---:|---|---|
| 1 | **(a) Fonte da lista diária.** «Mesma lista que `intervalo_cadastrado` já lê» aponta literalmente para `TipoEscala.pausas_do_dia`, do cadastro vivo. A ata usa os marcos do DNA congelado, protegido pela L-020. Os dois podem responder diferente quando existe célula. O aval fixa a unidade por pausa, mas deixa duas fontes candidatas para julgar aquela pausa. | `x_avais.txt:3` · `x_leis_vivo.md:71` · `app/ponto/juiz_batida.py:159` · `app/ponto/juiz_batida.py:253` · `app/escala/models.py:1184` |
| 2 | **(b) DNA histórico sem a chave de modo.** A L-020 protege o DNA congelado. O corte das 11:15 diz que a duração persistida, inclusive o 60 padrão, é pausa declarada sem janela fixa. Nenhum dos dois diz se a duração do tipo completa um DNA antigo sem a chave e sem marcos de pausa. A remissão do aval deixa esse caso em aberto. O zero declarado tem significado explícito no cadastro. | `x_avais.txt:3` · `x_leis_vivo.md:71` · `app/docs/PROMPTS.md:3651` · `app/ponto/juiz_batida.py:412` · `app/escala/services/cadastro_tipo.py:243` |
| 3 | **(d) Referência errada à montagem do TXT.** `classificar_export` existe. A chamada do TXT é a `montar_linhas_export`. O nome literal `montar_linhas` existe no retrato da folha e aponta para outra função. A view chama a classificação e a montagem separadamente, sobre os mesmos fechamentos. | `x_avais.txt:3` · `app/folha/export.py:869` · `app/folha/export.py:795` · `app/folha/retrato_folha.py:1175` · `app/folha/views.py:187` · `app/folha/views.py:237` |
| 4 | **PAR, “publicação sem veredito pela L-097”.** A L-097 manda contar o trabalhado e o noturno após o marco de saída, classificar a HE como pendente e travar o TXT com HE pendente. O aval deixa sem objeto a palavra «publicação». Se ela se refere ao trabalhado e ao noturno, a lei dá lastro. Se alcança o TXT com HE pendente, contradiz a mesma lei. | `x_avais.txt:4` · `x_leis_vivo.md:117` |
| 5 | **TOLERÂNCIA 06, alcance de “sem campo novo”.** «C9 do juiz» fecha a origem do valor. Continua em aberto se «sem campo novo» permite integrar o `PeriodoCalculo.c9` já usado na PAR c35, ausente na cópia conferida. A L-007 exige escritor canônico e tripwire, mas não decide esse alcance. | `x_avais.txt:5` · `x_leis_vivo.md:65` · `app/docs/PROMPTS.md:3658` · `app/ponto/motor_calculo_v2.py:208` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:19` |
| 6 | **Exportada fora da guarda, TXT de reposição.** «Sem TXT de reposicao» reproduz o ESPELHO-ONLINE. A linha 158 do LEIS vivo diz literalmente «o TXT novo substitui e o anterior fica guardado» para exportada fora da guarda. A hierarquia escrita no próprio aval põe essa linha acima do corte. O caminho genérico e o aviso ao DP constam das duas fontes. | `x_avais.txt:1` · `x_avais.txt:6` · `x_leis_vivo.md:158` · `app/docs/CORTES.md:663` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:30` |

## Conferência dos demais pontos

- **Hierarquia e 2130.** A hierarquia declarada resolve a expectativa antiga de zero para 5 min suprimidos em favor do complemento da L-031. Nas partes recuperáveis do 2130, juiz único e escritor único têm lastro na L-002 e na L-007. O laudo registra o veto do 2130(b) a default fora do juiz. A conferência literal dos quatro invariantes, um a um, fica [nao verificado]. `x_avais.txt:1` · `x_avais.txt:5` · `x_leis_vivo.md:60` · `x_leis_vivo.md:65` · `x_leis_vivo.md:80` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_DOSSIE-2611_r.md:62` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:26`
- **INTERVALO (a)–(b).** A L-031 complemento, na linha 80 do vivo, diz literalmente «O DEVIDO e o do CADASTRO» e «SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia». A linha 79 adia a leitura da flag. A L-032 dá a dedução do cadastrado, e o aval fecha em zero a indenização quando não há batida de pausa. Para uma ponta batida, a remissão ao corte do miolo fecha o tratamento da pergunta e da indenização. A L-033 mantém pagável o dia fechado cujo único furo é a pausa. Para pausa por duração, «fica como na base» fecha esta volta: a ata entrega duração sem janela e o cálculo da base desconta noturno por pares com instantes. `x_avais.txt:3` · `x_leis_vivo.md:79` · `x_leis_vivo.md:80` · `x_leis_vivo.md:82` · `x_leis_vivo.md:83` · `app/docs/CORTES.md:424` · `app/ponto/juiz_batida.py:399` · `app/ponto/motor_calculo_v2.py:164`
- **INTERVALO (c)–(d).** A linha 81 do vivo dá zero de intra indenizada no SDF, com ou sem batida, e adia a regra do motor até haver cadastro com leitor. A lista de homologação por nome cabe nesse recorte. A porta conserva a exceção da L-033, e o aval veda que exceção ou `continue` retire o colaborador do universo. No caso `S01:00/E01:02`, a O316 item 4 trata o eco, o código documenta o limite inclusivo de 60 s, e o piso de gozo vem do BUG 100: abaixo de 15 min, o par continua na geometria e rende zero de gozo. O teste da base fixa 60 min indenizados para esse caso. `x_avais.txt:3` · `x_leis_vivo.md:81` · `x_leis_vivo.md:83` · `app/folha/export.py:1274` · `app/docs/PROMPTS.md:1259` · `app/ponto/turnos.py:106` · `app/ponto/turnos.py:478` · `app/ponto/tests/test_bug100_intra_da_autoridade.py:87`
- **PAR e TOLERÂNCIA no comboio.** A L-085 põe a jornada no dia de início, inclusive para DSR, e a L-115 dá a saída posicional após pausa fechada, com a ponta de HE pela L-097. O comando de ler o dia do juiz, inclusive D+1, é compatível. Os itens 03/04/05/11 são compatíveis com a autoridade única e com a preservação do lavrado pela L-095. O item 08 devolve a regra de intervalo à INTERVALO. O item 12 remete ao teto da L-093, que limita a soma pelo tempo faltante. Os 4 min são resultado do controle descrito no laudo. O item 07 reproduz o limiar literal do corte 529. A referência do item 13 e os três deltas atribuídos à c36 ficam [nao verificado]. `x_avais.txt:4` · `x_avais.txt:5` · `x_leis_vivo.md:60` · `x_leis_vivo.md:113` · `x_leis_vivo.md:115` · `x_leis_vivo.md:117` · `x_leis_vivo.md:119` · `x_leis_vivo.md:155` · `app/docs/CORTES.md:529` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:15`
- **Competências e comando.** A guarda registra apenas 09/2026 e seu alcance no código é por empresa exportada. A INTERVALO tem recorte da 11 em diante e 09/10 só em Pauta DP. A opção `--motivo-exportada` existe e a ajuda anuncia recusa sem motivo. A diferença entre a ajuda e a execução está abaixo, como trabalho de implementação. O brief c27 fica [nao verificado]. `x_avais.txt:6` · `x_backlog_linha.txt:1` · `x_leis_vivo.md:158` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:747` · `app/ponto/management/commands/recalcular_fechamento.py:87`
- **“Pronto em cada uma”.** A bateria verde pela regra está explícita e é o certificado da L-114. Verificador, DIFF sombra da comp. 11 por empresa e Opus final compõem o rito do aval. A suíte verde continua condição de pouso pela L-105 e pelo `CLAUDE.md`. A L-105 também sustenta o pouso próprio do instrumento depois do produto. As leis citadas no ORÁCULO existem. O literal dos itens 3–5 fica [nao verificado]. `x_avais.txt:7` · `x_avais.txt:8` · `x_leis_vivo.md:71` · `x_leis_vivo.md:82` · `x_leis_vivo.md:84` · `x_leis_vivo.md:119` · `x_leis_vivo.md:121` · `x_leis_vivo.md:133` · `x_leis_vivo.md:155` · `x_leis_vivo.md:156` · `CLAUDE.md:158` [nao verificado]

## Destino dos 13 itens do 0105

| Nº anterior | Situação no 0115 |
|---:|---|
| 1 | **RESOLVIDO.** «Flag segue adiada (L-031, LEIS.md:79)» corrige o endereço. `x_avais.txt:3` · `x_leis_vivo.md:79` |
| 2 | **SEGUE ABERTO.** «Mesma lista que `intervalo_cadastrado` já lê» fixa a unidade por pausa, mas deixa o conflito de fonte do achado 1. A soma e os overrides na cópia são trabalho do construtor. `x_avais.txt:3` · `app/ponto/juiz_batida.py:159` · `app/ponto/juiz_batida.py:253` |
| 3 | **RESOLVIDO.** «Uma ponta so batida segue o corte do miolo», com pergunta e indenização se a resposta faltar ou for recusada. `x_avais.txt:3` · `app/docs/CORTES.md:424` |
| 4 | **SEGUE ABERTO — TRABALHO DO CONSTRUTOR.** «O comboio nao pode criar colab sumido por excecao ou continue» fecha o mandato. A c44 ainda omite o mensal e pode emitir o TXT sem a pessoa. `x_avais.txt:3` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:7` |
| 5 | **SEGUE ABERTO — TRABALHO DO CONSTRUTOR.** «0 de gozo, 60 min indenizados» fecha o resultado. A c44 registrou 58. `x_avais.txt:3` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:23` |
| 6 | **SEGUE ABERTO.** Zero declarado tem significado escrito. A remissão a L-020 e ao corte das 11:15 deixa a fonte do DNA histórico sem modo em aberto, conforme o achado 2. `x_avais.txt:3` · `x_leis_vivo.md:71` · `app/docs/PROMPTS.md:3651` · `app/escala/services/cadastro_tipo.py:243` |
| 7 | **RESOLVIDO para esta volta.** «Noturno da pausa por duracao: fica como na base» fixa a conduta. A resposta histórica integral à pergunta 4 fica [nao verificado]. `x_avais.txt:3` · `app/ponto/juiz_batida.py:399` · `app/ponto/motor_calculo_v2.py:164` · `app/docs/RELATO.md:4433` |
| 8 | **SEGUE ABERTO — TRABALHO DO CONSTRUTOR.** «Sem data civil» preserva a ordem. A cópia ainda deriva o dia pela data da entrada na ausência de decisão do mapa. `x_avais.txt:4` · `x_avais.txt:5` · `app/ponto/motor_calculo_v2.py:1054` · `app/ponto/motor_calculo_v2.py:2663` |
| 9 | **SEGUE ABERTO — TRABALHO DO CONSTRUTOR.** «Um alinhamento pelo juiz» e «“nao sei” so no periodo pendente, o lavrado fica» definem a ordem. O realinhamento da cópia e o zero na rota sem ocupação publicada da c44 são pendências de implementação. `x_avais.txt:5` · `app/ponto/motor_calculo_v2.py:3324` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:15` |
| 10 | **SEGUE ABERTO — TRABALHO DO CONSTRUTOR NA FATIA POSTERIOR.** O corte de 07/12 põe o leitor cadastral de tolerância de marcação depois do comboio. `aplicar_tolerancia` ainda tem 10 por marcação na cópia. `app/docs/PROMPTS.md:3635` · `app/ponto/motor_calculo_v2.py:2259` |
| 11 | **RESOLVIDO.** «Diferenca > 0 no DIFF = PAREI com numero» reproduz o corte 529. A explicação pelo chat vem junto da parada. `x_avais.txt:5` · `app/docs/CORTES.md:529` |
| 12 | **SEGUE ABERTO.** «C9 do juiz» fixa a fonte. O alcance de «sem campo novo» na integração da PAR segue no achado 5. `x_avais.txt:5` · `app/docs/PROMPTS.md:3658` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:19` |
| 13 | **RESOLVIDO.** «Bateria pela regra verde (L-114)» explicita o certificado. A suíte verde para pouso está na L-105. `x_avais.txt:8` · `x_leis_vivo.md:133` · `x_leis_vivo.md:156` | [nao verificado]

## Trabalho do construtor

- Aplicar o devido cadastrado e a indenização por pausa sem `max(cadastro, piso)` nem corte de até 10 min no suprimido. `app/ponto/motor_calculo_v2.py:2084` · `app/ponto/motor_calculo_v2.py:3084`
- Cobrir zero e uma pausa com override no leitor. A cópia só usa a soma da lista para mais de uma pausa e a ata chama `intervalo_cadastrado` sem o dia para `cadastrado_min`. `app/ponto/juiz_batida.py:159` · `app/ponto/juiz_batida.py:162` · `app/ponto/juiz_batida.py:367`
- Corrigir o controle B1 sem batidas de pausa com cadastro de 30 e flag `True`. A c44 registra 60 min indenizáveis, e o aval fixa zero nesse ramo. `x_avais.txt:3` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:21`
- Preservar o zero declarado, que a c44 tratou como ausência. `app/escala/services/cadastro_tipo.py:243` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:13`
- Preservar o colaborador no universo entregue à classificação e à montagem. O cenário c44 expõe a omissão antes das duas chamadas. `app/folha/views.py:182` · `app/folha/views.py:237` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:7`
- Restabelecer os 60 min indenizados no caso de 2 min abaixo do piso. `app/ponto/tests/test_bug100_intra_da_autoridade.py:87` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:23`
- Retirar as devoluções pela data civil e comprovar o alinhamento único e o sinal de pendência na integração. `app/ponto/motor_calculo_v2.py:1054` · `app/ponto/motor_calculo_v2.py:2663` · `app/ponto/motor_calculo_v2.py:3324` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:15`
- Comprovar escritor único de C9 na árvore integrada. `x_leis_vivo.md:65` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:19`
- Na FOLHA, fazer o recálculo genérico de exportada recusar motivo vazio conforme o aval. O comando hoje deixa de passar o argumento vazio e o serviço registra «sem motivo declarado». `x_avais.txt:6` · `app/ponto/management/commands/recalcular_fechamento.py:127` · `app/ponto/services/fechamento.py:733`
- Na fatia posterior de tolerância de marcação, ligar a leitura cadastral prevista pelo corte de 07/12. `app/docs/PROMPTS.md:3635` · `app/ponto/motor_calculo_v2.py:2259`

## 12/12 04:36 · sessao ee9280b1a173 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 7 | proximo: PAREI nesta obra e devolver os sete achados do aval ao chat antes da próxima volta do construtor | onde: x_avais.txt:3

## Divergências da classe AVAL

1. **(a) Lista de pausas do dia.** «A mesma lista que `intervalo_cadastrado` já lê» aponta para `TipoEscala.pausas_do_dia`, a lista do cadastro do tipo. A L-020 dá autoridade aos marcos congelados da célula, e a ata lê outra lista, extraída desse DNA. Quando as duas listas divergem, o aval deixa incerto qual delas governa o julgamento pausa a pausa. `x_avais.txt:3` · `x_leis_vivo.md:71` · `app/ponto/juiz_batida.py:153–159,253–263` · `app/escala/models.py:1184–1219`
2. **(b) DNA histórico sem a chave.** O corte das 11:15 confirma que o `60` persistido vale como pausa por duração. A L-020 protege a célula congelada, e a ata distingue DNA sem modo de dia que declara ausência de pausa. A remissão às duas fontes deixa em aberto se o tipo fornece a declaração que falta ao DNA histórico. O zero declarado tem resposta expressa no cadastro. `x_avais.txt:3` · `x_leis_vivo.md:71,82` · `app/docs/PROMPTS.md:3651` · `app/ponto/juiz_batida.py:399–419` · `app/escala/services/cadastro_tipo.py:240–248`
3. **(d) Nome da função protegida.** `classificar_export` confere. O TXT chama `montar_linhas_export`. A função literal `montar_linhas` existe no retrato da folha e também chega à classificação, por outra rota. A referência deixa duas funções distintas sob o enunciado da porta que o comboio deve preservar. `x_avais.txt:3` · `app/folha/views.py:185–188,231–237` · `app/folha/export.py:795,869` · `app/folha/retrato_folha.py:1175–1182`
4. **PAR, referência ao dia do par.** A L-085 atribui a jornada ao dia de início, inclusive para DSR. A L-115 citada no mesmo parêntese determina o papel da última batida depois de uma pausa fechada. O literal da L-115 trata da saída posicional e da HE de ponta. A leitura do D+1 pelo juiz tem respaldo próprio no corte da NOTURNO-A sobre o dia do turno. `x_avais.txt:4` · `x_leis_vivo.md:119,155` · `app/docs/CORTES.md:654`
5. **PAR, «publicação sem veredito».** A L-097 manda exibir a pendência de HE e trava o TXT com HE pendente. O aval deixa sem objeto a palavra «publicação», que nesse trecho pode ser lida como publicação da pendência ou como entrega da folha. A distinção afeta a porta comum do export. `x_avais.txt:4` · `x_leis_vivo.md:117` · `app/folha/porta_export.py:894–901`
6. **TOL 06, alcance de «sem campo novo».** «C9 do juiz» fixa a origem. A cópia carece de `PeriodoCalculo.c9`, e o laudo registra o campo e a atribuição na PAR c35. O texto ainda deixa em aberto se a integração recebe esse campo da PAR ou se a vedação também o alcança. A L-007 determina escritor único e tripwire, sem decidir essa incorporação. `x_avais.txt:5` · `x_leis_vivo.md:65` · `app/ponto/motor_calculo_v2.py:208–281` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:19`
7. **FOLHA, TXT de reposição fora da guarda.** «Sem TXT de reposição» reproduz o corte ESPELHO-ONLINE. O vivo diz «se o export ficou diferente, refaz» e «o TXT novo substitui e o anterior fica guardado». Pela hierarquia declarada no próprio 0115, a indicação do corte deixa uma contradição com o LEIS vivo. A mesma ficha preserva o DIFF publicado antes de ato de frota. `x_avais.txt:1,6` · `x_leis_vivo.md:157–158` · `app/docs/CORTES.md:663`

## Conferência dos demais pontos

| Item | Resultado |
|---|---|
| Hierarquia e 2130 | **CONFERE** a precedência declarada e a aplicação do complemento da L-031 sobre a regra anterior da flag e sobre o exemplo de 5 min do dossiê. Os trechos recuperáveis da 2130 sustentam juiz único, ausência de default fora do juiz e a exigência de escritor único. O literal integral dos quatro invariantes fica [nao verificado]. `x_avais.txt:1–5` · `x_backlog_linha.txt:1` · `x_leis_vivo.md:60,65,79–80` · `x_confere_0105_r.md:27–28` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:26` |
| (a) Fórmula e tolerância | **CONFERE.** A linha 80 do vivo diz «O DEVIDO e o do CADASTRO» e «SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia», qualquer que seja a flag. O valor de 90 min tem caso documentado. `x_avais.txt:3,5` · `x_leis_vivo.md:80` · `app/docs/BACKLOG.md:1499` |
| (b) Nenhuma batida, uma ponta e noturno | **CONFERE** o adiamento na L-031:79, a dedução na L-032 e os 0 min indenizados no B1 pelo contrato da obra. Uma ponta batida tem a regra expressa da pergunta e da indenização sem resposta ou com recusa. A L-033 mantém pagável o furo exclusivo de pausa. «Fica como na base» fixa a preservação do noturno por duração. Na cópia, a duração sem janela chega sem par para desconto noturno. A faixa do corte de 07/12 é do ORÁCULO. `x_avais.txt:3` · `x_backlog_linha.txt:1` · `x_leis_vivo.md:79,82–83` · `app/docs/CORTES.md:424` · `app/docs/BACKLOG.md:1688` · `app/ponto/juiz_batida.py:399–431` · `app/ponto/motor_calculo_v2.py:121–147,2167–2181` · `app/docs/PROMPTS.md:3628` |
| (c) SDF | **CONFERE.** A linha 81 manda 0 min de intrajornada indenizada, com ou sem batida, pelo cadastro com leitor. O aval limita o uso do nome à lista de homologação. A regra do motor fica para depois do comboio quando faltar o cadastro exigido. `x_avais.txt:3` · `x_leis_vivo.md:81` |
| (d) Resultado exigido e piso | **CONFERE** preservar o universo entregue à porta, inclusive diante de exceção ou `continue`. O O316 item 4 existe e trata do marco sobrando de 0 ou 1 min. A cópia usa `<= 60 s` para a borda do turno e `15 min` para computar gozo. O selo de `S01:00/E01:02` tem 60 min cadastrados e exige 60 indenizados. `x_avais.txt:3` · `app/folha/views.py:181–188,226–237` · `app/docs/BACKLOG.md:1787` · `app/ponto/turnos.py:124–138,478–482,525–529` · `app/ponto/tests/test_bug100_intra_da_autoridade.py:50–55,81,87–99` |
| TOL compartilhada | **CONFERE** um alinhamento pelo juiz, dia do par sem substituição pela data civil e «não sei» circunscrito ao período pendente, preservando o lavrado pela L-095. O 07 reproduz «diferença > 0 = PAREI com número» do corte 529, cujo objeto é `aplicar_tolerancia`. A L-093 existe e limita a soma de atraso e antecipada ao tempo que faltou. Os 4 min constam do controle do laudo. `x_avais.txt:5` · `x_leis_vivo.md:60,113,115,119` · `app/docs/CORTES.md:529` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:15` |
| FOLHA, guarda e flag | **CONFERE** a linha 158 para a única competência guardada, 09/2026, e o caminho genérico fora dela. A opção `--motivo-exportada` existe e a ajuda anuncia a recusa. A exigência efetiva consta abaixo como trabalho do construtor. O serviço tem publicação de Pauta DP quando o gravado muda. `x_avais.txt:6` · `x_leis_vivo.md:158` · `app/ponto/services/fechamento.py:39–49,613–624,1521–1526` · `app/ponto/management/commands/recalcular_fechamento.py:87–88,127–132` |
| ORÁCULO e «Pronto em cada uma» | **CONFERE.** A L-105 põe produto primeiro e instrumento em pouso próprio, com suíte verde para pousar. A L-114 dá o certificado à bateria pela regra. O 0115 a inclui antes de verificador, DIFF sombra da 11 por empresa 2/3/4 e Opus final. O DIFF mede impacto. A parada da obra preserva o despacho da fila. `x_avais.txt:7–8` · `x_leis_vivo.md:133,156` · `CLAUDE.md:154–168` | [nao verificado]

## Destino das 13 divergências do 0105

| Nº | Situação no 0115 |
|---:|---|
| 1 | **RESOLVIDO.** «Flag segue adiada (L-031, LEIS.md:79)» corrige o endereço. `x_confere_0105_r.md:14` · `x_avais.txt:3` · `x_leis_vivo.md:79` |
| 2 | **SEGUE ABERTO** quanto à lista do tipo diante do DNA congelado, achado 1. O uso do total geral para lista com zero ou uma pausa é trabalho do construtor. `x_confere_0105_r.md:15` · `x_avais.txt:3` · `app/ponto/juiz_batida.py:159–180` |
| 3 | **RESOLVIDO.** «Uma ponta só batida segue o corte do miolo», com pergunta e indenização sem resposta ou com recusa. `x_confere_0105_r.md:17` · `x_avais.txt:3` · `app/docs/CORTES.md:424` |
| 4 | **RESOLVIDO no aval.** «Não pode criar colab sumido por exceção ou continue». A omissão observada na c44 é trabalho do construtor. `x_confere_0105_r.md:20` · `x_avais.txt:3` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:7` |
| 5 | **RESOLVIDO no aval.** «0 de gozo, 60 min indenizados». Os 58 da c44 são trabalho do construtor. `x_confere_0105_r.md:21` · `x_avais.txt:3` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:23` |
| 6 | **SEGUE ABERTO** para o DNA sem chave, achado 2. O zero declarado permanece uma resposta do cadastro. `x_confere_0105_r.md:22` · `x_avais.txt:3` · `app/escala/services/cadastro_tipo.py:240–248` |
| 7 | **RESOLVIDO.** «Noturno da pausa por duração fica como na base». O literal da resposta anterior, registrada em 26/11, fica [nao verificado]. `x_confere_0105_r.md:23` · `x_avais.txt:3` · `app/docs/PROMPTS.md:3026` |
| 8 | **RESOLVIDO no aval.** «Sem data civil». As substituições pela data da entrada na cópia são trabalho do construtor. `x_confere_0105_r.md:29` · `x_avais.txt:4–5` · `app/ponto/motor_calculo_v2.py:1052–1054,2659–2663` |
| 9 | **RESOLVIDO no aval.** «Um alinhamento pelo juiz» e «não sei só no período pendente, o lavrado fica». O realinhamento e o zero da c44 são trabalho do construtor. `x_confere_0105_r.md:30` · `x_avais.txt:5` · `app/ponto/motor_calculo_v2.py:3324–3353` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:15` |
| 10 | **RESOLVIDO quanto ao escopo.** «01 vale L-031 complemento» trata da pausa. O corte de 07/12 põe a tolerância cadastral de marcações depois do comboio. O leitor 10/20 da cópia é trabalho dessa fatia posterior. `x_confere_0105_r.md:31` · `x_avais.txt:5` · `app/docs/PROMPTS.md:3635` · `app/ponto/motor_calculo_v2.py:60–61,2259–2262` |
| 11 | **RESOLVIDO.** «Diferença > 0 no DIFF = PAREI com número» repõe o limiar literal. `x_confere_0105_r.md:32` · `x_avais.txt:5` · `app/docs/CORTES.md:529` |
| 12 | **SEGUE ABERTO** quanto ao campo da PAR, achado 6. A preservação do escritor único na árvore integrada é trabalho do construtor. `x_confere_0105_r.md:33` · `x_avais.txt:5` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:19` |
| 13 | **RESOLVIDO.** «Bateria pela regra verde (L-114)» explicita o certificado. A suíte verde da árvore a pousar continua exigida pela L-105. `x_confere_0105_r.md:36` · `x_avais.txt:8` · `x_leis_vivo.md:133,156` · `CLAUDE.md:158–161` | [nao verificado]

## Trabalho do construtor

- Preservar a pessoa no universo do export diante de exceção ou `continue`, conforme o caso sintético da c44. `app/folha/views.py:181–188` · `app/ponto/services/fechamento.py:1529–1537` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:7–11`
- Aplicar o devido por pausa, inclusive overrides com uma ou nenhuma janela, e retirar o piso sobre o cadastrado e o corte de 10 min no ramo batido a menor. `app/ponto/juiz_batida.py:159–180,366–395` · `app/ponto/motor_calculo_v2.py:2082–2084,3080–3092`
- Aplicar no B1 o desconto cadastrado e intra zero, preservando o zero declarado e o efeito noturno por duração da base. `app/ponto/motor_calculo_v2.py:3075–3093` · `app/ponto/juiz_batida.py:399–419` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:13,17,22`
- Restaurar no caso abaixo do piso os 0 min de gozo e 60 indenizados exigidos pelo selo e pelo aval. `app/ponto/tests/test_bug100_intra_da_autoridade.py:87–99` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:23`
- Encaminhar dia e alinhamento pelo juiz, preservar o lavrado e impedir o zero por ocupação pendente. `app/ponto/motor_calculo_v2.py:1039–1054,2659–2663,3324–3353` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:15`
- Preservar na integração o C9 vindo do juiz, o escritor único e o tripwire. `x_leis_vivo.md:65` · `x_avais.txt:5` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:19`
- Efetivar no caminho genérico a recusa sem motivo anunciada pela ajuda. Hoje o comando omite o argumento vazio e o serviço registra «sem motivo declarado». `app/ponto/management/commands/recalcular_fechamento.py:87–88,127–132` · `app/ponto/services/fechamento.py:728–739`
- Na fatia posterior de TOL, trocar a leitura 10/20 pela tolerância sindical com 5/10 na ausência de valor. `app/docs/PROMPTS.md:3635` · `app/ponto/motor_calculo_v2.py:60–61,2259–2262`
- O 0115 manda refazer da cópia o brief c27 e dá vez à c27. Também atribui ao construtor os itens 3–5 do ORÁCULO, com pouso próprio após o comboio. O brief c27 e os enunciados integrais desses itens ficam [nao verificado]. `x_avais.txt:6–7` · `x_leis_vivo.md:133` [nao verificado]

A identidade Git da cópia com o hash informado, os três deltas da PAR c36, a integração, a bateria e a suíte executadas, o DIFF sombra, o Opus final, a lista SDF, o PDF original da CCT e os efeitos em produção ficam [nao verificado]. [nao verificado]

## 12/12 04:31 · sessao 31372ee7e8aa · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 10 | proximo: devolver as divergências ao chat antes da próxima volta do construtor | onde: x_avais.txt:2

# CONFERE-RESPOSTAS-1112-0105 — INTERVALO-PRE-ASSINALADO-CONTRATO

**Veredito: DIVERGENCIA.** Dez achados, incluindo divergências documentais, ambiguidades e diferenças ainda presentes no código ou no laudo da c44. Dos 16 achados anteriores, dez estão resolvidos pelo aval e seis seguem abertos. `x_avais.txt:1–7` · `x_confere_noite_r.md:7–32`

Conferência exclusivamente por leitura. A cópia foi identificada pelo hash informado `effbd15e44a89011d33a5620407b7ad195525e00`. Validação independente pelos objetos Git, execução de testes, banco, logs e efeitos em produção **[nao verificado]**.

## 1. Conferência item por item

### Hierarquia e escopo

**CONFERE — substituição dos avais anteriores.** O `0105` substitui integralmente o `0015` e preserva as quatro invariantes do `2130`. A precedência declarada permite superar o dossiê e o BACKLOG onde a lei viva efetivamente responde. A L-004 exige escopo literal e a L-110 estabelece a regra como referência dos números. `x_avais.txt:1` · `x_leis_vivo.md:62,138`

**CONFERE — autoria da INTERVALO.** O aval atribui exclusivamente a esta obra as mudanças de intervalo e retira esses casos da PAR. A divisão respeita a autoridade existente de `periodos_do_dia` e `MotorBase.calcular_periodo`. Os resultados `720→660`, `360→60` e `40→0` atribuídos à PAR c36 estão **[nao verificado]**. `x_avais.txt:2–3` · `x_leis_vivo.md:60,65,69` · `app/core/juizes.py:1215–1221`

### (a) Batida a menor

**CONFERE — L-031 complemento.** A linha viva 80 contém literalmente “O DEVIDO e o do CADASTRO” e “SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia”, independentemente da flag. O dossiê que conserva zero para cinco minutos cede expressamente à lei. A cópia ainda contém o `max`, a tolerância de dez minutos e o teste que exige zero para 59 minutos batidos. São justamente comportamentos que o aval manda curar. `x_avais.txt:2` · `x_leis_vivo.md:80` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_DOSSIE-2611_r.md:62` · `app/ponto/motor_calculo_v2.py:69,2082–2084,3080–3092,3289,3541` · `app/ponto/tests/test_intra_tolerancia.py:34–37`

**CONFERE — 30/60 e unidade da pausa.** O aval esclarece que os valores da CCT não são filtro e que cada pausa cadastrada é julgada separadamente. Há teste existente de cadastro de 90 minutos e decisão registrada para duas pausas com uma delas ausente, com realizado de 480 minutos. `x_avais.txt:2` · `x_leis_vivo.md:80,82` · `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:150–154` · `app/docs/RELATO.md:32` · `app/docs/PROMPTS.md:3647`

**DIVERGENCIA 1 — o leitor existente não entrega integralmente o cadastro do dia.**

- Aval — “devido = o cadastrado do dia pelo leitor existente (overrides inclusive)”. `x_avais.txt:2`
- Código — `intervalo_cadastrado` consulta `pausas_do_dia`, mas utiliza as janelas retornadas somente quando `len(_pausas_cad) > 1`. Para uma janela, volta aos campos gerais `hora_inicio_intervalo` e `hora_fim_intervalo`. Sem `dia`, consulta a data de hoje. O próprio motor chama o leitor sem dia. `app/ponto/juiz_batida.py:147–180` · `app/ponto/motor_calculo_v2.py:934–935`
- O cadastro determina que o override manda sozinho, inclusive quando declara dia sem pausa. O vínculo lê os pares congelados da célula. A ata e o leitor do mínimo podem, portanto, consultar desenhos diferentes. `app/escala/models.py:298–308,1184–1219` · `app/ponto/juiz_batida.py:366–395` · `x_leis_vivo.md:71,75`

A atribuição da capacidade ao leitor existente não confere integralmente na cópia. Também permanece o ramo de precedência de `parametros.intrajornada_minutos`, anterior ao `max` mencionado pelo aval. `app/ponto/motor_calculo_v2.py:961–966,2082–2084`

### (b) Intervalo não batido

**DIVERGENCIA 2 — endereço literal da lei da flag.**

- Aval — “SEGUE ADIADA ate virar cadastro com trilha (LEIS.md:195, L-031 PELA-METADE)”. `x_avais.txt:2`
- Linha viva 195 — “o cadastro TipoEscala.intervalo_indenizavel decidir; False = sem indenizacao”. `x_leis_vivo.md:195`
- O texto “leitura da flag adiada ate virar cadastro com trilha” está no ESTADO da L-031, linha **79**. `x_leis_vivo.md:79`

**CONFERE — conteúdo da decisão sobre a flag.** O adiamento existe. A flag tem default `False`, a ata a repassa, o motor declara que não a lê e o teste estrutural exige essa ausência. O `0105` retira expressamente o `True indeniza` da volta anterior. `x_avais.txt:2` · `x_leis_vivo.md:79,82` · `app/escala/models.py:103–110` · `app/ponto/juiz_batida.py:425–431` · `app/ponto/motor_calculo_v2.py:925–930` · `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:156–175`

**CONFERE — pergunta faltante.** A L-033 diz que “a pergunta ao colab segue aberta sem bloquear”. O corte do miolo determina pergunta pela lâmpada apagada e preserva a exceção de `intervalo_livre`. O aval manda manter o emissor. A expressão anterior “sem cobranca” cede pela hierarquia indicada. `x_avais.txt:1–2` · `x_backlog_linha.txt:1` · `x_leis_vivo.md:83` · `app/docs/CORTES.md:424` · `app/chamados/services/fabrica_da_celula.py:52–74,139–157`

**DIVERGENCIA 3 — DNA histórico sem modo e zero declarado.**

- Aval — “nao batido = pre-assinalado pela L-032 (desconta o cadastrado, 0 indenizado)”. `x_avais.txt:2`
- Corte das 11:15 — `intervalo_duracao_min`, inclusive o 60 padrão, constitui pausa declarada sem janela fixa. `app/docs/PROMPTS.md:3651`
- Juiz — `intervalo_livre=True` lê a duração, enquanto DNA sem a chave devolve `0, 'dna sem modo de intervalo'`. O cadastro reconhece explicitamente zero como declaração de ausência de pausa. `app/ponto/juiz_batida.py:399–419` · `app/escala/services/cadastro_tipo.py:240–248`

A c44 registra a passagem de 60 para pendência no DNA antigo e de zero declarado para pendência na jornada `07:00–10:00`. A L-020 protege o DNA congelado. O corte 530 responde ao caso de `dna.marcos` nulo no previsto, sem explicitar o caso distinto de DNA com bordas e sem modo. `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:13,26` · `x_leis_vivo.md:71` · `app/docs/CORTES.md:530`

Permanece indeterminado o enquadramento desses casos na pré-assinalação e no “não sei” da regra (d). `x_avais.txt:2,4`

**DIVERGENCIA 4 — desconto noturno de pausa exclusivamente por duração.**

- Aval — “desconta o cadastrado, 0 indenizado”. `x_avais.txt:2`
- Dossiê — “Sem janela registrada ou declarada, ele não diz quantos desses minutos saem da base noturna”. `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_DOSSIE-2611_r.md:87`
- Código — a ata entrega duração sem janela, e o motor calcula o desconto noturno pela interseção dos intervalos. `app/ponto/juiz_batida.py:399–409` · `app/ponto/motor_calculo_v2.py:2167–2181`

O corte de 07/12 determina horário cadastrado quando existente e faixa no ORÁCULO para escala sem horário. O RELATO registra a resposta às perguntas de 26/11, mas o teor literal aplicável ao motor por duração está **[nao verificado]**. `app/docs/PROMPTS.md:3026,3628` · `app/docs/RELATO.md:58,4433`

### (c) SDF

**CONFERE.** A L-031 SDF viva determina “0 min de intrajornada indenizada”, com ou sem batida, por cadastro da escala com nome e leitor. Sem esse cadastro, a aplicação fica para fatia posterior ao comboio. O aval distingue a lista de homologação, que pode usar nome, do reconhecimento pelo motor. `x_avais.txt:2` · `x_leis_vivo.md:64,81`

O cadastro da O275/O277 citado historicamente trata de feriado como dia de trabalho. O motor da cópia também lê dias fixos de trabalho. Esses elementos não comprovam a identificação da parcela fixa de intrajornada. Existência desse cadastro específico e lista real SDF da competência 11 **[nao verificado]**. `app/docs/PROMPTS.md:1229,1239` · `app/ponto/motor_calculo_v2.py:2584–2592`

### (d) Mensal, TXT e piso de par curto

**CONFERE — alcance do bloqueio.** O aval distingue dia sem julgamento de dia fechado com furo exclusivamente de intervalo. A isenção está na L-033 e no código. Ata desalinhada, ponta aberta ou `nao_sei` impedem a isenção. `x_avais.txt:2–3` · `x_leis_vivo.md:83` · `app/folha/export.py:1258–1281,1299,1373`

**DIVERGENCIA 5 — omissão do colaborador no mensal e no TXT.**

- Aval — “dia sem julgamento nunca tira o colab do mensal nem do TXT”, com bloqueio pela porta e apresentação da lista. `x_avais.txt:2`
- Laudo c44 — “pulam o mensal inteiro do colaborador”, permitindo TXT com B e sem A. `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:7,11`

A cópia confirma a dependência estrutural. A porta é consultada antes do recálculo, a classificação usa os valores retornados e a montagem reutiliza essa lista. O aviso percorre apenas os classificados. Correção posterior da c44 **[nao verificado]**. `app/folha/views.py:133–140,181–188,226–237,270–274`

**DIVERGENCIA 6 — piso no caso de dois minutos e fronteira dos demais pares curtos.**

- Aval — “S01:00/E01:02 segue 60”. `x_avais.txt:2`
- Cópia — piso de 15 minutos e teste que exige indenização de 60 para esse caso. `app/ponto/turnos.py:478–482,525–529` · `app/ponto/tests/test_bug100_intra_da_autoridade.py:81–99`
- Laudo c44 — **58** para o mesmo par. Para oito minutos, há caso com **52 indenizáveis** e mudança do realizado de **720 para 712**. `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:5,23`

A resposta numérica de dois minutos está expressa. O aval não explicita o tratamento dos demais pares abaixo do piso quando a ata os reconhece e a geometria os exclui. O caso de 12,8–14,6 minutos consta como pendência histórica do BACKLOG. `x_backlog_linha.txt:1` · `app/ponto/juiz_batida.py:375–389` · `app/ponto/turnos.py:727–749`

## 2. Invariantes herdadas do 2130

O texto integral original do `2130` não integra o `x_avais.txt` desta rodada. A conferência das quatro invariantes utiliza as transcrições e descrições da conferência anterior. Literal integral **[nao verificado]**. `x_avais.txt:1` · `x_confere_noite_r.md:26–32`

**CONFERE — (a), nenhum juiz novo.** A L-002 exige a mesma autoridade para os leitores e a L-011 exige corte para registrar juiz novo. Já existem os juízes do intervalo e do valor do par. `x_leis_vivo.md:60,69` · `app/core/juizes.py:1215–1221`

**DIVERGENCIA 7 — (b), data civil residual.**

- Aval — “sem data civil (sem mapa = ‘nao sei’)”. `x_avais.txt:4`
- Código — `_dia_do_turno_do_par` devolve `(_dia_t or _ent.date()), _dia_t`, e o mensal usa `_dia_turno_juiz.get(entrada_local, entrada_local.date())`. `app/ponto/motor_calculo_v2.py:1047–1054,2659–2667`

A fatia ainda seleciona batidas pela data local. A c44 registra pendência no mensal quando falta o mapa, mas preserva seleção civil herdada. A L-085 determina o dia de início da jornada. `app/ponto/services/fechamento.py:252–256,393–396` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:15` · `x_leis_vivo.md:119`

**CONFERE — (c), alcance da flag.** O `0105` diz expressamente que a L-031 complemento vence o “so pela flag” do `2130`. A pausa batida a menor independe da flag, cuja leitura no não batido permanece adiada. A exceção SDF está escrita separadamente. `x_avais.txt:2,4` · `x_leis_vivo.md:79–81`

**DIVERGENCIA 8 — (c), tolerância de marcação.**

- Corte 529 — “5 min por marcacao com teto de 10 no dia”. `app/docs/CORTES.md:529`
- Código — `REGUA_LEGAL` contém 5/10, mas o motor declara 10/20 e `aplicar_tolerancia` compara as pontas com a constante de dez minutos. `app/core/regua_cct.py:39–46` · `app/ponto/motor_calculo_v2.py:58–61,2259–2262`

O corte específico da TOLERÂNCIA já determina leitura do cadastro e 5/10 na ausência de valor. A discrepância permanece na cópia e é distinta da tolerância da indenização de intervalo. `app/docs/PROMPTS.md:3635` · `x_avais.txt:2,4`

**CONFERE — (d), escritor único de C9 como contrato.** O aval determina “sem campo novo”, leitura do juiz do turno e escritor `MotorBase.calcular_mes`. O método existe e lê os turnos do juiz. A classe `PeriodoCalculo` da cópia não declara `c9`. O pareador já produz o carimbo de separação pelo teto. `x_avais.txt:4` · `x_leis_vivo.md:65` · `app/ponto/motor_calculo_v2.py:208–281,970–985,2518,2599–2602` · `app/ponto/turnos.py:172–198`

A atribuição `periodo.c9 = par.c9` pertence à PAR c35 segundo o laudo. A unicidade efetiva do escritor e o tripwire na integração permanecem **[nao verificado]**. `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:19,34–38`

## 3. DIFF, DINHEIRO e pronto

**DIVERGENCIA 9 — teor atribuído ao corte 529.**

- Aval TOLERÂNCIA 07 — “diferenca explicada por lei escrita segue com a lista, diferenca sem lei = PAREI (corte 529)”. `x_avais.txt:4`
- Corte 529 — “antes de curar, dizer no RELATO o que o corpo faz hoje e DIFF na sombra comp 11; diferenca > 0 = PAREI com numero”. `app/docs/CORTES.md:529`

A exceção para diferença explicada não consta do corte citado. O `0105` é posterior, mas a atribuição literal ao 529 não confere. O apontamento alcança a referência comum de tolerância e DIFF. `x_avais.txt:1,4`

**CONFERE — GUARDA_COMPETENCIA e ESPELHO-ONLINE.** A linha viva 158 limita a guarda à 09/2026 e registra a saída da 10. A cópia confirma ambas. O corte posterior ESPELHO-ONLINE retira o DIFF antecipado como condição do apply fora da guarda e determina lista ao DP no ato, sem TXT de reposição. `x_avais.txt:5` · `x_leis_vivo.md:157–158` · `app/ponto/services/fechamento.py:39–50,747–779` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–39`

A opção `--motivo-exportada` existe e encaminha o motivo ao serviço quando preenchida. A escrita registra a trilha. O recorte específico desta obra continua sendo competência 11 em diante, com 09/10 somente Pauta DP. `app/ponto/management/commands/recalcular_fechamento.py:87–88,127–132` · `app/ponto/services/fechamento.py:733–739,1159,1521–1526` · `x_backlog_linha.txt:1`

**DIVERGENCIA 10 — suficiência do “Pronto em cada uma”.**

- Aval — “Pronto em cada uma: verificador sem bloqueio -> DIFF sombra comp 11 por empresa (2, 3, 4) -> opus final”. `x_avais.txt:7`
- L-114 — a bateria de cenários pela regra é “o unico criterio de PRONTO de obra de calculo, de contrato e de placar”. O DIFF é impacto, “nunca e prova”. `x_leis_vivo.md:156`
- L-110 e regra de mão única — casos pela regra antes do código, propriedades fixas, suíte verde antes de todo pouso, revisão, mutante e censo. `x_leis_vivo.md:138,149` · `CLAUDE.md:154–161` [nao verificado]

A sequência operacional do aval é compatível com essas exigências. A expressão “Pronto em cada uma” deixa ambíguo se o verificador sem bloqueio inclui a certificação obrigatória. A sequência isolada não comprova a bateria. `x_avais.txt:7` · `x_leis_vivo.md:156`

**CONFERE — parada somente da obra.** A devolução da divergência ao chat e o prosseguimento das demais obras coincidem com a regra de parada e autonomia. `x_avais.txt:7` · `CLAUDE.md:168–176`

## 4. Destino dos 16 achados anteriores

**RESOLVIDO** significa que o aval resolveu a questão de contrato. A classificação não certifica a implementação posterior. **SEGUE ABERTO** identifica ambiguidade remanescente ou defeito concreto cuja correção ainda não está demonstrada. `x_avais.txt:1–7` · `x_leis_vivo.md:138,156`

| Nº anterior | Veredito | Conferência |
|---|---|---|
| 1 | **RESOLVIDO** | A proibição histórica perde efeito. O novo texto manda descontar o cadastrado no não batido. `x_avais.txt:1–2` · `x_confere_noite_r.md:8` |
| 2 | **RESOLVIDO** | “cura o max(cadastro, piso) e o zero ate 10 min”; o dossiê cede expressamente. Implementação ainda ausente na cópia. `x_avais.txt:2` · `x_leis_vivo.md:80` · `app/ponto/motor_calculo_v2.py:2084,3084–3085` |
| 3 | **RESOLVIDO** | “a lista SDF da comp 11 e leitura para a homologacao e pode usar o nome da escala; o motor so por cadastro”. `x_avais.txt:2` · `x_leis_vivo.md:81` |
| 4 | **RESOLVIDO** | “o ‘True indeniza’ do 0015 sai”. B1 cadastrado recebe dedução e zero indenizado nesta volta. `x_avais.txt:2` · `x_leis_vivo.md:79,82` |
| 5 | **RESOLVIDO** | “Pergunta da batida faltante: nao mexe, fica como esta”. `x_avais.txt:2` · `x_leis_vivo.md:83` · `app/docs/CORTES.md:424` |
| 6 | **RESOLVIDO** | “SEGUE ADIADA ate virar cadastro com trilha”. O conteúdo confere na linha 79, com erro de remissão registrado na divergência 2. `x_avais.txt:2` · `x_leis_vivo.md:79,195` |
| 7 | **RESOLVIDO** | “dia com E/S batidas e furo SO de intervalo e pagavel (L-033) e nao barra”. `x_avais.txt:2` · `app/folha/export.py:1274–1281,1299` |
| 8 | **SEGUE ABERTO** | O aval proíbe a omissão, mas a c44 ainda pula o mensal e oferece TXT parcial no cenário sintético. Divergência 5. `x_avais.txt:2–3` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:7,11` |
| 9 | **SEGUE ABERTO** | O esperado de 60 foi reiterado. A c44 registra 58 e alteração adicional no par de oito minutos. Divergência 6. `x_avais.txt:2` · `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:5,23` |
| 10 | **RESOLVIDO** | “30/60 sao os valores da CCT, nao filtro” e “Cada pausa cadastrada e julgada sozinha”. A capacidade do leitor permanece distinta, na divergência 1. `x_avais.txt:2` · `app/docs/RELATO.md:32` |
| 11 | **SEGUE ABERTO** | DNA histórico sem modo e zero declarado continuam sem enquadramento inequívoco. Divergência 3. `x_avais.txt:2` · `app/ponto/juiz_batida.py:399–419` · `app/escala/services/cadastro_tipo.py:240–248` |
| 12 | **SEGUE ABERTO** | Falta o critério de distribuição da duração sem janela na base noturna. Divergência 4. `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_DOSSIE-2611_r.md:87` · `app/docs/PROMPTS.md:3628` |
| 13 | **RESOLVIDO** | “L-031 complemento vence o ‘so pela flag’ do 2130”. `x_avais.txt:4` · `x_leis_vivo.md:79–81` |
| 14 | **SEGUE ABERTO** | O aval reafirma ausência de data civil, mas os retornos civis continuam na cópia. Divergência 7. `x_avais.txt:4` · `app/ponto/motor_calculo_v2.py:1054,2663` |
| 15 | **SEGUE ABERTO** | A régua 5/10 e o consumidor de dez minutos permanecem distintos. Divergência 8. `app/docs/CORTES.md:529` · `app/core/regua_cct.py:45–46` · `app/ponto/motor_calculo_v2.py:60–61,2259–2262` |
| 16 | **RESOLVIDO** | “sem campo novo: C9 lido do juiz do turno, escritor unico MotorBase.calcular_mes”. A prova integrada permanece **[nao verificado]**. `x_avais.txt:4` · `x_leis_vivo.md:65` · `app/ponto/motor_calculo_v2.py:2518,2599–2602` |

## 5. Fecho

**DIVERGENCIA — devolver ao chat antes da próxima volta.** Permanecem abertos os achados anteriores **8, 9, 11, 12, 14 e 15**. A parada alcança somente esta obra, conforme o próprio aval. `x_avais.txt:7` · `x_confere_noite_r.md:20–24,30–31`

DIFF sombra da competência 11 por empresas 2, 3 e 4, lista SDF, AUDITA-252, bateria, suíte integrada, preservação efetiva dos gravados e Opus final **[nao verificado]**. `x_logs_INTERVALO-PRE-ASSINALADO-CONTRATO_construtor_c45_x_verif_c44_r.md:40` · `x_avais.txt:2,7` [nao verificado]

## 12/12 04:26 · sessao 8c42fe64a36b · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 2 | proximo: devolver ao chat antes da proxima volta do construtor | onde: app/docs/LEIS.md:136

Conferência em leitura. O diretório não contém `x_avais.txt`, `x_confere_noite_r.md` nem os demais arquivos `x_*`; usei o texto fornecido na mensagem para esses anexos e a cópia de código no diretório. Não consegui validar o hash por Git, nem criar `r.md`, pois o ambiente está em modo somente leitura. [nao verificado]

## Aval atual

- **CONFERE — hierarquia e pausa curta.** O aval põe o complemento L-031 acima do dossiê quanto à pausa batida a menor. O complemento existe na lei viva e determina devido pelo cadastro e supressão sem tolerância; a lei viva também registra que o código ainda usa piso e tolerância de 10 minutos. Assim, a divergência com o dossiê que prevê zero para cinco minutos é resolvida pela hierarquia declarada. `app/docs/LEIS.md:79–80,193–194`; aval fornecido, itens “INTERVALO (a)” e “Pronto em cada uma”.

- **CONFERE — flag, pergunta e SDF.** A L-031 viva registra que a leitura da flag foi adiada até cadastro com trilha; o aval mantém essa leitura adiada e diz que o “True indeniza” do aval antigo deixa de valer. Para SDF, a lei viva exige reconhecimento por cadastro; o aval limita o motor ao cadastro e aceita a lista da competência 11 como leitura para homologação. `app/docs/LEIS.md:79–81,193`; aval fornecido, itens “INTERVALO (b)–(c)” e “TOLERANCIA 01”.

- **CONFERE — regra (d).** O aval diz que dia sem julgamento não some do mensal nem do TXT, vira “não sei” e é barrado na porta com lista; também declara pagável o dia com entrada e saída batidas cujo único furo é o intervalo. Isso responde ao alcance que o achado anterior 7 apontava como ambíguo. A lei viva prevê o segundo caso na L-033. Aval fornecido, itens “INTERVALO (d)” e “TOLERANCIA 05”; `app/docs/LEIS.md:81,195`.

- **DIVERGÊNCIA 1 — `Pronto em cada uma` omite a bateria exigida pela L-114.** O aval define pronto como verificador sem bloqueio, DIFF sombra da competência 11 por empresa e Opus final. A L-114 chama a bateria pela regra de “único critério de PRONTO” para obras de cálculo e contrato. A sequência do aval não a inclui. Aval fornecido, “Pronto em cada uma”; `app/docs/LEIS.md:136` (L-114).

- **DIVERGÊNCIA 2 — escritor de C9 ainda não confere no código.** O aval declara leitor de C9 pelo juiz do turno e escritor único `MotorBase.calcular_mes`. Na cópia, `PeriodoCalculo` não declara `c9`; isso também consta no achado anterior 16. A regra de escritor único está na L-007. O aval não esclarece como o escritor indicado grava um campo ausente no tipo de resultado. Aval fornecido, “TOLERANCIA 06”; `app/ponto/motor_calculo_v2.py:208–281`; `app/docs/LEIS.md:65`.

- **Código citado, com divergência ainda visível:** o aval afirma que a tolerância de indenização e o piso de par curto “seguem” nos valores indicados, enquanto o texto da lei viva registra que o código ainda aplica tolerância de 10 minutos e usa `max(cadastro, piso)`. `app/docs/LEIS.md:80`; aval fornecido, “INTERVALO (a)” e “TOLERANCIA 01”. O trecho do aval descreve o comportamento pretendido, mas não comprova que o código já o implementa. **Não classifiquei como divergência adicional** porque a obra está em construção e o próprio aval põe a conferência antes da próxima volta do construtor. `app/docs/LEIS.md:80`; aval fornecido, abertura e “Pronto em cada uma”.

- **[não verificado]** A cópia não contém os anexos `x_cortes_obra.txt` nem `x_confere_noite_r.md`; por isso, não pude conferir o texto dos cortes específicos desta obra nem confirmar se os 16 achados abaixo correspondem integralmente ao relatório anterior. O dossiê fornecido menciona cortes e perguntas, mas não substitui o conteúdo ausente desses dois anexos. [não verificado]

## Achados da conferência anterior

1. **Divergência histórica sobre pausa sem batida — RESOLVIDO.** O aval novo diz que a pausa sem batida é pré-assinalada pela L-032, com dedução do cadastrado e zero indenizado; declara que a regra “True indeniza” do aval antigo sai. Aval fornecido, “INTERVALO (b)”.
2. **Pausa curta no código e dossiê — RESOLVIDO pelo aval.** Ele exige devido do cadastro e supressão sem tolerância; o dossiê cede à lei pela hierarquia declarada. Aval fornecido, abertura e “INTERVALO (a)”; `app/docs/LEIS.md:80`.
3. **Lista SDF e cadastro que falta — RESOLVIDO quanto à regra.** O aval especifica lista SDF da competência 11 para homologação e motor por cadastro, podendo usar nome de escala na lista. A ocorrência e os valores reais seguem sem comprovação. Aval fornecido, “INTERVALO (c)”; produção: [não verificado].
4. **B1 com flag `True` — RESOLVIDO.** A flag é lida apenas para intervalo não batido; o aval diz expressamente que o “True indeniza” do 0015 sai. Aval fornecido, “INTERVALO (b)” e “TOLERANCIA 01”.
5. **Pergunta de batida faltante no B1 — RESOLVIDO.** O aval determina que não mexe na pergunta e cita L-033 e corte do miolo. Aval fornecido, “INTERVALO (b)”.
6. **Cadastro com trilha para leitura da flag — RESOLVIDO como escopo.** A leitura segue adiada até cadastro com trilha, sem cadastro novo na UI. Aval fornecido, “INTERVALO (b)” e “TOLERANCIA 01”.
7. **Alcance do bloqueio do export — RESOLVIDO no contrato.** O aval distingue dia sem julgamento, que barra com lista, do furo somente de intervalo com E/S batidas, que é pagável. A execução concreta da porta continua por verificar. Aval fornecido, “INTERVALO (d)”; código da porta: [não verificado].
8. **Colaborador omitido no mensal/TXT — RESOLVIDO no contrato, implementação [não verificado].** O aval manda manter o colaborador no mensal e TXT e barrar a porta com lista. O código disponível monta e classifica o TXT a partir de `_fechs_lido`; ele não prova, por si só, que uma apuração pendente permanece nessa lista. Aval fornecido, “INTERVALO (d)”; `app/folha/views.py:181–188,226–237`.
9. **Piso de par interno curto — RESOLVIDO como resposta exigida.** O aval fixa `S01:00/E01:02 → 60`. O código mantém o piso de 15 minutos para reconhecer intervalos, mas não confirma esse resultado de indenização; a implementação segue [não verificado]. Aval fornecido, “INTERVALO (d)”; `app/ponto/turnos.py:520–529`.
10. **Unidade da pausa e cadastro fora de 30/60 — SEGUE ABERTO.** O aval diz que cada pausa cadastrada é julgada sozinha, mas não especifica como combinar várias pausas no mesmo dia nem resolve o cadastro de 90 minutos mencionado no achado. Aval fornecido, “INTERVALO (a)” e “INTERVALO (d)”; dossiê fornecido, §8, pergunta 2.
11. **DNA histórico/default e duração zero — SEGUE ABERTO.** O aval não define se o DNA sem modo, a duração padrão 60 ou a duração zero constituem declaração suficiente para deduzir pausa. Aval fornecido, “INTERVALO (a)–(b)”; dossiê fornecido, §8, pergunta 3.
12. **Dedução da base noturna para pausa por duração — SEGUE ABERTO.** O aval fixa total a deduzir, mas não diz como distribuir essa dedução na base noturna quando não há janela. Aval fornecido, “INTERVALO (a)”; dossiê fornecido, §8, pergunta 4.
13. **Invariante 2130: indenização só pela flag — RESOLVIDO pelo aval e pela hierarquia declarada.** O próprio aval limita a flag à pausa sem batida e aplica o complemento L-031 à pausa batida a menor. A L-031 complementar existe na lei viva. Aval fornecido, “INTERVALO (a)–(b)” e “TOLERANCIA 01”; `app/docs/LEIS.md:80`.
14. **Data civil no código — RESOLVIDO no requisito, implementação [não verificado].** O aval exige “sem mapa = não sei”; a cópia ainda agrupa batidas pela data local. O texto fornecido não demonstra que o código foi alterado para cumprir o requisito. Aval fornecido, “TOLERANCIA 04”; `app/ponto/services/fechamento.py:252–256,393–396`.
15. **Tolerância de marcação de 5/10 — SEGUE ABERTO.** O aval trata tolerância da indenização, mas não declara a regra de pontualidade de 5 minutos por marcação e teto diário de 10 que o achado anterior atribuía ao corte 529. Aval fornecido, “TOLERANCIA”; `app/ponto/motor_calculo_v2.py:66–69`.
16. **Escritor único de C9 — SEGUE ABERTO no código.** O aval nomeia o escritor, mas o resultado `PeriodoCalculo` da cópia não tem campo `c9`. A declaração do aval não comprova que a integração resolve essa ausência. Aval fornecido, “TOLERANCIA 06”; `app/ponto/motor_calculo_v2.py:208–281`.

**Saldo:** 1 divergência no aval — o critério de pronto não menciona a bateria da L-114 — e 5 achados anteriores seguem abertos (10, 11, 12, 15 e 16). `app/docs/LEIS.md:136`; demais classificações conforme os itens acima.

_12502 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
