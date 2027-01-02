# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 12:48** · publicado em **02/01/2027 12:48** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 12:48 · sessao d6d650c069fe · O280 · leitura · origem=Code

RESUMO: decidido A | proximo: segunda e ultima volta na raiz | onde: app/ponto/calculador/pausa_janela.py:120

**Referências:** C = `app/ponto/calculador/`, T = `app/ponto/tests/`. A comparação com a BASE usa o lado removido de x_4. Hash independente [nao verificado].

### 1. Minuto sem dono

- **A — Mesma classe: sim.** x_2: «a espera noturna passa a superar a própria HE à espera». x_1: «60 minutos à espera distribuídos sobre 50 minutos físicos». Ambas quebram a conservação dos minutos. `C/he_diaria.py:69,94,142`.
- **B — Real.** 20 + 30 = 50 minutos nos pares crus. A pausa de 10 integra o trabalho, portanto são 60 excluídos. A peça atual atribui 60/50 = 1,2 minuto de relógio a cada minuto físico. Nasceu nesta volta. `C/pausa_janela.py:104`, `C/noturno.py:60-67`.
- **C — Raiz.** Acrescentar `trechos_entrada_excluida` ao final de `PausaJanela`, com default `()`. Em `:120-130`, aproveitar os trechos devolvidos pelo `_medir(e,be,...)` que já fornece `fe`. Publicá-los quando `exclui_entrada`.
- Em `C/noturno.py:49-67`, `_jornada` recebe esses trechos e aplica somente o desconto por duração já julgado em `pausa_sem_horario_entrada`, com `_pausa`. Retorna também os excluídos. Sai `_entrada_excluida` e a leitura dos pares crus em `:105-106`. Até **26 linhas** de produto [estimativa, nao verificado].
- **D — RED.** CLT, grade 08–16, indenizável, previsto 480, batidas 07:00/07:20/07:30/16:00, sem decisão. Esperado: 480 trabalhados, 60 excluídos fisicamente das 07 às 08 e 60 à espera. `T/test_v3_noturno_dos_julgados.py:26-64`, `C/he_diaria.py:205-219`.

### 2. Entrada excluída vira normal

- **A — Mesma classe: sim.** x_2: «ponta já descontada pela indenização provoca retenção de outros minutos». x_1: «entrada excluída vira normal». Atribuição indevida de destino físico. `C/he_diaria.py:105-117`.
- **B — Real.** Os 60 minutos fora do trabalho entram em `livres` e acabam classificados como normais. Essa peça nasceu nesta volta. Na BASE, o ramo devolvia quantidade indeterminada sem publicar peças individuais. `C/noturno.py:127-129`, x_4.
- **C — Raiz.** Em `C/he_diaria.py:115-117`, inserir o destino `indeterminado` para os excluídos ainda livres antes do destino normal. Em `:146`, quando `pendente is None`, preservar somente retenções justificadas e a recusa expressa. A peça indeterminada terá valor de HE zero, decisão de origem e dúvida publicada em `nao_decide`. Até **10 linhas** [estimativa, nao verificado].
- **D — RED.** Grade 08–16, indenizável, batidas 07–16 e 17–21, jornadas distintas, sem decisão e classificação por jornada indisponível. Trabalho 720, excluído 60, nenhum excluído normal, quantidade de HE indeterminada. `C/noturno.py:123-129`, `T/test_v3_noturno_dos_julgados.py:44`.

### 3. Decisão errada por jornada

- **A — Mesma classe dos bloqueios anteriores: não.** x_2 já apontava como vizinho «decisão de origem é diária». x_1 demonstra que «ambas recebem recusa». É da família da atribuição do minuto, agora pela identidade da jornada. `C/noturno.py:128`.
- **B — Real.** A BASE já usava a primeira decisão na estrutura semanal agregada. A atribuição indevida às peças do ramo indeterminado nasceu nesta volta. `C/noturno.py:127-140`, x_4.
- **C — Raiz.** Extrair a leitura da decisão já existente em `C/he_diaria.py:123-124` para uso comum. Em `C/noturno.py:127-128`, iterar `grupos.items()` e fornecer a decisão dos próprios blocos à `_classifica`, inclusive consulta indisponível. Até **10 linhas** [estimativa, nao verificado].
- **D — RED.** Ampliar `T/test_v3_he_diaria_dos_julgados.py:146-154`: feriado com dobra, duas jornadas, 07–19 e 20–03, primeira recusada e segunda sem decisão. Os 720 minutos da primeira recebem `nao`; os 420 da segunda recebem `None`.

### 4. O mês perde espera conhecida

- **A — Mesma classe: sim.** x_2: «20 de HE50 à espera, dos quais 60 noturnos». x_1: «FT de 240 minutos na lista e zero publicado à espera». Inconsistência entre os leitores da quantidade. `C/noturno.py:31`, `C/fechamento.py:63-68`.
- **B — Real.** 240 conhecidos + quantidade indeterminada resultam em `pendente_min=None`. O filtro `sobra(None or 0)` elimina os 240. Regressão desta volta: na BASE o filtro considerava também a espera de cada rubrica. x_4, `C/fechamento.py:67`.
- **C — Raiz.** Manter `pendente_min=None`. Em `C/fechamento.py:64-68`, obter o total conhecido das esperas HE50 + HE100 + FT já calculadas por `valores_dos_trechos`. Aplicar `sobra` sobre esse total. HE100-feriado é subtotal.
- A estrutura existente é `Rubrica(valor, conhecido, espera, estado)`. `valor=None` conserva a indeterminação, `espera` conserva a quantidade conhecida, `estado` conserva a situação. `_soma` já soma os subtotais. `C/fechamento.py:23,35-46`. Até **8 linhas** [estimativa, nao verificado].
- **D — RED.** Grade normal 08–17, pausa 12–13, batidas nos marcos; segunda jornada de folga 18–22, ambas sem decisão. Fornecer cadastro por jornada e retirar a parcela de intrajornada da primeira. Esperar `pendente_min=None`, FT diária `(None,0,240,'decisao')`, HE50 em dúvida e FT mensal à espera de 240. `C/he_diaria.py:157-158,175-177`, `C/fechamento.py:43-68`.
- O fechamento atual ainda chama o dia sem fornecer cadastros por jornada. Incidência desse caso pela porta de produção [nao verificado]. `C/fechamento.py:137-140`.

### 5. Extra que nasceu sozinha

- **A — Mesma classe dos bloqueios anteriores: não.** x_2 examinava a retenção de pontas já julgadas. x_1 encontra autorização indevida dentro da grade. Mesma família, pela decisão que dá destino ao minuto. `C/he_diaria.py:208`.
- **B — Real e anterior à volta.** B09: 540 × 8/7 − 480 = **137,142857** minutos legais. A condição `legais and not negada` já existia na BASE. x_4, `C/he_diaria.py:200-208`.
- **C — DECIDIDO PELA L-097 | contestável.** Retirar o comentário de `:207` e substituir `:208` por:

  `extra = max(conhecido, saldo) if intra.devolucao is not None and autorizada else conhecido`

- A extra declarada continua autorizada pela escala. `conhecido` já representa essa parcela. `C/he_diaria.py:192-205`, `app/docs/PROMPTS.md:1103`, `app/docs/LEIS.md:117`. **1 linha** de produto.
- **D — RED.** B09 existente, CCT, grade 22–10, pausa 02–05, batidas exatamente nos marcos, zero declarado. `T/test_v3_he_diaria_dos_julgados.py:64-72`.

  | Decisão | HE50 paga | HE100 paga | Espera |
  |---|---:|---:|---:|
  | Ausente | 0 | 0 | 137,142857 |
  | Autorizada | 120 | 17,142857 | 0 |
  | Recusada | 0 | 0 | 0 |

  Sem decisão, as rubricas pagáveis ficam indeterminadas e as cotas pagas vazias. A espera se divide em 120 e 17,142857. `C/noturno.py:29-31`, `C/he_diaria.py:218-240`.

### E. Propriedade única

**Cada minuto julgado tem exatamente um dono, conserva sua extensão e seu valor, carrega a decisão da sua jornada e chega inteiro aos leitores.** Fundamento: `app/docs/LEIS.md:115-117`, x_3 R-1/R-2/R-5/R-6.

Ampliar `confere_trechos`, em `T/test_v3_noturno_dos_julgados.py:173-217`, para cobrar:

- União das peças igual aos intervalos esperados do caso, inclusive excluídos. Soma das extensões igual à extensão da união, também entre cotas.
- HE50 + HE100 da peça igual à extensão física vezes o fator da unidade.
- Excluído jamais normal. Decisão igual à dos blocos da própria jornada. Excedente pago exige decisão, respeitada a autorização pela escala.
- Espera mensal igual à soma das peças por rubrica, respeitado o filtro diário e somado o ajuste semanal separadamente. `C/fechamento.py:64-68,112-118`.
- Executar a propriedade nos cinco REDs, inclusive quando `pendente_min=None`. `T/test_v3_noturno_dos_julgados.py:216-217`.

### F. Decisão e teto

**A — Segue a última volta.** Os cinco achados quebram propriedades fixas da entrega. A porta especial de x_5 (2)(5) permite corrigi-los mesmo sem incidência em produção. `CLAUDE.md:166-171,231-233`.

| Ponto | Produto | Teste | [nao verificado]
|---|---:|---:|
| 1 | 26 | 32 |
| 2 | 10 | 18 |
| 3 | 10 | 18 |
| 4 | 8 | 45 |
| 5 | 1 | 19 |
| Propriedade | 0 | 48 |
| **Volta 2** | **55** | **180** |
| **Acumulado** | **225/280** | **301/340** |

Orçamento estimado [nao verificado]. Incluir `pausa_janela.py` expressamente no contrato da segunda volta, pois x_3 não a incluía. A origem é exigida pelo conserto de x_5 (5).

Impacto informado: 609 pessoas, zero alteração em valores pagos, zero ocorrência do B09. Medida independente e incidência dos demais achados [nao verificado].

Se restar defeito da mesma família depois desta volta, guardar e devolver ao Ronald, conforme x_5 (5). D2–D5 continuam aguardando resposta de lei. `CLAUDE.md:197-207`.

## 02/01 12:47 · sessao 38ae8cd1f04c · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: seguir conforme decisão do LAÇO | onde: CLAUDE.md:277 [nao verificado]

**Conferência item por item**

1. **Verde.** Os 60 de fábrica contam como cadastro. Vale o maior entre cadastro e piso, respeitando a marca da escala. O caso col504 está amparado. `app/docs/PROMPTS.md:1221-1222,3652`; `app/docs/LEIS.md:79-81`.
2. **Verde.** HE exclusivamente semanal toda a 50%, conforme o aval. O degrau diário permanece. `x_1_aval.txt:6`; `app/docs/CORTES.md:4995`.
3. **Verde.** A exclusão da folga trabalhada é emenda expressa ao corte anterior. `x_1_aval.txt:7,10`; `app/docs/CORTES.md:4989`.
4. **Verde.** O prazo da volta contempla folha, rescisão e holerite. `x_1_aval.txt:8`. [nao verificado]
5. **Verde.** Jurídico pendente para 2 e 3, sem segurar a construção ou a 12. Retorno ao Ronald junto ao pedido da 13, se ainda pendente. `x_1_aval.txt:9`. [nao verificado]
6. **Verde.** Encaixe nas fatias existentes é decisão técnica, respeitado o teto e o LAÇO. O rito corresponde ao aprovado. `CLAUDE.md:277-283`; `app/docs/CORTES.md:5009`.
7. **Verde.** Todos os proibidos do aval estão contemplados. A proibição adicional de migration é coerente com o corte anterior. `x_1_aval.txt:12`; `app/docs/CORTES.md:4995`.

**Observações**

1. Explicitar no Pronto o registro dos **quatro pontos** no MAPA, como exige o aval. `x_1_aval.txt:13`.
2. Preservar a tolerância de 10 minutos, a exceção SDF e a pergunta quando faltar batida de intervalo pré-assinalado. `app/docs/LEIS.md:79-81`.
3. Preservar a autorização da HE, as exclusões 12x36 e SDF e a vedação de pagamento duplicado. `app/docs/CORTES.md:5001-5003`.
4. Preservar integralmente o contrato de volta, incluindo o ensaio verde antes de abrir a 13. `x_3_aviso_e_avais_citados.txt:8`. [nao verificado]
5. Na prova, manter as propriedades fixas, a igualdade campo a campo do dinheiro nas quatro competências e a medição de desempenho. `CLAUDE.md:43-59`; `app/docs/CORTES.md:3933-3934`.
6. `ajustes_semanais.py` e `MAPA-MOTOR-V3.md` ausentes da cópia. Implementação atual dos pontos 2 e 3 no motor novo [nao verificado].
7. Saldo dos tetos, resultado do LAÇO e identificação das seis pessoas [nao verificado]. O anexo informa seis pessoas em onze dias. `x_3_aviso_e_avais_citados.txt:2`.

**Conferência do programa**

- **Semanal_44:** confirmado. Todo excedente apurado é atribuído à HE50, respeitada a tolerância e excluídos os feriados. `app/ponto/motor_calculo_v2.py:3624-3650`.
- **Degrau diário:** confirmado, 120 minutos. `app/ponto/calculador/periodo.py:170`; `app/ponto/calculador/he_diaria.py:140-151`.
- **Reflexo do motor de hoje:** confirmado. A folga trabalhada fica em `periodos_ft`; as duas contas do reflexo somam `periodos`. `app/ponto/motor_calculo_v2.py:2948-2950,3101-3105,3974-3978`.

## 02/01 12:42 · sessao c1a81f6ef565 · O280 · verificador · origem=Code

RESUMO: bloqueia 5 | fila 7 | proximo: corrigir D1, entrada excluída, dia misto e espera parcial | onde: app/ponto/calculador/he_diaria.py:208

**Cinco bloqueadores**

1. **Minuto sem dono.** A pausa abaixo do piso integra o trabalho em `pausa_janela.py:104`, mas `_entrada_excluida` reconstrói o trecho pelos pares crus. Com entrada às 07h, pausa 07:20–07:30 e marco às 08h, perde 10 dos 60 minutos excluídos. Python puro confirmou 60 minutos à espera distribuídos sobre 50 minutos físicos. `noturno.py:65`, `he_diaria.py:69,94,142`.

2. **Entrada excluída vira normal.** O ramo de classificação indisponível chama `_classifica` sem retenções. Python puro confirmou `normal`, `trabalhado=False`, das 07h às 08h. `noturno.py:127-128`, `he_diaria.py:105-117`.

3. **Decisão errada por jornada.** O caso misto atribui `rs[0].decisao` a todas as jornadas. O próprio teste fornece primeira jornada recusada e segunda sem decisão. Ambas recebem recusa. `noturno.py:128`, `test_v3_he_diaria_dos_julgados.py:148-154`. [nao verificado]

4. **O mês perde espera conhecida.** Uma jornada com quantidade indeterminada torna `pendente_min=None` para o dia inteiro. O fechamento descarta também a espera conhecida da outra jornada. Python puro confirmou FT de 240 minutos na lista e zero publicado à espera. `noturno.py:31,140`, `fechamento.py:63-68`. [nao verificado]

5. **D1 — extra que nasceu sozinha.** A L-097 determina “nenhuma HE nasce sozinha”. A autorização pela escala exige extra declarada. O B09 tem zero minutos declarados. A conta é `540 × 8/7 − 480 = 137,142857`. São 120 a 50% e 17,142857 a 100% que deveriam esperar decisão. `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:1103`, `test_v3_noturno_dos_julgados.py:29`, `test_v3_he_diaria_dos_julgados.py:64-72`.
   - Alterar a condição de autorização em `he_diaria.py:208` e a expectativa do B09 em `test_v3_he_diaria_dos_julgados.py:67`. O parecer estabelece a unidade legal e o teto de 480. `app/core/regua_cct.py:447-449`.

