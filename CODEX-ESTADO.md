# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 17:26** · publicado em **19/12/2026 17:26** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 17:26 · sessao ea42827f4179 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: exigir motivo na porta de encerramento administrativo | onde: app/chamados/models.py:505

## Oito candidatas, por prioridade

**1. BACKLOG:2738 — ADMIN-FECHA-SEM-MOTIVO**

- **Defeito:** `ChamadoColaborador.fechar` aceita resolução vazia. A transição grava o encerramento sem exigir motivo. A trilha registra estado e ator, mas omite o motivo. `app/chamados/models.py:327`, `:505`; `app/chamados/services/fecho_runtime.py:181`.
- **Impacto:** 18 dias encerrados sem motivo. Pessoas distintas [nao verificado]. Contar colaboradores dos chamados encerrados via admin sem resolução ou motivo na trilha. `app/docs/BACKLOG.md:2738`.
- **Cura:** validação obrigatória na origem, com campo de motivo na tela. A mesma classe já foi curada no encerramento administrativo de disputas. Lei respondida pela L-007. `app/chamados/models.py:2410`; `app/docs/LEIS.md:65`.
- **Arquivos da cura:** `app/chamados/models.py:505`, `app/chamados/services/fecho_runtime.py:181`, `app/chamados/services/acoes_chamado.py:294`.

**2. BACKLOG:3485 — A4-PUSH-E-BOTAO-DA-ESPERA** [nao verificado]

- **Defeito:** push comunica espera de validação do DP mesmo quando falta documento. O botão PDF do histórico no painel de ausência aponta para uma página HTML. `app/ponto/services/ausencia.py:986`; `app/templates/ponto/partials/painel_ausencia.html:258`; `app/ponto/views.py:2035`, `:3055`.
- **Impacto:** 12 pessoas, 25 chamados em 90 dias, um chamado em 30 dias. Uso do botão PDF [nao verificado]. `app/docs/BACKLOG.md:3485`.
- **Cura:** saída simples, usando a espera correspondente ao estado e identificando corretamente o formato oferecido. A obra-mãe pousou em 17/12. Lei de UI respondida em L4 e L9. `app/docs/BACKLOG.md:2159`; `app/docs/LEIS-UI.md:39`, `:95`.
- **Arquivos da cura:** `app/ponto/services/ausencia.py:986`, `app/templates/ponto/partials/painel_ausencia.html:258`, `app/ponto/views.py:2035`.

**3. BACKLOG:3460 — LASTRO-GUARDA-NO-CADASTRO**

- **Defeito:** o cadastro permite ativar tipo de ausência sem faixa de precedência. A prévia do chat também pode aprová-lo. O juiz posteriormente recusa o mesmo tipo. `app/ponto/services/ausencia.py:1987`; `app/ponto/services/checar_ausencia.py:23`; `app/ponto/precedencia.py:104`.
- **Impacto:** [nao verificado]. Cruzar tipos ativos ausentes do mapa de precedência com colaboradores que possuem ausências desses tipos. A população da LASTRO foi de 124 pessoas em novembro e 93 em dezembro, conforme `app/docs/BACKLOG.md:2846`.
- **Cura:** guarda simples no cadastro, reutilizando a validação existente. Lei respondida pela LASTRO-FAIXA-SEM-DEFAULT, pousada em 19/12. `app/docs/BACKLOG.md:2269`; `app/ponto/services/ausencia.py:75`.
- **Arquivos da cura:** `app/ponto/services/ausencia.py:1987`, `app/ponto/views_tipos_ausencia.py:79`, `app/ponto/services/checar_ausencia.py:23`.

**4. BACKLOG:3351 — DP-LOTE-ACHADOS-FILA**

- **Defeito:** regularizar retorno pode devolver ao estado pendente uma justificativa já decidida, quando esta permanece sem saída informada. A consulta ao turno aberto ocorre antes da transação. `app/ponto/services/regularizacao.py:51`, `:87`.
- **Impacto:** [nao verificado]. Contar colaboradores com justificativa decidida, entrada ainda órfã e saída informada nula. Conferir mudanças posteriores na trilha de regularização.
- **Cura:** validação sob trava na origem. A classe já foi curada na porta de justificativa do aplicativo. LOST-UPDATE-AUSENCIA e DP-LOTE-SEM-TRAVA pousaram. `app/ponto/services/justificativa.py:126`; `app/docs/BACKLOG.md:2510`, `:2688`.
- **Lei:** L-007 exige trilha. A regra específica para eventual reabertura da justificativa nessa operação permanece [nao verificado]. `app/docs/LEIS.md:65`.
- **Arquivos da cura:** `app/ponto/services/regularizacao.py:87`, `app/ponto/services/justificativa.py:126`.

**5. BACKLOG:2736 — BO-0611-05-TEM-GPS-LEITORES**

- **Defeito:** o juiz considera coordenada zero como ausência de GPS. A contagem de vínculo e a reavaliação de ocorrências continuam aceitando pares apenas por serem não nulos. `app/ponto/services/geofence.py:51`, `:145`, `:436`.
- **Impacto:** o censo registrou 35 leitores divergentes entre 41 sítios. Pessoas afetadas [nao verificado]. Contar colaboradores com batidas de coordenada zero e comparar as decisões desses leitores com o juiz. `app/docs/BACKLOG.md:2736`.
- **Cura:** corrigir os leitores para consultar o juiz antes de limitar as batidas examinadas. A obra-mãe já pousou. A autoridade está decidida. `app/docs/BACKLOG.md:2613`; `app/docs/CORTES.md:572`.
- **Arquivos da cura:** `app/ponto/services/geofence.py:51`, `app/chamados/views.py:727` e demais leitores divergentes do censo.

**6. BACKLOG:2734 — TRIAGEM-OFFLINE-FILA**

- **Defeito:** a PWA guarda a precisão do GPS no IndexedDB e omite o campo durante a sincronização. A API aceita esse campo e o juiz usa sua ausência para classificar posição exterior como GPS incerto. `app/static/pwa.js:107`, `:143`; `app/api/views.py:426`; `app/ponto/services/geofence.py:111`.
- **Impacto:** [nao verificado]. Contar colaboradores com batidas sincronizadas, coordenadas válidas e `gps_accuracy` nula. A existência da precisão no dispositivo antes do envio exigiria evidência adicional.
- **Cura:** saída simples, transmitir o campo de precisão já coletado. A triagem de câmera offline permanece em obra parada. Esta fatia é de transporte do GPS. O contrato do campo já existe na API. `app/docs/BACKLOG.md:2707`; `app/api/views.py:659`.
- **Arquivos da cura:** `app/static/pwa.js:143`, com validação do recebimento em `app/api/views.py:426`.

**7. BACKLOG:2731 — BO-ROTULO-FILA-DO-VERIF-C6**

- **Defeito:** o PDF do histórico imprime diretamente `status_local`, embora a tela disponha do catálogo de rótulos. O filtro também aceita estados ausentes do seletor. `app/relatorios/pdf_chamados.py:116`; `app/chamados/templatetags/chamados_tags.py:84`; `app/relatorios/views.py:800`.
- **Impacto:** [nao verificado]. Cruzar registros de emissão de PDF do histórico com os chamados e estados apresentados.
- **Cura:** reutilizar o catálogo e validar o filtro na origem. O terceiro vocabulário já pousou. Lei de UI respondida por L1 e L6. `app/docs/BACKLOG.md:2730`; `app/docs/LEIS-UI.md:23`, `:77`.
- **Arquivos da cura:** `app/relatorios/pdf_chamados.py:116`, `app/relatorios/views.py:800`, `app/chamados/services/verbos.py:170`.

**8. BACKLOG:2827 — F-346-FILA-OPUS**

- **Defeito:** a remarcação de férias conserva a confirmação anterior após alterar as datas, oculta o reenvio na tela e carece de trilha própria da remarcação. `app/ferias/services.py:729`; `app/templates/ferias/_secao_colab.html:118`; `app/ferias/views.py:741`.
- **Impacto:** [nao verificado]. Cruzar agendamentos confirmados com alterações posteriores de datas e mensagens de confirmação. 
- **Cura:** cabe aviso na origem e trilha da remarcação pela L-007. Invalidar a confirmação exige resposta específica de lei, pois o teste atual exige sua conservação. A F-346 já pousou. `app/docs/LEIS.md:65`; `app/ferias/test_remarcar_limpa_janela_f346.py:107`; `app/docs/BACKLOG.md:2118`.
- **Arquivos da cura:** `app/ferias/services.py:729`, `app/ferias/views.py:741`, `app/templates/ferias/_secao_colab.html:118`.

## Descartes

As referências numéricas abaixo correspondem às linhas de `app/docs/BACKLOG.md` presentes no anexo.

- **Inventário de leitores, portas e juízes, sem defeito individual demonstrado — 278.** `app/docs/BACKLOG.md:2990` a `:3316`.
- **Instrumentos, selos, crons, hooks, medidas, registros de aval e resíduos técnicos — 111.** Linhas 2726, 2733, 2747–2749, 2754, 2760–2765, 2768, 2770–2771, 2773–2774, 2779, 2785, 2787, 2790, 2792, 2821, 2824, 2831, 2836, 2843, 2863, 2866, 2869–2870, 2900, 2910, 2913, 2918–2919, 2945–2946, 2951, 2957, 2959–2960, 2963–2967, 2974, 2977–2979, 2982–2984, 2987, 3317–3320, 3322, 3324–3325, 3329, 3333, 3336, 3339, 3342, 3346, 3348, 3356, 3368, 3373, 3375, 3384, 3386–3390, 3395–3396, 3402–3403, 3405–3410, 3416, 3418, 3420, 3424–3425, 3428, 3436, 3441–3445, 3464, 3468, 3476–3482, 3484.
- **Pousados, absorvidos ou superados — 17.** Linhas 2739, 2793, 2850, 2855, 2896, 2898, 2909, 2962, 2975–2976, 3347, 3380–3381, 3398, 3432, 3471–3472.
- **Espera de corte, `!`, decisão, medida ou lista ao DP — 49.** Linhas 2724, 2728–2729, 2753, 2777, 2815, 2834, 2837, 2845–2846, 2849, 2853, 2856–2858, 2860–2861, 2864, 2867, 2897, 2899, 2916–2917, 2944, 2948–2950, 3332, 3337, 3341, 3353–3355, 3399, 3401, 3421, 3426–3427, 3430, 3434, 3438–3440, 3454, 3461–3463, 3469–3470.
- **Dependência ou fatia com obra proprietária — 31.** Linhas 2723, 2737, 2781, 2796, 2804, 2806–2807, 2829, 2905, 2912, 2915, 2921, 2923, 2925–2926, 2928, 2947, 2969–2970, 3327–3328, 3350, 3367, 3393, 3431, 3446–3447, 3449, 3455, 3487, 3489.
- **Espera do aplicativo nativo — 3.** Linhas 3453, 3456, 3458.
- **Menor prioridade, ocorrência não demonstrada ou complemento de fatia — 4.** Linhas 2732, 3374, 3451, 3486.

**Total do anexo — 501 linhas = 493 descartadas + 8 selecionadas.**

**Limite da leitura:** conferi os pontos de código citados nas candidatas e alguns descartes. A classificação das demais linhas utiliza o texto do anexo. Não conferi individualmente o código dos 278 sítios do inventário nem todos os resíduos agrupados. Seus efeitos atuais ficam [nao verificado]. Nenhum arquivo foi alterado.

## 19/12 17:26 · sessao 3d5bab8dfe96 · - · - · origem=Ronald (tmux)

**Candidatas do trecho (76 linhas)**

1. **1513 — O50-CELULA-APOS-DESLIGAMENTO.** A porta de desligamento chama `fechar_vinculos_ativos`, que deixa vigências futuras abertas. O gerador respeita a vigência declarada e continua podendo gerar trabalho após demissão. `app/colaboradores/services/desligamento.py:230-232`, `app/colaboradores/services/vinculo.py:650-669`, `:883-892`, `app/ponto/portas/celula.py:1423-1465`. Medidos 108 colaboradores, 2.546 células na produção em 11/11 (`BACKLOG.md:1513`), 2.580 dias na sombra em 17/12 (`RELATO.md:9863`). Cura na porta, com regeneração futura. Lei decidida na origem (`RELATO.md:9851,9863`); passivo espera `!`. DESLIGADO fatia 1/2 já pousou (`RELATO.md:11155`). Arquivos de cura citados acima e `app/ponto/services/cadastro_futuro.py`.

2. **1204 — O121-A1-VINCULO-CORRIGE-O-PASSADO.** O piso e a guarda de regeneração persistem em `app/colaboradores/services/vinculo.py:64-102` e `app/ponto/portas/celula.py:248-251`. Medida histórica de 31 dias barrados em um colaborador, corrigido posteriormente (`BACKLOG.md:1408`). Atual [nao verificado]; contar colaboradores distintos nos registros de auditoria «NAO regenerados: competencia LAVRADA», conforme `PROMPTS.md:1674`. A L-113, cláusula 2, permanece pela metade (`LEIS.md:209`). Cláusulas 1 e 3 já curadas. O65 fechou (`BACKLOG.md:1547`). O aval libera a A1 após VETO A (`PROMPTS.md:1674`); guarda 09 permanece segundo `PROMPTS.md:3714`. Cura nas guardas da porta, com trilha e tratamento da competência guardada.

3. **1174 — VETO-ATO-HUMANO-MOSTRA-E-TRILHA.** `app/chamados/models.py:1442-1445` pula a consulta de veto quando humano, e `:1492-1499` só registra a recusa. O vigia explicita a falta de trilha humana em `app/ponto/services/furos_vetados.py:88-116`. Pessoas afetadas [nao verificado]; contar colaboradores distintos nos achados do vigia e cruzar com ações humanas da auditoria. Cabe em aviso e trilha na origem. Lei explícita `PROMPTS.md:1659`; pouso A já baixado em `BACKLOG.md:1184`, B/C residuais. Cura em `chamados/models.py`, `chamados/services/trilha_reabertura.py`, `chamados/views_arquivar.py`, `chamados/views.py` e `chamados/services/competencia_trancada.py`.

**Contagem exclusiva**

- Instrumento, selo, cron, placar ou registro — 17.
- Já pousado, absorvido ou lista — 7.
- Espera corte, `!` ou congelamento — 14.
- Dependência, complemento ou motor — 28.
- Medida anterior à cura — 3.
- Menor prioridade ou defeito de produto não comprovado — 4.
- Candidatas — 3.

Total 76. Classificação por linhas encaminhada ao agente principal. Código dos descartados sem leitura integral [nao verificado].

## 19/12 17:26 · sessao 3b3eb9f57720 · - · - · origem=Ronald (tmux)

Recorte de 1972 a 2289, total de **95 linhas do anexo**.

**Candidatos confirmados**

- **2176 MESA-BOTOES-CEGOS-SEM-TRATADOR.** O template envia duas ações sem tratadores, e o POST devolve “Nada a fazer” (app/templates/chamados/partials/modal_fio.html:190-204, app/chamados/services/fio.py:818,1019). Um chamado medido, número de pessoas [não verificado]. Contar colaboradores distintos com perguntas cegas não respondidas pelo predicado de app/chamados/templatetags/chamados_extras.py:6-11. Saída simples autorizada pela LEIS-UI.md:40-41, retirar botões sem ação. Implementar exclusão requer conferir a lei de preservação dos fatos (BACKLOG.md:1256). Cura em modal_fio.html e fio.py.
- **2198 CDV-D3-SAVE-INTEGRAL.** Instâncias carregadas antes da trava são salvas integralmente na vinculação e transferência de posto (app/colaboradores/views.py:350,377,1496,1517). A guarda confere situação e depois salva todos os campos (app/colaboradores/services/colaborador.py:84-92,152-160). Pode perder edição concorrente do código Domínio (views.py:1331). Pessoas afetadas [não verificado], correlacionar trilhas de cadastro e transferência, além de reproduzir concorrência. Cura na origem por `gravar` com os campos declarados da operação (colaborador.py:45,126-136). Desligamento já relê sob trava e grava campos determinados (desligamento.py:153-156,230). Precedente LOTE3 pousado (BACKLOG.md:2519).
- **2209 [nome]-VIEW-EMPRESAS-VISIVEIS.** POST busca colaborador por PK sem conferir escopo e pode editar sua célula (app/ponto/views.py:3625-3632,3645-3652). Pessoas [não verificado], contar colaboradores fora do escopo e atos registrados da porta. Cabe validação pelo juiz de escopo existente (app/colaboradores/mixins.py:238-259) e pelo filtro de empresas visíveis (app/colaboradores/queries.py:78-86). A gaveta irmã já recebeu a guarda (colaboradores/views.py:3106-3112). A classe remanescente está registrada em BACKLOG.md:1953, item 5.

