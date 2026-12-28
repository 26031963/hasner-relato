# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 20:47** · publicado em **28/12/2026 20:50** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 20:47 · sessao 7163344d9e20 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | casos 10 de 10 | produto 24 de 35, teste 100 de 100, contra 46dcf80d3 | proximo: Code conferir RED-CERTO, mutante e suite | onde: app/ponto/motor_calculo_v2.py:3011

## Decisões cumpridas

| Decisão | Alteração | Onde |
|---|---|---|
| Q1 | A conta do dia aberto recebe `dia_jornada=_d_a`. | `app/ponto/motor_calculo_v2.py:3011` |
| Q2 | Seis chamadas E3 recebem `date`. Permanecem as cobranças 15/60/0 e 60/160/15. | `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:85,88,90,131,136,142` |
| Q2 | A conta avulsa recebe `dia_jornada=DIA`. Permanece `(391,360,60,60)`. | `app/ponto/tests/test_entrada_antes_do_marco.py:171-177` |
| Q3 | Primeiro par 22:00–00:00, dublê retorna 120. Permanecem HE=120 e reflexo=2. | `app/ponto/tests/test_ramo2_heranca_vao.py:494-501` |
| Q4 | Atualizado exclusivamente o SHA-256 do partido. Ambos os hashes conferidos por leitura estática. | `app/ponto/tests/test_ramo2b_c2u_escopo.py:75-76` |
| Q5 | Caudas 02:00–09:00 e DNA seguinte 02:00–08:00. Permanecem 60 minutos de HE por par nos dois testes A6. | `app/ponto/tests/test_esmeril_espelho.py:184-204` |
| Q6 | Observador suspenso durante o cálculo avulso exclusivamente no Comercial. Preservadas as asserções financeiras e de quantidade de capturas. | `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:111-126,151-159` |
| Q7 | O diff contra a BASE contém uma única alteração de produto, em Q1. | `app/ponto/motor_calculo_v2.py:3011` |

## Caso novo e mutante

Par inicial 22:00–00:00, pausa posicional até 01:00 e cauda fechada até 09:00. O juiz entrega D, mas a volta gravada como S não entra no mapa de entradas. O teste exige previsto 480, pausa 60, limite 540 e crédito de 480 minutos no período aberto. `app/ponto/tests/test_previsto_pelo_dia_da_jornada.py:67-76`

**Mutante:** retirar `dia_jornada=_d_a` da chamada em `app/ponto/motor_calculo_v2.py:3011`.

Na leitura estática, o mutante perde o dia, recorre aos 720 minutos do template e lê pausa zero. O resultado previsto é `(720,0,720)` diante dos `(480,60,540)` exigidos. `app/ponto/motor_calculo_v2.py:927,997-1008,1063,1520-1535,3223,3326-3333`

Execução do RED na BASE e morte do mutante [nao verificado].

## Conservação dos nove casos

Referências ao arquivo `app/ponto/tests/test_previsto_pelo_dia_da_jornada.py`.

| Casos | Cobrança preservada | Linha |
|---|---|---:|
| 01 e 07 | Mínimo 60, contador zero, mapa do juiz e dia explícito | 24-29 |
| 02 | Previsto 480, pausa 60, limite 540, HE zero | 30-35 |
| 03 | Previsto zero, pausa zero, HE zero e contador zero | 36-38 |
| 04 e 09 | Vizinho zero e dois pares com seus respectivos previstos no mesmo motor | 39-44 |
| 05 | Mínimo 60 e indenização zero | 45-55 |
| 06 | Ausência de juiz, pausa zero, contador, cadastro e nenhuma consulta | 56-61 |
| 08 | Igualdade integral de `PeriodoCalculo` e contador zero | 62-66 |

O arquivo passou de 98 para 76 linhas pela retirada de espaços e docstring, reunião dos casos em matrizes e agrupamento de asserções. Os dez casos estão representados. `app/ponto/tests/test_previsto_pelo_dia_da_jornada.py:1-76`

## Teto e entrega

- Produto: **24/35**. `app/ponto/motor_calculo_v2.py:3011`
- Testes: **100/100**, sendo 76 do arquivo novo, 22 das adaptações antigas e duas já gastas em `app/core/tests/test_medida_turno_do_par.py:140-141`.
- Todos os ajustes solicitados couberam no teto.

