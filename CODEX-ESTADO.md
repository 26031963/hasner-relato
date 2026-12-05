# CODEX-ESTADO

> Ultima resposta processada: **05/12/2026 12:59** · publicado em **05/12/2026 12:59** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 05/12 12:59 · sessao 31dee5cf9432 · PAR-PELO-TURNO · censo · origem=Code

RESUMO: bloqueia 3 | proximo: registrar o dossie em destino gravavel e completar os anexos da prova | onde: app/docs/BACKLOG.md:2112  
leis lidas: V6, LEIS-MADRUGADA itens 1–2, L-025, L-032, L-073, L-084, L-085, L-092, L-095, L-097, L-099, L-111, L-117, L-123, L-128, LEI-AKITA, célula soberana, juiz único, escritor único, lâmpada 4a. [app/docs/PROMPTS.md:2852] [app/docs/RELATO.md:16984] [app/docs/LEIS.md:76] [CLAUDE.md:8] [.claude/skills/crons-e-tabuleiro/SKILL.md:11]

# PAR-PELO-TURNO · dossiê d1

A entrega segue nesta resposta. A cópia está em modo somente leitura e o `r.md` não foi gravado. Usei a árvore fornecida como a main de referência, conforme o pedido. A confirmação independente do hash pelo Git ficou [nao verificado].

Os outros dois bloqueios do dossiê são de evidência. Faltam a sequência individual dos **29 casos** e o resultado antes × depois na sombra. Falta também o manifesto integral dos **56 arquivos**. O anexo de produção nomeia 13 arquivos e a lista de conflitos acrescenta cinco arquivos de teste distintos. Isso permite identificar 18 caminhos da obra e fazer um cruzamento parcial. A lista integral dos negativos do laudo ficou [nao verificado]. O critério de pronto e a origem do delta estão registrados em `app/docs/BACKLOG.md:2112` e `app/docs/RELATO.md:969`.

## 1. Main viva e destino dos hunks

**O núcleo do V6 ainda falta.** A main calcula previsto + 4 h em um corpo comum. No fecho principal, o teto do dia ainda separa E aberta e S órfã. Sem as duas bordas válidas, esse ramo usa 26 h. A exceção L-084 devolve o fecho ao envelope quando as duas pontas estão longe dos marcos. O68b e O95 ainda leem o teto do dia e usam o limite do chamador sem DNA. O publicador C9 já existe e lê o carimbo da separação. O V6 muda esse fato de origem para **par fechado acima do teto do dia**, com 26 h como limite do fecho. [app/ponto/turnos.py:58] [app/ponto/turnos.py:1086] [app/ponto/turnos.py:1177] [app/ponto/turnos.py:1426] [app/ponto/services/teto_na_lista.py:68] [app/docs/PROMPTS.md:2852] [nao verificado]

**RAMO2 já mudou o terreno.** A herança entre pares no feriado e o dia da jornada publicado pelo motor estão registrados no pouso da HERANCA-VAO. O RAMO2-B já distingue a cauda trabalhada e noturna da base de HE nos ramos previstos pela L-097. A apuração por fatia já alimenta os dois vínculos na virada e preserva o contexto por período. O PDF já usa o espelho por `periodo_exato=True`, lê o mesmo resultado e aplica `folha_manda` na janela pedida. [app/docs/CORTES.md:657] [app/docs/RELATO.md:175] [app/docs/RELATO.md:20573] [app/docs/RELATO.md:938] [app/ponto/motor_calculo_v2.py:1903] [app/ponto/services/fechamento.py:345] [app/relatorios/pdf_espelho.py:238] [app/relatorios/pdf_espelho.py:322] [nao verificado]

Nas tabelas, `−N` identifica o início do hunk na base antiga. **I** significa que o efeito indicado já existe na cópia, **II** que ainda falta e **III** que a reaplicação encontra um contrato ou comportamento diferente na main. Em hunks mistos, os efeitos aparecem individualmente. A atribuição a uma obra é feita quando o registro identifica a origem.

### Hunks de `app/ponto/turnos.py`

| Hunk na base | Destino na main |
|---|---|
| −1, −40, −53 | **II.** Contrato de saída, campos `c9`, `data_saida`, `vinculo_id` e constante comum de 26 h. A main tem a tupla de seis campos e o número de 26 h no fecho principal. A saída passa a ter nova aridade no delta. [app/ponto/turnos.py:1] [app/ponto/turnos.py:43] [app/ponto/turnos.py:1434] |
| −162 | **II.** A main carimba a S separada. O delta carimba no turno fechado, valida as duas pontas e deduplica pela chave do par. [app/ponto/turnos.py:165] [app/ponto/turnos.py:183] |
| −245, −300 | **II.** O195 hoje consulta o relógio ancorado no início da véspera. Faltam a evidência dos marcos do dia civil, a segunda virada e o construtor de fecho com C9 pelo dia julgado. [app/ponto/turnos.py:216] [app/ponto/turnos.py:248] [app/ponto/turnos.py:312] |
| −382, −398, −446, −476, −488 | **II, com risco de escopo.** Levar o papel da ata e o limite do turno corrente à pré-passagem. O delta também altera o estado após uma S degenerada e o reconhecimento da prova de continuidade. Exigir equivalência do separador por classe antes de absorver essas mudanças. [app/ponto/turnos.py:385] [app/ponto/turnos.py:453] [app/ponto/turnos.py:1221] [app/docs/PROMPTS.md:2852] |
| −984, −1026, −1082, −1127, −1174 | **II.** O68b e O95 passam pelo mesmo fecho e emitem C9 quando houver DNA. Preservar as guardas de posição, próxima entrada, fato posterior e par degenerado. O fallback de `cont_max_s` sem DNA continua relevante nesses dois caminhos. [app/ponto/turnos.py:1029] [app/ponto/turnos.py:1086] [app/ponto/turnos.py:1106] [app/ponto/turnos.py:1177] |
| −1218, −1282, −1300, −1350, −1368, −1392, −1405 | **II.** Injetar papel da ata na pré-passagem, reavaliar a véspera no pós-fecho, transportar a recusa de absorção e impedir que uma marca além da janela seja agregada ao turno aberto. A main ainda tem as guardas originais e a precedência da ata no laço principal. [app/ponto/turnos.py:1221] [app/ponto/turnos.py:1282] [app/ponto/turnos.py:1300] [app/ponto/turnos.py:1350] [app/ponto/turnos.py:1368] [app/ponto/turnos.py:1392] [app/ponto/turnos.py:1405] |
| −1417, −1469, −1484, −1498 | **II.** Retirar o previsto + 4 h do corte principal, manter o corte de 26 h, levar o limite à inferência de pausa e usar o mesmo fecho nos três caminhos. A L-084 continua a ser publicada pelo motor. [app/ponto/turnos.py:1426] [app/ponto/turnos.py:1469] [app/ponto/turnos.py:1484] [app/ponto/turnos.py:1498] [app/ponto/motor_calculo_v2.py:1807] | [nao verificado]
| −1831, −1844, −1888, −1903 | **I parcial, II e III.** A casca avulsa já aceita `ate` inclusivo, usa o corte também na última batida e respeita o corte na reapresentação. O lote já usa `batidas_apuraveis` e reaproveita células para DNA. Faltam a carga comum e a extensão da geometria para a segunda virada. Reescrever sobre a casca atual e manter a distinção entre o pad geométrico e o pad já centralizado da apuração. [app/ponto/turnos.py:1834] [app/ponto/turnos.py:1850] [app/ponto/turnos.py:1868] [app/ponto/turnos.py:1904] [app/ponto/turnos.py:1923] [app/ponto/turnos.py:3100] [app/ponto/turnos.py:3123] [app/ponto/janelas.py:10] |
| −1968, −1982, −2002 | **II e III de integração.** Faltam contexto fora da janela, consumo por PK entre segmentos e publicação de `vinculo_id`. O corpo atual é compartilhado também por `carga_pergunta_viva`, e a folha já monta os juízos dos dois vínculos nas viradas. A prioridade inversa do delta precisa provar que o vínculo seguinte deixa a ponta da jornada anterior disponível e que cada PK tem um único papel. [app/ponto/turnos.py:1931] [app/ponto/turnos.py:2005] [app/chamados/services/carga_pergunta_viva.py:165] [app/ponto/services/fechamento.py:345] |
| −2239, −2253, −2317 | **II.** Falta corte inclusivo no `turno_aberto_de`. Conservar o corte da consulta histórica já aceito pelo miolo e usar a porta de apuráveis ao mexer na carga. O RELATO registra a mesma troca de universo em voo na UI-RESCISAO. [app/ponto/turnos.py:2242] [app/ponto/turnos.py:2256] [app/ponto/turnos.py:2320] [app/docs/RELATO.md:856] |
| −2968, −2989, −3019, −3031 | **II e III de contrato.** Faltam carga julgada com mapa por PK, recorte do documento e consulta pontual pelo juiz em uma mesma geometria. A main usa positivamente `turnos=` como alimentação e atribui contexto por dia local. O delta descarta `turnos=`. Preservar a alimentação e provar estabilidade por PK entre janelas antes de mudar o alcance publicado. [app/ponto/turnos.py:2971] [app/ponto/turnos.py:2997] [app/ponto/turnos.py:3014] [app/ponto/turnos.py:3034] | [nao verificado]
| −3063, −3073, −3109, −3123, −3135 | **I parcial, II e III.** O lote já tem carga destacada, cache de turnos, carga de DNA e projeção por PK. Faltam contexto e reutilização integral pelo motor. Preservar `_carregar_batidas`, o ponto acompanhado pelo tripwire atual, e provar equivalência lote × avulso na borda local de 23h30. [app/ponto/turnos.py:3066] [app/ponto/turnos.py:3100] [app/ponto/turnos.py:3112] [app/ponto/turnos.py:3137] [app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:195] [app/docs/RELATO.md:19803] |

### Hunks dos demais arquivos de produção

| Arquivo e hunks na base | Destino na main |
|---|---|
| `app/api/views.py` −2022 | **I parcial, II.** O GET já data por `_ddb_j`. Falta selecionar E realmente aberta pelo turno julgado até o instante do ato. Hoje usa a diferença de quantidades E/S por dia. A API do espelho já lê `espelho_do_colab`. [app/api/views.py:1349] [app/api/views.py:2017] |
| `app/colaboradores/services/calendario.py` −599 | **II e III de assinatura.** `_carga` já existe, mas `autoridade_do_periodo` recebe `competencia=` e ainda não recebe `carga=`. Reusar a carga compatível na janela do calendário e preservar o teto de 55 consultas registrado para a volta anterior. [app/colaboradores/services/calendario.py:347] [app/colaboradores/services/calendario.py:708] [app/ponto/services/espelho.py:968] [app/docs/RELATO.md:19798] |
| `app/escala/services/cadastro_realidade.py` −97, −435, −458, −1033, −1051 | **II.** Os dois primeiros hunks mudam a descrição da C9. Os três seguintes propagam a causa da C12 e retiram a C9 coberta por `l084_do_dia` **depois** de `um_dono_por_dia`. A main já chama esse juiz, sem a supressão posterior. [app/escala/services/cadastro_realidade.py:105] [app/escala/services/cadastro_realidade.py:430] [app/escala/services/cadastro_realidade.py:446] [app/escala/services/cadastro_realidade.py:1028] [app/escala/services/cadastro_realidade.py:1045] [app/docs/RELATO.md:19759] |
| `app/escala/servico_jornada.py` −208, −355 | **II.** O guarda já lê o par do juiz, mas depende da escala do dia consultado e só reconhece início ou início + 1. Falta ler o vínculo do turno e a data efetiva da S para cobrir a segunda virada. Conservar o vínculo alimentado para os demais guardas da classificação. [app/escala/servico_jornada.py:220] [app/escala/servico_jornada.py:249] [app/escala/servico_jornada.py:362] |
| `app/escala/utils.py` −1319, −1527, −1623, −1931, −2135, −2374, −2388 | **II.** Falta propagar a geometria julgada do ato pelas três portas e aplicar o mesmo instante à âncora. A main consulta os turnos antes do alinhamento e consulta de novo após montar a ata em memória. O hunk −1931 substitui esse último insumo quando recebe `turnos=`. Provar que a prova por lâmpadas e sobras continua a mesma nesse caminho e que o ramo sem alimentação permanece coberto. [app/escala/utils.py:1322] [app/escala/utils.py:1527] [app/escala/utils.py:1627] [app/escala/utils.py:1931] [app/escala/utils.py:1952] [app/escala/utils.py:2138] [app/escala/utils.py:2377] |
| `app/folha/porta_export.py` −39, −63, −74 | **III.** O comparador ainda pede `fim + 1` e já atribui os períodos via `_dia_de` e `dia_da_jornada`. O pad da fonte agora é centralizado e o RAMO2 alterou o contrato de virada. Recompor a chamada e a explicação somente com prova de paridade contra a competência, incluindo a saída da segunda virada. [app/folha/porta_export.py:43] [app/folha/porta_export.py:77] [app/folha/porta_export.py:108] [app/ponto/janelas.py:10] [app/docs/RELATO.md:16993] |
| `app/ponto/management/commands/lavrar_teto_do_dia.py` −1, −17 | **II.** Atualizar descrição e ajuda após mudar o fato produtor. O comando já mede e lavra pela porta existente, com escrita condicionada a `--apply`. [app/ponto/management/commands/lavrar_teto_do_dia.py:22] [app/ponto/management/commands/lavrar_teto_do_dia.py:26] |
| `app/ponto/services/teto_na_lista.py` −1, −37, −97 | **II.** Atualizar contrato e rótulo do fato lavrado. A leitura do carimbo e do dono, a janela de três competências e o snapshot idempotente já existem. O campo `causa` vem da C12 na lista, pelo publicador do motor. [app/ponto/services/teto_na_lista.py:28] [app/ponto/services/teto_na_lista.py:39] [app/ponto/services/teto_na_lista.py:68] [app/ponto/services/teto_na_lista.py:100] [app/ponto/services/teto_na_lista.py:110] [app/escala/services/cadastro_realidade.py:446] |
| `app/ponto/services/espelho.py` −5, −48, −74, −81 | **I e III.** RAMO2 já recorta `somar_periodos(resultado, dentro=...)` pelo mapa obrigatório do resultado. Preservar a assinatura e sua garantia, inclusive diante da alternativa permissiva proposta pelo delta. A movimentação do import de `timezone` precisa seguir os usos da main. [app/ponto/services/espelho.py:50] [app/ponto/services/espelho.py:84] [app/ponto/services/espelho.py:436] [app/ponto/tests/test_espelho_tela_le_o_juiz_do_dia.py:235] |
| `app/ponto/services/espelho.py` −304, −378, −386, −417, −432, −461, −478, −503, −586, −622, −664, −896 | **I parcial, II e III.** Dias dos períodos, cards e contagem já leem o dia do motor. Ainda há consultas separadas do mapa e dos turnos, e `_houve_trabalho` pode ler a lista que desenha a linha. Faltam compartilhar a geometria do ato e separar a alimentação de apuração da de exibição. Conservar as pontas publicadas pelo RAMO2-B. A guarda proposta por `HH:MM` global precisa de RED com dois dias de mesmo horário. [app/ponto/services/espelho.py:420] [app/ponto/services/espelho.py:442] [app/ponto/services/espelho.py:465] [app/ponto/services/espelho.py:548] [app/ponto/services/espelho.py:584] [app/ponto/services/espelho.py:667] [app/ponto/services/espelho.py:855] [app/relatorios/pdf_espelho.py:268] |
| `app/ponto/services/espelho.py` −966, −1004, −1015, −1027, −1082, −1180, −1197, −1224 | **I parcial, II e III.** `Autoridade` já traz `previstas`, `efeitos`, células, escalas e contexto de FT. A janela de apuração já vem de `ponto/janelas.py`. Faltam a alimentação `ate`/`carga` e os turnos/mapa compartilhados. Recompor preservando `competencia`, a carga de bordas da geometria e o contexto de FT. [app/ponto/services/espelho.py:908] [app/ponto/services/espelho.py:968] [app/ponto/services/espelho.py:1017] [app/ponto/services/espelho.py:1161] [app/ponto/services/espelho.py:1192] |
| `app/ponto/services/espelho.py` −1258, −1295, −1316 | **I parcial, II e III.** A main já tem `periodo_exato`, devolve a autoridade e delega ao cartão a aplicação da folha nesse ramo. Encaixar ali os insumos julgados e o instante do ato. `janela_exata` repetiria a opção já existente. [app/ponto/services/espelho.py:1197] [app/ponto/services/espelho.py:1233] [app/ponto/services/espelho.py:1270] [app/ponto/services/espelho.py:1292] |
| `app/ponto/services/fechamento.py` −149, −220, −256 | **III.** A main já tem o contrato de geometria de virada do RAMO2. O dia local ainda delimita a carga e a fatia, e a apuração publica o dia da jornada. Integrar a seleção por PK preservando `competencia`, os dois vínculos julgados na virada e a composição de `dia_da_jornada`. [app/ponto/services/fechamento.py:123] [app/ponto/services/fechamento.py:166] [app/ponto/services/fechamento.py:249] [app/ponto/services/fechamento.py:345] [app/ponto/services/fechamento.py:390] |
| `app/ponto/services/fechamento.py` −601, −608, −623, −641, −676, −772, −823 | **I parcial, II e III.** A porta de apuráveis, o pad da apuração e a releitura dos órfãos já existem. Faltam a carga seletiva das pontas fechadas além do pad e o `sem_movimento` medido pelo dia julgado dentro da competência. Manter a releitura com instâncias novas para órfãos e a montagem atual de feriados/células do lote. [app/ponto/janelas.py:10] [app/ponto/services/fechamento.py:742] [app/ponto/services/fechamento.py:778] [app/ponto/services/fechamento.py:787] [app/ponto/services/fechamento.py:901] [app/ponto/services/fechamento.py:959] [app/docs/RELATO.md:16986] |
| `app/relatorios/cartao_pela_celula.py` −293, −395 | **II e III de assinatura.** O relógio `agora` já é obrigatório. Falta o teto inclusivo da consulta de turno vivo ou a alimentação do turno já julgado. Preservar a obrigatoriedade do relógio e a aplicação por `folha_manda`. [app/relatorios/cartao_pela_celula.py:298] [app/relatorios/cartao_pela_celula.py:326] [app/relatorios/cartao_pela_celula.py:397] |
| `app/relatorios/pdf_espelho.py` −171, −239, −256 | **I em grande parte, II e III no restante.** O motor próprio já saiu e a janela vazia já é tratada. A main preserva filtro de anomalias, vínculo do fim, campos de folha e o dia do motor nos abertos. Faltam reusar grade, turno e corte julgados pelo espelho e eliminar as consultas/contagens residuais que a prova permitir. Reescrever esse trecho pequeno sobre o PDF atual. [app/relatorios/pdf_espelho.py:187] [app/relatorios/pdf_espelho.py:231] [app/relatorios/pdf_espelho.py:238] [app/relatorios/pdf_espelho.py:247] [app/relatorios/pdf_espelho.py:270] [app/relatorios/pdf_espelho.py:279] [app/relatorios/pdf_espelho.py:313] [app/relatorios/pdf_espelho.py:335] |

