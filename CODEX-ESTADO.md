# CODEX-ESTADO

> Ultima resposta processada: **10/12/2026 19:39** · publicado em **10/12/2026 19:45** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 10/12 19:39 · sessao 27c6b018acec · FERIADO-TESTE-RELOGIO-SOLTO-1012 · leitura · origem=Code

**Os quatro vizinhos são `SEGURO` para essa virada.** A varredura chega a lavrar com o relógio solto, mas só depois de fechar o chamado, sobre uma célula que a fixture já marcou como folga. `app/chamados/tests/test_varredura_feriado_evento.py:50-70`, `app/chamados/tests/_dia_regularizado.py:5-14`, `app/chamados/models.py:1345-1352`, `app/ponto/services/cartorio.py:2239-2262`. Verificação em execução [nao verificado].

- **`app/chamados/tests/test_varredura_feriado_evento.py` — `SEGURO`.** O arquivo está em `app/chamados/tests`. Usa **10/12/2026**, com controle em **11/12**, e **relógio preso: não**. Ao criar o chamado, o signal chega a `julgar_celula` e retorna porque a célula ainda não existe. `app/chamados/tests/test_varredura_feriado_evento.py:25-29,50-65,72-78` → `app/chamados/signals.py:195-201,222-230` → `app/ponto/services/cartorio.py:2239-2243`. **Depois das 17h e a partir de 11/12: lavra sim, asserts iguais.** A fixture primeiro grava `trabalha=False`. O `on_commit` do feriado chama `reavaliar_dias` → `encerrar` → `reconciliar` → `save` do status → signal → `julgar_celula`. A folga já satisfaz a guarda do fechamento e passa pelo teto no próprio dia a qualquer hora. O chamado de 11/12 fica fora do filtro do evento, e o vigia apenas consulta. `app/chamados/tests/test_varredura_feriado_evento.py:56-94`, `app/chamados/tests/_dia_regularizado.py:5-14`, `app/chamados/signals.py:342-353,222-230`, `app/chamados/services/feriado_reavaliar.py:44-61,64-89`, `app/chamados/models.py:669-684,310-313,1345-1352`, `app/ponto/services/cartorio.py:2244-2262`, `app/ponto/management/commands/reavaliar_ausencias_feriado.py:35-46`.

- **`app/ponto/tests/test_furo_feriado_pelo_juiz.py` — `SEGURO`.** Usa **09 e 10/12/2026**. **Relógio global preso: não.** O funil recebe `agora` fixo às **09h** do dia testado. A fixture grava `nunca_bateu` diretamente, e só o carimbo dessa gravação lê a hora real. **Cartório temporal: não.** `CelulaDia.lavrar_veredito` delega à porta da célula, e `_abrir_chamado` retorna nos vetos de feriado, posto ou célula antes de criar um chamado. **Nos dois cortes, nenhuma lavra adicional e nenhum assert muda.** `app/ponto/tests/test_furo_feriado_pelo_juiz.py:35-42,55-86` → `app/escala/models.py:1832-1842` → `app/ponto/portas/celula.py:1280-1288`; `app/ponto/management/commands/detectar_ausencias.py:618-636,696` → `app/ponto/marcos.py:154-163`.

- **`app/ponto/tests/test_precedencia_vinculo_encerrado.py` — `SEGURO`.** Usa **09, 10, 12, 14, 19, 20, 21, 26 e 31/12/2026**, entre dias consultados e limites dos vínculos. **Relógio preso: não. Cartório temporal: não.** Os asserts chamam `fatos_do_dia` ou `fatos_do_periodo`, que leem a vigência, o feriado e `cel.trabalha`. No caso com célula, o feriado é cadastrado antes de ela existir, e a regeneração do cadastro só seleciona células futuras já existentes. **Nos dois cortes, nenhuma lavra e nenhum assert muda.** `app/ponto/tests/test_precedencia_vinculo_encerrado.py:36-53,74-89,93-110,127-145` → `app/ponto/precedencia.py:242-271,333-387`; `app/core/signals.py:28-36` → `app/ponto/services/cadastro_futuro.py:63-85`.

- **`app/ponto/tests/test_a2_precedencia.py` — `SEGURO`.** A base usa **09, 10 e 12/12/2026** e há casos em **11/12**. **Relógio preso: parcialmente.** Os casos do feriado rodam sem freeze. Quando a ausência aciona `julgar_celula`, ainda não há célula para lavrar. A classe que planta batidas congela a gravação em **06/12** e avança para **20/12** nas leituras. O teste que efetivamente lavra em lote roda com `hoje` e `agora` explícitos em **13/12**. **Nos dois cortes, a lavra do lote ocorre por construção e nenhum assert muda com a hora da máquina.** `app/ponto/tests/test_a2_precedencia.py:74-98,136-157,175-182,200-249,267-272,300-336,480-562` → `app/ponto/signals.py:97-105,158-174` → `app/ponto/services/cartorio.py:2239-2252`; lote → `app/ponto/services/cartorio.py:1035-1049,1431-1459`.

**Censo adicional.** Em `app/ponto/tests`, os outros candidatos têm relógio controlado: `test_lastro_parte2_fecho_no_evento.py` e `test_lastro_parte3_fecho_na_pergunta.py` congelam em 15/12, `test_lote7_fato_de_ausencia_acorda_projecao.py` herda o freeze de 05/11, `test_residuo_alem_da_competencia.py` congela em 18/11 e `test_razao_sobra_c15n_sem_banco.py` usa relógio simulado e lavra simulada nesse cenário. `app/ponto/tests/test_lastro_parte2_fecho_no_evento.py:35-48`, `app/ponto/tests/test_lastro_parte3_fecho_na_pergunta.py:38-53`, `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:56-61,326,419-432`, `app/ponto/tests/test_residuo_alem_da_competencia.py:14-20`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:24-25,66-88,343-375`. A busca estática em `app/escala/tests` retornou zero chamadas literais a `date` ou `datetime` com datas de 10 a 19/12/2026. Datas calculadas indiretamente nessa pasta [nao verificado].

**Caso de referência, fora da contagem dos vizinhos.** No snapshot consultado, o freeze das 10h ainda não aparece no teste que espera `resolvido`. A célula `trabalha=True` já existe quando nasce o chamado. No fim do turno ou em dia passado, o `post_save` pode lavrar antes da reavaliação, e uma lâmpada apagada faz a guarda recusar o fechamento. `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:35-42,68-79,94-105` → `app/chamados/signals.py:195-230` → `app/ponto/services/cartorio.py:2239-2262,1431-1459` → `app/chamados/juizes.py:567-575` → `app/chamados/models.py:1366-1373,805-806`.

RESUMO: morde_amanha=0 seguro=4 nao_sei=0

## 10/12 19:31 · sessao c28b42dc5b7d · FERIADO-TESTE-RELOGIO-SOLTO-1012 · construtor · origem=Code

RESUMO: c2 cbb30a9572f3be3f24ed0fc197dd06bd002fe689 | defeito=teste | RED vermelho não | verde não | vizinhos 0/67

Fixei o relógio da classe inteira em **10/12/2026 às 10h de `America/Sao_Paulo`**, a partir de `FERIADO` e antes de `setUpTestData`. Logo após criar o chamado, o teste relê a ata e exige que a chave `lampadas` esteja ausente antes de reavaliar. As quatro asserções originais foram preservadas. [Relógio e fixture](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:27) · [Pré-condição e fechamento](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:103) [nao verificado]

**RED-CERTO em memória.** Com substitutos para relógio, ORM, lavra e resposta do juiz, a sonda reproduziu às **19h** o `'aberto' != 'resolvido'` do teste original, registrado em `x_falha.txt`. Às **10h**, o caso corrigido passou. Trocar apenas `10` por `19` fez a nova asserção falhar pela presença de `lampadas`. O mutante que substitui `fatos_do_dia` por `CelulaDia.trabalha` em `espurios` deixou o chamado `aberto` às 10h e derrubou a asserção original de fechamento. Os resultados de integração e do mutante no Django ficam [nao verificado]. [Teto do cartório](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/ponto/services/cartorio.py:2251) · [Ponto do mutante](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/chamados/services/feriado_reavaliar.py:34) · [Asserções](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:113) [nao verificado]

**Censo de 3 a 17/12/2026.** A leitura do código confirmou `testes_que_mordem=1`. Na mesma classe, os dois casos de troca de escala abrem o chamado sem montar a célula de trabalho, e o chamado de 09/12 fica fora da reavaliação de 10/12. Entre os demais casos com data fixa e relógio solto, `test_varredura_feriado_evento` prepara `trabalha=False` antes do evento, `test_furo_feriado_pelo_juiz` e os vetos de `test_jv1_volta5_posto_do_dia_nos_vetos` passam 09h ao emissor, e `test_precedencia_vinculo_encerrado` consulta o juiz diretamente. [Mesma classe](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:86) · [Evento](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/chamados/tests/test_varredura_feriado_evento.py:56) · [Emissor](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/ponto/tests/test_furo_feriado_pelo_juiz.py:55) · [Vetos](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/chamados/tests/test_jv1_volta5_posto_do_dia_nos_vetos.py:49) · [Juiz do dia](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/ponto/tests/test_precedencia_vinculo_encerrado.py:51) [nao verificado]

**Execução Django.** Os dois comandos abaixo saíram com código 1 antes da descoberta dos testes. A contagem estática dos módulos é 4 + 60 + 3. A tentativa adicional com `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest ponto.tests.test_feriado_um_juiz` reportou `Ran 60 tests` e `FAILED (errors=61)`. [Import do runner](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/manage.py:11) · [Primeiro caso sem banco](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/ponto/tests/test_feriado_um_juiz.py:14) · [Guarda C11n](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/ponto/tests/test_feriado_guarda_c11n.py:84) [nao verificado]

```sh
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test ponto.tests.test_reavaliar_feriado_pelo_juiz.ReavaliarFeriadoPerguntaAoJuizTest.test_MORDE_celula_que_nao_leu_o_feriado_nao_decide
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test ponto.tests.test_reavaliar_feriado_pelo_juiz ponto.tests.test_feriado_um_juiz ponto.tests.test_feriado_guarda_c11n
```

```text
ModuleNotFoundError: No module named 'django.core'
ImportError: Couldn't import Django. Are you sure it's installed and available on your PYTHONPATH environment variable? Did you forget to activate a virtual environment?
```

O diff ficou em um único arquivo e passou em `git diff --check`. O commit ficou pendente pela proibição expressa no brief e pela permissão de somente leitura em `.git`. O SHA do resumo é o HEAD da base. [Arquivo alterado](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:24) · [Regra do campo `padrao`](/home/ronald/wt-codex-feriado-teste-relogio-solto-1012-192021/app/docs/LEIS.md:144) [nao verificado]

```text
LEI-AKITA 6 | padrao=n/a (instrumento)
OBRA: FERIADO-TESTE-RELOGIO-SOLTO-1012 [nao verificado]
```

## 10/12 19:26 · sessao 20fda8b7e110 · FERIADO-TESTE-RELOGIO-SOLTO-1012 · leitura · origem=Code

RESUMO: defeito=teste origem=app/ponto/services/cartorio.py:2251 testes_que_mordem=1 [nao verificado]

## Origem e regra

O relógio muda **a ata que o fechamento encontra**. Ao criar o chamado, o `post_save` tira o dia do `contexto_json` e chama `julgar_celula`. O cartório lê `_tz.localdate()` na linha 2230. Quando `data == hoje` e a célula indica trabalho, compara `_tz.now()` com o fim do turno na linha 2251. A fixture tem jornada 08h–17h. Às 15h, o cartório retorna antes da lavra. Às 19h, entra na lavra, que grava lâmpadas apagadas para a célula de trabalho sem batidas. `app/chamados/signals.py:195` · `app/chamados/signals.py:227` · `app/chamados/juizes.py:118` · `app/ponto/services/cartorio.py:2230` · `app/ponto/services/cartorio.py:2247` · `app/ponto/services/cartorio.py:1431` · `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:35`

`reavaliar_dias` seleciona o chamado nos dois horários. `fatos_do_dia` usa a data do fato, o feriado e o vínculo que cobria o dia. O que muda é `reconciliar()`: sem `lampadas` na ata, `_celula_furada` devolve `None` e `premissa_regularizada` consulta `espurios`. Com uma lâmpada `acesa is False`, `_celula_furada` devolve `True` e a guarda recusa o fechamento antes dessa consulta. Os anexos mostram o efeito na linha 105: `resolvido` às 15h na sonda e `aberto` às 19h. `app/chamados/services/feriado_reavaliar.py:31` · `app/ponto/precedencia.py:341` · `app/ponto/precedencia.py:376` · `app/chamados/juizes.py:571` · `app/chamados/models.py:1366` · `app/chamados/models.py:805` · `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:105`

**O defeito é do teste.** O teto temporal permite lavrar no próprio dia após o fim do turno. Para uma data passada, a guarda de entrada exclusiva de `data == hoje` fica fora do caminho. O cartório ainda trata o turno da véspera que continua em curso. A guarda de fechamento dá precedência à ata conclusiva, conforme a regra da célula soberana. O teste cria uma célula sem ata e deixa a hora real decidir se ela chega lavrada à reavaliação. Fixar o relógio no dia seguinte, por si só, também permite a lavra. Os campos `auto_now` e `auto_now_add` são carimbos neste caso. O ramo que muda a partida é o de `localdate()` e `now()`. `app/docs/LEIS.md:71` · `app/docs/LEIS.md:100` · `app/ponto/services/cartorio.py:1542` · `app/ponto/services/cartorio.py:2230` · `app/ponto/services/cartorio.py:2247` · `app/chamados/models.py:80` · `app/escala/models.py:1713`

## Outros testes [nao verificado]

No recorte de **3 a 17/12/2026**, o único teste identificado com a mesma combinação de data fixa, célula de trabalho antes do `post_save` e expectativa de fechamento pela reavaliação é o da linha 94. A falha executada consta do anexo na linha 105. O alcance fora desse recorte e o resultado de uma nova suíte ficam [nao verificado]. `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:42` · `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:94` · `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:105`

- **Mesma classe.** Os dois testes de troca de escala criam o chamado sem montar a célula de trabalho da linha 99. O teste do dia comum grava 09/12, mas `_reavaliar()` envia só 10/12. Esse `aberto` cobre o recorte por data. `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:59` · `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:75` · `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:81` · `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:87` · `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:107` · `app/chamados/services/feriado_reavaliar.py:81`
- **Mesmo feriado, outras fixtures.** `test_varredura_feriado_evento` usa 10/12 com relógio solto, mas prepara `trabalha=False` antes do evento. `test_furo_feriado_pelo_juiz` passa 09h explicitamente ao emissor e verifica vetos antes da criação do chamado. `test_precedencia_vinculo_encerrado` verifica o veredito do dia diretamente. `app/chamados/tests/test_varredura_feriado_evento.py:26` · `app/chamados/tests/test_varredura_feriado_evento.py:50` · `app/chamados/tests/test_varredura_feriado_evento.py:56` · `app/ponto/tests/test_furo_feriado_pelo_juiz.py:55` · `app/ponto/management/commands/detectar_ausencias.py:618` · `app/ponto/tests/test_precedencia_vinculo_encerrado.py:57`
- **Mesmo serviço, relógios diferentes.** E2 e JV1 já congelam o relógio. `test_paridade_dia_nao_trabalho_fecha` usa `localdate()` em chamadas separadas para criar, regularizar e reavaliar. A virada de meia-noite pode trocar o dia entre essas etapas, uma exposição distinta do caso das 19h. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:39` · `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:196` · `app/chamados/tests/test_jv1_feriado_vira_vigia.py:38` · `app/ponto/tests/test_reavaliar_catalogo_premissa.py:40` · `app/ponto/tests/test_reavaliar_catalogo_premissa.py:77`

## Cura proposta e RED-CERTO

Congelar `ReavaliarFeriadoPerguntaAoJuizTest` com `freezegun` em **10/12/2026 às 15h de `America/Sao_Paulo`**, desde a preparação até a leitura final. No caso da célula de trabalho, conferir logo após criar o chamado que a ata ainda está sem `lampadas`, depois exigir `resolvido`. Isso fixa a pré-condição que faz o selo consultar o juiz do feriado. O `agora=` de `julgar_celula` só chega ao corpo depois das leituras do teto. `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:22` · `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:94` · `app/requirements.txt:43` · `app/config/settings/base.py:94` · `app/ponto/services/cartorio.py:2230` · `app/ponto/services/cartorio.py:2260`

O **RED do incidente** é a mesma fixture às 19h, com a asserção original falhando em `aberto != resolvido`. O **RED do selo corrigido** é rodar às 15h com o mutante que troca a consulta a `fatos_do_dia` por `CelulaDia.trabalha`. A célula diz trabalho, o chamado fica aberto e a asserção precisa falhar. O verde com o congelamento e a execução do mutante ficam [nao verificado]. O hash da cópia também fica [nao verificado], pois ela veio sem metadados Git. `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:99` · `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:105` · `app/chamados/services/feriado_reavaliar.py:34`

