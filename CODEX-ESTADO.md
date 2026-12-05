# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 22:30** · publicado em **04/12/2026 22:32** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 22:30 · sessao ed86803193e4 · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

A c29 está na cópia. O selo voltou ao perímetro Chromium/vigia, o `intake` e os 83 caminhos fora do perímetro voltaram à base, e o prompt passou a usar a mesma unidade que o vigia encerra. O inventário tem 46 arquivos de perímetro. [Relato e inventário](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:5) · [Mensagem da c29](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/msg_c29.txt:1) [nao verificado]

Os mutantes foram rejeitados por asserção:

- **Selo.** Ampliar a seleção para toda fonte ou voltar a acusar imports ordinários gerou acusações indevidas. Suprimir reexportações fez o selo perder um lançamento indireto. [RED do selo](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:16)
- **Restaurações.** Repor a lista de módulos da c28 fez o `intake` rejeitar um destino novo declarado em `INTENCOES`. Repor cada arquivo c28 restaurado, inclusive o `exec` do OS6, quebrou a comparação com a base. [RED das restaurações](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:17)
- **Prompt e moldes.** Repor `setsid nohup` quebrou a prova da unidade compartilhada. Reintroduzir `exec 8<` em cada molde fez o respectivo teste detectar o descritor aberto. [REDs de host](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:18) [nao verificado]
- **Vigia.** Apagar o relato da falha em `cgroup.kill` fez o teste detectar o silêncio na abertura e na escrita. Apagar o relato de cada ramo da passada, um por vez, fez falhar o caso correspondente. [REDs do vigia](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:20) [nao verificado]

Passaram 90 testes locais de selo e vigia e 2 testes de host. A verificação local usou `unittest.TestCase` no lugar de `SimpleTestCase` apenas no processo de teste, pois `django.test` estava indisponível. Suite inteira, Chromium/Node, systemd real e aprovação do opus final seguem **[nao verificado]**. [Verificação e pendências](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:23) [nao verificado]

## 04/12 22:24 · sessao 6f5c49aad454 · RAMO2-B-EM-TURNO-QUE-CRUZA · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: executar a suite com Django e medir os DIFFs de frota e DiaPago | onde: app/core/tests/test_medida_turno_do_par.py:115  
leis lidas: LEI-AKITA (CLAUDE.md:11, CLAUDE.md:22, CLAUDE.md:29, CLAUDE.md:59), zonas invioláveis (CLAUDE.md:118), L-097 (app/docs/LEIS.md:115), L-085 (app/docs/LEIS.md:117), L-126 (app/docs/LEIS.md:147), RED-CERTO (app/docs/PROMPTS.md:3258, app/docs/PROMPTS.md:3265), escopo do Partido (app/docs/PROMPTS.md:3087).

### Recomposição

Resolvi os cinco blocos do conflito por união. A varredura de `app/` encontrou zero marcadores. A mensagem de commit está em [app/msg_c4.txt](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/msg_c4.txt:1). Nenhum commit foi feito. [app/core/tests/test_medida_turno_do_par.py:115, app/msg_c4.txt:3]

| Bloco | Resultado da união |
|---|---|
| Contadores | A queda de B1 já medida na main foi preservada, e a porta de exportação retirou mais um item. `app/core/tests/test_medida_turno_do_par.py:18` e `:115` |
| Portas do motor e API | As duas portas e a herança ficaram nas linhas medidas da cópia. As duas ocorrências da API ficaram nas linhas trazidas pela main. `app/core/tests/test_medida_turno_do_par.py:252` |
| Exportação, oráculo e competência | `folha/porta_export.py::medir` saiu de B1 e entrou em `B2_menos_B1`. O oráculo ficou nas linhas do delta, e `competencia_fechada` ficou na linha da main. `app/core/tests/test_medida_turno_do_par.py:286` e `:423` |
| Motor | O registro mantém as saídas de B1 trazidas pela HERANCA no Comercial e no Partido, e atualiza as ocorrências da pontualidade e da atribuição mensal. `app/core/tests/test_medida_turno_do_par.py:300` |
| Relatórios e ocorrências nomeadas | A main prevaleceu nas identidades de relatórios. As três ocorrências nomeadas foram medidas novamente no motor recomposto. `app/core/tests/test_medida_turno_do_par.py:340` |

Executei `core.medida_turno_do_par.censo('.')` a partir de `app/`, a mesma função usada pelo selo. Em 787 arquivos, a c4 mediu **9 pareadores, 74 derivações de dia, A1=6, A2=15, B1=71 e B2=190**, com **3 ocorrências nomeadas**, **47 funções na composição** e zero ilegíveis. O censo da main `aa0fc4cf2`, executado sobre os fontes do hash lidos em memória, deu 75 derivações e B1=72. Os seis registros do selo conferiram com o censo final. [app/core/medida_turno_do_par.py:334, app/core/medida_turno_do_par.py:446, app/core/tests/test_medida_turno_do_par.py:115]

### HERANCA no motor

Comparei os trechos de `bf674e931..aa0fc4cf2` com os da obra aplicada sobre `aa0fc4cf2`, usando hunks sem contexto e remapeando as linhas para a cópia recomposta. As linhas adicionadas ou alteradas nos 36 hunks da main conferem com a cópia. O vão `0 <= _gap_h <= 6` está na linha 2590 da main e na 2667 da c4, com a mesma expressão. O dia resolvido pela HERANCA segue para o cálculo mensal e para o mapa publicado. [app/ponto/motor_calculo_v2.py:2667, app/ponto/motor_calculo_v2.py:2743, app/ponto/motor_calculo_v2.py:3011]

As duas intenções sobreviveram em todos os pares de trechos a até 30 linhas listados abaixo. As linhas são de `app/ponto/motor_calculo_v2.py` na c4.

| HERANCA | Delta da obra | Intenções preservadas |
|---|---|---|
| `:313` | `:281–287` | Campo do dia da jornada e leitura da base de HE. |
| `:1647–1651` | `:1657–1660` | Feriado consulta o dia resolvido. O bloqueio limpa também a base de HE. |
| `:2872` | `:2841–2843`, `:2849–2854` | DSR lê o dia da jornada. O crédito do turno aberto carrega a base dos pares fechados. |
| `:3044`, `:3105–3107` | `:3053–3058`, `:3063`, `:3065–3068`, `:3073–3082`, `:3093–3094` | No 12x36, o feriado usa o dia recebido do mensal e o cálculo separa o trecho até o marco do trabalhado integral. |
| `:3500`, `:3559` | `:3509–3514`, `:3527–3530`, `:3534–3536`, `:3539–3540`, `:3550–3551` | No Comercial, a rubrica usa o dia resolvido e a base separa a pausa até o marco da pausa do par integral. |
| `:3619` | `:3621–3625` | O Comercial agrupa pelo mapa da jornada e acumula o banco pela base da HE. |
| `:3784`, `:3788–3789`, `:3831–3834` | `:3807–3809` | O DSR usa o dia da jornada. O Plantão encaminha `dia_jornada` ao 12x36 e mantém a cauda desativada. |
| `:3845–3846` | `:3875–3877` | O 12x36 com escala encaminha o dia da jornada. O Intermitente mantém a cauda desativada. |

Atualizei o hash do selo de escopo após medir o texto das classes na main `aa0fc4cf2` e na cópia. Os corpos do Partido e do Partido Noturno coincidiram com a main. Também corrigi a referência da docstring da exportação para `MotorBase.calcular_mes`, o ponto que publica o mapa. [app/ponto/tests/test_ramo2b_c2u_escopo.py:72, app/ponto/motor_calculo_v2.py:3011, app/folha/porta_export.py:327]

### Testes e RED [nao verificado]

- **Catraca:** 36 testes passaram pelo procedimento sem Django do próprio selo. Em `942343568`, os marcadores impedem a leitura do módulo. Para obter o RED por asserção, rodei o registro da main contra a árvore recomposta. O teste dos números caiu em **74 contra 75**, e o de linhas caiu nas ocorrências divergentes. O mutante restaurou em memória a porta de exportação da main, recolocou `medir` em B1 e fez falhar os testes de números, linhas e classificação. [app/core/tests/test_medida_turno_do_par.py:32, app/core/tests/test_medida_turno_do_par.py:557, app/core/tests/test_medida_turno_do_par.py:573, app/core/tests/test_medida_turno_do_par.py:579]
- **Partido:** a execução isolada da asserção de escopo falhou com o hash de `942343568` e passou com o hash medido. O mutante substituiu em memória o corpo do `MotorTurnoPartido` pelo de `bf674e931`, retirando a HERANCA da classe. A asserção caiu novamente na comparação do hash. [app/ponto/tests/test_ramo2b_c2u_escopo.py:72, app/ponto/motor_calculo_v2.py:3171]
- **Feriado L-097:** os 9 testes de `test_feriado_l097_c11.py` passaram. O mutante retirou a chamada que limpa a base de HE quando a janela bloqueia o período. A asserção recebeu os 180 minutos e a saída anteriores onde esperava `(None, None)`. [app/ponto/tests/test_feriado_l097_c11.py:126, app/ponto/motor_calculo_v2.py:1658]
- **Suíte restante:** não rodei os 12 módulos `test_ramo2b_*.py` nem `test_porta_do_export.py` como suíte. A carga parou em `django.test` ou `django.db` ausentes. `test_feriado_um_juiz.py` iniciou 60 testes e registrou 61 erros de dependência. A execução isolada do selo de escopo está registrada acima. [app/requirements.txt:13, app/ponto/tests/test_ramo2b_c2h_saida.py:8, app/folha/tests/test_porta_do_export.py:18, app/ponto/tests/test_feriado_um_juiz.py:14]

**DIFFs do laudo c3:** impacto de frota e impacto em `DiaPago` seguem **[nao verificado]**. O dado raspado não contém os registros comparáveis, e o brief veda acesso ao banco. A pendência está registrada na cópia e alcança a lavratura das rubricas do oráculo. A certificação da suíte e dos REDs cabe ao Code e ao Opus verificador. [app/docs/RELATO.md:103, app/docs/PROMPTS.md:3240, app/ponto/services/fechamento.py:1395, CLAUDE.md:224]

## 04/12 22:23 · sessao 7bd7addfcbd7 · VAO-DA-JORNADA-JUIZ · censo · origem=Code

RESUMO: achado | proximo: extrair `vao_da_jornada` com bordas iguais e conferir o RED 480+480 | onde: app/ponto/motor_calculo_v2.py:2589  
leis lidas: LEI-AKITA e zona do motor `CLAUDE.md:8-38,70-72,118-140,152-184` · L-001 a L-007, L-020, L-025, L-061, L-073, L-084 a L-087, L-097, L-099, L-113, L-114, L-117, L-123 `app/docs/LEIS.md:59-65,76,95,100,115-119,122,138,144,154-156,271` · RAMO2-LEI-A `app/docs/CORTES.md:657` · ACHADO e borda `app/docs/TICKETS.md:1205-1206` · avais `app/docs/PROMPTS.md:3494,3497-3498,3500` · registro `app/core/juizes.py:1-14,215-228`

## 1. Mapa

| Onde | Achado |
|---|---|
| `app/ponto/motor_calculo_v2.py:2441,2583-2614` | **1 sítio executável de produção para o predicado exato.** `MotorBase.calcular_mes` mede `(entrada_local - _prev_fim).total_seconds() / 3600`, testa `0 <= _gap_h <= 6` e, quando cabível, atribui `_prev_dj`. A atribuição está na linha 2614. O antigo sítio do Partido é histórico, com borda inferior estrita registrada no ticket. `app/ponto/motor_calculo_v2.py:3126-3139` · `app/docs/TICKETS.md:1205` |
| `app/ponto/turnos.py` | **0 sítios desse predicado.** As menções às 6 h descrevem a distinção com a O93 e o envelope retirado do PDF. A guarda atual é `_vespera`, dentro de `parear_turnos`. Ela verifica se um turno já atribuído a ontem está aberto ou saiu ontem e, conforme o resultado, oferece os marcos da véspera a `_data_do_turno`. Esse julgador usa os marcos e o envelope da saída. `app/ponto/turnos.py:216-231,248-309,1253-1302,2981` |
| `app/escala/` e `app/ponto/juiz_batida.py` | **0 sítios desse predicado.** Em escala, `eh_turno_partido` compara o vão circular **previsto** com 120 min, e os 360 min de `meio_periodo` são duração da jornada. `periodos_do_dia` lê ata, DNA e cadastro para devolver períodos e intervalo daquele dia. `app/escala/servico_jornada.py:114,130-156` · `app/escala/services/meio_periodo.py:105-108,180-185` · `app/ponto/juiz_batida.py:1-18,153,311-341` |
| Testes e censo AST | `21600` e `21601` são expectativas executáveis em dois testes de borda da RAMO2. Há também um trecho sintético com o literal `6` para testar o detector AST. O censo reconhece a escrita sob o `if` com `_gap_h` e congela a ocorrência na linha 2614. A extração exige atualizar essa catraca no mesmo commit. `app/ponto/tests/test_ramo2_heranca_vao.py:366-384,847-857` · `app/core/medida_turno_do_par.py:53-62,314-324,412-425` · `app/core/tests/test_medida_turno_do_par.py:256,491-500,568-573,623-643` |

## 2. Censo fechado de escritores e leitores

