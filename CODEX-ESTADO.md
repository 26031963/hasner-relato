# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 21:43** · publicado em **13/12/2026 21:46** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 21:43 · sessao 2743ea680a22 · COBPARC-FUROS-LEITOR-PARCIAL · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: CONTINUAR com uma volta curta em folha/causas.py | onde: app/folha/causas.py:96

## 1. O que a c2 curou da c1

- **Pendência inventada: curou a falsa pendência.** O leitor agora transporta `pendente=True` da lâmpada, e o classificador lê esse carimbo. O teste preserva a hora da lâmpada antiga de estado desconhecido e confirma zero pendentes pelo juiz e pela evidência. A entrega de G1 ficou incompleta na direção inversa: a pendência verdadeira ainda some da evidência em outros retornos. `app/escala/services/leitor_celula.py:193–205` · `app/folha/causas.py:96–113` · `app/folha/tests/test_causas.py:212–248`
- **Fase invisível sem furo: curou a seleção da causa.** Parcial prevista com `sem_ancora` chega a `escala_fase_nao_declarada` com `1/0` e realizado positivo. A régua reconhecida continua ganhando. O teste passa o sinal pela lavra e pela leitura da ata, com o `sem_ancora` fornecido pelo cenário de teste. `app/folha/causas.py:83–103` · `app/ponto/services/cartorio.py:763–776` · `app/escala/services/leitor_celula.py:549–554` · `app/folha/tests/test_causas.py:250–268`

## 2. Quem produz e grava as duas atas

**Entrada apagada e saída pendente. Há produtor no código de produção.** A grade escreve `tipo_dia='ausencia'`, `cobertura_parcial` e `periodo_parcial` para a ausência aprovada que cobre parte do dia. Uma parcial no meio de um turno de duas pontas pode deixar os dois marcos fora do período de dispensa. O vigia roda com `--apply` e chama `julgar_celula(..., teto_de_hoje=True)` quando há marco vencido e o dia passa pelo filtro de candidatas. Um colaborador em atividade, com histórico de batida e sem batida apurável naquele turno, passa pelo caminho normal. Com E às 08:00 e S às 17:00, às 10:00 a E já venceu e a S ainda está antes do teto. O cartório lavra a E sem luz como `acesa=False` e `_ata_ate_o_teto` troca apenas a S apagada e ainda não vencida por `acesa=None, pendente=True`. O limite é inclusivo em `marco + 30 min`. `app/escala/utils.py:1309–1313,1341–1378` · `app/config/crons.py:402` · `app/ponto/services/vigia_de_hora.py:23–31,70–85,163–183` · `app/ponto/services/cartorio.py:713–748,925–955,970–983,1417–1425,1596–1615,2480–2485`

**Entrada apagada, saída dispensada e órfã. Há produtor no código de produção.** A grade guarda como órfã a batida apurável que ficou sem marco. Um cenário para a prova é um turno de 12:00 a 19:00, sem intervalo, com uma E solta às 09:32 fora do envelope de alinhamento e ausência parcial aprovada das 18:00 às 19:00. A entrada prevista fica apagada. A grade escreve `dispensada=<tipo da ausência>` na saída sem batida porque o marco previsto cai na borda inclusiva do período. O cartório copia a dispensa para uma lâmpada acesa sem luz e lavra a hora da órfã em `orfas`. A primeira lavra do dia passado pode entrar pelo `processar_cartorio --apply`. `app/escala/utils.py:660–704,1371–1381,1958–1999,2097–2100,2245–2251` · `app/ponto/turnos.py:2713–2740` · `app/ponto/services/cartorio.py:623–627,744–748,773–782` · `app/config/crons.py:671` · `app/ponto/management/commands/processar_cartorio.py:61–70`

**A gravação é comum aos dois caminhos.** O cartório entrega a ata a `lavrar_veredito` e `carimbar` persiste o campo pela porta da célula. O fechamento lê `CelulaDia.ata` pela grade da competência. O leitor projeta `missing`, `dispensada`, `pendente` e `orfas`, e `lastro.marcos_pendentes` lê o carimbo diretamente da mesma ata. Isso demonstra os produtores pelo código. A ocorrência dessas duas combinações em produção e a execução ponta a ponta nesta revisão estão [nao verificado]. `app/ponto/services/cartorio.py:2178–2215` · `app/ponto/portas/celula.py:1114–1123,1281–1287,1374–1395` · `app/folha/export.py:329–338` · `app/escala/services/leitor_celula.py:170–205,543–567` · `app/ponto/services/lastro.py:150–162`

## 3. Qual resposta é pior para o DP

Comparação para a mesma janela cujo único dia previsto seria a parcial, sem isenção nem veredito da régua. A coluna **main** deriva do lado removido do diff fornecido. O HEAD implantado e o hash Git da cópia estão [nao verificado]. `x_diff.txt:45` · `app/folha/causas.py:39–64` na base do diff.

| Ata | Main do diff | C2 e enquadramento |
|---|---|---|
| E apagada, S pendente | **0 previstos / 0 furos**, `sem_escala` — “sem marcos ou sem dia previsto na janela”. A main omite o dia. `app/folha/causas.py:39–64` na base do diff. | **1/1**, `adesao_zero` — “nenhuma batida”, com **1 pendente** omitida. **G1 obrigatório incompleto** e bug no caminho da fatia. O rótulo novo **nunca bateu** é pior para o DP porque transforma uma ata provisória em conclusão sobre a adesão. `app/folha/causas.py:96–113` · `app/templates/ponto/_fech_linha.html:31` · `app/docs/LEIS.md:97,102` |
| E apagada, S dispensada, órfã lavrada | **0/0**, `sem_previsao_escala` — “bate em 1 dia(s) e a escala nao preve nada”. A main omite a previsão e reconhece a batida. `app/folha/causas.py:39–64` na base do diff. | **1/1**, `falta_real` — “1 de 1 dia(s) previsto(s) sem batida”. **Regressão criada pela obra** e bug no caminho da fatia. **Falta** é pior para o DP porque contradiz a batida que a própria ata registra e converte um marco em aberto em acusação. `app/folha/causas.py:59–61,97–98,134–149` · `app/templates/ponto/_fech_linha.html:31` · `app/docs/LEIS.md:122` |

## 4. Cura da classe

Os quatro achados têm a mesma causa de desenho: o classificador passa a contar a parcial como prevista, mas cada ramo escolhe sozinho quais fatos da ata considera. Na c1 isso permitiu inventar pendência e esconder fase sem furo. Na c2 o carimbo certo ficou restrito ao ramo de zero realizado e zero furos, enquanto a órfã só barrou `adesao_zero` e ficou fora da conta que sustenta `falta_real`. `x_laudo_c1.md:5–6` · `x_laudo_c2.md:5–6` · `app/folha/causas.py:60–70,96–113,134–149`

A cura cabe em **`classificar_causa`**. Leia uma vez os fatos lavrados da parcial. Use o `resultado` já existente para levar a evidência a toda saída diagnóstica aplicável, inclusive régua e fase. Para as três frases que afirmam dia sem batida, use uma só contagem dos furos que sustentam essa afirmação. Uma parcial com batida casada, órfã no próprio dia ou ponta ainda pendente mantém seu furo nominal e sai dessa contagem. Se nenhum furo sustentar a afirmação e a régua ou a fase não decidirem, publique `indeterminado` com os fatos. A simplificação é concreta: sai a montagem de pendência de dentro de um ramo, sai o sufixo de batida casada montado em separado e as três frases passam a usar o mesmo conjunto de dias. O padrão é **Single Source of Truth**, com a ata como fonte e zero juiz novo. `app/folha/causas.py:49–70,91–149` · `app/ponto/supra_juiz.py:104–111` · `app/docs/GLOSSARIO.md:11` · `app/docs/LEIS.md:60,97,122,146` · `CLAUDE.md:175–179`

## 5. Impacto e competência exportada

- **Minutos, valores e linhas do TXT:** pelo código, zero mudança atribuível ao diff com as mesmas entradas. O fechamento apura minutos, coluna mensal de previstos e retenção separadamente. O TXT seleciona por status de exportação e monta rubricas pelos campos financeiros. O ranking conta `FuroDiario`. A lista e o lote podem mudar de rótulo e evidência, e o hash inclui o JSON inteiro. Após nova lavra, o Retrato também pode mudar o tipo e o recorte de linhas já retidas por `furo_espelho`. `app/ponto/services/fechamento.py:1292–1331` · `app/folha/export.py:823–845,1093–1105,1448–1454` · `app/escala/services/furos_diarios.py:176–179` · `app/ponto/services/fechamento_lista.py:124–126` · `app/templates/ponto/_fech_lote.html:8` · `app/ponto/portas/regen_exportada.py:56–73` · `app/folha/retrato_folha.py:416–427,1171–1174,1254`
- **Exportada:** a sonda fornecida registra zero dias cruzados com competência entregue no recorte. Fora da guarda, um recálculo posterior pode regravar `causa_espelho` e mudar o hash de uma exportada, inclusive com o mensal aprovado. Dentro da guarda, **09/2026** nesta cópia, o recálculo genérico veta a empresa com TXT vigente e reconfirma sob trava. Uma mudança só no JSON fica fora do comparador numérico que publica a Pauta DP. Escrita efetiva em exportada e efeito em produção estão [nao verificado]. `x_brief_c1.md:7` · `app/docs/LEIS.md:160–161` · `app/ponto/services/fechamento.py:39–53,613–624,1079–1111,1363–1415,1867–1879` · `app/ponto/portas/regen_exportada.py:77–90`

**DECIDIDO PELA LEI 7b, PARADA 3(c): CONTINUAR | contestavel.** Os dois achados ainda bloqueiam, e uma volta curta no classificador corrige a origem da divergência usando os carimbos e a saída existentes. `CLAUDE.md:162–178,212–219` · `app/docs/LEIS.md:59–60,97,122`

## Brief c3 — COBPARC-FUROS-LEITOR-PARCIAL

**PAPEL:** construir. **BASE:** cópia da c2 indicada como `5cccd3eddfddbaab014e8c72901c479b877e3670`, identidade Git [nao verificado]. **ARQUIVOS:** `app/folha/causas.py` e `app/folha/tests/test_causas.py`. **Juízes novos:** 0. D1–D8 e G1–G5 seguem como contrato desta volta. `x_brief_c1.md:20–27` · `x_brief_c2.md:20–24` · `app/folha/causas.py:28`

### CENSO FECHADO

leitores:

- `app/folha/causas.py:28` — diagnóstico sobre a grade lavrada.
- `app/escala/services/leitor_celula.py:170,489` — projeção da ata, inclusive carimbos e órfãs.
- `app/ponto/services/lastro.py:150` — referência da contagem de pendências no RED.
- `app/ponto/services/fechamento_lista.py:126` e `app/templates/ponto/_fech_linha.html:29` — JSON, palavra e evidência da lista.
- `app/folha/retrato_folha.py:1173` e `app/ponto/portas/regen_exportada.py:56` — palavra para o Retrato e JSON para o hash.

escritores:

- `app/escala/utils.py:1341–1378` — parcial, período e dispensa na grade.
- `app/ponto/services/cartorio.py:763–809,970–983,2178–2215` — ata, órfãs, pendência e chamada da porta de gravação.
- `app/ponto/portas/celula.py:1374–1395` — persistência da ata.
- `app/folha/causas.py:28,65` — conteúdo de `causa_espelho`.
- `app/ponto/services/fechamento.py:1323–1328,1363–1415` — gravação de `causa_espelho`.
- `app/folha/management/commands/lavrar_retrato_folha.py:77–79` — materialização das linhas do Retrato.

### DECISÕES

1. Preserve o universo de previstos, a contagem por dia com `missing` e a exceção de CADASTRO para `sem_periodo`. Preserve a isenção, `_preve`, a prioridade da régua e a fase lavrada mesmo com zero furos. `app/folha/causas.py:32–63,83–103` · `app/docs/CORTES.md:478`
2. Por `resultado`, publique os fatos da parcial independentemente da causa escolhida. Conte dispensa e pendência pelos respectivos carimbos, inclusive com **zero dispensadas e pendência positiva**. Preserve a evidência de CADASTRO, de zero realizado quando aplicável e de batida lavrada, distinguindo casada de órfã. Uma lâmpada antiga de estado desconhecido continua sem pendência na evidência. `app/folha/causas.py:65–70,105–115,134–149` · `app/escala/services/leitor_celula.py:193–205` · `app/ponto/services/lastro.py:150–162`
3. Faça `adesao_zero`, `dias_trocados` e `falta_real` compartilharem a conta dos furos que sustentam “sem batida”. Exclua dessa conta a parcial com pendência, batida casada ou órfã no próprio dia. Conte o dia uma vez em `dias_furo`, mesmo quando coexistirem os sinais. Em janela mista, outro furo pode sustentar a causa e a evidência deve mostrar quais fatos pertencem à parcial. Preserve a resposta inteira de janela sem parcial. `app/folha/causas.py:53–63,96–149` · `app/ponto/supra_juiz.py:104–111` · `app/docs/LEIS.md:97,102,122` · `x_brief_c1.md:24–26`

### RED

1. **Só pendência, sem dispensa.** Com relógio fixo, grave pela porta do vigia/cartório a parcial com E vencida e apagada e S pendente. Releia a ata persistida e a grade. Exija **1 previsto / 1 furo**, `indeterminado`, evidência de marco apagado e **0 dispensadas / 1 pendente**, com igualdade a `len(lastro.marcos_pendentes(celula))`. No instante inclusivo do teto da S, confirme que o carimbo some e que a segunda ponta apagada continua somando um só dia de furo. O RED deve matar tanto o mutante que exige dispensa para mostrar pendência quanto o que só mostra pendência com zero furos. `x_laudo_c2.md:5,13` · `app/ponto/services/cartorio.py:945–983` · `app/folha/causas.py:105–113`
2. **Órfã no mesmo dia do furo.** Grave pelo cartório a parcial com E apagada, S dispensada e órfã. Releia e afirme os três fatos na ata e na grade, depois **1/1**, `indeterminado`, com evidência da órfã e do marco apagado. Em janela mista, acrescente um dia comum furado sem batida e afirme **2/2**, com apenas esse dia sustentando a frase “sem batida”. Mate o mutante que volta a ignorar a órfã na conta residual. `app/ponto/services/cartorio.py:623–627,773–782,2178–2215` · `app/escala/services/leitor_celula.py:543–554` · `app/folha/causas.py:134–149`
3. **Retornos antes da heurística.** Pela mesma ata com pendência, prove que a régua reconhecida ganha e conserva a evidência. No caso com fase lavrada e zero furos, prove `escala_fase_nao_declarada` com a contagem de pendência. Reexecute as guardas de lâmpada antiga, projeção de chave única, CADASTRO, todos os furos com batida casada, zero realizado e igualdade integral sem parcial. Registre RED por asserção e mutantes que mordem. `app/folha/causas.py:83–115,134–138` · `app/folha/tests/test_causas.py:151–194,212–268` · `app/escala/tests/test_t41_leitor_celula.py:279`

**Limites da volta.** Edite só os dois arquivos declarados. Use a grade, a ata, os juízes e a porta de teste já existentes. A volta fica no diagnóstico mensal, com os dois itens de fila da c1 fora do aceite. Sem alteração em grade, ata, emissão, retenção, ranking, coluna mensal ou TXT. Sem relavrar histórico ou aplicar em competência exportada. Confira o encaixe com a guarda `sem_ata` da outra raia antes do pouso. Suíte com banco, mutantes desta volta e merge com `a73c61dd4` estão [nao verificado]. `x_brief_c1.md:27` · `x_brief_c2.md:24` · `x_laudo_c1.md:10–13` · `app/docs/BACKLOG.md:2527` · `CLAUDE.md:171–178,189–192`

## 13/12 21:41 · sessao fe2f5fb71521 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: medir em ensaio e confirmar a selecao pela ata no 12x36 elegivel | onde: app/ponto/motor_calculo_v2.py:733

### 1. Apuração e GRAVADO

Os três primeiros pares estão ausentes da publicação financeira observada. Em col992, o `DiaPago` confirma a perda na rubrica de trabalhadas do dia. Em col442 e col820, os gravados têm evidência insuficiente para atribuir a diferença histórica àquele par. É um achado com três ocorrências. A dúvida sobre a preservação do par no caminho elegível bloqueia o aceite da fatia. `x_caso_442.txt:2,6–13` · `x_caso_820.txt:1,5,9–18` · `x_caso_992.txt:2,6–12` · `CLAUDE.md:162–167`

| Caso | Comparação com o GRAVADO |
|---|---|
| **col442 · 19/08** | O juiz fecha `77139/77279`, de **130,318 min**, e `PAR` publica `77280/77594`. `DiaPago` veio vazio. O mensal gravado tem **122,34 h** contra **120,17 h** no devido, diferença de **2,17 h**, próxima da duração ausente. Os realizados são **7.195** e **7.196 min**. A origem dos 2,17 h do mensal gravado fica [nao verificado]. `x_caso_442.txt:2,6–13` |
| **col820 · 03/09** | Falta `90818/90946`, de **151,441 min**. Os **dois** fechados que `APURACAO` conta são `90990/91453` e `91597/91718`. Este último foi julgado em **04/09**, aparece financeiramente em **03/09** e mede **69,011 min**. Há também um aberto. O `DiaPago` gravado traz **12 h**, **660 min realizados** e ajuste zero. O mensal tem **67,20 h** contra **96,40 h** no devido, ambos com **4.319 min realizados**. O gravado não discrimina a contribuição de cada par. `x_caso_820.txt:1,5,9–18` |
| **col992 · 16/10** | Falta `128616/129119`, de **485,156 min**. O segundo par publica **656,342617 min** trabalhados e **359,844933 min** noturnos. Divididos por 60, são exatamente as **10,939044 h** e **5,997416 h** do `DiaPago` motor e oráculo, com os dois ajustes zerados. O mensal é **33,02 h** gravado e **33,03 h** devido. `x_caso_992.txt:2,6–12` |

A sonda histórica chama o fechamento da **competência da empresa** em leitura. O lote de **D−1 a D+1** filtra a **exibição** de `JUIZ` e `PAR`. Um `PAR` passa pelo dia financeiro **ou** por qualquer uma das pontas no lote. Como as duas pontas dos três pares ausentes estão no próprio dia, esses pares passariam pelo filtro mesmo se publicados com outro dia financeiro. A chave por instante exato pode deixar o **ID** ou o casamento com o juiz como `[nao verificado]`, mas a linha `PAR` ainda é emitida. Já `GRAVADO` lê apenas o `DiaPago` do dia e os ajustes da competência, além do mensal. Os juízos `modo=2` de col820 servem à comparação de vínculos e não são a apuração publicada. `x_sonda_casos.py.txt:90–116,192–215,261–279,354–449` · `app/ponto/janelas.py:66–75` · `app/ponto/services/fechamento.py:835–844,965–968` · `x_caso_820.txt:5–7`

### 2. Onde o par cai

O ponto de descarte na cópia é **`_periodos_pelo_marco`**, na seleção pela ata. `MotorBase.calcular_mes` monta o mapa de dias com `_turnos_do_juiz` e chama `montar_periodos`. No 12x36, essa montagem chama `turnos_via_autoridade`, adapta os turnos e passa o trio à seleção pela ata. O adaptador inclui cada fechado com entrada, salvo recusa da ata para a entrada. O cálculo financeiro recebe a lista **depois** da seleção. `app/ponto/motor_calculo_v2.py:557–582,970–997,2596–2609,2739–2746,3033–3042,3839–3847` · `app/ponto/adaptador_motor.py:54–82`

Quando a ata responde com entrada e saída válidas, ambas recuperadas no lote, e `_dentro <= _acesas`, a função mantém apenas os períodos para os quais `_dmap.get(localizar(e), localizar(e).date()) != dia`. Em seguida, acrescenta **um** par, o da ata. A guarda `_dentro` conta batidas **dentro do intervalo desse par**. Um fechado inteiramente anterior fica fora dessa guarda, embora o filtro seguinte possa apagá-lo pelo dia. `app/ponto/motor_calculo_v2.py:619–625,641–665,680–693,708–736`

| Caso | Valor do filtro para a entrada do primeiro par | Guarda de cobertura, se a ata devolveu o segundo par |
|---|---|---|
| **col442** | `19/08 != 19/08` → **falso**. A saída `77279` antecede a entrada `77280` em **23,592 s**. | **2 batidas** dentro de `77280/77594` no anexo. Para passar, `_acesas >= 2`. `x_caso_442.txt:1,4,6,9` |
| **col820** | `03/09 != 03/09` → **falso** para o vínculo publicado **949**. A saída `90946` antecede a entrada `90990` em **61,258 min**. | **3 marcas** no envelope `90990/91453`, incluindo `91211`. Para passar, `_acesas >= 3`. `x_caso_820.txt:3,5,8–12,20` | [nao verificado]
| **col992** | `16/10 != 16/10` → **falso**. A saída `129119` antecede a entrada `129133` em **74,518 s**. | **4 batidas** dentro de `129133/129438`, incluindo `129317/129334` da pausa. Para passar, `_acesas >= 4`. `x_caso_992.txt:1,4,6,8` |

O filtro explica o padrão dos três casos. A passagem por esse ramo em cada apuração fica [nao verificado]. Faltam o trio **antes** da seleção e o retorno efetivo de `periodos_do_dia`, incluindo `_acesas`. `envelope=true` na sonda significa que as duas pontas publicadas casaram com um turno julgado, informação que não identifica o ramo da ata. A cópia tem duas chamadas de pareamento, por isso a lista de `_turnos_do_juiz` também não prova sozinha o conteúdo do trio anterior ao filtro. `x_sonda_casos.py.txt:321–350,419–436` · `app/ponto/motor_calculo_v2.py:501–554,578–579,662–665,970–984`

### 3. Para onde vão os minutos e quem vê

- **Financeiro.** Nas linhas fornecidas, os três pares faltantes não reaparecem em outro dia nem como folga trabalhada. O segundo fechado de col820 contado em 03/09 tem **outras pontas**. O O85 soma apenas dias com batida **sem cobertura de fatia**. Os três dias têm vínculo e par publicado. O crédito parcial de turno aberto é outro ramo, e os anexos não mostram crédito das pontas faltantes por ele. O caso col992 fecha a conferência com a linha diária e os ajustes zerados. Crédito histórico fora dos registros fornecidos fica [nao verificado]. `x_caso_442.txt:4,6–13` · `x_caso_820.txt:1,3,5,9–18` · `x_caso_992.txt:2,4,6–12` · `app/ponto/calculador/nucleo.py:367–405` · `app/ponto/services/fechamento.py:1004–1009,1039–1055` · `app/ponto/motor_calculo_v2.py:2799–2857`
- **Realizado e espelho.** O juiz pode contar o par no realizado de ponto, e o espelho tem essa leitura. O `minutos_realizados` do fechamento vem da grade e é limitado ao previsto do próprio dia. Assim, ver as marcas, ver o realizado ou ver **660/660** no `DiaPago` não confirma crédito em `horas_trabalhadas`. A tela efetivamente exibida à pessoa fica [nao verificado]. `app/ponto/turnos.py:690–754` · `app/ponto/services/espelho.py:659,683–684,787,827–837` · `app/ponto/services/fechamento.py:1305–1310` · `app/ponto/services/dia_pago.py:202,399–436`
- **Admin, Gestão e DP.** A lista C9 da cópia lê o sinal de **separação pelo teto**. Os juízos dos três casos trazem essa lista vazia. O C12 lê `dias_cadastro_x_realidade`, e a Gestão lê as pontas mostradas pelo espelho. Nenhum desses leitores compara os pares julgados com os pares publicados. As **12 anomalias** de col820 são um total, sem atribuição ao par. O `nao` de **1 min** de col992 é uma decisão do dia e não comprova tratamento dos **485 min**. O v6 prevê aviso histórico ao DP, mas envio, ciência da pessoa e pendência específica pelo par perdido ficam [nao verificado]. `app/ponto/services/teto_na_lista.py:39–68` · `app/escala/services/cadastro_realidade.py:430–467` · `app/ponto/services/espelho.py:727–755` · `app/ponto/services/he_pendente_lavrado.py:96–115` · `x_caso_442.txt:6,11–12` · `x_caso_820.txt:5,16–17` · `x_caso_992.txt:6,10–11` · `x_contrato_v6.md:114–116`

### 4. V6, volta 2 e limite do aval

**Cura ainda sem prova.** Os transpostos repetem a ausência em **11, 11 e 12**, com `versao_he` sem medida. Na cópia, `Motor12x36.calcular_periodo` ainda desconta o previsto **por par** e `cartorio.versao_para` tem a assinatura sem `assunto='he'`. Os transpostos demonstram a falha observada, sem atestar a execução da candidata da volta 2. `x_caso_442.txt:14,19–23` · `x_caso_820.txt:19,24–34` · `x_caso_992.txt:13,18–22` · `app/ponto/motor_calculo_v2.py:3141–3165` · `app/ponto/services/cartorio.py:162–164,284–301`

**Cabe provar a preservação do par no recorte escrito.** A volta 2 remete ao **§1a**, que exige transportar o mesmo par, dia, pausa e C9, e conservar a identidade recebida quando a ata participa. **P9** e o **item 17** cobram identidade e rubricas pela porta real. O **§4b** já traz esses transpostos, com o resultado combinado em aberto. HE por jornada soma os pares que chegaram ao cálculo. O **item 18** trata da publicação de C9 acima do teto. Nenhum desses dois mecanismos recupera um par já removido na montagem. `x_contrato_v6.md:48–52,78,130,160–177,259–260,285`

O RED da volta 2 cabe na **classe exata `Motor12x36ComEscala`, ciclo `12x36`, desde a competência 11**. Se ele confirmar perda de um par que o veredito elegível mandava transportar, o próprio §1a dá o enquadramento. Se a solução exigir decidir uma preferência nova entre ata e juiz ou criar seleção geral de envelope e fragmento, essa decisão exige corte próprio. A fatia 2 já tem destino específico, **lei de 23/11 e C9 do Partido e do Comercial**. O acervo exportado ou pago segue o veto do aval. `x_contrato_v6.md:9–12,18–19,28–38,51–52,78` · `x_aval.txt:2–4` · `x_aval_b_2005.txt:1` · `CLAUDE.md:165–168`

### 5. Lei escrita

A **L-084** diz expressamente que, quando **as duas pontas** ficam a mais de 3 h dos marcos, o cadastro não descreve aquele horário e **as horas trabalhadas contam normalmente**. Medindo o primeiro par sozinho contra a janela noturna do dia julgado, as distâncias de entrada e saída são **134,50 / 724,18 min** em col442, **297,46 / 866,02 min** em col820 e **487,21 / 722,06 min** em col992. A condição isolada dá **falso, verdadeiro, verdadeiro**. Na leitura pelas pontas **do dia inteiro**, a última saída fica a menos de 5 min de `hf` nos três casos. A condição do dia dá **falso** nos três. A L-084 responde ao corte por horário, e o código chega a essa pergunta depois de montar os períodos. `app/docs/LEIS.md:118` · `app/ponto/janela_he.py:41–63` · `app/ponto/motor_calculo_v2.py:1737–1790,2184–2202,2739–2746` · `x_caso_442.txt:4,6` · `x_caso_820.txt:3,5` · `x_caso_992.txt:4,6`

A regra exata de **qual par prevalece quando a ata reconhece um envelope e o juiz fecha outro par disjunto no mesmo dia** fica [nao verificado]. A **L-087** dá à ata o papel das marcas e à `Batida` o instante. O **R1-A-i** manda filtrar pelo dia da jornada e protege o parcial da véspera. A **L-085** atribui o dia, a **L-132** decide a troca confirmada de vínculo e a **L-115** decide a saída posicional após pausa fechada. A **L-097** e o aval de **23/11** disciplinam pontas, separador e teto, e a **HE-12X36-1212-1530** disciplina o consumo do previsto. A **L-095** exige uma lavra financeira comum aos leitores. Essas linhas dão critérios de interpretação, classificação e publicação, sem autorizar expressamente apagar o primeiro fechado porque o segundo casou com a ata. `app/docs/LEIS.md:115,117–121,155,158` · `app/docs/PROMPTS.md:1491,2852,3668,3837–3841`

### 6. Sonda de leitura

O bloco chama o fechamento real e observa seus motores, inclusive a passada O85 quando usada. Conta por motor uma pessoa uma vez e um dia por pessoa. Compara as duas pontas exatas contra **todos** os períodos publicados da pessoa na competência, inclusive folgas e períodos com outro dia financeiro. `minutos_brutos` mede a duração dos pares ausentes por identidade. O campo `pares_retirados_na_selecao_da_ata` confirma quais apareceram no trio de entrada e desapareceram na seleção. A medida é de ausência do **par** e, sozinha, não calcula diferença líquida de folha em casos de fusão ou crédito parcial. Execução no banco de ensaio [nao verificado]. `app/ponto/models.py:106–110` · `app/ponto/services/fechamento.py:330–333,411–418,505–567,627–655,1039–1055` · `app/ponto/calculador/nucleo.py:367–405` · `app/ponto/motor_calculo_v2.py:733–736,2799–2857`

A invocação é `bin/sonda_leitura.sh --sombra <arquivo.py>`. O Python só imprime os agregados e o marcador. O próprio wrapper exige um arquivo de entrada, faz uma cópia temporária e grava a trilha de execução. Se “sem salvar nada” incluir a trilha do wrapper, a porta atual é incompatível com essa exigência. `bin/sonda_leitura.sh:62–86,216–240,245–251`