Diff entregue na cópia, sem commit. Análise sintática e `git diff --check` concluídos. Suíte, RED-CERTO, mutantes executados e impacto conjunto na frota [nao verificado]. [nao verificado]

## 28/12 20:44 · sessao 0af09cde5a80 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | produto 0 linhas, teste 16 de 30 | proximo: Code conferir o RED na pista | onde: app/ponto/tests/test_entrada_antes_do_marco.py:179

HE 100% noturna, em minutos, sem pausa anterior → com pausa anterior:

- Motor12x36 — BASE 360 → 360; m15 360 → 350.
- MotorComercial — BASE 240 → 240; m15 240 → 230.

**RED:** a igualdade de `minutos_extra_100_noturna` cai nos dois motores (`app/ponto/tests/test_entrada_antes_do_marco.py:193`).

**Mutante:** substituir `if _inicio_base is not None:` por `if False:` em `app/ponto/motor_calculo_v2.py:1151`.

Prova pontual executada em memória com suporte mínimo de Django via `unittest`. Execução pelo runner Django oficial e certificação pelo Code [nao verificado].

## 28/12 20:43 · sessao f855314cabfd · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: A ata velha [antiguidade não verificada] | B sempre sai | linhas de motor 2 | recomendação: incluir na fatia 3, mediante `!`, com teto de 4 linhas de motor | onde: app/ponto/motor_calculo_v2.py:3206,3671

**Limite da leitura:** a cópia não contém `.git` nem `logs/`. As referências abaixo correspondem aos arquivos disponíveis. O commit `c95cc727` e o contrato específico da fatia 3 estão [nao verificado].

## A. O corte pela ata

### A1. De onde vem a saída errada

Confirmado. `_periodos_pelo_marco` substitui o período do motor pelo devolvido de `periodos_do_dia`. Esta função lê as lâmpadas da ata e toma a lâmpada `hf` como saída. A hora de 06:05 vem, portanto, da autoridade gravada na célula. `app/ponto/motor_calculo_v2.py:668-750`, `app/ponto/juiz_batida.py:240-244,321-352`.

O escritor **já pergunta ao juiz do turno**:

- Pré-pareia a jornada e seleciona o turno fechado. `app/escala/utils.py:1604-1628,1761-1769`.
- Passa esse turno ao casamento dos marcos quando há ida e volta cadastradas. `app/escala/utils.py:1874-1876`.
- Atribui a última batida ao marco final pela posição, respeitadas as guardas. `app/escala/utils.py:450-487,524-605`.
- Grava as lâmpadas resultantes na ata. `app/escala/utils.py:770-787`.

Assim, uma relavra que receba o turno correto pode colocar 09:21 na saída. Há condições que ainda fazem o escritor recorrer ao casamento por custo, e o julgamento posterior só recupera pontas faltantes. Que a ata específica seja antiga e que a relavra resolva o caso estão [nao verificado]. `app/escala/utils.py:628-704,2178-2181`.

### A2. Porta de relavra existente

| Pergunta | Resposta | Fonte |
|---|---|---|
| Qual porta? | `julgar_celula(colab, data, apply_=True, forcar=True)` | `app/ponto/services/cartorio.py:2423-2447` |
| Quem a chama? | Batidas, ausências, justificativas, chamados e reescrita da grade | `app/ponto/signals.py:90-203`, `app/chamados/signals.py:205-243`, `app/ponto/portas/celula.py:555-573` |
| Existe lote? | `processar_cartorio --apply --forcar` | `app/ponto/management/commands/processar_cartorio.py:27-29,61-71` |
| Só mudar código relavra? | Não. A rotina diária roda sem força. A versão explícita participa da impressão dos insumos. | `app/config/crons.py:694`, `app/ponto/services/cartorio.py:504-534,1657-1684` |
| A sombra pode medir e desfazer? | Sim. Existe precedente de relavra, recálculo e classificação dentro de transação revertida. | `app/ponto/management/commands/celula_veredito_velho.py:155-190` |

A relavra forçada ainda respeita a proteção da ata entregue em casos de ponta sem par. `app/ponto/services/cartorio.py:1675-1681`.

### A3. Por que a guarda não pega

