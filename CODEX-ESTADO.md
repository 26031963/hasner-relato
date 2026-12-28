# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 19:47** · publicado em **28/12/2026 19:46** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 19:47 · sessao 660885fc7d62 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: teste que não diz o dia 3 | regressão de produto 1 | linhas de teste 100, de produto 24 | onde: app/ponto/motor_calculo_v2.py:3011

**1. Quedas por causa**

- **E3 — 2 testes.** Sem colaborador ou célula, memo por `date`. Chamam `_intra_minima` diretamente com `datetime`. O novo leitor perde a chave do memo. Cobram 15/60/0 e 60/160/15 minutos. Cura: passar `date` em seis chamadas. **6 linhas.** `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:85,88,90,131,136,142`
- **Entrada antes do marco — 1 teste.** Memo de previsto e pausa, sem colaborador ou célula, `calcular_periodo` avulso sem dia. Cobra `(391,360,60,60)`. Cura: acrescentar `dia_jornada=DIA`. **1 linha.** `app/ponto/tests/test_entrada_antes_do_marco.py:24-33,173-177`
- **Esmeril A6 — 2 testes.** Colaborador, vínculo, células e juiz reais. O mensal entrega o dia explicitamente. A cauda pertence ao dia de 360 minutos previstos, embora o teste contasse com os 120 do dia civil. Cobra 60 minutos de HE por par, em três ou quatro pares. `app/ponto/tests/test_esmeril_espelho.py:83-116,129-134,185-204`
  - Cura: conservar o primeiro par 17:30–00:30, mudar as caudas para 02:00–09:00 e o DNA seguinte para 02:00–08:00. Ambos os pares terão 420−360=60 minutos. Preserva a investigação A6. **6 linhas**, incluindo dois comentários. `app/ponto/tests/test_esmeril_espelho.py:185-192,198-201` Resultado [nao verificado].