**Conferência dos demais pontos**

- **Partição:** com cotas disjuntas, a pausa pronta do feriado conserva todos os minutos. Python puro confirmou 300 à espera + 60 indenizados = 360 trabalhados. `he_diaria.py:105-118,173-177`.
- **Proporção:** o denominador de `_partes` conserva a cota ponderada. Meio segundo diurno mais meio noturno dá `0,5/60 + 0,5/60 × 8/7 = 0,017857142857`. Conferido em Python puro. Valor noturno `None` permanece `None`. `he_diaria.py:86-99`.
- **Semana:** as peças diurnas e noturnas ficam separadas. Duas cotas físicas noturnas de 60 minutos retiram `120 × 8/7 = 137,142857` da semana, independentemente da unidade de pagamento diário. `ajustes_semanais.py:26-40`.
- **Descanso, E1:** com consulta indisponível e quantidade conhecida, antes a exclusão legal abrangia os 60 minutos retidos. Agora abrange os 20 à espera. `(2420−20)/6 = 400`, contra `(2420−60)/6 = 393,333333`. `ajustes_semanais.py:120-124,161`. Com quantidade indisponível, permanece zero conhecido à espera e a semana em dúvida, conforme `ajustes_semanais.py:81-94`.
- **E2:** a pausa ocupa parte da ponta recusada. `330+270/7+2280−2520−60 = 68,571429`. `he_diaria.py:114-117,235-237`.
- **E3:** espera de 60 das 05h às 06h, zero noturnos, indenização dentro da grade. `he_diaria.py:111-114,139-147`. O caso original de 45 minutos [nao verificado].
- **E4:** os casos simples conservam 480 trabalhados e 60 excluídos noturnos à espera. A mudança do teste às 07h está correta: 60 à espera, zero noturnos. `noturno.py:60-67`, `test_o280_fechamento.py:209,240-244`. Ressalva do bloqueador 1. [nao verificado]
- **E5:** `120+0,5/60 = 120,008333333`. O filtro mensal considera o total diário e mantém a fração. `fechamento.py:67-68`. Ressalva do bloqueador 4.
- **Feriado:** a soma das rubricas principais usa HE50 + HE100 + FT. HE100-feriado é subtotal de HE100. O teste existente exige 480 em ambas. `he_diaria.py:74-81`, `test_o280_fechamento.py:196-197`. [nao verificado]

**Leitores da lista**

- Semana, descanso e mês deixaram de remontar intervalos. `ajustes_semanais.py:26,118`, `fechamento.py:63`.
- `_dentro`, `_fora` e `_unir` continuam em `noturno.py:44-67,105-136` para fabricar e distribuir os trechos. `_unir` também serve à composição dos pares em `pausa_janela.py:104,108` e à pontualidade em `pontualidade.py:108,116`. Os testes usam a união em `test_v3_ajustes_semanais.py:133,140,198-200`. [nao verificado]

**Fila 7**

- D2, D3, D4 e D5, para decisão do Ronald, conforme x_5. `ajustes_semanais.py:110,120,161`.
- Limiar `1e-7`: vale em segundos. Preserva meio segundo e até um microssegundo, mas aceita resíduo de 0,2 microssegundo, que `timedelta` arredonda a zero. `pontualidade.py:73`, `he_diaria.py:31-33,48-50`.
- Reforçar a prova de propriedade. `_classifica` aceita cota paga e espera sobrepostas, duplicando os trechos em Python puro. Alcance pelos chamadores normais [nao verificado]. `he_diaria.py:107-112`.
- Cota vazia com valor positivo perde o valor em `_partes`. Alcance pelo fluxo normal [nao verificado]. `he_diaria.py:86-99`.

**Teto:** 170/280 de produto e 121/340 de teste, conforme x_3. Independência da contagem e origem Git do B09 [nao verificado], pois a cópia não contém `.git`. Zero `except` e `fallback` novos no patch fornecido. O retorno silencioso de `_retidos` ganhou um novo uso problemático, conforme bloqueador 1. `he_diaria.py:69,137`. [nao verificado]

Suíte, mutantes e incidência em produção [nao verificado]. [nao verificado]

## 02/01 12:28 · sessao 6808d6fdc9ed · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO, mutantes e suite | onde: app/ponto/tests/test_v3_he_diaria_dos_julgados.py:64

O diff da O280 está na cópia, nos oito arquivos autorizados, sem commit. A conferência de sintaxe passou. Suíte e mutantes [nao verificado], conforme o rito de certificação. [nao verificado]

## R-1 a R-8

| Regra | Construção | Testemunha |
|---|---|---|
| R-1 | Lista única de trechos do dia | `he_diaria.py:102` |
| R-2 | Partição física com jornada, destino e decisão | `he_diaria.py:84` |
| R-3 | Espera líquida separada da compensação | `he_diaria.py:134` |
| R-4 | Extra paga e espera ocupam seus trechos antes da indenização | `he_diaria.py:102` |
| R-5 | Semana, descanso e mês leem os trechos | `ajustes_semanais.py:26`, `:118`, `fechamento.py:63` |
| R-6 | Respostas anteriores preservadas, inclusive a exceção D1 abaixo | `he_diaria.py:208` |
| R-7 | Leitores dos testes migrados e controle de conservação acrescentado | `test_v3_ajustes_semanais.py:132`, `test_v3_noturno_dos_julgados.py:173` | [nao verificado]
| R-8 | Comparações e seleção de frações por `sobra` | `he_diaria.py:62`, `fechamento.py:67` |

**D1:** o teste `test_B09_regua_legal_do_partido` exige 120 + 17,142857 minutos pagos sem decisão. Conservei essa resposta conforme a exceção expressa de R-6. Acrescentei o controle da recusa. `test_v3_he_diaria_dos_julgados.py:64`. [nao verificado]

**E4:** uma expectativa existente afirmava dúvida noturna para a entrada excluída das 07 às 08. Foi corrigida para zero minutos noturnos à espera, pois pertence ao mesmo defeito E4. `test_o280_fechamento.py:209`.

## Estruturas retiradas

- `HE.retidos`, `HE.esperas` e `TrabalhoSemana`.
- `Noturno.pendentes` e `Noturno.esperas`.
- A segunda seleção de minutos indenizados.

Os totais diários e `cotas` são projeções dos trechos. A semana, o descanso e o mês consomem essa mesma publicação. `noturno.py:11`, `:24`, `ajustes_semanais.py:26`, `:118`, `fechamento.py:63`. O comando `diff_calculador` continua lendo o fechamento em `diff_calculador.py:74`.

## Sete casos

| Caso | Resposta esperada | Teste | [nao verificado]
|---|---|---|
| 1 | Descanso 400 e 411,428571 | `test_v3_ajustes_semanais.py:293` |
| 2 | HE semanal 68,571429 | `test_v3_ajustes_semanais.py:309` |
| 3 | Espera 60, noturnos à espera zero | `test_o280_fechamento.py:234` |
| 4 | Trabalho 480, espera 60, todos noturnos | `test_o280_fechamento.py:240` |
| 5 | 120 a 50%, 0,5 segundo a 100% | `test_o280_fechamento.py:220` |
| 6 | Extra semanal, base e reflexo zero. Controle | `test_v3_ajustes_semanais.py:314` |
| 7 | Conservação dos trechos nas quatro decisões | `test_v3_noturno_dos_julgados.py:193` |

Resultado da execução na BASE e na cópia [nao verificado].

## Seis defeitos a plantar

| Regra | Local | Troca literal |
|---|---|---|
| R-2 | `he_diaria.py:89` | `(False,_fora(q.trechos,trabalho))` → `(False,())` |
| R-3 | `ajustes_semanais.py:120` | `q.destino in ('paga','espera')` → `q.destino in ('paga','espera','compensa_atraso')` |
| R-4, recusa | `he_diaria.py:235` | `pontas = _dentro(livres,ponta)` → inserir antes `livres = _fora(livres,_pausa(livres,indenizado or 0,janela))` |
| R-4, espera | `he_diaria.py:136` | `candidatos = _unir((*retidos,*excluidos))` → `candidatos = _fora(_unir((*trabalho,*excluidos)),_pausa(trabalho,indenizado or 0,janela))` |
| R-5 | `fechamento.py:67` | `elif sobra(n.pendente_min or 0):` → `elif sobra(minutos):` |
| R-6 | `he_diaria.py:208` | `(autorizada or legais and not negada)` → `(autorizada or legais)` |

O mutante R-2 também deve derrubar o caso 4. A morte dos mutantes está pendente de certificação [nao verificado].

## Teto

Contagem pelo `git diff --numstat` contra a BASE informada.

| Categoria | Entraram | Teto |
|---|---:|---:|
| Produto | 170 | 280 |
| Testes | 121 | 340 | [nao verificado]

- `except` novos no diff = **0**.
- `fallback` novos no diff = **0**.
- Perguntas de lei = **0**.

A homologação da cura permanece com o Code e o opus verificador.

## 02/01 12:27 · sessao f5640ec8112e · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: decidido A | proximo: registrar na lista e seguir para leitura final | onde: app/templates/chamados/painel_gestao.html:634

**1. MESMA CLASSE? NÃO.**
- x_1: «O envio conserva o recorte de Todos e pode cobrar B». Confirmação com destinatários divergentes da lista. `painel_gestao.html:69-90` (versão anterior, x_5).
- x_2: «Ao clicar Resolver, abre A pela sessão». Divergência de filtro entre duas telas, cada uma com seu próprio recorte. `app/core/filtro.py:79-81`, `painel_gestao.html:325,634`.
- O LACO é devido pelo mesmo arquivo e pela contagem de bloqueios. `CLAUDE.md:216-226`.

**2. IMPACTO**
- Pelo gesto descrito, 0 colaboradores com dados alterados, 0 minutos, nenhuma competência. Muda a sessão e a navegação de um operador. `app/core/filtro.py:79-81`, `painel_gestao.html:634`.
- Exige escolher A, perder a resposta após o servidor gravar a sessão e clicar Resolver. Frequência e população em produção [nao verificado].
- Na Central, os lotes seguem B após a falha. Prévia divergente tem confirmação impedida. `painel_gestao.html:72,89,105,312,325`.
- Cobrança, validação e arquivamento podem alcançar outras páginas do mesmo supervisor. `views_cobrar.py:165-178,467-473`, `views_arquivar.py:135-155`.
- Na Resolver, campo, aviso, lista e atos concordam em A. Cobrança abrange o recorte antes da paginação; validação parte das marcações da página. `views_resolver.py:451-480,355-374,405-419,523`, `resolver.html:55-56`, `_vendo_so.html:1-3`.

**3. REGRESSÃO DESTA VOLTA? NÃO.**
- Antes, pela versão reconstruída do x_5: campo A, lista e aviso B, Resolver A. A leitura direta de `a4eec18c43` falhou por ausência do repositório Git [nao verificado].
- Agora: campo, lista e aviso B, Resolver A. A volta melhora a coerência interna da Central. A sessão continua com o comportamento anterior. `painel_gestao.html:323-325,357,624-634`, `app/core/filtro.py:79-81`.

**4. PRONTO DO DONO**
- x_6, lista lenta e outro filtro: cumprido no código e contemplado pelo teste dos três lotes em A. `painel_gestao.html:317-321`, `test_supervisor_grudado.py:166-175`. [nao verificado]
- x_3, abertura antecipada de Cobrar e Validar: cumprido, incluindo confirmação. `painel_gestao.html:17,72,89,105,312`.
- Lista que falha: campo restaurado, aviso e pendência encerrada, conforme S-2. `painel_gestao.html:323-326`.
- Campo trocado com caixa aberta: confirmação divergente impedida, conforme S-3. `painel_gestao.html:89,312`.
- O teste contempla origem, troca, atraso, rede e erro 500. `test_supervisor_grudado.py:194-206`. Execução verde e RED na base [nao verificado]. [nao verificado]
- A passagem à Resolver pertence à família de navegação já remetida à lista. x_4 S-4 preserva expressamente a sessão. `painel_gestao.html:624-634`. Ordem efetiva do comboio [nao verificado].

**5. PRINCÍPIO — CLAUDE.md:166-174**
- Dinheiro errado, competência exportada, corrupção ou mistura silenciosa: nenhum desses efeitos no gesto.
- Irreversibilidade: ausente. É possível escolher novamente o supervisor. `app/core/filtro.py:79-81`.
- Regressão: a divergência entre sessão e lista já existia.
- Bug no caminho da fatia ou PRONTO descumprido: o escopo lavrado cobre os lotes e a falha da lista na Central. `painel_gestao.html:89,312,325`.
- Dúvida sobre o efeito do achado: resolvida pelo caminho do código. Os resultados de execução ainda dependem dos portões. `CLAUDE.md:169-178`.

**6. DECIDIDO PELA LEI PRINCÍPIO + LACO-MEDE-IMPACTO: A | contestavel**. `CLAUDE.md:166-174,250-253`.

**Frase para a lista:** Após perda da resposta de troca do supervisor já gravado na sessão, a Central restaura B, mas a Resolver abre A com seu próprio recorte coerente. Unificar a passagem entre telas. `app/templates/chamados/painel_gestao.html:325,634`.

**7. Fila nova 1:** sim, substituir somente `app/chamados/tests/test_central_rapida.py:263` por:

```python
        lidos = set(re.findall(r"(?:filtros\.|supervisor_id:\s*new URLSearchParams\(supervisorDaCentral\(\)\)\.get\(')([\w_]+)", r.content.decode().split('function cobrarMassa(){')[1].split('var m = ')[0]))
```

Aperta a prova dentro do corpo da cobrança, antes de `var m`, sem aumentar o teto. `painel_gestao.html:71-73`, `test_central_rapida.py:263-266`.

## 02/01 12:25 · sessao 4053ee4159d0 · O280 · leitura · origem=Code

RESUMO: lista pronta | seguram 18 | nao seguram 34 | depois 2 | onde: app/docs/BACKLOG.md:1785

# MAPA DO MOTOR NOVO

**O280 — 02/01/2027 — Aval V3-PORTA-DA-TROCA-V2-0201-1210.**

Segura a troca o que aparece em batida gravada desde 11/2026 e muda dinheiro, hora ou dúvida, o que quebra propriedade fixa da conta e os itens expressos em (3) e (5) do aval. Os demais casos ficam registrados com a resposta da regra, e a bateria obrigatória é a dos casos que seguram (x_1_aval.txt:6).

**Placar: 18 seguram, 34 não seguram, 2 depois da troca.** A fatia 13 continua fechada até autorização de Ronald (x_1_aval.txt:1).

A medida de hoje abrange 577 pessoas e 14.819 dias com batida em novembro e dezembro de 2026. Impacto pago pelo motor novo: zero (x_1_aval.txt:2-3).

Referências abreviadas: C/ = `app/ponto/calculador/`, T/ = `app/ponto/tests/`, B = `app/ponto/tests/test_o280_bateria_da_lei.py`, BL = `app/docs/BACKLOG.md`, D/ = `app/docs/`. As remissões a obras com registro próprio ficam fora do placar.

## SEGURA A TROCA — 18

