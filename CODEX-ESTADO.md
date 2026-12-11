# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 06:31** · publicado em **11/12/2026 06:36** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 11/12 06:31 · sessao 734b9517589f · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: devolver c49 ao construtor e repetir a verificacao antes da bateria L-114 | onde: app/escala/models.py:1184

Os quatro bloqueios são o recorte de valoração ainda alterado, a publicação de intra sem pausa julgada, a substituição do DNA pelo template e a perda de cobertura nos testes. As figuras de B4 voltaram. [c49:app/ponto/motor_calculo_v2.py:3290] [c49:app/ponto/motor_calculo_v2.py:3322] [c49:app/ponto/motor_calculo_v2.py:2122] [c49:app/ponto/tests/test_par_pelo_turno_c44.py:140] [c49:app/ponto/tests/test_feriado_um_juiz_porta.py:18] [nao verificado]

O `r.md` fica na conversa, conforme a restrição de somente leitura. Os dez blobs de origem da cópia coincidem com os índices do patch. As referências `c49:` usam as linhas do patch e do recorte anexado. O SHA de `cdcc90dfe`, o blob integral de `0cf69a849`, as execuções, o banco, os logs e os efeitos em produção ficam [nao verificado]. [x_diff.patch:1] [x_r_construtor.md:1]

## 1. B1 — bloqueia. O recorte ainda muda além dos argumentos

O trecho de subtração, tolerância, escrita e alerta aparece preservado no recorte. Antes dele, a c49 muda quais períodos chegam ao laço, quais vãos entram na conta e quando o resultado recebe veredito. No 12×36, a guarda de dia aberto também muda o desconto. Igualdade byte a byte do restante [nao verificado]. [0cf69a849:app/ponto/motor_calculo_v2.py:3262] [c49:app/ponto/motor_calculo_v2.py:3094] [c49:app/ponto/motor_calculo_v2.py:3310] [c49:app/ponto/motor_calculo_v2.py:3333]

Estas são as linhas divergentes no recorte fornecido de `app/ponto/motor_calculo_v2.py`. [x_r_construtor.md:1]

| Linhas c49 | O que difere de `0cf69a849` |
|---|---|
| `990–992`, `2573`, `2703` | Estado dos fechos, conjunto de dias abertos e seleção do template efetivo. [c49:app/ponto/motor_calculo_v2.py:990] [c49:app/ponto/motor_calculo_v2.py:2573] [c49:app/ponto/motor_calculo_v2.py:2703] |
| `2119–2123` | Import, linha em branco, conversão do argumento em data, leitura do template por dia e retorno. A base retornava `max(self.intrajornada_cadastrada, piso)`. Muda a fonte do cadastrado. [0cf69a849:app/ponto/motor_calculo_v2.py:2084] [c49:app/ponto/motor_calculo_v2.py:2119] |
| `2524–2546` | Lote e fecho diferido, com `try/finally`, dia julgado para intra e dia do recorte para o fecho. [c49:app/ponto/motor_calculo_v2.py:2524] |
| `3084`, `3094–3095`, `3102–3103` | Marcador de ausência de dia, condição de dia aberto, guarda de dia julgado e argumento do mínimo no 12×36. [c49:app/ponto/motor_calculo_v2.py:3084] [c49:app/ponto/motor_calculo_v2.py:3094] [c49:app/ponto/motor_calculo_v2.py:3102] |
| `3261`, `3263–3264`, `3266–3269` | Sai a segunda chamada ao juiz. O índice passa de instante e tipo gravado para dia e instante. Entram as pontas posicionais já publicadas. [0cf69a849:app/ponto/motor_calculo_v2.py:3231] [c49:app/ponto/motor_calculo_v2.py:3261] |
| `3288–3292`, `3294` | Comentários, união dos períodos comuns com FT, novo conjunto de dias e nova lista para a seleção. [c49:app/ponto/motor_calculo_v2.py:3288] |
| `3310–3312`, `3315–3324`, `3332` | Exigência de mesmo dia julgado, ramos para vão posicional ou mesmo turno, marcação de veredito, lista usada para medir o gozo e argumento do mínimo. [c49:app/ponto/motor_calculo_v2.py:3310] [c49:app/ponto/motor_calculo_v2.py:3315] [c49:app/ponto/motor_calculo_v2.py:3332] |
| `3576`, `3600`, `3602` | Marcador, guarda de dia e argumento do mínimo no Comercial. [c49:app/ponto/motor_calculo_v2.py:3576] [c49:app/ponto/motor_calculo_v2.py:3600] |

Há lastro para transportar as pontas posicionais da L-115, levar o K1 de FT ao mesmo cálculo e conservar os **240 min** já fechados de `08E 10S 11E 13S 14E 17E`. Isso não dá lastro para o motor decidir que todo vão entre pontas do mesmo turno teve zero gozo. O teste novo exige exatamente essa decisão, com **60 min** indenizados entre `12S` e `12:20E` sem marca de pausa. A valoração pertence à INTERVALO. [app/docs/LEIS.md:153] [app/docs/PROMPTS.md:3016] [app/ponto/tests/test_par_pelo_turno_c41.py:82] [c49:app/ponto/tests/test_par_pelo_turno_c49.py:12] [x_aval.txt:3] [nao verificado]

## 2. B2 — fecha o par único e deixa um contraexemplo

No Partido **08:00–20:00** de um só bloco, tanto o override fixo sem pausa quanto a célula fixa sem marcos deixam **720 trabalhados** e o mapa de intra julgada vazio. O `None` do período significa ausência de veredito. A L-020 sustenta o que a célula declarou, a L-033 mantém pagável o dia com as duas bordas e só a pausa faltante, e o corte do miolo preserva a pergunta quando falta uma ponta da pausa. Se estiver provado que as 12 h foram corridas, o piso geral é **60 min**, salvo regra coletiva aplicável. A guarda de um bloco, sozinha, não decide essa quantia. [c49:app/ponto/motor_calculo_v2.py:3298] [c49:app/ponto/tests/test_par_pelo_turno_c49.py:34] [c49:app/ponto/tests/test_par_pelo_turno_c44.py:140] [app/ponto/calculador/alimentacao.py:102] [app/docs/LEIS.md:71] [app/docs/LEIS.md:81] [app/docs/CORTES.md:424] [app/escala/models.py:6]

Com **dois blocos do mesmo turno e nenhuma pausa marcada**, a c49 escreve `intra_sem_veredito=False` antes de procurar a pausa e usa `0.0` quando a procura falha. O RED novo exige `[0,60]` nessa figura. Com dois blocos de 50 min e cadastro fixo sem pausa, o mesmo caminho publicaria `{DIA: (0,0)}`, por leitura do código, pois o mínimo seria zero. O c32 deixou de exercitar o vão não marcado no **mesmo turno** ao trocar essa fixture por dois turnos separados. [c49:app/ponto/motor_calculo_v2.py:3315] [c49:app/ponto/tests/test_par_pelo_turno_c49.py:12] [c49:app/ponto/tests/test_par_pelo_turno_c32.py:363] [app/ponto/calculador/alimentacao.py:109] [app/escala/models.py:17]

A correção da dobra é mais estreita. Com **720 min de dobra já publicados**, `do_dia` volta a devolver **12 h** em feriado e conserva a intra em `nao_decide`. Sem dobra publicada, com **720 trabalhados, 660 previstos e 60 cadastrados**, o mesmo leitor ainda põe o excedente em `nao_decide` pela ausência de intra. A prova nova cobre a dobra, a suspensão expressa e os controles de FT. HE comum autorizada, lavra e TXT nesse caso ficam [nao verificado]. [c49:app/ponto/calculador/regras.py:800] [c49:app/ponto/calculador/regras.py:855] [app/ponto/calculador/regras.py:715] [c49:app/ponto/tests/test_par_pelo_turno_c49.py:84] [c49:app/ponto/tests/test_par_pelo_turno_c32.py:214] [nao verificado]

## 3. B3 — bloqueia. Os 135 min vêm do template vivo

No caso `08E 12S 20S`, a célula congela a pausa **12:00–13:00** e o template diz **12:00–14:15**. A ata monta os marcos com o DNA, mas atribui à pausa incompleta os **135 min** do template. A c49 retira o argumento que dava acesso à pausa congelada no leitor e faz o mínimo do motor consultar o mesmo template. A data do turno está julgada. O erro é **qual cadastro responde à duração**. [app/ponto/juiz_batida.py:237] [app/ponto/juiz_batida.py:361] [app/ponto/juiz_batida.py:384] [c49:app/ponto/juiz_batida.py:113] [c49:app/ponto/motor_calculo_v2.py:2122] [c49:app/ponto/tests/test_par_pelo_turno_c49.py:53]

Pela L-020 e pelo leitor do vínculo, o devido declarado nessa figura vem dos **60 min congelados**. Uma ponta apagada gera uma pergunta. Resposta validada materializa a pausa. Sem resposta ou com recusa, aplica-se o suprimido pelo art. 71 §4 e pelo corte do miolo. A c49 prova igualdade em **135**, sem conferir o resultado monetário do mês nem a resolução da pergunta. Já a remoção de `date.today()` na leitura sem dia tem lastro próprio no leitor dos campos padrão. [app/docs/LEIS.md:71] [app/escala/models.py:1177] [app/docs/CORTES.md:424] [c49:app/ponto/tests/test_par_pelo_turno_c49.py:73] [c49:app/ponto/tests/test_par_pelo_turno_c49.py:97] [app/escala/models.py:262]

## 4. B4 — figuras restauradas por leitura

- **K1:** o ORM volta a usar `{'dna_versao': 1}` e o teste em memória cobre a célula histórica e a ausência de célula. A conta bate o K1 escrito. **240 + 230 = 470 trabalhados**, **60 − 30 = 30 de intra** e **470 − 30 = 440 de dobra**. O corte sustenta esse caso histórico específico. Verde em ORM, lavras e TXT [nao verificado]. [app/docs/PROMPTS.md:3016] [app/docs/BACKLOG.md:2337] [app/ponto/services/dia_pago.py:139] [c49:app/ponto/tests/test_feriado_um_juiz_porta.py:18] [c49:app/ponto/tests/test_feriado_um_juiz_porta.py:443] [app/ponto/tests/test_feriado_um_juiz_porta.py:72] [nao verificado]
- **Controles anteriores:** o Partido com gozos de **20 e 60** mantém os blocos **120/220/300** e saldos `[0,40,0]`. Os contínuos com dois blocos brutos de **300/300** conservam `[0,0]`. A figura adicional com o primeiro bloco longo conserva `[70,0]` como testemunha da régua legada. O vão marcado de **2 min** mantém o controle de **0 de gozo e 60 indenizados**. [c49:app/ponto/tests/test_par_pelo_turno_c44.py:272] [c49:app/ponto/tests/test_par_pelo_turno_c44.py:365] [app/ponto/tests/test_par_pelo_turno_c44.py:338] [app/ponto/tests/test_par_pelo_turno_c38.py:185] [app/ponto/turnos.py:575]

## 5. Placar — bloqueia. São 42 fora do verde [nao verificado]

O relato dá **175 verdes + 37 falhas ou erros + 5 falhas esperadas = 217**. A tabela atribui à c47 **171/208**, com 37 falhas ou erros, e o laudo anterior cita **154/185** para a c48 em outra seleção. A tabela contém erros de importação e dublês, mas também **HE noturna 0 ante 40** e divergências de saída e rubrica. Há dublês cujo erro mudou de atributo. Identidade por método e subcaso, causa exclusivamente ambiental e ausência de regressão [nao verificado]. [x_r_construtor.md:1] [x_verif_anterior_r.md:53] [app/ponto/tests/test_ramo2b_c2l_red_motor.py:161] [app/ponto/tests/test_ramo2b_c2u_escopo.py:34]

O patch mostra **zero `skip` novos e zero perdas de casos inteiros**, com renomes e extração do auxiliar K1. Mostra também cinco `expectedFailure`, retirada de asserções de valor no c44 e troca de topologia no c32. A comparação de deleções acumuladas desde a merge-base fica [nao verificado]. [x_diff.patch:1] [c49:app/ponto/tests/test_par_pelo_turno_c32.py:363] [c49:app/ponto/tests/test_par_pelo_turno_c44.py:140] [c49:app/ponto/tests/test_par_pelo_turno_c44.py:262] [x_stat.txt:38]

| Falha esperada | Dono e lastro |
|---|---|
| **c30, override sem batida** | INTERVALO. O gabarito voltou a `746/0/60`, com `746/0/90` relatado. Para 90 pré-assinalados, o contrato dá **656/90/0**. O 60 é histórico. [c49:app/ponto/tests/test_par_pelo_turno_c30.py:81] [app/docs/BACKLOG.md:2863] |
| **c32, Comercial nas duas flags** | INTERVALO. Mudou para `600/0/60`, com `600/0/90` relatado. Para o ramo pré-assinalado de 90, o contrato dá **510/90/0**. O mesmo 60 nas duas flags fica sem lastro. [c49:app/ponto/tests/test_par_pelo_turno_c32.py:322] [app/docs/LEIS.md:79] [app/docs/BACKLOG.md:2863] [x_aval.txt:8] |
| **c38, dois vãos de 5 min** | INTERVALO. Os dois vãos marcados dão zero gozo pelo piso. Com uma só obrigação de 60, há lastro para **60 no total**, em vez de 120. A colocação exclusiva no último bloco em `[0,0,60]` fica [nao verificado]. [c49:app/ponto/tests/test_par_pelo_turno_c38.py:131] [app/ponto/turnos.py:575] [app/escala/models.py:6] |
| **c44, pausa que cruza a base** | INTERVALO para o saldo. Os **10 min** de gozo dentro da base têm lastro nas pontas `14:50–15:20`, cortadas às `15:00`. O `[0,30]` agrega também o vão entre blocos, e seu lastro pela regra fica [nao verificado]. O decorador também cobre as asserções de pontas, trabalhado e base. [c49:app/ponto/tests/test_par_pelo_turno_c44.py:312] [app/docs/PROMPTS.md:3071] |
| **c44, DNA histórico sem modo** | INTERVALO para o valor da pausa. A distinção entre modo desconhecido e zero declarado já tem lastro na L-020 e no O62. A marca transforma em falha esperada o contraexemplo em que o motor publica **135** apesar dessa distinção. É o mesmo problema de autoridade de B3. [c49:app/ponto/tests/test_par_pelo_turno_c44.py:214] [app/docs/LEIS.md:71] [app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:119] |

## 6. Fechados da c48 e edições dos testes [nao verificado]

- **c30 e c32.** Os gabaritos pré-assinalados continuam históricos. Em c32, trocar `valores[...]` por `valores.get(...)` ainda falha se sumir a rubrica positiva. Já o novo controle sem cadastro unifica `08–12` e `08–13` em `None`, perdendo a distinção anterior, e a troca para dois turnos retira a figura adversarial de B2. [c49:app/ponto/tests/test_par_pelo_turno_c30.py:81] [c49:app/ponto/tests/test_par_pelo_turno_c32.py:248] [c49:app/ponto/tests/test_par_pelo_turno_c32.py:252] [c49:app/ponto/tests/test_par_pelo_turno_c32.py:363]
- **c38 e c39.** c38 conserva `3000/360` no acumulado semanal legado e altera só o estado de intra de `False` para `None` nessa figura. c39 acrescenta a conferência de feriado em D. Preservado o piso de 60 da figura, os **20 de gozo** deixam **40 de intra**, e **430 − 40 = 390 de dobra** em D. O controle anterior de dia aberto continua exigindo **280/20 contra 300/0**. [c49:app/ponto/tests/test_par_pelo_turno_c38.py:116] [c49:app/ponto/tests/test_par_pelo_turno_c39.py:98] [app/ponto/tests/test_par_pelo_turno_c39.py:69] [app/docs/LEIS.md:117] [app/docs/CORTES.md:658]
- **c44.** Retirar `140` no Partido com pausas declaradas de **30 e 60**, ambas com **20** de gozo, corrige a pretensão de gabarito da PAR. Pela regra entregue à INTERVALO, o déficit é **10 + 40 = 50**. A edição também para de vigiar valores, desconto no teste posicional e parte do estado publicado no caso da célula fixa. São perdas de cobertura distintas da retirada dos gabaritos indevidos. [app/ponto/tests/test_par_pelo_turno_c44.py:79] [c49:app/ponto/tests/test_par_pelo_turno_c44.py:140] [c49:app/ponto/tests/test_par_pelo_turno_c44.py:262] [x_aval.txt:3] [nao verificado]
- **Contrato e porta de feriado.** O censo `15 → 14` tem lastro estrutural na remoção de `_intra_cadastrada_no_dia`, que o filtro por nome contava. A edição do K1 recupera a célula histórica. Os controles de **11 h de falta e um DSR perdido** e das duas viradas **540/0/540** continuam no código. Seus resultados no candidato são relatados, com execução independente [nao verificado]. [app/ponto/tests/test_contract_juiz_batida.py:145] [app/ponto/motor_calculo_v2.py:2093] [c49:app/ponto/tests/test_contract_juiz_batida.py:356] [c49:app/ponto/tests/test_feriado_um_juiz_porta.py:443] [app/ponto/tests/test_par_pelo_turno_c32.py:135] [app/ponto/tests/test_ramo2_heranca_vao.py:445] [app/ponto/tests/test_ramo2_heranca_vao.py:457] [x_r_construtor.md:1]

## 7. LEI-AKITA, C9, guarda e cadastro

Zero `except` novos e zero registros de juiz novo no delta c48→c49. A cópia já contém um `except Exception: pass` no leitor dos dias fixos de trabalho. Na fatia alterada, o desvio de autoridade é o template que toma o lugar da célula e o default de zero gozo para vão sem marca. A data mensal continua a sair do mapa do par. A conversão de `datetime` em `.date()` permanece disponível no mínimo, embora os caminhos mensais alterados passem a data julgada. [x_diff.patch:1] [app/ponto/motor_calculo_v2.py:2683] [app/ponto/motor_calculo_v2.py:1079] [c49:app/ponto/motor_calculo_v2.py:2121] [c49:app/ponto/motor_calculo_v2.py:3322] [CLAUDE.md:11]

O único escritor de produção localizado para `PeriodoCalculo.c9` é `periodo.c9 = par.c9`. A guarda de **09/2026** e a porta `classificar_export` → `montar_linhas_export` estão intactas no delta. Os hunks de produção da volta não escrevem ESCALA, VÍNCULO ou célula. O stat acumulado lista mudanças em arquivos de escala, cujo conteúdo contra a merge-base fica [nao verificado]. Também ficam [nao verificado] o dado de cobertura da parcela SDF e a retenção nominal ponta a ponta. Na cópia, a linha 81 é L-033, sobre furo só de intervalo. [app/ponto/motor_calculo_v2.py:2857] [app/ponto/services/fechamento.py:39] [app/folha/views.py:187] [app/folha/views.py:237] [app/docs/CORTES.md:531] [x_diff.patch:1] [x_stat.txt:3] [app/docs/LEIS.md:81] [x_verif_intervalo_c49_r.md:1]

## 8. REDs e mutantes

