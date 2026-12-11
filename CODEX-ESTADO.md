# CODEX-ESTADO

> Ultima resposta processada: **10/12/2026 23:21** · publicado em **10/12/2026 23:21** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 10/12 23:21 · sessao d83393cdc9fc · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado | proximo: medir as rejeições dos filtros de borda e de pausa carimbada na sombra | onde: app/ponto/turnos.py:682

## 1. Competência 11/2026

Valores transcritos do JSON raspado fornecido. O trecho apresenta resultados para as três empresas e para a Parte B, sem erro informado. O código de saída da sonda e eventuais erros por colaborador ficam [nao verificado]. O fechamento pode registrar uma exceção por colaborador e seguir com `propagar_falha=False`. `app/ponto/services/fechamento.py:630`, `app/ponto/services/fechamento.py:1529`

| Empresa | Colabs apurados | Pares abaixo do piso | Colab-dias com par abaixo do piso | Colabs distintos | Minutos dos pares excluídos | Histograma (minuto → pares) | Fonte |
|---|---:|---:|---:|---:|---:|---|---|
| 2 | 491 | 11 | 11 | 5 | 119,7 | 0 → 1, 5 → 2, 11 → 1, 12 → 1, 13 → 3, 14 → 3 | JSON fornecido [nao verificado] |
| 3 | 114 | 1 | 1 | 1 | 6,1 | 6 → 1 | JSON fornecido [nao verificado] |
| 4 | 21 | 0 | 0 | 0 | 0,0 | Vazio | JSON fornecido [nao verificado] |

## 2. Cobertura do espião

**O espião cobre as três chamadas indicadas, mas deixa de fora dois filtros que leem diretamente o piso de 15 minutos no caminho do fechamento.** O fechamento chama `apurar_por_fatia`, que chama `motor.calcular_mes`. `app/ponto/services/fechamento.py:965`, `app/ponto/services/fechamento.py:413`, `app/ponto/turnos.py:482`, `app/ponto/turnos.py:682`, `app/ponto/turnos.py:912`

| Leitor | Cobertura |
|---|---|
| `adaptador_motor.periodos_de_turnos` | Importa `intervalos_do_turno` dentro da função e passa pelo espião para turnos com entrada aceita. `app/ponto/adaptador_motor.py:53`, `app/ponto/adaptador_motor.py:62`, `app/ponto/adaptador_motor.py:79`, `app/ponto/adaptador_motor.py:81` |
| `MotorBase.calcular_mes`, ramo de dia aberto | Importa localmente e passa pelo espião no ramo que aproveita o trecho fechado do turno aberto. O ramo anterior consulta `_borda_posicional` diretamente. `app/ponto/motor_calculo_v2.py:2802`, `app/ponto/motor_calculo_v2.py:2811`, `app/ponto/motor_calculo_v2.py:2831` |
| `MotorTurnoPartido.calcular_mes` | Importa localmente e passa pelo espião quando a saída e a entrada dos períodos adjacentes pertencem ao mesmo turno do juiz. `app/ponto/motor_calculo_v2.py:3268`, `app/ponto/motor_calculo_v2.py:3274`, `app/ponto/motor_calculo_v2.py:3278` |
| `realizado_dos_turnos`, na grade viva de sobras quando acionado o modo por turno | A linha 729 é comentário. O ramo comum passa pelo espião na linha 739. O ramo posicional consulta `_borda_posicional` e pode retornar antes. `app/ponto/services/fechamento.py:600`, `app/ponto/services/fechamento.py:1248`, `app/escala/services/leitor_celula.py:318`, `app/escala/utils.py:2240`, `app/escala/utils.py:2195`, `app/ponto/turnos.py:708`, `app/ponto/turnos.py:729`, `app/ponto/turnos.py:739` |

**Leituras que não dependem de `intervalos_do_turno`**

- `_borda_posicional` aplica o piso aos vãos entre batidas em dias sem pares marcados. O motor a consulta na janela do dia e no crédito de dia aberto. **O espião perde os candidatos rejeitados nesse filtro.** Naquele conjunto de turnos, a própria guarda exige ausência dos pares que `pausas_abaixo_do_piso` procura. `app/ponto/turnos.py:548`, `app/ponto/turnos.py:662`, `app/ponto/turnos.py:680`, `app/ponto/motor_calculo_v2.py:1776`, `app/ponto/motor_calculo_v2.py:2811`
- `_pausa_fechada_carimbada` aplica o piso a batidas adjacentes carimbadas como miolo. É consultada durante o pareamento para decidir se uma batida posterior pode fechar um turno aberto. **O espião perde a decisão desse filtro.** Um par curto só aparece no agregado se também for reconhecido por `_pares_marcados` em um turno que chegue ao espião. `app/ponto/motor_calculo_v2.py:551`, `app/ponto/turnos.py:1507`, `app/ponto/turnos.py:1057`, `app/ponto/turnos.py:990`, `app/ponto/turnos.py:908`, `app/ponto/turnos.py:912`, `app/ponto/turnos.py:548`, `app/ponto/turnos.py:863`
- `pausas_abaixo_do_piso` lê a constante diretamente na linha 549 e devolve os pares marcados com duração `< 15 min`. É a função que o espião informado usa para registrar os descartes. O outro chamador na grade, `_papeis_do_turno`, chama `intervalos_do_turno` primeiro, sobre o mesmo turno. Essa chamada direta ao avesso não perde pares para o espião. `app/ponto/turnos.py:482`, `app/ponto/turnos.py:527`, `app/ponto/turnos.py:548`, `app/escala/utils.py:455`
- `services/piso_intervalo.py::pares_abaixo_do_piso` chama o avesso diretamente e lê a constante para preencher `piso_min`. É o contador da API de prontidão, fora da chamada de fechamento auditada. Seu universo não entra na contagem da sonda. `app/ponto/services/piso_intervalo.py:56`, `app/ponto/services/piso_intervalo.py:70`, `app/api/views_mensageria.py:157`, `app/api/views_mensageria.py:277`

Quantos pares ou colab-dias de 11/2026 ficaram fora do agregado por causa dos dois filtros diretos [nao verificado].

## 3. Parte B — cadastros vigentes em 15/11/2026

| `TipoEscala` PK | Código | Intervalo (min) | Amplitude (min) | Trabalho (min) | Indenizável | Colabs em 15/11 | Fonte |
|---:|---|---:|---:|---:|---|---:|---|
| 590 | `157` | 0 | 720 | 720 | Não | 2 | JSON fornecido [nao verificado] |

A conferência de código se refere à cópia disponível. A correspondência do hash Git e a implementação de `sonda.py`, inclusive deduplicação e recorte da competência, ficam [nao verificado].

## 10/12 23:19 · sessao 625fe55a7b3c · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 6 | proximo: corrigir a dupla contagem da pausa curta e isolar a pendência de cadastro no fechamento antes da sombra | onde: app/ponto/motor_calculo_v2.py:2109

Comparei a cópia `c1775d6ec` com as cópias da base `3a19d37ec` e da c41. O diff da obra sob `app/` reproduz os 74 arquivos, 3.594 inserções e 1.966 exclusões do anexo. Rodei sondas em memória com o código da cópia e dublês nas dependências de infraestrutura. A suíte Django integral está [nao verificado]. `x_stat_obra.txt:75`, `app/manage.py:11`

## Bloqueios

1. **Pausa curta contada duas vezes.** Reproduzi um 12×36 com cadastro **12:00–13:00** e batidas **07:00 E / 12:00 S / 12:08 E / 19:00 S**. A ata entrega 8 min e o juiz de turno publica o mesmo par em `pausas_abaixo_do_piso`. O motor soma os dois, indeniza **44 min em vez de 52** e desconta **8 min do trabalhado**, nas duas flags. O piso de 15 min e seus leitores são idênticos aos da base, mas a rota da ata ainda passa a pausa curta ao desconto e a c43 acrescenta a mesma pausa uma segunda vez à indenização. O teste dos casos de referência força a ata a responder `desalinhado=True`, deixando essa combinação fora da prova. `app/ponto/juiz_batida.py:403`, `app/ponto/turnos.py:525`, `app/ponto/turnos.py:546`, `app/ponto/motor_calculo_v2.py:802`, `app/ponto/motor_calculo_v2.py:2109`, `app/ponto/motor_calculo_v2.py:3279`, `app/ponto/motor_calculo_v2.py:3294`, `app/ponto/tests/test_intervalo_pre_assinalado_contrato_c42.py:49`

2. **A pendência derruba o restante do fechamento.** Com cadastro efetivo ausente ou de 20 min em jornada de 12 h, o motor publica uma anomalia com o dia julgado, cria um período sem apurar as rubricas e segue para os outros pares. A composição da fatia carrega essa pendência. No fechamento, ela vira `ValueError` genérico **antes** do `try` por colaborador. O lote sai no primeiro caso, inclusive com `propagar_falha=False`. A rota de órfãos tem a mesma saída. A causa específica do cadastro fica fora da mensagem de erro. Em memória, o espelho ainda devolveu **720 min** ao receber um desses períodos fechados sem apuração: o índice tomou o zero inicial de `intra_descontada` por carimbo. `app/ponto/motor_calculo_v2.py:66`, `app/ponto/motor_calculo_v2.py:274`, `app/ponto/motor_calculo_v2.py:2903`, `app/ponto/services/fechamento.py:424`, `app/ponto/services/fechamento.py:835`, `app/ponto/services/fechamento.py:976`, `app/ponto/services/fechamento.py:1064`, `app/ponto/services/fechamento.py:1089`, `app/ponto/services/fechamento.py:1545`, `app/ponto/turnos.py:690`, `app/ponto/turnos.py:733`

3. **O cadastro ausente ainda pode virar um número por fallback.** Com célula existente, `dna.marcos=None` e template fixo de 60 min, o leitor do vínculo devolveu `()` na sonda. O auxiliar novo recolocou a primeira janela do template e devolveu **60 min declarados**. O motor usa esse auxiliar tanto no devido quanto na pré-assinalação. Em modo duração, o leitor também aceita os 60 do campo que o modelo preenche por padrão, inclusive pelo caminho de DNA antigo com bordas e sem modo. A origem dos 60 já persistidos em produção está [nao verificado]. `app/escala/models.py:103`, `app/escala/models.py:1135`, `app/escala/models.py:1213`, `app/escala/utils.py:2382`, `app/ponto/juiz_batida.py:160`, `app/ponto/juiz_batida.py:174`, `app/ponto/motor_calculo_v2.py:2064`, `app/ponto/motor_calculo_v2.py:2204`

4. **Há uma segunda decisão de ocupação de marcos para a pontualidade.** `core/juizes.py` é byte a byte igual à base. A obra acrescenta `_desvios_das_pausas`, que reconstrói a cadeia, recria os papéis `E/S` e pede um novo alinhamento com a lista do período. Essa chamada permite derivar papéis por alternância. A construção da ata usa o turno julgado quando disponível e `derivar=False`. Os desvios desse novo alinhamento entram no teto diário. Também resta a reatribuição de `data_jornada` por distância no motor, registrada como `J` pelo próprio inventário. `app/core/juizes.py:1`, `app/ponto/motor_calculo_v2.py:1274`, `app/ponto/motor_calculo_v2.py:2411`, `app/ponto/motor_calculo_v2.py:2637`, `app/ponto/motor_calculo_v2.py:2840`, `app/escala/utils.py:604`, `app/escala/utils.py:1811`, `app/ponto/tests/test_contract_no_batida_date.py:337`

5. **O ramo protegido da pausa sem batidas mudou.** Na comparação avulsa, com dia julgado, jornada de 12 h, **30 min cadastrados, duas batidas e flag `True`**, a c41 indenizou **60 min** e a c43 indenizou **30 min**. A fórmula nova alcança a pausa sem batidas além da pausa batida a menor. A L031-ALINHA protege expressamente esse ramo. O calendário fixo do SDF permanece igual à base. O cálculo compartilhado mudou e o código de seleção do motor não mostra uma exclusão de SDF para essa regra. O efeito em cadastros SDF está [nao verificado]. `x_aval.txt:4`, `x_aval.txt:5`, `c45ffe86b:app/ponto/motor_calculo_v2.py:2135`, `c45ffe86b:app/ponto/motor_calculo_v2.py:3283`, `app/ponto/motor_calculo_v2.py:68`, `app/ponto/motor_calculo_v2.py:2088`, `app/ponto/motor_calculo_v2.py:2746`, `app/ponto/motor_calculo_v2.py:4123`, `app/core/regua_cct.py:428`

6. **O escritor único de `PeriodoCalculo.c9` continua sem comprovação.** A classe da cópia não declara `c9` e a busca no Python da cópia não encontrou `publicar_c9_nos_periodos`. O `RELATO` identifica C9 como um veredito de pareamento. Os dois campos da base de HE guardam minutos e instante e têm uma porta explícita comum de escrita. A ligação deles com o C9 exigido pelo aval está [nao verificado]. `app/docs/RELATO.md:23`, `app/ponto/motor_calculo_v2.py:221`, `app/ponto/motor_calculo_v2.py:248`, `app/ponto/motor_calculo_v2.py:283`, `app/ponto/motor_calculo_v2.py:1980`, `x_aval.txt:1`