**Classificação exclusiva**

- Instrumento/medida, 29 — 1972,1974,2026,2028,2029,2046,2048,2049,2060,2064,2069,2073,2088,2089,2092,2095,2101,2152,2154,2187,2203,2215,2216,2222,2224,2235,2240,2266,2268.
- Aval/ordem, 11 — 2018,2019,2020,2024,2037,2039,2040,2041,2042,2045,2243.
- Pousado/absorvido/mesma classe, 6 — 2093,2120,2127,2185,2231,2250.
- Dependência/lei/sem vez, 22 — 2025,2047,2143,2146,2148,2151,2153,2155,2180,2184,2202,2211,2212,2214,2230,2232,2264,2271,2284,2286,2289,2282.
- Lista do admin/zero/aviso, 8 — 2105,2149,2165,2169,2177,2207,2249,2253. Confirmado em RELATO.md:1153-1155.
- Mecanismo atual e alcance ainda [não verificado], 16 — 1987,2116,2124,2140,2142,2158,2160,2182,2208,2210,2254,2255,2262,2274,2275,2281.
- Candidatos, 3 — 2176,2198,2209.

Total 95. Se a linha 2209 for tratada como saldo da obra já registrada em BACKLOG.md:1953, são 2 candidatos e 7 no grupo da mesma classe.

## 19/12 17:25 · sessao feb5181a9680 · - · - · origem=Ronald (tmux)

Recorte 2291–2718 do anexo, 161 linhas.

**Candidatos confirmados:** 2293, 2405, 2488, 2520, 2521, 2527. Evidências de código, medidas e dependências enviadas ao agente principal. A dependência da 2520 foi resolvida pelo pouso de DESLIGADO em 18/12 (`app/docs/RELATO.md:11155`).

**Contagem dos grupos:**

- Instrumento, selo, cron, medida, aval ou conduta — 78.
- Pousado ou absorvido — 5.
- Dependência de obra aberta, corte ou `!` — 38.
- Alcance zero medido, lista administrativa, aviso ou código órfão — 15.
- Demais riscos de produto sem confirmação suficiente — 19.
- Candidatos confirmados — 6.

Total: **161**. Os números exclusivos das linhas foram enviados ao agente principal. A linha 2624 teve o trecho intermediário truncado, mas seu estado de andamento foi identificado. O código dos demais descartados não recebeu verificação individual.

## 19/12 17:24 · sessao 66d5b631a295 · - · - · origem=Ronald (tmux)

Recorte 1525–1969, 65 linhas do anexo. Candidatas confirmadas no código desta cópia:

- **1705 — [nome]-HE-NAO-POR-MINUTO.** A gestão usa decisão por dia, ignorando os minutos já recusados (`app/ponto/services/gestao_he.py:92-108,302-310`). Caso histórico de um colaborador (`app/docs/BACKLOG.md:1705`); frota [nao verificado], cruzar recusas vigentes do admin e minutos novos da lavra. Cura de tela em `gestao_he.py`. A regra está respondida (`app/docs/CORTES.md:480`), e a recusa do sistema já recebeu tratamento equivalente (`app/docs/RELATO.md:5672`).
- **1699 — RETRATO-PDF-HORA-DA-GERACAO.** A tela conhece o instante da lavra, mas o PDF só mostra instante da geração (`app/folha/views_retrato.py:205,243,431-439,477-483`; `app/relatorios/pdf_base.py:74,145`). Um colaborador documentado (`app/docs/BACKLOG.md:1699`); total [nao verificado], comparar retratos com fechamento posterior. Aviso simples no PDF, em `views_retrato.py`. A autoridade e seu frescor já são tratados na tela (`app/docs/BACKLOG.md:1698`; `app/folha/views_retrato.py:205-212`).
- **1854 — FURO-APURADO-FALSE-EM-VEZ-DE-NONE.** O encerramento filtra a lista de furos (`app/ponto/services/fechamento.py:1141-1145`), mas as duas lavras passam essa lista integral (`:1487,1541`) e todos os dias ausentes recebem `False` (`app/ponto/services/dia_pago.py:378`). Alcance [nao verificado], contar colaboradores com dia não encerrado na hora da lavra e `furo_apurado=False`. Exige alteração da semântica diária da lavra, em `fechamento.py`, `dia_pago.py` e leitores. L-073 (`app/docs/LEIS.md:102`), triestado (`app/ponto/services/dia_pago.py:178`). O teto já curou a afirmação prematura de `True` (`app/ponto/services/fechamento.py:451-486`).
- **1966 — FICHA-LE-O-CARIMBO.** A ficha passa vínculos sem a célula (`app/colaboradores/services/ficha.py:120-128`), embora a autoridade seja a geradora (`app/escala/alimentacao.py:240-259,281-289`). Alcance [nao verificado], comparar a seleção atual com a seleção alimentada pela célula de hoje. Cura em `ficha.py` e caminho que carrega a célula. Lei O69 (`app/docs/BACKLOG.md:1556`); mesma classe curada em outros leitores (`app/docs/CORTES.md:490`; `app/docs/BACKLOG.md:1967`). Custo da consulta excederia teto em uma query (`app/docs/BACKLOG.md:1966`).

Grupos exclusivos, números referentes a `app/docs/BACKLOG.md`:

- Instrumento/conduta/limpeza técnica/medida/registro (23) — 1528, 1529, 1532, 1533, 1534, 1535, 1539, 1551, 1736, 1739, 1807, 1811, 1829, 1834, 1839, 1840, 1842, 1859, 1921, 1935, 1938, 1950, 1952.
- Curadas/absorvidas (4) — 1712, 1730, 1735, 1872. Esta última pousou segundo `app/docs/RELATO.md:6322`; choice presente em `app/ponto/models.py:24`.
- Espera corte, ordem, censo obrigatório ou dependência (24) — 1525, 1537, 1541, 1704, 1728, 1729, 1733, 1805, 1808, 1831, 1846, 1848, 1850, 1853, 1868, 1930, 1931, 1932, 1933, 1934, 1936, 1937, 1941, 1969.
- Sem confirmação suficiente de classe, código ou nexo (7) — 1597, 1710, 1722, 1818, 1845, 1877, 1911.
- Evolução/cadastro/zero sem obra (3) — 1527, 1838, 1844. A classe de truncamento de 1838 teve zero de alcance (`app/docs/BACKLOG.md:1837`).

Total de 65, incluindo quatro candidatas.

## 19/12 17:24 · sessao 72d6ddbc0a3f · - · - · origem=Ronald (tmux)

**Candidatos confirmados**

- **829 — RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER.** As recusas de sobreposição ainda omitem fatos e ações necessárias ao DP. A mensagem de criação pede que o próprio DP procure o DP, e a edição informa apenas número, tipo e início. `app/ponto/services/ausencia.py:571-575`, `:608-614`, `:793-800`. Caso nominal de uma pessoa, col298. Total [nao verificado]. As duas dependências pousaram (`BACKLOG.md:2510`, `:2688`). Cabe aviso na origem usando o juiz existente (`app/ponto/turnos.py:2941`). Lei respondida em `CORTES.md:544`. Cura em `ponto/services/ausencia.py`, `ponto/views.py` e respectivos templates.
- **746 — HJ-091-REJEITADA-SOBREVIVE-A-JANELA.** A troca de datas apaga ausências rejeitadas fora da janela e uma troca posterior pode recriá-las aprovadas (`app/ferias/services.py:733-746`, `app/ponto/services/ausencia.py:1681-1687`, `:1610-1620`). Há 18 candidatos e zero sequências provadas (`BACKLOG.md:746`). Cabe aviso ao DP decidido em 13/12. Preservar a rejeição exige resposta de lei. Cura em `ferias/services.py`, `ferias/views.py` e `ponto/services/ausencia.py`.

**Contagem exclusiva, 107 linhas**

- Instrumento, selo, pista, cron, medida ou registro — 63.
- Baixa, absorção ou decisão de lista sem obra — 23.
- Espera de lei, corte ou `!` — 7.
- Dependência de obra ou investigação existente — 7.
- Resíduo estrutural sem defeito de produto demonstrado — 5.
- Candidatos confirmados — 2.

Os mecanismos dos demais itens foram classificados pelos respectivos registros do `BACKLOG.md:742-949`. Não conferi individualmente toda a implementação dos descartados.

## 19/12 17:24 · sessao 44e302b929ed · - · - · origem=Ronald (tmux)

**Candidatos confirmados**

- **3460 LASTRO-GUARDA-NO-CADASTRO.** A origem permite ativar tipo sem faixa. A validação já existe para lançar ausências, mas falta no cadastro e na prévia do chat. `app/ponto/services/ausencia.py:75,1987`, `app/ponto/views_tipos_ausencia.py:79`, `app/ponto/services/checar_ausencia.py:23`. Cabe guarda simples pela regra registrada em `app/docs/BACKLOG.md:2269`. Impacto específico [nao verificado].
- **3351 DP-LOTE-ACHADOS-FILA.** A regularização de retorno pode recolocar uma justificativa decidida sem saída no estado pendente. `app/ponto/services/regularizacao.py:87-104`. A classe já foi curada na porta de justificativa do app, `app/ponto/services/justificativa.py:126-138`. Cabe guarda sob trava. Impacto [nao verificado].
- **2827 F-346-FILA-OPUS.** Confirmar férias antigas deixa confirmação válida após remarcação, e a tela esconde o reenvio. A remarcação também carece de trilha própria. `app/ferias/services.py:729-749`, `app/templates/ferias/_secao_colab.html:118-135`, `app/ferias/views.py:741-758`. Cabe aviso e trilha pela L-007. Invalidar confirmação exige decisão específica, pois a preservação é testada em `app/ferias/test_remarcar_limpa_janela_f346.py:107-120`.
- **3374 AVISO-12X36-CLAUSULA-LIGADA.** Aviso cadastral possível independentemente de mudança no motor. Zero pessoas nas datas medidas em `app/docs/BACKLOG.md:3374`. Cabe somente o aviso de que falta resposta de lei, `app/core/views_config.py:282-346`, `app/ponto/motor_calculo_v2.py:1643-1664`.

**Descartes recomendados**

- Medida pendente ou lista ao DP — 2834, 2864, 2944, 3353–3355, 3461–3463 (`app/docs/BACKLOG.md` nas respectivas linhas).
- Dependência, corte ou lei pendente — 2804, 2806, 2837, 2867, 3332, 3341 (`app/docs/BACKLOG.md` nas respectivas linhas).

## 19/12 17:23 · sessao 266f6a7a554e · - · - · origem=Ronald (tmux)

Candidatos confirmados, em ordem de prioridade:

- **2738 — ADMIN-FECHA-SEM-MOTIVO.** Encerramento de chamado permite resolução vazia, com trilha sem motivo. A regra L-007 exige motivo, já obrigatório no encerramento administrativo de disputas. Medidos 18 dias, segundo `app/docs/BACKLOG.md:2738`. Evidências `app/chamados/models.py:505-511`, `:327-333`, `:2410-2420`, `app/chamados/services/fecho_runtime.py:181-188`, `app/docs/LEIS.md:65`.
- **3485 — A4-PUSH-E-BOTAO-DA-ESPERA.** Push fixo comunica decisão do DP mesmo quando falta documento. O histórico do drawer oferece PDF e abre HTML. Medidas de 25 chamados em 90 dias, 12 pessoas, segundo `app/docs/BACKLOG.md:3485`. Cura anterior pousada em `app/docs/BACKLOG.md:2159`. Evidências `app/ponto/services/ausencia.py:986`, `app/templates/ponto/partials/painel_ausencia.html:258`, `app/ponto/views.py:2035`, `:3055`.
- **2731 — BO-ROTULO-FILA-DO-VERIF-C6.** PDF imprime código cru de status, enquanto a tela dispõe do catálogo de rótulos. Filtro pode aceitar estado que não aparece no seletor. Medida específica [nao verificado]. Evidências `app/relatorios/pdf_chamados.py:116-123`, `app/chamados/services/verbos.py:170-176`, `app/chamados/templatetags/chamados_tags.py:89-94`, `app/relatorios/views.py:800`. Obra-mãe no ar conforme `app/docs/BACKLOG.md:2730`.
- **3486 — A4-HISTORICO-FILA-DO-OPUS.** Mensagem ao reverter rejeição afirma existência de anexo inclusive para tipos que dispensam documento. Medida específica [nao verificado]. Evidências `app/ponto/views.py:2739-2742`, `app/ponto/services/ausencia.py:1086-1103`.

Todos admitem correção localizada. Demais decisões e evidências já encaminhadas ao agente principal.

## 19/12 17:23 · sessao 35b683c9acb7 · - · - · origem=Ronald (tmux)

**2736 — BO-0611-05-TEM-GPS-LEITORES** é o candidato mais forte deste recorte. O juiz considera zero como ausência de GPS, mas a contagem de vínculo e a reavaliação de ocorrências ainda consideram coordenadas não nulas, inclusive zero. A obra anterior pousou e a regra está decidida. Impacto humano [nao verificado]. `app/docs/BACKLOG.md:2613`, `app/docs/BACKLOG.md:2736`, `app/ponto/services/geofence.py:51`, `:145`, `:436`, `app/docs/CORTES.md:572`.

**2734 — TRIAGEM-OFFLINE-FILA** contém defeito de transporte isolável. O sincronizador salva a precisão do GPS no IndexedDB, porém omite o campo ao enviar a batida. A API aceita esse campo e o juiz classifica posição exterior sem precisão como incerta. Cabe correção simples no sincronizador. Impacto humano [nao verificado]. `app/static/pwa.js:117`, `:143`, `app/api/views.py:429`, `app/ponto/services/geofence.py:117`.

**2897 — RETRATO-HE-DIZ-A-IDADE** está parcialmente resolvida. A tela informa os horários de lavra, mas ainda carece do aviso de alteração posterior. Há precedente de aviso de frescor no retrato da folha. Impacto humano [nao verificado]. `app/templates/ponto/gestao_he.html:53`, `app/ponto/views.py:973`, `app/templates/folha/_retrato_barra.html:23`, `app/docs/BACKLOG.md:2897`.

## 19/12 17:18 · sessao a686c9b71d7b · VINCULO-DE-HOJE-FORA-DO-CENSO · leitura · origem=Code

RESUMO: achado | proximo: medir a retirada do piso nas competencias 11 e 12 | onde: app/ponto/services/espelho.py:1300

## 1. Censo dos chamadores

O piso é `max(DATA_INICIO_OPERACAO, início do vínculo ativo mais recente)`, limitado ao `hoje` recebido. A escolha do vínculo ativo independe desse `hoje`. (`app/ponto/services/espelho.py:42-51`)

Chamando de P o piso, I o início da apuração e F seu fim:

- Caminho comum: `[min(P,I), hoje]`.
- Caminho `periodo_exato=True`: `[I, min(F, hoje-1)]`.
- No caminho comum, **o piso somente altera o começo quando P < I**. Ele acrescenta passado à janela solicitada. (`app/ponto/services/espelho.py:1295-1302`)