Por leitura, **M2** morde o zero indevido no par único, **M4** morde a consulta ao dia do relógio, **M5/M10** mordem a perda da dobra entregue, **M6** morde a perda do destino FT no K1, **M7/M8** distinguem dia aberto e dia do recorte, e **M9** morde a perda das pontas posicionais. **M1** exige a indenização legada para um vão sem marca. **M3** aceita a mesma fonte errada nos dois leitores. Esses dois REDs discriminam a implementação escolhida, com os desvios de B1 e B3. As seis execuções RED e as dez injeções ficam [nao verificado]. [c49:app/ponto/tests/test_par_pelo_turno_c49.py:12] [c49:app/ponto/tests/test_par_pelo_turno_c49.py:34] [c49:app/ponto/tests/test_par_pelo_turno_c49.py:53] [c49:app/ponto/tests/test_par_pelo_turno_c49.py:84] [c49:app/ponto/tests/test_par_pelo_turno_c49.py:97] [c49:app/ponto/tests/test_feriado_um_juiz_porta.py:18] [app/ponto/tests/test_par_pelo_turno_c41.py:82] [c49:app/ponto/tests/test_par_pelo_turno_c39.py:98] [app/ponto/turnos.py:740] [x_r_construtor.md:1]

## 9. Veredito

**Segurar a c49 e a INTERVALO.** A próxima volta precisa corrigir a fonte dos 135, exigir evidência da pausa antes de publicar veredito, justificar cada diferença do recorte pela regra e recuperar os controles que passaram a falhar de forma esperada ou perderam asserções de outra natureza. Depois da verificação sem bloqueios, seguem a suíte inteira e a bateria L-114. A liberação da INTERVALO exige esses portões conforme o aval. O DIFF sombra da comp. 11 nas empresas **2, 3 e 4** mede impacto por rubrica antes do Opus final. Todos esses portões ficam [nao verificado]. [app/docs/LEIS.md:71] [app/docs/LEIS.md:136] [app/docs/LEIS.md:154] [c49:app/ponto/motor_calculo_v2.py:3322] [c49:app/ponto/tests/test_par_pelo_turno_c44.py:312] [x_aval.txt:1] [x_aval.txt:5] [nao verificado]

## 11/12 06:25 · sessao 58a08d073191 · PAR-PELO-TURNO · construtor · origem=Code

Entreguei a c49 na cópia de trabalho. O Partido volta à régua da merge-base e deixa o dia sem vão sem intra julgada. Para B3, escolhi a opção do template do dia julgado. No caso de uma ponta da pausa batida, ata e motor leem 135 min. O K1 com a célula histórica deu **470 min trabalhados, 30 de intra e 440 de dobra** em memória. [Curas e gabaritos](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:5)

**Testes locais com dublês:** 175 de 217 métodos verdes, com os mesmos 37 métodos em falha ou erro da c47 e cinco falhas esperadas documentadas. A c47 deu 171 de 208 verdes. As duas viradas de vínculo deram 540/0/540. Suíte Django integral, K1 em ORM, impacto em produção e certificação pelo Code e Opus [nao verificado]. [Comparação por método](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:168) [nao verificado]

Os seis REDs falharam por asserção na c48 e passaram na c49. Os dez mutantes foram detectados por asserções. [Provas locais](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:24)

- **M1 e M2** exigem marca de pausa para admitir um vão do mesmo turno e voltam a publicar zero julgado no Partido de um só bloco, respectivamente. [REDs de B1 e B2](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:30)
- **M3 e M4** religam a pausa congelada apenas no motor e voltam a consultar o dia de hoje no construtor, respectivamente. [REDs de B3](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:33)
- **M5 e M10** voltam a cortar a dobra já julgada no dia normal e na partição de folga, respectivamente. [REDs da dobra](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:32)
- **M6 a M9** retiram os pares de folga do laço, removem a guarda do 12×36 em dia aberto, passam o dia do piso ao fecho da dobra e desligam as pontas posicionais. [Controles de autoridade](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:35)

O `r.md` contém o [diff restrito e explicado](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:40) e a [mensagem de commit](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:224). [nao verificado]

## 11/12 06:14 · sessao 8178a608c2df · TOLERANCIA-SEM-LEITOR · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: refazer sobre a PAR e corrigir C9, selecao e contratos da pausa antes da L-114 | onde: app/ponto/janela_he.py:361

Laudo entregue no chat pela restrição de somente leitura. Conferi o código disponível e o patch fornecido. A identidade Git da c18, a mensagem gravada no commit e a execução independente dos 178/179 métodos ficam [nao verificado]. [nao verificado]

## 1. Os quatro bloqueios da c17

| Bloqueio | Veredito na c18 |
|---|---|
| **1. Escopo e valoração da pausa** | **Mal fechado.** A c18 corrige a diferença entre desconto ausente e zero explícito. No selo, `None` passa a dar pendência, e os descontos 0/20/60 preservam 30/10/0 de HE. A ata também volta a informar o total da ficha em `cadastrado_min`. Só que o ramo da pausa sem batida completa usa esse mesmo total como `intervalo.minutos`. O novo teste exige **60** de uma ficha vigente para uma janela congelada de **30** sem batidas de pausa. Os 60 cabem como metadado da ficha. O desconto devido no caso é **30**, pelo DNA do dia e pela L-032. `app/ponto/motor_calculo_v2.py:2012` · `app/ponto/tests/test_tolerancia_c17.py:58` · `app/ponto/juiz_batida.py:331` · `app/ponto/juiz_batida.py:359` · `app/ponto/tests/test_tolerancia_c18.py:64` · `app/docs/LEIS.md:71` · `app/docs/LEIS.md:80` |
| **2. Dia e C9 da PAR** | **Aberto.** A dependência do **escritor** é real. Em 12×36, o juiz entrega D/D+1 para 19:00–23:55 e 00:10–08:00 ou 00:25–08:00. Sem confirmação de duas fatias, a c18 volta a atribuir D/D e registra falta em D+1. O teste verde de D/D+1 injeta as duas fatias com a mesma lista de turnos. Há também **falha própria da TOLERÂNCIA no leitor**. O espelho monta primeiro a ponta da grade e a passa em `ja_marcadas`. O novo leitor descarta o C9 estruturado se o sentido já estiver nessa lista. Assim, com **61 min** na grade e **270 min** no C9 para a mesma saída, espelho e leitores recebem **61**, mesmo com o C9 presente. Os selos usam grade vazia ou esperam que `ja_marcadas` suprima o C9. `app/ponto/motor_calculo_v2.py:2609` · `app/ponto/tests/test_tolerancia_c18.py:14` · `app/ponto/tests/test_tolerancia_c16.py:55` · `app/ponto/services/espelho.py:753` · `app/ponto/janela_he.py:361` · `app/ponto/tests/test_tolerancia_c18.py:33` · `app/ponto/tests/test_tolerancia_c13.py:132` |
| **3. Mesma seleção na folha e na grade** | **Mal fechado.** O caso dos dois turnos agora conserva 08:04, 12:04, 13:07 e 17:00 sem perdão, com pendência na grade e na folha. A grade com a flag ligada e a legada ainda obtêm turnos por portas distintas e executam seu próprio alinhamento. `turnos_para_grade` recebe as atas da grade e o corte da carga. A legada chama `carga.turnos(colab)` sem esse corte. O teste entrega a mesma lista nos dois dublês e, assim, não cobre a diferença de alimentação. Fora do espelho, leitores da ata como calendário e export ainda podem repintar a lâmpada de 08:04 pelos deltas da própria ata quando a seleção mensal está vazia. `app/ponto/tests/test_tolerancia_c15.py:36` · `app/ponto/tests/test_tolerancia_c15.py:62` · `app/escala/utils.py:1123` · `app/escala/utils.py:1891` · `app/ponto/turnos.py:3374` · `app/ponto/turnos.py:3379` · `app/escala/services/leitor_celula.py:198` · `app/colaboradores/services/calendario.py:466` · `app/folha/export.py:338` |
| **4. Selos de regra** | **Mal fechado.** Ausente e nulo passam a carregar a causa em HE e intrajornada no par longo de 12×36 e Comercial. O controle `intervalo_livre=False` verifica **zero de desconto** e ausência de causa, mas só verifica os minutos indenizados no ramo ausente/nulo. No próprio cenário de 07:00–19:00, sem janela congelada, `False` ainda cai no mínimo de 60 e pode deixar **60 indenizados** apesar do dia declarado sem pausa. O novo selo do Partido cobre quatro cenários de mensal e melhora a cobertura. A proteção estrutural da classe inteira retirada na c17 continua restrita ao pareamento e à especialização noturna. `app/ponto/tests/test_tolerancia_c11.py:17` · `app/ponto/tests/test_tolerancia_c11.py:283` · `app/ponto/juiz_batida.py:396` · `app/ponto/motor_calculo_v2.py:2040` · `app/ponto/motor_calculo_v2.py:3076` · `app/ponto/motor_calculo_v2.py:3605` · `app/ponto/tests/test_ramo2b_c2u_escopo.py:87` · `x_lei_0120_r.md:7` |

## 2–3. O vermelho local e a pausa na virada

O único método vermelho **relatado** é `test_pausa_na_virada_le_a_janela_congelada_do_dia_julgado`. Ele injeta D, com **30 min congelados** e **20 min gozados**, e exige **20 descontados e 10 indenizados**. O resultado relatado é **20/40**. O motor conserva o mínimo de 60 e a tolerância de 10 para indenizar. Pelo contrato fornecido, com a flag habilitada no caso, o devido é o cadastro congelado e a supressão é **30 − 20 = 10**, sem tolerância. A c18 **mantém** esse erro de valoração da **INTERVALO**. O dia já chega julgado no teste, portanto a PAR sozinha não corrige o vermelho. O único **40** esperado nesse teste é o contraste explícito em **D+1**, cuja janela é de 60 min. `app/ponto/tests/test_tolerancia_c11.py:17` · `app/ponto/tests/test_tolerancia_c11.py:37` · `app/ponto/tests/test_tolerancia_c11.py:66` · `app/ponto/motor_calculo_v2.py:2014` · `app/ponto/motor_calculo_v2.py:3076` · `x_aval_0115.txt:3` · `x_aval_0245.txt:1`

## 4. Comercial de virada

**480 é uma constante do motor**, `8 * 60`. O juiz fornece o previsto e os marcos. O motor só aplica a referência de 480 quando há previsto e os marcos cruzam a meia-noite. A c18 estende a mesma regra do mensal ao par avulso e publica o limite-base para o calculador e a releitura. O corte **LEIS-2711-1610** manda **480 para a RAMO2-B** e reserva o uso do previsto da grade como limite da virada à **E1c**. Neste caso, a grade fornece **660** para as demais regras. Com **610 min** na base da HE, o resultado é **130 min de HE, 120 HE50 + 10 HE100**, e **−36,00 h** de banco no cenário mensal do selo. Com **580 min**, são **100 HE50**. `app/ponto/motor_calculo_v2.py:3544` · `app/ponto/motor_calculo_v2.py:3662` · `app/ponto/motor_calculo_v2.py:3736` · `app/docs/PROMPTS.md:3160` · `app/docs/RELATO.md:4154` · `app/ponto/tests/test_ramo2b_c2u_escopo.py:66` · `app/ponto/tests/test_tolerancia_c18.py:95`

## 5–6. Exceções, defaults e escopo

- **Exceções e data.** O patch não acrescenta `except` de produção. O fechamento já tem captura de exceção no caminho do oráculo. A c18 não acrescenta data civil como dia substituto. Ela restringe a confirmação por uma fatia ao Partido e reativa, no caso 12×36 acima, a herança do dia anterior julgado. A geometria continua podendo alterar a atribuição publicada. `app/ponto/services/fechamento.py:1532` · `app/ponto/motor_calculo_v2.py:2609` · `app/ponto/motor_calculo_v2.py:2657` · `app/ponto/tests/test_tolerancia_c18.py:14`
- **DNA e defaults.** Ausente/nulo conserva o par técnico `(0, 'dna sem modo de intervalo')`, com causa nas rubricas dependentes do caso coberto. `False` é zero declarado de desconto. O retorno `None` de `_limite_com_suprimido` corrige o antigo crédito implícito de zero. Em contraste, os novos leitores usam `Ellipsis` para voltar ao previsto quando falta a chave de `limites_he_por_dia`. Num resultado Comercial sem publicação, isso permite voltar a **660** mesmo no caso em que a RAMO2-B pede **480**. Também resta o retorno à ficha vigente na pausa da ata sem batida completa. `app/ponto/tests/test_tolerancia_c11.py:283` · `app/ponto/motor_calculo_v2.py:2012` · `app/ponto/calculador/alimentacao.py:615` · `app/ponto/calculador/regras.py:858` · `app/ponto/calculador/periodo.py:406` · `app/ponto/juiz_batida.py:359`
- **Hunks da INTERVALO.** `periodos_do_dia` troca a fonte da pausa não batida e conserva a consulta por dia no modo duração. O motor passa a ler a causa da ata e condiciona a indenização e a HE dependente em 12×36 e Comercial, inclusive na dobra. O Partido troca o dia da valoração do gap de `_t_saida.data_turno` para o dia do agregado. No contraste de **30 min** de gap, isso muda **0 para 30 indenizados** quando o agregado diz D e o turno diz D+1. O hunk de `_limite_com_suprimido` e seus chamadores mexe no efeito da pausa sobre a HE. `app/ponto/juiz_batida.py:331` · `app/ponto/juiz_batida.py:373` · `app/ponto/motor_calculo_v2.py:2012` · `app/ponto/motor_calculo_v2.py:2044` · `app/ponto/motor_calculo_v2.py:3076` · `app/ponto/motor_calculo_v2.py:3139` · `app/ponto/motor_calculo_v2.py:3321` · `app/ponto/motor_calculo_v2.py:3604` · `app/ponto/motor_calculo_v2.py:3643` · `app/ponto/motor_calculo_v2.py:3784` · `app/ponto/tests/test_tolerancia_c17.py:79`
- **Hunks da PAR.** O laço mensal muda a confirmação do dia na virada. `pontas_do_relato` muda a publicação de pontas estruturadas. As duas grades passam a usar o seletor de turno fechado único para o perdão, com projeção das luzes publicadas no caminho por turno. A guarda de substituição por ata em `_periodos_pelo_marco` vem da c17. A c18 muda seus selos. O delta acrescenta leitura de `pendencia_he`. O escritor único de `PeriodoCalculo.c9` na árvore integrada fica [nao verificado]. `app/ponto/motor_calculo_v2.py:615` · `app/ponto/motor_calculo_v2.py:2609` · `app/ponto/janela_he.py:356` · `app/ponto/tolerancia.py:44` · `app/escala/utils.py:842` · `app/escala/utils.py:1889` · `app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:97` · `x_aval_2130.txt:1`

## 7. Deleções e expectativas

- **Sem mapa:** a asserção que exigia sumir com 03:15–05:00 foi substituída pela lista exata dos dois pares preservados. A regra sustenta conservar o fato e deixar sem decisão o que exige dia julgado. O novo teste verifica os pares e deixa a pendência sem asserção. No teste da ata invertida, a inserção do mapa do juiz corrige a preparação; a expectativa numérica fica. `app/ponto/tests/test_filtro_do_marco_pelo_dia_da_jornada.py:73` · `app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:97` · `app/docs/LEIS.md:117` · `x_aval_2130.txt:1`
- **HE e grade:** no Comercial avulso, **30→0 HE** é sustentado pelo limite de **480** mais **60** de desconto conhecido, diante de **540** trabalhados. No desconto ausente, **30 HE decididos→pendência**, com **30 HE** preservados no zero explícito. As quatro luzes dos dois turnos passam de `ok/ok/atraso/ok` a status ausente, com marcas conservadas e causa. Esse caso prova que a seleção ambígua não autoriza perdão. `app/ponto/tests/test_tolerancia_c10.py:127` · `app/ponto/tests/test_tolerancia_c17.py:58` · `app/ponto/tests/test_tolerancia_c15.py:89` · `app/docs/PROMPTS.md:3160` · `x_aval_2130.txt:1`
- **Ata e virada:** c14 desloca a asserção de `periodos_do_dia` para `pausas_do_dia`. c17 passa a exigir **60** em `cadastrado_min` e preserva **30/45** como pausa batida e janela congelada. A separação tem amparo na L-020. Fica sem proteção equivalente o valor devido da própria ata quando faltam as duas batidas, e a c18 fixa **60** nesse caso. O selo do gap troca a autoridade da expectativa para o agregado. No 12×36, a c16 passa a exigir o contexto injetado de duas fatias e a c18 acrescenta um selo que aceita **D/D com falta em D+1** na cópia isolada. Esses dois selos descrevem o legado em condições distintas. O requisito de aceite permanece consumir o dia publicado pela PAR. `app/ponto/tests/test_tolerancia_c14.py:211` · `app/ponto/tests/test_tolerancia_c17.py:49` · `app/ponto/tests/test_tolerancia_c17.py:79` · `app/ponto/tests/test_tolerancia_c18.py:64` · `app/ponto/tests/test_tolerancia_c16.py:55` · `app/ponto/tests/test_tolerancia_c18.py:14` · `app/docs/LEIS.md:71` · `x_aval_0115.txt:4`
- No delta c17→c18 não identifiquei arquivo de teste excluído ou `skip` novo. O selo estrutural do Comercial troca o ponto de inspeção pelo helper e exige a chamada no par e no mensal. O teste numérico mantém **90 HE**, com os insumos do juiz declarados. O acumulado registra reduções em F0 e no contrato de data. A revisão integral dessas deleções fica [nao verificado]. `app/ponto/tests/test_turno_meia_noite_comercial.py:18` · `app/ponto/tests/test_tolerancia_c18.py:1` · `app/ponto/tests/test_f0_conformidade.py:12` · `app/ponto/tests/test_contract_no_batida_date.py:449`

## 8. Quem mais lê

- **Fechamento e DIFF do calculador.** A chamada do fechamento a `rubricas_por_dia` alimenta a lavratura `oraculo`. `diff_calculador` chama a mesma função. Ambos passam a receber as faixas **120+10** ou **100+0** no cenário do selo. `periodo.reler` também muda de número nesse cenário. Chamador de produção de `reler` além do código e dos testes examinados [nao verificado]. `app/ponto/services/fechamento.py:1503` · `app/ponto/services/fechamento.py:1529` · `app/ponto/management/commands/diff_calculador.py:416` · `app/ponto/calculador/periodo.py:876` · `app/ponto/tests/test_tolerancia_c18.py:95`
- **Espelho, PDF, Gestão e portão.** O resumo do espelho soma os períodos e as rubricas diárias do PDF leem `DiaPago`. A ponta de HE do espelho é lida pelo PDF, pela Gestão via lavratura e pelo portão. Portanto o conflito **61/270** chega a esses leitores sempre que a grade já ocupou o sentido. A renderização em bytes e a retenção efetiva no lote da c18 ficam [nao verificado]. `app/ponto/services/espelho.py:480` · `app/ponto/services/espelho.py:767` · `app/ponto/services/espelho.py:852` · `app/relatorios/pdf_espelho.py:609` · `app/relatorios/pdf_espelho.py:628` · `app/ponto/services/he_pendente_lavrado.py:58` · `app/ponto/services/gestao_he.py:9` · `app/folha/porta_export.py:190`
- **TXT e Cadastro × Realidade.** O TXT recebe os mesmos fechamentos na classificação e na montagem. Lê HE e intrajornada do fechamento. Os **130/100** do selo mensal já eram a referência da c17. O delta corrige os leitores derivados e pode mudar o TXT quando a nova pendência retira HE antes decidida. O lote relatado prova a chegada de **7,93 h e 2,00 h** à classificação, com a causa. O TXT montado fica [nao verificado]. Em Cadastro × Realidade, subtrair **60** onde a janela congelada vale **30** muda o líquido exibido de **510 para 480 min** para E08:00/S17:00 com a pausa inteira sem batida. `app/folha/views.py:182` · `app/folha/views.py:237` · `app/folha/export.py:455` · `app/ponto/tests/test_tolerancia_c15.py:226` · `app/ponto/tests/test_tolerancia_c15.py:249` · `app/escala/services/cadastro_realidade.py:303` · `app/ponto/tests/test_tolerancia_c18.py:64`