```python
import json
import logging
import sys
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from io import StringIO

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Empresa
from ponto.calculador.nucleo import periodos_do_resultado
from ponto.motor_calculo_v2 import (
    MotorBase, MotorComercial, MotorTurnoPartido, _periodos_pelo_marco, localizar,
)
from ponto.services.fechamento import (
    apurar_por_fatia, recalcular_fechamento_mes, universo_da_competencia,
)

ANO = 2026
CODIGOS_MOTOR = {
    cls.calcular_mes.__code__
    for cls in (MotorBase, MotorComercial, MotorTurnoPartido)
}


def chave(entrada, saida):
    return localizar(entrada), localizar(saida)


def medir_pessoa(empresa, mes, pessoa, agora):
    passagens = []
    descartes = defaultdict(set)

    def observar(frame, evento, retorno):
        if evento != "return" or retorno is None:
            return
        codigo = frame.f_code
        if codigo is _periodos_pelo_marco.__code__:
            motor = frame.f_locals["motor"]
            antes = frame.f_locals["trio"][0]
            descartes[motor].update(
                {chave(e, s) for e, s in antes if s is not None}
                - {chave(e, s) for e, s in retorno[0] if s is not None}
            )
        if codigo not in CODIGOS_MOTOR or frame.f_back is None:
            return
        pai = frame.f_back
        if pai.f_code is apurar_por_fatia.__code__:
            dias = pai.f_locals["_dias_da_fatia"]
            orfa = False
        elif pai.f_code is recalcular_fechamento_mes.__code__:
            dias = pai.f_locals["_alvo"]
            orfa = True
        else:
            return
        motor = frame.f_locals["self"]
        passagens.append((
            motor, frozenset(dias), orfa, retorno, tuple(motor._turnos_juiz_calc),
        ))

    perfil_anterior = sys.getprofile()
    try:
        sys.setprofile(observar)
        leitura = recalcular_fechamento_mes(
            mes, ANO, empresa_id=empresa, colaborador_ids=[pessoa],
            somente_leitura=True, lavrar_dias_pagos=False, calcular_devido=True,
            propagar_falha=True, agora=agora,
        )
    finally:
        sys.setprofile(perfil_anterior)
    if pessoa not in leitura:
        raise LookupError("fechamento_sem_resposta")

    publicados = set() [nao verificado]
    julgados = defaultdict(dict)
    for motor, dias, orfa, resultado, turnos in passagens:
        por_par = julgados[type(motor).__name__]
        for p in periodos_do_resultado(resultado):
            if p.entrada is not None and p.saida is not None and not p.turno_aberto:
                par = chave(p.entrada, p.saida)
                if not orfa or par[0].date() in dias:
                    publicados.add(par) [nao verificado]
        for t in turnos:
            if t.data_turno in dias and t.entrada is not None and t.saida is not None and not t.aberto:
                par = chave(t.entrada.timestamp, t.saida.timestamp)
                k = (t.data_turno, par)
                por_par[k] = por_par.get(k, False) or par in descartes[motor]

    saida = {}
    for nome_motor, pares in julgados.items():
        ausentes = {k: pela_ata for k, pela_ata in pares.items() if k[1] not in publicados} [nao verificado]
        pontas_ausentes = {par for _, par in ausentes}
        saida[nome_motor] = {
            "pessoas": int(bool(ausentes)),
            "dias_pessoa": len({dia for dia, _ in ausentes}),
            "minutos_brutos": sum((s - e).total_seconds() / 60 for e, s in pontas_ausentes),
            "pares_retirados_na_selecao_da_ata": sum(ausentes.values()),
        }
    return saida


nivel = logging.root.manager.disable
logging.disable(sys.maxsize)
try:
    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema()")
            if cursor.fetchone() != ("sombra", "juliani"):
                raise RuntimeError("fora_do_banco_de_ensaio")
        agora = timezone.now()
        empresas = list(Empresa.objects.order_by("pk").values_list("pk", flat=True))
        for empresa in empresas:
            for mes in (10, 11, 12):
                pessoas = list(universo_da_competencia(mes, ANO, empresa).order_by("pk")
                               .values_list("pk", flat=True))
                totais = defaultdict(Counter)
                erros = 0
                for pessoa in pessoas:
                    try:
                        with transaction.atomic(), redirect_stdout(StringIO()), redirect_stderr(StringIO()):
                            medido = medir_pessoa(empresa, mes, pessoa, agora)
                    except Exception:
                        erros += 1
                        continue
                    for motor, medidas in medido.items():
                        totais[motor].update(medidas)
                for medidas in totais.values():
                    medidas["minutos_brutos"] = round(medidas["minutos_brutos"], 3)
                print(json.dumps({
                    "empresa": empresa, "competencia": f"{ANO}-{mes:02d}",
                    "pessoas_no_universo": len(pessoas), "erros": erros, "motores": totais,
                }, sort_keys=True))
        transaction.set_rollback(True)
finally:
    logging.disable(nivel)
print("SONDA_COMPLETA")
```

## 13/12 21:37 · sessao 0561a94beb53 · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: corrigir o diagnóstico da parcial com pendência ou órfã | onde: app/folha/causas.py:96

**BLOQUEIA**

1. **G1 incompleto.** Reproduzi pela lavra e pela leitura da ata uma parcial com entrada vencida e apagada e saída pendente. O juiz devolve **1 pendente**. O JSON devolve **1 previsto, 1 furo**, `adesao_zero`, e omite a pendência. O carimbo chega à grade, mas a evidência só o lê no ramo de zero realizado **e** zero furos. Também some quando a fase ganha com `1/0`. `app/ponto/services/cartorio.py:970` · `app/ponto/services/lastro.py:150` · `app/escala/services/leitor_celula.py:203` · `app/folha/causas.py:96–113`
2. **A parcial com órfã pode virar “sem batida”.** Reproduzi uma parcial com entrada apagada, saída dispensada e órfã lavrada às 09:32. Sai **1/1**, `falta_real`, com “1 de 1 dia(s) previsto(s) sem batida”. A órfã barra `adesao_zero`, mas o retorno final ignora a batida que a ata registrou. A lista mostra **falta**. `app/ponto/services/cartorio.py:777–780` · `app/folha/causas.py:61,97,134–149` · `app/templates/ponto/_fech_linha.html:31` · `app/docs/LEIS.md:122`

**Conferência**

- **Contagem e origem.** Após a isenção entram `trabalho` e parcial carimbada pelo juiz existente. Cada dia com `missing` soma um furo. Dispensa e pendência somam zero. `sem_periodo` soma só previsto e vai à evidência de CADASTRO. Batida casada conserva o furo e o retira da inferência de falta. O cartório usa o teto inclusivo e decide emissão pelo fato novo. A grade escreve período, dispensa e fase. A ata lavra a lâmpada, o leitor projeta `hora_prevista`, `acesa_lavrada` e células. Ata agregada sem carimbo conserva `missing` anônimo e a ausência fica fora. Os imports reutilizam os juízes sem ciclo novo identificado. `app/chamados/juizes.py:494` · `app/folha/causas.py:32–70,134` · `app/escala/utils.py:1353–1377,1951` · `app/ponto/services/cartorio.py:424,763,945,2076` · `app/escala/services/leitor_celula.py:170–234,549–567`
- **Legado e fase.** Comparei 50 mil entradas sem parcial com a lógica da main reconstruída do diff. Causa, contagens e evidência coincidiram. Sem parcial, adesão e fase continuam após previsão e régua, restritas a janelas com furo. Os retornos de grade ausente/isenta, sem previsão, régua, órfãs, zero realizado, sem furo, troca e falta coincidiram. A fase com `1/0` chegou ao diagnóstico mesmo com dispensa e pendência. `x_diff.txt:1` · `app/folha/causas.py:32–149`
- **Leitores e efeitos.** A lista mensal e o lote exibem a causa e o tooltip, inclusive **fase não declarada** com zero furos. O Retrato, PDF e Raio-X só refletem a palavra como tipo **Escala** em linha já retida por `furo_espelho`. O hash mensal lê o JSON inteiro, inclusive os dois contadores. Espelho, PDF e API usam campos projetados, e as comparações integrais encontradas são testes. Pelo código, minutos, valores, status, coluna mensal, ranking e linhas do TXT seguem suas fontes próprias. `app/ponto/services/fechamento_lista.py:126` · `app/templates/ponto/_fech_lote.html:8` · `app/templates/ponto/_fech_linha.html:29–31` · `app/folha/retrato_folha.py:276,416–427,1173,1254` · `app/folha/views_retrato.py:260,394,520` · `app/ponto/portas/regen_exportada.py:56–73` · `app/escala/utils.py:1178–1208` · `app/api/views.py:1296` · `app/relatorios/pdf_espelho.py:178` · `app/escala/tests/test_t41_leitor_celula.py:287` · `app/ponto/services/fechamento.py:1309–1331` · `app/escala/services/furos_diarios.py:178` · `app/folha/export.py:828–845,1448`
- **RED e mutantes.** Em memória, 33 testes passaram, o RED c2 deu quatro falhas de asserção e os 20 mutantes morreram pelos efeitos esperados. O nº 13 refeito passou em `git apply --check`. Sobreviveu um mutante adicional que suprime a evidência quando há **só pendência**, pois as asserções de pendência também usam uma dispensa. Suíte com banco, merge com `a73c61dd4` e efeito em produção **[nao verificado]**. `x_red.txt:1–7` · `app/folha/causas.py:99–112` · `app/folha/tests/test_causas.py:157–170,212–269,373–393` · `app/docs/RELATO-ARQUIVO.md:45894`

**FILA** — Dois itens já registrados. `x_laudo_c1.md:10–13`

## 13/12 21:36 · sessao 95811b41e898 · TROCA-DE-POSTO-SEM-VINCULO · leitura · origem=Code

RESUMO: achado | proximo: SEGUIR COMO ESTA | onde: app/colaboradores/views.py:349

1. **Sim.** A c3 lê o vínculo antes da gravação nas quatro portas. Se a leitura falhar, posto e histórico ficam intactos. Na transferência, a montagem do aviso depois da gravação só usa dados já carregados. `app/colaboradores/views.py:350`, `app/colaboradores/views.py:694`, `app/colaboradores/views.py:722`, `app/colaboradores/views.py:1498`, `app/colaboradores/views.py:1523`, `app/colaboradores/services/aviso_posto.py:12`

2. **Ausência de produtor demonstrada nas portas da cópia.** O SaaS herda `USE_TZ=True` e `America/Sao_Paulo` fixos. A busca por ativação de fuso por usuário, empresa, middleware ou configuração de banco ficou sem caminho de produção. A falha do relógio foi injetada com dublê e segue para a fila pela emenda. Ambiente implantado [nao verificado]. `app/config/wsgi.py:14`, `app/config/settings/base.py:54`, `app/config/settings/base.py:94`, `app/config/settings/saas.py:10`, `app/config/settings/saas.py:67`, `x_laudo_c3.md:5`, `CLAUDE.md:165`

3. **O carregador pode falhar em consultas reais de célula e escala.** A main fazia a troca sem essas consultas. A captura ampla de `vincular_posto` cobria a busca do destino e a gravação. A de `transferir_posto` tratava `DesligadoSemReadmissao`. Na c3, a falha do leitor dá toast genérico no vínculo HTMX, toast `Falha ao vincular/desvincular: HTTP 500` no painel por `fetch` e página 500 no POST comum. As quatro portas deixam posto e histórico intactos, assim como a empresa na transferência. Ocorrência real [nao verificado]. `app/escala/alimentacao.py:367`, `x_brief_c3.md:21`, `app/colaboradores/views.py:368`, `app/colaboradores/views.py:1498`, `app/colaboradores/views.py:1517`, `app/templates/core/_dialogo.html:61`, `app/templates/colaboradores/postos.html:97`, `app/templates/colaboradores/postos.html:131`

4. **Item 4 fica na fila.** O E5 exige teste sem HTMX para inclusão e retirada. A transferência da tela usa POST comum e recebe o aviso na confirmação. A asserção do aviso na transferência cobre só HTMX. Brief original c1 [nao verificado]. `x_brief_c3.md:25`, `app/templates/colaboradores/editar.html:216`, `app/colaboradores/views.py:1523`, `app/core/respostas.py:164`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:162`

**DECIDIDO PELA LEI 7b: SEGUIR COMO ESTÁ**, com os achados na fila e o pouso sujeito aos demais portões. `CLAUDE.md:162`, `CLAUDE.md:166`, `CLAUDE.md:170`, `CLAUDE.md:212` [nao verificado]

## 13/12 21:32 · sessao a28c325334ec · TROCA-DE-POSTO-SEM-VINCULO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: preservar a resposta de erro do relógio em vincular_posto | onde: app/colaboradores/views.py:349

**BLOQUEIA**

- **Criado pela c3.** Em `vincular_posto`, injetei falha em `localdate()` com duplos, nos dois modos. Na main e na c2, o erro caía na resposta da porta e o `atomic` desfazia a escrita. Na c3, a exceção escapa antes da escrita. Posto e histórico ficam intactos, mas a pessoa perde a mensagem específica e recebe o erro genérico do servidor. Ocorrência em produção [nao verificado]. Destino inválido preserva o 200 com a linha relida e toast de erro em HTMX, e o 302 com mensagem fora dele. `x_diff_obra.txt`, `app/colaboradores/views.py:343`, `app/colaboradores/views.py:368`, `app/core/respostas.py:164`, `app/templates/core/_dialogo.html:61`

**E1–E5**

- **E1 ✓** Nas quatro portas, o carregador roda após as recusas de entrada e permissão da escrita, antes do `atomic`. Se falhar, propaga com posto e histórico intactos. Em HTMX a tela mostra erro genérico, no `fetch` mostra `Falha ao vincular/desvincular: HTTP 500`, e no POST comum segue a página de erro. `app/colaboradores/views.py:349`, `app/colaboradores/views.py:693`, `app/colaboradores/views.py:721`, `app/colaboradores/views.py:1497`, `app/templates/core/_dialogo.html:61`, `app/templates/colaboradores/postos.html:102`, `app/templates/colaboradores/postos.html:131`
- **E2 ✓** Os nomes usados no aviso estão carregados antes da escrita. A retirada usa `None`. O formatador só compara IDs e monta texto. `app/colaboradores/services/aviso_posto.py:4`, `app/colaboradores/views.py:351`, `app/colaboradores/views.py:695`, `app/colaboradores/views.py:732`, `app/colaboradores/views.py:1499`
- **E3 ✓** O carregador usa o PK do colaborador, a célula do dia e os vínculos candidatos. Lê o posto pelo FK do vínculo. A escala grava esse FK ao criar ou reaproveitar o vínculo, e a geração grava o dia e a geradora na célula. Escala e feriado usam esse vínculo. `app/escala/alimentacao.py:150`, `app/escala/alimentacao.py:281`, `app/escala/alimentacao.py:328`, `app/escala/alimentacao.py:362`, `app/colaboradores/services/vinculo.py:277`, `app/ponto/portas/celula.py:341`, `app/core/feriados.py:124`
- **E4 parcial.** Uma `localdate()` por porta seleciona o dia da escala. Só `vincular_posto` reutiliza o valor como data do evento no histórico. Inclusão, retirada e transferência mantêm `date.today()`, que pode dar outro dia. O painel de vínculo exibe a data do evento. A resposta à falha do relógio é o bloqueio acima. `app/colaboradores/views.py:349`, `app/colaboradores/views.py:366`, `app/colaboradores/views.py:701`, `app/colaboradores/views.py:728`, `app/colaboradores/views.py:1512`, `app/templates/colaboradores/partials/painel_vinculo.html:60`
- **E5 ✓ no código.** Há testes das quatro falhas, da ordem e do relógio congelado, e dos dois POSTs sem HTMX. `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:25`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:139`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:154`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:173`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:206`

As quatro portas escrevem o posto do cadastro e o histórico. A retirada zera o primeiro e registra o posto retirado. Só a transferência altera também a empresa. A linha e o painel leem o cadastro. Frente à main, o aviso acrescenta **2–3 consultas** antes de gravar. As permissões por ação, os filtros existentes e o escopo por tenant seguem iguais. O texto pode citar outro CNPJ do mesmo tenant. O painel mantém o fragmento e ganha alerta escapado por `format_html` no `fetch`. Em HTMX, o aviso vai em JSON e aparece via `textContent`. `app/colaboradores/views.py:357`, `app/colaboradores/views.py:638`, `app/colaboradores/views.py:696`, `app/colaboradores/views.py:723`, `app/colaboradores/views.py:1501`, `app/escala/alimentacao.py:301`, `app/colaboradores/mixins.py:322`, `app/config/settings/saas.py:68`, `app/core/respostas.py:182`, `app/templates/core/_dialogo.html:37`

**FILA**

1. **Preexistente.** Após gravar, `vincular_posto` HTMX ainda pode falhar nas consultas de escala, geo ou na renderização. Inclusão e retirada ainda podem falhar ao reconsultar e renderizar o painel. A escrita fica feita e a pessoa vê erro genérico. O painel também mantém seu redirect ou 404 por permissão. Vínculo comum e transferência seguem para a confirmação, 302 no POST comum e 204 com toast na transferência HTMX. Uma falha nessa resposta também ocorre após a escrita. `app/colaboradores/views.py:393`, `app/colaboradores/views.py:640`, `app/colaboradores/views.py:707`, `app/colaboradores/views.py:732`, `app/colaboradores/views.py:1527`, `app/core/respostas.py:159`
2. **Preexistente.** A confirmação comum já podia aparecer no corpo e no toast. O aviso acompanha ambos. `app/templates/base.html:334`, `app/templates/colaboradores/vincular.html:97`, `app/templates/colaboradores/editar.html:17`
3. **Preexistente.** Salvamentos integrais podem recolocar um posto antigo numa edição, desligamento ou reativação concorrente. `app/colaboradores/views.py:1448`, `app/colaboradores/services/desligamento.py:171`, `app/colaboradores/services/desligamento.py:285`, `app/colaboradores/services/colaborador.py:152`
4. **Lacuna dos testes da obra.** A transferência poderia montar o aviso só em HTMX e passar. A tela usa POST comum, e a confirmação com aviso é testada só em HTMX. O RED relata 15 testes, mas a classe na cópia tem 13 métodos de teste. A composição da execução [nao verificado]. `app/templates/colaboradores/editar.html:216`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:162`, `x_red.txt:1`

O RED é coerente com a leitura do código. Na main faltam aviso e chamada ao leitor. Na c2 as nove falhas são de ordem ou estado já gravado. Os mutantes E1–E5 atingem, respectivamente, leitura tardia, nome tardio, fonte errada, segunda leitura da data e aviso ausente no `fetch`. E3, a data isolada de E4 e o `fetch` de E5 já funcionavam na c2. Os cinco patches passaram em `git apply --check`. Reexecução HTTP, asserções completas do RED, navegador e produção [nao verificado]. `x_red.txt:2`, `x_red.txt:22`, `x_red.txt:35`, `x_red.txt:39`, `x_red.txt:41`, `x_red.txt:53`, `x_red.txt:55`

## 13/12 21:30 · sessao c675240f2630 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | proximo: conferir na sonda v6 o crédito do aberto, o fecho C9 e os membros do grupo de HE | onde: x_caso_599.txt:19,22–23; x_caso_788.txt:21,27; x_caso_992.txt:18,20–21

Li até a última linha dos três anexos colados, contando cada registro JSON como uma linha: **25** em `x_caso_599.txt:1–25`, **29** em `x_caso_788.txt:1–29` e **23** em `x_caso_992.txt:1–23`. Todos terminam em `DECISAO` no destino. `GRAVADO` e `DEVIDO` só aparecem na origem. `x_caso_599.txt:2,13,25` · `x_caso_788.txt:2,15,29` · `x_caso_992.txt:2,12,23`

As contas abaixo estão em **minutos**. O teto C9 mede o vão bruto entre entrada e saída contra os marcos externos do **dia julgado**, mais 4 h. Até 26 h, ultrapassar o teto diário sinaliza o par fechado e zera a HE automática enquanto pendente. A HE do 12x36 consome o previsto e a faixa de 120 uma vez por jornada. `B` é a contribuição calculada `T − HE50 − HE100` nos trechos creditados sem dobra. O saldo da apuração é outro campo. As três réguas transpostas informam fator **1** e ausência de prorrogação após as 05h. A `versao_he` efetivamente executada fica `[nao verificado]` em `REGUA`. `app/ponto/turnos.py:73–89,389–390` · `app/docs/PROMPTS.md:2852,3619,3635,3841` · `app/ponto/motor_calculo_v2.py:3147–3166` · `x_gabarito_e_limites_do_motor.md:7` · `x_caso_599.txt:20,24` · `x_caso_788.txt:22,28` · `x_caso_992.txt:19,22`

## 4b · Linhas corrigidas da competência 12

### col599 · 18/12

- **Juiz e C9.** Publica `128637→129010` fechado e `129054→∅` aberto, ambos em **18/12**, no vínculo **932**. O vão entre eles é `18:04:33.384561 − 17:04:25.902348 = 60,1247`. O trecho aproveitável do aberto pertence à mesma jornada de 18/12. `129272`, às `23:42:16.755918`, está dentro do segundo turno como marca interna, sem papel de saída. O fechado mede **335,7264**. Mesmo tomando a marca interna como fim do trecho parcial, o segundo trecho mede **337,7229** e o envelope inteiro **733,5740**, abaixo de `720 + 240 = 960`. C9 ausente pela geometria. `x_caso_599.txt:15,17,19` · `app/docs/LEIS.md:119,155` · `app/docs/PROMPTS.md:2852` · `app/ponto/turnos.py:73–89,592–606`
- **Pela regra, com o recorte de entrada às 19h.** O primeiro trecho dá **335,7264**. O crédito parcial do segundo vai de `19:00` a `23:42:16.755918`, ou **282,2793**, após retirar **55,4436** da entrada. Logo `T = 335,7264 + 282,2793 = 618,0057`, **HE50/100 = 0/0** frente a **660**, `N = 23:42:16.755918 − 22:00 = 102,2793/102,2793` e `B = 618,0057`. Se a janela elegível admitir a entrada integral e os dois trechos compuserem a base, a conta passa a `T = 673,4493`, **HE50/100 = 13,4493/0** e `B = 660`, com o mesmo noturno. Essa é a condição da conta antiga de 4b. `x_caso_599.txt:15,17,19–20,23,25` · `app/docs/LEIS.md:85–86,117–119` · `app/ponto/motor_calculo_v2.py:2783–2789,2826–2854,3147–3166`
- **Sonda de hoje.** Publica **335,7264 + 282,2793** de T e **0/0** de HE, mas **0/0** de noturno. A diferença demonstrável é **102,2793** de noturno de relógio e legal no trecho creditado do aberto. O ramo de crédito parcial da cópia transporta T, recorte e base, e deixa o noturno fora dessa publicação. O banco por par e o grupo efetivo da v6 ficam `[nao verificado]`. Faltam `particao`, `fim_base` e `banco` em `PAR`, `membros` em `GRUPO` e o motivo pelo qual `129272` ficou interna em `JUIZ`. `x_caso_599.txt:19,21–25` · `app/ponto/motor_calculo_v2.py:2833–2857`

### col788 · 01 a 03/12

- **Juiz e vãos.** Hoje publica `114128→∅` em **01/12**, `114223→∅` e `∅→115065` em **02/12**, e `115160→115166` e `115181→116019` em **03/12**, todos no vínculo **1301**. Entre as duas primeiras entradas decorrem **392,6390**, com a saída de 01/12 `[nao verificado]`. Entre `115065` e `115160` são **349,6144**, acima do separador de pausa de **180**. Entre os fechados de 03/12 são **74,0229**. O juiz mantém dois turnos nesse dia e não registra pausa entre eles. A composição do grupo financeiro fica `[nao verificado]` em `GRUPO`. A herança financeira de até 6 h da cópia torna necessário conferir o dia também em `PAR` depois do novo fecho de 02/12. `x_caso_788.txt:17–21,23–27` · `app/docs/LEIS.md:119,155` · `app/docs/PROMPTS.md:2852` · `app/ponto/motor_calculo_v2.py:2660–2707`
- **02/12 pela regra.** `114223→115065` é o par que deve fechar com **C9**, mantendo a pausa `114245→114417`. O vão é `21:59:13.789 − 05:17:43.921 = 1.001,4978`, acima de `480 + 240 = 720` e abaixo de `1.560`. HE automática **0/0**. Sem recorte de entrada, `T = 1.001,4978 − 113,8636 = 887,6343`, `N = 0/0` e `B = 887,6343`. Se a janela aplicar o marco de **14:00**, a pausa fica toda antes do início creditado e `T = 21:59:13.789 − 14:00 = 479,2298`, `N = 0/0` e `B = 479,2298`. O valor efetivo fica `[nao verificado]`. Faltam a vigência e os limites da janela em `REGUA`, a decisão aplicada e a entrada efetiva em `PAR`, e o par fechado sinalizado em `JUIZ`. Hoje a sonda separa as pontas e publica só **53,5743** pelo trecho `05:17:43.921→06:11:18.380`, com **HE 0/0** e **N 0/0**. `x_caso_788.txt:17,19,21–23,28–29` · `app/docs/PROMPTS.md:2852,3619,3635` · `app/docs/LEIS.md:117` · `app/ponto/janela_he.py:107–136`
- **03/12 pela regra.** Os pares medem **57,4258** e **1.018,0106**. A célula julgada é de folga, sem `hi/hf`. O teto aplicável nesse dia é **1.560**, portanto nenhum dos dois é C9. Aplicar o teto de **720** do dia anterior ao par longo foi o erro da linha antiga. A geometria dá `T = 57,4258 + 1.018,0106 = 1.075,4363` e `N = 57,4258 + 58,3035 = 115,7292/115,7292` antes da classificação da folga. Com folga de escala certa, janela ativa e sem autorização, **T, HE50/100, N e B são zero**. Se o dia ficar fora desse bloqueio por escala incerta, os trechos integrais dão **T e B de 1.075,4363**, **HE50/100 de 0/0** e **N de 115,7292/115,7292**, mantendo o dia de folga julgado e a régua dada. Hoje a sonda publica o cenário zerado, com **57,4258** e **1.018,0106** em `fora_janela`. Para fechar pela regra faltam `escala_certa`, dia financeiro e partição em `PAR`, vigência da janela em `REGUA` e membros em `GRUPO`. `x_caso_788.txt:17,20–22,25–29` · `app/ponto/turnos.py:73–89,389–390` · `app/ponto/motor_calculo_v2.py:1594–1663,3147–3155` · `app/escala/services/escala_certa.py:22–51`

### col992 · 18/12

- **Juiz e C9.** Publica `128616→129119` e `129133→129438`, ambos no dia julgado **18/12**, vínculo **1428**. O segundo termina em **19/12** e contém a pausa `129317→129334`. O vão entre os pares é `18:59:11.078 − 18:57:56.560 = 1,2420`. Pela regra, são dois pares da mesma jornada para consumir o previsto uma vez. Medem **485,1560** e **717,3131** brutos, ambos abaixo de `720 + 240 = 960`. Os **1.203,7110** da linha antiga medem da primeira entrada à última saída. Esse envelope não é um par publicado. `x_caso_992.txt:14,16,18,21` · `app/docs/LEIS.md:119,155` · `app/docs/PROMPTS.md:2852,3841` · `app/ponto/turnos.py:73–89`
- **Pela regra, com os dois pares creditados e entrada do segundo às 19h.** No primeiro, as duas pontas estão longe dos marcos, então vale o trecho integral pela L-084: **485,1560**. No segundo, `717,3131 − 60,1551 de pausa − 0,8154 de entrada = 656,3426`. A pausa julgada já cobre os **60** declarados, logo o limite é **660**. `T = 1.141,4986`; `1.141,4986 − 660 = 481,4986`, daí **HE50/100 = 120/361,4986** e `B = 660`. A pausa inteira cai no noturno: `N = (05:00 − 22:00) − 60,1551 = 359,8449/359,8449`. Sem o recorte de entrada, `T = 1.142,3140` e **HE50/100 = 120/362,3140**, com N e B iguais. `x_caso_992.txt:14,16,18–19,23` · `app/docs/LEIS.md:79–86,117–119` · `app/ponto/motor_calculo_v2.py:1760–1814,2018–2056,3147–3166`
- **Sonda de hoje.** Publica só `129133→129438` em `PAR`, com **T 656,3426**, **HE 0/0**, **N 359,8449/359,8449** e **0,8154** fora da janela. Se o crédito financeiro ficar restrito a esse par, a própria regra por jornada dá **HE 0/0** e `B = 656,3426` para ele. A diferença frente ao gabarito com os dois pares começa nos **485,1560** do primeiro, que o juiz fecha e `PAR` não publica. O motivo da exclusão fica `[nao verificado]`. Faltam o resultado da seleção, a partição e o banco por par em `PAR`, e os membros em `GRUPO`. A cópia tem um ramo que substitui os períodos de um dia pelo período reconhecido pela ata, mas o anexo não identifica se esse foi o ramo usado aqui. `x_caso_992.txt:18–23` · `app/ponto/motor_calculo_v2.py:557–579,723–740`

## 4a · Linhas históricas

| Linha | Redação corrigida |
|---|---|
| **10 · col599 · 16/10** | Confirma a linha anterior. Dois fechados `128637→129010` e `129054→129272`, vão **60,1247**. Pelas marcas, `T = 335,7264 + 337,7229 = 673,4493`. Na regra antiga, **HE 0/0** por par frente a **660**, `N = 102,2793/102,2793` e `B = 673,4493` calculado. O `DiaPago` `oraculo` traz **0,224154 h** de HE50 e o `motor` traz zero. `x_caso_599.txt:1–2,4,6–9,11–13` |
| **10 · col788 · 29/09 a 01/10** | Em **29/09**, `114128→∅`. Em **30/09**, `114223→∅` e `∅→115065`, separados pelo teto, com **zero fechados no dia** e `T = 53,5743` de crédito parcial, **HE 0/0**, **N 0/0**. Em **01/10**, os dois fechados são `115160→115166` e `115181→116019`, com vão **74,0229**, `T = 1.075,4363`, **HE 0/0** nas linhas `PAR`, `N = 115,7292/115,7292` e `B = 1.075,4363` pela conta dos dois trechos publicados. O `DiaPago` de **30/09** tem **0,892905 h** de T. A linha anterior atribuía a 30/09 os fechados de 01/10 e lançava **120/418,0106** de HE onde os `PAR` publicam zero. `x_caso_788.txt:1–2,4–13` | [nao verificado]
| **10 · col992 · 16/10** | O juiz publica `128616→129119` e `129133→129438` em **16/10**, com vão **1,2420**. Só o segundo aparece financeiramente. Seus **60,9704** a menos que o bruto são **60,1551** de pausa e **0,8154** de recorte. `T = 656,3426`, **HE 0/0**, `N = 359,8449/359,8449` e `B = 656,3426` calculado para esse par. O primeiro mede **485,1560** pelas marcas. Seu crédito e o motivo da ausência ficam `[nao verificado]` em `PAR`. A decisão `nao` é da origem. O `DiaPago` motor mostra **10,939044 h** de T e **5,997416 h** de noturno. `x_caso_992.txt:1–2,4,6–11` |

Os três `APURACAO` transpostos publicam `saldo_banco_motor_h = 0`. A contribuição efetivamente publicada por par fica `[nao verificado]`, pois `banco` está sem medida em `PAR` e os membros estão sem medida em `GRUPO`. `x_caso_599.txt:21–24` · `x_caso_788.txt:23–28` · `x_caso_992.txt:20–22` [nao verificado]

## 13/12 21:24 · sessao 4183c16dfefd · O143 · construtor · origem=Code

RESUMO: achado | proximo: Code rodar RED-CERTO e a suíte, depois Opus verificar | onde: app/escala/tests/test_o143_batida_sem_vinculo.py:366

- **G1.** O `--apply` grava a C3 de hoje, mede a C14 e completa o mesmo snapshot antes de encaminhar pautas. Se a medida nova lança exceção, ela chega ao chamador e a lista mantém a C3 de hoje com o aviso `C14 sem medida` no resumo usado pelo HTML e pelo PDF. O dry imprime as duas medidas e a previsão de pautas. No ensaio local, a base e o mutante falharam pela ausência do snapshot de hoje. A proteção contra outra lavra sobrescrever o mesmo snapshot foi revisada em código. Concorrência em banco [nao verificado]. `app/escala/management/commands/lavrar_previsto_cego.py:39` · `app/escala/services/cadastro_realidade.py:719` · `app/escala/services/cadastro_realidade.py:1179` · `app/templates/escala/cadastro_x_realidade.html:17` · `app/escala/services/cadastro_realidade.py:1328` · `app/escala/tests/test_o143_batida_sem_vinculo.py:281` · `app/escala/tests/test_o143_batida_sem_vinculo.py:366`
- **G2.** O conflito reaproveita a C11 quando presente e consulta `InsumosDoDono` nos demais casos. O carregador já passa o vínculo atual ao juiz, que devolve `CADASTRO` se o vínculo falta. Com o vínculo corrigido, C9 e C14 oferecem a regularização quando o juiz responde `BATIDA`. Na base e no mutante, o caso corrigido ficou em `CADASTRO` e o caso ainda sem vínculo pulou a consulta ao cadastro atual. O vigia lê o dono publicado por `dias_na_lista`. `app/escala/services/cadastro_realidade.py:1096` · `app/escala/services/cadastro_realidade.py:1125` · `app/escala/services/cadastro_realidade.py:1231` · `app/ponto/management/commands/e6_oraculo.py:98` · `app/ponto/management/commands/e6_oraculo.py:182` · `app/ponto/supra_juiz.py:211` · `app/chamados/services/vigia_fio.py:192` · `app/escala/tests/test_o143_batida_sem_vinculo.py:396` · `app/escala/tests/test_o143_batida_sem_vinculo.py:408`
- **G3.** O prefixo novo exige o autor devolvido por `autor_sistema('ti')`, a mesma função usada pelo escritor. O prefixo antigo preserva seu filtro. O escritor, a prévia da lavra e o contador do vigia passam pelo seletor. Na base e no mutante, a manual viva contou `1` e bloqueou ambos os encaminhamentos. Fechada, contou `0` e ainda bloqueou ambos. Na c3, a pauta do sistema continuou bloqueando os dois. A escrita manual e a aba DP mantêm suas portas. A resolução do autor usa `get_or_create` se faltar o usuário `sistema`. Esse cenário de provisionamento no dry [nao verificado]. `app/chamados/services/fabrica_da_celula.py:309` · `app/chamados/services/fabrica_da_celula.py:324` · `app/chamados/services/fabrica_da_celula.py:346` · `app/chamados/services/fabrica_da_celula.py:386` · `app/escala/management/commands/lavrar_previsto_cego.py:84` · `app/chamados/management/commands/vigiar_fio_morto.py:205` · `app/pautas/views.py:29` · `app/pautas/views.py:72` · `app/pautas/services.py:88` · `app/core/utils.py:6` · `app/escala/tests/test_o143_batida_sem_vinculo.py:421`
- **G4.** A API continua lendo `ultimo_lavrado()` sem a lista nominal. Esse controle passou na base e na c3 com dublês. O mutante expôs a lista ao leitor legado. O recorte da medida, o texto da pauta e o cálculo do prazo ficam nas portas da c1. O selo da fábrica já declara a lavra na base e passou na checagem estrutural local sem edição. `app/api/views_mensageria.py:647` · `app/escala/services/previsto_cego.py:117` · `app/escala/services/previsto_cego.py:282` · `app/escala/management/commands/lavrar_previsto_cego.py:81` · `app/chamados/services/fabrica_da_celula.py:379` · `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:25` · `app/escala/tests/test_o143_batida_sem_vinculo.py:323`