| Chamador | Janela efetivamente solicitada | Piso interfere? |
|---|---|---|
| Tela administrativa | Competência navegada até hoje | Sim, se P < I. `app/ponto/views.py:158-164` |
| App `/api/espelho/v2/` | Competência corrente ou navegada até hoje | Sim, se P < I. `app/api/views.py:1295-1304` |
| App, justificativas GET | Espelhos mensais necessários aos últimos 30 dias | Sim, se P < I em cada chamada. `app/api/views.py:1946-1965` |
| Ficha/copiloto | Competência corrente até hoje | Sim, se P < I. `app/colaboradores/services/ficha.py:117-119,198-211` |
| Extrato parcial | Mês civil até `min(último dia, hoje)` | Sim, se P < I. `app/relatorios/views.py:532-569` |
| Cartão de ponto | Competência da empresa até ontem | **Não.** `app/relatorios/pdf_espelho.py:239-243,314-323` |
| PDF livre e rescisão | Período solicitado até ontem | **Não.** Inclusive `lavratura_parcial=True`. `app/relatorios/pdf_espelho.py:239-243` |
| `e6_oraculo` | Competência até hoje, ou referência informada | Sim, se P < I. `app/ponto/management/commands/e6_oraculo.py:296-316` |
| `e6_piso_autopsia` | Competência até F+1 | Sim, se P < I. `app/ponto/management/commands/e6_piso_autopsia.py:65-67` |
| `vinculo_do_dia_divergentes --topo-x-coluna` | Competência até F+1 | Sim, se P < I. `app/relatorios/management/commands/vinculo_do_dia_divergentes.py:67-75` |
| `pdf_x_espelho_divergentes` | Competência até F+1 | Sim no lado espelho. `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:92-108` |
| `diff_pdf_x_espelho` | Competência até ontem | Sim no lado espelho. `app/relatorios/management/commands/diff_pdf_x_espelho.py:74-76` |
| Lavrador de HE | Competência até F | Sim, se P < I. `app/ponto/services/he_pendente_lavrado.py:76-87` |
| Lavrador de Cadastro x Realidade | Competências corrente e anteriores até hoje | Sim, se P < I. `app/ponto/services/cxr_na_lista.py:34-40,78` |
| Juiz do dono, chamado por teto e pautas | Competência do dia julgado até hoje de referência | Sim, quando precisa consultar o motor. `app/ponto/management/commands/e6_oraculo.py:162-195` |
| Portão do TXT | Competência até hoje | Sim, se P < I. `app/folha/porta_export.py:399-400,540` |

Os crons efetivamente ligados a esses caminhos são HE, teto, CxR e medição do portão. Pautas discordantes e os comandos de confronto são atos sob ordem. (`app/config/crons.py:561-562,1143-1154,1577-1593,1696-1711,1923-1935`)

Quantidade de pessoas nas quais P < I nas competências 11 e 12 [nao verificado].

## 2. O que muda até o consumidor final

### Tela, cartão e app

| Leitor | Consequência de começar em I |
|---|---|
| Tela administrativa | Retira dias da faixa semanal e respectivos cards anteriores a I. A montagem percorre todos os dias recebidos e o template os desenha. `app/ponto/services/espelho.py:173-201`; `app/templates/ponto/espelho.html:149-185` |
| Cartão/PDF | O piso é inerte. O coletor já usa o período exato, e o desenho lê seus dias e resumo. `app/relatorios/pdf_espelho.py:239-259,440,572` |
| App | Mantém as datas do mês civil, pois completa os dias sem card. Podem mudar as batidas, palavras e horas dos dias sem lavratura que ficaram fora do espelho. `app/api/views.py:1427-1458,1488-1515,1543-1601` |
| Justificativas do app | Pode perder uma opção de turno sem saída quando sua data pertence à janela móvel, mas foi retirada do espelho mensal consultado. `app/api/views.py:1946-1965` |
| Extrato parcial | O único valor recebido do espelho é `turnos_abertos`. As horas vêm de DiaPago. A saída chega à tela e ao CSV. `app/relatorios/views.py:557-588,615-639` |
| Ficha/copiloto | Recebe trabalhadas, extras, turnos, abertos e fonte do resumo. O cabeçalho usa `com_horas=False`. `app/colaboradores/services/ficha.py:198-211,267-283`; `app/api/views_mensageria.py:1149-1150` |

**Onde a competência neutraliza o passado adicional.** A soma das rubricas e dos turnos, as inconsistências, as datas de furos e os minutos de relógio são recortados pela competência. (`app/ponto/services/espelho.py:473-480,371-387,694-695,949-951`)

Além disso, `folha_manda` recebe I e F independentemente do piso, lê o fechamento ou a lavratura da competência e aplica os valores disponíveis. (`app/ponto/services/espelho.py:1369-1372`; `app/relatorios/cartao_pela_celula.py:318-325,349-384`)

Há exceções no resumo bruto. `dias_abono` e `dias_acima_do_teto_da_janela` nascem do resultado da janela integral. Também é possível que a mudança dos insumos do motor altere um resultado dentro da competência. Portanto, a igualdade de todo o resumo ainda depende de medida. (`app/ponto/services/espelho.py:1313-1324`; efeito efetivo [nao verificado]).

### Comandos

| Comando | O que chega à saída |
|---|---|
| `e6_oraculo` | Comparação de minutos e dono da divergência, somente nos dias I..F. `app/ponto/management/commands/e6_oraculo.py:320-381,401-452` |
| `e6_piso_autopsia` | Soma, excesso sobre previsto e detalhe diário, limitados a I..F. `app/ponto/management/commands/e6_piso_autopsia.py:118-155` |
| `vinculo_do_dia_divergentes --topo-x-coluna` | Topo, soma da coluna recortada e gravado. `app/relatorios/management/commands/vinculo_do_dia_divergentes.py:67-75` |
| `pdf_x_espelho_divergentes` | Divergências apenas nos dias presentes no PDF. `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:78-108` |
| `diff_pdf_x_espelho` | Divergências de chaves comuns do resumo, inclusive tamanho das listas. `app/relatorios/management/commands/diff_pdf_x_espelho.py:89-113` |

Os dias anteriores a I ficam fora dos confrontos diários. Mudanças indiretas nos valores dos dias dentro da competência [nao verificado].

### HE lavrada e escritor monetário

O caminho é:

1. `dias_na_janela` recorta o espelho em I..F antes de devolver os dias. (`app/ponto/services/he_pendente_lavrado.py:76-87`)
2. A foto de HE soma pontas, minutos, decisões e dias trabalhados desses dias. (`app/ponto/services/he_pendente_lavrado.py:98-117`)
3. O lavrador pode revogar recusas do sistema e medir novamente. Grava a foto em `MetricaSnapshot`. (`app/ponto/services/he_pendente_lavrado.py:186-258`)
4. A foto chega à Gestão de HE, ao PDF de HE e à central. (`app/ponto/views.py:809-812,942-970`; `app/ponto/services/gestao_he.py:459-483`)

Se a retirada do passado alterar minutos **dentro da competência**, uma recusa do sistema poderá passar pelo juiz de revogação e provocar recálculo de `FechamentoMensal` e `DiaPago`. (`app/ponto/portas/he.py:536-550`; `app/ponto/services/fechamento.py:1417-1478,2238-2247`)

O escritor mensal tem sua própria janela e seu próprio laço de apuração. O piso chega indiretamente, pela decisão de HE que disparou a escrita. (`app/ponto/services/fechamento.py:648-676`; `app/ponto/portas/he.py:549-550`)

A ponta pequena também utiliza essa apuração, inclusive no consumidor dos eventos, e consulta a competência inteira do dia. (`app/ponto/services/ponta_pequena.py:65-118`)

Movimento de HE, revogação ou dinheiro nas competências 11 e 12 [nao verificado].

### Portão do TXT

Há dois efeitos distintos no código atual.

- **Recusa estrutural do TXT:** mede tela versus PDF, topo versus coluna, builder e rubricas. A soma da coluna e os minutos por rubrica são recortados pela competência. O resultado chega ao carimbo e a `conferir`, que é consultado pela view de exportação. (`app/folha/porta_export.py:540-591,713-780,795-870`; `app/folha/views.py:155-162`)
- **Retenção individual por HE:** a medição preserva as pendências como informação. A elegibilidade individual usa a foto lavrada e o estado vigente da decisão. Pode devolver `status='fora'`, motivo `he_sem_decisao`. (`app/folha/porta_export.py:765-780`; `app/folha/export.py:1109-1150`)

O próprio job do portão pode atualizar a foto HE antes de concluir o carimbo, quando a competência permite. Portanto, há caminho da medição para a retenção individual. (`app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:29-60,254-257`)

A mudança efetiva da recusa do TXT ou da retenção individual [nao verificado].

### Cadastro x Realidade, teto e pautas

- **CxR:** descarta publicações do motor fora da competência antes de formar a lista. Conserva a contagem `fora_da_competencia`. Esse diagnóstico pode diminuir mesmo que os itens lavrados sejam iguais. (`app/ponto/services/cxr_na_lista.py:78-137`)
- **C9/C12:** a foto lavrada chega aos leitores de cadastro e realidade, com dia, causa e dono. (`app/ponto/services/cxr_na_lista.py:142-185`; `app/escala/services/cadastro_realidade.py:431-466,1087-1111`)
- **Teto:** os pares candidatos vêm da autoridade de turnos. A lista do motor pode alterar o dono do dia julgado. (`app/ponto/services/teto_na_lista.py:67-87,110-117`)
- **Pautas:** os candidatos vêm das células discordantes da competência. O dono pode mudar de ESTRUTURA para CADASTRO. Isso altera o alvo de abertura e fechamento de pauta. (`app/ponto/management/commands/e6_oraculo.py:104-110,182-195`; `app/ponto/management/commands/pautas_discordantes.py:86-134`; `app/ponto/services/pautas_dos_discordantes.py:147-220`)

Existe ainda um caminho indireto da lista CxR lavrada para a classificação das sobras da grade e para a ata gravada pelo cartório. (`app/escala/utils.py:1034-1058`; `app/escala/orfa_classe.py:105-108`; `app/ponto/services/cartorio.py:1614-1618,2192-2224`)

Movimento efetivo de dono, pauta e ata [nao verificado].

## 3. Quem precisa do passado anterior à apuração?

| Leitor | Necessidade |
|---|---|
| Tela administrativa | Histórico visual, faixa semanal e cards. `app/ponto/services/espelho.py:173-201` |
| App | Dias do mês civil anteriores à competência corrente, quando já passou o corte da empresa. `app/ponto/janelas.py:36-45`; `app/api/views.py:1299-1304,1543-1601` |
| Justificativas | Dias da janela móvel de 30 dias em que há turno aberto. `app/api/views.py:1946-1965` |
| Gaveta | As duas competências que sua pergunta representa. Usa diretamente o piso e pode perder o vínculo anterior. `app/colaboradores/services/drawer.py:103-135` |

O motor precisa também da **borda da jornada**. Essa necessidade já tem porta própria, que busca um dia antes e um dia depois, incluindo a geometria das células. (`app/ponto/janelas.py:9-19`; `app/ponto/services/espelho.py:1080-1089,1107-1109,1222-1229`)

Uma dependência adicional do motor em meses anteriores a essa borda [nao verificado].

## 4. A regra escrita e as três alternativas

- **L-037:** o período pedido manda, qualquer que seja o vínculo. A lei cita expressamente o `min(piso, apur_ini)`. (`app/docs/LEIS.md:87`)
- **L-038:** o PDF lê a mesma autoridade do espelho. (`app/docs/LEIS.md:88`)
- **PISO-NAO-SOBE-POR-BATIDA:** o corte ainda declara DIO e início da escala vigente como piso e impede a primeira batida de elevá-lo. (`app/docs/CORTES.md:406`)
- **JUIZ-VINCULO-DO-DIA-NASCE:** a pergunta sobre vínculo deve ser respondida para o dia. (`app/docs/CORTES.md:490`)
- **RESUMO-UMA-FONTE:** os totais da competência têm autoridade única. (`app/docs/CORTES.md:394`)

| Alternativa | Consequência |
|---|---|
| Manter | Preserva o histórico adicional atual. Seu começo continua dependendo da data de início do vínculo ativo, podendo deslocar-se após uma troca. `app/ponto/services/espelho.py:43-51,1300` |
| Perguntar ao dono dos dias | Permite reconhecer os vínculos históricos e suas geradoras. Exige definir previamente o horizonte da pergunta e o tratamento de dias sem vínculo. A autoridade em lote já existe. `app/escala/alimentacao.py:240-298,346-370` |
| Usar somente a janela pedida | Garante sua cobertura, elimina a expansão pelo piso e aproxima os leitores de competência do caminho exato já usado pelo cartão. Retira histórico hoje consumido pela tela e potencialmente pelo app. `app/docs/LEIS.md:87`; `app/ponto/services/espelho.py:1295-1302,173-201`; `app/api/views.py:1543-1601` |

**O piso precisa continuar existindo?** Para garantir a cobertura da competência, a necessidade já desapareceu com L-037. Para decidir o histórico visual, permanece uma escolha de produto documentada no corte O25 e materializada nos leitores. A eliminação integral do helper exige resolver também a gaveta. (`app/docs/LEIS.md:87`; `app/docs/CORTES.md:406`; `app/colaboradores/services/drawer.py:110-124`)

Meu parecer é medir primeiro a troca exclusivamente do começo para I, preservando o fim de cada chamador. A escolha posterior do horizonte visual poderá reutilizar o juiz do vínculo do dia. (`app/ponto/services/espelho.py:1295-1302`; `app/escala/alimentacao.py:346-370`)

## 5. Sonda de leitura