| Classe | Escritor ou leitor | Efeito |
|---|---|---|
| **Mesmo predicado** | `MotorBase.calcular_mes` | Único cálculo de `_gap_h` e única escrita de `data_jornada = _prev_dj`. A data inicial vem do mapa de `data_turno`, com a data civil local para chave ausente. Dentro da faixa, a virada confirmada por ambos os juízos tem prioridade, seguida da cobertura do Partido confirmada pelas pontas. Nos demais casos dentro da faixa, vale `_prev_dj`. `app/ponto/motor_calculo_v2.py:2552-2565,2583-2617` |
| **Mesmo resultado, leitura direta** | Competência, folga trabalhada e apuração por dia | O motor atualiza o par anterior antes do `continue` e recorta `data_ini` e `data_fim` pelo dia resolvido. Consulta `EscalaColaborador.eh_dia_trabalho(data_jornada)` ou a folga semanal aplicável, alimenta `_folga_do_par`, passa `dia_jornada` a `calcular_periodo` e separa `periodos_ft`. O mapa também agrupa abertos, datas de trabalho, DSR e pontualidade. `app/ponto/motor_calculo_v2.py:2615-2639,2652-2701,2723,2785,2845-2850,2924-2925` · `app/escala/models.py:1080` |
| **Mesmo resultado, leitura por classe** | 12x36, Comercial, Partido e derivados | O 12x36 herda o laço e recebe o dia resolvido na apuração de feriado. A decisão de feriado simples do ciclo 12x36 tem regra própria. Comercial e Partido chamam o `super()` e agrupam pelo mapa publicado. No Partido, esse mapa também alimenta o cálculo de HE por dia. `app/ponto/motor_calculo_v2.py:2937,3003-3019,3117-3118,3139-3157,3270-3281,3447-3453,3490-3510,3690-3755,3804,3875` |
| **Mesmo resultado, leitura a jusante** | Fechamento por fatia, dinheiro e testemunhas | O fechamento fornece os dois juízos da virada e compõe `dia_da_jornada` por identidade do período. Leem o mapa a partição de FT, `DiaPago`, os segmentos, marcos, pontualidade e rubricas do calculador, o espelho, a API, o recorte de abertos do PDF, a conferência de exportação e o DIFF do calculador. `app/ponto/services/fechamento.py:123,345-399,416-421,1128,1360,1417` · `app/ponto/calculador/regras.py:398-406` · `app/ponto/services/dia_pago.py:109-125,151,198,250-276` · `app/ponto/calculador/alimentacao.py:73,193,239,360,529` · `app/ponto/calculador/periodo.py:592` · `app/ponto/services/espelho.py:84,418` · `app/api/views.py:1459` · `app/relatorios/pdf_espelho.py:282` · `app/folha/porta_export.py:106-108` · `app/ponto/management/commands/diff_calculador.py:214-227` |
| **Parecido, borda diferente** | RAMO2-LEI-A | O corte de feriado usa **`< 6 h`**, com o exemplo `240+300` atribuído a 20/11, e limita a RAMO2 ao item (c). Na cópia, a guarda do feriado em `:1621` recebe o dia já resolvido. A comparação inclusiva continua no laço mensal. `app/docs/CORTES.md:657` · `app/docs/PROMPTS.md:3481` · `app/ponto/motor_calculo_v2.py:1613-1624,2589-2590` |
| **Outro predicado** | Pareamento, janela de HE e guarda atual da véspera | O teto de pausa decide se um S→E é intervalo, com 3 h na Base, 0 no Partido e 8 h no Plantão. `gap_min` do Partido mede pausa reconhecida para apurar suprimido. A janela de HE lê a folga memorizada e o dia geométrico do turno. A véspera atual lê fechamento, marcos, distância ao início e envelope. `app/ponto/turnos.py:55,216-231,285-309,377-385,1295-1302,1470-1476` · `app/ponto/motor_calculo_v2.py:806,1014-1029,1680-1687,3070,3162-3186,3691` |

O leitor previsto da DIA f12 deve consultar o mesmo predicado com a última S e a próxima E. O `RELATO` registra que a f12 parou pela falta de autoridade nomeada. O conteúdo de `logs/DIA-DA-BATIDA-JUIZ-UNICO/f12/r.md` e o delta atual dessa guarda são [nao verificado]. `app/docs/RELATO.md:25,35` · `app/docs/PROMPTS.md:3494,3497`

## 3. Leis herdadas e selo

- **Valor igual.** O item (3) do QUATRO-B-0412-1335 vale pelo desempate QUATRO-C-0412-1340. Ele autoriza extrair o predicado e ligar os dois leitores. O `0 <=` e o `<= 6` ficam. `ACHADO-MOTORBASE-VAO-6H-EXATAS` está registrada **sem vez** para a questão de borda. `app/docs/PROMPTS.md:3497-3498` · `app/docs/TICKETS.md:1205-1206`
- **Dia, instante e universo.** L-085 atribui a jornada ao dia de início. L-073 exige instante ou fato encerrado. L-025 e a seção 4 definem `batidas_apuraveis`. L-020 e L-087 preservam o DNA e o papel julgado da batida. L-086 e L-097 governam feriado e HE depois da atribuição do dia. O motor exige o `!` literal e a obra segue em mão única. `app/docs/LEIS.md:76,100,115-119,271` · `CLAUDE.md:118-140,152-157` · `app/docs/PROMPTS.md:3497`
- **Selo do juiz novo.** Registrar `corte Ronald: juiz vao_da_jornada nasce` no campo `frase` da fonte **`app/docs/CORTES.json`** e regenerar **`app/docs/CORTES.md`**. O shell extrai as autoridades de `core/juizes.py`, compara com `juizes_antes_da_trava.txt` e procura a frase literal **no Markdown**. A entrada em `JUIZES['turno/marcos']` também requer regenerar `MAPA-JUIZES.md` para o selo do mapa. `app/core/juizes.py:7-14,215-228` · `app/docs/CORTES.md:3-6` · `app/docs/CORTES.json:2473-2478` · `bin/gerar_cortes.py:22-25,97-109` · `bin/tests/test_juiz_novo_tem_corte.sh:20,27-45` · `bin/tests/test_mapa_juizes.sh:2-10,42-47`
- **Portão.** O aval cobra impacto zero em toda competência aberta e rito completo de mão única. A bateria pela regra certifica o cálculo. O ticket registra uma sonda anterior com **0 vãos de 21.600 s em 44.935 pares**, de 640 colaboradores, e **1** entre 21.540 s inclusive e 21.600 s exclusive. A sonda original, a execução dos selos e o impacto desta extração são [nao verificado]. `app/docs/BACKLOG.md:2318` · `app/docs/LEIS.md:154-156` · `app/docs/TICKETS.md:1206`

## 4. Contrato de entrada

**Proposta de interface:** `vao_da_jornada(fim_do_par_anterior, entrada_nova, dia_anterior) -> date | None`. Devolve o `date` anterior como candidato quando os dois instantes existem, o dia anterior está resolvido e o vão é inclusivo. `None` indica ausência de candidato. A escolha final, com cobertura e virada, fica com o chamador. A assinatura é decisão técnica do dossiê. `app/ponto/motor_calculo_v2.py:2583-2617` · `.claude/skills/paradas-e-avais/SKILL.md:35-39`

- **Unidade e fuso.** Usar os dois `datetime` completos no fuso local do projeto, `America/Sao_Paulo`, com a normalização atual de `localizar` no motor. A subtração usa segundos totais, inclusive frações. Hoje a comparação é em horas após dividir por 3.600. Preservar essa semântica sem arredondar para minutos, tomar valor absoluto ou extrair apenas `time()`. No pareador, a data local já vem de `timezone.localtime`. `app/config/settings/base.py:94` · `app/ponto/motor_calculo_v2.py:73-79,2583-2590,2630` · `app/ponto/turnos.py:45-48`
- **Universo.** O motor pergunta entre períodos consecutivos efetivamente montados na mesma apuração, inclusive o contexto anterior ao recorte final. A porta de apuração fornece batidas ordenadas e exclui retratadas. O motor filtra os tipos e as duplicatas técnicas na entrada. A guarda f12 tem como insumos a última S e a próxima E dessa mesma natureza, por instante. `app/ponto/turnos.py:2941-2968` · `app/ponto/motor_calculo_v2.py:975-990,2526-2532,2615-2639` · `app/docs/PROMPTS.md:3494`
- **Exclusões.** Primeiro período, anterior sem dia resolvido e anterior aberto ficam sem candidato. Um período novo pode estar aberto e ainda receber o dia, pois a porta só exige sua entrada. Um vão negativo fica fora. Marcação crua de exibição, escolha de turno pelo DNA, cálculo de pausa, HE, folga e rubrica permanecem nas suas autoridades. `app/ponto/motor_calculo_v2.py:2563-2565,2583-2590,2630-2668` · `app/ponto/tests/test_ramo2_heranca_vao.py:877-887` · `CLAUDE.md:125-140`

## 5. Matriz de transições — REDs descritos

Nos REDs de borda, `D` é o dia do par anterior e `D+1` é o dia inicial do novo par pelo juízo. Cobertura e virada entram em casos próprios. Conferi em memória o bloco de produção para `−1`, `0`, `21.540`, `21.600`, `21.601` e `21.660` segundos com as duas exceções desligadas. A prova de integração é distinta dessa execução do bloco. `app/ponto/motor_calculo_v2.py:2583-2614` · `app/ponto/tests/test_ramo2_heranca_vao.py:355-384`

| RED a escrever ou reaproveitar | Resposta de hoje |
|---|---|
| **Negativo.** Entrada 1 s antes do fim anterior. | Preserva o dia inicial do novo par. Pega a remoção da borda inferior. `app/ponto/motor_calculo_v2.py:2586-2590` |
| **Zero.** Entrada exatamente na saída anterior. | Herda `D`. Pega a troca de `0 <=` por `<`. `app/ponto/motor_calculo_v2.py:2590,2613-2614` · `app/ponto/tests/test_ramo2_heranca_vao.py:370-376` |
| **5h59.** Vão de 21.540 s. | Herda `D`. `app/ponto/motor_calculo_v2.py:2589-2590,2613-2614` |
| **6h00 exatas.** Vão de 21.600 s. | Herda `D`. Pega a troca de `<= 6` por `< 6`. `app/ponto/tests/test_ramo2_heranca_vao.py:370-384,847-857` · `app/docs/TICKETS.md:1206` |
| **6h01 e 6h00m01s.** Vãos de 21.660 s e 21.601 s. | Preserva `D+1` nos dois. O caso de 1 s pega truncamento de minuto. `app/ponto/motor_calculo_v2.py:2586-2590` · `app/ponto/tests/test_ramo2_heranca_vao.py:370-376` |
| **Meia-noite e competência.** Saída 23h30 em `D`, nova entrada 05h00 em `D+1`. | Vão de 5h30. A cauda é de `D` e entra uma vez na competência que contém `D`. `app/ponto/motor_calculo_v2.py:2589-2590,2613-2614,2630-2639` · `app/ponto/tests/test_o280_bateria_da_lei.py:1700` · `app/ponto/tests/test_ramo2_heranca_vao.py:327-337` |
| **12x36.** Dois blocos entregues ao laço, com saída anterior às 04h30 e volta às 05h30. | Ambos ficam em `D`. Se o pareador entregar o plantão como período único, o bloco já vem com `D`. Conferir o dia e os minutos pelo laço mensal. `app/ponto/motor_calculo_v2.py:2583-2590,2613-2614,2937` · `app/ponto/tests/test_ramo2_heranca_vao.py:340-353` |
| **Partido.** Cauda admissível, cobertura fechada independente e pausa declarada de 7 h. | A cauda admissível herda `D`. A cobertura com fim anterior em `D` e novo par reconhecido pelas duas pontas conserva `D+1`. A pausa de 7 h pode continuar em `D` pelo `data_turno` já dado pelos marcos. `app/ponto/motor_calculo_v2.py:2552-2561,2586-2598,2611-2614` · `app/ponto/tests/test_ramo2_heranca_vao.py:455-466` · `app/ponto/tests/test_motor_partido_dia_do_turno.py:98-108,140-158` |
| **Virada de vínculo e anterior aberto.** Repetir com os dois juízos confirmando as pontas, com um juízo divergente e com saída anterior ausente. | Os dois juízos concordando dão o dia novo. Divergência preserva a herança dentro da faixa se não houver cobertura. Anterior aberto deixa o novo par com seu dia inicial. `app/ponto/motor_calculo_v2.py:2601-2614,2630` · `app/ponto/tests/test_ramo2_heranca_vao.py:859-887` |

**RED de integração da DIA.** O `RELATO` registra `S22h/S06h/E08h/S16h`, com `960+0` onde a prova pede `480+480`. O vão descrito entre 06h e 08h é de 2 h, dentro da faixa. Reproduzir pela porta de apuração e comparar os dois períodos, seus donos e minutos antes/depois. A extração mantém o predicado verdadeiro nesse vão. O resultado integrado na cópia e as entradas completas do laudo são [nao verificado]. Em separado, a RAMO2-LEI-A tem a prova de feriado `240+300` no dia 20/11. `app/docs/RELATO.md:11,19786,19840` · `app/docs/PROMPTS.md:3500` · `app/docs/CORTES.md:657` · `app/ponto/motor_calculo_v2.py:2589-2614`

## 6. Padrão nomeado

**`padrao=juiz unico`**, alias de **Single Writer Principle** no glossário. Uma função responde pelo vão. Motor e guarda da véspera consultam essa função, e os leitores de dinheiro e apresentação consomem o dia publicado. `app/docs/GLOSSARIO.md:12` · `app/docs/LEIS.md:60,144` · `app/core/juizes.py:1-14` · `app/docs/PROMPTS.md:3497`

## 7. Arquivos tocados × obras em voo

**Escopo de construção identificado.** `app/core/juizes.py` para a autoridade e sua declaração, `app/ponto/motor_calculo_v2.py` para substituir a comparação inline e `app/ponto/turnos.py` na integração da guarda com a DIA. Acompanha a fatia o registro em `CORTES.json`, a geração de `CORTES.md` e `MAPA-JUIZES.md`, e a atualização do detector e da catraca em `app/core/medida_turno_do_par.py` e `app/core/tests/test_medida_turno_do_par.py`. Os REDs de comportamento têm recortes existentes em `app/ponto/tests/test_ramo2_heranca_vao.py` e `app/ponto/tests/test_motor_partido_dia_do_turno.py`. A extração proposta é uma comparação pura, sem `try/except` novo. `app/docs/PROMPTS.md:3497` · `app/core/juizes.py:215-228` · `app/ponto/motor_calculo_v2.py:2583-2614` · `app/ponto/turnos.py:1253-1302` · `bin/gerar_cortes.py:22-24` · `bin/tests/test_mapa_juizes.sh:42-47` · `app/core/medida_turno_do_par.py:53-62` · `app/core/tests/test_medida_turno_do_par.py:568-573` · `app/ponto/tests/test_ramo2_heranca_vao.py:355-384` · `app/ponto/tests/test_motor_partido_dia_do_turno.py:98-108`