`_dentro > _acesas` conta as marcas dentro do próprio período recortado pela ata. Se ele acaba às 06:05, as marcas de 07:05 e 09:21 ficam fora da contagem. `app/ponto/motor_calculo_v2.py:717-732`.

A menor intervenção inicialmente indicada é **zero linhas de motor para A**, usando a porta existente. Se uma ata recém-lavrada continuar cortando o turno correto, a alternativa é proteger o período fechado fornecido pelo juiz antes da substituição, com cerca de três linhas novas e o deslocamento de uma linha. Essa alternativa depende da alimentação efetiva pelo juiz na fatia 3 [nao verificado]. `app/ponto/motor_calculo_v2.py:733-750`, `app/ponto/adaptador_motor.py:71-82`.

### A4. Os 93 dias

O mesmo total de minutos em p1 e p2a não demonstra que todos os 93 tinham a mesma geometria. O anexo x_3 registra dez dias cortados em p1. A causa individual dos demais está [nao verificado]. `x_3_dias_cortados.txt:2-13`.

**col263 em 01/09/2026** tem, pelos horários apresentados:

- 08:51–15:11 = 380 minutos.
- 16:11–19:01 = 170 minutos.
- Total devido = **550 minutos trabalhados**.

A diferença entre o turno reconhecido e o período utilizado pelo motor é estrutural pela L-099. Eventual erro adicional de cadastro e a origem dos 60 minutos pagos estão [nao verificado]. `x_3_dias_cortados.txt:21`, `app/docs/LEIS.md:82,118,124`.

## B. A pausa que não sai do trabalhado

### B1. A lei

**Toda pausa reconhecida e gozada sai do trabalhado.**

- **L-032:** o intervalo cadastrado sempre sai da jornada. `app/docs/LEIS.md:82`.
- **L-031:** o cadastro decide a indenização do intervalo suprimido, com as condições e tolerâncias previstas. `app/docs/LEIS.md:79-81`.
- **Art. 71, §2º, da CLT:** os intervalos de descanso não são computados na duração do trabalho. O próprio teste F7b registra expressamente que isso vale para qualquer duração da jornada. `app/ponto/tests/test_o280_bateria_da_lei.py:2055-2067`.
- **ENTRADA-IGUAL-SAIDA-V2-1712-1915:** os minutos anteriores ao marco integram o trabalhado e o noturno nos turnos abrangidos pelo corte. `app/docs/CORTES.md:927`.

Não encontrei corte que autorize pagar como trabalho a pausa gozada em jornada de até seis horas. O F7c registra precisamente esse defeito no 12x36. `app/ponto/tests/test_o280_bateria_da_lei.py:2086-2110`.

### B2. Menor mudança

| Motor | Mudança proposta | Linhas |
|---|---|---:|
| 12x36 | `if pre_assinalada or intervalos or _liq > 360:` | 1 |
| Comercial | `if pre_assinalada or intervalos or _liq > 240:` | 1 |

Fontes: `app/ponto/motor_calculo_v2.py:3206,3671`.

As guardas internas de indenização permanecem nas linhas 3213 e 3679. Na cópia disponível, ampliar a guarda externa para descontar o intervalo real não cria uma nova indenização nos dias curtos. `app/ponto/motor_calculo_v2.py:2021-2044,3206-3221,3671-3679`.

No partido, o vão entre pares já fica fora do trabalhado. Caso o juiz entregue uma pausa interna ao mesmo par, cabem duas linhas adicionais para registrar `intra_descontada` e deduzi-la de `minutos_trabalhados`. `app/ponto/motor_calculo_v2.py:3341-3346,3388-3417`.

**Total obrigatório: 2 linhas. Teto com partido: 4.** A função `_recuperar_entrada` citada no pedido não existe na cópia disponível. O recorte da pausa na janela recuperada do commit solicitado está [nao verificado]. [nao verificado]

### B3. Resposta de cada dia do x_2

Valores em minutos, pela subtração da pausa reconhecida da presença informada. Fontes legais: `app/docs/LEIS.md:79-82`, `app/ponto/tests/test_o280_bateria_da_lei.py:2055-2067`.