```python
# Executar em processo Django já inicializado, no tenant da cópia de ensaio,
# com filesystem somente leitura e Python -B.
# A sonda compara o começo atual com apur_ini, mantendo o teto de cada leitor.
# Nenhum --apply, CSV, PDF auditável, lavrar, relavrar ou exportar.
# Execução e compatibilidade operacional: [nao verificado].

import sys
import logging
from collections import defaultdict
from contextlib import nullcontext
from datetime import date, datetime, time, timedelta
from decimal import Decimal
from io import StringIO
from types import SimpleNamespace
from unittest.mock import patch

sys.dont_write_bytecode = True
logging.disable(logging.CRITICAL)

from django.db import connection, transaction
from django.db.models import Model
from django.utils import timezone
from django.test import RequestFactory
from django.core.management import call_command
from rest_framework.test import APIRequestFactory, force_authenticate

from colaboradores.models import Colaborador, Empresa
from colaboradores.services import ficha, drawer
from ponto.services import espelho as E
from ponto.services import he_pendente_lavrado as HE
from ponto.services import cxr_na_lista, teto_na_lista, ponta_pequena
from ponto.services import pautas_dos_discordantes as pautas
from ponto.services.fechamento import recalcular_fechamento_mes
from ponto.janelas import janela_fechamento, janela_atual, janela_anterior
from ponto.models import projetar_revogacoes_he
from ponto.portas import he as porta_he
from folha import porta_export, export
from relatorios.pdf_espelho import _coletar_dados_espelho_mes
from relatorios import views as rv
from ponto import views as pv
from api.views import api_espelho_v2, api_justificativas

from ponto.management.commands import e6_oraculo, e6_piso_autopsia
from ponto.management.commands.pautas_discordantes import Command as Pautas
from relatorios.management.commands import (
    diff_pdf_x_espelho, pdf_x_espelho_divergentes,
    vinculo_do_dia_divergentes,
)

ANO = 2026
MESES = (11, 12)
AGORA = timezone.localtime(timezone.now())
HOJE = AGORA.date()
UM = timedelta(days=1)
GESTOR = SimpleNamespace(
    is_authenticated=True, is_superuser=True, is_staff=True,
)
stats = defaultdict(lambda: {
    'escopos_ok': 0, 'erros': 0, 'pessoas': set(),
    'pessoa_dias': set(), 'agregados': 0, 'tem_dias': False,
})


def canon(x):
    if isinstance(x, Model):
        return (x._meta.label, x.pk, getattr(x, 'orfa', None))
    if isinstance(x, (date, datetime, time, Decimal)):
        return str(x)
    if isinstance(x, dict):
        return sorted((str(k), canon(v)) for k, v in x.items())
    if isinstance(x, (list, tuple)):
        return [canon(v) for v in x]
    if isinstance(x, (set, frozenset)):
        return sorted((canon(v) for v in x), key=repr)
    if x is None or isinstance(x, (str, int, float, bool)):
        return x
    raise TypeError(type(x).__name__)


# Linhas comparáveis: (colab, data ou None, campo, valor).
# None na data significa resumo ou decisão sem localização diária.
def mapa(linhas):
    out = defaultdict(list)
    for cid, dia, campo, valor in linhas:
        chave = (cid, str(dia)[:10] if dia else None, campo)
        out[chave].append(repr(canon(valor)))
    return {k: sorted(v) for k, v in out.items()}


def par(leitor, mes, escopo, ler, piso_novo=date.max):
    s = stats[leitor, mes]
    try:
        with transaction.atomic():
            a = mapa(ler())
        # espelho.py:1300: min(date.max, apur_ini) == apur_ini.
        with transaction.atomic(), patch.object(
            E, 'piso_visual', return_value=piso_novo,
        ):
            b = mapa(ler())
    except Exception as exc:
        s['erros'] += 1
        print(leitor, mes, escopo, type(exc).__name__, '[nao verificado]')
        return

    s['escopos_ok'] += 1
    chaves = a.keys() | b.keys()
    s['tem_dias'] |= any(d is not None for _, d, _ in chaves)
    dif = {k for k in chaves if a.get(k) != b.get(k)}

    s['pessoas'].update(c for c, _, _ in dif if c is not None)
    s['pessoa_dias'].update(
        (c, d) for c, d, _ in dif if c is not None and d is not None
    )
    s['agregados'] += sum(c is None for c, _, _ in dif)


CAMPOS_DIA = (
    'status', 'status_rotulo', 'tem_card', 'batidas', 'retratadas',
    'veredito_dia', 'palavra_dia', 'cor_dia', 'minutos_realizados',
    'realizado_aberto', 'n_turnos_abertos', 'entradas_turno_aberto',
    'realizado_grade', 'pago_h', 'rubricas', 'falta_frase',
    'he_fora_da_janela', 'he_estado', 'ausencia', 'isencao',
    'folga', 'feriado', 'inconsistente',
)


def dias(c, linhas):
    return [
        (c.pk, d['data'], 'dia', {k: d.get(k) for k in CAMPOS_DIA})
        for d in linhas
    ]


def tela(c, mes):
    # ponto/views.py:158-222: captura o contexto realmente publicado.
    req = RequestFactory().get('/ponto/espelho/', {
        'mes': mes, 'ano': ANO, 'colab': c.pk,
    })
    req.user = GESTOR
    with patch.object(pv, 'render', lambda req, tpl, ctx: ctx):
        r = pv.espelho_ponto(req)
    linhas = dias(c, r['dias'])
    linhas.append((c.pk, None, 'resumo', r['resumo_mes']))
    linhas.append((c.pk, None, 'inicio',
                   min((d['data'] for d in r['dias']), default=None)))
    return linhas


def pdf(c, mes):
    # relatorios/pdf_espelho.py:239-243,314-323.
    r = _coletar_dados_espelho_mes(c, mes, ANO, agora=AGORA)
    return dias(c, r['dias']) + [(c.pk, None, 'resumo', r['resumo'])]


def app(c, mes, justificativas=False):
    # api/tests/test_espelho_app_fonte_e_geometria.py:72-75.
    view = api_justificativas if justificativas else api_espelho_v2
    req = APIRequestFactory().get('/api/', {'mes': mes, 'ano': ANO})
    force_authenticate(req, user=c.usuario)
    resposta = view(req)
    assert resposta.status_code == 200
    r = resposta.data
    if justificativas:
        return [
            (c.pk, d['data'], 'turno_aberto', d)
            for d in r['turnos_abertos']
            if janela_atual(date.fromisoformat(d['data']), c.empresa)[1].month == mes
        ]
    return [(c.pk, d['data'], 'dia', d) for d in r['dias']] + [
        (c.pk, None, 'resumo', r['resumo'])
    ]


def extrato(mes):
    # relatorios/views.py:505-639.
    req = RequestFactory().get('/relatorios/extrato/', {
        'mes': mes, 'ano': ANO,
    })
    req.user = GESTOR
    with patch.object(rv, 'render', lambda req, tpl, ctx: ctx):
        r = rv.extrato_parcial(req)
    return [
        (l['colaborador'].pk, None, 'turnos_abertos', l['turnos_abertos'])
        for l in r['linhas']
    ]


def ler_ficha(c, mes):
    # ficha.py:117-119,198-211.
    # Competência histórica: referência hipotética em seu último dia.
    _, fim = janela_fechamento(mes, ANO, c.empresa)
    r = ficha.ficha_do_colab(
        c, hoje=min(fim, HOJE), com_proposta=False, com_pendencias=False,
    )
    return [(c.pk, No

[truncado em 20000 de 35969 caracteres]

## 19/12 17:17 · sessao be8ec91e0077 · REABRIR-QUESTIONARIO-DESTRUTIVO · leitura · origem=Code

RESUMO: achado | proximo: decidir recobrar ou reabrir sob a trava da disputa, com RED do POST misto | onde: app/chamados/views.py:1468

## 1. ENTRADA-DE-OBRA

| Pergunta | Resposta |
|---|---|
| O sistema já faz certo? | Parcialmente. Preserva a resposta anterior no histórico, mas retira a resposta vigente se existir qualquer resposta corrigível, mesmo havendo pendências vivas. `app/chamados/views.py:1476–1495`, `app/chamados/services/disputa_emissao.py:1871–1892` |
| Quantas pessoas afeta? | A triagem de 17/12 registra **198 pessoas**. A contagem atual e o número de pessoas que efetivamente sofreram o problema estão [nao verificado]. `app/docs/BACKLOG.md:3331` |
| Cabe na origem com validação ou aviso simples? | Sim. Os dois serviços necessários existem. O aviso também existe, mas o POST continua dando prioridade à reabertura. A decisão deve ocorrer sob a trava. `app/chamados/services/acoes_disputa.py:105–117`, `app/templates/chamados/partials/modal_fio.html:375–415`, `app/chamados/views.py:1468–1495` |
| A classe já foi curada ou está em outra obra? | A preservação do histórico foi entregue por REABRIR-NAO-DESTROI. O206 entregou o botão Cobrar resposta. A prioridade da cobrança na disputa mista permanece como complemento da porta da família chamado, com aval de 20/10. `app/docs/BACKLOG.md:1256`, `:1661`, `:3331` |

### O que acontece hoje, concretamente

Numa disputa aberta com uma pergunta respondida corrigível e uma pergunta pendente viva, o gestor confirma a retirada de uma resposta, o POST arquiva essa resposta e limpa seu estado vigente. A pergunta que já estava pendente continua pendente. O colaborador recebe a solicitação de corrigir o questionário. `app/chamados/views.py:1473–1477`, `:1496–1519`, `app/chamados/services/disputa_emissao.py:1834–1892`

**O RED da obra é inverter essa prioridade.** Havendo pendência viva, cobrar preservando a resposta vigente, seu instante, sua validação e sua trilha. Essa é a regra expressa no aval de 20/10. `app/docs/BACKLOG.md:3331`

### Sonda pela função real — descrição, sem execução

1. Percorrer as disputas abertas, considerando a eleição real do cartão por `disputas_do_chamado_em_lote`. Deduplicar por disputa e colaborador. `app/chamados/services/fio.py:121–182`
2. Obter as corrigíveis mediante `perguntas_corrigiveis(d)`. Obter as pendências vivas mediante o mesmo pré-filtro `q_nao_respondida()` e `pergunta_viva()` usados pelo POST atual. `app/chamados/juizes.py:1962–1968`, `app/chamados/views.py:1480–1485`
3. Contar disputas mistas, colaboradores distintos e respostas corrigíveis expostas à retirada. Estratificar os donos desligados pelo juiz `esta_desligado`, porque a execução atual os exclui. `app/colaboradores/services/desligamento.py:27–51`, `app/chamados/services/disputa_emissao.py:1846–1854`
4. Conferir a diferença entre o pré-filtro SQL do POST e a leitura composta usada por `espera_o_texto_do_colaborador`, chamada pelo cartão. `app/chamados/services/fio.py:226–252`
5. Medir o histórico de `DecisaoPergunta` com ato `REABERTURA`, por dia de `ato_em`, contando perguntas, disputas e colaboradores. Distinguir fotos com resposta anterior das que testemunham somente retirada de carimbo ou validação. `app/chamados/models.py:4816–4873`, `app/chamados/services/disputa_emissao.py:1871–1888`

A linha histórica testemunha o que foi retirado. A intenção do clique, a coexistência de outra pendência naquele momento e a atribuição de todos os atos ao gestor permanecem [nao verificado]. O escritor também é chamado por outras portas. `app/chamados/views.py:1477`, `app/chamados/models.py:2811`, `app/chamados/services/validacao.py:1032`, `app/chamados/services/materializacao.py:1365`

### Conferência do x_1 de 17/12

| Afirmação de x_1 | Situação nesta cópia |
|---|---|
| Histórico preservado | Confirmada. A foto integra a sequência de `DecisaoPergunta` e aparece no modal. `app/chamados/services/disputa_emissao.py:1871–1892`, `app/templates/chamados/partials/modal_fio.html:208–218` |
| Disputa mista ainda perde respostas vigentes | Confirmada. O ramo `if n` antecede a consulta às pendências vivas. `app/chamados/views.py:1476–1485` |
| Existe Cobrar resposta | Confirmada. Tem limite diário por colaborador e registra o envio. `app/templates/chamados/partials/modal_fio.html:388–390`, `app/chamados/views_cobrar.py:24–57` |
| POST sem corrigíveis recobra | Confirmada, desde que haja pergunta sem resposta viva. `app/chamados/views.py:1479–1495` |
| Confirmação avisa sobre a retirada | Confirmada nos dois formulários. `app/templates/chamados/partials/_confirmacao_reabrir_disputa.html:1`, `app/templates/chamados/detalhe_local.html:324–335`, `app/templates/chamados/partials/modal_fio.html:405–414` |
| Decisão sob trava | A leitura das corrigíveis já ocorre sob trava. Falta aplicar a prioridade da pendência. `app/chamados/services/acoes_disputa.py:105–117` |
| Fila e lei existentes | Confirmadas. A linha atual registra também a triagem de 198 pessoas e a abertura depois do pouso da DESLIGADO. `app/docs/BACKLOG.md:3331` |

**Mudança relevante após DESLIGADO-PORTA-DO-CHAMADO.** O juiz e o escritor passaram a excluir a via `desligamento`, o escritor consulta o desligamento do dono sob trava, e a porta física do lote preserva a via terminal. A prioridade entre corrigíveis e pendências permanece igual. `app/chamados/juizes.py:1962–1968`, `app/chamados/services/disputa_emissao.py:1846–1854`, `app/chamados/models.py:4098–4107`, `app/chamados/views.py:1476–1485`

O pouso da fatia consta em `app/docs/BACKLOG.md:2366`. O diff histórico exato em relação à árvore de 17/12 está [nao verificado].

## 2. TRECHOS DAS PORTAS

### Mapa dos caminhos

| Porta | Trecho integral para recorte | Chegada |
|---|---|---|
| Detalhe do gestor | `app/templates/chamados/detalhe_local.html:320–337` | POST nativo |
| Modal do fio | `app/templates/chamados/partials/modal_fio.html:402–415` | POST HTMX na mesma rota |
| Rota comum | `app/chamados/urls.py:21` | `views.reabrir_disputa_supervisao` |
| Supervisão | `app/chamados/views.py:1415–1519` | Escritor ou recobrança |
| Correção pelo colaborador web | `app/templates/chamados/partials/_card_atendimento.html:201–211`, `app/chamados/urls.py:20`, `app/chamados/views.py:1354–1412` | `DisputaSupervisao.reabrir_por_colab` |
| Correção pelo colaborador API | `app/api/urls.py:94`, `app/api/views.py:2626–2664` | Mesma porta do modelo |
| Recusa explícita | `app/chamados/views.py:537–552`, `app/chamados/services/fio.py:898–915`, `app/ponto/services/veredito_celula.py:295–309` | `validacao.recusar_pergunta` |
| Lote de ausência rejeitada | `app/ponto/signals.py:300–301`, `app/chamados/services/materializacao.py:1307–1377` | Escritor de reabertura |
| Comando de cura do limbo | `app/chamados/management/commands/curar_perguntas_em_limbo.py:19–72` | Escritor mediante `--apply` |

Os cinco pontos de chamada de produção do escritor encontrados são `app/chamados/views.py:1477`, `app/chamados/models.py:2811`, `app/chamados/services/validacao.py:1032`, `app/chamados/services/materializacao.py:1365` e `app/chamados/management/commands/curar_perguntas_em_limbo.py:71`. O reexport está em `app/chamados/models.py:5595`.

### Tela e fio

Os dois formulários enviam `disputa_anunciada` e `corrigiveis_anunciadas`. O detalhe usa POST nativo e o modal usa `hx-post`. Ambos consultam `perguntas_corrigiveis` pela tag/filtro. `app/templates/chamados/detalhe_local.html:324–335`, `app/templates/chamados/partials/modal_fio.html:405–414`, `app/chamados/templatetags/chamados_tags.py:251–269`

A confirmação compartilhada, completa, em `app/templates/chamados/partials/_confirmacao_reabrir_disputa.html:1`.

```django
{% if n %}data-confirmar="Isto devolve as perguntas ao colaborador: as {{ n }} resposta(s) de agora saem da pergunta e ficam guardadas em Respostas anteriores." data-confirmar-verbo="Reabrir (guarda as respostas)"{% endif %}
```

### POST comum do gestor

Função completa em `app/chamados/views.py:1415–1519`. Imports de módulo relevantes em `:12–13`, `:22`. O trecho decisório completo está em `:1464–1495`, reproduzido abaixo.

```python
    from django.db import transaction
    from chamados.models import reabrir_para_correcao as _reabrir2
    from chamados.services.acoes_disputa import corrigiveis_sob_a_trava

    with transaction.atomic():
        qs, recusa = corrigiveis_sob_a_trava(chamado, d, disputa_anunciada=disputa_anunciada)
        if recusa:
            return _responder(*recusa)
        n = qs.count()
        if str(n) != corrigiveis_anunciadas:
            return _responder('aviso', 'A quantidade de respostas corrigiveis mudou desde que a tela foi exibida. '
                              'Recarregue a pagina.')
        if n:
            quantas = _reabrir2(qs)
        else:
            # REABRIR-PENDENTE-PELO-JUIZ: so recobra pergunta sem resposta E viva.
            from chamados.models import pergunta_viva as _viva_pend
            from chamados.juizes import q_nao_respondida
            sem_resp = list(PerguntaDisputa.objects.filter(q_nao_respondida(), disputa=d).prefetch_related('decisoes'))
            total_pend = sum(1 for p in sem_resp if _viva_pend(p))
            if total_pend:
                from chamados.services.disputa_emissao import recobrar_questionario
                recobrar_questionario(chamado, d, request.user, request=request)
                return _responder('sucesso',
                                  'Cobrado de novo: %d pergunta(s) em aberto, aviso '
                                  'reenviado ao colaborador e prazo renovado. Se a '
                                  'resposta dele e que esta errada, use Rejeitar ou '
                                  'Corrigir.' % total_pend)
            if sem_resp:
                return _responder('aviso', '%d pergunta(s) sem resposta, nenhuma viva na fila: '
                                  'nada a cobrar do colaborador.' % len(sem_resp))
            return _responder('aviso', 'Nenhuma pergunta cadastrada nesta disputa.')
