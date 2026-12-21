# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 17:17** · publicado em **21/12/2026 17:18** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 17:17 · sessao ce28094f66aa · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, recorte e mutantes | onde: app/ponto/motor_calculo_v2.py:3792

## Entrega tr5

Cura construída sobre a base `4dbab7e355b759d01d8e3bdba322f196cd72b798`, com alterações nos dois arquivos autorizados.

- Comercial com carimbo passa pela autoridade `_jornada_do_dia` e por `_limite_com_suprimido`, incluindo a guarda de previsto zero.
- O ramo legado conserva o texto da base, descontada a indentação do `else`. A comparação por AST confirmou a preservação integral do restante do motor, inclusive a dobra de feriado. (`app/ponto/motor_calculo_v2.py:3768-3827`)
- Foram escritas as 78 células da matriz e preservados os 25 métodos de teste anteriores. (`app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:201-569`)

LEI-AKITA: origem=app/ponto/motor_calculo_v2.py:3792, testemunha=_jornada_do_dia e _limite_com_suprimido, RED=F04/F05/N01/N02, quem-mais-le=ResultadoMes/DiaPago/reler/rubricas_por_dia, juizes novos=0, padrao=Single Source of Truth / Aggregate Root (app/docs/GLOSSARIO.md:11)

## RED do limite mensal

Ensaio isolado do laço mensal real, com entradas da matriz, executado antes e depois da cura. Valores em minutos, na ordem limite/HE. (`app/ponto/motor_calculo_v2.py:3792-3827`)

| Célula Comercial | tr4 — RED | tr5 |
|---|---:|---:|
| F04 | 635/0 | 550/0 |
| F05 | 635/0 | 550/60 |
| N01 | 480/180 | 660/0 |
| N02 | 420/240 | 660/0 |

## Matriz das 78 células

**Verde** indica a expectativa pela regra escrita no teste. A execução dos testes Django permanece [nao verificado]. [nao verificado]

T = `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py`.

| Caso | T/I/L/H pela regra | Comercial | 12x36 | Mutante proposto | Onde |
|---|---|---|---|---|---|
| F01 | 660/0/660/0 | verde | verde | Omitir desconto fixo | T:316 | [nao verificado]
| F02 | 720/0/660/60 | verde | verde | Apagar excedente real após desconto | T:310 | [nao verificado]
| F03 | 780/60/720/60 | verde | verde | Omitir devolução do supriminido ao limite | T:443 | [nao verificado]
| F04 | 550/0/550/0 | verde | verde | Limitar à primeira pausa | T:448 | [nao verificado]
| F05 | 610/0/550/60 | verde | verde | Limitar à primeira pausa | T:453 | [nao verificado]
| F06 | 780/170/720/60 | controle-main | controle-main | Aplicar cura sem carimbo ou devolver 170 ao limite do 12x36 | T:458 |
| D01 | 750/0/690/60 | verde | verde | Substituir duração legada pelo piso | T:468 | [nao verificado]
| D02 | 720/0/660/60 | verde | verde | Omitir dedução da duração no limite | T:323 | [nao verificado]
| D03 | 690/0/630/60 | verde | verde | Limitar duração a 60 | T:473 | [nao verificado]
| D04 | 780/60/720/60 | verde | verde | Omitir piso na indenização | T:478 | [nao verificado]
| D05 | 780/60/720/60 | verde | verde | Descontar duração apesar da marca | T:237 | [nao verificado]
| D06 | 780/90/720/60 | verde | verde | Limitar indenização a 60 | T:483 | [nao verificado]
| G01 | 700/40/700/0 | verde | verde | Zerar indenização pela marca False | T:263 | [nao verificado]
| G02 | 700/40/700/0 | verde | verde | Indenizar integralmente apesar do gozo | T:271 | [nao verificado]
| G03 | 670/10/670/0 | controle-main | controle-main | Retirar tolerância nesta fatia | T:488 |
| G04 | 670/10/670/0 | controle-main | controle-main | Retirar tolerância nesta fatia | T:488 |
| G05 | 660/0/660/0 | verde | verde | Descontar marco cadastrado além do gozo | T:279 | [nao verificado]
| G06 | 660/0/660/0 | verde | verde | Indenizar apesar do gozo integral | T:497 | [nao verificado]
| Q01 | 150/0/720/0 | verde | verde | Descontar duração abaixo de 240min | T:349,356 | [nao verificado]
| Q02 | 240/0/720/0 | verde | verde | Trocar `<= 240` por `< 240` | T:362,374 | [nao verificado]
| Q03 | 181/0/660/0 | verde | verde | Estender a guarda até 241min | T:368,380 | [nao verificado]
| Q04 | 300/0/660/0 | verde | verde | Omitir desconto na jornada de 360min | T:504 | [nao verificado]
| Q05 | 345/0/345/0 | verde | verde | Deduzir duração duas vezes | T:509 | [nao verificado]
| Q06 | 360/15/360/0 | controle-main | controle-main | Habilitar indenização a 360min nesta fatia | T:514 |
| Q07 | 240/0/660/0 | verde | verde | Condicionar pausa fixa a par superior a 360min | T:519 | [nao verificado]
| V01 | 480/0/420/60 | verde | verde | Descontar integralmente a pausa parcial | T:386 | [nao verificado]
| V02 | 450/0/420/30 | verde | verde | Apagar carimbo quando a interseção é vazia | T:399 | [nao verificado]
| V03 | 540/0/660/0 | verde | verde | Descontar pausa fora do par | T:412 | [nao verificado]
| V04 | 0/0/660/0 | verde | verde | Ignorar pausa que cobre todo o par | T:525 | [nao verificado]
| A01 | 660/0/660/0 | verde | verde | Ler pausa atual em vez do DNA | T:338 | [nao verificado]
| A02 | 720/0/660/60 | verde | verde | Exigir modo explícito apesar dos marcos fixos | T:532 | [nao verificado]
| A03 | 780/60/720/60 | verde | verde | Presumir modo duração no DNA antigo | T:537 | [nao verificado]
| A04 | 780/60/720/60 | verde | verde | Zerar indenização da escala marcada sem modo | T:537 | [nao verificado]
| N01 | 660/0/660/0 | verde | verde | Retomar referência de 480min no Comercial | T:289 | [nao verificado]
| N02 | 660/0/660/0 | verde | verde | Omitir autoridade ou deduzir duração duas vezes | T:544 | [nao verificado]
| H01 | C: 660/0/—/660, 12: 660/0/660/0 | verde | verde | Sobrescrever dobra ou forçá-la no 12x36 | T:549 | [nao verificado]
| H02 | C: 720/60/—/660, 12: 720/60/720/0 | verde | verde | Incluir suprimido na dobra ou forçá-la no 12x36 | T:549 | [nao verificado]
| Z01 | 0/0/—/0 | verde | verde | Fabricar HE do previsto sem par | T:563 | [nao verificado]
| Z02 | 0/0/—/0 | verde | verde | Fabricar HE ou intra sem par | T:563 | [nao verificado]

**Total: 70 verdes esperadas e oito controles-main.**

## Controles de preservação

| Caso | Resposta afirmada da main |
|---|---|
| F06 Comercial | Motor/mensal/lavra 780/170/720/60. Releituras 780/170/635/145. (T:458) |
| F06 12x36 | 780/170/635/145. (T:458) |
| G03/G04, ambos | 670/0/660/0. (T:488) |
| Q06, ambos | 360/0/360/0. (T:514) |

Os quatro controles contêm a resposta da regra e a expressão `saldo: fora do ! desta fatia`.

## Mutantes da cura

No ensaio isolado do laço mensal, foram observadas as seguintes alterações em memória.

- Voltar ao limite legado reproduz os quatro REDs originais. (T:289,448,453,544)
- Retirar `_limite_com_suprimido` elimina a HE real de D02. (T:323)
- Ignorar o carimbo altera F06 Comercial de 60 para 145 minutos de HE. (T:458)
- Deduzir duração duas vezes fabrica 60 minutos de HE em N02. (T:544)
- Retirar a guarda de previsto zero fabrica 720 minutos de HE. Foi acrescentado um teste específico dessa guarda nos dois motores, além das 78 células. (T:570) [nao verificado]

## Testemunhas e verificação

`_testemunhas` passou a conferir o limite efetivamente calculado, `PeriodoCalculo`, as propriedades mensais de `ResultadoMes`, `DiaPago` persistido pela porta real de lavratura e as duas releituras (T:138-199, `app/ponto/services/fechamento.py:1449-1480`).

Sintaxe dos dois arquivos e `git diff --check` conferidos. RED-CERTO integral, suíte, lavraturas efetivamente executadas e mutantes certificados pelo Code permanecem [nao verificado]. Nenhum acesso a banco ou recálculo das competências foi realizado. [nao verificado]

Diff entregue na cópia, sem commit. [nao verificado]



## 21/12 17:15 · sessao b446b2151157 · PORTA-MEDE-A-QUE-VAI-SAIR · verificador · origem=Code

RESUMO: verde | fila 0 | proximo: encaminhar p8r ao pouso | onde: app/folha/views.py:147

## 1. Recorte p8r conferido

Os dois chamadores de produção de `bloco_do_estado` foram recuperados. O mock e o teste de contrato voltaram a ter produtor efetivo. L-111 satisfeita. (`app/folha/views.py:335`, `:396`, `app/folha/tests/test_raiox_dias_deriva.py:68`, `app/folha/tests/test_b1_portao_he_nasce_desligado.py:73`)

O polling voltou ao bloco de estado a cada cinco segundos durante a conferência. Os formulários recuperaram os rótulos anteriores. Nenhum resíduo da sincronização retirada foi encontrado nos sítios examinados. (`app/templates/folha/_estado_da_porta.html:1`, `app/templates/folha/index.html:132`, `app/folha/views.py:462`)

## 2. Censo das dez saídas

| Situação | Resultado | Evidência |
|---|---|---|
| Sem permissão | Dashboard | `app/folha/views.py:129` |
| Método inválido | Exportar | `app/folha/views.py:131` |
| Entrada inválida | Guarda original | `app/folha/views.py:143` |
| Conferência ou divergência | Tripla preservada | `app/folha/views.py:166` |
| Integração inválida | Tripla preservada | `app/folha/views.py:173` |
| Sem fechamento | Tripla preservada | `app/folha/views.py:196` |
| Retenção integral por HE | HTML, trilha e volta parametrizada | `app/folha/views.py:274` |
| Sem eventos | Tripla preservada | `app/folha/views.py:275` |
| Layout inválido | Tripla preservada | `app/folha/views.py:279` |
| Sucesso | Attachment | `app/folha/views.py:302` |

As cinco recusas parametrizadas compartilham `recusou`. O destino explícito prevalece sobre o contexto de volta informado pelo cliente. (`app/folha/views.py:147-150`, `app/core/respostas.py:86-95`, `:185-192`)

## 3. Verificação adversarial

- **Outra empresa:** a volta deriva da empresa do POST. A seleção efetiva respeita o conjunto de empresas visíveis. O teste original de troca de recorte permanece. (`app/folha/views.py:94-105`, `:147`, `app/folha/tests/test_fechamento_para_folha.py:383-391`)
- **Sem fechamento e sem permissão:** guardas preservadas, com testemunhas específicas. (`app/folha/tests/test_porta_sem_beco.py:147-162`, `:493-499`)
- **HE integral:** o envelope grava uma única recusa e devolve HTTP 200 com mensagem, dias retidos e link parametrizado, nos dois tipos de POST. (`app/core/respostas.py:164-174`, `app/folha/tests/test_he_retem_so_o_colab.py:318-337`)
- **Demais portas:** os defaults `redirect_htmx=False` e `corpo_html=None` preservam o contrato anterior. (`app/core/respostas.py:125-126`, `:173-192`)
- **Clique humano:** os testes de origem preservam a seleção após o primeiro clique e exigem ausência de exportação antes do segundo. (`app/folha/tests/test_fechamento_para_folha.py:597-638`)
- **Autoridade:** o GET consulta `bloco_do_estado`, e o POST continua submetido a `abrir_a_porta`. A classificação adicional no bloco permanece condicionada a PRONTA e HE habilitada. (`app/folha/views.py:164`, `:335`, `app/folha/porta_export.py:1428-1462`)

## 4. Placar do recorte

| Ensaio | Resultado reportado |
|---|---|
| Controle | 93 testes verdes | [nao verificado]
| RED | 9 falhas, 2 erros |
| M1 | Morto |
| M5 | Morto |
| M6 | Morto |
| M8 | Morto |

Fonte: `x_4_placar.txt:1-6`.

A inteira certificada para `596f5281a2d2cf989b120ebb5a237b9ac362b07f` reporta **21.188 testes, rc=0, VOLTA_VERDE**. (`x_5_volta.txt:19-39`)

## 5. Veredito

Zero bloqueios novos identificados no recorte apresentado. A corrida interna permanece saldo da DIA (b), e a sincronização dos botões permanece saldo da PORTA, conforme a redução autorizada. (`app/folha/porta_export.py:1383-1389`, `app/templates/folha/index.html:132`, `app/docs/CORTES.md:927`)

A rota existente está em `app/folha/urls.py:25`. A comparação integral independente com `02ba3306c` permanece [nao verificado], pois a cópia carece de metadados Git. Execução independente dos testes e conferência em produção [nao verificado].