A cópia ainda contém `LINHAS_REGISTRADAS`. O efeito da **CATRACA-SEM-LINHA** consta como trabalho de outra árvore. A recomposição usa a forma que estiver na main de destino e mede o resultado de novo. [app/core/tests/test_medida_turno_do_par.py:252] [app/core/tests/test_medida_turno_do_par.py:576] [app/docs/BACKLOG.md:2454] [app/docs/RELATO.md:914] [app/docs/RELATO.md:975]

## 2. Censo de escritores e leitores

Censo por AST de chamadas diretas em Python de produção sob `app/`, incluindo comandos, resolvendo imports locais, relativos e nomes com `as`. Cada ponto de chamada conta uma vez. Os totais abaixo cobrem referência estática direta nos símbolos indicados. Despacho dinâmico geral [nao verificado].

**`parear_turnos` — 13 chamadas em 11 arquivos.**

| Chamador | Sítio |
|---|---|
| Partição da fila | `app/chamados/services/fila_por_causa.py:197` |
| Meio período e semana do posto | `app/escala/services/meio_periodo.py:168`, `app/escala/services/semana_do_posto.py:120` |
| Reconciliação e motor | `app/ponto/management/commands/reconciliar_fantasmas.py:99`, `app/ponto/motor_calculo_v2.py:551` |
| Diagnóstico, lastro, piso e triagem | `app/ponto/services/diagnostico_escala.py:142`, `app/ponto/services/lastro.py:268`, `app/ponto/services/piso_intervalo.py:48`, `app/ponto/services/triagem_batida.py:178` (`_pt`, import em `:137`) |
| Geometria de lista, de colaborador e de turno vivo | `app/ponto/turnos.py:1535`, `app/ponto/turnos.py:2005`, `app/ponto/turnos.py:2315` |
| Bloqueio por turno órfão | `app/ponto/utils_turno_orfao.py:31` |

**Teto — 5 chamadas, incluindo a delegação.** `_teto_da_jornada` tem 2 chamadas, o adaptador e o fecho principal. `_teto_s_da_jornada` tem 3, O195, O68b e O95. O leitor direto de `pares_separados_pelo_teto` é 1, `teto_na_lista.medir`. [app/ponto/turnos.py:63] [app/ponto/turnos.py:1434] [app/ponto/turnos.py:230] [app/ponto/turnos.py:1086] [app/ponto/turnos.py:1177] [app/ponto/services/teto_na_lista.py:68]

| Saída ou estado | Escritor e leitores |
|---|---|
| Batida, geometria e C9 | A batida tem 1 porta de escrita, `registrar_batida`. O juiz escreve a geometria em memória. A C9 tem 1 caminho de lavra, comando → `teto_na_lista.lavrar` → `MetricaSnapshot`. A lista admin lê `ultimo_lavrado`, formata e arbitra o dono. [app/ponto/registro_batida.py:118] [app/ponto/turnos.py:312] [app/ponto/management/commands/lavrar_teto_do_dia.py:34] [app/ponto/services/teto_na_lista.py:110] [app/escala/services/cadastro_realidade.py:430] [app/escala/services/cadastro_realidade.py:1045] [app/escala/views.py:528] |
| Tela e derivados do espelho | **13 chamadas** a `espelho_do_colab`. Admin e app em `app/ponto/views.py:162` e `app/api/views.py:1349`. Ficha e portão em `app/colaboradores/services/ficha.py:201` e `app/folha/porta_export.py:537`. PDF em `app/relatorios/pdf_espelho.py:238`. Demais em `app/ponto/management/commands/e6_oraculo.py:169`, `app/ponto/management/commands/e6_oraculo.py:316`, `app/ponto/management/commands/e6_piso_autopsia.py:65`, `app/ponto/services/cxr_na_lista.py:78`, `app/ponto/services/he_pendente_lavrado.py:84`, `app/relatorios/management/commands/diff_pdf_x_espelho.py:76`, `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:92`, `a

[truncado em 20000 de 43082 caracteres]

## 05/12 12:51 · sessao cec81df9a637 · RAZAO-DA-SOBRA · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar a suite com Django e conferir os REDs antes do opus | onde: app/requirements.txt:13  
leis lidas: LEI-AKITA e zonas invioláveis `CLAUDE.md:8`, `CLAUDE.md:118`, L-126 `app/docs/LEIS.md:147`, RED-CERTO `.claude/skills/codex-e-agentes/SKILL.md:21`, CATRACA-SEM-LINHA `app/docs/BACKLOG.md:2454`, RAZAO-DA-SOBRA `app/docs/CORTES.md:658`.

Os sete arquivos foram recompostos. A varredura de `app/` e `bin/` encontrou zero marcadores de conflito. A mensagem de commit está em [msg_c25.txt](/home/ronald/wt-codex-razao-da-sobra-124016/app/msg_c25.txt:1). [nao verificado]

| Arquivo | União |
|---|---|
| `backfill_fio_morto_e4b.py` | E4C-F8 mantém a guarda do apply e a recusa por troca de empresa. Com dia executável, apply e DRY adquirem Empresa antes de C. A medição dos callbacks recebe colaborador e competência. `app/chamados/management/commands/backfill_fio_morto_e4b.py:470`, `:499`, `:547` |
| `calendario.py` | RESOLVER-F1 usa o mesmo `agora` da apuração. TELA-LINK mantém os filtros de volta. A marca de sobra usa o PK da batida, e o riscado de HE lê o recorte do RAMO2-B por data completa. `app/colaboradores/services/calendario.py:602`, `:690`, `:739`, `:948` |
| `espelho.py` | A mesma apuração alimenta os dias em aberto e os recortes de HE. A linha do espelho conserva a identidade da sobra e consulta o recorte publicado pelo motor. `app/ponto/services/espelho.py:375`, `:700`, `:734` |
| `e3_lu3_apoio.py` | O dublê expõe a grade da carga e as funções de recorte de HE. A prova LU3 confere a chamada com o instante recebido. `app/chamados/tests/e3_lu3_apoio.py:121`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:779` |
| `test_e4b_classe_e_memoria.py` | O dublê expõe a empresa do colaborador, registra as travas e aceita o contexto da medição dos callbacks. `app/chamados/tests/test_e4b_classe_e_memoria.py:638`, `:646`, `:694` |
| `test_e4c_f5_duble_conforme.py` | Executei `_contar_asserts` sobre os arquivos completos. O registro mediu **87** para `test_e4_backfill_porta_c3` e **72** para `test_e4b_c4v7_memoria`. `app/chamados/tests/test_e4c_f5_duble_conforme.py:29`, `:36` |
| `test_medida_turno_do_par.py` | Executei `censo()` na árvore resolvida e `censo_fontes()` sobre `e701f81e7`. Em 791 arquivos na c25, medi **9 pareadores e 74 derivações**, com **9 e 134 ocorrências**. As contagens por identidade são iguais às da CATRACA, com o mesmo selo por função e critério. `app/core/medida_turno_do_par.py:447`, `app/core/tests/test_medida_turno_do_par.py:115`, `:251`, `:578` |

**RED-CERTO**

- **Calendário.** Removi em memória a publicação de `recortes_he`, preservando a apuração e os dias em aberto. O caso com 15 minutos de recorte falhou porque a saída perdeu o riscado. O caso com zero minutos passou. Com a união, ambos passaram e a autoridade foi chamada uma vez. `app/ponto/services/espelho.py:390`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:50`
- **DRY.** Restaurei em memória a condição `o['aplicar'] and executaveis` na trava de Empresa. A asserção falhou porque C foi adquirido primeiro. Com a união, o teste observou Empresa antes de C e confirmou o descarte dos callbacks do DRY. `app/chamados/management/commands/backfill_fio_morto_e4b.py:470`, `app/chamados/tests/test_e4b_c4v7_memoria.py:328`

**Execução.** A rodada ampla contabilizou **510 entradas, 0 falhas de asserção e 73 erros** de importação ou resolução de módulos no ambiente sem Django. Os **43 testes da catraca** passaram com `unittest.TestCase` como adaptador em memória. Da suíte dependente de Django, **nao rodei** o contrato completo do dublê F5, os casos de renderização e os testes ORM. Produção e banco ficam [nao verificado]. `app/requirements.txt:13`, `app/core/tests/test_medida_turno_do_par.py:34`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:8`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:679`, `app/chamados/tests/test_e4b_c4_orm.py:1`

## 05/12 12:50 · sessao 056ec45f189c · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a suite Django e os REDs, depois opus verificar | onde: app/chamados/tests/test_e4c_f5_duble_conforme.py:8  
leis lidas: LEI-AKITA `CLAUDE.md:8`, zonas invioláveis `CLAUDE.md:118`, L-025 `app/docs/LEIS.md:76`, L-085 `app/docs/LEIS.md:117`, L-123 `app/docs/LEIS.md:144`, L-126 `app/docs/LEIS.md:147`, RED-CERTO `app/docs/PROMPTS.md:3225`, CATRACA-SEM-LINHA `app/docs/PROMPTS.md:3519`.

### União f29

- Resolvi os cinco conflitos e a busca retornou zero marcadores em `app/` e `bin/`. A mensagem está em [msg_f29.txt](/home/ronald/wt-codex-dia-da-batida-juiz-unico-124016/app/msg_f29.txt:1). O HEAD segue em `e2dcaf6ba`. `app/msg_f29.txt:4`
- O dublê C6 conserva a conexão fora de `atomic`, aceita `using` e usa a interface pública de turnos. A testemunha conserva o `pk` da auditoria e inclui um turno D+1 para provar o recorte. O selo F5 mediu **143 asserts** no módulo, incluindo o assert do RESOLVER-F1 e os quatro da borda do relógio da DIA. `app/chamados/tests/e3_c8b_apoio.py:76` `app/chamados/tests/e3_c8b_apoio.py:156` `app/chamados/tests/test_e3_c8b_sem_banco.py:445` `app/chamados/tests/test_e4c_f5_duble_conforme.py:21` `app/chamados/tests/test_e3_degrau_dono_e_porta.py:778`
- Nos signals, o cartório conserva a véspera de cada dia devolvido pelo juiz. A prévia E4C-F8 passa o instante de plantio à janela compartilhada, que usa `data_local` para manter as bordas da guarda. Removi do selo de projeções a entrada obsoleta de `_p.entrada.date()` que o RAMO2 já havia retirado do leitor. `app/ponto/signals.py:120` `app/ponto/signals.py:132` `app/chamados/management/commands/backfill_fio_morto_e4b.py:186` `app/ponto/tests/test_contract_no_batida_date.py:286` `app/folha/porta_export.py:187`
- Rodei `core.medida_turno_do_par.censo('.')` em `app/`. Em **790 arquivos**, a função mediu **9 pareadores**, **71 derivações** e **131 ocorrências de derivação**, ante **9**, **74** e **134** na base CATRACA. Critérios **A1=6, A2=15, B1=68, B2=190**. O selo mantém a igualdade da contagem por função e padrão. `app/core/medida_turno_do_par.py:447` `app/core/tests/test_medida_turno_do_par.py:20` `app/core/tests/test_medida_turno_do_par.py:260` `app/core/tests/test_medida_turno_do_par.py:580`

### Testes e RED [nao verificado]

- Passaram **78 testes do recorte sem banco**, incluindo os **28 do C6**, **45 de eventos** e **41 do backfill**. Passaram também **42 testes da catraca** pelo executor em memória, **17 selos AST** com `unittest` e as duas verificações AST do selo F5. `app/chamados/tests/test_e3_c8b_sem_banco.py:60` `app/ponto/tests/test_juiz_unico_eventos.py:86` `app/chamados/tests/test_e4_backfill_porta_c3.py:731` `app/ponto/tests/juiz_unico_eventos_mutantes.py:324` `app/ponto/tests/test_contract_no_batida_date.py:527` `app/chamados/tests/test_e4c_f5_duble_conforme.py:85`
- Mutantes observados em memória: retirar o recorte do C6 inclui D+1, retirar o cache faz três cargas onde se espera uma, e reduzir o evento a um dia por PK perde a competência de outubro. Na prévia F8, usar a data UTC em cada ponta quebra a asserção correspondente. Usar `instante.date()` direto quebra a prova de que a prévia chamou `data_local`. `app/chamados/tests/test_e3_c8b_sem_banco.py:452` `app/ponto/tests/test_juiz_unico_eventos.py:727` `app/ponto/tests/test_juiz_unico_eventos.py:328` `app/chamados/tests/e4c_f8_porta_mutantes.py:12` `app/chamados/tests/test_e4_backfill_porta_c3.py:731`
- **Não rodei a suíte Django completa.** O ambiente não fornece `django.test` nem os módulos Django exigidos pelos cenários de ORM. Isso inclui o contrato do dublê contra os modelos reais e o caso de falha SQL na exclusão. `app/requirements.txt:13` `app/chamados/tests/test_e4c_f5_duble_conforme.py:8` `app/ponto/tests/test_juiz_unico_eventos.py:453`

Este é o conteúdo do `r.md`. A gravação pelo wrapper no caminho externo está [nao verificado]. `bin/codex_pergunta.sh:97`

## 05/12 12:43 · sessao 3af943f70207 · OS6-BOTAO-DO-DIA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o recorte com Django e encaminhar os REDs ao opus | onde: app/chamados/tests/test_e3_degrau_dono_e_porta.py:281  
leis lidas: LEI-AKITA e zonas invioláveis (`CLAUDE.md:8`, `CLAUDE.md:118`), RED-CERTO (`CLAUDE.md:225`), L-126 (`app/docs/LEIS.md:147`), leis de UI (`app/docs/LEIS-UI.md:24`, `app/docs/LEIS-UI.md:41`) e Parallel Change / Expand-Contract (`app/docs/GLOSSARIO.md:19`).

**União c12**

- `portas_retencao.py` usa a publicação de endereços do C19 e conserva o campo `tela` introduzido pela main. O Retrato usa esse campo para preservar a origem tanto no chamado individual quanto no cartão da data. `app/folha/portas_retencao.py:332`, `app/chamados/services/tarefa_do_dia.py:1160`, `app/templates/folha/_retrato_o_que_fazer.html:72`.
- `retrato_folha.py` mantém a leitura dos destinos lavrados e dos estados por data no caminho compartilhado pela gaveta e pela sonda. `app/folha/retrato_folha.py:1015`, `app/colaboradores/views.py:1047`, `app/folha/management/commands/sondar_botoes_do_retrato.py:69`.
- `painel_gestao.html` combina `_abrir_volta`, `f_colab` e `foco` da main com `chamado_id`, `pergunta_id` e o endereço publicado pela obra. O GET do modal leva o envelope de `next_para`. `app/templates/chamados/painel_gestao.html:21`, `app/templates/chamados/painel_gestao.html:459`, `app/templates/chamados/painel_gestao.html:541`.
- `modal_fio.html` mantém o detalhe de `invalida` do RESOLVER-F1. A guarda compartilhada aplica a mesma recusa ao formulário e ao botão do dia. `app/templates/chamados/partials/modal_fio.html:242`, `app/templates/chamados/partials/modal_fio.html:285`, `app/chamados/services/fio.py:383`, `app/chamados/services/fio.py:444`.

A varredura de `app/` e `bin/` encontrou **zero marcadores de conflito**. A [mensagem de commit](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/msg_c12.txt:1) está pronta. O relatório segue no corpo da resposta para promoção pelo wrapper. `bin/codex_pergunta.sh:1078`, `bin/codex_pergunta.sh:1097`.

**Catraca e testes** [nao verificado]

- Medi a árvore resolvida com `core.medida_turno_do_par.censo('.')`, a mesma função do selo. Em **790 arquivos**, ela retornou **9 pareadores, 74 derivações de dia, A1=6 e B1=71**. As 47 entradas da composição, as identidades e as linhas coincidiram com o registro. Os três selos da catraca passaram. `app/core/medida_turno_do_par.py:446`, `app/core/tests/test_medida_turno_do_par.py:115`, `app/core/tests/test_medida_turno_do_par.py:519`, `app/core/tests/test_medida_turno_do_par.py:559`.
- Folha OS6 teve **104 aprovações e 4 pulos**. O recorte Ponto OS6, relógio OS6 e RESOLVER-F1 teve **30 aprovações**. Passaram também cinco selos de navegação e os 51 testes de E4B em memória. `app/folha/tests/test_os6_botao_do_dia_c6.py:258`, `app/ponto/tests/test_os6_ordem_trava_he_memoria.py:15`, `app/chamados/tests/test_os6_relogio_memoria.py:193`, `app/chamados/tests/test_resolver_f1_c12_sem_banco.py:13`, `app/core/tests/test_selo_volta_ao_contexto.py:382`, `app/chamados/tests/test_e4b_classe_e_memoria.py:1`.
- No recorte amplo de Chamados, **279 dos 282 testes carregados passaram**. Os três erros foram de importação de `django.utils` ou `django.db`. **Nao rodei** os casos dependentes de Django, ORM ou `freezegun` que ficaram fora do recorte, nem a renderização integrada do Retrato. O teste JavaScript pulado por falta de Node foi exercitado em V8 com DOM simulado. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:281`, `app/chamados/tests/test_e3_r3_c7_sem_banco.py:175`, `app/chamados/tests/test_e3_tarefa_admin_sem_banco.py:158`, `app/core/tests/test_selo_volta_ao_contexto.py:457`, `app/folha/tests/test_os6_botao_do_dia_c6.py:201`, `app/requirements.txt:13`.