```

Na saída de reabertura, a view anexa ocorrência, tenta enviar push, registra `reabrir_disputa` e informa a quantidade reaberta. `app/chamados/views.py:1496–1519`

### Trava e releitura

Corpo completo de `app/chamados/services/acoes_disputa.py:105–117`, com imports.

```python
def corrigiveis_sob_a_trava(ch, d, *, disputa_anunciada):
    """F5 v5 achado 1 (CONTRATO-V2 (1)): o que AUTORIZA a supervisao a reabrir o questionario -- a disputa ABERTA do
    chamado (`fio._disputa_do_chamado`, a mesma que a porta resolveu) e as perguntas que o juiz da por corrigiveis --
    relido sob a trava do dono, na ordem C->D->Ch. Retorna (queryset, recusa). Chamar dentro de `atomic`."""
    from chamados.models import PerguntaDisputa, perguntas_corrigiveis as _corrig
    from chamados.services.fio import _disputa_do_chamado
    PerguntaDisputa.trava_na_ordem(d.colaborador_id, disputas=[d.pk], chamados=[ch.pk, d.chamado_id])
    fresca = _disputa_do_chamado(ch)
    if fresca is not None and fresca.colaborador_id != ch.colaborador_id:
        return None, ('erro', 'Nenhuma disputa aberta neste chamado.')
    if fresca is None or fresca.pk != d.pk or str(fresca.pk) != disputa_anunciada:
        return None, ('aviso', 'A disputa aberta mudou desde que a tela foi exibida. Recarregue a pagina.')
    return _corrig(fresca), None
```

### Escritor da reabertura

Fonte integral em `app/chamados/services/disputa_emissao.py:1801–1892`. Abaixo, corpo executável completo, com os imports. Docstring e comentários extensos foram omitidos do recorte.

```python
def reabrir_para_correcao(qs, *, por=None, motivo='', ato='reabertura'):
    campos = dict(respondida_em=None, validada_em=None, validada_por=None, resposta_colab='')
    from django.db import transaction
    from django.utils import timezone
    from chamados.models import DecisaoPergunta, PerguntaDisputa
    from chamados.services.trava_do_colaborador import exigir_colaboradores_travados
    if ato not in DecisaoPergunta.ATOS_COM_FOTO:
        raise ValueError('reabrir_para_correcao: ato %r nao leva foto (%s)' % (ato, DecisaoPergunta.ATOS_COM_FOTO))
    qs = qs.exclude(via_resolucao=PerguntaDisputa.VIA_DESLIGAMENTO)
    with transaction.atomic():
        _donos = set(qs.values_list('disputa__colaborador_id', flat=True))
        PerguntaDisputa.trava_na_ordem(_donos)
        exigir_colaboradores_travados(_donos, 'reabrir_para_correcao')
        from colaboradores.services.desligamento import esta_desligado
        qs = qs.exclude(esta_desligado(filtro=True, relacao='disputa__colaborador'))
        _agora = timezone.now()
        _linhas = PerguntaDisputa.linhas_do_evento(qs)
        _vazias = [
            _pk for _pk, _txt, _resp, _val, _mat, _via in qs.values_list(
                'pk', 'resposta_colab', 'respondida_em', 'validada_em', 'materializada_em', 'via_resolucao')
            if _via not in PerguntaDisputa.VIAS_FORA_DO_FATO
            and not ((_txt or '').strip() or _resp is not None or _val is not None or _mat is not None)]
        _so_no_ato = {
            _q.pk: DecisaoPergunta.composta(_q).validada_em
            for _q in (PerguntaDisputa.objects.filter(pk__in=_vazias).prefetch_related('decisoes')
                       if _vazias else ())}
        DecisaoPergunta.registrar([
            dict(pergunta_id=_pk, ato=ato, ato_texto=_txt or '', respondida_original_em=_resp,
                 validada_original_em=_val if _val is not None else _so_no_ato.get(_pk),
                 validada_original_por_id=_vpor, ato_em=_agora,
                 ato_por=por, ato_motivo=(motivo or '')[:240])
            for _pk, _txt, _resp, _val, _vpor, _mat, _via in qs.values_list('pk', 'resposta_colab', 'respondida_em',
                                                                            'validada_em', 'validada_por_id',
                                                                            'materializada_em', 'via_resolucao')
            if _via not in PerguntaDisputa.VIAS_FORA_DO_FATO
            and ((_txt or '').strip() or _resp is not None or _val is not None or _mat is not None
                 or _so_no_ato.get(_pk) is not None)])
        n = PerguntaDisputa.descarimbar_em_lote(qs, **campos)
        PerguntaDisputa.acordar_celulas(_linhas)
        return n
```

A escrita física está em `app/chamados/models.py:4066–4107`, incluindo a guarda de integridade do par, a exigência de trava e a exclusão das vias preservadas. O trecho final é `:4098–4107`.

### Serviço que recobra

Fonte integral em `app/chamados/services/disputa_emissao.py:1987–2035`. Import de módulo em `:1`. Corpo executável completo, com os imports.

```python
from chamados.catalogo.motor import prazo_de_cobranca

def recobrar_questionario(chamado, disputa, autor, request=None):
    from django.utils import timezone as _tz
    from chamados.models import PerguntaDisputa
    from core.observ import engolir
    from chamados.juizes import q_nao_respondida
    pendentes = PerguntaDisputa.objects.filter(q_nao_respondida(), disputa=disputa).count()
    nome = getattr(autor, 'get_full_name', lambda: '')() or getattr(
        autor, 'username', 'sistema')
    if chamado is not None:
        chamado.definir_prazo_sla(prazo_de_cobranca(_tz.now()))
        with engolir('chamados', 'followup_trilha_recobranca', chamado_id=chamado.pk):
            from chamados.services import nota as _nota
            _nota.anexar_ocorrencia(chamado, '[Re-cobranca do questionario - %s]\n'
                          'Supervisao cobrou de novo as %d pergunta(s) que o '
                          'colaborador ainda nao respondeu. Push reenviado e ' [nao verificado]
                          'prazo renovado.' % (nome, pendentes), tipo='recobranca_questionario', autor_tipo='dp_rh', autor_user=autor if getattr(autor, 'pk', None) else None)
    enviou = False
    with engolir('chamados', 'push_recobranca', disputa_id=disputa.pk): [nao verificado]
        from chamados.fcm_utils import push_fcm_colaborador [nao verificado]
        push_fcm_colaborador( [nao verificado]
            disputa.colaborador, 'Voce tem pergunta em aberto',
            'A supervisao esta esperando sua resposta sobre o seu ponto.',
            tipo='disputa')
        enviou = True
    from core.auditoria import registrar_log
    registrar_log(request, 'recobrar_questionario', 'DisputaSupervisao',
                  disputa.pk,
                  'Re-cobranca por %s: %d pergunta(s) pendente(s), push ' [nao verificado]
                  'reenviado, prazo renovado' % (nome, pendentes))
    return {'pendentes': pendentes, 'push': enviou} [nao verificado]
```

Há uma divergência de universo dentro dessa porta. O POST conta pendências **vivas**, enquanto `recobrar_questionario` conta todas as perguntas selecionadas por `q_nao_respondida`. A quantidade na trilha pode divergir da quantidade apresentada ao gestor. `app/chamados/views.py:1482–1491`, `app/chamados/services/disputa_emissao.py:2010`, `:2017–2021`

### Demais chegadas ao escritor

- **Colaborador web e API.** A função compartilhada `DisputaSupervisao.reabrir_por_colab` limita as solicitações a duas, verifica disponibilidade da correção, trava o dono e relê a disputa. A chamada ao escritor passa autor e motivo. Recorte integral com imports em `app/chamados/models.py:2731–2823`, especialmente `:2769–2815`. A API traduz os estados em respostas HTTP em `app/api/views.py:2626–2664`.

- **Recusa explícita do gestor.** As cascas usam `acao_recusar_pergunta`; a regra mora em `recusar_pergunta`. O escritor recebe `ato=recusa`, preservando uma foto por ato. Recortes integrais em `app/chamados/services/acoes_disputa.py:77–102`, `app/chamados/services/validacao.py:934–1061`. Import e chamada em `app/chamados/services/validacao.py:964`, `:1032–1033`.

- **Lote de ausência rejeitada.** Revalida a rejeição e a ausência de outra cobertura sob trava. Devolve as perguntas que a ausência absorveu e reabre as disputas mediante a porta do sistema. Recorte integral com imports em `app/chamados/services/materializacao.py:1307–1377`, import `:1328`, chamada `:1365–1371`.

- **Comando de cura.** Confere o conjunto medido, apresenta diagnóstico e chama o escritor somente com `--apply`. Recorte integral com imports em `app/chamados/management/commands/curar_perguntas_em_limbo.py:19–72`, import `:45`, guarda `:49–54`, chamada `:71`.

- **Ressurreição e reabertura administrativa de disputa fechada.** São outras operações. A primeira alcança diretamente a porta de descarimbar em lote. A segunda pode abrir nova conversa/pergunta. `app/chamados/models.py:1655–1791`, `app/chamados/services/acoes_disputa.py:241–318`

## 3. ESCRITORES E LEITORES DO ESTADO

### Campos atingidos

| Estado | Efeito da reabertura |
|---|---|
| `resposta_colab` | Esvaziado |
| `respondida_em` | Anulado |
| `validada_em`, `validada_por` | Anulados |
| `materializada_em`, `materializada_por` | Anulados |
| `via_resolucao` | Esvaziada, respeitando vias preservadas |

`app/chamados/services/disputa_emissao.py:1834`, `app/chamados/models.py:4098–4107`

O estado apresentado da pergunta é propriedade derivada. A reabertura muda os insumos do cálculo. `app/chamados/models.py:3703–3722`

```python
    @property
    def estado(self):
        """Estado da pergunta. LEITURA de `pergunta_viva` (HX-ESTADO-LE-A-ORDEM, 26/08).

        Antes este corpo tinha lista propria de excecoes por via e discordava
        do juiz, do queryset e da celula sobre a MESMA pergunta. Agora a ordem
        de precedencia mora num lugar so; aqui e' so a traducao dela em rotulo.
        """
        from chamados.juizes import pergunta_respondida
        _lido = DecisaoPergunta.composta(self)
        if _lido.validada_em is not None:
            return self.RESOLVIDA if self.materializada_em is not None else self.VALIDADA
        if pergunta_viva(self):
            return self.RESPONDIDA if pergunta_respondida(_lido) else self.PENDENTE
        if self.materializada_em is not None:
            return se

[truncado em 20000 de 40847 caracteres]

## 19/12 17:13 · sessao c2c636a0f7a1 · - · - · origem=Ronald (tmux)

**Escritores fechados**

- Par texto/instante, sete sítios protegidos por selo AST. `app/chamados/tests/test_e3_porta_A_escritor_do_par.py:45-64,244-252`.
  - `PerguntaDisputa._nascer`, `carimbar`, `descarimbar_em_lote`, `save`. `app/chamados/models.py:3476,3802,4067,4331`.
  - `responder_pergunta_disputa_core`, `responder_automaticamente`, `carimbar_resposta_pela_trilha`. `app/chamados/services/disputa_emissao.py:1636,1896,1944`.
  - Delegam ao lote `reabrir_para_correcao`, `ressuscitar_perguntas`, `devolver_instante_sem_texto_l130`. `app/chamados/services/disputa_emissao.py:1801`; `app/chamados/models.py:1790`; `app/chamados/services/validacao.py:483`.
- Veredito da resposta (`validada_em`, `validada_por`) tem os escritores acima pertinentes e `_carimbar_validacao`, `devolver_validacao_recusada`, `devolver_paridade_bug_par_103`. `app/chamados/services/validacao.py:165,243,341`; selo `app/chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:32-43,617,629`.
- Carimbo de materialização tem dois escritores físicos na entidade PerguntaDisputa, `_escrever_carimbo` e `descarimbar_em_lote`. A via acrescenta `encerrar_por_fato_no_espelho` e `relavrar`. `app/chamados/models.py:3796,4067,4109`; `app/chamados/services/relavra_via.py:106`; selo `app/chamados/tests/test_o261e_f2_porta_carimbo.py:43-59,347-370`.
- Lavra do veredito do fato tem escritura independente por `lavrar` e backfill declarado. A reabertura não zera os campos `veredito_lavrado`, `julgado_em`, `janela_expira_em`. `app/chamados/veredito_lavrado.py:263-288`; `app/chamados/management/commands/backfill_veredito_lavrado.py:138-140`; `app/chamados/services/disputa_emissao.py:1834`; `app/chamados/models.py:4107`.
- Estado da pergunta é propriedade derivada, pela leitura composta, vitalidade e carimbo. `app/chamados/models.py:3703-3722`.
- Trilha imutável tem escritor `DecisaoPergunta.registrar`, leitura `leitura`, `_reduzir`, `composta`. Recusa e reabertura compensam tanto resposta quanto validação. `app/chamados/models.py:4816-4834,5006-5007,5024-5077,5150-5165,5296`.

**Leitores**

- Juízes centrais de vitalidade, resposta, faces SQL, corrigibilidade e fila de validação. `app/chamados/juizes.py:1595,1694,1701,1745,1777,1791,1962,1971`.
- Modelo, incluindo estado, validação, resposta atual e anteriores. `app/chamados/models.py:2102,3703,4232,4450,4458,4477`.
- Apresentação e telas. `app/chamados/services/apresentacao_resposta.py:18`; `app/chamados/templatetags/chamados_tags.py:180,252`; `app/templates/chamados/partials/modal_fio.html:207-236`; `app/templates/chamados/partials/_pergunta_card.html:25-46`; `app/templates/chamados/partials/_card_atendimento.html:97-197`.
- Fio, histórico, cobrança, tarefa e aplicativo. `app/chamados/services/fio.py:240,298,405,754,1023,1272,1560,1574,2651`; `app/chamados/services/historico.py:69,98`; `app/chamados/services/cobranca.py:221,242`; `app/chamados/services/tarefa_do_dia.py:387,450,539,680`; `app/chamados/services/pergunta_no_app.py:45,106,199`; `app/api/views.py:2442,2502,2532,2577`.
- Validação, materialização e reconciliação. `app/chamados/services/acoes_disputa.py:124,321`; `app/chamados/services/validacao.py:183,243,415,657,705,980,1144,1308`; `app/chamados/services/materializacao.py:140,186,266,298,948,1140,1474,2274,2376,2430`; `app/chamados/reconciliador.py:343,609,829,951,1372,1999`.
- Outras famílias. `app/colaboradores/services/ficha.py:173`; `app/colaboradores/services/desligamento.py:238,287`; `app/colaboradores/services/calendario.py:202,204,211,597,605`; `app/ponto/services/cartorio.py:1965`; `app/ponto/services/dia_do_colab.py:75`; `app/ponto/services/veredito_celula.py:275,278,286,376,377`; `app/folha/previa.py:152`.
- Catraca de leitores de instante cru declara esperado 0, com quatro exceções para outras perguntas, identificadas nominalmente. `app/chamados/tests/test_e3_catraca_respondedores.py:53-87,491-559`. Execução do selo e completude incluindo todos os aliases [nao verificado].

**Testes relevantes** [nao verificado]

| Teste | Comportamento fixado | [nao verificado]
|---|---|
| `test_MORDE_recobrar_nao_apaga_resposta_de_ninguem` | Disputa mista, serviço direto conserva resposta. Docstring afirma que botão misto escolhe reabertura por desenho. `app/chamados/tests/test_recobrar_questionario.py:123-142` |
| `test_RED_reabrir_renderizado_descreve_o_efeito_nos_dois_formularios` | Disputa mista anuncia retirada da resposta em detalhe/modal. Testa render, sem POST misto. `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:412-456` |
| `test_RED_a_resposta_reaberta_fica_como_fato`, `test_MORDE_a_pergunta_volta_a_pendente_como_antes`, `test_MORDE_pergunta_pendente_nao_fabrica_versao`, `test_MORDE_reabrir_duas_vezes_e_UMA_versao` | Foto histórica, limpeza da projeção e idempotência da foto. `app/chamados/tests/test_reabrir_nao_destroi.py:44,54,60,66` |
| `test_MORDE_a_mensagem_conta_so_a_viva`, `test_MORDE_so_a_morta_nao_cobra_ninguem` | Pendência viva distingue recobrança de recusa. `app/chamados/tests/test_reabrir_pendente_pelo_juiz.py:71,78` |
| `test_RED_post_recusa_corrigivel_a_mais_na_releitura_sob_a_trava`, `test_RED_post_recusa_queda_a_zero_sem_recobrar` | Anúncio obsoleto recusa inclusive quando a contagem cai a zero. `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:191,205` |
| `test_z6_reabrir_pergunta_materializada_bloqueada_BUG` | Pergunta validada e materializada conserva instante. `app/chamados/tests/test_chamados_views_s109.py:375` |
| `test_sem_lastro_e_corrigivel_pelo_colab`, `test_validada_nao_e_corrigivel` | Carimbo sem lastro pode reabrir, com validação fica protegido. `app/chamados/tests/test_leitores_ouvem_a_lei.py:42,46` |
| `test_RED_corrigiveis_nao_lista_instante_sem_texto` | Par ilegal não conta como resposta corrigível. `app/chamados/tests/test_f1nova_b2_leitores.py:123` |
| `test_RED_A_reabertura_posterior_a_validacao_limpa_coluna_e_composta` | Escritor direto compensa validação chegada enquanto esperava a trava e conserva foto. `app/chamados/tests/test_e4c_f5_a1_leitura_sob_trava.py:38-60` |