**Verificação local.** Passaram 21 testes de E4 e Resolver, 74 checagens com a classe-base Django substituída e a checagem das bordas inclusivas em uma rodada com dublê de `Q`. Os cinco arquivos compilaram em memória e `git diff --check` passou. Os ensaios de RED usaram dublês. Os testes de integração e a suíte Django completa seguem [nao verificado]. `app/chamados/tests/test_e4_c20.py:18` · `app/ponto/tests/test_resolver_passa_na_frente.py:116` · `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:235` · `app/escala/tests/test_contract_juiz_escala.py:357` · `app/core/tests/test_medida_turno_do_par.py:489` · `app/escala/tests/test_o143_batida_sem_vinculo.py:37`

**Patches para o `r.md`**

Os quatro patches passaram em `git apply --check` na raiz da cópia. `app/escala/management/commands/lavrar_previsto_cego.py:45` · `app/escala/services/cadastro_realidade.py:1232` · `app/chamados/services/fabrica_da_celula.py:319` · `app/escala/services/previsto_cego.py:290`

**G1 — mede a C14 antes de gravar a C3.**

```diff
--- a/app/escala/management/commands/lavrar_previsto_cego.py
+++ b/app/escala/management/commands/lavrar_previsto_cego.py
@@ -43,9 +43,9 @@
                               % (CHAVE, d, _encaminhar_ao_dp(itens, hoje, aplicar=False)))
             return
+        nominal = medir_batida_sem_vinculo(hoje, agora=agora)
         snapshot, _ = MetricaSnapshot.objects.update_or_create(
             chave=CHAVE, escopo='frota', escopo_id=None, data_ref=hoje,
             defaults={'data_ini': hoje, 'numerador': d['total'], 'denominador': d['universo'],
                       'valor': None, 'detalhe': d})
-        nominal = medir_batida_sem_vinculo(hoje, agora=agora)
         # Outra lavra pode ter atualizado a C3 enquanto esta media a C14.
         completou = MetricaSnapshot.objects.filter(pk=snapshot.pk, calculado_em=snapshot.calculado_em).update(
```

**G2 — devolve a precedência à C14 lavrada.**

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1230,5 +1230,8 @@
             continue
         agora_c11 = [a['dono_do_dia'] for a in itens if a['codigo'] == 'C11' and a.get('dono_do_dia')]
-        if agora_c11:
+        lavrado_c14 = next((a['dono_do_dia'] for a in itens if a['codigo'] == 'C14'), None)
+        if lavrado_c14 is not None:
+            dono = lavrado_c14
+        elif agora_c11:
             dono = agora_c11[0]
         else:
```

**G3 — remove o filtro de autor do prefixo novo.**

```diff
--- a/app/chamados/services/fabrica_da_celula.py
+++ b/app/chamados/services/fabrica_da_celula.py
@@ -317,5 +317,5 @@
     return q.filter(
         Q(texto__startswith=PAUTA_SEM_TURNO)
-        | Q(texto__startswith=PAUTA_BATIDA_SEM_VINCULO, autor_user=autor_sistema('ti')),
+        | Q(texto__startswith=PAUTA_BATIDA_SEM_VINCULO),
         ancora_tipo=ANCORA_COLAB, destinatario_departamento='dp', pai__isnull=True,
     )
```

**G4 — expõe a lista nominal ao leitor padrão.**

```diff
--- a/app/escala/services/previsto_cego.py
+++ b/app/escala/services/previsto_cego.py
@@ -288,6 +288,4 @@
         return {'total': None, 'esperado': 0, 'sem_medida': True}
     d = dict(s.detalhe or {})
-    if not incluir_nominal:
-        d.pop('batida_sem_vinculo', None)
     d['medido_em'] = s.calculado_em.isoformat()
     return d
```

## 13/12 21:23 · sessao ddf8a29e7e7c · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: completar a sonda dos oito casos e provar o veto de escrita antes do pouso | onde: x_saida_casos.txt:161 e app/ponto/services/fechamento.py:1875

A base do brief é **`f07a836191c62838bf8cea66199bc2f39836bcb2`**. As linhas de produção abaixo são as da cópia indicada. Motor, juiz e fechamento coincidem byte a byte com os arquivos correspondentes da cópia `9dc391ff329f2d0ae228e97cea00acc407095b78`. Os dois testes da volta 1 estão presentes. A ancestralidade Git e a execução Django ficam [nao verificado]. `app/ponto/motor_calculo_v2.py:2518` · `app/ponto/turnos.py:1177` · `app/ponto/services/fechamento.py:627` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:179` · `app/ponto/tests/test_par_pelo_turno_acervo.py:123`

## 1. Gabarito

**Como ler as contas.** Valores em minutos. `T` é trabalhado creditado, `N` é noturno de relógio/legal, `HE` é HE50/HE100 e `B` é **contribuição calculada** dos pares indicados, `T − HE50 − HE100 − retirada da dobra`. O saldo gravado do mês é outro campo. Nas figuras sem dobra, a retirada é zero. A HE antiga desconta o limite por par. A nova consome o limite e a faixa de 120 uma vez por jornada. O limite é `previsto + min(intra indenizada, desconto cadastrado do previsto)`. Excesso automático positivo até 10 zera. O noturno é a interseção com a janela da régua, descontada a pausa que a intersecta, vezes o fator para chegar aos minutos legais. A L-085 governa o dia e a L-132 dá precedência à troca confirmada sobre a herança. `x_leis.txt:8,12` · `app/docs/LEIS.md:79–86,117,119,138,155` · `app/ponto/motor_calculo_v2.py:51,1089–1112,2018–2056,2630–2707,3147–3167` · `app/ponto/services/dia_pago.py:389–395`

A numeração de `x_saida_casos.txt` abaixo conta as linhas do bloco colado, desde `lavra_de_prod=OK`. O bloco termina no primeiro registro incompleto depois do DNA transposto de col599. Os números de `PAR` são observações da sonda. `JUIZ` e `PAR` podem publicar dias diferentes ou conjuntos diferentes de pares. `GRUPO` não traz os membros e `REGUA` não traz a versão HE efetiva nos casos visíveis. Um `base: null` no formato legado admite `T` como base quando não há cauda separada. Em `DECISAO`, ausência de linha, `null` no dia e `[nao verificado]` têm significados distintos. `x_saida_casos.txt:23–30,49–54,105–116,156–161` · `app/ponto/motor_calculo_v2.py:281–285,1569–1592,1987–1992`

### 4a. Histórico na competência de origem

| Caso | Pares, dia e decisão do vão | Trabalhado, HE, noturno e banco |
|---|---|---|
| **08 · col278** | Vínculo 243, **24/07**. `53983→54090` e `54136→54330`, ambos fechados pelo juiz, sem pausa entre suas pontas. O vão de `17:11:49.743→18:11:25.148` é **59,5901**. O juiz publicou dois pares no mesmo dia. C9 literal `[nao verificado]`; ambos e o possível envelope de **493,1345** ficam abaixo de `480+240=720`. | `T=132,6943+300,8501=433,5444`. Cada parcela é menor que 420, logo `HE=0/0`. `N=23:12:16.152−22:00=72,2692/72,2692`, fator 1. `B=433,5444−0=433,5444`. O par de 25/07 é contexto de outro dia. `x_saida_casos.txt:7–16` · `app/ponto/turnos.py:65–85` |
| **08 · col442** | Vínculo 380, **19/08**. Juiz fecha `77139→77279` e `77280→77594`. Vão `17:25:49.061→17:26:12.653` de **0,3932**. Só o segundo aparece no `PAR` do dia. O `77215→77216` é de **17/08**. Para o primeiro par de 19/08 falta o motivo de não publicação financeira. C9 literal `[nao verificado]`; até o envelope hipotético de **849,9796** é menor que `720+240=960`. | Para o par publicado, `T=719,2683−0=719,2683`. Os **60** são intra indenizada, com intervalo declarado e desconto iguais a zero. Limite `720+min(60,0)=720`, `HE=0/0`. `N=22:00–05:00=420/420`, fator 1. `B=719,2683−0=719,2683` nesse par. Os **130,3181** do primeiro são duração julgada; seu crédito no dia fica `[nao verificado]`. `x_saida_casos.txt:34–42` · `app/docs/LEIS.md:79–86` |
| **09 · col570** | Vínculo 920, **22/08**. `79654→80006` e `80011→80327`. Vão `18:55:32.287585→18:55:49.731029` de **0,2907**, com dois fechados publicados. C9 literal `[nao verificado]`. Os pares isolados cabem em `720+240=960`. | `T=712,3925+(722,3170−4,1711)=1.430,5384`. Os **4,1711** são recorte de entrada até 19h, com pausa descontada zero. Limite por par `720+min(60,0)=720`, `HE=0/0` nos dois. `N=0+420=420/420`. `B=1.430,5384−0`. O `DiaPago` gravado tem **23,8423 h** trabalhadas e **10,2504 h** noturnas, valores da lavra histórica. `x_saida_casos.txt:56,58,60–67` · `app/docs/LEIS.md:85–86,115,117` |
| **09 · col820** | Vínculo financeiro 949. Juiz fecha `90818→90946` e `90990→91453` em **03/09**, e `91597→91718` em **04/09**. Motor herda o terceiro para **03/09**. Vãos pelas saídas julgadas **61,2579** e **288,5856**. Os dois juízos concordam nas pontas alvo, mas o 1380 é cadastro **sobreposto**, não prova de troca. `91211` é marca interna no segundo par. `91839` é entrada aberta. Primeiro par julgado sem linha financeira própria; C9 literal `[nao verificado]`. | No segundo, `T=808,0610−84,7600=723,3010`, de **720** de base até 07h mais **3,3010** de cauda. Limite `660+min(60,60)=720`, `HE=0/0`. No terceiro, `T=69,0112`, `HE=0/0` frente a 660. `N=420/420` no segundo e zero no terceiro. `B=723,3010+69,0112=792,3122` nas duas linhas financeiras. O primeiro mede **151,4412** de relógio; seu crédito e a causa da ausência ficam `[nao verificado]`. O `DiaPago` gravado é **12 h** de T e **10,2857 h** de noturno. `x_saida_casos.txt:81–98` · `app/docs/LEIS.md:82,115,119,155` · `app/ponto/motor_calculo_v2.py:2663–2707` |
| **09 · col876** | Vínculo 1159. Juiz fecha `99226→99611` em **13/09**, com pausa `99372→99382`, e `109957→109958` em **14/09**. O vão entre pares é **184,2307**, maior que os **180** do separador de pausa. O motor publicou os dois em **13/09** por herança financeira. A pausa interna do primeiro par está medida. C9 literal `[nao verificado]`; os pares isolados ficam abaixo de 960. | Primeiro `T=700,3980−32,0466=668,3514`, intra `60−32,0466=27,9534`, limite `660+27,9534=687,9534`, `HE=0/0`. Segundo `T=240`, `HE=0/0` frente a 660. `N=(115,7693+120)×(1;8/7)=235,7693/269,4506`. `B=668,3514+240=908,3514`. O `DiaPago` de 13/09 gravado mostra **11,1392 h** trabalhadas e **2,2051 h** noturnas. `x_saida_casos.txt:118,120,122–129` · `app/docs/LEIS.md:79–86,119` · `app/docs/PROMPTS.md:2852` |
| **10 · col599** | Vínculo 932, **16/10**. `128637→129010` e `129054→129272`, com vão **60,1247**. Juiz e motor publicam dois pares no dia, sem pausa descontada. C9 literal `[nao verificado]`; mesmo o envelope de **733,5740** cabe em `720+240=960`. | `T=335,7264+337,7229=673,4493`, segunda parcela reconstruída pelas marcas e conferida por `11,2241542125×60` do `DiaPago` motor. `HE=0/0` por par frente a 660. `N=23:42:16.755918−22:00=102,2793/102,2793`. `B=673,4493−0`. A linha `oraculo` tem **0,224154 h** de HE50 e a linha `motor` tem zero. `x_saida_casos.txt:143–154` · `app/docs/LEIS.md:85–86,115` |
| **10 · col788** | Vínculo 1301, jornada **30/09** no anexo anterior. Os dois pares exibidos têm marcas em 01/10. Vão **74,0229**, de `04:46:16.201→06:00:17.574`. IDs, papéis, terceiro fechado, dia por par e veredito do vão `[nao verificado]`. O par longo de **1.018,0106** supera o teto de `480+240=720` se esse DNA governou o fecho. | Pela geometria e bases do anexo, `T=57,4258+1.018,0106=1.075,4363`. HE antiga do par longo `1.018,0106−(420+60)=538,0106`, `HE=120/418,0106`. `B=1.075,4363−538,0106=537,4258` para esses dois pares. `N` de geometria `57,4258+58,3035=115,7292`; legal **115,7292** com fator 1 ou **132,2620** com 8/7. Régua, partição, intra efetiva, C9 literal e rubricas do terceiro `[nao verificado]`. `x_casos_e_itens.md:19` · `app/docs/LEIS.md:79–86` · `x_saida_casos.txt:161` |
| **10 · col992** | Vínculo 1428, **16/10** no anexo anterior. Vão **1,2420**, de `18:57:56.560→18:59:11.078`. Os dois pares isolados cabem em 960. O possível envelope de **1.203,7110** ultrapassa 960. IDs, papéis, dia por par, veredito do vão e C9 `[nao verificado]`. | Bases `485,1560+656,3426=1.141,4986`, ambas abaixo de 660, `HE=0/0`. `B=1.141,4986` se o crédito for igual às bases. Geometria noturna bruta **420** até 05h ou `420+116,4977=536,4977` com prorrogação. Faltam a régua e a localização dos `717,3131−656,3426=60,9704` para fechar T e N efetivos. `x_casos_e_itens.md:20` · `app/docs/LEIS.md:85–86,117` · `x_saida_casos.txt:161` |

Nos seis históricos visíveis, o saldo do motor e o saldo do mensal gravado aparecem como **0 h**. Em col278 e col442, `dia_pago:[]` na sonda deixa a rubrica diária gravada sem medida. Em col788 e col992, faltam as seções `GRAVADO`, `JUIZ`, `REGUA`, `PAR`, `GRUPO`, `APURACAO` e `DECISAO`. A lista vazia de separações pelo teto nos juízos visíveis documenta a sonda de origem. O campo `c9` em si continua `[nao verificado]`. `x_saida_casos.txt:5,9,15,32,36,41,56,60,66,82,86–88,97,118,122,128,144,148,153,161`

### 4b. Transpostos e conta pela regra nova

A coluna **HE pura** reproduz a conta pedida no contrato sobre as bases do anexo anterior. A coluna **gabarito combinado** aplica a regra até onde os insumos permitem. Para todo caso, o resultado final exige `versao_he` e elegibilidade da fatia, par/dia/vínculo/papéis do juiz, membros do grupo, partição com instantes de base/cauda/recorte/pausa, C9, decisão aplicada, HE noturna por faixa e contribuição por par. A saída transposta visível tem esses campos ausentes ou incompletos. A conta de contribuição e o `saldo_banco_motor_h` publicado respondem perguntas diferentes. `x_casos_e_itens.md:26–41` · `x_saida_casos.txt:23–30,49–54,74–80,105–116,136–142,156–161` · `x_leis.txt:8,12` · `app/docs/PROMPTS.md:3668`

| Destino | HE pura, com o banco da mesma hipótese | Gabarito combinado até o limite do dado |
|---|---|---|
| **11 · col278 · 23/10** | `433,5444−420=13,5444`, **13,5444/0**, `B=420`. Arredondar as duas parcelas antes daria `132,7+300,9−420=13,6`. | Mesmas pontas, dia, vínculo e vão de **59,5901**. A sonda lê `nao` e publica T **433,5444**, N **72,2692/72,2692**, HE **0/0**. Pela regra nova, com esses dois trechos no mesmo grupo, a sobra de **13,5444** cai toda na parte noturna do segundo par e `B=420`. Teto **720** não sinaliza C9 para as pontas exibidas. Faltam grupo, partição e decisão aplicada da candidata. `x_saida_casos.txt:18–30` · `x_casos_e_itens.md:32` · `app/ponto/motor_calculo_v2.py:430–462` |
| **11 · col442 · 18/11** | `130,3181+659,2683−720=69,5864`, **69,5864/0**, `B=720`. | Juiz conserva os dois pares no dia, com vão **0,3932**, mas só `77280→77594` aparece financeiramente. A sonda mede `T=719,2683−3,7891=715,4792`, entrada efetiva às 17h30, intra **60**, `N=420/420`, `HE=0/0`, `B=715,4792` para essa linha. A decisão lida no dia é `null`. Se só essa base for creditada, ela fica abaixo de 720 e a HE por jornada também é zero. Os **60** da base anterior não aparecem como pausa descontada aqui. Falta o destino financeiro de `77139→77279` na porta elegível. Nenhuma geometria exibida supera **960**. `x_saida_casos.txt:44–54` · `x_casos_e_itens.md:33` · `app/docs/LEIS.md:82,117` |
| **11 · col570 · 24/10** | `1.430,5384−720=710,5384`, **120/590,5384**, `B=720`. | Dois pares, dia e vínculo conservados na sonda, vão **0,2907**, T **1.430,5384**, N **420/420** e decisão lida `null`. Se os dois forem o mesmo grupo com a partição exibida, valem as faixas e o banco ao lado. Se o juiz elegível fechar `79654→80327`, o envelope de **1.435,0002** supera **960** e cabe em `26×60=1.560`; fechado nesse cenário, é C9 e com pendência a HE automática do par é **0/0**. Faltam veredito elegível, grupo e fim da base para o split noturno. `x_saida_casos.txt:69–80` · `x_casos_e_itens.md:34` · `app/docs/PROMPTS.md:2852,3668` |
| **11 · col820 · 05/11** | `151,4412+660+0−660=151,4412`, **120/31,4412**, `B=660`. | Os juízos de 949 e 1380 reconhecem as pontas alvo. A saída julgada `91453` às 07:03:18.062 dá **288,5856** até o terceiro, que é de **06/11** no juiz e **05/11** no motor da sonda. O primeiro vão é **61,2579**. Só aparecem como fechados financeiros `90990→91453` e `91597→91718`, com `T=723,3010+69,0112`, `N=420/420`, decisão `null` e `HE=0/0` na sonda. Se esse for o grupo elegível e se mantiverem essas bases, `720+69,0112−(660+60)=69,0112` de HE50 e `B=792,3122−69,0112=723,3010`. O primeiro par paga se a publicação elegível lhe der crédito. Faltam a composição desse grupo e o veredito financeiro sobre sobreposição, primeiro par e cauda. Um eventual envelope dos dois primeiros mede **1.020,7602 > 960**, dentro de 26 h. `x_saida_casos.txt:100–116` · `x_casos_e_itens.md:35` · `app/docs/LEIS.md:119,155` |
| **11 · col876 · 15/11** | `668,3514+240−(660+27,9534)=220,3980`, **120/100,3980**, `B=687,9534`. | O juiz deu **15/11 e 16/11**, e o motor publicou **15/11 para os dois**. O vão **184,2307** separa os pares no juiz, com pausa interna **32,0466** no primeiro. A herança financeira observada junta o dia. Se a candidata conservar o grupo financeiro, a conta ao lado usa intra medida de `60−32,0466=27,9534`. `N=(115,7693+120)×(1;8/7)=235,7693/269,4506`. Nenhum dos dois pares excede **960**. A linha `nao` na lista de decisões de destino e `decisao_lida: [nao verificado]` no par exigem conferir qual foto entrou. `x_saida_casos.txt:131–142` · `x_casos_e_itens.md:36` · `app/docs/PROMPTS.md:2852` |
| **12 · col599 · 18/12** | `335,7264+337,7229−660=13,4493`, **13,4493/0**, `B=660`. | Destino e DNA confirmados no trecho disponível. Vão pelas marcas **60,1247**. Se conservados os mesmos dois pares e a partição de origem, `T=673,4493`, todo o excesso de **13,4493** fica depois das 22h, `N=102,2793/102,2793` **se** a régua de origem também valer no destino, e o teto **960** não sinaliza C9. Faltam `JUIZ`, `REGUA`, `PAR`, `GRUPO` e `DECISAO` do destino. `x_saida_casos.txt:148–151,156–161` · `x_casos_e_itens.md:37` |
| **12 · col788** | `1.075,4363−(420+60)=595,4363`, **120/475,4363**, `B=480`. | Se o juiz fechar o par longo com o DNA `14–22`, **1.018,0106 > 720** e **≤1.560**, portanto C9. Pendente, o par longo tem `HE=0/0` automática. Com os dois T do anexo creditados e sem outra HE, `B=1.075,4363`; `N` geométrico dos dois **115,7292** antes do fator. O vão **74,0229** por si só não resolve a composição. Faltam dia de destino, terceiro fechado, veredito, partição, régua e decisão. `x_casos_e_itens.md:19,38` · `app/docs/PROMPTS.md:2852,3668` · `x_saida_casos.txt:161` |
| **12 · col992** | `1.141,4986−(660+60)=421,4986`, **120/301,4986**, `B=720`. | Se o juiz conservar dois pares, ambos cabem no teto. Se fechar o envelope, **1.203,7110 > 960** e **≤1.560**, com C9 e `HE=0/0` automática no par pendente. O vão **1,2420** não resolve sozinho qual geometria o juiz publica. `N` bruto **420** ou **536,4977**. Faltam dia de destino, pares, partição dos **60,9704**, comprovação dos **60** de devolução ao limite, decisão, régua e B efetivo. `x_casos_e_itens.md:20,39` · `app/docs/PROMPTS.md:2852,3668` · `x_saida_casos.txt:161` |

## 2. Limites do motor

As linhas são pontos de intervenção no **hash lido**, inclusive âncoras de inserção para código que ainda não existe. A autorização geral é **“! motor LIVRE no escopo de cada obra”**, com juiz único, dia julgado e GUARDA proibida. O recorte mais recente é **“nos leitores do 12x36 atual desde 2026-11”**. Para HE, o `!` do adendo manda **“desconto do previsto uma vez por jornada; alcance pelo mecanismo existente”**, com horizonte na versão nova. Isso autoriza as parcelas abaixo. Os números de linha dos `!` de 10/12 pertencem à base ali indicada e não servem de coordenada na cópia atual. `app/docs/PROMPTS.md:3668–3669,3673,3675,3700,3837,3841` · `x_aval_b_2005.txt:1` · `x_leis.txt:12`

| Linhas em `app/ponto/motor_calculo_v2.py` | Alteração e frase que libera |
|---|---|
| **841, 3928, 3997–4007** | Receber e transportar a versão HE já resolvida pela fábrica. Exigir classe exata e ciclo 12x36, sem mexer na seleção de classe ou de feriado. **“VERSAO NOVA declarada em REGRA_VERSOES”** e **“so no 12x36 atual”**. `x_leis.txt:12` · `x_aval.txt:2` · `x_aval_b_2005.txt:1` |
| **970–985, 2599–2602** | Entregar a decisão pronta ao juiz existente e reutilizar o veredito da passagem. **“C9 pelo juiz do turno”**, **“nenhuma porta nova”**. `app/docs/PROMPTS.md:2852,3668,3675` |
| **1569–1592, 2521–2533, 2562, 2599** | Reusar o carregador para a foto P12 da passagem elegível, antes de qualquer juiz, incluindo a virada no serviço. Conservar `{}` como resposta e `None` como falha. **“A mesma resposta serve às fatias elegíveis”**, **“lista unica ao DP que ja existe”**. `x_casos_e_itens.md:54,56` · `x_leis.txt:1` · `app/ponto/services/fechamento.py:369–374` |
| **557–579, 650, 761–769, 2605–2609, 3033–3042** | Alimentar o adaptador elegível com o par julgado e transportar sua identidade e seus metadados onde a ata participa. **“C9 vem do juiz do turno”** e **“pausa da ATA sem teto”**. `app/docs/PROMPTS.md:2852,3675` · `x_aval_b_2005.txt:1` |
| **208–266, 281–285, 1976–1992, 2742–2745, 3053–3063, 3081–3101** | Completar a publicação interna de identidade, C9, base, cauda, recorte e pausa, pelos escritores existentes. Conservar a escrita conjunta dos minutos e do instante da base. **“cauda do turno que vira = trabalhado integral, 0 HE automatica, pendencia na Gestao”**. `app/docs/PROMPTS.md:3668,3675` |
| **2630–2636, 2660–2667, 2678–2691, 2707, 3107** | Associar por identidade no elegível, usar a saída julgada para o vão, confirmar troca pelos dois juízos e aplicar a borda estrita no ramo de herança de feriado exigido por C38. **“jornada nao atravessa troca de vinculo”**, **“no dia de feriado [...] intervalo menor que 6 h”**, **“qualquer linha [...] que le o dia do turno pela data civil”**. `app/docs/LEIS.md:119,155` · `app/docs/CORTES.md:666` · `app/docs/PROMPTS.md:3673` |
| **1837, 1860–1899, 1927–1948, 1965–1973** | Ler o dia e o marco julgados, medir a ponta uma vez e dar à cauda elegível a classificação contratada. Preservar a resposta da L-084. **“cauda [...] CONTA no trabalhado e no noturno”** e **“a 2a linha bruta [...] tirar”**. `app/docs/LEIS.md:117–119` · `app/docs/PROMPTS.md:3668,3675` |
| **82–121, 430–462, 1089–1147, 3101** | Calcular a união das janelas sobre os trechos creditados no elegível e publicar o split de cada faixa pela base e ponta autorizada. **“PROIBIDO [...] pagar 2x a noite creditada no dia seguinte”**. `app/docs/PROMPTS.md:2852` · `app/docs/LEIS.md:85–86` |
| **2783–2857** | Usar a publicação elegível nos trechos já fechados que o ramo de turno aberto credita. **“Depois de pausa fechada, a saida do turno e posicional”**. A necessidade de ampliar o fecho de dois abertos da raia segue `[nao verificado]`. `app/docs/LEIS.md:158` · `x_casos_e_itens.md:50` |
| **1994–2016, 3121–3124, 3147–3167, antes de 2859** | Consumir a retenção C9 também na dobra. No elegível, publicar HE por jornada e por par antes do DSR, com o limite existente e a faixa de 120 uma vez. O corpo de `_limite_com_suprimido`, **2018–2056**, é insumo. **“previsto descontado uma vez por jornada”** e **“0 HE automatica [...] tambem em dia de dobra”**. `x_leis.txt:12` · `app/docs/PROMPTS.md:3668` |

**Partes sem liberação para tocar no motor.**

- **501–554, 1000–1016, 2489–2516.** O comparador `turnos_via_autoridade`, a política geral de deduplicação e as receitas de cópia continuam servindo aos chamadores legados. Quando a identidade de marca sem PK precisar atravessar cópia elegível, transportá-la pelo juiz e pelo adaptador existentes, com prova por identidade. `app/ponto/turnos.py:1526–1544` · `app/ponto/adaptador_motor.py:36–80` · `x_casos_e_itens.md:74` · `app/docs/PROMPTS.md:2852,3675`
- **1017–1038, 1149–1355, 1479–1508, 2058–2086, 2265–2488 e corpo de DSR a partir de 2859.** O aval cobre o consumo das respostas no caminho elegível. Alterar fórmula de feriado, cadastro de intervalo, tolerância de pontualidade, diagnóstico ou regra de DSR é outro delta. Para intervalo e previsto, ler as medidas existentes. Para C9, fazer o consumidor ler a publicação antes de escrever. `x_aval.txt:2–3` · 

[truncado em 20000 de 37330 caracteres]

## 13/12 21:20 · sessao 32ba740e2a12 · FILA-LIVRE · sonda · origem=Code

RESUMO: achado | proximo: rodar a sonda na copia de ensaio | onde: x_sonda.py.txt:968

**1. COBPARC.** A sonda anterior usou a mudança de retenção como positivo e deixou a sensibilidade ao aval indeterminada. Esta conta a divergência entre os dois juízes, a presença na lista do DP e a mudança de retenção por colaborador-dia. As horas ausentes deixam em aberto o efeito da correção de cadastro. `x_sonda.py.txt:346–375` · `app/chamados/services/materializacao.py:60–87` · `app/ponto/turnos.py:2713–2734`

**3. RETRATADA.** A leitura atual do juiz mede exposição à reabertura. Para contar atos ocorridos, esta cruza a decisão com o carimbo e a trilha de retratação. A conversa guarda o dia civil e nasce sem o vínculo com a batida. Sem essa identidade no nascimento, a saída é lista ao DP. `x_sonda.py.txt:510–558` · `app/chamados/models.py:3331–3339,3402–3410,4258–4268` · `app/ponto/registro_batida.py:359–371`

**4. JUSTIFICATIVA.** A anterior marcou toda procedência como indeterminada, inclusive quando havia trilha. Esta cruza inclusão ou mudança de status no Admin com a última gravação, o carimbo de aprovação, a auditoria e os efeitos ainda visíveis. Sem trilha suficiente para atribuir a aprovação, a saída é lista ao DP e aviso para usar a aprovação existente. `x_sonda.py.txt:601–642` · `app/ponto/admin.py:18–22` · `app/ponto/services/justificativa.py:226–253`

A comparação usa as rubricas do TXT vigente e o devido calculado em memória. Ela mostra divergência mensal para os colaboradores do item. A atribuição da diferença a um dia ou ao item fica em aberto. Os totais novos e o tempo na cópia seguem **[nao verificado]**. `app/folha/export.py:668–706,802–858` · `app/folha/services/vigia_txt.py:120–196` · `app/ponto/services/fechamento.py:627–651`