| Pendência e origem | O que falta | Quem aparece | Resposta da regra | Dono | O que fecha |
|---|---|---|---|---|---|
| Lista única de trechos (backlog, hoje) | Dia, semana, descanso e mês ainda usam coleções distintas | Horista semanal: zero em produção | Descanso 400; extra semanal 68,57; espera noturna zero na saída às 6h; espera 60 na entrada às 4h; conservar meio segundo na soma mensal | 11a | Uma lista única, cinco gabaritos verdes, espera de 20 min noturnos provada e D1 respeitando L-097 (C/ajustes_semanais.py:31-40, C/noturno.py:107-116). |
| Fechamento do mês (casos, hoje) | Folga na borda, mês fora do emprego e total da extra | Não medido | 240 min na folga; zero fora do emprego; dúvida se empregado sem vínculo; HE 120+60=180, indeterminada se uma parcela faltar | 11b | Três casos verdes e mês completo (C/he_diaria.py:102-111, C/fechamento.py:101-117). |
| Pausa fora da hora (f7h, backlog, hoje) | Pausa deslocada derruba tolerância das pontas | col28, 08/11, comp 11; 900 dias; 154 pessoas em novembro, 140 em dezembro; até 2.559 min | Pontas toleradas separadamente, inclusive no partido; conservar trabalho, noturno e HE | Fatia pequena | Caso de origem com atraso e antecipada zero; nenhum efeito indevido nas demais rubricas (C/pontualidade.py:95-108,180-205, x_7_medidas.txt:3). |
| Segunda pausa (backlog, hoje) | Uma pausa batida esconde a outra ausente | col221, único vínculo; dias e minutos não medidos | Desmarcada: dúvida; marcada: indenizar o suprimido; pausa única conserva a conta | Fatia pequena | Provar ambas batidas, cada uma ausente e pausa curta; conservar leitor do v2 (C/pausa_janela.py:77-94, C/intrajornada.py:48-60). |
| Justificativa aprovada com turno aberto (mapa, backlog, hoje) | Fatia 10 ainda deixa abono indeterminado | col789, 11/10, comp 10, 440 min | Completar o previsto com o abono aprovado; preservar demais dúvidas | Fatia pequena | Turno aberto aprovado abona o saldo; pendente e rejeitado continuam sem abono (T/test_v3_lavratura_dia.py:71, D/CORTES.md:922). |
| Extra recusada no reflexo (casos, hoje) | A recusa precisa valer também no descanso | Não medido; caso de 120 min | Zero de HE diária, semanal, base e reflexo | 11a/11b | Provar reflexo zero em dia comum e feriado (T/test_o280_fechamento.py:131-143, C/ajustes_semanais.py:118-161). |
| Instrumento de impacto (mapa, backlog, hoje) | Comparador precisa cobrir todas as rubricas, dúvidas e competências abertas | Frota atingida; condição atual não medida | Diferença por pessoa, rubrica e dono L-099 | 12a | Comparação pela porta independente, coluna em hora/minuto e medida única após candidata pronta (app/ponto/management/commands/diff_calculador.py:66-115, CLAUDE.md:39-59). |
| Provas dos leitores e propriedades (mapa, backlog) | Provar fechamento, DiaPago, espelho, PDF, TXT, rescisão e portas de retenção | Não medido | Mesma autoridade, partes somam total, idempotência, ordem independente, previsto independente do realizado | 12b | Bateria dos bloqueios e propriedades verde, esmeril publicado pela regra da porta (CLAUDE.md:39-59, BL:1796). | [nao verificado]
| Entrada escondida pela pausa (casos, backlog, hoje) | Entrada faltante pode parecer dia fechado | col37, 14/11, comp 11; col109, 05/10, comp 10 | Dúvida de entrada/saída; conservar pares fechados | 12 | Testar saída órfã ou turno aberto; AVISO se escapar das duas respostas (C/dia_e_pares.py:45-67). |
| BO do dia aberto (mapa, hoje) | Preservar trabalho confirmado | col349, 07/10, comp 10, 357 min | 357 min rotulados, dia aberto, sem inventar saída | 12 | Caso real verde (D/PROMPTS.md:1358). |
| BO do corte da jornada (mapa, hoje) | Preservar trabalho quando cadastro não descreve o dia | col577, 15/10, comp 10, 438 min | 438 min sem corte indevido, inclusive variante noturna | 12 | Dois casos verdes (D/PROMPTS.md:1358). |
| Folga colada no plantão (casos, hoje) | Folga cai na jornada da véspera no motor de hoje | col627, 18/12, comp 12, 654 min; 1 em 48.674 dias | Folga trabalhada do próprio dia | 12 | Caso real verde (D/RELATO.md:7, BL:1975). |
| F2b — jornada de 4 a 6h (mapa, hoje) | Pino do motor novo espera definição do cadastro | Não medido | Maior entre cadastro e piso de 15 min | 12 | Caso pela resposta de Ronald verde (B:3764, T/test_v3_intrajornada_julgada.py:76-88). |
| F7e — descanso gozado (mapa, hoje) | Pino do motor novo | Não medido | Trabalho 630, gozo 30, intra 30, HE 120 | 12 | Caso integral verde (B:3962). | [nao verificado]
| I28 — minuto fora do marco (mapa, hoje) | Pino do motor novo | Não medido | HE50 zero sem autorização | 12 | Reproduzir pela porta independente (B:5457, C/pausa_janela.py:109-120). |
| B27 — ordem das batidas (mapa, hoje) | Pino de propriedade fixa | Não medido | As 24 ordens dão 540 min e um mesmo dia | 12 | Prova das 24 ordens verde (B:5558, C/dia_e_pares.py:22-27). |
| Pergunta única de lei (hoje) | Cinco respostas ainda necessárias | Não medido | 60 automático conta como cadastro? D2: descanso 405/400 e 400/320; D3: reflexo FT 0/40 e parcela pendente 120 noturna separada ou não; D4: 180 a 50% ou 120+60 a 50%/100%; D5: 430/420 de descanso | Ronald | Uma decisão escrita para as cinco lacunas, com números; D1 já tem L-097 (app/escala/models.py:168, C/ajustes_semanais.py:96-161, C/he_diaria.py:77-79). |
| Ensaio da volta (mapa, hoje) | Contrato em papel pronto; ensaio pendente | Não medido | Motor antigo volta a pagar no mesmo dia; competências entregues intactas | 12 / Ronald | Ensaio verde com fotografia anterior, hashes, reversão, tempo medido e conferência do dinheiro (x_7_medidas.txt:5, bin/snapshot_o263_comp10.py:92-155, bin/restore_o263_comp10.py:122-192). |

**Ordem:** 11a em construção desde 12:14, depois 11b, fatia pequena e 12 (x_7_medidas.txt:4). A 11a tem teto de 280 linhas de produto e 340 de teste. A fatia pequena tem 60 e 120. Ambas têm duas voltas, RED antes, defeitos plantados, verificador, suíte inteira e APROVA-DIFF. Estouro fica guardado com AVISO (x_1_aval.txt:16-17). [nao verificado]

## NÃO SEGURA — 34

A resposta atual do motor novo fica registrada. Se a medição encontrar ocorrência que passe pela regra da porta, o item muda de parte (x_1_aval.txt:6).

| Pendência e origem | O que falta | Quem aparece | Resposta da regra | Dono | O que fecha |
|---|---|---|---|---|---|
| Sobras da fatia 2 (backlog, hoje) | Cura guardada; novo responde dúvida | Novembro: 8 sobras, 7 pessoas; dezembro: 8 sobras, 5 pessoas; B5/B8 zero | Até 10 pessoas por mês, DP decide; B5/B8 seguram se reaparecerem | DP | Lista dos 16 casos e destino das dúvidas (x_7_medidas.txt:2). |
| Feriado editado à mão (casos) | Novo responde dúvida nos dois casos | Zero em 25 dias editados | Folga posta à mão é repouso; feriado devolvido por desfazer troca não é | 12a | Medir na 12a, distinguir as duas origens (C/cadastro.py:68-69). |
| Recorte noturno longo (mapa, casos) | Falta prova do caso exato de 24h | Zero plantões de 24h, 11/2026 a 01/2027 | 1.440 min de relógio, sem duplicação | 12a | Medir na 12a e provar o caso (BL:1142, C/noturno.py:16-27). |
| Pausa indenizada e ponta tardia (casos, hoje) | Saldo semanal e noturno à espera | Não medido | Recusada: 51,428571 min; sem decisão: 45 à espera, zero noturno | 11a/12a | Confirmar pela lista única; se sobrar, medir na 12a (T/test_v3_ajustes_semanais.py:121-125, C/he_diaria.py:148-165). |
| Família dos segundos e frações (f7h, backlog, hoje) | Rateio pós-crédito, frações de retorno, ordem decimal e trecho semanal sem duração | 1.028 pessoas, 194 trechos, zero casos da família medida | Conservar o excedente de 1,14 s e a regra de menos de 1 s; propriedade de soma segue na 11a | 12a | Medir na 12a, separar diferença real de representação decimal (C/pontualidade.py:73,195-205, BL:1785). |
| Entrada às 04:55 (backlog) | Novo pode estender noturno por todo o turno 05–13 | Não medido | Aplicar a prorrogação da jornada pela L-035 e F10i | 12a | Medir na 12a e fechar o gabarito (C/noturno.py:23-27, D/CORTES.md:4991). |
| Tolerância 3+6 (f7h, backlog) | Novo cobra 9 min | Não medido | Régua cadastrada 5/10; interpretação desse caso pendente | 12a | Medir na 12a e obter resposta escrita se necessária (C/pontualidade.py:181-185). |
| Folga de escala incerta (f7g, f7h, backlog) | Novo pode responder dúvida ou conservar horas comuns conforme decisão | Não medido | Conservar trabalho confirmado; dúvida onde faltar classificação | 12a | Medir na 12a (C/he_diaria.py:94-116). |
| Dia misto (mapa, backlog) | Classificação por jornada falta na carga mensal; autorização da folga pode alterar devolução da pausa normal | Zero casos da variação de até 10 min; restante não medido | Cada jornada conserva suas próprias parcelas | 11b/12a | Medir na 12a; provar alimentação por jornada (C/fechamento.py:133-139, T/test_v3_he_diaria_dos_julgados.py:129-140). |
| Devolução incerta dentro da tolerância (backlog) | Novo deixa HE à espera mesmo quando ambas hipóteses dão zero | Não medido | Zero quando ambas respostas possíveis são zero | 12a | Medir na 12a (C/he_diaria.py:148-154). |
| Pausa encurtada (backlog) | Espera indeterminada com saída fora da tolerância, inclusive SDF e pré-assinalada | Não medido | Reconhecer a parcela efetivamente determinável | 12a | Medir na 12a (C/he_diaria.py:148-154). |
| Origem da pausa (f7g, f7h, backlog) | Pausa residual sem motivo, fora do turno, folga com/sem célula, ausência de `intervalo_livre` | Não medido | Cadastro e pausa julgada, com dúvida explícita quando necessário | 12a/DP | Medir na 12a; lista ao administrador para cadastro irregular (C/cadastro.py:73-89, C/pausa_janela.py:75-96). |
| Pausa não marcada sem cadastro (backlog) | Jornada superior a 6h pode indenizar sem aviso de cadastro | Não medido | Piso legal e motivo da dúvida de cadastro | 12a | Medir na 12a (C/intrajornada.py:35-60). |
| Devolução entre jornadas (backlog) | Pode duplicar; limite de 600 segundos escrito duas vezes | Não medido | Cada minuto devolvido uma vez; tolerância diária única | 12a | Medir na 12a e provar limite e soma (C/intrajornada.py:89-98). |
| Pendências de dia vizinho e bloco (backlog) | H7 e repetição de pendência por bloco | Não medido | Pendência pertence ao dia e fato corretos | 12a | Medir na 12a (BL:3597). |
| Origem das causas (backlog) | Causas iguais perdem origem; dia abonado acima do previsto+4h perdeu uma das duas | Não medido | Publicar cada causa necessária à decisão | 12a | Medir na 12a (C/lavratura_dia.py:106-116, BL:3616). |
| Régua CCT desligada (backlog) | Fábrica e carga em lote divergem | Não medido | Respeitar o parâmetro vigente da empresa | 12a | Medir na 12a (app/core/regua_cct.py:532-540). |
| Hora noturna simples fora do 12x36 (f7g, f7h, backlog) | Cadastro ainda não representa a convenção PR000573 | Não medido | Publicar dúvida prevista no corte | 12a/Ronald | Medir na 12a antes de reativar o sindicato (D/CORTES.md:4997, C/ajustes_semanais.py:61-62). |
| Tolerância sindical inferior à legal (backlog) | Cadastro antigo pode fornecer valor positivo inferior ao piso | Não medido | Aplicar a régua válida pela lei | 12a/DP | Medir na 12a (C/pontualidade.py:181-185). |
| Célula com vínculo encerrado (backlog) | Novo avisa sem vínculo quando outro cobre o dia | Não medido | Identificar a divergência de cadastro corretamente | 12a/DP | Medir na 12a (C/cadastro.py:51-57, BL:3616). |
| Selo da porta única (f7g, f7h, backlog) | Atribuição indireta, `getattr`, `partial`, pasta excluída e carga da régua podem escapar do selo | Não medido | Uma autoridade para cada decisão | 12a | Medir na 12a se há leitor divergente e provar os caminhos indiretos (T/test_s5b_porta_unica.py:38-83, BL:3597). |
| Consultas da escala certa (f7h, backlog) | Consulta por dia e pessoa | Não medido | Usar a escala certa do dia da jornada | 12a | Medir na 12a o custo e a eventual divergência (C/dia_e_pares.py:108-119). |
| Recusa vencida do sistema (backlog) | Falta prova com carregador lendo do banco | Não medido | Recusa vigente conforme decisão existente | 12a | Medir na 12a e executar caso realista (C/dia_e_pares.py:96-103). |
| Crédito parcial no dia anterior (f7g, f7h, backlog) | Comparador antigo pode atribuir crédito ao dia vizinho | Não medido | Abater no próprio dia | 12a | Medir na 12a pela porta independente (T/test_v3_lavratura_dia.py:177-205). |
| Casos de pausa faltantes (backlog) | Pausa batida em marcada, SDF, 12x36 por duração, fronteira de 241 min | Não medido | Aplicar o cadastro e piso de cada jornada | 12a | Medir na 12a e acrescentar casos se pertinentes (BL:3616). |
| Casos de marcas e abonos faltantes (mapa, backlog) | Ausência em folga, marca solta, dois turnos com um relâmpago, abono atravessando marco | Não medido | Dúvida ou número conforme cada fato julgado | 12a | Medir na 12a e completar cobertura (BL:3616, C/dia_e_pares.py:45-72). |
| Base autorizada de 240 min (backlog) | Prova específica da base | Não medido | Reconhecer o excedente autorizado na janela | 12a | Medir na 12a e provar o gabarito (BL:3616). |
| Banco de horas (mapa) | Novo publica saldo sem resposta | Não medido | Saldo informativo aguarda tratamento próprio | 12a/Ronald | Medir na 12a e manter o saldo fora da conta autorizada (C/fechamento.py:115-117, D/CORTES.md:5005). |
| Média mensal 12x36 e reflexo de ciclos (mapa, hoje) | Média e determinadas parcelas continuam sem resposta | Não medido | Encaminhar a questão ao jurídico; respeitar exclusões da conta semanal | 12a/Ronald | Medir na 12a e obter decisão (C/fechamento.py:79-117, D/CORTES.md:4999-5002). |
| Lastro I19 e saldo da matriz (mapa) | Regras antigas e cobertura específica por conferir | Não medido | Cada caso deve ter resposta de lei existente | 12a | Medir na 12a e completar o catálogo conforme a porta (D/RELATO-ARQUIVO.md:392,762-765). |
| Nove pinos do motor velho (mapa, hoje) | F2b velho, F10h intervalo e cauda, F7g, F7c, A6, C6c, FN2 e FD6 | Não medido | Retirar os pinos na troca, preservando os gabaritos vigentes | 13 | Reapontar ou retirar os nove testes no ato da troca (B:1420,1748,1762,1997,2169,2373,3422,6432,6461). | [nao verificado]
| Convergência e testes antigos I25 (mapa, backlog) | Autoridade do fechamento, leitores antigos, horizonte de escala e vão de seis horas; 51 testes mapeados | Não medido | Todos passam a ler a autoridade nova | 13 | Transferência única após autorização e reapontamento das guardas vivas (D/RELATO-ARQUIVO.md:1234-1238, BL:3616). |
| Separadores por classe (backlog) | Repetem critérios de 8h/0/3h do caminho antigo | Não medido | Separação pela jornada julgada | 12a | Medir na 12a (C/dia_e_pares.py:36). |
| Juízo duplicado do relâmpago (f7g, f7h) | Pontualidade e intra ainda reconhecem o mesmo defeito separadamente | Não medido | Uma resposta de dúvida pela autoridade existente | 12a | Medir na 12a; conferir consistência dos leitores (C/pontualidade.py:138-139, C/intrajornada.py:74-76). |