**Mudança após DESLIGADO**

- A via terminal vence mesmo resposta existente. `app/chamados/models.py:3133`.
- O juiz de corrigibilidade e o escritor excluem via desligamento. O escritor também exclui colaborador desligado sob trava. `app/chamados/juizes.py:1962-1968`; `app/chamados/services/disputa_emissao.py:1846-1854`.
- O lote preserva a via. `app/chamados/models.py:4098-4107`.
- A view continua priorizando o ramo corrigível. Se o escritor devolver zero após a exclusão por desligamento, a view ainda segue para nota, push, log e mensagem de sucesso com zero. `app/chamados/views.py:1476-1519`.

**Achados adicionais**

- O juiz de corrigibilidade aceita qualquer pergunta respondida sem carimbo de materialização, mesmo que o juiz de vitalidade responda falso, devido ao `or`. Isso merece consideração nos casos de competência exportada. `app/chamados/juizes.py:1694-1698,1962-1968`.
- Recobrança conta todas as não respondidas, enquanto a mensagem do POST conta somente as vivas, podendo divergir da trilha. `app/chamados/services/disputa_emissao.py:2010-2035`; `app/chamados/views.py:1480-1495`.

Resultados de execução dos testes e impacto real em produção [nao verificado]. [nao verificado]

## 19/12 17:13 · sessao 517cb1086c54 · - · - · origem=Ronald (tmux)

**Entrada de obra:** o defeito continua no POST misto. O código prioriza `n` corrigíveis e só consulta pendentes vivas no `else`. Hoje preserva histórico, mas retira respostas vigentes. `app/chamados/views.py:1468-1495`, `app/chamados/services/disputa_emissao.py:1834-1892`.

O BACKLOG atualizado registra **198 pessoas** na triagem de 17/12, determina abrir depois da DESLIGADO e guarda o aval literal de preservar respostas e cobrar somente a pendente, com trilha. Contagem atual, execução da sonda e intenção dos cliques [nao verificado]. `app/docs/BACKLOG.md:3331`.

### Lei candidata

- L-007 exige escritor único, tripwire e trilha. Não define prioridade da disputa mista. `app/docs/LEIS.md:65`.
- L-130 define resposta pelo par texto e instante e exige limpar ambos quando realmente se reabre. Não decide quando reabrir. `app/docs/LEIS.md:153`.
- REABRIR-NAO-DESTROI preserva o fato e limita cobrança a pendentes. `app/docs/BACKLOG.md:1256`.
- O206 já curou o aviso e ofereceu Cobrar resposta. `app/docs/BACKLOG.md:1661`. Sua porta envia push, controla uma cobrança por dia e registra o envio. `app/chamados/views_cobrar.py:24-57`.
- O aval específico de 20/10 responde a prioridade da disputa mista. `app/docs/BACKLOG.md:3331`, `app/docs/PROMPTS.md:1296`.
- CORTES documenta a prévia de cobrança e o smoke das ações. Não estabelece prioridade adicional. `app/docs/CORTES.md:463,543,550`.
- O corte que preservava pergunta respondida no desligamento foi expressamente superado. Hoje a via própria encerra a respondida sem veredito, com informação ao DP. `app/docs/CORTES.md:548`, `app/docs/BACKLOG.md:744-745,1241,2366`.
- Exportação não equivale à tranca. L-113 altera L-092 e restringe a proteção especial à `GUARDA_COMPETENCIA`. CORTES:533 determina somente Validar nas perguntas vivas de disputas fechadas. `app/docs/LEIS.md:127,160-161`, `app/docs/CORTES.md:533`.
- A regra escrita da disputa mista está respondida. Idempotência de dois cliques destinados à recobrança e tratamento do clique que abrange competências diferentes [nao verificado].

### Efeito da DESLIGADO

A reabertura exclui perguntas com via desligamento e também donos desligados sob trava. `app/chamados/services/disputa_emissao.py:1846-1854`. O juiz de corrigibilidade exclui a via. `app/chamados/juizes.py:1962-1968`.

O serviço de eleição da disputa e `corrigiveis_sob_a_trava` ainda podem selecionar disputa aberta residual sem consultar o dono desligado. A view anuncia sucesso mesmo se o escritor devolver zero. A hipótese de resíduo existente em produção [nao verificado]. `app/chamados/services/fio.py:161-182`, `app/chamados/services/acoes_disputa.py:105-117`, `app/chamados/views.py:1477,1496-1519`.

### Sonda proposta

Enumerar disputas eleitas abertas, contar corrigíveis pelo `perguntas_corrigiveis`, pendentes pelo `q_nao_respondida` mais `pergunta_viva`. Interseção positiva identifica mistura. Contar colaboradores distintos, disputas, dias e respostas vigentes atingidas. `app/chamados/juizes.py:936-977,1701-1704,1791-1794,1962-1968`.

No histórico, contar fotos `DecisaoPergunta.REABERTURA` com resposta original agrupadas pelo dia de `ato_em`, distinguindo `da_ressuscitacao`. Outros chamadores também criam fotos, logo a intenção do clique permanece [nao verificado]. `app/chamados/models.py:4834-4859,4866-4873`.

A função `recobrar_questionario` contabiliza todas não respondidas, apesar de a view exigir pelo menos uma viva. Precisa respeitar a mesma seleção para contar somente pendentes vivas. `app/chamados/services/disputa_emissao.py:2010-2035`, `app/chamados/views.py:1479-1494`.

### X_2

A cura restrita a `views.py`, `acoes_disputa.py`, templates e testes da reabertura não coincide nominalmente com os quatro caminhos do anexo x_2. `app/ponto/tests/test_resolver_f1a.py:436-445` dubla o escritor de reabertura para uma recusa explícita. Essa dependência reforça preservar a semântica do escritor genérico e colocar a decisão da cobrança na porta do questionário. `app/ponto/services/justificativa.py:72,215,262,316` usa a mesma trava. Conteúdo das alterações em voo [nao verificado].

### Demais itens de x_1

- Âncora mudou. A trava agora precede releitura do chamado, repetição do estado encerrado e guarda de duplicata, além de recusar desligado. Categoria ainda consta só antes da trava. `app/chamados/services/disputa_emissao.py:1486-1504`. O BACKLOG registra zero duplicatas e zero dias trocados em 17/12, obra não aberta. `app/docs/BACKLOG.md:3370`. A divergência de datas continua no código. `app/chamados/models.py:3443-3452,4434-4446`, `app/chamados/services/validacao.py:808-821`, `app/chamados/services/materializacao.py:623-643,1801-1821`, `app/ponto/registro_batida.py:192-201,221-229`.
- HJ-071 curada na cópia. `app/docs/BACKLOG.md:3452` registra 14 pessoas e 19 dias. `app/ponto/services/dia_decidido.py:434-440` formata o período, `app/ponto/services/espelho.py:314-337` fornece os dois atributos, `app/templates/ponto/espelho.html:207` e `app/relatorios/pdf_espelho.py:683-686` exibem. O app nativo permanece em item próprio. `app/docs/BACKLOG.md:3453`.

Nenhum arquivo foi alterado. Execução de sondas, testes e comprovação em produção [nao verificado]. [nao verificado]

## 19/12 17:12 · sessao 89b064502249 · - · - · origem=Ronald (tmux)

**Conclusão:** a disputa mista continua entrando primeiro na reabertura destrutiva das respostas vigentes, mesmo após DESLIGADO-PORTA-DO-CHAMADO. `app/chamados/views.py:1468–1495`

### Portas conferidas

| Porta | Encaminhamento |
|---|---|
| Detalhe e modal/fio | `app/templates/chamados/detalhe_local.html:320–337`; `app/templates/chamados/partials/modal_fio.html:402–415` → `app/chamados/urls.py:21` → `app/chamados/views.py:1415–1519` |
| HTML do colaborador | `app/templates/chamados/partials/_card_atendimento.html:201–211` → `app/chamados/urls.py:20` → `app/chamados/views.py:1354–1412` → `app/chamados/models.py:2731–2823` |
| API do colaborador | `app/api/urls.py:94` → `app/api/views.py:2626–2664` → mesma porta do modelo |
| Recusa explícita | `app/chamados/views.py:537–552`, `app/chamados/services/fio.py:898–911`, `app/ponto/services/veredito_celula.py:295–302` → `app/chamados/services/validacao.py:934–1061` |
| Lote de ausência rejeitada | `app/ponto/signals.py:300–301` → `app/chamados/services/materializacao.py:1307–1377` |
| Comando de cura | `app/chamados/management/commands/curar_perguntas_em_limbo.py:19–72` |

Os callsites executáveis de `reabrir_para_correcao` encontrados são `views.py:1477`, `models.py:2811`, `services/validacao.py:1032`, `services/materializacao.py:1365` e `management/commands/curar_perguntas_em_limbo.py:71`, todos sob `app/chamados/`. O reexport empregado pelo gestor está em `models.py:5595`.

### Escrita e decisão

- Escritor completo, incluindo imports internos: `app/chamados/services/disputa_emissao.py:1801–1892`.
- Recobrança completa: `app/chamados/services/disputa_emissao.py:1987–2035`, import global `:1`.
- Escritor físico em lote: `app/chamados/models.py:4066–4107`.
- Trava e releitura da disputa: `app/chamados/services/acoes_disputa.py:105–117`.
- Ordem real C→D→Ch→P: `app/chamados/models.py:3239–3342`.

O predicado de pendência já compartilhado pelo cartão é `aguarda_o_colaborador`, apoiado em `espera_o_texto_do_colaborador` e na leitura composta, combinado com o juiz de vitalidade. `app/chamados/services/fio.py:226–252`; `app/chamados/juizes.py:1707–1720`

A decisão da supervisão cabe nessa porta comum sob a trava, reusando os dois escritores conforme a intenção. A recobrança atualmente conta todas as perguntas sem resposta pelo pré-filtro SQL, embora o POST exija pelo menos uma viva. `app/chamados/views.py:1480–1495`; `app/chamados/services/disputa_emissao.py:2009–2010`

### Mudanças pós-DESLIGADO

- O juiz exclui `VIA_DESLIGAMENTO`. `app/chamados/juizes.py:1962–1968`
- O escritor exclui essa via e relê a situação de desligamento sob trava. `app/chamados/services/disputa_emissao.py:1846–1854`
- O lote preserva essa via. `app/chamados/models.py:4098–4107`
- A correção pelo próprio colaborador recusa dono desligado sob trava. `app/chamados/models.py:2797–2799`
- A recusa explícita protege pergunta encerrada no desligamento. `app/chamados/services/validacao.py:980–982`

Os 198 afetados são registrados na triagem do backlog. A contagem efetiva e a execução da sonda permanecem [nao verificado]. `app/docs/BACKLOG.md:3331`

## 19/12 17:12 · sessao 96c01ebe411e · - · - · origem=Ronald (tmux)