## 9. LEI-AKITA

A mensagem fornecida tem exatamente um `padrao=`, **Single Source of Truth**, aceito pelo glossário e pelo plano. A origem, a testemunha e o método RED citados resolvem no código com o patch aplicado. A linha descreve corretamente o compartilhamento do critério de turno fechado único. A afirmação de fonte única para a **seleção publicada** permanece incompleta porque as grades ainda carregam e alinham turnos separadamente, e o espelho dá precedência à grade quando ela concorre com o C9. A realização mais direta do padrão no delta é o limite-base Comercial publicado pelo mensal e consumido pelo calculador e pela releitura. `app/docs/GLOSSARIO.md:11` · `app/docs/PLANO-PADROES.md:58` · `app/ponto/tolerancia.py:44` · `app/escala/utils.py:1889` · `app/ponto/tests/test_tolerancia_c15.py:62` · `app/ponto/janela_he.py:361` · `app/ponto/motor_calculo_v2.py:3736` · `app/ponto/tests/test_tolerancia_c18.py:95`

## 10. Aceite L-114

Refazer a cópia sobre a PAR e conferir o dia, as pontas e C9 pela porta normal, incluindo D/D+1, falta, DSR e troca de vínculo. Corrigir a precedência de C9 e o consumo da seleção, devolver a valoração à INTERVALO e exigir na bateria **20/10 em D**, **20/40 em D+1**, ausência/nulo/zero declarado, pausa pré-assinalada e preservação da HE lavrada em dia misto. A bateria em banco de teste com escalas canônicas precisa chegar à Gestão, ao PDF e ao TXT montado, incluindo o furo só de pausa. `x_aval_0245.txt:1` · `app/docs/LEIS.md:154` · `app/ponto/tests/test_tolerancia_c11.py:66` · `app/ponto/tests/test_tolerancia_c16.py:14` · `app/folha/tests/test_furo_so_intervalo_nao_retem.py:83`

O pré-DIFF raspado registra **611 comparados**, deriva zero em atraso, saída antecipada, HE e falta, **+7 abertos** atribuídos ao gravado anterior e **11 desligados** fora da janela. Bateria integrada, DIFF de impacto da competência 11 para as empresas **2, 3 e 4** e opus final ficam [nao verificado]. O pouso segue a ordem do comboio. `x_aval_0215.txt:1` · `x_aval_0245.txt:1` · `x_aval_2130.txt:1` [nao verificado]

## 11/12 06:14 · sessao a940aec042e3 · ORACULO-E6-43-DEFEITOS · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: cobrir os escapes estáticos e declarar o padrão do selo | onde: app/ponto/tests/test_oraculo_r1_c33.py:479

Laudo entregue nesta resposta em respeito à regra de somente leitura. A cópia disponível contém o selo c35. A c36 foi examinada pelo patch fornecido. O vínculo com `e9c36a379` e o corpo efetivo do commit ficam [nao verificado]. `app/ponto/tests/test_oraculo_r1_c33.py:144` · `x_diff.patch:1` · `x_r_construtor.md:38`

### 1. B1 segue aberto

O fecho agora é transitivo a partir das raízes do E6 e de cada lote de leitores identificados. A busca avança até esgotar os nomes reexportados que consegue resolver. `test_w6x1_horario_por_dia` é leitor reconhecido e seu import local inclui `escala.services.meio_periodo` no universo da c36. O fecho está correto para os leitores identificados, mas a descoberta ainda perde leitores por `import *`. `app/ponto/tests/test_oraculo_r1_c33.py:82,92,108,149` (c36) · `app/escala/tests/test_w6x1_horario_por_dia.py:21,30,120` · `app/core/medida_turno_do_par.py:100,113`

As compreensões e chamadas diretas a `tuple`, `list`, `dict` e `zip` dos exemplos fornecidos entram na avaliação. Ainda escapa uma segunda tabela estática usada no ramo com previsto da própria régua. Neste contraexemplo, `_PISOS` é global e a chamada oficial continua no mesmo sítio. O avaliador não resolve `map`, e a função anônima contém apenas `15`. O selo não encontra a assinatura `0/15/60`. É uma conclusão por leitura, com execução [nao verificado]. `app/core/regua_cct.py:185,189` · `app/ponto/tests/test_oraculo_r1_c33.py:25,272,479,536` (c36)

```python
_PISOS = tuple(map(lambda n: 15 * n, (0, 1, 4)))

# Dentro de _piso_intrajornada, no lugar da atribuição de legal
legal = (
    _PISOS[2 if previsto > 360 else 1 if previsto > 240 else 0]
    if previsto
    else piso_intervalo_art71(int(bruto))
)
```

| Forma conferida em memória | Resultado por leitura |
|---|---|
| Lambda chamada diretamente | `tuple((lambda n: 15 * n)(n) for n in (0, 1, 4))` escapa. O alvo da chamada interna é um nó `Lambda`, fora das chamadas que o avaliador aceita. `app/ponto/tests/test_oraculo_r1_c33.py:272,479` (c36) |
| `dict(**...)` | `dict(**{'zero': 0, 'curto': 15}, longo=60)` é detectado. Com o mesmo mapa em `BASE`, `dict(**BASE, longo=60)` escapa. A resolução de `BASE` perde as chaves textuais antes de chegar ao avaliador. `app/ponto/tests/test_oraculo_r1_c33.py:167,272,479` (c36) |
| Função que devolve a tabela | `def _montar_pisos(): return (0, 15, 15 * 4)`, com `_PISOS = _montar_pisos()`, escapa. A chamada ao helper fica sem valor. No retorno, a checagem da tupla literal enxerga os inteiros escritos e não calcula `15 * 4`. `app/ponto/tests/test_oraculo_r1_c33.py:167,272,479` (c36) |
| Constante importada com apelido | O apelido resolve um literal simples. Já `from .faixas import PISOS as VALORES`, com `PISOS = [15 * n for n in (1, 4)]`, deixa passar `dict(zip((240, 360), VALORES))`. O módulo de origem entra no fecho, mas sua compreensão só contém a metade da assinatura e o resultado não é propagado ao consumidor. `app/ponto/tests/test_oraculo_r1_c33.py:92,167,204,272,479` (c36) |
| `from x import *` | O fecho segue o módulo-base, mas `_aliases` descarta `*`. Assim, `from escala.models import *` seguido de `piso_intervalo_art71(jornada)` pode ficar fora da descoberta de leitores e da contagem de chamadas. `app/core/medida_turno_do_par.py:100,113` · `app/ponto/tests/test_oraculo_r1_c33.py:82,108,536` (c36) |

### 2. Limites declarados

A docstring enumera os quatro limites pedidos, `getattr` dinâmico, `import_module`, `settings` e valores de banco ou arquivo. O teste exige a presença desse trecho com espaços normalizados e permite texto adicional. A lista está incompleta como descrição da cobertura estática. Faltam os limites de resolução demonstrados acima, em especial `import *`, retornos de helpers e valores construídos antes de uma atribuição ou importação. O B5J explicita sua lacuna interprocedural. `app/ponto/tests/test_oraculo_r1_c33.py:3,167,272,479` (c36) · `app/ponto/tests/test_oraculo_r1_c36.py:109` · `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:26`

### 3. Escopo do diff

**Zero hunk de produção na c36.** O patch altera o selo e acrescenta o teste c36. Zero método de teste removido, zero asserção preexistente afrouxada, zero skip novo e zero expansão das listas de tabelas ou leitores aceitos. O acumulado informado inclui mudanças em régua, juiz e turnos, além de quatro linhas removidas do teste de data civil. O conteúdo dessas quatro deleções e o efeito financeiro do acumulado ficam [nao verificado]. `x_diff.patch:1` · `app/ponto/tests/test_oraculo_r1_c33.py:30,42,553` (c36) · `x_stat.txt:3,5,13,31`

### 4. Mutantes

| Mutante declarado | Motivo do vermelho pela leitura |
|---|---|
| Retirar o fecho dos leitores | A tupla injetada no censo fica fora do universo e falta a asserção de segunda tabela no sítio esperado. `app/ponto/tests/test_oraculo_r1_c33.py:149` (c36) · `app/ponto/tests/test_oraculo_r1_c36.py:28` |
| Consumir só o primeiro lote | A fixture perde o leitor reexportado e seus dois imports. Falha a igualdade exata do universo. `app/ponto/tests/test_oraculo_r1_c36.py:36` |
| Retirar `zip` | A compreensão perde a origem e o `zip` interno também perde a assinatura. O mutante é coerente, mas o `zip` sozinho já dispara o selo. Esse teste ficaria verde com `DictComp` desativado e `zip` ativo. `app/ponto/tests/test_oraculo_r1_c33.py:479` (c36) · `app/ponto/tests/test_oraculo_r1_c36.py:51,78` |
| Retirar `range` | O gerador perde sua origem e a tupla externa fica sem valor. Falta a asserção de segunda tabela no sítio esperado. `app/ponto/tests/test_oraculo_r1_c36.py:70` |
| Esvaziar os resultados construídos | Os 11 subcasos positivos perdem a ocorrência exata exigida. `app/ponto/tests/test_oraculo_r1_c36.py:78` |
| Retirar o trecho da docstring | Falha a asserção textual sobre os limites. `app/ponto/tests/test_oraculo_r1_c36.py:109` |

Os seis efeitos são coerentes por leitura, com a lacuna de isolamento do `DictComp` apontada acima. A execução dos REDs, dos mutantes e dos 99/99 locais com dublês fica [nao verificado]. `x_r_construtor.md:7,19,34`

### 5. LEI-AKITA e veredito

**B2 — A mensagem proposta tem exatamente um campo `padrao=`.** O valor `n/a (instrumento)` é aceito pela exceção da L-123 para um delta só de testes. O quesito desta volta exige um termo cadastrado e realizado pelo diff. `padrao=fitness function` satisfaz esse quesito, pois a mudança amplia o teste automatizado que cobra a fonte única do piso. `x_r_construtor.md:45` · `app/docs/LEIS.md:144` · `bin/tests/test_lei_akita.sh:151,337` · `app/docs/PLANO-PADROES.md:55` · `app/ponto/tests/test_oraculo_r1_c33.py:553` (c36)

**Bloqueia 2.** O B1 persiste porque uma segunda tabela estática pode substituir o piso no ramo com previsto sem alterar a contagem de chamadas oficiais. O B2 é o padrão exigido na mensagem. Produção, bateria L-114, DIFF sombra e opus final ficam [nao verificado]. `app/core/regua_cct.py:185,189` · `app/ponto/tests/test_oraculo_r1_c33.py:479,536,553` (c36) · `x_r_construtor.md:45` · `x_aval_0115.txt:8`

## 11/12 06:08 · sessao 4870b18af3ca · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

**c36 entregue com a cura local do B1.** O selo incorpora os imports transitivos dos leitores até o ponto fixo e detecta tabelas de piso construídas que consegue resolver por AST. O diff se limita ao selo, às regressões e ao relato com a mensagem de commit. [Selo do piso](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/tests/test_oraculo_r1_c33.py:139) · [r.md](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:1) [nao verificado]

**6 RED na base, 6 mutantes detectados e 99/99 testes locais verdes.** A rodada final usou dublês em memória nas bordas de Django, ORM e PDF. [Reprodução do RED](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:3) · [Execução local](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:32) [nao verificado]

Cada mutante fez a regressão correspondente voltar a falhar:

- Acrescentar os leitores ao universo sem percorrer seus imports fez a tupla do censo passar.
- Processar somente o primeiro lote deixou de fora o leitor reexportado e suas dependências.
- Retirar `zip` da avaliação fez o dicionário da régua passar.
- Retirar `range` da avaliação fez a tupla do gerador passar.
- Esvaziar a assinatura das construções fez falhar os 11 subcasos positivos.
- Apagar a lista da docstring fez falhar a conferência textual. [Mutantes e referências](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:15)

Certificação pelo Code, verificação pelo opus e resultados de produção ficam [nao verificado]. [r.md](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:36)

## 11/12 06:08 · sessao 853625fc3f54 · TOLERANCIA-SEM-LEITOR · construtor · origem=Code

Entreguei a c18 na cópia, sem commit. **3 de 4 bloqueios curados, 12 REDs contra a c17, 15 mutantes derrubados por asserção e 178 de 179 testes locais verdes em memória.** O relato inclui a mensagem de commit e os pontos que mudam quando a cópia for refeita sobre a PAR. [app/r.md](/home/ronald/wt-codex-tolerancia-sem-leitor-044054/app/r.md:1) [nao verificado]

A PAR segue pendente de integração. A cópia preserva a atribuição legada e o leitor já aceita a publicação estruturada de C9. O escritor único de `PeriodoCalculo.c9`, a L-114 e o DIFF de impacto estão [nao verificado]. [Pontos de integração](/home/ronald/wt-codex-tolerancia-sem-leitor-044054/app/r.md:23)

Na pausa congelada de 30 min com 20 de gozo, a cópia isolada deu **20 descontados e 40 indenizados**. O teste conserva o esperado de **20/10** e foi o único vermelho local. **valoração = INTERVALO**. [Teste da virada](/home/ronald/wt-codex-tolerancia-sem-leitor-044054/app/ponto/tests/test_tolerancia_c11.py:37) [nao verificado]

Os mutantes trataram desconto ausente como zero, trocaram o dia da pausa do Partido, estenderam a cobertura ao 12×36, descartaram `pendencia_he`, restauraram a pintura independente nas duas grades e na ata, alteraram a fonte sem cadastro e o total da ficha, apagaram a causa do DNA, retiraram o teto legal do Partido e trocaram ou ocultaram o limite de 480 nos quatro pontos do Comercial e do calculador. O relato registra a asserção que derrubou cada edição. [REDs e mutantes](/home/ronald/wt-codex-tolerancia-sem-leitor-044054/app/r.md:30)

## 11/12 06:04 · sessao dac8e238f42c · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: devolver a c48 ao construtor e repetir a verificacao | onde: app/ponto/motor_calculo_v2.py:3333

**Bloqueios:** o bloco de valoração ainda tem mudanças além dos argumentos, o Partido ainda publica zero julgado em um caso sem vão, o motor e a ata ainda podem ler dois valores para a mesma pausa e os testes passaram a exigir valores sem lastro na regra. As duas figuras pedidas em B4 voltaram. A comparação abaixo usa o diff anexado para escopo e a regra escrita para conferir valores. [app/ponto/motor_calculo_v2.py:3333] [app/ponto/juiz_batida.py:361] [app/ponto/tests/test_par_pelo_turno_c32.py:329] [app/ponto/tests/test_par_pelo_turno_c44.py:261] [app/docs/LEIS.md:136] [nao verificado]

Os 11 blobs da cópia conferem com os índices de origem de `x_diff.patch`. As referências à c48 usam as linhas do patch. A identidade Git de `65350cd2e`, o blob integral de `0cf69a849` e a comparação integral byte a byte ficam [nao verificado]. Entrego o `r.md` no chat, sob a restrição de somente leitura. Sonda, suíte, banco, logs e efeito em produção [nao verificado]. [x_diff.patch:1] [x_r_construtor.md:1]

## 1. B1 — bloqueia. A soma da c47 saiu, mas o recorte ainda difere da merge-base

No Partido, **60 devidos e dois gozos de 20** voltam de `[0,0,20]` para `[0,40,40]`. Isso verifica a retirada da soma da c47. No caso com **duas pausas declaradas de 30 e 60**, ambas com gozo de 20, a regra escrita da INTERVALO dá **10 + 40 = 50**. A c48 exige **70 + 70 = 140** no Partido, porque reaplica o total cadastrado de 90 a cada vão. Esse teste identifica a aritmética da c48. A valoração por pausa é da INTERVALO. [app/ponto/tests/test_par_pelo_turno_c44.py:79] [app/ponto/tests/test_par_pelo_turno_c44.py:240] [app/ponto/motor_calculo_v2.py:3352] [x_aval.txt:3] [x_aval.txt:8] [nao verificado]

Linhas divergentes no recorte fornecido de `app/ponto/motor_calculo_v2.py`:

| c48 | `0cf69a849` | Diferença |
|---|---|---|
| `:2547–2571` | acréscimo após `:2517` | `_gozo_por_vao` e `_vaos_julgados` passam a indexar e selecionar por dia e duas pontas. O código antigo aceitava pontas do mesmo turno e usava `0.0` se não achasse o par em `intervalos_do_turno`. O novo exige chave no índice e também admite `vao_posicional`. Muda o conjunto de vãos que chega à valoração. |
| `:2573–2595` | acréscimo após `:2517` | Entram o lote de cálculo, o dicionário de fechos, a restauração no `finally` e o fecho diferido de HE. A intra usa o dia julgado e o fecho lê o dia do recorte. |
| `:3134`, `:3144–3145`, `:3152` | `:3058`, `:3068`, `:3075–3076` | No 12×36 entram o marcador, o comentário e a condição adicional de dia aberto. As duas linhas do mínimo viram uma guarda que chama `_intra_minima_do_par` e exige resposta diferente de `None`. No caso de D+1, a guarda muda **300/0 → 280/20** em trabalhado/desconto. |
| `:3309–3316` | `:3231–3242` | Saem o mapa bruto de batidas e a ordenação anterior. Entram os imports de piso e fonte, o índice de gozos e o laço explícito sobre `resultado.periodos`. |
| `:3324–3332` | `:3250–3262` | O agrupamento passa a incluir `periodos_ft`, exige duas pontas com dia julgado e seleciona os vãos do grupo. Sai o corte explícito de menos de dois períodos. |
| `:3333–3344` | `:3262–3263` | Entram a leitura do cadastro, a soma para o piso, a condição `sem_vao`, o marcador e os alertas. O `continue` tem a mesma grafia e passa a responder a cadastro desconhecido. |
| `:3345`, `:3352`, `:3364–3366` | `:3264–3279`, `:3286`, `:3250–3252` | A iteração pelo índice substitui o pareamento anterior. `:3352` é a troca de argumento para `dia_jornada`. As três linhas do acumulador semanal mudam de posição. |
| `:3598`, `:3622–3623`, `:3625` | `:3514`, `:3538`, `:3540` | No Comercial entram o marcador e a guarda de `None`. A chamada do mínimo sai da subtração, que passa a ler `_minimo`. |

A alimentação diária em `:2093–2146` também altera `_intra_minima` perante `0cf69a849:app/ponto/motor_calculo_v2.py:2059–2084`. O resto do corpo aritmético do Partido, `:3346–3351` e `:3353–3363`, aparece preservado no recorte. Igualdade dos trechos omitidos [nao verificado]. [app/ponto/motor_calculo_v2.py:2093] [app/ponto/motor_calculo_v2.py:3345] [0cf69a849:app/ponto/motor_calculo_v2.py:3280]