**Obras com linha própria:** O287 — ver BACKLOG (1796), O300 (1809), O304 (1813), O316 (1825), O-DIA-PAGO S5 (1305).
- V3-RETOMA — ver BACKLOG (1133), V3-RETOMA-PERIODOS-DA-CELULA (1134), V3-RETOMA-FILA (1146), V3-HE-NOTURNA-POR-PECA (1136), V3-AUTORIDADE2-DIVERGE (2118), V3-ALIMENTACAO-VAZIA (2119).
- V3-BATERIA-DE-CASOS-PELA-REGRA-SALDO — ver BACKLOG (1787), DEGRAU-HE-100-CADASTRO (1056), O270 (1775), DIA-DA-BATIDA-JUIZ-UNICO (1951), VAO-DA-JORNADA-JUIZ (2446), FOLGA-COLADA-NO-PLANTAO (1975).

## DEPOIS DA TROCA — 2

| Pendência e origem | O que falta | Quem aparece | Resposta da regra | Dono | O que fecha |
|---|---|---|---|---|---|
| Retirada do motor antigo (mapa, hoje) | Código permanece enquanto valer a volta | Não medido | Preservar o retorno no mesmo dia | Ronald | Encerrar expressamente o período de retorno (x_1_aval.txt:15). |
| Textos antigos (backlog) | Redação desatualizada da régua e frase invertida no teste de recusa | Não medido | Texto coerente com a regra vigente | Fatia posterior | Corrigir os dois textos (app/core/regua_cct.py:264-270, T/test_o273_recusa_do_sistema_envelhece.py:511). |

- O284 — ver BACKLOG (1793), GESTAO-HE-FATIA-2-LOTE-E-LIMITE (1468), HE-OCORRENCIA-COMO-LINHA (1470), LOTE-ATRASO-ADMITIDO (1483), APOSENTA-ORACULO-1112-1645 (2981).

Ideias novas entram nesta parte até a troca (x_1_aval.txt:18).

## FECHADO DESDE 29/12

Fechos identificados por leitura do código, testes existentes ou registro de hoje. [nao verificado]

- Fatias 1 a 10 entregaram o caminho independente de dia, pares, pausa, janela, cadastro, régua e conta diária/semanal, com as exceções abertas acima (C/dia_e_pares.py:20-69, C/cadastro.py:27-89, C/fechamento.py:120-141).
- Extra declarada autorizada com atraso compensando, entrada antecipada, recusa em folga/feriado, limite de 120, HE100, cota incompatível, empate de cotas e falta artificial do mapa de intra têm tratamento e testes (T/test_v3_he_diaria_dos_julgados.py:12-110,143-155).
- Descanso entre blocos da mesma jornada, intervalo partido e HE de 30 min têm prova escrita (T/test_v3_he_diaria_dos_julgados.py:121-127).
- Prorrogação por jornada e caso F10i estão tratados, incluindo noite inteira na pausa (T/test_v3_noturno_dos_julgados.py:118-120,161-165).
- Crédito parcial do próprio dia e lavratura de dia coberto foram implementados. A justificativa aberta é o saldo já listado (BL:1044, T/test_v3_lavratura_dia.py:43-71,177-205).
- Tolerância cadastrada e resto inferior a um segundo na soma diária têm tratamento (C/pontualidade.py:73,181-185).
- Reflexo com as duas unidades: base 60+17,14=77,14, reflexo 12,86, confirmado pela leitura dos casos de hoje (C/ajustes_semanais.py:118-152).
- Contrato escrito da volta e nova contagem das 32 sobras foram concluídos (x_7_medidas.txt:2,5).

**Limite desta leitura:** conferidos os 13 decoradores de falha esperada em B:1420-6461. A cópia tem código mais recente que suas linhas do BACKLOG, mas não contém metadados Git. Histórico Git, execução dos testes, suíte e ensaio [nao verificado]. Nenhum arquivo foi alterado. [nao verificado]

## 02/01 12:24 · sessao 14769e1ea9bd · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 10 | proximo: corrigir a passagem ao Resolver depois da falha da lista | onde: app/templates/chamados/painel_gestao.html:325

**BLOQUEIA:** a Central está em B. Escolho A, o servidor grava A na sessão, mas a resposta se perde. A cura devolve campo e lista a B e encerra a pendência. Ao clicar Resolver, abre A pela sessão. Essa divergência acontece depois do tratamento da falha. `app/core/filtro.py:79-81`, `app/templates/chamados/painel_gestao.html:325,624,634`, `app/chamados/views_resolver.py:451`.

O próprio teste simula a perda da resposta depois de o servidor atender ao pedido, mas não confere a sessão nesse cenário. `app/core/tests/navegador_com_portas.py:164-168`, `app/chamados/tests/test_supervisor_grudado.py:199-206`.

**1. Cobrar todos:** correto. A prévia, a contagem e o envio seguem o mesmo supervisor. O envelope conserva o recorte anunciado. `app/templates/chamados/painel_gestao.html:71-105`, `app/chamados/views_cobrar.py:164-178,243-246`.

**2. Validar em lote:** correto. A prévia recebe o supervisor do campo, o servidor filtra as perguntas e o formulário conserva o recorte. Uma prévia atrasada pode aparecer, mas sua confirmação divergente é impedida. `app/templates/chamados/painel_gestao.html:17,312`, `app/chamados/views_cobrar.py:467-478`, `app/templates/chamados/partials/_lote_preview.html:21-23`.

**3. Falha da lista:** os três eventos de erro restauram o campo, encerram a pendência e avisam. Pedidos com outro alvo e pedidos abandonados ficam fora desse tratamento. `app/templates/chamados/painel_gestao.html:323-326`, `app/static/js/htmx-1.9.10.min.js:1`. Disparo real por tempo esgotado [nao verificado].

**4. Troca com caixa aberta:** ambos os atos impedem o envio divergente. Reabrir calcula nova prévia. `app/templates/chamados/painel_gestao.html:17,89,312`, `app/templates/core/_drawer_generico.html:13-14,103-104`.

**5. Sem campo:** continua usando o supervisor efetivo da lista, inclusive Todos. `app/templates/chamados/painel_gestao.html:105,317`.

**6. Arquivamento:** o POST conserva o filtro, o corte de idade e a conferência de permissão. `app/chamados/views_arquivar.py:114-167`. Os lotes próprios do Resolver conservam suas portas e envelopes. `app/templates/chamados/partials/_js_resolver.html:479-523`, `app/chamados/views_resolver.py:387-443`.

**7. Provas:** a retenção HTTP é real. O teste novo exige lista antiga enquanto abre a caixa e confere os pedidos e efeitos. O `subTest` registra falhas e a transação desfaz a cena. `app/core/tests/navegador_com_portas.py:164-178`, `app/chamados/tests/test_supervisor_grudado.py:196-206`.

- Fila nova 1 — `test_central_rapida` ficou mais frouxo. A leitura de `dataset.supervisor_id` dentro da função auxiliar satisfaz a expressão mesmo se o supervisor sair do corpo da cobrança. `app/chamados/tests/test_central_rapida.py:263-266`.
- Fila nova 2 — completar a prova de tempo esgotado, falha de outro pedido, aviso após resposta e reabertura das caixas. `app/chamados/tests/test_supervisor_grudado.py:194-206`.

**8. Teto:** contagem manual das adições de x_7, **165/168 de programa e 305/305 de teste**. Numstat local e os 168 declarados em x_4 [nao verificado]. [nao verificado]

Fila 10 = oito itens anteriores de x_3 e dois novos. Execução do RED desta volta e seus mutantes [nao verificado].

## 02/01 12:22 · sessao 39a02fa03a02 · O-PROJECOES · leitura · origem=Code

RESUMO: achado 4 | proximo: construtor do arquivo de teste | onde: app/chamados/services/lista_resolver_lavrada.py:138

**Achados**

1. `--pessoa` reconstrói o alcance individual, mas lê a fila e o retrato de HE da frota inteira. O teste existente confirma essa leitura global. `app/chamados/tests/test_resolver_lavrado.py:810`.
2. Cada uma das três vigias consulta os chamados vivos de hoje e ontem de todas as empresas. `app/ponto/services/vigia_de_hora.py:159`.
3. O teto de 500 impede a relavra de uma pergunta por pessoa numa única rodada dos três tamanhos. `app/chamados/management/commands/lavrar_perguntas_stale.py:63`.
4. As ausências e a vigia precisam de entrada faltante, enquanto o alerta crítico precisa de entrada existente e saída faltante. O plantio precisa de variantes independentes. `app/ponto/management/commands/detectar_ausencias.py:398`, `app/ponto/management/commands/processar_alertas_turno.py:94`.

O aval é compatível com o papel de leitura e o padrão da obra. `.claude/skills/codex-e-agentes/SKILL.md:16`, `CLAUDE.md:325`, `app/docs/PLANO-PADROES.md:11`. Registro dos dois avais de 02/01 no CORTES.md da cópia [nao verificado].

## 1. reconstruir_lista_resolver — 600 s

- **Leitura:** ChamadoColaborador vivo de qualquer idade, DisputaSupervisao, PerguntaDisputa, DecisaoPergunta, Colaborador, Empresa, Posto, Praca. Particiona toda a fila antes do recorte. `app/chamados/services/resolver.py:42`, `:65`, `:151`, `:242`, `app/chamados/services/raiox.py:72`.
- Lê MetricaSnapshot de HE da competência corrente e anterior ainda aberta, DecisaoHE vigente, exportações e competências pagas. `app/ponto/services/gestao_he.py:69`, `:412`, `:502`, `app/ponto/services/he_pendente_lavrado.py:261`, `:330`, `app/folha/services/competencia_paga.py:30`.
- Para os casos selecionados, lê batidas históricas, perguntas, decisões, ausências, células, vínculos, testemunhas do marco e PerguntaNoAparelho. Carga de perguntas por mês do fato, com margem e histórico de turnos. `app/chamados/juizes.py:181`, `:2657`, `:2825`, `app/chamados/services/carga_pergunta_viva.py:67`, `app/chamados/services/resolver_caso.py:521`, `app/chamados/services/pergunta_no_aparelho.py:59`.
- **Grava:** CasoResolverLavrado em lotes de 50 pessoas, exclui excedentes, publica AvisoResolver de controle, confirma avisos pendentes/falhos e purga confirmados há sete dias. `app/chamados/services/lista_resolver_lavrada.py:32`, `:248`, `:273`, `:407`, `:474`.
- **Custo:** proporcional aos casos, perguntas e dias de HE. Ordenações crescem acima de uma passada linear. A seleção de testemunhas em memória pode cruzar perguntas × batidas do lote. Trava e controle têm custo fixo. `app/chamados/services/lista_resolver_lavrada.py:138`, `:205`, `app/chamados/services/carga_pergunta_viva.py:20`, `:185`.
- **Mínimo adicional:** retrato HE já publicado para todos, com dia acima do limite e sem decisão vigente. Perguntas datadas, respostas e testemunhas reais. Plantar fotografia anterior, avisos e divergências para exercitar atualização, exclusão e confirmação. `app/ponto/services/gestao_he.py:412`, `app/chamados/services/lista_resolver_lavrada.py:205`, `:453`.
- Guardas: trava ocupada retorna OCUPADO, transação externa ou competência inválida levanta erro, ausência de retrato elimina HE, fonte vazia elimina lotes, chaves duplicadas impedem publicação. `app/chamados/services/lista_resolver_lavrada.py:46`, `:430`, `:471`, `app/chamados/services/resolver.py:73`.
- **Chamada:** `call_command('reconstruir_lista_resolver','--apply')` e `call_command('reconstruir_lista_resolver','--apply',pessoa=pk)`. Advisory lock por schema, transação própria REPEATABLE READ, stdout JSON e filtro de logging. Envio direto ou processo filho [nao verificado]. `app/config/crons.py:434`, `app/chamados/management/commands/reconstruir_lista_resolver.py:16`, `:53`, `app/chamados/services/lista_resolver_lavrada.py:442`.

**Individual:** `_alcances` fecha transitivamente ChamadoColaborador, PerguntaDisputa e CasoResolverLavrado. Pode incluir outras pessoas vinculadas. A partição de chamados e a leitura de HE continuam globais. O filtro por pessoa vem depois. Medir a mesma pessoa, com o mesmo acervo próprio, nos três tamanhos e registrar esse crescimento no AVISO. `app/chamados/services/lista_resolver_lavrada.py:93`, `:138`, `:448`, `app/chamados/services/resolver.py:42`, `:159`.

## 2. lavrar_perguntas_stale — 300 s

- **Leitura:** perguntas apontadas a chamados vivos, de qualquer idade. Cinco consultas agregam os maiores marcos históricos de Batida, CelulaDia e PerguntaDisputa dos respectivos colaboradores, limitados ao instante medido. `app/chamados/management/commands/lavrar_perguntas_stale.py:56`, `app/chamados/veredito_lavrado.py:151`, `:177`, `:191`, `:202`.
- Por pergunta escolhida, o juiz lê DecisaoPergunta, escala/vínculo, célula, batidas vinculadas ou no slot ±20 minutos, turno do dia do fato e LogAuditoria de retratação. O pareamento pode alcançar todo o histórico. `app/chamados/juizes.py:270`, `:323`, `:396`, `:466`, `:780`, `app/ponto/turnos.py:3261`.
- **Grava:** veredito_lavrado, julgado_em e janela_expira_em. O `post_save` ainda chama o fechamento de beco após commit, relendo disputa e suas perguntas/decisões e eventualmente fechando-a. Os três campos da lavra não acordam diretamente o outbox. `app/chamados/veredito_lavrado.py:263`, `app/chamados/signals.py:254`, `:282`, `app/chamados/models.py:4038`, `app/chamados/services/becos.py:25`, `:80`.
- **Custo:** varredura integral proporcional ao acervo vivo, cinco agregações de marcos e até 500 julgamentos por rodada. Relavras sucessivas de perguntas da mesma disputa podem repetir a leitura de suas irmãs. `app/chamados/services/raiox.py:36`, `app/chamados/management/commands/lavrar_perguntas_stale.py:85`, `app/chamados/services/becos.py:30`.
- **Mínimo adicional:** pelo menos uma pergunta stale por pessoa, destinada a chamado vivo, de hora respondida com slot derivável e sem batida correspondente. Carimbo vazio ou antigo garante candidatura. Pergunta de escolha pode terminar pelo carimbo sem alcançar o caminho caro. `app/chamados/services/raiox.py:42`, `app/chamados/juizes.py:821`, `:903`.
- **Teto:** 500 por padrão, escolha crescente de PK pela ordenação do modelo, `stale[:teto]`. Sobra informada antes das escritas: `max(S−500,0)`. `app/chamados/models.py:4459`, `app/chamados/management/commands/lavrar_perguntas_stale.py:36`, `:63`.
- Para S stale, mínimo de `ceil(S/500)` rodadas sem fatos novos. Com uma por pessoa, são 2, 4 e 10 rodadas para 600, 1.800 e 5.000. Recontar após cada rodada, pois o sinal de beco pode alterar o universo. `app/chamados/services/raiox.py:36`, `app/chamados/signals.py:254`.
- Congelar relógio e drenar até a varredura devolver zero, mantendo chamados vivos. Medir então a rodada vazia, que ainda paga a varredura e contagens. Guardas são universo vazio, alvo vazio e ausência de `--apply`. `app/chamados/management/commands/lavrar_perguntas_stale.py:68`, `:78`.
- **Chamada:** `call_command('lavrar_perguntas_stale','--apply')`. Manter sinais e commits reais. Stdout e logging, atomic por save. Trava geral, envio direto ou processo filho [nao verificado]. `app/config/crons.py:450`, `app/chamados/models.py:4365`.