## CENSO

escritores:

- `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:42` -- fixa o feriado da fixture, cria a célula de trabalho na linha 99 e abre o chamado com a data do fato na linha 70.
- `app/ponto/portas/celula.py:1280` -- grava a ata com as lâmpadas e o veredito. `app/ponto/portas/celula.py:1373` persiste a lavra e `app/ponto/portas/celula.py:1397` carimba a chave `ata.precedencia`.
- `app/chamados/models.py:242` -- grava `status_local` pela porta de estado. `app/chamados/services/feriado_reavaliar.py:54` aciona a nota e a trilha após o fechamento.

leitores:

- `app/chamados/signals.py:230` -- chama o cartório na criação e na mudança de estado do chamado. Batida e ausência chegam ao mesmo cartório por `app/ponto/signals.py:105`, e o vigia de hora por `app/ponto/services/vigia_de_hora.py:183`.
- `app/chamados/signals.py:352` -- reavalia o dia do feriado após o commit. `app/ponto/portas/celula.py:606` reavalia os dias tocados da célula, inclusive pelas portas de mudança da regra do vínculo e do município do posto em `app/colaboradores/services/vinculo.py:913` e `app/colaboradores/services/vinculo.py:962`.
- `app/ponto/management/commands/reavaliar_ausencias_feriado.py:38` -- o vigia lê `universo` e `espurios`. O emissor lê `fatos_do_dia` em `app/ponto/management/commands/detectar_ausencias.py:619` e o cartório lê o mesmo veredito para carimbar a precedência em `app/ponto/services/cartorio.py:2213`.
- `app/chamados/models.py:1366` -- lê a ata e consulta `espurios` quando a célula fica sem resposta. O coletor é lido pelo fecho humano em `app/chamados/models.py:196`, pelo fecho automático em `app/chamados/models.py:805` e pela guarda de reabertura em `app/chamados/models.py:1416`.

DECISOES:

- Prender o relógio na classe de teste, antes da criação do chamado, e conferir que a célula chega sem lâmpadas à reavaliação. A regra temporal e a autoridade da ata sustentam esse recorte. `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:22` · `app/ponto/services/cartorio.py:2247` · `app/chamados/juizes.py:571`

perguntas de lei: 0

## 10/12 19:26 · sessao b178e20b461f · TOLERANCIA-SEM-LEITOR · leitura · origem=Code

RESUMO: DIVERGE itens_divergentes=1

| item | vivo (arquivo:linha) | confere? |
|---|---|---|
| (a) Quatro linhas do motor | **`:2255`** registra `delta_entrada_min` no diagnóstico de cadastro. A assinatura de `_julgar_pontualidade` está em **`:2265`**. `app/ponto/motor_calculo_v2.py:2255`, `app/ponto/motor_calculo_v2.py:2265`<br>**`:2296`** devolve `periodo` quando não há escala. A leitura dos marcos com `_md(e.date())` está em **`:2306`**. `app/ponto/motor_calculo_v2.py:2295`, `app/ponto/motor_calculo_v2.py:2306`<br>**`:3601`** está em branco. A chamada do Comercial a `_julgar_pontualidade` está em **`:3600`**. `app/ponto/motor_calculo_v2.py:3600`, `app/ponto/motor_calculo_v2.py:3601`<br>**`:3859`** declara `MotorTurnoPartidoNoturno`. A chamada do 12x36 com escala está em **`:3856`**. `app/ponto/motor_calculo_v2.py:3856`, `app/ponto/motor_calculo_v2.py:3859` | **DIVERGE.** Os quatro endereços do aval apontam para outros trechos na cópia. `x_aval.txt:1`, `x_c3.md:3`, `x_c3.md:5` |
| (b) Juiz e assinatura | O motor consulta `turnos_de_batidas` por `_turnos_do_juiz` e mapeia as entradas para `data_turno` em `_dia_do_turno`. O cálculo mensal já passa `dia_jornada=data_jornada`. Comercial e 12x36 com escala já recebem `*, dia_jornada=None`. Nas chamadas reais, `:3600` e `:3856`, o repasse seria `dia_jornada=dia_jornada`, com a assinatura `_julgar_pontualidade(self, periodo, entrada, saida, e, *, dia_jornada=None)`. Para cálculo avulso, o leitor existente é `_dia_do_turno_do_par(entrada)`. `app/ponto/turnos.py:1526`, `app/ponto/motor_calculo_v2.py:970`, `app/ponto/motor_calculo_v2.py:987`, `app/ponto/motor_calculo_v2.py:1039`, `app/ponto/motor_calculo_v2.py:2743`, `app/ponto/motor_calculo_v2.py:3500`, `app/ponto/motor_calculo_v2.py:3600`, `app/ponto/motor_calculo_v2.py:3845`, `app/ponto/motor_calculo_v2.py:3856` | **Confere.** |
| (c) Escopo literal do `!` | O aval repete exatamente os quatro números pedidos pelo c3, `:2255 :2296 :3601 :3859`. A divergência desses números com o código está em (a). `x_aval.txt:1`, `x_c3.md:3`, `x_c3.md:5`, `x_parei.txt:3` | **Confere no texto.** |
| (d) Seis comportamentos do núcleo | 1. Marco anterior ao pouso do núcleo.<br>2. Negativa sem aval vinculado à obra.<br>3. Cabeçalho citado vira aval exigível.<br>4. Exigência além do aval mais recente.<br>5. Restrição de posição da dispensa.<br>6. Citação do rito vira veredicto vermelho.<br>Os seis estão nomeados no laudo, e o aval manda congelar o núcleo até depois da homologação da comp 11. `x_nucleo.md:43–48`, `x_aval.txt:1` | **Confere.** | [nao verificado]
| (e) PAR e INTERVALO | `PAR-PELO-TURNO` e `INTERVALO-PRE-ASSINALADO-CONTRATO` constam como obras vivas no recorte. O aval das 17:45 põe o pouso da tolerância depois do comboio PAR+INTERVALO. `x_vivo.txt` (`PROMPTS.md:3677`, `PROMPTS.md:3651`, `BACKLOG.md:2867`, `PROMPTS.md:3676`) | **Confere.** | [nao verificado]

A conferência usou a cópia fornecida. A identidade do objeto Git do `HEAD` é [nao verificado].

## 10/12 19:23 · sessao 46965ed70e88 · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: CONFERE bug=1 cadastro=0 dp=0 unidade=0 igual=0 nao_sei=9

O aval V2 corresponde ao registro de 19:05 no PROMPTS vivo, e o BACKLOG vivo registra a rodada V2 às 19:06. O V2 substitui o aval de 18:45. A classificação conta um caso por ID. O único `bug` confirmado neste recorte é a perda da pausa de 16/11 no ID 868. `x_aval.txt:1`, `x_vivo.txt:3686`, `x_vivo.txt:2860`, `x_saida_sonda.jsonl:29`, `x_contraprova_independente.md:35`, `app/docs/BACKLOG.md:2510`

Usei em J o `fechamento_em_memoria_h` da linha `tipo=total`. Os dez totais coincidem com `hasner_aberto_h` e têm status `aberto`. A versão definitiva da folha, a janela efetiva do Domínio e a unidade dos valores da rubrica 243 no Domínio estão [nao verificado]. O hash Git da cópia está [nao verificado]. Os deltas abaixo são Hasner menos a referência indicada, com a duração arredondada ao minuto. Para a rubrica 243, o delta contra F é aritmético e a duração indicada só se aplica se F estiver em horas. Onde a contraprova mostra `—` no Domínio, o zero de F é apenas o valor histórico exibido na planilha. `x_saida_sonda.jsonl:34,66,98,130,162,194,226,258,290,322`, `x_planilha.txt:3-12,41-43,47`, `x_contraprova_independente.md:15-16,22-30,40-50`

### Confronto dos dez casos

| Caso / ID / rubrica | Hasner pós-pouso | Domínio F e delta | Contraprova independente e classe | [nao verificado]
|---|---:|---|---|
| **1 / 868 / 25** | **112,29 h** | 109,76 h. **+2h32 (+2,53 h)**. | **`bug` — `MOTOR-LE-O-TURNO`** pela pausa perdida em 16/11. Contra o cenário de 103,2089 h, ainda sem 14/11, **+9h05 (+9,0811 h)**. Contra 102,0661 h, com mais 60 min de pausa em 18/11, **+10h13 (+10,2239 h)**. O total independente definitivo está [nao verificado]. `x_planilha.txt:3`, `x_saida_sonda.jsonl:27-34`, `x_contraprova_independente.md:26,34-38`, `app/docs/BACKLOG.md:2510` |
| **6 / 252 / 243** | **8,32 h** | 64,00. **−55,68** (−55h41 se F estiver em horas). | **`nao_sei`**. Contra a supressão aritmética de 6,6983 h com mínimo de 60 min, **+1h37 (+1,6217 h)**. Contra 2,1983 h com 30 min, **+6h07 (+6,1217 h)**. O corte de 15 min explica a diferença no cálculo. Faltam a regra aplicável às pausas curtas e a composição e unidade dos 64 do DP [nao verificado]. Obra da rubrica `INTERVALO-PRE-ASSINALADO-CONTRATO`. `x_planilha.txt:8,42`, `x_saida_sonda.jsonl:182-194`, `x_contraprova_independente.md:46,56-67`, `app/ponto/turnos.py:478-482,525-529`, `app/docs/BACKLOG.md:2863` |
| **10 / 263 / 243** | **8,00 h** | 0,00. **+8,00** (+8h00 se F estiver em horas). | **`nao_sei`**. Nos 15 dias com quatro marcas alternadas, o motor dá 0 h. Contra os 7,4697 min brutos do cenário de 60 min, **−0h07 (−0,1245 h)** no mesmo subconjunto. No cenário de 30 min, **0h00 (0,00 h)** nesse subconjunto. Falta resolver as marcas irregulares e confirmar o intervalo dos oito dias que geraram a rubrica [nao verificado]. Obra da rubrica `INTERVALO-PRE-ASSINALADO-CONTRATO`. `x_planilha.txt:12,42`, `x_saida_sonda.jsonl:291-322`, `x_contraprova_independente.md:50,74`, `app/docs/BACKLOG.md:2863` |
| **8 / 835 / 243** | **15,00 h** | 0,00. **+15,00** (+15h00 se F estiver em horas). | **`nao_sei`**. Contra supressão integral nos 15 plantões previstos, **0h00 (0,00 h)**. Incluindo também 15/11, se comprovados trabalho e supressão, **−1h00 (−1,00 h)**. Faltam o gozo efetivo dos intervalos e a confirmação do plantão em folga [nao verificado]. Obra da rubrica `INTERVALO-PRE-ASSINALADO-CONTRATO`. `x_planilha.txt:10,42`, `x_saida_sonda.jsonl:227-258`, `x_contraprova_independente.md:48,73`, `app/docs/BACKLOG.md:2863` |
| **9 / 190 / 243** | **14,00 h** | 0,00. **+14,00** (+14h00 se F estiver em horas). | **`nao_sei`**. Contra o cenário de 14 pausas integralmente suprimidas e indenizáveis, **0h00 (0,00 h)**. Em 05/11 a sonda mostra ausência, sem batidas e com 0 h. Faltam os espelhos ou outra evidência do gozo e da condição de indenização nos 14 plantões [nao verificado]. Obra da rubrica `INTERVALO-PRE-ASSINALADO-CONTRATO`. `x_planilha.txt:11,42`, `x_saida_sonda.jsonl:259-290`, `x_contraprova_independente.md:49,73`, `app/docs/BACKLOG.md:2863` |
| **2 / 982 / 25** | **105,00 h** | 0,00 h. **+105h00 (+105,00 h)**. | **`nao_sei`**. Contra 15 × 7 h em hora cheia, **0h00 (0,00 h)**, condicionado à aplicação da CCT e à ausência de pausa noturna usufruída. Faltam o gozo da pausa, a confirmação do vínculo e a origem do zero no Domínio [nao verificado]. `x_planilha.txt:4`, `x_saida_sonda.jsonl:35-66`, `x_contraprova_independente.md:18,27,71`, `x_classe_c1.md:6` |
| **3 / 980 / 25** | **0,00 h** | 102,90 h. **−102h54 (−102,90 h)**. | **`nao_sei`**. A V2 entrega o total do ID 980 e 31 dias sem marcas na base consultada. A contraprova também encontrou zero marcas e 16 dias previstos. O total independente de trabalho e a origem dos 102,90 h estão [nao verificado]. `x_planilha.txt:5`, `x_saida_sonda.jsonl:67-98`, `x_contraprova_independente.md:28,75`, `x_classe_c1.md:7` |
| **4 / 499 / 25** | **0,00 h** | 96,00 h. **−96h00 (−96,00 h)**. | **`nao_sei`**. As duas fontes mostram 16 dias previstos e nenhuma marca. As 96 h equivalem aritmeticamente a 16 plantões de 6 h noturnas de relógio com pausa de 1 h. O trabalho nesses plantões e a origem do lançamento estão [nao verificado]. `x_planilha.txt:6`, `x_saida_sonda.jsonl:99-130`, `x_contraprova_independente.md:18,29,75`, `x_classe_c1.md:16` |
| **5 / 85 / 25** | **81,44 h** | 0,00 h. **+81h26 (+81,44 h)**. | **`nao_sei`**. Contra 81,79 h com extensão integral e sem pausa noturna, **−0h21 (−0,35 h)**. Contra 64,00 h reduzidas sem extensão e sem pausa, **+17h26 (+17,44 h)**. A diferença de cerca de 21 min no primeiro cenário coincide com o recorte das saídas efetivas para 07:00 em 21/10 e 06/11, aplicado o fator 8/7. Faltam a regra aplicável ao vínculo intermitente, as pausas e a origem do zero no Domínio [nao verificado]. `x_planilha.txt:7`, `x_saida_sonda.jsonl:131,147,161-162`, `x_contraprova_independente.md:30,76` | [nao verificado]
| **7 / 186 / 243** | **0,00 h** | 18,00. **−18,00** (−18h00 se F estiver em horas). | **`nao_sei`**. As duas fontes mostram 18 dias previstos e nenhuma marca na base. Faltam o espelho ou documento de indenização e a natureza e unidade das 18 referências [nao verificado]. `x_planilha.txt:9,42`, `x_saida_sonda.jsonl:195-226`, `x_contraprova_independente.md:47,75` |

### Evidência dos quatro sinais de excesso

- **868, noturno.** Nos nove `E/E/E/S`, o motor aceitou a janela entre as duas marcas internas e somou **60,9470 h**, o mesmo subtotal do cenário condicional independente. Em **14/11**, `E/S/S`, o motor tomou as pontas externas, registrou 420 min e pagou **8,0000 h**. O papel da saída à 01:00 e o retorno estão [nao verificado]. Em **16/11**, `E/S/E/S`, a pausa de **56min36s** ficou fora de `pausas_aceitas`. O motor apurou **8,0000 h**, contra **6,9219 h** com o desconto, excesso localizado de **+1h05 (+1,0781 h)**. O desvio mensal de cerca de 9 h combina as **8 h sem contraprova conclusiva de 14/11** e a **pausa perdida em 16/11**. O ponto exato do pareamento em que a pausa se perdeu está [nao verificado]. `x_saida_sonda.jsonl:3-19,27-34`, `x_contraprova_independente.md:34-38`, `app/ponto/motor_calculo_v2.py:2167-2181`, `app/docs/BACKLOG.md:2510`
- **252, intrajornada.** O motor aceitou **22,7625 min em 12/11** e **18,3186 min em 16/11**. Nos outros sete dias, as pausas entre **12,8141 e 14,6437 min** somaram **97,0202 min** e entraram como zero gozado. Essa soma explica integralmente o desvio entre **8,315315 h** do motor antes do arredondamento e **6,698312 h** do cenário independente de 60 min. O código aplica piso de 15 min ao reconhecimento da pausa. O BACKLOG da obra registra o tratamento do intervalo pré-assinalado sem batida e preserva o tratamento atual da batida curta. `x_saida_sonda.jsonl:182-194`, `x_contraprova_independente.md:56-67`, `app/ponto/turnos.py:478-482,525-529`, `app/docs/BACKLOG.md:2863`
- **263, intrajornada.** As **8 h** vieram de **21–23 e 26–29/10 e 03/11**, 1 h por dia com zero gozado na conta. Em **30 e 31/10**, também houve marca extra, mas o motor reconheceu pausas de **63,0021** e **78,9561 min**, com rubrica zero. Os **7,4697 min** da contraprova pertencem ao grupo com quatro marcas alternadas. Nesse grupo, o código zera a supressão diária de até 10 min e a sonda registra zero. A aplicação correta da tolerância ao caso permanece [nao verificado]. `x_saida_sonda.jsonl:291-322`, `x_contraprova_independente.md:50`, `app/ponto/motor_calculo_v2.py:66-69,3080-3086,3538-3543`
- **835 e 190, intrajornada.** Nos dias que somaram a rubrica, a sonda mostra só as batidas externas e **60 min devidos, 0 min gozados na conta e 60 min indenizados** por dia. No 835, o template atual aponta intervalo indenizável. Em **15/11**, a sonda marcou folga trabalhada e usou a entrada como ambas as pontas do período efetivo, com rubrica zero. No 190, **05/11** aparece como ausência e a contraprova registra atestado aprovado. O código da cópia não consulta `intervalo_indenizavel` nessa decisão. O gozo histórico e os requisitos para enquadrar esses dias no contrato da obra estão [nao verificado]. `x_saida_sonda.jsonl:227-290`, `x_contraprova_independente.md:48-49`, `app/ponto/motor_calculo_v2.py:925-935,3064-3092`, `app/docs/BACKLOG.md:2863`