```python
import sys

sys.dont_write_bytecode = True

import json
import logging
import re
import signal
from collections import Counter, defaultdict
from contextlib import ExitStack, contextmanager, redirect_stderr, redirect_stdout
from dataclasses import dataclass
from datetime import timedelta
from functools import lru_cache
from time import monotonic
from unittest.mock import patch

from django.db import DatabaseError, connection, connections, transaction
from django.db.models import Q
from django.utils import timezone
from django.utils.dateparse import parse_datetime

NV = "[nao verificado]"
EMPRESAS = (2, 3, 4)
MESES = (10, 11, 12)
ANO = 2026
AGORA = timezone.now()
HOJE = timezone.localdate(AGORA)
LIMITE = monotonic() + 1170
ITENS = {
    1: "COBPARC-AUSENCIA-CALA-DOIS-JUIZES",
    3: "RETRATADA-CONVERSA-E-REABRIR",
    4: "JUSTIFICATIVA-ADMIN-FORA-DA-PORTA",
}


class Falha(BaseException):
    pass


class Descarte:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def guardar_sql(executar, sql, params, many, contexto):
    # x_sonda.py.txt:80–100
    if contexto["connection"].alias != connection.alias:
        raise Falha("outra_conexao")
    if many or not re.match(r"^\s*(SELECT|WITH|SHOW|SAVEPOINT|RELEASE|ROLLBACK)\b", sql, re.I):
        raise Falha("comando_sql_recusado")
    if re.search(r"\bFOR\s+(?:NO\s+KEY\s+)?UPDATE\b|\bFOR\s+(?:KEY\s+)?SHARE\b", sql, re.I):
        raise Falha("trava_de_linha_recusada")
    try:
        return executar(sql, params, many, contexto)
    except DatabaseError as erro:
        causa = erro.__cause__
        estado = getattr(causa, "sqlstate", None) or getattr(causa, "pgcode", None)
        raise Falha({
            "57014": "prazo_sql",
            "25006": "postgresql_recusou_escrita",
            "42P01": "relacao_ausente",
            "42703": "coluna_ausente",
        }.get(estado, "falha_sql")) from erro


def expirou(*_):
    raise Falha("prazo_da_etapa")


@contextmanager
def prazo(segundos):
    restante = min(segundos, LIMITE - monotonic())
    if restante <= 0:
        expirou()
    anterior = signal.signal(signal.SIGALRM, expirou)
    try:
        signal.setitimer(signal.ITIMER_REAL, restante)
        yield
    finally:
        signal.setitimer(signal.ITIMER_REAL, 0)
        signal.signal(signal.SIGALRM, anterior)


@lru_cache(maxsize=1)
def usuario_sistema_lido():
    from django.contrib.auth.models import User

    return User.objects.only("pk").get(username="sistema")


def falha_interna(logger, operacao, erro, **_):
    if (logger, operacao) != ("chamados.materializacao", "tipo_marco_divergente"):
        raise Falha("leitor_registrou_falha_interna") from erro


def motivo_erro(erro):
    return str(erro) if isinstance(erro, Falha) else type(erro).__name__


@dataclass
class Linha:
    cid: int
    dia: object
    leitura: str
    efeito: bool = False
    lacuna: str = ""
    comparar: bool = False


class Medida:
    def __init__(self):
        self.empresas = {}
        self.janelas = {}
        self.linhas = defaultdict(list)
        self.erros = {}
        self.dinheiro = {}

    def marcar(self, item, colab, dia, leitura, **estado):
        for mes in MESES if dia is not None else (None,):
            janela = self.janelas.get((colab.empresa_id, mes))
            if dia is None or (janela and janela[0] <= dia <= janela[1]):
                linha = Linha(colab.pk, dia, leitura, **estado)
                self.linhas[item, colab.empresa_id, mes].append(linha)
                return linha
        return None

    def envelope(self):
        return min(i for i, _ in self.janelas.values()), max(f for _, f in self.janelas.values())


def cobparc(s):
    from chamados import juizes
    from chamados.catalogo.modulos import CALADOS_POR_ISENCAO
    from chamados.catalogo.motor import COBRANCA
    from chamados.models import ChamadoColaborador
    from chamados.services import disputa_emissao as de, pergunta_no_app as app
    from colaboradores.models import Colaborador
    from ponto import turnos as t
    from ponto.models import Ausencia
    from ponto.services.cartorio import parcial_so_lista

    ini, fim = s.envelope()
    borda = ini - timedelta(days=1)
    ausencias = t._pelo_efeito(
        Ausencia.objects.filter(colaborador__empresa_id__in=s.empresas), "cobranca",
    ).filter(t._q_cobertura(ini, fim)).order_by().values("colaborador_id")
    colabs = Colaborador.objects.filter(pk__in=ausencias).select_related("empresa").in_bulk()
    carga = t.CargaDaJanela(colabs.values(), borda, fim)
    coberturas = {cid: carga.cobertura(c, "cobranca") for cid, c in colabs.items()}
    entradas = []
    for cid, dias in coberturas.items():
        for dia, ausencia in dias.items():
            linha = s.marcar(1, colabs[cid], dia, "dia_coberto", lacuna="leitura_interrompida")
            if linha is not None:
                entradas.append((colabs[cid], dia, ausencia, linha))

    chamados = defaultdict(list)
    for ch in ChamadoColaborador.objects.filter(
        colaborador_id__in=colabs, colaborador__situacao="ativo",
        status_local__in=COBRANCA, modulo_origem__in=CALADOS_POR_ISENCAO,
    ).select_related("celula"):
        ch.colaborador = colabs[ch.colaborador_id]
        chamados[ch.colaborador_id, app._dia(ch)].append(ch)

    ausencia_real = t.ausencia_cobre
    celula_real = juizes.celula_do_dia_agora

    def ausencia_lida(c, dia, *, para):
        if para == "cobranca" and c.pk in coberturas and borda <= dia <= fim:
            return coberturas[c.pk].get(dia)
        return ausencia_real(c, dia, para=para)

    def celula_lida(c, dia):
        if c.pk in colabs and borda <= dia <= fim:
            return juizes.celula_deste_julgamento(carga.celula(c.pk, dia))
        return celula_real(c, dia)

    def somente_inteira(c, dia):
        a = ausencia_lida(c, dia, para="cobranca")
        return a is not None and t.ausencia_explica_o_dia_inteiro(a)

    @lru_cache(maxsize=None)
    def no_app(cid):
        vivas = list(app.perguntas_do_app(colabs[cid], em_lote=True, agora=AGORA))
        return {p.chamado_destino_id for p in vivas}, vivas

    with patch.object(t, "ausencia_cobre", ausencia_lida), \
            patch.object(juizes, "celula_do_dia_agora", celula_lida):
        for c, dia, ausencia, linha in entradas:
            if not de._coberto_por_ausencia(c, dia) or somente_inteira(c, dia):
                linha.lacuna = ""
                continue
            linha.comparar = True
            furo = juizes._celula_furada(c, dia.isoformat())
            cel = celula_lida(c, dia)
            lista = cel is not None and parcial_so_lista(c.pk, dia, cel.ata, cel.julgada_em, AGORA)
            linha.leitura = (
                ("juizes_divergem" if furo is True else
                 "juiz_do_furo_sem_resposta" if furo is None else "juiz_do_furo_cala")
                + ("_na_lista_dp" if lista else "_fora_da_lista_dp")
            )
            for ch in chamados[c.pk, dia]:
                destinos, vivas = no_app(c.pk)
                antes = app.retencao(ch, destinos, vivas, HOJE)
                with patch.object(de, "_coberto_por_ausencia", somente_inteira):
                    depois = app.retencao(ch, destinos, vivas, HOJE)
                linha.efeito |= antes != depois
            linha.lacuna = (
                "sem_resposta_do_furo_e_sem_periodo_cadastrado" if furo is None
                else "efeito_de_completar_o_periodo_sem_horas_cadastradas"
            )


def marca_de_trilha(valor):
    if valor is None:
        return None
    try:
        marca = parse_datetime(valor) if isinstance(valor, str) else None
    except ValueError:
        marca = None
    if marca is None:
        return NV
    return timezone.make_aware(marca) if timezone.is_naive(marca) else marca


def retratada_no_ato(ato, batida, trilha):
    # app/ponto/registro_batida.py:350–371,389–403
    cedo, tarde = sorted((ato.ato_em, ato.entrada_em))
    if any(cedo <= instante <= tarde for instante, _ in trilha):
        return None
    anteriores = [marca for instante, marca in trilha if instante < cedo]
    posteriores = [marca for instante, marca in trilha if instante > tarde]
    atual = batida.retratada_em
    if anteriores:
        marca = anteriores[-1]
        if marca == NV or (not posteriores and atual != marca):
            return None
        return False if marca is None else True if marca < cedo else None
    return True if not posteriores and atual is not None and atual < cedo else None


def retratada(s):
    from chamados.catalogo.motivos import FAMILIA_BATIDA, motivos_da_familia
    from chamados.juizes import pergunta_sem_lastro_ou_viva, q_respondida_com_texto
    from chamados.models import BatidaRetratadaNaoEFato, DecisaoPergunta, EpisodioSemDiaDoTurno, PerguntaDisputa
    from chamados.services.fio import recusa_batida_retratada
    from core.models import LogAuditoria
    from ponto.turnos import batidas_apuraveis

    ini, fim = s.envelope()
    base = PerguntaDisputa.objects.filter(disputa__colaborador__empresa_id__in=s.empresas)
    dias = Q(data_evento__range=(ini, fim)) | Q(data_evento__isnull=True)
    conversas = base.filter(dias, conversa=True, motivo__in=motivos_da_familia(FAMILIA_BATIDA))
    for p in conversas.select_related("disputa__colaborador"):
        s.marcar(3, p.disputa.colaborador, p.data_evento, "conversa",
                 lacuna="sem_episodio_no_nascimento")

    com_batida = base.filter(conversa=False, batida_origem__isnull=False)
    atuais = com_batida.filter(dias).exclude(
        batida_origem_id__in=batidas_apuraveis(None).order_by().values("pk"),
    )
    carregadas = list(atuais.select_related(
        "disputa__colaborador__empresa", "disputa__chamado__celula",
        "chamado_destino__celula", "celula", "batida_origem",
    ).prefetch_related("decisoes"))
    respondidas = set(atuais.filter(q_respondida_com_texto()).values_list("pk", flat=True))
    pendentes = []
    for p in carregadas:
        linha = s.marcar(3, p.disputa.colaborador, p.data_evento, "correcao_atual",
                         lacuna="leitura_interrompida")
        if linha is not None:
            pendentes.append((p, linha))

    memo = {}
    for p, linha in pendentes:
        try:
            recusa_batida_retratada(p, memo)
        except BatidaRetratadaNaoEFato:
            # Componentes do juiz de seleção e da exclusão terminal da porta.
            elegivel = (not p.fora_do_fato() and p.pk in respondidas
                        and pergunta_sem_lastro_ou_viva(p))
            linha.leitura = "correcao_elegivel_hoje" if elegivel else "correcao_barrada_hoje"
            linha.comparar = elegivel
            linha.lacuna = "dia_do_fato_ausente" if linha.dia is None else ""
        except EpisodioSemDiaDoTurno:
            linha.lacuna = "origem_ou_turno_sem_resposta"
        else:
            linha.lacuna = "origem_fora_da_apuracao_sem_recusa_confirmada"

    atos = DecisaoPergunta.objects.filter(
        ato__in=DecisaoPergunta.ATOS_COM_FOTO, pergunta__in=com_batida.order_by(),
    ).filter(
        Q(pergunta__data_evento__range=(ini, fim))
        | Q(pergunta__data_evento__isnull=True, entrada_em__date__range=(ini, fim)),
    ).select_related("pergunta__disputa__colaborador", "pergunta__batida_origem")
    fotos = []
    for ato in atos:
        if DecisaoPergunta.es_da_ressuscitacao(ato):
            continue
        p = ato.pergunta
        linha = s.marcar(3, p.disputa.colaborador, p.data_evento, "ato_de_correcao",
                         lacuna="leitura_interrompida")
        if linha is not None:
            fotos.append((ato, p.batida_origem, linha))

    trilha = defaultdict(list)
    for bid, instante, depois in LogAuditoria.objects.filter(
        modelo="Batida", objeto_id__in={b.pk for _, b, _ in fotos},
        valor_depois__has_key="retratada_em",
    ).order_by("criado_em", "pk").values_list("objeto_id", "criado_em", "valor_depois"):
        trilha[bid].append((instante, marca_de_trilha(depois["retratada_em"])))

    for ato, batida, linha in fotos:
        if batida.colaborador_id != linha.cid:
            linha.lacuna = "batida_de_outro_colaborador"
        elif ato.entrada_origem != DecisaoPergunta.ATO_NOVO:
            linha.lacuna = "ato_de_estoque_sem_prova_do_instante"
        else:
            estado = retratada_no_ato(ato, batida, trilha[batida.pk])
            linha.efeito = estado is True
            linha.leitura = {True: "ato_em_retratada", False: "ato_em_batida_ativa",
                             None: "ato_sem_estado_historico_comprovado"}[estado]
            linha.lacuna = ("estado_da_batida_no_ato_indeterminado" if estado is None
                            else "dia_do_fato_ausente" if linha.dia is None else "")


def mudou_status(mensagem):
    try:
        partes = json.loads(mensagem)
    except (TypeError, ValueError):
        return False
    return isinstance(partes, list) and any(
        str(campo).strip().casefold() == "status"
        for parte in partes if isinstance(parte, dict)
        for campo in (parte.get("changed") or {}).get("fields", ())
    )


def justificativa(s):
    from django.contrib.admin.models import ADDITION, CHANGE, LogEntry
    from chamados.catalogo.motor import VIVOS
    from chamados.reconciliador import no_ato_de_aprovar, retencao_da_retratacao
    from core.models import LogAuditoria
    from ponto.models import FechamentoMensal, Justificativa
    from ponto.services.fechamento import competencia_do_fato, invalidar_fechamento

    entradas = []
    for j in Justificativa.objects.filter(
        colaborador__empresa_id__in=s.empresas, status="aprovada", data_turno__range=s.envelope(),
    ).select_related("colaborador__empresa", "chamado_origem__justificativa_relacionada"):
        linha = s.marcar(4, j.colaborador, j.data_turno, "justificativa_aprovada",
                         lacuna="leitura_interrompida")
        if linha is not None:
            entradas.append((j, linha))

    ids = {j.pk for j, _ in entradas}
    admin = {}
    for oid, quando, acao, mensagem in LogEntry.objects.filter(
        content_type__app_label="ponto", content_type__model="justificativa",
        object_id__in=[str(pk) for pk in ids], action_flag__in=(ADDITION, CHANGE),
    ).order_by("action_time", "pk").values_list("object_id", "action_time", "action_flag", "change_message"):
        if acao == ADDITION or mudou_status(mensagem):
            admin[int(oid)] = quando
    porta = dict(LogAuditoria.objects.filter(
        Q(acao="aprovar", valor_depois__status="aprovada") | Q(acao="mat_saida_retro"),
        modelo="Justificativa", objeto_id__in=ids,
    ).order_by("criado_em", "pk").values_list("objeto_id", "criado_em"))
    lavras = {
        (cid, mes): carimbo
        for cid, mes, carimbo in FechamentoMensal.objects.filter(
            colaborador_id__in={r.cid for _, r in entradas}, mes__in=MESES, ano=ANO,
            derivado_em__isnull=False,
        ).values_list("colaborador_id", "mes", "derivado_em")
    }
    for j, linha in entradas:
        log_admin, log_porta = admin.get(j.pk), porta.get(j.pk)
        if log_porta and j.aprovada_em and j.aprovada_em <= j.atualizado_em <= log_porta:
            if not log_admin or log_admin < j.aprovada_em:
                linha.leitura, linha.lacuna = "aprovacao_com_trilha_da_porta", ""
                continue
        if not (log_admin and j.atualizado_em <= log_admin
                and (log_porta is None or log_porta < j.atualizado_em)
                and (j.aprovada_em is None or j.aprovada_em < j.atualizado_em)):
            linha.lacuna = "status_aprovado_sem_prova_da_gravacao_no_admin"
            if j.aprovada_em is None:
                linha.leitura = "aprovada_sem_carimbo_de_aprovacao"
            continue

        linha.leitura, linha.comparar = "aprovacao_atribuivel_ao_admin", True
        c = j.colaborador
        mes, _ = competencia_do_fato(c, j.data_turno)
        carimbo = lavras.get((c.pk, mes))
        if carimbo and carimbo < j.atualizado_em and invalidar_fechamento(
            c, j.data_turno, motivo="sonda", somente_leitura=True,
        ):
            linha.efeito = True
            linha.leitura += "_com_lavra_anterior"
        ch = j.chamado_origem
        linha.lacuna = ""
        if ch is not None and ch.status_local in VIVOS:
            ch.colaborador = c
            with no_ato_de_aprovar(j.pk):
                if retencao_da_retratacao(ch, via_reconciliar=True, agora=AGORA):
                    linha.leitura += "_origem_retida"
                elif ch.reconciliaria(agora=AGORA):
                    linha.leitura += "_origem_passaria_no_reconciliar"
                    linha.lacuna = "fecho_da_origem_depende_da_cerca_do_ato"


def comparar_txt(empresa, mes, vigente, ids, codigos, donos):
    from folha.export import (
        agregar_export_dominio, classificar_export, hash_do_txt,
        montar_linhas_export, validar_layout_dominio,
    )
    from folha.services.vigia_txt import diff_de_linhas
    from ponto.services.fechamento import recalcular_fechamento_mes

    antigas = vigente.conteudo.splitlines()
    if (not antigas or len(antigas) != vigente.total_linhas
            or hash_do_txt(vigente.conteudo) != vigente.hash_sha256
            or validar_layout_dominio(antigas)):
        return {cid: "txt_vigente_sem_copia_fiel_comparavel" for cid in ids}

    devidos = recalcular_fechamento_mes(
        mes, ANO, empresa_id=empresa.pk, colaborador_ids=sorted(ids),
        somente_leitura=True, calcular_devido=True, retornar_objeto=True, agora=AGORA,
    )
    fechs = list(devidos.values())
    itens = classificar_export(empresa, mes, ANO, fechamentos=fechs)
    novas, _ = montar_linhas_export(empresa, mes, ANO, itens=itens, fechamentos=fechs)
    if validar_layout_dominio(novas):
        return {cid: "layout_do_devido_sem_validacao" for cid in ids}

    diff = diff_de_linhas(vigente.conteudo, novas, itens=itens)
    mudou = {r["matricula"] for r in diff["valor_moveu"]}
    ambos = agregar_export_dominio(antigas).keys() & agregar_export_dominio(novas).keys()
    resultado = {}
    for cid in ids:
        codigo = codigos.get((e

[truncado em 20000 de 27783 caracteres]

## 13/12 21:09 · sessao c52422ba49b2 · DP-LOTE-SEM-TRAVA · construtor · origem=Code

RESUMO: achado 2 | proximo: Code verificar base, cura e mutantes no PostgreSQL | onde: app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:534

O admin toma a ordem global antes de incluir, editar ou registrar a exclusão de uma Justificativa. Na troca de colaborador, trava os dois donos na mesma chamada. Se o dono mudar durante a espera, desfaz o savepoint e refaz a aquisição. A exclusão em massa abre uma transação para o log e a remoção. A leitura anterior à porta é um `SELECT` comum. A lista segue sem edição direta. `app/ponto/admin.py:23` · `app/ponto/admin.py:28` · `app/ponto/admin.py:42` · `app/ponto/admin.py:48` · `app/ponto/admin.py:60`

O emissor decide o silêncio, preenche os previstos e calcula destinatário, título, corpo e URL na chamada. Web Push e FCM saem em `transaction.on_commit(..., robust=True)`, com execução imediata em autocommit e registro de falhas preservado. `app/chamados/services/disputa_emissao.py:1913` · `app/chamados/services/disputa_emissao.py:1926` · `app/chamados/services/disputa_emissao.py:1955`

### REDs e mutantes

| Patch em `app/mutantes_c8/` | Asserção que deve cair na base e no mutante indicado |
|---|---|
| `01-sem-trava-admin.patch` remove a chamada à porta de trava. | As duas corridas POST × admin exigem que `pg_blocking_pids()` mostre espera no `FOR NO KEY UPDATE` do Colaborador. Inclusão, troca de dono e ambas as exclusões exigem a trava antes da primeira escrita. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:75` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:299` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:534` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:554` |
| `02-trava-admin-depois-da-escrita.patch` move a trava do formulário para depois do `save_model`. | As duas corridas perdem a espera exigida no Colaborador. Inclusão e troca de dono falham na primeira escrita. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:299` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:554` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:570` |
| `03-web-push-na-hora.patch` antecipa o Web Push. `04-fcm-na-hora.patch` antecipa o FCM. | O teste com sinal e emissor reais exige zero avisos após desfazer a lavra. Na base ficam os dois canais, e cada mutante deixa o seu. A confirmação exige exatamente um aviso por canal depois do commit. `app/ponto/tests/test_dp_lote_api_e_push.py:145` · `app/ponto/tests/test_dp_lote_api_e_push.py:158` · `app/ponto/tests/test_dp_lote_api_e_push.py:172` |
| `05-silencio-no-commit.patch` adia a leitura do silêncio e a coleta dos previstos. | O teste exige a previsão preenchida ainda na chamada silenciada, onde o mutante deixa a lista vazia. Na base cai a asserção seguinte, pois a chamada sem silêncio já enviou antes do commit. `app/ponto/tests/test_dp_lote_api_e_push.py:177` · `app/ponto/tests/test_dp_lote_api_e_push.py:187` · `app/ponto/tests/test_dp_lote_api_e_push.py:190` |

O teste de supervisão conserva suas asserções. O auxiliar das corridas também registra erros SQL da primeira conexão, e os dois testes novos exigem que o dia tenha sido julgado. `app/ponto/tests/test_dp_lote_api_e_push.py:75` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:308` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:532`

**D6.** A busca estática encontrou zero ajustes externos confirmados. A re-cobrança testa um envio próprio, o teste da porta observa a chamada ao emissor e o dry run exige zero envios. `app/chamados/tests/test_recobrar_questionario.py:101` · `app/chamados/services/disputa_emissao.py:1882` · `app/chamados/tests/test_porta_disputa_emissao.py:226` · `app/chamados/tests/test_e4_backfill.py:131`

Os cinco patches passaram em `git apply --check` na raiz. A suíte existente sem banco passou com 51 testes. Com transação simulada, a base enviou os dois avisos imediatamente, os mutantes 03 e 04 anteciparam seus respectivos canais e o 05 deixou a previsão vazia na chamada. Corridas reais, primeira asserção executada de cada RED e resultado dos cinco mutantes no PostgreSQL **[nao verificado]**. `app/mutantes_c8/01-sem-trava-admin.patch:1` · `app/chamados/tests/test_e4b_classe_e_memoria.py:3` · `app/ponto/tests/test_dp_lote_api_e_push.py:145`

## 13/12 21:07 · sessao 834f4c75df46 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda corrigida na copia de ensaio | onde: x_sonda.py.txt:73

Na cópia, `marca` recebe objetos `Batida` no lote e nas pontas do juiz. A chave disponível é `pk`. As pausas seguem outro contrato, com pares de `datetime`, e têm serialização própria. `app/ponto/turnos.py:3025` · `app/ponto/turnos.py:319` · `app/ponto/turnos.py:528` · `app/ponto/turnos.py:796`

A versão de HE, os grupos e a partição recebem `[nao verificado]` porque os contratos da cópia não expõem essas informações. O `FIM` conta os casos que completaram as duas fases. A reexecução dos oito casos está `[nao verificado]`. `app/ponto/motor_calculo_v2.py:208` · `app/ponto/motor_calculo_v2.py:2518` · `app/ponto/services/fechamento.py:413`