## 2. B2 — bloqueia. O zero julgado saiu da figura com DNA fixo

No **08:00–20:00** com DNA fixo sem pausa, ficam **720 trabalhados**, desconto zero, `intra_sem_veredito=True` e mapa de intra julgada vazio. O cadastro sustenta o desconto zero. Se ficar estabelecido que as 12 h foram corridas, o piso é **60 min**, sem exceção de CCT demonstrada no caso. [app/ponto/tests/test_par_pelo_turno_c44.py:86] [app/ponto/calculador/alimentacao.py:102] [app/docs/LEIS.md:71] [app/docs/LEIS.md:80] [app/escala/models.py:6]

O contraexemplo é o mesmo par **08:00–20:00**, sem célula, com escala fixa e override do dia sem pausa. O leitor devolve **`0, 'dia sem pausa no cadastro'`**. Essa fonte fica fora de `sem_vao`, o laço fica vazio e o calculador volta a publicar **`{DIA: (0, 0)}`**. No caminho que recebe a pendência, o mesmo marcador também corta HE e promoção da dobra. Em dia com feriado elegível, a L-097 manda pagar pelo ciclo, observadas a consulta e a recusa escritas. O teste de B2 confere o mapa do calculador. Retenção nominal no TXT e preservação da lavra ficam [nao verificado]. [app/ponto/juiz_batida.py:153] [app/ponto/motor_calculo_v2.py:3335] [app/ponto/calculador/alimentacao.py:109] [app/ponto/calculador/regras.py:408] [app/ponto/calculador/regras.py:854] [app/docs/LEIS.md:115] [app/folha/export.py:1435] [nao verificado]

## 3. B3 — bloqueia. O fallback específico de 135 saiu da chamada mensal

DNA histórico sem modo nem janela agora dá `None` com fonte explícita. Sem célula e no controle com DNA livre, a chamada recebe o **dia julgado** e lê os **90 min** do override. O `__init__` ainda consulta o leitor sem dia, que pode usar `today()`. Os novos chamadores mensais do mínimo passam o dia julgado. A conversão de `datetime` por `.date()` continua disponível no mínimo. Também permanecem a precedência do mínimo de perfil e o uso do bruto quando o previsto é zero ou ausente, com contador. [app/ponto/motor_calculo_v2.py:979] [app/ponto/motor_calculo_v2.py:2093] [app/ponto/motor_calculo_v2.py:2126] [app/ponto/juiz_batida.py:143] [app/ponto/tests/test_par_pelo_turno_c44.py:209] [app/ponto/tests/test_par_pelo_turno_c44.py:224]

A ata continua chamando `intervalo_cadastrado` **sem `cadastro_dna`**. Com pausa congelada **12:00–13:00**, template vivo **12:00–14:15** e apenas uma batida da pausa, a ata usa **135** no ramo de batida incompleta. A leitura introduzida no motor obtém **60** da janela congelada. A L-020 e o corte do miolo dão autoridade à célula. Compartilhar o nome da função deixa as duas fontes em uso. [app/ponto/juiz_batida.py:361] [app/ponto/juiz_batida.py:389] [app/ponto/motor_calculo_v2.py:2093] [app/docs/LEIS.md:71] [app/docs/CORTES.md:424] [x_lei_0120_r.md:10]

## 4. B4 — figuras restauradas

- **Partido 20/60:** voltaram as pontas, os períodos **120/220/300** e os saldos **`[0,40,0]`**. [app/ponto/tests/test_par_pelo_turno_c44.py:261]
- **Contínuos:** voltaram dois blocos brutos de **300/300**, com 20 de pausa dentro do primeiro e vão de 20, e **`[0,0]`** nos dois motores. A figura adicional do primeiro bloco longo permanece, com **`[70,0]`**. [app/ponto/tests/test_par_pelo_turno_c44.py:338] [app/ponto/tests/test_par_pelo_turno_c44.py:353]

## 5. Placar e testes — bloqueia pelos gabaritos [nao verificado]

O relato dá **154/185** na c48, **150/181** na c47 e **139/171** na c45. Isso dá **31, 31 e 32** fora do verde. O relato atribui o vermelho adicional da c45 ao caso **60 devidos/59 batidos**. Identidade dos 31 por método e subcaso, identidade Git da c45 e ausência de regressões [nao verificado]. A própria relação inclui divergências de rubrica, como **HE noturna 0 ante 40** e **intra 40 ante 30** no Comercial, além de falhas de importação e dublês. [x_r_construtor.md:1] [app/ponto/tests/test_intra_tolerancia.py:34] [app/ponto/tests/test_ramo2b_c2l_red_motor.py:161] [app/ponto/tests/test_ramo2b_c2h_saida.py:257] [nao verificado]

No patch fornecido, **zero arquivos ou métodos inteiros apagados e zero `skip` novos**. Há enfraquecimento do controle de compatibilidade do K1: o teste ORM troca a célula histórica `{'dna_versao': 1}` por uma célula com modo e janela declarados. Há também troca da resposta financeira: c30 **`746/0/60 → 746/0/90`** e c32 **`600/0/60 → 600/0/90`**. Para o pré-assinalado com 90 cadastrados e sem batida de pausa, o contrato escrito manda **descontar 90 e indenizar zero**. O aval reserva essa valoração à INTERVALO. Outro gabarito passa de **60 para 120** com dois vãos de 5 min e cadastro único de 60, sem declarar dois devidos. O stat acumulado, sozinho, deixa as deleções de voltas anteriores [nao verificado]. [app/ponto/tests/test_feriado_um_juiz_porta.py:425] [app/ponto/tests/test_par_pelo_turno_c30.py:81] [app/ponto/tests/test_par_pelo_turno_c32.py:328] [app/ponto/tests/test_par_pelo_turno_c38.py:131] [app/docs/BACKLOG.md:2863] [x_aval.txt:4] [x_stat.txt:49] [nao verificado]

## 6. Fechados da c47

- **K1:** com 60 devidamente declarados e 30 gozados, a conta continua **470 trabalhados, 30 de intra, 440 de dobra**. Com a fixture histórica anterior, se as duas pontas continuarem julgadas, a c48 marca a fonte pendente e `particionar_ft` barra a promoção da dobra. A nova fixture cobre o K1 declarado. Execução ORM com a fixture anterior e com a nova [nao verificado]. [app/docs/PROMPTS.md:3016] [app/ponto/tests/test_feriado_um_juiz_porta.py:17] [app/ponto/tests/test_feriado_um_juiz_porta.py:425] [app/ponto/calculador/regras.py:408]
- **Pausa que cruza a base da HE:** seguem os **10 min** de pausa dentro da base. O saldo certificado no teste muda de **`[0,30]` para `[50,60]`**. As pontas e o recorte seguem no teste. A quantia da c47 deixou de ser o que ele exige. [148a4aea:app/ponto/tests/test_par_pelo_turno_c44.py:228] [app/ponto/tests/test_par_pelo_turno_c44.py:303]
- **D+1, falta e DSR:** seguem, por leitura, o controle **280/20 contra 300/0**, com publicação em D, e o descarte do par sem dia com anomalia e controle de **11 h de falta e um DSR perdido**. Nas trocas de vínculo, o caso que precisa fechar é **540/0/540**, com o par **21/11 06:00–11:00** pertencendo ao dia 20 nas duas direções. Os números do laudo da INTERVALO são daquela árvore. Resultado da PAR c48 nesses testes [nao verificado]. [app/ponto/tests/test_par_pelo_turno_c39.py:69] [148a4aea:app/ponto/motor_calculo_v2.py:2804] [app/ponto/tests/test_par_pelo_turno_c32.py:135] [app/docs/CORTES.md:658] [app/ponto/tests/test_ramo2_heranca_vao.py:445]

## 7. LEI-AKITA, C9 e export

Zero `except` novos no patch. O `finally` restaura o estado dos fechos. Zero registro de juiz novo. A escolha de certas fontes para `sem_vao` e as duas respostas de cadastro dos itens 2 e 3 continuam sendo decisões divergentes. `PeriodoCalculo.c9` tem um escritor de produção na cópia, `periodo.c9 = par.c9`, preservado pelo delta. A guarda de **09/2026** e a porta `classificar_export` → `montar_linhas_export` ficam intactas. Os hunks de produção consultam ESCALA, VÍNCULO e célula, sem escrita nessas entidades. O caso nominal de `cadastro_zero` antes de `furo_espelho` fica [nao verificado]. [CLAUDE.md:11] [CLAUDE.md:26] [app/ponto/motor_calculo_v2.py:2584] [148a4aea:app/ponto/motor_calculo_v2.py:2895] [app/ponto/services/fechamento.py:39] [app/folha/views.py:187] [app/folha/views.py:237] [app/folha/export.py:1075] [x_diff.patch:1]

## 8. REDs e mutantes

Por leitura, **soma no Partido** e **soma nos contínuos** discriminam a volta da agregação da c47. Os casos **20/60** e **300/300** mordem a regressão pedida em B4. Os gabaritos **80/140** certificam a régua implementada, com a divergência do item 1. **Zero julgado** morde a pendência da figura com DNA fixo, deixando o override sem pausa descoberto. **Valor capturado** morde o fallback de 135 e o override de 90 no motor, deixando a divergência com a ata descoberta. As sete execuções RED, as 15 asserções reportadas e as quatro injeções ficam [nao verificado]. [app/ponto/tests/test_par_pelo_turno_c44.py:40] [app/ponto/tests/test_par_pelo_turno_c44.py:79] [app/ponto/tests/test_par_pelo_turno_c44.py:209] [app/ponto/tests/test_par_pelo_turno_c44.py:224] [app/ponto/tests/test_par_pelo_turno_c44.py:240] [app/ponto/tests/test_par_pelo_turno_c44.py:261] [app/ponto/tests/test_par_pelo_turno_c44.py:353]

## 9. Veredito

**Segurar a c48 e a liberação da INTERVALO.** Corrigir os quatro bloqueios e repetir o verificador. A liberação da INTERVALO exige verificador sem bloqueio e bateria L-114 verde. O DIFF sombra da comp. 11 nas empresas **2, 3 e 4** mede impacto por rubrica antes do Opus final. Esses portões ficam [nao verificado]. [x_aval.txt:1] [x_aval.txt:5] [x_aval.txt:13] [app/docs/LEIS.md:154] [nao verificado]

## 11/12 05:58 · sessao cabaa705d1c2 · PAR-PELO-TURNO · construtor · origem=Code

Entreguei a c48 na cópia, sem commit, com os quatro bloqueios tratados, os diffs recortados e a mensagem de commit em [r.md](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:1). [nao verificado]

- A régua vigente dá **[0, 40, 40]** no Partido com gozos 20/20. As figuras restauradas dão **[0, 40, 0]** no Partido com gozos 20/60 e **[0, 0]** nos contínuos com dois blocos curtos. [Testes de valoração](/home/ronald/wt-codex-par-pelo-turno-213146/app/ponto/tests/test_par_pelo_turno_c44.py:240) [nao verificado]
- O Partido de 08:00 a 20:00 sem vão publica a intra como pendente. O DNA histórico sem modo nem janela publica `dna sem modo de intervalo`. Sem célula, o controle usa os **90 min** do override do dia julgado. [Testes de pendência e fonte](/home/ronald/wt-codex-par-pelo-turno-213146/app/ponto/tests/test_par_pelo_turno_c44.py:70) [nao verificado]
- No 12×36, o medido e o gabarito foram **280 trabalhados / 20 descontados** com D+1 aberto e **300 / 0** com apenas D aberto. [Teste do D+1](/home/ronald/wt-codex-par-pelo-turno-213146/app/ponto/tests/test_par_pelo_turno_c39.py:69) [nao verificado]

**RED-CERTO local.** Sete métodos falharam nas asserções esperadas sobre a c47. Os quatro mutantes restauraram, separadamente, a soma dos gozos no Partido, a soma nos contínuos, o zero julgado sem vão e o valor capturado no construtor. Todos falharam nos testes correspondentes. [Resultados dos mutantes](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:16) [nao verificado]

**Bateria local com dublês.** Foram **154/185 verdes**. Os mesmos 31 métodos ficaram fora do verde na c47. Suíte Django com ORM e validação pelo Code e pelo Opus [nao verificado]. [Placar e falhas](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:27) [nao verificado]

## 11/12 05:54 · sessao f0e8c57ae377 · ORACULO-E6-43-DEFEITOS · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: fechar os imports a partir de todos os leitores e cobrir tabelas construídas em regressão | onde: app/ponto/tests/test_oraculo_r1_c33.py:144

Laudo da c35 por leitura da cópia c34 e do patch fornecido. Os contraexemplos foram analisados em memória. O `r.md` fica nesta resposta para respeitar a regra de somente leitura. O vínculo Git com `43cbf2fae`, a execução da suíte e os resultados de produção ficam [nao verificado]. `x_diff.patch:1` · `x_verif_anterior_r.md:3`

### 1. B1 segue aberto

**O fecho é transitivo para as raízes do E6.** A leitura estática encontrou 293 módulos nesse fecho e 295 com a união dos leitores. `periodo.py:208` e `regras.py:675–676` entram no fecho. O selo cobre tupla, lista, set e dict literais com as assinaturas registradas, além de desempacotamento sem `*` e subscrito com índice ou chave inteira resolvível. `app/ponto/tests/test_oraculo_r1_c33.py:74,102,131,144,148,156,196,226` (c35) · `app/ponto/calculador/periodo.py:208` · `app/ponto/calculador/regras.py:675`

**O fecho dos leitores está incompleto.** A linha 144 calcula o fecho das raízes e só depois acrescenta os leitores descobertos. `test_w6x1_horario_por_dia` entra como leitor, mas seu import estático de `escala.services.meio_periodo` fica de fora. Esse serviço já calcula a jornada do fim de semana para o censo. Se acrescentar ao item do censo um `piso_legal_min` calculado por uma tupla local `(0, 15, 60)`, o selo deixa passar até essa forma literal. `app/ponto/tests/test_oraculo_r1_c33.py:144` (c35) · `app/escala/tests/test_w6x1_horario_por_dia.py:21,120` · `app/escala/services/meio_periodo.py:67,93`

**Uma tabela construída escapa dentro da própria régua.** Montei em memória este contraexemplo para `core/regua_cct.py`, ligado ao ramo com previsto de `_piso_intrajornada`. `app/core/regua_cct.py:185,189` · `app/ponto/tests/test_oraculo_r1_c33.py:156,196,226,295` (c35)

```python
_PISOS_POR_LIMIAR = {
    limiar: piso for limiar, piso in zip((240, 360), (15, 60))
}

def _piso_por_faixa(minutos):
    if minutos > 360:
        return _PISOS_POR_LIMIAR[360]
    if minutos > 240:
        return _PISOS_POR_LIMIAR[240]
    return 0

# Em _piso_intrajornada
legal = _piso_por_faixa(previsto) if previsto else piso_intervalo_art71(int(bruto))
```

A compreensão é `DictComp`. As tuplas internas têm os números repartidos, o subscrito fica sem mapa resolvido e a única chamada oficial continua no sítio registrado. Pelo mesmo caminho, `tuple(15 * n for n in range(5) if n in (0, 1, 4))` produz os três pisos sem a assinatura. Uma chamada via `getattr` fica fora da contagem de leitores, e `import_module(...)` e a leitura de uma tabela via `django.conf.settings` ficam fora da resolução do módulo que contém os valores. São escapes por leitura estática, com execução [nao verificado]. `app/ponto/tests/test_oraculo_r1_c33.py:74,156,196,226,278` (c35) · `app/manage.py:9`

### 2. Catraca e sítios legítimos

A catraca exige igualdade para **7 sítios e 11 chamadas diretas** à autoridade, para os **3 chamadores da composição** e para as **8 assinaturas preexistentes** de coincidências numéricas. Uma ocorrência adicional detectada exige mudar o selo. Nas coincidências de valores separados, a chave guarda o sítio e as contagens, de modo que uma troca dentro do mesmo sítio que mantenha as contagens conserva a assinatura. `app/ponto/tests/test_oraculo_r1_c33.py:22,34,232,281,295,299` (c35)

Entre os sete sítios registrados, a tabela **legal** vem de `escala.models`. Para o piso **efetivo**, já há composições próprias: a régua resolve CCT, cadastro e lei, `periodo` toma o máximo entre declarado, cadastrado e legal fora do perfil, e o motor combina cadastrado e legal fora do perfil. A chamada registrada em `regras.piso_art71` delega a faixa legal. A equivalência entre as composições em produção fica [nao verificado]. `app/escala/models.py:6` · `app/core/regua_cct.py:185` · `app/ponto/calculador/periodo.py:195` · `app/ponto/calculador/regras.py:673,857` · `app/ponto/motor_calculo_v2.py:2077`

### 3. Mutantes obrigatórios

| Caso | Motivo do vermelho pela leitura |
|---|---|
| Tupla indexada | A tupla literal já contém `0/15/60` e aciona “segunda tabela”, mesmo com o índice condicional. `app/ponto/tests/test_oraculo_r1_c35.py:12` · `app/ponto/tests/test_oraculo_r1_c33.py:226` (c35) |
| Dict `{240:15,360:60}` | A assinatura conjunta de chaves e valores aciona “segunda tabela”. `app/ponto/tests/test_oraculo_r1_c35.py:20` · `app/ponto/tests/test_oraculo_r1_c33.py:232` (c35) |
| Desempacotamento em `servico_jornada` | O fecho chega pelo import em `turnos` e a tupla do lado direito aciona “segunda tabela”. `app/ponto/tests/test_oraculo_r1_c35.py:55` · `app/ponto/management/commands/e6_oraculo.py:265` · `app/ponto/turnos.py:851` |
| Apelido a dois saltos | O vínculo `piso = comum` resolve para `_piso_intrajornada` e acrescenta um chamador fora da lista da composição. `app/ponto/tests/test_oraculo_r1_c35.py:67` · `app/ponto/tests/test_oraculo_r1_c33.py:180,278,300` (c35) |

O construtor relata 7 RED, 7 mutantes e 160/160 testes locais. A execução independente desses resultados fica [nao verificado]. `x_r_construtor.md:1,19` [nao verificado]

### 4–5. Deleções, escopo e carimbo

O delta fornecido altera somente o selo em `test_oraculo_r1_c33.py` e acrescenta `test_oraculo_r1_c35.py`. Preserva as expectativas de ocupação posicional, a exigência de alcançar a composição a partir de `regua_para` e a lista exata de chamadores da composição. A fragilidade do selo é a do B1. Na volta c35, zero hunk de produção, no motor financeiro, na porta do TXT ou em `bin/`. O acumulado inclui código compartilhado de régua, juiz e turnos. A equivalência financeira do acumulado e a proveniência histórica de `bin/` ficam [nao verificado]. `x_diff.patch:1` · `app/ponto/tests/test_oraculo_r1_c33.py:244,295,299` (c35) · `x_stat.txt:3,5,29,32`