## Invariantes e alcance da correção

| Item | Veredito |
|---|---|
| **(a) Juiz único** | **Falha.** O registro central está intacto. O motor volta a decidir a ocupação dos marcos internos e usa essa resposta na pontualidade. `app/core/juizes.py:1`, `app/ponto/motor_calculo_v2.py:2411`, `app/escala/utils.py:1811` |
| **(b) Sem defaults fora do juiz e sem dia civil de reserva** | **Falha.** Os dois leitores agora exigem `date` julgada e o O85 usa `data_turno` e o mapa publicado. Ainda há `getattr(..., False)` que abre releitura de indenização, ausência de vínculo convertida em cadastro `0`, recomposição de HE com `None` convertido no limite existente, e limiares literais de `30` no motor. O filtro da fatia conserva um uso civil herdado que seleciona batidas pela data local. As outras chamadas civis em `_periodos_pelo_marco` e na comparação de cobertura têm função de busca ou comparação. `app/ponto/motor_calculo_v2.py:1418`, `app/ponto/motor_calculo_v2.py:1485`, `app/ponto/motor_calculo_v2.py:2055`, `app/ponto/motor_calculo_v2.py:2064`, `app/ponto/motor_calculo_v2.py:2083`, `app/ponto/motor_calculo_v2.py:661`, `app/ponto/motor_calculo_v2.py:2847`, `app/ponto/calculador/periodo.py:709`, `app/ponto/services/fechamento.py:254`, `app/ponto/services/fechamento.py:395`, `app/ponto/services/fechamento.py:1019`, `app/ponto/services/fechamento.py:1067` |
| **(c) Flag só para a pausa sem batidas** | **Confere na fórmula de indenização.** Com gozo batido, `suprimido_do_cadastro` calcula a diferença independentemente da flag. A medição do gozo falha no contraexemplo de 8 min. Para cadastro por duração, a flag também entra no desconto do previsto, que alimenta o limite de HE. `app/ponto/motor_calculo_v2.py:78`, `app/ponto/motor_calculo_v2.py:2088`, `app/ponto/motor_calculo_v2.py:2109`, `app/escala/utils.py:2373`, `app/ponto/calculador/regras.py:852` |
| **(d) C9** | **Aberto.** O campo e seu escritor exigido pelo aval estão [nao verificado]. `app/docs/RELATO.md:23`, `app/ponto/motor_calculo_v2.py:221`, `x_aval.txt:1` |

A função de indenização devolveu **30/20 → 10, 60/20 → 40, 60/50 → 10, 60/55 → 5 e 60/60 → 0** em ambas as flags. Para cadastro válido, o leitor usa a duração cadastrada. O piso remanescente valida insuficiência. A constante do corte de 10 min saiu, e as fórmulas diárias e avulsas chamam o mesmo cálculo. Ainda há uma guarda que pode publicar zero no motor quando houve batida mas o gozo **dentro da base de HE** é zero e a base tem até 360 min. No Partido, cada vão é calculado contra o devido inteiro, e `next(..., 0.0)` pode afirmar gozo zero quando o par está no mesmo turno mas não consta da lista de pausas. Com dois vãos reconhecidos, o código aplica a mesma duração devida duas vezes. `app/ponto/motor_calculo_v2.py:66`, `app/ponto/motor_calculo_v2.py:78`, `app/ponto/motor_calculo_v2.py:2110`, `app/ponto/motor_calculo_v2.py:3468`, `app/ponto/calculador/regras.py:776`, `app/ponto/calculador/periodo.py:288`, `app/ponto/tests/test_f0_conformidade.py:26`

**Alimentação, PDF e TXT.** A diária soma os minutos carimbados e a V3 reutiliza esse número quando o período está marcado como julgado. O PDF lê a rubrica lavrada e o TXT formata a quantidade mensal em horas centesimais. Esses leitores propagam o número recebido, inclusive um número incorreto do motor. O código do exportador e da porta de exportação é igual ao da base. A aplicação de **+50%** aparece no alerta do motor. A base salarial, a inclusão da periculosidade habitual e o valor pago no Domínio estão [nao verificado]. `app/ponto/calculador/alimentacao.py:174`, `app/ponto/calculador/periodo.py:709`, `app/ponto/services/dia_pago.py:210`, `app/relatorios/pdf_espelho.py:530`, `app/ponto/services/fechamento.py:1259`, `app/folha/export.py:34`, `app/folha/export.py:462`, `app/folha/porta_export.py:351`, `app/ponto/motor_calculo_v2.py:2118`, `x_aval.txt:3`

**Guarda e exceções.** A definição e os ramos da `GUARDA_COMPETENCIA` preservam a base. O diff inteiro de Python acrescenta zero cláusulas `except`. Os leitores de previsto e de pausa descontada passaram a propagar a falha da consulta. Os fallbacks acima continuam sendo problemas mesmo sem um `except` novo. `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:754`, `app/ponto/services/fechamento.py:1882`, `app/ponto/motor_calculo_v2.py:1424`, `app/ponto/motor_calculo_v2.py:1485`, `app/escala/utils.py:2389`

## Bloqueios da c41

| Bloqueio original | Estado na cópia |
|---|---|
| **1. Piso, cadastro efetivo e corte de 10 min** | **Curado nos casos originais.** Os valores esperados são 10 para 30/20, 40 para 60/20 mesmo com template de 90, e 5 para 60/55. **Aberto** para a pausa curta que chega pela ata e pelo turno e para a célula sem marcos suprida pelo template. `app/ponto/tests/test_intervalo_pre_assinalado_contrato_c42.py:74`, `app/ponto/motor_calculo_v2.py:2109`, `app/escala/utils.py:2390` |
| **2. Realizado do turno partido** | **Curado no caso original** de 240 + 240 min com pausa de 60. **Aberto** para duas pernas separadas por pausa abaixo de 15 min. Com as duas pernas fornecidas, a sonda devolveu `None`, pois o leitor só monta as pernas a partir de `intervalos_do_turno`. `app/ponto/tests/test_intervalo_pre_assinalado_contrato_c42.py:84`, `app/ponto/turnos.py:525`, `app/ponto/turnos.py:738` |
| **3. Pendência, defaults e dia civil** | **Curado** quanto a calcular rubrica antes de publicar dia desconhecido, ao avulso sem dia ou com a flag `False` nos casos apontados, à omissão das saídas órfãs e das tuplas de sete campos, e à seleção civil dos dias órfãos no O85. **Aberto** quanto ao fechamento, aos defaults remanescentes e ao realizado do par pendente. `app/ponto/motor_calculo_v2.py:2094`, `app/ponto/motor_calculo_v2.py:2910`, `app/ponto/calculador/regras.py:180`, `app/ponto/calculador/regras.py:226`, `app/ponto/calculador/regras.py:710`, `app/ponto/services/fechamento.py:976`, `app/ponto/services/fechamento.py:1019`, `app/ponto/tests/test_intervalo_pre_assinalado_contrato_c42.py:105` |
| **4. Escritor de C9** | **Herdado e aberto.** O contrato da base de HE continua verificável. O de C9 permanece [nao verificado]. `app/docs/RELATO.md:23`, `app/ponto/motor_calculo_v2.py:248`, `app/ponto/motor_calculo_v2.py:1980` |

## Asserções vizinhas alteradas em c42/c43