```python
import json
import logging
import re
import sys
from contextlib import contextmanager, redirect_stderr, redirect_stdout
from copy import copy
from datetime import date, datetime, time, timedelta
from decimal import Decimal
from io import StringIO
from unittest.mock import patch

from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone

from colaboradores.models import Colaborador
from core import feriados, regua_cct
from escala import alimentacao
from escala.models import CelulaDia, EscalaColaborador, TipoEscala
from escala.utils import intervalo_declarado_do_dia, minutos_previstos_do_dia
from ponto import turnos
from ponto.calculador.nucleo import periodos_do_resultado
from ponto.janelas import janela_atual, janela_fechamento
from ponto.models import Batida, DecisaoHE, DiaPago, FechamentoMensal
from ponto.motor_calculo_v2 import MotorBase, MotorComercial, MotorTurnoPartido, localizar
from ponto.services.dia_pago import CAMPOS
from ponto.services.fechamento import (
    MARCOS,
    apurar_por_fatia,
    marcos_da_competencia,
    recalcular_fechamento_mes,
)

ALVO = (
    (278, 2, 8, "2026-07-24"),
    (442, 2, 8, "2026-08-19"),
    (570, 2, 9, "2026-08-22"),
    (820, 2, 9, "2026-09-03"),
    (876, 3, 9, "2026-09-13"),
    (599, 2, 10, "2026-10-16"),
    (788, 2, 10, "2026-09-30"),
    (992, 2, 10, "2026-10-16"),
)
ANO = 2026
UM = timedelta(days=1)
PAD = 3 * UM
EC820 = {949, 1380}
NAO_VERIFICADO = "[nao verificado]"
TIPOS = {"E", "S"}
PAPEIS_ATA = {"E", "S", "Ei", "Si", "X", "Xi"}
DECISOES = {DecisaoHE.AUTORIZADO, DecisaoHE.NAO}
ORIGENS_DECISAO = {DecisaoHE.ORIGEM_ADMIN, DecisaoHE.ORIGEM_SISTEMA}
CICLOS = {valor for valor, _ in TipoEscala.CICLO_CHOICES}
STATUS_MENSAL = {valor for valor, _ in FechamentoMensal.STATUS_CHOICES}
CODIGOS_CALCULAR_MES = {
    MotorBase.calcular_mes.__code__,
    MotorComercial.calcular_mes.__code__,
    MotorTurnoPartido.calcular_mes.__code__,
}
CARIMBO = re.compile(
    r"(?:relogio|legais|semanal_44|\?)"
    r"\|p5h=[01?]\|hr=[01?]\|fd=[01?]"
)
HORA_DNA = re.compile(r"(?:[01][0-9]|2[0-3]):[0-5][0-9](?::[0-5][0-9])?")


def codigo(valor, permitidos):
    return valor if isinstance(valor, str) and valor in permitidos else None


def valor_json(valor):
    if isinstance(valor, datetime):
        if timezone.is_aware(valor):
            valor = timezone.localtime(valor)
        return valor.isoformat()
    if isinstance(valor, (date, time)):
        return valor.isoformat()
    if isinstance(valor, Decimal):
        return float(valor)
    raise TypeError(type(valor).__name__)


def marca(batida: Batida | None):
    # O lote e as pontas do juiz carregam Batida. app/ponto/turnos.py:319,3025
    if batida is None:
        return None
    return {"id": batida.pk, "instante": batida.timestamp}


def ids_por_instante(batidas):
    indice = {}
    for batida in batidas:
        indice.setdefault(localizar(batida.timestamp), set()).add(batida.pk)
    return indice


def id_da_ponta(instante, indice):
    if instante is None:
        return None
    ids = indice.get(localizar(instante), ())
    return next(iter(ids)) if len(ids) == 1 else NAO_VERIFICADO


def marca_da_pausa(instante: datetime, indice):
    # O leitor de pausas devolve os instantes das marcas. app/ponto/turnos.py:528,796,866
    return {"id": id_da_ponta(instante, indice), "instante": instante}


def dias(de, ate):
    return (de + i * UM for i in range((ate - de).days + 1))


def lote_do_caso(colab, dia):
    de = timezone.make_aware(datetime.combine(dia - UM, time.min))
    ate = timezone.make_aware(datetime.combine(dia + UM, time.max))
    return list(turnos.batidas_apuraveis(colab, de, ate).order_by("timestamp", "pk"))


def batidas_publicadas(lote):
    return [
        dict(marca(b), pk=b.pk, tipo=codigo(b.tipo, TIPOS), intervalo=b.is_intervalo)
        for b in lote
    ]


def cadastro(colab, de, ate):
    celulas = alimentacao.celulas_do_periodo([colab.pk], de, ate)
    geradoras = {c.escala_geradora_id for c in celulas.values() if c.escala_geradora_id}
    incluir = EC820 if colab.pk == 820 else set()
    escalas = alimentacao.escalas_do_periodo(colab.pk, de, ate, mais=geradoras | incluir)
    # Os leitores do previsto e do intervalo pedem todos os vínculos. app/escala/utils.py:2303,2358,2391
    todos = list(
        EscalaColaborador.objects.filter(colaborador_id=colab.pk)
        .select_related("tipo_escala", "posto")
        .order_by("-ativa", "-data_inicio", "pk")
    )
    return celulas, sorted(escalas, key=lambda e: e.data_inicio), todos


def hora_do_dna(valor):
    if valor is None:
        return None
    if isinstance(valor, str) and HORA_DNA.fullmatch(valor):
        return valor
    return NAO_VERIFICADO


def dna_do_dia(colab, dia, celulas, escalas, folgas=None):
    cel = celulas.get((colab.pk, dia))
    dna = (cel.dna or {}) if cel is not None else {}
    dono = alimentacao.vinculo_do_dia(colab.pk, dia, escalas, celulas=celulas)
    marcos = dna.get("marcos") or {}
    versao = dna.get("dna_versao")
    livre = dna.get("intervalo_livre")
    return dict(
        dia=dia,
        celula=cel.pk if cel is not None else None,
        trabalha=cel.trabalha if cel is not None else None,
        geradora=cel.escala_geradora_id if cel is not None else None,
        vinculo=dono.pk if dono is not None else None,
        dna_versao=versao if versao is None or type(versao) is int else NAO_VERIFICADO,
        dna_intervalo_livre=livre if livre is None or type(livre) is bool else NAO_VERIFICADO,
        dna_marcos={k: hora_do_dna(marcos.get(k)) for _, k in CelulaDia.chaves_do_turno()},
        previsto=minutos_previstos_do_dia(
            colab, dia, celulas=celulas, folgas=folgas, escalas=escalas,
        ),
        intervalo_declarado=intervalo_declarado_do_dia(
            colab, dia, celulas=celulas, folgas=folgas, escalas=escalas,
        ),
        cadastros=[
            dict(
                vinculo=ec.pk,
                tipo_escala=ec.tipo_escala_id,
                ciclo=codigo(ec.tipo_escala.tipo_ciclo, CICLOS),
                vigencia=[ec.data_inicio, ec.data_fim],
                cobre=alimentacao.vinculo_cobre_a_data(ec, dia),
                marcos_hi_hf_hii_hfi=ec.marcos_do_dia(dia, celulas=celulas),
            )
            for ec in escalas
            if (colab.pk == 820 and ec.pk in EC820)
            or alimentacao.vinculo_cobre_a_data(ec, dia)
        ],
    )


def linha_financeira(obj, extras=()):
    if obj is None:
        return None
    return {k: getattr(obj, k) for k in ("pk", *CAMPOS, *extras)}


def gravado(colab, mes, dia):
    consulta = DiaPago.objects.filter(colaborador_id=colab.pk, mes=mes, ano=ANO)
    consulta = consulta.filter(Q(data=dia, tipo=DiaPago.TIPO_DIA) | Q(tipo=DiaPago.TIPO_AJUSTE))
    linhas = [
        dict(
            linha_financeira(linha, ("data", "lavrado_em", "furo_apurado")),
            tipo=codigo(linha.tipo, {DiaPago.TIPO_DIA, DiaPago.TIPO_AJUSTE}),
            versao=codigo(linha.versao, {"motor", "oraculo"}),
            versao_motor=linha.versao_motor if CARIMBO.fullmatch(linha.versao_motor or "") else None,
        )
        for linha in consulta.order_by("tipo", "versao", "pk")
    ]
    mensal = FechamentoMensal.objects.filter(
        colaborador_id=colab.pk, mes=mes, ano=ANO,
    ).first()
    valor = linha_financeira(
        mensal,
        ("horas_extras", "turnos_abertos", "semanas_dsr_ok",
         "semanas_dsr_perdido", "derivado_em", "atualizado_em"),
    )
    if valor is not None:
        valor["status"] = codigo(mensal.status, STATUS_MENSAL)
    marcos = marcos_da_competencia(colab.empresa_id, mes, ANO)
    return dict(dia_pago=linhas, mensal=valor, marcos_competencia={k: marcos[k] for k in MARCOS})


def decisoes_vigentes(colab, de, ate):
    qs = DecisaoHE.objects.vigentes().filter(colaborador_id=colab.pk, data__range=(de, ate))
    return [
        dict(
            pk=d.pk, dia=d.data, estado=codigo(d.estado, DECISOES),
            origem=codigo(d.origem, ORIGENS_DECISAO), minutos=d.minutos_na_decisao,
            decidida_em=d.decidida_em, atualizada_em=d.atualizada_em,
        )
        for d in qs.order_by("data", "pk")
    ]


class Observacao:
    def __init__(self):
        self.juizos = []
        self.fatias = []
        self.reguas = {}
        self.convencoes = {}
        self.apuracao = None

    def perfil(self, frame, evento, retorno):
        if evento != "return":
            return
        codigo_frame = frame.f_code
        pai = frame.f_back

        if codigo_frame is regua_cct.get_motor_cct.__code__:
            # O caminho CLT pode retornar de regua_para antes de consultar sindicato.
            # app/core/regua_cct.py:350,362,428
            convencao = self.convencoes.pop(id(frame), None)
            if retorno is not None:
                locais = frame.f_locals
                self.reguas[retorno] = (locais["competencia"], bool(locais["ativa"]), convencao)
            return

        if retorno is None:
            return

        codigo_pai = pai.f_code if pai is not None else None
        if codigo_frame is regua_cct.regua_para.__code__:
            if codigo_pai is regua_cct.get_motor_cct.__code__:
                sind = frame.f_locals.get("sind")
                self.convencoes[id(pai)] = sind.pk if sind is not None else None
        elif codigo_frame is MotorBase._turnos_do_juiz.__code__:
            locais = frame.f_locals
            modo = {
                apurar_por_fatia.__code__: 1,
                perguntar_820.__code__: 2,
            }.get(codigo_pai, 0)
            self.juizos.append((
                locais["self"], locais["escala_colaborador"], locais["data_ini"],
                locais["data_fim"], retorno, modo,
            ))
        elif codigo_pai is apurar_por_fatia.__code__ and codigo_frame in CODIGOS_CALCULAR_MES:
            # Captura o retorno direto da fatia, incluindo os ajustes dos overrides.
            # app/ponto/services/fechamento.py:413
            locais = frame.f_locals
            self.fatias.append((
                locais["self"], locais["escala_colaborador"], locais["data_ini"],
                locais["data_fim"], retorno, ids_por_instante(pai.f_locals["batidas_fatia"]),
            ))
        elif codigo_frame is apurar_por_fatia.__code__:
            self.apuracao = retorno

    @contextmanager
    def ativo(self):
        anterior = sys.getprofile()
        try:
            sys.setprofile(self.perfil)
            yield
        finally:
            sys.setprofile(anterior)


def par_do_juiz(turno):
    return (
        turno.entrada.pk if turno.entrada is not None else None,
        turno.saida.pk if turno.saida is not None else None,
    )


def juizo_publicado(turno, vinculo):
    # Turno declara seis campos. O leitor de pausas recebe só turno. app/ponto/turnos.py:43,485
    indice = ids_por_instante(turno.batidas)
    return dict(
        dia=turno.data_turno, vinculo=vinculo, par=par_do_juiz(turno),
        entrada=marca(turno.entrada), saida=marca(turno.saida),
        aberto=turno.aberto, cruza_meia_noite=turno.cross_meianoite,
        fecho_posicional=NAO_VERIFICADO, saida_posicional=NAO_VERIFICADO, c9=NAO_VERIFICADO,
        pausas=[
            (marca_da_pausa(a, indice), marca_da_pausa(z, indice))
            for a, z in turnos.intervalos_do_turno(turno)
        ],
        marcas=[
            dict(
                marca(b), entrada=b is turno.entrada, saida=b is turno.saida,
                papel_ata=codigo(getattr(b, "_papel_ata", None), PAPEIS_ATA),
                interna_pelo_juiz=bool(getattr(b, "_intra_dur", False)),
            )
            for b in turno.batidas
        ],
    )


def par_publicado(motor, esc, periodo, dia, par, julgado):
    # O período carrega instantes e rubricas. app/ponto/motor_calculo_v2.py:208,2093
    # O mapa de decisões é lazy e carrega estados por data. app/ponto/motor_calculo_v2.py:1569
    decisoes = getattr(motor, "_he_decisoes", None)
    return dict(
        dia=dia, vinculo=esc.pk, par=par, entrada=periodo.entrada, saida=periodo.saida,
        aberto=periodo.turno_aberto, folga=periodo.folga_trabalhada,
        c9=NAO_VERIFICADO, estado=NAO_VERIFICADO,
        dia_juiz=julgado.data_turno if julgado is not None else NAO_VERIFICADO,
        par_juiz=par_do_juiz(julgado) if julgado is not None else NAO_VERIFICADO,
        saida_juiz=marca(julgado.saida) if julgado is not None else NAO_VERIFICADO,
        envelope=True if julgado is not None else NAO_VERIFICADO,
        grupo_he=NAO_VERIFICADO,
        previsto=motor._jornada_do_dia(dia) if dia is not None else None,
        intervalo_declarado=motor._intervalo_descontado_no_dia(dia) if dia is not None else None,
        decisao_lida=codigo(decisoes.get(dia), DECISOES) if decisoes is not None else NAO_VERIFICADO,
        decisao_aplicada=NAO_VERIFICADO,
        pausa_julgada=NAO_VERIFICADO, pausa_descontada=periodo.intra_descontada,
        intervalos_do_motor=periodo.intervalos_do_motor,
        intra_devida=NAO_VERIFICADO, intra_indenizada=periodo.minutos_intrajornada_indenizada,
        trabalhado=periodo.minutos_trabalhados, base=periodo.minutos_base_da_he,
        fim_base=periodo.saida_da_base_da_he, fora_janela=periodo.minutos_fora_janela,
        noturno_relogio=periodo.minutos_noturnos_relogio,
        noturno_legal=periodo.minutos_noturnos_legais,
        he50=periodo.minutos_extra_50, he100=periodo.minutos_extra_100,
        he100_feriado=periodo.minutos_extra_100_feriado,
        he50_noturna=periodo.minutos_extra_50_noturna,
        he100_noturna=periodo.minutos_extra_100_noturna,
        cauda_autorizada=NAO_VERIFICADO, cauda_autorizada_noturna=NAO_VERIFICADO,
        retirada_dobra=NAO_VERIFICADO, banco=NAO_VERIFICADO,
        pontas=NAO_VERIFICADO, particao=NAO_VERIFICADO,
    )


def publicar(obs, colab, dia, lote, emitir):
    if obs.apuracao is None or not obs.fatias:
        raise LookupError("apuracao_sem_fatias")
    ids = {b.pk for b in lote}
    instantes = set(ids_por_instante(lote))
    dias_decisao = {dia - UM, dia, dia + UM}

    for motor, esc, de, ate, julgados, modo in obs.juizos:
        selecionados = [
            t for t in julgados if t.data_turno == dia or any(b.pk in ids for b in t.batidas)
        ]
        consulta_820 = colab.pk == 820 and esc is not None and esc.pk in EC820 and modo == 2
        if not selecionados and not consulta_820:
            continue

        usadas = {b.pk for t in selecionados for b in t.batidas}
        # Este leitor publica separações pelo teto carimbadas no pareamento. app/ponto/turnos.py:190
        separacoes = [
            dict(
                data_turno=p["data_turno"], entrada=marca(p["entrada"]), saida=marca(p["saida"]),
                hi=p["hi"], hf=p["hf"], teto_min=p["teto_min"], vao_min=p["vao_min"],
            )
            for p in turnos.pares_separados_pelo_teto(julgados)
            if p["data_turno"] == dia or p["entrada"].pk in ids or p["saida"].pk in ids
        ]
        vinculo = esc.pk if esc is not None else None
        emitir(
            "JUIZ", modo=modo, fatia=[de, ate], vinculo=vinculo,
            motor=type(motor).__name__, envelope_max_s=turnos.ENVELOPE_FECHO_SEGUNDOS,
            atas_recusadas=sorted(d for d in julgados.atas_recusadas if dia - UM <= d <= dia + UM),
            turnos=[juizo_publicado(t, vinculo) for t in selecionados],
            pares_separados_pelo_teto=separacoes,
            marcas_sem_turno=[
                dict(
                    marca(b), papel_ata=codigo(getattr(b, "_papel_ata", None), PAPEIS_ATA),
                    eco=bool(getattr(b, "_eco_flush", False)),
                )
                for b in julgados.batidas if b.pk in ids and b.pk not in usadas
            ],
        )

    fechados = set()
    fechado_sem_id = False
    for motor, esc, de, ate, resultado, indice in obs.fatias:
        pares = [
            p for p in periodos_do_resultado(resultado)
            if resultado.dia_da_jornada.get(id(p)) == dia
            or localizar(p.entrada) in instantes
            or localizar(p.saida) in instantes
        ]
        if not pares and not de <= dia <= ate:
            continue

        data_regua, ativa, convencao = obs.reguas[motor]
        emitir(
            "REGUA", fatia=[de, ate], data_regua=data_regua, vinculo=esc.pk,
            motor=type(motor).__name__, ciclo=codigo(esc.tipo_escala.tipo_ciclo, CICLOS),
            versao_he=NAO_VERIFICADO, regua_excedente=motor.regua_excedente,
            regime=codigo(colab.empresa.regime_trabalhista, {"clt", "cct"}),
            cct_ativa=ativa, convencao_id=convencao,
            prorrogacao=motor.prorrogacao_noturna_pos5h, fator=motor.fator_hora_noturna,
            feriado=motor.eh_feriado(dia), dobra=motor._feriado_dobra_no_dia(dia),
            dobra_cadastrada=motor.feriado_em_dobra,
        )

        # O motor guarda os turnos do juiz usados no cálculo. app/ponto/motor_calculo_v2.py:2656
        juizes_por_par = {}
        for t in motor._turnos_juiz_calc:
            juizes_por_par.setdefault(par_do_juiz(t), []).append(t)

        for p in pares:
            dia_par = resultado.dia_da_jornada.get(id(p))
            par = (id_da_ponta(p.entrada, indice), id_da_ponta(p.saida, indice))
            candidatos = juizes_por_par.get(par, ())
            julgado = candidatos[0] if len(candidatos) == 1 else None
            if dia_par is not None:
                dias_decisao.add(dia_par)
            if dia_par == dia and p.saida is not None and not p.turno_aberto:
                if NAO_VERIFICADO in par:
                    fechado_sem_id = True
                else:
                    fechados.add(par)
            emitir("PAR", fatia=de, **par_publicado(motor, esc, p, dia_par, par, julgado))

        emitir("GRUPO", fatia=de, dia=dia, vinculo=esc.pk, membros=NAO_VERIFICADO)

    resultado = obs.apuracao.resultado
    emitir(
        "APURACAO",
        fechados_no_dia=NAO_VERIFICADO if fechado_sem_id else len(fechados),
        fatias_elegiveis=NAO_VERIFICADO,
        saldo_banco_motor_h=resultado.saldo_banco_horas,
        reflexo_dsr_motor_h=resultado.horas_reflexo_dsr,
        anomalias=len(resultado.anomalias),
    )
    emitir("DECISAO", linhas=decisoes_vigentes(colab, min(dias_decisao), max(dias_decisao)))


def perguntar_820(colab, dia, lote, escalas, montar):
    if colab.pk != 820:
        return
    por_id = {ec.pk: ec for ec in escalas}
    de, ate = dia - UM, dia + UM
    for pk in sorted(EC820):
        ec = por_id[pk]
        motor = montar(ec, de, ate)
        motor._turnos_do_juiz(lote, de, ate, ec.tipo_escala, ec, colab.pk)


def fabricar(colab, ini, fim, celulas, escalas, folgas, calendario, vinculo_em_memoria=False):
    def montar(esc, de, ate):
        previstos = {
            d for d in dias(de, ate)
            if esc.eh_dia_trabalho(d, celulas=celulas, folgas=folgas)
        }
        motor = regua_cct.get_motor_cct(
            colab, de, tipo_escala=esc.tipo_escala, feriados=calendario,
            datas_previstas_trabalho=previstos,
        )
        motor.celulas_alimentadas = celulas
        motor.folgas_alimentadas = folgas
        if vincu

[truncado em 20000 de 28097 caracteres]

## 13/12 21:07 · sessao 2424a665a620 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir o quinto isolado e rodar 6 e 7 separadamente | onde: x_sonda.py.txt:701

### O que os quatro blocos completos provam

Cada par é **colaboradores distintos / dias afetados** no recorte da sonda. Nos campos `[nao verificado]`, a saída registrou zero positivos observáveis, mas deixou o total em aberto. Leituras `indeterminado` ficaram fora da contagem de afetados. `x_sonda.py.txt:207–230` · `x_saida.txt:12–76`

| Empresa | Competência | 1. COBPARC | 2. Duplicata E1 | 3. Conversa e reabrir | 4. Justificativa Admin | Saída |
|---|---|---:|---:|---:|---:|---|
| 2 | 10/2026 | [nao verificado] | 0 / 0 | 0 / 0 | [nao verificado] | `x_saida.txt:12,24,43,68` |
| 2 | 11/2026 | [nao verificado] | 0 / 0 | [nao verificado] | [nao verificado] | `x_saida.txt:13,36,52,69` |
| 2 | 12/2026 | [nao verificado] | 0 / 0 | [nao verificado] | 0 / 0 | `x_saida.txt:14,37,53,61` |
| 3 | 10/2026 | [nao verificado] | 0 / 0 | 0 / 0 | [nao verificado] | `x_saida.txt:15,27,46,70` |
| 3 | 11/2026 | [nao verificado] | 0 / 0 | [nao verificado] | [nao verificado] | `x_saida.txt:16,38,54,71` |
| 3 | 12/2026 | [nao verificado] | 0 / 0 | [nao verificado] | 0 / 0 | `x_saida.txt:17,39,55,64` |
| 4 | 10/2026 | [nao verificado] | 0 / 0 | 0 / 0 | [nao verificado] | `x_saida.txt:18,30,49,72` |
| 4 | 11/2026 | [nao verificado] | 0 / 0 | 0 / 0 | [nao verificado] | `x_saida.txt:19,31,50,73` |
| 4 | 12/2026 | [nao verificado] | 0 / 0 | 0 / 0 | 0 / 0 | `x_saida.txt:20,32,51,67` |
| 2, 3 e 4 | Sem data, por empresa | — | 0 / 0 | — | — | `x_saida.txt:33–35` · `x_sonda.py.txt:987–991` |

**Dinheiro errado já exportado**, em cada empresa e competência dos quatro blocos, fica **[nao verificado]**. A sonda lê retenção, elegibilidade, trilha e possível invalidação. Os quatro blocos não comparam valores já exportados com os valores devidos. `x_sonda.py.txt:346–375,431–475,515–558,601–642`

### Entrada de obra

A regra exige verificar se o sistema já faz, medir colaboradores e dias e verificar se a origem resolve. Com menos de 10 colaboradores e sem dinheiro errado já exportado, a saída prevista é cadastro ou lista ao DP. `CLAUDE.md:233–238`

| Item | Decisão | Já faz, quanto afeta e onde cabe |
|---|---|---|
| **1. COBPARC-AUSENCIA-CALA-DOIS-JUIZES** | **Falta medida** | A materialização cala a parcial sem período e o juiz de furo exige ausência de dia inteiro. A comparação de retenção deu zero positivos observáveis. Os 13 colaboradores da empresa 2 e o 1 da empresa 4 no consolidado são leituras indeterminadas. Cabe verificar na origem se completar o período resolve esses casos. O efeito e o critério de abertura seguem em aberto. `app/chamados/services/materializacao.py:60–87` · `app/chamados/juizes.py:525–545` · `app/docs/BACKLOG.md:928` · `x_saida.txt:21–23` |
| **2. E1-DUPLICATA-SOBRE-RETRATADA** | **Lista de acervo ao DP, vazia no recorte** | O fecho do fato exclui a retratada e a seleção do backfill sem ato tem filtro próprio. A sonda buscou os dois casos e encontrou só grupos unitários, sem silêncio elegível. O consolidado fecha em 0 afetados por empresa, inclusive no balde sem data. `app/chamados/services/fio.py:2257–2267,2428–2436` · `app/chamados/management/commands/backfill_decisoes_pergunta.py:121–135` · `x_sonda.py.txt:451–475` · `x_saida.txt:33–42` |
| **3. RETRATADA-CONVERSA-E-REABRIR** | **Falta medida** | A conversa nasce sem identidade de fato. A seleção de correção passa pelo juiz e a escrita filtra as vias terminais. A empresa 2 em 11/2026 tem uma pergunta selecionada pelo juiz na leitura atual, com resultado indeterminado. Uma eventual recusa cabe no chamador da conversa ou na porta de correção. `app/chamados/models.py:3331–3339,3402–3420` · `app/chamados/juizes.py:1997–2002` · `app/chamados/services/disputa_emissao.py:1735–1750` · `x_saida.txt:52–58` |
| **4. JUSTIFICATIVA-ADMIN-FORA-DA-PORTA** | **Falta medida** | A aprovação pelo DP já invalida o fechamento, encerra a origem e registra trilha. O Django Admin mantém a edição direta. Toda a procedência Admin do bloco ficou indeterminada. A correção na origem cabe no `JustificativaAdmin`, com o precedente de `SoLeitura` e a aprovação pela porta existente. `app/ponto/admin.py:18–22,37–43` · `app/ponto/services/justificativa.py:226–253` · `x_saida.txt:68–76` |
| **5. REATAR-ESCREVE-EM-DIA-TRANCADO** | **Falta medida** | C7 já cala a pergunta por leitura. A reata ainda pode seguir pela igualdade no HIST ou tentar o carimbo c1. A correção cabe na porta de escrita. Os nove universos saíram, mas o resultado corta na empresa 3 em 10/2026 e a união do período não saiu. Os rótulos de c1, c2 e HIST visíveis descrevem leituras de candidatos. `app/chamados/juizes.py:1634–1644` · `app/chamados/reconciliador.py:402–410,1947–1981` · `x_sonda.py.txt:703–742` · `x_saida.txt:77–89` |
| **6. C6-TETO-MARCO-PENDENTE** | **Falta medida** | A lâmpada já oferece três estados. C6 pode devolver `True` pelo veredito acusador do dia antes de consultar os marcos pendentes. Se a oferta prematura for medida, a correção cabe no C6. O bloco não aparece no trecho recebido. `app/ponto/marcos.py:20–29` · `app/chamados/juizes.py:1684–1700` · `x_sonda.py.txt:745–830,987–997` · `x_saida.txt:89` |
| **7. CXR-BECO-SEM-BATIDA-FORA-DA-LAVRA** | **Falta medida** | A lavra parte de colaboradores com batida na competência. A sonda procura quem ficou fora, tem dia previsto e só ganha dono quando o motor é consultado. Se houver efeito, a primeira origem a verificar é o universo da medição. O bloco não aparece no trecho recebido. `app/ponto/services/cxr_na_lista.py:62–79` · `x_sonda.py.txt:843–861,909–952` · `x_saida.txt:89` |

### Quinto bloco e o limite de 30 minutos

A sonda deriva um destino por órfã. Cada derivação busca chamados vivos do colaborador e pode consultar a existência de pergunta por candidato. Depois, a sonda revisita o histórico e roda o juiz de costura, a consulta de turno aberto e C6/K6 por pergunta ou candidato, inclusive quando nenhum dia de possível escrita está trancado. Esse é o trabalho repetido visível no código. `x_sonda.py.txt:669–701,703–742` · `app/chamados/services/disputa_emissao.py:192–238` · `app/chamados/reconciliador.py:925–948`

O corte visível ocorreu durante a **publicação** do quinto. `rodar` só publica depois que `bloco(sonda)` retorna, e o limite de `150s` vale por instrução SQL. O tempo gasto no quinto e a duração após a mudança são **[nao verificado]**. `x_sonda.py.txt:968–981` · `x_saida.txt:86–89`

A menor mudança que proponho é reaproveitar a tranca já calculada em lote e rodar os juízes finais só quando um dia de possível escrita estiver trancado. O filtro usa o dia do destino vivo, de cada candidato HIST ou da linha c1, preservando os possíveis positivos do critério atual. O universo publicado passa a ser o dos candidatos que sobrevivem ao filtro. Trecho a substituir a partir da linha 703, com o corpo do `for` mantido. `x_sonda.py.txt:701–742` [nao verificado]

```python
    entradas_em_tranca = []
    for entrada in entradas:
        p, c, ref, ch, _, dia_linha, dia_destino = entrada
        if ch is not None:
            dias = [dia_destino]
        elif ref is not None:
            dias = [dia_do_fato(anterior) for anterior in hist[c.pk, ref]]
            if p.motivo in MOTIVOS_C1:
                dias.append(dia_linha)
        else:
            continue
        if any(tranca.get((c.pk, dia), False) for dia in dias):
            entradas_em_tranca.append(entrada)

    with tranca_da_consulta([entrada[0] for entrada in entradas_em_tranca]):
        for p, c, ref, ch, proposta, dia_linha, dia_destino in entradas_em_tranca:
```

## 13/12 21:06 · sessao 9e3fe33c685a · ESPURIA-TELA-RETRATADA-UM-JEITO · construtor · origem=Code

RESUMO: achado | proximo: Code roda ResolverGradeTest integral, mede o teto e confere os 11 mutantes | onde: app/ponto/services/marcacao_exibida.py:13

**G1.** A grade injeta a `Batida` do F1-a e chama o calendário real. Na base, reproduzi o `AttributeError` em `.only('pk')`. Troquei a materialização da linha por `exists()`, que a `Consulta` do F1-a já implementa. A sondagem só aciona o juiz quando recebe `True`. Isso preserva o comportamento do dublê compartilhado do calendário, cujo método genérico devolve a própria consulta. As asserções existentes foram preservadas. `app/ponto/tests/test_resolver_f1a_grade.py:187`, `app/ponto/tests/test_resolver_f1a_grade.py:197`, `app/ponto/tests/test_resolver_f1a.py:55`, `app/ponto/services/marcacao_exibida.py:13`, `app/chamados/tests/e3_lu3_apoio.py:20`.

**G2.** A sondagem tem só os filtros de colaborador e retratação. Quando volta `False`, faz uma única chamada terminal a `exists()` e retorna `{}`. Quando volta `True`, o juiz recebe a janela e publica o dia. A contagem SQL de uma consulta no caso vazio e o teto de 63 do calendário ficaram **[nao verificado]** neste ambiente. `app/ponto/services/marcacao_exibida.py:13`, `app/ponto/turnos.py:3142`, `app/ponto/tests/test_retratada_um_jeito.py:181`, `app/colaboradores/tests/test_e4cal_l1_calendario_le_o_d4.py:52`, `app/colaboradores/tests/test_e4cal_l1_calendario_le_o_d4.py:230`.

**G3.** Censo dos dublês e das rotas examinadas.

| Dublê ou rota | Resposta à sondagem |
|---|---|
| `Consulta` do F1-a, injetada em `ResolverGradeTest` | Responde `bool(self)`. O corpo do calendário carregou nos seis ensaios com a renderização substituída em memória. `app/ponto/tests/test_resolver_f1a.py:55`, `app/ponto/tests/test_resolver_f1a_grade.py:187`, `app/ponto/tests/test_resolver_f1a_grade.py:197`. |
| `Consulta` de `calendario_inteiro`, usada por LU3 e C11 | Devolve a própria consulta via `__getattr__`. Os quatro casos exercitados passaram com a checagem por `True` e caíram ao trocar essa checagem por `if not existe_retratada`. `app/chamados/tests/e3_lu3_apoio.py:20`, `app/chamados/tests/e3_lu3_apoio.py:124`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:886`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:55`. |
| `Mock` do novo teste | Responde `False` e `True` em subcasos e verifica a chamada ao juiz em cada um. `app/ponto/tests/test_resolver_f1a_grade.py:83`. |
| Espelho e PDF nos ensaios unitários encontrados | Os ensaios de caracterização e C11 substituem `retratadas_por_dia` diretamente. O ensaio integrado usa a `Batida` do ORM. `app/ponto/tests/test_caracterizacao_espelho_unit.py:33`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:289`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:620`, `app/ponto/tests/test_retratada_um_jeito.py:48`. |
| Rescisão | Entrega ao helper a projeção crua já carregada, inclusive quando vazia. Essa chamada dispensa a sondagem. `app/folha/services/rescisao.py:104`, `app/relatorios/pdf_espelho.py:260`, `app/ponto/services/marcacao_exibida.py:10`. |

**G4.** A aplicabilidade dos 11 mutantes originais, um a um, ficou **[nao verificado]**. O anexo traz o erro da grade, e a lista dos patches da c4 não apareceu na cópia. Reexecutei em memória os mutantes que atingem a sondagem em `app/ponto/services/marcacao_exibida.py:10`.

- **Materializar o PK.** Restaurar `.only('pk').order_by('pk').first()` e `if candidata is None`. Na base e no mutante, o teste novo falha nos dois subcasos porque `exists()` recebe zero chamadas. Com a cura, ambos passam. `app/ponto/tests/test_resolver_f1a_grade.py:101`.
- **Retirar a saída curta.** Apagar `if existe_retratada is not True:` e seu `return {}`. O subcaso `False` falha porque o juiz foi chamado. `app/ponto/services/marcacao_exibida.py:16`, `app/ponto/tests/test_resolver_f1a_grade.py:107`.
- **Reintroduzir o recorte civil.** Patch refeito abaixo, mantendo `exists()`. O teste novo derruba os dois subcasos pelos argumentos extras de `filter()`. A cobertura ORM correspondente é a saída das 01h de D+2 e a retratada antiga. `app/ponto/services/marcacao_exibida.py:10`, `app/ponto/tests/test_resolver_f1a_grade.py:102`, `app/ponto/tests/test_retratada_um_jeito.py:247`, `app/ponto/tests/test_retratada_um_jeito.py:287`.

```diff
     if marcacoes_cruas is None:
+        from datetime import timedelta
+
         from ponto.models import Batida

         existe_retratada = Batida.objects.filter(
             colaborador_id=getattr(colab, 'pk', colab), retratada_em__isnull=False,
+            timestamp__date__gte=ini - timedelta(days=1),
+            timestamp__date__lt=fim + timedelta(days=2),
         ).exists()