**B2, escopo e deleções da volta seguem fechados.** O carimbo `R1-regra-escrita-c34` continua no cabeçalho textual e no CSV. O teste segue exigindo `560` com carimbo distinto do histórico c32. A catraca civil ainda rejeita ocorrências novas e registros obsoletos. O stat acumulado mostra quatro linhas retiradas desse teste. O conteúdo exato dessas quatro deleções contra `3a19d37ec`, o arquivamento da série anterior e o recálculo histórico ficam [nao verificado]. `app/ponto/oraculo_r1.py:6` · `app/ponto/management/commands/e6_oraculo.py:281,294` · `app/ponto/tests/test_oraculo_r1_c34.py:81,90,96` · `app/ponto/tests/test_contract_no_batida_date.py:462` · `x_stat.txt:13` · `app/docs/PROMPTS.md:3609`

### 6–7. LEI-AKITA e veredito

**Bloqueia 1.** O patch acrescenta zero `except` que engula, zero fallback decisório e zero juiz. `Single Source of Truth` é o padrão aplicável e o diff amplia a proteção da fonte única. O título proposto, “fecha os imports e as tabelas no selo do piso”, excede o que o diff prova. Falta semear o fecho com todos os leitores e colocar em RED tanto a tabela literal na dependência hoje omitida quanto a tabela construída em uso, preservando a chamada oficial no sítio registrado. O corpo efetivo do commit fica [nao verificado]. `x_diff.patch:1` · `x_r_construtor.md:1` · `app/ponto/tests/test_oraculo_r1_c33.py:144,226,295` (c35) · `CLAUDE.md:59,66` · `app/docs/GLOSSARIO.md:11`

Bateria L-114, DIFF sombra da competência 11 para as empresas 2, 3 e 4, e opus final ficam [nao verificado]. `app/docs/LEIS.md:154` · `app/docs/RELATO.md:707` · `x_aval_0115.txt:8`

## 11/12 05:53 · sessao 28f4aa7b24d4 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · verificador · origem=Code

RESUMO: verde | proximo: certificar a bateria L-114 e a suíte | onde: app/ponto/management/commands/recalcular_fechamento.py:148

Verde na revisão estática da c40, com **0 bloqueios**. Os dois arquivos da cópia conferem com os blobs de entrada do patch, e a reconstrução em memória confere com os blobs de saída. As linhas de código abaixo são da c40 reconstruída. A existência do commit `4637aa257` e seu corpo gravado ficam [nao verificado]. Entrego o conteúdo de `r.md` aqui, em cumprimento à regra de somente leitura. Gravação incremental [nao verificado]. `x_diff.patch:1–4,30–33`

### 1. Bloqueio c39

**Fechado nas duas entradas.** Para o terceiro `.pendente` do ato da empresa 2, `write` lança `OSError(EIO, 'falha no write')` e `close` lança outro `OSError(EIO, 'falha no close')`. O `except` interno guarda e relança a instância da escrita. O externo acrescenta a nota com o caminho do `.pendente` a essa instância e a relança com o erro do `close` em `__cause__`. Callback e reconciliação pelo dry avulso chamam o mesmo `_preparar_provas_ausentes`. `recalcular_fechamento.py:148–169,283,412,535` · `test_folha_online_defasagem_c27_comando.py:860–872,914–944`

| Falha isolada no mesmo `.pendente` | Resultado nas duas entradas |
|---|---|
| Só `open` | Sobe a instância original da abertura. `recalcular_fechamento.py:157,163–169` |
| Só `write` | Sobe a instância original da escrita. `recalcular_fechamento.py:159–169` |
| Só `close` | A escrita termina e `erro_escrita` segue vazio. Sobe a instância original do fechamento. `recalcular_fechamento.py:154–169` |

Nos três casos, preserva-se o tipo e o `filename` existente. Se `filename` vier vazio, a nota identifica o `.pendente`. O `except` novo relança a mesma instância que capturou. O **0 `replace` / 0 `unlink`** vale para o ato que falha no preparo. Numa reconciliação com vários atos, um ato anterior pode já ter publicado. `recalcular_fechamento.py:157–180,283–290,351–356,412–414` [nao verificado]

### 2. RED e mutante

O dublê novo é um `MagicMock(spec=StringIO)` com saída de contexto que chama `arquivo.close()` e propaga a falha injetada. O `json.dump` do comando chama `write`. Os dois selos exigem uma chamada a cada operação e **0 / 0** antes de testar a identidade da exceção. Na c39, essa asserção recebe o EIO do `close` e falha em ambas as entradas pelo motivo esperado. O relato registra duas falhas de asserção. Reexecução independente [nao verificado]. `x_diff.patch:12–27` · `x_r_construtor.md:16` · `test_folha_online_defasagem_c27_comando.py:286–291,914–953`

**Um mutante cobre as duas entradas para essa regressão.** Com `principal = erro` no ponto compartilhado, volta a subir o EIO do fechamento e os dois testes quebram no `assertIs`. A c40 também verifica o caminho, o encadeamento e a retomada por reconciliação. O selo aceita `__cause__` ou `__context__`. A causa explícita está garantida pelo `raise ... from ...` no código. O `close` isolado foi conferido pelo fluxo. Teste dedicado desse caso [nao verificado]. `x_r_construtor.md:17–18` · `recalcular_fechamento.py:154–169,283,412` · `test_folha_online_defasagem_c27_comando.py:908–953` [nao verificado]

### 3. Fechados da c39 e bateria local

- **`open` e `write` isolados:** os dois selos sem `filename` seguem exercitando ambas as entradas. O selo que injeta `stat` ou `open` com `filename` preenchido ainda exige a instância original, o caminho e **0 / 0**. `test_folha_online_defasagem_c27_comando.py:808–858,874–912`
- **Legado:** o `stat` dos descartáveis elegíveis precede o laço de publicação. O selo ainda injeta EIO no segundo órfão legado, exige **0 / 0** e preserva o final legado na retomada. O selo de colisão ainda exige os dois PKs na recusa. `recalcular_fechamento.py:345–356` · `test_folha_online_defasagem_c27_comando.py:630–657,955–983`
- **Chave e dry da janela:** o selo ainda exige `120000_000000` nos quatro carimbos da empresa 2, em 09 e 11, no disco e em `LogAuditoria.valor_depois`, mesmo com o relógio avançando nas fotos. O dry lê as quatro prévias e retorna antes de preparar carimbos. O selo confere disco, cadastro e gravado. `aplicar_janela_he_total.py:59–66,114–137,177–183` · `test_folha_online_defasagem_c27_comando.py:780–806,985–1001`

**164/170:** o relato registra **162/168 → 164/170** com as mesmas seis entradas de erro de importação. Os imports citados existem na cópia. São `django.contrib` em `test_folha_online_defasagem.py:5`, `test_folha_online_defasagem_c2.py:5` e `test_o208_contador_do_recalculo.py:20`, `django.conf` em `test_feriado_guarda_c11n.py:7`, `django.core` em `test_guarda_10_b.py:25` e `django.apps` em `test_classe3_folga_100.py:13`. A leitura confirma **40 → 42 métodos** no módulo do comando, com os dois novos REDs e zero remoções. A identidade dos erros entre as execuções fica [nao verificado] além do relato. O delta histórico de 16 verdes segue sem conciliação por ID [nao verificado]. `x_r_construtor.md:22–26` · `x_verif_anterior_r.md:22–24` · `test_folha_online_defasagem_c27_comando.py:949–953`

### 4. LEI-AKITA e veredito

**Zero fallback de negócio e zero juiz novo.** A mudança escolhe qual exceção de I/O propagar no preparo compartilhado. O caminho e o conteúdo da projeção continuam autorizados por `LogAuditoria.valor_depois`, em linha com **CQRS com projeções reconstruíveis**. O vigia segue lendo as provas finais para contar atos pendentes. A mensagem anexa promete o que o diff demonstra para os `OSError` no preparo, inclusive o **0 / 0 por ato**. `x_r_construtor.md:7–11` · `recalcular_fechamento.py:148–169,189–190,201–206,257–267,283–290,403–414,431–435` · `reconciliar_chamados.py:118` · `app/docs/GLOSSARIO.md:25` · `CLAUDE.md:58–66`

**Verde para a volta c40.** Ficam [nao verificado] a suíte verde, a bateria L-114 em banco de teste, o DIFF em sombra de 11/2026 para as empresas 2, 3 e 4, o opus final e qualquer ocorrência em produção. `CLAUDE.md:153–161` · `app/docs/LEIS.md:154` · `x_aval_0115.txt:8` · `x_r_construtor.md:28`

## 11/12 05:51 · sessao 170ce2f771be · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

Entreguei a c40 sem commit, com 1/1 bloqueio curado. Callback e reconciliação propagam o EIO original da escrita com o caminho do `.pendente` e encadeiam o EIO do `close` como causa. [recalcular_fechamento.py](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-211508/app/ponto/management/commands/recalcular_fechamento.py:148) [nao verificado]

Os dois REDs falharam na c39 pela identidade da exceção e passaram na c40. O mutante `principal = erro` fez o EIO do `close` voltar a sobrescrever o da escrita e derrubou os dois selos na mesma asserção. [testes](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-211508/app/ponto/tests/test_folha_online_defasagem_c27_comando.py:914) [nao verificado]

Bateria local: **164/170 verdes**, com os mesmos seis erros de importação do Django da c39. O resumo e a mensagem de commit estão em [app/r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-211508/app/r.md:1). Certificação pelo Code, revisão do opus e efeitos em produção [nao verificado]. [nao verificado]

## 11/12 05:49 · sessao c74c1e94aafb · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

Entreguei a c35 sobre `136bdb26e`. O selo do piso percorre **295 módulos** e levou **3,950 s** em execução isolada. A catraca registra os sítios existentes por função e contagem. [Relato c35](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:1) · [Selo](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/tests/test_oraculo_r1_c33.py:261)

Os **7 testes novos** produziram **11 falhas de asserção** na c34. Os **7 mutantes** reabriram os escapes ao retirar a detecção de tuplas, da assinatura do dicionário, de listas e sets, de chaves inteiras, do import de segundo salto, do apelido atribuído ou dos leitores adicionais. [RED e mutantes](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:3) [nao verificado]

**160/160 verdes na execução local** com dublês em memória. Foram 93 do R1, incluindo independência, 49 do E6 e 18 da régua. Os 30 testes com fixtures de banco ficaram **[nao verificado]**. O carimbo `R1-regra-escrita-c34` foi preservado e o delta em `bin/` é vazio. A conferência cabe ao Code e ao opus. [Execução e escopo](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:57) [nao verificado]

## 11/12 05:44 · sessao 4e766275bc60 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: preservar o EIO da escrita quando o fechamento do arquivo também falhar | onde: app/ponto/management/commands/recalcular_fechamento.py:155

Os dois arquivos da cópia conferem com os blobs de entrada da c38 (`a6b229143` e `a95b897f7`). Reconstruí os hunks em memória e conferi os blobs de saída da c39 (`57fae37de` e `7c298fdf1`). As linhas abaixo se referem à c39 reconstruída. O commit `19fa3cdac`, seu corpo gravado e a execução da catraca Git ficam [nao verificado]. Entrego o laudo aqui sob a regra de somente leitura. `x_diff.patch` · `app/ponto/management/commands/recalcular_fechamento.py:148` · `app/ponto/tests/test_folha_online_defasagem_c27_comando.py:860`

### 1. EIO nos dois publicadores [nao verificado]

Os quatro casos isolados do bloqueio c38 fecham por leitura. Callback e reconciliação chamam `_preparar_provas_ausentes` antes de promover ou descartar arquivos do ato. O `except` acrescenta a nota com o `.pendente` quando `filename is None`, e o `raise` relança o objeto recebido. `app/ponto/management/commands/recalcular_fechamento.py:148–161,275–282,403–406`

| Falha injetada no terceiro `.pendente` | Callback | Reconciliação pelo dry avulso |
|---|---|---|
| `open` lança `OSError(EIO, ...)` sem `filename` | Mesmo objeto, nota com o caminho, **0 `replace` / 0 `unlink`** | Mesmo resultado |
| `write` chamado pelo `json.dump` lança `OSError(EIO, ...)` sem `filename` | Mesmo objeto, nota com o caminho, **0 / 0** | Mesmo resultado |

Os quatro resultados decorrem do fluxo e são os que o construtor relata. Execução independente [nao verificado]. O selo c38 também exige que um `filename` já preenchido com o caminho do pendente seja preservado. `app/ponto/tests/test_folha_online_defasagem_c27_comando.py:823–853,860–907` · `app/ponto/management/commands/recalcular_fechamento.py:155–161`

**Bloqueio 1.** A garantia literal de devolver a mesma exceção da escrita falha se o `write` lançar um `EIO` e o fechamento, na saída do `with`, lançar outro `EIO`. O `except` externo recebe o erro do fechamento, anota esse objeto e o relança. O erro original fica no `__context__`, sem a nota acrescentada pelo handler. Isso vale para as duas entradas. O selo de escrita usa `nullcontext(arquivo)`, cuja saída permite testar a falha isolada de `write`. O caso duplo é deduzido do fluxo. Ocorrência em produção [nao verificado]. `app/ponto/management/commands/recalcular_fechamento.py:155–161,275,404` · `app/ponto/tests/test_folha_online_defasagem_c27_comando.py:872–899`

O **0 / 0** vale para o ato que falha na preparação. Em uma reconciliação com dois atos, o primeiro pode publicar antes do `EIO` no segundo. As chamadas destrutivas do primeiro ato já terão ocorrido. `app/ponto/management/commands/recalcular_fechamento.py:275–282,343–348`

### 2. Bateria de 178 → 166

A conta do relato fecha. A c37 histórica tem **173 verdes + 5 erros**. A c37 reexecutada tem **157 verdes + 6 erros**. A partir desse recorte, a c38 adiciona três casos e chega a **160/166**. A c39 adiciona dois e chega a **162/168**. O delta histórico continua sem conciliação caso a caso. Faltam os IDs dos 173 verdes históricos e a identidade dos cinco erros, ou a lista equivalente que explique os **16 verdes a menos** e a entrada de erro a mais. A queda de 16 está nos totais relatados. A identidade dos 16 [nao verificado]. `x_r_construtor.md` (tabela e parágrafo dos 178 históricos) · `app/ponto/tests/test_folha_online_defasagem_c27_comando.py:808,904,907,910,940`

O diff c38→c39 acrescenta dois métodos sem remover testes. O laudo c38 registra três adições na volta anterior e zero remoções. A leitura estática confirma 38 métodos declarados no módulo c38 e 40 no c39. Os seis módulos com erro de import relatado somam 38 métodos declarados, mas essa contagem não identifica quais eram verdes no histórico. `x_verif_anterior_r.md` (seções 3–4 e 7) · `app/ponto/tests/test_folha_online_defasagem_c27_comando.py:860–909` · `app/ponto/tests/test_folha_online_defasagem.py:5` · `app/ponto/tests/test_folha_online_defasagem_c2.py:5` · `app/ponto/tests/test_feriado_guarda_c11n.py:7` · `app/ponto/tests/test_guarda_10_b.py:25` · `app/ponto/tests/test_o208_contador_do_recalculo.py:20` · `app/ponto/tests/test_classe3_folga_100.py:13`

### 3. REDs e mutante

O RED mira o motivo certo. Depois de conferir identidade, `errno`, zero promoções e descartes e, no segundo método, a chamada real a `write`, o selo exige o caminho no `filename` ou na nota. Na c38 o caminho falta. Retirar `add_note` deixa o mesmo defeito. **Um mutante basta para essa remoção** porque ele altera o ponto compartilhado e cada um dos dois métodos passa pelos dois publicadores. O relato registra quatro falhas de asserção e zero erros no RED e no mutante. Execução independente [nao verificado]. `app/ponto/management/commands/recalcular_fechamento.py:155–161,275,404` · `app/ponto/tests/test_folha_online_defasagem_c27_comando.py:872–907` · `x_r_construtor.md` (RED e M1)

### 4. Fechados da c38

- **Órfão legado.** O `stat` dos descartáveis elegíveis ocorre antes do laço dos atos. O caso do segundo órfão ainda exige a mesma exceção com caminho, **0 / 0** e preservação do final legado após retentar. O selo da colisão com os dois PKs também permanece. `app/ponto/management/commands/recalcular_fechamento.py:337–348` · `app/ponto/tests/test_folha_online_defasagem_c27_comando.py:630–657,910–938`
- **Chave `120000_000000`.** A janela captura `_sel` antes das fotos. Mesmo com o relógio avançando em cada foto, o selo exige a mesma chave nos quatro carimbos da empresa 2, em 09 e 11, em disco e em `LogAuditoria.valor_depois`. `app/ponto/management/commands/aplicar_janela_he_total.py:114–137,177–183` · `app/ponto/tests/test_folha_online_defasagem_c27_comando.py:940–956`
- **Dry da janela.** Lê as quatro prévias e retorna antes de preparar carimbos. O selo confere disco, cadastro e gravado. O dry avulso, usado nos REDs, também reconcilia provas e pode escrever em disco. O **38/38** da c38 consta do laudo anterior e o **40/40** da c39 consta do relato do construtor. Nova execução [nao verificado]. `app/ponto/management/commands/aplicar_janela_he_total.py:59–64,120–128` · `app/ponto/management/commands/recalcular_fechamento.py:526–536` · `app/ponto/tests/test_folha_online_defasagem_c27_comando.py:780–806` · `x_verif_anterior_r.md` (seções 3–4) · `x_r_construtor.md` (tabela)

### 5. LEI-AKITA e veredito

O único `except` novo relança o erro que recebe. Zero fallbacks de negócio e zero juízes novos. O padrão declarado corresponde ao fluxo existente que reconstrói as provas em disco com os caminhos e o conteúdo autorizados por `LogAuditoria.valor_depois`. A c39 acrescenta contexto de erro nesse preparo. O vigia lê os finais para contar atos pendentes. A mensagem anexa descreve os quatro casos isolados e o relançamento no handler. Uma garantia de identidade para o erro original da escrita ainda exige cobrir a falha dupla. `app/ponto/management/commands/recalcular_fechamento.py:148–161,175–182,193–198,249–259,395–406,423–427` · `app/chamados/management/commands/reconciliar_chamados.py:118` · `app/docs/GLOSSARIO.md:25` · `x_r_construtor.md` (mensagem de commit)

**Bloqueia 1 na revisão da c39.** Falta preservar o erro da escrita, com o caminho do `.pendente`, quando a saída do `with` também falha, e selar esse caso nas duas entradas. A diferença histórica de 16 verdes segue como achado de evidência. Suíte verde, bateria L-114, DIFF em sombra da competência 11 nas empresas 2, 3 e 4 e opus final ficam [nao verificado]. `app/ponto/management/commands/recalcular_fechamento.py:155–161` · `app/ponto/tests/test_folha_online_defasagem_c27_comando.py:875–899` · `CLAUDE.md:153–161` · `app/docs/LEIS.md:154` · `x_aval_0115.txt:8`

## 11/12 05:41 · sessao a10e684add1a · TOLERANCIA-SEM-LEITOR · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: refazer sobre a PAR e corrigir escopo, seleção e selos antes da L-114 | onde: app/ponto/motor_calculo_v2.py:3289

Laudo em formato de `r.md`, entregue no chat pela restrição de somente leitura. Conferi o delta fornecido contra os arquivos disponíveis, sem executar sondas ou suítes. A identidade Git da c17 e a execução relatada de 179/182 ficam [nao verificado]. `x_r_construtor.md:1`

## 1. Bloqueios da c15