| Colaborador | Dia | Presença | Pausa | Trabalhado devido | Fonte x_2 |
|---|---|---:|---:|---:|---:|
| col382 | 25/08 | 334 | 65 | **269** | 4 |
| col820 | 01/09 | 480 | 60 | **420** | 5 |
| col859 | 18/09 | 300 | 59 | **241** | 6 |
| col415 | 13/10 | 228 | 154 | **74** | 7 |
| col961 | 16/10 | 216 | 155 | **61** | 8 |
| col868 | 16/11 | 693 | 57 | **636** | 9 |
| col879 | 13/11 | 330 | 66 | **264** | 10 |
| col923 | 18/11 | 349 | 58 | **291** | 11 |
| col949 | 24/10 | 720 | 59 | **661** | 12 |
| col067 | 12/12 | 309 | 62 | **247** | 13 |
| col382 | 18/12 | 578 | 40 | **538** | 14 |
| col382 | 19/12 | 576 | 85 | **491** | 15 |
| col382 | 20/12 | 574 | 52 | **522** | 16 |
| col701 | 23/11 | 233 | 163 | **70** | 17 |
| col923 | 17/12 | 567 | 59 | **508** | 18 |
| col923 | 18/12 | 577 | 82 | **495** | 19 |
| col923 | 19/12 | 582 | 58 | **524** | 20 |
| col382 | 26/12 | 571 | 58 | **513** | 21 |
| col923 | 24/12 | 573 | 60 | **513** | 22 |
| col923 | 25/12 | 571 | 59 | **512** | 23 |
| col923 | 26/12 | 576 | 148 | **428** | 24 |

Fonte das linhas: `x_2_dias_sem_o_desconto.txt`, conforme o texto raspado.

**col868 e col949 merecem RED próprio.** Com mínimo devido de 60 minutos, as supressões seriam de três e um minuto, respectivamente, dentro da tolerância da L-031. A pausa paga seria zero. O cadastro efetivo e a causa dos 60 minutos pagos estão [nao verificado]. `app/docs/LEIS.md:80`, `x_2_dias_sem_o_desconto.txt:9,12`.

## C. Onde entra

**Recomendação única: fatia 3, com `!` próprio, relavra experimental de A antes da medida e teto de quatro linhas para B.**

A substituição do período julgado pela ata e a guarda que impede o desconto da pausa são heranças estruturais do motor. O corte anterior já destina o motor, o fechamento e a retirada da herança à mesma etapa, mediante autorização própria. `app/docs/CORTES.md:3074-3081`.

A compatibilidade exata com o DIA-PARTE-DOIS-2812-1845, item (7), e `logs/DIA-DA-BATIDA-JUIZ-UNICO/p2/contrato_f3/r.md` está [nao verificado].

### REDs indispensáveis

| Caso | Resposta da regra | Fonte |
|---|---|---|
| col922 20/12 | **525 trabalhados, 0 pausa paga** | `app/docs/CORTES.md:3072` |
| col174 14/11 | **662 trabalhados** | `x_3_dias_cortados.txt:64`, `app/docs/LEIS.md:82` |
| col263 01/09 | **550 trabalhados** | `x_3_dias_cortados.txt:21` |
| Jornada curta 12x36 e comercial | 330 − 60 = **270 trabalhados** | `app/ponto/tests/test_o280_bateria_da_lei.py:2055-2110` |
| Ata que completa corretamente um período curto | **419 trabalhados** | `app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:95-118` |
| 21 dias de x_2 | Valores da tabela B3 | `x_2_dias_sem_o_desconto.txt:4-24` |

Dos seis dias que perderam minutos, col988 23/12, col474 24/12 e 17/12, e col922 23/12 precisam do mesmo RED de preservação da jornada fechada. Seus valores absolutos pela lei estão [nao verificado].

### Quem mais lê o que muda

- **Ata e períodos:** juiz do turno, chamados, cadastro versus realidade e retenção da folha. `app/ponto/turnos.py:1645`, `app/chamados/juizes.py:1091-1093`, `app/escala/services/cadastro_realidade.py:286-301`, `app/folha/export.py:1321-1326`.
- **Trabalhado e pausa descontada:** fechamento, DiaPago, esmeril e calculador de conferência. `app/ponto/services/fechamento.py:1283-1292`, `app/ponto/services/dia_pago.py:184`, `app/ponto/services/esmeril_espelho.py:197-208`, `app/ponto/calculador/alimentacao.py:144-157`.

Nenhum arquivo foi alterado. Nenhuma suíte ou medida foi executada. [nao verificado]