- **Herança — 1 teste, 2 subcasos.** Sem colaborador ou célula, dublê de `_jornada_do_dia` distinguia os pares pelo `datetime`. O mensal agora transmite explicitamente o mesmo dia herdado aos dois. Cura: primeiro par 22:00–00:00 e dublê com `return_value=120`. Preserva HE=120 e reflexo=2. **2 linhas.** `app/ponto/tests/test_ramo2_heranca_vao.py:494,498-500` Resultado [nao verificado].
- **Intervalo pré-assinalado — 37 testes, 43 subcasos.** Colaborador, vínculo, célula e ata reais. O mensal fornece `dia_jornada`. O observador distinguia provisório e consolidado pela diferença entre `datetime` e `date`. Agora captura ambos: 2 limites quando cobrava 1. As rubricas financeiras são verificadas antes dessa asserção. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:75-127,151-159`
  - Cura comum em `apurar_intervalo`: suspender o observador de `_limite_com_suprimido` durante `calcular_periodo` exclusivamente no Comercial, conservando a observação mensal e a do 12x36. Preserva os limites, os valores de HE e inclusive o caso de previsto zero que exige nenhuma captura. **9 linhas.** `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:111-124,609-615`
- **Escopo estrutural — 1 teste.** Confere o hash do corpo de `MotorTurnoPartido`, alterado legitimamente por J11. Atualizar somente o SHA dessa classe para `3c38a80def9579e6a18696ec7ad2a29eaee33ec749c9cc7b79bf3608ca3ee512`. **1 linha.** `app/ponto/tests/test_ramo2b_c2u_escopo.py:75`

**2. Todos os chamadores de produção**

| Função | Chamador em `app/ponto/motor_calculo_v2.py` | Origem do dia |
|---|---|---|
| `calcular_periodo` | :2915-2916 | Dia mensal resolvido, com herança ainda vigente. |
| | :3011 | Dia aberto, omitindo `_d_a` já conhecido. |
| | :4029-4030,4042 | Propagação do argumento recebido. |
| `_intra_minima` | :3255,3726 | `dia_jornada` ou mapa do juiz pela entrada crua. |
| | :3466 | Dia agrupado no partido. |
| `_jornada_do_dia` | :1552 | Datas previstas de falta e abono. |
| | :3326,3593,3866 | Dia do par ou do agrupamento mensal. |
| `_limite_com_suprimido` | :3331,3765-3766 | Dia do par. |
| | :3609,3869,3897 | Dia do agrupamento mensal. |

**REGRESSÃO de produto identificada no dia aberto.** O juiz já forneceu `_d_a`, mas o chamador o omite. Se a volta posicional for tipo S, pode faltar a chave no mapa, que indexa somente entradas E. O previsto então responde `None`. `app/ponto/motor_calculo_v2.py:997-1008,2976-3011,1484-1485`

Cura: `self.calcular_periodo(_e_a, _s_a, _itv_a, dia_jornada=_d_a)`. **1 linha**, totalizando 24 das 35 autorizadas. A incidência dessa perda de autoridade na frota e seu efeito monetário estão [nao verificado]. `app/ponto/motor_calculo_v2.py:3011-3016`

**3. Lista fechada dos arquivos de teste a tocar** [nao verificado]

| Arquivo | Linhas adicionadas propostas |
|---|---:|
| `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:85` | 6 |
| `app/ponto/tests/test_entrada_antes_do_marco.py:173` | 1 |
| `app/ponto/tests/test_esmeril_espelho.py:185` | 6 |
| `app/ponto/tests/test_ramo2_heranca_vao.py:494` | 2 |
| `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:111` | 9 |
| `app/ponto/tests/test_ramo2b_c2u_escopo.py:75` | 1 |
| **Subtotal das curas** | **25** |
| `app/ponto/tests/test_previsto_pelo_dia_da_jornada.py:1` | 73 |

**4. Como caber no teto sem perder os nove casos**

No arquivo novo, reduzir 98 para 73 linhas:

- Retirar 13 linhas em branco e o docstring, preservando a referência à lei junto à classe. −14. `app/ponto/tests/test_previsto_pelo_dia_da_jornada.py:1-98`
- Reunir os casos 01 e 07 numa matriz de três variantes, conservando mapa do juiz e dia explícito. −4. `app/ponto/tests/test_previsto_pelo_dia_da_jornada.py:28-34,80-83`
- Reunir 04 e 09 numa matriz, mantendo o vizinho zero e os dois pares no mesmo motor. −2. `app/ponto/tests/test_previsto_pelo_dia_da_jornada.py:52-54,94-98`
- Agrupar asserções em tuplas nos casos 02, 03, 05, 06 e 08, preservando valores e ordem de avaliação. −5. `app/ponto/tests/test_previsto_pelo_dia_da_jornada.py:36-50,67-78,85-92`

**Conta final proposta:** 73 + 25 + 2 já gastas em `app/core/tests/test_medida_turno_do_par.py:140-141` = **100 linhas de teste**. Execução das curas [nao verificado].

Ressalva da leitura: uma janela excedeu o limite da DIETA durante a exploração de `app/ponto/motor_calculo_v2.py:2790-2942`. Nenhum arquivo foi gravado.

## 28/12 19:46 · sessao 15a492a09ac7 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: regressões 6 causas (13 testes) | testes velhos 2 | sem lei 0 | onde: app/ponto/turnos.py:1180,1297-1455

O x_1 fornecido contém 16 quedas, correspondentes a 15 métodos de teste, contando os dois subtestes do Partido como um método. A 17ª queda mencionada está [nao verificado]. [nao verificado]

As referências a `turnos.py` correspondem ao commit `1afa0508e`. Os testes citados ficam em `app/ponto/tests/`.

## 1. REGRESSÕES

**Causa 1 — PARTIDO. Mesma causa 2 do x_5. Quatro testes.** [nao verificado]

- `test_MORDE_vao_de_7h_absorvido_pelos_marcos_e_o_mesmo_turno`: Partido 6x1, marcos 19h/23h/06h/10h. E19 S23 E06 S10:30. Cobra **30 min HE50**, pois 240+270−480=30. `test_motor_partido_dia_do_turno.py:57,105-108`.
- `test_MORDE_marcos_do_dia_vem_do_dna_alimentado`: mesma classe, DNA 16h/20h/03h/07h. E16 S20 E03 S07:30. Cobra **30 min HE50**, pela mesma conta. `test_motor_partido_dia_do_turno.py:110-116`.
- `test_gap_30min_indeniza_30min_suprimido`: Partido sem marcos horários, E08 S12:30 E13 S17:30. Cobra **30 min indenizados**, dos 60 devidos. `test_turno_partido_zona4.py:19-38`; `test_motor_turno_partido.py:22-32`.
- `test_partido_com_intervalo_entre_dois_periodos`: Partido 6x1, marcos 19h/00h/03h/07h. E19 S00:20 E03 S07 ou S07:30. Cobra **20 min indenizados**, pois 180−160=20. São 560 trabalhados na base e, respectivamente, zero e 30 fora da janela. `test_ramo2b_c2h_saida.py:32-51,147-166`.

**Lei e veredito:** REGRESSÃO — PARTIDO. L-031, L-085 e RAMO2-PARTIDO, `app/docs/LEIS.md:80,119`; `app/docs/PROMPTS.md:2852,3087`.

**Cura única:** cumprir a restauração já decidida no enunciado, corrigindo a alimentação em `turnos.py:1198-1199,1489-1492,1512-1514,1942-1951`, com os limites Base no juiz e os dois blocos no motor. A confirmação das quatro curas permanece [nao verificado].

**Causa 2 — Fechamento prematuro. Mesma causa 1 do x_5 e D do x_6. Três testes.** [nao verificado]

- `test_meio_do_turno_pos_intervalo2_nao_dispara`: 12x36, marcos 07h/11h/12h/15h/15:30/19h. E07 S11 E12 S15 E15:30, agora 16h. Cobra **um turno aberto, zero alertas e zero chamados**; às 18:46 cabe alerta prévio. `test_alertas_nucleo.py:133-180`; `app/escala/models.py:229`.
- `test_fecha_na_saida_que_casa_a_borda` e `test_um_unico_turno_no_envelope`: pareador Base, bordas 19h–07h, sem marco de pausa. E19 S01 E01:02 S02:01 S07:01. Cobram **um turno do dia 20, fechado às 07:01**. `test_pareador_envelope_saida.py:27-54`.

**Lei e veredito:** REGRESSÃO. A pausa comprovada conserva a jornada e a última saída a fecha. L-032, L-085 e L-115, `app/docs/LEIS.md:82,119,158`. A pausa curta conserva a geometria, `turnos.py:451-455`.

**Cura única:** em `turnos.py:1321-1323`, julgar a segunda pausa comprovada, inclusive sem saída final, e procurar a saída posterior comprovada antes de reservar `fim_continuo`.

**Causa 3 — Continuidade atropela bordas declaradas pela ata. Mesma causa C do x_6. Três testes.** [nao verificado]

- `test_bordas_da_ata_posicional_preservam_dois_turnos_sem_marcos`: S22 do dia 24, S06 E08 S16 do dia 25, sem escala horária, duas atas posicionais E/S. Cobra **480 min no dia 24 e 480 no dia 25**, com dois turnos. `test_premarcacao_sem_marcos.py:414-440`.
- `test_ata_da_geradora_fora_da_vigencia_nao_veta_pausa`: E22 S01 E02 S06, sem marcos. Com geradora inválida, **420 min no dia 24**. Depois de tornar a geradora vigente, a ata do dia 25 declara E02/S06 e o resultado obrigatório é **180 e 240 min**, respectivamente. `test_premarcacao_sem_marcos.py:458-479`.
- `test_RED_motor_nao_reaplica_a_ata_fora_da_vigencia_da_geradora`: mesmo desenho, Motor12x36. Cobra 420 min enquanto a ata é inválida e, quando passa a valer, **dois pares de 180 e 240 min, zero intervalos**. `test_premarcacao_sem_marcos.py:481-486,554-584`.

**Lei e veredito:** REGRESSÃO. A ata válida determina o papel das pontas, a jornada pertence ao início e a vigência tem autoridade. L-085, L-087 e L-132, `app/docs/LEIS.md:119,121,155`; x_2(1).

**Cura única:** em `turnos.py:1297-1320`, reservar as bordas externas das atas válidas antes de reconhecer a pausa, impedindo que o reconhecimento por duração consuma uma entrada ou saída já declarada de outra jornada.

**Causa 4 — Par posterior à saída comprovada é engolido. Mesma causa 6 do x_5 e A do x_6. Um teste.** [nao verificado]

- `test_RED_par_inteiro_depois_do_marco_conta_inteiro`: Comercial 6x1, 20h–23:30, sem pausa. E20 S23 E23:40 S00:20. Cobra dois pares, sendo o posterior de **40 min trabalhados, 40 noturnos, zero fora da janela e zero dobra**, pertencente ao dia 10. `test_noturno_v4_janela_dia_do_turno.py:320-350,380-383,405-418`.

**Lei e veredito:** REGRESSÃO. L-085 e L-097 emendada, `app/docs/LEIS.md:117,119`. Todo o par após o marco conta como trabalhado.

**Cura:** em `turnos.py:1308-1315`, preservar a saída comprovada das 23h e o par posterior ao marco, antes de testar continuidade por S/E.

**Causa 5 — A tentativa em memória desaparece na prova. Nova causa. Um teste.** [nao verificado]

- `test_janela_de_colisao_le_marcos_do_turno_da_tentativa`: sem histórico, tentativa S06:50 do dia 21, único turno previsto 19h–07h do dia 20. Cobra **300 s e zero conflitos**. A tentativa E14h continua com 60 s. `test_dia_batida_c1.py:20-39`; `dia_batida_c1_apoio.py:150-156`.

**Lei e veredito:** REGRESSÃO da prova. O turno que reclama a tentativa determina seu dia, `app/docs/CORTES.md:902`. A janela existente é 300 s com marcos, `app/ponto/registro_batida.py:54-62`; L-030, `app/docs/LEIS.md:78`.

**Cura:** `turnos.py:1180` passou a chamar novamente `batidas_apuraveis`, e o dublê de `test_dia_batida_c1.py:35` devolve sempre uma lista vazia. Preservar o julgamento do lote em memória corrigindo o dublê para executar o filtro real nesse caminho. A falha equivalente em produto está [nao verificado]. [nao verificado]

**Causa 6 — O limite do fechamento passa a decidir o pertencimento da volta. Nova causa. Um teste.** [nao verificado]

- `test_entrada_unica_carimba_ate_26h_inclusive`: pareador Base sem marcos. E06 do dia 24, S07:30 E08 S16 do dia 25. Cobra **volta pertencente ao dia 24, pausa de 30 min carimbada**. Às 08:01 a volta pertence ao dia 25. `test_premarcacao_sem_marcos.py:29-37,374-380,396-400`.

**Lei e veredito:** REGRESSÃO. O pertencimento das pontas é decidido antes do fechamento, x_2(1); L-085, `app/docs/LEIS.md:119`. O limite de 26h continua vigente, `app/docs/CORTES.md:922,3074`.

**Cura:** em `turnos.py:1313`, aplicar as 26h ao pertencimento da volta e conservar o limite do fechamento em `:1439`. A S16, situada 34h após a entrada inicial, permanece sem fechamento daquele turno.

## 2. TESTES VELHOS [nao verificado]

- `test_RED_saida_das_21h_nao_pode_ficar_vinculada_a_entrada_das_06h`: E06 E19, tentativa S21, sem escala ou marcos; justificativa vinculada à primeira E. Cobra que a saída feche a segunda entrada. **Correto: zero pares fechados, duas entradas abertas e saída disputada.** L-088 e x_2(1), que manda deixar a saída disputada em aberto para o DP. `test_justificativa_sem_pk_c15.py:21-32,138-144`; `app/docs/LEIS.md:122`. Mesma figura de dupla entrada do x_6.
- `test_A_col129_par_regular_e_declarado`: marcos 21:30–05:42, E17:30 do dia 25 e S06:30 do dia 26. Cobra dois turnos separados por exceder o teto de 732 min. **Correto: um turno fechado, 780 min de extensão, dia 25, um aviso C9 de 48 min excedentes.** TETO-VIRA-AVISO determina que previsto+4h deixa de cortar o par e vira aviso. `test_col129_par_separado_pelo_teto.py:52-71`; `app/docs/CORTES.md:922`. Mesma causa do teste de teto do x_6.

## 3. Quatro listas para a última volta

### A. Causas distintas de regressão, por quantidade de testes [nao verificado]

Estimativas de linhas de produto [nao verificado].

| Testes | Causa | Cura | Linhas | [nao verificado]
|---:|---|---|---:|
| 4 | PARTIDO | Restaurar alimentação Base do juiz (`turnos.py:1942-1951`). | 3–5 |
| 3 | Fechamento prematuro | Julgar todas as pausas e a saída comprovada (`:1321-1323`). | 4–6 |
| 3 | Desrespeito à ata | Reservar bordas antes da continuidade (`:1297-1320`). | 4–6 |
| 1 | Par posterior engolido | Proteger a saída e o par posterior (`:1308-1315`). | 3–4 |
| 1 | Tentativa descartada | Corrigir o dublê que intercepta `:1180`. | 0 |
| 1 | Volta às 26h | Distinguir pertencimento e fechamento (`:1313,1439`). | 1–2 |

**Espaço no teto:** o diff efetivo contém 120 adições e 133 remoções em `app/ponto/turnos.py`. Podem sair as linhas sem efeito `:1296,1493,1531`. Com carimbo antecipado, `:1317` torna-se redundante. O consumo antecipado de `:1273-1274,1319-1320` pode ser substituído pelo consumo ordinário do laço. A região `:1297-1330` deve comportar as curas reunidas mediante substituição. A equivalência integral e o saldo final de 120 linhas estão [nao verificado].

### B. Testes velhos a mudar [nao verificado]

- C15: **zero fechamento, saída disputada**, L-088, `app/docs/LEIS.md:122`.
- Col129: **1 turno, 780 min, 1 C9**, TETO-VIRA-AVISO, `app/docs/CORTES.md:922`.

### C. Ordem única de decisão — x_5, x_6 e x_1

1. Carimbar o papel de todas as marcas antes do consumo, inclusive as duas pontas da pausa declarada (x_6 C/B, `turnos.py:1270-1295`).
2. Resolver vínculo vigente e reservar as bordas externas comprovadas de cada jornada (x_6 A/C, L-132, `app/docs/LEIS.md:155`).
3. Reservar os pares de pausa declarados e os confirmados pelos respectivos marcos, incluindo autoridade mista (x_6 B/C, `turnos.py:1300-1315`).
4. Reconhecer pausa S/E por continuidade, respeitando bordas já reservadas e o separador da classe (x_5 causas 4/6, x_6 A, `app/docs/CORTES.md:3074`).
5. Reconhecer pausa invertida somente com confirmação pelos marcos ou pela ata (x_6 B/C, L-087, `app/docs/LEIS.md:121`, x_2(1)).
6. Julgar a segunda pausa antes de fixar a saída, mesmo que ainda falte a saída final (x_5 causa 1, x_6 D, `turnos.py:1321-1323`).
7. Preservar par comprovado, carimbando disputa somente nas pontas realmente ambíguas (x_5 causa 3, L-088, `app/docs/LEIS.md:122`).
8. Aplicar as 26h ao pertencimento das pontas; o fechamento também respeita esse limite (x_1 causa 6, `app/docs/CORTES.md:922`).
9. Depois de pausa fechada, julgar a saída posicional e transmitir seu carimbo (x_5 causa 5, L-115, `app/docs/LEIS.md:158`).
10. Fechar a jornada no dia inicial, emitir C9 quando exceder previsto+4h e conservar separadamente os pares de outra jornada (x_5 causa 6, x_6 A, `app/docs/LEIS.md:119`; `app/docs/CORTES.md:922`).

**Fora dessa ordem:** alimentação do Partido, dublê da tentativa, transmissão do carimbo posicional ao leitor final e herança de seis horas do motor. `turnos.py:1180,727,1512-1514,1942-1951`; x_2(3).

### D. Compatibilidade das curas

- A reserva de bordas da ata deve preservar a pausa comprovada por autoridade mista e a continuidade demonstrada pelos marcos. L-087, `app/docs/LEIS.md:121`; `app/docs/CORTES.md:3074`.
- A volta às 26h pode conservar seu dia sem autorizar fechamento às 34h. `app/docs/CORTES.md:922`; x_2(1).
- O caso de origem permanece **23:36–09:21 = 585 − 60 = 525 min no dia 20**, pausa paga zero. A saída das 06:05 é interna e o retorno das 07:05 completa a pausa. `app/docs/CORTES.md:3072`; L-085, `app/docs/LEIS.md:119`; x_2.
- A prova exigida pelo item (6), incluindo zero piora, jornadas acima de 18h, novas perguntas ao DP e cobranças por competência, permanece [nao verificado].

## 28/12 19:46 · sessao 36b02db2291a · - · - · origem=Ronald (tmux)

- `test_entrada_antes_do_marco.py:173` — 1 linha, `dia_jornada=DIA`; fornece apenas memo e dublê da janela (:24-33), conserva `(391,360,60,60)` (:174-177).
- `test_ramo2_heranca_vao.py:494,498` — 2 linhas; mês transmite dia herdado explicitamente (`motor_calculo_v2.py:2836-2865,2915-2917`). Encurtar primeiro par para 22–00, e mock `return_value=120`; conserva HE=120 e reflexo=2. Execução [nao verificado].
- `test_esmeril_espelho.py:189,192,198,201` — 4 linhas e 2 comentários (:185-186). Colaborador, vínculo, células e mapa reais (:83-116), cálculo mensal (:129-134). Já dublava o previsto civil de 120, quando o dia julgado sabia 360. Manter primeiro par 17:30–00:30 e mudar cauda para 02–09, DNA seguinte 02–08. Ambos 420−360=60; protege três/quatro pares e dois/três dias, conforme :194-204. A prova da nova fixture permanece [nao verificado]; o envelope admite a cauda (`turnos.py:73-89,223-238,292-315,1283-1290`).
- `test_ramo2b_c2u_escopo.py:75` — 1 linha, SHA conferido do texto da classe `3c38a80def9579e6a18696ec7ad2a29eaee33ec749c9cc7b79bf3608ca3ee512`; classe noturna mantém hash (:76; motor:3351-3661,4055-4062).

Total proposto: 10 linhas de teste adicionadas por substituição, zero de produto nesses quatro arquivos. Execução [nao verificado]. [nao verificado]

## 28/12 19:45 · sessao cd55db7733bb · - · - · origem=Ronald (tmux)

Os chamadores executáveis concentram-se em `app/ponto/motor_calculo_v2.py`.

- `calcular_periodo`: 2915–2916 passa o dia mensal resolvido, 3011 omite o dia aberto já conhecido em 2976–2981, 4029–4030 e 4042 propagam o argumento.
- `_intra_minima`: 3255, 3726 recebem `dia_previsto`, 3466 recebe o dia agrupado.
- `_jornada_do_dia`: 1552 recebe datas de falta/abono, 3326 recebe `dia_previsto`, 3593 e 3866 recebem o dia agrupado.
- `_limite_com_suprimido`: 3331 e 3765–3766 recebem `dia_previsto`, 3609, 3869 e 3897 recebem o dia agrupado.

A cura de produto é uma substituição em 3011, acrescentando `dia_jornada=_d_a`. A omissão está demonstrada. A perda do dia é possível quando a volta posicional tem tipo S, pois o mapa indexa somente E (997–1008). O efeito monetário na frota é [nao verificado].

## 28/12 19:44 · sessao e8f5d02387a8 · - · - · origem=Ronald (tmux)

- E3, 2 testes. MotorBase sem colaborador ou célula, memo por `date`, chamada direta com `datetime`. Os pisos esperados são 15/60/0 e 60/160/15. Cura de 6 linhas, passando `date`, sem mudar valores. `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:54,84,85,88,90,131,136,142`
- Matriz, 43 subtestes de 37 métodos. Colaborador, vínculo, DNA e ata reais; `calcular_mes` entrega `dia_jornada`. O observador confunde limite provisório e mensal do Comercial, agora ambos com `date`. Os minutos são assertados antes da contagem de limites. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:98,113,124,151,158`, `app/ponto/motor_calculo_v2.py:2915,3765,3869,3897`
- Cura comum da matriz, 9 linhas adicionadas e 3 removidas. Suspender a observação durante `calcular_periodo` exclusivamente no Comercial por `patch.object`; manter observação no mensal e no 12x36. Preserva inclusive o previsto zero, que exige nenhuma captura. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:111,122,609`
- Nenhuma regressão de produto atribuível a esses dois grupos pelo código. Prova de execução da cura [nao verificado].

## 28/12 19:37 · sessao 43713b84493e · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: regressões 6 causas (13 testes) | testes velhos 16 | sem lei 0 | onde: app/ponto/turnos.py:1297-1474

Contagem por método de teste, agrupando os subtestes do x_1. Numeração de produto referente ao commit `1afa0508e`.

## 1. REGRESSÕES

**Causa 1 — A segunda pausa é confundida com a saída. Quatro testes.** [nao verificado]

- `test_MORDE_as_duas_pausas_batidas_saem_do_tempo`: ciclo 5x2, classe 12x36, 08–20, batidas 08E/12S/13E/16S/16:30E/20S, marcos coincidentes. Cobra **630 = 720 − 60 − 30**. `test_bateria_lavratura.py:931-969`.
- `test_F7_intervalo_dividido_em_dois` e `test_v3_F7_intervalo_dividido_em_dois`: Comercial 08–19, pausas 12–13 e 16–16:15, seis batidas coincidentes. Cobram **1 período, 585 trabalhados, 75 descontados, zero indenizado e zero HE**. `test_o280_bateria_da_lei.py:2039-2053,3709-3716`.
- `test_RED_06_duas_pausas_no_mesmo_turno`: Comercial 08–17, pausa por duração de 60; 08:30E/11S/11:30E/14S/14:30E/17:30S. Cobra **480 trabalhados, zero pontualidade e dedução de 60**, nas três portas. `test_teto_pausa_batida.py:235-237`.
- **Lei:** todas as pausas comprovadas saem do trabalho. L-032, `app/docs/LEIS.md:82`; teto da pontualidade sobre o previsto líquido, `app/docs/CORTES.md:1133`.
- **Cura:** em `app/ponto/turnos.py:1321-1323`, verificar a próxima pausa comprovada antes de reservar `fim_continuo`, mesmo quando sua ida estiver próxima do marco de saída.

**Causa 2 — Perda da associação dos blocos cadastrados do Partido. Três testes.** [nao verificado]

- `test_FS4_partido_o_suprimido_do_dia_sai_da_dobra_do_dia`: Partido 08–19, vão cadastrado 12–15, feriado; 08E/12S/12:20E/19S. Cobra indenização positiva e dobra líquida. Pela lei: **640 trabalhados, 160 suprimidos (180 − 20), 480 de dobra**. `test_o280_bateria_da_lei.py:6161-6174`.
- `test_partidos_preservam_intra_he_legal_e_dobra`: Partido e Partido Noturno 6x1, 19–07, vão 00–03; 19E/00:20S/03E/07S ou 07:30S. Cobra **320+240 trabalhados, 140+240 noturnos, 20 de intra indenizada**, HE50 legal de 114,29 no dia comum e dobra de 540 no feriado. Oito subcasos. `test_ramo2b_motor_reds.py:93-137`.
- `test_RED_partido_legais_ganho_noturno_da_cauda_fora_da_base`: Partido 6x1, 18–04, divisão 22–01; 18:19E/22S/01E/05S. Cobra **221+180 trabalhados, 60 fora da base, 180 noturnos (205,71 legais), HE zero**. `test_ramo2b_c2_base_da_he.py:378-401`.
- **Lei:** L-031, L-085 e RAMO2-PARTIDO, `app/docs/LEIS.md:80,119`, `app/docs/PROMPTS.md:3087`; o suprimido inteiro sai da dobra, `app/docs/PROMPTS.md:2956`.
- **Causa:** `app/ponto/turnos.py:1198-1199,1512-1514` retira a associação do vão cadastrado; `:1261-1264` pode entregar o segundo bloco ao dia seguinte.
- **Cura:** preservar o pertencimento cadastral dos blocos, mantendo o separador zero da classe. Há incompatibilidade concreta com o leitor da indenização, detalhada no final.

**Causa 3 — A disputa apaga também um par comprovado. Dois testes.** [nao verificado]

- `test_G_MORDE_orfa_de_ENTRADA_antes_da_borda_e_CADASTRO_nao_estrutura` e `test_PROPRIEDADE_lavrar_duas_vezes_e_uma_vez_em_G`: 5x2, classe 12x36, 08–17, pausa 12–13; 08:50E/15E/16S/19E. Cobram **60 minutos do par 15–16**, restante aberto. `test_bateria_lavratura.py:1377-1395,1467,1510`.
- **Lei:** L-087/L-088, `app/docs/LEIS.md:121-122`, e x_2(1). A pausa invertida carece de confirmação, mas a saída das 16h tem marco correspondente.
- **Cura:** em `app/ponto/turnos.py:1326-1330,1428-1434`, preservar o par comprovado e carimbar somente as pontas efetivamente disputadas.

**Causa 4 — Absorção de intervalo apesar de a volta ultrapassar o separador. Dois testes.** [nao verificado]

- `test_C10_a_IDA_para_o_intervalo_se_perdoa_por_PROXIMIDADE_e_a_VOLTA_por_JUIZ`: 12x36 diurno, 07–19, pausa 12–13; 07E/13:20S/18E/19S ou 07E/10:30S/18E/19S. Cobra **440 ou 270 trabalhados, zero abertos, pontualidade 220 ou 390**, soma diária 660. `test_o280_bateria_da_lei.py:3471,3544-3607`.
- `test_F10i_GUARDA_sem_trabalho_em_00_05_a_cauda_nao_prorroga`: 12x36 noturno, 19–07, pausa 01–02; 19E/23:30S/05E/07S. Cobra **dois pares, 390 trabalhados, 90 noturnos e 102,86 legais**. `test_o280_bateria_da_lei.py:1696-1712`.
- **Lei:** separador de 3h da classe Base, `app/docs/CORTES.md:3074`, `app/docs/PROMPTS.md:2852`; L-093 e L-035, `app/docs/LEIS.md:113,85`.
- **Cura:** em `app/ponto/turnos.py:1367-1381,1430-1434,1333-1336`, reconhecer a saída do primeiro par quando a volta ultrapassa o separador, permitindo o fechamento normal do segundo.

**Causa 5 — Fechamento posicional sem seu carimbo. Um teste.** [nao verificado]

- `test_A_col263_a_ultima_batida_depois_da_pausa_e_a_SAIDA`: 5x2, classe 12x36, 08–16, pausa 14–15; 08:50E/15E/16S/19E. Cobra **550 = 610 − 60, fechado, `borda_posicional=True`**. Os dois marcos confirmam a pausa invertida. `test_bateria_lavratura.py:1359-1362,1384-1385,1425`.
- **Lei:** L-115, inclusive seu carimbo informativo, `app/docs/LEIS.md:158`.
- **Cura:** em `app/ponto/turnos.py:1393,727`, conservar e transmitir a decisão posicional quando o próprio pareador determinar a saída.

**Causa 6 — Uma saída já comprovada vira ida de pausa. Um teste.** [nao verificado]

- `test_v3_B_I28_o_par_da_CAUDA_nao_tem_janela_e_o_dia_paga_HE`: 12x36 N12S, 19–07, sem marcos de pausa, janela HE ligada; 18:51E/07:04S/07:32E/07:43S. Cobra dois períodos, **744 trabalhados**, e caracteriza 11 HE. Pela lei, a HE é **zero**. `test_o280_bateria_da_lei.py:5115-5126,5172-5255`.
- **Lei:** L-085/L-097, `app/docs/LEIS.md:119,117`. A saída já comprovada e o período posterior precisam conservar suas pontas.
- **Cura:** em `app/ponto/turnos.py:1308-1315`, proteger o par já fechado e a entrada posterior ao marco de saída; conservar os dois períodos e sua atribuição de dia. A classificação dos 11 minutos pertence à fatia do motor, conforme x_2(6).

## 2. TESTES VELHOS [nao verificado]

| Testes e cenário | Número cobrado → número pela lei | [nao verificado]
|---|---|
| `caso3_GEMEO_MEDIDO`: 12x36 19–07, pausa 01–02; 22:30E/04:30S/05:30E/10:30E. `test_bob_dia_pago_se_contradiz.py:166-191` | Motor 360, juiz 300, um aberto → **660, zero abertos**. Pausa fechada e saída posicional, L-085/L-115 (`app/docs/LEIS.md:119,158`). |
| `caso4b_MORDE`: Comercial 6x1, 07–15:20, pausa 13–14; 12:34E/15S/16E/17:30E. Mesmo arquivo `:204-219`. | 146 trabalhados → **236**, sendo 90 após o marco sujeitos à janela. L-097 emendada: nenhum par perde trabalhado (`app/docs/LEIS.md:117`). Os 166 atuais ainda estão errados. |
| `caso8_MORDE`: Comercial 6x1, 10:40–19, pausa 14–15; 11:08E/15:32E/16:59S/20:02E. Mesmo arquivo `:221-232`. | 447 pelo juiz → **zero confirmado, aberto**. A pausa invertida excede o raio dos respectivos marcos e falta ata confirmatória. L-087/L-088 e x_2(1) (`app/docs/LEIS.md:121-122`). |
| `test_B_col270`, `test_PROPRIEDADE_as_partes_somam_o_total_em_B`, `test_PROPRIEDADE_lavrar_duas_vezes_e_uma_vez_em_B`: 5x2, classe 12x36, 08–17, pausa 12–13; 14:59E/18:11S/19:11S/23E. `test_bateria_lavratura.py:1363,1386-1387,1487-1504`. | 421 e identidade 421+60=481 → **192 comprovados, restante aberto**. A saída das 18:11 encontra o marco; inexiste confirmação da pausa S/S. L-087/L-088 e x_2(1) (`app/docs/LEIS.md:121-122`). Os zero atuais também perdem o primeiro par. |
| `test_B_O272_intervalo_fora_da_janela_nao_desconta_duas_vezes`: 12x36 07–19, pausa 60, janela HE desligada; 05E/06S/06:30E/19S. `test_o280_bateria_da_lei.py:2583-2619`. | 810 trabalhados/30 HE → **810/120**, pois o suprimido é 30 e o limite é 660+30. L-031/L-032 (`app/docs/LEIS.md:80,82`; `app/docs/PROMPTS.md:215`). |
| `test_C6` e `test_C6b`: 12x36 diurno 07–19, pausa 12–13; 07E/12S/13E/19E. Mesmo arquivo `:3255-3337`. | 300, dois abertos no motor → **660, um fechado, pausa 60**. L-115, saída depois da pausa fechada (`app/docs/LEIS.md:158`). |
| `test_FD6_hoje_o_12x36_tira_o_suprimido_par_a_par`: 12x36 07–19, pausa 12–13; 07E/13:40S/17E/19S, feriado, suprimido 420. Mesmo arquivo `:6238-6263`. | 120 de dobra → **100 = 400+120−420**. Suprimido inteiro sai da dobra do dia (`app/docs/PROMPTS.md:2956`). Os zero atuais exigem também a cura da causa 4. |
| `test_v3_F7e_GEMEO_MEDIDO`: Comercial 08–17, pausa 12–13; 08E/15:30S/16E/19S. Mesmo arquivo `:3853-3888`. | Dois períodos, 60 indenizados, 90 HE → **um período, 630 trabalhados, 30 descontados, 30 indenizados, 120 HE**. L-031 (`app/docs/LEIS.md:80`) e continuidade comprovada (`app/docs/CORTES.md:3074`). |
| `test_F10d` e `test_v3_F10e`: 12x36 19–07, pausa 01–02; 19E/04:30S/05:30E/07S, feriado em D+1. Mesmo arquivo `:1589-1629,4589`. | Dois períodos → **um período, 660 trabalhados e zero dobra**. L-085, jornada pertence ao dia inicial (`app/docs/LEIS.md:119`). |
| `test_F7f`, `test_v3_F7f` e `test_F10h_GEMEO_MEDIDO`: mesmos marcos e batidas do caso anterior, com prorrogação noturna habilitada; F10h tem feriado no início. Mesmo arquivo `:1634-1694,1890,4486`. | Dois períodos, 390/445,71 noturnos → **um período, 660 trabalhados, 480 noturnos/548,57 legais**. Em F10h, **660 de dobra, 480 HE100 noturna e zero indenizado**. A questão foi respondida em `app/docs/PROMPTS.md:1937`; L-035/L-085 (`app/docs/LEIS.md:85,119`). |

## 3. As seis causas, em ordem de quantidade de testes [nao verificado]

Estimativas de linhas de produto substituídas ou acrescentadas [nao verificado].

- **4 testes — segunda pausa:** inverter a prioridade em `turnos.py:1321-1323`. 3–5 linhas. [nao verificado]
- **3 testes — Partido:** preservar o pertencimento cadastrado e o separador zero em `turnos.py:1198-1199,1261-1264,1512-1514`. 4–8 linhas no juiz, com dependência do motor. [nao verificado]
- **2 testes — disputa indiscriminada:** restringir `turnos.py:1326-1330,1428-1434` à ponta disputada. 6–10 linhas. [nao verificado]
- **2 testes — separador ignorado:** testar a continuidade antes da absorção em `turnos.py:1367-1381`. 3–6 linhas. [nao verificado]
- **1 teste — carimbo posicional:** propagar a decisão de `turnos.py:1393` até `:727`. 2–3 linhas. [nao verificado]
- **1 teste — par comprovado:** proteger a borda em `turnos.py:1308-1315`. 2–4 linhas. [nao verificado]

**Espaço no teto:** as adições dispensáveis demonstráveis são o comentário e as linhas em branco de `turnos.py:1296,1493,1531`, liberando três linhas. O cálculo repetido de disputa em `:1297,1332` pode ser unificado. As demais curas precisam substituir os blocos novos existentes. O respeito ao teto final de 120 adições está [nao verificado].

## 4. Testes velhos a mudar [nao verificado]

- B e suas duas propriedades, caso8: **192 aberto / zero aberto**, respectivamente. L-087/L-088, `app/docs/LEIS.md:121-122`.
- Caso3, C6, C6b: **660 fechado**. L-115, `app/docs/LEIS.md:158`.
- Caso4b: **236 trabalhados, 90 sujeitos à janela**. L-097, `app/docs/LEIS.md:117`.
- O272, FD6, F7e: **120 HE, 100 dobra, 120 HE**, respectivamente. `app/docs/LEIS.md:80,82`; `app/docs/PROMPTS.md:215,2956`.
- F10d, v3_F10e, F7f, v3_F7f, F10h: **um período**, com os valores da tabela. L-085 e F7g, `app/docs/LEIS.md:119`; `app/docs/PROMPTS.md:1937`.

## 5. Contradições que a última volta precisa resolver

- **Partido:** `motor_calculo_v2.py:3451-3456` exige a mesma instância de `Turno` para medir a pausa cadastrada; `test_juiz_do_turno_parte_dois.py:215-221` exige dois turnos no Partido. Fundi-los recupera a indenização, mas viola esse contrato. A cura integral depende de preservar a associação dos blocos e fazer o leitor do motor respeitá-la. Há piora comprovada no x_1, portanto x_2(6) impede considerar essa dependência resolvida.
- **Origem:** as demais curas são compatíveis com 23:36E/06:05S/07:05E/09:21S, pausa comprovada de 60, **525 minutos no dia 20**. A proteção da cauda deve distinguir esse caso, cuja ida antecede o marco de saída, do B-I28, cuja primeira saída já está comprovada. `app/docs/CORTES.md:3072`; `app/ponto/tests/test_juiz_do_turno_parte_dois.py:105-107`.
- **Teto e disputa:** previsto+4h continua exclusivamente como aviso C9. Permanecem o separador por classe, as 26h, a autoridade da ata e a abertura quando subsiste disputa. `app/docs/CORTES.md:922,3074`; `app/docs/LEIS.md:121-122`.

**Conclusão:** falta demonstrar uma solução compatível para o Partido dentro do escopo autorizado. A certificação das curas, do teto e da ausência de pioras permanece [nao verificado].

## 28/12 19:35 · sessao 0feae79ae380 · - · - · origem=Ronald (tmux)

- **REGRESSÃO RED06**: Comercial 08–17, duas pausas de 30 minutos, jornada trabalhada de 480 min, pontualidade zero e dedução60. `test_teto_pausa_batida.py:235-237`, `LEIS.md:82,113`, `CORTES.md:1133`. A saída intermediária das 14h é reservada indevidamente por `turnos.py:1321-1323`. Corrigir a reserva para reconhecer todas as pausas comprovadas.
- **REGRESSÃO Partido legal**: previsto420, trabalho221+180, fora60, noturno180/205,71, HE0. `test_ramo2b_c2_base_da_he.py:378-401`, `PROMPTS.md:3087`. A nova alimentação de classe `turnos.py:1512-1514` e a guarda `:1261-1264` deixam o bloco cadastrado no dia seguinte. Reconhecer o pertencimento cadastral sem fundir períodos.
- **REGRESSÃO Partido e FS4**: suprimido20 nos oito subcasos do primeiro e160 no FS4. No feriado, respectivamente540 e480 minutos de dobra. `test_ramo2b_motor_reds.py:120-137`, `test_o280_bateria_da_lei.py:6161-6174`, `LEIS.md:80`, `PROMPTS.md:2956`. O leitor `motor_calculo_v2.py:3451-3456` exige ambos os blocos no mesmo objeto `Turno`, contrariando a exigência de dois turnos de `test_juiz_do_turno_parte_dois.py:215-221`. Há dependência concreta do motor para a cura compatível com esse contrato.
- O diff registra 120 adições e133 exclusões. Três adições dispensáveis são comentário e espaços em `turnos.py:1296,1493,1531`. A retirada das linhas antigas `:1505-1506` também é funcionalmente segura, mas apenas reduz o saldo líquido. `turnos.py:338,1183-1184`.

## 28/12 19:35 · sessao fc5920c76dd6 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: regressões 4 causas (19 testes) | testes velhos 7 | sem lei 3 | onde: app/ponto/turnos.py:1297

Contagem por método de teste. As duas falhas do subteste `base_reflete` contam como um método. A análise é estática e a cura permanece [nao verificado]. [nao verificado]

## 1. REGRESSÕES

**A — A continuidade consome a entrada de outra jornada (7 testes).** [nao verificado]

- `test_RED_col924_folha_e_espelho_mesmos_minutos`: comercial 6x1, marcos 14:40/18:00/19:00/23:00, E10:02:53 S13:09:50 E14:11:16 S18:27:10. Cobra duas saídas e 442,84 min. A segunda entrada cumpre o marco de início. São dois pares, totalizando 442,85 min, com tolerância de um segundo. `test_ultimo_dia_da_competencia.py:144-153`; L-087, `app/docs/LEIS.md:121`; `app/docs/CORTES.md:1257`.
- `test_RED_lote_gravacao_da_posterior_entre_pessoas`, `test_RED_lote_retratacao_da_unica_posterior_entre_pessoas`, `test_RED_lote_uma_consulta_por_pessoa_que_pergunta`: dependem desse primeiro caso e de col43, comercial, E07:05:31 S11:01:49, marcos 07:30/12:00/13:00/16:30. Cobram respectivamente 236,30 min com posterior, zero em aberto após retratação e duas consultas, uma por pessoa. `test_ultimo_dia_da_competencia.py:50-59,155-224`; `app/docs/CORTES.md:1250,1257`; L-113, `app/docs/LEIS.md:160`.
- `test_RED_comercial_e_partido_leem_o_dia_herdado_sem_virada_de_vinculo` e `test_RED_alerta_de_folga_semanal_nomeia_o_dia_herdado`: E20:00 S00:00 E01:00 S05:00, marcos 00:00–04:00, sem intervalo declarado. Cobram dois pares de 240 min como premissa para a herança e o alerta. O juiz deve preservar os dois pares. O alcance da herança fora do feriado segue reservado à fatia 3. `test_ramo2_heranca_vao.py:366-375,466-488`; L-085, `app/docs/LEIS.md:119`; x_2(3).
- `test_RED_base_reflete_as_extras_e_os_dias_de_trabalho_da_jornada`: mesmos pares, nos dias 20 e 22, previstos simulados de 240 e 120 min. Cobra 120 min de extra e 2 h de reflexo DSR. Preservada a herança, 240−120=120. Sem herança, são zero na janela examinada. A geometria regrediu e a decisão sobre herança fora do feriado permanece no contrato da fatia 3. `test_ramo2_heranca_vao.py:490-501`; x_2(3); `app/docs/CORTES.md:895,3074`.

**Causa e cura:** `app/ponto/turnos.py:1315` aceita S/E como continuidade mesmo diante de outra entrada comprovada. Julgar primeiro a propriedade das bordas e respeitar o separador da classe, preservando os pares distintos. x_3 §2.

**B — A pausa de autoridade mista perdeu suas pontas (5 testes).** [nao verificado]

- `test_col114_22_09_a_ata_diz_SAIDA_na_abertura_e_a_pausa_de_118_SAI`, `test_RED_o_dia_vale_434_pela_pausa_BATIDA_e_nao_492_pela_janela`, `test_RED_o_par_de_118_min_e_RECONHECIDO_apesar_do_tipo_gravado`, `test_as_duas_pontas_chegam_CARIMBADAS_por_autoridades_DIFERENTES`: 6x1, marcos 10:00/14:00/15:00/18:20, E09:58 S15:10 S17:08 E19:10, ata E/S/X/S. Uma jornada, uma pausa de 118 min, 552−118=434 min, janela zero. `test_r1_pausa_de_autoridade_mista.py:73-114,281-290`.
- `test_RED_a_pausa_de_26_09_e_pausa_apesar_do_tipo_gravado_dizer_E_S`: mesma escala e ata, E09:58 E15:15 S17:07 E19:10. Uma jornada, pausa de 112 min, 552−112=440 min. `test_r1_pausa_de_autoridade_mista.py:146-171`.

**Lei:** pausa efetivamente batida, autoridade da ata sobre o tipo gravado e saída posicional após pausa fechada. L-032/L-087/L-115, `app/docs/LEIS.md:82,121,158`; `app/docs/CORTES.md:3074`.

**Causa e cura:** `app/ponto/turnos.py:1300-1315,1337,1367` perde a confirmação mista e trata a ida como borda externa. Reconhecer o par misto comprovado pelas autoridades existentes antes de fechar a jornada.

**C — A continuidade gulosa toma pontas reservadas e atropela papéis (4 testes).** [nao verificado]

- `test_col334_25_08_sem_ata_o_par_DECLARADO_nao_se_desloca`: 12x36, marcos 19:00/02:00/03:00/07:00, E19:00 S01:05:52 S02:00 E03:00 S07:00. A pausa cravada nos marcos é 02:00–03:00, 60 min. `test_r1_pausa_de_autoridade_mista.py:292-307`.
- `test_MORDE_o_par_DECLARADO_pela_ata_nao_e_comido_pela_porta_nova`: E10:00 S13:00 S14:00 E15:00 S18:20, ata E/S/Xi/Xi/S. Cobra a pausa declarada 14:00–15:00, 60 min. `test_r1_pausa_de_autoridade_mista.py:354-358`.
- `test_MORDE_o_veto_da_ATA_recusa_o_trecho_de_TRABALHO_quando_a_adjacencia_SOBREVIVE`: E10:00 E14:30 S15:30 S16:00 S18:20, ata E/E/S/X/S. 14:30–15:30 é trabalho; a pausa é 15:30–16:00, 30 min. `test_r1_pausa_de_autoridade_mista.py:173-189`.
- `test_col438_11_09_a_ata_se_ABSTEM_na_abertura_e_o_vao_e_TRABALHO`: 6x1, marcos 12:00/16:00/17:00/20:00, S12:00 E13:03 S16:00 S19:00, ata E/X/E/S. Zero pausa batida; janela60, 420−60=360 min. `test_r1_pausa_de_autoridade_mista.py:262-279`.

**Lei:** marcos e papéis comprovados governam as pontas. L-032/L-087, `app/docs/LEIS.md:82,121`; x_2(1).

**Causa e cura:** `app/ponto/turnos.py:1273,1300-1317` consome pontas antes do carimbo e da reserva dos pares. Carimbar todas as marcas e reservar os pares confirmados, incluindo os cravados nos marcos, antes de consumir adjacências.

**D — A primeira saída candidata encerra prematuramente a jornada (3 testes).** [nao verificado]

- `test_MORDE_intervalo2_do_template_entra_no_pareamento`: comercial noturno 5x2, marcos 18:00/21:00/22:00/00:30/01:00/03:00. E18:00 S21:00 E22:00 S00:30 E01:00 S04:30. Uma jornada, duas pausas, 630−90=540 min. `test_motor_pareia_pelo_dna.py:91-95`; `test_motor_comercial_dia_do_turno.py:28-58`.
- `test_MORDE_o_trecho_de_TRABALHO_entre_duas_pausas_NAO_vira_pausa`: E10:00 S14:00 E14:30 S15:30 E16:00 S18:20, ata E/X/X/X/X/S. Duas pausas de 30 min, com trabalho entre elas. `test_r1_pausa_de_autoridade_mista.py:116-133`.
- `test_MORDE_col382_a_saida_que_CASA_a_borda_fecha_o_turno_e_a_pausa_fica_interna`: noturno, marcos 23:50/03:50/04:50/07:50, E23:53 S03:55 E05:00 S05:28 S07:50. Um turno fechado às 07:50. `test_o95_pausa_so_absorve_quem_voltou.py:98-109`.

**Lei:** a pausa comprovada conserva a jornada e a saída final é posicional. L-032/L-085/L-115, `app/docs/LEIS.md:82,119,158`.

**Causa e cura:** `app/ponto/turnos.py:1321-1323` deixa a proximidade relativa ao hf prevalecer sobre uma pausa ou saída posterior comprovada. Fixar o fim somente após julgar essas pontas.

## 2. TESTES VELHOS [nao verificado]

- `test_MORDE_a_volta_da_pausa_nao_gera_atraso`: cadastro rotulado partido, intervalo por duração de 60 min, geometria contínua 16:00–00:00. E15:56 S17:24 E18:27 S23:55. Correto: **1 período, 416 min, zero atraso na volta**. `test_o73_volta_do_intervalo.py:42-68,88-97`; separador Base de 3 h, `app/docs/PROMPTS.md:2852`; `app/ponto/motor_calculo_v2.py:4153-4184`.
- `test_acima_do_teto_da_jornada`: E01:30 S12:00, marcos 07:30/12:00/13:00/13:30, folga. Trocar zero aberto por **570 min fechados e aviso C9**, pois 630−60=570. `test_ultimo_dia_da_competencia.py:289-301`; L-032, `app/docs/LEIS.md:82`; TETO-VIRA-AVISO, `app/docs/CORTES.md:922`.
- `test_sem_marcos_borda_mantem_legado`: E06:57 S13:02 E14:31 S15:51, marcos internos 13:00/14:30, sem bordas. Correto: **1 turno fechado às 15:51**. O teste documentava expressamente o bug. `test_parear_borda_vs_intervalo.py:21-46`; L-115, `app/docs/LEIS.md:158`.
- `test_dupla_entrada`: E05:00 E10:00 S18:00, sem marcos ou ata. Cobra segundo turno fechado. Correto: **duas entradas em aberto, saída disputada, zero minuto fechado**. `test_turnos.py:25-29`; L-088, `app/docs/LEIS.md:122`; x_2(1).
- `test_MORDE_ata_MUDA_o_MARCO_SOZINHO_nao_abre_pausa` e `test_MORDE_ata_MUDA_e_tipo_gravado_E_S_segue_VETANDO`: E10:00 E14:30 E/S15:30 S18:20, marcos 10:00/14:00/15:00/18:20, ata muda. As duas pontas ocupam os marcos internos em ordem. Correto: **pausa 14:30–15:30, 440 min**. x_2(1) admite confirmação pelo marco; L-087, `app/docs/LEIS.md:121`; `test_r1_pausa_de_autoridade_mista.py:191-222`.
- `test_registro_por_sitio`: contrato estrutural, sem batidas. O inventário acusa dois sítios novos e um obsoleto. Atualizar os registros geométricos **P**, mantendo a asserção **zero/zero**. `test_contract_no_batida_date.py:350-362,427-433`; `app/ponto/turnos.py:1306`; L-085, `app/docs/LEIS.md:119`.

## 3. SEM LEI

- `test_col518_05_09_turno_FECHADO_com_ata_MUDA_nao_ganha_pausa_por_marco`: 6x1, E06:30 E12:00 E12:22:53 S13:23:02, marcos 06:30/11:05/12:05/14:50. Cobra zero pausa e 353 min. A ata se abstém por reivindicação múltipla. Duas opções: **353 min com janela60**, se falta confirmação, ou **391 min com pausa batida de 22 min**, se o casamento ordenado dos marcos vale mesmo nessa disputa. O x_2(1) exige confirmação, mas seu alcance nessa colisão não está determinado. `test_r1_pausa_de_autoridade_mista.py:309-328`; `app/docs/CORTES.md:846`; L-087, `app/docs/LEIS.md:121`.
- `test_rf4_1_dupla_reivindicacao_preserva_os_turnos` e `test_rf4b_c_sonda_le_as_duas_janelas_conjuntas`: S órfã às 07:00 após troca de vínculo, noturno 19:00–07:00 para diurno 08:00–17:00. Cobram duas reivindicações da mesma marca e um PK múltiplo na primeira janela da sonda. Duas opções: **duas reivindicações sem crédito**, ou **uma reivindicação com a disputa da véspera preservada para o DP**. Ambas valem zero minuto. A L-132 trata do par após a troca; a L-088 exige pergunta em aberto. Cardinalidade da representação [nao verificado]. `test_juiz_unico_eventos.py:288-309,673-691`; `app/docs/LEIS.md:122,155`; `app/ponto/turnos.py:1228-1229`.

## 4. Causas e orçamento da segunda volta

| Causa | Testes | Cura | Linhas estimadas [nao verificado] | [nao verificado]
|---|---:|---|---:|
| A | 7 | Reconhecer entrada concorrente antes de juntar. `turnos.py:1315` | 8 |
| B | 5 | Aproveitar confirmação mista antes de fechar. `turnos.py:1300-1315` | 8 |
| C | 4 | Reservar pares e honrar todos os papéis. `turnos.py:1273-1295` | 10 |
| D | 3 | Julgar segunda pausa e saída final antes do fecho. `turnos.py:1321-1323` | 6 |

Para caber no teto, substituir o bloco de continuidade já acrescentado em `app/ponto/turnos.py:1297-1330`. São 34 linhas disponíveis. Com carimbo antecipado, o carimbo redundante de `:1317` e o consumo prematuro de `:1319-1320` podem sair. Deve-se preservar a marcação da disputa de `:1326-1330`. A equivalência integral e o saldo final de linhas estão [nao verificado].

**Testes velhos a atualizar:** O73 (1 período), teto (570 min), legado sem bordas (fechado), dupla entrada (aberta), os dois de ata muda (60 min de pausa) e inventário geométrico (0/0). Leis e sítios na seção 2. [nao verificado]

**Compatibilidade das curas:** a cura A precisa admitir a pausa comprovada das curas B, C e D, respeitando o partido, o par solto e a troca de vínculo. A origem continua sendo 23:36–09:21, menos 60 min de pausa, **525 min no dia 20**. Não se pode restabelecer previsto+4 h como separador. x_2(1), x_3 §2, `app/docs/CORTES.md:922,3074`; L-085/L-132. A preservação efetiva desse caso após as curas permanece [nao verificado].

## 28/12 19:34 · sessao b17e252e0cb0 · - · - · origem=Ronald (tmux)

- **TESTES VELHOS:** B-O272 (810 trabalhados e 120 HE), FD6-hoje (100 de dobra), C6/C6b (660), F7e-v3 (630 trabalhados, 30 de pausa, 30 indenizados, 120 HE), F7f/v3-F7f (660 trabalhados, 480 noturnos/548,57 legais), F10h (mesmos noturnos, 660 dobra, 480 HE100 noturna, 0 indenizados), F10d/v3-F10e (um período, 660 trabalhados, zero dobra). `LEIS.md:80,82,85,119,158`; `PROMPTS.md:215,1937,2956`. [nao verificado]
- **REGRESSÕES:** F7/v3-F7, fechamento prematuro da primeira pausa, `turnos.py:1321-1323`; C10/F10i, disputa indiscriminada da entrada seguinte e saída engolida, `turnos.py:1333-1336,1430-1433`, com absorção de S sem volta dentro do separador em `:1367-1381`; FS4, perda da associação dos blocos pelo vão declarado, `turnos.py:1512-1514`; B-I28, absorção da fronteira já comprovada como pausa, `turnos.py:1315`. FD6 precisa também da cura de C10, mesmo sendo velho seu número cobrado.
- FS4 tem dois períodos, 640 trabalhados, vão gozado 20 de 180 declarados, supressão 160 e dobra 480 (`LEIS.md:80`; `juiz_batida.py:177-184`; `PROMPTS.md:2956`). A exigência do mesmo objeto `Turno` para indenizar (`motor_calculo_v2.py:3451-3456`) conflita com a emissão de um período por objeto (`adaptador_motor.py:61-81`), se eliminar a visão de jornada que associa os blocos declarados. A cura deve preservar esse pertencimento enquanto protege a classe de pausas ou caudas novas.

## 28/12 19:34 · sessao 5cbd860c105e · - · - · origem=Ronald (tmux)

- **REGRESSÃO**. Duas pausas: 630 minutos. A linha `turnos.py:1321` encerra a continuidade antes da segunda pausa comprovada. L-032 (`LEIS.md:82`).
- **REGRESSÃO**. Caso A: 550 minutos, com carimbo posicional. `turnos.py:1393,727` fecha a saída pela posição, porém perde o carimbo registrado pela L-115 (`LEIS.md:158`).
- **REGRESSÃO**. Caso G e sua idempotência: 60 minutos, restante aberto. `turnos.py:1326-1330,572` descarta também o par fechado.
- **TESTES VELHOS**. Caso B e duas propriedades: os 421 minutos pressupõem pausa invertida inconclusiva. Pelos marcos, há 192 minutos fechados e restante aberto. Se a saída das 18:11 também for julgada disputada, ficam zero confirmados. L-087/L-088 (`LEIS.md:121-122`), aval x₂(1). [nao verificado]
- **TESTE VELHO**. Caso 749: 447 minutos pressupõem pausa invertida sem marco confirmatório ou ata. Saída disputada, jornada aberta, zero confirmado. L-087/L-088, aval x₂(1). [nao verificado]
- **TESTE VELHO**. Caso 3 medido: 660 minutos, zero abertos, zero janela descontada. L-085/L-115 (`LEIS.md:119,158`). [nao verificado]
- **TESTE VELHO**. Caso 4b: 236 minutos trabalhados, dos quais 90 fora da janela, pela emenda à L-097 (`LEIS.md:117`) e L-032 (`LEIS.md:82`). O resultado atual de 166 ainda é inadequado. [nao verificado]

As fixtures de lavratura têm ciclo 5x2 e classe padrão 12x36 (`test_bateria_lavratura.py:457`, `escala/models.py:226-230`).

## 28/12 19:33 · sessao 397289efd2f8 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: decidido 35 | em aberto 27 | sem lei 0 | cadastro 24 | mudaram 37 | proximo: juntar as partes | onde: app/docs/CORTES.md:3058

```json
[
{"n":87,"dia":"col277 2026-10-28","estado":"em aberto","jornadas":[["28 18:31","29 02:00","29 03:00","29 06:33"]],"trab":null,"paga":null,"disputada":"29 02:00","mudou":true,"motivo":"A2: pausa invertida sem marcos concordantes; ata [nao verificado]. L-087/088 app/docs/LEIS.md:121-122"},
{"n":88,"dia":"col278 2026-11-06","estado":"decidido","jornadas":[["06 07:44","06 14:41","06 15:41","06 15:50"]],"trab":410.5,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Pausa cumprida; entrada computada desde 08:00. app/docs/LEIS.md:82,117"},
{"n":89,"dia":"col282 2026-12-26","estado":"em aberto","jornadas":[["26 19:05","27 00:00","27 07:00"]],"trab":655.1,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Marco confirma saída; retorno faltante, pré-assinalação sem trilha indenizatória. app/docs/LEIS.md:79,121-122; app/docs/CORTES.md:984"},
{"n":90,"dia":"col288 2026-10-22","estado":"decidido","jornadas":[["22 17:08","22 23:03"]],"trab":351.2,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Pausa anterior à entrada; 18:08 órfã; saída computada até marco diurno. app/docs/LEIS.md:82,117,121"},
{"n":91,"dia":"col288 2026-12-23","estado":"decidido","jornadas":[["23 17:23","23 23:02"]],"trab":337.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Pausa anterior à entrada; 18:24 órfã; saída computada até marco diurno. app/docs/LEIS.md:82,117,121"},
{"n":92,"dia":"col297 2026-09-21","estado":"em aberto","jornadas":[["21 23:15","22 01:56","22 02:56"]],"trab":null,"paga":null,"disputada":"21 23:15","mudou":true,"motivo":"A1: saída disputada pode fechar jornada anterior ou iniciar outra; ata [nao verificado]. app/docs/LEIS.md:122,155"},
{"n":93,"dia":"col297 2026-09-22","estado":"decidido","jornadas":[["22 23:28","23 02:06","23 03:06","23 09:28"]],"trab":539.4,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Marcos confirmam pausa invertida; L-115 fecha posicionalmente. app/docs/LEIS.md:121,158"},
{"n":94,"dia":"col297 2026-10-24","estado":"em aberto","jornadas":[["24 17:00","24 21:42","24 22:42","25 01:01"]],"trab":null,"paga":null,"disputada":"24 21:42","mudou":true,"motivo":"A2: ambas intermediárias mais próximas do retorno; inversão sem confirmação, ata [nao verificado]. app/docs/LEIS.md:121-122"},
{"n":95,"dia":"col297 2026-11-03","estado":"em aberto","jornadas":[["03 23:29","04 02:17","04 03:17"]],"trab":167.6,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Saída final faltante; crédito da perna fechada. app/docs/LEIS.md:122; app/docs/CORTES.md:981"},
{"n":96,"dia":"col297 2026-12-06","estado":"cadastro","jornadas":[["06 16:48","06 21:08","06 22:06","07 00:52"]],"trab":426.1,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Ambas pontas distantes; separador reúne pernas anteriormente separadas. app/docs/LEIS.md:118; app/docs/PROMPTS.md:2852"},
{"n":97,"dia":"col297 2026-12-16","estado":"decidido","jornadas":[["16 21:46","17 01:04"]],"trab":197.3,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Jornada atravessa meia-noite; pausa prevista não alcançada. app/docs/LEIS.md:82,119; app/docs/CORTES.md:927"},
{"n":98,"dia":"col297 2026-12-20","estado":"decidido","jornadas":[["20 19:57","21 02:19","21 03:19","21 05:00"]],"trab":483.5,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Pontas reais no turno noturno; pausa dentro da tolerância. app/docs/LEIS.md:80,119; app/docs/CORTES.md:927"},
{"n":99,"dia":"col300 2026-10-28","estado":"em aberto","jornadas":[["28 17:48","29 06:01"]],"trab":673.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Pausa faltante pré-assinalada sem trilha indenizatória; entrada real. app/docs/CORTES.md:927,984; app/docs/LEIS.md:79"},
{"n":100,"dia":"col302 2026-12-06","estado":"em aberto","jornadas":[["06 06:01","07 00:24","07 06:02"]],"trab":1381.4,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Última saída no marco, retorno faltante; duração inferior a 26h. app/docs/LEIS.md:82,122; app/docs/CORTES.md:922"},
{"n":101,"dia":"col320 2026-12-18","estado":"em aberto","jornadas":[["18 13:05","18 19:00"]],"trab":355.2,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Entrada faltante; retorno e saída pelos marcos, 14:05 órfã. app/docs/LEIS.md:121-122"},
{"n":102,"dia":"col331 2026-12-20","estado":"em aberto","jornadas":[["20 19:58","21 01:13","21 07:27"]],"trab":314.6,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Saída posterior excede 26h; crédito da perna fechada. app/docs/CORTES.md:922,981"},
{"n":103,"dia":"col348 2026-10-12","estado":"em aberto","jornadas":[["12 06:37","12 18:35"]],"trab":658.3,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Intermitente, pausa pré-assinalada faltante; não aprovada retratada excluída. app/docs/LEIS.md:76,79,82,122"},
{"n":104,"dia":"col355 2026-10-25","estado":"decidido","jornadas":[["25 15:00","25 20:52"]],"trab":352.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Pausa prevista anterior à entrada; 15:54 órfã perante marco final. app/docs/LEIS.md:82,121"},
{"n":105,"dia":"col363 2026-12-21","estado":"em aberto","jornadas":[["21 12:30","21 13:30","21 17:00"]],"trab":null,"paga":null,"disputada":"21 12:30","mudou":true,"motivo":"A2: entrada equidistante dos marcos de pausa; papel inicial indefinido. app/docs/LEIS.md:121-122"},
{"n":106,"dia":"col369 2026-12-13","estado":"decidido","jornadas":[["13 14:03","13 19:00","13 20:01","13 21:53"]],"trab":409.7,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Antecipação conta no turno noturno; pausa integral. app/docs/LEIS.md:82; app/docs/CORTES.md:927"},
{"n":107,"dia":"col376 2026-12-16","estado":"em aberto","jornadas":[["16 11:57","16 13:09","16 17:27"]],"trab":258.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Entrada esquecida; primeira saída cumpre início da pausa; crédito fechado. app/docs/LEIS.md:652; app/docs/CORTES.md:981"},
{"n":108,"dia":"col382 2026-10-13","estado":"decidido","jornadas":[["13 23:47","14 04:11","14 05:25","14 07:50"]],"trab":409.5,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Pausa efetiva integral; pontas reais. app/docs/LEIS.md:82,119; app/docs/CORTES.md:927"},
{"n":109,"dia":"col382 2026-10-26","estado":"em aberto","jornadas":[["26 23:46","27 06:00","27 07:50"]],"trab":423.4,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Retorno faltante, marco confirma saída final e pausa pré-assinalada. app/docs/LEIS.md:79,82,121-122"},
{"n":110,"dia":"col382 2026-10-27","estado":"em aberto","jornadas":[["27 23:47","28 04:25","28 07:51"]],"trab":423.9,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Retorno faltante; pausa pré-assinalada e pontas reais. app/docs/LEIS.md:79,82,122; app/docs/CORTES.md:927"},
{"n":111,"dia":"col382 2026-12-17","estado":"decidido","jornadas":[["17 19:24","18 00:07","18 00:58","18 04:58"]],"trab":523.5,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Separador resolve união em folga; pausa dentro da tolerância. app/docs/PROMPTS.md:2852; app/docs/LEIS.md:80,119"},
{"n":112,"dia":"col382 2026-12-18","estado":"decidido","jornadas":[["18 19:25","19 00:47","19 01:27","19 05:03"]],"trab":537.9,"paga":20.1,"disputada":null,"mudou":true,"motivo":"Separador resolve folga anterior; pausa 39:55 indeniza suprimido integral. app/docs/PROMPTS.md:2852; app/docs/LEIS.md:80,119"},
{"n":113,"dia":"col382 2026-12-19","estado":"decidido","jornadas":[["19 19:25","20 01:37","20 03:01","20 05:01"]],"trab":491.6,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Pausa cumprida; madrugada pertence à jornada iniciada no dia 19. app/docs/LEIS.md:80,119"},
{"n":114,"dia":"col382 2026-12-20","estado":"decidido","jornadas":[["20 19:20","21 00:57","21 01:49","21 04:53"]],"trab":522.2,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Pausa suprimida de 8:12 dentro da tolerância; pontas reais. app/docs/LEIS.md:80; app/docs/CORTES.md:927"},
{"n":115,"dia":"col382 2026-12-21","estado":"decidido","jornadas":[],"trab":0.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Nenhuma jornada iniciada; madrugada pertence ao dia 20. app/docs/LEIS.md:119"},
{"n":116,"dia":"col382 2026-12-25","estado":"em aberto","jornadas":[["25 19:24","26 04:58"]],"trab":513.4,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Pausa pré-assinalada; batida faltante vira pergunta, entrada real. app/docs/LEIS.md:79-82; app/docs/CORTES.md:927"},
{"n":117,"dia":"col407 2026-12-25","estado":"decidido","jornadas":[["25 13:11","25 20:00","25 21:00","25 22:35"]],"trab":503.6,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Folga, pausa unida pelo separador; pontualidade zero. app/docs/PROMPTS.md:2852; app/docs/LEIS.md:80,113"},
{"n":118,"dia":"col407 2026-12-26","estado":"cadastro","jornadas":[["26 13:16","26 20:01","26 21:02","26 22:36"]],"trab":499.6,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084: duas pontas distantes, trabalho real e pausa fechada. app/docs/LEIS.md:80,118"},
{"n":119,"dia":"col438 2026-09-09","estado":"decidido","jornadas":[["09 07:01","09 12:01","09 13:00","09 19:00"]],"trab":660.4,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Separador por classe resolve união em folga; supressão tolerada. app/docs/PROMPTS.md:2852; app/docs/LEIS.md:80"},
{"n":120,"dia":"col444 2026-12-06","estado":"decidido","jornadas":[["06 09:15","06 15:02","06 15:50","06 19:59"]],"trab":595.5,"paga":11.7,"disputada":null,"mudou":true,"motivo":"Separador resolve união em folga; L-031 indeniza supressão integral superior a dez minutos. app/docs/PROMPTS.md:2852; app/docs/LEIS.md:80"},
{"n":121,"dia":"col446 2026-12-06","estado":"decidido","jornadas":[["06 11:00","06 15:15","06 16:15","06 19:20"]],"trab":440.7,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Folga, duas pernas e pausa tolerada. L-031/093 app/docs/LEIS.md:80,113; app/docs/PROMPTS.md:2852"},
{"n":122,"dia":"col450 2026-10-25","estado":"em aberto","jornadas":[["25 12:56","26 05:03"]],"trab":907.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Pausa ausente, pré-assinalada; pontas reais, HE recusada. app/docs/LEIS.md:79-82; app/docs/CORTES.md:927"},
{"n":123,"dia":"col450 2026-11-08","estado":"cadastro","jornadas":[["08 12:55","08 17:00","08 18:00","09 01:01"]],"trab":666.4,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Ambas pontas distantes; separador reúne pernas anteriormente separadas. app/docs/LEIS.md:80,118; app/docs/PROMPTS.md:2852"},
{"n":124,"dia":"col450 2026-11-22","estado":"cadastro","jornadas":[["22 12:55","22 17:00","22 18:00","23 01:02"]],"trab":666.4,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Ambas pontas distantes; separador reúne pernas anteriormente separadas. app/docs/LEIS.md:80,118; app/docs/PROMPTS.md:2852"},
{"n":125,"dia":"col450 2026-12-06","estado":"cadastro","jornadas":[["06 12:55","06 17:00","06 18:06","07 01:02"]],"trab":660.6,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Ambas pontas distantes; separador reúne pernas anteriormente separadas. app/docs/LEIS.md:80,118; app/docs/PROMPTS.md:2852"},
{"n":126,"dia":"col450 2026-12-20","estado":"cadastro","jornadas":[["20 12:55","20 17:00","20 18:00","21 01:01"]],"trab":666.3,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Ambas pontas distantes; separador reúne pernas anteriormente separadas. app/docs/LEIS.md:80,118; app/docs/PROMPTS.md:2852"},
{"n":127,"dia":"col451 2026-10-23","estado":"em aberto","jornadas":[],"trab":null,"paga":null,"disputada":"23 06:52","mudou":true,"motivo":"A1: possível saída da véspera ou entrada do dia; ata [nao verificado]. app/docs/LEIS.md:121-122"},
{"n":128,"dia":"col465 2026-09-21","estado":"decidido","jornadas":[["21 12:58","21 19:39"]],"trab":360.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Saída computada até 19:30; descontada sobreposição da pausa pré-assinalada. app/docs/LEIS.md:82,117,121"},
{"n":129,"dia":"col468 2026-11-18","estado":"em aberto","jornadas":[["18 13:20","18 14:18","18 18:07","18 19:07","18 22:38"]],"trab":null,"paga":null,"disputada":"18 13:20","mudou":false,"motivo":"Entrada faltante ou saída retroativa excedente; cadastro real incerto. app/docs/LEIS.md:121-122,652"},
{"n":130,"dia":"col468 2026-11-19","estado":"cadastro","jornadas":[["19 14:11","19 17:37","19 18:37","19 22:32"]],"trab":441.3,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Ambas pontas distantes; separador reúne pernas anteriormente separadas. app/docs/LEIS.md:80,118; app/docs/PROMPTS.md:2852"},
{"n":131,"dia":"col468 2026-11-21","estado":"decidido","jornadas":[["21 08:57","21 15:52","21 17:15","21 18:00"]],"trab":417.6,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-115: última E fecha após pausa; L-097 mantém marcos diurnos. app/docs/LEIS.md:117,158; app/docs/CORTES.md:927"},
{"n":132,"dia":"col474 2026-12-17","estado":"decidido","jornadas":[["17 19:35","18 00:00","18 01:00","18 05:00"]],"trab":504.9,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Duas pernas, pausa real e cauda integral. L-085/032 app/docs/LEIS.md:82,119; app/docs/CORTES.md:927"},
{"n":133,"dia":"col474 2026-12-18","estado":"decidido","jornadas":[["18 19:34","19 00:00","19 01:00","19 05:00"]],"trab":505.5,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Cauda do próprio turno e pausa cumprida. L-085/032 app/docs/LEIS.md:82,119; app/docs/CORTES.md:927"},
{"n":134,"dia":"col474 2026-12-19","estado":"decidido","jornadas":[["19 19:31","20 00:00","20 01:00","20 05:00"]],"trab":509.4,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Separador por classe resolve união em folga; L-085 herda madrugada. app/docs/PROMPTS.md:2852; app/docs/LEIS.md:119"},
{"n":135,"dia":"col474 2026-12-20","estado":"decidido","jornadas":[["20 19:34","21 00:00","21 01:00","21 05:00"]],"trab":505.8,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Separador resolve folga anterior; madrugada pertence ao dia 19. app/docs/PROMPTS.md:2852; app/docs/LEIS.md:119"},
{"n":136,"dia":"col474 2026-12-21","estado":"decidido","jornadas":[["21 19:34","22 00:00","22 01:00","22 05:00"]],"trab":506.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Cauda do próprio turno, pausa real tolerada. L-085/032 app/docs/LEIS.md:80,82,119"},
{"n":137,"dia":"col474 2026-12-22","estado":"decidido","jornadas":[],"trab":0.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-085: todas as marcas do dia pertencem ao turno anterior. app/docs/LEIS.md:119"},
{"n":138,"dia":"col474 2026-12-24","estado":"decidido","jornadas":[["24 19:31","25 00:00","25 01:00","25 05:00"]],"trab":509.3,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Jornada integral, pausa tolerada. L-031/085 app/docs/LEIS.md:80,119; app/docs/CORTES.md:927"},
{"n":139,"dia":"col474 2026-12-25","estado":"decidido","jornadas":[["25 19:33","26 00:00","26 01:00","26 05:00"]],"trab":506.7,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Cauda integral pertence ao dia inicial; pausa cumprida. app/docs/LEIS.md:80,119; app/docs/CORTES.md:927"},
{"n":140,"dia":"col489 2026-08-27","estado":"em aberto","jornadas":[],"trab":null,"paga":null,"disputada":"27 08:00","mudou":false,"motivo":"L-132 separa novo vínculo; saída órfã sem entrada. L-088 app/docs/LEIS.md:122,155"},
{"n":141,"dia":"col489 2026-08-28","estado":"cadastro","jornadas":[["28 00:00","28 05:00","28 06:00","28 08:00"],["28 22:00","29 02:00","29 03:00","29 06:00"]],"trab":839.3,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Novo vínculo; separador confirma união matutina antes incerta; faltam marcos reais. app/docs/LEIS.md:155; app/docs/PROMPTS.md:2852"},
{"n":142,"dia":"col491 2026-10-05","estado":"decidido","jornadas":[["05 22:51","06 02:00","06 03:00","06 06:50"]],"trab":418.6,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Entrada real e pausa cumprida, HE recusada. L-097 emendada app/docs/LEIS.md:82,117; app/docs/CORTES.md:927"},
{"n":143,"dia":"col491 2026-10-17","estado":"decidido","jornadas":[["17 22:50","18 01:56","18 02:56","18 06:50"]],"trab":420.1,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Entrada real, pausa tolerada, HE recusada. L-097 emendada app/docs/LEIS.md:80,117; app/docs/CORTES.md:927"},
{"n":144,"dia":"col499 2026-08-24","estado":"em aberto","jornadas":[["24 18:59","24 23:00","25 00:00"]],"trab":240.8,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-088: falta saída após pausa fechada, primeira perna calculável. app/docs/LEIS.md:122; app/docs/CORTES.md:981"},
{"n":145,"dia":"col499 2026-09-17","estado":"em aberto","jornadas":[["17 18:00","18 06:00"]],"trab":660.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Marco exato resolve entrada; E19 excedente, pausa pré-assinalada faltante. app/docs/LEIS.md:79-82,121"},
{"n":146,"dia":"col502 2026-10-01","estado":"em aberto","jornadas":[["01 11:24","01 16:01","01 17:27","01 20:05"]],"trab":null,"paga":null,"disputada":"01 17:27","mudou":true,"motivo":"A2: pausa S/S sem marco confirmador; L-115 exige pausa fechada. app/docs/LEIS.md:121-122,158"},
{"n":147,"dia":"col502 2026-10-14","estado":"em aberto","jornadas":[["14 06:59","14 13:33","14 15:52"]],"trab":213.5,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Entrada efetiva 10:00, retorno sem saída; só primeira perna comprovada. app/docs/LEIS.md:117,122"},
{"n":148,"dia":"col502 2026-12-01","estado":"decidido","jornadas":[["01 06:02","01 16:53","01 17:53","01 18:00"]],"trab":599.7,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Entrada diurna conta do marco; pausa cumprida e duas pernas. app/docs/LEIS.md:82,117"},
{"n":149,"dia":"col515 2026-11-30","estado":"em aberto","jornadas":[["30 18:55","01 03:53","01 06:58"]],"trab":662.9,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Pausa incompleta pré-assinalada; início real noturno; falta saída da pausa. app/docs/LEIS.md:79,122; app/docs/CORTES.md:927"},
{"n":150,"dia":"col516 2026-11-21","estado":"em aberto","jornadas":[["21 18:56","22 01:10","22 06:55"]],"trab":659.2,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Pausa incompleta pré-assinalada; início real noturno; falta saída da pausa. app/docs/LEIS.md:79,122; app/docs/CORTES.md:927"},
{"n":151,"dia":"col516 2026-11-23","estado":"em aberto","jornadas":[["23 19:14","24 01:31","24 07:05"]],"trab":650.8,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Falta retorno; pré-assinalação e ponta final real. L-031/097 app/docs/LEIS.md:79,117,122"},
{"n":152,"dia":"col522 2026-10-25","estado":"decidido","jornadas":[["25 15:45","25 19:53","25 21:00","25 23:45"]],"trab":412.8,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Entrada real em turno que cruza meia-noite e pausa integral. app/docs/LEIS.md:80; app/docs/CORTES.md:927"},
{"n":153,"dia":"col522 2026-12-21","estado":"decidido","jornadas":[["21 13:36","21 17:29","21 18:29","21 23:00"]],"trab":504.1,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Entrada real noturna; supressão abaixo da tolerância. app/docs/LEIS.md:80; app/docs/CORTES.md:927"},
{"n":154,"dia":"col522 2026-12-25","estado":"decidido","jornadas":[["25 12:55","25 17:29","25 18:29","25 23:28"]],"trab":573.3,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Folga, uma jornada pelo separador; pausa dentro da tolerância. app/docs/PROMPTS.md:2852; app/docs/LEIS.md:80,113"},
{"n":155,"dia":"col532 2026-09-26","estado":"decidido","jornadas":[["26 07:00","26 11:45"]],"trab":239.8,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Marco confirma saída; L-097 limita crédito diurno até 11:00, autorização [nao verificado]. app/docs/LEIS.md:117,121; app/docs/CORTES.md:927"},
{"n":156,"dia":"col587 2026-08-23","estado":"cadastro","jornadas":[["23 08:57","23 13:05","23 13:58","23 17:18"]],"trab":448.1,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Marcos ausentes; separador reúne pernas anteriormente separadas. app/docs/LEIS.md:80,118; app/docs/PROMPTS.md:2852"},
{"n":157,"dia":"col587 2026-09-06","estado":"cadastro","jornadas":[["06 08:59","06 13:01","06 13:57","06 17:20"]],"trab":446.1,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Ambas pontas distantes; separador reúne pernas anteriormente separadas. app/docs/LEIS.md:80

[truncado em 20000 de 25040 caracteres]

## 28/12 19:33 · sessao d947c7c244d3 · - · - · origem=Ronald (tmux)

- **REGRESSÃO geométrica, 3 métodos/4 quedas:** `test_RED_alerta_de_folga_semanal_nomeia_o_dia_herdado`, `test_RED_comercial_e_partido_leem_o_dia_herdado_sem_virada_de_vinculo`, `test_RED_base_reflete_as_extras_e_os_dias_de_trabalho_da_jornada` (dois subtestes). E20h/S00h/E01h/S05h, 12x36, marcos 00–04, sem pausa, dois períodos de 240 min. A nova entrada casa com hi e a saída seguinte com hf. Cura em `app/ponto/turnos.py:1315`: preservar a borda comprovada quando inexiste confirmação de pausa. Estimativa 3–5 linhas. L-085, `app/docs/LEIS.md:119`, `app/docs/CORTES.md:3058,3074`, x_3 §2. Fixtures `app/ponto/tests/test_ramo2_heranca_vao.py:366-375,466-501`.

- **Herança monetária fora de feriado:** esses testes cobram, respectivamente, alerta Sexta D20, donos D20/D20, e HE120 (240−120) mais 2h de reflexo DSR. Sem herança os donos são D20/D21, alerta pelo próprio dia, HE0/reflexo0 na janela do primeiro. A RAMO2-LEI-A é expressamente do feriado (`app/docs/CORTES.md:895`); HERANCA-PELO-CINCO também envolve D+1 feriado (`app/docs/PROMPTS.md:3579`); QUATRO-C e QUATRO-B preservam o predicado sem decidir novos casos (`app/docs/PROMPTS.md:3497-3498`). x_2(3) reserva a questão ao contrato da fatia 3, com a exceção expressa para turno partido sem cauda nova.

- **SEM LEI sobre duas reivindicações da órfã, 2 métodos:** `test_rf4_1_dupla_reivindicacao_preserva_os_turnos` (S24/10 07h, vínculo anterior 19–07 até 23, novo 08–17), cobra duas tuplas dias 23/24. `test_rf4b_c_sonda_le_as_duas_janelas_conjuntas` repete S21/10 07h na troca 19–07→08–17, cobra 1 PK múltiplo na janela 10+11 e outro na 11+12, este preservado. Fixtures `app/ponto/tests/test_juiz_unico_eventos.py:288-309,673-691`. L-088 e x_2(A) mandam pergunta em aberto, 0 min; L-132 trata de **par** após troca, não da representação da órfã (`app/docs/LEIS.md:122,155`). Opções são 2 reivindicações/1 PK múltiplo ou 1 órfã/0 PK múltiplo preservando a disputa da véspera. Nenhuma lei encontrada fixa cardinalidade. A queda nasce de `app/ponto/turnos.py:1228-1229`; restringir a guarda à existência de entrada preservaria os dois candidatos e a cobertura de eventos de `:3247-3265`, sem creditar minutos.

## 28/12 19:33 · sessao 1654136cb97d · - · - · origem=Ronald (tmux)

13 quedas em `app/ponto/tests/test_r1_pausa_de_autoridade_mista.py`.

- **5 regressões por autoridade mista** (:73–114, :146–171, :281–290). Col114, escala 6x1, marcos 10/14/15/18:20, ata E/S/X/S. Dia 22, E09:58/S15:10/S17:08/E19:10 → 552−118=434, janela zero, um turno. Dia 26, E09:58/E15:15/S17:07/E19:10 → 552−112=440. `turnos.py:1300–1315,1337,1367` perde a confirmação mista e trata a ida como saída externa. Reconhecer a pausa comprovada pela ata antes de fechar a borda. L-087, L-032 e L-115 (`LEIS.md:121,82,158`; `CORTES.md:3074`).
- **3 regressões por precedência da ata** (:173–189, :262–279, :354–358). Veto E/S preserva trabalho 14:30–15:30, pausa 15:30–16. Col438, marcos 12/16/17/20, S12/E13:03/S16/S19, ata E/X/E/S → nenhuma pausa batida, 420−60=360. Adversarial E10/S13/S14/E15/S18:20, ata E/S/Xi/Xi/S → pausa declarada 14–15. `turnos.py:1273,1300–1317` consome antes de carimbar/reservar os papéis. Reservar as pontas declaradas e preservar vetos explícitos antes da continuidade. L-087 (`LEIS.md:121`).
- **1 regressão compartilhável com intervalo2** (:116–133). E10/S14/E14:30/S15:30/E16/S18:20, ata E/X/X/X/X/S → duas pausas de 30 min. `turnos.py:1321–1323` força 15:30 a fim por proximidade ao hf, apesar da próxima pausa. Examinar todas as pausas, inclusive intervalo2, antes do fim. `LEIS.md:82,121,158`.
- **1 regressão de prioridade** (:292–307). Col334, 12x36, marcos 19/02/03/07, E19/S01:05/S02/E03/S07, sem ata → pausa 02–03=60. `turnos.py:1303–1304` toma duas proximidades isoladas como confirmação. Reservar par cravado e conferir papéis conjuntamente. L-087, L-085 (`LEIS.md:119,121`), x₂(1).
- **2 testes velhos** (:191–222). E10/E14:30/E ou S15:30/S18:20, marcos 10/14/15/18:20, ata muda. A pausa 14:30–15:30 é confirmada pelos marcos em ordem, dura 60 min, jornada 440. x₂(1) e L-087 (`LEIS.md:121`) admitem confirmação pelo marco. [nao verificado]
- **Col518** (:309–328). E06:30/E12/E12:22:53/S13:23:02, marcos 06:30/11:05/12:05/14:50, ata muda. A confirmação pelo casador vigente permite a pausa, pois ambas as pontas estão dentro de 90 min dos respectivos marcos e afastadas entre si mais de 15 min (`CORTES.md:846`; `escala/utils.py:217–255,668–688`). Nessa leitura, **TESTE VELHO**, 391 min pela unidade de minuto dos selos (`turnos.py:696–727`), janela zero. Se a confirmação exigir marco mais próximo unívoco, seriam 353/janela60. Essa restrição adicional está [nao verificado].

Estimativa das curas conjuntas: substituir a antecipação de consumo `turnos.py:1271–1274,1297–1330` por reservas de pares e carimbos antes da continuidade, reutilizando `:1285–1295` e a prioridade `:760–772`. Cerca de 20–30 linhas novas, com a remoção do bloco sobreposto [nao verificado].

## 28/12 19:33 · sessao b9db70fee02b · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | produto 2 linhas, teste 27 de 30 | proximo: Code executar BASE, mutante m14 e suite | onde: app/ponto/calculador/alimentacao.py:47

**P1 — Guarda morta demonstrada e removida**

- O desconto fechado deixa `intra_descontada` em zero. Ambos os leitores recebem pausas vazias. (`app/ponto/motor_calculo_v2.py:3243`, `:3711`, `app/ponto/calculador/alimentacao.py:35`, `:156`, `app/ponto/calculador/periodo.py:764`)
- Com desconto aberto, a soma zero implica ausência de recortes positivos entre a entrada da base e a saída efetiva. O filtro `z > e_he` já exclui as pausas anteriores ao marco. (`app/ponto/motor_calculo_v2.py:2311`, `:2335`, `:3237`, `:3707`, `app/ponto/calculador/alimentacao.py:47`)
- Na segunda releitura, o desconto fechado continua zero. A recuperação da entrada impede a reposição incondicional dos intervalos crus. (`app/ponto/calculador/periodo.py:764`, `:765`, `:793`)
- A pré-assinalação abre o desconto e usa o mesmo recorte. A cauda utiliza a saída efetiva para a soma anterior à recuperação, preservando a demonstração. (`app/ponto/motor_calculo_v2.py:2254`, `:3237`, `:3243`, `:3707`, `:3711`)

**P2 — Teste acrescentado** [nao verificado]

Cadastro de 540 minutos, entrada às 22:30, marco às 23:00, saída efetiva às 06:30 e duração cadastrada de 60 minutos. (`app/ponto/tests/test_teto_pausa_batida.py:449`)

| Pausa | Desconto anterior | Trabalhado | Duração elegível | Teto esperado |
|---|---:|---:|---:|---:|
| 22:35–22:45 | 0 | 470 | 0 | 60 |
| 22:55–23:05 | 5 | 470 | 60 | 5 |

Contas escritas no teste, conforme `app/ponto/motor_calculo_v2.py:2093` e `:1416`.

- Inteira antes do marco: `540 − 0 − 470 − 10 = 60`.
- Cruzando o marco: `540 − 60 − 470 − 5 = 5`.

**RED m14**

O mutante substitui a pausa anterior à recuperação pela pausa integral e suprime o recorte da janela. No primeiro caso, a asserção de `app/ponto/tests/test_teto_pausa_batida.py:473` deverá receber **0 em vez de 60**. O m13 foi eliminado pela remoção da guarda.

Diff conferido, restrito aos dois arquivos autorizados. Execução na BASE, mutante e suite reservadas ao Code [nao verificado]. [nao verificado]

LEI-AKITA: origem=entrada_e_pausas_da_base, testemunha=pausa gravada pelo motor, RED=app/ponto/tests/test_teto_pausa_batida.py:449, quem-mais-le=segmentos_do_motor, releitura e teto da pontualidade, juizes novos=0, padrao=Single Source of Truth.

## 28/12 19:32 · sessao 2f0bc37bfa0f · - · - · origem=Ronald (tmux)

**5 regressões, 2 testes velhos, 0 sem lei.** [nao verificado]

- **4 regressões, competência.** `test_ultimo_dia_da_competencia.py:23-28,50-59,144-224`: col924, comercial 6x1, LIMBO, marcos 14:40/18:00/19:00/23:00, E10:02:53 S13:09:50 E14:11:16 S18:27:10, posterior 23/11 07:30. Dois pares, 442,85 min (teste cobra 442,84 ±1s), saída nas duas S. Volta casa a entrada e última S casa intervalo. L-087/088, LEIS.md:121-122, CORTES.md:1250,1257 e x3 §2. Os três testes de lote dependem dessa mesma geometria para consultar col924 antes de col43: dois MAX, alteração intercalada da posterior, 236,30 min quando gravada e zero aberto quando retratada (col43 E07:05:31 S11:01:49, marcos 07:30/12:00/13:00/16:30). L-025/073/113, LEIS.md:76,102,160. [nao verificado]
- Causa comum `turnos.py:1297-1325`, em especial 1315 e 1321-1323, consome pausa e fixa saída sem conferir pertencimento das pontas. Exigir prova da continuidade que preserve entrada concorrente e não considere saída a marca de intervalo sem confirmação posterior. Estimativa de 6–10 linhas [nao verificado].
- **1 regressão, O95.** `test_o95_pausa_so_absorve_quem_voltou.py:98-109`: noturno, 23:50/03:50/04:50/07:50, E23:53 S03:55 E05:00 S05:28 S07:50. Cobra um turno fechado às 07:50. L-032 e L-115, LEIS.md:82,158. `turnos.py:1321-1323` fixa 05:28 e ignora S que casa borda; julgar a ponta final antes de fechar, preservando 05:28 como interna. Agrupável com a cura anterior.
- **TESTE VELHO** `test_acima_do_teto_da_jornada`, `test_ultimo_dia_da_competencia.py:289-301`: E01:30 S12:00, folga, DNA 07:30/12:00/13:00/13:30, posterior. Cobra zero aberto; correto 570 min fechados (630−60), aviso C9. L-032, LEIS.md:82; CORTES.md:922. [nao verificado]
- **TESTE VELHO de registro** `test_contract_no_batida_date.py:1,350-362,427-433`: AST cobra zero sítios novos/obsoletos. L-085, LEIS.md:119. Atualizar o cadastro P para os dois usos geométricos em `turnos.py:1306` e retirar o sítio obsoleto; a asserção permanece (0,0). Sem fixture de batidas ou escala. [nao verificado]

## 28/12 19:31 · sessao 958cc356c9c0 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: decidido 28 | em aberto 24 | sem lei 0 | cadastro 34 | mudaram 19 | proximo: juntar as partes | onde: app/docs/CORTES.md:3058

```json
[
  {"n":173,"dia":"col592 2026-10-04","estado":"cadastro","jornadas":[["04 08:59","04 13:06","04 14:08","04 16:26"]],"trab":384.9,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084/085: ambas as pontas distantes; app/docs/LEIS.md:118-119"},
  {"n":174,"dia":"col592 2026-10-05","estado":"cadastro","jornadas":[["05 07:59","05 12:17","05 13:17","05 16:21"]],"trab":441.7,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084/085: ambas as pontas distantes; app/docs/LEIS.md:118-119"},
  {"n":175,"dia":"col592 2026-10-06","estado":"cadastro","jornadas":[["06 08:02","06 12:13","06 13:13","06 16:21"]],"trab":440.1,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084/085: ambas as pontas distantes; app/docs/LEIS.md:118-119"},
  {"n":176,"dia":"col592 2026-10-08","estado":"cadastro","jornadas":[["08 07:58","08 12:10","08 13:11","08 16:21"]],"trab":441.9,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084/085: ambas as pontas distantes; app/docs/LEIS.md:118-119"},
  {"n":177,"dia":"col592 2026-10-14","estado":"cadastro","jornadas":[["14 08:01","14 12:23","14 13:25","14 16:23"]],"trab":440.1,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084/085: jornada diurna identificável, marcos distantes; app/docs/LEIS.md:118-119"},
  {"n":178,"dia":"col592 2026-10-17","estado":"cadastro","jornadas":[["17 07:59","17 12:40","17 13:40","17 16:24"]],"trab":443.8,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084/085: jornada diurna identificável, marcos distantes; app/docs/LEIS.md:118-119"},
  {"n":179,"dia":"col592 2026-10-22","estado":"cadastro","jornadas":[["22 08:05","22 13:21","22 14:20","22 16:22"]],"trab":438.7,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084: ambas as pontas distantes, HE recusada; app/docs/LEIS.md:117-119"},
  {"n":180,"dia":"col592 2026-10-24","estado":"cadastro","jornadas":[["24 07:56","24 12:24","24 13:22","24 16:20"]],"trab":445.7,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084: ambas as pontas distantes, HE recusada; app/docs/LEIS.md:117-119"},
  {"n":181,"dia":"col592 2026-10-28","estado":"cadastro","jornadas":[["28 07:59","28 12:26","28 13:26","28 16:20"]],"trab":441.1,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084: ambas as pontas distantes, HE recusada; app/docs/LEIS.md:117-119"},
  {"n":182,"dia":"col592 2026-10-30","estado":"cadastro","jornadas":[["30 07:57","30 12:26","30 13:25","30 16:25"]],"trab":447.9,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084: ambas as pontas distantes, HE recusada; app/docs/LEIS.md:117-119"},
  {"n":183,"dia":"col592 2026-10-31","estado":"cadastro","jornadas":[["31 05:55","31 12:38","31 13:35","31 14:27"]],"trab":456.3,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084 e L-031: marcos distantes, déficit tolerado, HE recusada; app/docs/LEIS.md:80,118"},
  {"n":184,"dia":"col592 2026-11-09","estado":"cadastro","jornadas":[["09 07:58","09 12:16","09 13:17","09 16:23"]],"trab":443.1,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084: ambas as pontas distantes, HE recusada; app/docs/LEIS.md:117-119"},
  {"n":185,"dia":"col592 2026-11-18","estado":"cadastro","jornadas":[["18 07:58","18 12:55","18 13:54","18 16:23"]],"trab":445.9,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084: ambas as pontas distantes, HE recusada; app/docs/LEIS.md:117-119"},
  {"n":186,"dia":"col592 2026-11-27","estado":"cadastro","jornadas":[["27 08:05","27 12:10","27 13:13","27 16:27"]],"trab":438.4,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084/085: ambas as pontas distantes; app/docs/LEIS.md:118-119"},
  {"n":187,"dia":"col592 2026-11-28","estado":"cadastro","jornadas":[["28 07:56","28 12:17","28 13:16","28 16:22"]],"trab":446.2,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084/085: ambas as pontas distantes; app/docs/LEIS.md:118-119"},
  {"n":188,"dia":"col592 2026-11-30","estado":"cadastro","jornadas":[["30 07:59","30 12:46","30 13:43","30 16:19"]],"trab":442.5,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084/085: ambas as pontas distantes; app/docs/LEIS.md:118-119"},
  {"n":189,"dia":"col592 2026-12-02","estado":"cadastro","jornadas":[["02 07:58","02 12:09","02 13:10","02 16:21"]],"trab":441.8,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084/085: ambas as pontas distantes; app/docs/LEIS.md:118-119"},
  {"n":190,"dia":"col592 2026-12-04","estado":"cadastro","jornadas":[["04 08:00","04 12:22","04 13:23","04 16:23"]],"trab":443.1,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084/085: ambas as pontas distantes; app/docs/LEIS.md:118-119"},
  {"n":191,"dia":"col592 2026-12-05","estado":"cadastro","jornadas":[["05 07:57","05 13:41","05 14:41","05 16:22"]],"trab":445.5,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084/085: ambas as pontas distantes; app/docs/LEIS.md:118-119"},
  {"n":192,"dia":"col592 2026-12-07","estado":"cadastro","jornadas":[["07 08:01","07 12:41","07 13:42","07 16:25"]],"trab":442.7,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084/085: ambas as pontas distantes; app/docs/LEIS.md:118-119"},
  {"n":193,"dia":"col592 2026-12-08","estado":"cadastro","jornadas":[["08 07:58","08 12:26","08 13:22","08 16:24"]],"trab":448.8,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084/085: ambas as pontas distantes; app/docs/LEIS.md:118-119"},
  {"n":194,"dia":"col592 2026-12-11","estado":"cadastro","jornadas":[["11 08:03","11 12:12","11 13:12","11 16:23"]],"trab":440.5,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084/085: ambas as pontas distantes; app/docs/LEIS.md:118-119"},
  {"n":195,"dia":"col592 2026-12-17","estado":"decidido","jornadas":[["17 12:00","17 15:02","17 16:02","18 00:02"]],"trab":501.8,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-097: entrada limitada pelo turno previsto, saída após meia-noite conta; app/docs/PROMPTS.md:2928; app/docs/CORTES.md:927"},
  {"n":196,"dia":"col592 2026-12-21","estado":"decidido","jornadas":[["21 11:58","21 15:15","21 16:13","22 00:02"]],"trab":504.7,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-097: entrada limitada pelo turno previsto, saída após meia-noite conta; app/docs/PROMPTS.md:2928; app/docs/CORTES.md:927"},
  {"n":197,"dia":"col598 2026-12-24","estado":"decidido","jornadas":[["24 14:29","24 18:01"]],"trab":211.2,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Entrada antecipada conta no turno que cruza; saída anterior à pausa; app/docs/CORTES.md:927"},
  {"n":198,"dia":"col599 2026-10-04","estado":"cadastro","jornadas":[["04 11:28","04 17:00","04 18:01","04 23:30"]],"trab":660.8,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084: ambas as pontas distantes, jornada real preservada; app/docs/LEIS.md:118"},
  {"n":199,"dia":"col601 2026-12-22","estado":"decidido","jornadas":[["22 22:54","23 02:02","23 03:02","23 10:50"]],"trab":655.8,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/085: pausa deslocada efetiva, HE recusada; app/docs/LEIS.md:80,119; app/docs/CORTES.md:927"},
  {"n":200,"dia":"col618 2026-10-30","estado":"decidido","jornadas":[["30 07:03","30 12:00","30 13:00","30 17:00"]],"trab":297.4,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-097: janela diurna até 13:00, pausa efetiva; app/docs/LEIS.md:117"},
  {"n":201,"dia":"col627 2026-12-17","estado":"decidido","jornadas":[["17 18:56","18 02:00","18 03:00","18 06:56","18 07:06","18 13:03","18 14:03","18 19:00"]],"trab":1323.1,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Duas pausas válidas, interrupção curta integra trabalhado, HE recusada; app/ponto/turnos.py:478-482; app/docs/PROMPTS.md:2852"},
  {"n":202,"dia":"col634 2026-12-19","estado":"em aberto","jornadas":[["19 20:05","19 21:00","20 03:05"]],"trab":360.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/088: retorno faltante, pausa pré-assinalada, HE recusada; app/docs/LEIS.md:79,122"},
  {"n":203,"dia":"col638 2026-10-01","estado":"cadastro","jornadas":[["01 06:59","01 13:10","01 14:37","01 15:53"]],"trab":447.2,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084: ambas as pontas distantes; app/docs/LEIS.md:118"},
  {"n":204,"dia":"col638 2026-10-19","estado":"em aberto","jornadas":[["19 06:56","19 22:14"]],"trab":450.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/088/097: pausa ausente pré-assinalada, HE pendente; app/docs/LEIS.md:79,117,122"},
  {"n":205,"dia":"col642 2026-12-15","estado":"em aberto","jornadas":[["15 06:29","15 13:06","15 15:57"]],"trab":465.6,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/088: retorno confirmado pelo marco, saída da pausa ausente; app/docs/LEIS.md:79,121-122"},
  {"n":206,"dia":"col642 2026-12-16","estado":"em aberto","jornadas":[["16 06:33","16 15:52"]],"trab":460.6,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/088: pausa ausente pré-assinalada; app/docs/LEIS.md:79,122"},
  {"n":207,"dia":"col642 2026-12-17","estado":"em aberto","jornadas":[["17 06:30","17 17:39"]],"trab":516.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/088/097: pausa ausente pré-assinalada, HE pendente; app/docs/LEIS.md:79,117,122"},
  {"n":208,"dia":"col670 2026-11-22","estado":"em aberto","jornadas":[["22 12:38","22 13:30","22 20:02"]],"trab":420.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/088: retorno faltante, sobreposição da pausa prevista, HE recusada; app/docs/LEIS.md:79,122"},
  {"n":209,"dia":"col707 2026-10-03","estado":"decidido","jornadas":[["03 10:00","03 12:02","03 13:03","03 22:07"]],"trab":666.8,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-085/093: folga trabalhada, jornada real, HE recusada; app/docs/LEIS.md:113,119"},
  {"n":210,"dia":"col709 2026-11-13","estado":"em aberto","jornadas":[["13 07:10","13 17:03"]],"trab":517.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/088: pausa ausente pré-assinalada, HE recusada; app/docs/LEIS.md:79,122"},
  {"n":211,"dia":"col712 2026-12-16","estado":"em aberto","jornadas":[["16 11:01","16 12:04","16 17:04"]],"trab":295.6,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/088: entrada faltante, retorno utilizável, déficit tolerado, HE recusada; app/docs/LEIS.md:80,122"},
  {"n":212,"dia":"col735 2026-11-16","estado":"em aberto","jornadas":[["16 09:44","16 13:27","16 17:04"]],"trab":380.2,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/087/088: retorno faltante, marco confirma saída, pré-assinalação; app/docs/LEIS.md:79,121-122"},
  {"n":213,"dia":"col751 2026-09-21","estado":"decidido","jornadas":[["21 07:58","21 12:00","21 12:58","21 17:01"]],"trab":485.1,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/093: intermitente sem marcos, pausa tolerada; app/docs/LEIS.md:80,113"},
  {"n":214,"dia":"col769 2026-09-08","estado":"cadastro","jornadas":[["08 06:54","08 10:20","08 11:16","08 18:58"]],"trab":667.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084: ambas as pontas distantes, déficit tolerado; app/docs/LEIS.md:80,118"},
  {"n":215,"dia":"col769 2026-09-10","estado":"decidido","jornadas":[["10 07:10","10 10:14","10 11:13","10 19:03"]],"trab":484.9,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-097: entrada limitada a 10:00, pausa efetiva; app/docs/LEIS.md:117"},
  {"n":216,"dia":"col769 2026-09-18","estado":"decidido","jornadas":[["18 07:02","18 10:12","18 11:06","18 19:05"]],"trab":491.3,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-097: entrada limitada a 10:00, déficit da pausa tolerado; app/docs/LEIS.md:80,117"},
  {"n":217,"dia":"col787 2026-12-15","estado":"em aberto","jornadas":[["15 07:43","15 12:40","15 16:45"]],"trab":465.6,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/087/088: retorno faltante, pré-assinalação, saída pelo marco; app/docs/LEIS.md:79,121-122"},
  {"n":218,"dia":"col788 2026-09-24","estado":"em aberto","jornadas":[],"trab":null,"paga":null,"disputada":"24 04:04","mudou":true,"motivo":"A1/L-088: saída disputada por entradas de 23 e 24; app/docs/LEIS.md:122"},
  {"n":219,"dia":"col788 2026-09-25","estado":"em aberto","jornadas":[],"trab":null,"paga":null,"disputada":"25 05:26","mudou":true,"motivo":"A1/L-088: saída disputada entre entradas de 24 e 25; app/docs/LEIS.md:122"},
  {"n":220,"dia":"col788 2026-09-28","estado":"cadastro","jornadas":[["28 07:00","28 12:46","28 13:43","28 15:00"]],"trab":422.4,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084: ambas as pontas distantes, jornada real; app/docs/LEIS.md:118"},
  {"n":221,"dia":"col788 2026-09-30","estado":"em aberto","jornadas":[],"trab":null,"paga":null,"disputada":"30 06:11","mudou":true,"motivo":"A1/L-088: saída disputada entre entradas de 29 e 30; app/docs/LEIS.md:122"},
  {"n":222,"dia":"col788 2026-10-01","estado":"decidido","jornadas":[["01 03:48","01 04:46","01 06:00","01 22:58"]],"trab":1075.5,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/085: folga trabalhada, pausa válida; app/docs/LEIS.md:80,119"},
  {"n":223,"dia":"col788 2026-10-02","estado":"decidido","jornadas":[["02 05:29","02 06:25","02 07:04","02 22:58"]],"trab":480.0,"paga":20.8,"disputada":null,"mudou":true,"motivo":"Teto antigo revogado; marco confirma saída, pausa curta indenizável; app/docs/CORTES.md:3058; app/docs/LEIS.md:80,117"},
  {"n":224,"dia":"col788 2026-10-05","estado":"em aberto","jornadas":[],"trab":null,"paga":null,"disputada":"05 06:29","mudou":true,"motivo":"A1/L-088: saída disputada entre entradas de 04 e 05; app/docs/LEIS.md:122"},
  {"n":225,"dia":"col788 2026-10-12","estado":"em aberto","jornadas":[],"trab":null,"paga":null,"disputada":"12 17:25","mudou":true,"motivo":"A1/L-088: marca pode fechar jornada anterior ou iniciar outra; app/docs/LEIS.md:121-122"},
  {"n":226,"dia":"col788 2026-11-02","estado":"em aberto","jornadas":[],"trab":null,"paga":null,"disputada":"02 04:48","mudou":true,"motivo":"A1/L-088: saída disputada entre entradas consecutivas; app/docs/LEIS.md:122"},
  {"n":227,"dia":"col788 2026-11-09","estado":"em aberto","jornadas":[],"trab":null,"paga":null,"disputada":"09 15:41","mudou":true,"motivo":"A1/L-088: possível fechamento anterior ou entrada seguinte, HE recusada; app/docs/LEIS.md:121-122"},
  {"n":228,"dia":"col788 2026-12-19","estado":"decidido","jornadas":[["19 13:11","19 18:52","19 19:40","19 22:17"]],"trab":346.3,"paga":12.4,"disputada":null,"mudou":false,"motivo":"L-031/097: pausa efetiva deslocada, suprimido indenizado, janela diurna; app/docs/LEIS.md:80,117"},
  {"n":229,"dia":"col788 2026-12-23","estado":"decidido","jornadas":[["23 13:27","23 19:19","23 20:07","23 22:24"]],"trab":351.4,"paga":11.2,"disputada":null,"mudou":true,"motivo":"L-031: pausa deslocada válida resolve caso antes tratado como cadastro, HE recusada; app/docs/CORTES.md:3058"},
  {"n":230,"dia":"col789 2026-09-05","estado":"decidido","jornadas":[["05 07:30","05 14:44","05 15:44","05 15:51"]],"trab":412.1,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-097/115: entrada pelo marco, última marca fecha turno; app/docs/LEIS.md:117,158"},
  {"n":231,"dia":"col789 2026-09-06","estado":"decidido","jornadas":[["06 07:59","06 15:16","06 16:17","06 19:22"]],"trab":439.3,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-097/115: janela diurna, pausa efetiva, saída posicional; app/docs/LEIS.md:117,158"},
  {"n":232,"dia":"col789 2026-09-09","estado":"decidido","jornadas":[["09 07:30","09 14:54","09 15:54","09 16:00"]],"trab":420.8,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-097/132: janela do vínculo vigente no início da jornada; app/docs/LEIS.md:117,155"},
  {"n":233,"dia":"col789 2026-12-07","estado":"decidido","jornadas":[["07 07:30","07 11:26","07 12:26","07 15:50"]],"trab":439.2,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-085/093: folga trabalhada, pausa efetiva; app/docs/LEIS.md:113,119"},
  {"n":234,"dia":"col789 2026-12-18","estado":"decidido","jornadas":[["18 08:00","18 13:59","18 14:59","18 20:20"]],"trab":439.7,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-097: janela diurna das 10:00 às 18:20; app/docs/LEIS.md:117"},
  {"n":235,"dia":"col814 2026-12-24","estado":"decidido","jornadas":[["24 11:58","24 15:55","24 16:53","24 18:13"]],"trab":315.8,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/097: janela diurna, déficit tolerado, HE recusada; app/docs/LEIS.md:80,117"},
  {"n":236,"dia":"col820 2026-08-31","estado":"cadastro","jornadas":[["31 16:01","31 20:07","31 21:07","01 00:01"]],"trab":420.1,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Vínculos sobrepostos; teto de 26h impede fechamento anterior pela saída de 01; app/docs/PROMPTS.md:2852"},
  {"n":237,"dia":"col820 2026-09-01","estado":"cadastro","jornadas":[["01 16:19","01 18:38","01 19:39","02 00:19"]],"trab":420.0,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Jornada real decidida, vigências conflitantes exigem cadastro; L-020/021/085, app/docs/LEIS.md:71-72,119"},
  {"n":238,"dia":"col820 2026-09-06","estado":"cadastro","jornadas":[["06 16:19","06 18:44","06 19:46","07 00:09"]],"trab":408.2,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Vigências sobrepostas tornam folga declarada incerta; L-021/085, app/docs/LEIS.md:72,119"},
  {"n":239,"dia":"col820 2026-10-05","estado":"em aberto","jornadas":[["05 20:14","05 21:22"]],"trab":null,"paga":null,"disputada":"06 00:11","mudou":true,"motivo":"A1/L-088: saída possível ou entrada seguinte, HE recusada; app/docs/LEIS.md:121-122"},
  {"n":240,"dia":"col820 2026-10-20","estado":"em aberto","jornadas":[["20 16:54","20 21:37"]],"trab":null,"paga":null,"disputada":"21 00:15","mudou":true,"motivo":"A1/L-088: além do cadastro conflitante, possível saída ou nova entrada; app/docs/LEIS.md:121-122"},
  {"n":241,"dia":"col820 2026-10-28","estado":"cadastro","jornadas":[["28 19:06","28 23:28"]],"trab":173.7,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Vigências simultâneas, jornada identificável pela célula, HE recusada; app/docs/LEIS.md:71-72,117"},
  {"n":242,"dia":"col829 2026-11-21","estado":"cadastro","jornadas":[["21 06:57","21 12:57","21 14:28","21 16:01"]],"trab":453.1,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084: ambas as pontas distantes, jornada real preservada; app/docs/LEIS.md:118"},
  {"n":243,"dia":"col836 2026-11-06","estado":"decidido","jornadas":[["06 08:20","06 08:25","06 08:38","06 12:00","06 13:03","06 14:36"]],"trab":312.7,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Interrupção de 13 minutos integra trabalhado pelo piso de 15; app/ponto/turnos.py:478-482"},
  {"n":244,"dia":"col840 2026-09-19","estado":"decidido","jornadas":[["19 07:02","19 13:34","19 14:34","19 17:00"]],"trab":180.6,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084/097: uma ponta distante, entrada limitada ao marco; app/docs/LEIS.md:117-118"},
  {"n":245,"dia":"col841 2026-11-13","estado":"decidido","jornadas":[["13 18:52","14 05:02","14 06:53","14 07:05"]],"trab":621.8,"paga":0.0,"disputada":null,"mudou":true,"motivo":"L-031: pausa deslocada válida resolve cadastro anterior, HE recusada; app/docs/CORTES.md:3058"},
  {"n":246,"dia":"col841 2026-11-19","estado":"decidido","jornadas":[["19 18:51","20 01:37","20 02:39","20 06:54"]],"trab":661.5,"paga":0.0,"disputada":null,"mudou":false,"motivo":"A2/L-087: marcos confirmam pausa invertida, HE recusada; app/docs/LEIS.md:121,158"},
  {"n":247,"dia":"col843 2026-11-14","estado":"decidido","jornadas":[["14 18:59","15 03:00","15 04:00","15 07:00"]],"trab":660.1,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-085/097: pontas reais do turno noturno, HE recusada; app/docs/CORTES.md:927"},
  {"n":248,"dia":"col849 2026-10-09","estado":"cadastro","jornadas":[["09 11:00","09 17:00","09 18:04","09 19:00"]],"trab":416.3,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084: ambas as pontas distantes; app/docs/LEIS.md:118"},
  {"n":249,"dia":"col849 2026-12-13","estado":"em aberto","jornadas":[["13 14:00","13 17:06","13 18:00","13 19:17"]],"trab":null,"pa

[truncado em 20000 de 23349 caracteres]

## 28/12 19:31 · sessao 60d1e446d6a5 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: decidido 44 | em aberto 16 | sem lei 0 | cadastro 26 | mudaram 29 | proximo: juntar as partes | onde: app/docs/LEIS.md:119

```json
[
{"n":259,"dia":"col868 2026-11-16","estado":"decidido","jornadas":[["16 19:16","17 03:39","17 04:35","17 06:49"]],"trab":636.8,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/085: pausa tolerada e cauda no dia inicial. app/docs/LEIS.md:80,119"},
{"n":260,"dia":"col868 2026-11-18","estado":"decidido","jornadas":[["18 19:03","19 06:46"]],"trab":643.2,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/032: intervalo pré-assinalado, pontas reais. app/docs/LEIS.md:79-82"},
{"n":261,"dia":"col868 2026-11-22","estado":"decidido","jornadas":[["22 18:58","23 06:49"]],"trab":650.8,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/097: pausa pré-assinalada, HE recusada preserva trabalhado noturno. app/docs/LEIS.md:79,117"},
{"n":262,"dia":"col868 2026-11-24","estado":"decidido","jornadas":[["24 19:06","25 03:30","25 04:33","25 08:04"]],"trab":715.3,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/085: intervalo efetivo integral, cauda no dia inicial. app/docs/LEIS.md:80,119"},
{"n":263,"dia":"col868 2026-11-26","estado":"decidido","jornadas":[["26 19:00","27 07:02"]],"trab":661.6,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/097: pré-assinalação, HE recusada preserva trabalhado noturno. app/docs/LEIS.md:79,117"},
{"n":264,"dia":"col868 2026-11-28","estado":"decidido","jornadas":[["28 19:12","29 07:00"]],"trab":647.7,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/085: pontas fechadas com pausa pré-assinalada. app/docs/LEIS.md:79,119"},
{"n":265,"dia":"col872 2026-09-14","estado":"decidido","jornadas":[["14 09:58","14 13:08","14 14:09","14 18:31"]],"trab":329.9,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-097: entrada computável ao marco diurno, pausa real. app/docs/LEIS.md:80,117"},
{"n":266,"dia":"col876 2026-11-08","estado":"decidido","jornadas":[],"trab":0.0,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Não aprovadas retratadas excluídas, vínculos absorvidos nunca vigentes. L-025/132 app/docs/LEIS.md:76,155 app/colaboradores/services/vinculo.py:275"},
{"n":267,"dia":"col879 2026-09-26","estado":"em aberto","jornadas":[],"trab":null,"paga":null,"disputada":"27 07:07","mudou":true,"motivo":"A1/L-088: início indeterminado, três entradas possíveis e fechamento disputado. app/docs/LEIS.md:121-122"},
{"n":268,"dia":"col879 2026-10-16","estado":"em aberto","jornadas":[["16 19:55","17 00:00","17 01:00","17 05:00"]],"trab":484.6,"paga":0.0,"disputada":null,"mudou":true,"motivo":"L-085/097: autorização do dia 17 não cobre 16. DP redecide 747 minutos. app/docs/CORTES.md:978"},
{"n":269,"dia":"col898 2026-11-30","estado":"decidido","jornadas":[["30 18:33","30 19:29","01 00:31"]],"trab":298.2,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/033: saída fecha, retorno faltante, pausa pré-assinalada. app/docs/LEIS.md:79-83"},
{"n":270,"dia":"col899 2026-09-26","estado":"cadastro","jornadas":[["26 11:00","26 12:59","26 14:01","26 21:00"]],"trab":537.7,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084/115: ambas pontas distantes, última E fecha após pausa. app/docs/LEIS.md:118,158"},
{"n":271,"dia":"col899 2026-11-15","estado":"decidido","jornadas":[["15 10:06","15 13:00","15 14:00","15 20:00"]],"trab":533.5,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-025/097: folga feriada trabalhada, não aprovada retratada anterior excluída. app/docs/LEIS.md:76,117"},
{"n":272,"dia":"col907 2026-09-22","estado":"decidido","jornadas":[["22 18:57","23 01:30","23 02:39","23 07:01"]],"trab":655.8,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/097: pausa integral, HE recusada preserva pontas noturnas. app/docs/LEIS.md:80 app/docs/CORTES.md:927"},
{"n":273,"dia":"col911 2026-09-08","estado":"decidido","jornadas":[["08 09:58","08 12:41","08 13:38","08 22:05"]],"trab":461.2,"paga":12.4,"disputada":null,"mudou":false,"motivo":"L-031/097: déficit 12,4, pontas diurnas limitadas. app/docs/LEIS.md:80,117"},
{"n":274,"dia":"col911 2026-10-22","estado":"decidido","jornadas":[["22 06:56","22 14:00","22 19:20"]],"trab":500.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/087/097: retorno confirmado, E11 excedente, pausa pré-assinalada. app/docs/LEIS.md:79,117,121"},
{"n":275,"dia":"col915 2026-10-11","estado":"em aberto","jornadas":[["11 08:48","11 16:34","11 17:22"]],"trab":null,"paga":11.2,"disputada":null,"mudou":false,"motivo":"L-088: última perna aberta, parcela fechada 114,1, pausa conhecida. app/docs/LEIS.md:80,122"},
{"n":276,"dia":"col915 2026-10-12","estado":"decidido","jornadas":[["12 13:03","12 15:01","12 15:57","12 21:23"]],"trab":347.2,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-085/097: jornada independente, entrada computável 14:40. app/docs/LEIS.md:117,119"},
{"n":277,"dia":"col915 2026-10-15","estado":"cadastro","jornadas":[["15 08:04","15 12:15","15 13:10","15 16:23"]],"trab":444.3,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084: ambas pontas distantes, horas reais. app/docs/LEIS.md:118"},
{"n":278,"dia":"col922 2026-10-12","estado":"em aberto","jornadas":[["12 23:10","13 04:27","13 07:03"]],"trab":null,"paga":null,"disputada":"13 23:07","mudou":true,"motivo":"A1/L-088: S23:07 pode fechar anterior ou iniciar seguinte. app/docs/LEIS.md:121-122"},
{"n":279,"dia":"col922 2026-10-25","estado":"em aberto","jornadas":[["25 23:06","26 03:20","26 07:00"]],"trab":null,"paga":null,"disputada":"26 23:10","mudou":true,"motivo":"A1/L-088: S23:10 pode fechar anterior ou iniciar seguinte. app/docs/LEIS.md:121-122"},
{"n":280,"dia":"col922 2026-11-04","estado":"decidido","jornadas":[["04 23:11","05 04:00","05 06:49"]],"trab":397.8,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/033/087: retorno reconhecido pelo marco, pausa pré-assinalada. app/docs/LEIS.md:79-83,121"},
{"n":281,"dia":"col922 2026-11-07","estado":"decidido","jornadas":[["07 23:22","08 04:00","08 07:01"]],"trab":398.7,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-032: pausa incompleta pré-assinalada, HE recusada. app/docs/LEIS.md:79-82,117"},
{"n":282,"dia":"col922 2026-11-10","estado":"decidido","jornadas":[["10 23:07","11 04:00","11 06:56"]],"trab":409.6,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/085: jornada noturna com pausa incompleta pré-assinalada. app/docs/LEIS.md:79,119"},
{"n":283,"dia":"col922 2026-11-26","estado":"decidido","jornadas":[["26 23:03","27 04:00","27 07:06"]],"trab":422.7,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/097: pausa pré-assinalada, saída real conta apesar da HE recusada. app/docs/LEIS.md:79,117"},
{"n":284,"dia":"col922 2026-12-18","estado":"em aberto","jornadas":[["18 23:51","19 05:16","19 06:16","19 09:23"]],"trab":null,"paga":null,"disputada":"18 09:24","mudou":true,"motivo":"A1/L-088: saída matinal disputa duas jornadas possíveis, noturno definido. app/docs/LEIS.md:119,122"},
{"n":285,"dia":"col922 2026-12-19","estado":"decidido","jornadas":[],"trab":0.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-085: madrugada pertence à jornada iniciada dia 18. app/docs/LEIS.md:119"},
{"n":286,"dia":"col922 2026-12-20","estado":"decidido","jornadas":[["20 23:36","21 06:05","21 07:05","21 09:21"]],"trab":525.2,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/085: pausa real tolerada, jornada única. app/docs/LEIS.md:80,119"},
{"n":287,"dia":"col922 2026-12-23","estado":"decidido","jornadas":[["23 23:40","24 06:34","24 07:36","24 09:25"]],"trab":522.7,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/085: pausa cumprida, cauda pertence ao início. app/docs/LEIS.md:80,119"},
{"n":288,"dia":"col922 2026-12-25","estado":"em aberto","jornadas":[["25 06:42","25 07:40","25 09:23"]],"trab":null,"paga":null,"disputada":"25 23:36","mudou":true,"motivo":"A1/L-088: saída proposta coincide com entrada de outro turno. app/docs/LEIS.md:121-122"},
{"n":289,"dia":"col923 2026-09-18","estado":"decidido","jornadas":[["18 23:19","19 04:04","19 04:59","19 09:20"]],"trab":544.6,"paga":0.0,"disputada":null,"mudou":false,"motivo":"A2/L-087: marcos confirmam pausa invertida, L-115 fecha pela posição. app/docs/LEIS.md:121,158"},
{"n":290,"dia":"col923 2026-12-16","estado":"cadastro","jornadas":[["16 19:34","17 00:00","17 01:03","17 06:42"]],"trab":605.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Marcos reais divergentes, L-085 e entrada noturna real. app/docs/LEIS.md:119 app/docs/CORTES.md:927"},
{"n":291,"dia":"col923 2026-12-17","estado":"cadastro","jornadas":[["17 19:33","18 00:00","18 00:59","18 05:01"]],"trab":508.6,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Marcos reais divergentes, L-031/085, pausa tolerada. app/docs/LEIS.md:80,119 app/docs/CORTES.md:927"},
{"n":292,"dia":"col923 2026-12-18","estado":"cadastro","jornadas":[["18 19:32","19 00:07","19 01:29","19 05:10"]],"trab":494.8,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Marcos reais divergentes, L-031/085, pausa efetiva. app/docs/LEIS.md:80,119 app/docs/CORTES.md:927"},
{"n":293,"dia":"col923 2026-12-19","estado":"decidido","jornadas":[["19 19:25","20 01:15","20 02:14","20 05:07"]],"trab":523.7,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/085: pausa tolerada e entrada noturna real. app/docs/LEIS.md:80,119 app/docs/CORTES.md:927"},
{"n":294,"dia":"col923 2026-12-24","estado":"decidido","jornadas":[["24 19:34","25 01:01","25 02:00","25 05:06"]],"trab":513.3,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-085: novo turno, pausa tolerada, entrada antecipada conta. app/docs/LEIS.md:80,119 app/docs/CORTES.md:927"},
{"n":295,"dia":"col923 2026-12-26","estado":"decidido","jornadas":[["26 19:26","27 02:01","27 04:29","27 05:01"]],"trab":427.2,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/085: pausa real de 148,5 minutos, entrada noturna conta. app/docs/LEIS.md:80,119 app/docs/CORTES.md:927"},
{"n":296,"dia":"col924 2026-09-03","estado":"cadastro","jornadas":[["03 13:01","03 15:56","03 16:57","03 21:24"]],"trab":441.8,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-020: células ausentes, tempo observável pelos pares. app/docs/LEIS.md:71,80,119"},
{"n":297,"dia":"col924 2026-09-14","estado":"cadastro","jornadas":[],"trab":null,"paga":null,"disputada":null,"mudou":false,"motivo":"L-020/085: células ausentes, início da sequência atravessando a virada indeterminado. app/docs/LEIS.md:71,119"},
{"n":298,"dia":"col924 2026-09-15","estado":"cadastro","jornadas":[["15 13:14","15 16:09","15 17:08","15 21:19"]],"trab":425.9,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-020: células ausentes, jornada real pelos pares. app/docs/LEIS.md:71,80,119"},
{"n":299,"dia":"col924 2026-10-08","estado":"decidido","jornadas":[["08 12:01","08 15:20","08 16:20","08 22:20"]],"trab":399.9,"paga":0.0,"disputada":null,"mudou":true,"motivo":"L-097: entrada diurna computável às 14:40, contra 559 minutos anteriores. app/docs/LEIS.md:117"},
{"n":300,"dia":"col926 2026-09-05","estado":"decidido","jornadas":[["05 11:01","05 12:06","05 12:59","05 20:01"]],"trab":488.1,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/085: folga trabalhada com pausa de 52 minutos tolerada. app/docs/LEIS.md:80,119"},
{"n":301,"dia":"col926 2026-10-22","estado":"decidido","jornadas":[["22 08:01","22 12:02","22 14:01","22 18:06"]],"trab":307.3,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-097: entrada diurna computável às 11:00, pausa real. app/docs/LEIS.md:80,117"},
{"n":302,"dia":"col926 2026-12-23","estado":"decidido","jornadas":[["23 07:59","23 12:00","23 13:01","23 17:03"]],"trab":302.8,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-097: entrada diurna computável às 11:00, pausa real. app/docs/LEIS.md:80,117"},
{"n":303,"dia":"col934 2026-10-16","estado":"em aberto","jornadas":[["16 06:59","16 14:00","16 14:59"]],"trab":null,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Total antigo era parcial, falta saída após retorno. L-088/031 app/docs/LEIS.md:122,80"},
{"n":304,"dia":"col940 2026-12-21","estado":"em aberto","jornadas":[["21 12:00","21 13:00","21 14:54"]],"trab":null,"paga":0.0,"disputada":null,"mudou":true,"motivo":"114 minutos eram trecho parcial, falta entrada. L-088 app/docs/LEIS.md:122"},
{"n":305,"dia":"col941 2026-10-01","estado":"cadastro","jornadas":[["01 07:42","01 14:09","01 15:11","01 17:00"]],"trab":494.7,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Marcos reais da pausa divergentes, pausa efetiva integral. L-031/085 app/docs/LEIS.md:80,119"},
{"n":306,"dia":"col944 2026-09-27","estado":"cadastro","jornadas":[["27 06:57","27 12:31","27 13:31","27 15:10"]],"trab":433.5,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Ambas pontas distantes, horas reais preservadas. L-084 app/docs/LEIS.md:118"},
{"n":307,"dia":"col944 2026-10-25","estado":"cadastro","jornadas":[["25 06:50","25 12:02","25 13:01","25 15:03"]],"trab":433.4,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Ambas pontas distantes, HE recusada não altera jornada real incompatível. L-084 app/docs/LEIS.md:118"},
{"n":308,"dia":"col944 2026-10-27","estado":"cadastro","jornadas":[["27 07:11","27 12:54","27 13:54","27 15:21"]],"trab":430.1,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Vão separa jornadas, ambas pontas distantes. app/docs/PROMPTS.md:2852 L-084 app/docs/LEIS.md:118"},
{"n":309,"dia":"col945 2026-10-22","estado":"decidido","jornadas":[["22 08:13","22 16:18"]],"trab":424.5,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Marcos confirmam saída invertida, pausa pré-assinalada. L-087/032 app/docs/LEIS.md:121,82"},
{"n":310,"dia":"col946 2026-10-06","estado":"cadastro","jornadas":[["06 12:57","06 17:36","06 18:47","06 21:23"]],"trab":435.3,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Marcos reais da pausa divergentes, duração batida cumprida. L-031/085 app/docs/LEIS.md:80,119"},
{"n":311,"dia":"col947 2026-12-05","estado":"decidido","jornadas":[["05 08:00","05 12:00","05 19:01"]],"trab":601.6,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Marco confirma saída invertida, retorno faltante, pausa pré-assinalada. L-087/032/033 app/docs/LEIS.md:121,82,83"},
{"n":312,"dia":"col949 2026-11-03","estado":"em aberto","jornadas":[["03 13:13","03 14:09","03 18:01"]],"trab":null,"paga":null,"disputada":"03 14:09","mudou":true,"motivo":"Vínculo anterior absorvido, entrada e papéis incertos. app/colaboradores/services/vinculo.py:275-284 L-088 app/docs/LEIS.md:122"},
{"n":313,"dia":"col962 2026-09-27","estado":"cadastro","jornadas":[["27 07:18","27 12:50","27 13:51","27 15:23"]],"trab":423.7,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Vão separa jornadas, ambas pontas distantes. app/docs/PROMPTS.md:2852 L-084 app/docs/LEIS.md:118"},
{"n":314,"dia":"col962 2026-11-22","estado":"cadastro","jornadas":[["22 07:53","22 13:01","22 14:00","22 15:28"]],"trab":395.0,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Vão separa jornadas, ambas pontas distantes. app/docs/PROMPTS.md:2852 L-084 app/docs/LEIS.md:118"},
{"n":315,"dia":"col962 2026-12-06","estado":"cadastro","jornadas":[["06 07:55","06 13:04","06 14:06","06 15:20"]],"trab":382.8,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Vão separa jornadas, ambas pontas distantes. app/docs/PROMPTS.md:2852 L-084 app/docs/LEIS.md:118"},
{"n":316,"dia":"col967 2026-10-01","estado":"decidido","jornadas":[["01 11:59","01 15:29","01 16:28","01 20:36"]],"trab":298.3,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Jornada diurna, entrada computável pelo marco, pausa tolerada. L-097/031 app/docs/LEIS.md:117,80"},
{"n":317,"dia":"col967 2026-10-07","estado":"decidido","jornadas":[["07 12:00","07 15:44","07 16:48","07 20:30"]],"trab":286.4,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Jornada diurna, entrada computável pelo marco, pausa integral. L-097/031 app/docs/LEIS.md:117,80"},
{"n":318,"dia":"col968 2026-12-20","estado":"decidido","jornadas":[["20 06:58","20 13:00","20 14:00","20 19:00"]],"trab":660.3,"paga":0.0,"disputada":null,"mudou":true,"motivo":"HE recusada, entrada diurna computável às 07:00, pausa efetiva. L-097 app/docs/LEIS.md:117"},
{"n":319,"dia":"col975 2026-11-01","estado":"decidido","jornadas":[["01 06:14","01 12:12","01 13:15","01 18:01"]],"trab":644.5,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Intermitente sem marcos, jornada real e pausa integral. L-085/031 app/docs/LEIS.md:119,80"},
{"n":320,"dia":"col986 2026-12-18","estado":"decidido","jornadas":[["18 13:59","18 15:01","18 23:00"]],"trab":420.5,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Pausa pré-assinalada, saída diurna computável até marco, HE pendente. app/docs/LEIS.md:82,117 app/docs/CORTES.md:927"},
{"n":321,"dia":"col988 2026-10-15","estado":"em aberto","jornadas":[["15 03:00","15 11:09","15 12:00"]],"trab":null,"paga":null,"disputada":"15 12:00","mudou":true,"motivo":"A1: fechamento e papel das saídas sem confirmação. L-087/088 app/docs/LEIS.md:121,122"},
{"n":322,"dia":"col988 2026-10-16","estado":"em aberto","jornadas":[["16 15:38","16 19:06","16 20:03","16 23:51"]],"trab":null,"paga":null,"disputada":"17 12:00","mudou":true,"motivo":"A1/A2: saída disputada e possível pausa invertida sem confirmação. L-087/088 app/docs/LEIS.md:121,122"},
{"n":323,"dia":"col988 2026-10-17","estado":"em aberto","jornadas":[["17 15:39","17 18:55","17 19:52"]],"trab":null,"paga":0.0,"disputada":"17 22:48","mudou":true,"motivo":"A1: última E pode fechar jornada ou iniciar outra, fechamento seguinte possível. L-088 app/docs/LEIS.md:122"},
{"n":324,"dia":"col988 2026-10-25","estado":"decidido","jornadas":[["25 08:54","25 15:14","25 16:15","25 18:46"]],"trab":529.8,"paga":0.0,"disputada":null,"mudou":true,"motivo":"HE autorizada, segundos reais dão 529,8 minutos, antes 531. L-097/031 app/docs/LEIS.md:117,80"},
{"n":325,"dia":"col988 2026-10-29","estado":"em aberto","jornadas":[["29 13:25","29 18:01","29 18:45"]],"trab":null,"paga":16.1,"disputada":"29 22:46","mudou":true,"motivo":"A1: última E disputada, pode iniciar jornada fechada no dia seguinte. HE pendente. app/docs/LEIS.md:80,122"},
{"n":326,"dia":"col988 2026-11-09","estado":"cadastro","jornadas":[["09 08:40","09 12:18","09 13:22","09 18:40"]],"trab":535.8,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084: ambas pontas distantes, jornada real e HE autorizada. app/docs/LEIS.md:118"},
{"n":327,"dia":"col988 2026-11-13","estado":"cadastro","jornadas":[["13 09:02","13 14:20","13 15:07","13 18:52"]],"trab":543.1,"paga":13.5,"disputada":null,"mudou":false,"motivo":"L-084/031: ambas pontas distantes, déficit integral indenizável, HE autorizada. app/docs/LEIS.md:80,118"},
{"n":328,"dia":"col988 2026-11-21","estado":"cadastro","jornadas":[["21 07:46","21 11:03","21 11:58","21 18:59"]],"trab":618.4,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084/031: ambas pontas distantes, pausa tolerada, HE autorizada. app/docs/LEIS.md:80,118"},
{"n":329,"dia":"col988 2026-11-24","estado":"cadastro","jornadas":[["24 08:50","24 14:03","24 15:00","24 18:54"]],"trab":548.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084/031: ambas pontas distantes, pausa tolerada. app/docs/LEIS.md:80,118"},
{"n":330,"dia":"col988 2026-11-26","estado":"cadastro","jornadas":[["26 09:28","26 14:02","26 15:04","26 16:53"]],"trab":383.8,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084/085: escala incompatível com jornada diurna real. app/docs/LEIS.md:118,119"},
{"n":331,"dia":"col988 2026-12-17","estado":"decidido","jornadas":[["17 13:31","17 16:00","17 16:59","17 22:47"]],"trab":497.2,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-085/031: folga trabalhada após troca de vínculo, pausa tolerada. app/docs/LEIS.md:80,119,155"},
{"n":332,"dia":"col988 2026-12-23","estado":"decidido","jornadas":[["23 17:46","23 23:15","24 00:09","24 05:58"]],"trab":678.5,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Teto provisório virou aviso, folga trabalhada reúne ambas pernas. app/docs/CORTES.md:922,

[truncado em 20000 de 23977 caracteres]

## 28/12 19:31 · sessao 838b7a01e7f0 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: decidido 49 | em aberto 22 | sem lei 1 | cadastro 14 | mudaram 20 | proximo: juntar as partes | onde: app/docs/LEIS.md:119

```json
[
  {"n":1,"dia":"col060 2026-11-02","estado":"cadastro","jornadas":[["02 10:05","02 15:20","02 16:20","02 22:01"]],"trab":655.9,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-084: ambas pontas distantes; dois períodos trabalhados. app/docs/LEIS.md:118"},
  {"n":2,"dia":"col080 2026-09-27","estado":"decidido","jornadas":[["27 18:53","28 06:54"]],"trab":720.9,"paga":60.0,"disputada":null,"mudou":false,"motivo":"L-031: pausa indenizável ausente; pontas reais. app/docs/LEIS.md:79; app/docs/CORTES.md:927"},
  {"n":3,"dia":"col081 2026-11-24","estado":"decidido","jornadas":[["24 15:57","24 18:33","24 19:34","24 23:59"]],"trab":420.6,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Entrada antecipada integra turno que cruza meia-noite. app/docs/CORTES.md:927"},
  {"n":4,"dia":"col082 2026-10-12","estado":"cadastro","jornadas":[["12 06:58","12 13:30","12 14:30","12 15:51"]],"trab":472.6,"paga":0.0,"disputada":null,"mudou":true,"motivo":"L-084: ambas pontas distantes exigem classificação cadastro. app/docs/LEIS.md:118"},
  {"n":5,"dia":"col082 2026-10-14","estado":"cadastro","jornadas":[["14 07:06","14 13:37","14 15:01","14 16:00"]],"trab":450.8,"paga":0.0,"disputada":null,"mudou":true,"motivo":"L-084: ambas pontas distantes exigem classificação cadastro. app/docs/LEIS.md:118"},
  {"n":6,"dia":"col082 2026-10-27","estado":"cadastro","jornadas":[["27 06:56","27 13:03","27 14:31","27 15:50"]],"trab":446.5,"paga":0.0,"disputada":null,"mudou":true,"motivo":"L-084: ambas pontas distantes exigem classificação cadastro. app/docs/LEIS.md:118"},
  {"n":7,"dia":"col087 2026-09-27","estado":"decidido","jornadas":[["27 10:16","27 14:01","27 15:00","27 18:23"]],"trab":423.8,"paga":10.7,"disputada":null,"mudou":false,"motivo":"L-031/L-097: saída limitada ao marco; supressão superior a dez minutos. app/docs/LEIS.md:80,117"},
  {"n":8,"dia":"col087 2026-10-19","estado":"decidido","jornadas":[["19 13:00","19 15:00","19 15:59","19 21:11"]],"trab":372.9,"paga":11.6,"disputada":null,"mudou":false,"motivo":"L-097: entrada computável às 14h; pausa suprimida indenizável. app/docs/LEIS.md:80,117"},
  {"n":9,"dia":"col087 2026-10-25","estado":"decidido","jornadas":[["25 10:23","25 13:56","25 14:57","25 18:16"]],"trab":410.7,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031: supressão dentro da tolerância; conta pelos segundos fornecidos. app/docs/LEIS.md:80"},
  {"n":10,"dia":"col087 2026-10-28","estado":"decidido","jornadas":[["28 12:48","28 15:05","28 16:04","28 21:10"]],"trab":371.1,"paga":10.9,"disputada":null,"mudou":false,"motivo":"L-097: entrada computável às 14h; supressão indenizável. app/docs/LEIS.md:80,117"},
  {"n":11,"dia":"col087 2026-11-20","estado":"decidido","jornadas":[["20 10:56","20 15:04","20 16:01","20 19:27"]],"trab":454.8,"paga":13.2,"disputada":null,"mudou":false,"motivo":"L-097: feriado trabalhado; L-031 indeniza déficit da pausa. app/docs/LEIS.md:80,117"},
  {"n":12,"dia":"col087 2026-12-11","estado":"decidido","jornadas":[["11 10:55","11 14:03","11 15:01","11 19:22"]],"trab":265.1,"paga":12.6,"disputada":null,"mudou":false,"motivo":"L-097 limita entrada ao marco; L-031 indeniza supressão. app/docs/LEIS.md:80,117"},
  {"n":13,"dia":"col087 2026-12-18","estado":"decidido","jornadas":[["18 10:57","18 15:04","18 16:04","18 19:27"]],"trab":449.9,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-093: folga trabalhada; pausa dentro da tolerância. app/docs/LEIS.md:80,113"},
  {"n":14,"dia":"col087 2026-12-26","estado":"decidido","jornadas":[["26 10:57","26 15:02","26 16:00","26 20:46"]],"trab":347.9,"paga":11.8,"disputada":null,"mudou":false,"motivo":"L-097 limita entrada às 14h; L-031 indeniza supressão. app/docs/LEIS.md:80,117"},
  {"n":15,"dia":"col1010 2026-11-05","estado":"decidido","jornadas":[["05 17:58","06 00:42","06 01:43","06 06:26"]],"trab":687.2,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-025 exclui retratada não aprovada; L-085 atribui madrugada anterior à véspera. app/docs/LEIS.md:76,119"},
  {"n":16,"dia":"col1026 2026-11-11","estado":"decidido","jornadas":[["11 14:47","11 18:00","11 19:00","11 22:50"]],"trab":422.3,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-093: folga trabalhada com pausa praticamente integral. app/docs/LEIS.md:80,113"},
  {"n":17,"dia":"col1051 2026-12-09","estado":"em aberto","jornadas":[["09 11:52","09 13:12","09 17:05"]],"trab":233.5,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-088: entrada esquecida; somente período após retorno comprovado. app/docs/LEIS.md:122,652"},
  {"n":18,"dia":"col1052 2026-11-27","estado":"em aberto","jornadas":[["27 21:00"]],"trab":null,"paga":null,"disputada":"28 05:03","mudou":true,"motivo":"A1/L-088: saída pode fechar duas entradas; folga sem marcos. app/docs/LEIS.md:122"},
  {"n":19,"dia":"col1066 2026-12-19","estado":"decidido","jornadas":[["19 17:57","19 20:39"]],"trab":162.1,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Separador de plantão de oito horas; jornada curta sem pausa. app/docs/PROMPTS.md:2852; app/docs/CORTES.md:920"},
  {"n":20,"dia":"col1069 2026-12-08","estado":"cadastro","jornadas":[["08 18:04","08 23:54","09 01:05","09 05:58"]],"trab":642.4,"paga":0.0,"disputada":null,"mudou":true,"motivo":"L-084: marcos deslocados; separador de plantão mantém retorno na jornada. app/docs/LEIS.md:118; app/docs/PROMPTS.md:2852"},
  {"n":21,"dia":"col1069 2026-12-09","estado":"cadastro","jornadas":[],"trab":0.0,"paga":0.0,"disputada":null,"mudou":true,"motivo":"L-085: retorno pertence ao plantão anterior; cadastro daquele plantão divergente. app/docs/LEIS.md:118,119"},
  {"n":22,"dia":"col1069 2026-12-21","estado":"decidido","jornadas":[["21 12:20","21 19:50","21 20:59","21 23:55"]],"trab":625.3,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-093: folga trabalhada; pausa integral. app/docs/LEIS.md:80,113"},
  {"n":23,"dia":"col107 2026-10-06","estado":"cadastro","jornadas":[["06 06:59","06 12:57","06 14:29","06 15:52"]],"trab":440.2,"paga":0.0,"disputada":null,"mudou":true,"motivo":"L-084: ambas pontas distantes exigem classificação cadastro. app/docs/LEIS.md:118"},
  {"n":24,"dia":"col1074 2026-12-09","estado":"em aberto","jornadas":[["09 09:46","09 14:40","09 19:00"]],"trab":300.2,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-032/L-088: pausa pré-assinalada de 70 minutos; retorno faltante. app/docs/LEIS.md:82,122"},
  {"n":25,"dia":"col1100 2026-12-24","estado":"decidido","jornadas":[["24 09:24","24 14:01","24 15:01","24 17:07"]],"trab":402.6,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-115: última marca encerra jornada após pausa fechada. app/docs/LEIS.md:158"},
  {"n":26,"dia":"col1102 2026-12-18","estado":"cadastro","jornadas":[["18 10:35","18 10:41"],["18 18:56","19 00:00","19 01:00","19 06:55"]],"trab":664.0,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Separador de oito horas; par curto preservado; marcos divergentes. app/docs/PROMPTS.md:2852; app/docs/LEIS.md:78,118"},
  {"n":27,"dia":"col1102 2026-12-19","estado":"cadastro","jornadas":[],"trab":0.0,"paga":0.0,"disputada":null,"mudou":true,"motivo":"L-085: retorno pertence ao plantão anterior apesar dos marcos divergentes. app/docs/LEIS.md:118,119"},
  {"n":28,"dia":"col1102 2026-12-20","estado":"cadastro","jornadas":[["20 18:57","21 01:01","21 02:01","21 06:51"]],"trab":654.7,"paga":0.0,"disputada":null,"mudou":true,"motivo":"L-084: marcos divergentes; pausa permanece na jornada iniciada dia 20. app/docs/LEIS.md:118,119"},
  {"n":29,"dia":"col1102 2026-12-22","estado":"cadastro","jornadas":[["22 18:55","23 00:00","23 01:01","23 06:50"]],"trab":653.8,"paga":0.0,"disputada":null,"mudou":true,"motivo":"L-084: marcos divergentes; pausa permanece na jornada iniciada dia 22. app/docs/LEIS.md:118,119"},
  {"n":30,"dia":"col1102 2026-12-26","estado":"cadastro","jornadas":[["26 18:52","27 00:01","27 01:00","27 06:55"]],"trab":665.3,"paga":0.0,"disputada":null,"mudou":true,"motivo":"L-084: ambas pontas distantes; duração de pausa cadastrada zero. app/docs/LEIS.md:80,118"},
  {"n":31,"dia":"col1105 2026-12-18","estado":"em aberto","jornadas":[["18 17:57"]],"trab":null,"paga":null,"disputada":null,"mudou":false,"motivo":"L-085/L-088: madrugada anterior pertence à véspera; saída faltante. app/docs/LEIS.md:119,122"},
  {"n":32,"dia":"col1105 2026-12-23","estado":"decidido","jornadas":[["23 17:54","24 02:06","24 03:04","24 06:03"]],"trab":672.3,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Entrada antecipada computável; supressão tolerada. app/docs/CORTES.md:927; app/docs/LEIS.md:80"},
  {"n":33,"dia":"col1105 2026-12-25","estado":"decidido","jornadas":[["25 17:54","26 01:54","26 03:03","26 06:04"]],"trab":660.3,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-085: jornada noturna integral com pausa cumprida. app/docs/LEIS.md:119; app/docs/CORTES.md:927"},
  {"n":34,"dia":"col1109 2026-12-21","estado":"decidido","jornadas":[],"trab":0.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-085: marcas matinais pertencem à jornada anterior; papel da pausa anterior em aberto. app/docs/LEIS.md:119,121"},
  {"n":35,"dia":"col114 2026-11-04","estado":"decidido","jornadas":[["04 12:50","04 17:00","04 18:00","04 21:11"]],"trab":268.4,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-097: saída computável até 18:20; pausa real. app/docs/LEIS.md:82,117"},
  {"n":36,"dia":"col118 2026-12-09","estado":"em aberto","jornadas":[["09 12:01","09 14:40","09 18:27"]],"trab":226.4,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-088: entrada faltante; período fechado após retorno comprovado. app/docs/LEIS.md:122,652"},
  {"n":37,"dia":"col121 2026-11-03","estado":"em aberto","jornadas":[["03 18:58","04 00:52","04 01:55"]],"trab":354.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-088: última saída faltante; primeiro período comprovado. app/docs/LEIS.md:122"},
  {"n":38,"dia":"col125 2026-11-05","estado":"decidido","jornadas":[["05 18:58","06 06:58"]],"trab":719.7,"paga":60.0,"disputada":null,"mudou":false,"motivo":"L-031: pausa indenizável ausente; entrada real. app/docs/LEIS.md:79; app/docs/CORTES.md:927"},
  {"n":39,"dia":"col129 2026-09-07","estado":"decidido","jornadas":[["07 17:30","08 06:30"]],"trab":779.5,"paga":60.0,"disputada":null,"mudou":false,"motivo":"L-085/L-031: jornada única noturna; pausa indenizável ausente. app/docs/LEIS.md:79,119"},
  {"n":40,"dia":"col129 2026-10-11","estado":"decidido","jornadas":[["11 17:31","12 06:31"]],"trab":780.1,"paga":60.0,"disputada":null,"mudou":false,"motivo":"TETO-VIRA-AVISO: jornada única; pausa indenizável ausente. app/docs/CORTES.md:922; app/docs/LEIS.md:79"},
  {"n":41,"dia":"col129 2026-10-25","estado":"decidido","jornadas":[["25 17:30","26 06:30"]],"trab":780.3,"paga":60.0,"disputada":null,"mudou":false,"motivo":"TETO-VIRA-AVISO: jornada única; pausa indenizável ausente. app/docs/CORTES.md:922; app/docs/LEIS.md:79"},
  {"n":42,"dia":"col129 2026-11-01","estado":"decidido","jornadas":[["01 17:30","02 06:30"]],"trab":780.0,"paga":60.0,"disputada":null,"mudou":false,"motivo":"TETO-VIRA-AVISO: jornada única; pausa indenizável ausente. app/docs/CORTES.md:922; app/docs/LEIS.md:79"},
  {"n":43,"dia":"col129 2026-11-02","estado":"decidido","jornadas":[["02 17:31","03 06:30"]],"trab":779.0,"paga":60.0,"disputada":null,"mudou":false,"motivo":"TETO-VIRA-AVISO: jornada única; pausa indenizável ausente. app/docs/CORTES.md:922; app/docs/LEIS.md:79"},
  {"n":44,"dia":"col129 2026-11-08","estado":"decidido","jornadas":[["08 17:30","09 06:30"]],"trab":780.3,"paga":60.0,"disputada":null,"mudou":false,"motivo":"TETO-VIRA-AVISO: jornada única; pausa indenizável ausente. app/docs/CORTES.md:922; app/docs/LEIS.md:79"},
  {"n":45,"dia":"col129 2026-11-15","estado":"decidido","jornadas":[["15 17:30","16 06:30"]],"trab":780.0,"paga":60.0,"disputada":null,"mudou":false,"motivo":"TETO-VIRA-AVISO: jornada única; pausa indenizável ausente. app/docs/CORTES.md:922; app/docs/LEIS.md:79"},
  {"n":46,"dia":"col129 2026-11-29","estado":"decidido","jornadas":[["29 17:32","30 06:32"]],"trab":780.0,"paga":60.0,"disputada":null,"mudou":false,"motivo":"TETO-VIRA-AVISO: jornada única; pausa indenizável ausente. app/docs/CORTES.md:922; app/docs/LEIS.md:79"},
  {"n":47,"dia":"col130 2026-10-29","estado":"em aberto","jornadas":[["29 18:56","30 00:33","30 01:31","30 07:06"]],"trab":null,"paga":null,"disputada":"30 00:33","mudou":true,"motivo":"A2/L-087: pausa invertida fora do envelope dos marcos; ata [nao verificado]. app/docs/LEIS.md:121,158"},
  {"n":48,"dia":"col130 2026-11-18","estado":"em aberto","jornadas":[["18 18:55","19 00:30","19 07:04"]],"trab":669.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-032/L-088: retorno faltante; desconto pré-assinalado de 60 minutos. app/docs/LEIS.md:82,122"},
  {"n":49,"dia":"col130 2026-12-16","estado":"em aberto","jornadas":[["16 18:57","17 01:05","17 07:03"]],"trab":665.9,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-032/L-088: retorno faltante; desconto pré-assinalado de 60 minutos. app/docs/LEIS.md:82,122"},
  {"n":50,"dia":"col152 2026-12-27","estado":"decidido","jornadas":[["27 07:26","27 13:02","27 14:00","27 16:25"]],"trab":480.7,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-093: folga trabalhada; pausa dentro da tolerância. app/docs/LEIS.md:80,113"},
  {"n":51,"dia":"col155 2026-10-04","estado":"decidido","jornadas":[["04 17:29","05 06:31"]],"trab":782.3,"paga":60.0,"disputada":null,"mudou":false,"motivo":"TETO-VIRA-AVISO: jornada única; pausa indenizável ausente. app/docs/CORTES.md:922; app/docs/LEIS.md:79"},
  {"n":52,"dia":"col155 2026-10-18","estado":"decidido","jornadas":[["18 17:29","19 06:33"]],"trab":784.0,"paga":60.0,"disputada":null,"mudou":false,"motivo":"TETO-VIRA-AVISO: jornada única; pausa indenizável ausente. app/docs/CORTES.md:922; app/docs/LEIS.md:79"},
  {"n":53,"dia":"col155 2026-10-25","estado":"decidido","jornadas":[["25 17:28","26 06:29"]],"trab":781.0,"paga":60.0,"disputada":null,"mudou":false,"motivo":"TETO-VIRA-AVISO: jornada única; pausa indenizável ausente. app/docs/CORTES.md:922; app/docs/LEIS.md:79"},
  {"n":54,"dia":"col155 2026-11-01","estado":"decidido","jornadas":[["01 17:29","02 06:31"]],"trab":781.7,"paga":60.0,"disputada":null,"mudou":false,"motivo":"TETO-VIRA-AVISO: jornada única; pausa indenizável ausente. app/docs/CORTES.md:922; app/docs/LEIS.md:79"},
  {"n":55,"dia":"col155 2026-11-15","estado":"decidido","jornadas":[["15 17:29","16 06:32"]],"trab":782.8,"paga":60.0,"disputada":null,"mudou":false,"motivo":"TETO-VIRA-AVISO: jornada única; pausa indenizável ausente. app/docs/CORTES.md:922; app/docs/LEIS.md:79"},
  {"n":56,"dia":"col155 2026-11-22","estado":"decidido","jornadas":[["22 17:30","23 06:28"]],"trab":778.8,"paga":60.0,"disputada":null,"mudou":false,"motivo":"TETO-VIRA-AVISO: jornada única; pausa indenizável ausente. app/docs/CORTES.md:922; app/docs/LEIS.md:79"},
  {"n":57,"dia":"col155 2026-11-29","estado":"decidido","jornadas":[["29 17:28","30 06:29"]],"trab":780.1,"paga":60.0,"disputada":null,"mudou":false,"motivo":"TETO-VIRA-AVISO: jornada única; pausa indenizável ausente. app/docs/CORTES.md:922; app/docs/LEIS.md:79"},
  {"n":58,"dia":"col173 2026-11-02","estado":"em aberto","jornadas":[["02 18:49","03 06:51"]],"trab":662.2,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Marca indenizável sem trilha conforme leitura fornecida; pausa descontada, pergunta aberta. app/docs/CORTES.md:984"},
  {"n":59,"dia":"col174 2026-10-24","estado":"em aberto","jornadas":[["25 02:32","25 03:31","25 04:57"]],"trab":null,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-088: entrada esquecida; limpeza pelo DP [nao verificado]. app/docs/LEIS.md:122,652"},
  {"n":60,"dia":"col174 2026-10-25","estado":"em aberto","jornadas":[["26 02:27"]],"trab":0.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-085/L-088: entrada atribuída ao plantão, sem par fechado. app/docs/LEIS.md:119,122"},
  {"n":61,"dia":"col174 2026-10-26","estado":"em aberto","jornadas":[["27 02:39","27 03:40","27 05:01"]],"trab":null,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-088: entrada esquecida; limpeza pelo DP [nao verificado]. app/docs/LEIS.md:122,652"},
  {"n":62,"dia":"col174 2026-11-01","estado":"em aberto","jornadas":[["02 02:47","02 03:47","02 05:09"]],"trab":null,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-088: entrada esquecida; limpeza pelo DP [nao verificado]. app/docs/LEIS.md:122,652"},
  {"n":63,"dia":"col174 2026-11-11","estado":"decidido","jornadas":[["11 18:59","12 02:50","12 03:50","12 07:01"]],"trab":661.7,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-085: pontas reais do turno noturno; pausa integral. app/docs/LEIS.md:119; app/docs/CORTES.md:927"},
  {"n":64,"dia":"col174 2026-11-14","estado":"decidido","jornadas":[["14 18:31","15 04:30","15 05:30","15 06:33"]],"trab":661.3,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-085/L-115: pausa fechada e saída na madrugada seguinte. app/docs/LEIS.md:119,158"},
  {"n":65,"dia":"col189 2026-10-20","estado":"decidido","jornadas":[["20 18:07","20 23:59","21 02:03","21 06:04"]],"trab":592.3,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031/L-085: pausa superior à devida; entrada real noturna. app/docs/LEIS.md:80,119; app/docs/CORTES.md:927"},
  {"n":66,"dia":"col202 2026-11-26","estado":"decidido","jornadas":[["26 07:00","26 12:25","26 12:37","26 16:01"]],"trab":528.0,"paga":48.7,"disputada":null,"mudou":true,"motivo":"L-097: HE recusada limita saída diurna às 16h; L-031 indeniza supressão. app/docs/LEIS.md:80,117"},
  {"n":67,"dia":"col217 2026-09-29","estado":"decidido","jornadas":[["29 21:56","30 01:55","30 02:02","30 05:58"]],"trab":475.0,"paga":53.0,"disputada":null,"mudou":false,"motivo":"L-031/L-085: pausa de sete minutos; supressão integral indenizada. app/docs/LEIS.md:80,119"},
  {"n":68,"dia":"col219 2026-11-13","estado":"decidido","jornadas":[["13 19:07","14 02:00","14 04:11","14 05:11","14 07:03","14 07:04"]],"trab":473.4,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-087: marcos confirmam primeira pausa; demais marcas formam períodos fechados. app/docs/LEIS.md:121,158"},
  {"n":69,"dia":"col220 2026-11-10","estado":"em aberto","jornadas":[["10 21:54","11 03:35","11 04:31","11 06:00"]],"trab":null,"paga":null,"disputada":"11 04:31","mudou":true,"motivo":"A2/L-087: retorno invertido fora do envelope; ata [nao verificado]. app/docs/LEIS.md:121,158"},
  {"n":70,"dia":"col220 2026-11-12","estado":"em aberto","jornadas":[["12 21:59","13 04:01","13 05:00","13 06:00"]],"trab":null,"paga":null,"disputada":"13 05:00","mudou":true,"motivo":"A2/L-087: retorno invertido fora do envelope; ata [nao verificado]. app/docs/LEIS.md:121,158"},
  {"n":71,"dia":"col220 2026-12-19","estado":"em aberto","jornadas":[["19 21:30","20 03:08","20 04:30","20 07:00"]],"trab":null,"paga":null,"disputada":"20 04:30","mudou":true,"motivo":"A2/L-087: retorno invertido excede envelope de 90 minutos; ata [nao verificado]. app/docs/LEIS.md:121,158"},
  {"n":72,"dia":"col220 2026-12-20","estado":"em aberto","jornadas":[["20 22:13","21 03:00","21 04:32","21 07:00"]],"trab":null,"paga":null,"disputada":"21 03:00","mudou":true,"motivo":"A2/L-087: pausa invertida sem confirmação inequívoca dos marcos; ata [nao verificado]. app/docs/LEIS.md:121,158"},
  {"n":73,"dia":"col226 2026-11-24","estado":"decidido","jornadas":[["24 18:53","25 02:06","25 03:06","25 07:02"]],"trab":669.9,"paga":0.0,"disputada":null,"mudou":false,"motivo":"L-031: supressão tolerada; pontas reais noturnas. app/docs/LEIS.md:80; app/docs/CORTES.md:927"},
  {"n":74,"dia":"col241 2026-11-08","estado":"decidido","jornadas":[["08 18:51","08 22:02","08 23:02","09 07:00"]],"trab":668.9,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Entrada antecipada computável e pausa integral. app/docs/CORTES.md:927; app/docs/LEIS.md:80"},
  {"n":75,"dia":"col24

[truncado em 20000 de 23668 caracteres]

## 28/12 19:29 · sessao b189ae7c9bfd · - · - · origem=Ronald (tmux)

Itens 116–145 consolidados e enviados. São 16 decididos, 7 em aberto, 7 de cadastro e 10 alterações substantivas, conforme L-031, L-084–088, L-097, L-115, L-132 e o separador por classe (app/docs/LEIS.md:79–82,117–122,155,158; app/docs/PROMPTS.md:2852; app/docs/CORTES.md:927,3058).

## 28/12 19:28 · sessao 1d7e13fa61a3 · - · - · origem=Ronald (tmux)

```json
[
{"n":87,"dia":"col277 2026-10-28","estado":"em aberto","jornadas":[["28 18:31","29 02:00","29 03:00","29 06:33"]],"trab":null,"paga":null,"disputada":"29 02:00","mudou":true,"motivo":"A2: intermediárias invertidas sem confirmação pelo marco de saída da pausa (app/docs/LEIS.md:121–122)."},
{"n":88,"dia":"col278 2026-11-06","estado":"decidido","jornadas":[["06 07:44","06 14:41","06 15:41","06 15:50"]],"trab":410.5,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Pausa cumprida; entrada computada desde 08:00 (app/docs/LEIS.md:82,117)."},
{"n":89,"dia":"col282 2026-12-26","estado":"em aberto","jornadas":[["26 19:05","27 00:00","27 07:00"]],"trab":655.1,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Marco confirma saída; retorno faltante, pré-assinalação sem trilha indenizatória (app/docs/LEIS.md:79,121–122; app/docs/CORTES.md:984)."},
{"n":90,"dia":"col288 2026-10-22","estado":"decidido","jornadas":[["22 17:08","22 23:03"]],"trab":355.0,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Pausa anterior à entrada; 18:08 órfã; RAMO2 preserva saída real (app/docs/LEIS.md:82,117,121)."},
{"n":91,"dia":"col288 2026-12-23","estado":"decidido","jornadas":[["23 17:23","23 23:02"]],"trab":339.0,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Pausa anterior à entrada; 18:24 órfã; RAMO2 preserva saída real (app/docs/LEIS.md:82,117,121)."},
{"n":92,"dia":"col297 2026-09-21","estado":"em aberto","jornadas":[["21 23:15","22 01:56","22 02:56"]],"trab":null,"paga":null,"disputada":"21 23:15","mudou":true,"motivo":"A1: troca de vínculo; 23:15 pode fechar jornada longa ou iniciar outra (app/docs/LEIS.md:122,155)."},
{"n":93,"dia":"col297 2026-09-22","estado":"decidido","jornadas":[["22 23:28","23 02:06","23 03:06","23 09:28"]],"trab":539.4,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Marcos confirmam pausa invertida; L115 fecha posicionalmente (app/docs/LEIS.md:121,158)."},
{"n":94,"dia":"col297 2026-10-24","estado":"em aberto","jornadas":[["24 17:00","24 21:42","24 22:42","25 01:01"]],"trab":null,"paga":null,"disputada":"24 21:42","mudou":true,"motivo":"A2: ambos instantes intermediários mais próximos do retorno; inversão carece confirmação (app/docs/LEIS.md:121–122)."},
{"n":95,"dia":"col297 2026-11-03","estado":"em aberto","jornadas":[["03 23:29","04 02:17","04 03:17"]],"trab":167.6,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Saída final faltante; crédito da perna fechada (app/docs/LEIS.md:122; app/docs/CORTES.md:981)."},
{"n":96,"dia":"col297 2026-12-06","estado":"cadastro","jornadas":[["06 16:48","06 21:08","06 22:06","07 00:52"]],"trab":426.1,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Ambas pontas distantes; blocos unidos pela pausa inferior a 3h (app/docs/LEIS.md:118; app/docs/PROMPTS.md:2852)."},
{"n":97,"dia":"col297 2026-12-16","estado":"decidido","jornadas":[["16 21:46","17 01:04"]],"trab":197.3,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Jornada atravessa meia-noite; pausa prevista não alcançada (app/docs/LEIS.md:82,119; app/docs/CORTES.md:927)."},
{"n":98,"dia":"col297 2026-12-20","estado":"decidido","jornadas":[["20 19:57","21 02:19","21 03:19","21 05:00"]],"trab":483.5,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Pontas reais no turno noturno; pausa cumprida dentro da tolerância (app/docs/LEIS.md:80,119; app/docs/CORTES.md:927)."},
{"n":99,"dia":"col300 2026-10-28","estado":"em aberto","jornadas":[["28 17:48","29 06:01"]],"trab":673.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Pausa faltante pré-assinalada sem trilha indenizatória; entrada real (app/docs/CORTES.md:927,984; app/docs/LEIS.md:79)."},
{"n":100,"dia":"col302 2026-12-06","estado":"em aberto","jornadas":[["06 06:01","07 00:24","07 06:02"]],"trab":1381.4,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Última saída no marco, retorno faltante; 26h não alcançadas (app/docs/LEIS.md:82,122; app/docs/CORTES.md:922)."},
{"n":101,"dia":"col320 2026-12-18","estado":"em aberto","jornadas":[["18 13:05","18 19:00"]],"trab":355.2,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Entrada faltante; retorno e saída pelos marcos, 14:05 órfã (app/docs/LEIS.md:121–122)."},
{"n":102,"dia":"col331 2026-12-20","estado":"em aberto","jornadas":[["20 19:58","21 01:13","21 07:27"]],"trab":314.6,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Saída posterior excede 26h; crédito da perna fechada (app/docs/CORTES.md:922,981)."},
{"n":103,"dia":"col348 2026-10-12","estado":"em aberto","jornadas":[["12 06:37","12 18:35"]],"trab":658.3,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Intermitente, pausa pré-assinalada faltante; batida retratada anterior excluída (app/docs/LEIS.md:79,82,122)."},
{"n":104,"dia":"col355 2026-10-25","estado":"decidido","jornadas":[["25 15:00","25 20:52"]],"trab":352.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Pausa prevista anterior à entrada; 15:54 órfã perante marco final (app/docs/LEIS.md:82,121)."},
{"n":105,"dia":"col363 2026-12-21","estado":"em aberto","jornadas":[["21 12:30","21 13:30","21 17:00"]],"trab":null,"paga":null,"disputada":"21 12:30","mudou":true,"motivo":"A2: E equidistante dos marcos de pausa; papel inicial indefinido (app/docs/LEIS.md:121–122)."},
{"n":106,"dia":"col369 2026-12-13","estado":"decidido","jornadas":[["13 14:03","13 19:00","13 20:01","13 21:53"]],"trab":409.7,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Antecipação conta no turno noturno; pausa integral (app/docs/LEIS.md:82; app/docs/CORTES.md:927)."},
{"n":107,"dia":"col376 2026-12-16","estado":"em aberto","jornadas":[["16 11:57","16 13:09","16 17:27"]],"trab":258.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Entrada esquecida; primeira S cumpre início da pausa; crédito fechado (app/docs/LEIS.md:652; app/docs/CORTES.md:981)."},
{"n":108,"dia":"col382 2026-10-13","estado":"decidido","jornadas":[["13 23:47","14 04:11","14 05:25","14 07:50"]],"trab":409.5,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Pausa efetiva integral; pontas reais (app/docs/LEIS.md:82,119; app/docs/CORTES.md:927)."},
{"n":109,"dia":"col382 2026-10-26","estado":"em aberto","jornadas":[["26 23:46","27 06:00","27 07:50"]],"trab":423.4,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Retorno faltante, marco confirma saída final e pausa pré-assinalada (app/docs/LEIS.md:79,82,121–122)."},
{"n":110,"dia":"col382 2026-10-27","estado":"em aberto","jornadas":[["27 23:47","28 04:25","28 07:51"]],"trab":423.9,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Retorno faltante; pausa pré-assinalada e pontas reais (app/docs/LEIS.md:79,82,122; app/docs/CORTES.md:927)."},
{"n":111,"dia":"col382 2026-12-17","estado":"decidido","jornadas":[["17 19:24","18 00:07","18 00:58","18 04:58"]],"trab":523.5,"paga":0.0,"disputada":null,"mudou":true,"motivo":"Separador de 3h une pausa; folga conserva trabalhado; tolerância de 10min (app/docs/PROMPTS.md:2852; app/docs/LEIS.md:80,119)."},
{"n":112,"dia":"col382 2026-12-18","estado":"decidido","jornadas":[["18 19:25","19 00:47","19 01:27","19 05:03"]],"trab":537.9,"paga":20.1,"disputada":null,"mudou":true,"motivo":"Separador resolve folga anterior; pausa 39:55 indeniza suprimido integral (app/docs/PROMPTS.md:2852; app/docs/LEIS.md:80,119)."},
{"n":113,"dia":"col382 2026-12-19","estado":"decidido","jornadas":[["19 19:25","20 01:37","20 03:01","20 05:01"]],"trab":491.6,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Pausa cumprida; madrugada pertence à jornada iniciada no dia 19 (app/docs/LEIS.md:80,119)."},
{"n":114,"dia":"col382 2026-12-20","estado":"decidido","jornadas":[["20 19:20","21 00:57","21 01:49","21 04:53"]],"trab":522.2,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Pausa suprimida de 8:12 dentro da tolerância; pontas reais (app/docs/LEIS.md:80; app/docs/CORTES.md:927)."},
{"n":115,"dia":"col382 2026-12-21","estado":"decidido","jornadas":[],"trab":0.0,"paga":0.0,"disputada":null,"mudou":false,"motivo":"Nenhuma jornada iniciada; madrugada pertence ao dia 20 (app/docs/LEIS.md:119)."}
]
```

_8122 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