### Memória diária e células para gravação

O CSV usa vírgula decimal. Na aba `Memoria`, cada célula de caso traz `batidas locais | célula de escala | motor_h`. O sinal `+` marca batida no dia seguinte e `∅` indica lista de batidas vazia na sonda. As horas diárias aparecem com até seis casas decimais. Para rastrear cada célula diária, a linha do anexo é **linha da aba + 1 + 32 × (caso − 1)**. A legenda usa `tipo_ata/tipo` e os horários dos marcos em ordem. `x_saida_sonda.jsonl:3-322`, `x_planilha.txt:2,43-44`

```csv
aba;celula;valor
Amostra 10 casos;J2;112,29
Amostra 10 casos;M2;bug | MOTOR-LE-O-TURNO | 16/11 pausa de 56min36s sem desconto (+1,0781 h). Papel das marcas de 14/11 [nao verificado]. x_saida_sonda.jsonl:27-34
Amostra 10 casos;J3;105,00
Amostra 10 casos;M3;nao_sei | 105 h no cenário de hora cheia e sem pausa noturna. Pausas, vínculo e origem do zero no DP [nao verificado]. x_contraprova_independente.md:27
Amostra 10 casos;J4;0,00
Amostra 10 casos;M4;nao_sei | ID apurado na V2, sem marcas na base. Espelho alternativo e origem das 102,90 h [nao verificado]. x_saida_sonda.jsonl:67-98 x_contraprova_independente.md:28
Amostra 10 casos;J5;0,00
Amostra 10 casos;M5;nao_sei | 16 previstos sem marcas na base. Espelho e origem das 96 h [nao verificado]. x_contraprova_independente.md:29
Amostra 10 casos;J6;81,44
Amostra 10 casos;M6;nao_sei | Diferença de −0,35 h frente à extensão bruta. Regra do vínculo, pausas e origem do zero no DP [nao verificado]. x_saida_sonda.jsonl:131-162 x_contraprova_independente.md:30
Amostra 10 casos;J7;8,32
Amostra 10 casos;M7;nao_sei | INTERVALO-PRE-ASSINALADO-CONTRATO | Corte de 15 min excluiu sete pausas (97,0202 min). Regra aplicável e composição e unidade dos 64 do DP [nao verificado]. x_saida_sonda.jsonl:182-194 app/ponto/turnos.py:478-482,525-529
Amostra 10 casos;J8;0,00
Amostra 10 casos;M8;nao_sei | 18 previstos sem marcas na base. Espelho, fundamento e unidade das 18 referências [nao verificado]. x_contraprova_independente.md:47
Amostra 10 casos;J9;15,00
Amostra 10 casos;M9;nao_sei | INTERVALO-PRE-ASSINALADO-CONTRATO | 15 × 1 h em dias previstos. Gozo e plantão de 15/11 [nao verificado]. x_saida_sonda.jsonl:227-258 x_contraprova_independente.md:48
Amostra 10 casos;J10;14,00
Amostra 10 casos;M10;nao_sei | INTERVALO-PRE-ASSINALADO-CONTRATO | 14 × 1 h com pares externos. Gozo e condição de indenização [nao verificado]. x_saida_sonda.jsonl:259-290 x_contraprova_independente.md:49
Amostra 10 casos;J11;8,00
Amostra 10 casos;M11;nao_sei | INTERVALO-PRE-ASSINALADO-CONTRATO | 8 × 1 h em dias de sequência irregular. Papéis das marcas e gozo [nao verificado]. x_saida_sonda.jsonl:291-322
Memoria;A1;Dia da jornada
Memoria;B1;Caso 1 | ID 868 | rubrica 25
Memoria;C1;Caso 2 | ID 982 | rubrica 25
Memoria;D1;Caso 3 | ID 980 | rubrica 25
Memoria;E1;Caso 4 | ID 499 | rubrica 25
Memoria;F1;Caso 5 | ID 85 | rubrica 25
Memoria;G1;Caso 6 | ID 252 | rubrica 243
Memoria;H1;Caso 7 | ID 186 | rubrica 243
Memoria;J1;Caso 8 | ID 835 | rubrica 243
Memoria;K1;Caso 9 | ID 190 | rubrica 243
Memoria;L1;Caso 10 | ID 263 | rubrica 243
Memoria;A2;2026-10-21
Memoria;A3;2026-10-22
Memoria;A4;2026-10-23
Memoria;A5;2026-10-24
Memoria;A6;2026-10-25
Memoria;A7;2026-10-26
Memoria;A8;2026-10-27
Memoria;A9;2026-10-28
Memoria;A10;2026-10-29
Memoria;A11;2026-10-30
Memoria;A12;2026-10-31
Memoria;A13;2026-11-01
Memoria;A14;2026-11-02
Memoria;A15;2026-11-03
Memoria;A16;2026-11-04
Memoria;A17;2026-11-05
Memoria;A18;2026-11-06
Memoria;A19;2026-11-07
Memoria;A20;2026-11-08
Memoria;A21;2026-11-09
Memoria;A22;2026-11-10
Memoria;A23;2026-11-11
Memoria;A24;2026-11-12
Memoria;A25;2026-11-13
Memoria;A26;2026-11-14
Memoria;A27;2026-11-15
Memoria;A28;2026-11-16
Memoria;A29;2026-11-17
Memoria;A30;2026-11-18
Memoria;A31;2026-11-19
Memoria;A32;2026-11-20
Memoria;B2;E18:57:46.584 E+02:03:03.137 E+02:56:06.433 S+06:56:30.828 | T1 | 6,989430
Memoria;B3;∅ | F | 0
Memoria;B4;E18:58:57.480 E+01:46:43.224 E+02:45:19.024 S+06:53:46.993 | T1 | 6,883873
Memoria;B5;∅ | F | 0
Memoria;B6;E18:58:20.600 E+01:45:07.829 E+02:37:24.070 S+06:53:11.062 | T1 | 7,004368
Memoria;B7;∅ | F | 0
Memoria;B8;E18:59:46.223 E+01:47:22.944 E+02:49:33.190 S+06:51:44.696 | T1 | 6,815795
Memoria;B9;∅ | F | 0
Memoria;B10;E18:45:42.547 E+01:50:53.666 E+03:25:19.651 S+07:00:28.996 | T1 | 6,201275
Memoria;B11;∅ | F | 0
Memoria;B12;E18:54:38.662 E+02:11:53.919 E+03:25:56.003 S+06:55:21.024 | T1 | 6,589815
Memoria;B13;∅ | F | 0
Memoria;B14;E18:58:59.062 E+01:46:38.814 E+02:49:08.215 S+06:51:11.910 | T1 | 6,809714
Memoria;B15;∅ | F | 0
Memoria;B16;E19:14:45.947 E+01:55:06.241 E+02:53:15.611 S+06:59:02.386 | T1 | 6,892263
Memoria;B17;∅ | F | 0
Memoria;B18;E18:45:32.283 E+02:00:05.923 E+03:05:10.416 S+06:53:05.567 | T1 | 6,760478
Memoria;B19;∅ | F | 0
Memoria;B20;E18:57:56.596122 S+03:00:00 E+04:00:00 S+07:00:00 | T2 | 6,857143
Memoria;B21;∅ | F | 0
Memoria;B22;E19:02:41.698 S+01:45:55.764 E+02:40:57.033 S+06:51:36.943 | T2 | 6,951978
Memoria;B23;∅ | F | 0
Memoria;B24;E18:57:15.612976 S+02:43:07.753764 E+03:52:45.460641 S+06:45:07.125765 | T2 | 6,673744
Memoria;B25;∅ | F | 0
Memoria;B26;E18:42:28.063 S+01:00:00 S+07:03:40.659 | T2 | 8
Memoria;B27;∅ | F | 0
Memoria;B28;E19:16:15.037 S+03:39:16.930367 E+04:35:52.976216 S+06:49:36.116763 | T2 | 8
Memoria;B29;∅ | F | 0
Memoria;B30;E19:03:41.300 S+06:46:55.948 | T2 | 8
Memoria;B31;∅ | F | 0
Memoria;B32;E19:00:00 S+01:00:00 E+02:00:00 S+07:00:00 | T2 | 6,857143
Memoria;C2;∅ | F | 0
Memoria;C3;E18:01:18.975 S+06:00:49.736 | T3 | 7
Memoria;C4;∅ | F | 0
Memoria;C5;E18:14:46.695778 S+06:03:21.366340 | T3 | 7
Memoria;C6;∅ | F | 0
Memoria;C7;E18:02:47.694 S+06:00:17.269 | T3 | 7
Memoria;C8;∅ | F | 0
Memoria;C9;E17:10:02.955 S+06:00:33.384 | T3 | 7
Memoria;C10;∅ | F | 0
Memoria;C11;E17:57:56.166 S+06:00:05 | T3 | 7
Memoria;C12;∅ | F | 0
Memoria;C13;E17:52:42.013 S+06:01:06.898 | T3 | 7
Memoria;C14;∅ | F | 0
Memoria;C15;E17:56:25.644 S+06:00:24.514 | T3 | 7
Memoria;C16;∅ | F | 0
Memoria;C17;E17:45:32.613 S+05:56:23.321 | T3 | 7
Memoria;C18;∅ | F | 0
Memoria;C19;E17:55:24.432 S+06:00:30.279 | T3 | 7
Memoria;C20;∅ | F | 0
Memoria;C21;E17:55:50.280 S+06:00:27.423 | T3 | 7
Memoria;C22;∅ | F | 0
Memoria;C23;E17:55:08.605 S+06:03:31.477 | T3 | 7
Memoria;C24;∅ | F | 0
Memoria;C25;E17:54:04.611 S+06:00:16.714 | T3 | 7
Memoria;C26;∅ | F | 0
Memoria;C27;E17:51:48.139 S+06:00:44.836 | T3 | 7
Memoria;C28;∅ | F | 0
Memoria;C29;E17:55:51.074 S+06:00:37.819 | T3 | 7
Memoria;C30;∅ | F | 0
Memoria;C31;E17:49:04.929 S+06:00:10.764 | T3 | 7
Memoria;C32;∅ | F | 0
Memoria;D2;∅ | T4 | 0
Memoria;D3;∅ | T2 | 0
Memoria;D4;∅ | F | 0
Memoria;D5;∅ | T2 | 0
Memoria;D6;∅ | F | 0
Memoria;D7;∅ | T2 | 0
Memoria;D8;∅ | F | 0
Memoria;D9;∅ | T2 | 0
Memoria;D10;∅ | F | 0
Memoria;D11;∅ | T2 | 0
Memoria;D12;∅ | F | 0
Memoria;D13;∅ | T2 | 0
Memoria;D14;∅ | F | 0
Memoria;D15;∅ | T2 | 0
Memoria;D16;∅ | F | 0
Memoria;D17;∅ | T2 | 0
Memoria;D18;∅ | F | 0
Memoria;D19;∅ | T2 | 0
Memoria;D20;∅ | F | 0
Memoria;D21;∅ | T2 | 0
Memoria;D22;∅ | F | 0
Memoria;D23;∅ | T2 | 0
Memoria;D24;∅ | F | 0
Memoria;D25;∅ | T2 | 0
Memoria;D26;∅ | F | 0
Memoria;D27;∅ | T2 | 0
Memoria;D28;∅ | F | 0
Memoria;D29;∅ | T2 | 0
Memoria;D30;∅ | F | 0
Memoria;D31;∅ | T2 | 0
Memoria;D32;∅ | F | 0
Memoria;E2;∅ | T5 | 0
Memoria;E3;∅ | F | 0
Memoria;E4;∅ | T5 | 0
Memoria;E5;∅ | F | 0
Memoria;E6;∅ | T5 | 0
Memoria;E7;∅ | F | 0
Memoria;E8;∅ | T5 | 0
Memoria;E9;∅ | F | 0
Memoria;E10;∅ | T5 | 0
Memoria;E11;∅ | F | 0
Memoria;E12;∅ | T5 | 0
Memoria;E13;∅ | F | 0
Memoria;E14;∅ | T5 | 0
Memoria;E15;∅ | F | 0
Memoria;E16;∅ | T5 | 0
Memoria;E17;∅ | F | 0
Memoria;E18;∅ | T5 | 0
Memoria;E19;∅ | F | 0
Memoria;E20;∅ | T5 | 0
Memoria;E21;∅ | F | 0
Memoria;E22;∅ | T5 | 0
Memoria;E23;∅ | F | 0
Memoria;E24;∅ | T5 | 0
Memoria;E25;∅ | F | 0
Memoria;E26;∅ | T5 | 0
Memoria;E27;∅ | F | 0
Memoria;E28;∅ | T5 | 0
Memoria;E29;∅ | F | 0
Memoria;E30;∅ | T5 | 0
Memoria;E31;∅ | F | 0
Memoria;E32;∅ | T5 | 0
Memoria;F2;E18:51:38.797 S+07:17:39.235 | TF | 10,285714
Memoria;F3;∅ | F | 0
Memoria;F4;E18:53:26.300 S+06:57:25.232 | TF | 10,236582
Memoria;F5;∅ | F | 0
Memoria;F6;∅ | F | 0
Memoria;F7;∅ | F | 0
Memoria;F8;∅ | F | 0
Memoria;F9;∅ | F | 0
Memoria;F10;E18:50:36.311 S+06:55:05.920 | TF | 10,192356
Memoria;F11;∅ | F | 0
Memoria;F12;∅ | F | 0
Memoria;F13;∅ | F | 0
Memoria;F14;E18:51:11.057 S+06:53:51.476 | TF | 10,168723
Memoria;F15;∅ | F | 0
Memoria;F16;∅ | F | 0
Memoria;F17;∅ | F | 0
Memoria;F18;E20:50:11.092 S+07:00:45.659 | TF | 10,285714
Memoria;F19;∅ | F | 0
Memoria;F20;∅ | F | 0
Memoria;F21;∅ | F | 0
Memoria;F22;E20:50:07.871 S+06:57:09.956 | TF | 10,231732
Memoria;F23;∅ | F | 0
Memoria;F24;E20:50:50.449 S+06:59:24.271 | TF | 10,274372
Memoria;F25;∅ | F | 0
Memoria;F26;∅ | F | 0
Memoria;F27;∅ | F | 0
Memoria;F28;∅ | F | 0
Memoria;F29;∅ | F | 0
Memoria;F30;∅ | F | 0
Memoria;F31;∅ | F | 0
Memoria;F32;E17:25:04.136 S+06:32:42.005 | TF | 9,765716
Memoria;G2;∅ | A6 | 0
Memoria;G3;∅ | A6 | 0
Memoria;G4;∅ | A6 | 0
Memoria;G5;∅ | AF | 0
Memoria;G6;∅ | AF | 0
Memoria;G7;∅ | A6 | 0
Memoria;G8;∅ | A6 | 0
Memoria;G9;∅ | A6 | 0
Memoria;G10;∅ | A6 | 0
Memoria;G11;∅ | A6 | 0
Memoria;G12;∅ | AF | 0
Memoria;G13;∅ | AF | 0
Memoria;G14;∅ | AF | 0
Memoria;G15;∅ | A6 | 0
Memoria;G16;∅ | A6 | 0
Memoria;G17;∅ | A6 | 0
Memoria;G18;∅ | A6 | 0
Memoria;G19;∅ | AF | 0
Memoria;G20;∅ | F | 0
Memoria;G21;E06:53:57.190 S12:38:57.361 E12:52:30.695 S17:04:04.027 | T6 | 1
Memoria;G22;E06:56:29.306 S12:39:15.756 E12:52:43.532 S17:07:30.572 | T6 | 1
Memoria;G23;E06:54:01.943 S12:39:59.039 E12:52:47.886 S17:04:51.953 | T6 | 1
Memoria;G24;E06:53:17.257 S12:37:42.666 E13:00:28.415 S17:04:04.605 | T6 | 0,620625
Memoria;G25;E06:52:35.558 S12:35:52.884 E12:49:49.424 S17:03:14.197 | T6 | 1
Memoria;G26;∅ | F | 0
Memoria;G27;∅ | F | 0
Memoria;G28;E06:51:57.631 S12:47:25.038 E13:05:44.154 S17:05:35.821 | T6 | 0,694690
Memoria;G29;E06:52:58.291 S12:50:38.567 E13:05:17.190 S17:05:21.791 | T6 | 1
Memoria;G30;E06:51:08.344 S12:37:14.842 E12:51:21.893 S17:01:03.662 | T6 | 1
Memoria;G31;E06:53:57.430 S12:35:45.352 E12:50:14.392 S17:07:21.630 | T6 | 1
Memoria;G32;∅ | F | 0
Memoria;H2;∅ | T7 | 0
Memoria;H3;∅ | T7 | 0
Memoria;H4;∅ | F | 0
Memoria;H5;∅ | F | 0
Memoria;H6;∅ | F | 0
Memoria;H7;∅ | T7 | 0
Memoria;H8;∅ | T7 | 0
Memoria;H9;∅ | T7 | 0
Memoria;H10;∅ | T7 | 0
Memoria;H11;∅ | F | 0
Memoria;H12;∅ | F | 0
Memoria;H13;∅ | F | 0
Memoria;H14;∅ | T7 | 0
Memoria;H15;∅ | T7 | 0
Memoria;H16;∅ | T7 | 0
Memoria;H17;∅ | T7 | 0
Memoria;H18;∅ | F | 0
Memoria;H19;∅ | F | 0
Memoria;H20;∅ | F | 0
Memoria;H21;∅ | T7 | 0
Memoria;H22;∅ | T7 | 0
Memoria;H23;∅ | T7 | 0
Memoria;H24;∅ | T7 | 0
Memoria;H25;∅ | F | 0
Memoria;H26;∅ | F | 0
Memoria;H27;∅ | F | 0
Memoria;H28;∅ | T7 | 0
Memoria;H29;∅ | T7 | 0
Memoria;H30;∅ | T7 | 0
Memoria

[truncado em 20000 de 25539 caracteres]

## 10/12 19:21 · sessao c84f26210ffe · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: CONFERE escritores=19 eventos=29 portas=11 coberto=37 obra=18 sem_dono=4

**Passo 0.** O escopo do aval confere com a cópia. A ordem viva inclui `FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO`, cuja linha registra a relavra de controle da competência 11. A L-095 põe a lavra no evento, e a exceção da L-113 corresponde à guarda de 09/2026 no código. O mapa e a contagem ficam no chat pela regra de só leitura. `x_aval.txt:1` · `app/docs/BACKLOG.md:1996` · `app/docs/BACKLOG.md:2589` · `app/docs/LEIS.md:113` · `app/docs/LEIS.md:156` · `app/ponto/services/fechamento.py:39`

A conferência usou a cópia no diretório com o hash informado. A identidade do commit pelo Git e o estado atual da produção ficam **[nao verificado]**. O dado anexado registra **417 de 602 fechamentos alterados (69,3%)** na relavra de controle de 24/11. O resultado atual dos dois medidores fica **[nao verificado]**. `x_backlog_folha.txt:2589` · `app/docs/BACKLOG.md:2589`

## Escritores do gravado

A contagem usa uma linha por função ou script responsável pela mutação e inclui os dois efeitos indiretos declarados nas chaves estrangeiras. Os chamadores do recálculo aparecem na linha do escritor e no mapa de eventos. `app/core/portas.py:503` · `app/ponto/models.py:318` · `app/ponto/models.py:475`

| Item | Sítio, causa e chamador | Dono |
|---|---|---|
| 1 | **Mensal — `recalcular_fechamento_mes`.** Cria com `get_or_create`, salva o aberto e atualiza os demais estados em lote. Chamam a view Recalcular, o comando `recalcular_fechamento --apply`, `simular_folha --recalcular`, a porta de evento, o consumidor do cron e a regeneração em exportada. `app/ponto/services/fechamento.py:1166` · `app/ponto/services/fechamento.py:1369` · `app/ponto/services/fechamento.py:1385` · `app/ponto/views.py:1276` · `app/ponto/management/commands/recalcular_fechamento.py:130` · `app/folha/management/commands/simular_folha.py:123` · `app/ponto/services/fechamento.py:2194` · `app/chamados/reconciliador.py:1650` · `app/ponto/portas/regen_exportada.py:274` | coberto |
| 2 | **DiaPago — `lavrar`.** Apaga e recria por colaborador, competência e versão, incluindo o ajuste mensal. O recálculo mensal é o chamador das versões `motor` e `oraculo`. O comando `lavrar_dias_pagos` pode pedir escrita diária com `somente_leitura=True, lavrar_dias_pagos=True`. `app/ponto/services/dia_pago.py:377` · `app/ponto/services/dia_pago.py:394` · `app/ponto/services/fechamento.py:1416` · `app/ponto/services/fechamento.py:1425` · `app/ponto/services/fechamento.py:1488` · `app/ponto/management/commands/lavrar_dias_pagos.py:108` | coberto |
| 3 | **DiaPago — `retratar_exportada`.** Atualiza minutos da grade e ajuste mensal, e cria linhas faltantes a partir do mensal gravado. Chamam `lavrar_dias_pagos` e a porta de regeneração em exportada. `app/ponto/services/dia_pago.py:440` · `app/ponto/services/dia_pago.py:571` · `app/ponto/services/dia_pago.py:575` · `app/ponto/services/dia_pago.py:578` · `app/ponto/management/commands/lavrar_dias_pagos.py:125` · `app/ponto/portas/regen_exportada.py:283` | obra `GUARDA-09-TODO-ESCRITOR` · `app/docs/BACKLOG.md:2663` |
| 4 | **DiaPago — `apurar_furo_da_exportada`.** Atualiza `furo_apurado` e o carimbo nas linhas existentes. Chama o comando homônimo. `app/ponto/services/dia_pago.py:631` · `app/ponto/services/dia_pago.py:710` · `app/ponto/services/dia_pago.py:712` · `app/ponto/management/commands/apurar_furo_da_exportada.py:131` | obra `GUARDA-09-TODO-ESCRITOR` · `app/docs/BACKLOG.md:2663` |
| 5 | **Mensal — `aprovar_lote`.** Atualiza aprovação em lote. Chamam o botão Aprovar e a view Gerar TXT, que carimba automaticamente as linhas elegíveis. `app/ponto/services/fechamento.py:1589` · `app/ponto/views.py:1386` · `app/folha/views.py:215` · `app/folha/views.py:221` | coberto |
| 6 | **Mensal — `aprovar`.** Salva a aprovação individual. Chama `aprovar_colaborador`. `app/ponto/services/fechamento.py:1601` · `app/ponto/views.py:1539` | coberto |
| 7 | **Mensal — `reabrir_lote`.** Limpa a aprovação em lote. Chama a view `reavaliar_vazios`. `app/ponto/services/fechamento.py:1610` · `app/ponto/views.py:1447` | coberto |
| 8 | **Mensal — `reabrir`.** Limpa a aprovação individual. Chama `reabrir_colaborador`. `app/ponto/services/fechamento.py:1615` · `app/ponto/views.py:1476` | coberto |
| 9 | **Mensal — `reabrir_periodo`.** Reabre os mensais aprovados da empresa e competência. Chama a view de mesmo nome. `app/ponto/services/fechamento.py:1737` · `app/ponto/services/fechamento.py:1754` · `app/ponto/views.py:1567` | coberto |
| 10 | **Mensal — `_repor_previsto_da_regen`.** Repõe o carimbo exato no recorte autorizado. O escritor exige chamada por `restaurar_previsto_exato`. `app/ponto/services/fechamento.py:1632` · `app/ponto/services/fechamento.py:1641` · `app/ponto/portas/regen_exportada.py:111` · `app/docs/BACKLOG.md:1522` | coberto |
| 11 | **Mensal — `restaurar_fechamento`.** Restaura campos de uma foto, vence `derivado_em` por padrão e veta a competência listada na guarda. Chamam comandos de correção e reversão, entre eles `aplicar_09_corte_b`, `aplicar_09_he_intra`, `desvio_o68b` e `diff_reclassificar_partido`. `app/ponto/services/fechamento.py:1644` · `app/ponto/services/fechamento.py:1674` · `app/ponto/services/fechamento.py:1695` · `app/ponto/management/commands/aplicar_09_corte_b.py:249` · `app/ponto/management/commands/aplicar_09_he_intra.py:147` · `app/ponto/management/commands/desvio_o68b.py:197` · `app/ponto/management/commands/diff_reclassificar_partido.py:285` | coberto |
| 12 | **Mensal — `invalidar_previsto`.** O `post_save` de `EscalaColaborador` zera `previsto_em` e atualiza o carimbo de toque em todas as competências do colaborador com previsto materializado. A consulta não aplica a guarda. `app/escala/signals.py:137` · `app/ponto/services/fechamento.py:1953` | obra `PREVISTO-ZERADO-SEM-GUARDA` · `app/docs/BACKLOG.md:1521` |
| 13 | **Mensal — `invalidar_fechamento`.** Vence `derivado_em`; os valores permanecem gravados. Chamam ausência, justificativa, lote da view e regeneração de cadastro em frota. `app/ponto/services/fechamento.py:1996` · `app/ponto/services/ausencia.py:195` · `app/ponto/services/justificativa.py:236` · `app/ponto/services/justificativa.py:531` · `app/ponto/views.py:1884` · `app/ponto/portas/celula.py:129` | obra `O325` · `app/docs/BACKLOG.md:1845` |
| 14 | **Mensal — `apagar_em_ensaio`.** Apaga em lote; exige banco de ensaio. Chama `zerar_dados_operacionais`. `app/ponto/services/fechamento.py:2114` · `app/ponto/management/commands/zerar_dados_operacionais.py:93` | coberto |
| 15 | **DiaPago — `restore_badge_linha_09_10.py`.** O script de reversão apaga e reinsere linhas pela foto, direto no ORM. `bin/restore_badge_linha_09_10.py:61` · `bin/restore_badge_linha_09_10.py:63` | obra `GUARDA-09-TODO-ESCRITOR` · `app/docs/BACKLOG.md:2663` |
| 16 | **Mensal e DiaPago — `restore_o263_comp10.py`.** O script salva mensais, apaga os criados pelo apply e substitui as linhas diárias do recorte, direto no ORM. `bin/restore_o263_comp10.py:50` · `bin/restore_o263_comp10.py:52` · `bin/restore_o263_comp10.py:54` · `bin/restore_o263_comp10.py:56` | sem dono |
| 17 | **Mensal e DiaPago — `restore_relavratura_10_2026.py`.** O script salva os mensais da foto, apaga excedentes e substitui as linhas `motor` da competência, direto no ORM. `bin/restore_relavratura_10_2026.py:81` · `bin/restore_relavratura_10_2026.py:83` · `bin/restore_relavratura_10_2026.py:85` · `bin/restore_relavratura_10_2026.py:86` | sem dono |
| 18 | **DiaPago — cascata do ORM.** Uma exclusão efetiva de `Colaborador` pode apagar as linhas diárias; o FK do mensal protege o colaborador quando há mensal associado. Porta que efetivamente exclui em produção **[nao verificado]**. `app/ponto/models.py:318` · `app/ponto/models.py:408` | coberto |
| 19 | **Mensal — `SET_NULL` do ORM.** Excluir o usuário aprovador limpa a referência `aprovado_por`. Porta que efetivamente exclui em produção **[nao verificado]**. `app/ponto/models.py:474` | coberto |

O cron `pre_fechamento --apply` escreve a Pauta DP. O recálculo automático acima vem dos eventos, inclusive do cron `consumir_eventos_celula`; o comando `recalcular_fechamento` é sob demanda. `app/config/crons.py:394` · `app/config/crons.py:406` · `app/config/crons.py:1178` · `app/folha/management/commands/pre_fechamento.py:7`

## Eventos que afetam o gravado

**Sim** indica que há caminho de recálculo para o fato aceito. O caminho normal calcula a competência do fato, agenda após o commit e fica sujeito à guarda no escritor. O fato pode ficar gravado se o callback falhar. `app/ponto/services/fechamento.py:1925` · `app/ponto/services/fechamento.py:2194` · `app/ponto/services/fechamento.py:2204` · `app/ponto/services/fechamento.py:2210` · `app/ponto/services/fechamento.py:1085`

| Item | Dispara recálculo do gravado? Causa e caminho | Dono |
|---|---|---|
| 1. Batida nova | **Sim.** API/app e portas de plantio entram por `registrar_batida`; a criação agenda o mensal com os dias apurados. `app/api/views.py:660` · `app/chamados/services/materializacao.py:1701` · `app/ponto/registro_batida.py:221` · `app/ponto/registro_batida.py:254` | coberto |
| 2. Batida retratada ou com tipo/origem corrigidos | **Sim.** `retratar_batida` entra por `anotar`, que agenda se a mudança afeta a apuração. `app/ponto/registro_batida.py:358` · `app/ponto/registro_batida.py:371` · `app/ponto/registro_batida.py:377` · `app/docs/BACKLOG.md:1889` | coberto |
| 3. Restauração de batida em revisão | **Sim, no atomic do ato.** `restaurar_batida` chama `recalcular_na_revisao`, inclusive nas competências dos dias afetados. `app/ponto/registro_batida.py:389` · `app/ponto/registro_batida.py:404` · `app/ponto/services/fechamento.py:2265` · `app/ponto/services/fechamento.py:2288` | coberto |
| 4. Exclusão pela porta de batida | **Sim.** `apagar` calcula os dias afetados e agenda o recálculo serializado. `app/ponto/registro_batida.py:424` · `app/ponto/registro_batida.py:431` | coberto |
| 5. Abono ou justificativa, individual e em lote | **Condicional.** As portas invalidam o mensal. Signal de justificativa rejulga a célula; lavra relevante ou batida materializada pode acionar recálculo. A invalidação por si só não repõe os números. `app/ponto/services/justificativa.py:209` · `app/ponto/services/justificativa.py:236` · `app/ponto/services/justificativa.py:531` · `app/ponto/views.py:1884` · `app/ponto/signals.py:188` · `app/ponto/portas/celula.py:1120` | obra `FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO` · `app/docs/BACKLOG.md:2589` |
| 6. Atestado ou outra ausência | **Condicional.** Criação, edição ou decisão que muda o insumo chama `_acordar_projecao`, que invalida as competências afetadas. `post_save` e `post_delete` rejulgam células e podem provocar lavra relevante. `app/ponto/services/ausencia.py:154` · `app/ponto/services/ausencia.py:597` · `app/ponto/services/ausencia.py:669` · `app/ponto/services/ausencia.py:1123` · `app/ponto/signals.py:170` · `app/ponto/portas/celula.py:1130` | obra `FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO` · `app/docs/BACKLOG.md:2589` |
| 7. Férias espelhadas ou removidas | **Condicional.** A alteração das ausências derivadas invalida a projeção; a lavra da célula pode acionar o recálculo. `app/ponto/services/ausencia.py:1339` · `app/ponto/services/ausencia.py:1403` · `app/ponto/services/ausencia.py:1463` · `app/ponto/signals.py:177` · `app/ponto/portas/celula.py:1130` | obra `FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO` · `app/docs/BACKLOG.md:2589` |
| 8. Decisão humana de HE | **Sim.** `decidir_he` agenda pela data da decisão. A recusa em lote chama a mesma porta por dia. `app/ponto/portas/he.py:250` · `app/ponto/portas/he.py:285` | coberto |
| 9. Recusa automática de ponta pequena | **Não.** A porta grava `NAO` para a ponta já excluída da HE automática e retorna. `app/ponto/portas/he.py:317` · `app/ponto/portas/he.py:409` | coberto |
| 10. Revogação da recusa automática de HE | **Sim, no atomic do ato.** A revogação chama a porta de evento com propagação de falha. `app/ponto/portas/he.py:542` · `app/ponto/portas/he.py:549` · `app/ponto/services/fechamento.py:2161` | coberto |
| 11. Edição humana de célula | **Sim.** `editar_dia` aciona `_o_chao_do_dia_mudou`; a porta agenda por competência tocada. `app/ponto/portas/celula.py:639` · `app/ponto/portas/celula.py:755` · `app/ponto/portas/celula.py:550` · `app/ponto/portas/celula.py:971` | coberto |
| 12. Lavra de veredito ou ata | **Sim, se muda campo que acorda a folha.** `salvar_e_emitir` agenda, aproveita o recálculo já agendado pela batida ou coleta o dia no contexto de frota. `app/ponto/portas/celula.py:1110` · `app/ponto/portas/celula.py:1120` · `app/ponto/portas/celula.py:1130` | coberto |
| 13. Regeneração de vínculo | **Sim.** A porta agenda diretamente ou emite pedido durável. O consumidor do cron recompõe a competência; veto transitório pode ser tentado de novo. `app/ponto/portas/celula.py:399` · `app/ponto/portas/celula.py:561` · `app/chamados/reconciliador.py:1635` · `app/config/crons.py:394` | coberto |
| 14. Reversão de regeneração do dia | **Sim.** `reverter_regeneracao_dia` devolve o dia ao caminho de efeito mensal. `app/ponto/portas/celula.py:874` · `app/ponto/portas/celula.py:966` · `app/docs/BACKLOG.md:2726` | coberto |
| 15. Geração de células pelo cron/comando | **Sim, nos dias que a geração toca.** A porta agrupa os dias e agenda o mensal. `app/config/crons.py:426` · `app/ponto/portas/celula.py:1061` | coberto |
| 16. Regeneração pela porta de exportada | **Sim, até a guarda do escritor.** A porta chama o recálculo e, separadamente, o retrato diário a partir do gravado. `app/ponto/portas/regen_exportada.py:269` · `app/ponto/portas/regen_exportada.py:274` · `app/ponto/portas/regen_exportada.py:283` · `app/ponto/services/fechamento.py:1085` | coberto |
| 17. Cadastro individual de escala, vigência ou âncora | **Sim, pelas rotas que regeneram dias.** O cadastro de vínculo e os signals de vigência e âncora passam pela regeneração. Há também invalidação de previsto no `post_save`. `app/colaboradores/services/vinculo.py:324` · `app/colaboradores/services/vinculo.py:336` · `app/escala/signals.py:73` · `app/escala/signals.py:125` · `app/escala/signals.py:146` | coberto |
| 18. Alteração de template em frota | **Não por essa rota.** A propagação roda no contexto `invalidar_mensal_da_frota`, que vence a projeção das competências tocadas fora da guarda. `app/escala/services/cadastro_tipo.py:338` · `app/escala/services/cadastro_tipo.py:353` · `app/escala/services/cadastro_tipo.py:370` · `app/ponto/portas/celula.py:127` · `app/ponto/portas/celula.py:561` | obra `FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO` · `app/docs/BACKLOG.md:2589` |
| 19. Mudança do município do posto | **Sim, havendo dias tocados.** A porta regenera hoje e o futuro; o callback agenda a lavra mesmo no ramo com `recalculo=False` fora do contexto de frota. `app/colaboradores/services/vinculo.py:932` · `app/colaboradores/services/vinculo.py:962` · `app/ponto/portas/celula.py:590` | coberto |
| 20. Encerramento de vínculo ou desligamento | **Parcial.** `encerrar_vinculo` passa pelo `save` e pelos signals, inclusive o que zera previsto sem recorte. O desligamento chama `fechar_vigencia`, cujo `update` tem suplemento de regeneração futura e deixa o passado fora desse caminho. `app/colaboradores/services/vinculo.py:650` · `app/colaboradores/services/vinculo.py:843` · `app/colaboradores/services/vinculo.py:860` · `app/colaboradores/services/desligamento.py:185` | obra `ENCERRAR-VINCULO-INVALIDA-PREVISTO-SEM-FILTRO` · `app/docs/BACKLOG.md:1503` |
| 21. Transferência de empresa/posto ou edição da empresa no cadastro | **Sem chamada direta.** As views salvam o cadastro. O dia continua associado ao posto do vínculo vigente, enquanto a seleção do TXT consulta a empresa do colaborador. Ensaio de mudança do gravado nesse ato **[nao verificado]**. `app/colaboradores/views.py:1390` · `app/colaboradores/views.py:1470` · `app/colaboradores/services/colaborador.py:118` · `app/colaboradores/services/colaborador.py:152` · `app/folha/views.py:156` | sem dono |
| 22. Reativação de colaborador | **Sem chamada direta.** A porta desfaz o desligamento no cadastro e deixa a escala para o ato de revincular. `app/colaboradores/services/desligamento.py:273` · `app/colaboradores/services/desligamento.py:285` · `app/colaboradores/services/desligamento.py:289` | sem dono |
| 23. Folga aceita ou corrigida | **Sim.** Aceite chama o evento; alteração do desenho passa pela relavra da foto e pelas portas de célula/regeneração. `app/chamados/services/validacao.py:642` · `app/escala/folgas.py:263` · `app/escala/folgas.py:308` · `app/escala/folgas.py:399` | coberto |
| 24. Decisão de disputa | **Sim.** A validação chama `recalcular_por_evento` com a data do fato. `app/chamados/services/validacao.py:822` | coberto |
| 25. Calendário de feriado | **Sim para futuras tocadas.** Signals de criação, alteração e exclusão regeneram o recorte futuro; o callback agenda o mensal. A alteração da flag do vínculo tem porta própria. `app/core/signals.py:28` · `app/core/signals.py:39` · `app/ponto/services/cadastro_futuro.py:71` · `app/ponto/services/cadastro_futuro.py:88` · `app/ponto/portas/celula.py:595` · `app/colaboradores/services/vinculo.py:867` | coberto |
| 26. Mudança de CCT | **Sem chamada direta na porta de cadastro.** Cadastro e desativação gravam a aplicação e a trilha. `regua_para` responde pela convenção na próxima apuração. Propagação do gravado na frota após esse ato **[nao verificado]**. `app/core/services/aplicacao_convencao.py:101` · `app/core/services/aplicacao_convencao.py:138` · `app/core/regua_cct.py:232` · `app/core/regua_cct.py:297` | obra `CADASTRO-DE-CCT-SEM-CARTORIO` · `app/docs/BACKLOG.md:1816` |
| 27. Plantio de passivo validado | **Sim, pelas portas do ato.** O plantio usa a porta de batida; para exportada com plantio efetivo, o lote chama também `regenerar_em_exportada`. `app/chamados/services/materializacao.py:1701` · `app/chamados/services/passivo_validado.py:526` · `app/chamados/services/passivo_validado.py:534` | coberto |
| 28. Mudança de versão de regra | **Condicional ao processamento do cartório.** A versão declarada entra na impressão pelo horizonte; se o julgamento mudar a lavra relevante, a célula agenda o mensal. `app/ponto/services/cartorio.py:284` · `app/ponto/services/cartorio.py:498` · `app/ponto/services/cartorio.py:1326` · `app/ponto/services/cartorio.py:1545` · `app/ponto/portas/celula.py:1120` · `app/docs/LEIS.md:145` | coberto |
| 29. Troca de plantão | **Sim.** A operação passa por `editar_dia` para os dois lados; os dias alterados entram na agenda mensal da célula. `app/ponto/portas/celula.py:759` · `app/ponto/portas/celula.py:808` · `app/ponto/portas/celula.py:755` | coberto |

## Portas do export

| Porta | Fonte, causa e passo manual | Dono |
|---|---|---|
| 1. **Gerar TXT do Domínio** | O POST deriva as rubricas em memória fora da guarda. Exige ao menos um mensal gravado aberto/aprovado, usa `turnos_abertos` gravados para o carimbo e aprova elegíveis no próprio ato. Se a consulta mensal estiver vazia, a resposta manda recalcular a competência. `app/folha/views.py:155` · `app/folha/views.py:171` · `app/folha/views.py:181` · `app/folha/views.py:215` · `app/folha/views.py:237` | obra `O48` · `app/docs/BACKLOG.md:1498` |
| 2. **Portão de conferência do TXT** | `medir` consulta `DiaPago`, mensal e testemunhas dos leitores. `abrir_a_porta` libera com carimbo verde; sem medida válida, o clique agenda o job. O teste da rota exige outro clique para baixar depois do job. `app/folha/porta_export.py:374` · `app/folha/porta_export.py:391` · `app/folha/porta_export.py:847` · `app/folha/porta_export.py:1453` · `app/folha/tests/test_porta_sem_beco.py:343` | obra `PORTA-MEDE-A-QUE-VAI-SAIR` · `app/docs/BACKLOG.md:2487` |
| 3. **Montador, classificação, prévia e validação PDF** | `montar_linhas_export` e `classificar_export` recebem o mensal em memória quando o chamador o fornece. O padrão lê o mensa

[truncado em 20000 de 26356 caracteres]

## 10/12 19:19 · sessao f57f19614b0b · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: c24 d3d327786 | origem=main | teste verde não | vizinhos 0 verdes/67

A sonda em memória reproduziu o mesmo comportamento no main `cbb30a957`, no FOTO `608330adc` e no HEAD `d3d327786`. Em 10/12/2026, às 15h, o chamado fechou. Às 19h, o juiz continuou classificando o dia como feriado, mas o chamado ficou `aberto`. Ao criar o chamado, o signal aciona o cartório. Quando a ata registra uma lâmpada apagada, `premissa_regularizada` retorna antes de consultar o juiz do dia. [chamados/signals.py:195](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-185104/app/chamados/signals.py:195) · [ponto/services/cartorio.py:2249](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-185104/app/ponto/services/cartorio.py:2249) · [chamados/juizes.py:571](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-185104/app/chamados/juizes.py:571) · [chamados/models.py:1366](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-185104/app/chamados/models.py:1366)

O FOTO mudou `chamados/services/feriado_reavaliar.py` e `core/feriados.py`. O teste chama `reavaliar_dias` sem `feriado=`, portanto o recorte novo fica fora desse caminho. Como a sonda também reproduziu a falha no main, deixei a cópia sem alterações. [ponto/tests/test_reavaliar_feriado_pelo_juiz.py:75](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-185104/app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:75) · [chamados/services/feriado_reavaliar.py:85](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-185104/app/chamados/services/feriado_reavaliar.py:85) · [core/feriados.py:86](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-185104/app/core/feriados.py:86)

O teste isolado e os três módulos vizinhos pararam no import de `django.core.management`. Nenhum dos 67 testes chegou a executar. O RED do Django é o do anexo `x_falha.txt`, na asserção da linha 105. Verde e mutante ficam **[nao verificado]**. O HEAD segue em `d3d327786` pela restrição do brief a `git commit`. [manage.py:11](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-185104/app/manage.py:11) · [ponto/tests/test_reavaliar_feriado_pelo_juiz.py:105](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-185104/app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:105)

## 10/12 19:17 · sessao e0c0386106ec · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: DIVERGE o aval V2 das 19:05 autoriza a contraprova dos 10 casos, enquanto o BACKLOG da cópia ainda registra para CONTRASTE-COMP11 o escopo S2–S4 e a preparação da sonda de 03/12. A vigência do V2 no vivo ficou [nao verificado]. `x_aval.txt:1`, `app/docs/BACKLOG.md:2858`, `app/docs/PROMPTS.md:3670`

## 10/12 19:14 · sessao 3a825e945acc · C7-TELA-ADMIN-ENCERRA · leitura · origem=Code

RESUMO: DIVERGE itens_divergentes=1

1. **NO AR com a tela — confere no material fornecido.** O PROXIMO se declara dono do estado e registra `NO AR`. O backlog descreve a falta da tela no pouso de 22/10. Na cópia, o botão **Disputas** da ficha abre `/chamados/colaborador/<id>/disputas/`, e o formulário envia as perguntas marcadas e o motivo obrigatório para `DisputaSupervisao.admin_encerra`. `x_proximo.md:1–2` · `x_backlog.txt:1` · `app/config/urls.py:28` · `app/chamados/urls.py:23–24` · `app/templates/chamados/fio_colaborador.html:12–14` · `app/templates/chamados/disputa_admin.html:16–35` · `app/chamados/views_disputa_admin.py:74–77`. Deploy em produção e identidade Git do hash [nao verificado].

2. **Caso do smoke — confere.** O aval e o caso preparado apontam para o colaborador 1058 e a disputa #8649. O roteiro manda marcar só a #66135, informar o motivo e manter a #66136 na lista. `x_aval.txt:1` · `x_smoke_fernando.md:8–11`.

3. **Resultado — confere com o código.** O aval relata #66135 resolvida, #66136 pendente e disputa aberta. O código carimba apenas as selecionadas que seguem vivas e só fecha a disputa quando não resta pergunta viva nem resposta sem veredito. Para o resultado relatado, a tela monta “O motivo ficou registrado. A disputa segue aberta: ainda há pergunta viva ou resposta sem veredito. Perguntas encerradas: #66135.” `x_aval.txt:1` · `app/chamados/models.py:2077–2086,2221,2288–2323` · `app/chamados/views_disputa_admin.py:28–35,81–87,104–106`. A mensagem efetivamente exibida em produção e a contraprova de que só uma das 25 perguntas mudou [nao verificado].

4. **PAREI do topo — diverge na literalidade.** A linha contém `--` antes de `repassar` e acrescenta `o caso do smoke` e uma referência ao PROXIMO. `x_parei_relato.txt:1`.

## 10/12 19:12 · sessao b2abcd3de1a5 · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: CONFERE sonda=194 pre_quadro=10

```python
# Passo 0: insumos em x_vivo_ls.txt:2 e :3, fatia em BACKLOG:2858 e :2859.
# Dono em BACKLOG:2864. O trecho do main só registra RELATO (x_vivo_ls.txt:11).
import json
import logging
import sys
from collections import defaultdict
from datetime import date, timedelta

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador
from escala.alimentacao import celulas_do_periodo
from escala.models import CelulaDia
from ponto.janelas import janela_fechamento, limites_das_batidas_da_apuracao
from ponto.models import FechamentoMensal
from ponto.motor_calculo_v2 import MotorBase, MotorTurnoPartido
from ponto.services import fechamento
from ponto.services.espelho import autoridade_do_periodo, somar_periodos
from ponto.turnos import batidas_apuraveis, dias_das_batidas_identificadas