## 28/12 20:42 · sessao a6c06255c8c4 · - · - · origem=Ronald (tmux)

**A: a hora sai da ata.** A leitura de `periodos_do_dia` usa a luz gravada em `hf`, preservando HH:MM e reconstruindo somente a data. A antiguidade da ata de col922 e o resultado da relavratura são [nao verificado]. (`app/ponto/juiz_batida.py:89-121,240-244,321-352`)

O escritor consulta o juiz do turno e coloca suas bordas nos primeiros e últimos marcos quando recebe um único turno fechado, com pausa fixa, e o alinhamento é compatível com as guardas. Fora dessas condições pode ocorrer novo casamento por custo. A reconciliação posterior só corrige uma ponta apagada, deixando intacta uma ponta indevidamente acesa. (`app/escala/utils.py:450-487,537-605,628-704,1604-1628,1761-1769,1874-1876,2178-2181`)

O motor troca os períodos e pausas do dia integralmente. A guarda conta apenas batidas dentro do intervalo já encurtado. Portanto, 07:05 e 09:21 ficam fora. (`app/ponto/motor_calculo_v2.py:717-745`)

A relavra existente é `julgar_celula(apply_=True, forcar=True)` ou `julgar_colab` em janela completa. O cron ordinário usa `--apply` sem `--forcar`, e a impressão considera insumos e versão declarada da regra. Uma alteração isolada de código não garante relavra. (`app/ponto/services/cartorio.py:1015-1037,1668-1685,2423-2426,2510-2513`; `app/config/crons.py:694`)

Se a relavra seguida de medida em transação desfeita ainda truncar, a guarda mínima na fatia 3 custa três linhas novas e o deslocamento de `_dmap` de `:741` para antes de `:733`. Recusar substituição que exclua qualquer trecho fechado do mesmo dia já julgado pela autoridade, preservando também seus intervalos. A aplicação é condicionada a os períodos serem efetivamente os do juiz, pois o código atual ainda admite parâmetros `AUT_*` próprios do motor. (`app/ponto/motor_calculo_v2.py:733-745,976-991`; `app/ponto/adaptador_motor.py:71-82`)

O RED contrário precisa manter a correção da ata invertida de 07:01 a 14:59, com pausa de 59 minutos e 419 minutos trabalhados. (`app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:95-118`)

Col263 em 01/09 tem **550 minutos** pelo dado fornecido, na precisão das horas exibidas: 08:51–15:11 = 380, 16:11–19:01 = 170. A classificação do cadastro exige os marcos ausentes do anexo. A perda de trabalho reconhecido pelo juiz é uma divergência estrutural mesmo quando existe cadastro inadequado. (`app/docs/LEIS.md:118,124,158`; segundos e cadastro [nao verificado]).

Todas as referências foram conferidas na cópia local de leitura. A correspondência exata com o commit solicitado ficou [nao verificado] por ausência dos objetos Git. [nao verificado]

## 28/12 20:42 · sessao a55752ba6da6 · - · - · origem=Ronald (tmux)

**B — sempre sai.** A regra está expressa em `app/ponto/tests/test_o280_bateria_da_lei.py:2055-2067` e `:2086-2110`: o Art. 71 §2 exclui a pausa gozada mesmo em jornada curta. L-031 e L-032 constam em `app/docs/LEIS.md:79-82`. A indenização de 4–6 h é objeto próprio da O270, `app/docs/BACKLOG.md:1773`.

**Motor:** duas linhas obrigatórias, acrescentando `or intervalos` às guardas de `app/ponto/motor_calculo_v2.py:3206` e `:3671`. Não nasce indenização porque as guardas internas de `:3213` e `:3679` continuam exigindo base superior a 360 minutos, e a base termina até a saída integral (`:2041-2044`).

Partido: duas linhas adicionais caso comprovada pausa interna julgada, registrando `periodo.intra_descontada` e subtraindo-a de `duracao` em `:3343`. O noturno já recebe os intervalos (`:3346`, `:1109-1113`), e a HE usa a soma dos minutos trabalhados (`:3388-3390`, `:3548-3567`). O vão normal entre blocos já fica excluído (`:3310-3318`).