| Obra | Cruzamento e encaixe |
|---|---|
| **RAMO2-B-EM-TURNO-QUE-CRUZA** | **Mesmo arquivo, trechos distintos no delta lido.** Comparei a cópia com `/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542`. O bloco da herança é idêntico por AST, `app/ponto/motor_calculo_v2.py:2588-2614` na cópia e `:2665-2691` na wt. A RAMO2-B muda janela de saída, base de HE e crédito de pares fechados do dia aberto. No `calcular_mes`, seu delta aparece depois do laço de atribuição. Dá para recompor os trechos e conferir na árvore integrada. O `RELATO` aponta como pendências de `final_c3` o DIFF de frota, `DiaPago` em sombra e a linha LEI-AKITA. `wt/app/ponto/motor_calculo_v2.py:1900-2013,2833-2854,3053-3094` · `app/docs/RELATO.md:103,1087` |
| **DIA-DA-BATIDA-JUIZ-UNICO** | **Cruzamento direto na guarda** `app/ponto/turnos.py:1253-1302`, onde o novo leitor se integra. No motor, CINCO-RESPOSTAS deu à DIA os sítios históricos `623/715`, na montagem pela ata, e reservou o sítio histórico `2608` à obra do vão. A prova `480+480` cruza as duas. O encaixe é disponibilizar a autoridade uma vez e coordenar a chamada da guarda com a DIA. O hunk final da DIA é [nao verificado]. `app/ponto/motor_calculo_v2.py:621-637,707-715,2589-2614` · `app/docs/RELATO.md:11,25,35` · `app/docs/PROMPTS.md:3500` |
| **PAR-PELO-TURNO** | **Cruzamento semântico confirmado.** O teto que a PAR altera em `turnos.py:66-82,1430-1454` também alimenta o envelope da véspera pelo caminho `:216-231`. O `RELATO` registra que ampliar a carga acionou a herança mensal e levou o par de 21/10 de **8 h a 0 h** na volta antiga. Conferir esse RED na recomposição e evitar duas mudanças independentes na guarda. O hunk atual da c7 no motor é [nao verificado]. `app/docs/BACKLOG.md:2109` · `app/docs/RELATO.md:155,16265,16851,1907` · `app/ponto/motor_calculo_v2.py:2588-2639` |

O pré-requisito RAMO2-HERANCA-VAO consta como pousado às 20:25 no `RELATO`. O anexo PUXA-POS-RAMO2-0412-2215 manda puxar esta obra e a RAMO2-B, com PAR c7 depois da RAMO2-B. A ordem está no anexo fornecido. O `deploy.stamp` é [nao verificado]. `app/docs/RELATO.md:20022` · `app/docs/BACKLOG.md:2318` · `.claude/skills/paradas-e-avais/SKILL.md:35-39`

## 8. Perguntas de lei

**0 = abre.** O QUATRO-0412-1310 já respondeu a pergunta da guarda sobre evidência de fim. QUATRO-B e QUATRO-C já fixaram autoridade, escopo e inclusão das bordas. A L-085, sozinha, **não responde porque** atribui ao início uma jornada já identificada. A L-073, sozinha, **não responde porque** exige julgamento por instante ou fato encerrado e deixa em aberto o tamanho do vão. A RAMO2-LEI-A, sozinha, **não responde porque** seu `< 6 h` pertence ao recorte de feriado. Célula soberana e lâmpada, sozinhas, **não respondem porque** entregam os marcos e o papel da batida. O corte específico resolve o predicado desta fatia. O `480+480` fica como prova de integração, e a medição de impacto zero fica pendente. `app/docs/RELATO.md:11,25,35` · `app/docs/PROMPTS.md:3494,3497-3498,3500` · `app/docs/LEIS.md:95,100,117,119,138,271` · `app/docs/CORTES.md:657` · `CLAUDE.md:174-184`

## 04/12 22:22 · sessao 2c369e3e725e · RAZAO-DA-SOBRA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a inteira pre-opus e conferir o RED-CERTO | onde: app/relatorios/pdf_espelho.py:228  
leis lidas: LEI-AKITA 1, 2, 5 e 8 (CLAUDE.md:11, CLAUDE.md:14, CLAUDE.md:22, CLAUDE.md:29), L-070 (app/docs/LEIS.md:97), L-074 (app/docs/LEIS.md:101), L-124 (app/docs/LEIS.md:145), L-126 (app/docs/LEIS.md:147), RED-CERTO (.claude/skills/codex-e-agentes/SKILL.md:22), esmeril (app/ruff.toml:5).

Resolvi os 15 conflitos. A varredura encontrou zero marcadores em `app/`, e `git diff --check` passou. O HEAD segue em `f4093fb51`. A mensagem de commit está em [app/msg_c22.txt](/home/ronald/wt-codex-razao-da-sobra-220856/app/msg_c22.txt:1).

### União

| Trecho | Como as duas intenções ficaram na árvore |
|---|---|
| App | As marcações seguem a geometria e as horas seguem o dia da jornada e a lavratura. Cards com e sem batida leem as entradas abertas publicadas pelo espelho. `app/api/views.py:1433`, `app/api/views.py:1462`, `app/api/views.py:1574` |
| Calendário, dublê e template | A oferta de pergunta aberta mantém a consulta de vigência com o instante da borda. O calendário recebe os abertos do espelho, o dublê carrega os dois auxiliares e o template mantém `envelope_volta` junto ao rótulo da sobra. `app/colaboradores/services/calendario.py:544`, `app/colaboradores/services/calendario.py:622`, `app/chamados/tests/e3_lu3_apoio.py:74`, `app/templates/colaboradores/partials/_calendario_grade.html:136` |
| Adaptador e cartório | A anomalia leva o dia do turno e o PK da batida. A ata recebe as razões conforme a versão e preserva os chamados acusadores na cobrança indevida. `app/ponto/adaptador_motor.py:13`, `app/ponto/services/cartorio.py:1961` |
| Porta e fechamento | `apos_julgar` mantém a condução da lavra pelo Plano de Folgas. As demais reescritas agendam o mensal da competência aberta. A busca e o efeito da batida compartilham a margem da apuração. `app/ponto/portas/celula.py:490`, `app/ponto/portas/celula.py:898`, `app/ponto/services/fechamento.py:805`, `app/ponto/janelas.py:9` |
| Espelho, folha, PDF e selo | O espelho agrupa pelo dia da jornada e publica os abertos por identidade do período. A folha recebe o instante da borda e publica a contagem gravada. O PDF consome essa publicação e filtra anomalias pelo dia do turno e pelo PK da sobra. O selo prende a chamada única ao espelho e a âncora do registro aponta para a soma efetiva. `app/ponto/services/espelho.py:345`, `app/ponto/services/espelho.py:1311`, `app/relatorios/cartao_pela_celula.py:55`, `app/relatorios/pdf_espelho.py:228`, `app/relatorios/pdf_espelho.py:281`, `app/relatorios/tests/test_falta_um_significado.py:163`, `app/core/juizes.py:914` |

Na sobreposição do PDF, preservei o recorte exato da main até o último dia encerrado para linhas e apuração de período livre. A competência completa continua sendo passada à folha e a contagem gravada prevalece. Na prova com uma entrada aberta ontem e outra hoje, o espelho navegável conta **2** e o PDF de período livre conta **1**. `app/ponto/services/espelho.py:1265`, `app/ponto/services/espelho.py:1311`, `app/relatorios/pdf_espelho.py:228`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:254`

### Triagem e provas

- **Feriado.** O MORDE seleciona `EfeitoMensalDeUmDia` pelo tipo e pelo ID, executa o callback e exige a chamada de dezembro/2026. A prova de zero callbacks após desfazer o savepoint foi preservada. Em memória, o filtro de `f4093fb51` reteve zero callbacks. O filtro da c22 passou e voltou a falhar quando substituí o efeito tipado pela função `_rodar`. Savepoint real [nao verificado]. `app/colaboradores/tests/test_feriado_previa_da_marca.py:190`, `app/colaboradores/tests/test_feriado_previa_da_marca.py:195`, `app/ponto/services/fechamento.py:2063`
- **E4B e Ruff.** Cada caso chama `verificar` com seus parâmetros e cria `gravar`, `preparar` e `efeito` nesse escopo. Os cinco asserts foram preservados. O mutante que agenda `_rodar` diretamente produziu `bang:efeito_pos_commit` no caso que exige `resolvido`. As 11 ocorrências B023 da base vêm da triagem anexa. Resultado do Ruff na c22 [nao verificado]. `app/chamados/tests/test_e4b_c4v7_memoria.py:188`, `app/chamados/services/foto_e4b.py:75`, `app/core/tests/test_contract_esmeril.py:22`
- **Selo AST.** Executei `_contar_asserts` sobre os arquivos resolvidos. Mediu **71** no E4B e **138** no degrau. Restaurar a expectativa antiga produziu `71 != 66`. Apagar o assert que verifica a fila após o efeito mensal produziu `70 != 71`. `app/chamados/tests/test_e4c_f5_duble_conforme.py:21`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:30`, `app/chamados/tests/test_e4b_c4v7_memoria.py:230`
- **Catraca.** Executei `core.medida_turno_do_par.censo(app)` na árvore resolvida e atualizei os endereços de `LINHAS_REGISTRADAS` a partir dos itens retornados. Mediu **9 pareadores**, **75 derivações**, **A1=6, A2=15, B1=72, B2=191**, em **789 arquivos**, com **0 ilegíveis**. Os 36 testes da catraca passaram. `app/core/tests/test_medida_turno_do_par.py:111`, `app/core/tests/test_medida_turno_do_par.py:248`, `app/core/tests/test_medida_turno_do_par.py:535`

O recorte funcional sem banco passou **90 testes**. Na prova adicional do crédito do Art. 62, retirar o ramo que publica os créditos fez o PDF devolver `[]` em vez de `['08:00']`. Suíte inteira, renderização Django e certificação pelo Code e pelo opus [nao verificado]. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:98`, `app/relatorios/tests/test_ramo2_c15_pdf.py:74`, `.claude/skills/suite-e-pistas/SKILL.md:11`

## 04/12 22:10 · sessao 744fc1610414 · REMEDE-FIM-DE-FESTA-0412 · leitura · origem=Code

RESUMO: achado 65 | proximo: encaminhar a lista por obra dona pela L-099 | onde: r1_dono_20261204.txt:10  
leis lidas: L-032 (`app/docs/LEIS.md:80`), L-085 (`app/docs/LEIS.md:117`), L-099 (`app/docs/LEIS.md:122`), L-114 (`app/docs/LEIS.md:154`).

O `e6_oraculo` calcula `dif = piso − esp`, aplica a tolerância de 10 min e classifica pelos zeros ou pelo limite de 60 min, antes do arredondamento do CSV. O dono `ESTRUTURA` vem do juiz R1 em um campo separado. `CORTE_do_oraculo` marca a paridade, e `/faixa` e `/FORA` indicam a posição do espelho em relação a piso e teto com tolerância de 10 min. `app/ponto/management/commands/e6_oraculo.py:98–110, :182–195, :359–403`

A coluna **Linha do anexo** conta a partir do cabeçalho `R1 REMEDE…` como linha 1. A competência segue a seção do anexo, inclusive para dias do mês anterior. A atribuição é pelo escopo registrado da obra. A causa na rodada de 04/12, quando exige batidas, cadastro ou trilha ausentes do recorte, fica `[nao verificado]`. `r1_dono_20261204.txt:1–2, :38` · `app/docs/BACKLOG.md:714, :835, :2818` · `app/docs/LEIS.md:154`

### ORACULO-E6-43-DEFEITOS, na linha EV-NA-BRECHA-1611 — 8 na comp. 10, 7 na comp. 11

`app/docs/BACKLOG.md:824` aponta para a obra de instrumento que cobre pausa abaixo do piso e corte por vão. Para col252, usei a assinatura de pausa curta registrada para os oito dias da comp. 10 e os cinco dias de novembro identificados no mapa e no relato. Para col909 e col922, usei o carimbo explícito `CORTE_do_oraculo`. Em col922, `/faixa` deixa o mérito do valor indecidível com o recorte. `app/docs/GRADE-MESTRA.md:303` · `app/docs/RELATO.md:1866, :4295, :5001, :9601–9607` · `app/ponto/calculador/nucleo.py:214–222, :235–252` · `app/ponto/management/commands/e6_oraculo.py:395–403`

| Comp. | Linha do anexo | Linha ESTRUTURA |
|---:|---:|---|
| 10 | 14 | `ESTRUTURA 2\|252\|2026-09-23\|ESTRUTURA\|548\|594\|608\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 10 | 15 | `ESTRUTURA 2\|252\|2026-09-24\|ESTRUTURA\|552\|598\|611\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 10 | 16 | `ESTRUTURA 2\|252\|2026-09-25\|ESTRUTURA\|556\|604\|616\|48\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 10 | 17 | `ESTRUTURA 2\|252\|2026-09-28\|ESTRUTURA\|535\|581\|595\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 10 | 18 | `ESTRUTURA 2\|252\|2026-10-01\|ESTRUTURA\|545\|590\|605\|45\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 10 | 19 | `ESTRUTURA 2\|252\|2026-10-02\|ESTRUTURA\|545\|593\|606\|48\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 10 | 20 | `ESTRUTURA 2\|252\|2026-10-06\|ESTRUTURA\|551\|597\|611\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 10 | 21 | `ESTRUTURA 2\|252\|2026-10-09\|ESTRUTURA\|544\|592\|604\|48\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | 58 | `ESTRUTURA 2\|252\|2026-11-09\|ESTRUTURA\|551\|597\|610\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | 59 | `ESTRUTURA 2\|252\|2026-11-10\|ESTRUTURA\|551\|598\|611\|47\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | 60 | `ESTRUTURA 2\|252\|2026-11-11\|ESTRUTURA\|550\|598\|611\|48\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | 61 | `ESTRUTURA 2\|252\|2026-11-13\|ESTRUTURA\|551\|597\|611\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | 62 | `ESTRUTURA 2\|252\|2026-11-17\|ESTRUTURA\|553\|598\|612\|45\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | 75 | `ESTRUTURA 3\|909\|2026-11-11\|ESTRUTURA\|831\|245\|374\|-586\|diverge_acima_60/FORA\|IMPAR\|CORTE_do_oraculo\|em_aberto \|n_batidas=4` |
| 11 | 78 | `ESTRUTURA 2\|922\|2026-11-02\|ESTRUTURA\|419\|282\|479\|-137\|diverge_acima_60/faixa\|IMPAR\|CORTE_do_oraculo\|trabalhou \|n_batidas=4` |