**RED e mutantes em memória**

- Retirar `invalida` da guarda voltou a oferecer **Validar no fio** para a pergunta inválida. `app/chamados/services/fio.py:383`, `app/folha/tests/test_os6_botao_do_dia_c4.py:72`.
- Retirar `tela` do formatador fez o link perder a identificação de chamado. Retirar `central_chamados` da condição do template fez o selo rejeitar a perda da volta do cartão. `app/chamados/services/tarefa_do_dia.py:1160`, `app/templates/folha/_retrato_o_que_fazer.html:72`, `app/core/tests/test_selo_volta_ao_contexto.py:382`.
- Retirar `f_colab` da tag suprimiu o endereço do modal na entrada legada. No JavaScript, retirar o filtro impediu a abertura, retirar `foco` perdeu o destaque e retirar a consulta de volta fez o GET perder o envelope. `app/chamados/templatetags/chamados_tags.py:25`, `app/templates/chamados/painel_gestao.html:459`, `app/templates/chamados/painel_gestao.html:541`, `app/folha/tests/test_os6_botao_do_dia_c2.py:319`, `app/folha/tests/test_os6_botao_do_dia_c6.py:270`.

## 05/12 12:36 · sessao da94305d7907 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar os testes ORM e certificar o RED-CERTO, depois opus verificador | onde: app/ponto/tests/test_e4b_c12_conversa.py:6  
leis lidas: CLAUDE.md:8, CLAUDE.md:22, CLAUDE.md:29, CLAUDE.md:118, CLAUDE.md:224, CLAUDE.md:239, app/docs/LEIS.md:147, app/docs/GLOSSARIO.md:11

- **União.** Mantive a catraca da main por quantidade de ocorrências para cada par `(função, critério)` e a classificação da obra de `impedimento_csf` em `B2_menos_B1`. Os deslocamentos de linha do anexo foram conferidos na árvore recomposta. `_plantio_na_hora_do_slot` agora mede na linha 278. A varredura de `app/` e `bin/` encontrou zero marcadores de conflito. `app/core/tests/test_medida_turno_do_par.py:251`, `app/core/tests/test_medida_turno_do_par.py:455`, `app/core/tests/test_medida_turno_do_par.py:578`, `app/chamados/juizes.py:278`
- **Medição.** Rodei `censo(app/)`, a mesma função que o selo chama, em 789 arquivos. O resultado foi **9 pareadores e 74 derivações de dia**, com A1=6, A2=15, B1=71, B2=193 e 3 sítios nomeados. Totais, composição, identidades, contagens por par e classificação conferiram com o registro. `app/core/medida_turno_do_par.py:425`, `app/core/medida_turno_do_par.py:447`, `app/core/tests/test_medida_turno_do_par.py:115`, `app/core/tests/test_medida_turno_do_par.py:508`, `app/core/tests/test_medida_turno_do_par.py:564`
- **Testes.** Passaram 41 testes E4B sem banco e 43 testes da catraca pelo procedimento em memória descrito no selo. **nao rodei** os casos ORM de `test_e4b_c12_conversa.py`: a importação parou em `ModuleNotFoundError: No module named 'django.contrib'`, antes de acessar o banco. `app/ponto/tests/test_e4b_c5_sem_banco.py:98`, `app/ponto/tests/test_e4b_c12e_conversa_sem_banco.py:12`, `app/core/tests/test_medida_turno_do_par.py:28`, `app/ponto/tests/test_e4b_c12_conversa.py:6`

**RED observado em memória**

- No detector, trocar `dia_do_fato(..., fortes=True)` por `data_ref` fez a cobrança com marco pendente passar de `('em_analise', 0)` para `('resolvido', 1)`. `app/ponto/management/commands/detectar_ausencias.py:407`, `app/ponto/tests/test_e4b_c5_sem_banco.py:741`
- No cartório, trocar o dia forte pela leitura exclusiva de `contexto_json['data_turno']` deixou `aberto` o chamado cujo dia vinha só da FK. O teste esperava `resolvido`. `app/ponto/services/cartorio.py:150`, `app/ponto/tests/test_e4b_c5_sem_banco.py:971`, `app/ponto/tests/test_e4b_c5_sem_banco.py:985`
- Na catraca, retirar `impedimento_csf` de `CLASSIFICAR` fez a publicação divergir do censo real. `app/core/tests/test_medida_turno_do_par.py:455`, `app/core/tests/test_medida_turno_do_par.py:647`

Mensagem de commit em [app/msg_c18.txt](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123246/app/msg_c18.txt:1). [nao verificado]

## 05/12 12:36 · sessao ccec6d8ce330 · UI-RESCISAO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code roda a inteira c1u e certifica o RED-CERTO | onde: app/core/tests/test_medida_turno_do_par.py:252  
leis lidas: CLAUDE.md:8 (LEI-AKITA), CLAUDE.md:118 (zonas invioláveis), CLAUDE.md:239 (cláusula pétrea), app/docs/LEIS.md:77 (L-026), app/docs/LEIS.md:144 (L-123), app/docs/LEIS.md:147 (L-126).

- **União.** Mantive a contagem por `(função, padrão)` da CATRACA-SEM-LINHA e incorporei a composição com `batidas_apuraveis` e a classificação da UI-RESCISAO. A varredura de `app/` e `bin/` encontrou zero marcadores de conflito. `app/core/tests/test_medida_turno_do_par.py:155`, `:252`, `:336`.
- **Medição.** Rodei `core.medida_turno_do_par.censo('.')` em `app/`. Em 791 arquivos, a função retornou **9 pareadores, 74 derivações de dia, A1=6, A2=15, B1=71, B2=186**, 3 sítios nomeados e 48 funções na composição. Agrupando as ocorrências da AST por `(função, padrão)`, foram 9 no contador de pareadores e 134 no de derivações. `extrato_parcial` tem três ocorrências B1, nas linhas 554, 554 e 662. `app/core/medida_turno_do_par.py:447`, `app/core/tests/test_medida_turno_do_par.py:115`, `:331`, `:558`, `app/relatorios/views.py:554`, `:662`.
- **Testes.** Passaram os 43 testes da catraca com o roteiro em memória do próprio selo e os 3 de `test_rescisao_periodo.py`. Não rodei `test_rescisao_modulo_proprio.py`: a tentativa parou na importação porque o ambiente não fornece `django.test`. Inteira c1u e RED sobre a base histórica [nao verificado]. `app/core/tests/test_medida_turno_do_par.py:28`, `app/folha/tests/test_rescisao_periodo.py:10`, `app/folha/tests/test_rescisao_modulo_proprio.py:7`.
- **RED local.** Todos os mutantes foram executados em memória e falharam por asserção. Deduplicar as linhas com `set` reduziu `[2, 2]` a `[2]`. Remover `batidas_apuraveis` da composição registrada e repor os seis candidatos antigos em `CLASSIFICAR` derrubaram os dois selos correspondentes. Na rescisão, usar o fim da competência como fim do recorte, omitir a empresa em `janela_atual` e usar `agora.date()` no lugar do conversor civil derrubaram, respectivamente, os testes do fim do período, do corte 16 e da chamada ao conversor. `app/core/medida_turno_do_par.py:228`, `app/core/tests/test_medida_turno_do_par.py:516`, `:593`, `:640`, `app/folha/tests/test_rescisao_periodo.py:21`, `:33`, `:69`.

Mensagem de commit em [app/msg_c1u.txt](/home/ronald/wt-codex-ui-rescisao-123246/app/msg_c1u.txt:1). [nao verificado]

## 05/12 12:19 · sessao 3f599fea653c · RAMO2-B-EM-TURNO-QUE-CRUZA · leitura · origem=Code

RESUMO: achado 1 | proximo: conferir insumos e código do colab 935 entre a foto e o apply | onde: fatia.out:156  
leis lidas: L-099 — o estrutural se separa do dado (app/docs/LEIS.md:122)

Usei tolerância absoluta de `0.005`. As referências a `fatia.out` contam o primeiro cabeçalho de colab como linha 1 do anexo colado. `fatia.out:1`

Nos 158 campos numéricos, as duas árvores da sombra coincidem. Em 157 campos, o POS também coincide com a sombra e difere do PRE, o que fecha **A — FM-DEFASADO**. O único **B — POS-FOTO** está listado abaixo. A origem dessa diferença entre a foto e o apply fica [nao verificado]. `fatia.out:1–259`

### Contagem por empresa

Cada célula de classe mostra **campos / colabs com pelo menos um campo da classe**. Um colab pode aparecer em mais de uma classe. `fatia.out:1–259`

| Empresa | Colabs no anexo | A — FM-DEFASADO | B — POS-FOTO | C — EFEITO-C4 escondido | D — AUSENTE | Fonte |
|---|---:|---:|---:|---:|---:|---|
| 1 | 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | `fatia.out:1–259` |
| 2 | 39 | 130 / 38 | 1 / 1 | 0 / 0 | 44 / 23 | `fatia.out:1–214` |
| 3 | 8 | 26 / 8 | 0 / 0 | 0 / 0 | 9 / 5 | `fatia.out:215–257` |
| 4 | 1 | 1 / 1 | 0 / 0 | 0 / 0 | 0 / 0 | `fatia.out:258–259` |
| **Total** | **48** | **157 / 47** | **1 / 1** | **0 / 0** | **53 / 28** | `fatia.out:1–259` |

Os 53 campos D são 27 ocorrências de `causa_espelho` (objeto) e 26 de `motivos_espelho` (lista). Ambos têm `main=AUSENTE` e `obra=AUSENTE` em todas as ocorrências. A comparação com a sombra nesses campos fica [nao verificado]. `fatia.out:1–259`

### Classificação por colab e campo

| Empresa | Colab | A — FM-DEFASADO | B — POS-FOTO e POS − obra | D — AUSENTE | Fonte |
|---|---:|---|---|---|---|
| 2 | 207 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:1–4` |
| 2 | 212 | `minutos_abonados`, `semanas_dsr_ok`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:5–10` |
| 2 | 215 | `horas_saida_antecipada`, `inconsistencias`, `turnos_abertos` | — | — | `fatia.out:11–14` |
| 2 | 236 | `dias_previstos`, `minutos_previstos`, `saldo_banco_horas`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:15–21` |
| 2 | 243 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:22–25` |
| 2 | 263 | `inconsistencias`, `minutos_abonados`, `semanas_dsr_ok`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:26–32` |
| 2 | 346 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:33–36` |
| 2 | 384 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:37–40` |
| 2 | 389 | `dias_previstos`, `minutos_previstos` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:41–45` |
| 2 | 398 | `minutos_abonados`, `semanas_dsr_ok`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:46–51` |
| 2 | 399 | `dias_previstos` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:52–55` |
| 2 | 473 | `dias_previstos`, `horas_intra_indenizada`, `horas_trabalhadas`, `minutos_previstos`, `minutos_realizados`, `semanas_dsr_ok`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:56–65` |
| 2 | 493 | `minutos_abonados` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:66–69` |
| 2 | 583 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:70–73` |
| 2 | 610 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:74–77` |
| 2 | 617 | `dias_previstos` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:78–81` |
| 2 | 618 | `dias_previstos`, `horas_extras`, `horas_extras_100`, `horas_extras_50`, `horas_intra_indenizada`, `horas_reflexo_dsr`, `horas_trabalhadas`, `minutos_previstos`, `minutos_realizados`, `saldo_banco_horas`, `semanas_dsr_ok`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:82–96` |
| 2 | 622 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado`, `inconsistencias` | — | — | `fatia.out:97–101` |
| 2 | 696 | `dias_previstos`, `minutos_previstos` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:102–106` |
| 2 | 822 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:107–110` |
| 2 | 826 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado`, `inconsistencias` | — | — | `fatia.out:111–115` |
| 2 | 884 | `dias_previstos`, `minutos_previstos`, `semanas_dsr_ok`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:116–122` |
| 2 | 889 | `dias_previstos`, `inconsistencias`, `minutos_previstos`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:123–129` |
| 2 | 918 | `dias_previstos`, `horas_intra_indenizada`, `horas_trabalhadas`, `minutos_previstos`, `minutos_realizados`, `semanas_dsr_ok` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:130–138` |
| 2 | 921 | `dias_previstos`, `minutos_previstos` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:139–143` |
| 2 | 928 | `dias_previstos`, `minutos_previstos`, `saldo_banco_horas`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:144–150` |
| 2 | 933 | `minutos_abonados` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:151–154` |
| 2 | 935 | — | `horas_trabalhadas` **+0,17 h** (POS 163,73 e main = obra = 163,56) | — | `fatia.out:156` |
| 2 | 961 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:157–160` |
| 2 | 962 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:161–164` |
| 2 | 975 | `semanas_dsr_ok` | — | — | `fatia.out:165–166` |
| 2 | 978 | `dias_previstos`, `horas_falta`, `minutos_previstos` | — | `causa_espelho` | `fatia.out:167–171` |
| 2 | 991 | `minutos_abonados` | — | `causa_espelho` | `fatia.out:172–174` |
| 2 | 993 | `dias_previstos`, `horas_intra_indenizada`, `horas_trabalhadas`, `inconsistencias`, `minutos_previstos`, `minutos_realizados`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:175–184` |
| 2 | 994 | `minutos_abonados` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:185–188` |
| 2 | 1015 | `dias_previstos`, `minutos_previstos`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:189–194` |
| 2 | 1023 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:195–198` |
| 2 | 1046 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:199–202` |
| 2 | 1050 | `dias_previstos`, `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado`, `horas_trabalhadas`, `minutos_previstos`, `minutos_realizados`, `saldo_banco_horas`, `semanas_dsr_ok` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:203–214` |
| 3 | 82 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado`, `inconsistencias` | — | — | `fatia.out:215–219` |
| 3 | 89 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:220–223` |
| 3 | 114 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado`, `inconsencias` | — | `motivos_espelho` | `fatia.out:224–229` |
| 3 | 145 | `dias_previstos`, `minutos_previstos` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:230–234` |
| 3 | 638 | `dias_previstos`, `minutos_previstos`, `saldo_banco_horas`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:235–241` |
| 3 | 909 | `dias_previstos`, `minutos_previstos`, `semanas_dsr_ok`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:242–248` |
| 3 | 1022 | `dias_previstos`, `minutos_previstos` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:249–253` |
| 3 | 1024 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:254–257` |
| 4 | 38 | `dias_previstos` | — | — | `fatia.out:258–259` |

## 05/12 12:15 · sessao 935d52de2b17 · RAMO2-B-EM-TURNO-QUE-CRUZA · sonda · origem=Code

RESUMO: bloqueia 48 | proximo: comparar PRE, base c4 e árvore do pouso sobre a mesma foto de insumos | onde: app/ponto/services/diff_frota.py:7  
leis lidas: L-097 (`app/docs/LEIS.md:115`), L-099 (`app/docs/LEIS.md:122`), L-110 (`app/docs/LEIS.md:136`), L-121 (`app/docs/LEIS.md:142`), LEI-AKITA (`CLAUDE.md:8`).

Conferi em memória as **48 linhas da sonda**, com correspondência de ID e de ordem nas 48 linhas `numero` do anexo. Usei a execução já registrada no envelope. Uma nova execução e a conferência do cabeçalho das colunas ficaram [nao verificado], pois `sonda_dono11.py` e o `r.md` da dono11 estão ausentes da cópia. Entrego o relatório no chat, conforme a restrição de somente leitura. `sonda:1–49` `fora_c4_delta.out:1–118` `bin/codex_pergunta.sh:876` `bin/codex_pergunta.sh:899`

**Contagem final por dono confirmado:** CADASTRO **0** · BATIDA **0** · ESTRUTURA **0** · FM-DEFASADO **0** · **[nao verificado] 48**. A L-099 julga por dia, com o cadastro vigente, a paridade, o turno e a lista Cadastro × Realidade. O envelope traz carimbos e deltas mensais. **47** têm a mesma sequência de sentinelas e zeros da 7ª à 18ª coluna. **935** é a única exceção. `app/ponto/management/commands/e6_oraculo.py:98` `app/ponto/management/commands/e6_oraculo.py:182` `sonda:2–49`

### O que aponta para FM defasado ou para código