## 3. detectar_ausencias — 300 s

- **Leitura:** Colaborador ativo, Empresa ativa/em rollout, User com login numérico de 11 dígitos, vínculo vigente. Hoje e ontem: CelulaDia, EscalaColaborador, TipoEscala, FolgaDia, feriados, Ausencia, OrdemSubstituicao, chamado do dia. `app/colaboradores/queries.py:20`, `:55`, `app/ponto/management/commands/detectar_ausencias.py:100`, `:137`, `:339`, `:368`.
- Pareamento lê Batida apurável histórica inteira, células e vínculos na extensão histórica. O repasse lê chamados de cobrança da pessoa sem limite de idade e perguntas/disputas relacionadas. `app/ponto/turnos.py:3261`, `app/ponto/management/commands/detectar_ausencias.py:808`, `app/chamados/services/disputa_emissao.py:1070`.
- **Grava:** chamados, trilhas, EventoCelula, DisputaSupervisao e PerguntaDisputa. Pode fechar chamados, ocorrências e pautas. `app/chamados/models.py:1065`, `app/chamados/services/disputa_emissao.py:1183`, `:1404`, `app/ponto/management/commands/detectar_ausencias.py:845`.
- **Custo:** linear em pessoas com histórico fixo. Segmentos de vínculo × batidas e procura em turnos acumulados podem crescer acima de linear no histórico. Repasse transitivo limitado a 128 passadas. `app/ponto/turnos.py:1298`, `:1314`, `:2072`, `app/chamados/services/disputa_emissao.py:1068`.
- **Mínimo adicional:** turno válido, histórico de adesão, dia trabalhado, ata com lâmpada de entrada apagada, sem batida nem chamado batida_ausente daquele dia. Sem isenção, cobertura, substituição, feriado impeditivo, régua degenerada ou competência entregue. `app/ponto/management/commands/detectar_ausencias.py:100`, `:308`, `:349`, `:368`, `:429`, `:607`, `:750`, `app/chamados/services/disputa_emissao.py:1009`.
- **Hora:** entrada inventada 07:05, medir 07:37 (+32 min), calma 06:57, véspera encerrada. Todos precisam de entrada prevista já vencida e turno ainda aberto. O teto é inclusivo aos 30 min. `app/ponto/services/cartorio.py:934`, `app/ponto/management/commands/detectar_ausencias.py:465`.
- Guardas adicionais: escala/horário ausente, limbo, dia sem trabalho, entrada presente, chamado preexistente em qualquer estado e dry-run. Ata sem lâmpada pode impedir a fabricação da pergunta. `app/ponto/management/commands/detectar_ausencias.py:179`, `:308`, `:398`, `:429`, `app/chamados/services/disputa_emissao.py:1009`.
- **Chamada:** `call_command('detectar_ausencias')`. Push supervisão e colaborador, trava transacional por pessoa e repasse. Cobertura: IDs avaliados, abertos e perguntas nascidas. `app/config/crons.py:420`, `app/ponto/management/commands/detectar_ausencias.py:460`, `:790`, `:808`, `app/chamados/models.py:1001`.

## 4. processar_alertas_turno — 300 s

- **Leitura:** ativos com empresa ativa, usuário numérico e onboarding completo. Batida desde agora−36h. Recomposição TurnoMaterializado de D−2 a D+1 lê histórico apurável inteiro, células, DNA e vínculos. `app/colaboradores/queries.py:20`, `:37`, `app/ponto/management/commands/processar_alertas_turno.py:49`, `:59`, `app/ponto/turnos.py:3261`.
- Depois lê TurnoMaterializado desde a data de agora−36h, Ausencia, escala, AlertaTurno, chamados do turno e cobrança histórica da pessoa no repasse. `app/ponto/management/commands/processar_alertas_turno.py:75`, `:96`, `:153`, `:304`, `:371`.
- **Grava:** TurnoMaterializado por delete/bulk_create, EventoCelula no fechamento, ChamadoColaborador, AlertaTurno, Justificativa, disputa, perguntas e trilhas. `app/ponto/nucleo.py:60`, `:89`, `app/ponto/management/commands/processar_alertas_turno.py:304`, `:324`, `:392`.
- **Custo:** linear em pessoas e turnos com histórico fixo, multiplicado por segmentos × batidas, reprocessamento dos chamados órfãos e destinatários das notificações. `app/ponto/turnos.py:2073`, `app/chamados/services/disputa_emissao.py:1186`, `app/chamados/push_utils.py:89`.
- **Mínimo adicional:** onboarding, entrada e intervalos completos quando previstos, saída final ausente; escala rígida com `permite_hora_extra=False`, ausência de alerta pos_20 e chamado crítico do dia. Sem isenção, ausência, célula absolutória ou competência entregue. `app/ponto/management/commands/processar_alertas_turno.py:81`, `:96`, `:106`, `:134`, `:304`, `app/chamados/models.py:1065`.
- **Hora:** saída prevista 19:05, medir 19:25 (+20), calma 19:35 (+30). O juiz aceita pos_20 ±240 s. Às 19:35 ainda recompõe e percorre turnos, sem lembrete. `app/ponto/turnos.py:3677`, `app/ponto/management/commands/processar_alertas_turno.py:121`.
- Guardas: turno fechado vai ao reconciliador, entrada ausente, fim indefinido, janela vazia, HE permitida, alerta duplicado, porta recusada, repasse vazio e justificativa existente. `app/ponto/management/commands/processar_alertas_turno.py:83`, `:94`, `:106`, `:121`, `:304`, `:371`, `:392`.
- **Chamada:** `call_command('processar_alertas_turno')`. Cobertura de N IDs em recompute, pos_20, chamado e justificativa. Webpush direto importa `pywebpush.webpush` dentro do método; este é o dublê adicional obrigatório. `app/config/crons.py:418`, `app/ponto/management/commands/processar_alertas_turno.py:247`, `:286`, `app/ponto/tests/test_alertas_turno.py:192`.

## 5. vigia_de_hora — 600 s por empresa

- **Leitura:** ChamadoColaborador batida_ausente vivo de hoje/ontem global, CelulaDia trabalhando de hoje/ontem da empresa. O cartório lê cadastro, vínculos, batidas D−1 a D+2 e adesão/pareamento histórico, ausências, chamados, perguntas e decisões. `app/ponto/services/vigia_de_hora.py:23`, `:159`, `app/ponto/services/cartorio.py:133`, `:1380`, `:1440`, `:1610`, `app/ponto/turnos.py:3261`.
- **Grava:** célula, ata, veredito, carimbos, chamados, perguntas, reconciliações e eventos. Custo linear por pessoa com histórico fixo, cruzamentos de chamados do dia e histórico de batidas. Trava por empresa tem custo fixo. `app/ponto/services/cartorio.py:1158`, `:1847`, `:1996`, `:2209`, `app/ponto/services/vigia_de_hora.py:144`.
- **Mínimo e hora:** 07:38 (+33 min da entrada 07:05), calma 06:58. Célula de hoje com DNA, sem carimbo atual, histórico anterior apurável e nenhuma batida apurável desde 04:05 até o corte. Chamado vivo do dia também força passagem mesmo com batidas suficientes. `app/ponto/services/vigia_de_hora.py:70`, `:165`, `:176`, `app/ponto/services/cartorio.py:1440`.
- Guardas: `em_curso`, desligado/isento, ontem fora da janela de encerramento+60 min, nenhum marco vencido, batidas suficientes, impressão igual, sem grade, competência entregue, adiamento pela ordem de travas. `app/ponto/services/vigia_de_hora.py:54`, `:146`, `:167`, `:176`, `app/ponto/services/cartorio.py:1673`, `:1680`, `:2440`.
- Ramo adicional de prazo: todos marcos vencidos, lê EventoCelula e DecisaoHE. Exige limite HE positivo, ativo, célula julgada, competência aberta, turno encerrado, sem decisão nem evento válido após encerramento. Exercitável com pares completos no fim+33 min. `app/ponto/services/vigia_de_hora.py:88`, `:106`, `:174`, `app/ponto/services/ponta_pequena.py:39`.
- **Chamada:** `call_command('vigia_de_hora','--apply',empresa=emp.pk)`. A grade expande três empresas com passo zero. `app/config/crons.py:17`, `:423`, `:2041`.
- `TransactionTestCase`, plantio confirmado em autocommit, três fios em `ThreadPoolExecutor(3)`, `Barrier(3)`, conexão própria por fio, fechamento em `finally`, patches e relógio comuns instalados antes da largada. Medir cada empresa e o tempo até todas terminarem. `app/chamados/tests/test_resolver_lavrado.py:119`, `:127`, `app/ponto/services/vigia_de_hora.py:144`, `:189`. Execução concorrente do novo ensaio [nao verificado].

## 6. Dublês e desenho do arquivo

- Para as três rotinas de relógio, usar `chamados.fcm_utils.push_fcm` com retorno de sucesso e `pywebpush.webpush`, preservando leitura de subscriptions, grupos e setores. O dublê do x_3 em `chamados.push_utils._enviar_push_usuario` também funciona, mas suprime essa leitura. Plantar token fictício, subscription ativa e destinatário de supervisão por empresa. `app/chamados/fcm_utils.py:49`, `:108`, `app/chamados/push_utils.py:12`, `:89`.
- FCM real lê arquivo de credencial e usa rede. Webpush usa rede. Os comandos escrevem stdout; a grade redireciona para arquivos de log. Processo filho interno [nao verificado]. `app/chamados/fcm_utils.py:10`, `:88`, `app/chamados/push_utils.py:40`, `app/config/crons.py:2047`.
- As cinco entradas da grade são diárias, sem restrição semanal. Para as três temporais, o dia precisa ser trabalhado segundo o vínculo/célula. Teto global de envio não identificado nos laços diretos; existem deduplicação por alerta, ausência de canal e silêncio de push. `app/config/crons.py:418`, `:420`, `:423`, `:434`, `:450`, `app/ponto/management/commands/processar_alertas_turno.py:304`, `app/chamados/services/disputa_emissao.py:2065`.
- Horários e composição da maior turma real [nao verificado]. Sincronizar o horário das turmas inventadas para alcançar todos. Plantios independentes, inclusive entre pico e calma, com batidas e carimbos temporais até o instante congelado. `app/ponto/services/cartorio.py:954`, `app/ponto/turnos.py:3677`.

**Ampliação do x_3, item 9 — orçamento estimado [nao verificado]:**

| Método | Acréscimo de linhas |
|---|---:|
| `plantar_cadastro` — onboarding e canais fictícios | 8 |
| `preparar_hoje(rotina, instante)` — variantes de células, batidas e atas | 27 |
| `preparar` — retrato HE, stale e fotografia anterior | 12 |
| `medir` — intervalos por comando, relógio, argumentos e dublês | 15 |
| `drenar_stale` — sobra, rodadas e rodada vazia | 15 |
| `medir_vigias` — largada simultânea, consultas por conexão | 23 |
| `test_cenario_e_cobertura` — testemunhas das cinco e individual | 19 |
| **Acréscimo / total estimado** | **119 / 314** |

Manter os três tamanhos e métodos `ensaio_`, com relógio monotônico real, plantio fora da medida e contador SQL por conexão. `app/chamados/tests/test_resolver_lavrado.py:873`, `app/chamados/tests/e4b_c4_medir_queries.py:49`. Se ultrapassar 320 linhas, retirar primeiro o ensaio adicional do ramo de prazo pós-saída da vigia. Preservar as doze medidas, pico/cal­ma, individual e drenagem exigidos pelo aval. Programa: zero linhas. Cabimento efetivo e faixas de quebra [nao verificado].

## 02/01 12:21 · sessao ff593e7e880f · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: comprovar o ensaio a 256 MB e conferir os impedimentos | onde: x_3_troca.txt:121-138 [nao verificado]

**Quatro pontos da 6ª rodada**

1. Fechou. Os segundos são calculados ao encerrar a vigia. Outra espera de até 900 s recolhe as rotinas restantes e identifica as ainda vivas. x_3_troca.txt:177-197,505-511.
2. Fechou. Garante a conferência do banco ou a volta, registra as pendências manuais e mantém a vigia por mais 600 s. x_3_troca.txt:42-60.
3. Fechou. Restaura o arquivo guardado antes da inspeção, limitada a 10 s. x_3_troca.txt:376-393.
4. Fechou. Duas leituras divergentes provocam a volta, inclusive na foto final, religando a vigia. Ensaio da mudança do teto de memória confirmado. x_3_troca.txt:421-426,445-454; x_5_ensaio.txt:89-97.

**Conferência do aval**

- (a) Reserva, trava e impedimentos contemplados. x_6_lancador.txt:10-20; bin/sombra_trava.sh:21-39; x_3_troca.txt:330-353.
- (b) Duas cópias integrais, conferência por `pg_restore -l`, número de tabelas, hora e tamanho. x_3_troca.txt:141-158.
- (c) Configuração comparada, arquivo guardado, recriação exclusiva do banco, sem baixar imagem nem apagar volume. x_3_troca.txt:171-174,230-256,323-327.
- (d) Vigia independente, prazo de 120 s, volta automática, serviços e batida verdadeira contemplados. x_3_troca.txt:278-296,376-393,480-502.
- (e) Vigia das pautas pela porta dos crons, segundos e identificação das rotinas contemplados. x_3_troca.txt:503-511; bin/cron_run.sh:9-14.
- Janela e ato único protegidos. x_3_troca.txt:330-353; x_4_alvo.txt:25-27.

**Observações**

1. Ensaio obrigatório a 256 MB com vigia completo [nao verificado]. A guarda impede a troca sem o resultado exigido. x_3_troca.txt:135-138.
2. Se a própria volta terminar sem resposta, a contagem ainda pode avançar depois do encerramento da vigia. Caso excepcional para conferência manual. x_3_troca.txt:396-408,458-463.
3. Reserva efetiva, impedimentos vazios, cópias concluídas e publicação do AVISO à noite [nao verificado].
4. Anexos ausentes da cópia. Conferência feita pelo dado raspado. Igualdade com o roteiro de produção [nao verificado]. O lançador exige essa igualdade. x_6_lancador.txt:9.

**Segura a largada:** faltar qualquer condição obrigatória, especialmente a prova do ensaio a 256 MB. x_1_aval.txt:3; x_3_troca.txt:135-138,342-349.

## 02/01 12:20 · sessao 5e648228110b · - · - · origem=Ronald (tmux)

Filas conferidas nas linhas 1785, 3597 e 3616 de `app/docs/BACKLOG.md`. Os resultados detalhados, pendências consolidadas e provas dos casos fechados foram enviados ao agente principal.

A execução da bateria permanece [nao verificado]. O histórico Git está indisponível nesta cópia [nao verificado]. Nenhum arquivo foi modificado.

## 02/01 12:20 · sessao 38f1ff0cf564 · - · - · origem=Ronald (tmux)