| Teste | Antes → depois e veredito | [nao verificado]
|---|---|
| `test_bug100_intra_da_autoridade`, `test_he_intra_dobrada`, `test_motor_partido_intervalo_pelo_juiz`, `test_intra_tolerancia` | **60 → 58** com 2 min batidos, **60 → 55** com 5 min batidos e desconto mantido em zero, **60 → 50** com 10 min batidos no Partido, **0 → 1** com 59 min batidos. Os esperados seguem a diferença da L-031 para uma pausa reconhecida uma vez. `app/ponto/tests/test_bug100_intra_da_autoridade.py:82`, `app/ponto/tests/test_he_intra_dobrada.py:101`, `app/ponto/tests/test_he_intra_dobrada.py:108`, `app/ponto/tests/test_motor_partido_intervalo_pelo_juiz.py:53`, `app/ponto/tests/test_intra_tolerancia.py:34` |
| `test_calculador_regras` | Sem cadastro, **1 h → `nao_decide`** em 9 h, **0 → `nao_decide`** em 6 h, **15 min → `nao_decide`** com 363,7 min. Saíram `piso_sem_previsto=True`, `piso_base_min=540` e `piso_sem_previsto=False`. Segue a regra de pendência. HE zero no caso de 9 h e intra de 1 h quando se fornecem cadastro de 60 e flag `True` conservam os esperados. `app/ponto/tests/test_calculador_regras.py:27`, `app/ponto/tests/test_calculador_regras.py:47`, `app/ponto/tests/test_calculador_regras.py:88`, `app/ponto/tests/test_calculador_regras.py:94`, `app/ponto/tests/test_calculador_regras.py:99` |
| `test_s5b_regra_pontualidade` | Folga de 10 h sem cadastro, **intra positiva → `nao_decide`**. Segue a pendência. Os demais hunks explicitam as entradas de pontualidade. `app/ponto/tests/test_s5b_regra_pontualidade.py:37`, `app/ponto/tests/test_s5b_regra_pontualidade.py:440` |
| `test_e3_metade_intervalo_cadastrado` | Cadastro ausente com previsto 345, 480 ou bruto 420, **15/60/60 → pendente**. Saem os contadores **1 e 2** de uso do piso. Previsto 240 conserva **0** e bruto 200 ganha asserção de **0**. Cadastro 15 em 12 h, **60 → pendente**. Cadastros 160 e 15 em 4 h preservam **160** e **15**. Perfil 45 sem cadastro, **45 → pendente**, e perfil 45 ante cadastro 90, **45 → 90**, com remoção da asserção do campo privado. Segue cadastro do dia e pendência. Os nomes esperados `_int_cad → intervalo_cadastrado` e `piso_intervalo_art71 → _cadastro_da_pausa` acompanham a estrutura do código. `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:63`, `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:73`, `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:79`, `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:94`, `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:138` |
| `test_e3_completa_o_marco_manda` e `test_f0_conformidade` | Igualdade entre flags mais asserção de 60 → **`[60, 60]`**, mesmo devido nas duas flags. Constante de intra igual a **10 → atributo ausente**, guarda estrutural coerente com a retirada do corte. `app/ponto/tests/test_e3_completa_o_marco_manda.py:179`, `app/ponto/tests/test_f0_conformidade.py:26` |
| `test_ramo2b_turno_que_cruza` | **15 min → `intra_indenizada_julgada=False`** em 12×36 e Comercial sem cadastro. Segue a pendência. A asserção de dia troca a leitura do mapa privado pelo dia devolvido pelo juiz, com o mesmo esperado. As provas de HE continuam com os mesmos números e passam a declarar a pausa na fixture. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:329`, `app/ponto/tests/test_ramo2b_turno_que_cruza.py:340`, `app/ponto/tests/test_ramo2b_turno_que_cruza.py:362`, `app/ponto/tests/test_ramo2b_turno_que_cruza.py:418` |
| `test_ramo2b_c2_base_da_he` | **Trabalho/base 420,5/360,5, piso sem previsto `True`, base do piso 360,5, intra 60 e conferência L-093 → período pendente, indenização sem julgamento e dia ausente das rubricas.** A fixture passa a indicar modo fixo sem pausa declarada. Segue a pendência e retira a prova de geometria daquele cenário. No controle da pausa que cruza o marco, **`piso_sem_previsto=True`, bruto passado ao motor `720` e igualdade do piso da diária → envelope `720`, base líquida `700` e intra `40`**. Verifica o recorte da L-097(b) e a diferença de 60 menos 20. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:342`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:537` |
| `test_ramo2b_c2h_saida` | **`piso_sem_previsto=True` e base `720` → `intra_indenizada_do_motor == esperado[2]`.** Acompanha a passagem do carimbo. Os esperados das rubricas continuam. `app/ponto/tests/test_ramo2b_c2h_saida.py:130` |
| Inventários | Derivações **53 → 51**, B1 **50 → 48**, pareadores **9** e A1 **6** preservados. Saem os dois sítios de previsto/intervalo, ambos com contagem 1, e fechamento **13 → 12** ocorrências. O outro inventário retira três entradas `J`: os dois `.date()` dos leitores e a seleção civil de órfãos. São ajustes de inventário. `app/core/tests/test_medida_turno_do_par.py:132`, `app/core/tests/test_medida_turno_do_par.py:228`, `app/core/tests/test_medida_turno_do_par.py:304`, `app/ponto/tests/test_contract_no_batida_date.py:330`, `app/ponto/tests/test_contract_no_batida_date.py:366` |

Os demais vizinhos alteram chamadas ou fixtures com os esperados preservados. Os testes de marcos, c40, O280, par-relâmpago e dobra passam a fornecer saídas órfãs e desvios internos explícitos. A c41 acrescenta o dublê da consulta do colaborador. Herança do vão e vínculo do dia explicitam os insumos de cadastro, e Zona 4 passa a declarar 60 min para conservar a expectativa de 30 suprimidos. Os arquivos c42 e c43 são novos em relação à c41. `app/ponto/tests/test_calculador_portoes_de_marco.py:46`, `app/ponto/tests/test_intervalo_pre_assinalado_contrato_c40.py:62`, `app/ponto/tests/test_intervalo_pre_assinalado_contrato_c41.py:58`, `app/ponto/tests/test_o280_bateria_da_lei.py:5915`, `app/ponto/tests/test_par_relampago_nao_se_julga.py:38`, `app/ponto/tests/test_v3_dobra_sem_noturna.py:53`, `app/ponto/tests/test_ramo2_heranca_vao.py:40`, `app/ponto/tests/test_s5b_vinculo_do_dia_efeito.py:75`, `app/ponto/tests/test_turno_partido_zona4.py:19`, `app/ponto/tests/test_intervalo_pre_assinalado_contrato_c42.py:1`, `app/ponto/tests/test_intervalo_pre_assinalado_contrato_c43.py:1`

Na cópia, `LEIS.md:79` contém a L-031 original e `LEIS.md:80` contém a L-032. Apliquei na verificação a regra do complemento fornecida nos avais. O PDF da CCT, a aplicação por empresa, o censo AUDITA-252, o DIFF sombra da competência 11 por empresa e o Opus final estão [nao verificado]. `app/docs/LEIS.md:79`, `app/docs/LEIS.md:80`, `x_aval.txt:2`, `x_aval.txt:3`, `x_aval.txt:4`, `x_aval.txt:5`

## 10/12 23:12 · sessao 53c01eda606a · TOLERANCIA-SEM-LEITOR · construtor · origem=Code

Entreguei a c8 na cópia de trabalho. O lote dá **B** para a entrada 08h04 gravada como `S` e para o golden +4/+4/+4 com e sem ata. No 12×36, a pausa batida de 12h00 a 12h50 resulta em **HE50 de 0 min** quando a saída é às 19h00. [test_tolerancia_c8.py](/home/ronald/wt-codex-tolerancia-sem-leitor-180533/app/ponto/tests/test_tolerancia_c8.py:14) · [Golden do lote](/home/ronald/wt-codex-tolerancia-sem-leitor-180533/app/ponto/tests/test_tolerancia_c7.py:49) · [Pausa batida](/home/ronald/wt-codex-tolerancia-sem-leitor-180533/app/ponto/tests/test_tolerancia_c8.py:138)

Usei a `RecusaDeProcedencia` antes da soma mensal. Um período sem dia julgado ou com rubrica pendente recusa a apuração da competência daquele colaborador. O F0 passou a ler o 90 em `escala.utils`. [Fechamento](/home/ronald/wt-codex-tolerancia-sem-leitor-180533/app/ponto/services/fechamento.py:1125) · [F0](/home/ronald/wt-codex-tolerancia-sem-leitor-180533/app/ponto/tests/test_f0_conformidade.py:31) [nao verificado]

**RED-CERTO.** Os 11 testes novos falharam na base pelo motivo esperado. Na c8, 60 testes passaram em memória com dublês. Os mutantes reintroduziram o veto pelo tipo bruto, a data civil na lavratura e no filtro da ata, a consulta civil da pausa, a aceitação de HE pendente, a HE diária sem pontas no 12×36 e no Comercial, a cadeia de saídas, a HE da pausa curta, a exceção de limite fora da virada, os deltas do par sem conciliação e a HE semanal sem pontas. O mutante do F0 apagou o 90 da fonte. O relato registra cada falha e o antes, depois e regra das asserções vizinhas. [r.md](/home/ronald/wt-codex-tolerancia-sem-leitor-180533/app/r.md:1) [nao verificado]

A suíte Django parou no import de `django.core`. Integração, sombra e certificação pelo Code e pelo opus final ficam [nao verificado]. [manage.py](/home/ronald/wt-codex-tolerancia-sem-leitor-180533/app/manage.py:11) [nao verificado]

## 10/12 23:09 · sessao 0cc913db661f · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: corrigir a atribuição do par, a intrajornada, a publicação sem veredito e a captura silenciosa | onde: app/ponto/motor_calculo_v2.py:1070,2539,3113,3208,3625 · bin/disjuntor.py:2597

Comparei a cópia com `3a19d37ec` e `b50ddc8fc`. Os 15 arquivos alterados na c33 têm os hashes de blob indicados no patch fornecido. A comparação com a base encontrou 62 arquivos alterados. A identidade do objeto commit no Git fica [nao verificado]. `x_diff_c33.patch:1` · `x_stat_obra.txt:1`

### Achados anteriores e bloqueios atuais

| Achado da c32 | Veredito na c33 |
|---|---|
| **1. Dia julgado e pendência** | **Aberto.** O fechamento e o PDF preservam a pendência. Janela e pontualidade acertam quando o juiz respondeu pelo par exato, e o R3 entrega esse dia pelas duas pontas. Quando a saída consultada difere da saída julgada, o novo leitor ainda aceita o dia pela entrada e responde `True`. Reproduzi `(19h, 07h)` como julgado tendo fornecido apenas o julgamento de `(19h, 06h)`. Além disso, um único par sem dia aciona uma flag para toda a fatia. Na sonda com dois dias obrigatórios em semanas diferentes, as duas chamadas semanais devolveram `([], [], None)`. A correção do caso de um dia não verifica o alcance da pendência. `app/ponto/motor_calculo_v2.py:1070–1078,1737–1743,2331–2335,2527–2542,2690–2709,2892–2895,2936–2955` · `app/ponto/services/fechamento.py:426–437` · `app/relatorios/pdf_espelho.py:299–300` · `app/ponto/tests/test_par_pelo_turno_c32.py:29–71` |
| **2. L-031 e L-032** | **Aberto.** O comercial passou a descontar o pré-assinalado com `False` e, nos casos cobertos, soma as pausas batidas para aplicar um único devido. O ramo de geometria 12x36 com ciclo 6x1 ainda mede o gozo pela base da HE e zera diferenças de até 10 min. No comercial sem batida com `True`, `_intra_minima` usa o cadastro guardado na inicialização. Isso perde a pausa superior cadastrada para aquele dia, como mostra a sonda abaixo. `app/ponto/motor_calculo_v2.py:965–981,2112–2119,3113–3145,3568–3579,3605–3654` · `app/ponto/tests/test_par_pelo_turno_c32.py:240–267` · `x_aval.txt:2` |
| **3. Tolerância do art. 58 §1** | **Herdado da base.** Ambas as cópias declaram 10 min por marcação e têm a mesma comparação que deixa um atraso isolado de 8 min em zero. Ambas também declaram 20 min no dia. Esse segundo número está sem leitor de produção. A régua legal da cópia declara 5 e 10 min. `../3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/motor_calculo_v2.py:60–61,2259–2263` · `app/ponto/motor_calculo_v2.py:63–64,2293–2297` · `app/ponto/tests/test_f0_conformidade.py:179–213` · `app/core/regua_cct.py:39–46` |
| **4. Captura silenciosa** | **Aberto na obra inteira.** A c33 acrescenta zero `except`. `_final_do_agente` já aparece na c30, está ausente da base e continua convertendo qualquer `Exception` no mesmo `None` de ausência de identificação. A negativa perde a causa. O código atribui a porta à obra `AVAL-CONFERIDO-NO-CENSO-0712-1345`, e a captura está no delta inteiro solicitado. As outras três capturas novas propagam o erro ou devolvem motivo e código. `bin/disjuntor.py:2566,2583–2614,2649–2654` · `../987dc8d03959e705aea2a501bfc8b375a96d9e51/bin/disjuntor.py:2583–2599` · `../3a19d37ec26e29840ae2b6e8880596e09aa81f3d/bin/disjuntor.py:2559–2568` · `bin/rito.py:23–33,133–139` |

O **terceiro bloqueio do resumo** é a publicação sem veredito. A c33 curou a fabricação de indenização em `do_dia` e em `reler`. O caminho do motor ainda publica HE dependente dessa mesma informação. Num 12x36 com dia julgado, 720 min de envelope, 660 previstos, 60 pré-assinalados com `False` e sem resposta da ata, o cálculo mensal publicou `intra_sem_veredito=True` e **60 min de HE50**. A rubrica do calculador deixa intra e HE50 em `nao_decide`, enquanto `DiaPago` soma a HE publicada pelo motor. `app/ponto/motor_calculo_v2.py:2632–2642,2785–2791,3113–3127,3203–3222` · `app/ponto/calculador/alimentacao.py:102–110,604` · `app/ponto/calculador/regras.py:710–713,823–833,862–866` · `app/ponto/calculador/periodo.py:691–702,775–785` · `app/ponto/services/dia_pago.py:198–210`

### Invariantes da obra inteira

- **(a) Aberta.** `app/core/juizes.py` é idêntico à base. A herança mensal de até 6 h também vem da base. A c33 passou a aplicar à janela e à pontualidade a resposta por entrada mesmo quando o par consultado tem outra saída. No turno partido, passou a marcar todo par fechado como `intra_sem_veredito=False` antes de verificar se há um segundo par e um vão reconhecido pelo juiz. A alimentação publica esse zero como veredito. `app/core/juizes.py:215–225` · `../3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/motor_calculo_v2.py:2656–2691` · `app/ponto/motor_calculo_v2.py:1070–1078,1737–1743,2331–2335,3307–3338` · `app/ponto/calculador/alimentacao.py:102–110`
- **(b) Aberta.** A busca por `or date` nos módulos de apuração não achou ocorrência literal. Há data civil como fallback no filtro da ata e no núcleo, com as mesmas expressões na base. A conversão de `datetime` para `.date()` na consulta do previsto também é herdada e ainda é alcançada pelo ramo híbrido. Os novos `getattr` relevantes incluem `tipo_ciclo → None` para selecionar a leitura da ata e `_caudas_na_virada → ()` para a base do banco semanal. Os números 180, 240, 360 e 26 h já existiam. O comercial passou a aplicar 240/360 sobre somas da jornada, e o corte de 360 usa a base bruta quando não há batida. O problema é o uso desses valores e da ausência de dados na decisão. `app/ponto/motor_calculo_v2.py:763–769,1423,2634–2635,3128–3133,3615–3637,3734–3739` · `app/ponto/calculador/nucleo.py:135–142` · `../3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/motor_calculo_v2.py:732–735,1399,2183–2184,3530–3539` · `../3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/calculador/nucleo.py:134–141` · `../3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/turnos.py:390`
- **(c) Aberta.** Nos casos abaixo, a c33 diverge do cadastro do dia ou do suprimido de uma pausa batida. Usei a leitura do aval 2207, que limita a flag à pausa sem batida. `x_aval.txt:2` · `app/docs/LEIS.md:79–80` · `app/ponto/motor_calculo_v2.py:3113–3145,3615–3632`
- **(d) Verde para o escritor.** `PeriodoCalculo.c9` tem `init=False`. Encontrei uma atribuição de produção, em `MotorBase.calcular_mes`. A composição leva o período já carimbado. DIFF na sombra e opus final [nao verificado]. `app/ponto/motor_calculo_v2.py:215–220,2792–2798` · `app/ponto/services/fechamento.py:414–442` · `x_aval.txt:1`

**`GUARDA_COMPETENCIA` intacta.** Na comparação com a base, os dois trechos alterados em `fechamento.py` acrescentam a coleta e a deduplicação de pendências sem dia na composição por fatia. A definição e os pontos de aplicação da guarda são idênticos. `app/ponto/services/fechamento.py:39–53,252,426–437,579,754–773,1086,1681,1881` · `../3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/services/fechamento.py:39–53,747–766`

### Contraexemplos fora dos golden

Valores em minutos. No primeiro caso, rodei o caminho mensal com o pareador da cópia e cadastros sintéticos. No segundo, forneci o recorte da janela para isolar a cauda. No terceiro, forneci um override de pausa no cadastro sintético. Em todos usei o motor e a alimentação da cópia. `app/ponto/motor_calculo_v2.py:2521–2525,2785–2798,3088–3145,3581–3588` · `app/ponto/calculador/alimentacao.py:102–110`

| Cadastro e batidas | `False` | `True` | Devido pela regra fornecida |
|---|---:|---:|---|
| **6x1 de base 12x36**, 19h–07h, 60 devidos e 52 batidos de 00h a 00h52 | **0** | **0** | **8** em ambas. O motor desconta os 52 e zera o suprimido pela tolerância do ramo híbrido. A rubrica publica zero. `app/ponto/motor_calculo_v2.py:3128–3145,4079–4080` · `app/ponto/calculador/regras.py:824–828` · `x_aval.txt:2` |
| **Mesmo cadastro**, saída 07h25, base de HE até 07h, pausa julgada de 07h02 a 07h22 | **60** | **60** | **40** em ambas. O motor desconta 20 do trabalhado, mas usa gozo zero na base para calcular o suprimido. `app/ponto/motor_calculo_v2.py:3088–3101,3128–3145` · `x_aval.txt:2` |
| **5x2 comercial**, 08h–18h, template de 60 e override do dia de 90, só entrada e saída | **90 descontados, 0 indenizados** | **0 descontados, 60 indenizados** | No `False`, o resultado segue L-032. No `True`, são **90 indenizados**, pois o dia declara 90 e o gozo é zero. O ramo `True` lê os 60 da inicialização. `app/escala/models.py:281–308` · `app/ponto/juiz_batida.py:129–139` · `app/ponto/motor_calculo_v2.py:965–981,2112–2119,3619–3641` · `app/docs/LEIS.md:79–80` |

### Asserções alteradas na c33

| Teste | Antes → depois | Conferência | [nao verificado]
|---|---|---|
| `test_calculador_regras.py`, chamada sem veredito | `nao_decide = NAO_DECIDE ∪ SEM_ENTRADA` → mesma união mais `horas_extras_50`. A nova chave deve estar ausente de `valores` e ter motivo não vazio. | Segue a exigência de veredito. Nesse caso, os 60 min de intervalo declarado podem consumir toda a HE que a chamada afirmaria. Os demais valores esperados foram mantidos. O caso dos 45 min de pausa mantém 15 min indenizados quando o teste fornece `(15, 15)` e acrescenta a checagem de pendência quando omite a tupla. Isso testa a leitura do veredito. `app/ponto/tests/test_calculador_regras.py:26–56,93–138,206–222,294–316` · `app/ponto/calculador/regras.py:823–833,862–866` |
| `test_e3_metade_intervalo_cadastrado.py` | Leituras diretas `[]` → `[(motor_calculo_v2, '_julgar_intervalo_comercial')]`. Literais `[]` → `[]`, com busca restrita ao literal exato e ampliada a quatro módulos. | A retirada da proibição de leitura segue L-031. A contagem e o nome da função acompanham a implementação. A asserção não verifica em qual ramo a flag é lida. `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:161–185` · `app/ponto/motor_calculo_v2.py:3615–3625` · `x_aval.txt:2` |
| `test_o280_bateria_da_lei.py` | `(270, 60, 0)` → `(270, 60)` e `(True, 0, 0, 0)` → `(True, 0, 0)`. Nos dois casos saiu o esperado de indenização zero. | Acompanha a retirada do campo de `DiaV3`. Os testes continuam cobrando trabalhado e desconto. A retirada segue a divisão de responsabilidade da L-031. `app/ponto/tests/test_o280_bateria_da_lei.py:3738–3759` · `app/ponto/calculador/periodo.py:176–184,272–294` |
| `test_ramo2b_c2h_saida.py`, cauda sem veredito | `(780, 720, 20, 60, 0, 0)` → `(780, 720, 20, 0, 0, 0)`, mais `censo.sem_veredito_intra == 1`. | Segue L-031 e L-097(b) para a fixture sem veredito. O zero é o valor inicial preservado, e o censo comprova a pendência. O teste vizinho mantém `(800, 720, 60, 60, 0)` e passa a fornecer os 60 min já julgados. `app/ponto/tests/test_ramo2b_c2h_saida.py:205–235` · `app/ponto/motor_calculo_v2.py:253,272` |
| `test_s5b_porta_unica.py` | Sai a exigência `intra_cadastrada_min == _cad_dia` e sai `_cad_min` da lista de nomes proibidos. | Acompanha a mudança de contrato. O selo verifica os dois argumentos restantes do vínculo do dia. `app/ponto/tests/test_s5b_porta_unica.py:182–201` |
| `test_s5b_vinculo_do_dia_efeito.py` | Dois dias presentes, dois valores não nulos e diferentes → igualdade explícita a **1 h** e **2 h** nas duas chaves. | Os números seguem L-031 para os dois cadastros com `True` e sem batida. A fixture constrói cada veredito com a escala já escolhida, antes de chamar a porta. O teste verifica o transporte do veredito. `app/ponto/tests/test_s5b_vinculo_do_dia_efeito.py:48–55,72–98` |

Em `test_feriado_l097_c11.py`, `test_motor_he_c9.py`, `test_par_pelo_turno_c30.py` e `test_s5b_regra_pontualidade.py`, mudam fixtures, argumentos ou o ponto interceptado. Os esperados permanecem. O teste avulso da c32 também mantém **40 min** em trabalho e folga, agora fornecidos à função em `intra_julgada`. `app/ponto/tests/test_feriado_l097_c11.py:111–128` · `app/ponto/tests/test_motor_he_c9.py:24–29,175–195,223–242` · `app/ponto/tests/test_par_pelo_turno_c30.py:95–101` · `app/ponto/tests/test_s5b_regra_pontualidade.py:328–335,433–442` · `app/ponto/tests/test_par_pelo_turno_c32.py:193–203`

As novas asserções da c33, sem esperado anterior, conferem a consulta pelo dia do par exato, a pendência de um dia com 660 min previstos, o controle de 11 h de falta e uma semana de DSR perdido, 40/20 min indenizados com as duas flags, as tuplas comerciais sem batida `(480, 60, 0)` e `(540, 0, 60)` com HE50 zero na rubrica, e a ausência de rubrica comercial sem veredito. Os valores seguem L-085/L-088 e L-031/L-032 nas respectivas fixtures. `app/ponto/tests/test_par_pelo_turno_c32.py:29–71,240–278` · `app/docs/LEIS.md:79–80,117,120` · `x_aval.txt:2`

`test_par_pelo_turno_c31.py` está idêntico em `b50ddc8fc` e na c33. Tem **sete testes**, que passaram em memória com substitutos de infraestrutura. O conteúdo original e o descarte do oitavo caso estão [nao verificado]. O esperado zero descrito no relato contraria o 2207 para pausa batida de 20 sobre 60 com `False`, e o teste presente exige 40 com cada flag. `app/ponto/tests/test_par_pelo_turno_c31.py:58–137` · `x_verif_c32_r.md` · `app/ponto/tests/test_par_pelo_turno_c32.py:171–181` · `x_aval.txt:2`

O runner oficial parou no import de `django.core`. Suíte Django, ocorrência em produção, conferência contra o vivo, pagamento efetivo do adicional e cláusulas de intervalo das CCTs vigentes [nao verificado]. O trecho da PR000251/2026 disponível na cópia trata da hora noturna. `app/manage.py:9–17` · `app/core/regua_cct.py:127–139` · `x_aval.txt:2`

## 10/12 23:07 · sessao f7ef3112bf73 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

Implementei a c43 na cópia. Nas duas flags, a indenização ficou em **10, 40, 10, 5 e 0 min** para os casos 30/20, 60/20, 60/50, 60/55 e 60/60. O teste 55/60 passou de 0 para 5 min. [Testes c42](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/tests/test_intervalo_pre_assinalado_contrato_c42.py:74) · [Testes c43](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/tests/test_intervalo_pre_assinalado_contrato_c43.py:16) [nao verificado]

Cadastro ausente ou insuficiente em jornada que exige pausa aciona a pendência existente. Registrei em `r.md` a lei que falta para casos como 20 min cadastrados numa jornada de 12 h, além do censo e das asserções vizinhas alteradas. [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/r.md:7)

**RED em memória.** Os 11 alvos falharam na base, com 23 falhas de asserção e zero erros. Na c43, passaram os 40 testes da obra e os 88 vizinhos selecionados. Os dez mutantes falharam pelas asserções esperadas. [Execução](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/r.md:42) [nao verificado]

- Repor o corte de 10 min no motor, na rubrica diária ou na V3. Três mutantes. [Cortes](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/r.md:46)
- Voltar a gerar minutos pelo piso no motor, na diária ou na V3. Três mutantes. [Piso](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/r.md:50)
- Suprimir a pendência mensal, repor a barreira de 6 h para pausa batida, aceitar os 60 min padrão no avulso fixo sem janela ou omitir do gozo a pausa curta já marcada pelo juiz. Quatro mutantes. [Demais mutantes](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/r.md:49)

A suíte Django, a certificação do Code, o DIFF na sombra e a verificação do Opus ficam **[nao verificado]**. O executor local encontrou `django.core` indisponível. [Conferência](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/r.md:56) [nao verificado]

## 10/12 23:07 · sessao 67b16385fec3 · - · - · origem=Ronald (tmux)

O ajuste dos leitores passou nos 40 testes da obra. Na base, os 11 testes do RED deram 23 falhas de asserção, sem erros. Os quatro mutantes dos leitores falharam pelas asserções esperadas. `ponto/tests/test_intervalo_pre_assinalado_contrato_c43.py:16`, `ponto/tests/test_intervalo_pre_assinalado_contrato_c42.py:83`.

A chamada direta de `do_dia` sem trabalho publicou zero. O V3 também publicou zero sem pausa em jornadas de 0 h e 5 h, com cadastro válido. `ponto/calculador/regras.py:780`, `ponto/calculador/periodo.py:290`.

## 10/12 23:04 · sessao 67b16385fec3 · - · - · origem=Ronald (tmux)

A c43 passou 40 testes da obra, 88 vizinhos selecionados e os seis testes focados de base de HE. A base `a46cca421` falhou nos 11 alvos do RED, com 23 falhas de asserção e zero erros. Os dez mutantes falharam pelas asserções correspondentes. `ponto/tests/test_intervalo_pre_assinalado_contrato_c43.py:15`, `ponto/tests/test_intervalo_pre_assinalado_contrato_c42.py:83`, `ponto/tests/test_ramo2b_c2_base_da_he.py:475`, `ponto/tests/test_ramo2b_c2h_saida.py:68`.

O recorte mais amplo de HE reproduziu duas falhas e três erros preexistentes da releitura. A suíte canônica do Django e a certificação independente ficam [nao verificado]. `ponto/tests/test_ramo2b_c2h_saida.py:188`, `manage.py:11`.

## 10/12 23:01 · sessao a8a8d3034221 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a suíte Django e enviar ao opus verificador | onde: app/manage.py:11

itens 1=curado 2=curado 3=curado 4=curado 5=fora do escopo | invariantes a=veredito do motor b=pendência quando falta dado c=flag só na pausa não batida d=um escritor de `c9` | testes=140 passaram em memória, 7 REDs contra a c32 e 8 mutantes mortos [nao verificado]

1. A janela lê o dia julgado pelas duas pontas. Quando falta o dia, o fechamento conserva a pendência e a fatia deixa em aberto a decisão de falta e DSR que depende daquele par. O caso de 660 min deu **0 h de falta e 0 semanas de DSR perdido**. Sem o par pendente, o controle deu **11 h de falta e 1 semana perdida**. `app/ponto/motor_calculo_v2.py:1740,2527,2703,3896` · `app/ponto/tests/test_par_pelo_turno_c32.py:45`
2. O comercial aplica o devido uma vez por jornada. Os REDs deram **40 min** por uma pausa de 20 min e **20 min** por duas pausas de 20 min, com ambas as flags. Das 08h às 17h sem batida de pausa, `False` descontou **60 min** e zerou intra e HE50. `True` indenizou **60 min**. O motor registra o adicional de 50% na indenização. Pagamento em reais [nao verificado]. `app/ponto/motor_calculo_v2.py:3605,3650` · `app/ponto/tests/test_par_pelo_turno_c32.py:240,255`
3. O calculador publica os minutos julgados pelo motor. Com vínculo comercial e sem veredito, a rubrica sai em `nao_decide`. `app/ponto/calculador/alimentacao.py:604` · `app/ponto/calculador/regras.py:712` · `app/ponto/tests/test_par_pelo_turno_c32.py:269`
4. A releitura registra a ausência de veredito no censo. O vizinho da cauda passou a cobrar a L-031 e seu complemento. O selo cobra a leitura da flag no sítio único, inclusive contra leitura indireta por `getattr`. O uso herdado de data civil fica registrado no filtro da ata e no núcleo. `app/ponto/calculador/periodo.py:695` · `app/ponto/tests/test_ramo2b_c2h_saida.py:205` · `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:161` · `app/ponto/motor_calculo_v2.py:768` · `app/ponto/calculador/nucleo.py:142`
5. `_final_do_agente` — fora do escopo, dono AVAL-CONFERIDO-NO-CENSO-0712-1345. `bin/disjuntor.py:2583,2597`

`GUARDA_COMPETENCIA` ficou intacta. `PeriodoCalculo.c9` conserva um escritor. O piso e as tolerâncias reservados às outras obras ficaram com os critérios da base. `app/ponto/services/fechamento.py:39` · `app/ponto/motor_calculo_v2.py:63,72,2119,2797,3137`

**Mutantes executados em memória**

| Regra apagada pelo mutante | Falha observada |
|---|---|
| Consultar o dia só pela entrada | A janela usou 06/11 para o par julgado em 05/11. `app/ponto/tests/test_par_pelo_turno_c32.py:29` |
| Retirar a pendência da decisão semanal | Voltaram as 11 h de falta e a perda do DSR. `app/ponto/tests/test_par_pelo_turno_c32.py:45` |
| Cobrar o devido em cada par | A indenização subiu a 80 min nos casos de 40 e 20 min. `app/ponto/tests/test_par_pelo_turno_c32.py:240` |
| Zerar o desconto pré-assinalado com `False` | O período voltou a 540 min trabalhados. `app/ponto/tests/test_par_pelo_turno_c32.py:255` |
| Fabricar veredito pelo cadastro comercial | O calculador publicou 60 min sem decisão do motor. `app/ponto/tests/test_par_pelo_turno_c32.py:269` |
| Repor a conta pela base de HE na releitura | Reapareceram 60 min de indenização no caso pendente. `app/ponto/tests/test_ramo2b_c2h_saida.py:205` |
| Ler a flag por `getattr` fora do sítio único | O selo detectou a leitura. `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:161` |
| Inferir indenização pela pausa total | A rubrica deixou de declarar a falta do veredito. `app/ponto/tests/test_calculador_regras.py:294` |

Os 140 testes rodaram com substitutos de infraestrutura em memória e sem banco. O runner oficial parou no import de `django.core`. Suíte Django, DIFF na sombra e certificação Code/opus [nao verificado]. `app/manage.py:11`

## 10/12 22:56 · sessao 8dc7891520e2 · TOLERANCIA-SEM-LEITOR · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: corrigir a perda de marcações no lote e reconferir a árvore do comboio | onde: app/ponto/tolerancia.py:75

## 1. Invariantes da obra inteira

Comparei em modo somente leitura as cópias `3a19d37e…`, `e05dd9c4…` e `61fddf0b9…`. O diff da obra coincide com o anexo em 62 arquivos, 1.467 inserções e 1.016 exclusões. A identidade Git dos diretórios fica [nao verificado], pois as cópias vieram sem metadados Git.

1. **(a) Autoridade única — viola no resultado.** `core/juizes.py`, `ponto/turnos.py` e `ponto/juiz_batida.py` estão idênticos à base. A obra centraliza o 5/10 em `Tolerancia.perdoa`, mas a c7 acrescenta uma seleção que pode descartar uma marca que o juiz já assentou, usando o tipo bruto para vetar o papel julgado. O lote decide sobre um conjunto menor e pode liberar validação indevida. O motor também recompõe deltas do par quando o conjunto do dia vem vazio ou indeterminado. `app/core/juizes.py:216`, `app/core/juizes.py:222`, `app/core/regua_cct.py:389`, `app/ponto/tolerancia.py:67`, `app/ponto/tolerancia.py:75`, `app/ponto/motor_calculo_v2.py:2242`, `app/chamados/services/validacao.py:1308`.

2. **(b) Sem defaults fora do juiz e sem data civil — viola.** A c7 retira a data civil do resolvedor do par, da janela e do Comercial avulso. A lavratura ainda usa a data civil quando o mapa tem `None`, e o motor ainda usa a data civil para filtrar pares e intervalos quando falta chave no mapa. No 12×36, a pausa consulta `_intra_minima(e, duracao)` antes da recusa por falta de dia, e o chamado converte `e` em data civil. A obra também acrescenta a cadeia saída da base → saída efetiva → saída bruta e, quando faltam pontas conciliadas, pode julgar HE pelo saldo contra o teto diário. Os 5/10 estão na régua central. O 90 visual foi movido da base e preserva seu valor. `app/ponto/motor_calculo_v2.py:1042`, `app/ponto/motor_calculo_v2.py:1699`, `app/ponto/motor_calculo_v2.py:3590`, `app/ponto/services/dia_pago.py:128`, `app/ponto/motor_calculo_v2.py:715`, `app/ponto/motor_calculo_v2.py:3062`, `app/ponto/motor_calculo_v2.py:1389`, `app/ponto/tolerancia.py:107`, `app/core/regua_cct.py:46`, `app/core/regua_cct.py:393`, `app/escala/utils.py:300`, `../3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/motor_calculo_v2.py:65`.

3. **(c) Pausa e indenização — viola.** O juiz entrega pausa batida, valor cadastrado e flag. O 12×36 ainda desconta só a pausa batida e indeniza pelo mínimo sem consultar a flag. A escrita da indenização sem flag é herdada da base. Para pausa **batida**, a regra corrigida pede `devido do cadastro − batido`, com adicional de 50%, qualquer que seja a flag. O motor ainda usa `max(cadastrado, piso)` e zera supressões de até 10 minutos. Os calculadores conservam a mesma falha. Pagamento em reais no Domínio, PDF da CCT e aplicação do caso SDF no comboio [nao verificado]. `app/docs/LEIS.md:79`, `app/docs/LEIS.md:80`, `app/ponto/juiz_batida.py:364`, `app/ponto/juiz_batida.py:405`, `app/ponto/motor_calculo_v2.py:2058`, `app/ponto/motor_calculo_v2.py:3058`, `app/ponto/motor_calculo_v2.py:3070`, `../3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/motor_calculo_v2.py:3072`, `app/ponto/calculador/periodo.py:324`, `app/ponto/calculador/regras.py:873`, `app/folha/export.py:462`.

4. **(d) `PeriodoCalculo.c9` e provas do pouso — aberto.** O campo e seu escritor estão ausentes do código executável desta cópia. A porta de escrita encontrada grava `minutos_base_da_he` e `saida_da_base_da_he`. Escritor único de `c9` na árvore integrada, DIFF na sombra e opus final [nao verificado]. `app/ponto/motor_calculo_v2.py:190`, `app/ponto/motor_calculo_v2.py:224`, `app/ponto/motor_calculo_v2.py:1950`, `app/docs/RELATO.md:23`.

## 2–3. Guarda, exceções e fallbacks

**`GUARDA_COMPETENCIA` preservada.** A definição e todos os usos em `fechamento.py` coincidem com a base. A única alteração no arquivo injeta o colaborador no motor. `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:342`, `app/ponto/services/fechamento.py:749`.

**Zero `except` acrescentado** na obra inteira e na c7. O filtro ainda captura a falha da classificação e devolve campos vazios. A c7 põe a consulta de tolerância fora desse `except` e retira capturas da janela. A exigência de ausência de fallback segue violada pelos caminhos de data civil e de deltas do par. `app/chamados/templatetags/chamados_tags.py:199`, `app/chamados/templatetags/chamados_tags.py:213`, `app/ponto/motor_calculo_v2.py:1541`, `app/ponto/motor_calculo_v2.py:1706`, `app/ponto/services/dia_pago.py:128`, `app/ponto/motor_calculo_v2.py:2242`.

## 4. Asserções vizinhas da c7

O diff contra `e05dd9c4…` altera **13 arquivos de teste existentes** e acrescenta `test_tolerancia_c7.py`. A tabela cobre as mudanças de expectativa, inclusive as indiretas e a retirada do inventário. `app/ponto/tests/test_tolerancia_c7.py:24`, `app/ponto/tests/test_contract_no_batida_date.py:330`, `app/ponto/tests/test_ramo2b_c2l_red_motor.py:74`.

| Asserção | Antes → depois | Julgamento |
|---|---|---|
| Partido semanal, cinco dias de 538 min | HE50 **0 → 50 min** e alerta semanal **`False` → `True`**. Com +1 min, **51 min** e **`True`** permanecem. | Segue a retirada do teto semanal acumulado. A fixture injeta períodos e deixa as marcas sem conciliação. Ela prova a conta do saldo nesse cenário. `app/ponto/tests/test_ramo2b_c2l_red_motor.py:74`, `app/docs/RELATO.md:1157` |
| Herança do vão, entrada sem dia no motor | **`(DIA_21, None)` → `None`**. | Segue a recusa de fabricar dia pela data civil. A partição continua testando o dia julgado do resultado. `app/ponto/tests/test_ramo2_heranca_vao.py:259`, `app/ponto/tests/test_ramo2_heranca_vao.py:266` |
| Herança do vão, cauda com dia no mapa do motor | **`DIA_21` pelo índice `[0]` → `DIA_21` diretamente**. O resultado consolidado continua esperando **`DIA_20`**. | Adaptação do formato retornado. A prova de herança permanece na asserção do consolidado. `app/ponto/tests/test_ramo2_heranca_vao.py:846`, `app/ponto/tests/test_ramo2_heranca_vao.py:851` |
| Selo do corpo do Partido | SHA-256 **`a4425b9a790b75d1bd6b4c7da78a938f70d7a734ae862320416a70865c6d000f` → `36a1e0bb2a29a6340e581b051ec5c1d8f74f6d9e4c00c584ffa0251907feaaa0`**. | Conferi os dois hashes. A troca acompanha o corpo novo. O hash do Partido Noturno permanece. `app/ponto/tests/test_ramo2b_c2u_escopo.py:73` |
| Inventário de usos de data civil | Presença da linha `_dia_do_turno_do_par` / `_ent.date()` → remoção dessa linha. | Segue a remoção daquele fallback. O inventário conserva os demais usos civis do motor. `app/ponto/tests/test_contract_no_batida_date.py:330`, `app/ponto/motor_calculo_v2.py:1042` |
| Janela de saída e O280 | `tolerancia_do_dia().por_dia` → `REGUA_LEGAL['tolerancia_dia_min']`, **10 → 10**. `tolerancia_do_dia().por_marcacao` → `REGUA_LEGAL['tolerancia_marcacao_min']`, **5 → 5**. | Adaptação da fonte dos valores de referência. O O280 continua chamando o juiz da volta sem régua. O `False` agora pode sair da guarda inicial, esvaziando a prova do limiar. `app/ponto/tests/test_janela_he_saida.py:177`, `app/ponto/tests/test_o280_bateria_da_lei.py:3496`, `app/ponto/tests/test_o280_bateria_da_lei.py:3514`, `app/escala/regua_defesa.py:453` |

O lote sem dia ganha a asserção de **zero chamadas ao slot**, coerente com a recusa antecipada. As expectativas da UI, leitor e T4 permanecem. A UI injeta o perdão, o leitor deriva o argumento `perdoado` do próprio status esperado, o T4 injeta os deltas e o T41 injeta os dois `ok` que depois lê. São provas de projeção ou leitura de status já lavrado. Os demais ajustes preservam as expectativas e alimentam dia, colaborador ou régua. `app/chamados/tests/test_lote_seguro_envelope.py:59`, `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:166`, `app/escala/tests/test_leitor_status_pela_fonte.py:44`, `app/escala/tests/test_leitor_status_pela_fonte.py:54`, `app/escala/tests/test_t4_lei_lampada_delta.py:27`, `app/escala/tests/test_t41_leitor_celula.py:263`, `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:108`, `app/ponto/tests/test_ramo2b_c2u_escopo.py:31`, `app/ponto/tests/test_tolerancia_pelo_cadastro.py:90`.

## 5. Contraexemplos fora dos golden

- **Regressão nova da c7, lote A indevido.** Cadastro CLT 5/10, marcos **08h00–12h00 / 14h00–18h00**. A ata reconhece **08h04** como entrada, embora o tipo gravado seja `S`. Há saída às **12h04**, fecho às **18h00** e resposta de volta às **14h04**, sem batida perto do slot. Rodei o pareador real com o papel da ata e `classe_do_lote` em memória, com consultas substituídas por dublês. A c6 devolveu **B**. A c7 devolveu **A**, pois descartou 08h04 pelo tipo bruto e julgou `(4, 4, 0)`. Com o papel reconhecido pelo juiz, há **12 minutos**, acima do teto diário de 10. `app/ponto/turnos.py:873`, `app/ponto/turnos.py:1299`, `app/escala/utils.py:630`, `app/ponto/tolerancia.py:75`, `app/core/regua_cct.py:389`, `app/chamados/services/validacao.py:1308`, `../e05dd9c46000fa7b04e7133095c54c80861bf33d/app/chamados/rotulos.py:125`.

- **Regressão da obra inteira, pausa batida no mesmo dia civil.** Cadastro 12×36 **07h00–19h00**, pausa devida **12h00–13h00**, flag falsa, pausa julgada **12h00–12h50**. Executei o cálculo do período com previsto e pausa do dia alimentados. Em minutos de **trabalho, desconto, indenização e HE50**, obtive **`(670, 50, 0, 0)` na base** e **`(670, 50, 0, 10)` na c6 e na c7**. Pelo aval corrigido, são **10 min de intervalo indenizado a +50% e zero HE**. A c7 preserva a piora em HE da obra inteira nesse caso. `../3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/motor_calculo_v2.py:3146`, `app/ponto/motor_calculo_v2.py:2030`, `app/ponto/motor_calculo_v2.py:3066`, `app/ponto/motor_calculo_v2.py:3070`, `app/ponto/motor_calculo_v2.py:3148`, `app/ponto/tolerancia.py:29`.

## 6. Os quatro bloqueios da c6

| Bloqueio | Veredito na c7 |
|---|---|
| **1. Dia julgado e lavratura** | **Aberto, com cura parcial.** Janela e Comercial avulso passam a exigir dia julgado. A lavratura ainda cai na data civil e os campos numéricos de HE e pontualidade seguem para o fechamento sem a pendência do período. `app/ponto/motor_calculo_v2.py:1699`, `app/ponto/motor_calculo_v2.py:3590`, `app/ponto/services/dia_pago.py:128`, `app/ponto/services/dia_pago.py:197`, `app/ponto/services/fechamento.py:1190`, `app/ponto/services/fechamento.py:1242` |
| **2. Pausa sem desconto e indenização sem flag** | **Herdado na escrita da pausa e da indenização.** Reproduzi **`(710, 0, 60, 0)`** na virada nas três cópias, com 90 min declarados para o dia e flag falsa. No mesmo dia civil, a c7 retirou os **20 min de HE** que saíam na c6, conservando **710/0/60**. O aval pede **`(620, 90, 0, 0)`** nesse cadastro. Para pausa batida, a regressão de HE da obra permanece no contraexemplo acima. `app/docs/LEIS.md:79`, `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:108`, `app/ponto/tests/test_tolerancia_c7.py:131`, `app/ponto/motor_calculo_v2.py:3078`, `app/ponto/motor_calculo_v2.py:3142` |
| **3. Tolerância no `semanal_44`** | **Curado para o bloqueio relatado.** A c7 julga cada dia e retira suas sobras elegíveis perdoadas antes de somar a semana. Reexecutei em memória os dois casos: **2.643 min → 0 HE50** e **2.647 min → 7 HE50**. `app/ponto/motor_calculo_v2.py:3477`, `app/ponto/tests/test_tolerancia_c7.py:25` |
| **4. Lote A e julgamento diário** | **Aberto, com cura parcial.** Reexecutei o golden de **+4/+4/+4**, que agora dá **B** com e sem ata vinculada. O contraexemplo do tipo corrigido pelo juiz dá **A** indevido. `app/ponto/tests/test_tolerancia_c7.py:48`, `app/ponto/tolerancia.py:75`, `app/chamados/services/validacao.py:1308` |

**Partido diário, L-093.** Rodei a mesma fixture em memória nas três cópias. Em minutos de **atraso, antecipada e HE50**, a base deu **`(0, 0, 0)`**, a c6 e a c7 deram **`(4, 0, 0)`**, e o teste espera **`(4, 0, 4)`**. A falha de HE é herdada da base e permanece em 0. Nesse caso, a c7 preserva os 4 min de atraso já obtidos na c6. `app/ponto/tests/test_tolerancia_pelo_cadastro.py:17`, `app/ponto/tests/test_tolerancia_pelo_cadastro.py:82`, `app/docs/LEIS.md:111`, `app/ponto/motor_calculo_v2.py:3455`.

**Execução.** Dez testes dirigidos passaram em memória com dublês. Em outro recorte, reproduzi um `AttributeError` na c6 e na c7: o teste F0 ainda procura no motor o 90 movido para `escala/utils.py`. A reprodução local do **75/77**, a suíte Django integrada, produção, sombra e opus final ficam [nao verificado]. O comando Django parou no import de `django.core`. `app/ponto/tests/test_tolerancia_c7.py:25`, `app/chamados/tests/test_lote_seguro_envelope.py:11`, `app/escala/tests/test_leitor_status_pela_fonte.py:21`, `app/ponto/tests/test_f0_conformidade.py:31`, `app/escala/utils.py:300`, `app/manage.py:11`.

## 7. Invasão de escopo

**A c7 muda a composição do limite de HE pela pausa sem batida.** Em `motor_calculo_v2.py:3142`, ela estende a todos os dias a exceção antes restrita à virada. Quando há indenização e nenhuma pausa batida, o limite soma todo o desconto cadastrado, em vez de aplicar o mínimo entre desconto e suprimido. A mudança ocorre antes do julgamento de tolerância e altera HE mesmo com as mesmas marcações. É uma intervenção na regra de pausa e de sua repercussão, no escopo de PAR/INTERVALO. `app/ponto/motor_calculo_v2.py:2030`, `app/ponto/motor_calculo_v2.py:3142`, `app/ponto/motor_calculo_v2.py:3152`, `../e05dd9c46000fa7b04e7133095c54c80861bf33d/app/ponto/motor_calculo_v2.py:3152`.

## 10/12 22:54 · sessao 46c8966a7019 · - · - · origem=Ronald (tmux)

A porta de pendência é `ResultadoMes.periodos_sem_dia_julgado`. O motor publica o período sem rubricas, o fechamento bloqueia a lavratura e o O85 recusa o resultado incompleto. Para exibir o motivo no dia, `AnomaliaDeTurno` já carrega a data julgada e entra no espelho. `ponto/motor_calculo_v2.py:2912`, `ponto/services/fechamento.py:976`, `ponto/services/fechamento.py:1064`, `ponto/adaptador_motor.py:13`, `ponto/services/espelho.py:668`.

O RED pode alimentar uma célula de jornada 07h–19h sem pausa declarada ou com 15 min, com template vivo de 60 min, nas duas flags. Deve exigir o id na porta de pendência, ausência de carimbo e anomalia com a data julgada. A c42 mede o piso ou a pré-assinalação e segue sem publicar essa pendência. `ponto/tests/test_intervalo_pre_assinalado_contrato_c42.py:20`, `ponto/motor_calculo_v2.py:2097`, `ponto/motor_calculo_v2.py:2115`, `ponto/motor_calculo_v2.py:2219`.

O avulso exige cuidado com o default de 60 min do template fixo. O leitor sem `pausas=` aceita esse campo após falhar em localizar uma janela, enquanto o caminho vinculado já barra o default fixo. `escala/models.py:103`, `escala/models.py:110`, `ponto/juiz_batida.py:166`.

## 10/12 22:53 · sessao d5ece130ae23 · - · - · origem=Ronald (tmux)

Censo enviado. Os leitores executáveis do corte e do piso estão no motor, nas regras diárias e na releitura V3. A validação do cadastro usa a tabela do Art. 71 em outra porta. `ponto/motor_calculo_v2.py:2088`, `ponto/calculador/regras.py:843`, `ponto/calculador/regras.py:871`, `ponto/calculador/periodo.py:183`, `ponto/calculador/periodo.py:295`, `escala/models.py:594`.

Identifiquei os testes vizinhos com expectativas de corte ou de piso e o caminho pré-assinalado com flag `False`, que pode pular a apuração do suprimido. A pendência mensal tem uma porta consumida pelo fechamento. `ponto/tests/test_intra_tolerancia.py:34`, `ponto/tests/test_e3_metade_intervalo_cadastrado.py:64`, `ponto/tests/test_calculador_regras.py:93`, `ponto/tests/test_ramo2b_turno_que_cruza.py:339`, `ponto/tests/test_ramo2b_c2_base_da_he.py:348`, `ponto/tests/test_ramo2b_c2h_saida.py:136`, `ponto/tests/test_turno_partido_zona4.py:19`, `ponto/motor_calculo_v2.py:2174`, `ponto/services/fechamento.py:976`.

A suíte Django, os REDs e os mutantes ficam [nao verificado] neste levantamento. `manage.py:11`. [nao verificado]

## 10/12 22:50 · sessao 461fdeb88645 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

Implementei a c42 na cópia. Em memória, a pausa batida de 20/30 indenizou **10 min** e a de 20/60 indenizou **40 min**, mesmo com 90 no template vivo. O turno partido voltou a apresentar **480 min** no espelho e no leitor da grade. O mensal publica o período sem dia julgado antes de calcular rubricas. [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/r.md:5)

O caso **55/60 → 0** ficou registrado para TOLERANCIA-SEM-LEITOR. Para cumprir o resultado explícito de 20/30, apliquei uma exceção na igualdade de 10 minutos suprimidos quando o cadastro prevê 30 e houve pausa batida. [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/r.md:12) [nao verificado]

A forma `PeriodoCalculo.c9` está ausente na cópia. O teste estrutural identificou `MotorBase._escrever_base_da_he` como a única porta explícita de escrita dos dois campos da base de HE. A equivalência com o C9 do aval está [nao verificado]. [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/r.md:8) [nao verificado]

**RED-CERTO em memória.** Os 12 testes novos deram 20 falhas de asserção na c41, sem erros. Os 30 testes da obra passaram na c42, e cada um dos 20 mutantes derrubou a asserção selecionada. O relatório descreve as mutações e os resultados. [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/r.md:39) [nao verificado]

**Bloqueio da suíte canônica.** O comando Django com os três módulos da obra e os dez do laudo saiu com código 1 no import de `django.core`. O comando completo e as limitações do recorte em memória estão no relatório. A certificação do Code, o DIFF na sombra e o opus final estão [nao verificado]. [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/r.md:17) [nao verificado]

## 10/12 22:46 · sessao 7725eb8ee604 · TOLERANCIA-SEM-LEITOR · construtor · origem=Code

A c7 ficou na cópia de trabalho sobre `e05dd9c46`, com os REDs, os resultados e os itens fora do escopo registrados no [r.md](/home/ronald/wt-codex-tolerancia-sem-leitor-180533/app/r.md:1).

- O Partido semanal passou de **3 para 0 min de HE50** no contraexemplo. A saída isolada de +7 na sexta mantém **7 min de HE50**. A conciliação desconta as sobras elegíveis perdoadas em cada dia. [Teste do Partido](/home/ronald/wt-codex-tolerancia-sem-leitor-180533/app/ponto/tests/test_tolerancia_c7.py:25) [nao verificado]
- O lote dá **B com e sem ata vinculada** no caso +4/+4/+4. A tela e o lote leem o mesmo núcleo que o motor usa para julgar as marcações. [Testes de lote e tela](/home/ronald/wt-codex-tolerancia-sem-leitor-180533/app/ponto/tests/test_tolerancia_c7.py:48) [nao verificado]
- Janela e Comercial usam o dia julgado. O teste da virada fixa os valores herdados de pausa em **710 trabalhados, 0 descontados e 60 indenizados** para medir só a HE. [Testes de contexto e virada](/home/ronald/wt-codex-tolerancia-sem-leitor-180533/app/ponto/tests/test_tolerancia_c7.py:115) [nao verificado]

Os **9 testes novos** falharam na base e passaram na c7 em memória. Os **12 mutantes** falharam por asserção. Eles retiram o perdão diário da semana ou o teto diário do lote, esvaziam as marcas sem ata, desviam tela ou lote do núcleo, restauram a data civil na janela, no Comercial ou no limite de HE, ou recriam o veredito padrão na gradação, na frase ou nos dois calculadores. [Tabela RED-CERTO](/home/ronald/wt-codex-tolerancia-sem-leitor-180533/app/r.md:11) [nao verificado]

`PYTHONDONTWRITEBYTECODE=1 python3 manage.py test --settings=config.settings_test` parou na importação de `django.core`. O ensaio ampliado em memória teve **75 aprovações em 77 testes**, com uma falha herdada no Partido diário de L-093 e um teste de exportação bloqueado pelo Django. Suíte integrada, DIFF na sombra e opus final **[nao verificado]**. [Comando e resultados](/home/ronald/wt-codex-tolerancia-sem-leitor-180533/app/r.md:27) [nao verificado]

## 10/12 22:42 · sessao 405663b80ed4 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: corrigir a origem dos vereditos, retirar os fallbacks, aplicar a intrajornada por jornada e registrar a falha de leitura | onde: app/ponto/calculador/alimentacao.py:609, app/ponto/calculador/regras.py:729, app/ponto/motor_calculo_v2.py:3585, bin/disjuntor.py:2597

Comparei a cópia `b50ddc8fcd0a91878965335d0cdfa8561e1d05ca` com as cópias da base `3a19d37ec` e da c31 `911e45d09`. Os 12 arquivos da c32 correspondem aos blobs do patch fornecido. A identidade do objeto commit no Git fica [nao verificado]. `x_diff_c32.patch:1`

### Achados da c31

| Achado | Veredito |
|---|---|
| **1. Dia julgado e pendência** | **Aberto, com a quebra no fechamento curada.** O motor publica `AnomaliaDeTurno` com dia `None`, o fechamento conserva a pendência, e o PDF a aceita. A janela e a pontualidade leem o mapa do juiz, sem a antiga sobrescrita pelo dia herdado. O R3 passa o dia ao cálculo do período, mas a janela continua consultando o mapa pela entrada. Em memória, um par sem dia, com um único dia obrigatório de 660 min, produziu a pendência, mapa vazio, **11 h de falta e uma semana de DSR perdido**. `app/ponto/motor_calculo_v2.py:1720–1723,2310–2316,2649–2664,2840–2845,2877–2919,2955` · `app/ponto/services/fechamento.py:426–434` · `app/relatorios/pdf_espelho.py:299–300` |
| **2. L-031 e L-032** | **Aberto, com os casos 12x36 de referência curados.** Com 60 min devidos e 20 batidos, o ramo 12x36 apura 40 com as duas flags e usa a pausa inteira na cauda. O comercial sem batida com `False` passou a zerar a indenização, mas segue sem descontar o pré-assinalado. A c32 também passou a aplicar o devido inteiro a cada par comercial com pausa batida. `app/ponto/motor_calculo_v2.py:3087–3112,3576–3605` · `app/ponto/tests/test_par_pelo_turno_c32.py:119–146,167–179` · `x_aval.txt:2` |
| **3. Tolerância do art. 58 §1** | **Herdado da base.** As duas cópias usam 10 min por marcação e 20 no dia. Em `aplicar_tolerancia`, um atraso isolado de 8 min fica zerado nas duas. A régua legal da cópia declara 5 min por marcação e 10 no dia. `../3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/motor_calculo_v2.py:60–61,2259–2263` · `app/ponto/motor_calculo_v2.py:63–64,2274–2278` · `app/core/regua_cct.py:39–46` |
| **4. Captura silenciosa** | **Aberto na obra inteira.** `_final_do_agente` captura qualquer `Exception` e devolve o mesmo `None` usado quando nenhum final foi identificado. A negativa do chamador perde a causa. A função já está na cópia c30 e está ausente da base. A c32 acrescenta zero capturas sobre a c31. Das outras três capturas acrescentadas desde a base, uma devolve o motivo ou relança e duas emitem motivo e código de saída. `bin/disjuntor.py:2583–2614,2649–2654` · `../987dc8d03959e705aea2a501bfc8b375a96d9e51/bin/disjuntor.py:2583–2599` · `../3a19d37ec26e29840ae2b6e8880596e09aa81f3d/bin/disjuntor.py:2559–2568` · `bin/rito.py:23–33,133–139` |

### Invariantes da obra inteira

- **(a) Nenhum juiz novo — aberto.** `core/juizes.py` está idêntico à base. A herança mensal de até 6 h já existia, e a c32 deixou de gravá-la no mapa lido pela janela e pela pontualidade. A pausa ainda ganha um segundo caminho de decisão. Com vínculo comercial e sem veredito do motor, a alimentação afirma veredito suficiente e `do_dia` calcula a indenização com entradas e limiar próprios. O motor comercial usa envelope `>240` min para pausa batida, enquanto esse caminho do calculador exige bruto `>360`. `app/core/juizes.py:215–225` · `../3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/motor_calculo_v2.py:2656–2691` · `app/ponto/motor_calculo_v2.py:2645–2652,3576–3588` · `app/ponto/calculador/alimentacao.py:602–615` · `app/ponto/calculador/regras.py:729–742`
- **(b) Sem default fora do juiz e sem fallback civil — aberto.** O filtro da ata ainda usa `.date()` da entrada para excluir pares e intervalos sem chave, e o núcleo ainda usa `.date()` para pares entregues sem dia. Ambos vêm da base. Na c32, `do_dia` usa a pausa total quando `pausa_batida_min` falta, embora a pausa total possa conter vãos e pré-assinalação. `reler` usa `getattr(..., None)` para acionar a conta histórica pelo recorte da HE quando falta veredito. O limiar de 180 min, o de 360 min e o envelope de 26 h já existiam. O uso de 360 min sobre o bruto da pausa batida é uma condição nova. `app/ponto/motor_calculo_v2.py:751–757` · `app/ponto/calculador/nucleo.py:135–159` · `../3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/motor_calculo_v2.py:732–735,2183–2184,3068–3076` · `../3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/calculador/nucleo.py:135–142` · `../3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/turnos.py:389–390` · `app/ponto/calculador/alimentacao.py:633–639` · `app/ponto/calculador/regras.py:727–742` · `app/ponto/calculador/periodo.py:758–765`
- **(c) Cadastro, pré-assinalação e pausa batida — aberto.** O aval 2207 limita a flag à pausa sem batida e manda indenizar o suprimido da pausa batida com adicional de 50%. Os contraexemplos abaixo mostram desconto omitido, indenização duplicada e indenização suprimida conforme o ramo. `x_aval.txt:1–2` · `app/docs/LEIS.md:79–80` · `app/ponto/motor_calculo_v2.py:3087–3112,3576–3605`
- **(d) Um escritor de `PeriodoCalculo.c9` — verde.** O campo tem `init=False`. O único carimbo de produção encontrado é `periodo.c9 = c9` em `MotorBase.calcular_mes`. A composição recebe o período carimbado. DIFF na sombra e opus final [nao verificado]. `app/ponto/motor_calculo_v2.py:215–220,2740–2749` · `app/ponto/services/fechamento.py:413–437` · `x_aval.txt:1`

**`GUARDA_COMPETENCIA` intacta.** Na comparação com a base, as únicas alterações em `fechamento.py` estão na composição das pendências por fatia. A declaração da guarda e seus pontos de aplicação permanecem idênticos. `app/ponto/services/fechamento.py:39–53,252,426–437,754–773` · `../3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/services/fechamento.py:39–53,747–766`

### Asserções alteradas na c32

Na grade de pausas, cada alteração do esperado vale para três asserções. Elas conferem a tupla do motor, a tupla do oráculo e os minutos da rubrica. O adicional monetário de 50% fica [nao verificado]. `app/ponto/tests/test_ramo2b_c2h_saida.py:119–137`

| Asserção | c31 → c32 | Regra |
|---|---|---|
| Dia da cauda consultado pela janela e pela pontualidade | `(DIA_20, True)` → `(DIA_21, True)` | Segue o aval quanto à fonte do dia. A asserção lê o mapa. O teste ainda atribui a folga mensal ao dia 20. `app/ponto/tests/test_ramo2_heranca_vao.py:844–856` · `x_aval.txt:1` |
| Pausa que cruza o marco | `40 → 20` min | 2207, `60 − 40` batidos. `app/ponto/tests/test_ramo2b_c2h_saida.py:59` |
| Pausa que começa no marco | `60 → 40` min | 2207, `60 − 20` batidos. `app/ponto/tests/test_ramo2b_c2h_saida.py:60` |
| Pausa na cauda | `60 → 40` min | 2207, `60 − 20` batidos. `app/ponto/tests/test_ramo2b_c2h_saida.py:62` |
| Dois vãos | `20 → 0` min | 2207, `60 − (20 + 40)` batidos no mesmo par. `app/ponto/tests/test_ramo2b_c2h_saida.py:63` |
| Previsto zero | `40 → 20` min | 2207, `60 − 40` batidos com cadastro de pausa de 60. `app/ponto/tests/test_ramo2b_c2h_saida.py:64,73–92` |
| Pausa que atravessa a entrada efetiva | `(780, 700, 20, 40)` → `(780, 700, 20, 30)` | O motor segue 2207, `60 − 30` batidos, com 20 min de desconto dentro da janela. A asserção da releitura acompanha o esperado do motor e continua exigindo zero HE. `app/ponto/tests/test_ramo2b_c2h_saida.py:234–271` |

O vizinho de releitura sem veredito continua exigindo **60 min de indenização para 20 min batidos na cauda**, pois exercita o fallback histórico. O selo estrutural que exige zero leituras diretas de `intervalo_indenizavel` também ficou incompatível com a leitura comercial acrescentada, que a regra atual pede no caso sem batida. `app/ponto/tests/test_ramo2b_c2h_saida.py:205–217` · `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:156–175` · `app/ponto/motor_calculo_v2.py:3589–3593` · `x_aval.txt:2`

`test_par_pelo_turno_c31.py` entrou com **sete casos**. O conteúdo original e o ato de descartar o oitavo estão [nao verificado]. O esperado zero descrito no laudo contraria o 2207 para pausa curta batida com `False`. A c32 agora exige 40 min com `False` e com `True`. `app/ponto/tests/test_par_pelo_turno_c31.py:58–137` · `app/ponto/tests/test_par_pelo_turno_c32.py:119–134` · `x_aval.txt:2`

### Contraexemplos fora dos golden

Usei cadastros sintéticos em memória. Os valores abaixo são minutos. A primeira linha mede cálculo mensal com pareamento e as duas seguintes medem cálculo de período e rubricas com dia e janela fornecidos. `app/ponto/motor_calculo_v2.py:2740–2749,3061–3119,3549–3605` · `app/ponto/calculador/alimentacao.py:102–110,628–639`

| Cadastro e batidas | Resultado | Pelo aval |
|---|---|---|
| **6x1 comercial**, um cadastro diário de 60 min. Dois pares no mesmo dia, 07h–12h e 16h–21h, cada um com pausa batida e julgada de 20 min. **`False` e `True`**, separadamente. | Na c31, **0** de intra. Na c32, **80** tanto no motor quanto na rubrica. O motor cobra 40 por par e a rubrica soma os dois. | **20** com cada flag, `60 − 20 − 20`. `../911e45d09d8bc7173f1fa945454b26d02ba8b302/app/ponto/motor_calculo_v2.py:3556–3575` · `app/ponto/motor_calculo_v2.py:3576–3604` · `app/ponto/calculador/alimentacao.py:107–110` · `x_aval.txt:2` |
| **6x1 com base 12x36**, 19h–07h, 60 devidos, 52 batidos. **`False` e `True`**, separadamente. | **0** no motor e **8** na rubrica com cada flag. A fábrica seleciona a geometria 12x36, mas o ciclo 6x1 cai no ramo que zera o suprimido até 10 min. | **8** com cada flag. `app/ponto/motor_calculo_v2.py:69–72,3067–3070,3102–3119,4038–4039` · `app/ponto/calculador/regras.py:737–742` · `x_aval.txt:2` |
| **6x1 comercial**, 08h–17h, 60 pré-assinalados, só entrada e saída, **`False`**. | **540 trabalhados, 0 descontados, 0 de intra e 60 de HE50** na rubrica. O teste comercial da c32 confere apenas a indenização. | **480 trabalhados, 60 descontados, 0 de intra e 0 de HE**. `app/ponto/motor_calculo_v2.py:3576–3605` · `app/ponto/calculador/regras.py:867,891–900` · `app/ponto/tests/test_par_pelo_turno_c32.py:119–124,167–179` · `app/docs/LEIS.md:79–80` |

Ocorrência na frota, cláusulas de intervalo das CCTs vigentes, conferência contra o vivo, suíte Django integral e pagamento efetivo do adicional [nao verificado]. O trecho da PR000251/2026 disponível no código trata da hora noturna. `app/core/regua_cct.py:127–139`

## 10/12 22:42 · sessao 8d9449b80602 · - · - · origem=Ronald (tmux)

- `GUARDA_COMPETENCIA` e seus usos estão intactos na obra inteira. A comparação com `3a19d37ec` apontou apenas as alterações de composição de pendência. `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:252`, `app/ponto/services/fechamento.py:426`, `app/ponto/services/fechamento.py:754`.
- `core/juizes.py` coincide byte a byte com a base. `PeriodoCalculo.c9` tem `init=False` e um escritor de produção no fechamento mensal do período. `app/core/juizes.py:215`, `app/ponto/motor_calculo_v2.py:220`, `app/ponto/motor_calculo_v2.py:2748`.
- **Captura silenciosa aberta.** A c32 não acrescenta `except`. A obra acrescenta quatro. `_final_do_agente` já existe na c30 e na c31, mas está ausente da base. Ele converte qualquer exceção no mesmo `None` usado quando falta identificação, sem preservar o erro. `laudo_nega` devolve o motivo ou relança. Os dois ramos de `rito.py` devolvem motivo e código de erro. `bin/disjuntor.py:2583`, `bin/disjuntor.py:2597`, `bin/disjuntor.py:2607`, `bin/disjuntor.py:2649`, `bin/rito.py:23`, `bin/rito.py:136`, `../3a19d37ec26e29840ae2b6e8880596e09aa81f3d/bin/disjuntor.py:2561`.
- **Tolerância herdada.** O mesmo limite de 10 min por marcação aparece no código da base e da c32. A régua legal cadastrada contém 5 min por marcação e 10 min no dia. `../3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/motor_calculo_v2.py:60`, `../3a19d37ec26e29840ae2b6e8880596e09aa81f3d/app/ponto/motor_calculo_v2.py:2259`, `app/ponto/motor_calculo_v2.py:63`, `app/ponto/motor_calculo_v2.py:2274`, `app/core/regua_cct.py:45`.
- **Autoridade do dia ainda aberta.** Em memória, o juiz reconheceu como entrada uma marcação gravada `S` às 19:12 e publicou o dia, com saída às 07:00. Injetei o mesmo início com a saída geométrica às 06:45. A consulta da janela respondeu `(DIA, True)`, mas o mensal publicou zero períodos, mapa vazio e pendência de dia. A composição mensal exige o par exato ou consulta um índice que aceita somente marcações gravadas `E`. O teste c32 injeta o par exato e verifica somente o mapa da janela. `app/ponto/motor_calculo_v2.py:1004`, `app/ponto/motor_calculo_v2.py:2649`, `app/ponto/motor_calculo_v2.py:2658`, `app/ponto/tests/test_par_pelo_turno_c32.py:65`.
- **Pausa ainda aberta.** Em memória, a fábrica selecionou `Motor12x36ComEscala` para o 6x1 contínuo noturno com intervalo devido de 60 min. Com trabalho de 19:00 a 07:25, pausa batida às 06:50–07:10 e corte de HE às 07:00, o motor devolveu 50 min indenizados tanto com `False` quanto com `True`, contra os 40 do aval. No comercial 08:00–17:00, previsto líquido 480, 60 min pré-assinalados e `False`, sem batida de pausa, motor e calculador deram 540 trabalhados, zero desconto, zero indenização e 60 HE. O devido pela L-031/L-032 é 480 trabalhados, 60 descontados, zero indenização e zero HE. `app/ponto/motor_calculo_v2.py:3065`, `app/ponto/motor_calculo_v2.py:3102`, `app/ponto/motor_calculo_v2.py:3576`, `app/ponto/motor_calculo_v2.py:3771`, `app/ponto/motor_calculo_v2.py:4040`, `app/ponto/calculador/regras.py:891`, `app/docs/LEIS.md:79`, `x_aval.txt:2`.
- **Defaults novos.** A presença de vínculo fora do 12x36 basta para a alimentação declarar `intra_sem_veredito=False` na ausência de veredito. `do_dia` também trata a pausa agregada como batida quando falta a medida batida, embora a alimentação registre que a agregada inclui vãos e desconto pré-assinalado. O teste avulso da c32 depende desse comportamento. `app/ponto/calculador/alimentacao.py:602`, `app/ponto/calculador/alimentacao.py:633`, `app/ponto/calculador/regras.py:727`, `app/ponto/tests/test_par_pelo_turno_c32.py:156`.
- Os doze blobs da c32 coincidem com o patch anexado. Metadados Git do commit, CCT integral de cada empresa e execução em produção [nao verificado]. `x_diff_c32.patch:1`, `app/core/regua_cct.py:129`.

## 10/12 22:40 · sessao c0f0cdda7c7c · - · - · origem=Ronald (tmux)

Comparei as cópias c31 e c32. Dois testes existentes mudaram valores esperados. `app/ponto/tests/test_ramo2_heranca_vao.py:850` · `app/ponto/tests/test_ramo2b_c2h_saida.py:59–64,263`

| Asserção | c31 → c32 | Julgamento |
|---|---|---|
| Dia da cauda no mapa consumido pela janela e pela pontualidade | `(DIA_20, True)` → `(DIA_21, True)` | Segue o aval 2130 quanto à origem do dia. A asserção observa o mapa. O resultado mensal ainda atribui a folga ao dia 20. `app/ponto/tests/test_ramo2_heranca_vao.py:844–856` · `app/ponto/motor_calculo_v2.py:1049–1059,2645–2652,2744–2749` |
| Pausa cruza o marco | 40 → 20 min | 60 − 40 batidos, aval 2207. `app/ponto/tests/test_ramo2b_c2h_saida.py:59,134–136` |
| Pausa começa no marco | 60 → 40 min | 60 − 20 batidos, aval 2207. `app/ponto/tests/test_ramo2b_c2h_saida.py:60,134–136` |
| Pausa na cauda | 60 → 40 min | 60 − 20 batidos, aval 2207. `app/ponto/tests/test_ramo2b_c2h_saida.py:62,134–136` |
| Dois vãos | 20 → 0 min | 60 − (20 + 40) batidos, aval 2207. `app/ponto/tests/test_ramo2b_c2h_saida.py:63,134–136` |
| Previsto zero | 40 → 20 min | 60 − 40 batidos com cadastro explícito, aval 2207. `app/ponto/tests/test_ramo2b_c2h_saida.py:64,73–92,134–136` |
| Pausa atravessa a entrada efetiva | `(780,700,20,40)` → `(780,700,20,30)` | O teste fornece 30 minutos batidos e verifica 20 descontados na janela. A indenização de 30 segue o aval 2207. A releitura herda o mesmo esperado e mantém zero HE. `app/ponto/tests/test_ramo2b_c2h_saida.py:234–271` |

O arquivo `app/ponto/tests/test_par_pelo_turno_c31.py` entra na c32 com sete casos nas linhas 58, 69, 78, 91, 100, 108 e 119. O oitavo esperado e o histórico do descarte estão [nao verificado]. A hipótese descrita pelo construtor, zero para pausa curta batida com flag `False`, contraria o aval 2207. A c32 agora cobra 40 minutos em ambas as flags. `x_aval.txt:2` · `app/ponto/tests/test_par_pelo_turno_c32.py:119–134`

O selo vizinho intocado `test_ESTRUTURAL_o_motor_NAO_le_intervalo_indenizavel` falha pela própria expressão AST. Executei o predicado em memória e obtive lista vazia na c31 e a leitura da linha 3590 na c32. O aval atual pede essa leitura no intervalo sem batida. `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:156–175` · `app/ponto/motor_calculo_v2.py:3585–3593` · `x_aval.txt:2`

O teste de turno partido valida apenas o motor, que indeniza 20 para uma pausa batida de 160 dos 180 minutos cadastrados. O calculador recebe os 160 como vão contabilizado pelo núcleo e zero como pausa batida interna. Executei núcleo e `do_dia` em memória nas duas cópias com os insumos correspondentes. A rubrica dá zero com `False` e 20 com `True` nas duas, embora a regra peça 20 nas duas flags. É uma divergência herdada da c31. `app/ponto/tests/test_ramo2b_c2h_saida.py:151–170` · `app/ponto/motor_calculo_v2.py:3220–3240,3295–3324` · `app/ponto/calculador/alimentacao.py:102–110,139–140,609–615,627–636` · `app/ponto/calculador/nucleo.py:155–159` · `app/ponto/calculador/regras.py:737–752`

## 10/12 22:38 · sessao 9da92ea49bfe · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: verde | proximo: colar complemento | onde: app/docs/LEIS.md:79

```markdown
| **L-031 (complemento)** | INTRAJORNADA BATIDA A MENOR. O DEVIDO e o do CADASTRO (30 min por ajuste entre empregado e empregador, cl. 35, ou 60 min). SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia. A cl. 37, VII, trata de descontos e HE por variacao nas marcacoes. A pausa batida a menor indeniza o SUPRIMIDO com adicional de 50%, qualquer que seja `TipoEscala.intervalo_indenizavel`. A flag decide so o intervalo NAO BATIDO. A base da indenizacao e o salario mais o adicional de periculosidade quando pago habitualmente (cl. 35, par. unico). O Dominio calcula o valor em reais. A pre-anotacao do intervalo e autorizada pela cl. 36, par. unico. Seguem os minutos a indenizar pela regra (CADASTRO / BATIDO -> SUPRIMIDO). 60 / 20 -> 40 min, 30 / 20 -> 10 min, 60 / 50 -> 10 min. (SDF: cl. 25, aguarda aval) | avais Ronald 2207 (`L031-BATIDA-CURTA-1012-2207`, x_aval_2207.txt:1) e 2215 (`CCT-INTERVALO-1012-2215`, x_aval_2215.txt:1). CLT art. 71, § 4º (x_aval_2207.txt:1). CCT PR000251/2026 (CCT_PR000251_2026.pdf:p.15:34–43, cl. 35 e par. unico, p.16:4–7, cl. 36, par. unico, p.16:27–36 e p.17:1–17, cl. 37, VII, conforme x_cct_2215b_r.md:8). |  |  |  |  |
```

## 10/12 22:37 · sessao 81bb9d01ee09 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: volta ao chat | onde: app/ponto/motor_calculo_v2.py:2084

Parei no passo 0. Duas divergências na cópia impedem o complemento da L-031. Os exemplos abaixo vêm dos trechos de cálculo da cópia. O comportamento em produção está [nao verificado]. (`x_aval_2207.txt:1`, `x_aval_2215.txt:1`, `app/ponto/motor_calculo_v2.py:2082–2084`, `app/ponto/motor_calculo_v2.py:3072–3092`.)

1. **Devido de 30 min.** Sem mínimo definido por perfil, o motor usa o maior valor entre o cadastro e o piso legal. Em jornada acima de 6h, com 30 min cadastrados por ajuste e 20 min batidos, a cópia calcula **40 min** de indenização. Pelo aval 2215, a diferença seria **10 min**. Com 60 min cadastrados e 20 min batidos, os **40 min** conferem com o exemplo do aval 2207. (`x_aval_2207.txt:1`, `x_aval_2215.txt:1`, `app/escala/models.py:17–21`, `app/ponto/motor_calculo_v2.py:2082–2084`, `app/ponto/motor_calculo_v2.py:3072–3092`.)
2. **Tolerância de 10 min.** A cópia zera a indenização quando a diferença é de até 10 min. Com 60 min devidos e 50 min batidos, a cópia dá **0 min**. Pela fórmula dos avais, seriam **10 min**. (`x_aval_2207.txt:1`, `x_aval_2215.txt:1`, `app/ponto/motor_calculo_v2.py:66–69`, `app/ponto/motor_calculo_v2.py:3080–3092`.)

**CCT PR000251/2026.** A cl. 35 faculta o intervalo de 30 minutos «mediante ajuste entre empregado e empregador». Para a base da indenização, o parágrafo único manda considerar «o salário e o adicional de periculosidade, quando este for pago habitualmente». A cl. 36, parágrafo único, autoriza «a pré-anotação do intervalo alimentar». No recorte revisado, a CCT não estabelece regra própria de gozo parcial que contrarie `suprimido = devido - batido`. A tolerância da cl. 37, VII, trata de descontos e jornada extraordinária por variação nas marcações. (`CCT_PR000251_2026.pdf:p.15:34–43`, `CCT_PR000251_2026.pdf:p.16:4–7`, `CCT_PR000251_2026.pdf:p.16:27–36`, `CCT_PR000251_2026.pdf:p.17:1–17`.)

**Flag e Domínio.** O motor ignora `intervalo_indenizavel`, e o juiz apenas repassa a flag. A falta de implementação para o intervalo não batido já consta na L-031. O exportador envia as horas de intrajornada indenizada ao Domínio. A aplicação do **+50%** previsto nos avais com referência à CLT art. 71, § 4º, e a base em reais efetivamente usada no Domínio ficam [nao verificado]. (`app/docs/LEIS.md:79`, `app/ponto/motor_calculo_v2.py:925–930`, `app/ponto/juiz_batida.py:405–410`, `app/folha/export.py:462`, `app/folha/export.py:836–843`, `x_aval_2207.txt:1`, `x_aval_2215.txt:1`.)

## 10/12 22:36 · sessao 6084ea7b6ba6 · PAR-PELO-TURNO · construtor · origem=Code

A c32 está na cópia. **O commit ficou pendente** porque os metadados Git dessa worktree ficam na árvore viva, fora das raízes autorizadas. O HEAD segue em `911e45d09`. [r.md](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:6)

- O fechamento conserva uma única pendência `sem dia julgado` quando o par aparece em duas fatias. A pendência chega ao resultado como `AnomaliaDeTurno`, com dia desconhecido. [fechamento.py](/home/ronald/wt-codex-par-pelo-turno-213146/app/ponto/services/fechamento.py:427)
- Motor e calculador devolveram **40 minutos** nos três casos do laudo, inclusive na pausa batida após o corte da HE. O teste sem batida confirmou o desconto com `False` e a indenização do devido com `True`. [test_par_pelo_turno_c32.py](/home/ronald/wt-codex-par-pelo-turno-213146/app/ponto/tests/test_par_pelo_turno_c32.py:126) [nao verificado]
- A tolerância é herdada, com dona TOLERANCIA-SEM-LEITOR. Os quatro `except` vieram do `main`. O censo registra a origem e o dono de cada um. [r.md](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:29)

**Testes locais:** 109 passaram em memória com substitutos de Django/ORM. Os 19 testes vizinhos de C9 reproduziram na c31 e na cópia os mesmos 21 erros de fixture por falta de `pausas_do_dia`. O selo AST confirmou um escritor de `PeriodoCalculo.c9`. Dos oito testes do anexo, sete foram recuperados. O oitavo previa zero para pausa batida curta com flag `False`, contrariando o aval corrigido. [r.md](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:54) [nao verificado]

**Mutantes executados:**

- Omitir a pendência na composição ou omitir do mapa a entrada reconhecida pelo juiz. [test_par_pelo_turno_c32.py](/home/ronald/wt-codex-par-pelo-turno-213146/app/ponto/tests/test_par_pelo_turno_c32.py:29)
- Vetar a batida por qualquer uma das flags, exigir ata para a pausa já julgada, usar o gozo recortado na HE, impor piso de 60 ao cadastro de 30 ou indenizar sem batida com `False`. Também forcei o calculador a presumir veredito pelo vínculo e a consultar o template sem vínculo. [test_par_pelo_turno_c32.py](/home/ronald/wt-codex-par-pelo-turno-213146/app/ponto/tests/test_par_pelo_turno_c32.py:126)
- Repor a data civil na pontualidade, omitir o desconto no período ou nos segmentos, publicar rubrica sem veredito, tolerar atributos ausentes ou retirar o dia entregue ao R3. Nos vizinhos, repus a escrita do dia herdado no mapa do juiz e a sobrescrita da indenização pela releitura. [r.md](/home/ronald/wt-codex-par-pelo-turno-213146/app/r.md:70)

Suíte Django integral, DIFF na sombra, opus final e pagamento efetivo do adicional **[nao verificado]**. [nao verificado]

## 10/12 22:34 · sessao 2a6c359f14c8 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: volta ao chat | onde: CCT_PR000251_2026.pdf:p.11

O aval diz que o SDF «já paga o intervalo no piso». A cláusula 25 fixa o «piso mensal de R$ 1.040,32» e acrescenta «mais R$ 167,19 de remuneração do intervalo intrajornada» na composição da remuneração mensal de R$ 2.561,78. O § 1º exige a discriminação dos títulos e valores pagos. A divergência é que a CCT prevê a intrajornada como parcela adicional ao piso. (x_aval_2215.txt:1; CCT_PR000251_2026.pdf, p. 11, linhas 5–19 do texto extraído.)

_11536 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