- **FM-DEFASADO é a hipótese mais sustentada para 243 e 1046.** Os deltas de HE100 feriado de −0,27 h e −1,00 h reproduzem, no arredondamento do FM, os 16,3 e 60 minutos documentados para esses mesmos IDs na FERIADO-SEM-LIMITE-DO-SUPRIMIDO, merge `03e430f59`, de 29/11. A regra retira o intervalo suprimido da dobra. O FM anterior e o efeito isolado dessa cura no apply11 seguem [nao verificado]. `sonda:6` `sonda:39` `fora_c4_delta.out:11` `fora_c4_delta.out:88` `app/docs/RELATO.md:2469` `app/docs/RELATO.md:19404` `app/ponto/motor_calculo_v2.py:774`
- **Nas linhas de previsto e abono, a pista é a grade usada na relavradura.** O mensal conta os dias e minutos previstos da grade e calcula o abono pelo previsto do dia de ausência que as batidas deixaram descoberto. Isso é compatível com FM defasado. O delta mensal sozinho deixa [nao verificado] se houve alteração anterior de insumo, diferença na leitura da grade ou outra causa. O caminho da cauda do RAMO2-B atua no trabalhado, no noturno e na base da HE. `app/ponto/services/fechamento.py:1210` `app/ponto/services/fechamento.py:1224` `app/ponto/services/dia_pago.py:421` `app/folha/export.py:329` `app/ponto/motor_calculo_v2.py:1900`
- **O carimbo antigo é irrecuperável pelo envelope pós-apply.** As colunas 2 e 4 dos 48 caem entre 05/12 11:53:56 e 11:57:32, horário −03:00. O escritor substitui `derivado_em` nos dois caminhos de gravação, e o PRE fornecido foi descrito como uma foto de rubricas. O valor anterior de `derivado_em` por ID fica [nao verificado]. A comparação que separaria as causas é `HOJE − GRAVADO` para a deriva e `NOVO − HOJE` para o efeito de código, usando a mesma foto de insumos. `sonda:2–49` `app/ponto/services/fechamento.py:1287` `app/ponto/services/fechamento.py:1333` `app/ponto/services/diff_frota.py:7`
- **935 é a única pista de insumo na janela.** A 5ª e a 7ª colunas repetem `1796394639445893`, **04/12 11:30:39,445893 −03:00**, e o anexo mostra `horas_trabalhadas +0,84 h`. O registro histórico cita uma ação pendente no dia 18/11 para esse ID. A natureza do carimbo, a execução da ação e o nexo com o delta ficam [nao verificado]. Mesmo se o carimbo for de uma batida, a atribuição a BATIDA pela L-099 precisa do dia apurável e do respectivo turno ou paridade. `sonda:29` `fora_c4_delta.out:69` `app/docs/RELATO.md:2046` `app/ponto/models.py:25` `app/ponto/models.py:82` `app/ponto/management/commands/e6_oraculo.py:98` `app/ponto/turnos.py:2960`

### Pousos que a cópia documenta

O `git log c9e7cf39c..57d443d259be2c8842fd334dc481ce61b37a4812` retornou `not a git repository`. O wrapper monta a cópia por `git archive`. A ancestralidade, a lista completa de commits da faixa e o efeito de cada commit por ID ficam [nao verificado]. `bin/codex_pergunta.sh:860`

| Registro | O que a cópia sustenta |
|---|---|
| `c9e7cf39c` → `4d9fbd6e1` | Par do DIFF c4 na sombra. `app/docs/RELATO.md:550` |
| `c296d1878` e `0b6327c4d` | Voltas posteriores à c4. O RELATO descreve a exibição da ponta recortada na c5 e ajustes de testes e do aviso de geometria na c6. O efeito nos 48 FM fica [nao verificado]. `app/docs/RELATO.md:612` `app/docs/RELATO.md:692` `app/colaboradores/services/calendario.py:634` |
| `9fff11652` | CRON-15, deploy 05/12 10:46. O RELATO aponta dois arquivos de teste como diferença na composição da árvore de pouso. `app/docs/RELATO.md:897` `app/docs/RELATO.md:900` |
| `60b7c7c0a` | Pouso da RAMO2-B, deploy 05/12 11:40:41. A saída que cruza pode conservar a cauda no trabalhado enquanto a base da HE termina no marco. O efeito nos 48 fica [nao verificado]. `app/docs/RELATO.md:938` `app/ponto/motor_calculo_v2.py:1944` |
| `54f9b267e` | RAMO2-HERANCA-VAO, pouso em 04/12 20:25, anterior ao lançamento do DIFF c4. Uma versão intermediária reproduziu no **215** `saída antecipada +1,05 h`, com um turno aberto e uma inconsistência a menos. No **82**, a medida intermediária foi **+7,1091 h** de HE100 feriado, ante **+6,51 h** no anexo. O laudo atribuiu aqueles movimentos intermediários à retirada do filtro de borda e o BACKLOG registra a devolução dessa mudança à FERIADO-POR-POSTO. Atribuir os deltas do apply11 a esse merge fica [nao verificado]. `app/docs/RELATO.md:20543` `app/docs/RELATO.md:20240` `app/docs/RELATO.md:20241` `app/docs/BACKLOG.md:2296` `fora_c4_delta.out:6` `fora_c4_delta.out:95` |

### Leitura por ID

`sonda:N` referencia a saída **no envelope**, com `sonda_leitura` na linha 1 e a primeira linha de dados na 2. `fora_c4_delta.out:N` começa em `CLASSES` na linha 1. **Sem sinal** significa que a linha traz a sequência comum de sentinelas e zeros. Nesses 47 casos, **FM defasado é compatível com a leitura**. As notas marcam onde há evidência adicional. Atribuir o restante a um pouso ou a um insumo específico fica [nao verificado]. `sonda:1–49` `fora_c4_delta.out:1–118` `app/ponto/services/diff_frota.py:7`

| ID | Dono | Evidência da janela e rubrica | Linhas |
|---:|---|---|---|
| 207 | [nao verificado] | Sem sinal. HE100 feriado −2 h. | `sonda:2` `fora_c4_delta.out:3` |
| 212 | [nao verificado] | Sem sinal. Abono +420 min, DSR mudou. | `sonda:3` `fora_c4_delta.out:5` |
| 215 | [nao verificado] | Sem sinal. Saída antecipada +1,05 h, turno aberto e inconsistência −1. Coincide com a medição intermediária citada acima. | `sonda:4` `fora_c4_delta.out:6` `app/docs/RELATO.md:20240` |
| 236 | [nao verificado] | Sem sinal. Previsto −13 dias e −6.240 min. | `sonda:5` `fora_c4_delta.out:9` |
| 243 | [nao verificado] | Sem sinal. HE100 feriado −0,27 h. Indício de FM-DEFASADO pela cura anterior. | `sonda:6` `fora_c4_delta.out:11` `app/docs/RELATO.md:2469` |
| 263 | [nao verificado] | Sem sinal. Abono +420 min, DSR mudou. | `sonda:7` `fora_c4_delta.out:14` |
| 346 | [nao verificado] | Sem sinal. HE100 feriado −3 h. | `sonda:8` `fora_c4_delta.out:18` |
| 384 | [nao verificado] | Sem sinal. HE100 feriado −0,20 h. | `sonda:9` `fora_c4_delta.out:22` |
| 389 | [nao verificado] | Sem sinal. Previsto −1 dia e −720 min. | `sonda:10` `fora_c4_delta.out:23` |
| 398 | [nao verificado] | Sem sinal. Abono +720 min, DSR mudou. | `sonda:11` `fora_c4_delta.out:24` |
| 399 | [nao verificado] | Sem sinal. Previsto +1 dia. | `sonda:12` `fora_c4_delta.out:25` |
| 473 | [nao verificado] | Sem sinal. Mudaram previsto, realizado, intrajornada e DSR. | `sonda:13` `fora_c4_delta.out:31` |
| 493 | [nao verificado] | Sem sinal. Abono +241 min. | `sonda:14` `fora_c4_delta.out:34` |
| 583 | [nao verificado] | Sem sinal. HE100 feriado −1 h. | `sonda:15` `fora_c4_delta.out:37` |
| 610 | [nao verificado] | Sem sinal. HE100 feriado −3 h. | `sonda:16` `fora_c4_delta.out:40` |
| 617 | [nao verificado] | Sem sinal. Previsto +1 dia. | `sonda:17` `fora_c4_delta.out:42` |
| 618 | [nao verificado] | Sem sinal. Mudaram previsto, realizado, HE, banco e DSR. | `sonda:18` `fora_c4_delta.out:43` |
| 622 | [nao verificado] | Sem sinal. HE100 feriado −1 h. | `sonda:19` `fora_c4_delta.out:44` |
| 696 | [nao verificado] | Sem sinal. Previsto −1 dia e −660 min. | `sonda:20` `fora_c4_delta.out:45` |
| 822 | [nao verificado] | Sem sinal. HE100 feriado −1,20 h. | `sonda:21` `fora_c4_delta.out:54` |
| 826 | [nao verificado] | Sem sinal. HE100 feriado −0,33 h. | `sonda:22` `fora_c4_delta.out:55` |
| 884 | [nao verificado] | Sem sinal. Previsto −1 dia e −660 min, DSR mudou. | `sonda:23` `fora_c4_delta.out:60` |
| 889 | [nao verificado] | Sem sinal. Previsto −8 dias e −5.280 min. | `sonda:24` `fora_c4_delta.out:61` |
| 918 | [nao verificado] | Sem sinal. Mudaram previsto, realizado, intrajornada e DSR. | `sonda:25` `fora_c4_delta.out:63` |
| 921 | [nao verificado] | Sem sinal. Previsto −5 dias e −2.400 min. | `sonda:26` `fora_c4_delta.out:65` |
| 928 | [nao verificado] | Sem sinal. Previsto −4 dias, banco +44 h. | `sonda:27` `fora_c4_delta.out:67` |
| 933 | [nao verificado] | Sem sinal. Abono +293 min. | `sonda:28` `fora_c4_delta.out:68` |
| 935 | [nao verificado] | Carimbo adicional em 04/12 às 11:30:39. Trabalhadas +0,84 h. | `sonda:29` `fora_c4_delta.out:69` |
| 961 | [nao verificado] | Sem sinal. HE100 feriado −0,29 h. | `sonda:30` `fora_c4_delta.out:71` |
| 962 | [nao verificado] | Sem sinal. HE100 feriado −1 h. | `sonda:31` `fora_c4_delta.out:72` |
| 975 | [nao verificado] | Sem sinal. DSR OK −2 semanas. | `sonda:32` `fora_c4_delta.out:73` |
| 978 | [nao verificado] | Sem sinal. Previsto −3 dias, faltas +36 h. | `sonda:33` `fora_c4_delta.out:74` |
| 991 | [nao verificado] | Sem sinal. Abono +440 min. | `sonda:34` `fora_c4_delta.out:75` |
| 993 | [nao verificado] | Sem sinal. Mudaram previsto, realizado, intrajornada e DSR. | `sonda:35` `fora_c4_delta.out:76` |
| 994 | [nao verificado] | Sem sinal. Abono −240 min. | `sonda:36` `fora_c4_delta.out:77` |
| 1015 | [nao verificado] | Sem sinal. Previsto −5 dias e −3.600 min. | `sonda:37` `fora_c4_delta.out:82` |
| 1023 | [nao verificado] | Sem sinal. HE100 feriado −1 h. | `sonda:38` `fora_c4_delta.out:83` |
| 1046 | [nao verificado] | Sem sinal. HE100 feriado −1 h. Indício de FM-DEFASADO pela cura anterior. | `sonda:39` `fora_c4_delta.out:88` `app/docs/RELATO.md:2469` |
| 1050 | [nao verificado] | Sem sinal. HE100 feriado e trabalhadas −5,63 h, previsto −1 dia. | `sonda:40` `fora_c4_delta.out:90` |
| 82 | [nao verificado] | Sem sinal. HE100 feriado +6,51 h. Difere da medição intermediária citada acima. | `sonda:41` `fora_c4_delta.out:95` `app/docs/RELATO.md:20240` |
| 89 | [nao verificado] | Sem sinal. HE100 feriado −0,46 h. | `sonda:42` `fora_c4_delta.out:97` |
| 114 | [nao verificado] | Sem sinal. HE100 feriado −3 h, inconsistências −1 e motivos mudaram. | `sonda:43` `fora_c4_delta.out:100` |
| 145 | [nao verificado] | Sem sinal. Previsto −1 dia e −660 min. | `sonda:44` `fora_c4_delta.out:103` |
| 638 | [nao verificado] | Sem sinal. Previsto −5 dias, banco +38,13 h. | `sonda:45` `fora_c4_delta.out:107` |
| 909 | [nao verificado] | Sem sinal. Previsto −1 dia e −660 min, DSR mudou. | `sonda:46` `fora_c4_delta.out:112` |
| 1022 | [nao verificado] | Sem sinal. Previsto −1 dia e −440 min. | `sonda:47` `fora_c4_delta.out:114` |
| 1024 | [nao verificado] | Sem sinal. HE100 feriado −0,18 h. | `sonda:48` `fora_c4_delta.out:115` |
| 38 | [nao verificado] | Sem sinal. Previsto −1 dia. | `sonda:49` `fora_c4_delta.out:118` |

**70 só rótulo** — `inconsistencias` **62** (pareamento e recorte por fatia), `causa_espelho` **7** (grade e régua) e `motivos_espelho` **4** (retenção pela célula), com três IDs em dois campos. A regravação desses campos é esperada no apply. São fontes distintas da regra da cauda, e a causa do movimento em cada ID fica [nao verificado]. `fora_c4_delta.out:1–119` `app/ponto/services/fechamento.py:408` `app/ponto/services/fechamento.py:1264` `app/folha/causas.py:28` `app/folha/export.py:1437`

## 05/12 12:06 · sessao b276a462ca4f · RAMO2-B-EM-TURNO-QUE-CRUZA · leitura · origem=Code

RESUMO: achado 1 | proximo: cruzar a sonda com os carimbos pre-apply | onde: app/docs/RELATO.md:950  
leis lidas: L-085 app/docs/LEIS.md:117, L-097 app/docs/LEIS.md:115, L-099 app/docs/LEIS.md:122, L-113 app/docs/LEIS.md:155

O código permite que o `FechamentoMensal` aberto fique defasado. O cron diário de pré-fechamento grava pauta do DP, e o recálculo dos valores roda por ato do DP ou por evento do colaborador. Isso explica **como** os 48 casos puderam chegar ao apply com valores diferentes. O melhor indício de **qual mudança** entrou no apply é o trio de HE de feriado, compatível com um pouso anterior à RAMO2-B. O dono por colaborador segue [nao verificado]. `app/config/crons.py:405–406`, `app/config/crons.py:1158–1165`, `app/folha/management/commands/pre_fechamento.py:53–61`, `app/ponto/services/fechamento.py:1984–2006`, `app/docs/RELATO.md:18430`, `app/docs/RELATO.md:950`

## Classificação por classe

| Classe | Leitura dos 48 |
|---|---|
| **1. FM defasado** | Mecanismo plausível para as três famílias de números. Projetar de novo depende de um ato ou evento que alcance aquele colaborador e aquela competência. Algumas alterações de insumo só invalidam o carimbo. A idade do FM de cada ID imediatamente antes do apply está [nao verificado]. `app/ponto/services/fechamento.py:1804–1820`, `app/ponto/services/fechamento.py:1836–1844`, `app/ponto/services/fechamento.py:1984–2006` |
| **2. Cadastro ou célula posterior** | **21** mudaram `dias_previstos` ou `minutos_previstos` e **7** mudaram `minutos_abonados`. A primeira hipótese é comparar célula, vínculo e cobertura de ausência para os 21, e criação, aprovação, edição ou retirada de cobertura para os 7. Nos IDs **215, 935 e 975**, a pista é turno, trabalhado ou DSR. O dono **CADASTRO**, **BATIDA** ou **ESTRUTURA** depende do fato por dia. [nao verificado] `fora_c4_delta.out:1`, `app/ponto/services/fechamento.py:778–830`, `app/ponto/services/fechamento.py:1207–1228`, `app/ponto/management/commands/e6_oraculo.py:53–70` |
| **3. Regra de código anterior incorporada no apply** | **18** têm delta igual em `horas_extras`, `horas_extras_100` e `horas_extras_100_feriado`. São **17 quedas** e **uma alta**, no **82 (+6,51 h)**. O **1050** também está entre os 21 de previsto. Para as quedas, o candidato mais forte é **FERIADO-SEM-LIMITE-DO-SUPRIMIDO**. O código soma a mesma dobra nas três rubricas e o DIFF anterior registra quedas desse mesmo trio na 11. A alta do 82 precisa de explicação própria. O nexo por ID e o dono **ESTRUTURA** para cada caso estão [nao verificado]. `fora_c4_delta.out:1`, `app/ponto/services/fechamento.py:1113–1132`, `app/ponto/services/dia_pago.py:139–157`, `app/docs/RELATO.md:18430`, `app/docs/RELATO.md:18602` |

### Quem grava o FM aberto