- Obras com registro próprio no BACKLOG: O284 (1793), O287 (1796), O300 (1809), O304 (1813), O316 (1825), O-DIA-PAGO S5 (1305), V3-RETOMA e suas filas (1133–1146), V3-BATERIA-DE-CASOS-PELA-REGRA-SALDO (1787), V3-AUTORIDADE2-DIVERGE (2118), V3-ALIMENTACAO-VAZIA (2119), DEGRAU-HE-100-CADASTRO (1056), VAO-DA-JORNADA-JUIZ (2446), DIA-DA-BATIDA-JUIZ-UNICO (1951), gestão HE (1468,1470,1483) e APOSENTA-ORACULO (2981).
- Fechados desde 29/12: V3-LAVRAR-ATRASO-CREDITO (BACKLOG:1044), V3-NOTURNO-RECORTE-LONGO (BACKLOG:1142), caminho independente de dia e pares (`dia_e_pares.py:20–69`), alimentação de cadastro (`cadastro.py:27–86`), janela de HE (`pausa_janela.py:61–130`), extra declarada com atraso compensando (`he_diaria.py:132–168`), lavratura sem pares e crédito (`lavratura_dia.py:45–87`, salvo justificativa com turno aberto).
- Saldo do banco de horas e média mensal 12x36 seguem sem resposta (`fechamento.py:115–117`, `CORTES.md:4999–5002`). I19 segue na conferência de lastro do esmeril (`RELATO-ARQUIVO.md:392,762–765`). I25 fica para a troca, com 51 testes mapeados e 33 guardas vivas (`RELATO-ARQUIVO.md:1234–1238`). [nao verificado]
- O DIFF normal permanece no caminho anterior (`diff_calculador.py:80–102`), enquanto a porta nova está separada (`diff_calculador.py:25,76–82`). A fatia 12 deve provar as rubricas e os leitores pela nova autoridade.
- A aprovação dos testes e o histórico Git estão [nao verificado]. A cópia não contém metadados Git. Nenhum arquivo alterado. [nao verificado]

## 02/01 12:20 · sessao 7f7400b780d7 · O-PROJECOES · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: estudo das cinco rotinas | onde: app/config/crons.py:418

**a) Conferência item por item**

- **1. Registro:** compatível com os anexos. Registro de 02/01 na cópia e linha diária do RELATO [nao verificado].
- **2. Estudo:** leitura preparatória autorizada, separada do estudo das sete (x_1_aval.txt:9).
- **3. Construção:** teto de 320 linhas, duas voltas e zero código de programa expressamente autorizados (x_1_aval.txt:10–12).
- **4. Medição:** intervalos de 300 e 600 segundos conferidos. As três empresas da vigia largam juntas (app/config/crons.py:418–451).
- **5. Aviso:** ordenação pelas faixas de quebra e adiamento das quatro outras rotinas conferem (x_1_aval.txt:9–13).
- L-117, L-121 e as leis de UI respeitadas pela natureza exclusivamente experimental da etapa (app/docs/LEIS.md:140,144; app/docs/LEIS-UI.md:203).
- Rito de construção, volta intermediária, verificador independente e suite compatível (CLAUDE.md:150–178; .claude/skills/cura-e-selos/SKILL.md:37–55).

**b) Observações**

1. Os avais de 02/01 e o C81 no ar [nao verificado]. BACKLOG e PLANO-PADROES ainda mostram o registro anterior na cópia (app/docs/BACKLOG.md:830; app/docs/PLANO-PADROES.md:11).
2. Passo 2 acrescenta o roteiro detalhado do estudo, decisão técnica permitida (.claude/skills/paradas-e-avais/SKILL.md:45).
3. Passo 3 acrescenta a exigência de arquivo único. O ensaio explícito e o relógio monotônico seguem o precedente (app/chamados/tests/test_resolver_lavrado.py:873–894).
4. Passo 4 remete corretamente ao aval anterior. Permanecem consultas sem limite, memória do banco e programa, processo próprio, teto de 60 minutos e marcação de concorrência externa (x_2_aval_que_ele_completa.txt:14–16).
5. As proporções de chamados, perguntas, eventos e tamanho das turmas não constam dos anexos [nao verificado]. O cenário de ausências exige empresa em rollout e vínculo vigente, e o de alertas exige onboarding completo e turno aberto (app/colaboradores/queries.py:37–69; app/ponto/management/commands/processar_alertas_turno.py:81–134).
6. A pesquisa por pessoa pode crescer com a frota, pois ainda carrega a HE geral (app/chamados/services/lista_resolver_lavrada.py:138–145; app/docs/CORTES.md:3486–3487).
7. As durações fornecidas em x_4 são posteriores às guardadas na cópia. Os intervalos de quebra conferem (app/config/crons_duracao.json:18,46,62,108; app/config/crons.py:418–451).

**c) Efeitos externos**

8. O dublê de envio precisa abranger supervisão, colaborador, Web Push e FCM. O `--sem-push` da vigia sozinho não cobre o FCM da disputa (app/ponto/services/vigia_de_hora.py:153–157; app/chamados/services/disputa_emissao.py:2076–2093; app/ponto/management/commands/processar_alertas_turno.py:247–298,360).

As cinco têm `depende=()` e dispensam arquivo de sinal. Chamar diretamente os comandos com os argumentos da grade evita as escritas do envelope de produção em arquivos de marcação e placar (app/config/crons.py:418–451; bin/cron_run.sh:6–25). Outros efeitos externos indiretos [nao verificado].

## 02/01 12:20 · sessao 623eb814ff34 · - · - · origem=Ronald (tmux)

- Bloqueios da 11a, 11b, fatia pequena, 12, quatro pinos novos e ensaio de retorno conferidos por leitura e enviados ao agente principal.
- Col349 deve preservar 357 minutos comprovados com dia aberto. Col577 deve preservar 438 minutos, incluindo o caso noturno correspondente. (app/docs/PROMPTS.md:1358)
- Os quatro pinos do calculador novo continuam presentes. (app/ponto/tests/test_o280_bateria_da_lei.py:3764,3962,5457,5558)
- A justificativa aprovada com turno aberto continua deixando o abono indeterminado. (app/ponto/tests/test_v3_lavratura_dia.py:71)
- Os resultados dos testes continuam [nao verificado]. A cópia não contém metadados Git acessíveis. Nenhum arquivo foi alterado. [nao verificado]

## 02/01 12:19 · sessao 8cba64d7c3da · - · - · origem=Ronald (tmux)

**detectar_ausencias — 300 s.** `call_command('detectar_ausencias')`. `app/config/crons.py:420`.

- Lê pessoas ativas em empresa ativa, rollout, usuário numérico de 11 dígitos e vínculo vigente. Percorre hoje e ontem; células, escalas, folgas, feriados, ausências, substituições, chamados e perguntas. O pareamento lê histórico apurável inteiro, células e vínculos da extensão histórica, com margem. `app/colaboradores/queries.py:20,55`, `app/ponto/management/commands/detectar_ausencias.py:100,137,339,368`, `app/ponto/turnos.py:3261`.
- Grava ChamadoColaborador, LogAuditoria, EventoCelula, DisputaSupervisao e PerguntaDisputa, podendo reconciliar chamados com pauta e ocorrência. Travas transacionais por pessoa e repasse. `app/chamados/models.py:1001,1065`, `app/chamados/services/disputa_emissao.py:1183,1286,1404`, `app/ponto/management/commands/detectar_ausencias.py:845`.
- Linear em pessoas com históricos proporcionais fixos. Por histórico, cada segmento do vínculo filtra todas as batidas, e o pareador pode percorrer turnos acumulados para cada batida. `app/ponto/turnos.py:1298,1314,2072,2083`.
- Mínimo adicional: escala saudável, dia trabalhado, célula com ata e entrada apagada, competência aberta, nenhuma batida de entrada ou chamado `batida_ausente` daquele dia, histórico anterior apurável. Sem cobertura, substituição, isenção ou feriado que suprima jornada. `app/ponto/management/commands/detectar_ausencias.py:100,308,349,368,429,607,625,641,676,750`, `app/chamados/services/disputa_emissao.py:1009,1404`.
- Hora cara: 07:31–07:35 para turno iniciado às 07:00 e encerrado às 19:00, todos com entrada vencida e sem batida até o corte. Hora calma: 07:20, véspera encerrada. O teto é 30 minutos inclusive, e dia encerrado impede cobrança. `app/ponto/services/cartorio.py:934`, `app/ponto/turnos.py:2195`, `app/ponto/tests/test_prazo4_gate_de_instante.py:72`.
- Push de supervisão no ciclo não flexível e de colaborador no novo fio. Dublês `chamados.push_utils._enviar_push_usuario` e `chamados.fcm_utils.push_fcm`, plantando setor/grupo/usuário supervisor e token fictício. FCM real abre arquivo de credencial e usa rede. `app/ponto/management/commands/detectar_ausencias.py:790,808`, `app/chamados/push_utils.py:89`, `app/chamados/services/disputa_emissao.py:2065`, `app/chamados/fcm_utils.py:10,49,108`. Processo filho [nao verificado].
- Cobertura: contar pessoas efetivamente avaliadas, chamados abertos e perguntas criadas. Todos os N precisam pertencer à turma elegível no instante congelado. `app/ponto/management/commands/detectar_ausencias.py:326,444,460`.

## 02/01 12:19 · sessao 7277a8fe6e68 · - · - · origem=Ronald (tmux)

- **processar_alertas_turno**: `call_command('processar_alertas_turno')`, intervalo 300 s. `app/config/crons.py:418`.
- Seleciona ativos em empresa ativa, usuário numérico de 11 dígitos e onboarding completo. Busca batidas das últimas 36 h e recompõe turnos de D−2 a D+1. A recomposição lê todo o histórico de batidas apuráveis, células, DNA e vínculos, apesar do recorte de gravação. `app/colaboradores/queries.py:20`, `:37`, `app/ponto/management/commands/processar_alertas_turno.py:49`, `app/ponto/turnos.py:3261`.
- Grava TurnoMaterializado e, quando encerra turno anteriormente aberto, EventoCelula. No ramo crítico grava ChamadoColaborador, AlertaTurno, Justificativa, disputa, perguntas e trilhas. `app/ponto/nucleo.py:60`, `app/ponto/management/commands/processar_alertas_turno.py:304`, `:324`, `:371`, `:392`.
- Custo linear em pessoas com histórico fixo. Segmentos de vínculo × batidas e releitura do histórico por chamado órfão multiplicam o custo. `app/ponto/turnos.py:2048`, `:2073`, `app/chamados/services/disputa_emissao.py:787`, `:1186`.
- Plantar todos com onboarding, escala válida, sem isenção, ausência ou HE permitida, entrada e intervalo completo quando previsto, sem saída final. Evitar alerta pos_20 já registrado, chamado crítico preexistente, célula absolutória, régua vetada e competência entregue. `app/ponto/management/commands/processar_alertas_turno.py:81`, `:96`, `:106`, `:121`, `:134`, `:304`, `app/chamados/models.py:1002`, `:1065`, `app/chamados/reconciliador.py:562`.
- Turma inventada 07–19h, medir 19:20 e 19:30. O juiz admite +20 ±240 s, portanto 19:20 percorre o ramo crítico e 19:30 recompõe e percorre turnos sem emitir lembrete. O teste existente comprova a emissão às 19:20. `app/ponto/turnos.py:3677`, `app/ponto/tests/test_alertas_turno.py:192`, `app/ponto/tests/test_selo_idempotencia_porta_turno.py:97`.
- Envio direto exige dublê adicional `pywebpush.webpush`, importado dentro de `_enviar_push`; reutilizar `chamados.fcm_utils.push_fcm` e o dublê de supervisão do x_3. Plantar subscription e token fictícios. Trava transacional por pessoa e ordem C→D→Ch→P no repasse. `app/ponto/management/commands/processar_alertas_turno.py:247`, `:286`, `app/chamados/fcm_utils.py:108`, `app/chamados/push_utils.py:89`, `app/chamados/models.py:998`, `app/chamados/services/disputa_emissao.py:1179`.
- Conferir cobertura dos N IDs em AlertaTurno pos_20, chamados turno_aberto, justificativas e recomputações. `app/ponto/tests/test_selo_idempotencia_porta_turno.py:59`, `:97`.

## 02/01 12:19 · sessao b16bbb8f8cd8 · - · - · origem=Ronald (tmux)

- **vigia_de_hora**, intervalo 600 s, três empresas simultâneas. `app/config/crons.py:17,423,2041`.
- Lê chamados vivos `batida_ausente` de hoje/ontem de **todas as empresas** em cada execução, e células de trabalho hoje/ontem da empresa solicitada. `app/ponto/services/vigia_de_hora.py:23,159,165`.
- O juiz lê batidas históricas, células, vínculos, ausências, chamados históricos de ponto, perguntas/decisões. Grava veredito, ata, carimbos, chamados, perguntas e eventos. Custo linear com histórico constante, além de operações cruzadas entre listas de chamados do dia. `app/ponto/turnos.py:3261`, `app/ponto/services/cartorio.py:133,1380,1440,1847,1996,2209`.
- Pico: entrada +35 min, célula trabalhando, nenhuma batida de hoje desde três horas antes da entrada, adesão histórica, sem carimbo atual, sem cobertura. Alternativamente, chamado vivo do dia obriga julgamento mesmo com batida. Hora calma: entrada +20 min. `app/ponto/services/cartorio.py:934,1440`, `app/ponto/services/vigia_de_hora.py:70,167,176,179`, `app/ponto/tests/test_vigia_de_hora.py:47,69`.
- Ramo adicional de prazo exige todos os marcos vencidos e turno encerrado, empresa com limite HE positivo, pessoa ativa, célula julgada, competência aberta, sem decisão vigente nem evento válido posterior ao encerramento. Testar saída +35 min com pares completos. `app/ponto/services/vigia_de_hora.py:106,174`, `app/ponto/services/ponta_pequena.py:39`.
- Executar três `call_command('vigia_de_hora','--apply',empresa=pk)` em fios com `Barrier(3)`, conexões próprias e dados previamente confirmados em `TransactionTestCase`. Trava advisory por empresa. Patches de envio compartilhados fora dos fios em `chamados.push_utils._enviar_push_usuario` e `chamados.fcm_utils.push_fcm`. `app/ponto/management/commands/vigia_de_hora.py:17`, `app/ponto/services/vigia_de_hora.py:146,153,189`, `app/chamados/tests/test_resolver_lavrado.py:119`, `app/chamados/push_utils.py:12`, `app/chamados/fcm_utils.py:49`.
- Arquivos ou subprocessos próprios [nao verificado]. O comando reporta no stdout. `app/ponto/management/commands/vigia_de_hora.py:27`.

## 02/01 12:13 · sessao b8ef24b5254f · SOMBRA-MEMORIA-COMPARTILHADA · leitura · origem=Code

RESUMO: reduz | proximo: fechar os quatro pontos com conferencia assistida e repetir o ensaio | onde: x_3_troca.txt:439

**a/b) Julgamento dos quatro pontos**

1. **Exigência do aval.** “Quais rotinas cairam nesse instante” (x_4_aval.txt:7). A queda na última pergunta já foi ensaiada (x_5_ensaio.txt:11).
   A proposta basta se congelar os segundos e os trechos na saída da vigia, esperar até 900 segundos e entregar à mão a conclusão das rotinas ainda vivas. x_3_troca.txt:169-194,490-496.

2. **Exigência quanto às conferências.** “A proxima batida de verdade gravada” e “roda o vigia das pautas” (x_4_aval.txt:6-7). A recuperação automática de uma segunda exceção é dispensável.
   A proposta basta se a sessão assumir imediatamente as conferências pendentes, inclusive a vigilância do banco e o prazo de reversão. x_3_troca.txt:42-57.

3. **Exigência do aval.** “Se em 2 minutos o banco nao responder, volta o arquivo guardado” (x_4_aval.txt:6).
   Dez segundos ainda antecedem a restauração. A menor troca é restaurar primeiro o arquivo guardado e depois fazer a inspeção limitada a dez segundos. x_3_troca.txt:381-386.

4. **Exigência do aval.** “A unica diferenca e a memoria compartilhada do banco” (x_4_aval.txt:5).
   A proposta basta se incluir a foto final, religando a vigia antes da reversão quando necessário e aguardando sua conclusão. A trava de volta única já existe. x_3_troca.txt:374-395,434-447.

**c) Critério de parada da próxima revisão**

Deve segurar:

- Qualquer violação comprovada das condições, proibições ou entregas obrigatórias do item (1). x_4_aval.txt:2-8,12-13.
- Caminho que deixe configuração indevida, reversão atrasada ou conferência obrigatória esquecida. CLAUDE.md:166-171.
- Ausência do ensaio completo a 256 MB com vigia das pautas, ainda [nao verificado]. x_4_aval.txt:3.

Cabe em aviso e conferência humana:

- Segunda exceção, indisponibilidade da inspeção e rotina ainda viva após a espera, com pendência explícita e responsável presente. x_4_aval.txt:2,5-7.
- Automação adicional para casuísmo sem benefício demonstrado. CLAUDE.md:179-184,272-273.

**d) DECIDIDO PELA LEI — PARADA 3: reduzir a automação do fecho.**

O impacto declarado é zero colaboradores e zero minutos (x_4_aval.txt:11). A medição independente pela função real permanece [nao verificado]. O teto contratual de voltas também está [nao verificado].

Preservar integralmente o ato autorizado e seus requisitos, com os quatro acertos mínimos e recuperação excepcional assistida. MENOS-E-MAIS e o LAÇO sustentam essa redução. CLAUDE.md:179-184,228-233,250-253.

Encerrar as revisões quando esses critérios estiverem satisfeitos e o ensaio obrigatório estiver verde. CLAUDE.md:166-171. [nao verificado]

## 02/01 12:12 · sessao b663b192fb60 · O280 · leitura · origem=Code

RESUMO: respondidas 1 | sem lei 4 | proximo: construir a raiz e devolver as quatro lacunas | onde: app/docs/CORTES.md:4989

### D1 — Extra legal dentro da grade do turno partido

- **Respondida.** L-097: “nenhuma HE nasce sozinha.” Ronald reafirma essa regra incluindo a HE noturna no levantamento de todas as fontes de extra. `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:1076`.
- A exceção expressa é “a extra declarada na escala”, que dispensa autorização administrativa. `app/docs/PROMPTS.md:1103`.
- Candidatas insuficientes: o parecer de 29/07 estabelece a unidade legal e o teto de 480 minutos, sem dispensar autorização. L-035 estabelece a prorrogação noturna. O corte de 31/12 trata da autorização semanal. `app/core/regua_cct.py:447-449`, `app/docs/LEIS.md:85`, `app/docs/CORTES.md:5003`.
- Motor novo: pode pagar o excedente legal sem decisão e até com consulta indisponível. Diverge da L-097. `app/ponto/calculador/he_diaria.py:137-155`.
- **Raiz:** pode sair aplicando a lei escrita ao atributo de autorização. `app/ponto/calculador/he_diaria.py:144`.

### D2 — Pausa indenizada e feriado na base normal do horista

- **Nenhuma responde à inclusão na base normal.** `app/docs/CORTES.md:4989,4999`.
- L-031 decide quanto indenizar. L-131 decide em qual período colocar a indenização. A cláusula 35 decide sua base remuneratória. Nenhuma classifica o minuto para o descanso do horista. `app/docs/LEIS.md:80,154,995`.
- REGRA-51-A exclui expressamente a dobra do feriado do **reflexo das extras**, sem decidir sua inclusão nas horas normais. `app/docs/CORTES.md:3883`.
- O corte sobre intermitentes determina “sem feriado-100 automatico”, restringindo a ocorrência do segundo caso. `app/docs/PROMPTS.md:1239`.
- Motor novo: abaixo da carga semanal e sem outras extras, conserva os minutos indenizados e os da dobra na base normal. A fórmula desconta o maior entre o excedente bruto e as extras contabilizadas. `app/ponto/calculador/ajustes_semanais.py:118-124,161`.
- **Pergunta:** horista, quatro dias de 480 min e um dia de grade 08–17, pausa 12–13, batidas 08/12/12:30/17. Os 30 minutos indenizados entram no descanso? **A)** 405 min. **B)** 400 min. `app/docs/CORTES.md:4989`, `app/docs/LEIS.md:80`. Caso sintético [nao verificado].
- Havendo dobra devida, quatro dias de 480 e um feriado de 480: **A)** 400 min. **B)** 320 min. Aplicabilidade a horistas reais [nao verificado].
- Afetados: horistas nessas situações. Quantidade em produção [nao verificado].
- **Raiz:** pode sair com a inclusão atual guardada. A resposta modifica a elegibilidade do trecho para a base normal. `app/ponto/calculador/ajustes_semanais.py:161`.

### D3 — Folga trabalhada, reflexo e parcela noturna

- **Nenhuma responde integralmente.** O adicional noturno já está decidido: “Folga trabalhada paga o adicional noturno das horas trabalhadas, com a HE recusada ou pendente [...] a decisao de HE so decide a HE.” `app/docs/CORTES.md:1036`.
- FOLGA-TRABALHADA-NAO-APAGA-RUBRICA garante o adicional sobre a folga, sem determinar seu reflexo ou a publicação separada da parcela noturna da FT pendente. `app/docs/PROMPTS.md:299`.
- REGRA-51-A exclui especificamente o feriado. A Portaria e o corte de 31/12 definem o reflexo das extras decididas, sem mencionar a FT. `app/docs/CORTES.md:3883,4989`.
- Motor novo: exclui FT do reflexo e mantém o adicional noturno trabalhado. Publica a quantidade total de FT à espera, sem publicar sua parcela noturna separadamente. `app/ponto/calculador/ajustes_semanais.py:118-124`, `app/ponto/calculador/noturno.py:74-77`, `app/ponto/calculador/he_diaria.py:77-79,111-114`.
- **Pergunta 1:** sábado de folga, batidas 08–12, autorizado, descanso conservado. Os 240 min de FT geram reflexo? **A)** zero. **B)** 40 min. `app/docs/CORTES.md:4989`. Caso sintético [nao verificado].
- **Pergunta 2:** folga, batidas 22–00, sem decisão. Mostrar **A)** 120 min de FT pendentes ou **B)** os mesmos 120 min, identificando separadamente os 120 noturnos? O adicional noturno efetivo já é devido nas duas opções. `app/docs/CORTES.md:1036`, `app/ponto/calculador/he_diaria.py:77-79`. Caso sintético [nao verificado].
- Afetados: trabalhadores em folga comum. Quantidade em produção [nao verificado].
- **Raiz:** pode sair preservando a resposta atual, com os atributos de reflexo e parcela noturna da FT disponíveis. `app/ponto/calculador/he_diaria.py:119`, `app/ponto/calculador/ajustes_semanais.py:120`.

### D4 — Adicional do excedente exclusivamente semanal na CCT

- **Nenhuma responde para toda CCT.** `app/docs/CORTES.md:4995-5003`.
- PR000251, cláusula 37, trata da compensação e dos limites da jornada. PR000573, cláusula 9, remete os adicionais à legislação vigente. O percentual mínimo de 50% está documentado, sem imposição do degrau de 120 minutos. `app/docs/LEIS.md:997,1023`, `app/ponto/calculador/periodo.py:163-170`.
- O corte de 31/12 mantém o degrau diário e define a unidade e seleção do excedente semanal, sem estabelecer sua classe. `app/docs/CORTES.md:4995,4997-5003`.
- Há precedente escrito de HE50 na régua semanal de 44 horas, atribuído a Ronald e ao advogado em 29/07. Seu alcance à nova regra semanal convencional permanece sem resposta expressa. `app/ponto/motor_calculo_v2.py:3583-3586,3624-3647`, `app/ponto/tests/test_regua_excedente.py:76-79`.
- Motor novo: calcula a quantidade, mas deixa a classe convencional indeterminada e as rubricas mensais em dúvida. `app/ponto/calculador/ajustes_semanais.py:96-114`, `app/ponto/calculador/fechamento.py:88-95`.
- **Pergunta:** carga de 42h, seg–sex 08–17 com pausa 12–13, sábado 08–13:15 com pausa 10–10:15, batidas nos marcos e decisões autorizadas. Das 45h trabalhadas, sobram 180 min semanais. **A)** 180 a 50%. **B)** 120 a 50% e 60 a 100%. `app/docs/CORTES.md:4995,5003`. Caso sintético [nao verificado].
- Afetados: empregados em CCT com excedente exclusivamente semanal, fora das exclusões 12x36 e SDF. Quantidade [nao verificado]. `app/docs/CORTES.md:5001-5002`.
- **Raiz:** pode sair conservando a classe indeterminada. A resposta posterior classifica os trechos semanais já selecionados. `app/ponto/calculador/ajustes_semanais.py:98-114`.

### D5 — Trabalho recusado acima da carga semanal na base do horista

- **Nenhuma responde à fronteira da carga semanal.** `app/docs/CORTES.md:4989,5003`.
- L-097 determina que a saída tardia continua trabalhada, independentemente da decisão da extra. O corte de 31/12 determina o descanso pelas horas normais e exige decisão para pagar HE. Nenhum explicita a classificação normal do excedente recusado. `app/docs/LEIS.md:117`, `app/docs/CORTES.md:4989,5003`.
- L-093 limita descontos de pontualidade pelo trabalho efetivo. Seu objeto é a pontualidade. `app/docs/LEIS.md:113`.
- Motor novo: mantém o trabalho e impede o pagamento da extra recusada, mas desconta o excedente semanal bruto da base normal. `app/ponto/calculador/ajustes_semanais.py:96-114,161`.
- **Pergunta:** horista, carga 2.520 min, cinco dias de grade 08–17 com pausa 12–13. Um dia sai às 20h, com os 180 minutos recusados. Dos 2.580 trabalhados, 60 ultrapassam a carga. **A)** descanso de 430 min, incluindo o trabalho recusado. **B)** 420 min, excluindo o excedente bruto. O motor dá B. `app/ponto/calculador/ajustes_semanais.py:161`. Caso sintético [nao verificado].
- Afetados: horistas com trabalho recusado acima da carga semanal. Quantidade [nao verificado].
- **Raiz:** pode sair guardando B. A resposta altera a participação dos trechos recusados na base normal. `app/ponto/calculador/ajustes_semanais.py:161`.

**Conclusão:** as quatro lacunas podem permanecer com as respostas atuais identificadas enquanto se constrói a lista única. D1 tem resposta escrita e deve respeitá-la. A separação entre espera, retenção semanal e classificação remuneratória permite corrigir os cinco defeitos da tabela independentemente dessas escolhas. `app/ponto/calculador/he_diaria.py:170-180`, `app/ponto/calculador/noturno.py:107-120`, `app/ponto/calculador/ajustes_semanais.py:31-40,161`.

Originais das convenções em `app/docs/cct` indisponíveis. Conferência convencional limitada ao catálogo de `app/docs/LEIS.md:968-1065`. Incidência em produção e execução dos testes [nao verificado].

## 02/01 12:11 · sessao d6d58fc3d46a · O280 · leitura · origem=Code

RESUMO: achado 4 do novo, 9 do velho | proximo: decidir a origem dos 60 min e fechar d/e | onde: app/ponto/tests/test_o280_bateria_da_lei.py:3764

## 1. Os 13 casos de falha esperada

Contei **13 decoradores executáveis**. Há 15 ocorrências de `unittest.expectedFailure`, duas delas explicativas, nas linhas 50 e 1351. O pino cobra a resposta da lei e tem um gêmeo que caracteriza o defeito. `app/ponto/tests/test_o280_bateria_da_lei.py:50-65`