## 21/12 17:03 · sessao f3facd351194 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: verde | proximo: construtor_tr5 e construtor_rev3 | onde: app/docs/PROMPTS.md:4190

## 1. Conferência do aval

**CONFERE. Nenhum bloqueio de lei ou de ! identificado.** O corte autoriza exatamente mais uma volta para cada fatia, dentro do FOCO vigente. (PROMPTS.md:4180,4183,4190; x_1_aval.txt:1-11)

| Premissa | Veredito | Evidência |
|---|---|---|
| Novo apetite tr5 e rev3 | Verde | PROMPTS.md:4190; BACKLOG.md:2938 | [nao verificado]
| Teto anterior esgotado | Verde | CORTES.md:927; BACKLOG.md:2938 | [nao verificado]
| Limite mensal Comercial desconta somente a primeira pausa | Verde | motor_calculo_v2.py:3688-3701 na main; :3814 na tr4, segundo x_6 | [nao verificado]
| `_jornada_do_dia` como autoridade | Verde | motor_calculo_v2.py:1434-1448; LEIS.md:75 | [nao verificado]
| `_limite_com_suprimido` | Verde | motor_calculo_v2.py:2018-2055 | [nao verificado]
| 12x36 já utiliza ambos os métodos | Verde | motor_calculo_v2.py:3146-3152 | [nao verificado]
| O127, te548, um colaborador | Verde | BACKLOG.md:1405 | [nao verificado]
| O177 encerrada | Verde | BACKLOG.md:1635 | [nao verificado]
| FERIADO-SEM-LIMITE-DO-SUPRIMIDO no ar | Verde | BACKLOG.md:2159 | [nao verificado]
| DOIS-BANG-V3 substitui V2 integralmente | Verde | PROMPTS.md:3667-3668 | [nao verificado]

A divergência de numeração está corretamente resolvida. A referência :3814 pertence à tr4, conforme x_6. Na main, o sítio equivalente está em `app/ponto/motor_calculo_v2.py:3688-3701`.

O V3 também proíbe indenização originada somente da diferença entre previsto e trabalhado. Essa proibição continua vigente. (PROMPTS.md:3668)

## 2. Matriz e as oito divergências preexistentes

**A decisão da sessão é compatível com o aval integral.** O item (2) contém uma formulação abrangente, mas o item (1) determina expressamente preservar a main nos dias sem pausa pré-assinalada. A cláusula PROIBIDO reforça essa delimitação do !. (x_1_aval.txt:3-4,9)

| Células | Quantidade | Destino |
|---|---:|---|
| F04, F05, N01, N02 — Comercial | 4 | Cura na tr5 |
| F06 — ambos os motores | 2 | Preserva-main |
| G03/G04 — ambos os motores | 4 | Preserva-main |
| Q06 — ambos os motores | 2 | Preserva-main |
| **Total** | **12** | |

Classificação conforme x_7 e decisão registrada no recorte x_4, RELATO.md:11151-11152.

A preexistência das oito divergências encontra respaldo na main:

- F06: o previsto desconta ambas as pausas, mas a devolução ao limite considera somente a primeira. (`app/escala/utils.py:2385-2394,2456-2478`)
- G03/G04: a tolerância de dez minutos permanece na indenização, contrariando a L-031 complemento. (`motor_calculo_v2.py:69,3084,3541`; `LEIS.md:80`)
- Q06: os ramos de indenização conservam a guarda superior a 360 minutos. (`motor_calculo_v2.py:3070-3075,3538`; `app/escala/models.py:6-20`)

As oito células devem continuar como casos de preservação, documentando o resultado exigido pela regra e a divergência financeira preexistente. Curá-las nesta volta ampliaria o !. (x_1_aval.txt:3-4,9; recorte x_4, RELATO.md:11152)

A matriz contém 39 cenários × 2 motores = 78 células, conforme x_7. Execução dos novos casos [nao verificado].

## 3. Reversão

**Confere a natureza dos dois bloqueios da rev2**, conforme o laudo x_8 e `RELATO.md:11169` da cópia.

| Bloqueio | Natureza |
|---|---|
| Perda de cobertura integrada snapshot/restore/rollback | Teste, conforme x_8, `bin/tests/test_reversao_o263.sh:302-308` |
| Repetição de falha de carga | Teste, conforme x_8, `bin/tests/test_reversao_o263.sh:114-164,477` |

A trava de produção está confirmada nos dois instrumentos. Ambos exigem `saas_hasner` nas configurações e na conexão. (`bin/snapshot_o263_comp10.py:34-35`; `bin/restore_o263_comp10.py:17-18`)

O ensaio autorizado deve recuperar a cobertura integrada nas competências 11 e 12, incluindo a divergência forçada com rollback integral, preservando essas travas. (x_1_aval.txt:7)

A execução independente da rev2 e os arquivos de teste específicos dessa candidata [nao verificado]. [nao verificado]

## 4. Sequência e PODE-EMITIR

O comando `selo_leitores_no_mesmo_numero` existe, aceita competência e empresa e exige zero divergências para o verde. (`app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:63-94,360-388`)

A porta exige carimbo válido da tentativa concluída e correspondente à competência. (`app/folha/porta_export.py:1367-1407`)

A sequência autorizada é:

1. Recorte, volta, verificador, DIFF 11/12, opus final, inteira e pouso próprio. (x_1_aval.txt:5; RELATO.md:6) [nao verificado]
2. Após ambos os pousos, snapshot 11/12, recálculo, selo verde e PODE-EMITIR comp 11. (x_1_aval.txt:9-10; RELATO.md:6) [nao verificado]
3. A p8r segue independentemente do PODE-EMITIR. (BACKLOG.md:2537; PROMPTS.md:4190)
4. Se a tr5 reprovar, PAREI ! com colaboradores, dias e minutos da comp 11 medidos na sombra pela função real. (x_1_aval.txt:6)

Atualização do PROXIMO da PORTA-MEDE [nao verificado].

## 5. Integridade da evidência

Os recortes fornecidos de PROMPTS, BACKLOG, RELATO e PROXIMO têm coleta declarada de 21/12 às 17:01. (x_2_prompts.txt:1; x_3_backlog.txt:1; x_4_relato.txt:1; x_5_proximo.txt:1)

O RELATO da cópia apresenta numeração diferente do recorte x_4. As colheitas de 16:55 e 17:00 estão comprovadas documentalmente pelo recorte, cuja referência é RELATO.md:11149-11152.

Identidade Git, ancestralidade das candidatas, execução independente dos 21.210 testes, alcance financeiro atual e estado do banco [nao verificado]. [nao verificado]

**Aval verde. Seguem os dois construtores dentro do corte de 16:52.** (PROMPTS.md:4190; recorte x_4, RELATO.md:11147-11152) [nao verificado]

## 21/12 17:01 · sessao 913023e3cb05 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar o recorte e executar o ensaio na sombra | onde: bin/ensaio_reversao_o263_sombra.sh:174

### Entrega

- Ensaio integrado das competências 11 e 12, com foto real, recálculo, restore, conferência dos 28 derivados e rollback provocado. `bin/ensaio_reversao_o263_sombra.sh:174-222`
- Porta canônica de recálculo `recalcular_fechamento_mes`. `app/ponto/services/fechamento.py:648`
- **Guarda de produção intacta.** A opção (ii) usa a importação dos instrumentos expressamente prevista pela guarda, dentro do tenant preparado por `--rodar`. `bin/snapshot_o263_comp10.py:45-52`, `bin/sombra.sh:625-627`
- Carga única em `setUpModule`, com encerramento imediato em caso de erro. `bin/tests/test_reversao_o263.sh:98-111`

### Placar local

| Caso | RC | Testemunha |
|---|---:|---|
| Controle | 0 | 14 testes em `bin/tests/test_reversao_o263.sh:483` |
| RED `2bd2ef330` | 5 | Carga em `bin/tests/test_reversao_o263.sh:98` |
| M1 — retirar `oraculo` | 1 | `bin/tests/test_reversao_o263.sh:250` |
| M2 — trocar `x` por `w` | 1 | `bin/tests/test_reversao_o263.sh:283` |
| M3 — substituir a guarda por `if False:` | 1 | `bin/tests/test_reversao_o263.sh:418` |
| M4 — deslocar `conferir_restaurado` para fora do `atomic` | [nao verificado] | `bin/ensaio_reversao_o263_sombra.sh:164` |

A falha de carga induzida separadamente em cada instrumento produziu RC 5, um erro de módulo e zero testes iniciados. `bin/tests/test_reversao_o263.sh:98-111`

M4 será confrontado com uma foto cujo decimal tem três casas, provocando divergência após a escrita. A conferência posterior exige igualdade integral dos mensais e diários, inclusive IDs e carimbos. `bin/ensaio_reversao_o263_sombra.sh:140-164`

### Comando exato para a sessão de sombra

```bash
PYTHONDONTWRITEBYTECODE=1 bash /home/ronald/wt-codex-intervalo-pre-assinalado-contrato-121816/bin/ensaio_reversao_o263_sombra.sh /home/ronald/saas-hasner
```

Ensaio, pista Django e certificação pelo Code e verificador [nao verificado].

LEI-AKITA: origem=bin/tests/test_reversao_o263.sh:98, testemunha=bin/sombra.sh:625, RED=bin/tests/test_reversao_o263.sh:98, quem-mais-le=app/ponto/tests/test_reversao_mensal.py:245, juizes novos=0, padrao=n/a (instrumento)

## 21/12 16:59 · sessao 3a895f83cdb2 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: matriz pronta | celulas 78, falham 12 | proximo: construtor_tr5 | onde: app/ponto/motor_calculo_v2.py:3795-3823

**Das 12 células com divergência perante a regra, quatro são curáveis pelo item (1) do aval.** As outras oito apresentam divergências anteriores à tr4, em dias sem pré-assinalação sujeitos à preservação da main. (app/ponto/motor_calculo_v2.py:69,2071,3197,3657,3814; x_1_aval_1652.txt, item 1)

## 1. Matriz pela regra

### Fundamentos

| Situação | Regra |
|---|---|
| Escala não marcada, pausa cadastrada sem batida | Descontar a pausa cadastrada do trabalhado. Intra indenizada zero. Pagar o excedente efetivamente comprovado. (app/docs/LEIS.md:79-82) |
| Escala marcada, pausa sem batida | Indenizar o suprimido. Devolver ao limite ordinário o intervalo que saiu do previsto, evitando duplicidade com HE. (app/docs/LEIS.md:79; app/ponto/motor_calculo_v2.py:2028-2071) |
| Pausa efetivamente batida | Descontar o gozo. Indenizar somente o suprimido, independentemente da marca e sem tolerância na indenização. (app/docs/LEIS.md:80) |
| Duas pausas | Ambas integram o cadastro e o previsto líquido do dia. (app/docs/LEIS.md:82; app/escala/models.py:1313-1353; app/escala/utils.py:2456-2478) |
| Piso do art. 71 | Até 240min, zero. Acima de 240 até 360min, 15min. Acima de 360min, 60min. Cadastro inferior ao piso exige tratamento da irregularidade cadastral. (app/escala/models.py:6-20,599-610; app/docs/PROMPTS.md:3744) |
| Duração sem horário | Até 240min, sem batida de pausa, contar integralmente o par. Acima desse corte, descontar a duração cadastrada quando aplicável. (app/docs/CORTES.md:759) |
| Pausa fixa parcialmente alcançada | Descontar somente a interseção com o par efetivo. O excedente segue a regra normal de HE. (app/docs/PROMPTS.md:3990) |
| Duração em turno misto | Descontar primeiro da base e do trecho diurno. (app/docs/CORTES.md:820) |
| DNA antigo | Preservar os marcos históricos legíveis. Ausência do modo do intervalo, sem marcos que o comprovem, deixa a modalidade indeterminada. (app/docs/LEIS.md:71; app/escala/models.py:1313-1353; app/ponto/juiz_batida.py:420-424) |
| Feriado em dobra | Preservar o juízo da dobra e a exclusão do suprimido já indenizado. (app/docs/PROMPTS.md:2956; x_1_aval_1652.txt, item 1) |
| HE | Exige trabalho efetivo comprovado. O previsto, por si, é insuficiente. (app/docs/PROMPTS.md:3668) |

### Convenção numérica

Todas as contas estão em minutos. Cada resultado tem a forma **T / I / L / H**, sendo:

- **T** — trabalhado.
- **I** — intrajornada indenizada.
- **L** — limite da HE ordinária.
- **H** — HE devida no dia e contribuição desse dia para o total mensal de HE.

O limite é diário, aplicado durante a apuração mensal. As propriedades do resultado somam as HE dos períodos. (app/ponto/motor_calculo_v2.py:359-367,3736-3823)

Para os casos ordinários, consideram-se dia previsto, par efetivo admitido pelo juiz, janela de HE desligada, ausência de feriado e demais guardas satisfeitas. São condições propostas para os casos da matriz, conforme a porta existente `apurar_intervalo`. (app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:22-89)

## 2. As três testemunhas