- **Ato do DP.** O botão **Recalcular** e o comando com `--apply` chamam `recalcular_fechamento_mes`. O escritor cria o FM faltante com `status='aberto'` e, no ramo aberto, grava os valores com `derivado_em`. Aprovação e reabertura têm operações próprias para o status. `app/ponto/views.py:1258–1284`, `app/ponto/management/commands/recalcular_fechamento.py:117–133`, `app/ponto/services/fechamento.py:1094–1097`, `app/ponto/services/fechamento.py:1274–1288`, `app/ponto/services/fechamento.py:1488–1519`
- **Evento.** A porta da batida, a edição ou regeneração de célula com recálculo, a decisão de HE e a validação de folga ou disputa podem chamar o escritor para **um colaborador na competência do fato**, normalmente no `on_commit`. Os signals de batida e ausência têm caminhos de recomputação de turno e julgamento do dia. A porta de ausência, quando muda um insumo da folha, invalida a projeção, zerando `derivado_em` e atualizando `atualizado_em`. A regeneração de frota também tem caminho com `recalculo=False`. `app/ponto/registro_batida.py:175–201`, `app/ponto/portas/celula.py:495–510`, `app/ponto/portas/celula.py:675–701`, `app/ponto/portas/he.py:249–250`, `app/chamados/services/validacao.py:641–642`, `app/chamados/services/validacao.py:812–814`, `app/ponto/services/fechamento.py:1984–2028`, `app/ponto/signals.py:19–36`, `app/ponto/signals.py:136–157`, `app/ponto/services/ausencia.py:154–195`, `app/ponto/services/fechamento.py:1840–1844`, `app/escala/services/cadastro_tipo.py:344–356`
- **Cron.** A agenda da cópia registra `pre_fechamento --apply` às **05:25**, que grava pauta. `lavrar_retrato_folha` grava `RetratoFolha`, e `projecoes_vencidas` conta projeções vencidas. `recalcular_fechamento` está explicitamente fora da agenda. Os comentários da porta de evento mencionam um cron de recuperação, mas a agenda da cópia não dá base para esperar um recálculo diário de frota. Crontab efetivamente instalado e execuções em produção [nao verificado]. `app/config/crons.py:405–406`, `app/folha/management/commands/pre_fechamento.py:53–61`, `app/folha/management/commands/lavrar_retrato_folha.py:62–79`, `app/config/crons.py:1158–1165`, `app/config/crons.py:1174–1184`, `app/ponto/services/fechamento.py:2022–2028`

### O que fecharia o dono por colaborador

- **Célula e vínculo.** Na janela de apuração da empresa, cruzar `CelulaDia.data`, `origem`, `editada_em`, `gerada_em` e `regenerada_em` com `trabalha`, `dna_anterior`, `dna` e `escala_geradora_id`. Conferir a vigência e a âncora do vínculo no dia que moveu. Um carimbo posterior localiza a alteração. A comparação do dia e da rubrica é que demonstra seu efeito. `app/ponto/janelas.py:21–32`, `app/ponto/janelas.py:65–68`, `app/escala/models.py:871–876`, `app/escala/models.py:985–988`, `app/escala/models.py:1692–1743`, `app/ponto/services/fechamento.py:797–805`
- **Abono e afastamento.** Em `ponto.Ausencia`, cruzar `data`/`data_fim`, `tipo`, `status`, `minutos`, `hora_ini`/`hora_fim` e `criado_em`, `aprovada_em`, `atualizado_em`. A folha considera as aprovadas, e o catálogo identifica os tipos abonáveis. O afastamento usado pelo ponto vem de `Ausencia`, inclusive `afastamento_inss`. `ferias.Afastamento` tem `data_inicio`, `data_retorno_real`, `criado_em` e `atualizado_em` próprios. Para DSR ou turno, conferir também `Justificativa.data_turno` e `aprovada_em`, e `Batida.criado_em` e `retratada_em`. `app/ponto/models.py:683–686`, `app/ponto/models.py:746–774`, `app/ponto/models.py:812–827`, `app/ponto/turnos.py:2548–2572`, `app/ponto/turnos.py:2781–2802`, `app/ferias/models.py:510–525`, `app/ponto/models.py:139–147`, `app/ponto/models.py:163–183`, `app/ponto/models.py:68–82`
- **Feriado.** A data do `core.Feriado` é a do feriado. O instante da mudança vem de `LogAuditoria.criado_em`, com `modelo='Feriado'`, `objeto_id`, `acao`, `valor_antes` e `valor_depois` nos atos da tela. Cruzar data e abrangência com o local do vínculo **naquele dia**. O signal regenera células futuras com `recalculo=False`. `app/core/models.py:5–28`, `app/core/models.py:285–307`, `app/core/views_config.py:59–94`, `app/core/views_config.py:184–200`, `app/core/feriados.py:135–166`, `app/core/signals.py:28–43`, `app/ponto/services/cadastro_futuro.py:63–89`

### Pousos anteriores ao apply

O `git log --first-parent --since=2026-11-26 HEAD -- app/ponto app/folha` falhou porque a cópia está sem metadados Git. O histórico completo por caminho e a posição de cada pouso em relação à última derivação individual estão [nao verificado]. [nao verificado]

- **`03e430f59` — FERIADO-SEM-LIMITE-DO-SUPRIMIDO.** É o candidato principal para as quedas nas três rubricas. O RELATO registra o deploy e um DIFF da 11 com **17 casos da empresa 2 (-17,89 h)** e **4 da empresa 3 (-4,24 h)**. O padrão bate, e os totais e sinais do anexo diferem. A ligação exige cruzar ID e dia, usando os mesmos insumos antes e depois do pouso. `app/docs/RELATO.md:19401`, `app/docs/RELATO.md:18430`, `app/docs/RELATO.md:18602–18603`, `fora_c4_delta.out:1`
- **`b81fa076e` — FERIADO-L097-MOTOR.** Mudou o tratamento de HE de feriado e é relevante para a investigação. A L-097 registra impacto medido na **10** e **zero na 11 e na 12** naquele DIFF. `app/docs/RELATO.md:18708`, `app/docs/LEIS.md:115`
- **`54f9b267e` — RAMO2-HERANCA-VAO.** Pouso anterior à RAMO2-B que mexe na atribuição do par ao dia da jornada. Pode entrar na comparação de feriado ou DSR. O efeito sobre estes 48 está [nao verificado]. A versão recente **c23** de ABONO aparece aprovada e aguardando a inteira de pouso, com falhas registradas depois. O deploy dela até o apply está [nao verificado]. `app/docs/RELATO.md:20540`, `app/ponto/motor_calculo_v2.py:2629–2638`, `app/docs/RELATO.md:460–461`, `app/docs/RELATO.md:1295–1296`

## Sonda Python para `bin/sonda_leitura.sh`

O apply sobrescreve `derivado_em` e toca `atualizado_em` nos FMs que recalcula. `criado_em` é a criação da linha. Em banco pós-apply, os carimbos vivos respondem sobre o que aconteceu **depois** deles. Para investigar o intervalo anterior ao apply, use uma foto pré-apply que preserve os carimbos ou preencha `PRE` com a derivação anterior por ID e o limite temporal verificado. O RELATO registra `snap.PRE.out`, mas seu conteúdo está [nao verificado]. A foto JSON padrão do comando contém rubricas e omite os carimbos. `app/ponto/models.py:456–482`, `app/ponto/services/fechamento.py:1281–1288`, `app/ponto/services/fechamento.py:1304–1333`, `app/docs/RELATO.md:948–949`, `app/ponto/management/commands/recalcular_fechamento.py:54–70`, `app/ponto/management/commands/aplicar_09_corte_b.py:71–78`

A sonda imprime uma linha TSV por ID. As seis colunas iniciais são **ID**, **FM atualizado**, **FM criado**, **FM derivado**, **maior regeneração na janela** e **base usada**. Depois vêm dois blocos de seis colunas, o primeiro após a base usada e o segundo após `atualizado_em`. Cada bloco traz **maior regeneração**, **células editadas**, **abonos criados**, **abonos com aprovação posterior**, **afastamentos criados em `ponto.Ausencia`** e **afastamentos criados em `ferias.Afastamento`**. As datas saem em microssegundos Unix. `-1` significa carimbo ausente ou comparação indisponível. Os registros atuais preservam a última regeneração da célula, e o recorte `PRE` sobre dados atuais não recupera versões sobrescritas ou linhas removidas. `app/escala/models.py:1713–1743`, `app/ponto/models.py:481–482`, `app/ponto/models.py:823–827`, `app/ferias/models.py:510–525`

O Python está inline. A sintaxe e o conjunto de 48 IDs únicos foram conferidos em memória. Execução com ORM e banco [nao verificado]. O wrapper tem preparação e trilha próprias, por isso fica para o ambiente de sonda. `bin/sonda_leitura.sh:115–164`, `bin/sonda_leitura.sh:191–193`, `bin/sonda_leitura.sh:235–251`

```python
from datetime import datetime

from django.db import connection, transaction
from django.db.models import Max, Q

from escala.models import CelulaDia
from ferias.models import Afastamento
from ponto.janelas import janela_fechamento
from ponto.models import Ausencia, FechamentoMensal
from ponto.turnos import TIPOS_AFASTADO, _q_cobertura

ALVOS = {
    2: (
        207, 212, 215, 236, 243, 263, 346, 384, 389, 398, 399, 473, 493,
        583, 610, 617, 618, 622, 696, 822, 826, 884, 889, 918, 921, 928,
        933, 935, 961, 962, 975, 978, 991, 993, 994, 1015, 1023, 1046, 1050,
    ),
    3: (82, 89, 114, 145, 638, 909, 1022, 1024),
    4: (38,),
}

# Opcional, somente com carimbos recuperados da foto anterior ao apply.
# colab_id -> (derivado_em ISO com fuso, limite PRE ISO com fuso).
PRE = {}


def unix_us(instante):
    return -1 if instante is None else round(instante.timestamp() * 1_000_000)


def depois(campo, base, limite):
    filtro = {f"{campo}__gt": base}
    if limite is not None:
        filtro[f"{campo}__lte"] = limite
    return filtro


def medir(celulas, abonos, afast_ponto, afast_ferias, base, limite=None):
    if base is None:
        return (-1,) * 6
    criadas = depois("criado_em", base, limite)
    max_reg = celulas.filter(
        **depois("regenerada_em", base, limite)
    ).aggregate(maximo=Max("regenerada_em"))["maximo"]
    return (
        unix_us(max_reg),
        celulas.filter(origem="editada", **depois("editada_em", base, limite)).count(),
        abonos.filter(**criadas).count(),
        abonos.filter(status="aprovada", **depois("aprovada_em", base, limite)).count(),
        afast_ponto.filter(**criadas).count(),
        afast_ferias.filter(**criadas).count(),
    )


with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

    ids = [cid for grupo in ALVOS.values() for cid in grupo]
    fechamentos = {
        cid: (criado, atualizado, derivado)
        for cid, criado, atualizado, derivado in FechamentoMensal.objects.filter(
            mes=11, ano=2026, colaborador_id__in=ids
        ).order_by().values_list(
            "colaborador_id", "criado_em", "atualizado_em", "derivado_em"
        )
    }
    tipos_abono = tuple(Ausencia.TIPOS_PAGOS)

    for empresa, grupo in ALVOS.items():
        inicio, fim = janela_fechamento(11, 2026, empresa)
        cobertura = _q_cobertura(inicio, fim)
        for cid in grupo:
            criado, atualizado, derivado = fechamentos.get(cid, (None, None, None))
            celulas = CelulaDia.objects.filter(colaborador_id=cid, data__range=(inicio, fim))
            ausencias = Ausencia.objects.filter(cobertura, colaborador_id=cid)
            abonos = ausencias.filter(tipo__in=tipos_abono)
            afast_ponto = ausencias.filter(tipo__in=TIPOS_AFASTADO)
            afast_ferias = Afastamento.objects.filter(
                Q(data_retorno_real__isnull=True) | Q(data_retorno_real__gt=inicio),
                colaborador_id=cid, data_inicio__lte=fim,
            )
            max_reg = celulas.aggregate(maximo=Max("regenerada_em"))["maximo"]
            insumos = (celulas, abonos, afast_ponto, afast_ferias)
            base, limite = derivado, None
            if cid in PRE:
                base, limite = map(datetime.fromisoformat, PRE[cid])
            print(
                cid, unix_us(atualizado), unix_us(criado), unix_us(derivado),
                unix_us(max_reg), unix_us(base),
                *medir(*insumos, base, limite),
                *medir(*insumos, atualizado),
                sep="\t",
            )

print("FIM-DA-SONDA")
```

## 05/12 12:06 · sessao f6fdc5f930a9 · CRON-NAO-CABE-SOMBRA-87-MIN · construtor · origem=Code

A c7 descarta `option_string` em `_` na origem e preserva a assinatura de `argparse.Action`, inclusive chamadas por palavra-chave. O repositório já usa `_` para descarte explícito. [Correção](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-120158/app/core/management/commands/crons.py:24) · [Precedente](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-120158/app/relatorios/tests/test_lote_erro_diz_que_e_erro.py:133)

**RED e mutante.** O contrato existente acusou `unused variable 'option_string'` com rc 3 na `inteira_c6`. O mutante remove a linha `_ = option_string` e recompõe o arquivo da base byte a byte. A execução com Vulture na cura e no mutante fica pendente para o Code. [Log do RED](/home/ronald/saas-hasner/logs/CRON-NAO-CABE-SOMBRA-87-MIN/inteira_c6/suite.log:8017) · [Registro do mutante](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-120158/app/r.md:7)

**Checagem local.** O contrato parou na importação de `django.test`. O Ruff 0.17.4 disponível localmente passou, e a checagem isolada com `argparse` preservou sete cenários e a chamada por palavra-chave. [Resultado local](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-120158/app/r.md:8) [nao verificado]

Pela leitura, o diff da obra fica fora do caminho do smoke de clique que falhou no subprocesso do Chromium. O `r.md` registra essa análise, os dois vermelhos do diagrama e a linha LEI-AKITA. [Relatório da c7](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-120158/app/r.md:1)

## 05/12 11:52 · sessao 863968018ecf · RAMO2-B-EM-TURNO-QUE-CRUZA · sonda · origem=Code

RESUMO: verde | proximo: conferir critérios do apply de 11/2026 | onde: app/ponto/services/fechamento.py:38  
leis lidas: L-097 (app/docs/LEIS.md:115), L-092 (app/docs/LEIS.md:125), L-113 × DINHEIRO 2 (app/docs/LEIS.md:156), DINHEIRO itens 1 e 2 (.claude/skills/dinheiro-e-exportacao/SKILL.md:20 e :30).

O conteúdo de `r.md` segue nesta resposta, conforme a restrição de somente leitura. A execução em PROD, o schema efetivo `juliani` e a transação `READ ONLY` ficam [nao verificado].

### JSON fornecido, na íntegra

```json
{"empresas": {"1": {"competencia_fechada": 0, "exportacao_dominio": {"entregue_k6": 0, "nao_invalidadas": 0, "sha256_dos_hashes": "4f53cda18c2baa0c0354bb5f9a3ecbe5ed12ab4d8e11ba873c2f11161202b945"}, "fechamento_mensal": {"por_status": {"aberto": 3, "aprovado": 0, "exportado": 0, "outros": 0}, "total": 3}}, "2": {"competencia_fechada": 0, "exportacao_dominio": {"entregue_k6": 0, "nao_invalidadas": 0, "sha256_dos_hashes": "4f53cda18c2baa0c0354bb5f9a3ecbe5ed12ab4d8e11ba873c2f11161202b945"}, "fechamento_mensal": {"por_status": {"aberto": 479, "aprovado": 0, "exportado": 0, "outros": 0}, "total": 479}}, "3": {"competencia_fechada": 0, "exportacao_dominio": {"entregue_k6": 0, "nao_invalidadas": 0, "sha256_dos_hashes": "4f53cda18c2baa0c0354bb5f9a3ecbe5ed12ab4d8e11ba873c2f11161202b945"}, "fechamento_mensal": {"por_status": {"aberto": 116, "aprovado": 0, "exportado": 0, "outros": 0}, "total": 116}}, "4": {"competencia_fechada": 0, "exportacao_dominio": {"entregue_k6": 0, "nao_invalidadas": 0, "sha256_dos_hashes": "4f53cda18c2baa0c0354bb5f9a3ecbe5ed12ab4d8e11ba873c2f11161202b945"}, "fechamento_mensal": {"por_status": {"aberto": 23, "aprovado": 0, "exportado": 0, "outros": 0}, "total": 23}}}, "guarda_competencia": 0}
```

### Competência 11/2026 por empresa

Valores transcritos do JSON fornecido. Conferência independente em PROD [nao verificado].

| Empresa | `entregue_k6` | `ExportacaoDominio` não invalidadas | `FechamentoMensal` aberto | aprovado | exportado | outros | total | `competencia_fechada` |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 0 | 0 | 3 | 0 | 0 | 0 | 3 | 0 |
| 2 | 0 | 0 | 479 | 0 | 0 | 0 | 479 | 0 |
| 3 | 0 | 0 | 116 | 0 | 0 | 0 | 116 | 0 |
| 4 | 0 | 0 | 23 | 0 | 0 | 0 | 23 | 0 |

O K6 verifica se há uma exportação vigente e válida. O JSON traz `entregue_k6 = 0` nas quatro empresas. Na cópia, `GUARDA_COMPETENCIA` contém somente a entrada de 09/2026. `app/folha/export.py:693`, `app/ponto/services/fechamento.py:38`

nenhuma entregue

## 05/12 11:48 · sessao 44ca9eee54d0 · RAMO2-B-EM-TURNO-QUE-CRUZA · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: medir 11/2026 em PROD nas empresas 1–4 | onde: app/docs/BACKLOG.md:2271  
leis lidas: DINHEIRO 1–2 (`.claude/skills/dinheiro-e-exportacao/SKILL.md:15–39`), L-092 (`app/docs/LEIS.md:125`), L-110 (`app/docs/LEIS.md:136`), L-113 (`app/docs/LEIS.md:155–156`), ESPELHO-ONLINE (`app/docs/CORTES.md:662`).

O pouso de `60b7c7c0a` em 05/12 está comprovado, com deploy às 11:40:41 e smoke HTTP 200. O BACKLOG mantém **apply 11 + reversão + prova de frota** pendentes para o PRONTO. [pouso/r.rc:1](/home/ronald/saas-hasner/logs/RAMO2-B-EM-TURNO-QUE-CRUZA/pouso/r.rc:1) · `app/docs/RELATO.md:939` · `app/docs/BACKLOG.md:2271`