Referências abreviadas: **B** = `app/ponto/tests/test_o280_bateria_da_lei.py`, **C/** = `app/ponto/calculador/`, **T/** = `app/ponto/tests/`.

`rodar` chama `motor_calculo_v2.get_motor().calcular_mes()`; `v3` e `v3c` chamam o velho e depois `periodo.reler()`. A porta independente mais recente é `fechar_mes_v3`. B:145-172,1307-1314,3704-3719,4924-4946; C/fechamento.py:120-141.

Veredictos abaixo por leitura. Execução dos testes e números individuais na produção [nao verificado]. [nao verificado]

| Teste | Resposta da regra | Quem falha | Novo independente | Destino | [nao verificado]
|---|---|---|---|---|
| `test_F2b_PINADO_o_intervalo_de_15_min_da_faixa_4h_6h_e_suprimido` | 15 min de piso, respeitado o cadastro | VELHO, `rodar` | Faixa implementada, origem do 60 pendente | sai na 13. B:1420; C/intrajornada.py:30-37 |
| `test_F10h_INTERVALO_a_pausa_entre_pares_nao_e_suprimida` | Trabalho 660, intra 0, dobra 660 | VELHO, `rodar` | Sim, se reconhecida a mesma jornada | sai na 13. B:1748; C/intrajornada.py:26-29; C/he_diaria.py:110 |
| `test_F10h_PINADO_a_cauda_do_feriado_leva_a_prorrogacao_da_jornada` | Noturno 480/548,57, dobra 660, HE noturna 480 | VELHO, `rodar` | Prorrogação pela jornada implementada | sai na 13. B:1762; C/noturno.py:16-38 |
| `test_F7g_PINADO_a_prorrogacao_e_da_jornada_nao_do_turno_pareado` | Trabalho 660, noturno 480/548,57 | VELHO, `rodar` | Sim, por identidade da jornada; pode haver dois blocos | sai na 13. B:1997; C/noturno.py:63-76 |
| `test_F7c_PINADO_o_mesmo_dia_no_12x36_paga_a_pausa_como_trabalho` | Trabalho 270, pausa 60, HE 0 | VELHO, `rodar` | Sim, caso equivalente escrito | sai na 13. B:2169,3722-3744; T/test_v3_intrajornada_julgada.py:121-122 |
| `test_A6_PINADO_o_par_alem_do_teto_do_dia_NAO_fecha` | Pino antigo cobra zero aberto; lei vigente manda 1.020 min fechados com aviso | VELHO, `rodar` | Sim, pela lei vigente | sai na 13, corrigindo a expectativa. B:2373,6576; app/docs/CORTES.md:1042 |
| `test_C6c_PINADO_a_lei_pede_que_o_dia_pague_660` | 660 trabalhados, turno fechado pela saída posicional | VELHO, `rodar` | Fecho posicional disponível; fixture exata [nao verificado] | sai na 13. B:3422; C/dia_e_pares.py:34-40; app/ponto/turnos.py:1067-1075 |
| `test_v3_F2b_PINADO_a_faixa_de_4h_6h_espera_a_DECISAO_DE_CADASTRO` | 15 ou maior cadastro | NOVO, `v3/reler` | Aritmética pronta; definição do cadastro pendente | do novo. B:3764; T/test_v3_intrajornada_julgada.py:76-88 |
| `test_v3_F7e_PINADO_o_descanso_que_HOUVE_nao_se_indeniza` | Trabalho 630, descanso 30, intra 30, HE 120 | NOVO, `v3/reler` | Gozo e indenização corrigidos; HE exata [nao verificado] | do novo. B:3962; T/test_v3_he_diaria_dos_julgados.py:121-125 |
| `test_v3_B_I28_PINADO_o_minuto_fora_do_marco_nao_gera_HE` | HE50 zero | NOVO, `v3c/reler` | Recorte dos dois pares pelo dia correto implementado | do novo. B:5457,6754; C/pausa_janela.py:109-120 |
| `test_v3_B_B27_PINADO_a_ordem_da_lista_nao_muda_o_dia` | As 24 ordens dão 540 min e um mesmo dia | NOVO, `v3c/reler` | Sim, ordena a entrada; há teste de inversão | do novo. B:5558,6659-6660; C/dia_e_pares.py:22-27 |
| `test_FN2_os_diurnos_que_saem_sao_os_do_DIA_antes_do_noturno_de_qualquer_par` | Trabalho 530, intra 420, HE100 e HE100 noturna 110 | VELHO, `rodar` | Desconto diurno primeiro implementado; fixture integral [nao verificado] | sai na 13. B:6432; C/he_diaria.py:26-34,110 |
| `test_FD6_12x36_o_suprimido_maior_que_o_par_sai_da_dobra_do_DIA` | Trabalho 520, intra 420, dobra 100 | VELHO, `rodar` | Desconto sobre a jornada implementado; fixture integral [nao verificado] | sai na 13. B:6461; C/he_diaria.py:110 |

## 2. Lei dos quatro casos do novo

- **F2b:** INTRA-4H-A-6H-INDENIZA, de 13/10, já manda `max(cadastro, piso)` e tolerância de 10 minutos. A fatia 6 tem testes de 360 minutos com cadastro zero → 15, cadastro 60 → 60. `app/docs/PROMPTS.md:1221`; `app/docs/BACKLOG.md:1775`; T/test_v3_intrajornada_julgada.py:76-88.
- **F7e:** L-031/L-032 e o corte das seis horas respondem à continuidade da jornada e ao descanso efetivamente gozado. `app/docs/LEIS.md:79-82`; `app/docs/CORTES.md:3640`.
- **I28:** L-097 responde HE zero fora do marco sem autorização; L-085 determina o dia da jornada. `app/docs/LEIS.md:117,119`.
- **B27:** propriedade P3, independência da ordem das batidas. B:5559-5585; `CLAUDE.md:39-45`.

**Uma pergunta de lei, atingindo um dos quatro casos do novo e seu gêmeo velho.** Os 60 minutos que vieram automaticamente do modelo devem contar como cadastro para O270, ou somente uma duração efetivamente declarada pelo responsável? B:3768-3785; `app/docs/BACKLOG.md:1775`.

Onde nasce o 60:

- Modelo: `TipoEscala.intervalo_duracao_min`, `default=60`. `app/escala/models.py:168`.
- Migration: adicionou o campo com esse mesmo default. `app/escala/migrations/0018_escala_universal_intervalo.py:13-17`.
- Formulário: criar com campo vazio grava 60, editar vazio conserva o valor, digitar zero declara zero. `app/templates/escala/wizard_tipo_escala.html:96-100`.
- Escritor: só substitui a duração quando recebe dígitos. Portanto 60 digitado e 60 herdado chegam ao mesmo campo com o mesmo valor. `app/escala/services/cadastro_tipo.py:243-251`.

Uma janela fixa tem marcos que comprovam a duração. Para duração sem horário, seria necessário registro explícito da origem ou confirmação pelo administrador. A identificação retrospectiva de todos os 60 digitados está [nao verificado]. `app/ponto/juiz_batida.py:152-160`; `app/escala/services/cadastro_tipo.py:329-338,401-425`.

**Outra atualização já decidida:** F7g e F10h têm resposta expressa de Ronald desde 07/11, com prorrogação na mesma jornada. `app/docs/PROMPTS.md:1937`.

## 3. Justificativa aprovada — fatia 10

**Resolve parcialmente. Ainda entra na fatia pequena.**

A lei manda abonar `max(0, previsto − trabalho do dia)`, inclusive no esqueci-saída aprovado sem saída informada. `app/docs/CORTES.md:922`.

- B09: 480 previstos − 120 trabalhados = **360 abonados**, falta e descontos zero. T/test_v3_lavratura_dia.py:66-71.
- Col428, 25/09: 660 − 589 = **71 abonados**. A fórmula existe no novo; reprodução integral [nao verificado]. T/test_v3_justificativa_ate_previsto.py:84-99,113-118; C/lavratura_dia.py:60-87.
- Col789, 11/10: 440 − 0 = **440 abonados**. O novo ainda deixa abono indeterminado quando a saída está aberta. Seu teste B09 aberto afirma expressamente `trabalho=None, abono=None`. T/test_v3_justificativa_ate_previsto.py:60-82,102-111; T/test_v3_lavratura_dia.py:71.

Falta aproveitar a dispensa efetivamente aprovada na ata e somar os pares confirmados para calcular o saldo abonável, inclusive quando não existe par fechado. Preservar o tratamento pendente/rejeitado e as demais dúvidas. C/pontualidade.py:51-57,126-153; C/lavratura_dia.py:59-87; `app/escala/services/leitor_celula.py:134-145`.

Estimativa **8–15 linhas de produto e 15–25 de teste** [nao verificado]. A soma mensal já consome o abono diário. C/fechamento.py:58,114.

## 4. Segunda pausa

**O defeito está localizado.**

- `app/escala/utils.py:2395-2425` lê apenas `hii/hfi` da primeira pausa. As portas antigas do novo ainda usam essa função. C/periodo.py:515-522; C/alimentacao.py:643.
- O cadastro da porta nova já conhece todas as pausas e calcula a duração declarada pelo bruto menos previsto. C/cadastro.py:73-83.
- O defeito remanescente está no `any(batidas)`, que impede examinar a pausa ausente, e na fonte única `batida`, que esconde essa ausência. C/pausa_janela.py:77-94,107-108.
- A intrajornada acaba tratando a diferença inteira como supressão indenizável mesmo com a escala desmarcada. C/intrajornada.py:48-60. Ambas as pendências estão registradas em `app/docs/BACKLOG.md:3597`.

**Menor desenho:** usar os papéis da ata já julgados para identificar qual pausa ocorreu, distinguindo pausa curta de pausa ausente. Havendo segunda pausa faltante e flag False, emitir dúvida específica e reter a diferença de indenização e HE. Com flag True, manter a conta do suprimido. Reutilizar a autoridade atual, sem alterar `escala/utils.py`. `app/ponto/juiz_batida.py:225-274,321-392`; C/intrajornada.py:74-95; `app/docs/LEIS.md:79-80`.

Casos de teste propostos, usando o cadastro existente de 08–19, pausas 12–13 e 16–16:15, previsto 585. B:1219-1225,6731. [nao verificado]

| Caso | Resposta pela L-031 |
|---|---|
| Ambas batidas | Trabalho 585, intra 0, HE 0 |
| Só primeira, marcada | Trabalho 600, intra 15, HE 0 |
| Só segunda, marcada | Trabalho 645, intra 60, HE 0 |
| Uma ausente, desmarcada | Dúvida sobre a pausa ausente, sem afirmar pagamento por ela |
| Uma batida curta e outra ausente | Distinguir a supressão conhecida da ausência em dúvida |
| Uma pausa única de 60, batida de 60/20/50 | Indeniza respectivamente 0/40/0, qualquer flag |

Lastro dos casos: `app/docs/LEIS.md:79-80`; T/test_v3_intrajornada_julgada.py:90-119; C/intrajornada.py:89-95.

Estimativa **18–30 linhas de produto e 35–55 de teste** [nao verificado]. Com a justificativa, subtotal de 26–45 e 50–80 linhas [nao verificado], ainda sujeito ao item (3)c dentro do teto conjunto do aval x_1. [nao verificado]

Col221 é o caso indicado no anexo x_1(3)e. Horários, dias atingidos e minutos individuais [nao verificado].

## 02/01 12:10 · sessao 59957ae588c3 · O280 · leitura · origem=Code

RESUMO: contrato pronto | perguntas 1 | proximo: topo do RELATO | onde: app/docs/RELATO.md:1

# O280 — Contrato da volta no mesmo dia

A fatia 13 permanece fechada. Até a troca, o v2 continua pagando. A volta exige ensaio próprio verde, conforme o aval x_1, item (3) h. `app/docs/CORTES.md:3926`

## 1. O que a troca muda no banco

- `DiaPago`: rubricas diárias, furos, procedência e ajustes mensais de DSR e banco de horas. Hoje convivem as versões `motor` e `oraculo`. `app/ponto/models.py:329-418`
- `FechamentoMensal`: rubricas, previsto, realizado, abonos, inconsistências e motivos de retenção. `app/ponto/services/fechamento.py:1424-1458`
- `RetratoFolha`: quem entra, quem fica retido, motivo, dono e dias da pendência. `app/folha/models.py:389-418`
- `MetricaSnapshot`: pendências de HE, carimbo da porta de exportação e estado da medição. `app/ponto/services/he_pendente_lavrado.py:238-257`, `app/folha/porta_export.py:948-956`
- Escopo inicial: 11 e 12/2026 e 01/2027, por empresa, conforme as competências efetivamente abertas e atingidas no dia da troca. Estado atual [nao verificado]. `app/docs/CORTES.md:1524-1525`
- Competência entregue, trancada, guardada ou com holerite publicado fica fora da escrita da troca e da volta. A 09 está na guarda. `app/docs/CORTES.md:1529`, `app/ponto/services/fechamento.py:39-53`

## 2. O que se fotografa antes

- Todos os campos dos mensais e dos dias pagos, incluindo ambas as versões, ajustes, carimbos e colaboradores ainda sem linha. `bin/snapshot_o263_comp10.py:97-149`
- Retratos de folha, pendências de HE, decisões vigentes e revogadas, carimbos da porta e registros de exportação. `app/folha/models.py:106-141`, `app/ponto/models.py:1378-1424`, `app/folha/models.py:448-474`
- Identidade e trilha dos fatos existentes, incluindo batidas, células, ausências, perguntas, decisões e pautas. `app/chamados/services/foto_e4b.py:258-320`
- Guardar em `logs/O280/volta/`, por tenant, empresa, competência, instante e commit, com arquivo exclusivo e SHA-256. Caminho proposto, baseado em `bin/snapshot_o263_comp10.py:70-73,143-154`.
- **Tamanho:** usando 577 pessoas do anexo x_1 como hipótese para três competências completas de 30/31/31 dias, aproximadamente 109.630 linhas diárias e de ajuste nas duas versões, mais 1.731 mensais. Quantidade efetiva [nao verificado]. `app/ponto/services/dia_pago.py:359-382`
- Conferir hash, leitura integral, campos, chaves únicas, universo inclusive sem mensal e contagens por empresa/competência. Ensaiar a restauração antes da troca. `bin/restore_o263_comp10.py:44-119`
- Guardar também os hashes integrais das competências excluídas e dos TXT entregues. `app/docs/CORTES.md:1530`, `app/folha/models.py:182-188`

## 3. Como se volta

**Escolha: reverter a árvore e recalcular pelo v2 com os fatos vigentes.** A fotografia serve de prova e reserva de recuperação. Restaurá-la cegamente perderia efeitos de atos posteriores. `app/ponto/services/fechamento.py:2322-2336`, `bin/restore_o263_comp10.py:159-169`

| Passo | Dono e execução | Tempo previsto |
|---|---|---|
| 1 | Code e DP suspendem emissão de TXT, rescisões e publicação de holerites no recorte. | 5 min [nao verificado] |
| 2 | Code drena escritores financeiros antigos, confere escopo e fotografa o estado na hora da falha. | 10 min [nao verificado] |
| 3 | Code executa `git revert` do commit da troca (`-m 1` se merge) e `bin/deploy.sh --sem-migrate`. | 10 min [nao verificado]. `CLAUDE.md:174`, `bin/deploy.sh:31` |
| 4 | Code regrava cada empresa/competência aberta com o escritor restaurado. | Cerca de 21 min por competência, incluindo medida da porta. `app/docs/CORTES.md:1524` |
| 5 | Code relavra pendências e retratos, confere fatos intervenientes e mede novamente a porta. | 15 min [nao verificado] |
| 6 | Code publica a prova de frota e DP libera a emissão. | 10 min [nao verificado] |

- Comando de recálculo: `manage.py tenant_command recalcular_fechamento --schema=<tenant> --mes M --ano A --empresa E --apply`, somente para o escopo conferido. `app/ponto/management/commands/recalcular_fechamento.py:111-115,194-218`
- A guarda atual permite recálculo de certas exportadas. Conferir novamente a entrega antes de cada escrita é indispensável. `app/ponto/services/fechamento.py:763-800`
- O deploy recarrega as três cascas por HUP gracioso e prova suas rotas. Os crons em curso sobrevivem ao HUP. `bin/deploy.sh:302-310,330-351,394-397`
- Batidas de chão continuam entrando. Suspender apenas a publicação financeira durante a reconciliação. A contenção dos escritores e a recuperação das batidas concorrentes precisam ser demonstradas no ensaio [nao verificado]. `CLAUDE.md:124-125`
- **Orçamento:** até duas horas para três competências, sujeito à cronometragem integral na sombra [nao verificado]. A troca precisa ocorrer com esse intervalo disponível no mesmo dia.
- Relavrar `lavrar_he_pendente` e `lavrar_retrato_folha` com empresa, mês, ano e `--apply` explícitos. `app/ponto/management/commands/lavrar_he_pendente.py:21-42`, `app/folha/management/commands/lavrar_retrato_folha.py:147-190`
- O restaurador O263 cobre mensal e diário, recusa alterações administrativas e pode excluir mensais nascidos depois da foto. Seu uso fica condicionado à ausência comprovada de fatos intervenientes. `bin/restore_o263_comp10.py:112-176`

## 4. O que nasceu no meio

- **Decisão humana de HE:** conservar autorização, recusa, autoria e minutos decididos. DP revisa eventual diferença no número apresentado. `app/ponto/models.py:1356-1395`
- **Recusa automática de HE:** rejulgar pelo v2 e pelas portas de revogar/recusar, mantendo a trilha. `app/ponto/portas/he.py:326-348,387-421,470-497`
- **Aprovação:** conservar status, autor, data e observação. DP recebe as rubricas alteradas para revisão. `app/ponto/services/fechamento.py:1406-1411,1647-1687`
- **Ajuste ou batida:** conservar o fato, a justificativa aprovada e sua autoria. Recalcular suas consequências e o ajuste mensal. `app/ponto/models.py:27-78,185-197`, `app/ponto/services/dia_pago.py:367-377`
- **Exportação feita durante a janela:** retirar a competência da volta automática, preservar TXT, participantes, conteúdo e hash. DP recebe os dois números e verifica o que chegou ao Domínio. `app/folha/models.py:106-141,182-208`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`
- Eventual retificação segue autorização própria, autoria e motivo registrado. `app/folha/management/commands/regerar_txt_dominio.py:37-62,132-139`

## 5. Ensaio obrigatório da volta

1. Preparar `bin/sombra.sh --refazer` e conferir cobertura das janelas atingidas com `--cobre INI FIM`. `bin/sombra.sh:4-18`
2. Sob uma única trava da sombra, fotografar e calcular a frota pelo v2, com instante fixo. `bin/sombra.sh:587-596`
3. Aplicar a candidata da 13 no mesmo banco de ensaio. Gravar os números novos e simular os cinco tipos de ato interveniente acima. Roteiro dedicado [nao verificado].
4. Executar a volta pelo código e recalcular. Comparar o resultado com uma execução independente do v2 sobre os mesmos fatos finais e instante. `app/docs/CORTES.md:3934`
5. Conferir todas as rubricas, linhas ausentes e duplicadas, soma dia/mês, retratos, pendências, TXT, rescisão, espelho e hashes das excluídas. `CLAUDE.md:39-45`, `app/docs/CORTES.md:1530`
6. Repetir a volta para provar idempotência e cronometrar cada passo. `CLAUDE.md:42-43`

**Vermelho:** perda de fato humano, competência protegida alterada, número diferente do v2 sobre os mesmos fatos finais, falha de lavratura, divergência entre leitores, fotografia inválida ou prazo excedido. `CLAUDE.md:166-171`, `app/folha/porta_export.py:1247-1264`

O ensaio dedicado ainda não está comprovado [nao verificado]. Sem seu verde, a 13 continua fechada, conforme x_1, item (3) h. [nao verificado]

## 6. Até quando vale

Por competência, o primeiro ato de entrega, tranca ou publicação de holerite encerra a possibilidade de regravação automática. `app/docs/CORTES.md:1529`

O v2 e o commit de retorno permanecem disponíveis até o encerramento formal da janela global de volta, conforme x_1, item (3) h. [nao verificado]

## 7. Palavra do Ronald

**1.** A janela global termina com o aceite expresso da prova de frota pelo Ronald, antes de liberar a primeira emissão pelo motor novo? Recomendo esse marco. Prazo global escrito [nao verificado].

**Registro:** somente leitura. Nenhum arquivo alterado, nenhum banco consultado, nenhum ensaio executado.

_3620 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