- HE: `dias_na_janela` chama o espelho com `hoje=fim` e recorta pela competência antes de contar pontas, minutos ou dias trabalhados. Os dias anteriores ao início da competência só podem influir indiretamente no motor e no pareamento. Impacto efetivo [nao verificado]. `app/ponto/services/he_pendente_lavrado.py:76–117`
- Lavra HE: snapshot, revisão de recusas e recálculo de FechamentoMensal/DiaPago podem mudar se os minutos dentro da competência mudarem. `app/ponto/services/he_pendente_lavrado.py:186–258,287–310`; `app/ponto/portas/he.py:536–550`; `app/ponto/services/fechamento.py:1417–1478,2238–2247`
- Portão: mede HE mesmo de pessoas retidas por HE, filtra HE, soma realizada e teto de rubricas pela competência. HE ficou informativa no carimbo estrutural; a retenção individual do TXT usa o retrato lavrado e decisões vigentes. `app/folha/porta_export.py:187–202,345–349,532–564,706–780`; `app/folha/export.py:1109–1150`
- Há escrita adicional do retrato HE pelo próprio job do portão antes de concluir o carimbo. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:29–60,254–257`
- CxR: filtra itens do motor por competência, mas mantém contador dos itens externos descartados. A lista lavrada alimenta C12, C5 e C11, e o juiz do dono. `app/ponto/services/cxr_na_lista.py:78–149,165–185`; `app/escala/services/cadastro_realidade.py:234–244,447–466,589–599`
- Teto C9 e pautas: universo vem de pares ou células, independentemente do piso; a lista CxR pode mudar dono ESTRUTURA/CADASTRO. Pautas podem abrir/fechar como consequência. `app/ponto/services/teto_na_lista.py:67–87,110–117`; `app/ponto/management/commands/e6_oraculo.py:104–110,162–195`; `app/ponto/services/pautas_dos_discordantes.py:76–98,147–220`
- A lavra CxR também alimenta o motivo das sobras da grade, que pode chegar à ata gravada no cartório. `app/escala/utils.py:1034–1058`; `app/escala/orfa_classe.py:105–108`; `app/ponto/services/cartorio.py:807–809,1614–1618,2192–2224`; `app/ponto/portas/celula.py:1835–1838`.
- Sonda pode usar `patch.object(espelho, 'piso_visual', return_value=date.max)`, conservando os tetos reais de cada leitor, `apurar_lote(..., aplicar=False)`, `medir`, `Command.apurar`, `sincronizar(..., apply=False)` e o fechamento em `somente_leitura=True, retornar_objeto=True`. Escrita monetária hipotética requer projetar as recusas que a própria porta revogaria em `dry_run=True`. `app/ponto/services/espelho.py:1295–1302`; `app/ponto/services/he_pendente_lavrado.py:186–203`; `app/ponto/models.py:1292–1298,1316–1319`; `app/ponto/services/fechamento.py:746,1383–1389`

Nenhum arquivo criado, alterado ou apagado. Impactos em produção [nao verificado]. Na leitura, duas janelas de 125 e 135 linhas foram solicitadas sem justificativa prévia e a saída agregada foi truncada.

## 19/12 17:12 · sessao aae28dbc0b15 · - · - · origem=Ronald (tmux)

**Chamadores diretos de `espelho_do_colab`, além dos escritores de HE/CXR e portão**

| Chamador | Janela e consumidor |
|---|---|
| Admin | Competência navegada, de `min(piso,I)` até hoje. A faixa semanal usa todo o intervalo recebido, sem recorte pela competência. Os cards aparecem quando há dados do dia. `app/ponto/views.py:158-164,203-222`, `app/ponto/services/espelho.py:173-201`, `app/templates/ponto/espelho.html:149-185` |
| App | Competência atual se mês civil atual, competência navegada nos outros casos. Resposta contém todos os dias do mês civil. Cortar passado pode retirar batidas, palavras e valores do motor nos dias sem lavratura, mas a resposta mantém os dias civis. `app/api/views.py:1295-1304,1427-1458,1488-1515,1543-1601,1619-1652` |
| Cartão/PDF | Sempre `periodo_exato=True`, de I até `min(F,hoje-1)`. Piso inerte inclusive na rescisão. `app/relatorios/pdf_espelho.py:239-243,258-259,293-323`, `app/ponto/services/espelho.py:1295-1300` |
| Extrato parcial | Mês civil, até `min(hoje,último dia)`. Só consome `resumo.turnos_abertos`; dinheiro vem de DiaPago. Publicação CSV e tela. `app/relatorios/views.py:532-541,557-569,578-588,615-622,636-639` |
| Ficha/copiloto | Competência atual, até hoje. Consome resumo de trabalhadas, extras, turnos, abertos e fonte. Cabeçalho usa `com_horas=False`. `app/colaboradores/services/ficha.py:117-119,198-211,267-283`, `app/api/views_mensageria.py:1149-1150` |

**Comandos e cron**

- `e6_oraculo` usa competência e hoje opcional. Compara exclusivamente I..F e calcula dono da divergência, podendo escrever CSV se solicitado. `app/ponto/management/commands/e6_oraculo.py:296-342,362-381,406-452`.
- `InsumosDoDono.cxr()` carrega espelho quando necessário e `dono(data)` consulta pertencimento da data ao conjunto CXR. `app/ponto/management/commands/e6_oraculo.py:149-172,182-195`.
- `e6_piso_autopsia` usa F+1, mas soma, cap e detalhe só I..F. `app/ponto/management/commands/e6_piso_autopsia.py:65-67,118-150`.
- `vinculo_do_dia_divergentes --topo-x-coluna` usa F+1 e compara topo, soma da coluna limitada a I..F e gravado. `app/relatorios/management/commands/vinculo_do_dia_divergentes.py:67-75`.
- `pdf_x_espelho_divergentes` usa F+1. Só confronta dias presentes no PDF. `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:56-73,92-108`.
- `diff_pdf_x_espelho` usa hoje real menos um dia, e compara resumo por chaves e tamanho das listas. `app/relatorios/management/commands/diff_pdf_x_espelho.py:50-51,74-76,89-113`.
- Esses comparadores são sob demanda. `app/config/crons.py:1023-1031,1143-1154,1163-1167,1204-1212,1225-1230`.
- Cron HE, CXR, teto e portão chegam pelos serviços escritores. `app/config/crons.py:561-562,1683-1711,1915-1935`. Pautas discordantes são sob demanda, dry por padrão. `app/config/crons.py:1577-1593`.

**Passado e recortes**

O admin efetivamente utiliza dias anteriores à apuração para a faixa e os cards. O app também pode precisar desse passado quando o dia corrente já ultrapassou o corte: a competência muda para a seguinte, mas o mês civil exibido continua inteiro. `app/ponto/services/espelho.py:173-201`, `app/templates/ponto/espelho.html:149-185`, `app/ponto/janelas.py:36-45`, `app/api/views.py:1299-1304,1543-1601`.

A autoridade já carrega a borda de um dia em cada extremidade para apurar batidas, feriados e geometria. A necessidade dessa borda já tem resposta própria. `app/ponto/janelas.py:9-19`, `app/ponto/services/espelho.py:1080-1089,1107-1109,1222-1229`.

Turnos, soma de períodos, inconsistências e abertos são recortados pela competência no montador. `app/ponto/services/espelho.py:473-480,634-637,694-695`. `folha_manda` lê a competência independentemente do piso e sobrescreve os valores disponíveis. `app/ponto/services/espelho.py:1369-1372`, `app/relatorios/cartao_pela_celula.py:189-201,318-325,349-384`. Há chaves do resumo que vêm do resultado integral, como `dias_abono` e `dias_acima_do_teto_da_janela`. `app/ponto/services/espelho.py:1313-1322`. Efeitos indiretos sobre períodos dentro da competência e quantidades reais [nao verificado].

**Sonda**

O teste existente comprova chamada da API por `APIRequestFactory` e `force_authenticate`, retornando `.data`. `app/api/tests/test_espelho_app_fonte_e_geometria.py:72-75`. Usar o coletor do PDF, pois a emissão auditável persiste registro. `app/relatorios/pdf_espelho.py:812-851`. Para simular apenas a retirada do piso, substituir temporariamente `piso_visual` por função que retorna `date.max`, forçando o `min` a escolher I sem alterar o teto. `app/ponto/services/espelho.py:1295-1300`. Execução da sonda [nao verificado].

## 19/12 17:11 · sessao 9b076cf0ff5e · - · - · origem=Ronald (tmux)

**Leitura confirmada — achado.** O período solicitado já prevalece sobre o piso no espelho. O vínculo ativo ainda determina quanto passado adicional entra na janela dos chamadores não exatos. A gaveta continua usando o piso como corte (app/ponto/services/espelho.py:1296-1302; app/colaboradores/services/drawer.py:110-124).

### 4. Regra escrita e alternativas

- **L-037:** cobertura do período solicitado pelas células de cada dia, qualquer vínculo. Cita expressamente `min(piso, apur_ini)` (app/docs/LEIS.md:87).
- **L-038:** PDF consome a mesma autoridade do espelho (app/docs/LEIS.md:88).
- **PISO-NAO-SOBE-POR-BATIDA:** ainda prescreve `max(DIO, início da escala vigente)` e impede que primeira batida eleve o piso. O corte registra que seu selo de igualdade entre dias previstos e exibidos ainda não foi construído (app/docs/CORTES.md:406).
- **JUIZ-VINCULO-DO-DIA-NASCE:** a pergunta declarada é qual vínculo vale **neste dia** (app/docs/CORTES.md:490). A autoridade considera a geradora dentro da vigência e pode devolver `None` (app/escala/alimentacao.py:240-298). Para vários dias existe o carregador único `vinculos_dos_dias` (app/escala/alimentacao.py:346-370).

| Alternativa | Consequência |
|---|---|
| Manter | Preserva histórico adicional, condicionado ao início do vínculo ativo hoje. Trocar o vínculo pode alterar esse histórico. Na gaveta pode cortar dias anteriores, inclusive dias com outro dono válido (app/ponto/services/espelho.py:43-51,1300; app/colaboradores/services/drawer.py:110-124). |
| Perguntar ao dono dos dias | Preserva a autoridade histórica por célula e vigência. Precisa de horizonte explicitamente definido, pois o juiz responde por dia e pode retornar `None` (app/escala/alimentacao.py:240-298,346-370). |
| Usar a janela solicitada | Satisfaz a cobertura de L-037. Retira a expansão anterior à apuração no espelho. O ramo `periodo_exato` já segue essa solução, com teto em `ate_ontem` (app/docs/LEIS.md:87; app/ponto/services/espelho.py:1296-1300). |

A alteração da janela cabe na origem compartilhada. A retirada do helper inteiro também exigiria resolver seu consumidor direto na gaveta e a prescrição explícita do corte de O25 (app/ponto/services/espelho.py:1300; app/colaboradores/services/drawer.py:103-124; app/docs/CORTES.md:406). Impacto efetivo nas competências 11 e 12 [nao verificado].

### 6. Testes confirmados [nao verificado]

| Arquivo e linha | Teste | Contrato | [nao verificado]
|---|---|---|
| app/ponto/tests/test_caracterizacao_espelho_unit.py:164 | `test_piso_default_dio` | DIO sem escala |
| Mesmo arquivo:170 | `test_MORDE_a_escala_puxa_o_piso_e_a_batida_NAO` | Início da escala ativa fixa piso |
| Mesmo arquivo:193 | `test_piso_clampa_em_hoje` | Piso limitado a hoje |
| app/ponto/tests/test_piso_nao_sobe_por_batida.py:71 | `test_MORDE_a_primeira_batida_nao_eleva_o_piso` | Primeira batida não eleva |
| Mesmo arquivo:79 | `test_MORDE_quem_bateu_e_quem_nao_bateu_tem_o_MESMO_piso` | Independência da batida |
| Mesmo arquivo:86 | `test_a_batida_tambem_nao_REBAIXA_o_piso` | Batida anterior não reduz |
| Mesmo arquivo:91 | `test_os_outros_dois_degraus_seguem_de_pe` | DIO e início do vínculo |
| Mesmo arquivo:104 | `test_o_piso_nunca_passa_de_hoje` | Limite superior |
| Mesmo arquivo:119 | `test_MORDE_o_dia_previsto_antes_da_1a_batida_CHEGA_ao_espelho` | Dias anteriores à primeira batida exibidos |
| app/relatorios/tests/test_cartao_cobre_o_periodo.py:66 | `test_MORDE_periodo_que_comeca_ANTES_do_vinculo_novo_cobre_TUDO` | Período partido integral |
| Mesmo arquivo:79 | `test_MORDE_o_outro_lado_periodo_curto_nao_alarga` | Cartão curto exato |
| Mesmo arquivo:88 | `test_um_vinculo_so_tambem_cobre` | Vínculo único |
| Mesmo arquivo:98,118-130 | `test_MORDE_a_TELA_tambem_cobre_o_periodo_e_nao_so_o_cartao` | Piso expressamente fixado em 12/09, vínculo novo, tela cobre anterior |
| app/ponto/tests/test_caracterizacao_espelho.py:53,75-79 | `test_contrato_context` | Começo <= apur_ini e primeira batida, fim = hoje. Aceita histórico adicional, sem exigi-lo |
| app/core/tests/test_espelho_tela_le_a_folha.py:121,133-134 | `test_o_que_ainda_NAO_fecha_esta_declarado_e_e_a_JANELA` | Começo <= apur_ini; texto registra que igualar janelas resolveria divergências geométricas |
| app/api/tests/test_bug139_espelho_app_mesma_fonte.py:73 | `test_MORDE_app_e_admin_incluem_o_vinculo_ANTERIOR_do_periodo` | App e admin somam vínculo anterior dentro da competência |
| app/ponto/tests/test_espelho_piso_adocao.py:36,60 | `test_piso_adocao_nao_floda_inconsistencia`, `test_sangria_anomalia_nao_pinta_mes_inteiro` | Limite de inconsistências |
| app/ponto/tests/test_espelho_tela_le_o_juiz_do_dia.py:235-246 | `test_MORDE_o_recorte_da_soma_le_o_dia_da_jornada` | Soma por dia da jornada; piso não chama `dia_das_batidas` |
| app/ponto/tests/test_o81_celula_da_competencia.py:38,45 | `test_RED_a_celula_e_lida_de_max_data_ini_apur_ini`, `test_RED_o_builder_cobre_SO_o_que_vem_antes` | Recorte da célula e tratamento histórico |
| app/relatorios/tests/test_falta_um_significado.py:144,165 | `test_MORDE_ha_UM_sitio_que_aplica_a_folha_e_os_dois_caminhos_passam_por_ele` | Chamada PDF obrigatoriamente `periodo_exato=True` |
| app/relatorios/tests/test_pdf_sem_regra_propria.py:135 | `test_MORDE_nenhuma_linha_do_cartao_e_de_fora_da_competencia` | Exclui linhas e marcas de jornada fora da competência |

A gaveta também cristaliza seu piso atual nos testes `test_RED_troca_escala_ouve_a_geradora_do_dia`, linha 185, e `test_RED_consulta_em_lote_uma_vez_para_a_janela_inteira`, linhas 230-250. O primeiro exige começo no vínculo novo, o segundo exige os pares iniciados nele. O fallback em mês civil artificialmente invertido fica fixado em `test_envelope_e_valores`, linhas 97-103 (app/colaboradores/tests/test_drawer_caracterizacao.py).

### 7. ENTRADA-DE-OBRA

- **Já faz?** Sim, cobertura da competência no espelho e cartão. O uso de vínculo ativo para decidir histórico continua declarado em ABERTO (app/ponto/services/espelho.py:1296-1302; app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:242-243).
- **Quanto afeta?** [nao verificado]. A lei exige colabs e dias medidos, com corte inferior a 10 pessoas e nenhum dinheiro já exportado incorretamente (CLAUDE.md:233-238). Os cortes posteriores requerem medição real em minutos e estratificação causal, universo inteiro e conferência na competência anterior (app/docs/CORTES.md:736,743).
- **Cabe na origem?** Sim, pela escolha da janela no espelho e uso da autoridade diária existente. A gaveta requer tratamento próprio por usar o helper diretamente (app/ponto/services/espelho.py:1296-1302; app/colaboradores/services/drawer.py:103-124).
- **Mesma classe?** A obra REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE tinha a mesma classe de leitura corrente sobre período passado. O BACKLOG registra encerramento sem pouso em 17/12 após medida de alcance (app/docs/BACKLOG.md:1816). CASA-ESCALA-E4/E5 compõe a família de cobertura e escolha do vínculo (app/docs/BACKLOG.md:1885-1886). A obra atual consta como complemento de DOSSIES-DAS-CELULAS (app/docs/GRADE-MESTRA.json:566).

**Limite:** Uma janela solicitada de 135 linhas do teste de cartão excedeu a dieta de aproximadamente 120 linhas sem motivo prévio. Nenhum arquivo foi alterado. Produção e execução dos testes [nao verificado]. [nao verificado]

## 19/12 17:07 · sessao b679b166642d · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code conferir RED-CERTO, mutantes e suite | onde: app/ponto/tests/test_vinculo_de_referencia_em_lote.py:65

Implementação entregue nos cinco arquivos da obra. `py_compile` passou em todos. Os quatro mutantes passaram em `git apply --check`. [nao verificado]

[Diff completo, incluindo o teste novo](/tmp/tmp.2art8zGM3m/VINCULO-DE-HOJE-FORA-DO-CENSO.diff). As alterações estão na cópia autorizada. [nao verificado]

## Decisões

| Decisão | Implementação |
|---|---|
| D1 | Carregador em duas etapas, com delegação a `vinculos_dos_dias` e referência ao irmão singular. `app/escala/alimentacao.py:373` |
| D2 | Janela calculada uma vez por empresa. Ausência de referência excluída do mapa. `app/ponto/services/fechamento_lista.py:75` e `:83` |
| D3 | Recorte por ciclo histórico, condicionado à presença de `ciclo`. `app/folha/services/ranking_he.py:129` |
| D4 | `tipo_escala` já carregado nas duas consultas de candidatos. `app/escala/alimentacao.py:154` e `:160` |
| D5 | Ambos os leitores transferidos para CURADOS. `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:44` |
| D6 | Preservados os caminhos da prontidão, TXT, travas e fechamento gravado. `app/ponto/services/fechamento_lista.py:92`, `:100`, `:117` e `app/folha/services/ranking_he.py:146` |
| D7 | Quatro testes com relógio congelado, objetos reais e células produzidas pela porta de geração. `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:28`, `:58`, `:65`, `:121`, `:142` e `:152` |

A contagem de consultas compara 2 e 6 colaboradores nas mesmas duas empresas, usando o modo Todas para isolar o carregamento dos rótulos da lista. `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:121` e `:152`.

## Testes existentes [nao verificado]

Por inspeção, seguem válidos os contratos abaixo. Execução da suíte [nao verificado]. [nao verificado]

- Tique do TXT e ausência de veredito em Todas. Preservada a chamada ao juiz. `app/ponto/tests/test_fech_tique_pelo_juiz.py:88` e `:112`.
- Aprovação, âncora e travas. Preservada a leitura de `travas_aprovacao`. `app/ponto/tests/test_tela_fechamento_le_o_juiz.py:80` e `:113`.
- Rescisão por janela da empresa. Preservado o mesmo fim da competência. `app/ponto/tests/test_h12_rescisao_na_linha.py:41`.
- Universo da tela e do lote. Preservados os colaboradores recebidos pelo construtor. `app/ponto/tests/test_fechamento_tela_escopo.py:97` e `:109`.
- Turnos abertos gravados e retenção de HE. Preservadas as respectivas autoridades. `app/ponto/tests/test_selo_turnos_abertos_gravados.py:68` e `app/folha/tests/test_he_retem_so_o_colab.py:600`.
- Ranking sem ciclo, ordenação, somas, filtro de posto e carimbo. Preservados os caminhos existentes. `app/folha/tests/test_ranking_he.py:57`, `:106`, `:124` e `app/folha/tests/test_k6_competencia_entregue.py:169`.
- Referência singular. Preservada sua implementação. `app/ponto/tests/test_referencia_pergunta_a_juiza.py:40`, `:45` e `:52`.

## Mutantes RED-CERTO

Os resultados comportamentais abaixo são esperados por inspeção. Execução dos mutantes [nao verificado].

### M1 — Lista volta ao vínculo ativo

Devem falhar `test_RED_lista_traz_a_escala_da_competencia_em_lote` e `test_RED_lista_sem_referencia_fica_fora_do_mapa_mesmo_com_ativo_hoje`, respectivamente pela escala posterior e pela inclusão indevida no mapa. `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:121` e `:142`.

```diff
diff --git a/app/ponto/services/fechamento_lista.py b/app/ponto/services/fechamento_lista.py
--- a/app/ponto/services/fechamento_lista.py
+++ b/app/ponto/services/fechamento_lista.py
@@ -81,5 +81,9 @@
     # VINCULO inteiro: a coluna usa a grafia canonica do plano de escalas
     # ({% rotulo_escala %} + 'desde'). Chave ausente alimenta sem_escala.