### MOTOR-LE-O-TURNO — 0 na comp. 10, 10 na comp. 11

O complemento da obra enumera as dez chaves abaixo, incluindo col841 em 16/11. Todas vieram como `e6_zero_esp_trabalho`. `app/docs/BACKLOG.md:2447` · `app/ponto/management/commands/e6_oraculo.py:370–372`

| Comp. | Linha do anexo | Linha ESTRUTURA |
|---:|---:|---|
| 11 | 46 | `ESTRUTURA 4\|37\|2026-11-14\|ESTRUTURA\|241\|0\|0\|-241\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | 49 | `ESTRUTURA 3\|113\|2026-10-30\|ESTRUTURA\|242\|0\|0\|-242\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | 50 | `ESTRUTURA 3\|113\|2026-11-01\|ESTRUTURA\|241\|0\|0\|-241\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | 54 | `ESTRUTURA 2\|200\|2026-10-29\|ESTRUTURA\|180\|0\|0\|-180\|e6_zero_esp_trabalho\|par\|3\|em_aberto \|n_batidas=0` |
| 11 | 55 | `ESTRUTURA 2\|200\|2026-11-02\|ESTRUTURA\|180\|0\|0\|-180\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | 65 | `ESTRUTURA 2\|296\|2026-11-02\|ESTRUTURA\|345\|0\|0\|-345\|e6_zero_esp_trabalho\|par\|0\|trabalhou \|n_batidas=0` |
| 11 | 68 | `ESTRUTURA 2\|382\|2026-11-10\|ESTRUTURA\|418\|0\|0\|-418\|e6_zero_esp_trabalho\|par\|3\|trabalhou \|n_batidas=0` |
| 11 | 70 | `ESTRUTURA 2\|516\|2026-10-23\|ESTRUTURA\|361\|0\|0\|-361\|e6_zero_esp_trabalho\|par\|2\|folga \|n_batidas=0` |
| 11 | 71 | `ESTRUTURA 2\|727\|2026-11-10\|ESTRUTURA\|307\|0\|0\|-307\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | 72 | `ESTRUTURA 2\|841\|2026-11-16\|ESTRUTURA\|178\|0\|0\|-178\|e6_zero_esp_trabalho\|par\|2\|folga \|n_batidas=0` |

### R1-A-i-FILTRO-DATA-CIVIL — 1 na comp. 10, 0 na comp. 11

O registro nomeia col218 em 15/10 com parcial de 105 min e estado em aberto. `app/docs/BACKLOG.md:1862`

| Comp. | Linha do anexo | Linha ESTRUTURA |
|---:|---:|---|
| 10 | 13 | `ESTRUTURA 2\|218\|2026-10-15\|ESTRUTURA\|105\|0\|0\|-105\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |

### O76 — 1 na comp. 10, 0 na comp. 11

O76 nomeia o plantão de col382 deslocado para 21/09. O215 registra os mesmos 389 min na pauta do caso. `app/docs/BACKLOG.md:1524, :1628` · `app/docs/RELATO.md:1886`

| Comp. | Linha do anexo | Linha ESTRUTURA |
|---:|---:|---|
| 10 | 24 | `ESTRUTURA 2\|382\|2026-09-21\|ESTRUTURA\|403\|792\|956\|389\|diverge_acima_60\|par\|5\|trabalhou \|n_batidas=8` |

### ATA-X-TURNO-PAUSA — 1 na comp. 10, 0 na comp. 11

O registro nomeia col841 em 20/10, com 681 min e divergência da ata na pausa. `app/docs/BACKLOG.md:1891`

| Comp. | Linha do anexo | Linha ESTRUTURA |
|---:|---:|---|
| 10 | 33 | `ESTRUTURA 2\|841\|2026-10-20\|ESTRUTURA\|681\|522\|701\|-159\|diverge_acima_60\|par\|4\|em_aberto \|n_batidas=4` |

### R1-NOTURNO-DOIS-CASOS — 0 na comp. 10, 2 na comp. 11

O registro da remedição associa o aparecimento das duas linhas ao pouso da NOTURNO-A. Usei `R1-NOTURNO-DOIS-CASOS` porque a entrada específica registra as duas chaves e o tratamento do dono no R1. O dono impresso no anexo é `ESTRUTURA` nas duas linhas. `app/docs/BACKLOG.md:833, :2257` · `app/docs/RELATO.md:1775` · `r1_dono_20261204.txt:76, :82`

| Comp. | Linha do anexo | Linha ESTRUTURA |
|---:|---:|---|
| 11 | 76 | `ESTRUTURA 2\|922\|2026-10-29\|ESTRUTURA\|577\|402\|478\|-175\|diverge_acima_60\|par\|3\|trabalhou \|n_batidas=4` |
| 11 | 82 | `ESTRUTURA 2\|1010\|2026-11-05\|ESTRUTURA\|982\|687\|747\|-295\|diverge_acima_60\|par\|3\|trabalhou \|n_batidas=4` |

### SEM DONO — 17 na comp. 10, 18 na comp. 11

Obra dona por linha `[nao verificado]`. `R1-SEM-DONO-2611` é o registro de investigação. As indicações para col112 em 21–22/10, col200 em 03/11, col382 em 11/11, as pausas de col114, col252 e col884, e col922 em 01/11 seguem como candidaturas quando o registro deixa o nexo em aberto. `app/docs/BACKLOG.md:835` · `app/docs/RELATO.md:1848, :1858, :1862, :1866`

| Comp. | Linha do anexo | Linha ESTRUTURA |
|---:|---:|---|
| 10 | 10 | `ESTRUTURA 4\|37\|2026-10-05\|ESTRUTURA\|241\|0\|0\|-241\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 10 | 11 | `ESTRUTURA 4\|37\|2026-10-09\|ESTRUTURA\|241\|0\|0\|-241\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 10 | 12 | `ESTRUTURA 3\|129\|2026-10-12\|ESTRUTURA\|0\|779\|779\|779\|esp_zero_e6_trabalho\|par\|2\|em_aberto \|n_batidas=2` |
| 10 | 22 | `ESTRUTURA 2\|348\|2026-10-11\|ESTRUTURA\|0\|665\|665\|665\|esp_zero_e6_trabalho\|par\|1\|folga \|n_batidas=2` |
| 10 | 23 | `ESTRUTURA 2\|369\|2026-10-12\|ESTRUTURA\|476\|416\|476\|-60\|diverge_10_60\|par\|4\|feriado \|n_batidas=4` |
| 10 | 25 | `ESTRUTURA 2\|382\|2026-09-30\|ESTRUTURA\|364\|0\|0\|-364\|e6_zero_esp_trabalho\|par\|2\|trabalhou \|n_batidas=0` |
| 10 | 26 | `ESTRUTURA 2\|451\|2026-09-23\|ESTRUTURA\|707\|718\|718\|11\|diverge_10_60\|par\|2\|em_aberto \|n_batidas=2` |
| 10 | 27 | `ESTRUTURA 2\|451\|2026-09-25\|ESTRUTURA\|705\|718\|718\|13\|diverge_10_60\|par\|2\|em_aberto \|n_batidas=2` |
| 10 | 28 | `ESTRUTURA 2\|478\|2026-09-25\|ESTRUTURA\|719\|8\|8\|-711\|diverge_acima_60\|par\|2\|trabalhou \|n_batidas=2` |
| 10 | 29 | `ESTRUTURA 3\|515\|2026-10-09\|ESTRUTURA\|244\|0\|0\|-244\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 10 | 30 | `ESTRUTURA 3\|515\|2026-10-11\|ESTRUTURA\|245\|0\|0\|-245\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 10 | 31 | `ESTRUTURA 2\|723\|2026-10-08\|ESTRUTURA\|440\|345\|500\|-95\|diverge_acima_60\|par\|4\|trabalhou \|n_batidas=4` |
| 10 | 32 | `ESTRUTURA 3\|746\|2026-09-24\|ESTRUTURA\|289\|193\|350\|-96\|diverge_acima_60\|par\|4\|trabalhou \|n_batidas=4` |
| 10 | 34 | `ESTRUTURA 2\|854\|2026-10-04\|ESTRUTURA\|718\|7\|7\|-711\|diverge_acima_60\|par\|2\|trabalhou \|n_batidas=2` |
| 10 | 35 | `ESTRUTURA 2\|864\|2026-10-12\|ESTRUTURA\|509\|449\|509\|-60\|diverge_10_60\|par\|4\|feriado \|n_batidas=4` |
| 10 | 36 | `ESTRUTURA 3\|876\|2026-09-21\|ESTRUTURA\|550\|665\|722\|115\|diverge_acima_60\|par\|1\|em_aberto \|n_batidas=4` |
| 10 | 37 | `ESTRUTURA 2\|988\|2026-10-10\|ESTRUTURA\|0\|180\|180\|180\|esp_zero_e6_trabalho\|par\|2\|em_aberto \|n_batidas=2` |
| 11 | 47 | `ESTRUTURA 3\|112\|2026-10-21\|ESTRUTURA\|546\|838\|838\|292\|diverge_acima_60\|par\|2\|trabalhou \|n_batidas=2` |
| 11 | 48 | `ESTRUTURA 3\|112\|2026-10-22\|ESTRUTURA\|541\|835\|835\|294\|diverge_acima_60\|par\|2\|trabalhou \|n_batidas=2` |
| 11 | 51 | `ESTRUTURA 3\|114\|2026-11-08\|ESTRUTURA\|439\|429\|499\|-10\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | 52 | `ESTRUTURA 3\|114\|2026-11-15\|ESTRUTURA\|499\|440\|499\|-59\|diverge_10_60\|par\|4\|feriado \|n_batidas=4` |
| 11 | 53 | `ESTRUTURA 3\|130\|2026-10-29\|ESTRUTURA\|335\|672\|730\|337\|diverge_acima_60\|par\|1\|em_aberto \|n_batidas=4` |
| 11 | 56 | `ESTRUTURA 2\|200\|2026-11-03\|ESTRUTURA\|420\|598\|720\|178\|diverge_acima_60\|par\|5\|trabalhou \|n_batidas=8` |
| 11 | 57 | `ESTRUTURA 2\|220\|2026-11-10\|ESTRUTURA\|337\|430\|486\|93\|diverge_acima_60\|par\|1\|em_aberto \|n_batidas=4` |
| 11 | 63 | `ESTRUTURA 2\|252\|2026-11-18\|ESTRUTURA\|550\|596\|610\|46\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | 64 | `ESTRUTURA 2\|252\|2026-11-19\|ESTRUTURA\|554\|599\|613\|45\|diverge_10_60\|par\|4\|trabalhou \|n_batidas=4` |
| 11 | 66 | `ESTRUTURA 2\|302\|2026-11-20\|ESTRUTURA\|296\|0\|0\|-296\|e6_zero_esp_trabalho\|par\|0\|em_aberto \|n_batidas=0` |
| 11 | 67 | `ESTRUTURA 2\|334\|2026-11-17\|ESTRUTURA\|300\|682\|805\|382\|diverge_acima_60\|par\|4\|em_aberto \|n_batidas=4` |
| 11 | 69 | `ESTRUTURA 2\|382\|2026-11-11\|ESTRUTURA\|437\|854\|949\|417\|diverge_acima_60\|par\|5\|trabalhou \|n_batidas=8` |
| 11 | 73 | `ESTRUTURA 2\|874\|2026-10-22\|ESTRUTURA\|667\|383\|383\|-284\|diverge_acima_60\|par\|3\|trabalhou \|n_batidas=2` |
| 11 | 74 | `ESTRUTURA 2\|884\|2026-11-08\|ESTRUTURA\|679\|699\|739\|20\|diverge_10_60\|par\|4\|rejeitado \|n_batidas=4` |
| 11 | 77 | `ESTRUTURA 2\|922\|2026-11-01\|ESTRUTURA\|1382\|68\|68\|-1314\|diverge_acima_60\|par\|4\|trabalhou \|n_batidas=2` |
| 11 | 79 | `ESTRUTURA 2\|935\|2026-11-18\|ESTRUTURA\|720\|160\|160\|-560\|diverge_acima_60\|par\|2\|trabalhou \|n_batidas=2` |
| 11 | 80 | `ESTRUTURA 3\|996\|2026-10-28\|ESTRUTURA\|0\|580\|580\|580\|esp_zero_e6_trabalho\|par\|1\|folga \|n_batidas=2` |
| 11 | 81 | `ESTRUTURA 3\|996\|2026-11-10\|ESTRUTURA\|443\|1026\|1116\|583\|diverge_acima_60\|par\|5\|em_aberto \|n_batidas=6` |

**Soma na ordem das tabelas**