```

**Execução local.** Passaram 47 testes sem banco no recorte F1-a, sondagem, calendário inteiro, LU3, Matriz Resolver e calendário C11. A grade integral parou nos seis testes por falta de `django.template`. O teste de pendência administrativa passou com a preparação do renderizador substituída em memória. O integrado de retratadas parou no import de `django.contrib`. Grade renderizada, testes ORM e volta inteira **[nao verificado]**. `app/ponto/tests/test_resolver_f1a.py:62`, `app/ponto/tests/test_resolver_f1a_grade.py:24`, `app/ponto/tests/test_resolver_f1a_grade.py:63`, `app/ponto/tests/test_resolver_f1a_grade.py:83`, `app/ponto/tests/test_resolver_f1a_grade.py:220`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:689`, `app/ponto/tests/test_resolver_passa_na_frente.py:116`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:55`, `app/ponto/tests/test_retratada_um_jeito.py:5`.

## 13/12 21:03 · sessao 917ed10e4913 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 3 | proximo: Code rodar a suíte Django nas duas árvores e conferir C38 e os vetos do acervo | onde: app/ponto/tests/test_par_pelo_turno_fronteira.py:473 e app/ponto/tests/test_par_pelo_turno_acervo.py:123

A cópia está em `9dc391ff329f2d0ae228e97cea00acc407095b78`. A entrega altera apenas [test_par_pelo_turno_fronteira.py](/home/ronald/wt-codex-par-pelo-turno-204508/app/ponto/tests/test_par_pelo_turno_fronteira.py:1) e [test_par_pelo_turno_acervo.py](/home/ronald/wt-codex-par-pelo-turno-204508/app/ponto/tests/test_par_pelo_turno_acervo.py:1). A raia foi lida da pasta indicada no brief. Seu SHA Git está [nao verificado].

A execução isolada usou os corpos reais da fábrica, do juiz, da apuração e dos leitores exercitados, com substitutos em memória para a infraestrutura Django. **Main: 22 passaram. Raia: 15 métodos falharam em 17 asserções de caso, 7 passaram, zero erros.** Os dois arquivos compilaram. A suíte Django, os seis testes de acervo com ORM e a candidata ficam [nao verificado]. `app/ponto/tests/test_par_pelo_turno_fronteira.py:64` · `app/ponto/tests/test_par_pelo_turno_acervo.py:36` · `app/requirements.txt:13,43`

### Fronteira

Os números estão em minutos, salvo saldo em horas. As referências na coluna da raia apontam para os arquivos da raia.

| Caso | Caminho | Etiqueta | Raia, execução isolada | Main, execução isolada |
|---|---|---|---|---|
| DNA 540/480 | Simples | `compatibilidade_temporaria` | **RED**. Fecha 1–2. `turnos.py:1463,1613` | Entrada aberta, saída órfã, T0. `fronteira.py:179` |
| Dois pares 08, 10, 11 | Simples | `compatibilidade_temporaria` | Controle 08 e 10. **RED 11**, faixas somadas 120/240. `motor_calculo_v2.py:3331` · `services/cartorio.py:306` | T480, HE240/0 nas três. `fronteira.py:188` |
| Partido contínuo | Com escala, 6x1 | `compatibilidade_temporaria` | **RED**. Fecha 1–2. `turnos.py:1463,1613` | Separado em 540/480, T0. `fronteira.py:210` |
| Teto em outubro | Com escala, 12x36 histórico | `compatibilidade_temporaria` | **RED**. Fecha 1–2. `turnos.py:1463,1613` | Separado em 540/480, T0. `fronteira.py:221` |
| Autorização de outubro | Com escala, 12x36 histórico | `compatibilidade_temporaria` | **RED**. T240, HE30/0 pelo piso da ponta. `motor_calculo_v2.py:3297,3306` | T240, HE0/0. `fronteira.py:231` |
| Envelope 825 | Partido | `compatibilidade_temporaria` | **RED**. Fecha 1–2. `turnos.py:1463,1613` | Separado em 825/780, T0. `fronteira.py:248` |
| Quatro marcas | Partido | `compatibilidade_temporaria` | **RED**. Fecha 1–4, T645 com HE0/0. `turnos.py:1613` · `motor_calculo_v2.py:1663` | Apuração publica 1–2 e 3–4, T645, HE120/45. `fronteira.py:257` |
| Última entrada | Partido | `compatibilidade_temporaria` | **RED**. Fecha 3–4 pelo fecho posicional. `turnos.py:1551,1567` | Preserva as entradas 3 e 4 abertas e publica T480. `fronteira.py:274` |
| Blocos legítimos | Partido | `compatibilidade_temporaria` | Controle. `motor_calculo_v2.py:3348` | T180 + T180, HE0/0. `fronteira.py:289` |
| Envelope 840 | Partido Noturno | `compatibilidade_temporaria` | **RED**. Fecha 1–2. `turnos.py:1463,1613` | Separado em 840/780, T0. `fronteira.py:306` |
| Noturno por bloco | Partido Noturno | `regra_vigente` | Controle. `motor_calculo_v2.py:3971` | N0 + N180, com redução de 8/7. `fronteira.py:315` |
| Envelope 540 | Comercial | `compatibilidade_temporaria` | **RED**. Fecha 1–2. `turnos.py:1463,1613` | Separado em 540/480, T0. `fronteira.py:331` |
| T540/T30 | Comercial | `compatibilidade_temporaria` | Controle. `motor_calculo_v2.py:3832,3865` | HE0/30 por par, saldo −3,57 h. `fronteira.py:341` |
| Semana T610 | Comercial | `compatibilidade_temporaria` | Controles com consulta respondida. **RED** com falha na consulta, HE0/0. `motor_calculo_v2.py:1651,3832,3871` | HE120/10, saldo −36 h e DSR de pé nas três variantes. `fronteira.py:359` |
| 26 h com prorrogação | Plantão | `compatibilidade_temporaria` | **RED**. N1500 pela união. `motor_calculo_v2.py:105,134` | N1560 pela soma legada. `fronteira.py:381` |
| 24 h | Plantão | `regra_vigente` | Controle. `motor_calculo_v2.py:3922,3946` | T1440, HE120/840. `fronteira.py:391` |
| Envelope 975 | Intermitente | `compatibilidade_temporaria` | **RED**. Fecha 1–2. `turnos.py:1463,1613` | Separado em 975/960, T0. `fronteira.py:404` |
| Par aceito | Intermitente | `compatibilidade_temporaria` | Controle. `motor_calculo_v2.py:3980` | T720, recorte 30, HE0/0. `fronteira.py:413` |
| C04/a6 com troca | Virada 11/12 | `regra_vigente` | Controle. `motor_calculo_v2.py:2799,2808` | Os dois juízos confirmam D e D+1, T240 em cada. `fronteira.py:426` |
| C04/a6 mesmo vínculo | Herança no feriado | `regra_vigente` | **RED nas rubricas**. Mantém T480 em D e publica HE120/120. `motor_calculo_v2.py:2811,3331` | T480 em D, HE0/0. `fronteira.py:447` |
| C05 | Par único na troca | `regra_vigente` | Controle. `motor_calculo_v2.py:2783` | T240 em D. `fronteira.py:461` |
| C38 | Vão de seis horas | `compatibilidade_temporaria` | **RED nas rubricas** em `359:59` e `360:00` no dia comum e em `359:59` no feriado. Controles em `360:01`. `motor_calculo_v2.py:2787,2811,3331` | Dia comum herda até `360:00`. Feriado cobre `359:59` e `360:01`. `fronteira.py:473` |

### Acervo

Todos os casos abaixo têm etiqueta `compatibilidade_temporaria`. Os resultados com ORM são expectativas pela leitura e ficam [nao verificado].

| Caso | Caminho | Esperado na raia | Esperado na main |
|---|---|---|---|
| Matriz 08–12 | Leitura padrão e devido, aberta, exportada, paga com ou sem exportação | Controle. `services/fechamento.py:784,1415` | Quatro gravados iguais antes e depois. A leitura padrão da 09 exportada devolve a sentinela. `acervo.py:123` |
| Setembro guardado | Escrita mensal, lavra avulsa e retrato de dias | Controle. `services/fechamento.py:842,1112` | Veto `competencia_entregue`, quatro gravados intactos. `acervo.py:142` |
| Ata e retrato | Portas próprias em leitura | Controle. `services/cartorio.py:2405` · `lavrar_retrato_folha.py:72` | Julgamento recebe `apply_=False`. Retrato informa zero gravados. `acervo.py:157` |
| Outubro exportada | Retrato de `DiaPago` fora da guarda | Controle do comportamento legado. `services/dia_pago.py:551,580` | Conserva T123 h e HE50 de 9 h no dia, copia o ajuste do mensal. `acervo.py:174` |
| Fato novo de outubro | Fechamento aberto, mensal e `DiaPago` | **RED esperado**. HE50 de 30 pelo piso da ponta. `motor_calculo_v2.py:3306` | T4 h, HE0/0 no mensal e no dia. `acervo.py:190` |
| O85 | Motor sem escala pelo fechamento | Controle esperado. `services/fechamento.py:1060,1261` | T4 h uma vez no mensal e no dia, HE0/0. `acervo.py:218` |

### Mutantes

Cada par de cabeçalhos `---` e `+++` abaixo é um patch independente, para `git apply --unidiff-zero` na raiz. Todos passaram no `git apply --check`. Os mutantes da fronteira foram executados separadamente em memória. Os mutantes que dependem do ORM ficam [nao verificado]. Os caminhos e as linhas estão nos próprios hunks.

O primeiro mutante retira o teto diário nos sete caminhos que separam envelopes e no Partido de quatro marcas. Os seguintes retiram a publicação da lista, o desconto do previsto, a emissão da entrada aberta, os blocos do Partido, a HE Comercial, a soma noturna legada do Plantão, o recorte do Intermitente, a precedência da troca, a herança, a data de entrada e a inclusão da borda de seis horas. Os cinco últimos exercitam a guarda, o modo de leitura do retrato, a cópia do ajuste, o crédito órfão e o modo de leitura da ata.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1453 +1453 @@
-                if (b.timestamp - cur["entrada"].timestamp).total_seconds() > _teto_fecho:
+                if (b.timestamp - cur["entrada"].timestamp).total_seconds() > ENVELOPE_FECHO_SEGUNDOS:
--- a/app/ponto/services/teto_na_lista.py
+++ b/app/ponto/services/teto_na_lista.py
@@ -68 +68 @@
-                for p in pares_separados_pelo_teto(turnos_do_colab(c, ini, fim)):
+                for p in ():
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3151,2 +3151 @@
-            extra = duracao - (self._limite_com_suprimido(_prev_dia, [periodo], e)
-                               if _prev_dia else duracao)
+            extra = duracao if _prev_dia else 0
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1424,2 +1423,0 @@
-            if cur is not None:
-                turnos.append(_mk(cur, None, _vespera(cur), cont_max_s))
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3173 +3173 @@
-    AUT_MARCOS_INTERVALO = False # marcos de intervalo do template = divisao dos blocos
+    AUT_MARCOS_INTERVALO = True
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3701 +3701 @@
-            extra_dia = trab_dia - self._limite_com_suprimido(_lim_dia, periodos_dia, dia)
+            extra_dia = 0
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -113 +113 @@
-            inter_ini = max(inicio, seg_ini)
+            inter_ini = max(inicio, seg_ini, s1_fim_efetivo) if seg_ini == s2_ini else max(inicio, seg_ini)
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3877 +3877 @@
-    CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO = False
+    CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO = True
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2689 +2689 @@
-                        data_jornada = dia_da_virada
+                        data_jornada = _prev_dj
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2691 +2691 @@
-                        data_jornada = _prev_dj
+                        data_jornada = entrada_local.date()
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2663 +2663 @@
-            data_jornada = _dia_turno_juiz.get(entrada_local, entrada_local.date())
+            data_jornada = localizar(saida or entrada).date()
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2667 +2667 @@
-                if 0 <= _gap_h <= 6:
+                if 0 <= _gap_h < 6:
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1875 +1875 @@
-    if (mes, ano) not in GUARDA_COMPETENCIA:
+    if (mes, ano) in GUARDA_COMPETENCIA:
--- a/app/folha/management/commands/lavrar_retrato_folha.py
+++ b/app/folha/management/commands/lavrar_retrato_folha.py
@@ -72,2 +71,0 @@
-                if not o.get('apply'):
-                    continue
--- a/app/ponto/services/dia_pago.py
+++ b/app/ponto/services/dia_pago.py
@@ -553 +552,0 @@
-        _aj.horas_reflexo_dsr, _aj.saldo_banco_horas = _dsr, _bco
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1050 +1050 @@
-            for _p_orf in (list(_r_orfa.periodos) + list(_r_orfa.periodos_ft)):
+            for _p_orf in ():
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -2483 +2483 @@
-                         apply_=apply_, emissor=_Emissor(), out=out, write=_linhas.append if write else None,
+                         apply_=True, emissor=_Emissor(), out=out, write=_linhas.append if write else None,
```

### O que ficou de fora

1. **Execução Django e selo integral.** A execução disponível cobre a apuração isolada. Os seis testes de ORM, o mensal Comercial na falha de consulta, os mutantes de acervo e a suíte inteira ficam [nao verificado]. `app/requirements.txt:13,43` · `app/ponto/tests/test_par_pelo_turno_acervo.py:123`
2. **Borda e entrada da versão.** No feriado com vão de `360:00`, a main publicou os dois pares em D na execução isolada. O § 4c pede o segundo em D+1. O teste sela a borda exata em dia comum. A ativação da versão antes dos dois juízos fica [nao verificado], pois a fábrica da main ainda não entrega esse valor. Para A1 usei quatro marcas sintéticas. Para A2 observei mudança de papéis na raia, com `StopIteration` [nao verificado]. `app/ponto/motor_calculo_v2.py:2667,2688` · `app/core/regua_cct.py:428,453` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:257,274,473`
3. **Veto de escrita no acervo inteiro.** A main limita a guarda genérica à 09 exportada. O marco `paga` é lido, mas o recálculo usa a guarda por exportação. A porta do retrato com `--apply` grava fora desse veto, e o cartório tem guardas próprias. Por D4, a matriz cobra o que essas portas já oferecem. Preservação das escritas em exportada fora da guarda, paga sem exportação e sob avisos com ou sem dia fica [nao verificado]. `app/ponto/services/fechamento.py:39,747,1363,1827,1875` · `app/ponto/services/cartorio.py:1287,1611` · `app/folha/management/commands/lavrar_retrato_folha.py:72,77`

## 13/12 21:03 · sessao 6df44a37001f · O143 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 5 | proximo: corrigir as regressões e resolver a exceção à D11 | onde: app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:27

### BLOQUEIA

1. **D11 — criado pela obra.** A c1 acrescentou a lavra à lista de chamadores do escritor e editou o selo que o brief mandava preservar. O selo ainda exige trava → juiz → escrita e rejeita chamadores fora da lista ampliada. Só o prefixo antigo é vigiado. O corte O143 autoriza a pauta com prazo. O aval que libera editar o selo fica [nao verificado]. `x_brief.md:35` · `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:16` · `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:265` · `app/docs/PROMPTS.md:600`
2. **Lavra C3 interrompida — criado pela obra.** Uma exceção na medida nova sai de `medir()` antes da gravação e deixa o snapshot anterior desatualizado. Reproduzi a ordem com dublê. A exceção na criação da pauta, por sua vez, sobe depois da gravação. `app/escala/services/previsto_cego.py:190` · `app/escala/management/commands/lavrar_previsto_cego.py:38` · `app/escala/management/commands/lavrar_previsto_cego.py:44`
3. **Dono desatualizado — criado pela obra.** Reproduzi em memória uma C14 antiga sobrescrevendo `BATIDA` de uma assinatura existente com `CADASTRO`. O ramo pula o desempate pelo juiz atual e pode trocar a ação oferecida pela C9. `app/docs/PROMPTS.md:1858` · `app/escala/services/cadastro_realidade.py:1227` · `app/escala/services/cadastro_realidade.py:1095`
4. **Pauta manual passa a calar o escritor antigo — criado para o prefixo novo.** Uma pauta manual ao DP com âncora de colaborador e início `Batida sem vínculo.` passa a valer como entrega, mesmo sem ser a pauta da O143. Em viva, pode suprimir também a pauta antiga. A colisão equivalente do prefixo antigo já estava na fila. `app/pautas/views.py:76` · `app/chamados/services/fabrica_da_celula.py:315` · `app/chamados/services/fabrica_da_celula.py:331` · `app/docs/BACKLOG.md:2752`

### D1–D12

- **D1 — sim.** Uma marca apurável basta. O mapa usa o dia do turno ou, sem turno que reclame a marca, o dia civil local. Se o vínculo termina na véspera civil da saída, a saída reclamada pelo turno coberto segue na véspera. O fim da vigência é inclusivo. `app/ponto/turnos.py:3114` · `app/ponto/turnos.py:3394` · `app/escala/alimentacao.py:294` · `app/escala/services/previsto_cego.py:148`
- **D2 — sim.** Três competências com limites inclusivos, tranca e entrega por competência do dia, e exclusões pelo estado na lavra. A consulta em lote equivale aos dois ramos atuais de afastamento. `app/escala/services/previsto_cego.py:126` · `app/escala/services/previsto_cego.py:185` · `app/ponto/services/afastado_avisa.py:38`
- **D3 — parcial.** `medir` produz os totais e a lista inteira, e o comando grava no mesmo snapshot. Em dados estáveis, trocar `situacao='ativo'` do SQL pelo filtro Python e passar a empresa em vez do PK preserva ativos, universo, total, causas e amostra. Permanecem a falha nova acima e o custo legado abaixo. `app/ponto/janelas.py:48` · `app/escala/services/previsto_cego.py:185` · `app/escala/services/previsto_cego.py:209` · `app/escala/services/previsto_cego.py:237`
- **D4 — sim.** A mensageria lê sem argumento e recebe o payload legado, inclusive os nomes que já constavam da amostra C3. A lista pede o nominal explicitamente. `app/api/views_mensageria.py:646` · `app/escala/services/previsto_cego.py:240` · `app/escala/services/previsto_cego.py:272` · `app/escala/services/cadastro_realidade.py:719`
- **D5 — parcial.** C14 publica `data` do turno e `dono_do_dia` para HTML, PDF e `dias_na_lista`, com recorte de empresa e sem supressão por pauta viva. A ausência do snapshot segue sinalizada. O conflito de dono acima altera assinaturas existentes. `app/escala/services/cadastro_realidade.py:720` · `app/escala/services/cadastro_realidade.py:736` · `app/escala/services/cadastro_realidade.py:1285` · `app/escala/views.py:539`
- **D6 — parcial.** O dry estima sem gravar. Duas lavras e `perguntar_pela_celula` usam a mesma trava de colaborador antes de deduplicar. Pauta viva antiga cala a nova. Fecho civil no dia do fato ou depois cala aquele dia. Dia posterior pode abrir a primeira elegível, em ordem. Vale a ressalva da pauta manual. `app/escala/management/commands/lavrar_previsto_cego.py:40` · `app/escala/management/commands/lavrar_previsto_cego.py:69` · `app/chamados/services/fabrica_da_celula.py:204` · `app/chamados/services/fabrica_da_celula.py:331` · `app/chamados/services/fabrica_da_celula.py:372`
- **D7 — sim.** A fábrica escreve ambos os prefixos e o seletor lê ambos, inclusive no histórico. `escrever` persiste o texto e o prazo, e a aba DP serializa os dois. `app/chamados/services/fabrica_da_celula.py:309` · `app/chamados/services/fabrica_da_celula.py:376` · `app/pautas/services.py:203` · `app/pautas/views.py:37`
- **D8 — sim com corte estável.** Fim inclusivo da competência + constante importada, com piso na data civil da lavra. O vencimento também é inclusivo, pois o contador usa `prazo < hoje`. `app/escala/management/commands/lavrar_previsto_cego.py:62` · `app/escala/management/commands/lavrar_previsto_cego.py:75` · `app/folha/management/commands/pre_fechamento.py:30` · `app/pautas/services.py:395`
- **D9 — sim.** O contador e o vigia contam a família viva por colaborador. O vigia também lê a C14 como dia na mesa do admin. Placar e espelho mantêm suas referências históricas ao C3. `app/chamados/services/fabrica_da_celula.py:343` · `app/chamados/management/commands/vigiar_fio_morto.py:251` · `app/chamados/services/vigia_fio.py:273` · `app/core/placar_estrutural.py:362` · `app/core/espelho_verdade.py:61`
- **D10 — sim para falha da pauta.** O snapshot é gravado primeiro. A criação usa a porta existente e a exceção sobe. `app/escala/management/commands/lavrar_previsto_cego.py:44` · `app/chamados/services/fabrica_da_celula.py:371`
- **D11 — não.** A lista de chamadores do selo foi editada. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:25`
- **D12 — matriz presente.** O teste da API usa amostra C3 vazia e prova ausência do nome do caso novo. O teste das oito horas verifica o pareamento. Rubricas e valores da folha [nao verificado]. `app/escala/tests/test_o143_batida_sem_vinculo.py:36` · `app/escala/tests/test_o143_batida_sem_vinculo.py:98` · `app/escala/tests/test_o143_batida_sem_vinculo.py:255` · `app/escala/tests/test_o143_batida_sem_vinculo.py:320`

### FILA

1. **Consultas.** A obra acrescenta até três verificações de tranca e três de entrega por empresa, mais a carga em lote. Essa carga lê o histórico de batidas. A expedição consulta e trava por candidato. O N+1 do C3 com par e vínculo já existia, e o teste dá só uma marca aos cobertos. Total em frota [nao verificado]. `app/escala/services/previsto_cego.py:129` · `app/ponto/turnos.py:3167` · `app/escala/management/commands/lavrar_previsto_cego.py:69` · `app/escala/utils.py:2419` · `app/escala/tests/test_o143_batida_sem_vinculo.py:334`
2. **Mudança de corte — risco criado na expedição.** Cada lavra reclassifica pelo corte atual. Uma edição entre medir e enviar pode trocar a competência usada para o prazo, porque a empresa é relida. Pauta já criada guarda a data original. Corrida em banco [nao verificado]. `app/escala/services/previsto_cego.py:186` · `app/escala/management/commands/lavrar_previsto_cego.py:65` · `app/escala/management/commands/lavrar_previsto_cego.py:75`
3. **Tipos de `empresas` — limitação criada no leitor C14.** Lista, conjunto e queryset plano de PKs funcionam. Queryset de objetos `Empresa` exclui todas as C14. O C3 continua bruto nesse helper. Os chamadores HTML/PDF e vigia passam conjuntos de PKs. `app/escala/services/cadastro_realidade.py:723` · `app/escala/services/cadastro_realidade.py:737` · `app/escala/views.py:539` · `app/chamados/services/vigia_fio.py:193`
4. **C2 — cobertura do dublê.** A c2 só alterou testes. O E4 preserva as asserções de ordem e deduplicação, mas ignora o `Q`: confirmei que trocar `OR` por `AND` passa nele. O44 libera a leitura por arquivo. Na produção, a tranca só recorta C14 e suas pautas. As duas entradas de `CLASSIFICAR` usam a data civil da lavra. O pareamento continua na carga. `x_diff_c2.txt:1` · `app/chamados/tests/test_e4_c20.py:56` · `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:392` · `app/escala/services/previsto_cego.py:129` · `app/core/tests/test_medida_turno_do_par.py:381` · `app/ponto/turnos.py:3233`
5. **RED — lacuna de evidência da entrega.** O recorte c1 mostra `previsto` vivo, `noturno` e `retratada` tombando primeiro por contagem de consultas e `lista` com `KeyError`. Na c2, `volta rc=0` e o recorte do mutante mostra seis falhas, sem identificar a asserção-alvo. Confirmei com dublês que o patch por PK perde só o colaborador com previsto. A execução de cada mutante pelo motivo próprio fica [nao verificado]. `x_red_c1.txt:20` · `x_red_c1.txt:27` · `x_red.txt:1` · `app/escala/tests/test_o143_batida_sem_vinculo.py:160`

**Verificação.** Rodei 6 testes E4, 15 do Resolver e 60 checagens estruturais com classe-base de teste substituída. A sonda anterior registra 46 dias-colaborador, 45 fora da lista. O estado após a obra, a suíte com banco e o hash Git da cópia ficam [nao verificado]. `app/chamados/tests/test_e4_c20.py:52` · `app/ponto/tests/test_resolver_passa_na_frente.py:542` · `app/core/tests/test_medida_turno_do_par.py:632` · `x_dossie.md:19`

## 13/12 21:00 · sessao 08ab277f22ff · PECA-E-PISTA-1312-2100 · verificador · origem=Code

RESUMO: vermelho | proximo: definir se pista fora conta como ocupada e se a trava da fila livre pega o topo | onde: bin/suite.sh:501

**Texto minimo, pela tabela ONDE MORA**

1. **Entrada.** Em `CLAUDE.md:237`, troque `Passou nas tres = obra` por `(4) PECA PADRAO? Obra de bin/, .claude/, hook, wrapper, pista ou rito de pouso pergunta se ja existe peca padrao de mercado. Se existe, a obra e adota-la. Passou nas perguntas que cabem = obra`. Depois de `e fecha.` acrescente `Apos o pouso da PAR-PELO-TURNO, uma leitura do Codex lista bin/ no BACKLOG em tres baldes (troca por padrao, necessario, morto), com o custo em horas de cada um.` MENOS-E-MAIS e PADRAO-NA-CURA ja pedem simplicidade e padrao nomeado. O CONTRATO-DE-INSTRUMENTO continua exigivel para regra de pista nova, com cinco linhas no RELATO e uma conferencia Codex. `CLAUDE.md:109` `CLAUDE.md:61` `CLAUDE.md:175` `.claude/skills/fila-e-dossie/SKILL.md:36` `app/docs/PISTA.md:174`

2. **Pre-opus.** Em `.claude/skills/suite-e-pistas/SKILL.md:23`, depois do paragrafo `INTEIRA SO COM MOTIVO`, acrescente `Com pista3 e pista 2 sem vaga imediata por ocupacao, so despache a inteira de pre-opus depois do recorte e do verificador Codex verdes da mesma volta.` A VOLTA DO MEIO ja poe o recorte primeiro. O PRE-VERIFICADOR e Codex, e o opus final vem depois da inteira. A trava de conduta vale antes do despacho, inclusive se a rota acabaria na VM. A inteira de POUSO conserva a regra propria, so na pista. O registro antigo que ainda marca pouso na VM como vigente precisa alinhar o status ao corte posterior. `CLAUDE.md:101` `CLAUDE.md:146` `.claude/skills/cura-e-selos/SKILL.md:38` `.claude/skills/cura-e-selos/SKILL.md:50` `.claude/skills/suite-e-pistas/SKILL.md:16` `app/docs/CORTES.md:583` `app/docs/PROMPTS.md:3453`

3. **Fila livre.** Em `.claude/skills/fila-e-dossie/SKILL.md:29`, depois de `PAREI so em lei ou !`, acrescente `Com pista3 e pista 2 sem vaga imediata por ocupacao, na fila livre depois do topo da ORDEM VIVA, siga com entrada e dossie no Codex e adie construtor e suite de obra nova.` Essa frase entra como ressalva ao `puxa NA HORA` e ao `enche as livres` de VAGA-NUNCA-OCIOSA e CODEX-ASSUME. `Obra nova` ja delimita a trava. A protecao da obra em voo ja esta escrita. `CLAUDE.md:110` `.claude/skills/fila-e-dossie/SKILL.md:16` `.claude/skills/fila-e-dossie/SKILL.md:22` `.claude/skills/fila-e-dossie/SKILL.md:25` `.claude/skills/fila-e-dossie/SKILL.md:35`

4. **Volta superada.** Em `.claude/skills/paradas-e-avais/SKILL.md:53`, no item (a), apos `cancelar job na fila ou rodando de VOLTA SUPERADA da mesma obra`, acrescente `. Declarou a volta superada, cancele no ato a suite dela ainda rodando, pelo cancela no host do aceite`. O (a) ja autoriza cancelar job em fila ou rodando. O aval torna imediato o cancelamento da suite ainda rodando. O caso LOST consta na copia, e a rota registra host e job do aceite. `CLAUDE.md:110` `app/docs/PROMPTS.md:3892` `app/docs/RELATO.md:5150` `bin/suite.sh:678`

**Vagas e perguntas de lei**

- Sao **duas vagas por host**, em `pista3` e `pista` (pista 2). Vaga imediata significa `rodando + na fila < 2`. Com ambas cheias, o codigo tenta a menor estimativa dentro do limite de 30 min, ou menos se `--espera` baixar o limite. A leitura mais literal do aval exige **as duas pistas cheias**. `bin/suite.sh:506` `bin/suite.sh:514` `bin/suite.sh:553` `bin/suite.sh:589` `app/docs/PROMPTS.md:3426`
- **Uma pista fora e a outra cheia dispara as regras 2 e 3?** A) So com ocupacao confirmada nas duas, como na minuta. B) Sim, sempre que nenhuma pista tiver vaga imediata. O codigo distingue host fora de fila cheia. `bin/suite.sh:501` `bin/suite.sh:514` `bin/suite.sh:606`
- **A regra 3 segura tambem obra nova do topo da ORDEM VIVA?** A) So a fila depois do topo, como na minuta. B) Toda obra nova, inclusive a do topo. A escolha muda qual construtor pode sair com as pistas cheias. `.claude/skills/fila-e-dossie/SKILL.md:16` `.claude/skills/fila-e-dossie/SKILL.md:25` `x_aval.txt:1`

**Quem escreve e o que roda no pouso** [nao verificado]

- O texto espera o pouso da mudanca do wrapper e do disjuntor. A clausula ja atribui a construcao ao Codex para obra nova, com opus final completo e `APROVA-DIFF`. O wrapper da copia ainda grava so em `app/` e `bin/` e recusa `CLAUDE.md` e `.claude/` no inventario. `CLAUDE.md:297` `CLAUDE.md:302` `CLAUDE.md:304` `bin/codex_pergunta.sh:285` `bin/codex_pergunta.sh:1075` `bin/codex_pergunta.sh:1132`
- O selo que le as quatro mudancas e `test_claude_md_regras_preservadas.sh`, com `claude_md_linhas.ref` atualizado no mesmo commit. A bateria de host inclui `test_teto_construtores_fonte_unica.sh` para PARADA 6(c), `test_suite_sh.sh` para o comando canonico e os selos existentes de motivo, rota e pouso. No registro do corte como ato, entram `test_cortes_registrados.sh` e `test_leis_indice.sh`. `bin/tests/test_claude_md_regras_preservadas.sh:116` `bin/tests/test_teto_construtores_fonte_unica.sh:45` `bin/tests/test_suite_sh.sh:20` `bin/suite.sh:393` `bin/volta_intermediaria.sh:49` `bin/suite_impacto_host.sh:7` `bin/tests/test_suite_motivo.sh:2` `bin/tests/test_cortes_registrados.sh:16` `bin/tests/test_leis_indice.sh:5`

O anexo da a `inteira_j1` como superada as 20:42 e rodando as 20:49. O PRONTO pede commit e primeira aplicacao das quatro regras no RELATO. Estado atual da `inteira_j1`, host/job dela, hash Git da copia e resultados dos selos [nao verificado]. `x_aval.txt:1` [nao verificado]

## 13/12 20:57 · sessao 5a97aba564b4 · DP-LOTE-SEM-TRAVA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: alinhar a gravação do admin à ordem de travas e adiar o Web Push/FCM do repasse | onde: app/ponto/admin.py:18

### BLOQUEIO

1. **O POST fecha o ciclo do laudo c6a com lote e cron, mas cria um ciclo com o admin.** Lote, cron e POST agora pegam Colaborador antes de Disputa → Chamado → Justificativa. Já a edição do admin grava a Justificativa dentro da transação do formulário e o sinal tenta Empresa → Colaborador. Com célula existente e dia elegível, o POST pode segurar Colaborador esperando a Justificativa que o admin segura. Se o POST for a vítima, a exceção escapa da API. A porta administrativa é herdada e o par de concorrência com o POST é novo. Ocorrência, dinheiro errado, alteração de exportada e corrupção silenciosa [nao verificado]. `app/ponto/admin.py:18` · `app/config/urls.py:24` · `app/ponto/signals.py:204` · `app/ponto/services/cartorio.py:1081` · `app/api/views.py:1927` · `app/api/views.py:1952` · `app/ponto/services/justificativa.py:338` · `app/ponto/management/commands/processar_alertas_turno.py:397`
2. **O aviso à supervisão do laudo c6b foi corrigido. O aviso ao colaborador ainda pode escapar do rollback.** A lavra chama o emissor, que repassa a cobrança e pode enviar Web Push/FCM antes do commit. O envio é herdado. A obra ampliou a janela com o `atomic` do item e a c7 também pôs o sinal do POST dentro da transação da justificativa e do vínculo. Uma falha posterior pode deixar o colaborador com aviso de revisão sem a disputa correspondente. O teste registra só o aviso à supervisão e troca os dois envios ao colaborador por mocks. Dinheiro errado, alteração de exportada e ocorrência real [nao verificado]. `app/ponto/services/cartorio.py:2110` · `app/ponto/management/commands/detectar_ausencias.py:815` · `app/chamados/services/disputa_emissao.py:1334` · `app/chamados/services/disputa_emissao.py:1933` · `app/ponto/tests/test_dp_lote_api_e_push.py:90`

### FILA

1. **Vínculos e cron.** O POST pode devolver `ok` com uma pendente nova apontando para o chamado, enquanto o ponteiro inverso continua na terminal anterior. A guarda do apontamento ainda lê a instância antes da trava. O cron confirma a criação antes de anunciar e apontar, mas `pos_20` já registrado impede nova tentativa após falha. São caminhos herdados, com vínculo inconsistente silencioso possível. Efeito em dinheiro ou exportada [nao verificado]. `app/api/views.py:1964` · `app/chamados/services/vinculos.py:81` · `app/ponto/management/commands/processar_alertas_turno.py:315` · `app/ponto/management/commands/processar_alertas_turno.py:410`
2. **Decisão terminal.** Retorno e saída informada ainda podem repor `pendente`. A materialização pode aprovar uma terminal e gerar batida. São escritores de produção herdados. A mudança de estado é demonstrável no código. Efeito financeiro ou em exportada [nao verificado]. `app/ponto/services/regularizacao.py:93` · `app/ponto/services/triagem_batida.py:264` · `app/ponto/services/justificativa.py:505` · `app/ponto/services/justificativa.py:543`
3. **Sinal de Batida.** Ausência e Justificativa preservam lavras anteriores com um savepoint por dia. Batida sob transação externa segue sem esse isolamento. A exposição é herdada. Resposta do chamador, escrita parcial efetiva, dinheiro errado e alteração de exportada [nao verificado]. `app/ponto/signals.py:104` · `app/ponto/signals.py:172` · `app/ponto/signals.py:184`

### Demais verificações