-    _esc_lbl = {cid: ec for cid, ec in vinculos_de_referencia(janelas).items() if ec is not None}
+    _esc_lbl = {}
+    for _e in _ECr.objects.filter(
+            colaborador__in=qs_colab, ativa=True).select_related('tipo_escala'):
+        if _e.tipo_escala:
+            _esc_lbl[_e.colaborador_id] = _e
     # FECH-TIQUE-PELO-JUIZ (22/09): quem entra no TXT e pergunta do juiz do TXT, feita UMA vez por lista.
     _veredito = {}
```

### M2 — Ranking volta ao vínculo ativo

Deve falhar `test_RED_ranking_recorta_pelo_ciclo_da_competencia_em_lote`. O mutante inverte os colaboradores incluídos e altera os totais de HE. `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:171`.

```diff
diff --git a/app/folha/services/ranking_he.py b/app/folha/services/ranking_he.py
--- a/app/folha/services/ranking_he.py
+++ b/app/folha/services/ranking_he.py
@@ -128,16 +128,10 @@
 
     if ciclo:
-        from escala.alimentacao import vinculos_de_referencia
-        from folha.export import janela_competencia
-
-        janelas_por_emp = {}
-        janelas = {}
-        for x in linhas:
-            colab = x.colaborador
-            if colab.empresa_id not in janelas_por_emp:
-                janelas_por_emp[colab.empresa_id] = janela_competencia(colab.empresa, mes, ano)
-            janelas[colab.pk] = janelas_por_emp[colab.empresa_id]
-        ciclos = {cid: ec.tipo_escala.tipo_ciclo
-                  for cid, ec in vinculos_de_referencia(janelas).items() if ec is not None}
+        from escala.models import EscalaColaborador
+
+        ciclos = {ec.colaborador_id: getattr(ec.tipo_escala, 'tipo_ciclo', None)
+                  for ec in EscalaColaborador.objects.filter(
+                      ativa=True, colaborador_id__in=[x.colaborador_id for x in linhas]
+                  ).select_related('tipo_escala')}
         linhas = [x for x in linhas if ciclos.get(x.colaborador_id) == ciclo]
 
```

### M3 — Lote para no último dia

Deve falhar `test_RED_lote_iguala_singular_inclusive_quando_o_fim_e_orfao`. O colaborador com vínculo encerrado antes do fim recebe `None` indevidamente. `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:85` e `:94`.

```diff
diff --git a/app/escala/alimentacao.py b/app/escala/alimentacao.py
--- a/app/escala/alimentacao.py
+++ b/app/escala/alimentacao.py
@@ -382,13 +382,4 @@
     ultimos = vinculos_dos_dias((cid, fim) for cid, (ini, fim) in janelas.items())
     referencias = {cid: ultimos[cid, fim] for cid, (ini, fim) in janelas.items()}
-    pendentes = {cid: janelas[cid] for cid, ec in referencias.items() if ec is None}
-    if pendentes:
-        dias = vinculos_dos_dias(
-            (cid, ini + datetime.timedelta(days=n))
-            for cid, (ini, fim) in pendentes.items()
-            for n in range((fim - ini).days + 1))
-        for (cid, _dia), ec in sorted(dias.items(), reverse=True):
-            if referencias[cid] is None and ec is not None:
-                referencias[cid] = ec
     return referencias
 
```

### M4 — Lote escolhe o dia mais antigo

Deve falhar `test_RED_lote_iguala_singular_inclusive_quando_o_fim_e_orfao`. A janela órfã no final contém dois vínculos sucessivos. O mutante escolhe o 5x2 anterior ao 12x36 esperado. `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:81` e `:94`.

```diff
diff --git a/app/escala/alimentacao.py b/app/escala/alimentacao.py
--- a/app/escala/alimentacao.py
+++ b/app/escala/alimentacao.py
@@ -388,5 +388,5 @@
             for cid, (ini, fim) in pendentes.items()
             for n in range((fim - ini).days + 1))
-        for (cid, _dia), ec in sorted(dias.items(), reverse=True):
+        for (cid, _dia), ec in sorted(dias.items()):
             if referencias[cid] is None and ec is not None:
                 referencias[cid] = ec
```

LEI-AKITA: origem=app/ponto/services/fechamento_lista.py::montar_resumos e app/folha/services/ranking_he.py::ranking, testemunha=escala/alimentacao.py::vinculos_dos_dias, RED=app/ponto/tests/test_vinculo_de_referencia_em_lote.py, quem-mais-le=censo acima, juizes novos=0, padrao=juiz unico

**Validação pendente do Code e do opus verificador.** Suíte, RED e morte comportamental dos mutantes [nao verificado]. [nao verificado]

## 19/12 17:04 · sessao cca23e99b44a · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code verifica RED, mutantes e suite; opus verifica diff | onde: app/colaboradores/services/drawer.py:73

**Entrega:** [diff integral](/tmp/tmp.TeSUe10DpG/vinculo-de-hoje-fora-do-censo.diff) e [r.md](/tmp/tmp.TeSUe10DpG/r.md).

Sintaxe conferida com `py_compile`, `git diff --check` aprovado e três patches mutantes aplicáveis pelo `git apply --check`. Execução da suíte, REDs e morte dos mutantes [nao verificado]. [nao verificado]

## Decisões

| Decisão | Implementação |
|---|---|
| D1 | Janela inteira consultada em lote e grade iniciada pelo primeiro dia com dono. `app/colaboradores/services/drawer.py:64-75,130` |
| D2 | Janela sem dono fica sem calendário e sem aviso. `app/colaboradores/services/drawer.py:124-128` |
| D3 | Removidos o ramo invertido e seu mock. `app/colaboradores/services/drawer.py:124-137`, `app/colaboradores/tests/test_drawer_caracterizacao.py:74-97` |
| D4 | Posto da batida pelo dia do turno, com precedência da substituição. `app/colaboradores/services/drawer.py:50-92` |
| D5 | Carga única de vínculos reutilizada. Teste fixa a janela completa. `app/colaboradores/tests/test_drawer_caracterizacao.py:301-336` |
| D6 | Quatro testes novos pela porta HTTP. `app/colaboradores/tests/test_drawer_caracterizacao.py:136-200` |

## Testes existentes [nao verificado]

- `test_envelope_e_valores` perde somente o mock da janela invertida. `app/colaboradores/tests/test_drawer_caracterizacao.py:74-97`
- `test_RED_troca_escala_ouve_a_geradora_do_dia` passa a esperar o calendário histórico. Asserções do posto preservam a verificação da precedência da geradora. `app/colaboradores/tests/test_drawer_caracterizacao.py:232-277`
- O teste de lote passa a exigir a janela inteira independentemente da vigência ativa. `app/colaboradores/tests/test_drawer_caracterizacao.py:301-336`

## Mutantes

Aplicar separadamente sobre a cura. Todos passaram pela conferência de aplicabilidade. Morte dos mutantes [nao verificado].

**M1 — restaurar o começo pelo vínculo ativo.** Deve falhar `test_RED_troca_escala_grade_comeca_no_vinculo_anterior`, em `data_ini`. `app/colaboradores/tests/test_drawer_caracterizacao.py:145`

```diff
diff --git a/app/colaboradores/services/drawer.py b/app/colaboradores/services/drawer.py
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -130 +130,2 @@
-        _ini = min(_hoje, min(dia for (_, dia), v in vinculos.items() if v is not None))
+        from ponto.services.espelho import piso_visual
+        _ini = max(_ini, piso_visual(colab, _hoje))
```

**M2 — restaurar o posto de hoje nas batidas.** Devem falhar `test_RED_batidas_antes_e_depois_da_troca_mostram_seus_postos` e `test_RED_janela_sem_dono_sem_calendario_e_batidas_sem_posto`. `app/colaboradores/tests/test_drawer_caracterizacao.py:164-170,197-200`

```diff
diff --git a/app/colaboradores/services/drawer.py b/app/colaboradores/services/drawer.py
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -85 +85 @@
-            posto_b = vinculo.posto.nome if vinculo else '-'
+            posto_b = posto_nome or '-'
```

**M3 — usar o dia civil da batida.** Deve falhar `test_RED_batida_da_madrugada_da_troca_mostra_posto_do_turno`, pois a saída da madrugada receberia o posto novo. `app/colaboradores/tests/test_drawer_caracterizacao.py:172-190`

```diff
diff --git a/app/colaboradores/services/drawer.py b/app/colaboradores/services/drawer.py
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -80 +80 @@
-        dia = dias_turno.get(b.pk, local.date())
+        dia = local.date()
```

LEI-AKITA: origem=app/colaboradores/services/drawer.py::contexto_drawer, testemunha=app/escala/alimentacao.py::vinculos_dos_dias, RED=app/colaboradores/tests/test_drawer_caracterizacao.py, quem-mais-le=app/colaboradores/views.py:3112-3114 e app/templates/colaboradores/partials/_drawer_diagnostico.html:32-54, juizes novos=0, padrao=juiz unico

## 19/12 16:58 · sessao 177eb9f95e0e · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: verde 0 | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/ponto/tests/test_contract_competencia_lavrada.py:192

**Diff entregue:** [competencia-paga-um-juiz.diff](/tmp/tmp.EVAQZaGFel/competencia-paga-um-juiz.diff).

## Decisões

| Decisão | Implementação |
|---|---|
| D1 | Normalizador único, utilizado pelas três guardas e respectivas trilhas. `app/ponto/portas/celula.py:140,175,707,1346,1396` |
| D2 | Normalização antes da projeção retroativa e da preparação da reversão. Mínimo de dez caracteres preservado na porta exportada. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:64`, `app/ponto/management/commands/aplicar_col900.py:150`, `app/ponto/portas/regen_exportada.py:102` |
| D3 | Autoridade da lavra, assinaturas, defaults e mensagens preservados. `app/ponto/portas/celula.py:145,254,669,717,1311,1353` |
| D4 | Selos das três guardas, dos comandos e do motivo normalizado na trilha. `app/ponto/tests/test_contract_competencia_lavrada.py:192,201,216,228,263,282,296,337` |
| D5 | Bordas de 21/07 e 20/08 cobertas. O colaborador sem holerite precede o regenerado tanto por nome quanto por PK. `app/ponto/tests/test_contract_competencia_lavrada.py:38,174,195,198` |
| D6 | Asserções existentes preservadas. A montagem do selo sem banco da reversão passou a carregar o normalizador real, ajuste adicional aos cinco arquivos inicialmente enumerados. `app/ponto/tests/test_reverter_exportada_sem_banco.py:31,167,511,537` |

## Censo

**Zero leitores testando `apesar_da_lavra` cru antes da guarda.**

- Regeneração, edição e reversão normalizam na entrada. `app/ponto/portas/celula.py:175,707,1346`.
- Os comandos normalizam antes de decidir a projeção ou preparar a trilha. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:64,83,86`, `app/ponto/management/commands/aplicar_col900.py:150,170`.
- A trilha composta da troca também recebe o texto normalizado. `app/ponto/portas/celula.py:907,933`.
- Os demais escritores repassam o motivo à porta responsável. `app/escala/folgas.py:395,401`, `app/escala/services/propositor.py:769`, `app/ponto/services/cadastro_futuro.py:65`, `app/ponto/management/commands/diff_col900.py:76`.

## Mutantes

Os sete blocos foram conferidos individualmente com `git apply --check --recount --unidiff-zero`. As falhas abaixo são os REDs esperados **[nao verificado]**.

### M1 — regeneração sem normalização

Deve falhar `test_MORDE_regeneracao_motivo_em_branco_barra`, pela regeneração indevida do dia. `app/ponto/tests/test_contract_competencia_lavrada.py:192`.

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -175 +174,0 @@
-    apesar_da_lavra = normalizar_motivo_lavra(apesar_da_lavra)
```

### M2 — edição sem normalização

Deve falhar `test_MORDE_edicao_motivo_em_branco_barra`, pelo retorno de edição em lugar de `barrada`. `app/ponto/tests/test_contract_competencia_lavrada.py:201`.

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -707 +706,0 @@
-    apesar_da_lavra = normalizar_motivo_lavra(apesar_da_lavra)
```

### M3 — reversão sem normalização

Deve falhar `test_MORDE_reversao_motivo_em_branco_barra`, pela reposição indevida do DNA anterior. `app/ponto/tests/test_contract_competencia_lavrada.py:216`.

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1346 +1345,0 @@
-    apesar_da_lavra = normalizar_motivo_lavra(apesar_da_lavra)
```

### M4 — corretor retroativo sem normalização

Deve falhar `test_MORDE_comando_retroativo_motivo_em_branco_barra`, pelo anúncio indevido de abertura. A proteção da célula pela porta continua efetiva, mas a projeção mente. Portanto, o mutante tem efeito observável. `app/ponto/tests/test_contract_competencia_lavrada.py:228,246`.

```diff
diff --git a/app/colaboradores/management/commands/corrigir_escala_retroativa.py b/app/colaboradores/management/commands/corrigir_escala_retroativa.py
--- a/app/colaboradores/management/commands/corrigir_escala_retroativa.py
+++ b/app/colaboradores/management/commands/corrigir_escala_retroativa.py
@@ -64 +63,0 @@
-        o['apesar_da_lavra'] = normalizar_motivo_lavra(o.get('apesar_da_lavra'))
```

### M5 — comando de reversão sem normalização

Deve falhar `test_MORDE_comando_reversao_motivo_em_branco_barra_sem_preparar_trilha`, pela chamada indevida a `_preparar_reversao`. A porta ainda barra a escrita, mas a preparação de abertura foi acionada. O mutante tem efeito observável. `app/ponto/tests/test_contract_competencia_lavrada.py:263,278`.

```diff
diff --git a/app/ponto/management/commands/aplicar_col900.py b/app/ponto/management/commands/aplicar_col900.py
--- a/app/ponto/management/commands/aplicar_col900.py
+++ b/app/ponto/management/commands/aplicar_col900.py
@@ -150 +149,0 @@
-            o['apesar_da_lavra'] = normalizar_motivo_lavra(o['apesar_da_lavra'])
```

### M6 — fronteiras estritas

Devem falhar `test_MORDE_regeneracao_barra_primeiro_dia_da_competencia` e `test_MORDE_regeneracao_barra_ultimo_dia_da_competencia`, pela passagem indevida nas duas bordas. `app/ponto/tests/test_contract_competencia_lavrada.py:195,198`.

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -342 +342 @@
-            if any(a <= d <= z for a, z, _m, _a in _exp):
+            if any(a < d < z for a, z, _m, _a in _exp):
```

### M7 — consulta ao colaborador errado

Deve falhar `test_MORDE_sem_motivo_a_guarda_NAO_cede`, pois o primeiro colaborador da empresa está sem holerite publicado. `app/ponto/tests/test_contract_competencia_lavrada.py:38,313`.

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -257 +257,2 @@
-        _exp = _competencias_exportadas(_empresa_do_colab(ec.colaborador_id), colaborador_id=ec.colaborador_id)
+        _exp = _competencias_exportadas(_empresa_do_colab(ec.colaborador_id),
+                                          colaborador_id=ec.colaborador.empresa.colaboradores.order_by('pk').first().pk)
```

## Prova executada

- `python3 -m py_compile` — rc 0 nos seis arquivos alterados.
- `git diff --check` — rc 0.
- Aplicabilidade dos sete mutantes — conferida por `git apply --check`.

Suite, RED e morte dos mutantes reservados à certificação pelo Code **[nao verificado]**. [nao verificado]

_5123 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