ANO, MES = 2026, 11
INI, FIM = date(2026, 10, 21), date(2026, 11, 20)
CASOS = (
    (868, 25), (982, 25), (980, 25), (499, 25), (85, 25),
    (252, 243), (186, 243), (835, 243), (190, 243), (263, 243),
)
CAMPOS = {
    25: ("horas_noturnas", "total_noturnas"),
    243: ("horas_intra_indenizada", "total_intra_indenizada"),
}


def hora(instante):
    return timezone.localtime(instante).isoformat() if instante is not None else None


def pares(intervalos):
    return [[hora(a), hora(z)] for a, z in intervalos]


def emitir(dados):
    print(json.dumps(dados, ensure_ascii=False, default=str))


def apurar(colab, corte):
    fatia = fechamento.apurar_por_fatia.__code__
    minimo = MotorBase._intra_minima.__code__
    partido = MotorTurnoPartido.calcular_mes.__code__
    noturnas = MotorBase._escrever_noturnas.__code__
    apuracao, pausas, regras_noturno = [], defaultdict(list), {}

    def observar(frame, evento, valor):
        if evento != "return":
            return
        if frame.f_code is fatia and valor is not None:
            apuracao.append(valor)
        elif frame.f_code is minimo and valor is not None:
            chamador = frame.f_back
            dados = chamador.f_locals
            if chamador.f_code is partido:
                periodo, gozo = dados.get("p_prox"), dados.get("gap_min")
            else:
                periodo, gozo = dados.get("periodo"), dados.get("_intra_base")
            if periodo is not None:
                pausas[id(periodo)].append((periodo, valor, gozo))
        elif frame.f_code is noturnas:
            dados = frame.f_locals
            periodo, motor = dados["periodo"], dados["self"]
            regras_noturno[id(periodo)] = (
                periodo, motor.fator_hora_noturna, motor.prorrogacao_noturna_pos5h,
            )

    anterior = sys.getprofile()
    sys.setprofile(observar)
    try:
        if corte == (INI, FIM):
            previa = fechamento.recalcular_fechamento_mes(
                MES, ANO, colaborador_ids=(colab.pk,), somente_leitura=True,
                lavrar_dias_pagos=False, calcular_devido=True, retornar_objeto=True,
                propagar_falha=True,
            ).get(colab.pk)
            if previa is not None and apuracao:
                return apuracao[-1].resultado, previa, pausas, regras_noturno, "fechamento_em_memoria"
        espelho = autoridade_do_periodo(colab, INI, FIM, competencia=(ANO, MES))
        return espelho.resultado, None, pausas, regras_noturno, "motor_do_espelho"
    finally:
        sys.setprofile(anterior)