- **Campos e significados.** App, web, cron, retorno e triagem escrevem `colaborador`, `data_turno`, `tipo` e `descricao` na criação ou atualização. A auto-rejeição também escreve `descricao`. O histórico do app e o painel DP exibem esses dados. DP e automações escrevem `status`. Só a decisão humana preenche os carimbos de autor e hora e, na rejeição, `motivo_rejeicao`. O modelo carimba criação e atualização. Cartório lê atualização como fato novo, enquanto o card DP a usa como data da decisão em linhas terminais. Folha lê o dia da aprovada. `app/api/views.py:1952` · `app/api/views.py:2039` · `app/ponto/views.py:1687` · `app/ponto/views.py:1815` · `app/ponto/services/justificativa.py:317` · `app/ponto/models.py:162` · `app/ponto/services/cartorio.py:413` · `app/ponto/services/fechamento.py:871`
- **Dia, texto e origem.** API, web e cron escrevem `chamado_origem`. O apontador grava `justificativa_relacionada` e `atualizado_em` no Chamado. DST lê os dois vínculos como união, a aprovação parte da origem e o fecho testa o ponteiro inverso. A busca lê módulo, estado vivo e dia pelo juiz existente, com prioridade à célula. O chamado de justificativa recebe texto e dia na abertura. A edição da justificativa atualiza o texto da própria linha. `app/ponto/services/justificativa.py:16` · `app/chamados/juizes.py:103` · `app/api/views.py:1935` · `app/ponto/views.py:1705` · `app/ponto/management/commands/processar_alertas_turno.py:399` · `app/chamados/services/vinculos.py:65` · `app/ponto/services/justificativa.py:54` · `app/ponto/services/justificativa.py:301` · `app/chamados/models.py:1333`
- **Ordem e 400.** Aprovações, rejeições, materialização, DST, sync, triagem e retorno serializam pelo Colaborador. O formulário web também começa por ele. Ausência ordinária pega Empresa → Colaborador → Ausência. Edição de Célula pega Colaborador → Célula. A lavra do POST adia o trecho que precisaria pedir Empresa depois de Colaborador. O 400 ambíguo sai antes de escrita e libera as travas ao fechar a transação externa. O topo acrescenta três `SELECT`s de trava. Censo de outros ciclos e custo total [nao verificado]. `app/api/views.py:1927` · `app/chamados/models.py:3201` · `app/ponto/views.py:1636` · `app/ponto/views.py:1871` · `app/ponto/services/justificativa.py:150` · `app/ponto/services/justificativa.py:363` · `app/ponto/services/ausencia.py:75` · `app/ponto/portas/celula.py:701` · `app/ponto/services/cartorio.py:2426`
- **Exceção no POST.** Se escapar antes do commit, voltam a justificativa, o vínculo, o chamado criado no ato e as escritas da lavra na transação. O sucesso de 200 fica depois do `atomic`. Na base, uma falha no apontamento podia deixar chamado e justificativa já gravados. Erro absorvido pelo sinal desfaz a lavra daquele dia e permite confirmar a justificativa. Se a linha já foi decidida, o POST cria outra pendente com `batida_entrada=NULL`, permitida pelas duas chaves. Tela exibida pelo app em falha [nao verificado]. `app/api/views.py:1927` · `app/api/views.py:1952` · `app/ponto/models.py:190` · `app/ponto/signals.py:104`
- **Push da supervisão.** Uma chamada por passagem elegível do emissor, após o commit externo ou na hora em autocommit. Empresa, título, corpo e URL são os mesmos. Grupos e usuários são consultados na hora do envio, então a lista efetiva pode variar entre registro e commit. Exceção do envio registra `colab` no stderr. Falhas de Web Push tratadas internamente seguem a regra anterior. Entrega efetiva e envio único por chamado [nao verificado]. `app/ponto/management/commands/detectar_ausencias.py:787` · `app/chamados/push_utils.py:49` · `app/chamados/push_utils.py:89`
- **REDs e selos.** As duas corridas caem na base e no mutante 01 pela espera no Colaborador. O 02 cai pelos `update_fields`; o teste mede as colunas escritas. Na base, a corrida isolada permite sobrescrever os quatro campos da decisão. No 03, preserva os campos mas devolve o ID antigo. Base e 04 permitem o aviso antes do rollback. O selo sem banco conserva dia da célula, dia declarado e ambiguidade, com dublês novos para o `atomic` e a releitura. Na base, a asserção nova de chamada à trava falha antes das antigas. O C10 conserva a virada e perdeu a checagem simulada da ordem, hoje coberta em SQL. O recorte relata 150 verdes e os quatro mutantes mortos. Primeira asserção executada, suíte completa e identidade Git da cópia [nao verificado]. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:68` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:291` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:442` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:464` · `app/ponto/tests/test_dp_lote_api_e_push.py:106` · `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:138` · `app/ponto/tests/test_dia_batida_leitores_c10.py:267` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:1193` · `x_red.txt:2`
- **Escopo.** A c7 reutiliza juiz e apontador e mantém a autenticação, o texto HTTP e a permissão do DP. O log do push ganha o ID solicitado. Na obra inteira, a contagem passa a deduplicar PK e distinguir já decididas, inexistentes e inválidas. Nova dispensa no selo sem banco [nao verificado]. `app/api/views.py:1898` · `app/api/views.py:1925` · `app/api/views.py:1972` · `app/ponto/views.py:1963` · `app/ponto/views.py:1974` · `app/ponto/management/commands/detectar_ausencias.py:800` · `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:143`

## 13/12 20:51 · sessao 25bd5e9b72e4 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda na sombra | onde: bin/sombra.sh:618

```python
import json
import logging
import re
import sys
from contextlib import contextmanager, redirect_stderr, redirect_stdout
from copy import copy
from datetime import date, datetime, time, timedelta
from decimal import Decimal
from io import StringIO
from unittest.mock import patch

from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone

from colaboradores.models import Colaborador
from core import feriados, regua_cct
from escala import alimentacao
from escala.models import EscalaColaborador
from escala.utils import intervalo_declarado_do_dia, minutos_previstos_do_dia
from ponto import turnos
from ponto.calculador.nucleo import periodos_do_resultado
from ponto.janelas import janela_atual, janela_fechamento
from ponto.models import DecisaoHE, DiaPago, FechamentoMensal
from ponto.motor_calculo_v2 import Motor12x36ComEscala, MotorBase
from ponto.services.dia_pago import CAMPOS
from ponto.services.fechamento import (
    MARCOS,
    apurar_por_fatia,
    marcos_da_competencia,
    recalcular_fechamento_mes,
)

# x_motor_casos_he.py.txt:12 e x_casos_medidos.txt:2
ALVO = (
    (278, 2, 8, "2026-07-24"),
    (442, 2, 8, "2026-08-19"),
    (570, 2, 9, "2026-08-22"),
    (820, 2, 9, "2026-09-03"),
    (876, 3, 9, "2026-09-13"),
    (599, 2, 10, "2026-10-16"),
    (788, 2, 10, "2026-09-30"),
    (992, 2, 10, "2026-10-16"),
)
ANO = 2026
UM = timedelta(days=1)
PAD = 3 * UM
EC820 = {949, 1380}
TIPOS = {"E", "S"}
PAPEIS_ATA = {"E", "S", "Ei", "Si", "X", "Xi"}
DECISOES = {"autorizado", "nao", "desconhecida"}
CARIMBO = re.compile(r"(?:relogio|legais|semanal_44|\?)"
                     r"\|p5h=[01?]\|hr=[01?]\|fd=[01?]")


def codigo(valor, permitidos):
    return valor if valor in permitidos else None


def valor_json(valor):
    if isinstance(valor, datetime):
        return (timezone.localtime(valor) if timezone.is_aware(valor) else valor).isoformat()
    if isinstance(valor, (date, time)):
        return valor.isoformat()
    if isinstance(valor, Decimal):
        return float(valor)
    raise TypeError(type(valor).__name__)


def marca(batida):
    if batida is None:
        return None
    return {"id": turnos.identidade_da_batida(batida), "instante": batida.timestamp}


def dias(de, ate):
    return (de + i * UM for i in range((ate - de).days + 1))


def lote_do_caso(colab, dia):
    # app/ponto/turnos.py:3188
    de = timezone.make_aware(datetime.combine(dia - UM, time.min))
    ate = timezone.make_aware(datetime.combine(dia + UM, time.max))
    return list(turnos.batidas_apuraveis(colab, de, ate).order_by("timestamp", "pk"))


def batidas_publicadas(lote):
    return [
        dict(marca(b), pk=b.pk, tipo=codigo(b.tipo, TIPOS), intervalo=b.is_intervalo)
        for b in lote
    ]


def cadastro(colab, de, ate, incluir=()):
    celulas = alimentacao.celulas_do_periodo([colab.pk], de, ate)
    ids = {c.escala_geradora_id for c in celulas.values() if c.escala_geradora_id}
    escalas = alimentacao.escalas_do_periodo(colab.pk, de, ate, mais=ids.union(incluir))
    return celulas, sorted(escalas, key=lambda ec: ec.data_inicio)


def dna_do_dia(colab, dia, celulas, escalas, folgas=None):
    # app/escala/models.py:1109 e app/escala/utils.py:2370
    cel = celulas.get((colab.pk, dia))
    dna = (cel.dna or {}) if cel else {}
    dono = alimentacao.vinculo_do_dia(colab.pk, dia, escalas, celulas=celulas)
    marcos = dna.get("marcos") or {}
    return dict(
        dia=dia, celula=cel.pk if cel else None, trabalha=cel.trabalha if cel else None,
        geradora=cel.escala_geradora_id if cel else None, vinculo=dono.pk if dono else None,
        dna_versao=dna.get("dna_versao"), dna_intervalo_livre=dna.get("intervalo_livre"),
        dna_marcos={k: marcos.get(k) for _, k in CelulaDia.chaves_do_turno()},
        previsto=minutos_previstos_do_dia(colab, dia, celulas=celulas, folgas=folgas, escalas=escalas),
        intervalo_declarado=intervalo_declarado_do_dia(
            colab, dia, celulas=celulas, folgas=folgas, escalas=escalas),
        cadastros=[
            dict(vinculo=ec.pk, tipo_escala=ec.tipo_escala_id, ciclo=ec.tipo_escala.tipo_ciclo,
                 vigencia=[ec.data_inicio, ec.data_fim],
                 cobre=alimentacao.vinculo_cobre_a_data(ec, dia),
                 marcos_hi_hf_hii_hfi=ec.marcos_do_dia(dia, celulas=celulas))
            for ec in escalas
            if ec.pk in (EC820 if colab.pk == 820 else ())
            or alimentacao.vinculo_cobre_a_data(ec, dia)
        ],
    )


def linha_financeira(obj, extras=()):
    if obj is None:
        return None
    return {k: getattr(obj, k) for k in ("pk", *CAMPOS, *extras) if hasattr(obj, k)}


def gravado(colab, mes, dia):
    # app/ponto/models.py:315,401 e app/ponto/services/dia_pago.py:399
    consulta = DiaPago.objects.filter(colaborador_id=colab.pk, mes=mes, ano=ANO)
    consulta = consulta.filter(Q(data=dia, tipo=DiaPago.TIPO_DIA) | Q(tipo=DiaPago.TIPO_AJUSTE))
    linhas = []
    for linha in consulta.order_by("tipo", "versao", "pk"):
        linhas.append(dict(
            linha_financeira(linha, ("data", "lavrado_em", "furo_apurado")),
            tipo=codigo(linha.tipo, {DiaPago.TIPO_DIA, DiaPago.TIPO_AJUSTE}),
            versao=codigo(linha.versao, {"motor", "oraculo"}),
            versao_motor=linha.versao_motor if CARIMBO.fullmatch(linha.versao_motor or "") else None,
        ))
    mensal = FechamentoMensal.objects.filter(colaborador_id=colab.pk, mes=mes, ano=ANO).first()
    valor = linha_financeira(mensal, ("horas_extras", "turnos_abertos", "semanas_dsr_ok",
                                     "semanas_dsr_perdido", "derivado_em", "atualizado_em"))
    if valor is not None:
        valor["status"] = codigo(mensal.status, {"aberto", "aprovado", "exportado"})
    marcos = marcos_da_competencia(colab.empresa_id, mes, ANO)
    return dict(dia_pago=linhas, mensal=valor, marcos_competencia={k: marcos[k] for k in MARCOS})


def decisoes_vigentes(colab, de, ate):
    # app/ponto/models.py:1282 e app/ponto/motor_calculo_v2.py:1643
    qs = DecisaoHE.objects.vigentes().filter(colaborador_id=colab.pk, data__range=(de, ate))
    return [
        dict(pk=d.pk, dia=d.data, estado=codigo(d.estado, DECISOES),
             origem=codigo(d.origem, {"admin", "sistema"}), minutos=d.minutos_na_decisao,
             decidida_em=d.decidida_em, atualizada_em=d.atualizada_em)
        for d in qs.order_by("data", "pk")
    ]


class Observacao:
    # x_motor_casos_he.py.txt:19 e app/ponto/services/fechamento.py:369,418,456
    def __init__(self):
        self.juizos = []
        self.fatias = []
        self.reguas = {}
        self.convencoes = {}
        self.apuracao = None

    def perfil(self, frame, evento, retorno):
        if evento != "return" or retorno is None:
            return
        codigo_frame = frame.f_code
        locais = frame.f_locals
        pai = frame.f_back

        if codigo_frame is regua_cct.regua_para.__code__ and pai is not None:
            if pai.f_code is regua_cct.get_motor_cct.__code__:
                sindicato = locais.get("sind")
                self.convencoes[id(pai)] = sindicato.pk if sindicato else None
        elif codigo_frame is regua_cct.get_motor_cct.__code__:
            self.reguas[retorno] = (
                locais["competencia"], bool(locais["ativa"]), self.convencoes.pop(id(frame), None),
            )
        elif codigo_frame is MotorBase._turnos_do_juiz.__code__:
            vinculo = locais["escala_colaborador"]
            self.juizos.append((
                locais["self"], vinculo, locais["data_ini"], locais["data_fim"], retorno,
                1 if pai and pai.f_code is apurar_por_fatia.__code__ else 0,
            ))
        elif codigo_frame is MotorBase.calcular_mes.__code__ and pai is not None:
            if pai.f_code is apurar_por_fatia.__code__:
                self.fatias.append((
                    locais["self"], locais["escala_colaborador"], locais["data_ini"],
                    locais["data_fim"], retorno, tuple(locais["jornadas_he"]),
                ))
        elif codigo_frame is apurar_por_fatia.__code__:
            self.apuracao = retorno

    @contextmanager
    def ativo(self):
        anterior = sys.getprofile()
        try:
            sys.setprofile(self.perfil)
            yield
        finally:
            sys.setprofile(anterior)


def teto(c9):
    return None if c9 is None else c9._asdict()


def par_no_recorte(identidade, ids):
    return bool(identidade and any(ponta in ids for ponta in identidade))


def juizo_publicado(turno, vinculo):
    # app/ponto/turnos.py:43,515,1324,1613
    pausas = turnos.intervalos_do_turno(turno, com_batidas=True)
    return dict(
        dia=turno.data_turno, vinculo=vinculo, par=turno.identidade,
        entrada=marca(turno.entrada), saida=marca(turno.saida),
        aberto=turno.aberto, cruza_meia_noite=turno.cross_meianoite,
        fecho_posicional=turno.fecho_posicional, saida_posicional=turno.saida_posicional,
        c9=teto(turno.c9), pausas=[(marca(a), marca(z)) for a, z in pausas],
        marcas=[
            dict(marca(b), entrada=b is turno.entrada, saida=b is turno.saida,
                 papel_ata=codigo(getattr(b, "_papel_ata", None), PAPEIS_ATA),
                 interna_pelo_juiz=bool(getattr(b, "_intra_dur", False)))
            for b in turno.batidas
        ],
    )


def pontas_publicadas(periodo):
    return [
        dict(par=m.ponta.identidade, batida=m.ponta.batida, marco=m.ponta.marco,
             sentido=codigo(m.ponta.sentido, {"antes", "depois", "entrada", "saida", "E", "S"}),
             decisao=codigo(m.ponta.decisao, DECISOES), medida=m.medida, pendente=m.pendente)
        for m in periodo.medidas_das_pontas
    ]


def par_publicado(motor, esc, resultado, periodo):
    # app/ponto/motor_calculo_v2.py:220,1153,2059,2109,3175,3344
    dia = resultado.dia_da_jornada.get(id(periodo))
    identidade = periodo.identidade_par
    julgado = motor._turnos_por_par_calc.get(identidade)
    trechos = periodo.particao_do_par
    grupo = periodo.grupo_he
    return dict(
        dia=dia, vinculo=esc.pk, par=identidade, entrada=periodo.entrada, saida=periodo.saida,
        aberto=periodo.turno_aberto, folga=periodo.folga_trabalhada, c9=teto(periodo.c9),
        estado=periodo.estado_par,
        dia_juiz=julgado.data_turno if julgado else None,
        par_juiz=julgado.identidade if julgado else None,
        saida_juiz=marca(julgado.saida) if julgado else None,
        envelope=identidade == julgado.identidade if julgado else None,
        grupo_he=dict(entrada=grupo[0], par=grupo[1]) if grupo else None,
        previsto=motor._jornada_do_dia(dia) if dia else None,
        intervalo_declarado=motor._intervalo_descontado_no_dia(dia) if dia else None,
        decisao_aplicada=codigo(motor._decisao_he_no_dia(dia), DECISOES) if dia else None,
        pausa_julgada=periodo.pausa_julgada, pausa_descontada=periodo.intra_descontada,
        intra_devida=periodo.intra_devida, intra_indenizada=periodo.minutos_intrajornada_indenizada,
        trabalhado=periodo.minutos_trabalhados, base=periodo.minutos_base_da_he,
        fim_base=periodo.saida_da_base_da_he, fora_janela=periodo.minutos_fora_janela,
        noturno_relogio=periodo.minutos_noturnos_relogio,
        noturno_legal=periodo.minutos_noturnos_legais,
        he50=periodo.minutos_extra_50, he100=periodo.minutos_extra_100,
        he100_feriado=periodo.minutos_extra_100_feriado,
        he50_noturna=periodo.minutos_extra_50_noturna, he100_noturna=periodo.minutos_extra_100_noturna,
        cauda_autorizada=periodo.minutos_cauda_autorizada,
        cauda_autorizada_noturna=periodo.minutos_noturnos_da_cauda_autorizada,
        retirada_dobra=periodo.minutos_retirados_da_dobra, banco=periodo.contribuicao_ao_banco,
        pontas=pontas_publicadas(periodo),
        particao=[
            dict(inicio=t.inicio, fim=t.fim, papel=t.papel, par=t.par[2],
                 creditado=t.papel in ("base", "cauda"),
                 pausa_julgada=t.pausa_julgada, pausa_descontada=t.pausa_descontada,
                 vao_sem_gozo=t.vao_sem_gozo)
            for t in trechos
        ],
    )


def publicar(obs, colab, dia, lote, emitir):
    if obs.apuracao is None or not obs.fatias:
        raise LookupError
    ids = {turnos.identidade_da_batida(b) for b in lote}
    def perto(turno):
        return turno.data_turno == dia or any(turnos.identidade_da_batida(b) in ids for b in turno.batidas)

    dias_decisao = {dia - UM, dia, dia + UM}
    for motor, esc, de, ate, julgados, modo in obs.juizos:
        selecionados = [t for t in julgados if perto(t)]
        if not selecionados and not (colab.pk == 820 and esc and esc.pk in EC820 and modo == 2):
            continue
        usadas = {turnos.identidade_da_batida(b) for t in selecionados for b in t.batidas}
        emitir("JUIZ", modo=modo, fatia=[de, ate], vinculo=esc.pk if esc else None,
               motor=type(motor).__name__, envelope_max_s=turnos.ENVELOPE_FECHO_SEGUNDOS,
               atas_recusadas=sorted(d for d in julgados.atas_recusadas if dia - UM <= d <= dia + UM),
               turnos=[juizo_publicado(t, esc.pk if esc else None) for t in selecionados],
               marcas_sem_turno=[
                   dict(marca(b), papel_ata=codigo(getattr(b, "_papel_ata", None), PAPEIS_ATA),
                        eco=bool(getattr(b, "_eco_flush", False)))
                   for b in julgados.batidas
                   if turnos.identidade_da_batida(b) in ids - usadas
               ])

    elegiveis = 0
    fechados = set()
    for motor, esc, de, ate, resultado, grupos in obs.fatias:
        pares = [p for p in periodos_do_resultado(resultado)
                 if resultado.dia_da_jornada.get(id(p)) == dia or par_no_recorte(p.identidade_par, ids)]
        if not pares and not de <= dia <= ate:
            continue
        data_regua, ativa, convencao = obs.reguas[motor]
        versao = motor._versao_he_para(dia)
        elegiveis += int(type(motor) is Motor12x36ComEscala
                         and esc.tipo_escala.tipo_ciclo == "12x36" and versao == 6)
        emitir("REGUA", fatia=[de, ate], data_regua=data_regua, vinculo=esc.pk,
               motor=type(motor).__name__, ciclo=esc.tipo_escala.tipo_ciclo, versao_he=versao,
               regime=codigo(colab.empresa.regime_trabalhista, {"clt", "cct"}),
               cct_ativa=ativa, convencao_id=convencao, prorrogacao=motor.prorrogacao_noturna_pos5h,
               fator=motor.fator_hora_noturna, feriado=motor.eh_feriado(dia),
               dobra=motor._feriado_dobra_no_dia(dia), dobra_cadastrada=motor.feriado_em_dobra)
        for p in pares:
            linha = par_publicado(motor, esc, resultado, p)
            if linha["dia"] is not None:
                dias_decisao.add(linha["dia"])
            if linha["dia"] == dia and p.saida is not None and not p.turno_aberto:
                fechados.add(p.identidade_par)
            emitir("PAR", fatia=de, **linha)
        for d, grupo in grupos:
            if d == dia or any(par_no_recorte(p.identidade_par, ids) for p, _ in grupo):
                emitir("GRUPO", fatia=de, dia=d, vinculo=esc.pk,
                       membros=[{"par": p.identidade_par, "base": base} for p, base in grupo])

    r = obs.apuracao.resultado
    emitir("APURACAO", fechados_no_dia=len(fechados), fatias_elegiveis=elegiveis,
           saldo_banco_motor_h=r.saldo_banco_horas, reflexo_dsr_motor_h=r.horas_reflexo_dsr,
           anomalias=len(r.anomalias))
    emitir("DECISAO", linhas=decisoes_vigentes(colab, min(dias_decisao), max(dias_decisao)))
    return elegiveis


def perguntar_820(obs, colab, dia, lote, celulas, escalas, montar):
    if colab.pk != 820:
        return
    por_id = {ec.pk: ec for ec in escalas}
    for pk in sorted(EC820):
        ec = por_id[pk]
        de, ate = dia - UM, dia + UM
        motor = montar(ec, de, ate)
        julgamento = motor._turnos_do_juiz(lote, de, ate, ec.tipo_escala, ec, colab.pk)
        obs.juizos.append((motor, ec, de, ate, julgamento, 2))


def fabricar(colab, ini, fim, celulas, escalas, folgas, calendario, vinculo_em_memoria=False):
    # Interfaces de alimentação em app/ponto/services/fechamento.py:947 e
    # app/ponto/services/espelho.py:1077. A fábrica continua dona dos parâmetros.
    def montar(esc, de, ate):
        previstos = {d for d in dias(de, ate)
                     if esc.eh_dia_trabalho(d, celulas=celulas, folgas=folgas)}
        motor = regua_cct.get_motor_cct(
            colab, de, tipo_escala=esc.tipo_escala, feriados=calendario,
            datas_previstas_trabalho=previstos,
        )
        motor.celulas_alimentadas = celulas
        motor.folgas_alimentadas = folgas
        if vinculo_em_memoria:
            for d in dias(ini - PAD, fim + PAD):
                motor._previsto_min[d] = minutos_previstos_do_dia(
                    colab, d, celulas=celulas, folgas=folgas, escalas=escalas)
                motor._intervalo_desc_min[d] = intervalo_declarado_do_dia(
                    colab, d, celulas=celulas, folgas=folgas, escalas=escalas)
        return motor

    return montar


def historico(colab, mes, dia, emitir):
    lote = lote_do_caso(colab, dia)
    emitir("BATIDA", linhas=batidas_publicadas(lote))
    emitir("GRAVADO", **gravado(colab, mes, dia))
    ini, fim = janela_fechamento(mes, ANO, colab.empresa)
    celulas, escalas = cadastro(colab, ini - PAD, fim + PAD, EC820 if colab.pk == 820 else ())
    for d in dias(dia - UM, dia + UM):
        emitir("DNA", **dna_do_dia(colab, d, celulas, escalas))

    obs = Observacao()
    with obs.ativo():
        devido = recalcular_fechamento_mes(
            mes, ANO, empresa_id=colab.empresa_id, colaborador_ids=[colab.pk],
            somente_leitura=True, lavrar_dias_pagos=False, calcular_devido=True,
            retornar_objeto=True, propagar_falha=True, agora=timezone.now(),
        )
        if colab.pk == 820:
            calendario = feriados.feriados_do_colab(colab, ini - PAD, fim + PAD,
                                                    vinculos=escalas, celulas=celulas)
            montar = fabricar(colab, ini, fim, celulas, escalas, None, calendario)
            perguntar_820(obs, colab, dia, lote, celulas, escalas, montar)
    publicar(obs, colab, dia, lote, emitir)
    emitir("DEVIDO", mensal=linha_financeira(devido.get(colab.pk)))


def deslocar_instante(instante, salto):
    local = timezone.localtime(instante)
    return timezone.make_aware(local.replace(tzinfo=None) + salto, timezone.get_current_timezone())


def deslocar_blob(obj, salto):
    # Datas das lâmpadas em app/ponto/management/commands/gerar_celulas.py:69.
    # A ata também pode carregar instante_batida, app/escala/utils.py:335.
    if isinstance(obj, list):
        return [deslocar_blob(v, salto) for v in obj]
    if isinstance(obj, dict):
        novo = {}
        for k, v in obj.items():
            if k in {"instante", "instante_batida"} and isinstance(v, str):
                instante = datetime.fromisoformat(v)
                novo[k] = (deslocar_instante(instante, salto) if timezone.is_aware(instante)
                           else instante + salto).isoformat()
            else:
                novo[k] = deslocar_blob(v, salto)
        return novo
    return obj


def transposto(colab, mes, origem, emitir):
    # x_casos_e_itens.md:26. A semana inteira preserva o dia da semana.
    alvo = 11 if mes in (8, 9) else 12
    ini, fim = janela_fechamento(alvo, ANO, colab.empresa)
    ini_origem, _ = janela_fechamento(mes, ANO, colab.empresa)
    salto = timedelta(weeks=round((ini - ini_origem).days / 7))
    dia = origem + salto
    if janela_atual(dia, colab.empresa) != (ini, fim):
        raise ValueError
    emitir("DESTINO", origem=origem, dia=dia, competencia=alvo, janela=[ini, fim], salto_dias=salto.days)

 

[truncado em 20000 de 26649 caracteres]

## 13/12 20:46 · sessao 0c4742bc56c3 · DIA-ERRO-ENTRADA-DA-SAIDA · leitura · origem=Code

RESUMO: achado | bloqueia 1 | proximo: rodar a sonda e medir a exposicao no TXT entregue | onde: app/ponto/services/justificativa.py:173

O envelope aceita um arquivo do chamador e a opção `--sombra`. Recusa argumentos extras, caminho iniciado por `-`, arquivo inexistente ou que não consegue abrir, dono divergente e árvore sem `manage.py`. Executa no schema `juliani` com a role `leitor` e devolve stdout e stderr combinados, com filtro de avisos. O wrapper do Codex raspa essa saída antes de anexá-la. O envelope mantém arquivo de credencial e trilha próprios. [bin/sonda_leitura.sh:65](/home/ronald/codex_ws/9dc391ff329f2d0ae228e97cea00acc407095b78/bin/sonda_leitura.sh:65) · `bin/sonda_leitura.sh:84` · `bin/sonda_leitura.sh:134` · `bin/sonda_leitura.sh:233` · `bin/sonda_leitura.sh:249` · `bin/codex_pergunta.sh:872`

**Universo.** A lê todas as pendentes com saída informada e vínculo de batida gerada nulo. B usa `aprovada_em` desde 01/10/2026, inclusive, no fuso do projeto. Aprovadas com saída e sem carimbo ficam num contador à parte. A empresa é a do cadastro atual. A sonda carrega o histórico apurável inteiro dos colaboradores de A e dos de B com vínculo gerado, em lotes de 32. `app/ponto/models.py:140` · `app/ponto/models.py:168` · `app/colaboradores/models.py:321` · `app/config/settings/base.py:94` · `app/ponto/turnos.py:3001` · `app/ponto/turnos.py:3149`

**Leitura do JSON.** `empresa_id: null` é o total, e os pares distintos usam o `data_turno` gravado. B separa a saída informada em dia posterior ao gravado. C também mostra a virada do par canônico quando ele existe e a entrega K6 das competências gravada, canônica e civil. A competência sai como `[AAAAMM, entregue]`. Nas amostras de B, cada linha traz o ID do colaborador, a virada do par canônico e essas três competências, nessa ordem. `app/ponto/models.py:148` · `app/ponto/turnos.py:319` · `app/ponto/turnos.py:3233` · `app/ponto/janelas.py:69` · `app/folha/export.py:668`

A aprovação pode ficar sem vínculo de saída, e o campo também é limpo se a batida vinculada for apagada. A justificativa guarda o carimbo da aprovação, e o serviço tenta enviar o aviso. O recebimento do aviso, o estado na data da aprovação e o impacto financeiro estão **[nao verificado]**. Conferi a sintaxe e a agregação com dados simulados. A execução no Django e os números de produção estão **[nao verificado]**. `app/ponto/models.py:168` · `app/ponto/services/justificativa.py:173` · `app/ponto/services/justificativa.py:225` · `app/ponto/services/justificativa.py:259`