- Comp. 10: `8 + 0 + 1 + 1 + 1 + 0 + 17 = 28`. `r1_dono_20261204.txt:4, :10–37`
- Comp. 11: `7 + 10 + 0 + 0 + 0 + 2 + 18 = 37`. `r1_dono_20261204.txt:40, :46–82`
- **Total: `28 + 37 = 65`**, com `30` atribuídas a obras e `35` em SEM DONO. `r1_dono_20261204.txt:10–37, :46–82`

## 04/12 22:08 · sessao 3967011c9f92 · RAZAO-DA-SOBRA · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: volta c22 (A=3 B=0 C=0) | onde: app/colaboradores/tests/test_feriado_previa_da_marca.py:202  
leis lidas: LEI-AKITA 1 e 5 (CLAUDE.md:11, CLAUDE.md:22), L-070 e L-074 (app/docs/LEIS.md:97, app/docs/LEIS.md:101), esmeril (app/ruff.toml:5).

1. **A — `test_PROVA_a_MORDE_a_porta_sem_savepoint_agenda_on_commit`.** O traceback mostra `recalculos == []` no assert da linha 202. O diff da obra passa `somente_aberta=True` ao agendar o mensal e registra um `EfeitoMensalDeUmDia`. O filtro do teste ainda procura a função `_rodar` pelo módulo e pelo `__qualname__`. Em memória, com o agendamento simulado, o filtro reteve 1 callback na base `0d867ae71`, 0 na wt e 1 na main `54f9b267e`. O callback da wt executou quando chamado diretamente. Reaplicar o diff mantém a incompatibilidade. `app/ponto/portas/celula.py:889`, `app/ponto/services/fechamento.py:2024`, `app/ponto/services/efeito_mensal.py:11`, `app/colaboradores/tests/test_feriado_previa_da_marca.py:200`, `54f9b267e:app/ponto/services/fechamento.py:2028`.

2. **A — `test_contagem_dos_asserts_igual_ao_main`.** O traceback acusa `71 != 66` nas linhas 83 e 52. O diff `7d64701b2` acrescentou cinco asserts contados pelo selo, nas linhas **231, 235, 237, 238 e 245**. Conferi com o contador AST do próprio selo: base e main têm **66/66** (contados/esperados), e a wt tem **71/66**. Reaplicar o diff sobre `54f9b267e` mantém o desvio. `app/chamados/tests/test_e4b_c4v7_memoria.py:188`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:25`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:31`, `54f9b267e:app/chamados/tests/test_e4c_f5_duble_conforme.py:24`.

3. **A — `test_ruff_zero`.** O traceback na linha 24 registra retorno `1` e 11 ocorrências de **B023**: funções definidas no laço capturam variáveis da iteração. Todas foram introduzidas pelo teste novo de `7d64701b2`, em `app/chamados/tests/test_e4b_c4v7_memoria.py` nas posições **203:24, 209:21, 210:21, 211:21, 214:83, 216:66, 218:61, 222:21, 227:21, 227:53 e 228:21**. A main tem o mesmo arquivo da base. Reaplicar o diff traz as 11 ocorrências. `app/core/tests/test_contract_esmeril.py:24`, `app/chamados/tests/test_e4b_c4v7_memoria.py:188`, `app/ruff.toml:5`.

**Volta c22 antes da nova inteira.** A lista de mudanças é toda em testes. [nao verificado]

- Fazer o MORDE reconhecer `EfeitoMensalDeUmDia` pelo tipo e pelo ID do colaborador, executar o callback capturado e manter a prova da chamada de dezembro/2026. Manter também a prova de zero callbacks após desfazer o savepoint. `app/ponto/services/efeito_mensal.py:6`, `app/colaboradores/tests/test_feriado_previa_da_marca.py:190`, `app/colaboradores/tests/test_feriado_previa_da_marca.py:206`.
- Dar a cada caso do teste E4B um escopo próprio para `gravar`, `preparar` e `efeito`, preservando os cinco asserts. Registrar **71** no selo de `test_e4b_c4v7_memoria` e preservar o **138** que a main já registra para `test_e3_degrau_dono_e_porta`. Zero `try/except` novo. `app/chamados/tests/test_e4b_c4v7_memoria.py:188`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:25`, `54f9b267e:app/chamados/tests/test_e4c_f5_duble_conforme.py:21`.

Com a c22 recomposta sobre `54f9b267e`, o próximo run é a inteira pre-opus. Resultado pós-c22 [nao verificado]. `.claude/skills/suite-e-pistas/SKILL.md:11`.

## 04/12 22:00 · sessao 8eb097aa7ea4 · TELA-LINK-CALENDARIO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code validar o RED de renderização e rodar a suíte | onde: app/core/tests/test_selo_volta_ao_contexto.py:684  
leis lidas: LEI-AKITA 2 e 11 (`CLAUDE.md:14`, `CLAUDE.md:35`), L-126 (`app/docs/LEIS.md:147`), juiz único e aval TELA-LINK-CALENDARIO (`app/docs/CORTES.md:663`, `app/docs/PROMPTS.md:3484`), RED-CERTO (`app/docs/PROMPTS.md:3258`, `app/docs/PROMPTS.md:3265`). CINCO-RESPOSTAS item 4 conforme o brief, íntegra [nao verificado].

O partial publica `CHAVES_PERIODO_VOLTA` em `data-chaves-periodo`, e o JavaScript lê o atributo ao montar o envelope. O censo encontrou um único literal restante, na declaração canônica. A entrega está em `app/msg_c8.txt:3`. `app/core/templatetags/nav_extras.py:56`, `app/templates/core/_posicao_volta.html:81`, `app/r.md:5`.

- **Mutante do selo.** Repor o array literal no JavaScript derrubou o selo pela mesma asserção que falhou na base `4289e7ef3`. Com a cura, passaram os 14 testes locais selecionados. `app/templates/core/_posicao_volta.html:81`, `app/core/tests/test_selo_volta_ao_contexto.py:699`, `app/r.md:18`.
- **Mutante da tag.** Devolver JSON de uma lista fixa fez a sonda isolada perder `trimestre` quando a constante foi estendida. A falta de `django.template` impediu a execução do teste de renderização. RED, mutante pelo renderizador, Chromium e suíte inteira [nao verificado]. `app/core/tests/test_selo_volta_ao_contexto.py:684`, `app/r.md:19`, `app/r.md:20`.

## 04/12 21:59 · sessao 278e5a38e7fc · REMEDE-FIM-DE-FESTA-0412 · sonda · origem=Code

RESUMO: achado | proximo: encaminhar os achados de ESTRUTURA à fila 1 | onde: app/ponto/management/commands/e6_oraculo.py:430  
leis lidas: L-002 (app/docs/LEIS.md:60), L-099 (app/docs/LEIS.md:122), L-114 (app/docs/LEIS.md:154), CODEX-SONDA-LEITURA (bin/codex_pergunta.sh:21), CODEX-FECHA-A-VOLTA-VIVA (.claude/skills/codex-e-agentes/SKILL.md:59)

No dado fornecido, o único retorno exibido é `rc_sombra=0`. A conferência com o registro original fica [nao verificado].

```text
sonda_leitura: script.py [2d718b8e62681024] no cpuset 4-7, lendo sombra como leitor (LEITURA)