def emitir_caso(numero, cid, rubrica, colab, mensal, celulas):
    base = {"caso": numero, "id": cid, "rubrica": rubrica}
    if colab is None:
        emitir(dict(base, estado="id_ausente"))
        return

    campo, chave = CAMPOS[rubrica]
    corte = janela_fechamento(MES, ANO, colab.empresa)
    resultado, previa, pausas, regras, fonte = apurar(colab, corte)
    lo, hi = limites_das_batidas_da_apuracao(INI, FIM)
    batidas = list(batidas_apuraveis(colab, lo, hi).order_by("timestamp", "pk"))
    dia_da_batida = dias_das_batidas_identificadas(batidas)
    marcas, periodos, anomalias = defaultdict(list), defaultdict(list), defaultdict(list)
    for batida in batidas:
        dia = dia_da_batida[batida.pk]
        marcas[dia].append(batida)
        civil = timezone.localtime(batida.timestamp).date()
        if INI <= civil <= FIM and (dia is None or not INI <= dia <= FIM):
            emitir(dict(base, tipo="batida_de_borda", dia_julgado=dia,
                        batida=[batida.tipo, hora(batida.timestamp)]))
    for periodo in resultado.periodos + resultado.periodos_ft:
        periodos[resultado.dia_da_jornada[id(periodo)]].append(periodo)
    for anomalia in resultado.anomalias:
        anomalias[anomalia.dia_turno].append(str(anomalia))

    for offset in range((FIM - INI).days + 1):
        dia = INI + timedelta(days=offset)
        c = celulas.get((cid, dia))
        bs = marcas[dia]
        sequencia = "/".join(b.tipo for b in bs)
        linha = dict(
            base, dia=dia, fonte_motor=fonte, sequencia=sequencia,
            batidas=[[b.tipo, hora(b.timestamp)] for b in bs],
            celula=None if c is None else {
                "tipo_ata": (c.ata or {}).get("tipo_dia"),
                "tipo": {True: "trabalho", False: "folga", None: "indeterminado"}[c.trabalha],
                "marcos": CelulaDia.marcos_presentes((c.dna or {}).get("marcos")),
            },
            motor_h=somar_periodos(resultado, dentro=(dia, dia))[chave],
            anomalias=anomalias[dia], periodos=[],
        )
        if rubrica == 243:
            # Mede os instantes da sequência literal de quatro marcas para confronto.
            pausa_literal = ((bs[1].timestamp, bs[2].timestamp),) if sequencia == "E/S/E/S" else ()
            linha["pausa_E_S_E_S"] = pares(pausa_literal)
            linha["pausa_E_S_E_S_min"] = MotorBase._intra_real(pausa_literal) if pausa_literal else None
        for p in periodos[dia]:
            trecho = {
                "par": [hora(p.entrada), hora(p.saida)],
                "efetivo": [hora(p.efetivo_entrada), hora(p.efetivo_saida)],
                "aberto": p.turno_aberto, "folga_trabalhada": p.folga_trabalhada,
                "pausas_aceitas": pares(p.intervalos_do_motor),
            }
            if rubrica == 25:
                regra = regras.get(id(p))
                trecho.update(
                    noturno_relogio_min=p.minutos_noturnos_relogio, noturno_h=p.horas_noturnas,
                    fator=regra[1] if regra else None, prorrogacao_pos5h=regra[2] if regra else None,
                )
            else:
                trecho.update(
                    pausa_descontada_min=p.intra_descontada,
                    testes_minimo=[
                        {"devido_min": devido, "gozado_na_conta_min": gozado}
                        for _, devido, gozado in pausas.get(id(p), ())
                    ],
                    suprimido_indenizado_min=p.minutos_intrajornada_indenizada,
                )
            linha["periodos"].append(trecho)
        emitir(linha)

    emitir(dict(
        base, tipo="total", janela=[INI, FIM], corte_folha=corte, fonte_motor=fonte,
        status_mensal=mensal.status if mensal is not None else None,
        hasner_aberto_h=float(getattr(mensal, campo)) if mensal and mensal.status == "aberto" else None,
        motor_h=somar_periodos(resultado, dentro=(INI, FIM))[chave],
        fechamento_em_memoria_h=float(getattr(previa, campo)) if previa is not None else None,
    ))