```python
import json
import logging
from collections import defaultdict
from datetime import datetime
from heapq import merge
from itertools import chain, islice, zip_longest
from operator import attrgetter
from types import SimpleNamespace

from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone

from colaboradores.models import Empresa
from folha.export import competencia_entregue
from folha.models import ExportacaoDominio, anotar_vigencia
from ponto.janelas import janela_atual
from ponto.models import Justificativa
from ponto.turnos import (
    _carregar_dias_das_batidas,
    _versao_reapresentada,
    batidas_apuraveis,
    data_local,
)

LIMITE = 30
LOTE = 32
A_GRUPOS = (
    'A_universo', 'A_entrada_apuravel', 'A_vinculo_ausente',
    'A_vinculo_retratado', 'A_vinculo_outro_colaborador', 'A_vinculo_tipo_invalido',
    'A_vinculo_inapuravel', 'A_saida_sem_par', 'A_dia_divergente',
    'A_sem_par_ou_dia_divergente', 'A_afetadas',
)
B_GRUPOS = (
    'B_universo', 'B_sem_batida_gerada', 'B_gerada_vinculo_invalido',
    'B_gerada_retratada', 'B_dia_canonico_indisponivel',
    'B_dia_divergente', 'B_dia_confere',
)
VIRADAS = ('com_virada_informada', 'sem_virada_informada')


class Contagem:
    def __init__(self):
        self.n = 0
        self.pares = set()
        self.casos = []

    def incluir(self, j, caso=None):
        self.n += 1
        self.pares.add((j.colaborador_id, j.data_turno))
        if caso is not None and len(self.casos) < LIMITE:
            self.casos.append(caso)

    def resultado(self):
        saida = dict(
            justificativas=self.n,
            colaboradores=len({c for c, _ in self.pares}),
            pares_colaborador_dia_gravado=len(self.pares),
        )
        if self.casos:
            saida.update(casos=self.casos, casos_omitidos=self.n - len(self.casos))
        return saida


def problemas_entrada(j):
    entrada = j.batida_entrada
    if entrada is None:
        return ['A_vinculo_ausente']
    return [grupo for grupo, problema in (
        ('A_vinculo_retratado', not batidas_apuraveis(None, batidas=[entrada])),
        ('A_vinculo_outro_colaborador', entrada.colaborador_id != j.colaborador_id),
        ('A_vinculo_tipo_invalido', entrada.tipo != 'E'),
    ) if problema]


def competencias(j, empresa, canonico, civil):
    chaves = []
    for dia in (j.data_turno, canonico, civil):
        if dia is None:
            chaves.append(None)
        else:
            _, fim = janela_atual(dia, empresa)
            chaves.append((empresa.pk, fim.month, fim.year))
    return tuple(chaves)


def entregas_em_lote(chaves):
    if not chaves:
        return {}
    empresas, meses, anos = map(set, zip(*chaves))
    registros = ExportacaoDominio.objects.filter(
        empresa_id__in=empresas, mes__in=meses, ano__in=anos,
    ).only('empresa', 'mes', 'ano', 'gerado_em', 'invalidada_em').order_by()
    por_chave = defaultdict(list)
    registros = [r for r in registros if (r.empresa_id, r.mes, r.ano) in chaves]
    for r in anotar_vigencia(registros):
        por_chave[r.empresa_id, r.mes, r.ano].append(r)
    return {k: competencia_entregue(*k, exportacoes=por_chave[k]) for k in chaves}


def medir():
    empresas = Empresa.objects.only('dia_inicio_competencia').in_bulk()
    corte = timezone.make_aware(datetime(2026, 10, 1))
    pendente = Q(status='pendente', batida_gerada__isnull=True)
    aprovada = Q(status='aprovada') & (
        Q(aprovada_em__gte=corte) | Q(aprovada_em__isnull=True)
    )
    qs = (
        Justificativa.objects.filter(pendente | aprovada, saida_informada__isnull=False)
        .select_related('colaborador', 'batida_entrada', 'batida_gerada')
        .only(
            'status', 'aprovada_em', 'data_turno', 'saida_informada',
            'colaborador__empresa', 'batida_entrada__colaborador',
            'batida_entrada__tipo', 'batida_entrada__retratada_em',
            'batida_gerada__colaborador', 'batida_gerada__tipo',
            'batida_gerada__retratada_em', 'batida_gerada__timestamp',
        )
        .order_by('pk')
    )
    por_colab = defaultdict(list)
    for j in qs.iterator(chunk_size=1000):
        por_colab[j.colaborador_id].append(j)

    grupos = defaultdict(lambda: defaultdict(Contagem))
    por_competencia = defaultdict(lambda: defaultdict(Contagem))

    def marcar(j, grupo, caso=None):
        for escopo in (None, j.colaborador.empresa_id):
            grupos[escopo][grupo].incluir(j, caso)

    achados_b = []
    universo_historico = dict(colaboradores=0, batidas_apuraveis=0, tentativas_distintas=0)
    colaboradores = iter(sorted(por_colab))
    while ids := list(islice(colaboradores, LOTE)):
        tentativas = defaultdict(lambda: defaultdict(list))
        aprovadas = []
        for cid in ids:
            for j in por_colab.pop(cid):
                if j.status == 'pendente':
                    tentativas[cid][j.saida_informada].append(j)
                elif j.aprovada_em is not None:
                    aprovadas.append(j)
                else:
                    marcar(j, 'B_fora_do_recorte_sem_aprovada_em')

        ids_b = {j.colaborador_id for j in aprovadas if j.batida_gerada_id is not None}
        ids_historico = ids_b | tentativas.keys()
        historico = defaultdict(list)
        if ids_historico:
            bats = (
                batidas_apuraveis(None).filter(colaborador_id__in=ids_historico)
                .order_by('colaborador_id', 'timestamp', 'pk')
            )
            for b in bats.iterator(chunk_size=2000):
                historico[b.colaborador_id].append(b)
            universo_historico['colaboradores'] += len(ids_historico)
            universo_historico['batidas_apuraveis'] += sum(map(len, historico.values()))

        mapas = _carregar_dias_das_batidas(ids_b, batidas_lidas={None: historico}) if ids_b else {}
        viradas_no_par = {
            (cid, t.saida.pk, t.data_turno): t.cross_meianoite
            for cid, (turnos, _) in mapas.items()
            for t in turnos if t.entrada is not None and t.saida is not None
        }
        for j in aprovadas:
            virada = VIRADAS[0] if data_local(j.saida_informada) > j.data_turno else VIRADAS[1]
            marcar(j, 'B_universo')
            marcar(j, ('B_universo', virada))
            b = j.batida_gerada
            dia = None
            virada_canonica = None
            civil = data_local(j.saida_informada)
            if b is None:
                grupo = 'B_sem_batida_gerada'
            elif b.tipo != 'S' or b.colaborador_id != j.colaborador_id:
                grupo = 'B_gerada_vinculo_invalido'
            else:
                civil = data_local(b.timestamp)
                _, dias = mapas.get(j.colaborador_id, ((), {}))
                dia = dias.get(b.pk)
                virada_canonica = viradas_no_par.get((j.colaborador_id, b.pk, dia))
                if not batidas_apuraveis(None, batidas=[b]):
                    grupo = 'B_gerada_retratada'
                elif dia is None:
                    grupo = 'B_dia_canonico_indisponivel'
                elif dia != j.data_turno:
                    grupo = 'B_dia_divergente'
                else:
                    marcar(j, 'B_dia_confere')
                    marcar(j, ('B_dia_confere', virada))
                    continue
            marcar(j, 'afetadas_A_ou_B')
            chaves = competencias(j, empresas[j.colaborador.empresa_id], dia, civil)
            achados_b.append((j, grupo, virada, virada_canonica, chaves))

        # Uma tentativa T1 por colaborador por rodada, depois das gravadas no empate.
        rodadas = zip_longest(*(por_instante.items() for por_instante in tentativas.values()))
        for rodada in rodadas:
            ativas = {cid: item for cid, item in zip(tentativas, rodada) if item is not None}
            universo_historico['tentativas_distintas'] += len(ativas)
            versoes = []
            for cid, (instante, _) in ativas.items():
                tentativa = _versao_reapresentada(
                    SimpleNamespace(pk=None, colaborador_id=cid, timestamp=instante, tipo='S')
                )
                versoes.append(merge(historico[cid], (tentativa,), key=attrgetter('timestamp')))
            simuladas = _carregar_dias_das_batidas(
                ativas, batidas_exibicao=chain.from_iterable(versoes),
            )
            for cid, (_, justificativas) in ativas.items():
                turnos, dias = simuladas[cid]
                com_par = any(
                    t.entrada is not None and t.saida is not None and t.saida.pk is None
                    for t in turnos
                )
                for j in justificativas:
                    marcar(j, 'A_universo')
                    problemas = problemas_entrada(j)
                    if problemas:
                        marcar(j, 'A_vinculo_inapuravel')
                    for grupo in problemas or ['A_entrada_apuravel']:
                        marcar(j, grupo)
                    dia_diverge = dias[None] != j.data_turno
                    if not com_par:
                        marcar(j, 'A_saida_sem_par')
                    if dia_diverge:
                        marcar(j, 'A_dia_divergente')
                    if not com_par or dia_diverge:
                        marcar(j, 'A_sem_par_ou_dia_divergente')
                    if problemas or not com_par or dia_diverge:
                        marcar(j, 'A_afetadas', j.colaborador_id)
                        marcar(j, 'afetadas_A_ou_B')

    entregas = entregas_em_lote({k for *_, chaves in achados_b for k in chaves if k is not None})
    for j, grupo, virada, virada_canonica, chaves in achados_b:
        comps = tuple(
            (k[2] * 100 + k[1], entregas[k]) if k is not None else (None, None)
            for k in chaves
        )
        marcar(j, grupo)
        marcar(j, (grupo, virada), (j.colaborador_id, virada_canonica, *comps))
        for escopo in (None, j.colaborador.empresa_id):
            por_competencia[escopo][grupo, virada, virada_canonica, comps].incluir(j)
        if any(entregue is True for _, entregue in comps):
            marcar(j, 'C_alguma_competencia_entregue')

    saida = [dict(universo_historico=universo_historico)]
    for escopo in (None, *sorted(empresas)):
        g = grupos[escopo]
        saida.append(dict(
            empresa_id=escopo,
            A={nome: g[nome].resultado() for nome in A_GRUPOS},
            B={
                nome: dict(total=g[nome].resultado(),
                           **{v: g[nome, v].resultado() for v in VIRADAS})
                for nome in B_GRUPOS
            },
            B_fora_do_recorte_sem_aprovada_em=g['B_fora_do_recorte_sem_aprovada_em'].resultado(),
            C=[
                dict(grupo=nome, virada=v, virada_no_par_canonico=vc,
                     gravada=c[0], canonica=c[1], civil=c[2], **contagem.resultado())
                for (nome, v, vc, c), contagem in por_competencia[escopo].items()
            ],
            C_alguma_competencia_entregue=g['C_alguma_competencia_entregue'].resultado(),
            afetadas_A_ou_B=g['afetadas_A_ou_B'].resultado(),
        ))
    return saida


logging.disable(logging.CRITICAL)
try:
    with transaction.atomic(), connection.cursor() as cursor:
        cursor.execute('SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY')
        resultado = medir()
    for linha in resultado:
        print(json.dumps(linha, separators=(',', ':')))
except Exception:
    print('{"erro":"falha_na_sonda"}')
    raise SystemExit(1) from None
```

Use `afetadas_A_ou_B.colaboradores` na linha total. Abaixo de 10 colaboradores e com ausência de dinheiro errado já exportado confirmada, vira lista ao DP. `CLAUDE.md:233`  
Use `C_alguma_competencia_entregue` para localizar a exposição ao TXT vigente. O valor errado já exportado permanece **[nao verificado]** até a conferência financeira. `app/folha/export.py:668` · `app/folha/services/vigia_txt.py:260`

## 13/12 20:42 · sessao e908ccc738cc · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | proximo: qual é o SHA da main viva e qual é o diff integral desde 07659dc8a? | onde: Perguntas abertas

# Contrato v6 da PAR-PELO-TURNO

**Raia `78d23fccc412f804f782baa2f6c72ff38ca0381e`, base indicada `07659dc8a`.** Este contrato substitui integralmente o v5.2. Vale o PAR-REDUZ-1312-1945 com a precedência do PAR-REDUZ-B-1312-2005. A candidata é comparada com a main viva inteira. O SHA, o diff integral da main viva e a paridade executada ficam [nao verificado]. `x_v6_rascunho.md:5` · `x_aval.txt:1–5` · `x_aval_b_2005.txt:1`

## 0. Objetivo e alcance

- **HE do 12x36 por jornada.** No 12x36 atual, desde a competência 2026-11, descontar o previsto uma vez por jornada e consumir a faixa HE50 uma vez. Até 2026-10 vale a regra da competência, por par. A versão fica em `REGRA_VERSOES`, com horizonte 2026-11. A Pauta da 09 mede em memória a diferença dessa cura por rubrica, contra o gravado preservado. `x_aval.txt:2–3` · `x_leis.txt:12` · `app/ponto/services/cartorio.py:163–166,286–307` · `app/ponto/motor_calculo_v2.py:3315–3345`
- **Lei de 23/11 no mesmo recorte.** Antecipação e prorrogação pertencem à jornada julgada. Mantém-se o separador pausa × jornada da classe, inclusive a pausa da ata sem teto. O teto declarado de duração, previsto de relógio + 4 h, sinaliza C9 no par fechado. O envelope de 26 h continua separando. Motor e calculador leem o mesmo C9 do juiz do turno. A cauda do turno que vira entra integralmente no trabalhado e no noturno aplicável, com zero HE automática na cauda e pendência na Gestão, inclusive em dia de dobra. Em dia sem C9, a base do banco semanal conserva seu significado. `x_aval.txt:2` · `x_aval_b_2005.txt:1` · `app/docs/PROMPTS.md:2852,3667,3674` · `app/docs/LEIS.md:85–86,117,119` · `app/ponto/turnos.py:105–120,1462–1468,1613–1622`
- **Entradas e autoridade.** Usar batidas apuráveis, vínculo, escala, célula e DNA do previsto, papéis e pausa da ata, calendário, CCT e decisões de HE. A identidade do par é a das duas marcas. O juiz publica dia, par, pausa e C9. A apuração publica trechos e rubricas pelos escritores existentes. A seleção de envelope e fragmento fora do recorte é a da main. `x_aval.txt:2–3` · `app/docs/LEIS.md:115,119,158` · `app/ponto/turnos.py:43–74,3188` · `app/ponto/motor_calculo_v2.py:1032–1056,2697–2716`
- **Acervo.** O pouso preserva mensal, `DiaPago` diário e ajuste, ata e retrato de toda competência exportada **ou** paga, inclusive desde 2026-11 e fora da `GUARDA_COMPETENCIA`. Ler os dois marcos por `marcos_da_competencia`. A guarda genérica pode deixar passar exportada fora da sua lista. Para este pouso vale o veto específico do aval, comprovado nos quatro gravados. Fato novo fora do pouso segue a regra da competência e a guarda aplicável. `x_aval.txt:3` · `x_leis.txt:12` · `app/docs/LEIS.md:147,160–161` · `app/ponto/services/fechamento.py:759–795,1879–1903`

### Fila e linha de pouso [nao verificado]

| Fatia | Entrega |
|---|---|
| **1/5** | Núcleo das duas leis no 12x36 atual. `x_fila_da_obra.txt:1` |
| **2/5** | **PAR-PELO-TURNO — lei de 23/11 e C9 do Partido e do Comercial.** Registrar a linha no BACKLOG e iniciar depois do pouso da 1. Até lá, valem pareamento, períodos, números e lista C9 legados da main nesses motores. `x_aval_b_2005.txt:1` · `x_conferencia_b.md:3–5` · `x_fila_da_obra.txt:2` | [nao verificado]
| **3/5** | TXT pela lavra, com C18/C26. Caso sem medição segue vetado. `x_fila_da_obra.txt:3` |
| **4/5** | Grade, ata e espelho pela lavra e por identidade, incluindo calendário C22, projeção 60/245 do C27 e riscado C35. `x_fila_da_obra.txt:4` |
| **5/5** | Retrato e PDF pela lavra, incluindo motivo e contagem de dias do C30. `x_fila_da_obra.txt:5` |

A linha do RELATO passa a dizer **“DESENHO PAR-PELO-TURNO: lei=juiz unico; C9 do juiz do turno (`_turnos_do_juiz`) nos leitores do 12x36 atual desde 2026-11; merge so da arvore que o opus final NOVO aprovar.”** O aval B prevalece sobre “todos os leitores” do RELATO. Na cópia, a definição de `_turnos_do_juiz` está na linha 1032. `x_aval_b_2005.txt:1` · `x_conferencia_b.md:3,9` · `app/docs/RELATO.md:133` · `app/ponto/motor_calculo_v2.py:1032`

## 1. Porta única das duas leis

Decidir a habilitação **uma vez, antes de qualquer pareamento**, pelo contexto já conhecido da apuração do vínculo e da competência empresarial. A porta exige a classe exata `Motor12x36ComEscala`, `tipo_escala.tipo_ciclo == '12x36'` e a versão da HE cujo horizonte começa em 2026-11. A montagem usa `get_motor_cct` → `get_motor`, a competência da janela da empresa e `versao_para(..., assunto='he')`. A mesma decisão acompanha o juiz, a adaptação, a partição, o excedente e os leitores. Marcas de contexto na véspera ou após a meia-noite conservam a decisão da apuração. A versão da HE fica fora da impressão e da ata. `x_aval.txt:2–3` · `x_aval_b_2005.txt:1` · `app/core/regua_cct.py:428–484` · `app/ponto/services/cartorio.py:163–166,286–307` · `app/ponto/janelas.py:72–75` · `app/ponto/services/fechamento.py:947–980`

Na virada de vínculo, `apurar_por_fatia` já chama `_turnos_do_juiz` para os dois vínculos antes de `calcular_mes`. A habilitação aplicável a cada vínculo tem de chegar pronta a esses juízos. A foto das decisões de HE da passagem elegível também antecede o primeiro juiz e serve às fatias elegíveis. Na cópia, o juiz e a montagem precedem o teste amplo de classe, a partição e a retenção já ocorreram quando `_apurar_excedente_da_jornada` consulta a versão, e `Motor12x36` simples passa no teste de classe. Portanto antecipar apenas a consulta do excedente, ou fazê-la apenas dentro de `calcular_mes`, deixa a porta incompleta. `app/ponto/services/fechamento.py:352–381,399–418` · `app/ponto/motor_calculo_v2.py:2656–2663,2697–2716,2766–2769,2881–2905,3331–3345` · `x_casos_e_itens.md:54`

| Caminho | Resultado contratado |
|---|---|
| `Motor12x36ComEscala`, ciclo `12x36`, desde 2026-11 | As duas leis. Cobrir a base explícita com escala e a base `12x36` que a fábrica encaminha ao motor com escala. `app/ponto/motor_calculo_v2.py:3956–3968,4006–4018,4067–4072` |
| Mesma classe e ciclo, até 2026-10 | Main viva, com HE da competência por par. Os oito medidos são aviso ao DP. `x_aval.txt:2–3` · `app/ponto/services/cartorio.py:286–307` |
| `Motor12x36ComEscala`, ciclo diferente | Main viva, inclusive o Partido contínuo que cruza meia-noite e recebe essa classe por geometria. `app/ponto/motor_calculo_v2.py:4071–4105` |
| `Motor12x36` simples, inclusive motor sem escala do O85 | Main viva, mesmo com versão 6 disponível. `app/ponto/motor_calculo_v2.py:2766–2769,3193,4053–4058` · `app/ponto/services/fechamento.py:1050–1077` |
| `MotorTurnoPartido`, `MotorTurnoPartidoNoturno`, `MotorComercial`, `MotorPlantao` e `MotorIntermitente` | Main viva em cada versão. Isso inclui rubricas diárias e semanais, DSR, pausa, cauda e lista de separação pelo teto. A herança de classe do Intermitente não abre a porta. `x_aval.txt:2` · `x_aval_b_2005.txt:1` · `app/ponto/motor_calculo_v2.py:3348,3641,3922–3995` · `app/ponto/services/teto_na_lista.py:68` |

### 1a. Destino das funções e dos leitores

As duas tabelas abaixo consolidam os inventários fornecidos. **Fica** significa conservar a parcela indicada sob a porta única e usar a main viva fora dela. **Sai** significa retirar o acréscimo da raia e conservar a resposta legada que ele substituiu. Onde o inventário dizia que a lei de 23/11 inteira saía, prevalecem o objetivo expresso do primeiro aval e o adiamento específico do segundo. `x_funcoes_motor.md:3–11` · `x_funcoes_outros.md:3–9` · `x_aval.txt:2–3` · `x_aval_b_2005.txt:1` · `x_conferencia_b.md:3–5`

**Motor.** `M` indica `app/ponto/motor_calculo_v2.py`. `T` indica `app/ponto/turnos.py`. As referências apontam o corpo da cópia, salvo indicação expressa de anexo ou lei. `x_funcoes_motor.md:9`

| Funções, tipos e dependências | Destino e fundamento |
|---|---|
| `get_motor`, `MotorBase.__init__`, `VERSAO_HE_POR_JORNADA` | **Fica** a alimentação da versão na fábrica e no motor. Consumir a decisão antes do primeiro juiz. Seleção de classe, feriado e demais estados do construtor conservam a main, exceto os estados locais necessários às publicações abaixo. A lei manda “VERSAO NOVA declarada em REGRA_VERSOES” com horizonte 2026-11. `M:848,866–917,4040–4119` · `x_leis.txt:12` |
| `MotorBase.calcular_mes`, `montar_periodos`, `calcular_periodo`, `_apurar_excedente_da_jornada` da base | **Ficam** o transporte do juiz, o grupo da jornada, a partição e a publicação das faixas antes do DSR no caminho elegível. **Saem** a interface ampliada para os outros motores, o filtro geral novo no mensal, a seleção paralela e as supressões gerais de falta, abono e DSR. O tratamento já existente dos trechos fechados de um turno aberto segue a L-115 e usa a publicação elegível quando alcançado. A lei diz “antecipacao/prorrogacao = mesma jornada” e “nenhuma porta nova”. `M:2610–2669,2697–2716,2766–2828,2881–2950,2964–3012,3037–3072,3183–3192` · `app/docs/PROMPTS.md:2852` · `app/docs/LEIS.md:158` |
| `calcular_mes.dias_dos_pares`, `pares_fechados`, `par_da_fatia`, `_dia_do_turno`, `_dia_do_turno_do_par` | **Fica** a associação interna por identidade indispensável para acompanhar o dia, a pausa e o C9 que o juiz deu ao par. Preservar a confirmação da troca pelos dois juízos e a saída julgada para medir o vão. **Saem** a seleção nova de par/pausa específica do Partido e as mudanças gerais de herança e degradação de data. “C9 pelo juiz do turno” e “jornada nao atravessa troca de vinculo”. `M:1057,1111,2735–2828` · `app/docs/PROMPTS.md:3667` · `app/docs/LEIS.md:119,155` |
| `_turnos_do_juiz`, `_periodos_via_autoridade`, `Motor12x36.montar_periodos`, `Motor12x36.calcular_periodo`, `Motor12x36ComEscala.calcular_periodo` | **Ficam** o mesmo par, dia, pausa, C9 e a base elegível entregues à HE e aos leitores. Se o par foi julgado antes do adaptador, reutilizar esse veredito. Montagem, conta avulsa e pontualidade fora desse efeito ficam na main. “C9 vem do juiz do turno” em qualquer leitor do recorte. `M:608–615,1032–1056,3202–3294,3956–3968` · `app/docs/PROMPTS.md:3667,3674` · `x_aval_b_2005.txt:1` |
| `turnos_via_autoridade`, `_periodos_pelo_marco`, `_instante_real`, `batida_da_luz` e imports locais de `ParDoTurno`, identidade, DNA e `logging` | **Fica** em `_periodos_pelo_marco` somente a preservação da identidade e do C9 recebidos quando a ata participa do caso elegível. A forma da célula/ata e a recuperação legada do instante voltam à main. **Saem** a escolha nova por sobreposição e o algoritmo geral de seleção de luz por minuto. `turnos_via_autoridade` fica como receita legada e referência do vigia. “C9 vem do juiz do turno” e a segunda linha bruta da cauda deve cair. `M:550–615,617–790` · `app/docs/PROMPTS.md:3667,3674` |
| `_MarcosComPrevisao` e seus métodos, `_marcos_do_pareamento`, `prever`, `_alimentacao_dos_marcos`, imports de `marcos_dna_do_pareamento` e `vinculo_cobre_a_data` | **Saem** a suplementação geral de bordas por previsão e a injeção nova de células para pontualidade. A leitura dos marcos declarados do dia para C9 **fica** no juiz. A lei pede “teto previsto+4h” e “separador pausa x jornada como esta por classe”. `M:536–547,994–1056,1789–1793` · `T:105–120,1252–1253,1588–1622` · `app/docs/PROMPTS.md:2852` |
| `remover_duplicatas`, `_copia_de_trabalho`, imports de `copy`, identidade e `copiar_batida_para_parear`, `MARGEM_BATIDAS_APURACAO` e `batidas_apuraveis` no mensal | **Fica** a preservação da identidade interna na cópia elegível, inclusive a origem de uma marca sem PK quando atravessa uma cópia. **Saem** a troca geral da política de deduplicação e a antecipação geral do filtro no mensal. O juiz continua lendo as marcas apuráveis. A lei preserva os papéis e proíbe “mudar batida”. `M:1059–1086,2581–2622,2656–2663` · `T:56–71,3188` · `app/docs/PROMPTS.md:2852` · `x_casos_e_itens.md:74` |
| `PeriodoCalculo`, `__post_init__`, `trechos_da_rubrica`, `minutos_da_rubrica`, `_PontaDoPar`, `_MedidaDaPonta`, `TrechoDoPar`, `bruto`, `liberavel` | **Ficam** os campos e métodos que representam identidade, C9, base, cauda, recorte, pausa, medidas e estado de rubrica da publicação elegível. Conservar a escrita coerente de minutos e instante da base. **Saem** a marca `grupo_he` como motivo de falta de medição, os campos exclusivos de seleção paralela e a validação mais permissiva como mudança geral. “Cauda do turno que vira = trabalhado integral, 0 HE automatica, pendencia na Gestao”. `M:181–310,2054–2171,3341–3345` · `app/docs/PROMPTS.md:3667` · `app/folha/porta_export.py:398–424` |
| `_JanelaHE`, `_janela_do_dia`, `_entrada_efetiva`, `_saida_efetiva`, `_janela_do_par`, `CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO`, `replace` e imports de marcos | **Ficam** o dia e o marco julgados, a classificação da virada e da ponta, e as dependências usadas para publicar essa janela no caminho elegível. **Saem** os deltas gerais de L-084, pontualidade, tratamento de célula sem `hi` e extensão da cauda ao Partido. `minutos_ate_o_marco` e `_borda_posicional` conservam o uso legado onde existia. A cauda “CONTA no trabalhado e no noturno” e a janela classifica sua HE. `M:81,858,1795–1893,1913–2045` · `app/docs/LEIS.md:117–119` · `app/docs/PROMPTS.md:3667` |
| `_escrever_base_da_he`, `_validar_base_da_he`, `_gravar_base_da_he`, `_trabalhado_da_base_da_he`, `_montar_particao`, `_publicar_particao` | **Ficam** montagem e publicação únicas de base, cauda, recorte e pausa, com a medida liberável de cada ponta e o fim da base. A escrita conjunta e o tratamento de base ausente da main valem no legado. **Sai** a validação geral isolada que relaxa esse contrato. “Trabalhado integral” exige distinguir cauda creditada de recorte, e “pendencia na Gestao” exige uma medida com lastro no par. `M:2054–2171` · `app/docs/LEIS.md:115,117` · `app/docs/PROMPTS.md:3667,3674` |
| `_uniao_de_trechos`, `_janelas_noturnas`, `minutos_noturnos`, `minutos_noturnos_dos_intervalos`, `MAX_TURNO_MIN` | **Fica** a interseção dos trechos creditados com a união das janelas noturnas, sob a régua da empresa/CCT. Fora da porta ficam as funções e a constante legadas. O juiz continua dono do teto de 26 h. A lei proíbe “pagar 2x a noite creditada no dia seguinte”. `M:105–145` · `T:1462–1468` · `app/docs/PROMPTS.md:2852` · `app/docs/LEIS.md:85–86` |
| `calcular_noturnas`, `_noturno_dos_trechos`, `_escrever_noturnas`, `_noturno_das_pontas_autorizadas`, `_aplicar_he_noturna`, `he_noturna` e import de `minutos_inteiros` | **Ficam** a medida sobre trechos creditados, o fator da régua e o split de HE que lê a base e a ponta autorizada uma vez. **Sai** o argumento novo `trechos_extra` sem uso necessário nesse encadeamento. O cálculo noturno legado continua disponível aos demais chamadores. A cauda “CONTA no trabalhado e no noturno” e a mesma noite entra uma vez. `M:464–502,1145–1203` · `app/docs/LEIS.md:85–86,117` · `app/docs/PROMPTS.md:2852` |
| `_reter_he_do_c9`, `_escrever_dobra_do_dia`, `_feriado_dobra_no_dia`, `_dia_sem_previsto_fora_da_janela` | **Ficam** a retenção do par C9, a pendência da cauda e a guarda para que o escritor de dobra não recomponha HE automática retida. A regra de feriado, o rateio legado e o a6 são os da main. **Saem** a reclassificação geral de feriado autorizado e a reescrita geral de folga sem previsto. O C9 não pode perder o trabalhado integral por passar por esses leitores no caminho elegível. “0 HE automatica, pendencia na Gestao tambem em dia de dobra”. `M:1089,1663–1787,2173–2196,2900–2905` · `app/docs/PROMPTS.md:3667` · `x_aval.txt:2` |
| `_limite_com_suprimido`, `_intra_minima`, `_publicar_intervalo`, `_intra_real`, `_carimbar_segmento` e `_intervalo_descontado_no_dia` | **Fica** o consumo do limite existente pela jornada e a leitura da pausa julgada e do desconto aplicável. Fórmula, leitor de intervalo e demais publicações de intra seguem a main. **Sai** a mudança geral do contrato de intra, incluindo deslocamentos de imports e de tratamento de exceção sem efeito exigido pela PAR. “O intervalo CADASTRADO sempre sai da jornada”. `M:1557–1578,2198–2250,2295,3232–3243` · `app/docs/LEIS.md:79–82` · `x_leis.txt:12` |
| `Motor12x36._faixas_do_excedente_do_par`, `_faixas_do_excedente_da_jornada`, `_publicar_excedente`, `_apurar_excedente_da_jornada` | **Ficam** saldo previsto e tolerância por jornada, consumo único da faixa de 120 min e publicação por par das faixas e do subconjunto noturno. A ponta liberada usa a medida da decisão existente. **Saem** o piso automático de cauda na conta por par, a consulta tardia da versão, a exceção por divergência sem callback e a publicação de `grupo_he` para dispensar medição. No histórico, o corpo legado desconta por par. “Previsto descontado uma vez por jornada”. `M:3290–3345` · `x_leis.txt:12` · `app/docs/PROMPTS.md:3667` |
| `_publicar_contribuicoes_ao_banco`, `_finalizar_rubricas_do_mes`, `ResultadoMes` | **Fica** a prova da contribuição da apuração elegível e da preservação da base de banco em dia sem C9. **Saem** o finalizador compartilhado da raia e o uso novo da contribuição no acumulador do Comercial. Na cópia, só o Comercial consome esse campo de produção e calcula `saldo_banco_horas`. O fechamento e a lavra repassam o saldo que receberam. O observável dos §§ 4a–4b não cria um acumulador mensal 12x36. Preservar a forma legada de `ResultadoMes`, inclusive `dias_sem_previsto_fora_da_janela` onde a main o usa. “Banco semanal (trab_por_dia) igual a base em dia sem C9”. `M:325–336,3164–3181,3838–3865` · `app/ponto/services/fechamento.py:1401–1402` · `app/ponto/services/dia_pago.py:399–409` · `app/docs/PROMPTS.md:3667` |
| `_previsto_do_dia`, `_jornada_do_dia`, `_empresa_da_janela_do_dia`, `_extra_declarada`, `_carregar_decisoes_he`, `_consultar_decisoes_he`, `_decisao_he_no_dia`, `_savepoint_da_leitura` e imports locais correspondentes | **Ficam** a foto elegível antes dos juízos, a resposta reutilizada e a contenção de falha necessária à lista existente. Consulta vazia respondida continua sendo resposta. **Saem** os estados paralelos de falha, as mudanças gerais de fallback de previsto, extra e empresa, e auxiliares sem chamador após o recorte. Os imports de cadastro, decisão, `logging` e transação seguem os corpos que ficarem. O aval manda “lista unica ao DP que ja existe” e veda mecanismo novo. `M:174–177,1454–1528,1581–1661,2656–2663` · `x_leis.txt:1` · `x_aval.txt:3` |
| `VereditoAusente`, `PREFIXO`, `__new__`, `__getnewargs__`, import de `nullcontext`, import global de `logging`, `Tuple`, `TYPE_CHECKING`, `C9`, `PeriodosDoMotor` | **Saem** o tipo novo de aviso e o prefixo serializado, com `nullcontext` se perder o chamador. Restaurar imports legados onde usados. **Ficam** os imports de tipo e `C9` necessários ao transporte elegível e a anotação do adaptador onde efetivamente usada. “Sem mecanismo novo” e “C9 pelo juiz do turno”. `M:16–25,148–177,272,608,3183` · `app/docs/PROMPTS.md:3667` · `x_aval.txt:3` |
| `_acusa_cadastro_x_realidade`, `_aplicar_teto_pontualidade`, `aplicar_tolerancia`, `_julgar_pontualidade` e seus imports de marcos | **Saem** as alterações gerais de diagnóstico e pontualidade. A leitura de um cadastro que governa o dia continua necessária ao C9, com a L-084 preservada. A lei de 23/11 pede o sinal de duração sobre a jornada declarada e mantém o separador. `M:1223,1895,2335–2561,3968` · `T:1588–1622` · `app/docs/LEIS.md:118` · `app/docs/PROMPTS.md:2852` |
| `_escrever_he_diaria`, `MotorTurnoPartido` e `MotorComercial` (`montar_periodos`, `calcular_periodo`, `calcular_mes`, `_finalizar_rubricas_do_mes`), `_ganho_noturno_na_base`, imports de identidade/intervalos no Partido | **Saem** os deltas de partição, cauda, HE diária ou semanal, dobra, banco e DSR próprios desses motores. Repor os overrides e leitores da main, inclusive para a classe Partido Noturno por herança. O B adia a lei e o C9 do Partido e do Comercial para a fatia 2. `M:1205–1221,3360–3640,3653–3921,3971–3978` · `x_aval_b_2005.txt:1` |
| `MotorPlantao.montar_periodos`, `MotorPlantao.

[truncado em 20000 de 86931 caracteres]

_3172 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