AUTORIDADE {'dia_sem_lavratura_no_espelho': 9279, 'dias_comparados': 7811, 'bate_ate_10min': 7456, 'dia_batida_impar': 400, 'diverge_acima_60': 270, 'dono_BATIDA': 245, 'impar_que_DIVERGE': 254, 'impar_no_conjunto_do_dia': 249, 'impar_dentro_da_faixa': 216, 'dia_isento_ou_ausencia': 1734, 'e6_zero_esp_trabalho': 23, 'dono_CADASTRO': 73, 'esp_zero_e6_trabalho': 41, 'impar_FORA_da_faixa': 38, 'dia_sem_trabalho_ambos': 147, 'impar_que_BATE': 146, 'dono_ESTRUTURA': 37, 'esp_desconta_janela_declarada': 280, 'diverge_10_60': 21, 'impar_SO_POR_CORTE_do_oraculo': 5}
AUTORIDADE erros no espelho: 0
AUTORIDADE BATE (ate 10 min): 95.5% de 7811 dias comparados
AUTORIDADE dos que divergem: 216 dentro da faixa piso..teto (indecidivel sem DNA), 38 FORA da faixa (contraditorio)
AUTORIDADE paridade de quem: 249 com contagem impar no conjunto do dia (falta OU sobra batida), 5 partidos SO pelo corte do proprio oraculo
AUTORIDADE ESTRUTURA    37 dia-colab     165.1 h   22 colabs   o sistema se contradiz ou calcula errado DADO o cadastro -- fila 1
AUTORIDADE CADASTRO     73 dia-colab     284.3 h   33 colabs   o DNA nao descreve as batidas -- lista do admin, nao codigo
AUTORIDADE BATIDA      245 dia-colab    1339.7 h  124 colabs   falta ou sobra batida -- lista do admin, nao codigo
AUTORIDADE SOMA        355   <- tem de ser igual a soma das classes (355)
AUTORIDADE colabs com divergencia: 157
CSV_POR_DONO {'BATIDA': 245, 'CADASTRO': 73, 'ESTRUTURA': 37} TOTAL 355
CSV_PARIDADE {('IMPAR', 'BATIDA'): 200, ('par', 'CADASTRO'): 21, ('IMPAR', 'CADASTRO'): 52, ('par', 'ESTRUTURA'): 35, ('par', 'BATIDA'): 45, ('IMPAR', 'ESTRUTURA'): 2}
CAB emp|colab|dia|dono_da_divergencia|esp_min|piso_min|teto_min|dif|classe|paridade|dono_da_paridade|veredito
ESTRUTURA 4|37|2026-11-14|ESTRUTURA|241|0|0|-241|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 3|112|2026-10-21|ESTRUTURA|546|838|838|292|diverge_acima_60|par|2|trabalhou |n_batidas=2
ESTRUTURA 3|112|2026-10-22|ESTRUTURA|541|835|835|294|diverge_acima_60|par|2|trabalhou |n_batidas=2
ESTRUTURA 3|113|2026-10-30|ESTRUTURA|242|0|0|-242|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 3|113|2026-11-01|ESTRUTURA|241|0|0|-241|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 3|114|2026-11-08|ESTRUTURA|439|429|499|-10|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 3|114|2026-11-15|ESTRUTURA|499|440|499|-59|diverge_10_60|par|4|feriado |n_batidas=4
ESTRUTURA 3|130|2026-10-29|ESTRUTURA|335|672|730|337|diverge_acima_60|par|1|em_aberto |n_batidas=4
ESTRUTURA 2|200|2026-10-29|ESTRUTURA|180|0|0|-180|e6_zero_esp_trabalho|par|3|em_aberto |n_batidas=0
ESTRUTURA 2|200|2026-11-02|ESTRUTURA|180|0|0|-180|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 2|200|2026-11-03|ESTRUTURA|420|598|720|178|diverge_acima_60|par|5|trabalhou |n_batidas=8
ESTRUTURA 2|220|2026-11-10|ESTRUTURA|337|430|486|93|diverge_acima_60|par|1|em_aberto |n_batidas=4
ESTRUTURA 2|252|2026-11-09|ESTRUTURA|551|597|610|46|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-10|ESTRUTURA|551|598|611|47|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-11|ESTRUTURA|550|598|611|48|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-13|ESTRUTURA|551|597|611|46|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-17|ESTRUTURA|553|598|612|45|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-18|ESTRUTURA|550|596|610|46|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-11-19|ESTRUTURA|554|599|613|45|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|296|2026-11-02|ESTRUTURA|345|0|0|-345|e6_zero_esp_trabalho|par|0|trabalhou |n_batidas=0
ESTRUTURA 2|302|2026-11-20|ESTRUTURA|296|0|0|-296|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 2|334|2026-11-17|ESTRUTURA|300|682|805|382|diverge_acima_60|par|4|em_aberto |n_batidas=4
ESTRUTURA 2|382|2026-11-10|ESTRUTURA|418|0|0|-418|e6_zero_esp_trabalho|par|3|trabalhou |n_batidas=0
ESTRUTURA 2|382|2026-11-11|ESTRUTURA|437|854|949|417|diverge_acima_60|par|5|trabalhou |n_batidas=8
ESTRUTURA 2|516|2026-10-23|ESTRUTURA|361|0|0|-361|e6_zero_esp_trabalho|par|2|folga |n_batidas=0
ESTRUTURA 2|727|2026-11-10|ESTRUTURA|307|0|0|-307|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 2|841|2026-11-16|ESTRUTURA|178|0|0|-178|e6_zero_esp_trabalho|par|2|folga |n_batidas=0
ESTRUTURA 2|874|2026-10-22|ESTRUTURA|667|383|383|-284|diverge_acima_60|par|3|trabalhou |n_batidas=2
ESTRUTURA 2|884|2026-11-08|ESTRUTURA|679|699|739|20|diverge_10_60|par|4|rejeitado |n_batidas=4
ESTRUTURA 3|909|2026-11-11|ESTRUTURA|831|245|374|-586|diverge_acima_60/FORA|IMPAR|CORTE_do_oraculo|em_aberto |n_batidas=4
ESTRUTURA 2|922|2026-10-29|ESTRUTURA|577|402|478|-175|diverge_acima_60|par|3|trabalhou |n_batidas=4
ESTRUTURA 2|922|2026-11-01|ESTRUTURA|1382|68|68|-1314|diverge_acima_60|par|4|trabalhou |n_batidas=2
ESTRUTURA 2|922|2026-11-02|ESTRUTURA|419|282|479|-137|diverge_acima_60/faixa|IMPAR|CORTE_do_oraculo|trabalhou |n_batidas=4
ESTRUTURA 2|935|2026-11-18|ESTRUTURA|720|160|160|-560|diverge_acima_60|par|2|trabalhou |n_batidas=2
ESTRUTURA 3|996|2026-10-28|ESTRUTURA|0|580|580|580|esp_zero_e6_trabalho|par|1|folga |n_batidas=2
ESTRUTURA 3|996|2026-11-10|ESTRUTURA|443|1026|1116|583|diverge_acima_60|par|5|em_aberto |n_batidas=6
ESTRUTURA 2|1010|2026-11-05|ESTRUTURA|982|687|747|-295|diverge_acima_60|par|3|trabalhou |n_batidas=4
FIM_LISTA
E6_COLABS_DIVERGENTES 157
FIM_SONDA
rc_sombra=0
```

## 04/12 21:58 · sessao e52304cbb68a · RESOLVER-F1 · construtor · origem=Code

RESUMO: verde | proximo: Code confere o RED e os mutantes, roda a suíte e encaminha ao opus | onde: app/chamados/juizes.py:823  
leis lidas: 4a Tabuleiro e Lâmpadas (`.claude/skills/crons-e-tabuleiro/SKILL.md:11`), LEI-AKITA (`CLAUDE.md:11`, `:14`, `:22`, `:29`, `:57`, `:69`), L-070/L-073/L-099/L-110/L-121/L-123/L-126 (`app/docs/LEIS.md:97`, `:100`, `:122`, `:136`, `:142`, `:144`, `:147`), O306 cura 2 (`app/chamados/tests/test_selo_batida_com_origem.py:87`) e RED-CERTO (`app/docs/PROMPTS.md:3225`, `:3258`, `:3265`).

Sem `SLOT`, o juiz lê o instante local de cada luz cobrada em `periodos_do_dia`. A vinculada viva precisa coincidir em data civil, minuto e tipo. Quando há corte, ele é aplicado ao timestamp completo. Com duas pausas, a pergunta de volta exige prova das duas voltas. A leitura está fora do `except` preexistente e usa o alinhamento entre ata e DNA exigido pelo leitor de papéis. `app/chamados/juizes.py:813`, `:823`, `:1034`, `app/ponto/juiz_batida.py:200`, `:241`.

**RED-CERTO.** Os cinco testes novos produziram sete falhas de asserção na fonte inicial da cópia. Na cura, passaram 56 testes sem banco. Nos dois testes de tipo, o controle com ambas as voltas corretas dá o RED na base e cada negativo derruba sua própria mutação. A correspondência do hash Git informado, a suíte integral e a certificação ficam [nao verificado]. `app/chamados/tests/test_sentinela_volta5_sem_banco.py:78`, `app/chamados/tests/test_os6_relogio_memoria.py:358`, `ponto/tests/test_resolver_f1a.py:355`.

| Caso | Mutante derrubado |
|---|---|
| Outro dia e virada | Comparar só `HH:MM` aceita a vinculada de outro dia. Ancorar a luz na data da pergunta recusa a vinculada correta de D+1. `app/chamados/tests/test_sentinela_volta5_sem_banco.py:83` |
| Depois do corte | Remover `timestamp__lte=agora` aceita a batida futura, inclusive um segundo após o corte no mesmo minuto. `app/chamados/tests/test_sentinela_volta5_sem_banco.py:106` |
| Duas pausas | Restringir a leitura a uma lâmpada recusa as duas voltas provadas. Trocar `all` por `any` aceita uma volta sozinha. `app/chamados/tests/test_sentinela_volta5_sem_banco.py:117` |
| Tipo da vinculada | Remover `.filter(tipo=tipo_marco)` aceita vinculada `S` para a luz `E` com `tipo_real='E'`. `app/chamados/tests/test_sentinela_volta5_sem_banco.py:125` |
| Tipo real da luz | Remover a comparação com `tipo_real` aceita vinculada `E` para a luz com `tipo_real='S'`. `app/chamados/tests/test_sentinela_volta5_sem_banco.py:133` |

**Efeito esperado nos 55.** O anexo `c9b_r.md`, na seção “Efeito esperado nos 55”, relata 26 coincidências, 24 lâmpadas apagadas e 5 com outra luz. As 26 coincidências ainda precisam passar pelas guardas de instante e corte. As outras 29 ficam sem prova por vínculo segundo o recorte do anexo. A projeção de 40 ou 41 `True` e 14 ou 15 `False` depende de as 26 coincidências passarem e das saídas por destino ou retratação. O total da c9c nos 55 fica [nao verificado]. `app/chamados/juizes.py:823`, `:854`, `:865`.

**Quem mais lê o `True→False`.** Nos sete caminhos abaixo, a decisão de lastro vem do mesmo juiz ou do veredito lavrado por ele. `app/chamados/juizes.py:727`, `app/chamados/veredito_lavrado.py:263`.

| Leitor | Efeito |
|---|---|
| `vigia_carimbo` | `com_registro` vira `slot_nao_derivavel` e entra em `resposta_enviada_sem_gravacao`. O vigia usa o slot da mesma autoridade. A descrição da classe ainda pressupõe ausência de vínculo. `app/chamados/services/vigia_carimbo.py:44`, `:65`, `:134` |
| `passivo_validado` | Conta a classe como `fora_do_escopo` e pula o plantio. Sob a trava, relê a classificação do vigia. `app/chamados/services/passivo_validado.py:57`, `:336`, `:457` |
| `explicador` | Quando chega à guarda, sai de `resolvida` para o diagnóstico de `validada_sem_gravar`. Para `PLANTIO_SEM_TS`, o diagnóstico usa o motivo do slot e termina antes da busca própria de vizinhas que existe no ramo `SLOT`. `app/chamados/services/explicador.py:47`, `:120` |
| `veredito_lavrado` | A próxima lavra produz `nao`. O backfill lê o mesmo juiz. `app/chamados/veredito_lavrado.py:263`, `app/chamados/management/commands/backfill_veredito_lavrado.py:105` |
| `raiox` | O `sim` gravado continua excluindo a pergunta do crédito até a relavra. Sem valor lavrado, a checagem individual de pergunta carimbada consulta o juiz. `app/chamados/services/raiox.py:150`, `:199`, `:208` |
| `disputa_emissao` | O S143 pula o carimbo da respondida quando a guarda recebe `False`. `app/chamados/services/disputa_emissao.py:2125` |
| `materializacao` | O S144 pula a pendente. A guarda pós-plantio usa o mesmo retorno e reverte a operação se ele reprovar. `app/chamados/services/materializacao.py:2112`, `:2417` |

O C6 inverte o retorno quando chega ao último degrau. O vigia de fio morto conta a classe do vigia de carimbo, e o auditor usa o retorno em I6 e S6. Ajustei e conferi os 11 deslocamentos da sonda que identifica o ramo executado. `app/chamados/juizes.py:1618`, `app/chamados/services/vigia_fio.py:452`, `app/chamados/management/commands/auditar_invariantes_chamados.py:543`, `:1198`, `app/chamados/management/commands/medir_ramo_slot_celula.py:23`.

Mensagem de commit pronta para o Code. [app/msg_c9c.txt](/home/ronald/wt-codex-resolver-f1-124621/app/msg_c9c.txt:1) [nao verificado]

## 04/12 21:51 · sessao c56ad6169804 · REMEDE-FIM-DE-FESTA-0412 · sonda · origem=Code

RESUMO: achado | proximo: triagem de ESTRUTURA na fila 1 | onde: app/ponto/management/commands/e6_oraculo.py:430  
leis lidas: LEI-AKITA 8 (CLAUDE.md:29), L-077 (app/docs/LEIS.md:104), L-099 (app/docs/LEIS.md:122), L-114 (app/docs/LEIS.md:154)

O dado raspado da competência 10/2026 traz um único `rc_sombra`, igual a `0`. A execução original, o hash do `script.py` e a completude da saída fora do trecho fornecido ficam [nao verificado].

```text
sonda_leitura: script.py [39f8efa516ee497a] no cpuset 4-7, lendo sombra como leitor (LEITURA)