## 1. Sonda `sonda_comp11.py`

Na cópia fornecida, `GUARDA_COMPETENCIA` tem apenas a chave `(9, 2026)`. A sonda confere a chave `(11, 2026)` na árvore carregada pelo executor. As contagens atuais de PROD estão [nao verificado]. `app/ponto/services/fechamento.py:38–52` · `bin/sonda_leitura.sh:226–240`

A saída da sonda traz um JSON com as quatro empresas, inclusive grupos vazios. `nao_invalidadas` conta linhas com `invalidada_em` nulo. `entregue_k6` informa se há TXT vigente segundo o juiz da entrega. O SHA-256 resume a lista ordenada dos hashes armazenados. O mensal sai pelo campo `status`, com `competencia_fechada` pela regra da tranca. `app/folha/models.py:75–99,192–226` · `app/folha/export.py:661–699` · `app/ponto/models.py:401–413` · `app/colaboradores/models.py:321` · `app/ponto/services/fechamento.py:1643–1650`

Invocação na raiz operacional, com o arquivo pertencente ao chamador: `bash bin/sonda_leitura.sh logs/RAMO2-B-EM-TURNO-QUE-CRUZA/apply11_dossie/sonda_comp11.py`. O envelope seleciona `juliani`; ele próprio regrava a credencial e registra a execução. Nesta leitura, validei a sintaxe em memória e entrego o script em texto. Execução no Django e em PROD [nao verificado]. `bin/sonda_leitura.sh:54–59,84–90,115–143,235–251`

```python
import json
from hashlib import sha256

from django.db import connection, transaction
from django.db.models import Count, Q

from folha.export import competencia_entregue
from folha.models import ExportacaoDominio, anotar_vigencia
from ponto.models import FechamentoMensal
from ponto.services.fechamento import GUARDA_COMPETENCIA, competencia_trancada


MES, ANO = 11, 2026
EMPRESAS = (1, 2, 3, 4)
ESTADOS = ("aberto", "aprovado", "exportado")

if connection.schema_name != "juliani" or connection.in_atomic_block:
    raise SystemExit("Sonda exige schema juliani e transacao propria.")

resultado = {
    "guarda_competencia": int((MES, ANO) in GUARDA_COMPETENCIA),
    "empresas": {},
}

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

    exportacoes_por_empresa = {empresa_id: [] for empresa_id in EMPRESAS}
    exportacoes = list(
        ExportacaoDominio.objects
        .filter(mes=MES, ano=ANO, empresa_id__in=EMPRESAS)
        .only("empresa", "mes", "ano", "invalidada_em", "hash_sha256")
        .order_by()
    )
    for registro in anotar_vigencia(exportacoes):
        exportacoes_por_empresa[registro.empresa_id].append(registro)

    linhas_fm = (
        FechamentoMensal.objects
        .filter(mes=MES, ano=ANO, colaborador__empresa_id__in=EMPRESAS)
        .order_by()
        .values("colaborador__empresa_id")
        .annotate(
            total=Count("pk"),
            **{estado: Count("pk", filter=Q(status=estado)) for estado in ESTADOS},
        )
    )
    fm_por_empresa = {linha["colaborador__empresa_id"]: linha for linha in linhas_fm}

    for empresa_id in EMPRESAS:
        registros = exportacoes_por_empresa[empresa_id]
        hashes = sorted(
            registro.hash_sha256 for registro in registros
            if registro.invalidada_em is None
        )
        hashes_serializados = json.dumps(hashes, separators=(",", ":")).encode("utf-8")

        fm = fm_por_empresa.get(empresa_id, {})
        total_fm = fm.get("total", 0)
        por_status = {estado: fm.get(estado, 0) for estado in ESTADOS}
        por_status["outros"] = total_fm - sum(por_status.values())

        resultado["empresas"][empresa_id] = {
            "exportacao_dominio": {
                "nao_invalidadas": len(hashes),
                "sha256_dos_hashes": sha256(hashes_serializados).hexdigest(),
                "entregue_k6": int(
                    competencia_entregue(empresa_id, MES, ANO, exportacoes=registros)
                ),
            },
            "fechamento_mensal": {"total": total_fm, "por_status": por_status},
            "competencia_fechada": int(competencia_trancada(empresa_id, MES, ANO)),
        }

print(json.dumps(resultado, sort_keys=True))
```

## 2. Rito do apply 11

**Se nenhuma das quatro empresas tiver a 11 entregue**, o ato é pré-aprovado pelo DINHEIRO 1. Gere antes, em `logs/`, o snapshot de reversão por colaborador e campo para a 11 e os hashes das competências exportadas do escopo. Use a porta `recalcular_fechamento --mes 11 --ano 2026 --empresa <id> --apply` por empresa. Colha a foto posterior, prove a igualdade dos hashes das exportadas e publique a prova de frota inteira no RELATO no mesmo marco. Registre `aplicado, revise` em PENDENTES. Se o DIFF surpreender antes do ato, registre `PAROU: <motivo>`. A porta de reversão dos campos do mensal é `restaurar_fechamento`, com motivo. `.claude/skills/dinheiro-e-exportacao/SKILL.md:20–24` · `app/ponto/management/commands/recalcular_fechamento.py:74–88,127–133` · `app/ponto/services/fechamento.py:1523–1567` · `app/docs/RELATO.md:19419–19426`

**Se alguma empresa tiver a 11 entregue e a competência estiver fora da guarda**, a L-113 dá a via de recálculo genérica. Para o ato de frota desta obra, publique antes no RELATO o DIFF da 11 contra o gravado, com o efeito da RAMO2 e o delta esperado do apply. Aguarde o **`!` próprio** para o escopo exportado. Após o ato autorizado, registre a trilha e leve ao DP os dois números, pago e devido. O fluxo ESPELHO-ONLINE manda a lista em Pauta DP, sem TXT de reposição, e prevê `git revert` como volta do código. Se houver reemissão de TXT, a L-113 preserva a versão anterior. `app/docs/LEIS.md:155–156` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–33` · `app/docs/PROMPTS.md:3532` · [apply11_dossie/q.md:2](/home/ronald/saas-hasner/logs/RAMO2-B-EM-TURNO-QUE-CRUZA/apply11_dossie/q.md:2) · `app/docs/CORTES.md:662`

**Se a sonda encontrar entrega e linha na guarda**, vale a via da L-092. O gravado fica protegido do recálculo genérico e eventual mudança exige `!`, DIFF anterior, reversão, prova posterior e a porta `REGEN-EM-EXPORTADA`. `app/docs/LEIS.md:125,156` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:33–39`

### Precedente FERIADO-UM-JUIZ

O recibo do precedente marcou **4/4 empresas com rc 0 e hashes iguais**. Naquele ato, a 11 tinha zero `ExportacaoDominio`. [apply11/apply11.rc:1](/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/apply11/apply11.rc:1) · `app/docs/RELATO.md:19421–19424`

| Arquivo em `logs/FERIADO-UM-JUIZ/` | Reuso para a RAMO2-B |
| --- | --- |
| `apply11/apply11.sh` | Reusar a sequência hash PRE → porta por empresa → hash POS → foto da frota. Trocar obra, pasta, motivo e aval. Fazer qualquer falha por empresa ou divergência de hash sair com rc diferente de zero. O molde grava `rc=0` fixo na última linha. [apply11.sh:4](/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/apply11/apply11.sh:4) · [apply11.sh:15](/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/apply11/apply11.sh:15) |
| `apply11/hash.py`, `hash.PRE.out`, `hash.POS.out` | Reusar o cálculo e o formato da prova. Descobrir as exportadas no momento do ato, pois o molde fixa 06–10, e emitir apenas contagens e hashes. Gerar PRE e POS novos. [hash.py:8](/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/apply11/hash.py:8) · [hash.py:13](/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/apply11/hash.py:13) |
| `pouso/rev/snap.py`, `pouso/rev/reversao_antes_deploy_1135.out`, `apply11/snap.POS.out` | Reusar o formato da foto por colaborador e campo, tomando PRE imediatamente antes do apply e POS depois. Na RAMO2-B, a foto da 11 cobre as empresas 1–4. O molde cobre só 2–4 e também fotografa a 12. [snap.py:5](/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/pouso/rev/snap.py:5) · [apply11.sh:11](/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/apply11/apply11.sh:11) |
| `apply11/prova_frota11.py`, `apply11/prova_frota11.out`, `d3/diff/compara.tsv` | Reusar o comparador e o formato de prova, com rubricas e critérios da RAMO2-B. Confrontar efetivamente o observado com o delta esperado. O script do precedente carrega `d3` e depois calcula a saída só a partir das fotos. A tabela do d3 distingue efeito do código de delta contra o gravado. [prova_frota11.py:7](/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/apply11/prova_frota11.py:7) · [prova_frota11.py:14](/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/apply11/prova_frota11.py:14) · `app/docs/RELATO.md:19409–19416,19424` |

`padrao=CQRS com projecoes reconstruiveis` no apply e `padrao=Shadow mode / Parallel run` na medição. `app/docs/GLOSSARIO.md:22,25` · `app/docs/PLANO-PADROES.md:28–34`

## 3. DIFF de frota e DiaPago

**Sim.** Os dois arquivos do achado 1 do `final_c3` existem e foram colhidos na sombra com `rc=par:0 compara:0`, comparando `c9e7cf39c` com `4d9fbd6e1` no c4. [final_c3/laudo.md:2](/home/ronald/saas-hasner/logs/RAMO2-B-EM-TURNO-QUE-CRUZA/final_c3/laudo.md:2) · [diff_frota_c4/r.rc:1](/home/ronald/saas-hasner/logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diff_frota_c4/r.rc:1) · [diapago_frota_c4/r.rc:1](/home/ronald/saas-hasner/logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diapago_frota_c4/r.rc:1) · `app/docs/RELATO.md:957`

- **Frota** — [`logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diff_frota_c4/comparacao.txt:142`](/home/ronald/saas-hasner/logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diff_frota_c4/comparacao.txt:142) é a entrada da 11. As entradas da 10 e da 12 estão nas linhas `1` e `299`.
- **DiaPago** — [`logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diapago_frota_c4/comparacao.txt:2`](/home/ronald/saas-hasner/logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diapago_frota_c4/comparacao.txt:2) é a entrada da 11. As entradas da 10 e da 12 estão nas linhas `1` e `3`.

O `APROVA-DIFF` do c7 identifica a árvore de pouso `0bf220e16`. A publicação do DIFF contra o gravado atual para um eventual **apply 11 exportado** segue [nao verificado]. [final_c7/laudo.md:3](/home/ronald/saas-hasner/logs/RAMO2-B-EM-TURNO-QUE-CRUZA/final_c7/laudo.md:3) · [final_c7/laudo.md:9](/home/ronald/saas-hasner/logs/RAMO2-B-EM-TURNO-QUE-CRUZA/final_c7/laudo.md:9) · `app/docs/LEIS.md:156`

## 05/12 11:47 · sessao e1992366be2b · - · - · origem=Ronald (tmux)