| Testemunha | Autoridade e leitura |
|---|---|
| Dia na apuração | `PeriodoCalculo`, em `Motor12x36.calcular_periodo` e `MotorComercial.calcular_periodo`. O Comercial consolida a HE diária em `calcular_mes`. (app/ponto/motor_calculo_v2.py:3171-3207,3259-3278,3638-3665,3694-3704,3736-3823) |
| HE mensal | `ResultadoMes` e o recálculo diário dentro do mensal Comercial. O fechamento grava as horas extras e a intra do resultado. (app/ponto/motor_calculo_v2.py:359-367,3795-3823; app/ponto/services/fechamento.py:1216-1221,1271) |
| Gravado/exibido | `DiaPago`, versão `motor`, lavrado pelo fechamento e consumido pelo espelho. (app/ponto/services/fechamento.py:1449-1480; app/ponto/services/dia_pago.py:377-396; app/ponto/services/espelho.py:800-854) |

Há duas testemunhas adicionais de consistência já ensaiadas pela tr4.

- `periodo.reler`, que reconstitui o período e recalcula seu excesso. (app/ponto/calculador/periodo.py:415-420,762-782,858-884)
- `alimentacao.rubricas_por_dia` → `regras.do_dia`, que alimenta a lavra do oráculo. (app/ponto/calculador/alimentacao.py:150-153,609-621; app/ponto/calculador/regras.py:865-879; app/ponto/services/fechamento.py:1499-1532)

O `_testemunhas` existente verifica o motor, `reler` e `rubricas_por_dia`. A matriz exige também verificar explicitamente o total mensal e a lavra efetiva de `DiaPago`. (app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:97-112)

## 3. Matriz financeira

São **39 cenários × 2 motores = 78 células**. Cada célula exige as três testemunhas, além das duas releituras de consistência.

Nas tabelas, **=** significa que as contas estáticas da tr4 coincidem com a regra. **M** identifica o resultado final do motor, que alimenta o mensal e a lavra. **R/O** identifica `reler` e as rubricas do oráculo. Execução independente dos casos [nao verificado].

### A. Uma e duas pausas fixas

Cadastro-base 07:00–19:00. `False` significa escala não marcada. `True` significa marcada.