def executar():
    # O envelope abre o schema e equipa o leitor (bin/sonda_leitura.sh:128 e :239).
    with connection.cursor() as cursor:
        cursor.execute("SELECT current_user, current_database(), current_schema(), "
                       "current_setting('transaction_read_only')")
        if cursor.fetchone() != ("leitor", "saas_hasner", "juliani", "on"):
            raise SystemExit("Guarda: requer leitor, saas_hasner, juliani e transacao de leitura.")
    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        ids = [cid for cid, _ in CASOS]
        colabs = Colaborador.objects.select_related("empresa").in_bulk(ids)
        mensais = {
            f.colaborador_id: f
            for f in FechamentoMensal.objects.filter(colaborador_id__in=ids, mes=MES, ano=ANO)
        }
        celulas = celulas_do_periodo(ids, INI, FIM)
        for numero, (cid, rubrica) in enumerate(CASOS, 1):
            emitir_caso(numero, cid, rubrica, colabs.get(cid), mensais.get(cid), celulas)


logging.disable(logging.CRITICAL)
executar()
```

### Pré-quadro [pre-sonda]

As diferenças são **Hasner aberto de 10/12 menos contraprova**, em horas. Onde a contraprova só oferece cenários ou subtotais, a diferença tem a mesma limitação. A unidade da rubrica 243 no Domínio segue [nao verificado]. [x_contraprova_indep.md:22] [x_contraprova_indep.md:42]

| Caso / ID / rubrica | Hasner hoje | Contraprova | Diferença | Classe provável e evidência |
|---|---:|---|---|---|
| 1 / 868 / 25 | 112,29 h | 103,2089 h no cenário com nove E/E/E/S reclassificadas e par externo integral, sem 14/11 | +9,08 h contra o cenário. Excluídas também as 8,00 h que a c1 atribui a 14/11, +1,08 h | **nao_sei**. O total de 14/11 e o papel das marcas irregulares permanecem [nao verificado]. [x_saida_sonda_noturno.txt:30] [x_saida_sonda_noturno.txt:38] [x_contraprova_indep.md:34] [x_contraprova_indep.md:38] |
| 2 / 982 / 25 | 105,00 h | 105,00 h em hora cheia, se as pausas não reduziram a faixa noturna e a CCT do vínculo se aplica | 0,00 h no cenário | **igual**, condicionado à pausa e ao vínculo aplicável. [x_saida_sonda_noturno.txt:76] [x_contraprova_indep.md:27] |
| 3 / 980 / 25 | 0,00 h pela contraprova | 16 dias previstos, zero batidas disponíveis | 0,00 h sobre as marcas disponíveis | **lancamento do DP**, hipótese. Origem das 102,90 h históricas [nao verificado]. A c1 ficou sem par. [x_contraprova_indep.md:28] [x_saida_sonda_noturno.txt:79] |
| 4 / 499 / 25 | 0,00 h | 16 dias previstos, zero batidas disponíveis | 0,00 h sobre as marcas disponíveis | **lancamento do DP**, hipótese. Origem das 96,00 h históricas [nao verificado]. [x_saida_sonda_noturno.txt:115] [x_contraprova_indep.md:29] |
| 5 / 85 / 25 | 81,44 h | 64,00 h reduzidas sem extensão e sem pausa. 81,79 h com extensão integral e sem pausa | +17,44 h ou −0,35 h, conforme o cenário | **cadastro/CCT**, hipótese ligada ao regime intermitente, à pausa e à extensão após 05h. [x_saida_sonda_noturno.txt:153] [x_contraprova_indep.md:30] |
| 6 / 252 / 243 | 8,32 h | 6,6983 h com mínimo de 60 min. 2,1983 h com mínimo de 30 min | +1,6217 h ou +6,1217 h, conforme o mínimo | **nao_sei**. Contar só as duas pausas de pelo menos 15 min, com mínimo de 60 min nos nove dias, produz 8,3153 h, que arredonda para 8,32 h. A aplicação desse caminho a cada dia está [nao verificado]. [x_contraprova_indep.md:46] [x_contraprova_indep.md:56] [x_contraprova_indep.md:64] [app/ponto/turnos.py:527] |
| 7 / 186 / 243 | 0,00 h | 18 dias previstos, zero batidas disponíveis | [nao verificado] para a indenização | **lancamento do DP**, hipótese. Origem e unidade das 18 referências [nao verificado]. [x_contraprova_indep.md:42] [x_contraprova_indep.md:47] |
| 8 / 835 / 243 | 15,00 h | 15,00 h se houve supressão integral nos dias previstos. 16,00 h se confirmada também em 15/11, dia de folga | 0,00 h ou −1,00 h, conforme o cenário | **bug com obra dona**, suspeita em `INTERVALO-PRE-ASSINALADO-CONTRATO`. Gozo e supressão [nao verificado]. [x_contraprova_indep.md:48] [app/docs/BACKLOG.md:2863] |
| 9 / 190 / 243 | 14,00 h | 14,00 h se as 14 pausas de 60 min foram integralmente suprimidas | 0,00 h no cenário | **bug com obra dona**, suspeita em `INTERVALO-PRE-ASSINALADO-CONTRATO`. Gozo e supressão [nao verificado]. [x_contraprova_indep.md:49] [app/docs/BACKLOG.md:2863] |
| 10 / 263 / 243 | 8,00 h | Nos 15 dias com quatro marcas, 0,1245 h de supressão bruta com mínimo de 60 min e 0,00 h com mínimo de 30 min. Dez dias ambíguos e um previsto sem batida | [nao verificado] para o mês | **nao_sei**. A origem das 8,00 h e o efeito da tolerância em cada dia estão [nao verificado]. A obra dona da intrajornada é `INTERVALO-PRE-ASSINALADO-CONTRATO`. [x_contraprova_indep.md:50] [app/ponto/motor_calculo_v2.py:3084] [app/docs/BACKLOG.md:2863] |

A guarda segue o envelope versionado. A sonda usa a apuração do fechamento em memória e recorre ao motor do espelho na janela pedida se o corte divergir ou se a prévia estiver ausente. A leitura do mínimo de pausa observa os valores da própria execução do motor. A execução em Django com dados reais segue [nao verificado]. [bin/sonda_leitura.sh:128] [bin/sonda_leitura.sh:239] [app/ponto/services/fechamento.py:965] [app/ponto/services/fechamento.py:1355] [app/ponto/services/espelho.py:1201] [app/ponto/motor_calculo_v2.py:3076]

## 10/12 19:10 · sessao de56ef8d1908 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: c39 2f3ae5bd2 | B curados 0/2 | C curados 0/3 | testes locais 0 verdes/0

Parei no limite de edição do motor. As duas correções exigem linhas fora do diff `3a19d37ec..HEAD`. A cópia ficou sem alterações e o SHA é o da base.

- **B** — A guarda de pontualidade em [motor_calculo_v2.py:1247](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/motor_calculo_v2.py:1247) só vê períodos com `turno_aberto`. A saída órfã que deixa o dia aberto já é identificada por [`datas_saida_orfa`](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/turnos.py:241). A guarda precisa consumir esse resultado para zerar a pontualidade do dia e preservar os **98,22 min** comprovados no exemplo. Mutante proposto, retirar da guarda a leitura dos dias com saída órfã. `x_classifica_c38.md`, classe B.
- **C** — O julgador compartilhado descarta cada ponta de até 10 min em [motor_calculo_v2.py:2395](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/motor_calculo_v2.py:2395). O [teto da L-093](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/motor_calculo_v2.py:1332) recebe os valores já filtrados. A apuração precisa conservar os desvios brutos até aplicar **5 min por marcação e 10 min no dia**. No exemplo, `11,6188 + 5,1282 = 16,7470`, ou **16,75 min**. Mutante proposto, restaurar o filtro fixo de 10 min por ponta. `x_classifica_c38.md`, classe C.

RED, verde e mutantes em execução [nao verificado]. [nao verificado]

## 10/12 19:10 · sessao 0d8467b50e0a · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: A=5 B=0 C=0 D=0 (de 5)

Valores em minutos. Pela L-093, o desconto é o menor valor entre a pontualidade após abono e `máx(0, previsto líquido − trabalhado real)`. O trabalhado inclui os minutos fora da janela de HE. `x_classifica_c37.md:7–8`, `app/docs/LEIS.md:111`, `app/ponto/motor_calculo_v2.py:1318–1344`.

| ID × dia do turno | Classe | Conta pela regra | Antes | Depois | Fonte |
|---|:---:|---|---:|---:|---|
| col87 × 07/12 | A | Pausa batida. Os dois trechos somam 434,7948. Teto `máx(0, (500 − 70) − 434,7948) = 0,00`. | 65,21 | 0,00 | `x_d_truncados.jsonl:1`, `app/docs/LEIS.md:80,111` |
| col87 × 09/12 | A | Pausa batida. Os dois trechos somam 441,7759. Teto `máx(0, (500 − 70) − 441,7759) = 0,00`. | 58,22 | 0,00 | `x_d_truncados.jsonl:2`, `app/docs/LEIS.md:80,111` |
| col922 × 24/11 | A | Das 23:00 de 24/11 às 04:00 de 25/11 são 300,00 de atraso bruto. A pausa 02:00–03:00 já terminou na entrada. Teto `(480 − 60) − 182,5706 = 237,43`. | 0,00 | 237,43 | `x_d_truncados.jsonl:3`, `app/docs/LEIS.md:111,117`, `app/escala/regua_defesa.py:479–490` |
| col952 × 07/12 | A | Antecipação bruta de 361,79. A pausa pré-assinalada reduz o trabalhado de 367,5245 para 307,5245. Teto `(720 − 60) − 307,5245 = 352,48`. | 292,48 | 352,48 | `x_d_truncados.jsonl:4`, `app/docs/LEIS.md:79–80,111` |
| col983 × 04/12 | A | Atraso bruto de 23,56. A pausa pré-assinalada reduz o trabalhado de 719,2331 para 659,2331. Teto `(720 − 60) − 659,2331 = 0,77`. | 0,00 | 0,77 | `x_d_truncados.jsonl:5`, `app/docs/LEIS.md:79–80,111` |

Os resultados do depois vêm do anexo. A cópia local ainda usa a data civil da entrada na consulta dos marcos e deduz do previsto as pausas com janela. A correspondência da cópia com o hash informado fica [nao verificado]. `x_d_truncados.jsonl:1–5`, `app/ponto/motor_calculo_v2.py:2301–2308,2344–2347`, `app/escala/utils.py:2445–2474`.

## 10/12 19:09 · sessao c45b5638468f · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

RESUMO: RED vermelho | cura sim | testes 3 verdes/3 [nao verificado]

O vigia agora soma o realizado de cada dia por `realizado_do_dia`, que consulta a pausa cadastrada e chama `realizado_dos_turnos`. Removi o cálculo próprio de cobertura e pausa. O EEES exato e o controle sem batidas internas passaram com **480 min**. [Vigia:44](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/management/commands/vigiar_motor_autoridade.py:44) · [Porta do realizado:757](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/turnos.py:757)

Na base, o EEES exato já dava 480 min. Acrescentei o subcaso com volta às 13h10 e a mesma pausa cadastrada de 12h a 13h. Ele deu **470 min**, e o controle sem marcas internas deu **540 min**. A autópsia também falhou na base e foi corrigida: agora soma os **240 min** do par fechado e mantém o marcador `[BATIDA IMPAR]`. [Saída do RED](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:66) · [Autópsia:89](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/management/commands/e6_piso_autopsia.py:89)

- **Mutante do vigia:** passar `intervalo=(None, None)` a `realizado_do_dia` fez os três cenários voltarem a 540 min e acusarem `DIF -60min`. [r.md:136](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:136)
- **Mutante da autópsia:** recolocar `continue` após `impar.add(k)` fez o parcial voltar a 0 min. [r.md:143](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:143)

Rodei `PYTHONDONTWRITEBYTECODE=1 python3 - ponto.tests.test_vigiar_motor_autoridade ponto.tests.test_e6_piso_autopsia` com o inicializador em memória registrado no relatório. Resultado **3/3**, rc 0. O módulo do vigia isolado deu **2/2**, rc 0. Execução com Django completo e efeito em produção [nao verificado]. [Comando](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:13) · [Resultados](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:121) [nao verificado]

Atualizei o registro da catraca para refletir a saída do vigia do censo e a presença do pareador independente do R1, que já estava na base. A catraca e os demais recortes locais passaram. [Censo e verificações](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/r.md:160)

## 10/12 19:07 · sessao 6d3adfa7197a · AVAL-CONFERIDO-NO-CENSO-0712-1345 · leitura · origem=Code

RESUMO: DIVERGE itens_divergentes=5 conflito=nenhum fora_do_aval=6

### 1. Pouso da porta do laudo [nao verificado]

**Confere.** `HEAD` e `main` apontam para `cbb30a957`, cujo primeiro pai é `cf96c8a8f`. Esse merge tem pais `3a19d37ec` e `6face2de7`. Trouxe `5d445686f` (escrita do laudo), `04d43e5bf` (leitura do recibo só em `laudo_*.md`) e `6face2de7` (escrita só pelo verificador final da própria obra), além do ajuste de diretório de trabalho do selo. O núcleo ficou fora. `cf96c8a8f`, `cbb30a957`, `bin/disjuntor.py:2617–2666`, `bin/tests/test_disjuntor.sh:38`.

### 2. Núcleo fora da `main`

**Confere.** `git merge-base --is-ancestor 4eb886264 cbb30a957` retornou `1`. A base comum é `9fdbeefad94ed6669fd4413072711999e58ab5b3`. O intervalo `cbb30a957..4eb886264`, na ordem do `git log`, contém:

1. `4eb886264` — amplia a leitura dos cabeçalhos, distingue a negativa de aval e documenta os leitores.
2. `8b6b30bdd` — exige o ID inteiro do aval na pergunta registrada pelo wrapper.
3. `9b81e535a` — exige prova da chamada do verificador e registra o resultado do escritor na trilha.
4. `31f51b4c0` — usa o merge como marco, vincula o ID inteiro e introduz o escritor de `confere.rc` com hash do laudo.
5. `66d5bdd95` — ajusta o corte temporal, a leitura do ID e a dispensa em relação a blocos cercados.
6. `48ba5ac9e` — ajusta vínculo, ordenação, ano do carimbo, dispensa e leitura do recibo.
7. `c56889e38` — introduz a trava de conferência em `_censo_nega`.

O núcleo é **a cadeia**, e `4eb886264` é a ponta que contém o resultado acumulado. Seu pai é `8b6b30bdd`. As 21 linhas só de comentário citadas no relato correspondem à comparação com `b601917a4`, que tem o mesmo pai. Em relação ao pai real, `4eb886264` altera quatro arquivos. `4eb886264`, `8b6b30bdd`, `b601917a4`, `app/docs/RELATO.md:1530`.

### 3. Citação no `PROXIMO.md`

**[nao verificado].** `logs/AVAL-CONFERIDO-NO-CENSO-0712-1345/PROXIMO.md` está fora da árvore de `cbb30a957` e seu conteúdo ficou fora do dado raspado. A menção anterior à linha das 19:04 fica sem confirmação. `cbb30a957`, `.gitignore:53`.

### 4. Condição do opus final o9

**Confere pelo registro.** Às 04:32, o9 condicionou a aprovação a `final_o9/selo_censo_3600.rc` com `rc=0`. O RELATO registra a colheita às 05:15, com `rc=0` às 05:12. O conteúdo direto do `.rc` no vivo é [nao verificado]. `app/docs/RELATO.md:1497,1522`, `x_relato_o9.txt:1`.

O rito ainda exige comprovar que um novo opus final gravou o próprio `logs/AVAL-CONFERIDO-NO-CENSO-0712-1345/final/laudo_o9.md` com `APROVA-DIFF` para a árvore de pouso. A porta em `cf96c8a8f` já permite essa escrita. A existência do laudo e do recibo é [nao verificado]. Os menores registrados são incluir `bin/gerar_estado.py:298` e `bin/rc_sem_colher.py:685` no quem-mais-le e calcular o digest da árvore de pouso contra a `main`, com a base explícita, pois o comando usa `HEAD` por padrão. `app/docs/RELATO.md:1522`, `.claude/agents/verificador.md:8`, `bin/disjuntor.py:2444–2447,2462–2474,2649–2662,4255–4256`.

### 5. Escopo do diff acumulado

**Diverge.** O diff `9fdbeefad..4eb886264` altera `bin/disjuntor.py` e `bin/tests/test_censo_antes_da_vaga.sh`. O aval original limita a negativa ao aval mais recente da própria obra, aceita a dispensa literal de Ronald e veda retroagir. O aval das 03:00 também veda tocar o wrapper ou mudar o que o censo nega. `9fdbeefad`, `4eb886264`, `app/docs/PROMPTS.md:3633,3641`.

**DENTRO**

- A trava entra nas vias Agent e Codex, depois de o censo do brief passar e antes de registrar `CENSO APROVADO`. O fluxo usa o ID inteiro da obra para localizar o aval e compara os carimbos válidos. `4eb886264:bin/disjuntor.py:3284–3293,3490–3509,3544–3577,4505–4511`.
- Para o aval exigível, a dispensa com ID e motivo libera a abertura. O recibo verde precisa ter `rc=0` e o hash do `r.md` atual. O escritor `--grava-confere` lê o veredicto, verifica a prova da chamada do Codex verificador no sidecar e na trilha do wrapper, e registra seu próprio resultado em `CONFERE`. O selo cobre os casos de falta de recibo, verde, dispensa e mutantes. `4eb886264:bin/disjuntor.py:3228–3275,3304–3444,4544–4547`, `4eb886264:bin/tests/test_censo_antes_da_vaga.sh:467–498,1464–1555`.
- A negativa de aval tem motivo próprio, entra na contagem de negativas e orienta `ESPERANDO` pelo recibo. Ela fica fora do `PAREI censo` e do cálculo de ociosidade por falta de censo. O diff preserva o wrapper, conforme o aval das 03:00. `4eb886264:bin/disjuntor.py:2904–2911,3513–3533,3561–3570,4280–4286`, `bin/codex_pergunta.sh:669`, `app/docs/PROMPTS.md:3641`.

**FORA**

1. **Marco anterior ao pouso do núcleo.** O código escolhe o merge mais antigo de primeiro pai com a linha `OBRA:` da obra. Essa busca já encontra `cf96c8a8f`, o pouso da porta. Mesmo após um merge do núcleo, um aval incluído entre os dois pousos pode ser cobrado retroativamente. Uma ocorrência concreta no `PROMPTS.md` vivo é [nao verificado]. `cf96c8a8f`, `4eb886264:bin/disjuntor.py:3203–3225,3479–3496`, `4eb886264:bin/tests/test_censo_antes_da_vaga.sh:573–583`.
2. **Negativa sem aval vinculado à obra.** Um cabeçalho exigível sem ID legível bloqueia qualquer obra da fila 1. A leitura falha de `PROMPTS.md` também pode barrar uma obra sem aval próprio, assim como uma falha de Git quando há cabeçalho ilegível no conjunto. `4eb886264:bin/disjuntor.py:3447–3475,3487–3506`, `4eb886264:bin/tests/test_censo_antes_da_vaga.sh:563,617–622`.
3. **Cabeçalho citado vira aval exigível.** Uma linha com a forma de cabeçalho dentro de bloco cercado entra no julgamento, inclusive quando é um exemplo. `4eb886264:bin/disjuntor.py:3278–3281,3459–3461`, `4eb886264:bin/tests/test_censo_antes_da_vaga.sh:500–502`.
4. **Exigência além do aval mais recente.** O código exige todos os empatados e também candidatos de carimbo ilegível, mesmo na presença de um mais recente legível. Um ID fora da forma exigida só passa por dispensa, mesmo que exista recibo. `4eb886264:bin/disjuntor.py:3252–3255,3457–3459,3490–3509`, `4eb886264:bin/tests/test_censo_antes_da_vaga.sh:526–543`.
5. **Restrição de posição da dispensa.** A linha literal de Ronald com ID e motivo é rejeitada se vier antes do cabeçalho do aval. O aval original não impõe essa ordem. `app/docs/PROMPTS.md:3633`, `4eb886264:bin/disjuntor.py:3242–3251`, `4eb886264:bin/tests/test_censo_antes_da_vaga.sh:490–498`.
6. **Citação do rito vira veredicto vermelho.** O escritor grava `rc=1` quando um laudo verde apenas cita a expressão `aval nao confere`. O aval original reserva essa expressão para comunicar uma divergência. `app/docs/PROMPTS.md:3633`, `4eb886264:bin/disjuntor.py:3389–3399,3420–3431`.

### 6. Aplicabilidade

**Sem conflito textual.** A comparação de três árvores entre `9fdbeefad`, `cbb30a957` e `4eb886264` encontrou `bin/disjuntor.py` como único arquivo alterado dos dois lados. O `git merge-file --stdout` nesse arquivo retornou `0`, sem marcadores de conflito. `bin/tests/test_disjuntor.sh` mudou só na `main`, e `bin/tests/test_censo_antes_da_vaga.sh` só no núcleo. `9fdbeefad`, `cbb30a957`, `4eb886264`.

### 7. Trilha da negativa

O arquivo é `logs/sessao/disjuntor.log`. Para um `confere.rc` ausente, a linha tem este formato:

```text
AAAA-MM-DD HH:MM:SS NEGOU DISJUNTOR CENSO: construtor de <OBRA> sem AVAL CONFERIDO fechado (aval nao conferido <ID>: logs/avais/<ID>/confere.rc ausente) -- <via>: lance a conferencia do aval ...
```

Agent e wrapper registram o evento `NEGOU`. A trilha normaliza os espaços e limita o detalhe a 300 caracteres. O selo contém o caso que verifica essa negativa. Uma ocorrência real após deploy é [nao verificado]. `4eb886264:bin/disjuntor.py:138,219–225,2911,3256–3260,3561–3570,4081–4087,4505–4511`, `4eb886264:bin/tests/test_censo_antes_da_vaga.sh:737–745`.

## 10/12 19:07 · sessao 33cea2d9ad61 · TOLERANCIA-SEM-LEITOR · construtor · origem=Code

RESUMO: c3 sem SHA | grupos_c curados 0/14 | a ajustados 0/14 | testes locais [nao verificado] [nao verificado]

**PAREI no grupo 12.** A linha **2296** de `ponto/motor_calculo_v2.py`, fora das linhas tocadas por c1/c2, consulta os marcos da célula com `e.date()`. Essa leitura ocorre antes da consulta à tolerância na linha 2361. Corrigir só a linha 2361 ainda permite que os marcos venham de um dia e a tolerância de outro. [Leitura dos marcos](ponto/motor_calculo_v2.py:2296) · [Consulta à tolerância](ponto/motor_calculo_v2.py:2361)

O cálculo mensal já entrega o dia resolvido em `dia_jornada`. A cura na origem precisa repassar esse argumento nas linhas **3601** e **3859**, recebê-lo na assinatura da linha **2255** e usá-lo na leitura da célula. Essas linhas também exigem ampliação do aval. [Dia entregue pelo cálculo mensal](ponto/motor_calculo_v2.py:2740) · [Comercial](ponto/motor_calculo_v2.py:3601) · [12x36](ponto/motor_calculo_v2.py:3859) · [Assinatura](ponto/motor_calculo_v2.py:2255)

A parada ocorreu antes de qualquer edição. Testes dos 16 grupos, Ruff e RED-CERTO ficaram pendentes. [nao verificado] [nao verificado]

## 10/12 19:07 · sessao 329230f29e5d · - · - · origem=Ronald (tmux)

**Item 5.** O diff `9fdbeefad..4eb886264` altera `bin/disjuntor.py` e `bin/tests/test_censo_antes_da_vaga.sh`. O wrapper e o hook de Stop estão fora do diff líquido. [9fdbeefad, 4eb886264]

- **DENTRO.** A checagem adicional roda para construtor da fila 1 após o brief passar. O juiz procura o aval vinculado por ID inteiro, verifica o recibo `rc=0` e o SHA-256 do `r.md` vivo ou aceita a dispensa literal de Ronald, com motivo e fora de um bloco de código. O escritor `--grava-confere` registra o veredito, vincula o verde à chamada do Codex verificador e audita o resultado em `CONFERE`. A nova recusa orienta aguardar o arquivo, entra no contador de negativas do censo e segue sem abrir intervalo de ociosidade ou escrever `PAREI censo`. [4eb886264:bin/disjuntor.py:3228–3293,3304–3444,3513–3533,3544–3582,4280–4286,4544–4547]
- **FORA, 1.** A vigência se ancora em `cf96c8a8f`, o merge da porta do laudo. Ele é o merge mais antigo com a linha `OBRA:` exata. Avais acrescentados entre a porta e o efetivo pouso do núcleo podem ser cobrados retroativamente. [cf96c8a8f, 4eb886264:bin/disjuntor.py:3203–3225,3479–3496]
- **FORA, 2.** Linha pós-marco com `aval Ronald:` cuja leitura não extrai ID pode negar toda obra da fila, inclusive uma obra sem aval próprio. Falha de leitura do PROMPTS também nega sem estabelecer vínculo com um aval. [4eb886264:bin/disjuntor.py:3447–3475,3487–3506, 4eb886264:bin/tests/test_censo_antes_da_vaga.sh:560–563]
- **FORA, 3.** A seleção exige todos os carimbos empatados e também os candidatos com carimbo ilegível, incluindo um aval anterior. Para ID fora do formato obrigatório, o arquivo de confirmação sequer é consultado e só a dispensa libera. [4eb886264:bin/disjuntor.py:3252–3255,3457–3459,3490–3509, 4eb886264:bin/tests/test_censo_antes_da_vaga.sh:523–543]

**Item 7.** `logs/sessao/disjuntor.log`. Para um aval de ID e data válidos sem recibo, a linha começa com `YYYY-MM-DD HH:MM:SS NEGOU DISJUNTOR CENSO: construtor de <OBRA> sem AVAL CONFERIDO fechado (aval nao conferido <ID>: logs/avais/<ID>/confere.rc ausente) -- <via>: lance a conferencia do aval`. As duas vias escrevem `NEGOU`, com espaços normalizados e detalhe limitado a 300 caracteres. Ocorrência real em produção [nao verificado]. [4eb886264:bin/disjuntor.py:138,219–225,2911,3256–3260,3560–3570,4081–4087,4505–4511]

## 10/12 19:07 · sessao e07b2862d670 · - · - · origem=Ronald (tmux)

1. **Confere.** `HEAD` e `main` apontam para `cbb30a957`, cujo primeiro pai é `cf96c8a8f`. Os pais de `cf96c8a8f` são `3a19d37ec` e `6face2de7`. O histórico do segundo pai traz `5d445686f`, `04d43e5bf` e `6face2de7`. O merge inclui a porta do laudo e o ajuste do CWD no selo do disjuntor. A ancestralidade da ponta do núcleo para o merge retorna 1. (`cf96c8a8f`, `bin/tests/test_disjuntor.sh:38`, `bin/tests/test_disjuntor.sh:1844`.)

2. **Confere.** `4eb886264 → cbb30a957` retorna 1. Base comum `9fdbeefad`. `git log cbb30a957..4eb886264` lista `4eb886264`, `8b6b30bdd`, `9b81e535a`, `31f51b4c0`, `66d5bdd95`, `48ba5ac9e`, `c56889e38`. A cadeia inteira constitui o núcleo, e `4eb886264` é sua ponta. `b601917a4` e `4eb886264` têm o mesmo pai `8b6b30bdd`. O diff entre os dois tem só 21 linhas de comentário, conforme `app/docs/RELATO.md:1530`.

3. O `PROXIMO.md` da obra não veio no dado raspado nem na cópia. Conteúdo anterior à linha das 19:04 [nao verificado]. (`.gitignore:53`.)

5. O primeiro merge de primeiro pai com `OBRA: AVAL-CONFERIDO-NO-CENSO-0712-1345` é `cf96c8a8f`, da porta do laudo. A ponta do núcleo usa esse primeiro merge como âncora, inclusive depois de um posterior. Assim, pode exigir aval anterior à entrada da própria trava. Também bloqueia obra sem aval próprio por cabeçalho alheio sem ID legível. (`4eb886264:bin/disjuntor.py:3203–3225`, `4eb886264:bin/disjuntor.py:3447–3509`, `4eb886264:bin/tests/test_censo_antes_da_vaga.sh:563`, `4eb886264:bin/tests/test_censo_antes_da_vaga.sh:581–583`.)

6. A variante somente leitura `git merge-tree 9fdbeefad cbb30a957 4eb886264` mostrou os dois lados alterando `bin/disjuntor.py`, sem marcadores de conflito. `bin/tests/test_disjuntor.sh` muda somente do lado do main. (`9fdbeefad`, `cbb30a957`, `4eb886264`.)

7. `logs/sessao/disjuntor.log`, linha `AAAA-MM-DD HH:MM:SS NEGOU DISJUNTOR CENSO: construtor de <OBRA> sem AVAL CONFERIDO fechado (<motivo>) -- <via>: ...`. O detalhe tem espaços compactados e limite de 300 caracteres. Produção [nao verificado]. (`4eb886264:bin/disjuntor.py:138`, `4eb886264:bin/disjuntor.py:219`, `4eb886264:bin/disjuntor.py:2911`, `4eb886264:bin/disjuntor.py:3563`, `4eb886264:bin/disjuntor.py:4084`, `4eb886264:bin/disjuntor.py:4507`.)

## 10/12 19:07 · sessao b4cffb33f58b · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: A=40 B=2 C=3 D=6

Conferi **46 pares completos**. O texto termina no meio de `col87 × 07/12`, na linha 21 do segundo JSONL. Esse par e os quatro seguintes entram em D por falta de dados. A lista nominal dos 20 A da c37 também não veio no trecho recebido, então a conferência abaixo usa os pares da c38, e a correspondência com os rótulos anteriores fica [nao verificado]. `x_comparar_c38_a.jsonl:1–26`, `x_comparar_c38_b.jsonl:1–21`.

### Regra usada

- **Previsto líquido** é o tempo entre os marcos do dia do turno, menos a pausa contratual válida. **Trabalhado real** é a soma dos trechos trabalhados pelas batidas, inclusive os minutos que a janela de HE exclui do pagamento como extra. Com pausa batida, vale o intervalo efetivamente registrado. Com duas batidas que fecham um único turno elegível e pausa pré-assinalada, deduz-se a pausa contratual uma vez. O art. 71 rege o piso e a supressão do intervalo. A regra do contrato rege a pausa pré-assinalada. `app/escala/utils.py:2353–2372`, `app/escala/models.py:6–21`, `app/docs/LEIS.md:79–80`, `app/ponto/motor_calculo_v2.py:2117–2177`, `app/ponto/motor_calculo_v2.py:2208–2222`.
- **Pontualidade** usa a tolerância de **5 min por marcação e 10 min no dia**, o piso do art. 58 § 1º e os valores documentados para a CCT dos vigilantes na cópia. Ultrapassado o limite, conta a variação integral. A L-093 limita o desconto a `máx(0, previsto líquido − trabalhado real)`, depois de apuradas as pontas. A cláusula 38-d usa hora de 60 min no 12×36, inclusive noturno. A cópia ainda julga as pontas com **10 min fixos** e sem aplicar ali um limite diário. A sonda não traz os campos do sindicato por vínculo, portanto eventual valor individual diferente fica [nao verificado]. `app/docs/PROMPTS.md:3635`, `app/docs/RELATO-ARQUIVO.md:49488`, `app/ponto/tests/test_o280_bateria_da_lei.py:3387–3395`, `app/core/regua_cct.py:127–139`, `app/ponto/motor_calculo_v2.py:2395–2399`, `app/ponto/motor_calculo_v2.py:1332–1358`.

### Classificação por causa

| Classe | Pares | Causa e memória de cálculo |
|---|---:|---|
| **A** | **10** | **A pausa pré-assinalada passa a sair do trabalhado.** Em `col1061 × 27/11`, `E 12:54:55 → S 21:02:41` dá 487,7704 min. Menos 60 min de pausa, dá 427,7704. O previsto é 440, o atraso bruto é 114,92 e a L-093 limita o desconto a **12,23 min**, valor do depois. O antes dava **0**. Pares em `x_comparar_c38_a.jsonl:2,5,6,8` e `x_comparar_c38_b.jsonl:2,3,5,6,9,10`. Causa em `app/ponto/motor_calculo_v2.py:2213–2217`, `app/ponto/motor_calculo_v2.py:3201–3205` e `app/ponto/motor_calculo_v2.py:3671–3675`. |
| **A** | **2** | **A pontualidade passa a usar o dia de início do turno.** Em `col601 × 22/11`, a entrada às `00:25:25` de 23/11 compara com `23:00` de 22/11. O atraso bruto é 85,43 min. Com a pausa batida, o trabalhado é 575,2713 e `660 − 575,2713` dá **84,73 min**. Antes **0**, depois **84,73**. Em `col857 × 28/11`, a mesma mudança de data, somada à dedução da pausa pré-assinalada, dá `540 − (363,2808 − 60)` = **236,72 min**. Antes **0**, depois **236,72**. `x_comparar_c38_a.jsonl:26`, `x_comparar_c38_b.jsonl:4`, `app/ponto/motor_calculo_v2.py:1045–1060`, `app/ponto/motor_calculo_v2.py:2441–2445`, `app/ponto/motor_calculo_v2.py:2577–2592`. |
| **A** | **19** | **A pausa contratual de 60 min passa a sair do previsto.** São 17 dias de `col522` e dois de `col865`. Em `col522 × 24/11`, a pausa batida de 65,4638 min já deixa 414,5429 min reais, contando o trecho anterior à janela de HE. O previsto correto é `480 − 60 = 420`. A antecipação bruta de 14,92 fica limitada a **5,46 min**. Antes **14,92**, depois **5,46**. `x_comparar_c38_a.jsonl:9–25`, `x_comparar_c38_b.jsonl:7–8`, `app/escala/utils.py:2353–2372`, `app/ponto/motor_calculo_v2.py:1345–1358`. |
| **A** | **9** | **A pausa contratual de 70 min passa a sair do previsto de `col87`.** Em 04/12, a soma dos dois trechos `E→S` dá 419,9022 min. O vão entre eles já está fora dessa soma. O previsto correto é `500 − 70 = 430`, o que limita a antecipação a **10,10 min**. Antes **80,10**, depois **10,10**. Em 05/12, vale **39,06 min**. Nos outros sete pares do grupo, o trabalhado cobre os 430 min e o desconto é **0**. `x_comparar_c38_b.jsonl:11–17,19–20`, `app/ponto/juiz_batida.py:154–175`, `app/escala/utils.py:2353–2372`, `app/ponto/motor_calculo_v2.py:1345–1358`. |
| **B** | **2** | **O depois transforma a volta da pausa em entrada atrasada de um dia em aberto.** Em `col218 × 21/11`, o cadastro é `21:00–05:00`, com pausa `02:00–03:00`. Há `S 02:22 → E 03:22 → S 05:00`, com **98,22 min** de trabalho comprovado no trecho final. A regra mantém o dia em aberto e o desconto de pontualidade fica em **0 enquanto estiver em aberto**, como no antes. O depois aplica `420 − 98,22` e cobra **321,78 min**. Em 30/11, o mesmo erro cobra **328,99 min** sobre 91,01 min comprovados. A mudança de data produz o atraso bruto, e a guarda do teto vê apenas o período fechado. `x_comparar_c38_a.jsonl:3–4`, `app/ponto/tests/test_saida_orfa_dia_em_aberto.py:2–9`, `app/ponto/motor_calculo_v2.py:2441–2445`, `app/ponto/motor_calculo_v2.py:1247–1275`. |
| **C** | **3** | **O antes omite a pausa e o depois ainda perdoa a ponta de saída.** Em `col1031 × 27/11`, `703,2531 − 60 = 643,2531` min trabalhados. A entrada atrasou 11,6188 min e a saída antecipou 5,1282. As duas pontas passam de 5 e o dia passa de 10. A L-093 dá **16,75 min**, contra **0** antes e **11,62** depois. Em `col416 × 22/11`, a mesma conta dá **36,43**, contra **0 / 28,92**. Em `col788 × 24/11`, os desvios de 16,8166 e 3,9967 min somam **20,81 min** pelo limite diário, contra **0 / 16,82**. `x_comparar_c38_a.jsonl:1,7`, `x_comparar_c38_b.jsonl:1`, `app/ponto/motor_calculo_v2.py:2395–2399`, `app/ponto/motor_calculo_v2.py:1348–1358`, `app/ponto/tests/test_o280_bateria_da_lei.py:3387–3395`. |
| **D** | **1** | **O papel da primeira entrada está em aberto.** Em `col87 × 02/12`, há `E 11:08 → E 14:34 → S 19:20`. Os dois lados usaram apenas o último `E→S`, de 285,8409 min. Nesse cenário, `430 − 285,8409` dá teto de **144,1591 min**, e o depois entrega **144,15** nas duas rubricas somadas, contra **214,16** antes. Se a primeira `E` é válida e ficou sem saída, o dia exige tratamento de jornada em aberto. Falta a ata ou a decisão sobre essa batida [nao verificado]. `x_comparar_c38_b.jsonl:18`, `app/ponto/turnos.py:1410–1415`, `app/ponto/turnos.py:1435–1453`, `app/ponto/motor_calculo_v2.py:1272–1285`. |
| **D** | **5** | **Anexo truncado.** Em `col87 × 07/12`, os dois trechos `E→S` somam **434,7948 min**. Se valerem os mesmos **430 min** líquidos dos demais dias desse vínculo, a L-093 dá **0**. Faltam o previsto do próprio dia e o resultado final do depois para confirmar o lado. Dos quatro pares seguintes faltam as linhas completas [nao verificado]. `x_comparar_c38_b.jsonl:21`, `app/ponto/motor_calculo_v2.py:1332–1358`. |

## 10/12 19:06 · sessao 81f1dc187ffe · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: DIVERGE logs/CONTRAPROVA-COMP11/ ausente na cópia; presença no vivo [nao verificado]

## 10/12 19:06 · sessao bee7b618cd2f · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: bug=0 cadastro=0 unidade=0 igual=0 nao_sei=5

| Caso | Hasner pós-pouso, apuração | Domínio 03/12 | Delta pós − Domínio | TXT `0025` da sonda | Classe da diferença | [nao verificado]
|---|---:|---:|---:|---|---|
| 1 | 112,29 h | 109,76 h | **+2,53 h** | `SEM_LINHA` | `nao_sei` [nao verificado]. `x_planilha.txt:3`, `x_saida_sonda_noturno.txt:37-40` |
| 2 | 105,00 h | 0,00 h | **+105,00 h** | 105,00 h | `nao_sei` [nao verificado]. `x_planilha.txt:4`, `x_saida_sonda_noturno.txt:75-78` |
| 3 | [nao verificado] | 102,90 h | [nao verificado] | [nao verificado] | `nao_sei`, `SEM_PAR`. `x_planilha.txt:5`, `x_saida_sonda_noturno.txt:79` |
| 4 | 0,00 h | 96,00 h | **−96,00 h** | `SEM_LINHA` | `nao_sei` [nao verificado]. `x_planilha.txt:6`, `x_saida_sonda_noturno.txt:114-117` |
| 5 | 81,44 h | 0,00 h | **+81,44 h** | 81,44 h | `nao_sei` [nao verificado]. `x_planilha.txt:7`, `x_saida_sonda_noturno.txt:152-155` |

A planilha informa horas decimais e deixa em aberto a janela efetiva do Domínio. A origem dos lançamentos e a memória diária do Domínio estão [nao verificado]. Os deltas acima comparam a apuração da sonda com os números da planilha. `x_planilha.txt:14-19`, `x_planilha.txt:39-45`

**Regra aplicada.** No regime CLT, o motor conta o trabalho entre 22h e 05h, desconta a pausa julgada e divide os minutos por 52,5. Aplica a prorrogação da Súmula 60, II, fora do 12x36. Para o 12x36 em CLT declarada, aplica o art. 59-A e encerra às 05h. No 12x36 sob a CCT de Londrina, a cláusula 38-d mantém o adicional com hora de 60 min, e o sistema aplica a cláusula 10 com janela até as 05h. O enquadramento vem de `Empresa.regime_trabalhista` e, quando aplicável, de `AplicacaoConvencao` vigente. `app/ponto/motor_calculo_v2.py:44-46`, `app/ponto/motor_calculo_v2.py:1089-1112`, `app/core/regua_cct.py:153-182`, `app/core/regua_cct.py:352-379`, `.claude/skills/cct-vigilantes-londrina/SKILL.md:14-35`

1. **Caso 1.** Em 20/11, as pontas de 19h a 07h cobrem toda a janela 22h–05h. O motor contou 360 min líquidos, equivalentes a **6,8571 h** reduzidas. A escala descreve pausa de 01h a 02h. O intervalo efetivamente julgado está [nao verificado]. Em 16/11, os dois pares exibidos deixam 56min36s entre eles. Se esse vão foi pausa, o dia vale **6,9219 h**. A memória trouxe **8,0000 h**. A obra `MOTOR-LE-O-TURNO` cobre divergências entre o pareamento exibido e o motor. A incidência nesse dia e sua relação com o delta mensal estão [nao verificado]. O total em horas de relógio seria **98,25 h**, conversão que também difere de 109,76 h. `x_saida_sonda_noturno.txt:32-38`, `app/ponto/motor_calculo_v2.py:1089-1112`, `app/docs/BACKLOG.md:2510`
2. **Caso 2.** Em 22/10, o turno exibido de 18:01:18 a 06:00:49 cobre 22h–05h. A memória contou **420 ÷ 60 = 7,00 h**, o mesmo valor nos 15 dias com apuração positiva. A descrição da escala menciona intrajornada. O horário e o gozo efetivo da pausa estão [nao verificado]. A CCT mantém a rubrica, e a sonda encontrou **105,00 h** no TXT. A origem do zero no Domínio está [nao verificado]. `x_saida_sonda_noturno.txt:44-78`, `.claude/skills/cct-vigilantes-londrina/SKILL.md:25-35`
3. **Caso 3.** `SEM_PAR` significa que o hash do nome completo normalizado encontrou zero candidatos ou um único candidato em outra empresa. Múltiplos candidatos sairiam como `AMBIGUO`. Falta confirmar um par único na empresa esperada por nome completo ou CPF. Qual condição ocorreu está [nao verificado]. A sonda encerrou o caso antes da apuração, do TXT e da consulta histórica. `x_saida_sonda_noturno.txt:79`, `x_sonda_c1_r.md:47-62`, `x_sonda_c1_r.md:268-302`, `CLAUDE.md:122`
4. **Caso 4.** Há vínculo com escala 12x36 de 19h a 07h e pausa prevista de 01h a 02h. A sonda exibiu entrada e saída vazias nos **31 dias**, com apuração de **0,00 h**. Um plantão cumprido conforme essa escala valeria **(420 − 60) ÷ 60 = 6,00 h** pela CCT. As 96 h equivalem aritmeticamente a 16 desses plantões. A existência desses plantões, a situação das batidas brutas e outro vínculo que explique o lançamento estão [nao verificado]. `x_saida_sonda_noturno.txt:80-117`, `app/ponto/turnos.py:1862-1877`, `app/ponto/turnos.py:2999-3031`, `.claude/skills/cct-vigilantes-londrina/SKILL.md:25-35`
5. **Caso 5.** O cadastro exibido é intermitente em CLT. Em 20/11, a entrada às 17:25:04 e a saída às 06:32:42 dão **512,70 min** desde as 22h, incluindo a prorrogação. A memória contou **512,700083 ÷ 52,5 = 9,765716 h**. Os oito dias positivos somaram **81,44 h**, também presentes no TXT. A origem do zero no Domínio está [nao verificado]. `x_saida_sonda_noturno.txt:118-155`, `app/core/regua_cct.py:153-182`, `app/ponto/motor_calculo_v2.py:82-118`

**Por que o caso 1 ficou sem linha.** O `SEM_LINHA` sem `motivo=` sai após o classificador devolver `entra`, a montagem rodar e a busca pelo registro `10` da competência `202611`, rubrica `0025`, voltar vazia. Como `adicional_noturno` recebeu 112,29 h, os pontos que podem explicar a ausência são o status do mensal fora de `aberto`/`aprovado` ou o mapeamento ativo de `adicional_noturno` ausente ou apontando para outro código. O caso 5 mostra que `0025` saiu na mesma empresa, mas a sonda imprime código e valor, sem identificar o evento de origem. O status individual, o mapeamento efetivo e a causa exata estão [nao verificado]. O BACKLOG registra o filtro de status em `RC1-6-EXPORT-FILTRO-NO-JUIZ`. Sua incidência no caso está [nao verificado]. `x_sonda_c1_r.md:220-253`, `x_saida_sonda_noturno.txt:38-39`, `x_saida_sonda_noturno.txt:118`, `x_saida_sonda_noturno.txt:153-154`, `app/folha/export.py:453-462`, `app/folha/export.py:792-843`, `app/folha/export.py:1100-1107`, `app/docs/BACKLOG.md:800`

**O que significa `SEM_EXPORTACAO_REGISTRADA`.** Nos casos **1, 2, 4 e 5**, a consulta retornou zero registros de `ExportacaoDominio` para a empresa, a competência 11/2026 e a data de geração exata de 03/12. No caso 3, a consulta foi pulada. O corte de 03/12 da planilha vem do CSV de conciliação. A origem anterior dos valores Hasner nesse CSV e a existência de TXT gerado em outra data estão [nao verificado]. O registro `10` usa matrícula, portanto sozinho também deixa o valor histórico individual [nao verificado] sob a chave exigida. `x_planilha.txt:39`, `x_saida_sonda_noturno.txt:40`, `x_saida_sonda_noturno.txt:78-80`, `x_saida_sonda_noturno.txt:117`, `x_saida_sonda_noturno.txt:155`, `x_sonda_c1_r.md:256-265`, `app/folha/models.py:75-86`, `app/folha/export.py:246-252`, `CLAUDE.md:122`

Hash Git da cópia [nao verificado].

_11468 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