- A obra pousou em `60b7c7c0a`, com deploy às 11:40:41. O BACKLOG ainda registra APPLY 11, reversão e frota como pendentes do PRONTO, embora o `PROXIMO.md` diga “obra fechada”. `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/pouso/r.rc:1`, `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/PROXIMO.md:2-3`, `app/docs/BACKLOG.md:2271`.
- **11 não exportada** — DINHEIRO 1 pré-aprova a relavratura pela porta. Gerar reversão por colaborador e campo antes, conferir hashes antes e depois das exportadas e publicar a prova da frota inteira no RELATO no mesmo marco. Registrar `aplicado, revise` em PENDENTES, com a frase de reversão. Se a medida surpreender, registrar `PAROU: <motivo>`. `.claude/skills/dinheiro-e-exportacao/SKILL.md:18-24`, `.claude/skills/paradas-e-avais/SKILL.md:42-46`.
- **11 exportada sem guarda** — L-113 permite o caminho genérico com trilha, DIFF de impacto publicado antes do ato de frota e aviso ao DP com os dois números. O aval do pouso proíbe o apply exportado neste ato, portanto precisa de `!` próprio. Guardar o TXT anterior intacto. A skill também registra ESPELHO-ONLINE, com lista do ato em Pauta DP sem TXT de reposição automático. Se houver reemissão autorizada, o novo TXT substitui mantendo o anterior. `app/docs/PROMPTS.md:3532`, `app/docs/LEIS.md:155-156`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:25-36`.
- **11 exportada com guarda, se o cadastro mudar** — L-092 e DINHEIRO 2 exigem `!` e REGEN-EM-EXPORTADA, com DIFF antes, reversão, trilha, hashes e prova depois. Nesta cópia a guarda só tem 09/2026. `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-39`, `app/ponto/services/fechamento.py:38-52`.

**Precedente físico**, em `/home/ronald/saas-hasner/logs/FERIADO-UM-JUIZ/`:

- `apply11/apply11.sh:4-15` dá o molde da porta por empresa 1–4, hash antes e depois e foto posterior. Trocar aval, commit, escopo e saída. A linha 15 imprime `rc=0` mesmo que os hashes difiram ou alguma empresa falhe, condições que precisam ser efetivamente conferidas no ato.
- `apply11/hash.py:8-17` dá o molde do hash dos fechamentos e do histórico de exportações. Atualizar o universo das exportadas e emitir só contagens e hashes. `pouso/rev/snap.py:5-15` dá o molde da reversão, que precisa ser refeita para as empresas e o escopo da RAMO2.
- `apply11/prova_frota11.py:5-32` e `apply11/prova_frota11.out:1` dão o molde da comparação das duas fotos por empresa e rubrica. O script carrega `d3/diff/compara.tsv:1`, mas não usa o conteúdo carregado para aferir o delta observado. Na RAMO2, conferir explicitamente contra o DIFF e registrar entradas e saídas do universo. `app/docs/RELATO.md:19407-19426` registra a execução, os três comprovantes e a reversão do precedente.

**DIFF existente.** O achado de `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/final_c3/laudo.md:2` foi medido na sombra em `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diff_frota_c4/comparacao.txt:1`, `:142`, `:299` e `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diapago_frota_c4/comparacao.txt:1-3`. Os dois `r.rc:1` dão sucesso na comparação `c9e7cf39c` × `4d9fbd6e1`. Houve drill e classificação por motor na revisão posterior, e o final c7 conferiu que a recomposição manteve os 40 arquivos da c6. Um DIFF integral refeito contra a árvore pousada está [nao verificado]. `app/docs/RELATO.md:709`, `:725`, `:732`, `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/final_c7/laudo.md:3-9`.

`padrao=Backfill / Reprocessing` para o apply. `app/docs/GLOSSARIO.md:24`. O wrapper configura a credencial e grava trilha, enquanto executa o Python como `leitor` no schema `juliani`. Por isso, a sonda pode ser entregue como código somente leitura sem invocar o wrapper na cópia. `bin/sonda_leitura.sh:115-143`, `:235-250`.

## 05/12 11:47 · sessao 9a0cf0073c07 · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code registrar o commit e verificar as provas | onde: app/r.md:14  
leis lidas: L-005, L-070, L-123, L-126 e RED-CERTO, com referências em [r.md](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-114210/app/r.md:2). [nao verificado]

O dublê da F8 agora resolve funções e constantes literais sob demanda pela fonte AST. Assim, usa `_PAR_DO_INTERVALO` e `_batidas_na_janela_do_plantio` reais e preserva os dublês explícitos. O padrão é **Architecture Conformance Test**. [Carregador](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-114210/app/chamados/tests/e4_apoio.py:23) · [Glossário](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-114210/app/docs/GLOSSARIO.md:15) [nao verificado]

- **Prova local.** `BackfillPortaC3Test` deu `Ran 41 tests` e `OK`. As 87 asserções são idênticas às da base. Os dois módulos adjacentes deram `Ran 59 tests` e `OK`. [r.md](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-114210/app/r.md:8) [nao verificado]
- **Mutante.** Omiti em memória somente a injeção de `_PAR_DO_INTERVALO`. Voltaram a `ERROR` `test_RED_hora_em_outubro_barra_janela_de_setembro_antes_da_batida` e `test_RED_previa_da_batida_le_o_dia_civil_do_juiz`, ambos por `NameError` em `materializacao.py:703`. A classe rodou os 41 testes com exatamente esses dois erros. [r.md](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-114210/app/r.md:9) [nao verificado]

**Commit e SHA40 pendentes.** O diretório Git da cópia fica na árvore viva, fora de `app/` e `bin/`. O diff está na cópia, com a mensagem solicitada registrada para o Code. [r.md](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-114210/app/r.md:14) [nao verificado]

## 05/12 11:46 · sessao 9db59693478b · - · - · origem=Ronald (tmux)

O DIFF de frota e o de DiaPago existem na raiz operacional `/home/ronald/saas-hasner`. Os dois passaram na sombra, com `rc=par:0 compara:0`, comparando `c9e7cf39c` com `4d9fbd6e1`. `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diff_frota_c4/r.rc:1`, `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diapago_frota_c4/r.rc:1`.

- Frota 10/11/12 em `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diff_frota_c4/comparacao.txt:1`, `:142`, `:299`.
- DiaPago 10/11/12 em `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diapago_frota_c4/comparacao.txt:1`, `:2`, `:3`.
- O achado original está em `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/final_c3/laudo.md:2`. O `APROVA-DIFF` do c7 tem por escopo a árvore de pouso `0bf220e16`, conforme `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/final_c7/laudo.md:3` e `:9`. Publicação do DIFF de impacto para o apply 11 sobre o gravado atual [nao verificado].
- Merge `60b7c7c0a`, rc 0 e deploy às 11:40:41 em `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/pouso/r.rc:1`, com smoke 200 em `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/PROXIMO.md:2`. O aval veda o apply em competência exportada e o dossiê reproduz a exigência do `!` próprio. `app/docs/PROMPTS.md:3532`, `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/apply11_dossie/q.md:2`.
- Padrões exatos `Shadow mode / Parallel run` para a sombra e `CQRS com projecoes reconstruiveis` para o apply. `app/docs/GLOSSARIO.md:22`, `app/docs/GLOSSARIO.md:25`, `app/docs/PLANO-PADROES.md:33`.
- Na árvore fornecida, `GUARDA_COMPETENCIA` contém apenas `(9, 2026)`. A leitura live por `bin/sonda_leitura.sh` deve ficar para execução autorizada, pois o wrapper regrava env, reaplica papel/grants e acrescenta uma linha de trilha. `app/ponto/services/fechamento.py:38–52`, `bin/sonda_leitura.sh:115–143`, `:153–181`, `:245–251`.

## 05/12 11:45 · sessao 4b282eb8c52c · - · - · origem=Ronald (tmux)

A sonda deve usar o tenant `juliani` já selecionado pelo envelope e imprimir as quatro empresas, preenchendo com zero os grupos sem registros. A execução fica para a sessão autorizada, pois o envelope reescreve o arquivo da credencial, usa um temporário e acrescenta uma linha à trilha. Os números atuais de produção estão [nao verificado]. `bin/sonda_leitura.sh:121-134`, `bin/sonda_leitura.sh:216-219`, `bin/sonda_leitura.sh:235-251`, `bin/codex_pergunta.sh:21-25`.

- `ExportacaoDominio` admite censo por empresa com `invalidada_em IS NULL` e lista de `hash_sha256`. O juiz `competencia_entregue` deve dar, separadamente, a marca `0/1` usada para o rito. Ele consulta a versão mais recente e depois verifica se foi invalidada. É possível fornecer ao juiz registros pré-anotados com os campos estritamente necessários, sem ler `conteudo`, nome de arquivo ou usuário. `app/folha/models.py:75-99`, `app/folha/models.py:192-226`, `app/folha/export.py:661-699`.
- `FechamentoMensal` agrupa por `colaborador__empresa_id` e pelo `status`, cujas opções são `aberto`, `aprovado` e `exportado`. Para informar se a competência está fechada, o juiz da tranca é `competencia_trancada`. `app/ponto/models.py:401-413`, `app/colaboradores/models.py:321`, `app/ponto/services/fechamento.py:1643-1650`, `app/ponto/services/fechamento.py:1705-1711`.
- A marca numérica `int((11, 2026) in GUARDA_COMPETENCIA)` responde à pergunta sobre a linha da guarda. Nesta árvore a única chave cadastrada é `(9, 2026)`. `app/ponto/services/fechamento.py:38-52`.
- O precedente mediu zero exportações para a 11 na data daquele ato. A menção a 11 exportada sem guarda na E4C-F8 pertence à verificação de uma volta de construção. `app/docs/RELATO.md:19423`, `app/docs/RELATO.md:20265`, `app/docs/RELATO.md:20276`.
- Termos exatos aplicáveis: `projection rebuild / read model replay` para reconstrução e `Shadow mode / Parallel run` para a sombra. `app/docs/PLANO-PADROES.md:28-34`, `app/docs/GLOSSARIO.md:22`.

## 05/12 11:40 · sessao 6244e8668742 · E4C-F8-FILA-POS-POUSO · leitura · origem=Code

RESUMO: vermelho 3 | proximo: ajustar o dublê da F8 e repetir a inteira_pouso na pista3 | onde: app/chamados/tests/test_e4_backfill_porta_c3.py:610  
leis lidas: LEI-AKITA 1, 2, 5 e 8 (`CLAUDE.md:11`, `CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:29`), L-123 (`app/docs/PLANO-PADROES.md:61`), L-128 (`app/docs/PLANO-PADROES.md:97`).

**1. `test_RED_hora_em_outubro_barra_janela_de_setembro_antes_da_batida`**

**Causa — composição E4C-F8 × RESOLVER-F1.** O traceback termina em `RuntimeError: 1 dia(s) recusado(s) por erro` na primeira chamada com `hora=True`. Reproduzi em memória o `NameError: name '_PAR_DO_INTERVALO' is not defined` em `app/chamados/services/materializacao.py:703`. O dublê carrega o corpo da função por AST e deixa a constante fora do namespace. O backfill captura a exceção do dia e lança a recusa agregada. `app/chamados/tests/test_e4_backfill_porta_c3.py:722`, `app/chamados/tests/test_e4_backfill_porta_c3.py:610`, `app/chamados/tests/e4_apoio.py:14`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:562`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:658`.

**Cura na F8.** Carregar em `mat` a constante canônica de `app/chamados/services/materializacao.py:137` e incluir a função real `_batidas_na_janela_do_plantio` na lista de funções carregadas. Ao suprir só a constante, o teste chegou ao controle `guardar=False` e revelou o segundo `NameError`, na consulta de reuso. Preservar as asserções do veto antes da batida e do plantio com a guarda desligada. Padrão **Architecture Conformance Test**. `app/chamados/tests/test_e4_backfill_porta_c3.py:610`, `app/chamados/tests/test_e4_backfill_porta_c3.py:620`, `app/chamados/tests/test_e4_backfill_porta_c3.py:725`, `app/chamados/tests/test_e4_backfill_porta_c3.py:727`, `app/chamados/services/materializacao.py:998`, `app/chamados/services/materializacao.py:1513`, `app/docs/GLOSSARIO.md:15`.

**2. `test_RED_previa_da_batida_le_o_dia_civil_do_juiz`**

**Causa — mesma composição.** O traceback traz `RuntimeError: 1 dia(s) recusado(s) por erro` em `hora=True`, antes de `assert_called_once_with`. Na reprodução, o mesmo `NameError` interrompeu a derivação do instante, antes da chamada ao juiz do dia civil. A injeção da constante canônica no dublê bastou para este teste passar com a asserção original. A linha a curar é `app/chamados/tests/test_e4_backfill_porta_c3.py:610`, da F8, pelo mesmo **Architecture Conformance Test**. `app/chamados/tests/test_e4_backfill_porta_c3.py:732`, `app/chamados/tests/test_e4_backfill_porta_c3.py:733`, `app/chamados/services/materializacao.py:703`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:193`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:199`, `app/docs/GLOSSARIO.md:15`.

**Cruzamento dos dois erros.** O arquivo é `app/chamados/services/materializacao.py`. O RELATO associa os REDs de `hora` à E4C-F8 c6 `7a9ef36014a031a78c75e3be3f58cf6d227fb235` e a leitura do dia civil à c8 `32c1f7226`. No outro lado, registra a RESOLVER-F1 c1 `93cc1068d` com os casos de pausa fixa e batida retratada, ambos exercitados no materializador. A atribuição dos hunks exatos aos commits da árvore `03da34472` fica [nao verificado]. Com as duas dependências supridas apenas em memória, passaram os **41 testes** de `BackfillPortaC3Test`. O resultado da inteira após a cura fica [nao verificado]. `app/docs/RELATO.md:20301`, `app/docs/RELATO.md:20311`, `app/docs/RELATO.md:20350`, `app/docs/RELATO.md:19588`, `app/ponto/tests/test_resolver_f1a.py:355`, `app/ponto/tests/test_resolver_f1a.py:490`, `app/chamados/tests/test_e4_backfill_porta_c3.py:42`.

**3. `test_MORDE_excecao_na_medicao`**

**Causa — ambiente/infra da medição Chromium.** O Python recebeu `AssertionError: 1 != 0` do processo Node. O stderr contém `Error: Chromium encerrou (0)` e erros de conexão ao socket `/run/dbus/system_bus_socket`. A falha ocorreu em `_mede`, antes de `_confere_medidas`, onde o teste esperava a exceção simulada. O RELATO registra o mesmo teste com a mesma assinatura em outra árvore e uma repetição verde no mesmo SHA. O motivo do encerramento do Chromium nesta rodada e o nexo causal com D-Bus ficam [nao verificado]. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:764`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:767`, `app/core/tests/smoke_feriado_chromium.js:41`, `app/docs/RELATO.md:20453`, `app/docs/RELATO.md:20470`.

| Teste | Causa | Arquivo:linha da prova | [nao verificado]
|---|---|---|
| `test_RED_hora_em_outubro_barra_janela_de_setembro_antes_da_batida` | Composição E4C-F8 × RESOLVER-F1, dependências ausentes no dublê | `app/chamados/tests/test_e4_backfill_porta_c3.py:722`, `app/chamados/services/materializacao.py:703`, `app/chamados/services/materializacao.py:1513` |
| `test_RED_previa_da_batida_le_o_dia_civil_do_juiz` | Composição E4C-F8 × RESOLVER-F1, constante ausente no dublê | `app/chamados/tests/test_e4_backfill_porta_c3.py:732`, `app/chamados/services/materializacao.py:703` |
| `test_MORDE_excecao_na_medicao` | Ambiente/infra, subprocesso de medição Chromium | `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574`, `app/core/tests/smoke_feriado_chromium.js:41` |

**Contador == 3**

## 05/12 11:37 · sessao de3a0b8ff25c · CRON-NAO-CABE-SOMBRA-87-MIN · construtor · origem=Code

O placar agora usa `config.crons.deslocamento`. O teste confirmou os horários do cartório para as empresas 2, 3 e 4 em **06:27, 06:42 e 06:47**. No HEAD, a soma de um inteiro com a tupla levantava `TypeError`. [Cura](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/core/management/commands/pipeline_placar.py:47) · [RED observado](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/r.md:11) [nao verificado]

Os **62 casos locais passaram**, incluindo o B6. Os cinco mutantes caíram pelas asserções esperadas: zerar o deslocamento no placar, recalculá-lo sem chamar o juiz, zerar o retorno da tupla, ignorar o índice no passo inteiro e trocar o padrão de 2 por 0. [Mutantes e resultados](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/r.md:13)

O wrapper aceitou os rótulos em `--seco`. A execução integrada pelo Code segue pendente, incluindo `test_fio_mudo_placar` e os dois testes de registro de comandos no Django. O relatório reúne o censo de leitores, os horários antigos na documentação e a linha LEI-AKITA. [Execução e pendências](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/r.md:19) · [Censo e LEI-AKITA](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-064142/app/r.md:25) [nao verificado]

## 05/12 11:37 · sessao 0d7a92a265ba · CRON-15-FIM-B-0512-1102 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: decidir o alcance do aval sobre os crons fixos sem dependencia da sombra | onde: app/config/crons.py:240
leis lidas: DOSSIE-ANTES-DO-CONSTRUTOR (.claude/skills/fila-e-dossie/SKILL.md:32), lampada 4a e CORRENTE SEM MINUTO (.claude/skills/crons-e-tabuleiro/SKILL.md:11,25), GATE TEMPORAL / L-078 (app/docs/LEIS.md:105), B6 (app/chamados/tests/test_contract_crons.py:200,229,291,364), L-002, L-007, L-020, L-061, L-117, L-123 (app/docs/LEIS.md:60,65,71,95,138,144), PARADA 5 (.claude/skills/paradas-e-avais/SKILL.md:35), LEI-SO-QUANDO-NOVA (CLAUDE.md:183)

## 1. Mapa da cópia

- **Sombra às 00:13.** A entrada `RAW` deriva o início com piso `00:13`, vizinho `calcular_metricas` às `03:20` e `cedo=True`. O derivador arredonda a duração para cima, reserva 120 s antes do vizinho e só devolve o piso se couber. Com os 5.188 s do JSON, o fim orçado é `01:39:28` e a conta arredondada com tolerância fecha às `01:42`. A nota da trilha A que calcula `04:05 + 87 + 2` diverge da entrada executável. (`app/config/crons.py:187–188,239–240,265–301,373–375,423–432`; `app/config/crons_duracao.json:81`)
- **Execução.** O envelope `cron_run.sh sombra.sh -` roda `sombra.sh --refazer --dump-agora && sombra.sh --bloco`. O primeiro processo tira dumps frescos de `juliani` e `public`, restaura no banco lateral, mascara e mede divergência. O segundo lê `manage.py crons sombra` e ensaia os comandos em sequência. Cada invocação pega a trava existente da sombra, com padrão de 1.800 s para adquirir a trava. (`app/config/crons.py:373–375,1562–1569,1960–1967`; `bin/sombra.sh:327–351,393–431,454–484,504–520,568–583`; `bin/sombra_trava.sh:15–35`)
- **Noturno às 05:03.** `eval/noturno.py` é outro `RAW`, com piso `04:06`, vizinho literal `05:35` e duração de 1.800 s. A conta é `05:35 − 02 − 30`. O eval tem execução própria e a declaração registra que ele prescinde do dump, da sombra e do banco do dia. (`app/config/crons.py:265–301,610–628`; `app/config/crons_duracao.json:56`)

## 2. Corrente existente

| Ponto | Comportamento observado na fonte |
|---|---|
| Declaração e disparo | `ENC` mora em `ENCADEADOS`, sem minuto próprio. `gatilho` seleciona o carimbo esperado e ordena a travessia. `depende=` declara as dependências do DAG e pode listar outros comandos. O shell espera os arquivos do `gatilho`. `linhas()` anexa `; encadeado.sh --corrente <raiz>` à linha de cada empresa da raiz `C`. `manage.py crons corrente` entrega a lista ordenada e o log de cada elo. (`app/config/crons.py:41–59,1907–1950,1960–1989`; `app/core/management/commands/crons.py:37–43`; `bin/encadeado.sh:84–90`) |
| Espera e deduplicação | Cada elo captura o dia civil do host, disputa um `flock` por comando, verifica seu próprio `cmd.-.<dia>` e aguarda todos os carimbos requeridos, consultando a cada 10 s. O primeiro elo do cartório espera `2,3,4`; elos globais esperam `-`. Teto padrão de 900 s desde o começo da espera. `lavrar_he_pendente` declara 1.800 s. (`app/config/crons.py:17,41,1592–1597,1641–1643,1942–1949`; `bin/encadeado.sh:71–97`) |
| Falha e alarme | Com elo invocado e carimbo ausente, ele deixa o comando sem rodar, grava `ALARME` em `logs/encadeado/<cmd>.log` e sai 2. O runner da corrente registra o retorno e segue percorrendo. Raiz que nunca dispara deixa a corrente sem invocação e, portanto, sem alarme próprio de espera. Erro de execução de comando envelopado, com RC diferente de 0 e 2, aciona `cron_quebrado` para a pauta de TI. Leitor operacional do log de timeout do ENC [nao verificado]. (`bin/encadeado.sh:40–68,84–104`; `app/config/crons.py:1976–1989`; `bin/cron_run.sh:27–38`; `app/core/management/commands/cron_quebrado.py:21–38`) |
| Raiz sombra | Hoje `corrente('sombra.sh')` é vazia. Adicionar apenas `ENC(..., gatilho='sombra.sh')` deixaria dois furos: o ramo `RAW` sai antes do despacho e `_por_empresa_da_raiz()` procura só `cmd`. No ensaio, `bloco_da_manha()` exclui o `RAW` e só encaixa elos cujo gatilho já está no bloco. Migrar apenas as declarações tiraria `pre_fechamento` e `health_crawl` da cobertura atual do ensaio. (`app/config/crons.py:1592–1881,1899–1904,1942–1949,1960–1989,1993–2037`) |

## 3. Censo de horários e dependências

| Escritor ou leitor | O que usa |
|---|---|
| `app/config/crons.py` e crontab | A fonte declara `pre_fechamento --apply` às `05:35` e `health_crawl` às `05:37`. O eval repete `05:35` como vizinho literal. `crons.sh check` compara o render com o host. `install` é o escritor do crontab. (`app/config/crons.py:427–432,625–628,1960–1989`; `bin/crons.sh:18–30`) |
| Selos e `orcamento_cron` | O selo do pré-fechamento procura a entrada diretamente em `CRONS` e exige `--apply`. Os selos de estágio, DAG, sobreposição, derivação e cobertura leem a agenda ou o bloco ensaiado. `orcamento_cron.disparos_diarios()` lê `linhas()` para obter início e fim orçados, inclusive dos RAWs e de cada disparo por empresa. (`app/folha/tests/test_pre_fechamento.py:60–64`; `app/chamados/tests/test_contract_crons.py:63–105,209–216,229–311,385–422`; `app/chamados/tests/test_cron_longo_sai_da_medida.py:65–106`; `app/config/orcamento_cron.py:6–37`) |
| Medidor e `pipeline_placar` | `cron_run.sh` escreve início, fim, duração e RC no JSONL. `crons_duracao.py` lê a agenda instalada para filtrar amostras e escreve o JSON de duração, com p95 de 7 dias × 1,5 e piso de 30 s. O placar calcula frequência e último minuto de `CRONS`, agrupa corrida pelo **dia do início**, usa 30 min para acusar ausência e classifica corridas de elos como `ORFAO` quando seus nomes saem de `CRONS`. (`bin/cron_run.sh:5–13`; `bin/crons_duracao.py:28–63,81–119`; `app/config/crons.py:2396–2424`; `app/core/management/commands/pipeline_placar.py:9–15,39–51,61–81,110–137`) |
| Documentação e diagrama | `CRONS.md` mostra `04:53` e `05:30` e omite o pré-fechamento nessa lista. `INFRA.md` ainda cita pré às `05:25`. O diagrama conserva `05:25`/`05:30`. O gerador lê a declaração, imprime `apos <gatilho>` para ENC e hoje só desenha arestas cujas duas pontas estão entre os nós que reconhece. (`app/docs/CRONS.md:7–11,25–29`; `app/docs/INFRA.md:46–53`; `app/docs/ARQUITETURA.mmd:22–23`; `app/core/management/commands/gerar_diagrama.py:161–205`; `app/core/tests/test_selo_diagrama_do_codigo.py:32–47`) |
| `deploy.sh` e `placar_code.sh` | `deploy.sh --conferir` pula o portão e confere migrations. A publicação normal e o reload de cópia exigem `sombra.sh --conferir`. O reload agendado das `03:30` fica fora desse portão pelo fluxo atual. `placar_code.sh` conta linhas do diff de `crons.sh check` e, separadamente, mede `sombra_nao_verde_hoje` pela mesma conferência do ensaio. (`bin/deploy.sh:63–65,124–126,151–168,185–200,238–240`; `app/config/crons.py:349–350`; `bin/placar_code.sh:33–39,151–161,558`) |

**Quem depende de fato.** A leitura das 89 entradas de `CRONS` e 16 de `ENCADEADOS` encontrou zero arestas de horário ou de dado declaradas via `gatilho`/`depende` saindo de `sombra.sh`, `pre_fechamento` ou `health_crawl`. Os dois alvos da trilha B ganham ordem pelo aval. Hoje, `pre_fechamento` consulta bloqueios do dia e grava pautas do DP por empresa ativa. `health_crawl` percorre HTTP de `saas_core` e cria sessões no DB. Nenhum dos dois lê o carimbo. `calcular_metricas` é vizinho de orçamento, com `depende=()`. O rodapé das `05:45` e a abertura da grade às `05:47` têm ordem de estágio própria. (`app/config/crons.py:338–339,423–452,1588–1896`; `app/folha/management/commands/pre_fechamento.py:41–61,85–112`; `app/core/management/commands/health_crawl.py:21–47,78–89`)

**Consumidores efetivos do OK.** Publicação normal e reload de cópia, portão da raia de dinheiro, DIFFs de folha e janelas de HE, e a medição `sombra_nao_verde_hoje` do Code. Os DIFFs também conferem cobertura. A corrente matinal de produção que já existe parte de `processar_cartorio` e usa a lavra dele como insumo. (`bin/deploy.sh:151–168`; `bin/trava.sh:40–53`; `bin/simular_folha.sh:61–73`; `bin/diff_janela_he_total.sh:15–22`; `bin/placar_code.sh:151–161`; `app/config/crons.py:1588–1603,1713–1721,1850–1879`)

## 4. Contrato de entrada

- **Prova de OK.** A autoridade existente é `.sombra_stamp` na raiz, com `SOMBRA_DIA=YYYYMMDD` do dia civil e `SOMBRA_STATUS=OK`. A conferência também exige resposta positiva de `juliani.django_migrations` no banco lateral. A unidade é **um estado de ensaio do tenant `juliani` por dia**, compartilhado, sem chave por empresa nem por tentativa. Nos envelopes, `-` representa a corrida global. O host usa `date` local. O fuso efetivo do host está [nao verificado]. (`bin/sombra.sh:67–97,327–337,423–431,526–565`; `app/config/crons.py:16–19,1566–1569`; `bin/deploy.sh:151–166`)
- **O outro carimbo.** `logs/fim/sombra.sh.-.<YYYYMMDD>` contém o timestamp do encerramento do envelope e nasce com RC 0 ou 2, pela data da conclusão. `--bloco` pode gravar `FALHOU` e retornar 0 pelo `echo` final. Uma falha de escrita do stamp também pode chegar a esse `echo`. Logo, a existência do arquivo de fim libera um ENC genérico, inclusive nesses casos. Com falta de carimbo, um ENC invocado espera até o teto e alarma. (`bin/sombra.sh:526–540`; `bin/cron_run.sh:11–25`; `bin/encadeado.sh:81–104`)
- **Leis herdadas.** A lâmpada 4a e L-002/L-061 mandam o consumidor ler o fato lavrado. O GATE TEMPORAL e a CORRENTE SEM MINUTO dão o mecanismo de espera por arquivo. B6.1 mantém o elo declarado, B6.2 verifica ordem e orçamento dos fixos, e B6.3 vigia a execução declarada. A folga de medição de 1,5, os 120 s da derivação e o teto de espera do ENC são grandezas distintas. (`.claude/skills/crons-e-tabuleiro/SKILL.md:11–27`; `app/docs/LEIS.md:60,95,105`; `app/chamados/tests/test_contract_crons.py:200–216,229–311,364–382`; `bin/crons_duracao.py:28–33`; `app/config/crons.py:41,187–188`)
- **Ausência observável.** O placar do Code detecta falta de verde quando consultado. O `pipeline_placar` deveria acusar um fixo ausente, mas a função `esperados(2026-12-05)` da cópia reproduziu `TypeError` em `int + tuple` ao ler `passo` por empresa, antes de julgar as corridas. A autoridade existente para esse cálculo é `deslocamento()`. (`bin/placar_code.sh:151–157`; `app/core/management/commands/pipeline_placar.py:39–50,110–132`; `app/config/crons.py:514,655,1572–1578`)

## 5. Matriz RED

Casos descritos para o construtor. Execução dos REDs [nao verificado]. O precedente de espera, carimbo e teto do ENC está em `bin/tests/test_furo_encadeado_ao_cartorio.sh:45–76`.

| Caso | Asserção que deve morder |
|---|---|
| **1. OK cedo** | Com verde válido em D e término antes de `05:35`, os dois alvos ficam elegíveis pelo término. Cada um roda uma vez, inclusive sob despacho repetido no mesmo dia. O RED pega a espera residual por `05:35`/`05:37` e a duplicação. (`app/config/crons.py:427–432`; `bin/sombra.sh:542–565`; `bin/encadeado.sh:73–89`) |
| **2. OK tarde** | Com os antigos minutos já passados, zero elos antes do OK de D e uma corrida por elo depois do OK. Rodar antes do fato ou perder o disparo porque passou do minuto são os vermelhos. A travessia do vizinho fixo `03:20` é a pergunta 1. (`app/config/crons.py:239–240,287–301,427–432`; `bin/encadeado.sh:84–104`) |
| **3. Falhou** | `SOMBRA_STATUS=FALHOU` com RC 0 e arquivo genérico presente deve deixar zero elos. Provar também falha real sem carimbo e repetição em D com OK antigo: esse arquivo pode sobreviver a um `--refazer` que falhe cedo e, sozinho, não prova o desfecho da nova tentativa. (`bin/sombra.sh:327–349,427–431,526–565`; `bin/cron_run.sh:19–25`; `bin/encadeado.sh:84–94`) |
| **4. Não rodou** | Sem corrida e com carimbo ausente ou só de D−1, zero elos. Se a corrente for invocada, provar timeout e alarme existentes. Se a raiz jamais disparar, provar a ausência pelo vigia do verde, pois o ENC sequer recebeu chamada. (`bin/encadeado.sh:71–97`; `app/config/crons.py:1976–1989`; `bin/sombra.sh:542–565`; `bin/placar_code.sh:151–157`) |
| **5. Dois dias** | OK próprio em D e D+1 permite uma corrida por elo em cada dia. Se um bloco iniciado em D terminar em D+1, o envelope pode gravar fim em D+1 enquanto o stamp ainda diz D. Se a virada ocorrer entre `--refazer` e `--bloco`, o bloco recusa o dia divergente. Em ambos, só o OK válido de D+1 autoriza os elos de D+1. (`bin/sombra.sh:81–83,427–431,454–456,526–565`; `bin/cron_run.sh:22–25`; `app/config/crons.py:373–375`; `bin/encadeado.sh:73–89`) |

## 6. Arquivos tocados × obra em voo

- **Interseção informada com `CRON-NAO-CABE-SOMBRA-87-MIN`** em `app/config/crons.py` e `app/core/management/commands/pipeline_placar.py`. A cópia confirma o `c3` na agenda e o defeito do placar com `passo` em tupla. O diff vivo da outra raia está [nao verificado]. A regra de raias usa arquivo em comum como critério de coordenação. (`app/config/crons.py:424,633,702,731,749,793`; `app/core/management/commands/pipeline_placar.py:39–50`; `.claude/skills/raias-e-pouso/SKILL.md:36–38`)
- **Superfície a acertar no desenho** inclui despacho de raiz RAW, leitura do OK, manutenção dos dois comandos no ensaio, expectativa e observabilidade no placar, selos e consultas geradas. O selo de cobertura atual percorre os fixos de `CRONS` e, sozinho, deixaria passar o sumiço dos dois novos elos do ensaio. (`app/config/crons.py:1899–1904,1960–2037`; `bin/sombra.sh:542–565`; `app/core/management/commands/pipeline_placar.py:39–51,110–137`; `app/chamados/tests/test_contract_crons.py:385–422`; `app/docs/CRONS.md:7–11`)

## 7. Perguntas de lei

**1. O aval de eliminar o corredor autoriza serializar também os crons fixos independentes com a sombra?** Tirar os minutos dos dois alvos deixa a sombra com `00:13 → 03:20`. Com a tolerância vigente, o derivador recusa acima de 185 min arredondados. B6 também veda sobreposição de disparos fixos. É preciso definir quais fixos independentes podem ficar sujeitos à espera ou à ausência do OK. Escolher um minuto para `calcular_metricas` segue sendo decisão técnica e deixaria outra borda finita. (`app/config/crons.py:187–188,239–240,287–301,423–432`; `app/chamados/tests/test_contract_crons.py:291–311`; `.claude/skills/paradas-e-avais/SKILL.md:35–41`)

- **Lampada 4a, L-002, L-007 e L-061** — não responde porque indicam quem lavra e como se lê o fato, sem definir quais rotinas independentes devem esperá-lo. (`.claude/skills/crons-e-tabuleiro/SKILL.md:11–15`; `app/docs/LEIS.md:60,65,95`)
- **Célula soberana / L-020** — não responde porque governa dia e marcos de trabalho, sem reger a agenda do ensaio. (`app/docs/LEIS.md:71`)
- **GATE TEMPORAL / L-078 e CORRENTE SEM MINUTO** — não responde porque governam a espera de quem já é dependente. O `gatilho` precisa estar declarado. (`app/docs/LEIS.md:105`; `.claude/skills/crons-e-tabuleiro/SKILL.md:18–27`; `app/config/crons.py:1930–1949`)
- **B6** — não responde porque reprova a sobreposição e dispensa o minuto do elo declarado, sem autorizar a conversão dos fixos independentes em elos. (`app/chamados/tests/test_contract_crons.py:255–275,291–311`)
- **Cortes anteriores e PARADA 5** — não responde porque tratam custo na origem, cobertura, minuto e encaixe. A virada anterior preservou um corredor. O aval desta trilha manda disparar pelo OK e identifica expressamente o pré-fechamento. O alcance sobre os fixos independentes segue sem lista autorizada [nao verificado]. (`app/docs/CORTES.md:493`; `app/docs/PROMPTS.md:1313,1614,3467`; `app/docs/RELATO.md:611–613`; `.claude/skills/paradas-e-avais/SKILL.md:35–41`; `CLAUDE.md:177–187`)

## 8. Padrão

`padrao=Event-driven architecture` — termo exato do glossário para disparar pelo término. `lampada` é o alias exato para ler o sinal persistido que autoriza o elo. (`app/docs/GLOSSARIO.md:13,16`; `app/docs/PLANO-PADROES.md:53–62`)

Verificação de leitura sobre a cópia: render, corrente, orçamento, composição do bloco e reprodução isolada de `esperados()`. Crontab instalado, carimbos reais e estado da raia em voo [nao verificado]. (`app/config/crons.py:1907–2041`; `app/config/orcamento_cron.py:26–37`; `app/core/management/commands/pipeline_placar.py:39–51`)

## 05/12 11:36 · sessao 7c175a047a70 · - · - · origem=Ronald (tmux)

### Censo da cópia

- `app/config/crons.py:373-375,423-432,625-628` declara a sombra às **00:13**, `calcular_metricas` às **03:20**, o eval `noturno.py` às **05:03**, `pre_fechamento --apply` às **05:35** e `health_crawl` às **05:37**. O recálculo somente leitura de `disparos_diarios()` encontrou fim orçado da sombra às 01:39:28, sem sobreposições entre os fixos e sem arestas `depende` ou `gatilho` ligadas a sombra, pré-fechamento ou crawler. A nota das 05:34 em `app/config/crons.py:427-432` descreve o corredor antigo das 04:05. O vizinho efetivo da sombra continua sendo `calcular_metricas`, por encaixe. [app/config/crons.py:224-240] [app/config/crons.py:265-301] [app/config/crons.py:1885-1950] [app/config/orcamento_cron.py:26-37] [app/config/crons_duracao.json:36,56,60,81]
- `noturno.py` tem um leitor do horário do pré-fechamento por literal duplicado, `vizinho='05:35'`. O eval roda o próprio harness e juiz, com independência da sombra e do dump. `pre_fechamento` escreve Pauta do DP por empresa ativa, com o dia local. `health_crawl` sonda HTTP e cria sessão no banco do processo. Os dois entram no encadeamento por autorização do aval, sem dependência de dados observada no código atual. [app/config/crons.py:611-628] [app/folha/management/commands/pre_fechamento.py:36-61,85-112] [app/core/management/commands/health_crawl.py:21-47,78-88]
- Quem consome o verde efetivamente hoje é o deploy que publica código, a trava da raia dinheiro, os DIFFs de folha e o placar Code. O comando `bin/deploy.sh --conferir` pula os portões e sai após a leitura de migrações. O portão do deploy que publica chama `bin/sombra.sh --conferir`. O `--reload-agendado` das 03:30 dispõe de isenção já existente para o ensaio. [bin/deploy.sh:63-65,121-169,238-246] [app/config/crons.py:349-350] [bin/trava.sh:40-53,57-73] [bin/simular_folha.sh:61-73] [bin/diff_janela_he_total.sh:15-22] [bin/placar_code.sh:152-161,558]
- Os demais marcos da manhã têm dependências próprias. `calcular_metricas` é o primeiro vizinho de capacidade, `tickets_rodape` é RAW às 05:45, `lavrar_foto_folgas` abre a grade após a madrugada, `gerar_celulas` lê a foto e `termometro_regua` e `tripwire_celulas` dependem do gerador. `pipeline_placar` às 07:47 depende do auditor e observa corridas pelo JSONL. Nenhum desses é elo declarado da sombra. [app/config/crons.py:239-240,338-339,423-426,442-455,793] [app/core/management/commands/pipeline_placar.py:9-15,39-81,110-137]

### Escritores, leitores e conflito

| Sítio | Papel e impacto |
|---|---|
| Horário e crontab | `app/config/crons.py:29-38,429-432,1960-1990,2040-2041` declara e renderiza. `bin/crons.sh:14-30` compara o render ao instalado e escreve o crontab somente em `install`. `bin/placar_code.sh:33-39` consome o diff, e só conta linhas `>` e `<`. |
| B6 e medição | `bin/cron_run.sh:5-13` escreve a corrida. `bin/crons_duracao.py:40-63,74-96,113-119` filtra pelos minutos instalados, mede p95 × 1,5 e regrava o JSON. ENC conta em qualquer minuto pela regra atual. `app/config/orcamento_cron.py:6-37` usa o nome do runner, empresa e duração para obter os disparos fixos. `app/chamados/tests/test_contract_crons.py:87-105,229-311,337-361` sela ordem, DAG e sobreposição. [app/config/crons.py:2396-2424] [app/core/tests/test_contract_crons_duracao_horario.py:34-48] |
| Ensaio | O cálculo somente leitura encontrou 82 entradas no bloco, incluindo pré-fechamento e crawler. Migrá-los diretamente para `ENC(..., 'sombra.sh')` apaga ambos do ensaio atual porque a raiz RAW fica fora do bloco e `_fim` fica vazio. `linhas()` também pula o gancho `--corrente` para RAW, e `corrente()` só encontra raiz via campo `cmd`. [app/config/crons.py:1899-1904,1942-1949,1963-1967,1987-1988,1993-2037] [app/core/management/commands/crons.py:44-48] [bin/sombra.sh:472-512] |
| Selos e mapas | `app/folha/tests/test_pre_fechamento.py:60-64` lê `CRONS` diretamente e perderia o pré-fechamento migrado. O selo de cobertura do ensaio só cobra os fixos declarados hoje. `gerar_diagrama.py` imprime `apos <gatilho>` para ENC, mas exclui RAW dos nós, de modo que a aresta da sombra também sumiria. `CRONS.md` e o diagrama salvo têm horários antigos. [app/chamados/tests/test_contract_crons.py:385-422] [app/core/management/commands/gerar_diagrama.py:163-205] [app/docs/CRONS.md:7-16,25-28,65] [app/docs/ARQUITETURA.mmd:19-23,73] |
| `pipeline_placar` | Só lê `CRONS` e julga o dia pelo início da corrida. Elo migrado cairia como `ORFAO`, e copiar para ele `ultimo + 30` inventaria minuto. A cópia já contém um defeito independente, reproduzido ao avaliar em memória as funções puras do arquivo: `esperados(2026-12-05)` lança `TypeError` em `int + tuple`, porque usa `i * passo` e os passos de geofence e cartório são tuplas. A autoridade para isso já existe em `deslocamento`. [app/core/management/commands/pipeline_placar.py:9-15,39-51,61-81,110-137] [app/config/crons.py:514,655,1572-1578] |

A sobreposição com a obra em voo é `app/config/crons.py` e `app/core/management/commands/pipeline_placar.py` conforme o pedido. A cópia mostra os ajustes c3/c6 no primeiro e a falha de leitura de `passo` no segundo. O diff vivo da outra raia e a situação instalada em produção ficam [nao verificado]. [app/config/crons.py:424-426,512-514,633-641,702-704,731,749] [app/core/management/commands/pipeline_placar.py:39-51] [app/docs/RELATO.md:19074-19080,19138]

_10654 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