| Caso | Cadastro e batidas | Regra T/I/L/H | Comercial tr4 | 12x36 tr4 | Prova |
|---|---|---:|---|---|---|
| F01 | False, 11–12. E07/S19 | 660/0/660/0 | = confere | = confere | motor_calculo_v2.py:2143-2162,3810-3823 |
| F02 | False, 11–12. E07/S20 | 720/0/660/60 | = confere | = confere | motor_calculo_v2.py:2050-2055,3260-3278,3810-3823 |
| F03 | True, 11–12. E07/S20 | 780/60/720/60 | = confere | = confere | motor_calculo_v2.py:2071,2123,3190-3200,3654-3658 |
| F04 | False, 10:00–11:25 e 14:00–15:25. E07/S19 | 550/0/550/0 | M 550/0/**635**/0; R/O =. **Falha** | = confere | escala/utils.py:2456-2478; motor_calculo_v2.py:3814-3817 |
| F05 | False, mesmas duas pausas. E07/S20 | 610/0/550/60 | M 610/0/**635/0**; R/O =. **Falha** | = confere | motor_calculo_v2.py:2143-2162,3814-3823; calculador/periodo.py:415 |
| F06 | True, mesmas duas pausas. E07/S20 | 780/170/720/60 | M =; R/O 780/170/635/145. **Falha anterior** | 780/170/635/145. **Falha anterior** | ponto/juiz_batida.py:161-178; escala/utils.py:2385-2394,2456-2478; motor_calculo_v2.py:2071,3260-3278 |

**F04 e F05 são o bloqueio das duas pausas.** F04 demonstra o limite incorreto mesmo quando a HE é zero. F05 demonstra a consequência financeira de 60min de HE perdida no fechamento Comercial. (app/ponto/motor_calculo_v2.py:3814-3823)

### B. Pausa cadastrada por duração

Cadastro-base 07:00–19:00, E07/S20, modo duração comprovado pelo DNA.

| Caso | Cadastro | Regra T/I/L/H | Comercial tr4 | 12x36 tr4 | Prova |
|---|---|---:|---|---|---|
| D01 | False, 30min, legado abaixo do piso | 750/0/690/60 | = confere | = confere | motor_calculo_v2.py:2165-2193,2050-2055 |
| D02 | False, 60min | 720/0/660/60 | = confere | = confere | motor_calculo_v2.py:2192-2193,2050-2055 |
| D03 | False, 90min | 690/0/630/60 | = confere | = confere | motor_calculo_v2.py:2167-2193,3817 |
| D04 | True, 30min | 780/60/720/60 | = confere | = confere | motor_calculo_v2.py:2073-2098,2123 |
| D05 | True, 60min | 780/60/720/60 | = confere | = confere | motor_calculo_v2.py:2071,3190-3200,3654-3658 |
| D06 | True, 90min | 780/90/720/60 | = confere | = confere | motor_calculo_v2.py:2073-2098,3190-3200,3654-3658 |

**D01 exige cadastro legado.** A criação normal de uma escala não marcada com duração de 30min abaixo do piso de 60min é recusada. O legado exige pendência cadastral ao DP. O corte 0912 estabelece o devido de 60min, enquanto a L-032 estabelece a dedução da duração cadastrada. Uma autorização para presumir outros 30min de descanso pré-assinalado [nao verificado]. (app/escala/models.py:599-610; app/docs/PROMPTS.md:3744; app/docs/LEIS.md:82; app/relatorios/pendencias.py:150-165)

### C. Gozo efetivamente batido

Cadastro 07:00–19:00, pausa fixa 11:00–12:00.

| Caso | Marca e batidas | Regra T/I/L/H | Comercial tr4 | 12x36 tr4 | Prova |
|---|---|---:|---|---|---|
| G01 | False. E07/S11/E11:20/S19 | 700/40/700/0 | = confere | = confere | test_intervalo_pre_assinalado_contrato.py:156-163; motor_calculo_v2.py:3654-3658 |
| G02 | True. E07/S11/E11:20/S19 | 700/40/700/0 | = confere | = confere | test_intervalo_pre_assinalado_contrato.py:164-171; motor_calculo_v2.py:3190-3200 |
| G03 | False. E07/S11/E11:50/S19 | 670/10/670/0 | 670/0/660/0. **Falha anterior** | 670/0/660/0. **Falha anterior** | LEIS.md:80; motor_calculo_v2.py:69,3197,3657 |
| G04 | True. E07/S11/E11:50/S19 | 670/10/670/0 | 670/0/660/0. **Falha anterior** | 670/0/660/0. **Falha anterior** | calculador/periodo.py:331; calculador/regras.py:872-874 |
| G05 | False. E07/S12/E13/S19 | 660/0/660/0 | = confere | = confere | test_intervalo_pre_assinalado_contrato.py:172-180; motor_calculo_v2.py:2129-2136 |
| G06 | True. E07/S12/E13/S19 | 660/0/660/0 | = confere | = confere | LEIS.md:80,82; motor_calculo_v2.py:3190-3200,3654-3658 |

G03/G04 documentam a tolerância indevida na indenização, expressamente identificada na L-031 complemento. A tr4 preserva essa condição anterior à obra. (app/docs/LEIS.md:80; x_4_diff_tr4.patch)

### D. Jornada curta

Q01–Q04 têm previsto bruto 07:00–19:00 e cadastro de duração de 60min. Q05/Q06 têm jornada planejada de 07:00–13:00 e duração de 15min.

| Caso | Cadastro e batidas | Regra T/I/L/H | Comercial tr4 | 12x36 tr4 | Prova |
|---|---|---:|---|---|---|
| Q01 | False, duração60. E07/S09:30 | 150/0/720/0 | = confere | = confere | test_intervalo_pre_assinalado_contrato.py:240-254 |
| Q02 | False, duração60. E07/S11 | 240/0/720/0 | = confere | = confere | test_intervalo_pre_assinalado_contrato.py:255-261,269-275 |
| Q03 | False, duração60. E07/S11:01 | 181/0/660/0 | = confere | = confere | test_intervalo_pre_assinalado_contrato.py:262-268,276-282 |
| Q04 | False, duração60. E07/S13 | 300/0/660/0 | = confere | = confere | motor_calculo_v2.py:2168-2193,3179,3646 |
| Q05 | False, duração15. E07/S13 | 345/0/345/0 | = confere | = confere | escala/models.py:6-20; motor_calculo_v2.py:2168-2193 |
| Q06 | True, duração15. E07/S13 | 360/15/360/0 | 360/0/360/0. **Falha anterior** | 360/0/360/0. **Falha anterior** | escala/models.py:6-20; LEIS.md:79; motor_calculo_v2.py:3185,3654 |
| Q07 | False, fixa08–09, previsto07–19. E07/S12 | 240/0/660/0 | = confere | = confere | motor_calculo_v2.py:2143-2162,3179,3646 |

O corte de 240min incide especificamente sobre a duração sem horário. Uma pausa fixa alcançada mantém seu desconto. (app/docs/CORTES.md:759; app/ponto/motor_calculo_v2.py:2143-2173)

### E. Pausa vazia ou parcialmente alcançada

| Caso | Cadastro e batidas | Regra T/I/L/H | Comercial tr4 | 12x36 tr4 | Prova |
|---|---|---:|---|---|---|
| V01 | False, legado previsto10–18, pausa18–19. E10/S18:20 | 480/0/420/60 | = confere | = confere | test_intervalo_pre_assinalado_contrato.py:283-296; motor_calculo_v2.py:2161-2162,3260-3265 |
| V02 | Mesmo cadastro. E10/S17:30 | 450/0/420/30 | = confere | = confere | test_intervalo_pre_assinalado_contrato.py:297-310; motor_calculo_v2.py:3260-3278 |
| V03 | False, previsto07–19, pausa17–18. E07/S16 | 540/0/660/0 | = confere | = confere | test_intervalo_pre_assinalado_contrato.py:311-320; motor_calculo_v2.py:3638-3658 |
| V04 | False, previsto07–19, pausa11–12. E11:15/S11:45 | 0/0/660/0 | = confere | = confere | motor_calculo_v2.py:2249-2253; calculador/periodo.py:287-304; calculador/nucleo.py:141-149 |

V01/V02 reproduzem o legado do B4. V04 pressupõe que o par efetivo fechado seja admitido pelo juiz. No caso de interseção vazia, a decisão continua carimbada com os minutos do cadastro, mesmo com desconto zero. (app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:283-320; app/ponto/motor_calculo_v2.py:2161-2162)

### F. DNA histórico e forma antiga

| Caso | Cadastro e batidas | Regra T/I/L/H | Comercial tr4 | 12x36 tr4 | Prova |
|---|---|---:|---|---|---|
| A01 | False, DNA11–12, template atual10–11:30. E07/S19 | 660/0/660/0 | = confere | = confere | test_intervalo_pre_assinalado_contrato.py:230-238; escala/models.py:1313-1353 |
| A02 | False, DNA só com hi/hf/hii/hfi, sem `intervalo_livre`, pausa11–12, ata antiga alinhável. E07/S20 | 720/0/660/60 | = confere | = confere | ponto/juiz_batida.py:262-297,323-338; motor_calculo_v2.py:2143-2162 |
| A03 | False, duração60 no template, DNA sem modo e sem marcos de pausa. E07/S20 | Preservação main, 780/60/720/60 | = confere | = confere | ponto/juiz_batida.py:420-424; motor_calculo_v2.py:2165-2166 |
| A04 | True, mesmo DNA antigo. E07/S20 | Preservação main, 780/60/720/60 | = confere | = confere | ponto/juiz_batida.py:420-424; motor_calculo_v2.py:2123 |

A02 tem evidência histórica suficiente para pré-assinalação fixa. A03/A04 conservam a apuração vigente porque a modalidade antiga é indeterminada. A possibilidade de recuperar essa modalidade em produção [nao verificado]. (app/escala/models.py:1313-1353; app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:119-130)

### G. Turno cruzando meia-noite

Cadastro do dia 19:00–07:00. No Comercial, utilizar override semanal de horário ou reproduzir cadastro legado. O cadastro padrão Comercial que cruza meia-noite é recusado. (app/escala/models.py:362-380,676-719)

| Caso | Cadastro e batidas | Regra T/I/L/H | Comercial tr4 | 12x36 tr4 | Prova |
|---|---|---:|---|---|---|
| N01 | False, fixa01–02. E19/S07 D+1 | 660/0/660/0 | M 660/0/**480/180**; R/O =. **Falha** | = confere | motor_calculo_v2.py:3607,3795-3823; test_intervalo_pre_assinalado_contrato.py:181-192 |
| N02 | False, duração60. E19/S07 D+1 | 660/0/660/0 | M 660/0/**420/240**; R/O =. **Falha** | = confere | motor_calculo_v2.py:2050-2055,2192-2193,3607,3810-3817 |

São dois contraexemplos adicionais, estáticos, da mesma origem do bloqueio. O limite mensal Comercial conserva a referência de 480min quando o horário cruza meia-noite. Incidência desse cadastro em produção e execução do override [nao verificado]. (app/ponto/motor_calculo_v2.py:3795-3817)

### H. Feriado e ausência de par

No Comercial, cenário de feriado em dobra. No 12x36, regime CLT com feriado compensado.

| Caso | Cadastro e batidas | Regra Comercial | Regra 12x36 | Comercial tr4 | 12x36 tr4 | Prova |
|---|---|---:|---:|---|---|---|
| H01 | False, fixa11–12, E07/S19, feriado | 660/0/—/660 HE100 | 660/0/660/0 | = confere | = confere | motor_calculo_v2.py:2004-2026,3232-3266,3762-3785 |
| H02 | True, fixa11–12, E07/S19, feriado | 720/60/—/660 HE100 | 720/60/720/0 | = confere | = confere | motor_calculo_v2.py:2004-2026,3232-3266,3762-3785 |
| Z01 | False, fixa11–12, previsto07–19, nenhuma batida | 0/0/—/0 | 0/0/—/0 | = confere | = confere | motor_calculo_v2.py:2770,2852-2888,3740-3744 |
| Z02 | True, mesmo cadastro, nenhuma batida | 0/0/—/0 | 0/0/—/0 | = confere | = confere | motor_calculo_v2.py:2770,2852-2888,3740-3744 |

Nos casos em dobra, deve-se verificar a rubrica específica de HE100 de feriado e o banco congelado, conforme os selos existentes. (app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:157-198)

## 4. Testes para o construtor [nao verificado]

**Arquivo T:** `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py`.

Os nomes abaixo sem referência a uma definição existente são propostas de testes. Cada caso deve alcançar os dois motores, aproveitando os métodos existentes e parametrizando o cadastro quando necessário. A porta atual e o verificador de testemunhas estão em T:22-89,97-112. [nao verificado]

| Célula | Teste existente de base ou novo teste a incluir em T | [nao verificado]
|---|---|
| F01 | Existente `test_RED_invariante_he_intra_dobrada`, T:206 |
| F02 | Existente `test_RED_excedente_real_nao_marcada`, T:200 |
| F03 | Novo `test_MATRIZ_fixa_marcada_com_excedente` |
| F04 | Novo `test_RED_duas_pausas_fixas_limite_sem_excedente` |
| F05 | Novo `test_RED_duas_pausas_fixas_excedente_real` |
| F06 | Novo controle `test_MATRIZ_duas_pausas_marcada_preserva_main` |
| D01 | Novo `test_MATRIZ_duracao_abaixo_piso_legado` |
| D02 | Existente `test_RED_excedente_real_nao_marcada_por_duracao`, T:213 |
| D03 | Novo `test_MATRIZ_duracao_acima_piso_com_excedente` |
| D04 | Novo `test_MATRIZ_duracao_marcada_abaixo_piso` |
| D05 | Existente `test_MORDE_te177_duracao_marcada`, T:133, ampliado para S20 |
| D06 | Novo `test_MATRIZ_duracao_marcada_acima_piso` |
| G01 | Existente `test_MORDE_batida_a_menor_nao_marcada`, T:156 |
| G02 | Existente `test_MORDE_batida_a_menor_marcada`, T:164 |
| G03/G04 | Novo controle `test_MATRIZ_batida_50_minutos_preserva_main`, com subcaso por marca |
| G05 | Existente `test_MORDE_pausa_integralmente_batida`, T:172 |
| G06 | Novo `test_MATRIZ_pausa_integralmente_batida_marcada` |
| Q01 | Existentes `test_RED_duracao_em_jornada_curta_12x36` e `_comercial`, T:240,248 |
| Q02/Q03 | Existentes os quatro `test_MORDE_duracao_em_240_minutos_*` e `test_MORDE_duracao_em_241_minutos_*`, T:255-281 |
| Q04 | Novo `test_MATRIZ_duracao_em_360_minutos` |
| Q05 | Novo `test_MATRIZ_jornada_prevista_seis_horas_duracao_15` |
| Q06 | Novo controle `test_MATRIZ_jornada_curta_marcada_preserva_main` |
| Q07 | Novo `test_MATRIZ_jornada_curta_pausa_fixa_alcancada` |
| V01 | Existente `test_RED_pausa_fixa_parcialmente_alcancada`, T:283 |
| V02 | Existente `test_RED_pausa_fixa_fora_do_par_comercial`, T:297 |
| V03 | Existente `test_RED_pausa_fixa_fora_do_par_12x36`, T:311 |
| V04 | Novo `test_MATRIZ_pausa_fixa_ocupa_par_inteiro` |
| A01 | Existente `test_RED_pausa_fixa_do_dna_congelado`, T:230 |
| A02 | Novo `test_MATRIZ_dna_fixo_antigo_sem_modo` |
| A03/A04 | Novo `test_MATRIZ_dna_duracao_sem_modo_preserva_main`, subcaso por marca |
| N01 | Existente `test_RED_cruza_meia_noite_nao_marcada`, T:181, com novo subcaso Comercial |
| N02 | Novo `test_RED_duracao_cruza_meia_noite_limite_autoridade` |
| H01/H02 | Novo `test_MATRIZ_feriado_preserva_dobra_por_regime`, subcaso por marca e motor |
| Z01/Z02 | Novo `test_MATRIZ_sem_batidas_sem_he`, subcaso por marca e motor |

Para D01, reutilizar o padrão de reprodução de cadastro legado já empregado em `apurar_intervalo` (T:46-50) e o selo de piso em `app/escala/tests/test_hpd_art71.py:291-318`.

### Selos existentes que continuam obrigatórios

- Duração sem vínculo e controle da marca `False`: `app/ponto/tests/test_intervalo_universal.py:60-78`.
- Pausa batida recortada a zero e duração sem posição na base: `test_MORDE_pausa_batida_recortada_a_zero` e `test_MORDE_duracao_sem_posicao_na_base`, T:322-340.
- Duração em turno misto: `test_RED_duracao_em_turno_misto_desconta_do_diurno`, T:222-229.
- O177, idempotência da dobra e congelamento do banco: `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:157-198`.
- Leitor financeiro único da marca: `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:165-184`.
- Previsto com duas pausas: `app/escala/tests/test_previsto_desconta_as_duas_pausas.py:44-63`.

## 5. Células para cura na tr5

| Célula | Limite tr4 | Limite exigido | HE tr4 → regra |
|---|---:|---:|---:|
| F04 Comercial | 635 | 550 | 0 → 0 |
| F05 Comercial | 635 | 550 | 0 → 60 |
| N01 Comercial | 480 | 660 | 180 → 0 |
| N02 Comercial | 420 | 660 | 240 → 0 |

Todas têm a mesma origem em `app/ponto/motor_calculo_v2.py:3795-3823`.

A condição da cura é a presença do carimbo `pausa_pre_assinalada_min is not None`. Nessa condição, o limite mensal deve partir da autoridade `_jornada_do_dia(dia)` e passar por `_limite_com_suprimido`, incluindo a dedução por duração uma única vez e respeitando a recusa quando não houver previsto. (app/ponto/motor_calculo_v2.py:1444-1459,2050-2055,3260-3265; x_1_aval_1652.txt, item 1)

### Divergências preexistentes

| Células | Divergência | Quantidade |
|---|---|---:|
| F06 Comercial e 12x36 | Devolução ao limite limitada à primeira pausa | 2 |
| G03/G04 Comercial e 12x36 | Supressão de 10min zerada pela tolerância | 4 |
| Q06 Comercial e 12x36 | Portão de indenização acima de 360min | 2 |
| **Total** | | **8** |

Essas divergências estão em caminhos sem pré-assinalação. Curá-las financeiramente nesta volta conflitaria com a ordem de preservar a ma

[truncado em 20000 de 20733 caracteres]

## 21/12 16:57 · sessao 566940638e13 · - · - · origem=Ronald (tmux)

### Testemunhas confirmadas

- **Dia da apuração** — `PeriodoCalculo` no 12x36, com trabalho, intra e HE decididos em `app/ponto/motor_calculo_v2.py:3171-3207,3259-3278`.
- **Mês** — `ResultadoMes.horas_extra_50/100` soma os períodos. `FechamentoMensal` grava essas rubricas e intra. (`app/ponto/motor_calculo_v2.py:359-367`; `app/ponto/services/fechamento.py:1216-1221,1271`)
- **Gravação e exibição** — `dia_pago.lavrar` recebe os períodos, grava `DiaPago` versão motor, e o espelho lê a linha lavrada. (`app/ponto/services/fechamento.py:1449-1480`; `app/ponto/services/dia_pago.py:201-210,377-396,930,1007-1033`; `app/ponto/services/espelho.py:453-466,800-854`)

As duas releituras são `periodo.reler` e `alimentacao.rubricas_por_dia` → `regras.do_dia`. Ambas usam a dedução carimbada na pré-assinalação. A segunda alimenta a lavra do oráculo. (`app/ponto/calculador/periodo.py:762-782,858-884`; `app/ponto/calculador/alimentacao.py:147-154,609-621`; `app/ponto/calculador/regras.py:865-879`; `app/ponto/services/fechamento.py:1493-1532`)

### Contas complementares

Unidade em minutos. Ordem T/I/L/HE.

| Cadastro | Batida | Tr4 12x36 |
|---|---|---|
| 07–19, fixa 60, False | E07/S12 | 240/0/660/0 |
| Mesmo, False | E07/S13 | 300/0/660/0 |
| Mesmo, True | E07/S12 | 300/0/660/0 |
| Mesmo, True | E07/S13 | 360/0/660/0 |
| 07–19, duração 30 legada, False | E07/S20 | 750/0/690/60 |
| 07–19, duração 60, False | E07/S20 | 720/0/660/60 |
| 07–19, duração 90, False | E07/S20 | 690/0/630/60 |
| 07–19, duração 30/60/90, True | E07/S20 | 780/60,60,90/720/60 |
| 07–19, duas fixas 85, False | E07/S20 | 610/0/550/60 |
| 07–19, duas fixas 85, True | E07/S20 | 780/170/635/145 |

Fundamento das contas `app/ponto/motor_calculo_v2.py:2050-2071,2143-2193,3171-3207,3259-3278`; `app/escala/utils.py:2362-2394,2456-2478`. As contas curtas pressupõem par efetivo fechado e reconhecido pela autoridade. Execução independente [nao verificado].

A última linha mantém uma dívida anterior, pois o previsto desconta ambas as pausas e a devolução do suprimido considera somente a primeira. O aval item (1) preserva dias sem pré-assinalação.

### Controles e casos novos

- Gozo parcial em jornada curta já possui F7b/F7c, com E09:30/S12/E13/S15 e pausa 12–13. Comercial dá 270 trabalhados, 12x36 dá 330 e sua releitura pode dar 270. F7c é falha esperada anterior à obra. (`app/ponto/tests/test_o280_bateria_da_lei.py:2055-2118`; `app/ponto/calculador/periodo.py:752-765`)
- Gozo de 50 dos 60 minutos cadastrados exige indenizar 10 pela L-031. A tr4 conserva a tolerância anterior de 10 minutos, inclusive no motor e releituras. (`app/docs/LEIS.md:80`; `app/ponto/motor_calculo_v2.py:69,3196,3655`; `app/ponto/calculador/periodo.py:330-332`)
- DNA antigo sem modo de intervalo e sem marcos fixos possui controle `test_RED_dna_sem_o_MODO_nao_afirma_dia_sem_pausa`. (`app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:119-130`) DNA antigo com marcos fixos legíveis permite pré-assinalação. (`app/escala/models.py:1313-1355`; `app/ponto/motor_calculo_v2.py:2143-2165`)
- Para feriado, controle explícito em `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:157-198`. E07/S19 com uma fixa 60 produz 660/0/HE100 660 no Comercial não marcado e 720/60/HE100 660 no marcado. No ciclo 12x36 compensado, HE100 é zero nos dois. (`app/ponto/motor_calculo_v2.py:1027-1048,2004-2026,3220-3266,3762-3790`)
- Os testes novos devem estender `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:97-112` às somas mensais e à lavra real, pois `_testemunhas` atualmente testa motor, rubricas e releitura. A execução desses novos testes permanece [nao verificado].

## 21/12 16:57 · sessao 5554ad94dda0 · - · - · origem=Ronald (tmux)

### Comercial — resultados da leitura

O limite transitório por período é 480 minutos, ajustado pela pausa por duração ou pelo suprimido. O mensal zera essas HE e recalcula pelo DNA, descontando somente a primeira pausa. (`app/ponto/motor_calculo_v2.py:3607,3694-3704,3740-3748,3795-3829`)

Para jornada prevista 07:00–19:00 e batidas E07:00/S20:00:

| Cadastro | Trabalhado | Intra | Limite pela regra | HE pela regra | Limite/HE tr4 Comercial |
|---|---:|---:|---:|---:|---:|
| Fixa 60, False | 720 | 0 | 660 | 60 | 660/60 |
| Duas fixas 85+85, False | 610 | 0 | 550 | 60 | **635/0 — falha** |
| Duração 60, False | 720 | 0 | 660 | 60 | 660/60 |
| Duração 90, False | 690 | 0 | 630 | 60 | 630/60 |
| Duração 60, True | 780 | 60 | 720 | 60 | 720/60 |
| Duração 90, True | 780 | 90 | 720 | 60 | 720/60 |
| Duração 30, True | 780 | 60 | 720 | 60 | 720/60 |

Contas estáticas pelas regras L-031/L-032 e pelos cortes, com as guardas satisfeitas. (`app/docs/LEIS.md:79-82`, `app/escala/utils.py:2456-2478`, `app/ponto/motor_calculo_v2.py:2050-2071,2092-2099,2143-2193,3638-3665,3810-3829`)

**Controles adicionais**

- Cadastro legado por duração de 30 minutos, False. L-032 determina desconto declarado, 750 trabalhados, intra zero, limite 690 e HE 60. O piso devido de 60 gera pendência de cadastro ao DP. A escrita já recusa cadastro novo abaixo do piso. (`app/docs/PROMPTS.md:3744,4175`, `app/escala/models.py:598-607,830-835`, `app/relatorios/pendencias.py:138-166`, `app/escala/views.py:344-353`)
- DNA antigo fixo conserva suas janelas pelas chaves dos marcos, inclusive sem `intervalo_livre`. DNA de duração sem a chave recebe explicitamente a resposta `dna sem modo de intervalo` e conserva a apuração anterior sem carimbo. (`app/escala/models.py:1313-1353`, `app/ponto/juiz_batida.py:420-423`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:119-130`)
- Duas pausas marcadas, sem batida de intervalo, constituem controle de preservação da main. Comercial paga 60 HE, mas as releituras e 12x36 calculam 145, pois acrescentam somente 85 dos 170 indenizados ao previsto 550. Essa divergência antecede o carimbo. (`app/escala/utils.py:2385-2394`, `app/ponto/motor_calculo_v2.py:2071,3264-3265,3814-3817`, `app/ponto/calculador/periodo.py:415,520`)
- Comercial em turno cruzando meia-noite apresenta a mesma falha estrutural de autoridade, com fallback de 480. Em DNA legado 19:00–07:00, pausa 01:00–02:00 e batidas exatas, a regra dá 660 trabalhados, intra e HE zero. O limite mensal 480 gera HE 180. Cadastro padrão novo cruzando meia-noite é recusado, porém `horarios_por_dia` admite a geometria por override. Execução [nao verificado]. (`app/escala/models.py:362-380,676-719`, `app/ponto/motor_calculo_v2.py:3810-3829`)
- A dobra de feriado é decidida pelo escritor existente antes do limite mensal, com `continue`. (`app/ponto/motor_calculo_v2.py:2004-2025,3760-3785`)
- O tratamento do previsto zero deve seguir a guarda de 12x36, que recusa excedente sem previsto conhecido, inclusive ao consumir a dedução de duração. (`app/ponto/motor_calculo_v2.py:3260-3265`)

Execução independente e incidência produtiva [nao verificado].

## 21/12 16:55 · sessao 6c922807128f · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: diverge 1 | proximo: corrigir referencia de linha e seguir matriz e rev3 | onde: app/ponto/motor_calculo_v2.py:3698

**a. DIVERGE — somente a referência de linha.** Na cópia, a linha 3814 pertence ao `MotorPlantao`. O limite mensal do Comercial desconta somente a primeira pausa em `app/ponto/motor_calculo_v2.py:3688-3701`.

O diagnóstico da tr4 confere com o registro. No caso de duas pausas de 85 minutos, a main dava HE 60 e a tr4 dá HE zero. B1–B4 verdes e 21.210 testes verdes também estão registrados. (`app/docs/BACKLOG.md:2938`, `app/docs/RELATO.md:11155-11158`). A execução independente da tr4 está [nao verificado].

**b. CONFERE.** Os dois métodos existem.

- `_jornada_do_dia` consulta o previsto da autoridade. (`app/ponto/motor_calculo_v2.py:1434-1450`)
- `_limite_com_suprimido` acrescenta somente o suprimido indenizado até o limite anteriormente descontado. (`app/ponto/motor_calculo_v2.py:2018-2056`)
- O 12x36 já combina os dois, preservando a guarda de previsto zero para evitar HE indevida. (`app/ponto/motor_calculo_v2.py:3146-3152`)
- A autoridade do previsto desconta ambas as pausas. (`app/escala/utils.py:2456-2478`)

**c. CONFERE.** A O127 registra fechamento sem obra em 13/12 às 06:36, com medida na sombra de **1 colaborador**, sendo `te548` o único dos 341 modelos com segundo intervalo. (`app/docs/BACKLOG.md:1405`). A incidência atual da regressão nas competências 11 e 12 está [nao verificado].

**d. CONFERE.**

- O177 está fechada desde 11/12 às 17:07. (`app/docs/BACKLOG.md:1635`)
- FERIADO-SEM-LIMITE-DO-SUPRIMIDO consta como no ar desde 29/11. A dobra tem ramo próprio, anterior ao limite diário comercial. (`app/docs/BACKLOG.md:2159`, `app/ponto/motor_calculo_v2.py:3645-3667`)
- DOIS-BANG-V3-1012-1520 substitui integralmente o V2-1012-1503 e proíbe HE ou indenização nascer da diferença entre previsto e trabalhado. (`app/docs/PROMPTS.md:3667-3668`)

**e. CONFERE.**

- O selo mora em `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:63-94`. Mede por empresa e competência, com veredito verde ou vermelho em `:374-388`.
- A linha `PODE-EMITIR` por empresa é exigida pelo FOCO e consta do roteiro registrado em `app/docs/PROMPTS.md:4180` e `app/docs/RELATO.md:1480`.
- O juiz da liberação é `estado_da_porta`, cujo estado `PRONTA` exige tentativa concluída e carimbo válido com zero divergência. (`app/folha/porta_export.py:1367-1407`)

**f. CONFERE pelo registro.** Os dois bloqueios são de cobertura integrada e encerramento imediato na falha de carga. (`app/docs/RELATO.md:11165`, `app/docs/PROMPTS.md:4188`)

A trava de produção existe nos dois instrumentos da cópia, conferindo tanto as configurações quanto a conexão viva:

- `bin/snapshot_o263_comp10.py:34-35`
- `bin/restore_o263_comp10.py:17-18`

A preservação dessas guardas na candidata rev2 está [nao verificado]. O ensaio integrado exigido no item (5) responde aos dois bloqueios registrados.

**g. CONFERE — nenhuma contradição de lei identificada.**

- **FOCO.** A reversão integra o caminho necessário ao TXT, expressamente autorizada no corte das 14:13. (`app/docs/PROMPTS.md:4180,4188`, `app/docs/RELATO.md:1480-1482`)
- **Apetite.** O novo corte literal concede uma volta adicional, suprindo a condição registrada às 16:28 e 16:47. (`app/docs/CORTES.md:927`, `app/docs/RELATO.md:11158,11165`)
- **L-117.** A cura aplica L-031/L-032 mediante corte literal, dentro da moratória. (`app/docs/LEIS.md:79-82`, `:140`)
- **Zona inviolável.** O aval explícito restringe o motor à fatia autorizada. A matriz anterior ao código cumpre a LEI-AKITA 13. (`CLAUDE.md:119`, `:189-192`, `:39-45`, `app/docs/PROMPTS.md:4183`)
- **P8r.** O despacho das 16:44 está registrado. (`app/docs/RELATO.md:11163`)

**Segue sem PAREI.** Corrigir a referência ao sítio do Comercial, conservar a guarda de previsto zero do 12x36 e executar a volta autorizada de cada fatia. (`app/ponto/motor_calculo_v2.py:3698-3701`, `:3146-3152`, `app/docs/CORTES.md:927`).

## 21/12 16:54 · sessao aa3c6dae8c2e · - · - · origem=Ronald (tmux)

Regra confirmada para a matriz:

- L-031 define a marca somente para pausa sem batida. L-032 desconta o cadastrado. Gozo parcial batido indeniza apenas o suprimido, independentemente da marca e sem tolerância. (`app/docs/LEIS.md:79-82`)
- Duração sem horário sai do par acima de 240 minutos. Até 240 minutos, conta-se integralmente. Pausa fixa desconta apenas a interseção alcançada. (`app/docs/CORTES.md:759,820`; `app/docs/PROMPTS.md:3990`)
- Piso legal de 0, 15 ou 60 minutos conforme duração. Cadastro novo abaixo do piso é recusado, salvo a exceção indicada para escala marcada. Legado abaixo do mínimo exige pendência ao DP. (`app/escala/models.py:6-20,599-610`; `app/docs/PROMPTS.md:3744`; `app/escala/tests/test_hpd_art71.py:291-318`)
- DNA antigo com marcos fixos continua legível. Ausência do segundo par significa uma pausa. Ausência do modo e dos marcos de intervalo não autoriza inventar duração. (`app/docs/LEIS.md:71`; `app/escala/models.py:1313-1353`; `app/ponto/juiz_batida.py:323-338,420-430`)

Falhas adicionais a considerar no Comercial, além das duas pausas de 85 minutos:

| Cadastro não marcado | Batidas | Regra T/I/L/HE | Tr4 T/I/L/HE |
|---|---|---|---|
| 19h–07h, fixa 01h–02h | E19h/S07h+1 | 660/0/660/0 | 660/0/480/180 |
| 19h–07h, duração 60 | E19h/S07h+1 | 660/0/660/0 | 660/0/420/240 |

O limite Comercial permanece em 480 minutos quando a escala cruza a meia-noite. Ambos os casos são curáveis pelo item (1) do aval. (`app/ponto/motor_calculo_v2.py:3607,3795-3823,2050-2055`; `app/escala/utils.py:2456-2478`)

A tolerância indevida para supressão de 10 minutos e a ausência de indenização na faixa de 4h–6h são divergências anteriores à obra. O aval preserva os dias sem pré-assinalação. (`app/docs/LEIS.md:80`; `app/ponto/motor_calculo_v2.py:69,3185-3198,3655-3658`; `app/ponto/calculador/periodo.py:305-331`; `x_1_aval_1652.txt`, item 1)

## 21/12 16:52 · sessao da2aefa7d311 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: disponibilizar a arvore tr4 para completar a sonda | onde: app/ponto/motor_calculo_v2.py:2098-2166

A função `_pausa_pre_assinalada` está ausente da cópia entregue. As linhas indicadas contêm `_intervalos_na_janela` e `_intra_real`. Sua assinatura, dependências e retorno na tr4 estão [nao verificado].

A sonda abaixo verifica os dois pré-requisitos, preservando a LEI-AKITA 8 (`CLAUDE.md:28-29`).

```python
import logging

from django.db import connection, transaction

from colaboradores.models import Empresa
from folha.export import competencia_entregue
from ponto.motor_calculo_v2 import MotorComercial

logging.disable(logging.CRITICAL)

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION READ ONLY")

    empresas = list(Empresa.objects.values_list('pk', flat=True))

    for mes in (11, 12):
        exportadas = {
            eid for eid in empresas
            if competencia_entregue(eid, mes, 2026)
        }
        abertas = set(empresas) - exportadas

        print('EXPORTACAO', 202600 + mes,
              len(abertas), len(exportadas))

    presente = callable(
        getattr(MotorComercial, '_pausa_pre_assinalada', None)
    )
    print('FUNCAO_REAL', int(presente))

    if not presente:
        raise SystemExit(1)

print('FIM')
```

**Leituras da sonda**

- Empresas — `app/colaboradores/models.py:40`.
- Exportação vigente por empresa e competência, pelo juiz real — `app/folha/export.py:668-706`.
- Existência da função no motor Comercial — `app/ponto/motor_calculo_v2.py:3484`.

**Endereços para completar a contagem**

- Regime Comercial decidido pela fábrica `get_motor`, inclusive o redirecionamento de turnos partidos — `app/ponto/motor_calculo_v2.py:3928-4005`.
- Vínculo do dia — `app/escala/alimentacao.py:346-370`.
- Pausas do DNA congelado — `app/escala/models.py:1313-1355`.
- Marca de indenização — `app/escala/models.py:107`.
- Carregamento de vínculo e células no motor — `app/ponto/motor_calculo_v2.py:906,2562`.

O envelope permite executar código da candidata em PROD mediante `SONDA_ARVORE`, com a role de leitura (`bin/sonda_leitura.sh:226-240`).

**Saldo:** situação das exportações 11/12, colaboradores elegíveis e dias por estrato [nao verificado]. A contagem definitiva depende do corpo real da função da tr4.

## 21/12 16:48 · sessao d4fd175edb8e · PORTA-MEDE-A-QUE-VAI-SAIR · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e encaminhar ao opus final | onde: app/folha/views.py:147

## Recorte p8r entregue

| Arquivo | Destino |
|---|---|
| `app/folha/views.py:147` | Mantidas as recusas parametrizadas e a recusa integral por HE. GET de estado e prévia restaurados a `02ba3306c` a partir da linha 320. |
| `app/core/respostas.py:123` | Mantido integralmente como na candidata. |
| `app/templates/folha/_estado_da_porta.html:1` | Restaurado à base da obra. |
| `app/templates/folha/exportar.html:62` | Restaurado à base da obra. |
| `app/templates/folha/index.html:130` | Restaurado à base da obra. |
| `app/folha/tests/test_porta_sem_beco.py:99` | Mantido integralmente como na candidata. |
| `app/folha/tests/test_he_retem_so_o_colab.py:312` | Mantido integralmente como na candidata. |
| `app/folha/tests/test_porta_estado_na_tela.py:33` | Restaurado à base da obra. |
| `app/folha/tests/test_raiox_dias_deriva.py:68` | Restaurado à base da obra. |
| `app/folha/tests/test_fechamento_para_folha.py:544` | Hunk misto. Preservados os testes do caso de origem, a seleção na volta e o segundo clique humano mediante a prévia restaurada. Retirados os testes do polling novo e da sincronização dos botões. |

Os dois chamadores de produção de `bloco_do_estado` foram recuperados (`app/folha/views.py:335` e `:396`). A rota original foi preservada (`app/folha/urls.py:25`).

## RED-CERTO

| Teste preservado | RED esperado em `02ba3306c` e mutante |
|---|---|
| `test_recusas_da_porta_voltam_com_o_recorte_em_post_comum_e_htmx` | Restaurar a volta sem parâmetros ou suprimir `redirect_htmx=True`. Falham as verificações de destino e feedback (`app/folha/tests/test_porta_sem_beco.py:119`). |
| `test_demais_recusas_depois_da_porta_verde_preservam_a_tripla` | Restaurar individualmente as voltas antigas das quatro recusas. Falham as verificações da tripla (`app/folha/tests/test_porta_sem_beco.py:471`). |
| `test_todos_retidos_mostram_o_que_decidir_sem_gerar_registro` | Restaurar o `HttpResponse` direto da base. Falha a exigência de trilha. Remover a mensagem explícita ou os parâmetros do link também contraria as respectivas asserções (`app/folha/tests/test_he_retem_so_o_colab.py:320`). |
| `test_origem_novembro_pela_folha` e `test_origem_dezembro_pela_exportacao` | Restaurar a recusa da conferência com destino sem parâmetros. Falha a seleção após seguir o redirecionamento real (`app/folha/tests/test_fechamento_para_folha.py:613`). |

**Verificação estrutural concluída.** A comparação por conteúdo confirmou as restaurações, a preservação integral dos 13 testes originais de `FechamentoParaFolhaTest` e a sintaxe dos arquivos Python (`app/folha/tests/test_fechamento_para_folha.py:99`). RED executado, mutantes mortos e suite verde [nao verificado].

## Saldos

- PORTA — sincronização dos botões e atualização integral pelo polling, retiradas conforme `x_1_laco_p7.md`, seção 3.
- DIA (b) — corrida interna da autoridade (`app/folha/porta_export.py:1388`). Reprodução concorrente [nao verificado].

Diff entregue na cópia, pendente de certificação pelo Code e opus final.

## 21/12 16:47 · sessao d6dcf3ce8127 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 0 | proximo: recuperar cobertura integrada e encerrar na primeira falha de carga | onde: bin/tests/test_reversao_o263.sh:302

### 1. Cobertura da rev1 — BLOQUEIA

| Testemunha anterior | Situação na rev2 |
|---|---|
| Completude dos 28 derivados | Preservada. `app/ponto/tests/test_reversao_mensal.py:30-37`, `bin/tests/test_reversao_o263.sh:206-219` |
| Conversão dos campos | Dividida entre campos Django reais e serialização no host. `app/ponto/tests/test_reversao_mensal.py:39-60`, `bin/tests/test_reversao_o263.sh:206-219` |
| Versões motor e oráculo | Preservada nos filtros do instrumento e nas operações ORM da pista. `bin/tests/test_reversao_o263.sh:235-241`, `app/ponto/tests/test_reversao_mensal.py:252-266` |
| Abertura exclusiva `x` | Preservada com arquivo real, segunda abertura recusada e bytes conferidos. `bin/tests/test_reversao_o263.sh:266-270` |
| Competências independentes | Parcial. O universo real permanece testado, mas a restauração dos valores distintos de cada competência passou a usar mocks. `app/ponto/tests/test_reversao_mensal.py:196-201`, `bin/tests/test_reversao_o263.sh:252-276` |
| Guarda, recusa e retorno parcial | Preservados os testes das decisões e chamadas. Perdeu-se a conferência do rollback real provocado pelo instrumento após a primeira escrita aceita. `bin/tests/test_reversao_o263.sh:394-408`, `app/ponto/tests/test_reversao_mensal.py:268-283` |
| Foto vazia e universo alterado | Parcial. O host cobra o alvo congelado e exercita DRY. Saiu o APPLY real após desligamento e entrada de colaboradores. `x_8_diff_rev2.patch:135`, `bin/tests/test_reversao_o263.sh:336-351` |
| Snapshot, restauração e rollback conjuntos | **Cobertura integrada perdida.** A pista reproduz as operações ORM e o host recebe estados previamente fabricados. `app/ponto/tests/test_reversao_mensal.py:245-266`, `bin/tests/test_reversao_o263.sh:284-308` |

A rev1 conferia o banco durante a execução do próprio restore. Essa testemunha saiu no último hunk do teste mensal. (`x_8_diff_rev2.patch:135`) [nao verificado]

### 2. Candidata e falha de carga — BLOQUEIA

A origem dos instrumentos está correta. O selo determina a raiz pelo próprio caminho, carrega os dois módulos por caminho explícito e a bateria compartilhada seleciona os selos da candidata. (`bin/tests/test_reversao_o263.sh:5-24,90-96,162-164`, `bin/suite_impacto_host.sh:433-440`)

A falha de carga produz RC diferente de zero. Entretanto, cada `setUp` carrega novamente os instrumentos e `unittest.main` roda sem `failfast`. Uma falha persistente de importação pode ser repetida nos testes seguintes, contrariando a saída imediata exigida pelo aval. (`bin/tests/test_reversao_o263.sh:114-164,477`, `x_6_aval.txt:5`)

O encerramento imediato pelo lançador externo do recorte permanece [nao verificado].

### 3. Contraexemplo adversarial

Considere deslocar `conferir_restaurado(...)` para depois da saída de `transaction.atomic()`, mantendo o rollback do DRY dentro da transação. (`bin/restore_o263_comp10.py:169-175`)

- **Instrumento real:** o DRY conferiria o estado já revertido e falharia. No APPLY, uma divergência seria detectada depois da efetivação das escritas. (`bin/restore_o263_comp10.py:122-137,169-175`)
- **Host:** continuaria recebendo os estados programados `antes, depois, antes`. A asserção das chamadas de `estado` não verifica se a conferência ocorreu dentro da transação. (`bin/tests/test_reversao_o263.sh:301-334`)
- **Pista:** continuaria executando sua própria sequência correta de operações ORM. (`app/ponto/tests/test_reversao_mensal.py:247-266`)

O contraexemplo demonstra estaticamente a perda da testemunha integrada. A execução desse mutante permanece [nao verificado].

### 4. Fábrica compartilhada — VERDE pelo diff fornecido [nao verificado]

A rev2 altera somente o teste mensal e acrescenta o selo de host. Os diffs fornecidos preservam suite, montagem, wrapper, disjuntor e runner. (`x_8_diff_rev2.patch:1`, `x_1_diff.patch:1`, `app/docs/CORTES.md:751`)

A solução respeita a montagem existente de `app/` em `/app`. (`bin/suite.sh:607-610,893`)

A identidade Git e a integralidade dos diffs estão [nao verificado], pois a cópia está sem metadados Git acessíveis.

### 5. Dinheiro e exportada — VERDE quanto ao código [nao verificado]

A rev2 modifica exclusivamente testes. A restauração continua usando a porta existente, inclusive sua trilha para competências exportadas. (`x_8_diff_rev2.patch:1`, `bin/restore_o263_comp10.py:153-158`, `app/ponto/services/fechamento.py:1744-1756`)

Ausência de alterações nos dados de produção das competências 11 e 12 [nao verificado].

### Placar recebido

Controle verde, RED e M1–M3 mortos pelo host, com sete testes verdes na pista em cada caso. A volta inteira registra 21.191 testes, 143 selos de host verdes e RC 0. (`x_4_placar.txt:1-5`, `x_5_volta.txt:29-39`) [nao verificado]

O placar comprova as testemunhas selecionadas. Os dois bloqueios acima permanecem descobertos. (`bin/tests/test_reversao_o263.sh:302-308,477`)

## 21/12 16:44 · sessao 55f601e75637 · PORTA-MEDE-A-QUE-VAI-SAIR · leitura · origem=Code

RESUMO: achado | proximo: B — reduzir à cura da volta parametrizada e certificar o recorte | onde: app/folha/views.py:148

**DECIDIDO PELA LEI — ENTRADA-COM-APETITE, item (5): B | contestavel.** O teto de duas voltas foi excedido. Cabe reduzir a entrega, conforme `app/docs/CORTES.md:927` e `app/docs/BACKLOG.md:2537`.

### 1. Julgamento do B1

**Saldo da autoridade da porta.**

- A corrida nasce na leitura do pedido seguida da consulta à trava, dentro de `app/folha/porta_export.py:1383-1389`.
- O polling anterior já consumia essa autoridade, conforme o diff fornecido e `app/folha/porta_export.py:1427-1431`.
- A candidata acrescenta o risco de apresentar um botão com ação incorreta. Reprodução pela porta de produção, dinheiro errado ou exportação indevida [nao verificado]. Aplica-se o critério de prova de `CLAUDE.md:162-167`.
- **Dono:** DIA-DA-BATIDA-JUIZ-UNICO, grupo (b), responsável pelo arquivo, conforme `app/docs/RELATO.md:1377` e `app/docs/BACKLOG.md:2537`.

### 2. Impedimento adicional ao pouso integral [nao verificado]

A candidata deixa **`bloco_do_estado` órfão de produção**. O diff retira seus chamadores e conserva a função, inclusive um teste que inspeciona seu código (`app/folha/views.py:348-358`, `:421`, `app/folha/porta_export.py:1420`, `app/folha/tests/test_b1_portao_he_nasce_desligado.py:73`).

A L-111 exige a retirada do órfão no mesmo commit. O arquivo necessário para isso está proibido nesta fatia. Portanto, p1–p7 integralmente encontram um impedimento independente do B1 (`app/docs/LEIS.md:139`, `CLAUDE.md:168`, `app/docs/BACKLOG.md:2537`).

### 3. Recorte que deve pousar

| Destino | Entrega |
|---|---|
| POUSA, após certificação | Volta com empresa, mês e ano, incluindo recusas comuns e HTMX. `app/folha/views.py:148-166`, `app/core/respostas.py:173-192` |
| POUSA, após certificação | Recusa integral por HE, mensagem, trilha e volta parametrizada. `app/folha/views.py:267-274`, `app/folha/tests/test_he_retem_so_o_colab.py:312-337` |
| SAI — dona PORTA | Novo GET, sincronização dos botões, swap integral e atualização dos retidos. Recuperar os chamadores anteriores de `bloco_do_estado` no recorte. `app/folha/views.py:320-499`, `app/templates/folha/_estado_da_porta.html:1-58` |
| SALDO — dona DIA (b) | Corrida interna da autoridade. `app/folha/porta_export.py:1388`, `app/docs/RELATO.md:1377` |

Esse recorte cura diretamente a perda de empresa e competência registrada no caso de origem, utilizando os testes de recusa já escritos. (`x_3_aval.txt:2-4`, `app/folha/tests/test_porta_sem_beco.py:99-160`, `:471-500`).

A certificação de um subconjunto com hash próprio [nao verificado].

### 4. Pode pousar agora?

**Não.**

- **DIFF:** existe o diff fornecido da candidata integral. Falta conferir o recorte efetivamente escolhido.
- **Inteira:** os 21.194 testes verdes são reportados pelo verif_p7. Certificação independente e inteira do recorte [nao verificado]. O certificado exige o SHA que pousa (`bin/pista_certifica.sh:54-56`).
- **Opus final:** obrigatório por mão única, pois o diff toca `folha/`. Laudo final [nao verificado]. (`CLAUDE.md:159-174`, `bin/mao_unica.py:233-242`).
- **APROVA-DIFF:** a exigência mecânica do recibo por digest alcança `bin/`, migrations e petrea. A mão única deste recorte exige opus final. (`bin/disjuntor.py:2587-2606`).
- **FOCO-NO-TXT-2112-1145:** texto e condições de vigência [nao verificado].

**Próximo passo:** recortar a entrega, registrar os saldos com seus donos e certificar a árvore reduzida pelo rito de pouso, sem abrir p8 de cura. (`app/docs/CORTES.md:927`, `CLAUDE.md:168-174`).

Nenhum arquivo foi criado, editado ou apagado.

## 21/12 16:40 · sessao deeb25ae4773 · PORTA-MEDE-A-QUE-VAI-SAIR · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: certificar a corrida dentro da autoridade de estado e encaminhar ao responsável pela porta | onde: app/folha/porta_export.py:1388

## P7 — As duas curas conferem

- **Ordem:** o estado é lido antes da classificação. A conclusão da mesma tentativa durante `dias_que_seguram` conserva `EM_CONFERENCIA` e permite outro polling. (`app/folha/views.py:379-380`)
- **Detalhes abertos:** a restauração usa a chave do motivo e suporta a reordenação dos grupos e o fechamento pelo operador. (`app/templates/folha/_estado_da_porta.html:18-35`, `app/folha/tests/test_fechamento_para_folha.py:682-718`)
- `_estado_na_tela` devolve `(texto, contexto)` e possui um único chamador efetivo. (`app/folha/views.py:344`, `:379`)

## B1 — Corrida residual dentro de `estado_da_porta`

Existe outra intercalação capaz de interromper o polling quando a conferência termina verde. [nao verificado]

1. O GET lê o pedido ainda `EM_CURSO`. (`app/folha/porta_export.py:1383`)
2. O job conclui com zero, grava carimbo e estado e libera a trava. (`app/folha/porta_export.py:1275-1278`, `:1002`)
3. O GET consulta `tentativa_morta` com o pedido anteriormente carregado. A trava já liberada produz diagnóstico de processo morto. (`app/folha/porta_export.py:1317-1320`, `:1388`)
4. O estado devolvido é `FALHA`. A tela apresenta **Conferir números** e encerra o polling, embora a tentativa esteja concluída em zero. (`app/folha/porta_export.py:1389`, `app/folha/views.py:328-343`, `app/templates/folha/_estado_da_porta.html:48`)

Um clique nesse botão pode gerar o TXT, pois o POST volta a consultar a autoridade, agora pronta. Isso contraria o objetivo de o rótulo informar a ação do clique. (`app/folha/porta_export.py:1457-1462`, `:833-835`, `x_6_aval.txt:5`)

A corrida é deduzida do código. Reprodução concorrente e ocorrência em produção [nao verificado]. O teste da p7 exercita a conclusão durante a classificação, deixando essa janela interna descoberta. (`app/folha/tests/test_fechamento_para_folha.py:600-620`)

A cura pertence à autoridade existente. O aval proíbe alterar esse arquivo nesta fatia, portanto requer encaminhamento ao responsável pela porta. (`x_6_aval.txt:6`, `CLAUDE.md:29-30`)

## Censo das dez voltas

| Saída | Resultado | Evidência |
|---|---|---|
| Sem permissão | Dashboard | `app/folha/views.py:129` |
| Método inválido | Exportar | `app/folha/views.py:131` |
| Entrada inválida | Guarda original | `app/folha/views.py:143` |
| Conferência ou divergência | Tripla preservada | `app/folha/views.py:166` |
| Integração inválida | Tripla preservada | `app/folha/views.py:173` |
| Sem fechamento | Tripla preservada | `app/folha/views.py:196` |
| Retenção integral por HE | HTML com volta parametrizada | `app/folha/views.py:274` |
| Sem eventos | Tripla preservada | `app/folha/views.py:275` |
| Layout inválido | Tripla preservada | `app/folha/views.py:279` |
| Sucesso | Attachment | `app/folha/views.py:303-318` |

A seleção efetiva permanece limitada às empresas visíveis. (`app/folha/views.py:94-105`, `app/colaboradores/queries.py:78-87`)

## Demais verificações

| Verificação | Resultado |
|---|---|
| LEI-AKITA 2 | Verde. Rótulos derivados da autoridade e elegibilidade derivada do universo publicado. `app/folha/views.py:324-343`, `:384`, `:416` |
| Swap integral nas duas telas | Verde. `app/folha/views.py:421-484`, `app/templates/folha/_estado_da_porta.html:48` |
| Outra empresa e competência | Verde. Descarte anterior ao swap. `app/templates/folha/_estado_da_porta.html:23-25` |
| Sem aninhamento da prévia | Verde. `outerHTML` sobre `.previa-porta`. `app/templates/folha/_estado_da_porta.html:48` |
| GET sem `ver_folha` | 404 para usuário autenticado. `app/folha/views.py:348-358` |
| POST sem `editar_folha` | Recusado. `app/folha/views.py:128-129` |
| Ano zero | Recusado antes da classificação. `app/folha/views.py:367-369` |
| Clique humano | Verde. Teste exige zero POST antes do clique e somente GET durante polling. `app/folha/tests/test_fechamento_para_folha.py:993-1002` |
| Envelope p3/p4 | Verde. Defaults preservados, registrador único e HTML 200 para recusa integral por HE. `app/core/respostas.py:125-192`, `app/folha/tests/test_he_retem_so_o_colab.py:312-337` |
| Custo do polling | Caminho examinado de leitura, utilizando classificação existente. Custo real [nao verificado]. `app/folha/fora_da_folha.py:150-178`, `app/folha/export.py:1127` |

## Escopo e placar

- Os diffs fornecidos respeitam os proibidos relativos a `porta_export.py` e rotas. A rota existente consta em `app/folha/urls.py:25` e sua existência na base está registrada em `x_7_conferencia.md`. Comparação independente com o HEAD base [nao verificado], por ausência de metadados Git.
- Controle verde, RED vermelho, M1–M13 mortos, incluindo M12 e M13. (`x_4_placar.txt:1-15`) [nao verificado]
- Volta integral reporta 21.194 testes, rc=0, para o SHA solicitado. (`x_5_volta.txt:19-39`) [nao verificado]

Execução independente dos testes e conferência em produção [nao verificado]. Nenhum arquivo criado, editado ou apagado. [nao verificado]

## 21/12 16:27 · sessao e379e54ef3bf · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: regressão de HE provada por leitura estática, teto de voltas esgotado | proximo: B — reduzir escopo à bateria e à lista do DP, sem pouso da tr4 | onde: app/ponto/motor_calculo_v2.py:3814; app/docs/CORTES.md:927

**DECIDIDO PELA LEI ENTRADA-COM-APETITE-V2: B | contestavel.**

O apetite registrado é de três voltas. A tr4 já ultrapassa esse teto. O corte vigente permite redução ou encerramento pela saída existente. O aval x_5 autoriza a recomposição sobre a main, mantendo o mesmo `!` da fatia. (app/docs/BACKLOG.md:2937; app/docs/CORTES.md:927; x_5_aval_1245.txt:1-8)

### 1. Main × tr4 — regressão financeira

Para duas pausas fixas de 85 minutos, previsto 07–19, batidas E07/S20, sob as guardas do contraexemplo:

| Minutos | Main reconstruída | Tr4 | Regra |
|---|---:|---:|---:|
| Trabalhado | 780 | 610 | 610 |
| Intra indenizada | 170 | 0 | 0 |
| Limite HE | 720 | 635 | 550 |
| **HE** | **60** | **0** | **60** |

Prova da conta:

- **Main:** o limite era `720 − 85 + min(170,85) = 720`. O leitor do intervalo declarado devolvia somente a primeira pausa. (app/ponto/motor_calculo_v2.py:2071,3810-3817; app/escala/utils.py:2362-2394; app/ponto/juiz_batida.py:164-178)
- **Tr4:** o trabalhado perde 170 minutos, a intra fica zerada e o limite conserva 635. (app/ponto/motor_calculo_v2.py:2144-2162,3646-3664,3810-3823)
- **Regra:** o previsto líquido de 550 já possui testemunha na casa. (app/escala/tests/test_previsto_desconta_as_duas_pausas.py:44-63; app/docs/LEIS.md:79-82)

O leitor defeituoso é anterior à obra, mas a perda dos 60 minutos de HE foi introduzida pela obra. É bloqueio pelo PRINCIPIO. (CLAUDE.md:158-167)

Execução independente da main e ancestralidade Git [nao verificado].

### 2. Censo do motor e cura tecnicamente disponível

| Sítio | Resultado do censo |
|---|---|
| motor_calculo_v2.py:3814-3815 | Única subtração direta da primeira pausa no limite. |
| motor_calculo_v2.py:2071 | Devolução do suprimido consulta leitor que considera somente a primeira. Com intra zero carimbada, o retorno ocorre em :2053-2055. |
| motor_calculo_v2.py:3260-3265 | 12x36 já utiliza o previsto da autoridade. |
| motor_calculo_v2.py:3694-3695,3728-3744 | Comercial por período usa referência própria, posteriormente recalculada pelo mensal. |
| motor_calculo_v2.py:3529-3542 | Partido utiliza o previsto da autoridade e está fora da pré-assinalação desta fatia. |

A cura de A seria fazer o mensal comercial, quando houver carimbo, partir de `_jornada_do_dia(dia)` e consumir `_limite_com_suprimido`. Nas fixas, o previsto já é líquido das duas pausas. Na duração, a dedução carimbada completa o limite bruto uma única vez. O desconto alcançado pertence ao trabalhado. (app/ponto/motor_calculo_v2.py:1449-1459,2050-2055,2161-2162; app/escala/utils.py:2456-2478)

O RED exigiria 610 trabalhados, 170 descontados, intra zero e HE 60 nas três testemunhas, matando a restauração do limite de uma só pausa. (app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:97-112)

Ausência de outros contraexemplos futuros [nao verificado].

### 3. Redução de escopo e donos

| Destino | Conteúdo |
|---|---|
| **Fica na bateria** | B1–B4, inclusive DNA histórico, fronteiras 240/241 e interseção vazia. Dono: V3-BATERIA-DE-CASOS-PELA-REGRA/O280. (app/docs/BACKLOG.md:1770; app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:213-320) |
| **Sai do pouso** | A implementação financeira candidata, enquanto persistir a regressão. Dono: ESTRUTURA. (app/docs/LEIS.md:124; CLAUDE.md:162-170) |
| **Lista ao DP** | Casos reais afetados, classificados por causa e competência, após medição. (app/docs/CORTES.md:925,927) |

**Padrão:** `Single Source of Truth` / fonte única. A decisão publicada pelo motor alimenta as testemunhas e elimina a derivação paralela. (app/docs/GLOSSARIO.md:11,26; app/docs/PLANO-PADROES.md:55-67; app/docs/LEIS.md:146)

### 4. MENOS-E-MAIS e ENTRADA-DE-OBRA

- **JÁ FAZ?** O cadastro e o previsto suportam duas pausas válidas. A apuração comercial da tr4 falha nessa classe. (app/escala/models.py:730-755; app/escala/utils.py:2456-2478; app/ponto/motor_calculo_v2.py:3814)
- **QUANTO AFETA?** Colaboradores, dias e impacto financeiro das duas pausas pré-assinaladas [nao verificado].
- **CABE NA ORIGEM?** A validação existente já recusa geometria inválida. Proibir duas pausas válidas exigiria mudança do contrato e deixaria o DNA histórico por tratar. Cabe aviso simples ao DP, sem efeito liberatório sobre o bloqueio financeiro. (app/escala/models.py:730-755,1313-1353; CLAUDE.md:175-180)

**Roteiro de contagem:** nas competências 11/12 abertas, selecionar dias do Comercial com escala não marcada, duas pausas no DNA e elegibilidade pela função real `_pausa_pre_assinalada`. Contar colaboradores únicos, dias e diferenças de trabalhado, HE e intra entre main e candidata. Estratificar por competência e excluir exportadas do apply. (app/ponto/motor_calculo_v2.py:2101-2162; app/docs/CORTES.md:757,764; x_5_aval_1245.txt:5)

**Veredito:** conservar a prova e os casos da regra, encerrar a candidata sem pouso dentro do teto vigente. A cura estrutural tem endereço conhecido, mas outra volta dependeria de novo corte de apetite. (app/docs/CORTES.md:927; app/docs/BACKLOG.md:2937)

## 21/12 16:26 · sessao fdd3dee0270c · - · - · origem=Ronald (tmux)

**A — continuar.** O limite comercial da tr4 suprime 60 minutos de HE devida, que o ramo anterior preservava. Demonstração estática pelo diff fornecido e `app/ponto/motor_calculo_v2.py:3645-3665,3804-3823`.

| Minutos | Main reconstruída | Tr4 | Regra |
|---|---:|---:|---:|
| Trabalho | 780 | 610 | 610 |
| Intra indenizada | 170 | 0 | 0 |
| Limite HE | 720 | 635 | 550 |
| HE | **60** | **0** | **60** |

A main calculava mínimo cadastrado de 170, mas devolvia ao limite somente 85, pois `intervalo_declarado_do_dia` ainda lê a primeira pausa. Assim, 635 + min(170,85) = 720. A tr4 desconta ambas do trabalho, zera intra, mas conserva o limite de 635. Execução independente da main [nao verificado]. (`app/ponto/juiz_batida.py:164-178`, `app/ponto/motor_calculo_v2.py:958-960,1489-1517,2071,2094-2099,3810-3817`, `app/escala/utils.py:2362-2394`)

Cura mínima: no limite bruto comercial, quando houver carimbo de pré-assinalação fixa, subtrair o cadastro integral carimbado em `pausa_pre_assinalada_min`. A duração já sai pela porta `_limite_com_suprimido`. Preservar a distinção entre o cadastro integral que determina o previsto e a interseção que determina o trabalhado. (`app/ponto/motor_calculo_v2.py:2048-2052,2161-2162,2192-2193,3810-3817`)

A segunda pausa válida pertence ao produto, inclusive na validação de geometria, no DNA e no previsto histórico de 550. Bloqueá-la no cadastro exigiria novo corte e deixaria o DNA existente por tratar. (`app/escala/models.py:730-755,796,1313-1353`, `app/escala/tests/test_previsto_desconta_as_duas_pausas.py:44-63`, `app/docs/BACKLOG.md:1409,1420`)

O histórico registra um colaborador com duas pausas em outubro. Incidência atual [nao verificado]. Contar templates, vínculos, colaboradores e dias das competências abertas 11/12 com despacho Comercial, escala não marcada e duas pausas no DNA, aplicando as guardas reais da pré-assinalação. Comparar main/tr4/cura nas três testemunhas, contabilizando diferenças de HE, intra, trabalho e banco, com exportadas excluídas. (`app/docs/BACKLOG.md:1409`, `app/ponto/motor_calculo_v2.py:2109-2162,3833-3872,4044-4110`, `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:97-112`)

## 21/12 16:26 · sessao 6ba4361c2887 · - · - · origem=Ronald (tmux)

**A — continuar.** A tr4 introduziu uma regressão financeira ao descontar as duas pausas no trabalhado e conservar apenas uma no limite comercial mensal. (app/ponto/motor_calculo_v2.py:2144-2162,3646-3665,3810-3817)

| Minutos | Main reconstruída pelo x_4 | Tr4 | Regra |
|---|---:|---:|---:|
| Trabalhado | 780 | 610 | 610 |
| Limite HE | 635 + 85 = 720 | 635 | 550 |
| HE | 60 | 0 | 60 |

A main devolvia ao limite até 85 minutos de intra suprimida, pois `intervalo_declarado_do_dia` ainda retorna somente a primeira pausa. Mesmo que o perfil alterasse o suprimido, o limite histórico seria no máximo 720, garantindo HE ≥ 60. A execução independente da main está [nao verificado]. (app/escala/utils.py:2362-2392, app/ponto/motor_calculo_v2.py:2071,3810-3817)

**Cura proposta:** quando o período tiver `pausa_pre_assinalada_min is not None`, o mensal comercial deve obter seu previsto pela autoridade já utilizada no 12x36, `_jornada_do_dia(dia)`, e aplicar `_limite_com_suprimido`. Para fixas o previsto já desconta todas as pausas. Para duração o carimbo complementa uma única vez o previsto bruto. Deve preservar a recusa de HE quando o juiz responde zero. (app/escala/utils.py:2456-2478, app/ponto/motor_calculo_v2.py:1385-1459,2050-2055,3260-3265)

**Censo dos limites do motor**

- Comercial mensal, 3814-3815, única subtração direta da primeira pausa. (app/ponto/motor_calculo_v2.py:3795-3817)
- Devolução do suprimido, 2071, usa o leitor da primeira pausa, mas o carimbo com intra zero encerra o método antes dessa leitura. Saldo externo à fatia. (app/ponto/motor_calculo_v2.py:1489-1517,2053-2055, app/escala/utils.py:2362-2392)
- 12x36 já utiliza previsto da autoridade. (app/ponto/motor_calculo_v2.py:3260-3265)
- Comercial avulso usa referência de 480 minutos. O mensal regrava sua HE. (app/ponto/motor_calculo_v2.py:3694-3695,3728-3744)
- Partido utiliza previsto da autoridade e sua própria régua. (app/ponto/motor_calculo_v2.py:3529-3542)
- Pontualidade e O73 utilizam marcos para identificar bordas. (app/ponto/motor_calculo_v2.py:2416-2538,3104-3107)
- Banco e DSR mensal consomem a HE apurada. (app/ponto/motor_calculo_v2.py:3851-3864,3897-3915)

Selar o caso de duas pausas nas três testemunhas, incluindo o mutante que recoloca o limite de uma pausa, torna verificável a correção dessa divergência. (app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:97-112) A ausência de outros contraexemplos futuros permanece [nao verificado].

## 21/12 16:25 · sessao bb6fa4b168a4 · - · - · origem=Ronald (tmux)

**B — reduzir escopo, com o teto de três voltas como limite.** O BACKLOG registra expressamente esse apetite, e o corte vigente determina redução ou encerramento após seu esgotamento. O aval x_5 autoriza remontar a fatia sobre a main, sem ampliar o `!`. (app/docs/BACKLOG.md:2937; app/docs/CORTES.md:927; x_5_aval_1245.txt:1-8)

- Preservar B1–B4, com carimbo único e testemunhas que leem a decisão. Padrão `Single Source of Truth / Single Writer Principle`, eliminando derivação paralela. (CLAUDE.md:11-16; app/docs/GLOSSARIO.md:11-12,26; app/docs/LEIS.md:146; app/docs/PLANO-PADROES.md:55-67)
- Duas pausas válidas são cadastro suportado, com geometria já validada na origem. Proibir indistintamente esse cadastro exigiria autorização adicional. (app/escala/models.py:261-288,730-756,791-798; app/escala/tests/test_previsto_desconta_as_duas_pausas.py:42-66; CLAUDE.md:189-192)
- Se a classe dupla sair, o destino do caso estrutural é a bateria v3/O280, já dona do contrato da pré-assinalação no juiz. Os casos reais vão à lista DP, distinguindo cadastro e batida. (app/docs/BACKLOG.md:1770,2937; app/docs/LEIS.md:124,127)
- Incidência atual da classe dupla pré-assinalada [nao verificado]. Medir por causa, com a função real, nas competências 11/12, sem filtro por colaborador, conferindo falsos positivos e negativos, colabs/dias/minutos por competência e exportação. O precedente de 1 colaborador em outra classe de duas pausas consta do BACKLOG, sem provar a incidência atual. (app/docs/CORTES.md:757,764,768; app/docs/BACKLOG.md:1405)
- A redução só admite pouso se provar que o ramo excluído preserva sua apuração anterior. Se a pré-assinalação dupla está produzindo dinheiro incoerente, aviso isolado não libera o pouso. Sem redução segura dentro do teto e do aval, encerra-se sem pouso pela saída existente. (CLAUDE.md:162-170,175-180; app/docs/CORTES.md:927)

## 21/12 16:23 · sessao 10b169aa544d · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: selar o excedente comercial com duas pausas fixas | onde: app/ponto/motor_calculo_v2.py:3814

## 1. B1 — Verde [nao verificado]

Os três leitores consomem a dedução decidida pelo motor, conforme a LEI-AKITA 2 (`CLAUDE.md:15-17`).

| Leitor | Prova |
|---|---|
| `regras.do_dia` | Subtrai a dedução recebida (`app/ponto/calculador/regras.py:878-879`). |
| `periodo.excesso_do_dia/reler` | Soma os carimbos e aplica a dedução (`app/ponto/calculador/periodo.py:861-862,415`). |
| `alimentacao.rubricas_por_dia` | Transporta o carimbo até `do_dia` (`app/ponto/calculador/alimentacao.py:150-153,609-621`). |

Pela L-031/L-032, E07/S20 com pausa por duração de 60 minutos resulta em 780 − 60 = 720 trabalhados, limite 720 − 60 = 660, **HE 60 e intra zero** (`app/docs/LEIS.md:79-82`, `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:213-220`).

## 2. B2 — Verde [nao verificado]

A pausa fixa vem do DNA congelado. O carimbo preserva o cadastro histórico e ambas as releituras aceitam intra zero como decisão explícita (`app/escala/models.py:1313-1353`, `app/ponto/motor_calculo_v2.py:2143-2162`, `app/ponto/calculador/regras.py:865-874`, `app/ponto/calculador/periodo.py:357-360,762-773`).

O RED mantém 60 minutos históricos diante do cadastro atual de 90, exigindo 660 trabalhados, HE zero e intra zero (`app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:230-238`).

## 3. B3 — Verde, fila anterior curada [nao verificado]

A guarda `<= 240` implementa o corte INTERVALO-TURNO-CURTO-1712-1710 (`app/docs/CORTES.md:759`, `app/ponto/motor_calculo_v2.py:2168-2173`).

| Par efetivo | Desconto | Trabalhado |
|---:|---:|---:|
| 150 | 0 | 150 |
| 240 | 0 | 240 |
| 241 | 60 | 181 |

Os dois motores têm testes para as três medidas. M10 e M11 foram mortos no placar fornecido (`app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:240-281`, `x_4_placar.txt:12-13`).

## 4. B4 — Cura residual correta, um bloqueio adicional

A tr4 escreve o carimbo antes de recortar a pausa. Ambos os motores reconhecem sua presença mediante `is not None`, inclusive com interseção vazia (`app/ponto/motor_calculo_v2.py:2161-2162,3171-3188,3638-3655`).

Pelo aval DOIS-DAS-OITO-1812-0900, as contas exigidas são:

| Par efetivo | Desconto | Trabalhado | Limite | HE | Intra |
|---|---:|---:|---:|---:|---:|
| E10/S17:30 | 0 | 450 | 420 | 30 | 0 |
| E10/S18:20 | 20 | 480 | 420 | 60 | 0 |
| E11:15/S11:45, pausa 11–12 | 30 | 0 | — | 0 | 0 |

Contas conformes ao recorte por `max(início, entrada)` e `min(fim, saída)`, também quando a pausa ocupa todo o par efetivo admitido (`app/docs/PROMPTS.md:3990`, `app/ponto/motor_calculo_v2.py:2249-2253`, `app/ponto/calculador/periodo.py:287-304`, `app/ponto/calculador/nucleo.py:141-149`).

Os REDs da interseção vazia cobrem Comercial e 12x36. No 12x36, o fixture usa 540 trabalhados e previsto 660. A execução do caso exato de 450/420 nesse segundo motor está [nao verificado]. (`app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:297-320`)

### Bloqueio adicional — Duas pausas fixas no Comercial

O novo desconto financeiro aceita ambas as pausas do DNA, mas o recálculo mensal comercial conserva um limite que desconta somente a primeira (`app/ponto/motor_calculo_v2.py:2143-2162,3804-3817`).

Contraexemplo estático, com escala comercial não marcada e demais guardas satisfeitas:

- Previsto 07–19, duas pausas de 85 minutos, batidas E07/S20 sem pausa batida.
- Pela regra, trabalhado = 780 − 170 = 610, limite = 720 − 170 = 550, **HE devida = 60**.
- O Comercial calcula limite 720 − 85 = 635 e **HE zero**, enquanto as releituras recebem o previsto de 550.

O cadastro de duas pausas e seu previsto de 550 já possuem testemunha na casa (`app/escala/tests/test_previsto_desconta_as_duas_pausas.py:44-63`, `app/escala/utils.py:2456-2478`). A divergência decorre diretamente do limite mensal comercial (`app/ponto/motor_calculo_v2.py:3810-3823`, `app/ponto/calculador/periodo.py:520,415`, `app/ponto/calculador/alimentacao.py:617-621`).

Execução desse contraexemplo e incidência em produção [nao verificado].

## 5. N12, isolamento e testes [nao verificado]

- **N12 = 570 minutos.** Entrada efetiva 19h, saída 18h30, trabalhado zero, 90 fora da janela. Teto de antecipada = 660 − 90 = 570 (`app/ponto/tests/test_o280_bateria_da_lei.py:1453,5058-5067`, `app/ponto/motor_calculo_v2.py:1894-1908,1340-1354`).
- **Interseção literal com x_8 = 0**, pelo cotejo das adições fornecidas. A janela conserva cinco retornos (`app/ponto/motor_calculo_v2.py:1960-1995`).
- As asserções existentes foram preservadas ou adequadas à regra expressamente autorizada, inclusive E3, G03 e o controle universal `False` sem vínculo (`app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:165-184`, `app/ponto/tests/test_o10b_editar_dia_troca.py:171-205`, `app/ponto/tests/test_intervalo_universal.py:60-78`).
- A tr3 acrescenta a chave contratual ao fixture do feriado, preservando suas asserções (`app/ponto/tests/test_feriado_um_juiz.py:917-939`).

O placar fornecido registra 250 testes verdes, RED com duas falhas e onze mutantes mortos. A inteira registra 21.210 testes, rc=0, no hash 4dbab7e35 (`x_4_placar.txt:1-13`, `x_5_volta.txt:19-39`).

Ruff, ancestralidade Git e execução independente [nao verificado].

## 6. PROIBIDOS — Conformes

O carimbo tem default `None` e dois pontos de atribuição no mesmo método. As guardas rejeitam os casos inelegíveis antes da escrita (`app/ponto/motor_calculo_v2.py:276,2109-2193`).

Os diffs fornecidos restringem a alteração ao motor, calculador e testes. O leitor financeiro da marca permanece único, dentro da autorização concedida (`app/ponto/motor_calculo_v2.py:2123,3171,3638`, `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:165-184`).

## 7. Dinheiro

- **Aberta.** Mudam trabalhadas, intra, HE e potencialmente adicional noturno e pontualidade. O bloqueio adicional pode suprimir HE no fechamento mensal comercial (`app/ponto/services/fechamento.py:1215-1221,1269-1271,1499-1532`, `app/folha/export.py:453-465`).
- **Exportada.** A guarda da competência 09 permanece ativa. Fora do escopo guardado, a porta admite recálculo com trilha. O apply desta obra exige excluir exportadas, conforme o aval (`app/ponto/services/fechamento.py:39-45,746-775,1106-1115`).

DIFF das competências 11/12, colaboradores afetados, valores monetários e exclusão efetiva das exportadas em produção [nao verificado].

## 21/12 15:54 · sessao 5ae6a0962fb8 · PORTA-MEDE-A-QUE-VAI-SAIR · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, controle e mutantes | onde: app/folha/views.py:379

**B1 — cura entregue.** O GET lê o estado da porta antes da classificação, conservando o polling durante a conferência. (`app/folha/views.py:379-380`)

**Fila 1 — cura entregue.** Os listeners existentes preservam a abertura dos detalhes pela chave do motivo, inclusive quando os grupos mudam de ordem. (`app/templates/folha/_estado_da_porta.html:18-35`)

**RED-CERTO**

- B1: conclusão intercalada nos dois sentidos da elegibilidade. Mutante: mover a leitura do estado para depois da classificação. (`app/folha/tests/test_fechamento_para_folha.py:560-681`)
- Fila 1: abertura, reordenação e fechamento dos detalhes nas duas telas. Mutante: remover a restauração de `open`. (`app/folha/tests/test_fechamento_para_folha.py:682-718`)

Sintaxe Python verificada. Ruff indisponível. RED, controle, mutantes e execução no navegador [nao verificado].

LEI-AKITA: origem=app/folha/views.py:379, testemunha=app/folha/porta_export.py:1367, RED=app/folha/tests/test_fechamento_para_folha.py:615, quem-mais-le=app/templates/folha/exportar.html:62 e app/templates/folha/index.html:135, juizes novos=0, padrao=reconciliacao level-triggered (app/docs/GLOSSARIO.md:13).

_6233 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