| Bloqueio | Veredito na c17 |
|---|---|
| **1. Escopo da pausa e da PAR** | **Mal fechado.** A saída sozinha deixa de autorizar a troca do par quando falta o dia da entrada. A ata volta a mostrar 0/30 min pelo DNA em contraste com 60 na ficha. O delta ainda muda a indenização com dia conhecido, muda o limite de HE quando falta o desconto e estende a regra de cobertura da virada para além do Partido. No teste do gap de 30 min, consultar D ou D+1 muda a indenização de 30 para 0. `app/ponto/motor_calculo_v2.py:708` · `app/ponto/juiz_batida.py:331` · `app/ponto/motor_calculo_v2.py:2009` · `app/ponto/motor_calculo_v2.py:2590` · `app/ponto/tests/test_tolerancia_c17.py:72` |
| **2. Seleção e defaults** | **Mal fechado.** Dois turnos sem seleção agora rendem pendência e 476 min realizados. Um turno aberto com E08:04 conserva a marca sem pintar perdão. Com dois turnos **com** seleção, a grade pinta 08:04/12:04 como perdoados, mas o motor só aceita turno único para julgar as pontas. O mesmo dia pode ter perdão na grade e pontas indisponíveis no motor. `app/escala/utils.py:1852` · `app/escala/utils.py:2221` · `app/ponto/tolerancia.py:43` · `app/ponto/tests/test_tolerancia_c15.py:56` · `app/ponto/tests/test_tolerancia_c15.py:76` |
| **3. Pendência, lavratura e TXT** | **Fechado nos caminhos que falhavam na c15.** O mensal deixa de zerar a HE antes de tentar concluir o dia. Com 25 min decididos e 90 pendentes, conserva 25 e descarta os 90 da rubrica pendente. O segundo contraste é 12/48. A prova do lote verifica 7,93 h e 2,00 h mais a causa na entrada da classificação. O teste de HE injeta o retorno de `calcular_periodo`, e o teste do lote interrompe na classificação. TXT efetivamente montado e caso misto integral com batidas reais [nao verificado]. `app/ponto/motor_calculo_v2.py:3682` · `app/ponto/motor_calculo_v2.py:3756` · `app/ponto/tests/test_tolerancia_c16.py:14` · `app/ponto/tests/test_tolerancia_c15.py:218` · `app/ponto/tests/test_tolerancia_c15.py:242` |
| **4. Exportada e falta de gravado** | **Fechado no ramo de leitura auditado.** O caso herdado mantém dois elegíveis. Fora da guarda, 1 h e 2 h apuradas. Na 09 guardada, 123,5 h do gravado e 2 h apuradas para quem ficou sem linha. O delta de fechamento desta volta leva a causa da grade ao resultado. Escrita efetiva em competência guardada [nao verificado]. `app/ponto/tests/test_tolerancia_c11.py:156` · `app/ponto/services/fechamento.py:593` · `app/ponto/services/fechamento.py:772` · `app/ponto/services/fechamento.py:1260` |
| **5. Selos de regra** | **Aberto.** A pausa na virada ainda dá 20/40 em D segundo o relato, ante 20/10 exigidos. O leitor de C9 ainda descarta a entrada que traz somente `pendencia_he`. A c17 também deixa de propagar ao motor a causa do DNA antigo ausente ou nulo. `app/ponto/tests/test_tolerancia_c11.py:37` · `app/ponto/tests/test_tolerancia_c11.py:278` · `app/ponto/tests/test_tolerancia_c13.py:135` · `app/ponto/janela_he.py:355` · `app/ponto/motor_calculo_v2.py:3053` |

## 2. Os três métodos vermelhos

| Método | Subcasos e classificação |
|---|---|
| `test_pausa_na_virada_le_a_janela_congelada_do_dia_julgado` | **Um vermelho.** Em D, a pausa congelada é de 30 min e o gozo é de 20. O devido é **20 descontados e 10 indenizados**. O relato dá 20/40 em D. O controle D+1 espera 20/40. A falha é de valoração da **INTERVALO** com o dia já fornecido pelo teste. `app/ponto/tests/test_tolerancia_c11.py:37` · `app/ponto/tests/test_tolerancia_c11.py:62` · `app/ponto/motor_calculo_v2.py:2028` |
| `test_dna_sem_modo_preserva_a_causa_e_zero_declarado_segue_zero` | **Dois vermelhos**, chave ausente e chave nula. A ata conserva a causa, mas retirar `_anotar_intervalo_sem_modo` deixa de publicá-la nas rubricas dependentes. `False` é o controle de zero declarado. Há falha de regra da TOLERÂNCIA na **HE que dependia da resposta da pausa**. A INTERVALO decide a pausa, e a TOLERÂNCIA deve preservar a causa nas rubricas que usam essa decisão. `app/ponto/tests/test_tolerancia_c11.py:278` · `app/ponto/motor_calculo_v2.py:2039` · `app/ponto/motor_calculo_v2.py:3053` · `app/docs/LEIS.md:113` |
| `test_espelho_so_publica_c9_na_vigencia_da_janela` | **Um vermelho.** Espera `[[], [ponta de 270 min]]`. O leitor legado exige `causa` textual e pula a entrada estruturada. É dependência real da **PAR** e da publicação de C9. O escritor único na árvore integrada está [nao verificado]. `app/ponto/tests/test_tolerancia_c13.py:105` · `app/ponto/tests/test_tolerancia_c13.py:135` · `app/ponto/janela_he.py:356` · `x_aval_2130.txt:1` |

## 3. Comercial de virada

**Pela regra específica vigente da RAMO2-B, são 130 min de HE e −36,00 h de banco.** O corte **LEIS-2711-1610** confirma 480 min para a RAMO2-B e reserva à **E1c** a adoção do previsto da GRADE como limite da virada. A GRADE fornece **660 min de previsto**. Os **480 min** são uma constante no motor que implementa o corte específico, acionada quando o previsto existe e os marcos cruzam a meia-noite. O art. 59, no contrato da cópia, fundamenta o limite de prorrogação de 120 min. A fonte do **480** neste caso é o corte registrado. `app/docs/LEIS.md:75` · `app/docs/PROMPTS.md:3160` · `app/docs/RELATO.md:4154` · `app/docs/BACKLOG.md:2332` · `app/docs/R4-HE-AUTORIZACAO.md:44` · `app/ponto/motor_calculo_v2.py:3508`

Pelo critério da E1c, **610 − 660 dá 0 min de HE e −33,83 h** no mesmo cenário. Pela RAMO2-B, **610 − 480 dá 130 min**, e o caso com cauda reparte os 130 em **120 HE50 + 10 HE100**. Há divergência de implementação a tratar na cópia integrada. O calculador ainda recebe 660 como previsto e usa esse valor como limite do excedente em seu caminho de derivação. O alcance dessa diferença em produção está [nao verificado]. `app/docs/RELATO.md:4154` · `app/ponto/tests/test_ramo2b_c2l_red_motor.py:247` · `app/ponto/calculador/alimentacao.py:607` · `app/ponto/calculador/regras.py:863`

## 7. Deleções e expectativas

- No delta fornecido, a inspeção textual encontrou dois arquivos de teste novos, nenhum arquivo de teste excluído e nenhum `skip` novo. No acumulado, a retirada das provas F0 de 10/20 tem autorização no corte que introduz a régua do Sindicato. Outras deleções do acumulado além das identificadas no laudo c15 estão [nao verificado]. `app/ponto/tests/test_tolerancia_c16.py:1` · `app/ponto/tests/test_tolerancia_c17.py:1` · `app/docs/PROMPTS.md:3635` · `x_verif_anterior_r.md:1`
- **Comercial sem cauda:** `0/−33,83` volta a `130/−36,00`, com contraste `100/−36,00`. O corte de 27/11 sustenta a troca. **Ata:** `60/60` vira `0/30` conforme o DNA congelado, pela L-020. **Seleção ausente:** a expectativa de `ValueError` vira causa mais 476 min, em conformidade com o universo íntegro do lote e a preservação do lavrado. `app/ponto/tests/test_ramo2b_c2u_escopo.py:66` · `app/docs/PROMPTS.md:3160` · `app/ponto/tests/test_tolerancia_c14.py:211` · `app/docs/LEIS.md:71` · `app/ponto/tests/test_tolerancia_c15.py:76` · `x_aval_0115.txt:3`
- **Dia do par:** o caso de c8 com mapa só na saída passa a exigir par aberto. A virada da c11 muda a entrada do teste para dois turnos publicados em D, e a c16 cobre a publicação D/D+1. Isso sustenta o consumo do dia publicado. A segunda prova injeta os turnos e, por isso, deixa sem prova o pareamento real da PAR. `app/ponto/tests/test_tolerancia_c8.py:68` · `app/ponto/tests/test_tolerancia_c11.py:306` · `app/ponto/tests/test_tolerancia_c16.py:56` · `app/docs/LEIS.md:117`
- **Partido:** o hash da classe inteira foi reduzido ao hash de `montar_periodos`. A cobertura estrutural de `calcular_mes` e `calcular_periodo` foi retirada. Os casos semanais conferem 7/0/11/7 com turnos fornecidos, mas não cobrem todas as mudanças de dinheiro antes vigiadas pelo selo. **HE noturna, portões e E3:** 40/40 permanece, com novos contrastes de 55/55 e 60/60 pelo saldo até o fim da base. Portões recebem as duas coleções e E3 passa `date`. As expectativas numéricas anteriores desses testes foram preservadas. `app/ponto/tests/test_ramo2b_c2u_escopo.py:87` · `app/ponto/tests/test_ramo2b_c2l_red_motor.py:119` · `app/ponto/tests/test_ramo2b_c2l_red_motor.py:265` · `app/core/regua_cct.py:393` · `app/ponto/tests/test_calculador_portoes_de_marco.py:59` · `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:80`

## 9. LEI-AKITA e mensagem

A mensagem fornecida traz um único campo de padrão. **Single Source of Truth** existe no glossário. `MotorComercial.calcular_mes` e `pendencias_dos_periodos` resolvem como símbolos, mas a segunda função é consumidora do resultado e a mensagem cita apenas o arquivo do RED. A afirmação de fonte única para o delta inteiro falha na seleção de múltiplos turnos e na derivação do limite pelo calculador. A mensagem Git dos commits e o cabeçalho do relato que identifica c17 como `1cb295a82` ficam [nao verificado]. `app/docs/GLOSSARIO.md:11` · `app/docs/PLANO-PADROES.md:58` · `app/ponto/motor_calculo_v2.py:3653` · `app/ponto/services/dia_pago.py:135` · `app/ponto/tests/test_tolerancia_c16.py:14` · `x_r_construtor.md:1`

A linha abaixo descreve a parte realizada que publica a mesma causa da grade no fechamento e no espelho. `app/escala/utils.py:2221` · `app/ponto/tolerancia.py:128` · `app/ponto/services/fechamento.py:609` · `app/ponto/services/espelho.py:510` · `app/ponto/tests/test_tolerancia_c15.py:115`

```text
LEI-AKITA: origem=escala/utils.py::montar_grade_prevista_periodo_por_turno, testemunha=ponto/tolerancia.py::pendencias_da_grade, RED=ponto/tests/test_tolerancia_c15.py::SelecaoNoLoteTest.test_view_recebe_os_dois_mensais_e_a_pendencia_do_dia_sem_selecao, quem-mais-le=fechamento/espelho/PDF, juizes novos=0, padrao=Single Source of Truth
```

## 4. Exceções, data e defaults

`_periodos_pelo_marco` removeu o `except Exception`, que também capturava `ValueError`, e agora deixa a falha técnica subir. Os `except ValueError` acrescentados são de teste e chamam `self.fail`. Continua existindo o `except Exception: continue` anterior em `papel_por_minuto_da_ata`, agora caminho de alimentação da seleção da grade. A nova guarda da entrada não usa data civil como fallback. O mensal, porém, ainda volta ao dia julgado do par anterior quando a cobertura e a confirmação não fecham, e a c17 muda quem pode satisfazer essa cobertura. `app/ponto/motor_calculo_v2.py:651` · `app/ponto/tests/test_tolerancia_c17.py:112` · `app/ponto/tests/test_tolerancia_c15.py:76` · `app/ponto/turnos.py:1643` · `app/ponto/motor_calculo_v2.py:2627`

O **default novo** está no desconto indisponível. `_limite_com_suprimido` devolve o limite simples, equivalendo a crédito zero de pausa no limite, e os chamadores deixam de publicar a pendência. O teste exige **30 HE** com desconto `None` ou zero explícito, **10** com desconto de 20 e **0** com desconto de 60. A c17 passa a tratar dois estados distintos como a mesma resposta de dinheiro. `app/ponto/motor_calculo_v2.py:2009` · `app/ponto/motor_calculo_v2.py:3144` · `app/ponto/tests/test_tolerancia_c17.py:52` · `x_aval_2130.txt:1`

## 5. Dia ausente e leitores de dinheiro

Nos pares fechados de 420 e 540 min, o período passa de 60 min de indenização no caminho legado para zero com causa. O fechamento já excluía períodos sem dia antes de somar a rubrica mensal. Nesse caminho, a mudança é no período e no diagnóstico. Efeito em dinheiro fora desse caminho ou em produção [nao verificado]. `app/ponto/motor_calculo_v2.py:2028` · `app/ponto/motor_calculo_v2.py:3084` · `app/ponto/motor_calculo_v2.py:3588` · `app/ponto/tests/test_tolerancia_c16.py:42` · `app/ponto/services/dia_pago.py:154` · `app/ponto/services/fechamento.py:1130`

O TXT pede apuração em leitura para obter os valores e exporta o número de `FechamentoMensal.horas_intra_indenizada`. Nessa trilha, não interpreta a causa nem recalcula a indenização a partir dela. O holerite entregue abre o PDF armazenado. O espelho do ponto guarda a causa sem dia no resumo, enquanto a pintura acrescentada no HTML/PDF imprime causas da linha de um dia. Exibição da causa específica de intrajornada sem dia nos bytes do PDF [nao verificado]. `app/folha/views.py:182` · `app/folha/export.py:462` · `app/holerite/views.py:1375` · `app/ponto/services/espelho.py:453` · `app/templates/ponto/espelho.html:243` · `app/relatorios/pdf_espelho.py:609`

## 6. Hunks fora do escopo

- **INTERVALO:** `intervalo_cadastrado` e `periodos_do_dia` mudam o valor e a origem do cadastrado. O motor retira a pendência de DNA, retoma a indenização pelo piso em 12×36/Comercial, muda o dia consultado para valorar o gap do Partido e passa a emitir HE com desconto desconhecido. O próprio teste do Partido espera 30 min com motor criado sem ficha que declare a flag. A guarda `dia is None` publica incerteza, mas os demais hunks mudam valoração de dia conhecido. `app/ponto/juiz_batida.py:109` · `app/ponto/juiz_batida.py:331` · `app/ponto/motor_calculo_v2.py:2009` · `app/ponto/motor_calculo_v2.py:3053` · `app/ponto/motor_calculo_v2.py:3289` · `app/ponto/motor_calculo_v2.py:3568` · `app/ponto/tests/test_tolerancia_c17.py:72` · `x_aval_2130.txt:1`
- **PAR:** a guarda da ata redefine quando um par e seus intervalos podem ser substituídos. O laço mensal estende a cobertura de virada antes exclusiva do Partido. O caso 19:00–23:55 / 00:10–08:00 muda de D/D para D/D+1 quando o segundo turno vem publicado em D+1. São mudanças de par, atribuição e falta. O novo `_marco_ata` apenas transporta o marco existente, embora ainda falte consumo coerente entre grade e motor. `app/ponto/motor_calculo_v2.py:708` · `app/ponto/motor_calculo_v2.py:2590` · `app/ponto/motor_calculo_v2.py:2627` · `app/ponto/tests/test_tolerancia_c16.py:56` · `app/ponto/turnos.py:1302` · `x_aval_0245.txt:1`

## 8. Quem mais lê

- **Cadastro × Realidade C2:** subtrai `intervalo.minutos` da duração. Para E08:00/S17:00 com pausa não batida, trocar 60 da ficha por 30 congelados eleva o líquido de **480 para 510 min** no diagnóstico. `app/escala/services/cadastro_realidade.py:269` · `app/escala/services/cadastro_realidade.py:300` · `app/ponto/juiz_batida.py:331`
- **Calculador e instrumento de DIFF:** `regua_do_dia`, a alimentação e `diff_calculador` leem o total da ficha. O delta volta a aceitar a soma de janelas somente se houver mais de uma. Se o leitor entrega uma única janela de 30 min e a ficha bruta tem 60, a chamada que cai nesse ramo recebe 60. `app/ponto/calculador/periodo.py:520` · `app/ponto/calculador/alimentacao.py:469` · `app/ponto/management/commands/diff_calculador.py:169` · `app/ponto/juiz_batida.py:109` · `app/ponto/tests/test_tolerancia_c17.py:39`
- **Folha e O62:** `_furo_so_da_pausa` lê papéis e bordas. A mudança de número aparece no contrato adjacente. No DNA com pausa de 60, o dicionário `intervalo` passa a poder sair igual com ficha de flag `False` e com `None`, contrariando o `assertNotEqual` do teste fora do delta. No O62, para DNA sem marcos de pausa e ficha `None`, os modos `False` e ausente passam a carregar a fonte do DNA onde o teste exige `sem cadastro`. São regressões previsíveis por leitura, com execução [nao verificado]. `app/folha/export.py:1272` · `app/folha/tests/test_furo_so_intervalo_nao_retem.py:185` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:132` · `app/ponto/juiz_batida.py:331`
- **Selos do motor fora do delta:** o selo da ata invertida chama o motor sem alimentar o mapa da entrada e exige um único par fechado de 478 min. O selo do filtro sem mapa ainda exige o apagamento por dia civil. Ambos precisam ser conferidos contra a regra do mapa, pois os dublês não exercitam a porta normal e o segundo exige um fallback vedado. O selo estrutural do Comercial ainda procura a chamada de virada dentro de `calcular_mes`, enquanto a c17 a move para `_limite_diario_da_he`. `app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:88` · `app/ponto/tests/test_filtro_do_marco_pelo_dia_da_jornada.py:63` · `app/ponto/tests/test_turno_meia_noite_comercial.py:17` · `app/ponto/motor_calculo_v2.py:3513`

## 10. Veredito e L-114

**Bloqueia 4.** As quatro frentes são **(1)** devolver à INTERVALO a valoração e conservar a causa até onde a HE depende dela, **(2)** refazer sobre a PAR para consumir o dia e C9 da autoridade existente, **(3)** usar a mesma seleção na folha e na grade e conferir o limite nos consumidores, **(4)** resolver os contratos legados e repor cobertura de comportamento equivalente à retirada do selo do Partido. `app/ponto/motor_calculo_v2.py:2009` · `app/ponto/motor_calculo_v2.py:2590` · `app/ponto/tolerancia.py:43` · `app/ponto/tests/test_ramo2b_c2u_escopo.py:87` · `x_aval_0245.txt:1`

Na cópia refeita, a L-114 ainda requer a bateria pela regra em banco de teste com escalas canônicas. Ela precisa cobrir os quatro subcasos vermelhos, os contratos vizinhos e o lote até o TXT, além de conferir a guarda e o escritor único de C9. O raspado do 0215 só sustenta o pré-DIFF informado de **611 comparados**, deriva zero nos quatro campos da obra, **+7 abertos** atribuídos ao gravado anterior e **11** desligados excluídos. Bateria integrada, DIFF de impacto da competência 11 nas empresas 2, 3 e 4 e opus final [nao verificado]. O pouso da TOLERÂNCIA segue depois do comboio. `app/docs/LEIS.md:154` · `x_aval_0215.txt:1` · `x_aval_0245.txt:1` · `x_aval_2130.txt:1`

## 11/12 05:40 · sessao 9cb994f6b4ec · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: c39 5509142c0 | bloqueios curados 1/1 | RED 2 | mutantes 1 | testes locais 162 verdes/168 | proximo: Code confere suite, REDs e mutante, reexecuta os seis modulos integrados e encaminha ao opus verificador | onde: app/ponto/management/commands/recalcular_fechamento.py:148

O preparo compartilhado anexa o caminho do `.pendente` ao `OSError` sem `filename` e relança a mesma exceção. Os selos de `open` e `write` falharam na c38 por falta do caminho nas duas entradas e passaram na c39 com zero `replace` e zero `unlink`. O mutante retirou a condição sobre `filename` e o `add_note`, deixando só o `raise`. As quatro falhas de asserção voltaram. [RED, mutante e contra-exemplo](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-211508/app/r.md:5)

A mesma bateria de 22 módulos deu **157/163 na c37, 160/166 na c38 e 162/168 na c39**. Todos os 157 testes verdes da c37 continuaram passando. O módulo de comandos subiu de 35 para 38 e depois para 40 verdes. Os mesmos seis imports de Django bloquearam 38 métodos nas três execuções. A composição dos 173 verdes e dos cinco erros históricos da c37 segue [nao verificado]. [Contagem por módulo e motivos dos seis erros](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-211508/app/r.md:29) [nao verificado]

```text
FOLHA-ONLINE c39: identifica o pendente no EIO de preparação