AUTORIDADE {'dia_sem_lavratura_no_espelho': 10703, 'dias_comparados': 7544, 'bate_ate_10min': 7236, 'dia_isento_ou_ausencia': 1866, 'dia_batida_impar': 349, 'impar_que_BATE': 147, 'esp_zero_e6_trabalho': 36, 'dono_BATIDA': 209, 'diverge_acima_60': 223, 'impar_que_DIVERGE': 202, 'impar_no_conjunto_do_dia': 201, 'impar_FORA_da_faixa': 35, 'impar_dentro_da_faixa': 167, 'dono_CADASTRO': 71, 'e6_zero_esp_trabalho': 19, 'dia_sem_trabalho_ambos': 151, 'esp_desconta_janela_declarada': 256, 'dono_ESTRUTURA': 28, 'diverge_10_60': 30, 'impar_SO_POR_CORTE_do_oraculo': 1}
AUTORIDADE erros no espelho: 0
AUTORIDADE BATE (ate 10 min): 95.9% de 7544 dias comparados
AUTORIDADE dos que divergem: 167 dentro da faixa piso..teto (indecidivel sem DNA), 35 FORA da faixa (contraditorio)
AUTORIDADE paridade de quem: 201 com contagem impar no conjunto do dia (falta OU sobra batida), 1 partidos SO pelo corte do proprio oraculo
AUTORIDADE ESTRUTURA    28 dia-colab      97.6 h   17 colabs   o sistema se contradiz ou calcula errado DADO o cadastro -- fila 1
AUTORIDADE CADASTRO     71 dia-colab     283.3 h   31 colabs   o DNA nao descreve as batidas -- lista do admin, nao codigo
AUTORIDADE BATIDA      209 dia-colab    1013.3 h  119 colabs   falta ou sobra batida -- lista do admin, nao codigo
AUTORIDADE SOMA        308   <- tem de ser igual a soma das classes (308)
AUTORIDADE colabs com divergencia: 148
CSV_POR_DONO {'BATIDA': 209, 'CADASTRO': 71, 'ESTRUTURA': 28} TOTAL 308
CSV_PARIDADE {('par', 'BATIDA'): 44, ('IMPAR', 'BATIDA'): 165, ('IMPAR', 'CADASTRO'): 37, ('par', 'CADASTRO'): 34, ('par', 'ESTRUTURA'): 28}
CAB emp|colab|dia|dono_da_divergencia|esp_min|piso_min|teto_min|dif|classe|paridade|dono_da_paridade|veredito
ESTRUTURA 4|37|2026-10-05|ESTRUTURA|241|0|0|-241|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 4|37|2026-10-09|ESTRUTURA|241|0|0|-241|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 3|129|2026-10-12|ESTRUTURA|0|779|779|779|esp_zero_e6_trabalho|par|2|em_aberto |n_batidas=2
ESTRUTURA 2|218|2026-10-15|ESTRUTURA|105|0|0|-105|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 2|252|2026-09-23|ESTRUTURA|548|594|608|46|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-09-24|ESTRUTURA|552|598|611|46|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-09-25|ESTRUTURA|556|604|616|48|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-09-28|ESTRUTURA|535|581|595|46|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-10-01|ESTRUTURA|545|590|605|45|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-10-02|ESTRUTURA|545|593|606|48|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-10-06|ESTRUTURA|551|597|611|46|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|252|2026-10-09|ESTRUTURA|544|592|604|48|diverge_10_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|348|2026-10-11|ESTRUTURA|0|665|665|665|esp_zero_e6_trabalho|par|1|folga |n_batidas=2
ESTRUTURA 2|369|2026-10-12|ESTRUTURA|476|416|476|-60|diverge_10_60|par|4|feriado |n_batidas=4
ESTRUTURA 2|382|2026-09-21|ESTRUTURA|403|792|956|389|diverge_acima_60|par|5|trabalhou |n_batidas=8
ESTRUTURA 2|382|2026-09-30|ESTRUTURA|364|0|0|-364|e6_zero_esp_trabalho|par|2|trabalhou |n_batidas=0
ESTRUTURA 2|451|2026-09-23|ESTRUTURA|707|718|718|11|diverge_10_60|par|2|em_aberto |n_batidas=2
ESTRUTURA 2|451|2026-09-25|ESTRUTURA|705|718|718|13|diverge_10_60|par|2|em_aberto |n_batidas=2
ESTRUTURA 2|478|2026-09-25|ESTRUTURA|719|8|8|-711|diverge_acima_60|par|2|trabalhou |n_batidas=2
ESTRUTURA 3|515|2026-10-09|ESTRUTURA|244|0|0|-244|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 3|515|2026-10-11|ESTRUTURA|245|0|0|-245|e6_zero_esp_trabalho|par|0|em_aberto |n_batidas=0
ESTRUTURA 2|723|2026-10-08|ESTRUTURA|440|345|500|-95|diverge_acima_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 3|746|2026-09-24|ESTRUTURA|289|193|350|-96|diverge_acima_60|par|4|trabalhou |n_batidas=4
ESTRUTURA 2|841|2026-10-20|ESTRUTURA|681|522|701|-159|diverge_acima_60|par|4|em_aberto |n_batidas=4
ESTRUTURA 2|854|2026-10-04|ESTRUTURA|718|7|7|-711|diverge_acima_60|par|2|trabalhou |n_batidas=2
ESTRUTURA 2|864|2026-10-12|ESTRUTURA|509|449|509|-60|diverge_10_60|par|4|feriado |n_batidas=4
ESTRUTURA 3|876|2026-09-21|ESTRUTURA|550|665|722|115|diverge_acima_60|par|1|em_aberto |n_batidas=4
ESTRUTURA 2|988|2026-10-10|ESTRUTURA|0|180|180|180|esp_zero_e6_trabalho|par|2|em_aberto |n_batidas=2
FIM_LISTA
E6_COLABS_DIVERGENTES 148
FIM_SONDA
rc_sombra=0
```

## 04/12 21:43 · sessao 6ef2e112f562 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

Entreguei a mensagem da f26 com a linha LEI-AKITA e os oito leitores do anexo, além do relatório do RED. [msg_f26.txt](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/msg_f26.txt:11) · [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:1)

No ensaio em memória, o teste fechou um turno em 14/09 com entrada PK 101 e saída PK 102, atribuiu ambas a 14/09 e registrou dois SELECTs simulados. Substituir `escalas_ata = candidatos` por `escalas_ata = {}` fez a asserção falhar com dois turnos abertos e `102 → 15/09`. Substituir a atribuição por `pass` fez o teste falhar pelo terceiro SELECT simulado. [Teste](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/tests/test_vinculo_do_dia_pela_celula.py:165) · [Atribuição mutada](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/turnos.py:3043) [nao verificado]

Atualizei o comentário no teste do reconciliador para indicar que o C3 confere a ordem relativa dos três receivers. A descrição antiga está em `signals.py` e ficou fora do diff pelo limite desta volta a arquivos de teste e entrega. [Comentário do teste](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/chamados/tests/test_reconciliador_gatilhos.py:71) · [Comentário em produção](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/signals.py:222) [nao verificado]

A execução com Django parou na importação de `django.db`. A suíte e a certificação pelo Code e pelo opus ficam [nao verificado]. [Registro da execução](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:16) [nao verificado]

## 04/12 21:38 · sessao 56f9652a3690 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

C5b entregue na cópia. Os três executores consultam `pode_executar_csf` e tiram o texto da retratação da lavra. O receiver usa o mesmo savepoint e registro de falha no nascimento e na reabertura. [Censo e entrega](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/msg_c5b.txt:3) · [Relato](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:5)

Passaram 87 testes locais sem banco. Os dois testes da órfã passaram em memória e os 17 mutantes falharam por asserção. [Execução local](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:36) [nao verificado]

- Os mutantes do juiz retiram o teto de hoje, o encerramento do dia, o veto de marco pendente, `veredito_via`, a orfandade ou a guarda de conversa. [Manifesto](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/mut_c5b.json:10)
- Os de C, D e E restringem o vigia a `batida_ausente`, retiram os campos da primeira gravação da ausência, dispensam o carimbo da folga, restauram o atalho sem lavra ou a frase “após a reescrita”, leem a grade, pulam o juiz no cartório ou retiram o savepoint ou o registro da falha. [REDs](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:17)
- Os dois da órfã pulam a consulta antes de retratar ou ocultam a órfã do placar. [Guardas da órfã](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:33)

**Bloqueia 1.** O selo do chokepoint parou no import de `django.contrib`, antes de medir SQL. Delta de consultas, suíte inteira e parecer do opus [nao verificado]. [Registro do bloqueio](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:41) [nao verificado]

## 04/12 21:36 · sessao 79b74d96a86c · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: fazer o teste falhar sem a geradora da ata e conferir a mensagem do commit | onde: app/ponto/tests/test_vinculo_do_dia_pela_celula.py:139
leis lidas: LEI-AKITA (CLAUDE.md:8), RED adversarial (CLAUDE.md:22), trava juiz novo (CLAUDE.md:69), L-020 (app/docs/LEIS.md:71), L-060 (app/docs/LEIS.md:94), L-087 (app/docs/LEIS.md:119), L-123 (app/docs/LEIS.md:144).

1. **O teste de reuso deixa passar a perda da ata.** O mutante `escalas_ata = {}` mantém as duas consultas de candidatos e descarta a geradora só na leitura da ata. No ensaio em memória, com dublê de carga, tanto a cópia quanto o mutante fecharam o par diurno `08:00 E → 17:00 S`. O teste conta consultas e compara apenas `(dia, aberto)`, então aceita os dois caminhos. app/ponto/turnos.py:3039, app/ponto/juiz_batida.py:202, app/ponto/tests/test_vinculo_do_dia_pela_celula.py:139.

   **Contraexemplo além do golden.** Em 14/09, a célula de B declara entrada às 19:00 e saída às 07:00. A PK 101 chega como `E` às 19:00 e a PK 102 também chega como `E` às 07:00 de 15/09. No mesmo ensaio, a cópia usou a ata e fechou um turno em 14/09, com `102 → 14/09`. O mutante abriu dois turnos e publicou `102 → 15/09`. Esse caso permite cobrar o par por PK e o dia atribuído à saída, além do teto de consultas. app/ponto/juiz_batida.py:284, app/ponto/turnos.py:1291, app/ponto/turnos.py:2971.

2. **O selo da mensagem do commit ficou pendente.** `git log -1` retornou `not a git repository`. O `padrao=` nomeado, o censo declarado em `quem-mais-le=` e a evidência de RED ficam [nao verificado]. O diff reaproveita as instâncias da carga, comportamento compatível com *Identity Map*, e a ata continua consultando `vinculo_do_dia`. O trecho alterado não acrescenta juiz, derivação própria, fallback nem `try/except`. CLAUDE.md:57, app/docs/GLOSSARIO.md:31, app/ponto/turnos.py:3039, app/ponto/juiz_batida.py:168, app/ponto/juiz_batida.py:202.

**Quem mais lê.** A mudança alcança o mapa por PK do app, do espelho e do PDF via espelho, o dia de origem da pergunta no fio, os dias do recálculo na exclusão e os turnos que o núcleo materializa. `CargaDaJanela` passa `self._ata` explicitamente e segue pelo ramo anterior. A presença desses leitores no censo do commit e qualquer mudança observada em produção ficam [nao verificado]. app/api/views.py:1449, app/ponto/services/espelho.py:471, app/relatorios/pdf_espelho.py:598, app/chamados/services/fio.py:1922, app/ponto/registro_batida.py:373, app/ponto/signals.py:27, app/ponto/nucleo.py:49, app/ponto/turnos.py:3158.

**Diferença possível na própria f25.** Se B for encerrado em 13/09 entre a carga de candidatos e o ponto onde a base relia a ata, a releitura pode rejeitar B para 14/09, enquanto a f25 usa o vínculo que carregou antes do encerramento. Com as duas versões de B injetadas em memória no caso noturno, a leitura tardia abriu dois turnos e a carga reaproveitada fechou um. A ocorrência dessa sequência com banco real e a garantia de leitura esperada nesse intervalo ficam [nao verificado]. app/colaboradores/services/vinculo.py:643, app/ponto/turnos.py:1536, app/ponto/turnos.py:3039, app/escala/alimentacao.py:283.

**C3.** O selo agora compara a ordem relativa dos três receivers no dispatch vivo. O comentário junto ao reconciliador ainda descreve a desconexão seguida de reconexão e diz que o selo verifica só presença. app/ponto/tests/test_c3_ordem_dos_receivers_da_batida.py:102, app/chamados/tests/test_reconciliador_gatilhos.py:70, app/ponto/signals.py:222.

A execução local de `test_juiz_unico_eventos` rodou 46 testes e terminou com um erro de importação de `django.db`. Os testes alterados que dependem do banco e a suíte inteira ficam [nao verificado]. app/ponto/tests/test_juiz_unico_eventos.py:453.

## 04/12 21:35 · sessao 014f2a3faaf3 · RESOLVER-F1 · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: corrigir a prova de lastro sem slot e reforçar os testes | onde: app/chamados/juizes.py:817
leis lidas: LEI-AKITA 1, 2, 5 e 8 e trava de juiz novo (CLAUDE.md:11, :14, :22, :29, :69), L-070 (app/docs/LEIS.md:97), L-073 (app/docs/LEIS.md:100), L-121 e L-123 (app/docs/LEIS.md:142, :144).

1. **Batida de outro dia dá lastro.** Em memória, uma pergunta de 10/11/2026 sobre a volta do intervalo, com resposta vigente `20:01`, `PLANTIO_SEM_TS` e lâmpada `E` acesa às `21:00`, recebeu `True` com uma única vinculada `E` de **12/11 às `21:00`**. Também recebeu `True` no corte de **10/11 às `20:30`** com a vinculada daquele dia às **`21:00`**. Nos dois casos o esperado é `False`. O ramo compara só tipo e `HH:MM`. O leitor de papéis da ata já resolve a data da luz em relação ao marco. O ramo anterior também aceitava essas entradas. `app/chamados/juizes.py:810`, `app/chamados/juizes.py:815`, `app/ponto/juiz_batida.py:86`, `app/ponto/juiz_batida.py:241`, `app/docs/LEIS.md:100`.
2. **Duas pausas completas perdem lastro.** Acrescentei à fixture de `25844` uma segunda pausa `22:00–22:30`, com ambas as pausas completas e batidas `E` vinculadas às duas voltas, `21:00` e `22:30`. Com `PLANTIO_SEM_TS`, o ramo anterior retornou `True` e o novo retornou `False`. A leitura booleana confirma as duas voltas, mas `ler_lampada=True` devolve `None` assim que há duas linhas, mesmo com ambas provadas. `app/chamados/tests/test_sentinela_volta5_sem_banco.py:85`, `app/chamados/juizes.py:1015`, `app/chamados/juizes.py:1034`, `app/escala/tests/test_leitores_segundo_intervalo.py:90`.
3. **Os testes deixam passar as duas remoções de guardas de tipo.** Os três testes alterados passaram em memória ao remover somente `.filter(tipo=tipo_marco)` e passaram de novo ao remover somente a comparação com `tipo_real`. No caso `25844`, a fixture troca o tipo da batida e `tipo_real` juntos. Um negativo com lâmpada `E` acesa, `tipo_real='E'` e vinculada `S` no mesmo minuto separa as duas guardas. Os três testes falharam com o ramo anterior do anexo reposto em memória. O RED registrado no commit está [nao verificado]. `app/chamados/tests/test_sentinela_volta5_sem_banco.py:60`, `app/chamados/tests/test_sentinela_volta5_sem_banco.py:98`, `app/chamados/tests/test_sentinela_volta5_sem_banco.py:106`, `app/chamados/juizes.py:820`.

**Quem mais lê.** Quando a entrada passa de `True` para `False`, o vigia troca `com_registro` por `slot_nao_derivavel`, classe que o reparo trata como fora de escopo e cuja descrição no vigia ainda pressupõe ausência de vínculo. O explicador pode deixar de dar `resolvida`, a próxima lavra grava `nao`, e o Raio-X usa o `sim` persistido enquanto ele estiver gravado. O retorno também controla a guarda do S143 e a do carimbo de pendentes no fechamento da disputa. Inclusão desses leitores no censo do commit e impacto em produção [nao verificado]. `app/chamados/services/vigia_carimbo.py:44`, `app/chamados/services/vigia_carimbo.py:65`, `app/chamados/services/passivo_validado.py:57`, `app/chamados/services/explicador.py:120`, `app/chamados/veredito_lavrado.py:263`, `app/chamados/services/raiox.py:150`, `app/chamados/services/disputa_emissao.py:2125`, `app/chamados/services/materializacao.py:2417`.

**Derivação e LEI-AKITA.** O diff reaproveita a leitura da lâmpada e acrescenta, dentro do juiz existente, um critério próprio para atribuir a luz à batida. Essa atribuição por minuto perde o instante que o leitor de papéis já resolve. O `try/except` e a saída pelo destino ou retratação são preexistentes. A consulta da lâmpada e a comparação novas ficam sob esse mesmo `except`. A leitura da linha da ata corresponde à **lâmpada** do glossário, mas a identidade da batida que a acendeu fica sem prova no primeiro contraexemplo. A cópia respondeu `not a git repository` ao `git log -1`. O campo `padrao=` e a correspondência da linha LEI-AKITA do commit com o diff ficam [nao verificado]. `app/chamados/juizes.py:814`, `app/chamados/juizes.py:829`, `app/chamados/juizes.py:849`, `app/ponto/juiz_batida.py:245`, `app/docs/GLOSSARIO.md:13`, `CLAUDE.md:57`.

## 04/12 21:31 · sessao 868963dc7be7 · RAZAO-DA-SOBRA · construtor · origem=Code

Corrigi a fixture do lote misto para chamar `travar_entrega(self.emp.pk)` imediatamente antes de `_outro_dia(DIA_FORA)`. O diff de código se limita a esse teste e preserva `-> resolvido`, a pergunta do vizinho persistida com destino e todas as comparações de rollback. [Fixture e asserções](/home/ronald/wt-codex-razao-da-sobra-181451/app/chamados/tests/test_e4b_c4_orm.py:415) [nao verificado]

O GREEN fornecido registra apenas a falha do lote misto entre os testes ORM. Os 20 testes de `test_e4b_c4v7_memoria.py` passaram. O mutante `sem_rollback`, que remove o rollback do savepoint do dia recusado, falhou em memória na igualdade de P90. O GREEN corrigido e essa mesma falha no ORM seguem [nao verificado]. [Censo e RED](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:5) [nao verificado]

**O mutante mensal morreu pelo motivo certo em memória.** `mensal_sem_declaracao` agenda `_rodar` diretamente. A cerca recusa o callback antes de chamar o escritor, e a asserção de `-> resolvido` recebe `bang:efeito_pos_commit` com `"tabelas": []`. A causa do `ERROR` na pista segue [nao verificado] porque o traceback correspondente não veio no anexo. [Asserção do mensal](/home/ronald/wt-codex-razao-da-sobra-181451/app/chamados/tests/test_e4b_c4v7_memoria.py:226) · [Recusa na cerca](/home/ronald/wt-codex-razao-da-sobra-181451/app/chamados/services/foto_e4b.py:75)

O preflight completo para no enxerto preexistente `foto_antes_C`. Registrei no relatório como rodar o lote misto diretamente para a certificação pelo Code. [r.md](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:1) · [msg_c21.txt](/home/ronald/wt-codex-razao-da-sobra-181451/app/msg_c21.txt:1)

## 04/12 21:26 · sessao 502cb1e22e69 · RAZAO-DA-SOBRA · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: antecipar a trava da Empresa na fixture e conferir GREEN e sem_rollback no ORM | onde: app/chamados/tests/test_e4b_c4_orm.py:429
leis lidas: L-126 e RED-CERTO (app/docs/LEIS.md:147, bin/codex_pergunta.sh:811), L-113 x DINHEIRO 2 (app/docs/LEIS.md:156), Empresa antes de Colaborador (app/folha/export.py:599).

**1. A falha do GREEN é da fixture do teste, pela ordem das travas na transação do `TestCase`.** Os dois tracebacks param na linha 492, que exige `-> resolvido` para o vizinho. As asserções anteriores já passaram, inclusive a recusa do primeiro dia por `fora_da_competencia_alvo`. As checagens de persistência do vizinho e de rollback do recusado vêm depois da falha. `app/chamados/tests/test_e4b_c4_orm.py:483–510`

- **GREEN_c20**, trecho da linha `AssertionError` em `falha_green.txt` → `bang:ordem_travas' : precondicao: vizinho deve ser aceito`. A fixture chama `_outro_dia()` antes do comando, e a fábrica usada na montagem já trava o Colaborador. O registro fica na fila da transação externa do `TestCase`. O comando pede Empresa antes de Colaborador dentro do seu próprio `atomic`, mas o escritor da 09 consulta a fila inteira e encontra o sentinela de Colaborador antes do de Empresa. O mensal declarado roda dentro do savepoint do dia e devolve esse veto à cerca. `app/chamados/tests/test_e4b_c4_orm.py:324–355,429`, `app/chamados/tests/test_e4_backfill.py:39`, `app/chamados/services/disputa_emissao.py:530–539`, `app/chamados/services/trava_do_colaborador.py:16–23`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:360–366`, `app/folha/export.py:623–635`, `app/ponto/services/fechamento.py:1008–1018,2032–2049`
- **RED_base**, trecho da linha `AssertionError` em `falha_base.txt` → `bang:efeito_pos_commit:ponto.services.fechamento.recalcular_por_evento.<locals>._rodar' : precondicao: vizinho deve ser aceito`. Na base com os testes da c20, o vizinho esbarra na recusa do callback mensal sem declaração. A c20 reconhece o tipo `EfeitoMensalDeUmDia` e chega à guarda do escritor. A ocorrência desse cenário na main em produção é [nao verificado]. `app/chamados/tests/test_e4b_c4_orm.py:492`, `app/ponto/services/fechamento.py:2021–2026`, `app/chamados/services/foto_e4b.py:73–88`