**x_2:** minutos líquidos calculados na ordem fornecida: 269, 420, 241, 74, 61, 636, 264, 291, 661, 247, 538, 491, 522, 70, 508, 495, 524, 513, 513, 512, 428. Valores arredondados dos anexos. Col868 e col949 têm causa adicional provável: com mínimo de 60 minutos e pausas de 57/59, as supressões de 3/1 seriam cobertas pela tolerância de 10 minutos (`:3213-3230`). Cadastro, recorte e intervalo efetivamente recebido pelo motor desses dias [nao verificado].

O compromisso indicado não pôde ser lido via Git. A cópia local não contém `_recuperar_entrada` ou a variável `desconta_pausa`. A aplicação das duas linhas à versão exata dessa função permanece [nao verificado].

## 28/12 20:41 · sessao 945f1f91f400 · - · - · origem=Ronald (tmux)

A2. Existe porta unitária `julgar_celula(colab,data,apply_=True,forcar=True)`, que chama `julgar_colab` e força o rejulgamento mesmo com impressão igual. Ela rejeita datas futuras ou células inexistentes. `app/ponto/services/cartorio.py:2423-2447,2510-2513`.

- A rotina diária chama o lote `processar_cartorio --apply`, sem `--forcar`. Batidas, ausências, justificativas, mudanças de estado de chamado e reescritas da grade também acionam o cartório. `app/config/crons.py:694`, `app/ponto/signals.py:167-203`, `app/chamados/signals.py:205-243`, `app/ponto/portas/celula.py:555-573`.
- Alterar o código sozinho não invalida a impressão. Existe versionamento explícito por competência em `REGRA_VERSOES`. `app/ponto/services/cartorio.py:162-171,288-307,504-534,1657-1684`.
- Existe precedente implementado de relavrar, medir recálculo e classificação dentro do mesmo `atomic` e desfazer tudo. `app/ponto/management/commands/celula_veredito_velho.py:155-192`. O envelope de sonda verifica o rollback com canário. `bin/sondas_rollback.py:49-72`. Nenhuma execução foi realizada.
- A força respeita a preservação da ata entregue em casos de ponta sem par. `app/ponto/services/cartorio.py:1675-1681`.

C. Recomendo incluir as causas comprovadas do motor na fatia 3, mediante autorização específica. O corte anterior prevê motor e fechamento (14+3 lugares) com a retirada da herança e autorização própria. O caso de origem tem resposta expressa de 525 minutos trabalhados e zero de pausa paga. `app/docs/CORTES.md:3072-3077,3079-3081`.

O corte `DIA-PARTE-DOIS-2812-1845` e o contrato `logs/DIA-DA-BATIDA-JUIZ-UNICO/p2/contrato_f3/r.md` estão indisponíveis nesta cópia. Enquadramento contratual exato [nao verificado].

Outros leitores de `periodos_do_dia` são `app/ponto/turnos.py:1645`, `app/chamados/juizes.py:1091-1093`, `app/escala/services/cadastro_realidade.py:286-301` e `app/folha/export.py:1321-1326`. O resultado monetário segue para fechamento, DiaPago e esmeril. `app/ponto/services/fechamento.py:419,1283,1292,1472,1538`, `app/ponto/services/dia_pago.py:184`, `app/ponto/services/esmeril_espelho.py:197-208`.

Commit solicitado [nao verificado]. A cópia não possui `.git`, portanto as referências são aos arquivos disponíveis no diretório entregue. [nao verificado]

## 28/12 20:41 · sessao 37a648d21e6b · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | produto 2 linhas de 2, teste 0 | proximo: certificar RED, mutante e suíte | onde: app/chamados/services/disputa_emissao.py:811

Nenhum outro import de `ponto` no topo de `chamados`, conforme varredura AST e critério de `app/core/tests/test_contract_direcao_a16.py:73`.

Mutante: devolver `from ponto import janelas` ao topo deve reproduzir o RED da linha 116 do contrato.

Diff na cópia, sem commit. Suíte e caso de origem [nao verificado] nesta volta. [nao verificado]

LEI-AKITA: origem=app/chamados/services/disputa_emissao.py:811, testemunha=contrato de direção, RED=app/core/tests/test_contract_direcao_a16.py:112, quem-mais-le=motivo_fora_da_fabrica:910, juizes novos=0, padrao=Single Source of Truth.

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

_8129 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