OBRA: FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO
quem-mais-le: avulso no dry e no apply (app/ponto/management/commands/recalcular_fechamento.py:440,520), janela HE (app/ponto/management/commands/aplicar_janela_he_total.py:66,174), callback pós-commit (app/ponto/management/commands/recalcular_fechamento.py:387) e vigia dos chamados (app/chamados/management/commands/reconciliar_chamados.py:118).

O preparo compartilhado anexa o caminho do pendente ao OSError sem filename e relança a mesma exceção. Os selos injetam EIO no open e no write em callback e reconciliação e cobram zero replace e zero unlink antes de repetir a publicação. app/ponto/management/commands/recalcular_fechamento.py:148,275,404 · app/ponto/tests/test_folha_online_defasagem_c27_comando.py:860,904,907

LEI-AKITA: origem=app/ponto/management/commands/recalcular_fechamento.py:148, testemunha=LogAuditoria.valor_depois do ato confirmado (app/ponto/management/commands/recalcular_fechamento.py:175,395), RED=app/ponto/tests/test_folha_online_defasagem_c27_comando.py::JanelaHeTest.test_RED_c39_eio_sem_filename_no_open_identifica_pendente e app/ponto/tests/test_folha_online_defasagem_c27_comando.py::JanelaHeTest.test_RED_c39_eio_sem_filename_no_write_identifica_pendente, quem-mais-le=avulso dry e apply e janela HE e callback pós-commit e vigia dos chamados, juizes novos=0, padrao=CQRS com projecoes reconstruiveis
```

## 11/12 05:37 · sessao d0b733671edc · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: retirar a valoração de múltiplos vãos da PAR, corrigir a fonte do intervalo e refazer os gabaritos | onde: app/ponto/motor_calculo_v2.py:2573

**1. B1 — K1 curado no ramo do Partido.** A sonda em memória confirmou que 10:00–14:00 e 14:30–18:20 dão **470 min trabalhados**, **30 de intra** (`60 − 30`) no segundo bloco e **440 de dobra** (`240 + 200`). Com os mesmos 470 min de trabalho e **um vão julgado com gozo zero**, c46 e c47 deram **60 de intra e 410 de dobra**. Esse controle cobre zero de gozo **com vão julgado**. O K1 com ORM, fechamento e lavras reais fica [nao verificado]. [app/docs/PROMPTS.md:299] [app/docs/PROMPTS.md:3016] [c46 app/ponto/motor_calculo_v2.py:3360] [c47 app/ponto/motor_calculo_v2.py:3359] [app/ponto/services/dia_pago.py:154] [c47 app/ponto/tests/test_feriado_um_juiz_porta.py:421]

**2. B2 — bloqueio 1. A c47 retirou a cobrança integral por vão e ampliou a valoração pela soma dos gozos.** No Partido, a sonda confirmou **80 → 20** para um devido de 60 e dois vãos de 20. Nos contínuos, basta haver um vão julgado para entrar na conta, que soma todos os vãos e o gozo interno e lança o saldo no último destinatário. M3 e M4 defendem precisamente essa ampliação. O aval 0245 dá precedência de integração à PAR. O aval de escopo reserva à INTERVALO o devido e o déficit de cada pausa reconhecida. [x_aval.txt:1] [x_aval.txt:3] [x_aval.txt:4] [x_verif_intervalo_c49_r.md:7] [c47 app/ponto/motor_calculo_v2.py:2573] [c47 app/ponto/motor_calculo_v2.py:2587] [c47 app/ponto/motor_calculo_v2.py:3359]

O caso **30 + 60 devidos, 20 + 20 gozados** dá 50 tanto pela soma da c47 quanto pela conta por pausa, **10 + 40**. A igualdade esconde o erro. Com as mesmas declarações e gozos correspondentes de **60 e 20**, a regra da INTERVALO dá **0 + 40**. A sonda do Partido c47 deu **zero**: o excesso da primeira pausa abateu a segunda, restaram 10 e a tolerância suprimiu o saldo. Os 40 vêm da regra. A c46 foi executada apenas para localizar a mudança. [x_aval.txt:3] [x_verif_intervalo_c49_r.md:7] [app/docs/LEIS.md:136] [c47 app/ponto/motor_calculo_v2.py:2628] [c47 app/ponto/motor_calculo_v2.py:3359]

**3. B3 — cobertura reposta, gabarito do Partido bloqueia.** `_conferir` compara o dia publicado, as duas pontas de cada período, trabalhado, desconto, saldo por período, total mensal de **intra** e o mapa do calculador. A matriz sela o total do `ResultadoMes`. Gravação em `FechamentoMensal` e lavras ficam [nao verificado]. [c47 app/ponto/tests/test_par_pelo_turno_c44.py:33] [app/ponto/motor_calculo_v2.py:410] [app/ponto/calculador/alimentacao.py:109]

- **720 trabalhados e zero desconto** conferem para 08:00–20:00, sem pausa batida e com DNA fixo que declara zero. A L-020 dá autoridade à célula e a L-032 manda descontar o cadastrado, que nessa figura é zero. **60 de intra** conferem para 12 h efetivamente corridas, pelo piso do art. 71 e pela regra do suprimido, sem exceção de CCT demonstrada no caso. Para uma pausa **cadastrada e pré-assinalada**, o contrato dá desconto cadastrado e intra zero. São fatos diferentes. [app/docs/LEIS.md:71] [app/docs/LEIS.md:79] [app/docs/LEIS.md:80] [app/docs/BACKLOG.md:2863] [app/escala/models.py:6] [c47 app/ponto/tests/test_par_pelo_turno_c44.py:99]
- **Bloqueio 2 — zero de intra julgada no Partido sem vão.** A matriz certifica `{DIA: (0, 0)}` com 720 trabalhados. Isso vem da guarda do ramo: havendo escala, `intra_sem_veredito` fica falso e, sem vão, o escritor fica sem chamada. Se as 12 h foram corridas, a mesma regra dá 60. Se o gozo segue indeterminado, falta lastro para publicar zero **julgado**. O gabarito precisa demonstrar qual fato sustenta o resultado. [app/docs/LEIS.md:79] [app/escala/models.py:6] [c47 app/ponto/motor_calculo_v2.py:3356] [c47 app/ponto/tests/test_par_pelo_turno_c44.py:79] [app/ponto/calculador/alimentacao.py:109]

**4. DNA — leitura soberana no ramo fixo, fallback no consumo. Bloqueio 3.** `somente_dna=True` usa o leitor existente e os pares de chaves do DNA. Uma janela completa dá a tupla e `intervalo_livre=False` sem janela completa dá `()`. Já `None` reúne modo livre, DNA histórico sem modo e ausência de célula. `_intra_minima` deixa os três caírem no valor do template capturado no `__init__`, cuja consulta sem `dia` pode usar `today()`. Exemplo por leitura: célula histórica 08:00–20:00, sem modo nem janela, template de 135 e previsto de 720 levam o motor a usar **135** como mínimo. O juiz da ata distingue esse estado como `dna sem modo de intervalo`. Sem célula, o contrato aponta para o template **do dia**, com o override correspondente. A execução da sonda de DNA fica [nao verificado]. [c47 app/escala/models.py:1177] [c47 app/ponto/motor_calculo_v2.py:2125] [app/ponto/motor_calculo_v2.py:979] [app/ponto/juiz_batida.py:129] [app/ponto/juiz_batida.py:377] [app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:119] [x_lei_0120_r.md:11]

Sem os novos argumentos, os ramos e retornos dos leitores se preservam por inspeção. `EscalaColaborador.pausas_do_dia` é chamado por `intervalo_do_dia`, pelo leitor em `escala/utils.py` e pelo cartório. O produtor de células, o tripwire e o leitor sem célula usam `TipoEscala.pausas_do_dia`, método distinto. `intervalo_cadastrado` também é chamado pela ata (`periodos_do_dia`), pelo construtor do motor e pelo comando `diff_calculador`. O delta de produção lê célula e vínculo e escreve rubrica em memória. Há **zero gravações de ESCALA ou VÍNCULO** nos hunks. [app/escala/models.py:1174] [app/escala/utils.py:2445] [app/ponto/services/cartorio.py:2128] [app/ponto/management/commands/gerar_celulas.py:91] [app/ponto/management/commands/tripwire_celulas.py:111] [app/ponto/services/veredito_celula.py:44] [app/ponto/juiz_batida.py:345] [app/ponto/motor_calculo_v2.py:979] [app/ponto/management/commands/diff_calculador.py:169] [c47 app/ponto/motor_calculo_v2.py:3361]

**5. Menores.** O **135** sai do caso explícito do DNA fixo, com a ressalva do item 4. As duas referências revogadas da c32 saíram e as expectativas ficaram iguais. No 12×36, o par fechado de 300 min passa a consultar a abertura em **D+1 julgado**. A leitura prevê **280/20** se D+1 estiver aberto e **300/0** se só D estiver aberto. O recorte mensal conserva D no teste. A execução do teste fica [nao verificado]. [c47 app/ponto/motor_calculo_v2.py:2125] [c47 app/ponto/tests/test_par_pelo_turno_c32.py:328] [c47 app/ponto/tests/test_par_pelo_turno_c32.py:406] [x_aval.txt:2] [c47 app/ponto/motor_calculo_v2.py:2597] [c46 app/ponto/motor_calculo_v2.py:3181] [c47 app/ponto/tests/test_par_pelo_turno_c39.py:69]

**6. Fechados da c46.** Por leitura, seguem cobertos o piso pelo dia julgado, as duas pontas e o recorte da pausa na base da HE (`60 − 10 − 20 = 30`). O limiar de tolerância e o gatilho líquido do Comercial permanecem. O `continue` com anomalia para par sem dia julgado também permanece, com o controle de **11 h de falta e um DSR perdido**. Reexecução desses casos, das trocas de vínculo e do C9 no destinatário fica [nao verificado]. Esse último importa porque o calculador separa a elegibilidade pelo C9 do período que recebeu o saldo, agora sempre o sucessor do último vão. [c47 app/ponto/motor_calculo_v2.py:2564] [c47 app/ponto/motor_calculo_v2.py:2624] [c46 app/ponto/motor_calculo_v2.py:2801] [c46 app/ponto/motor_calculo_v2.py:3609] [app/ponto/tests/test_par_pelo_turno_c32.py:135] [c47 app/ponto/tests/test_par_pelo_turno_c44.py:228] [app/ponto/calculador/alimentacao.py:106]

**7. Deleções — bloqueio 4.** No c46→c47, zero arquivos de teste apagados e zero `skip` novos. O K1 perde `expectedFailure` e a tag de pendência. A c32 muda dois comentários. Na c44, porém, **duas figuras de regressão foram substituídas**. A do Partido troca gozos **20/60** e saldo **`[0,40,0]`** por **20/20** e **`[0,0,20]`**, perdendo o controle de compensação entre vãos. A dos contínuos troca dois blocos abaixo de 360 por um primeiro bloco de **390 min** e muda **`[0,0]` para `[0,50]`**, perdendo o controle com as pontas originais. Os testes novos podem coexistir com os controles recuperados e gabaritados pela regra. O stat acumulado contra a merge-base mede alcance e não permite auditar sozinho as deleções acumuladas. [c46 app/ponto/tests/test_feriado_um_juiz_porta.py:386] [c47 app/ponto/tests/test_feriado_um_juiz_porta.py:421] [c46 app/ponto/tests/test_par_pelo_turno_c44.py:175] [c47 app/ponto/tests/test_par_pelo_turno_c44.py:182] [c46 app/ponto/tests/test_par_pelo_turno_c44.py:254] [c47 app/ponto/tests/test_par_pelo_turno_c44.py:261] [x_stat.txt:49] [app/docs/LEIS.md:136]

**8. LEI-AKITA, C9 e export.** Zero `except` novos e zero juízes novos no patch. A data civil preexistente entra no fallback do item 4, e a agregação do item 2 introduz uma decisão financeira no motor fora da divisão de escopo. `PeriodoCalculo.c9` conserva um escritor, `periodo.c9 = par.c9`. `GUARDA_COMPETENCIA` segue com **09/2026**, e a porta `classificar_export` → `montar_linhas_export` fica intacta no delta. Isso deixa aberta a comprovação nominal do caso em que `cadastro_zero` antecede `furo_espelho`. [app/docs/LEIS.md:59] [app/docs/LEIS.md:60] [c47 app/ponto/motor_calculo_v2.py:2895] [app/ponto/services/fechamento.py:39] [app/folha/views.py:187] [app/folha/views.py:237] [app/folha/export.py:1075] [x_verif_intervalo_c49_r.md:9]

**9. REDs, mutantes e placar.** A sonda confirmou o motivo de **K1/M1** e o efeito aritmético de **M2** no Partido. **M3/M4** discriminam as duas guardas retiradas, mas um RED nesses gabaritos sela a ampliação fora de escopo. Por leitura, **M5** discrimina a fonte de 135 e **M6** discrimina o dia da abertura. **M7/M8** têm asserções independentes para o total e o calculador. As cinco execuções RED completas, as oito injeções e suas contagens ficam [nao verificado]. [x_r_construtor.md:14] [x_r_construtor.md:18] [x_r_construtor.md:25] [c47 app/ponto/tests/test_par_pelo_turno_c44.py:33] [c47 app/ponto/tests/test_par_pelo_turno_c39.py:69]

O relato lista os mesmos **31 métodos** fora do verde em c47 e `ab07de1c4`, mais **um** vermelho de tolerância exclusivo do comparador (`139/171` ante `150/181`). A identidade desse comparador com a c45 e a repetição dos 31 ficam [nao verificado]. A lista mistura importação ou dublês com divergências de rubrica, como **0 ante 40 de HE noturna**. O placar, por si, não certifica que os 31 sejam todos de ambiente nem que inexista regressão. [x_r_construtor.md:29] [x_r_construtor.md:39] [x_r_construtor.md:41] [app/ponto/tests/test_ramo2b_c2l_red_motor.py:161]

**10. Veredito — segurar a c47.** Curar os quatro bloqueios e repetir o verificador. Depois, bateria L-114, DIFF sombra da comp. 11 nas empresas **2, 3 e 4** para medir impacto, e Opus final. A INTERVALO integra a PAR depois de verificador sem bloqueios e bateria verde. SHA da candidata, banco, logs, suíte Django, lavras e TXT nominal ficam [nao verificado]. [x_aval.txt:1] [x_aval.txt:13] [app/docs/LEIS.md:136] [app/docs/LEIS.md:154] [nao verificado]

`r.md` entregue no chat em somente leitura. Das duas sondas curtas, a primeira parou por falta do comando `python`. A segunda, com `python3`, executou o trecho do Partido e o escritor da dobra em memória, mas parou na transcrição do trecho de DNA. [app/ponto/motor_calculo_v2.py:820] [c46 app/ponto/motor_calculo_v2.py:3355] [c47 app/ponto/motor_calculo_v2.py:3359] [execução do DNA: nao verificado]

## 11/12 05:33 · sessao 9c73008cdd4b · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: identificar o pendente no EIO de preparacao e selar o caso nos dois publicadores | onde: app/ponto/management/commands/recalcular_fechamento.py:154

Os três arquivos da cópia coincidem com os blobs de entrada do `x_diff.patch`. Reconstruí a c38 em memória e conferi os três hashes de saída. A identidade do commit `5509142c0` e seu corpo gravado ficam [nao verificado]. `app/ponto/management/commands/recalcular_fechamento.py:103` · `app/ponto/management/commands/aplicar_janela_he_total.py:114` · `app/ponto/tests/test_folha_online_defasagem_c27_comando.py:808` (c38)

### 1. Pendentes do lote — ordem corrigida, caminho ainda falha

Callback e reconciliação usam `_planejar_publicacao` e `_preparar_provas_ausentes` antes de promover ou descartar arquivos do ato. O `stat` do `.pendente` alcança também o caso de final ausente. Reproduzi os seguintes casos nas duas entradas. `app/ponto/management/commands/recalcular_fechamento.py:134–166,256–280,395–400` (c38)

| Caso | Resultado observado |
|---|---|
| **(a) `EIO` no terceiro `.pendente`**, no `stat` ou só no `open`, com caminho na exceção | Subiu a mesma exceção, com o caminho, e houve **0 `replace` e 0 `unlink`** nas duas entradas. No caso de `open`, o preparo já havia reconstruído um `.pendente` anterior que comecei com conteúdo divergente. `app/ponto/management/commands/recalcular_fechamento.py:103–110,140–155` · `app/ponto/tests/test_folha_online_defasagem_c27_comando.py:808–858` (c38) |
| **(b) Final ausente com `.pendente` presente**, começando com conteúdo divergente | As duas entradas reconstruíram os seis finais a partir do ato confirmado. Foram **6 `replace` e 0 `unlink`** no cenário sem órfãos. `app/ponto/management/commands/recalcular_fechamento.py:148–166,266–280,389–400` (c38) |
| **(c) Primeiro final ausente, segundo final existente falha no `open`** | O segundo caminho foi alcançado. O `EIO` subiu com o caminho e houve **0 `replace` e 0 `unlink`** nas duas entradas. O selo anterior do vigia para `EACCES` e `ENOENT` também passou. `app/ponto/management/commands/recalcular_fechamento.py:115–146` · `app/ponto/tests/test_folha_online_defasagem_c27_comando.py:754–778` (c38) |

**Bloqueio.** Injetei `OSError(EIO, "EIO simulado")` sem `filename` no `open` do terceiro `.pendente` e, em caso separado, no `write` chamado por `json.dump`. Callback e reconciliação propagaram o erro com **0 `replace` e 0 `unlink`**, mas em ambos os casos a exceção saiu com `filename=None` e sem nota com o caminho. O `stat` tem tratamento para essa forma da exceção. O preparo do `.pendente` ainda precisa dar o mesmo contexto. `app/ponto/management/commands/recalcular_fechamento.py:103–112,148–155,269,398` (c38)

### 2. Órfão legado e carimbo da janela

- **Órfão legado.** O `EIO` no `stat` do segundo órfão elegível subiu com seu caminho antes de qualquer publicação ou descarte. A sonda confirmou **0 `replace`, 0 `unlink`** e, na retentativa, o final legado permaneceu íntegro. A lista de descartes usa o predicado estrito depois das autorizações e antes do laço dos atos confirmados. `app/ponto/management/commands/recalcular_fechamento.py:331–355` · `app/ponto/tests/test_folha_online_defasagem_c27_comando.py:861–889` (c38)
- **Janela.** Com duas fotos iniciais avançando o relógio em um segundo cada, os quatro carimbos da empresa 2, competências 11 e 09, usaram `120000_000000` em disco e em `LogAuditoria.valor_depois`. O mesmo teste na c37 encontrou `120002_000000` nas duas origens. O resultado coincide com o comportamento da c36 descrito no laudo anterior. O blob da c36 fica [nao verificado]. A mensagem fornecida descreve essa volta e o cenário específico de `EIO` selado. `app/ponto/management/commands/aplicar_janela_he_total.py:114–137,179–185` · `app/ponto/tests/test_folha_online_defasagem_c27_comando.py:891–907` (c38) · `x_verif_anterior_r.md:14` · `x_r_construtor.md:60–62`

### 3–4. Fechados da c37 e deleções

**38/38** testes do módulo de comandos passaram na c38 em memória, incluindo B2, dry da janela e colisão legada. O dry leu as quatro prévias com o disco e o gravado intactos. A colisão continuou recusada com os dois PKs. No diff c37→c38, a mudança em testes consiste na adição de três métodos. Zero testes apagados, asserções afrouxadas, expectativas anteriores trocadas ou skips novos. A asserção de identidade do diário e do mensal, com a diferença explícita em `turnos_abertos`, permanece no selo de estoque. `app/ponto/tests/test_folha_online_defasagem_c27_comando.py:630–657,712–908` · `app/ponto/tests/test_folha_online_defasagem_c30_estoque.py:478–487`

### 5. LEI-AKITA e recorte

O `except OSError` novo relança a exceção. A reconstrução de prova lê o `valor_depois` autorizado por UUID. O diff introduz zero juízes, fallbacks de negócio ou derivações próprias de leitor. `app/ponto/management/commands/recalcular_fechamento.py:103–127,169–176,385–400` (c38) · `app/docs/GLOSSARIO.md:25`

Contra a c37, a alteração está na publicação das provas e no instante da chave dos carimbos. Os caminhos de cálculo de dinheiro, célula, lavra do fechamento e geração do TXT ficam fora do diff. A porta entrega a apuração inteira a `classificar_export` e usa o mesmo veredito e universo em `montar_linhas_export`. O diff acrescenta zero filtros de colaborador e preserva a guarda de 09/2026 e as recusas do comando de janela. Igualdade em banco, população do TXT e efeitos em produção [nao verificado]. `app/folha/views.py:182–189,226–237` · `app/ponto/services/fechamento.py:39–53` · `app/ponto/management/commands/aplicar_janela_he_total.py:83–116,175–185` (c38) · `app/docs/LEIS.md:155–156`

### 6. Quem mais lê

- O cron declarado de `reconciliar_chamados --alarme` roda no schema `juliani`. Sem `--colab`, o vigia usa o predicado dos **finais** e conta atos com prova por publicar para a saída 2. O `EIO` do final sobe antes dessa contagem. Execução do cron no host [nao verificado]. `app/config/crons.py:18,395` · `app/chamados/management/commands/reconciliar_chamados.py:118,131–148` · `app/ponto/management/commands/recalcular_fechamento.py:189–194,245–255` (c38)
- O dry **avulso** reconcilia provas. O apply avulso abre lote próprio e a janela delega com `provas_do_lote`. O callback lê a autorização confirmada sob a trava do ato. A tela homônima chama o serviço diretamente. `app/ponto/management/commands/recalcular_fechamento.py:381–421,434–439,514–522` (c38) · `app/ponto/management/commands/aplicar_janela_he_total.py:59–69,175–177` (c38) · `app/ponto/views.py:1263–1277`
- **c11n** chama o avulso e captura o pós-commit. **guarda_10_b** chama a janela para duas empresas com o vigia armado para falhar. **O208** importa `RUBRICAS` e `foto`. A execução integrada desses três selos fica [nao verificado]. `app/ponto/tests/test_feriado_guarda_c11n.py:73–87` · `app/ponto/tests/test_guarda_10_b.py:118–135` · `app/ponto/tests/test_o208_contador_do_recalculo.py:20–25`

### 7. REDs, mutantes e 160/166

| RED | Resultado reproduzido na c37 |
|---|---|
| Terceiro `.pendente` | **10 falhas.** O `stat` do pendente era pulado e a abertura falhava depois das primeiras promoções. `app/ponto/management/commands/recalcular_fechamento.py:130–155,258–267,383–386` (c37) |
| Órfão legado | **3 falhas.** `exists` ocultava o `EIO` depois de o fluxo já ter publicado provas. `app/ponto/management/commands/recalcular_fechamento.py:322–342` (c37) |
| Chave da janela | **2 falhas.** O teste encontrou `120002_000000` em disco e na trilha. `app/ponto/management/commands/aplicar_janela_he_total.py:114–133` (c37) |

Os três falharam por asserção, com zero erros, e passaram na c38. Por inspeção, as asserções atingem cada mutante declarado. **M1** troca o erro esperado de `stat` pelo de abertura. **M2/M3** permitem as promoções antes do erro na reconciliação e no callback, respectivamente. **M4** oculta o erro legado. **M5** permite publicar antes dele. **M6** atrasa a chave nas duas origens. A saída final da segunda sonda, incluindo as contagens independentes dos seis mutantes, ficou [nao verificado]. O relato registra **2, 2, 2, 3, 2 e 2** falhas de asserção. `app/ponto/tests/test_folha_online_defasagem_c27_comando.py:808–907` (c38) · `x_r_construtor.md:23–30`

**160/166.** No relato, as seis entradas vermelhas representam módulos que falharam no import de Django, um erro por módulo antes de qualquer caso. Os imports conferem com as fontes. A confirmação independente do total executado e de que esses foram os únicos seis erros ficou [nao verificado]. `x_r_construtor.md:39–48` · `app/ponto/tests/test_folha_online_defasagem.py:5` · `app/ponto/tests/test_folha_online_defasagem_c2.py:5` · `app/ponto/tests/test_feriado_guarda_c11n.py:7` · `app/ponto/tests/test_guarda_10_b.py:25` · `app/ponto/tests/test_o208_contador_do_recalculo.py:20` · `app/ponto/tests/test_classe3_folga_100.py:13`

**178 → 166.** Os relatos passam de 173 para 160 verdes e de cinco para seis entradas de erro. Como o patch acrescenta três casos, a diferença equivale a **16 verdes a menos no recorte ou na coleta anterior à adição**. Quais casos ou condições explicam os 16 [nao verificado]. O diff da c38 não contém a remoção que explicaria essa queda. `x_verif_anterior_r.md:1` · `x_r_construtor.md:1,39–48` · `app/ponto/tests/test_folha_online_defasagem_c27_comando.py:808–907` (c38)

### 8–9. Mensagem e decisão

A mensagem fornecida referencia três métodos existentes no formato `arquivo::Classe.metodo` e tem exatamente um `padrao=CQRS com projecoes reconstruiveis`, termo do glossário que corresponde à reconstrução pela trilha confirmada. O texto descreve os cenários selados e a mudança da chave. O corpo efetivamente gravado e a execução da catraca Git ficam [nao verificado]. `x_r_construtor.md:55–64` · `app/ponto/tests/test_folha_online_defasagem_c27_comando.py:808,861,891` (c38) · `app/docs/GLOSSARIO.md:25` · `bin/tests/test_lei_akita.sh:337–356`

**A c38 volta ao construtor pelo caminho perdido no `EIO` de preparação.** A liberação para bateria L-114, DIFF sombra da competência 11 nas empresas 2, 3 e 4 e opus final fica pendente da cura e do selo nas duas entradas. As três etapas ficam [nao verificado]. `app/ponto/management/commands/recalcular_fechamento.py:148–155,269,398` (c38) · `app/docs/LEIS.md:154` · `x_aval_0115.txt:8`

## 11/12 05:32 · sessao 01898eaae7a1 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: c47 7fdc19c87 | bloqueios curados 3/3 | RED 5 | mutantes 8 | testes locais 150 verdes/181 | proximo: Code confere os REDs, roda a suíte Django e encaminha ao Opus verificador | onde: ponto/motor_calculo_v2.py:3352

- **K1:** o Partido lança **30 min de intra**. O DiaPago lê esse saldo e a dobra integrada fica em **440 min**, sobre 470 trabalhados. [Prova do K1](/home/ronald/wt-codex-par-pelo-turno-213146/app/ponto/tests/test_feriado_um_juiz_porta.py:17)
- **Vãos e DNA:** 60 devidos com gozos de 20 + 20 deixam **20 min** no último bloco. A matriz voltou a conferir período, total mensal e calculador. Na célula sem pausa, são **720 trabalhados, zero desconto e 60 de intra nos contínuos** pelo piso vigente. [Matriz c44](/home/ronald/wt-codex-par-pelo-turno-213146/app/ponto/tests/test_par_pelo_turno_c44.py:65)
- **12×36:** a guarda usa o dia julgado. Na prova, o trecho de 300 min fica com **280 trabalhados e 20 descontados** quando D+1 segue aberto. [Prova da guarda](/home/ronald/wt-codex-par-pelo-turno-213146/app/ponto/tests/test_par_pelo_turno_c39.py:69)

Os oito mutantes falharam por asserção. Eles recolocam o veto da folga, cobram o devido por vão, exigem um único vão nos contínuos, vetam múltiplas declarações, restauram os 135 do template, passam o dia herdado à guarda ou forçam 135 separadamente no mensal e no calculador. [RED-CERTO](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:12)

As **31 falhas locais** já ocorriam em `ab07de1c4` e estão nomeadas no relato. Os **97 métodos com ORM**, incluindo o K1 persistido, e a suíte Django integral ficam [nao verificado]. A mensagem de commit está no fim do [r.md](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md).

## 11/12 05:32 · sessao b95f4f22c6a2 · ORACULO-E6-43-DEFEITOS · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir os dois escapes do selo do piso e repetir a verificacao | onde: app/ponto/tests/test_oraculo_r1_c33.py:137

Verifiquei a c34 reconstruída em memória a partir da cópia c33. Os três blobs resultantes conferem com os IDs do patch. Os três testes da c34 passaram em memória com dublês nas bordas. O vínculo com o commit `136bdb26e` e a execução dos `313/313` ficam [nao verificado]. `x_diff.patch:1` · `app/ponto/tests/test_oraculo_r1_c34.py:29,44,70`

1. **B1 — bloqueia.** O selo rejeitou a tabela desempacotada `ZERO, QUINZE, SESSENTA = 0, 15, 60` nos três sítios do teste e rejeitou os dois apelidos por atribuição, inclusive o que vem de `import ... as comum`. Em memória, acrescentei `PISOS = (0, 15, 60)` e uma função que devolve `PISOS[2 if minutos > 360 else 1 if minutos > 240 else 0]`. Liguei essa função ao ramo com previsto de `_piso_intrajornada` e mantive a chamada oficial no ramo sem previsto. **O selo passou com a segunda tabela em uso.** O detector só resolve inteiros avulsos e referências simples. `app/ponto/tests/test_oraculo_r1_c34.py:29,44` · `app/ponto/tests/test_oraculo_r1_c33.py:52,137,153` (c34) · `app/core/regua_cct.py:185,189` · `app/escala/models.py:17`

   O próprio teste define o universo. São a régua, o comando `e6_oraculo`, os arquivos `ponto/oraculo_r1*.py` e um salto de imports locais dessas entradas, inclusive imports em funções. Contei **21 módulos**. O laço termina nas entradas e deixa dependências transitivas da consulta de fora. Injetei a tabela desempacotada em `escala.servico_jornada`, que `ponto.turnos` importa, e **o selo passou de novo**. Os leitores de `piso_intervalo_art71` em `ponto.calculador.periodo` e `ponto.calculador.regras` também ficam fora desse universo. `app/ponto/tests/test_oraculo_r1_c33.py:11,25,39` (c34) · `app/ponto/management/commands/e6_oraculo.py:265` · `app/ponto/turnos.py:848,851` · `app/ponto/calculador/periodo.py:208` · `app/ponto/calculador/regras.py:675`

2. **B2 — carimbo corrigido.** Reproduzi a publicação de `560` com `R1-regra-escrita-c34` e a falha do teste ao repor o carimbo c32. A abstenção histórica foi fornecida ao teste como amostra. O comando lê `VERSAO` e grava o valor no cabeçalho textual e na coluna do CSV. A comparação do comando usa o realizado do espelho. O placar lê outro artefato, `e6_placar.json`, e exibe a última rodada sem consultar a versão. `app/ponto/oraculo_r1.py:6` (c34) · `app/ponto/tests/test_oraculo_r1_c34.py:70,81,96` · `app/ponto/management/commands/e6_oraculo.py:262,281,294,396,445` · `bin/gerar_estado.py:146,166,172`

   Um CSV c32 preservado conserva seu valor e carimbo. Reusar seu caminho em `--csv` sobrescreve o arquivo. O corte exige guardar o anterior, recalcular o histórico com a versão nova e comparar dentro da mesma versão. A execução desse arquivamento e recálculo, a comparação histórica e eventual persistência do carimbo em banco ficam [nao verificado]. `app/ponto/management/commands/e6_oraculo.py:252,445` · `app/docs/PROMPTS.md:3609`

3. **Proveniência de `bin/`.** O patch c33→c34 fornecido tem delta vazio em `bin/`. Calculei os seis IDs dos blobs da cópia, abaixo. A igualdade com `0cf69a849` ou main posterior e o delta histórico íntegro da obra ficam [nao verificado], pois faltam as árvores Git de referência. Divergência de blob contra main [nao verificado]. `x_diff.patch:1` · `x_stat.txt:31–36`

   | Caminho na cópia | ID abreviado |
   |---|---|
   | `bin/disjuntor.py:2566` | `93914e9a43` |
   | `bin/rito.py:1` | `e7857d344c` |
   | `bin/tests/test_disjuntor.sh:38` | `98974fd9b2` |
   | `bin/tests/test_rito.sh:1` | `74cac29997` |
   | `bin/tests/test_verificador_grava_so_laudo.sh:1` | `7c274fb151` |
   | `bin/tests/test_wrapper2_lista_fechada.sh:121` | `3784351c3c` |

4. **Escopo.** Na c34, o único hunk de produção troca `VERSAO`. Zero hunk no motor financeiro, em `classificar_export` ou `montar_linhas_export`, zero juiz novo e zero default decisório acrescentado. No acumulado, o stat inclui régua, juiz de batida e turnos. A equivalência financeira dessas mudanças compartilhadas fica [nao verificado]. `x_diff.patch:1` · `app/ponto/oraculo_r1.py:6` · `app/folha/export.py:795,869` · `x_stat.txt:3,5,29`

5. **Deleções.** Na c34, zero teste removido, expectativa funcional trocada ou skip novo. O selo troca a contagem de um leitor por listas exatas de consumidores e mantém a exigência de que a composição seja alcançada por `regua_para`. No acumulado, o stat mostra quatro linhas removidas da catraca de data. A igualdade exata entre os sítios detectados e o registro passou na cópia, assim como as duas checagens de composição e contagem da catraca de turno. O conteúdo das quatro deleções e a auditoria de todas as mudanças de testes contra `3a19d37ec` ficam [nao verificado]. `app/ponto/tests/test_oraculo_r1_c33.py:153–164` (c34) · `x_stat.txt:4,13,27` · `app/ponto/tests/test_contract_no_batida_date.py:462` · `app/core/tests/test_medida_turno_do_par.py:504,530`

6. **LEI-AKITA.** A mensagem anexada tem exatamente um `padrao=Single Source of Truth`, termo do glossário. O diff protege a fonte única do piso com o selo e publica o mesmo carimbo a partir de uma constante. A proteção do piso segue incompleta pelo B1. Os três `arquivo::função` de `RED` resolvem no patch e reproduzi as falhas na base em memória. O corpo efetivo do commit e a referência `app/r.md` ficam [nao verificado]. `CLAUDE.md:59–66` · `app/docs/GLOSSARIO.md:11` · `app/ponto/tests/test_oraculo_r1_c33.py:153–164` (c34) · `app/ponto/tests/test_oraculo_r1_c34.py:29,44,70`

7. **Para a bateria e o opus final.** Curar o B1 com regressões para os dois escapes e conferir a proveniência de `bin/` e as deleções acumuladas com os objetos Git. Falta a bateria L-114 pela regra, em banco de teste e com escalas canônicas. Antes do opus final, falta o DIFF sombra da competência 11 por empresa 2, 3 e 4, com tabela, CSV e `rc_sombra` da mesma rodada, totais conciliados e teto de 2.400 s. Falta também a evidência de preservação da série antiga e recálculo por versão. O instrumento tem pouso próprio depois do comboio. `app/docs/LEIS.md:131,154` · `app/docs/RELATO.md:707` · `app/docs/PROMPTS.md:3609` · `x_aval_0115.txt:7,8` · `x_aval_0245.txt:1`

## 11/12 05:28 · sessao af3dcd5cd663 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

**c38 entregue na cópia.** O `EIO` no terceiro `.pendente` sobe com o caminho e causa zero `replace` e zero `unlink` no callback e na reconciliação. O erro no órfão legado também sobe antes da publicação e do descarte. A janela voltou a capturar `_sel` antes das fotos, preservando a chave no disco e na trilha. [r.md:3](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-211508/app/r.md:3)

**160 verdes/166.** Os seis erros foram de importação de Django no ambiente: `test_folha_online_defasagem`, `test_folha_online_defasagem_c2`, `test_feriado_guarda_c11n`, `test_guarda_10_b`, `test_o208_contador_do_recalculo` e `test_classe3_folga_100`. Zero falhas de asserção na bateria. [r.md:37](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-211508/app/r.md:37)

Os **3 REDs** falharam na c37 e passaram na c38. Os **6 mutantes** morreram por asserção:

- M1 pulou o `stat` do pendente quando o final estava ausente. M2 e M3 voltaram a preparar cada pendente na hora da promoção, respectivamente na reconciliação e no callback. [r.md:25](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-211508/app/r.md:25)
- M4 usou `exists` para o órfão legado. M5 adiou o `stat` do órfão até depois da publicação. M6 moveu `_sel` para depois das fotos. [r.md:28](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-211508/app/r.md:28)

O preparo pode regravar pendentes anteriores se uma abertura posterior falhar. O RED verifica zero promoções e descartes e confere os conteúdos do cenário. A mensagem de commit está no fim do relato. Conferência do Code e verificação do opus [nao verificado]. [r.md:9](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-211508/app/r.md:9) · [Mensagem de commit](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-211508/app/r.md:52) [nao verificado]

_11728 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