**2. A menor correção para o veto observado** é chamar `travar_entrega(self.emp.pk)` no próprio teste, imediatamente antes de `_outro_dia(DIA_FORA)`, para registrar Empresa antes de Colaborador na transação da fixture. Mantenha `-> resolvido`, a pergunta do vizinho persistida com destino e todas as comparações de rollback. O critério no ORM é GREEN passar e `sem_rollback` cair na igualdade de P90, linha 500. Em memória, `sem_rollback` já caiu na igualdade equivalente, linha 89. O resultado no ORM com a fixture corrigida é [nao verificado]. `app/folha/export.py:599–611`, `app/chamados/tests/test_e4b_c4_orm.py:429,492–510`, `app/chamados/tests/e4b_c4_verificar.py:38–43,133–145`, `app/chamados/tests/test_e4b_c4v10_memoria.py:82–91`

**3. Sim, `mensal_sem_declaracao` morre pelo motivo certo no ensaio isolado.** Rodei o teste em memória na cópia. Com a c20 ele passou. Com o mutante, a linha 235 esperava `-> resolvido` e recebeu `bang:efeito_pos_commit:…._rodar`, com `"tabelas": []`. O mutante troca o efeito tipado pelo callback cru, que a cerca recusa antes de chamar o escritor. O placar da pista registra `ERROR` para esse teste. A causa específica desse `ERROR` é [nao verificado], pois o traceback correspondente não veio no anexo. `app/chamados/tests/test_e4b_c4v7_memoria.py:226–246,525–526`, `app/chamados/services/foto_e4b.py:75–90`

## 04/12 21:20 · sessao 3f68c54df58a · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar reconciliador e selo inteiro no mesmo processo | onde: app/msg_f25.txt:11  
leis lidas: C8 (`PLANO_PISCADA.md:10–15`), LEI-AKITA e chokepoint (`CLAUDE.md:8–23,117–125`), L-002, L-020, L-030 e L-126 (`app/docs/LEIS.md:60,71,78,147`).

- **Ordem dos receivers.** O teste desliga os dois receivers numa cópia temporária do registro e do cache do `post_save`. O teste e o selo C3 conferem a ordem ao final. Na prova em memória, o mutante que reconecta no fim da lista fez as duas asserções falharem. `app/chamados/tests/test_reconciliador_gatilhos.py:70–80`, `app/ponto/tests/test_c3_ordem_dos_receivers_da_batida.py:102–110`.
- **SELECT duplicado.** A carga histórica entrega às atas os candidatos já carregados com `mais=`. O mesmo juiz confere a vigência. Com dublês, o teste registrou duas leituras de vínculo. O mutante que repõe `_escalas_da_ata(cids)` registrou três e falhou com `3 != 2`. `app/ponto/turnos.py:3039–3051`, `app/ponto/juiz_batida.py:202–212`, `app/ponto/tests/test_vinculo_do_dia_pela_celula.py:139–150`.

Os tetos **26/32/148** seguem intactos. O verde do selo inteiro depois do reconciliador no PostgreSQL fica **[nao verificado]** pela restrição de acesso a banco. O censo, os mutantes e o comando para o Code estão em [msg_f25.txt](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/msg_f25.txt:3). `app/ponto/tests/test_selo_chokepoint_escrita.py:110,296,277`, `app/config/settings/ci.py:6–18`.

## 04/12 21:17 · sessao 9eb3b36e7c85 · RESOLVER-F1 · construtor · origem=Code

RESUMO: verde | proximo: Code confere o RED e roda a suíte, depois opus verifica | onde: app/chamados/juizes.py:817  
leis lidas: 4a Tabuleiro e Lâmpadas (`.claude/skills/crons-e-tabuleiro/SKILL.md:11`), O306 cura 2 (`app/chamados/tests/test_selo_batida_com_origem.py:87`), LEI-AKITA (`CLAUDE.md:11`, `CLAUDE.md:22`, `CLAUDE.md:57`), L-099/L-110/L-126 (`app/docs/LEIS.md:122`, `app/docs/LEIS.md:136`, `app/docs/LEIS.md:147`) e RED-CERTO (`app/docs/PROMPTS.md:3225`, `app/docs/PROMPTS.md:3258`, `app/docs/PROMPTS.md:3265`).

Sem `SLOT`, o juiz exige que a vinculada viva tenha o tipo esperado e corresponda ao tipo real e ao minuto local da luz gravada para o marco cobrado. A prova usa a precisão da ata (`HH:MM`) e vem de `fato_do_marco_no_espelho`. A resposta vigente segue para o derivador do `SLOT`. `app/chamados/juizes.py:817`, `app/chamados/juizes.py:994`, `app/chamados/juizes.py:372`, `app/ponto/services/cartorio.py:731`.

**RED e mutantes.** #25844 deu `True` com `E 21:00` e resposta `20:01`. Na base, as duas contraprovas deram `True` indevido, com `E 21:01` e com `S 21:00`. #27212 deu `False` com a cura e `True` indevido na base. Restaurar `_plantadas.exists()` matou o mutante nos dois testes. Em #25844, também morreram as mutações que comparavam com a hora declarada, dispensavam a comparação do minuto ou aceitavam o tipo real oposto ao esperado. `app/chamados/tests/test_sentinela_volta5_sem_banco.py:85`, `app/chamados/tests/test_sentinela_volta5_sem_banco.py:106`, `app/chamados/juizes.py:817`.

**Controles.** Passaram 29 testes sem banco, incluindo #23194 e os controles de `SLOT`, além de seis corpos de teste de O306 executados com dados em memória. A execução Django de O306 e a certificação da suíte ficam [nao verificado]. Na execução adicional de c8b, os mesmos 16 erros de importação de `django.db.transaction` apareceram na base e na cura. `app/chamados/tests/test_sentinela_volta5_sem_banco.py:60`, `app/chamados/tests/test_os6_relogio_memoria.py:372`, `app/chamados/tests/test_selo_batida_com_origem.py:76`, `app/chamados/services/trava_do_colaborador.py:9`.

**Efeito esperado nos 55.** A prova por vínculo aceita os **26 que coincidem** e recusa os **24 com lâmpada apagada** e os **5 com outra luz**. No retorno final, destino encerrado fora da janela ainda dá `True`. `obra_168.tsv:2–169`, `app/chamados/juizes.py:817`, `app/chamados/juizes.py:849`.

| Classe | Seguem `True` | Viram `False` |
|---|---:|---:|
| 26 coincidem | 26 | 0 |
| 24 com lâmpada apagada | 9 ou 10 | 14 ou 15 |
| 5 com outra luz | 5 | 0 |
| **Total** | **40 ou 41** | **14 ou 15** |

Entre as 24 apagadas, o trecho mostra 9 destinos encerrados fora da janela e 14 em análise. O desfecho da linha restante fica [nao verificado] porque o anexo termina truncado. `obra_168.tsv:2–169`, `app/chamados/juizes.py:638`, `app/chamados/juizes.py:849`.

**Quem mais lê o retorno.**

- A lavra e o backfill passam a produzir `nao` para os casos que viram `False`. O raio-X lê o lavrado quando presente e consulta o juiz na ausência dele. `app/chamados/veredito_lavrado.py:264`, `app/chamados/management/commands/backfill_veredito_lavrado.py:105`, `app/chamados/services/raiox.py:208`.
- O S143 pula a respondida sem lastro, a checagem pós-plantio reprova e o S144 pula o carimbo. A vitalidade inverte o retorno se chegar ao último degrau. `app/chamados/services/disputa_emissao.py:2126`, `app/chamados/services/materializacao.py:2112`, `app/chamados/services/materializacao.py:2417`, `app/chamados/juizes.py:1613`.
- O explicador segue para o diagnóstico. O vigia passa a `slot_nao_derivavel`, classe lida pelo passivo e pelo censo de fio morto. As sondas mostram o retorno e o auditor o usa em I6 e S6. `app/chamados/services/explicador.py:121`, `app/chamados/services/vigia_carimbo.py:70`, `app/chamados/services/passivo_validado.py:336`, `app/chamados/services/passivo_validado.py:460`, `app/chamados/services/vigia_fio.py:452`, `app/chamados/management/commands/medir_ramo_slot_celula.py:105`, `app/chamados/management/commands/medir_passivo_slot_celula.py:35`, `app/chamados/management/commands/auditar_invariantes_chamados.py:543`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1198`.

Mensagem de commit em [app/msg_c9b.txt](/home/ronald/wt-codex-resolver-f1-124621/app/msg_c9b.txt:1). [nao verificado]

## 04/12 21:16 · sessao ffe295dc039a · TELA-LINK-CALENDARIO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code conferir os REDs e mutantes no Django e rodar a suite | onde: app/requirements.txt:13  
leis lidas: LEI-AKITA 2 e 11 (`CLAUDE.md:14`, `CLAUDE.md:35`), L-126 (`app/docs/LEIS.md:147`), juiz único (`app/docs/CORTES.md:663`) e RED-CERTO (`bin/codex_pergunta.sh:811`). TELA-LINK-CALENDARIO-0412-1015 e CINCO-RESPOSTAS-0412-1815 item 4 conforme o brief.

A cura está na cópia. `destino_volta` e `envelope_volta` leem `CHAVES_PERIODO_VOLTA`. A Central exibe **Voltar** pelo contexto de volta, inclusive sem `foco`. `app/core/respostas.py:33`, `app/core/respostas.py:107`, `app/core/templatetags/nav_extras.py:77`, `app/templates/chamados/painel_gestao.html:12`

- **Período.** O teste falhou no HEAD `a9634b647`, passou com a cura e voltou a falhar ao restaurar o literal `{'mes', 'ano', 'competencia'}` no empacotador. O mutante deixa `trimestre=3` no envelope após a atualização para `4`. `app/core/tests/test_selo_volta_ao_contexto.py:646`, `app/core/templatetags/nav_extras.py:77`
- **Central.** O teste falhou no HEAD, passou com a cura e voltou a falhar ao recolocar `{% if request.GET.foco %}` em volta das tags de retorno. O mutante suprime o link para a origem. `app/core/tests/test_selo_volta_ao_contexto.py:670`, `app/templates/chamados/painel_gestao.html:12`

Os dois testes foram exercitados com adaptadores locais, incluindo renderização isolada do cabeçalho da Central em Jinja. Outros 14 selos passaram diretamente. A execução no Django e a suíte completa ficam [nao verificado]. `app/core/tests/test_selo_volta_ao_contexto.py:327`, `app/requirements.txt:13`

A mensagem está em [app/msg_c7.txt](/home/ronald/wt-codex-tela-link-calendario-103109/app/msg_c7.txt:3), com o censo dos leitores, os dois testes em `RED=` e os quatro selos da c6 em `cobertura=`. [nao verificado]

## 04/12 21:13 · sessao 1e8fd26606a3 · OS6-BOTAO-DO-DIA · construtor · origem=Code

Apliquei as seis curas da c11 na cópia. O C19 recebe o turno julgado como entrada explícita, e as oito comparações integrais da projeção foram preservadas. [r.md](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:6) · [msg_c11.txt](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/msg_c11.txt:3) [nao verificado]

**A rodada final dos oito módulos ficou bloqueada.** O `manage.py test` saiu com rc 1 antes da descoberta, pois `django.core` está ausente. Quatro das oito comparações passaram em memória. As quatro com ORM ficaram [nao verificado]. A rodada auxiliar executou 98 testes, com `OK (skipped=2)`. O Ruff 0.17.4 passou com B023 ativo. A versão fixada pelo projeto ficou [nao verificado]. [Veredito e comando](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:23) [nao verificado]

O teste novo passou com a pergunta do turno de 09/11 e o botão na data civil de 10/11. Em memória, reintroduzir `dia_do_turno` na projeção de `validar` e `decidir` derrubou a asserção da chave. Usar a data civil para localizar a pergunta derrubou a asserção do botão. Retirar `usuario=dp` da leitura da foto derrubou a comparação dos dois rótulos. [RED e mutantes](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:20) [nao verificado]

_10471 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
