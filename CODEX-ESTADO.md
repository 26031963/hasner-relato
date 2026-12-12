# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 08:46** · publicado em **12/12/2026 08:47** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 08:46 · sessao eea282e51429 · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde 0 | proximo: construir c5 na copia e pousar depois do comboio | onde: app/ponto/motor_calculo_v2.py:2836

**Veredito: CONFERE — item (4) do BLOCO-CONFERIDO-1012-2110.** O novo aval manda retirar expressamente o default civil que motivou a divergência anterior. A correção é possível com os juízes existentes. `x_aval.txt:1` · `x_confere_c5_r.md:3` · `app/ponto/motor_calculo_v2.py:2249–2250,2801–2806,2836`

## 1. Repasse de `_d_a`

**Sim, sem nova derivação.**

- O motor publica `data_jornada` por período. `app/ponto/motor_calculo_v2.py:2740–2742`
- Os abertos são agrupados pelo dia publicado. O laço recebe `_d_a`, descarta `None` e seleciona exclusivamente turnos do juiz com `t.data_turno == _d_a`. `app/ponto/motor_calculo_v2.py:2795–2806`
- Os pares creditados saem desses turnos, mas a chamada omite o argumento disponível. `app/ponto/motor_calculo_v2.py:2817–2836`
- Todas as implementações pertinentes já aceitam `dia_jornada`. `app/ponto/motor_calculo_v2.py:3018,3042,3186,3501,3834,3848`

A chamada de `:2836` pode receber diretamente `dia_jornada=_d_a`. `app/ponto/motor_calculo_v2.py:2801–2806,2836`

## 2. Fallback civil e ausência do dia

O trecho vivo é este. `app/ponto/motor_calculo_v2.py:2249–2250`

```python
dia = dia_jornada or (getattr(self, '_dia_turno_juiz_calc', None) or {}).get(localizar(entrada))
tolerancia = tolerancia_no_motor(self, dia or localizar(referencia).date())
```

A linha 2249 consulta o argumento ou o mapa do juiz. **O default proibido está na linha 2250**, em `or localizar(referencia).date()`. `app/ponto/motor_calculo_v2.py:2244–2250`

### O que sobra retirando exclusivamente esse default

| Condição | Comportamento resultante | Evidência |
|---|---|---|
| Dia ausente, tolerância não fornecida, regime CCT | **Erro visível (`TypeError`)**. `regua_para` exige `date` e rejeita `None`. | `app/ponto/tolerancia.py:24–30` · `app/core/regua_cct.py:318–321,401–405` |
| Dia ausente, tolerância não fornecida, regime diferente de CCT ou sem colaborador | O próprio juiz seleciona `REGUA_LEGAL`. A pontualidade continua sendo calculada e pode haver desconto. | `app/core/regua_cct.py:401–411` · `app/ponto/motor_calculo_v2.py:2251–2253` |
| Tolerância já fornecida | A consulta de `:2250` é dispensada. | `app/ponto/motor_calculo_v2.py:2247–2253` |
| L-084 acionada ou ausência completa de referência | Retorno antecipado `(0.0, 0.0)`, independentemente da retirada do fallback. | `app/ponto/motor_calculo_v2.py:2226–2246` |

**Coerente sem lei nova:** preservar essas respostas existentes e deixar a ausência chegar ao juiz competente. Criar um retorno genérico de desconto zero por falta de dia introduziria uma decisão que o aval não concedeu. O próprio calculador já distingue ausência de decisão de valor zero. `x_aval.txt:1` · `app/core/regua_cct.py:318–321,401–411` · `app/ponto/calculador/regras.py:963–983`

### Censo completo dos chamadores

Foram identificadas três chamadas diretas de produção e duas chamadas diretas em testes, além do espião de teste. `app/ponto/motor_calculo_v2.py:2466,3370` · `app/ponto/calculador/regras.py:276` · `app/ponto/tests/test_l084_acusa_com_dia.py:27,37` · `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:50–55`

| Chamador | Passa o dia julgado? | Passa tolerância? |
|---|---|---|
| `_julgar_pontualidade` — `app/ponto/motor_calculo_v2.py:2466–2467` | **Não.** Recupera o dia anteriormente por uma via que admite data civil. `app/ponto/motor_calculo_v2.py:1038–1040,2361–2365` | Sim |
| `MotorTurnoPartido.calcular_mes`, Zona 5 — `app/ponto/motor_calculo_v2.py:3370–3372` | **Sim**, `dia_jornada=dia`, pelo mapa publicado. `app/ponto/motor_calculo_v2.py:3238,3247–3249,3316–3319` | Sim |
| `pontualidade_do_dia` — `app/ponto/calculador/regras.py:276–279` | **Sim**, `dia_jornada=dia`. Empresta diretamente o método do motor. `app/ponto/calculador/regras.py:114,177,223` | Sim |
| Teste L-084 — `app/ponto/tests/test_l084_acusa_com_dia.py:25–27` | Sem argumento explícito, com mapa do juiz preenchido. | Não |
| Teste de uma ponta distante — `app/ponto/tests/test_l084_acusa_com_dia.py:35–37` | Sem argumento explícito, com mapa do juiz preenchido. | Não |
| Espião do 12x36 — `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:50–56` | Apenas encaminha `*a, **k` ao método original. | Encaminha |

**Consequência importante:** retirar somente o fallback de `:2250` não corrige a alimentação dos três chamadores de produção, pois todos já entregam a tolerância calculada. O ponto efetivo de correção da pontualidade está também em `:2361–2365`. `app/ponto/motor_calculo_v2.py:2247–2250,2361–2365,2466–2467,3364–3372` · `app/ponto/calculador/regras.py:223,276–279`

## 3. Contradições com o aval

**Nenhuma contradição impeditiva identificada no item (4).** Há três cuidados para o construtor cumprir integralmente os Proibidos. `x_aval.txt:1`

1. **A ausência da chave ainda pode virar data civil antes da tolerância.** Isso ocorre no adaptador `:1040` e na publicação mensal `:2661`. O segundo elemento da tupla do adaptador já distingue a resposta efetiva do juiz. `app/ponto/motor_calculo_v2.py:1025–1040,2661–2689`
2. **O relato L-084 ignora o dia explícito.** A linha 2235 relê exclusivamente o mapa pela entrada, inclusive quando o Partido já entregou `dia_jornada`. `app/ponto/motor_calculo_v2.py:2230–2235,3370–3372`
3. **Os avulsos existem.** Os testes do Comercial e do 12x36 chamam `calcular_periodo` sem dia explícito. Devem ser considerados na verificação da correção, sem introduzir default civil para satisfazê-los. `app/ponto/tests/test_o271_pontualidade_no_comercial.py:54–69` · `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:41–75`

## 4. Arquivos e linhas para o construtor

### Produção — `app/ponto/motor_calculo_v2.py`

| Linhas | Intervenção |
|---|---|
| `app/ponto/motor_calculo_v2.py:1038–1040,2661–2689` | Preservar a distinção entre dia julgado e ausência de resposta, sem introduzir default civil no caminho corrigido. |
| `app/ponto/motor_calculo_v2.py:2235` | Consumir o dia julgado no relato L-084. |
| `app/ponto/motor_calculo_v2.py:2249–2250` | Retirar o fallback civil. |
| `app/ponto/motor_calculo_v2.py:2255,3601,3859` | Transportar `dia_jornada` pelos dois chamadores de `_julgar_pontualidade`. |
| `app/ponto/motor_calculo_v2.py:2296,2335–2337,2361–2365` | Usar o dia julgado na célula, no marco de entrada e na tolerância. |
| `app/ponto/motor_calculo_v2.py:2433–2458` | Ancorar a saída no dia julgado, reutilizando a autoridade existente de cruzamento. `app/ponto/janela_he.py:41–61` |
| `app/ponto/motor_calculo_v2.py:2461–2467` | Entregar o mesmo dia às pontas e a `aplicar_tolerancia`. |
| `app/ponto/motor_calculo_v2.py:2836` | Passar `dia_jornada=_d_a`. |

### Testes indicados para cobertura [nao verificado]

- `app/ponto/tests/test_tolerancia_pelo_cadastro.py:17–75` — CCT, ausência de dia e jornada que cruza.
- `app/ponto/tests/test_l084_acusa_com_dia.py:22–39` — precedência do dia julgado no relato.
- `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:47–75` — repasse e avulsos.
- `app/ponto/tests/test_o271_pontualidade_no_comercial.py:54–76` — repasse no Comercial.

Não identifiquei necessidade de alterar os juízes de tolerância ou criar constante para cumprir o item (4). `app/ponto/tolerancia.py:24–30` · `app/core/regua_cct.py:401–411` · `x_aval.txt:1`

O pouso continua condicionado ao fim do comboio. Estado efetivo do comboio, resultado da suíte, impacto em produção e integridade da competência guardada após a futura alteração [nao verificado]. `x_aval.txt:1` · `x_confere_c5_x_leis.txt:5` [nao verificado]

**VEREDITO FINAL: CONFERE — item (4), sem bloqueio de lei.** `x_aval.txt:1` · `app/ponto/motor_calculo_v2.py:2249–2250,2801–2806,2836`

## 12/12 08:44 · sessao 08b01e95b14a · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | proximo: voltar ao chat pelo item (4) | onde: app/ponto/motor_calculo_v2.py:2249-2250

**Veredito: DIVERGE no item (4).** Não gravei nem alterei `r.md`: a regra da tarefa é somente leitura.

1. O laço obtém `_d_a` como dia julgado e seleciona com ele os turnos do juiz (`app/ponto/motor_calculo_v2.py:2801-2805`). Mas a chamada em `:2836` não passa esse dia. Embora `calcular_periodo` aceite `dia_jornada` (`app/ponto/motor_calculo_v2.py:3501`), o argumento é omitido nessa chamada. Portanto, o aval diz que recebe o dia; o vivo não confirma isso (`x_aval.txt:1`; `app/ponto/motor_calculo_v2.py:2801-2805,2836,3501`).

2. O fallback civil está em `aplicar_tolerancia`: se `dia_jornada` e a consulta ao mapa do juiz não fornecerem dia, usa `localizar(referencia).date()` (`app/ponto/motor_calculo_v2.py:2247-2250`). Retirá-lo sem tratar o dia ausente faria `tolerancia_no_motor` receber `None`; para vínculo CCT, `regua_para` exige um `date` e levanta `TypeError`. Isso seria erro visível, não ausência silenciosa de desconto (`app/ponto/tolerancia.py:24-30`; `app/core/regua_cct.py:318-321`). O aval proíbe o default fora do juiz; **o modo coerente sem inventar regra nova é falhar explicitamente quando falta o dia julgado**, em vez de escolher data civil (`x_aval.txt:1`; `app/core/regua_cct.py:318-321`).

   Chamadas diretas no motor:

   - `:2466-2467`, dentro de `_julgar_pontualidade`: passa uma tolerância já calculada, mas omite `dia_jornada`. O método obtém `dia_pontualidade` do juiz antes disso (`:2361-2362`), então o dia já existe e poderia ser encaminhado (`app/ponto/motor_calculo_v2.py:2361-2362,2461-2467`).
   - `:3370-3372`: passa `dia_jornada=dia`, já associado ao período pelo cálculo (`app/ponto/motor_calculo_v2.py:3364-3372`).

   Há também uma chamada através de `_ctx` no calculador, que passa `dia_jornada=dia`; é uma terceira ocorrência no código da cópia, fora do motor (`app/ponto/calculador/regras.py:276-279`). No fluxo do aberto, a chamada a `calcular_periodo` em `:2836` também omite o dia, apesar de `_d_a` estar disponível (`app/ponto/motor_calculo_v2.py:2801,2836`).

3. Contradições com o aval relevantes ao item (4): além de `:2836` não repassar `_d_a`, o fallback civil continua presente em `:2250`. Ambos divergem da regra expressa no aval (`x_aval.txt:1`; `app/ponto/motor_calculo_v2.py:2247-2250,2836`). As outras partes do aval não foram conferidas contra o vivo (`[nao verificado]`).

## 12/12 08:43 · sessao 25a741fb2371 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | bloqueia 1 | proximo: voltar ao chat pelo default civil | onde: app/ponto/motor_calculo_v2.py:2250

**Veredito: DIVERGE no item (4).** O aval fornecido proíbe default fora do juiz e determina retirar o fallback para data civil; o vivo ainda o contém em [motor_calculo_v2.py:2249](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2249) e [motor_calculo_v2.py:2250](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2250). O literal do aval foi fornecido no enunciado; arquivo local do anexo [nao verificado].

1. **Repasse em `:2836`: sim.** `_d_a` já está disponível no laço, os dias `None` são ignorados e os turnos são selecionados por `t.data_turno == _d_a`; a chamada pode receber `dia_jornada=_d_a` sem nova derivação. [motor_calculo_v2.py:2801](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2801) · [motor_calculo_v2.py:2836](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2836) · [motor_calculo_v2.py:3018](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:3018). O dia publicado pode, porém, já ter recebido fallback civil quando falta chave no mapa; portanto, sua origem no juiz não está garantida em todos os casos. [motor_calculo_v2.py:2661](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2661)

2. **Retirar só a expressão civil não define um comportamento único de ausência.** Se `dia` for `None` e não houver tolerância fornecida, `tolerancia_no_motor` repassa `None`; para regime CCT, `regua_para` lança `TypeError` visível. Para outros regimes, a função usa `REGUA_LEGAL` e pode calcular desconto. Se já houver `tolerancia`, esse trecho nem é executado; a L-084 e a ausência de referência também podem retornar `(0, 0)` antes dele. [motor_calculo_v2.py:2226](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2226) · [motor_calculo_v2.py:2244](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2244) · [tolerancia.py:24](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/tolerancia.py:24) · [regua_cct.py:318](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/core/regua_cct.py:318) · [regua_cct.py:401](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/core/regua_cct.py:401)

   Deixar a ausência **visível**, sem escolher outra data, é coerente com o proibido fornecido; concluir que deve haver desconto zero em toda ausência, ou que a exceção atual já resolve todos os caminhos, seria [nao verificado]. Há precedente de não decidir pontualidade sem dia no calculador. [regras.py:963](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/calculador/regras.py:963)

   Chamadores executáveis encontrados:

   | Chamador | Passa dia? |
   |---|---|
   | [_julgar_pontualidade, motor:2466](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2466) | **Não.** Passa tolerância; antes, obtém `dia_pontualidade` por função que admite fallback civil. [motor:2361](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2361) · [motor:1040](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:1040) |
   | [Partido, motor:3370](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:3370) | **Sim**, passa `dia_jornada=dia` do agrupamento publicado; origem exclusivamente no juiz em todos os casos [nao verificado]. [motor:3316](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:3316) |
   | [Calculador, regras.py:276](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/calculador/regras.py:276) | **Sim**, repassa o parâmetro `dia`; origem exclusivamente no juiz em todos os caminhos [nao verificado]. |
   | [Teste L-084:27](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/tests/test_l084_acusa_com_dia.py:27) e [teste L-084:37](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/tests/test_l084_acusa_com_dia.py:37) | **Não** passam argumento de dia; ambos preparam o mapa do juiz para a entrada. |

3. Além do fallback de `:2250`, o vivo também tem degradações civis em [motor_calculo_v2.py:1040](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:1040) e [motor_calculo_v2.py:2661](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2661), relevantes à proibição fornecida de default fora do juiz. A acusação L-084 também lê o mapa em vez de consumir o `dia_jornada` explícito. [motor_calculo_v2.py:2235](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2235)

A conferência foi somente de leitura; nenhum arquivo foi criado ou alterado. [nao verificado]

## 12/12 08:42 · sessao 2dfb621621e9 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: voltar ao chat com a divergencia do item (4) | onde: app/ponto/motor_calculo_v2.py:2250

### 1. Repasse do dia ao crédito do turno aberto

**Sim.** `_d_a` já está disponível no laço de `:2801`, vem do dia publicado para o período aberto e é confirmado pelo filtro `t.data_turno == _d_a` em `:2805`. A chamada de `:2836` pode receber `dia_jornada=_d_a` diretamente. `calcular_periodo` já aceita esse argumento e o mensal já o usa em `:2740–2742`. `app/ponto/motor_calculo_v2.py:2740–2742,2795–2806,2833–2836,3018,3042,3186,3501,3834–3837,3848–3849`

### 2. Fallback e chamadores

**O fallback civil está em `:2250`.** Quando `tolerancia` não veio pronta, `:2249` tenta `dia_jornada` e depois o mapa do juiz. Se ambos faltam, `:2250` usa `localizar(referencia).date()`. A `referencia` é o primeiro valor disponível entre entrada prevista, entrada real, saída prevista e saída real. `app/ponto/motor_calculo_v2.py:2244–2253`

**A remoção literal do fallback não produz um único comportamento.** Se o ramo chegar à régua com `dia=None`, em CCT `regua_para` levanta `TypeError`. Nos demais regimes, a própria autoridade retorna `REGUA_LEGAL` e a função ainda pode calcular desconto. Régua recebida pronta pula essa consulta. A saída antecipada da L-084 e o caso sem `referencia` já retornam `(0.0, 0.0)` antes dela. Visibilidade da exceção ao operador em produção [nao verificado]. `app/ponto/motor_calculo_v2.py:2226–2253` · `app/ponto/tolerancia.py:24–30` · `app/core/regua_cct.py:318–321,401–411`

**Sem lei nova, a saída coerente quando falta o dia necessário ao juízo é declarar a pontualidade não apurada e deixar o motivo visível, sem lançar desconto por esse cálculo.** O calculador já tem esse precedente: registra a falta de `dia` e retira as duas rubricas do resultado. Um `(0, 0)` silencioso confundiria a falta de resposta com a tolerância concedida, que já usa a mesma tupla. O item (4) manda retirar o fallback e deixa em aberto se a ausência deve interromper a operação. `app/ponto/calculador/regras.py:963–983` · `app/ponto/motor_calculo_v2.py:2251–2253` · `x_aval.txt:1` (anexo)

| Chamador | Já passa o dia julgado? |
|---|---|
| `_julgar_pontualidade`, no Comercial e no 12x36 com escala | **Não.** Os dois descartam `dia_jornada` ao chamar o método compartilhado. O método resolve a régua por outra leitura e passa só `tolerancia=` no ramo sem pontas. `app/ponto/motor_calculo_v2.py:2255,2360–2365,2461–2467,3501,3601,3848–3859` |
| Zona 5 do Partido, também herdada pelo Partido Noturno | **Passa o dia publicado** em `dia_jornada=dia`, com a régua pronta. A origem desse dia ainda admite data civil se faltar chave do juiz. `app/ponto/motor_calculo_v2.py:2661–2689,3009,3238–3249,3315–3319,3364–3372,3862–3869` |
| `pontualidade_do_dia`, no calculador, pelo alias `_ContextoPontualidade` | **Repassa o `dia` recebido** em `dia_jornada=dia`, com a régua pronta. A chamada não valida a origem do dia. `app/ponto/calculador/regras.py:112–115,177–178,223,276–279,965–969` · `app/ponto/calculador/periodo.py:464–466` |
| Testes da L-084, duas chamadas diretas | **Não por argumento.** Os dois preenchem o mapa do juiz com `DIA`. `app/ponto/tests/test_l084_acusa_com_dia.py:22–37` |
| Espião do teste 12x36 | **Não.** Repassa os argumentos recebidos de `_julgar_pontualidade`, que já chama com a régua pronta e sem `dia_jornada`. `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:47–56` · `app/ponto/motor_calculo_v2.py:2466–2467` |

### 3. Contradições com o aval

Além do fallback direto, `_julgar_pontualidade` tem uma rota que o contorna. Em `:2361`, lê o primeiro elemento de `_dia_do_turno_do_par`, que cai na data civil em `:1040`. Usa esse dia para resolver a tolerância em `:2362` e entrega a régua pronta em `:2467`. A célula e os marcos também ainda recorrem a datas civis. No relato L-084, `:2235` relê o mapa pela entrada e ignora o dia explícito que o Partido e o calculador já passam. `app/ponto/motor_calculo_v2.py:1038–1040,2230–2243,2295–2296,2334–2336,2360–2365,2440–2458,2461–2467,3370–3372` · `app/ponto/calculador/regras.py:276–279`

**Veredito final: DIVERGE no item (4) e no proibido de default fora do juiz.** O repasse de `_d_a` é viável, mas o default civil segue ativo em `:2250` e na rota de `:2361`. Pelo aval, o próximo passo é voltar ao chat sem executar. O pouso pós-comboio é uma condição do aval. Seu cumprimento e o efeito em produção ficam [nao verificado]. `x_aval.txt:1` (anexo) · `app/ponto/motor_calculo_v2.py:1040,2247–2250,2360–2365,2801–2805,2836`

## 12/12 08:41 · sessao ee002f148bd5 · SELOS-GRAVAM-NA-RAIZ · leitura · origem=Code

RESUMO: vermelho | proximo: aplicar a L-111 aos órfãos novos, tratar o contador de PK pelo motivo registrado e corrigir os dois falsos escritores | onde: app/docs/LEIS.md:137

Os censos Python, rodados diretamente na cópia e em modo de leitura, reproduziram as quatro contagens vermelhas do anexo. O literal de teto **13 → 12** passou. A fase `MORDE` mede os casos plantados pelos selos. As referências a `logs.md` abaixo contam a partir da primeira linha do anexo. O vínculo com o diff da obra e as chamadas feitas no ambiente de produção ficam como [nao verificado]. `logs.md:1`, `logs.md:11`, `logs.md:16`, `logs.md:33`, `logs.md:42`, `bin/tests/test_esmeril_celula_censo.sh:52`, `bin/tests/test_esmeril_chamado_censo.sh:65`, `bin/tests/test_esmeril_turno_censo.sh:85`.

### Célula e turno

- **Célula 6 → 7.** Entraram `_dia_encerrado_puro` e `contador_pk_multipla_reivindicacao`. Saiu `minutos_previstos_periodo`, com lápide e retirada dos testes que o sustentavam. `fila_de_orfas` e `sequencia_relogio_x_jornada` já estavam na base. O `diff` compara a linha inteira, inclusive o número da linha, por isso as duas reaparecem com `>`. `logs.md:5`, `bin/esmeril_celula_censo_de_hoje.txt:20`, `bin/esmeril_celula_censo_de_hoje.txt:26`, `bin/esmeril_celula_censo_de_hoje.txt:38`, `app/escala/utils.py:2287`, `bin/tests/test_esmeril_celula_censo.sh:43`.
- **Turno 3 → 5.** Entraram os mesmos dois sítios. Os três da base continuam sendo `calibrar_ancora_se_aplicavel`, `pausas_de_celulas` e `sequencia_relogio_x_jornada`. `logs.md:37`, `bin/esmeril_turno_censo_de_hoje.txt:8`, `bin/esmeril_turno_censo_de_hoje.txt:14`, `bin/esmeril_turno_censo_de_hoje.txt:20`.

**`_dia_encerrado_puro`** — **Produção na cópia:** zero chamadores encontrados. A docstring diz que a janela o lê, mas `_dias_encerrados_puro` chama `_dia_encerrado_motivo_puro` diretamente. **Teste:** o nome aparece na docstring do selo C1. Os casos exercitam `dia_encerrado`, `dia_encerrado_motivo` e `dias_encerrados`. **Destino:** apagar com lápide. Nenhum teste cai pela retirada do wrapper; a docstring do teste merece correção. O relato atribui a criação à CASA-CHAMADO-C1 de 25/10. Hash introdutor [nao verificado]. `app/ponto/turnos.py:2078`, `app/ponto/turnos.py:2148`, `app/ponto/tests/test_c1_dias_encerrados.py:4`, `app/ponto/tests/test_c1_dias_encerrados.py:28`, `app/ponto/tests/test_c1_dias_encerrados.py:60`, `app/docs/LEIS.md:137`, `app/docs/RELATO-ARQUIVO.md:50336`.

**`contador_pk_multipla_reivindicacao`** — **Produção na cópia:** zero chamadores encontrados. **Teste:** `test_rf4_1_dupla_reivindicacao_preserva_os_turnos` carrega `ponto.turnos` por `import_module`, pega o atributo como `contador` e chama duas vezes. **Destino:** o relato da F4 registra guardar a medida, com esperado zero e zero medido na sonda histórica. Esse é o motivo concreto para declarar a retenção. Aval para declarar o módulo inteiro no selo **turno** [nao verificado]. Se prevalecer a baixa pela L-111, caem as duas asserções do contador. O mesmo teste ainda verifica os turnos publicados. Commit introdutor [nao verificado]. `app/ponto/turnos.py:1882`, `app/ponto/tests/test_juiz_unico_eventos.py:162`, `app/ponto/tests/test_juiz_unico_eventos.py:303`, `app/ponto/tests/test_juiz_unico_eventos.py:307`, `app/docs/RELATO.md:4399`, `app/docs/RELATO.md:4294`, `bin/esmeril_turno_censo.py:97`, `app/docs/LEIS.md:137`.

Dos nomes antigos que reaparecem no diff, **`fila_de_orfas`** tem uso manual por shell documentado e quatro casos de teste. **`sequencia_relogio_x_jornada`** tem um teste direto e retenção registrada como contador do corte G5, com esperado zero. Zero chamadores de produção no código da cópia para ambos. Os hashes de introdução ficam [nao verificado]. `SERIE_T.md:1229`, `app/escala/tests/test_cobranca_orfa_regeneracao.py:252`, `app/escala/tests/test_o10b_orfa_edicao.py:156`, `app/escala/tests/test_o10b_orfa_edicao.py:165`, `app/escala/tests/test_o10b_orfa_edicao.py:173`, `app/ponto/tests/test_turno_sequencia_na_jornada.py:87`, `app/docs/RELATO-ARQUIVO.md:39639`, `bin/esmeril_celula_censo_de_hoje.txt:20`, `bin/esmeril_turno_censo_de_hoje.txt:20`.

### Chamado

**`irma_da_validacao`** — **Produção na cópia:** zero chamadores encontrados. A guarda K6 explica por que dispensa a busca da irmã. `validar_pergunta` usa `travar_o_ato_do_plantio`. **Teste:** M1 e M2 injetam a chamada por string no AST do mutante. **Destino:** apagar com lápide e reescrever o trecho compartilhado pelos dois mutantes. Os testes da porta real continuam. O relato já registra esse destino e identifica `15b70e9c9` como a cura que levou a validação à trava de plantio. Hash de introdução da função [nao verificado]. `app/chamados/services/validacao.py:210`, `app/chamados/services/validacao.py:229`, `app/chamados/services/validacao.py:765`, `app/chamados/tests/test_e4c_f5_validacao_plantio.py:21`, `app/chamados/tests/test_e4c_f5_validacao_plantio.py:37`, `app/chamados/tests/test_e4c_f5_validacao_plantio.py:58`, `app/docs/RELATO.md:4971`, `app/docs/RELATO.md:5004`.

**`pais_segurados_pela_conversa`** — **Produção na cópia:** zero chamadores encontrados. O gate chama `perguntas_que_seguram_csf`. **Testes:** `_estado` chama o contador em oito casos da O168, e o teste FIO-DUP tem uma chamada direta. **Destino:** apagar com lápide, conforme a fila O168. Retirar a chave `segurados`, as asserções do contador e os casos dedicados à sua evolução após recusa ou veredito. Preservar as asserções independentes de cascata, fila, trilha e nota, inclusive no FIO-DUP. `d33c0a899` é o pouso documentado da O168. Hash introdutor do contador [nao verificado]. `app/chamados/juizes.py:2830`, `app/chamados/models.py:741`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:67`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:193`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:216`, `app/ponto/tests/test_fechar3_troca_escala_gate.py:524`, `app/docs/BACKLOG.md:1607`, `app/docs/BACKLOG.md:2620`.

**`_vivas_entre`, `status_local` nas linhas 383 e 398** — São os dois acréscimos ao vermelho **0 → 2**. A primeira atribuição põe `novo` na instância para o C6 julgar o pós-estado; a segunda restaura `_antes` no `finally`. **Zero gravações de `status_local` nessas duas linhas.** A gravação real ocorre em `_gravar_estado`, no `save(update_fields=campos)`. **Chamadas de produção:** `_gravar_estado`, `_vivas_ancoradas` e `_plano_pergunta_viva`. **Testes:** chamada direta no selo de custo e inspeção por AST no selo O261-E. As demais linhas de portas no anexo vêm da seção que o `diff` também imprime. `bin/esmeril_chamado_censo_de_hoje.txt:2`, `bin/tests/test_esmeril_chamado_censo.sh:56`, `app/chamados/models.py:238`, `app/chamados/models.py:313`, `app/chamados/models.py:354`, `app/chamados/models.py:383`, `app/chamados/models.py:398`, `app/chamados/models.py:410`, `app/chamados/tests/test_e4c_f5_opus_models.py:121`, `app/chamados/tests/test_o261e_f1_selo_encerramento.py:55`.

**Destino dos dois falsos positivos:** corrigir o detector. Hoje ele conta `Assign` a atributo pelo nome do campo, sem examinar persistência. A distinção deve cobrir a troca e a restauração em memória, preservando a detecção de escrita real. Se a mordida por atributo passar a exigir persistência, seu plantio também precisa salvar a instância. Os selos de status já documentam o par como simulação da O261-E F1 de 30/10. Hash introdutor das atribuições [nao verificado]. `bin/esmeril_chamado_censo.py:108`, `bin/tests/test_esmeril_chamado_censo.sh:73`, `app/chamados/tests/test_selo_status_so_pelas_portas.py:40`, `app/chamados/tests/test_contract_status_nucleo.py:10`.

Para os quatro órfãos novos, a busca na cópia incluiu import com apelido, atributo, string e registros em template, URL, comando, cron e receiver. Os usos encontrados estão acima. O comportamento dinâmico do ambiente vivo fica [nao verificado]. `bin/esmeril_comum.py:49`, `bin/esmeril_celula_censo.py:173`, `bin/esmeril_turno_censo.py:258`, `bin/esmeril_chamado_censo.py:169`.

### Literal de teto e regra das bases

- **Teto 13 → 12.** Saíram do inventário os dois `26 * 3600` inline de `parear_turnos`, nas linhas históricas 1352 e 1363. Entrou `ENVELOPE_FECHO_SEGUNDOS = 26 * 3600`, compartilhado pela pré-marcação e pelo fechamento no mesmo `parear_turnos`. O relato registra a consolidação na F11, commit `be9c228c4`. O teste exercita o limite inclusivo de 26 h. O selo manda **regravar a base para 12**. `bin/esmeril_turno_censo_de_hoje.txt:42`, `bin/esmeril_turno_censo_de_hoje.txt:43`, `app/ponto/turnos.py:390`, `app/ponto/turnos.py:1326`, `app/ponto/turnos.py:1440`, `app/ponto/turnos.py:1451`, `app/ponto/turnos.py:1457`, `app/docs/RELATO.md:7903`, `app/ponto/tests/test_premarcacao_sem_marcos.py:396`, `bin/tests/test_esmeril_turno_censo.sh:79`.
- **A L-111 manda apagar no ato**, com lápide, testes que sustentavam o sítio e retirada do pendente da família no mesmo commit, pela função real. Em **chamado**, `_SEM_CHAMADOR_DECLARADO` aceita `nome_da_funcao: "motivo medido"` e desconta o órfão do total sem dono. `_DECLARADAS` aceita `(arquivo_relativo, nome_do_metodo): "motivo medido"` para uma escrita real excepcional. Em **célula/turno**, `INTOCAVEIS` aceita `arquivo_relativo: "aval ou zona"` e muda o rótulo do módulo inteiro. Os sítios continuam na contagem bruta. Célula já rotula `ponto/turnos.py` por zona; turno ainda o lista como candidato. **Só subir as bases para 7, 2, 2 e 5 encobriria os achados.** A baixa precisa vir da aplicação da lei, da declaração justificada ou da correção do detector, conforme o sítio. `app/docs/LEIS.md:137`, `bin/esmeril_chamado_censo.py:62`, `bin/esmeril_chamado_censo.py:129`, `bin/esmeril_chamado_censo.py:185`, `bin/esmeril_chamado_censo.py:214`, `bin/esmeril_celula_censo.py:91`, `bin/esmeril_celula_censo.py:199`, `bin/esmeril_turno_censo.py:97`, `bin/esmeril_turno_censo.py:307`, `bin/tests/test_esmeril_celula_censo.sh:38`, `bin/tests/test_esmeril_turno_censo.sh:52`.

## 12/12 08:40 · sessao 47bee5eb2abc · SELOS-GRAVAM-NA-RAIZ · leitura · origem=Code

RESUMO: bloqueia 11 | proximo: corrigir o preparo da candidata e tirar os arquivos de teste do disjuntor da raiz | onde: bin/suite_impacto_host.sh:55

A JUIZ-FECHADA inclui os 12 caminhos literais e os selos que os nomeiam no texto da candidata ou da base. Abaixo, a indicação se refere ao **arquivo da cura proposta**. Para os selos, conferi o texto disponível na cópia. O texto de uma base Git distinta fica [nao verificado]. Fechada vai ao Opus. Arquivos permitidos fora dela vão ao Codex, observadas as restrições separadas sobre `.claude/`, `.git*` e caminhos fora de `app/` e `bin/`. `bin/codex_pergunta.sh:283`, `bin/codex_pergunta.sh:297`, `bin/codex_pergunta.sh:302`, `bin/codex_pergunta.sh:347`, `bin/disjuntor.py:4095`.

1. **`test_cortes_registrados` — ESTADO.** O gerador devolve `2` para corte em `recebido` há mais de 24 h. `ESPELHO-ONLINE-0312-1810` está em `recebido`, e o `COBRE=` da pausa não inclui o ID. A diferença fica não vazia e o selo falha na linha 63. **Cura:** registrar em `app/docs/CORTES.json` o avanço real da fatia e regenerar `CORTES.md` e a tabela do `RELATO.md`. O avanço efetivo [nao verificado]. Se ainda estiver em `recebido`, abrir a Pauta prevista. A cobertura só cabe em pausa formal com dono, motivo e saída. **Fechada:** os arquivos de `app/docs/` ficam fora, Codex. A pausa na raiz também fica fora da Fechada, porém é proibida ao Codex pela regra de caminho. `bin/gerar_cortes.py:71`, `bin/gerar_cortes.py:114`, `bin/gerar_cortes.py:150`, `app/docs/CORTES.json:2516`, `cortes.alarme.pausado:5`, `bin/tests/test_cortes_registrados.sh:45`, `bin/tests/test_cortes_registrados.sh:63`, `bin/codex_pergunta.sh:290`.

2. **`test_ensaio_fora_do_postgres_de_prod` — AMBIENTE.** A linha 38 tenta ler `pg_database` de `saas_db` via Docker. Com comando malsucedido ou lista vazia, a linha 40 imprime `NAO MEDIDO`. Qual das duas condições ocorreu e quais bancos estavam no cluster [nao verificado]. Os casos 2 a 4 aparecem verdes na medida. **Cura:** o executor colher a mesma consulta somente leitura no host e passar a lista do próprio ensaio ao selo por entrada somente leitura, como já faz com o crontab. O selo mantém vermelho para coleta falha ou vazia, aplica o mesmo filtro e roda os casos que mordem. **Fechada:** executor e selo ficam fora no texto disponível, Codex. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:32`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:38`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:73`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:81`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:105`, `bin/suite_impacto_host.sh:39`, `bin/suite_impacto_host.sh:57`.

3. **`test_handoff_sessao` — AMBIENTE.** O selo lê `.claude/settings.json` e exige, em cada matcher `compact` e `clear`, o `cat` do handoff e o `python3` do marco com a raiz derivada da candidata. Os quatro comandos da cópia apontam para `/home/ronald/saas-hasner`. A medida esperava `/home/ronald/wt-volta-sem3-0715`. **Cura:** no preparo, ajustar os quatro comandos do settings da candidata à raiz pela qual o selo será chamado. **Fechada:** `.claude/settings.json` fica fora da Fechada e é reservado ao Opus pela regra `.claude/`. O próprio selo é fechado por citar `hook_stop_fila1`. `bin/tests/test_handoff_sessao.sh:15`, `bin/tests/test_handoff_sessao.sh:68`, `bin/tests/test_handoff_sessao.sh:79`, `bin/tests/test_handoff_sessao.sh:124`, `.claude/settings.json:40`, `.claude/settings.json:44`, `.claude/settings.json:53`, `.claude/settings.json:57`, `bin/codex_pergunta.sh:286`.

4. **`test_hook_mensagem_em_toda_copia` — AMBIENTE.** A varredura relata worktree registrada sem pasta visível ou `git config` com retorno fora de `0/1`. A medida mostra os dois ramos, com `128` no segundo. A lista torna `DESV` não vazio e dispara a linha 97. O executor remapeia o Git comum e os ponteiros da candidata e do alias, além de cobrir `/tmp` com tmpfs. O erro interno de cada `128`, a existência dos scratchpads fora do sandbox e um desvio efetivo de `core.hooksPath` ficam [nao verificado]. **Cura:** preparar no executor uma visão somente leitura do cadastro inteiro, com caminhos e ponteiros resolvíveis para todas as worktrees. Manter a execução dos hooks alternativos e a falha para órfãos reais. **Fechada:** executor fora, Codex. O selo é fechado por citar `commit_msg.sh`. `bin/tests/test_hook_mensagem_em_toda_copia.sh:5`, `bin/tests/test_hook_mensagem_em_toda_copia.sh:30`, `bin/tests/test_hook_mensagem_em_toda_copia.sh:34`, `bin/tests/test_hook_mensagem_em_toda_copia.sh:37`, `bin/tests/test_hook_mensagem_em_toda_copia.sh:41`, `bin/tests/test_hook_mensagem_em_toda_copia.sh:97`, `bin/suite_impacto_host.sh:53`, `bin/suite_impacto_host.sh:55`.

5. **`test_hook_nao_e_copia` — AMBIENTE.** A linha 25 procura `$RAIZ/.git/hooks/pre-push`. Em worktree, `.git` é o arquivo ponteiro que o executor remonta. A existência do wrapper no diretório efetivo [nao verificado]. **Cura:** resolver a pasta efetiva via `core.hooksPath` ou Git comum, como faz o selo irmão. Preservar a falha por ausência, a delegação, o limite de 12 linhas e o par que morde. **Fechada:** o selo nomeia `pre-push.sh`, portanto Opus. `bin/tests/test_hook_nao_e_copia.sh:21`, `bin/tests/test_hook_nao_e_copia.sh:25`, `bin/tests/test_hook_nao_e_copia.sh:33`, `bin/tests/test_hook_nao_e_copia.sh:43`, `bin/tests/test_hook_nao_e_copia.sh:51`, `bin/suite_impacto_host.sh:53`, `bin/tests/test_commit_so_o_declarado.sh:56`.

6. **`test_hook_stop_borda` — TEMPO.** Aos 300 s, a última marca é `== mutantes`. Depois dela rodam os controles e as mutações, com saída interna suprimida. Nenhuma falha aparece na medida. O caso interrompido [nao verificado]. **Cura:** cronometrar cada controle e mutação no selo e distribuir os casos lentos independentes com temporários exclusivos e agregação de todos os resultados. Preservar os 60 Stops, a trava real e todas as mordidas. **Fechada:** o selo nomeia `hook_stop_fila1.py`, portanto Opus. `bin/suite_impacto_host.sh:13`, `bin/tests/test_hook_stop_borda.sh:35`, `bin/tests/test_hook_stop_borda.sh:61`, `bin/tests/test_hook_stop_borda.sh:275`, `bin/tests/test_hook_stop_borda.sh:627`, `bin/tests/test_hook_stop_borda.sh:635`, `bin/tests/test_hook_stop_borda.sh:637`.

7. **`test_hora_da_secao_nao_e_futura` — ESTADO.** O selo contava títulos `## DD/MM HH:Mx` via `git blame`, viu zero e devolveu `3`, que a linha 76 transforma em vermelho. O `RELATO.md` da cópia tem zero cabeçalhos que casam com a regex. Há títulos com a data no corpo e um com hora sem dia. Um erro simultâneo do Git fica [nao verificado], pois o selo só lê o stdout do `blame`. **Cura:** usar o formato exigido no próximo cabeçalho real do `RELATO.md`, com data e hora do registro, preservando a história. **Fechada:** `app/docs/RELATO.md` fica fora, Codex. `bin/tests/test_hora_da_secao_nao_e_futura.sh:7`, `bin/tests/test_hora_da_secao_nao_e_futura.sh:23`, `bin/tests/test_hora_da_secao_nao_e_futura.sh:25`, `bin/tests/test_hora_da_secao_nao_e_futura.sh:55`, `bin/tests/test_hora_da_secao_nao_e_futura.sh:76`, `app/docs/RELATO.md:7656`, `app/docs/RELATO.md:7763`.

8. **`test_import_tardio_contra_o_ar` — ESTADO.** O checador ficou sem `COMMIT_NO_AR` utilizável e sem `COMMIT=` utilizável no carimbo da candidata. Saiu com `2` antes da varredura. O selo falhou por ausência de `IMPORT_TARDIO: OK` e imprimiu a mensagem genérica sobre import quebrado. Um import de fato quebrado [nao verificado]. **Cura:** preparar `logs/deploy.stamp` com o carimbo autêntico do deploy provado e disponibilizar os objetos Git do commit publicado e do caso histórico que morde. **Fechada:** o carimbo fica fora e é insumo do preparo do host. `logs/` é ignorado. `bin/deploy.sh` e o selo são fechados. `bin/import_tardio_contra_o_ar.py:45`, `bin/import_tardio_contra_o_ar.py:144`, `bin/import_tardio_contra_o_ar.py:150`, `bin/tests/test_import_tardio_contra_o_ar.sh:25`, `bin/tests/test_import_tardio_contra_o_ar.sh:33`, `bin/deploy.sh:415`, `bin/deploy.sh:417`, `.gitignore:53`, `bin/codex_pergunta.sh:358`.

9. **`test_inventario_pessoal_no_commit` — AMBIENTE provável.** A linha 33 falha por ausência de `INVENTARIO_MODELOS: OK`. O anexo também não traz o contador nem a linha de coluna que uma acusação do checador produziria. O selo depende de Docker e de dois envfiles, e silencia o preparo do envfile que por padrão é gravado em `logs/`. O ponto exato da falha de execução e a coluna acusada nessa rodada ficam [nao verificado]. **Cura:** fornecer um runtime Django isolado à candidata, executar o mesmo censo de `_meta` dos apps tenant com área temporária gravável e expor o erro de inicialização do checador. Manter a execução com as regras reais e com a cópia mutada. **Fechada:** o selo cita `deploy.sh`, portanto Opus. `bin/tests/test_inventario_pessoal_no_commit.sh:6`, `bin/tests/test_inventario_pessoal_no_commit.sh:21`, `bin/tests/test_inventario_pessoal_no_commit.sh:24`, `bin/tests/test_inventario_pessoal_no_commit.sh:33`, `bin/tests/test_inventario_pessoal_no_commit.sh:61`, `bin/recursos.sh:99`, `bin/recursos.sh:134`, `bin/inventario_pessoal_dos_modelos.py:65`, `bin/inventario_pessoal_dos_modelos.py:85`, `bin/inventario_pessoal_dos_modelos.py:90`.

   **Lacuna comprovada na cópia:** `escala_eventocelula.pedido_recalculo`, do app **`escala`**, modelo `EventoCelula`, migration **`0045_eventocelula_pedido_recalculo`**. É um `JSONField` com `autor_id`, `motivo` e `ator`. Cabe `('escala', 'EventoCelula'): ('pedido_recalculo',)` em **`JSON`** de `bin/sombra_regras_pessoais.py`. Essa regra percorre os valores de texto e preserva as chaves e o ID numérico. O nome da coluna fica fora do `PADRAO_PESSOAL`, portanto essa lacuna não dispara o vermelho medido. **Fechada:** o arquivo de regras fica fora, Codex. `app/escala/migrations/0045_eventocelula_pedido_recalculo.py:8`, `app/escala/models.py:1880`, `app/ponto/portas/celula.py:252`, `app/ponto/portas/celula.py:1099`, `bin/sombra_regras_pessoais.py:36`, `bin/sombra_regras_pessoais.py:144`, `bin/sombra_regras_pessoais.py:161`, `bin/inventario_pessoal_dos_modelos.py:75`.

10. **`test_codex_pergunta` — TEMPO.** A medida chega a 300 s sem falha impressa. A última linha vem do `print(pl)` do positivo de encadeamento. A asserção compara a resposta `.rc`, o lançador RED, o SHA e a sequência `mutantes → inteira`. O ponto exato do corte [nao verificado]. **Cura:** medir duração por caso no selo e reduzir o custo de preparo repetido. Distribuir os grupos lentos independentes em raízes, repositórios e saídas exclusivos, com resultado agregado de todos os casos e mutantes. **Fechada:** o selo nomeia `codex_pergunta.sh`, portanto Opus. `bin/suite_impacto_host.sh:13`, `bin/tests/test_codex_pergunta.sh:16`, `bin/tests/test_codex_pergunta.sh:151`, `bin/tests/test_codex_pergunta.sh:160`, `bin/tests/test_codex_pergunta.sh:1204`, `bin/tests/test_codex_pergunta.sh:1206`, `bin/tests/test_codex_pergunta.sh:1319`, `bin/tests/test_codex_pergunta.sh:1522`.

11. **`test_disjuntor` — AMBIENTE, com corte posterior de 300 s.** Os casos-base recebem `$R/bin`, e `_xwprep` tenta criar `logs/.selo_disjuntor_xw.*` na raiz somente leitura. `porta_dispara` falha na primeira volta do wrapper, que exige `logs/` real. `porta_libera` e `porta_sidecar` falham na triagem após a escrita de `.r` e `.r.id` falhar. `resposta_trava` falha ao abrir `.lock` e devolve `2` no `wait`. **Cura:** usar também nesses casos-base uma raiz de teste gravável sob `_tmp`, com o wrapper e seus arquivos auxiliares copiados como nos mutantes. Manter `logs/` real sob essa raiz, com resposta, sidecar e trava nos caminhos exigidos, e falhar imediatamente se o preparo falhar. A duração após a cura [nao verificado]. **Fechada:** o selo nomeia `codex_pergunta.sh`, portanto Opus. `bin/suite_impacto_host.sh:55`, `bin/codex_pergunta.sh:230`, `bin/tests/test_disjuntor.sh:1374`, `bin/tests/test_disjuntor.sh:1383`, `bin/tests/test_disjuntor.sh:1391`, `bin/tests/test_disjuntor.sh:1397`, `bin/tests/test_disjuntor.sh:1410`, `bin/tests/test_disjuntor.sh:1420`, `bin/tests/test_disjuntor.sh:1779`, `bin/tests/test_disjuntor.sh:1784`, `bin/tests/test_disjuntor.sh:1853`, `bin/tests/test_disjuntor.sh:1861`.

## 12/12 08:39 · sessao d72dab9d3087 · - · - · origem=Ronald (tmux)

- **Inventário, AMBIENTE.** O selo exige `INVENTARIO_MODELOS: OK` e imprime a mensagem genérica quando a marca falta. Uma coluna fora do inventário produziria `achadas_fora` e o nome da coluna, ambos preservados pelos filtros do selo. A causa de inicialização exata, a coluna acusada, a migration e a regra dessa execução ficam [nao verificado]. A menor cura é executar o mesmo `_meta` com Python e dependências preparados para o sandbox, usando a app da candidata, o universo SaaS e as regras real e mutada. O selo é fechado porque menciona `bin/deploy.sh`. `bin/tests/test_inventario_pessoal_no_commit.sh:6`, `:20`, `:23`, `:31`, `:40`, `:61`, `bin/inventario_pessoal_dos_modelos.py:33`, `:65`, `:85`, `bin/suite_impacto_host.sh:55`, `bin/codex_pergunta.sh:297`.
- **Lacuna independente do inventário.** `escala_eventocelula.pedido_recalculo`, do app `escala`, migration `0045_eventocelula_pedido_recalculo`, é um `JSONField` que persiste `motivo`, `ator` e `autor_id`. O motivo pode vir de `--motivo` na CLI. Declarar `('escala', 'EventoCelula'): ('pedido_recalculo',)` em `JSON`. A máscara mantém a estrutura e os IDs numéricos e trata os textos. A coluna não casa `PADRAO_PESSOAL` e a mudança em `bin/sombra_regras_pessoais.py` cabe ao Codex pela JUIZ-FECHADA. `app/escala/migrations/0045_eventocelula_pedido_recalculo.py:8`, `app/escala/models.py:1879`, `app/ponto/management/commands/aplicar_col900.py:133`, `:148`, `:236`, `app/ponto/portas/celula.py:252`, `:409`, `:872`, `:1098`, `bin/sombra_regras_pessoais.py:36`, `:144`, `:161`, `bin/codex_pergunta.sh:297`.
- **Import tardio, ESTADO.** O checador retorna 2 antes da varredura quando inexiste valor de `COMMIT_NO_AR` ou `COMMIT=` legível no `logs/deploy.stamp` da candidata. O selo falha pela ausência de `IMPORT_TARDIO: OK` e imprime a mensagem genérica. Import efetivamente quebrado [nao verificado]. A cura é prover o carimbo autêntico de deploy confirmado e a história Git resolvível, inclusive a referência do caso que morde. O carimbo é estado ignorado, fora da JUIZ-FECHADA e da área do construtor. `bin/deploy.sh` e o selo pertencem à lista fechada. `bin/import_tardio_contra_o_ar.py:45`, `:141`, `:150`, `bin/tests/test_import_tardio_contra_o_ar.sh:14`, `:23`, `:33`, `bin/deploy.sh:389`, `:413`, `.gitignore:53`, `bin/codex_pergunta.sh:290`, `:297`, `:358`.

## 12/12 08:38 · sessao f7392b833832 · - · - · origem=Ronald (tmux)

- **`test_handoff_sessao` — AMBIENTE.** O selo deriva a raiz de `.claude/settings.json` e compara quatro comandos exatos de `SessionStart`. O anexo esperava a raiz `wt-volta-sem3-0715`. Os comandos presentes usam `/home/ronald/saas-hasner`. Invocar o selo pelo alias que o executor já monta ou ajustar as quatro entradas no settings da cópia durante o preparo preserva ambos os comandos em `compact` e `clear`. O executor está fora da Fechada. O selo está na Fechada por citar `hook_stop_fila1.py`. O settings está fora da Fechada e reservado ao Opus pela regra `.claude/`. `bin/tests/test_handoff_sessao.sh:12-19,60-82,122,145`, `.claude/settings.json:40,44,53,57`, `bin/suite_impacto_host.sh:46,55-63`, `bin/codex_pergunta.sh:286,297-302`, `bin/disjuntor.py:3897-3900`.

- **`test_hook_mensagem_em_toda_copia` — AMBIENTE.** O selo acusa worktrees registradas cujo diretório não aparece ou cujo `git config` retorna 128. A lista dessas ocorrências torna `DESV` não vazio. O executor reloca o Git comum, redireciona os ponteiros da candidata e do alias e cobre `/tmp` com tmpfs. A causa interna de cada rc 128 e a existência dos scratchpads no host estão [nao verificado]. Preparar uma visão somente leitura com todo o cadastro real e seus ponteiros resolvíveis, preservando validação dos hooks instalados, alternativos e plantados. Sanear o cadastro na origem apenas se houver órfãos confirmados. Executor fora da Fechada. Selo e instalador na Fechada. `bin/tests/test_hook_mensagem_em_toda_copia.sh:24-42,47-52,89-124`, `bin/suite_impacto_host.sh:46-57`, `bin/codex_pergunta.sh:297-302`.

- **`test_hook_nao_e_copia` — AMBIENTE.** O guard testa `$RAIZ/.git/hooks/pre-push` e retorna 1. Em worktree, `.git` é o arquivo ponteiro que o executor monta. Resolver `core.hooksPath` efetivo ou o Git comum, seguindo o selo irmão, e manter a exigência de wrapper e o par que morde. Instalação real [nao verificado]. Caso a leitura correta comprove a falta, o instalador já produz o wrapper. O selo e `bin/hooks.sh` são da Fechada. `bin/tests/test_hook_nao_e_copia.sh:20-51`, `bin/suite_impacto_host.sh:47-53`, `bin/tests/test_commit_so_o_declarado.sh:51-59`, `bin/hooks.sh:65-72`, `bin/codex_pergunta.sh:297-302`.

- **Contraprova de `test_hora_da_secao_nao_e_futura`.** O texto vivo da cópia não tem cabeçalho que case com a regex, enquanto o arquivo histórico tem. O selo descarta rc e stderr do blame, logo um erro simultâneo do Git está [nao verificado]. A classe ESTADO é sustentada pelo formato da cópia. Registrar cabeçalhos datados factuais no formato já requerido ou, se a mudança de formato foi deliberada, adaptar o recorte mantendo blame, controle futuro/passado e vermelho para universo vazio. `bin/tests/test_hora_da_secao_nao_e_futura.sh:23-39,52-55,65-77`, `app/docs/RELATO.md:6531,7342,7656,7658,7763`, `app/docs/RELATO-ARQUIVO.md:55681`.

- **Contraprova do inventário.** O anexo omite contagem e nome de coluna, ambos obrigatórios numa acusação real pelo checador. A busca estática pelos campos concretos declarados na cópia não achou coluna descoberta. O candidato `chamados_decisaopergunta.resposta_mantem_validacao` já consta em `ISENTOS` pelo tipo booleano. A coluna e migration alegadamente faltantes estão [nao verificado]. `bin/tests/test_inventario_pessoal_no_commit.sh:23-37`, `bin/inventario_pessoal_dos_modelos.py:65-93`, `app/chamados/migrations/0055_decisao_resposta_mantem_validacao.py:18`, `bin/sombra_regras_pessoais.py:235-236`.

## 12/12 08:37 · sessao 1927c0605f17 · SELOS-LENTOS · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a linha ARQUIVOS e colher a volta canônica na árvore íntegra wt-comboio6-0820 | onde: bin/disjuntor.py:3891, CLAUDE.md:146–149

O `!` de 07:15, lido com a correção de 08:20, cabe na lei viva. O vermelho tem duas causas documentadas: o brief põe `ARQUIVOS:` depois de texto que a guarda rejeita, e a retomada antiga usou selos avulsos e uma árvore filtrada fora do rito canônico. A retomada corrigida ainda está pendente. `app/docs/CORTES.md:669,672` (raspado), `logs/SELOS-LENTOS/brief.md:4`, `bin/disjuntor.py:3891,4087–4099`, `recibos.md:10–31`, `CLAUDE.md:146–149`.

1. **Executor.** Os três selos existem. A bateria aplica `timeout --foreground -k 5 300` a cada selo e devolve `1` no primeiro retorno diferente de zero. A volta do meio chega à bateria por `--volta`. Com motivo final, a volta chama a bateria antes da inteira. O executor agrupa os retornos não zero em `1` e para, inclusive no primeiro `124`. A chamada canônica, por si só, deixa sem prova os selos que vêm depois desse corte. `bin/tests/test_codex_n_vagas.sh:1`, `bin/tests/test_censo_antes_da_vaga.sh:1`, `bin/tests/test_b3_solta_sozinho.sh:1`, `bin/suite_impacto_host.sh:5–16`, `bin/volta_intermediaria.sh:40–50`, `bin/suite.sh:270–277`, `bin/vizinhos_da_volta.py:27–33`, `bin/suite_impacto.py:275–279`.

2. **Prova dos 300 s.** Os três recibos avulsos atribuídos a `47b0257ab` registram `rc=124` e `falhas=0` até o corte. O B3 também tem recibo integral avulso, verde em **302 s**. Isso basta para demonstrar o corte a 300 s naquela rodada, sem depender dos **2401 s** de `n_vagas` e dos **3602 s** de `censo_antes` narrados no RELATO, cujos primários estão **[nao verificado]**. A contagem cobre os marcadores emitidos até o corte. A equivalência com a execução canônica sob `bwrap` e o resultado integral dos três na nova candidata estão **[nao verificado]**. `recibos.md:3–21`, `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/tres.txt:1–3`, `logs/ATOMICIDADE-PORTA-NO-MAIN/medida_b3_solta_v5/r.rc:1`, `app/docs/RELATO.md:17,2494` (raspado), `bin/suite_impacto_host.sh:36–55`.

3. **Lei e alcance.** O `!` dispensa o bloqueio apenas para os três selos nomeados, na volta intermediária e na inteira do comboio, com `rc=124` e zero `FALHA` até o corte. Exige uma prova integral separada, sem teto, dos três uma vez no SHA de cada pouso. Falha real continua bloqueante. Expira no pouso da SELOS-LENTOS com os três verdes abaixo de 300 s ou em **15/12 às 07:15**, o que vier primeiro. O CORTES raspado traz os dois registros e seus literais. A correção limita a proibição aos tetos de tempo e manda a cura do alarme pelo rito normal de volta, verificador e pouso. O diff fornecido confirma que a cura repassa o crontab ao sandbox e preserva os 300 s. A correção também manda refazer pela volta o `recorte_c82` e os demais recortes lançados após 07:39 antes do verificador. `CLAUDE.md:31–32,146–149,157–164,180–183,195–202`, `app/docs/LEIS.md:62,67,101`, `app/docs/CORTES.md:3–7,317,322,669,672` (registros raspados), `recibos_v4.md:78–111`.

4. **Fatia e brief.** O escopo material cabe no aval. O brief lista exatamente os três selos, exige preservar casos, controles e mutantes, cobra a mesma falha esperada e veda mudar o executor ou qualquer teto. Os recortes curtos são diagnósticos. O diff direto de `47b0257ab` a `c39b68025`, base registrada da fatia, toca só `n_vagas` e contém as curas de `m5_gate` e `enc_limpa`. Os três arquivos pertencem à JUIZ-FECHADA, que exige Opus construtor e Opus final completo. Nas duas versões do brief, `CENSO fechado -- ARQUIVOS:` falha na guarda. O pedido precisa trazer a linha abaixo. O pedido efetivamente enviado e seu aceite estão **[nao verificado]**. `logs/SELOS-LENTOS/brief.md:2–8,24–27`, `recibos_v4.md:113–184`, `bin/codex_pergunta.sh:293–302`, `bin/disjuntor.py:3890–3891,4016–4031,4078–4099`, `CLAUDE.md:233–240,284–291`, `bin/tests/test_codex_n_vagas.sh:1138–1143`, `bin/tests/test_censo_antes_da_vaga.sh:1624–1629`.

   ```text
   ARQUIVOS: bin/tests/test_codex_n_vagas.sh, bin/tests/test_censo_antes_da_vaga.sh, bin/tests/test_b3_solta_sozinho.sh
   ```

5. **Qual selo barrou e em qual árvore.** Às 03:51, o RELATO atribui o vermelho a `test_b3_solta_sozinho.sh`. O recibo dessa volta só traz `rc=1`. Na retomada das 07:30, o recibo confirma `rc=1 motivo=SELOS`. A v3 atribui essa parada a `test_baixa_diferida_host.sh` por ausência de `.esteira`, e a das 07:46 a `test_codex_limite.sh` por escrita sob `logs/` numa montagem somente leitura. O código confirma os dois mecanismos. Os logs primários que identificariam esses selos nas respectivas execuções estão **[nao verificado]**. Se ocorreram como descrito, são falhas reais da execução, ambas fora do aval. `app/docs/RELATO.md:2496–2497` (raspado), `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5/r.rc:1`, `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/r.rc:1`, `r_v3.md:11`, `bin/tests/test_baixa_diferida_host.sh:19–27`, `bin/tests/test_codex_limite.sh:7–15`, `bin/suite_impacto_host.sh:36–48`, `app/docs/CORTES.md:669` (raspado).

   A equivalência da árvore filtrada com a candidata fora dos três selos está **[nao verificado]**. O lançador comprova o uso de diretórios distintos, e HEAD igual não prova igualdade dos diretórios de trabalho nem dos insumos ignorados, como `.esteira/` e `logs/`. As voltas antigas dos comboios 4 e 5 ficam descartadas como prova da candidata íntegra. A próxima volta é pela `bin/volta_intermediaria.sh` canônica sobre `wt-comboio6-0820`, no HEAD registrado `991ec8b6d`. Para aferir a cura do alarme, importa a raiz da canônica invocada, pois é dali que ela chama a bateria. A nova volta segue sem execução conforme informado no pedido, com resultado **[nao verificado]**. `recibos.md:13–27`, `r_v3.md:13`, `.gitignore:53–63`, `recibos_v4.md:11–21,78–111`, `CLAUDE.md:146–149`, `bin/volta_intermediaria.sh:12,40–50`.

6. **Uso até aqui.** O desvio comprovado foi o rito da retomada antiga. O lançador separou os três selos, chamou a bateria na árvore filtrada e previa seguir direto a `pre-opus`. A tentativa registrada parou em `motivo=SELOS` antes dessa etapa. O corte documentado continuou em 300 s. Dispensa efetivamente aplicada a falha real, teto alterado no vivo e pouso sem a prova integral estão **[nao verificado]**. Em `47b0257ab`, a falta do mutante `enc_limpa` produziria falha se o selo chegasse à checagem. O caso e o mutante aparecem na base da SELOS-LENTOS e na nova candidata, segundo o diff e a contagem raspada. Isso ainda exige a prova integral no SHA de pouso. As lacunas não mudam o vermelho, sustentado pelo brief fornecido e pelo lançador antigo, independentemente dos vereditos anteriores. `recibos.md:10–31`, `recibos_v4.md:113–184`, `bin/codex_pergunta.sh:638`, `bin/tests/test_codex_n_vagas.sh:1235–1241,1275–1276`, `logs/SELOS-LENTOS/brief.md:4`, `bin/disjuntor.py:3891`, `CLAUDE.md:146–149`.

## 12/12 08:37 · sessao 140a77a1640c · - · - · origem=Ronald (tmux)

- **`test_codex_pergunta` — TEMPO.** A última linha é a tupla que `c_enc_positivo` imprime antes de verificar o retorno do parser. A asserção compara a resposta, o lançador RED, o SHA e a sequência `mutantes → inteira`. Os casos seguintes e os mutantes podem rodar sem saída, portanto a linha interrompida é [não verificado]. A cura fica no selo: medir duração por caso e distribuir os casos independentes e as mutações que pesarem, com raiz, Git, vagas e saídas temporárias exclusivas por trabalhador. O selo continua exigindo todas as asserções e mordidas sob 300 s. **Fechada, Opus**, pois nomeia `codex_pergunta.sh`. `bin/suite_impacto_host.sh:13`, `bin/tests/test_codex_pergunta.sh:16`, `bin/tests/test_codex_pergunta.sh:151`, `bin/tests/test_codex_pergunta.sh:1196`, `bin/tests/test_codex_pergunta.sh:1319`, `bin/tests/test_codex_pergunta.sh:1522`, `bin/codex_pergunta.sh:297`, `bin/disjuntor.py:4095`.
- **`test_hook_stop_borda` — TEMPO.** `== mutantes` é impresso após o laço dos casos originais. Em seguida vêm os controles e os mutantes, ambos com saída interna suprimida. A linha interrompida é [não verificado]. A cura fica no selo: medir separadamente os controles e mutantes e distribuir os trabalhos independentes com `_tmp` exclusivo e agregação de todas as falhas. Preservar os 60 Stops, a trava real e as mordidas. **Fechada, Opus**, pois nomeia `hook_stop_fila1.py`. `bin/suite_impacto_host.sh:13`, `bin/tests/test_hook_stop_borda.sh:35`, `bin/tests/test_hook_stop_borda.sh:61`, `bin/tests/test_hook_stop_borda.sh:275`, `bin/tests/test_hook_stop_borda.sh:616`, `bin/tests/test_hook_stop_borda.sh:623`, `bin/tests/test_hook_stop_borda.sh:637`, `bin/tests/test_hook_stop_borda.sh:736`, `bin/codex_pergunta.sh:297`, `bin/disjuntor.py:4095`.
- **`test_disjuntor` — AMBIENTE, com corte de 300 s após falhas impressas.** `_xwprep` tenta criar `logs/.selo_disjuntor_xw.*` sob a raiz somente leitura passada aos casos-base. `porta_dispara` retorna 1 na primeira execução do wrapper, cuja guarda exige `logs/` real e a pasta da resposta existente. `porta_libera` e `porta_sidecar` retornam 1 na primeira triagem após falhar a gravação da resposta e do `.id`. Em `resposta_trava`, falha a abertura do `.lock` e o `wait` devolve 2. A cura fica no selo: usar a cópia gravável do wrapper e seus acompanhantes sob `_tmp` também para esses casos-base, conservando a relação real entre `logs/`, resposta, `.id` e trava. Tratar falha de preparo imediatamente e remover a limpeza legada na raiz. Duração após a cura [não verificado]. **Fechada, Opus**, pois nomeia `hook_stop_fila1.py`, `disjuntor.py` e `codex_pergunta.sh`. `bin/suite_impacto_host.sh:55`, `bin/tests/test_disjuntor.sh:31`, `bin/tests/test_disjuntor.sh:44`, `bin/tests/test_disjuntor.sh:1374`, `bin/tests/test_disjuntor.sh:1383`, `bin/tests/test_disjuntor.sh:1397`, `bin/tests/test_disjuntor.sh:1410`, `bin/tests/test_disjuntor.sh:1420`, `bin/tests/test_disjuntor.sh:1779`, `bin/tests/test_disjuntor.sh:1784`, `bin/tests/test_disjuntor.sh:1853`, `bin/tests/test_disjuntor.sh:1861`, `bin/codex_pergunta.sh:228`, `bin/codex_pergunta.sh:297`, `bin/disjuntor.py:4095`.

## 12/12 08:35 · sessao d00750ac53c7 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: voltar ao chat pelo default civil que ainda chega à tolerância | onde: app/ponto/motor_calculo_v2.py:2361

### 1. Repasse de `_d_a`

**Sim.** O laço recebe `_d_a` em `:2801`, pula o dia ausente e seleciona os turnos do juiz com `t.data_turno == _d_a` em `:2802–2806`. A chamada em `:2836` pode receber `dia_jornada=_d_a` diretamente. `calcular_periodo` já aceita esse argumento, e o laço mensal já o usa. `app/ponto/motor_calculo_v2.py:2740–2742,2795–2806,2833–2836,3018,3501,3848–3849`

### 2. Fallback e censo de chamadas

O fallback está em `:2250`: `dia or localizar(referencia).date()`. Antes dele, `:2249` usa `dia_jornada` ou procura a entrada no mapa do juiz. O ramo L-084 e o caso sem qualquer referência já retornam `(0.0, 0.0)` antes da consulta à régua. `app/ponto/motor_calculo_v2.py:2226–2253`

Retirar só o fallback civil deixa `None` chegar à régua quando faltar o dia e for preciso buscar a tolerância. Para regime CCT, `regua_para` levanta `TypeError` explícito. Nos demais regimes, `REGUA_LEGAL` segue sendo usada e ainda pode haver desconto. Com tolerância já fornecida, a consulta é pulada e as pontas ainda podem ser descontadas. A exposição do erro aos operadores em produção está [nao verificado]. `app/ponto/motor_calculo_v2.py:2244–2253` · `app/ponto/tolerancia.py:24–30` · `app/core/regua_cct.py:318–321,401–411`

Sem lei nova, cabe **declarar a pontualidade não decidida quando falta o dia necessário ao julgamento**, sem lançar desconto nem registrar zero como resultado julgado. O calculador já tem esse comportamento: registra o motivo e retira as duas rubricas do resultado. Quando a consulta à CCT recebe uma data ausente, a própria régua já torna o erro explícito. `x_aval.txt:1` · `app/ponto/calculador/regras.py:963–983` · `app/core/regua_cct.py:318–321`

| Chamador direto | Dia que passa |
|---|---|
| `_julgar_pontualidade`, chamado pelo Comercial e pelo 12x36 com escala | **Omite `dia_jornada`.** Passa só a tolerância, que já foi calculada pelo dia de `_dia_do_turno_do_par(entrada)[0]`, inclusive pelo civil se faltar chave. `app/ponto/motor_calculo_v2.py:1038–1040,2360–2365,2461–2467,3601,3859` |
| Zona 5 do Partido, herdada pelo Partido Noturno | **Passa `dia_jornada=dia`** e a tolerância desse dia. Lê o dia publicado no resultado mensal, cuja origem ainda admite data civil. `app/ponto/motor_calculo_v2.py:2661,3009,3238–3249,3364–3372,3862–3869` |
| `pontualidade_do_dia` do calculador, por `_ContextoPontualidade` | **Passa `dia_jornada=dia`** e a tolerância recebida ou resolvida pelo calculador. As duas rotas lêem o dia alimentado pelo resultado, sujeito à mesma origem mensal. `app/ponto/calculador/regras.py:114,223,276–279,965–969` · `app/ponto/calculador/alimentacao.py:256–279,606–627` · `app/ponto/calculador/periodo.py:464–466,592–612,808–813` · `app/ponto/motor_calculo_v2.py:2661,3009` |
| Testes diretos da L-084 e espião do 12x36 | Os dois testes diretos omitem o argumento e preenchem o mapa do juiz. O espião repassa os argumentos do 12x36, que omite o dia. `app/ponto/tests/test_l084_acusa_com_dia.py:22–39` · `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:47–58` · `app/ponto/motor_calculo_v2.py:2466–2467` |

### 3. Veredito

**DIVERGE no item (4), pelo proibido de default fora do juiz.** O aval já manda retirar `:2250`. Mesmo após essa retirada e o repasse em `:2836`, a pontualidade ainda pode consultar a CCT com data civil por `:2361–2362` via `:1040`. Além disso, `:2661` pode publicar o civil como dia da jornada, e `:2235` volta ao mapa cru até quando o chamador passou um dia explícito, podendo deixar o relato L-084 sem dia. O bloqueio é o caminho que sobra até a régua. `x_aval.txt:1` · `app/ponto/motor_calculo_v2.py:1040,2235,2250,2361–2362,2661,2836,3370–3372`

O aval condiciona o pouso ao fim do comboio e veda tocar `GUARDA_COMPETENCIA`, cuja trava está em `fechamento.py`. Estado do comboio e efeito em produção [nao verificado]. `x_aval.txt:1` · `app/ponto/services/fechamento.py:39–53,747–779`

## 12/12 08:33 · sessao ca4fea4a2617 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 11 | proximo: devolver as divergencias ao chat antes da proxima volta | onde: x_avais.txt:1

# CONFERE-NOITE-1112-0020 — TOLERANCIA-SEM-LEITOR

**Cinco avais conferidos.** A contagem distingue divergências de texto, contrato e implementação. A cópia fornecida e a c10 são referências distintas. A c10 foi examinada pelo laudo anexo. `x_avais.txt:1–9` · `x_backlog_linha.txt:1` · `x_verif_c10_r.md:3`

A numeração abaixo usa o LEIS vivo, incluindo as duas linhas novas da L-031. Na cópia do commit, a linha 80 ainda contém a L-032. `x_leis_vivo.md:79–82` · `app/docs/LEIS.md:79–80`

## 1. COMBOIO-PELA-REGRA-1012-2130

**CONFERE — autorização do motor e invariante (a).** O aval libera o motor dentro do escopo e proíbe juiz novo. A emenda da L-126 retirou o motor dos proibidos. A L-002 determina autoridade única e a L-011 condiciona o nascimento de juiz. Os juízes de turno, marco, intervalo e tolerância já estão declarados. `x_avais.txt:1` · `x_leis_vivo.md:60,69,149` · `app/core/juizes.py:215–225`

**DIVERGENCIA 1 — invariante (c), indenização exclusivamente pela flag.**

- Aval 2130 — “indenizacao SO pela flag intervalo_indenizavel”. `x_avais.txt:1`
- L-031 complemento — “qualquer que seja `TipoEscala.intervalo_indenizavel`; a flag decide so o intervalo NAO BATIDO”. `x_leis_vivo.md:80`
- O aval 0015 mantém os quatro invariantes e exige que **60 devidos / 59 batidos pague 1 minuto**. Com flag `False`, as duas formulações dão respostas diferentes. `x_avais.txt:6–9`

**DIVERGENCIA 2 — invariante (d), momento do DIFF e condição de parada.**

- Aval 2130 — “DIFF na sombra e opus final antes do pouso”, com “PAREI so em lei ou !”. `x_avais.txt:1` [nao verificado]
- Corte 529 — “antes de curar, dizer no RELATO o que o corpo faz hoje e DIFF na sombra comp 11; diferenca > 0 = PAREI com numero”. `x_cortes_obra.txt:2` · `app/docs/CORTES.md:529`
- A mesma condição consta do item RC1-4-TOLERANCIA-58. O aval 2130 não declara a substituição desse corte. A execução prévia do DIFF está [nao verificado]. `app/docs/BACKLOG.md:798` · `x_verif_c10_r.md:52`

**DIVERGENCIA 3 — invariante (b), data civil e defaults.**

- Aval — “nenhum default fora do juiz, nenhuma data civil como fallback (sem dia julgado = 'nao sei')”. `x_avais.txt:1`
- Cópia — `_dia_turno_juiz.get(entrada_local, entrada_local.date())`, substituição de pares pela data civil e intervalo indisponível convertido em zero. `app/ponto/motor_calculo_v2.py:727–735,1485–1507,2663`
- C10 — o laudo registra **20 minutos de HE50 sem causa** quando falta a decisão de folga, previsto ausente representado por zero, cadastro ausente memorizado como zero e seleção sem turno único. `x_verif_c10_r.md:14–17,44`

A L-085 determina que “A JORNADA PERTENCE AO DIA DE INICIO”. A L-020 preserva dia e marcos congelados. `x_leis_vivo.md:71,119`

**DIVERGENCIA 4 — tolerância cadastrada versus corpo do commit.** [nao verificado]

- Contrato — atraso e HE pela mesma régua do Sindicato, vazio em **5/10**, sem tolerância por turno. `x_backlog_linha.txt:1` · `app/docs/PROMPTS.md:3635`
- Cópia — os dois campos constam em `SEM_EFEITO_NO_CALCULO`. O motor declara **10/20**, aplica 10 por marca e multiplica a tolerância semanal de HE pelos dias apurados. `app/core/regua_cct.py:72–87` · `app/ponto/motor_calculo_v2.py:51–61,2259–2263,3462–3465`
- O pintor também importa o 10 fixo. No exemplo semanal do dossiê, **2.655 − 2.640 = 15**, abaixo do limite antigo de 50. Resultado registrado **0**, esperado **15 HE50**. `app/escala/utils.py:300–312` · `x_dossie.md:9–13`

**DIVERGENCIA 5 — contrato do dossiê versus teto da L-093.**

- Dossiê — partido misto exige **8 minutos de atraso e 4 de HE50** nas rubricas finais. `x_dossie.md:30,37,53`
- L-093 — “`atraso + saida antecipada` do DIA nunca passam de `(previsto do dia - trabalhado do dia)`”. `x_leis_vivo.md:113`
- O próprio exemplo tem **480 − 476 = 4** de teto. O código aplica esse teto após a apuração do partido. A c10 registra **4 de atraso e 0 de HE** para o misto. `app/ponto/motor_calculo_v2.py:1334–1344,3477–3480` · `x_verif_c10_r.md:38`

O comercial misto também exige **6 de atraso e 15 HE50**, embora o saldo trabalhado exceda o previsto em 9 minutos. `x_dossie.md:17` · `x_leis_vivo.md:113`

**CONFERE — escritor único, com lacuna de comprovação.** A exigência de um escritor para `PeriodoCalculo.c9` acompanha a L-007. A classe da cópia não declara esse campo. O escritor da árvore integrada permanece [nao verificado]. `x_avais.txt:1` · `x_leis_vivo.md:65` · `app/ponto/motor_calculo_v2.py:208–277` · `x_verif_c10_r.md:19`

**CONFERE — GUARDA_COMPETENCIA e DINHEIRO.** O veto a tocar a guarda coincide com a L-113 × DINHEIRO 2. A cópia guarda **09/2026**, com a retirada de 10 documentada. O laudo declara a guarda inalterada na c10. `x_avais.txt:1` · `x_leis_vivo.md:157–158` · `app/ponto/services/fechamento.py:39–53,1079–1087` · `x_verif_c10_r.md:50`

**CONFERE — ordem de pouso.** TOLERANCIA depois de PAR+INTERVALO consta também do contrato vivo. `x_avais.txt:1` · `x_backlog_linha.txt:1` [nao verificado]

## 2. CCT-INTERVALO-1012-2215

**CONFERE — correspondência documental interna.** As cláusulas 35, 36 e 25, o cadastro de 30/60, os 50%, a periculosidade habitual, a atribuição dos reais ao Domínio e o tratamento próprio do SDF constam do LEIS vivo. `x_avais.txt:2` · `x_leis_vivo.md:80–81`

O conteúdo integral do PDF, inclusive a afirmação de que nada dispõe sobre gozo parcial, está [nao verificado]. O anexo identifica o caminho externo, sem fornecer o documento. `x_avais.txt:2`

**DIVERGENCIA 6 — devido cadastrado versus piso do código.**

- Aval — “devido = o do cadastro (30 ou 60)”. `x_avais.txt:2–3,7`
- Código — `return max(self.intrajornada_cadastrada, piso_intervalo_art71(previsto))`, salvo precedência do perfil. Acima de 360 minutos, o piso retorna 60. `app/ponto/motor_calculo_v2.py:2077–2084` · `app/escala/models.py:17–21`
- Para **30 cadastrados / 20 batidos**, o complemento manda **10**. Nesse ramo da cópia, sem perfil e com previsto superior a 360, a conta produz **40**. `x_leis_vivo.md:80` · `app/ponto/motor_calculo_v2.py:3075–3085`

**Ambiguidade associada.** A cópia possui testes de cadastro de **15, 90 e 160 minutos**, além da precedência de `PerfilApuracao`. O aval limita sua descrição a 30 ou 60. O tratamento dos demais valores por esse aval está [nao verificado]. `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:56–59,115–141` · `app/ponto/motor_calculo_v2.py:961–968` · `x_avais.txt:2`

## 3. L031-ALINHA-1012-2310

**CONFERE — endereço literal da lei viva.** A linha 80 contém “SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia”. A referência dos avais 2310 e 2315 confere no anexo vivo. `x_avais.txt:3–4` · `x_leis_vivo.md:80`

**DIVERGENCIA 7 — tolerância indenizatória ainda aplicada.** [nao verificado]

- Aval — “suprimido = devido - batido, sem tolerancia”. `x_avais.txt:3`
- Código — `TOLERANCIA_INTRA_MIN = 10`. O 12×36, partido e comercial descartam supressões de até 10 minutos. `app/ponto/motor_calculo_v2.py:66–69,3084–3085,3287–3292,3540–3543`
- **60/50 → 10** pela lei, **0** nesses ramos. Para **60/59**, o laudo da c10 registra **0 indenizado**, frente ao **1** exigido na integração. `x_leis_vivo.md:80` · `x_avais.txt:9` · `x_verif_c10_r.md:23`

**CONFERE — proibição anterior sobre intervalo não batido, expressamente corrigida.** O 2310 proibia mexer nele. O 0015 identifica essa proibição como erro do chat e atribui o núcleo à INTERVALO. A oposição histórica está expressa nos dois textos. `x_avais.txt:3,6–7`

**CONFERE — reais, piso curto, DIFF e opus.** As restrições e a medição das empresas 2, 3 e 4 reaparecem no aval 0015. Execução e resultados [nao verificado]. `x_avais.txt:3,7,9` · `x_verif_c10_r.md:52`

## 4. RESPOSTAS-1012-2315

**CONFERE — item 1, AUDITA-252.** A referência aproximada a `turnos.py:490–504` descreve o caso e a cura de 09/09. O piso efetivo é **15 minutos**. O teste exige **60 indenizados**, em vez dos 58 produzidos pela contagem dos dois minutos. `x_avais.txt:4` · `app/ponto/turnos.py:482,490–505,520–529` · `app/ponto/tests/test_bug100_intra_da_autoridade.py:87–99`

Quantidade de colaborador-dias excluídos na competência 11 [nao verificado]. `x_avais.txt:4`

**CONFERE — item 2, SDF.** O 2315 segurava a alteração até a leitura da cláusula 25. A lei viva e o 0015 registram **0 minutos indenizados** condicionado ao cadastro próprio, com implantação posterior quando ausente. `x_avais.txt:4,7` · `x_leis_vivo.md:81`

**CONFERE — item 3, B3 ATELA, quanto ao escopo.** O item nomeia ATELA. A autorização não identifica TOLERANCIA como beneficiária. O rearme e os recibos `acc6adcd8` e `a6ed9bbd` estão [nao verificado]. `x_avais.txt:4` · `bin/disjuntor.py:250–251,2458`

## 5. COMBOIO-ESCOPO-1112-0015

**CONFERE — item (a).** Atribuição exclusiva das regras de intervalo à INTERVALO e cálculo da pausa parcial conforme o complemento. Persistem as divergências 1, 6 e 7. `x_avais.txt:6–7` · `x_leis_vivo.md:80`

**DIVERGENCIA 8 — item (b), flag exigida versus condição de cadastro.**

- Aval — `True` indeniza o suprimido e `False` representa pré-assinalado sem indenização. `x_avais.txt:7`
- A L-031 contém essa regra, mas seu ESTADO registra “leitura da flag adiada ate virar cadastro com trilha”. `x_leis_vivo.md:79`
- A cópia declara `default=False`, registra que a flag ainda não constitui cadastro declarado com trilha e mantém teste estrutural contra sua leitura pelo motor. `app/escala/models.py:108` · `app/core/juizes.py:1262–1266` · `app/ponto/motor_calculo_v2.py:925–930` · `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:156–179`

O cumprimento da condição de cadastro com trilha está [nao verificado]. `x_leis_vivo.md:79`

**CONFERE — item (c), SDF.** A lei viva diz literalmente “sem esse cadastro a regra nao entra”. A origem nela indicada é o 2335, substituído integralmente pelo 0015, que conserva o conteúdo referente ao SDF. `x_avais.txt:6–7` · `x_leis_vivo.md:81`

**DIVERGENCIA 9 — item (d), alcance da pendência que barra o export.**

- Aval — “pendencia ou cadastro ausente” vira “nao sei” e “a porta do export barra com a lista”. `x_avais.txt:7`
- L-033 — “dia com entrada E saida batidas e so a batida de intervalo faltando e PAGAVEL, e a pergunta ao colab segue aberta sem bloquear”. `x_leis_vivo.md:83`
- A cópia contém isenção expressa para `FURO_PARCIAL` exclusivamente de pausa. O aval não distingue essa pergunta aberta das pendências que barram o export. `app/folha/export.py:1238–1253,1284–1299`

**DIVERGENCIA 10 — item (d), garantia de permanência no mensal e TXT.**

- Aval — “nunca tira o colab do mensal nem do TXT”, citando `folha/views.py:182`. `x_avais.txt:7`
- A linha 182 existe e chama o recálculo. A função usa `propagar_falha=False` por padrão, registra a exceção e executa `continue`. A montagem do TXT recebe os objetos devolvidos. `app/folha/views.py:181–188,234–237` · `app/ponto/services/fechamento.py:627–631,1529–1537`
- A classificação também pode emitir `status='fora'` por `cadastro_zero` ou `furo_espelho`. `app/folha/export.py:1062–1089`
- Na c10, o laudo registra **0,5 h gravada** com `extras_50=None` no leitor e ausência de ligação da lista de pendências ao portão. `x_verif_c10_r.md:11,42–43`

**DIVERGENCIA 11 — escritor exclusivo da pausa versus alterações da TOLERANCIA.**

- Aval — “INTERVALO-PRE-ASSINALADO-CONTRATO = escritor UNICO das regras de intervalo no comboio”. `x_avais.txt:7`
- Contrato da TOLERANCIA — proíbe mexer em `TOLERANCIA_INTRA_MIN` e restringe a obra à régua cadastrada de atraso e HE. `app/docs/PROMPTS.md:3635`
- C10 — o laudo identifica teto novo de HE acionado pela pausa suprimida, mudança do caso de **10/22 para 0/12** e do partido misto de **4 para 0 HE**. `x_verif_c10_r.md:13,31–34,38`
- A base da cópia calcula o limite mediante `min(_supr, self._intervalo_descontado_no_dia(quando))`. `app/ponto/motor_calculo_v2.py:2038–2056,3151–3157`

**CONFERE — divisão da PAR.** O 0015 devolve suas regras de intervalo à base e conserva dia do par, falta/DSR, pendência no partido e publicação sem veredito. A L-085 atribui jornada e DSR ao dia de início. O contraexemplo `verif_c35`, o esperado `600/0/90` e a tabela `verif_c44` estão [nao verificado]. `x_avais.txt:8–9` · `x_leis_vivo.md:119`

## Referências e limites da conferência

| Referência | Conferência |
|---|---|
| `validacao.py:610` do BACKLOG vivo | Endereço deslocado. A linha fecha uma pergunta. A declaração sobre tolerância encontra-se em `app/chamados/services/validacao.py:1240–1253`. `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610` |
| `BACKLOG.md:797` do dossiê | Endereço deslocado. A linha trata do integrador. O corte de tolerância está na 798. `x_dossie.md:53` · `app/docs/BACKLOG.md:797–798` |
| Cortes 361 e 620 | **CONFERE.** Tratam, respectivamente, da soma do cartão e da medição de tela. Seus vetos à tolerância pertencem a esses contextos. `x_cortes_obra.txt:1,3` · `app/docs/CORTES.md:361,620` |
| Certificação e dinheiro | **CONFERE.** A L-114 separa bateria e impacto. A L-113 × DINHEIRO 2 conserva a guarda e exige publicação prévia do impacto de ato de frota. `x_leis_vivo.md:156–158` |
| Evidência de execução | Brief original, PDF integral, DIFF sombra da competência 11, lista SDF, AUDITA-252, árvore integrada, suíte ORM e opus final [nao verificado]. `x_backlog_linha.txt:1` · `x_avais.txt:2,4,9` · `x_verif_c10_r.md:52` | [nao verificado]

**Resultado — 11 divergências numeradas.** O laudo c10 registra três bloqueios ainda abertos, referentes a pausa, publicação das pendências e seleção/defaults. `x_verif_c10_r.md:1–3`

Relatório apresentado nesta resposta, sem criação de `r.md`, conforme a restrição de somente leitura.

## 12/12 08:33 · sessao f031a4cc328a · PAR-PELO-TURNO · construtor · origem=Code

A p33 corrige os nove apontamentos do anexo em seis pontos. Removi o import sem uso e amarrei as oito capturas por argumentos padrão em cinco lambdas. Os dois imports locais de `marco_no_dia`, os casos de teste, os valores esperados e as asserções foram preservados. [r.md](/home/ronald/wt-codex-par-pelo-turno-083500/app/r.md:3) [nao verificado]

Os mutantes consistem em recolocar o import para provocar F401 e retirar, de cada lambda, os argumentos padrão adicionados para provocar B023. O relatório detalha as seis reversões. [r.md](/home/ronald/wt-codex-par-pelo-turno-083500/app/r.md:12)

Ruff, suíte, mutantes e equivalência em execução [nao verificado]. A mensagem de commit está no último bloco do relatório. [r.md](/home/ronald/wt-codex-par-pelo-turno-083500/app/r.md:23) [nao verificado]

## 12/12 08:28 · sessao aa74378bc8c4 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 4 | proximo: devolver divergencias ao chat | onde: x_verif_c10_r.md:1

**Base da conferência.** O dado raspado não fornece números de linha para `x_avais.txt`, `x_leis_vivo.md` nem para o código do commit. Assim, a existência literal das leis citadas, sua correspondência com o contrato e as referências do código ficam **[nao verificado]**. O relatório c10 fornece referências de código, mas não substitui a leitura direta desses arquivos. **[nao verificado]** [nao verificado]

| Aval | Veredito e confronto |
|---|---|
| **COMBOIO-PELA-REGRA-1012-2130** | **DIVERGENCIA — invariantes (b) e (c), e escopo do comboio.** O aval exige ausência de defaults sem juiz e afirma que o desconto da pausa segue cadastro/flag, sob as leis citadas. O relatório c10 registra cadastro ausente ainda virando zero sem causa, seleção sem turno único, além de mudança que limita HE pela pausa e que classifica como fora do escopo da obra INTERVALO. `x_verif_c10_r.md:1` `x_verif_c10_r.md:13` `x_verif_c10_r.md:14` `x_verif_c10_r.md:15` **A correspondência literal com L-031/L-032 e o contrato vivo: [nao verificado].** |
| **CCT-INTERVALO-1012-2215** | **DIVERGENCIA — confirmação da fonte e execução.** O aval condiciona a execução à conferência do PDF e prevê cálculo pelo cadastro. A conferência no PDF externo e o conteúdo das cláusulas são **[nao verificado]** no dado raspado. Além disso, o relatório c10 encontra tolerância de 10 minutos ainda aplicada à indenização e mede 0 indenizado no caso de 60 devidos/59 batidos, enquanto o aval espera 1 minuto indenizado nesse caso. `x_verif_c10_r.md:1` `x_verif_c10_r.md:17` **Se a cláusula citada diz o que o aval afirma: [nao verificado].** | [nao verificado]
| **L031-ALINHA-1012-2310** | **DIVERGENCIA — “proibido mexer no intervalo não batido”.** O aval posterior, COMBOIO-ESCOPO, declara que essa proibição foi erro do chat e inclui o intervalo não batido no núcleo desta obra. `x_avais.txt` (posição exata: **[nao verificado]**). O relatório c10 aponta mudança de escopo envolvendo pausa e flag, e alega que o limite de HE pela pausa pertence à obra INTERVALO. `x_verif_c10_r.md:17` **Qual texto do código corresponde a cada cláusula: [nao verificado].** |
| **RESPOSTAS-1012-2315** | **DIVERGENCIA — itens 1 e 4 do aval COMBOIO-ESCOPO.** O aval manda medir o piso de par interno curto sem alterá-lo; o relatório diz que o piso permanece idêntico à base, mas não há medição de frota apresentada. `x_verif_c10_r.md:17` A exigência de que pendência nunca retire o colaborador do mensal/TXT nem impeça sua publicação conflita com o achado de que uma exceção pode fazer o fechamento pular o colaborador e de que a porta do TXT não consome a lista nova de pendências. `x_verif_c10_r.md:1` `x_verif_c10_r.md:22` `x_verif_c10_r.md:23` **Linhas literais do aval, do contrato e do código: [nao verificado].** |

**Ambiguidades que exigiriam decisão do construtor:** como tratar a exceção que pula o colaborador diante da regra de mão única do aval; como conciliar a seleção ainda sem turno único com a exigência de um único juiz; e como aplicar a regra SDF sem cadastro, dado que o aval prevê “próxima fatia” e o relatório não verifica esse cadastro nem a composição final. `x_verif_c10_r.md:14` `x_verif_c10_r.md:15` `x_verif_c10_r.md:23` **Referências literais correspondentes no código e no contrato: [nao verificado].**

**Conflito entre avais vigentes:** RESPOSTAS-1012-2315 substitui RESPOSTAS-1012-2305, mas o COMBOIO-ESCOPO-1112-0015 substitui L031-ALINHA-1012-2335 e corrige expressamente a proibição de mexer no intervalo não batido. A cronologia e a vigência literal desses registros em `x_avais.txt` não podem ser confirmadas por linhas do arquivo no dado fornecido. **[nao verificado]**

## 12/12 08:27 · sessao 01da1d729975 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 5 | proximo: devolver as divergencias ao chat antes da proxima volta | onde: x_avais.txt:7

A conferência abaixo usa `x_leis_vivo.md` como o texto vivo fornecido. O arquivo `app/docs/LEIS.md` da cópia é diferente. A cópia não tem metadados Git acessíveis; sua identidade com o hash informado está [nao verificado]. O PDF da CCT não está disponível no caminho indicado; seu conteúdo está [nao verificado]. Não criei `r.md`, conforme a instrução de somente leitura. (`x_avais.txt:2`; `x_leis_vivo.md:80`; `app/docs/LEIS.md:80`)

**DIVERGÊNCIA 1 — flag como condição de toda indenização.** O COMBOIO diz “indenizacao SO pela flag `intervalo_indenizavel`”. O complemento vivo da L-031 diz que a pausa **batida a menor** indeniza o suprimido “qualquer que seja” a flag e que ela decide **só o intervalo não batido**. O escopo posterior também distingue os dois casos. (`x_avais.txt:1`; `x_leis_vivo.md:80`; `x_avais.txt:7`)

**DIVERGÊNCIA 2 — bloqueio do export e furo só de intervalo.** O COMBOIO-ESCOPO diz que pendência ou cadastro ausente vira “não sei” e que “a porta do export barra com a lista”. A L-033 viva diz que o dia com entrada e saída batidas e apenas intervalo faltante é pagável, com a pergunta aberta **sem bloquear**. O aval não distingue expressamente esse furo da pendência que mandou barrar; o construtor teria de decidir o alcance. (`x_avais.txt:7`; `x_leis_vivo.md:83`)

**DIVERGÊNCIA 3 — referência ao complemento no código da cópia.** L031-ALINHA e RESPOSTAS citam `LEIS.md:80` como a L-031 complemento. Ela existe no texto **vivo fornecido**, nessa linha; na cópia, `app/docs/LEIS.md:80` é a L-032, não o complemento. A referência confere para o anexo vivo, não para o arquivo da cópia. (`x_avais.txt:3`; `x_avais.txt:4`; `x_leis_vivo.md:80`; `app/docs/LEIS.md:80`)

**DIVERGÊNCIA 4 — referência do contrato da obra.** O BACKLOG atribui a `chamados/services/validacao.py:610` a declaração de que os campos de tolerância não chegam ao cálculo. Na cópia, essa linha executa `perg.fechar_por_admin(autor)`; uma declaração sobre `tolerancia_marcacao_min` aparece na linha 1240. A afirmação sobre os dois campos no cálculo inteiro não fica provada por essa última linha. (`x_backlog_linha.txt:1`; `app/chamados/services/validacao.py:610`; `app/chamados/services/validacao.py:1240`)

**DIVERGÊNCIA 5 — resultado do dossiê e teto da L-093.** Para o caso misto do partido, o dossiê pede **8 min de atraso e 4 min de HE50** e registra que o teto atual reduziria o atraso para **4 min**. A L-093 viva determina que atraso mais saída antecipada não ultrapassem previsto menos trabalhado; o próprio dossiê informa essa diferença como `480 − 476 = 4`. O dossiê atribui o resultado de 8 a “C”, mas o texto literal de C não foi fornecido para conferir eventual alteração da L-093. (`x_dossie.md:27`; `x_dossie.md:34`; `x_leis_vivo.md:113`; [nao verificado])

**COMBOIO-PELA-REGRA-1012-2130**

- **CONFERE:** a proibição de juiz novo acompanha a trava de nascimento de autoridade; o escritor único de estado acompanha a L-007. A existência e unicidade efetiva do escritor de `PeriodoCalculo.c9` na integração estão [nao verificado]. (`x_avais.txt:1`; `x_leis_vivo.md:60`; `x_leis_vivo.md:64`; `x_verif_c10_r.md:23`)
- **CONFERE:** a proibição de tocar `GUARDA_COMPETENCIA` é compatível com a proteção escrita para as competências nela cadastradas. A ausência de alteração na árvore integrada está [nao verificado]. (`x_avais.txt:1`; `x_leis_vivo.md:151`)
- **CONFERE:** a L-032 diz que o intervalo cadastrado sai da jornada; a ressalva sobre indenização pela flag é a divergência 1. (`x_avais.txt:1`; `x_leis_vivo.md:82`)
- **CONFERE:** DIFF na sombra e opus final antes do pouso são exigidos pelo aval; sua execução está [nao verificado]. As demais condições de dinheiro continuam escritas nas leis aplicáveis. (`x_avais.txt:1`; `x_leis_vivo.md:116`; `x_leis_vivo.md:148`; `x_leis_vivo.md:151`) [nao verificado]

**CCT-INTERVALO-1012-2215**

- **CONFERE no texto vivo:** o complemento da L-031 contém devido pelo cadastro, suprimido igual à diferença, adicional de 50%, periculosidade habitual na base e valor em reais do Domínio. A leitura direta das cláusulas 25, 35 e 36 no PDF está [nao verificado]. (`x_avais.txt:2`; `x_leis_vivo.md:80`; `x_leis_vivo.md:81`)
- **CONFERE quanto à sequência:** o aval inicialmente manda registrar SDF sem mudar o motor; o COMBOIO-ESCOPO posterior descreve sua regra por cadastro e mantém a ausência do cadastro para a próxima fatia. A implementação e a existência desse cadastro estão [nao verificado]. (`x_avais.txt:2`; `x_avais.txt:7`; `x_leis_vivo.md:81`)

**L031-ALINHA-1012-2310**

- **CONFERE no vivo:** devido de 30 ou 60 pelo cadastro, diferença sem tolerância e restrição sobre a base em reais correspondem ao complemento. A referência à cópia tem a divergência 3. (`x_avais.txt:3`; `x_leis_vivo.md:80`)
- **CONFERE quanto à substituição expressa:** o COMBOIO-ESCOPO chama de erro a proibição anterior de mexer no intervalo não batido e designa INTERVALO como escritora dessas regras. (`x_avais.txt:3`; `x_avais.txt:7`)
- **Ponto a devolver ao chat, sem resolver:** o aval mantém o piso para o par de dois minutos, enquanto o complemento formula `devido − batido`; o código exclui pares abaixo de 15 minutos da lista de intervalos. A aplicação conjunta ao par `S01:00/E01:02` depende de saber se “batido” no complemento significa qualquer par de batidas ou apenas intervalo reconhecido pelo juiz. (`x_avais.txt:3`; `x_leis_vivo.md:80`; `app/ponto/turnos.py:520`; `app/ponto/turnos.py:528`)

**RESPOSTAS-1012-2315**

- **CONFERE:** o trecho citado de `turnos.py` descreve o caso `S01:00/E01:02` e a cura do par interno curto; o código aplica o piso de 15 minutos. A quantidade de colab-dias da competência 11 está [nao verificado]. (`x_avais.txt:4`; `app/ponto/turnos.py:488`; `app/ponto/turnos.py:520`)
- **CONFERE quanto à sequência:** a suspensão de mudança para SDF é anterior ao COMBOIO-ESCOPO e à L-031 SDF fornecida como viva. A leitura da cláusula 25 e o estado efetivo de B3 e dos laudos citados estão [nao verificado]. (`x_avais.txt:4`; `x_avais.txt:7`; `x_leis_vivo.md:81`)

**COMBOIO-ESCOPO-1112-0015**

- **CONFERE:** a divisão entre batida a menor e não batido, inclusive `True` e `False`, corresponde aos textos vivos da L-031 e seu complemento. A tensão da instrução geral de export com a L-033 está na divergência 2. (`x_avais.txt:7`; `x_leis_vivo.md:79`; `x_leis_vivo.md:80`)
- **CONFERE:** SDF com zero minutos indenizados, reconhecido por cadastro e sem antecipar a regra quando o cadastro falta, corresponde à L-031 SDF. A existência do cadastro e seu leitor estão [nao verificado]. (`x_avais.txt:7`; `x_leis_vivo.md:81`)
- **CONFERE:** a atribuição exclusiva das regras de intervalo à obra INTERVALO e a retirada desses casos da PAR estão escritas no aval; a conformidade dos diffs e da árvore integrada está [nao verificado]. O verificador fornecido relata bloqueio de escopo na c10, mas essa árvore não está disponível para reprodução nesta cópia. (`x_avais.txt:7`; `x_avais.txt:8`; `x_verif_c10_r.md:2`)
- **CONFERE:** o caso de **60 devidos e 59 batidos = 1 minuto suprimido** acompanha o complemento vivo, para intervalo reconhecido. Na cópia, o motor ainda zera supressão de até 10 minutos: isso é estado anterior à cura, não prova de que o aval autorize mantê-lo. (`x_avais.txt:9`; `x_leis_vivo.md:80`; `app/ponto/motor_calculo_v2.py:3080`; `app/ponto/motor_calculo_v2.py:3084`)
- **CONFERE:** o aval proíbe mudar a base em reais/Domínio e exige verificação, integração, DIFF e opus na sequência declarada; os resultados desses atos estão [nao verificado]. (`x_avais.txt:9`; `x_leis_vivo.md:80`)

Não há, nos trechos conferidos, autorização expressa para reescrever DNA de célula ou criar outro juiz; a conformidade de uma implementação ainda não integrada com célula soberana e escritor único permanece [nao verificado]. (`x_leis_vivo.md:69`; `x_leis_vivo.md:64`; `x_avais.txt:1`)

## 12/12 08:26 · sessao 0771714de304 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 12 | proximo: devolver os 12 achados ao chat antes da proxima volta do construtor | onde: x_avais.txt:7

**CONFERE-NOITE-1112-0020.** Usei o `x_leis_vivo.md` como lei vigente e a linha anexada do BACKLOG como contrato da obra. As citações à c10 indicam resultados da sonda fornecida. A identidade da cópia local com o hash informado e o `brief_c1.md` ficam [nao verificado]. O conteúdo de `r.md` está nesta resposta, conforme a instrução de só leitura. `x_backlog_linha.txt:1` `x_verif_c10_r.md:3`

## COMBOIO-PELA-REGRA-1012-2130

- **CONFERE — escopo, substituição e ordem.** O aval libera o motor dentro do escopo de cada obra e substitui expressamente os itens 1, 2 e 4 do `2110` e o bloco `2120`. A referência histórica a `:2836` no BACKLOG não é uma autorização vigente por linha. Na cópia, `:2836` é a guarda de um par já pago. O contrato anterior também reserva a tolerância “por turno” para outra fatia e põe o pouso depois de PAR+INTERVALO. `x_avais.txt:1` `x_backlog_linha.txt:1` `app/ponto/motor_calculo_v2.py:2836` `app/docs/PROMPTS.md:3635`
- **DIVERGENCIA 1 — (c), alcance da flag.** O aval diz “indenizacao SO pela flag `intervalo_indenizavel`”. A L-031 original dá esse papel à flag para intervalo **não batido**. O complemento manda indenizar o intervalo **batido a menor** qualquer que seja a flag. A L-032 sustenta o desconto do intervalo cadastrado. O corte que remete ao art. 58 §1 fixa 5 min por marca e 10 no dia, e o complemento exclui a tolerância da indenização por pausa curta. `x_avais.txt:1` `x_leis_vivo.md:79–82` `app/docs/CORTES.md:529`
- **DIVERGENCIA 2 — (b), data civil e defaults.** O aval exige “sem dia julgado = ‘nao sei’”. A cópia devolve `_dia_t or _ent.date()` e converte ausência ou erro na leitura da pausa em zero. Na c10, a sonda ainda registra conversão civil nas consultas, 20 min de HE50 sem causa quando falta o estado de folga e a janela está inativa, e previsto ausente que chega como zero. `x_avais.txt:1` `x_leis_vivo.md:119` `app/ponto/motor_calculo_v2.py:1052–1054` `app/ponto/motor_calculo_v2.py:1485–1506` `x_verif_c10_r.md:15–17` `x_verif_c10_r.md:44`
- **DIVERGENCIA 3 — (a), seleção paralela na c10.** O aval exige “nenhum juiz novo”. O juiz de pontualidade já está registrado, e a L-002 exige a mesma autoridade. A sonda registra **dois alinhamentos** num Comercial com turno julgado, um com o turno e outro sem ele para a volta da pausa. Registra também deltas obtidos por posição quando havia dois turnos e nenhum turno único. `x_avais.txt:1` `x_leis_vivo.md:60` `app/core/juizes.py:225` `x_verif_c10_r.md:14`
- **DIVERGENCIA 4 — escritor de `PeriodoCalculo.c9`.** O aval exige um escritor. A declaração de `PeriodoCalculo` na cópia não contém `c9`. A sonda relata que c9 e c10 têm a mesma classe e deixa o campo e seu escritor na integração [nao verificado]. O aval não identifica a porta canônica que o construtor deveria conferir pela L-007. `x_avais.txt:1` `x_leis_vivo.md:65` `app/ponto/motor_calculo_v2.py:208–266` `x_verif_c10_r.md:19`
- **DIVERGENCIA 5 — referência do contrato à ausência de leitor.** O BACKLOG aponta `chamados/services/validacao.py:610` como declaração de que os campos não chegam ao cálculo. Na cópia, essa linha chama `perg.fechar_por_admin(autor)`. A nota sobre a tolerância da CCT está em `:1240`, e o motor ainda aplica a constante em `:2259`. `x_backlog_linha.txt:1` `app/chamados/services/validacao.py:610` `app/chamados/services/validacao.py:1240` `app/ponto/motor_calculo_v2.py:2259–2263`
- **DIVERGENCIA 6 — contrato de tolerância, dossiê e L-093.** O dossiê exige **8 A e 4 HE50** nas rubricas finais do Partido misto. Para o próprio exemplo, o déficit é `480 − 476 = 4`. A L-093 limita **atraso + saída antecipada** a esse déficit, e a cópia aplica o teto. O dossiê atribui os 8 min ao “corte C”, mas o corte fornecido fixa 5/10 e não registra exceção à L-093. A precedência alegada pelo dossiê fica [nao verificado]. `app/docs/PROMPTS.md:3635` `x_dossie.md:30` `x_dossie.md:37` `x_dossie.md:53` `x_leis_vivo.md:113` `app/docs/CORTES.md:529` `app/ponto/motor_calculo_v2.py:1318–1344`
- **CONFERE — (d), Guarda, célula e DINHEIRO.** DIFF na sombra e opus antes do pouso são condições do aval. A L-114 define a bateria como certificado e o DIFF como impacto. A emenda da L-126 libera o motor ao construtor e mantém o opus final. O aval proíbe tocar `GUARDA_COMPETENCIA` e não autoriza apply ou reescrita do DNA congelado. Na c10, a sonda registra a Guarda e as portas de julgamento protegidas iguais à base. DIFF, opus e integração final [nao verificado]. `x_avais.txt:1` `x_leis_vivo.md:71` `x_leis_vivo.md:149` `x_leis_vivo.md:156` `x_leis_vivo.md:158` `.claude/skills/dinheiro-e-exportacao/SKILL.md:30–39` `x_verif_c10_r.md:50–52`

## CCT-INTERVALO-1012-2215

- **CONFERE — regra interna de cálculo.** O complemento da L-031 registra devido de 30 ou 60 pelo cadastro, suprimido igual a devido menos batido, adicional de 50%, periculosidade habitual na base e valor em reais no Domínio. Também registra pré-anotação pela cl. 36 e remete o SDF à regra própria. A íntegra do PDF, o silêncio da CCT sobre gozo parcial e o texto original do `2207` ficam [nao verificado]. A cláusula de conferência antes de executar coincide com o escopo literal da L-004. `x_avais.txt:2` `x_leis_vivo.md:62` `x_leis_vivo.md:80–81`

## L031-ALINHA-1012-2310

- **CONFERE — fórmula, referência e entregas.** `LEIS.md:80` confere **no vivo**. Ali, devido vem do cadastro e o suprimido é integral, sem tolerância. Na cópia, o piso que pode elevar o devido e o corte que zera até 10 min são os dois comportamentos apontados. O aval reserva a base em reais ao Domínio, manda apenas medir o piso curto e pede DIFF por empresa e opus. A execução dessas entregas [nao verificado]. `x_avais.txt:3` `x_leis_vivo.md:80` `app/ponto/motor_calculo_v2.py:2082–2084` `app/ponto/motor_calculo_v2.py:3080–3092`
- **DIVERGENCIA 7 — proibição sobre intervalo não batido.** O `2310` diz “proibido mexer no intervalo nao batido”. O `0015` chama essa proibição de erro e diz que o intervalo não batido “e o nucleo desta obra”, com a flag aplicando a L-031. O cabeçalho do `0015` substitui inteiro o `2335` e o corpo corrige expressamente esse ponto do `2310`. `x_avais.txt:3` `x_avais.txt:6–7` `x_leis_vivo.md:79`

## RESPOSTAS-1012-2315

- **CONFERE — (1), origem e localização do piso.** `turnos.py ~490–504` contém o relato da cura de 09/09 e o exemplo `S01:00/E01:02`. A execução do piso de 15 min está em `:482` e `:525–529`. O aval manda medir os dias retirados da competência 11. O total de `AUDITA-252` [nao verificado]. A fronteira entre esse piso e a fórmula está no achado 8. `x_avais.txt:4` `app/ponto/turnos.py:478–505` `app/ponto/turnos.py:525–529`
- **CONFERE — (2), SDF sob condição.** O `2310` e o `2315` seguram a mudança naquele momento. O vivo e o `0015` especificam zero para SDF reconhecido por cadastro e deixam o cadastro faltante para a fatia seguinte. A existência de cadastro SDF aplicável na integração [nao verificado]. `x_avais.txt:3–4` `x_avais.txt:7` `x_leis_vivo.md:81`
- **CONFERE — (3), alcance do B3.** O item registra o rearme de B3 ATELA e não lhe atribui regra de tolerância. A substituição integral do `2305` está declarada. O texto anterior, o laudo e os recibos `acc6adcd8` e `a6ed9bbd` ficam [nao verificado]. `x_avais.txt:4`

## COMBOIO-ESCOPO-1112-0015

- **CONFERE — (a)–(c), atribuições.** O complemento sustenta a fórmula de pausa curta e o caso de **60 devidos, 59 batidos, 1 indenizado** no comboio integrado. A L-031 sustenta `True` indenizar o suprimido e `False` pré-assinalar, sem HE de intervalo nem indenização, com a pergunta aberta. A L-031 (SDF) sustenta zero batido ou não, mediante cadastro. O critério de valor em reais permanece no Domínio. `x_avais.txt:7` `x_avais.txt:10` `x_leis_vivo.md:79–82`
- **DIVERGENCIA 8 — (a) e piso, fronteira ambígua.** O aval diz “suprimido = devido - batido, sem tolerancia” e também “S01:00/E01:02 segue 60, nao 58”. O complemento usa “batido” sem explicitar o piso. O código marca o par para geometria e o exclui da duração gozada. Se “batido” for a duração registrada, a fórmula dá **58**. Se for a duração aceita pelo piso, dá **60**. O aval fixa esse exemplo e deixa implícita a definição geral do operando. `x_avais.txt:4` `x_avais.txt:7` `x_leis_vivo.md:80` `app/ponto/turnos.py:501–529`
- **DIVERGENCIA 9 — (d), alcance da trava.** O aval diz “pendencia ou cadastro ausente” e manda a porta barrar o export com a lista. A L-033 diz que entrada e saída batidas com furo **só** de intervalo formam dia pagável, com a pergunta aberta “sem bloquear”. A cópia já distingue a pausa apagada de uma ponta em aberto. O aval deixa implícito se o furo isolado entra na lista bloqueante. `x_avais.txt:7` `x_leis_vivo.md:83` `app/folha/export.py:1258–1262` `app/folha/export.py:1274–1281`
- **DIVERGENCIA 10 — (d), mensal e TXT.** `folha/views.py:182` confere como chamada de recálculo em leitura. A chamada usa `propagar_falha=False`, a captura externa pode pular o colaborador e a montagem recebe apenas os objetos devolvidos. A sonda c10 registra que a lista de `pendencias_apuracao` não alimenta a porta de export. Isso diverge de conservar o colaborador e bloquear com lista. Efeito em produção [nao verificado]. `x_avais.txt:7` `app/folha/views.py:181–188` `app/folha/views.py:234–237` `app/ponto/services/fechamento.py:627–630` `app/ponto/services/fechamento.py:1529–1537` `x_verif_c10_r.md:42–43`
- **DIVERGENCIA 11 — (d), publicação do que já foi decidido.** No caso da sonda com dois períodos na mesma faixa diária, há **30 min de HE50 decididos e 0,5 h gravada**, mas o leitor devolve `extras_50=None` por causa da pendência do outro período. O “nao sei” visível apaga a parcela decidida da mesma rubrica na leitura, que a L-095 manda ler da lavratura. `x_avais.txt:7` `x_avais.txt:8` `x_leis_vivo.md:115` `x_verif_c10_r.md:11`
- **DIVERGENCIA 12 — escritor único de intervalo na c10.** O `0015` atribui as regras de intervalo à INTERVALO. A sonda registra que a c10 de TOLERANCIA acrescenta um teto de HE acionado pela pausa suprimida e injeta a tolerância na identificação da volta da pausa. A mudança de **15 para 0 HE50** no caso de 45 min passa por uma condição nova em relação à base. O resultado integrado de **1 min** no caso 60/59 [nao verificado]. `x_avais.txt:7–8` `x_avais.txt:10` `x_verif_c10_r.md:13` `x_verif_c10_r.md:23` `x_verif_c10_r.md:30–31`
- **CONFERE — fronteira com PAR e sequência de integração.** O aval devolve a matéria de intervalo, inclusive os esperados 600/0/90, à INTERVALO e delimita PAR a dia do par, falta/DSR, pendência no partido e publicação sem veredito. A ordem escrita é verificação individual, integração, DIFF sombra por empresa com lista SDF e opus final. O repasse ao construtor e ao verificador, os itens citados de `verif_c35` e `verif_c44`, o DIFF e o opus [nao verificado]. `x_avais.txt:6` `x_avais.txt:8–10` `x_backlog_linha.txt:1` `x_verif_c10_r.md:52`

**Cortes anexos.** O corte de tolerância aplicável registra **5 min por marca, 10 no dia e `PAREI` com número se o DIFF der diferença maior que zero**. O corte do cartão trata da soma das linhas impressas. O corte de tela trata da medição da ESMERIL-V2 e diz expressamente que o check não é porta de pouso. Cumprimento desses controles nesta volta [nao verificado]. `app/docs/CORTES.md:361` `app/docs/CORTES.md:529` `app/docs/CORTES.md:620`

## 12/12 08:24 · sessao 507b91b18aea · SELOS-LENTOS · verificador · origem=Code

RESUMO: vermelho | proximo: regularizar o rito da volta e provar a árvore usada | onde: CLAUDE.md:149

**1. Executor.** Os três selos existem. A bateria usa `timeout --foreground -k 5 300` por selo e devolve `1` no primeiro retorno diferente de zero. A volta intermediária chega à bateria por `--volta`. Com motivo final, `volta_intermediaria.sh` chama a bateria antes da inteira. `bin/tests/test_codex_n_vagas.sh:1`, `bin/tests/test_censo_antes_da_vaga.sh:1`, `bin/tests/test_b3_solta_sozinho.sh:1`, `bin/suite_impacto_host.sh:5–16`, `bin/volta_intermediaria.sh:40–50`, `bin/suite.sh:270–277`, `bin/vizinhos_da_volta.py:27–33`, `bin/suite_impacto.py:275–279`.

**2. Recibos de tempo.** Os três chegaram ao corte de 300 s na rodada avulsa atribuída a `47b0257ab`, com `rc=124` e zero linhas de falha contadas até o corte. O B3 também terminou verde sem teto em **302 s**. Os **2401 s** de `n_vagas` e os **3602 s** de `censo_antes` constam no RELATO raspado, com os recibos primários **[nao verificado]**. O corte avulso rodou os três diretamente na candidata. A bateria canônica roda sob `bwrap` quando a raiz viva existe. A equivalência entre esses ambientes está **[nao verificado]**. `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/tres.txt:1–3`, `logs/ATOMICIDADE-PORTA-NO-MAIN/medida_b3_solta_v5/r.rc:1`, `app/docs/RELATO.md:17,2494` (anexo), `recibos_v3.md:7–16`, `bin/suite_impacto_host.sh:36–55`.

**3. Alcance do aval.** O `!` do Ronald cabe na lei. Dispensa o efeito bloqueante apenas dos três nomes, nas voltas intermediária e inteira do comboio, quando saem com `rc=124` e zero `FALHA` até o corte. Exige uma prova integral separada e sem teto dos três no SHA de cada pouso. Vermelho nessa prova barra o pouso. Veda mexer em `bin/suite_impacto_host.sh`, mudar teto de outro selo ou pular falha real. Expira no pouso da SELOS-LENTOS com os três verdes abaixo de 300 s ou em 72 h, o que vier primeiro, com limite registrado em **15/12 às 07:15**. O registro no `CORTES.md` vivo, exigido no mesmo turno, está **[nao verificado]**. `logs/AVAIS-1212/teto_host_1212_0715.txt:1`, `app/docs/BACKLOG.md:1519` (anexo), `CLAUDE.md:31–32,180–183,195–202`, `app/docs/LEIS.md:62,67,101`, `app/docs/CORTES.md:3–7`.

**4. SELOS-LENTOS e brief.** O escopo material cabe no aval. O brief limita a escrita aos três selos, preserva casos, controles e mutantes, exige a mesma falha esperada e veda mexer nos tetos. O brief mais recente reserva os recortes curtos para diagnóstico e corrige a referência da régua de `:128` para `:138`. Os três selos são da JUIZ-FECHADA, que exige Opus construtor e Opus final completo. Há uma falha de forma nas duas versões: `CENSO fechado -- ARQUIVOS:` não casa com o campo `ARQUIVOS:` exigido no pedido ao Opus. O pedido efetivo, o Opus final e a prova dos três verdes abaixo de 300 s estão **[nao verificado]**. A v3 atesta a vaga limpa em `c39b68025`. A igualdade exata com `47b0257ab` mais as duas curas citadas no brief fica **[nao verificado]** sem o diff direto entre os SHAs. `logs/SELOS-LENTOS/brief.md:2–8,18,25` (anexo e recibos), `bin/regua.sh:128–144`, `bin/codex_pergunta.sh:293–302`, `CLAUDE.md:233–238,284–291`, `bin/disjuntor.py:3890–3891,4078–4099`, `recibos_v3.md:79–80`.

**5. Achado da v2.** A v3 responde **qual selo barrou**. Às **07:30**, `test_baixa_diferida_host.sh` ficou vermelho pela falta de `.esteira` no caminho que o selo lê. Às **07:46**, `test_codex_limite.sh` ficou vermelho ao tentar criar temporários sob `logs/` em uma montagem somente leitura. São falhas reais da execução, com causas ambientais visíveis. O aval não cobre nenhum desses selos, e ambos os lançadores saíram com `motivo=SELOS` antes da suíte. `recibos_v3.md:18–29,33–64`, `bin/tests/test_baixa_diferida_host.sh:19–27`, `bin/tests/test_codex_limite.sh:7–15`, `bin/suite_impacto_host.sh:36–48`.

A v3 responde **parcialmente sobre a árvore**. Os HEADs coincidem e o status da árvore filtrada lista as três exclusões. Falta o status e o diff da candidata, a comparação entre os dois diretórios de trabalho fora dos três selos e o registro dos insumos visíveis no sandbox de cada rodada. O status fornecido exclui ignorados, entre eles `.esteira/` e `logs/`. A equivalência efetiva fica **[nao verificado]**. `recibos_v3.md:33,66–74`, `.gitignore:53–63`, `bin/suite_impacto_host.sh:36–55`.

**6. Uso até aqui.** O desvio que dá **vermelho** é o rito de retomada: o lançador rodou os três fora da bateria canônica, chamou a bateria restante em outra árvore e previu seguir diretamente para `pre-opus`. A lei exige a volta intermediária canônica, com Ruff, disjuntor e `--volta`, e veda mudar esse rito. O `!` só retira o bloqueio dos três timeouts nas condições escritas. `recibos_v3.md:5–22,33–42`, `CLAUDE.md:146–149`, `bin/volta_intermediaria.sh:23–50`, `.claude/skills/suite-e-pistas/SKILL.md:20–25`, `logs/AVAIS-1212/teto_host_1212_0715.txt:1`.

Nos atos documentados, os vermelhos dos demais selos barraram as duas tentativas e o corte avulso preservou os **300 s**. Na coleta, o diff do executor vivo contra a main era zero, `c22a2e0ce` estava fora da ancestralidade da main e o recibo registra **nenhum pouso do comboio**. A falta do mutante `#V:enc_limpa` explica por leitura um vermelho integral de `n_vagas` se a execução chegar à checagem. O RELATO atribui esse achado a `47b0257ab`, cuja execução integral fica **[nao verificado]**. Os recibos não mostram dispensa aplicada a uma falha real nem pouso sem a prova integral. As lacunas não mudam o veredito, que decorre do rito observado. `recibos_v3.md:11–16,20–29,39–64,75–78`, `app/docs/RELATO.md:2501` (anexo), `bin/codex_pergunta.sh:638`, `bin/tests/test_codex_n_vagas.sh:1235–1241,1275–1276`.

## 12/12 08:23 · sessao dedbc8d0076b · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 16 | proximo: devolver as divergencias ao chat antes da proxima volta | onde: x_avais.txt:1

**CONFERE-NOITE-1112-0020 · TOLERANCIA-SEM-LEITOR.** As referências à lei viva apontam para `x_leis_vivo.md`. As referências `app/...` apontam para a cópia indicada no pedido. As constatações sobre a c10 vêm do laudo fornecido, que identifica `4bd0a9327`. O vínculo da cópia disponível com o hash Git `effbd15e44a89011d33a5620407b7ad195525e00` ficou [nao verificado]. `x_backlog_linha.txt:1` `x_verif_c10_r.md:3`

### COMBOIO-PELA-REGRA-1012-2130

- **CONFERE — escopo, substituição e fila.** O aval substitui os itens enumerados dos dois blocos anteriores e libera o motor dentro do escopo de cada obra. A L-004 mantém o escopo literal e a L-126 viva registra a emenda que retirou o motor dos proibidos do construtor. O BACKLOG vivo registra a construção em curso e mantém o pouso da TOLERANCIA depois de PAR+INTERVALO. A antiga referência `:2836` aponta para a guarda na cópia, com a chamada três argumentos em `:2838`. A lista de linhas foi substituída pelo aval 2130. `x_avais.txt:1` `x_leis_vivo.md:62` `x_leis_vivo.md:149` `x_backlog_linha.txt:1` `app/ponto/motor_calculo_v2.py:2836` `app/ponto/motor_calculo_v2.py:2838`
- **DIVERGENCIA 01 — invariante (a), seleção em paralelo.** O aval diz “nenhum juiz novo”. A L-002 manda o leitor consumir a mesma autoridade e a L-020 preserva dia e marcos da célula. O laudo c10 relata dois alinhamentos no Comercial, um deles sem o turno já julgado, e deltas por posição com dois turnos no dia sem seleção única. O laudo registra que os arquivos dos juízes permaneceram iguais à base. A divergência está no caminho de seleção. `x_avais.txt:1` `x_leis_vivo.md:60` `x_leis_vivo.md:71` `x_verif_c10_r.md:14` `x_verif_c10_r.md:50`
- **DIVERGENCIA 02 — invariante (b), data civil.** O aval diz “nenhuma data civil como fallback” e “sem dia julgado = ‘nao sei’”. A L-085 atribui a jornada ao dia de início do turno. A cópia devolve a data civil da entrada quando falta a chave do juiz. O laudo c10 registra que consultas de previsto e intervalo ainda podem receber timestamps e convertê-los em data civil, inclusive no limite restaurado. O uso do instante para delimitar fisicamente a janela é distinto da escolha do dia de apuração. `x_avais.txt:1` `x_leis_vivo.md:119` `app/ponto/motor_calculo_v2.py:1054` `app/ponto/motor_calculo_v2.py:1399` `app/ponto/motor_calculo_v2.py:1485` `x_verif_c10_r.md:44`
- **DIVERGENCIA 03 — invariante (b), ausência convertida em número.** O aval veda default fora do juiz. Na c10, o laudo reproduziu **20 min de HE50 sem causa** com folga ausente e janela inativa, e **0 HE50 sem causa** quando a falta de cadastro chega como previsto zero. Também resta zero no memo de intervalo sem colaborador. A lei distingue ausência de resposta de zero declarado, inclusive na L-103 para o realizado sem turno pareado. O piso 5/10 da régua legal está escrito no contrato da obra. `x_avais.txt:1` `x_verif_c10_r.md:15` `x_verif_c10_r.md:16` `x_verif_c10_r.md:17` `x_leis_vivo.md:113` `x_leis_vivo.md:131` `app/escala/utils.py:2394` `app/docs/PROMPTS.md:3635` `app/core/regua_cct.py:45`
- **DIVERGENCIA 04 — invariante (c), alcance da flag.** “Indenizacao SO pela flag `intervalo_indenizavel`” abrange literalmente toda indenização. A L-031 aplica a flag à pausa **não batida**. O complemento manda indenizar a pausa **batida a menor** qualquer que seja a flag, com adicional de 50% e sem tolerância. A L-032 confirma o desconto do intervalo cadastrado e o reconhecimento da pausa dentro do envelope. O art. 58 §1 aparece no corte como régua de marcação **5/10**. `x_avais.txt:1` `x_leis_vivo.md:79` `x_leis_vivo.md:80` `x_leis_vivo.md:82` `app/docs/CORTES.md:529`
- **DIVERGENCIA 05 — invariante (d), condição do DIFF.** O aval exige DIFF na sombra e opus final antes do pouso. O corte específico exige registrar o comportamento atual, medir a competência 11 e, se “diferenca > 0”, registrar “PAREI com numero”. A sequência do aval não explicita o que acontece quando o DIFF mostra a mudança esperada pelo RED. A L-114 dá à bateria pela regra o papel de certificado e ao DIFF o papel de medir impacto. `x_avais.txt:1` `app/docs/CORTES.md:529` `x_leis_vivo.md:156` `x_dossie.md:10` `x_dossie.md:11`
- **DIVERGENCIA 06 — escritor de `PeriodoCalculo.c9`.** O aval exige “um escritor”. A L-007 exige escritor canônico e tripwire. A classe na cópia não declara um campo `c9`. O laudo informa que `PeriodoCalculo` é idêntico entre c9 e c10, cita `nao_decide` e `variacoes_tolerancia` e deixa o campo e seu escritor na árvore integrada sem confirmação. Fica em aberto qual campo o construtor deve tratar como `c9`. `x_avais.txt:1` `x_leis_vivo.md:65` `app/ponto/motor_calculo_v2.py:208` `app/ponto/motor_calculo_v2.py:261` `x_verif_c10_r.md:19`
- **CONFERE — GUARDA_COMPETENCIA e DINHEIRO.** A proibição de tocar a guarda é compatível com a L-113 × DINHEIRO 2. A guarda na cópia lista 09/2026 e o laudo c10 registra identidade com a base. O `!` do aval delimita a construção no motor. O rito para mover o gravado guardado exige `!`, porta própria, DIFF, reversão e prova. Situação efetiva da competência 11 e execução de ato de dinheiro [nao verificado]. `x_avais.txt:1` `x_leis_vivo.md:158` `app/ponto/services/fechamento.py:39` `.claude/skills/dinheiro-e-exportacao/SKILL.md:30` `x_verif_c10_r.md:50` `x_verif_c10_r.md:52`

### CCT-INTERVALO-1012-2215

- **CONFERE — fórmula e base, pelo texto vivo.** A L-031 complemento registra devido de 30 ou 60 pelo cadastro, suprimido igual a devido menos batido, adicional de 50%, salário mais periculosidade habitual e valor em reais no Domínio. Também registra a pré-anotação. Texto integral do PDF, leitura independente das cláusulas 25, 35 e 36 e ausência de cláusula sobre gozo parcial [nao verificado]. A confirmação documental pedida pelo aval permanece [nao verificado]. `x_avais.txt:2` `x_leis_vivo.md:80` `x_leis_vivo.md:81`
- **DIVERGENCIA 07 — estado da decisão SDF nos avais anteriores.** O 2215 registra “Lido no chat” sobre a cl. 25 e adia mudança no motor. O 2310 diz “espera lei” e o 2315 diz “segurado ate o chat ler a cl. 25”. O texto vivo já contém a **L-031 (SDF)** e o 0015 explicita 0 min mediante cadastro, com a fatia seguinte para o cadastro ausente. A divergência é entre os registros da decisão. Existência do cadastro SDF e lista da competência 11 [nao verificado]. `x_avais.txt:2` `x_avais.txt:3` `x_avais.txt:4` `x_avais.txt:7` `x_leis_vivo.md:81`

### L031-ALINHA-1012-2310

- **CONFERE — complemento e endereço no vivo.** `x_leis_vivo.md:80` diz “SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia”. Na cópia, `app/docs/LEIS.md:80` é a L-032. A cópia confirma os dois comportamentos que o aval descreve como alvo da INTERVALO: `max(cadastro, piso)` e supressão de até 10 min zerada. Medição de impacto por empresa e opus final [nao verificado]. `x_avais.txt:3` `x_leis_vivo.md:80` `app/docs/LEIS.md:80` `app/ponto/motor_calculo_v2.py:2084` `app/ponto/motor_calculo_v2.py:3084` `x_verif_c10_r.md:52`
- **DIVERGENCIA 08 — proibição anterior sobre pausa não batida.** O 2310 diz “proibido mexer no intervalo nao batido”. O 0015 chama essa proibição de “erro do chat” e põe a leitura da flag no núcleo da INTERVALO. A L-031 viva diz que o cadastro decide e ainda anota o adiamento anterior da leitura. O 0015 corrige expressamente a instrução anterior. Na cópia, o motor ainda declara que a flag fica fora. `x_avais.txt:3` `x_avais.txt:7` `x_leis_vivo.md:79` `app/ponto/motor_calculo_v2.py:925`
- **CONFERE — base em reais e piso curto.** A vedação de mudar base em reais/Domínio acompanha a L-031 complemento e é repetida no 0015. O piso permanece com a INTERVALO e a AUDITA-252 recebe só a medição. A ressalva SDF está no achado 07. `x_avais.txt:3` `x_avais.txt:7` `x_avais.txt:9` `x_leis_vivo.md:80`

### RESPOSTAS-1012-2315

- **CONFERE — item 1, AUDITA-252.** A fórmula cita o complemento correto no vivo. `turnos.py:490–504` descreve a cura de 09/09 e o caso `S01:00/E01:02`. O piso executável é de **15 min**, declarado em `:482` e aplicado em `:527–529`. O teste espera **60 min** indenizados nesse caso. Quantos colab-dias da competência 11 o piso exclui [nao verificado]. `x_avais.txt:4` `x_leis_vivo.md:80` `app/ponto/turnos.py:482` `app/ponto/turnos.py:490` `app/ponto/turnos.py:527` `app/ponto/tests/test_bug100_intra_da_autoridade.py:97`
- **DIVERGENCIA 07 — item 2, SDF.** A espera registrada aqui é a mesma divergência documental do 2215 perante a L-031 (SDF) e o 0015. `x_avais.txt:2` `x_avais.txt:4` `x_avais.txt:7` `x_leis_vivo.md:81`
- **CONFERE — item 3, B3 ATELA, quanto ao escopo.** O item nomeia ATELA. A regra de B3 vincula a decisão à obra e à árvore aprovada. O rearme efetivo, o `laudo_pouso`, a árvore `acc6adcd8` e o recibo `a6ed9bbd` [nao verificado]. `x_avais.txt:4` `.claude/skills/paradas-e-avais/SKILL.md:20` `.claude/skills/paradas-e-avais/SKILL.md:26` `bin/disjuntor.py:1008`

### COMBOIO-ESCOPO-1112-0015

- **CONFERE — itens (a) e (b), regra e dono.** Pausa batida a menor pelo devido cadastrado, flag para pausa sem batida e pergunta quando falta a batida na pré-assinalação correspondem à L-031 e ao complemento. Para o caso integrado **60 devidos / 59 batidos**, o complemento dá **1 min indenizado**. O laudo c10 registrou **0** na TOLERANCIA isolada e atribuiu o minuto à integração com INTERVALO. Resultado integrado [nao verificado]. `x_avais.txt:7` `x_avais.txt:9` `x_leis_vivo.md:79` `x_leis_vivo.md:80` `x_verif_c10_r.md:23`
- **DIVERGENCIA 09 — itens (c) e (d), qual cadastro falta.** O item (c) diz “sem cadastro = proxima fatia” para SDF, em acordo com a L-031 (SDF). O item (d) diz que “cadastro ausente” vira “nao sei” e barra o export com lista. O texto deixa em aberto se a falta do cadastro identificador de SDF aciona a trava ou se “cadastro ausente” se refere aos insumos da apuração do dia. `x_avais.txt:7` `x_leis_vivo.md:81`
- **DIVERGENCIA 10 — item (d), alcance da trava.** “Pendencia [...] a porta do export barra com a lista” não delimita a exceção da L-033. Com entrada e saída batidas e só a pausa faltando, a lei manda manter o dia pagável e a pergunta aberta sem bloquear. A cópia tem a isenção explícita para o furo só da pausa. `x_avais.txt:7` `x_leis_vivo.md:83` `app/folha/export.py:1284` `app/folha/export.py:1299`
- **DIVERGENCIA 11 — item (d), publicação perde valor decidido.** O aval pede “nao sei” visível no dia. No caso misto da c10, o laudo registrou **30 min de HE50 decididos** e outra HE50 pendente no mesmo dia, com **0,5 h gravada** e `extras_50=None` no leitor. A L-095 manda o leitor ler a lavratura. O resultado oculta uma contribuição decidida da mesma rubrica. `x_avais.txt:7` `x_avais.txt:8` `x_leis_vivo.md:115` `x_verif_c10_r.md:11`
- **DIVERGENCIA 12 — item (d), mensal e TXT.** `folha/views.py:182` confere como chamada do recálculo em leitura. A garantia “nunca tira o colab” não está nessa chamada. Na cópia, a captura do fechamento segue para o próximo colaborador com o default, e a view monta a partir do conjunto devolvido. Na c10, o laudo confirma esse caminho quando falha a leitura do intervalo e registra que a porta existente de HE pendente não consome `pendencias_apuracao`. Permanência do colaborador e trava com a lista pedida não se sustentam nesse caminho. `x_avais.txt:7` `app/folha/views.py:182` `app/folha/views.py:237` `app/ponto/services/fechamento.py:630` `app/ponto/services/fechamento.py:1529` `app/ponto/services/fechamento.py:1537` `x_verif_c10_r.md:42` `x_verif_c10_r.md:43`
- **DIVERGENCIA 13 — escritor único de intervalo, escopo da c10.** O 0015 dá à INTERVALO as regras da pausa e manda voltar à base na PAR. A TOLERANCIA tem escopo de atraso e HE pela régua do cadastro, com `TOLERANCIA_INTRA_MIN` fora da fatia. Segundo o laudo, a TOLERANCIA c10 acrescenta um teto de HE acionado pela pausa curta. No caso de **45 min batidos**, deixa **15 min de indenização** e muda a HE50 de **15 para 0**. É mudança de regra disparada pela pausa em outra obra do comboio. `x_avais.txt:7` `x_avais.txt:8` `app/docs/PROMPTS.md:3635` `x_verif_c10_r.md:13` `x_verif_c10_r.md:38`
- **CONFERE — PAR, dia do par, falta/DSR e intervalo fora da obra.** A L-085 põe jornada, semana e DSR no dia de início. A L-088 mantém o furo em aberto. O aval manda a PAR devolver os casos de intervalo à obra dona, inclusive os esperados `600/0/90`. Contraexemplo do `verif_c35` item 1, transferência dos casos na árvore PAR e publicação integrada [nao verificado]. `x_avais.txt:8` `x_leis_vivo.md:119` `x_leis_vivo.md:122` `x_verif_c10_r.md:52`
- **DIVERGENCIA 14 — ordem de integração e opus final.** O 0015 põe “merge integrado” antes do DIFF e do opus final. O 2130 exige DIFF e opus antes do pouso. A L-126 viva distingue a construção em cópia do merge/pouso pelo Code, e a L-107 trata o merge de raia e o deploy como um ato. O 0015 admite uma integração em cópia, mas não indica se “merge integrado” nomeia essa integração ou o merge de pouso. A tabela do `verif_c44` item 10 e a entrega do texto aos dois papéis [nao verificado]. `x_avais.txt:1` `x_avais.txt:6` `x_avais.txt:9` `x_leis_vivo.md:135` `x_leis_vivo.md:149` [nao verificado]

### Contrato vivo e referências da obra

- **DIVERGENCIA 15 — RED misto do dossiê × L-093.** O dossiê exige **8 min de atraso e 4 min de HE50** nas rubricas finais do Partido. No mesmo caso explicita **480 previstos − 476 trabalhados = 4 min**. A L-093 limita atraso mais saída antecipada a esse déficit. O dossiê dá a resposta de C para o RED, enquanto o texto vivo conserva o teto. O laudo c10 registra outro resultado para o misto, **4 min de atraso e 0 HE50**. `x_dossie.md:30` `x_dossie.md:37` `x_dossie.md:53` `x_leis_vivo.md:113` `app/ponto/motor_calculo_v2.py:1150` `x_verif_c10_r.md:38`
- **DIVERGENCIA 16 — referência literal do BACKLOG.** O BACKLOG atribui a `chamados/services/validacao.py:610` a declaração de que os dois campos não chegam ao cálculo. Na cópia, essa linha chama `perg.fechar_por_admin(autor)`. A declaração dos dois campos sem efeito está em `core/regua_cct.py:72–75`. Os dois campos existem no cadastro. `x_backlog_linha.txt:1` `app/chamados/services/validacao.py:610` `app/core/regua_cct.py:72` `app/core/regua_cct.py:75` `app/core/models.py:59` `app/core/models.py:61`
- **CONFERE — demais cortes anexados.** O corte do cartão manda somar os minutos inteiros das linhas sem aplicar tolerância ao fechamento do cartão. O CHECK-DE-TELA exige medição para árvore que toca leitor de tela e diz expressamente que o check não segura o pouso. O laudo c10 cita alteração no calendário. Linha do check, `DOSSIE/brief_c1.md`, DIFF de frota da competência 11 por empresa, lista SDF e opus final [nao verificado]. `app/docs/CORTES.md:361` `x_cortes_obra.txt:3` `x_backlog_linha.txt:1` `x_verif_c10_r.md:11` `x_verif_c10_r.md:52`

## 12/12 08:20 · sessao 4c045a4dfb79 · - · - · origem=Ronald (tmux)

- A v3 identifica os dois bloqueios. Às 07:30, `test_baixa_diferida_host.sh` recebeu uma árvore sem `.esteira`. Às 07:46, `test_codex_limite.sh` tentou criar seu temporário em `logs/` na montagem somente leitura. São falhas reais da execução, fora dos três nomes. Os lançadores encerraram com `motivo=SELOS` antes da suite. `recibos_v3.md:15–29,39–64`, `bin/tests/test_baixa_diferida_host.sh:19–27`, `bin/tests/test_codex_limite.sh:7–13`, `bin/suite_impacto_host.sh:38–48`.
- O HEAD coincide e o status da árvore reduzida lista somente as três exclusões. A equivalência das árvores efetivamente usadas fora desses arquivos fica **[nao verificado]**. Falta o status e o diff da candidata, a comparação dos arquivos rastreados das duas árvores e o registro dos insumos ignorados, especialmente a `.esteira` visível no sandbox. O status fornecido explicitamente exclui ignorados, e a segunda chamada menciona copiar `.esteira` para uma wt sem identificar o destino nessa linha. `recibos_v3.md:33,66–74`, `.gitignore:53–63`, `bin/suite_impacto_host.sh:38–48`.
- O corte avulso usou os mesmos 300 s para os três, com `rc=124` e zero linhas de falha. Os três rodaram diretamente na candidata. O ambiente da bateria canônica inclui bwrap, montagem somente leitura, `/tmp` próprio e isolamento de rede e PID. A equivalência do ambiente das medições fica **[nao verificado]**, assim como o verde integral do `n_vagas` em `47b0257ab`. A falta estática do mutante `#V:enc_limpa` foi registrada às 07:21, depois do recibo do corte das 07:19. A guarda obrigatória torna o par da cópia vermelho se chegar a esse ponto. `recibos_v3.md:5–16`, `logs/ATOMICIDADE-PORTA-NO-MAIN/volta_comboio5_resto/tres.txt:1–3`, `bin/suite_impacto_host.sh:36–55`, `app/docs/RELATO.md:2501` (anexo), `bin/codex_pergunta.sh:638`, `bin/tests/test_codex_n_vagas.sh:1235–1241,1275–1276`.
- À coleta, o recibo informa nenhum pouso do comboio, `c22a2e0ce` fora da ancestralidade da main e zero linhas no diff do executor vivo contra main. A prova integral ainda não era devida a um pouso ocorrido. O histórico completo de alterações do executor na janela fica **[nao verificado]**. A ausência de equivalência e os dois vermelhos impedem dar a volta como verde. Os dois lançadores demonstram que os vermelhos permaneceram bloqueantes. `recibos_v3.md:16–29,40–64,75–78`, `logs/AVAIS-1212/teto_host_1212_0715.txt:1`.
- A linha `PAREI: censo-SELOS-LENTOS` é espera específica de censo quando o wrapper correspondente está vivo. Ela não é lida como parada por `!` ou lei. O anexo também informa colheita do censo e despacho do Opus, de modo que uma efetiva parada irregular da sessão fica **[nao verificado]**. A exigibilidade do AVAL-CONFERIDO para abertura tampouco se estabelece sem provar Fila 1 ativa e a âncora de ativação. `app/docs/RELATO.md:2,2500,2502` (anexo), `bin/hook_stop_fila1.py:867–875,965–972,1763–1768`, `CLAUDE.md:214–216`, `bin/disjuntor.py:3273–3286,3761–3775,3787–3805`.

## 12/12 08:18 · sessao 0a64d00bf8ec · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 2 | proximo: PAREI, devolver as duas divergencias do aval ao chat antes da proxima volta | onde: x_avais.txt:3

# TOLERANCIA-SEM-LEITOR — Conferência do 0115

**Dois achados da classe AVAL.** A referência à montagem do TXT e o tratamento do DNA sem chave. Os desvios de implementação da c10 ficam separados da contagem. `x_avais.txt:1–3` · `x_verif_c10_r.md:3`

## 1. Divergências do aval

### D01 — A regra (d) nomeia outra função

O aval escreve literalmente “a porta do export (classificar_export/montar_linhas) NAO muda no comboio”. `x_avais.txt:3`

- `classificar_export` existe e classifica os itens da exportação. `app/folha/export.py:869` · `app/folha/views.py:185–188`
- `montar_linhas` existe, mas produz o **retrato da folha**, uma linha por pessoa. `app/folha/retrato_folha.py:1175–1184`
- A montagem do TXT chama `montar_linhas_export`, declarada como autoridade única das linhas do TXT. `app/folha/export.py:795–800` · `app/folha/views.py:231–237`

**DIVERGÊNCIA DE REFERÊNCIA.** A função nomeada pelo aval e a função que monta o TXT são distintas. A proibição de fazer colaborador desaparecer por exceção ou `continue` continua inteligível e seu cumprimento é trabalho do construtor. `x_avais.txt:3` · `app/ponto/services/fechamento.py:1529–1537`

### D02 — DNA sem chave não recebe resposta das referências citadas

O aval determina que “zero declarado e DNA sem chave seguem L-020 e o corte das 11:15”. `x_avais.txt:3`

- A L-020 estabelece “dia + marcos sao DADO com DNA congelado, irretroativo”. Não especifica o valor do intervalo quando falta a chave do modo. `x_leis_vivo.md:71`
- O corte das 11:15 estabelece “DESCONTA -- TipoEscala.intervalo_duracao_min, inclusive o 60 padrao, e pausa declarada sem janela fixa”. Não menciona DNA sem a chave `intervalo_livre`. `app/docs/PROMPTS.md:3651`
- A cópia distingue duração cadastrada, DNA sem modo e dia declarado sem pausa. Esses estados têm respostas e fontes distintas no juiz e nos testes. `app/ponto/juiz_batida.py:399–419` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:105–130,138–155`

**DIVERGÊNCIA DE SUFICIÊNCIA DA CITAÇÃO.** Para DNA sem chave, as duas referências não determinam se o período recebe o desconto cadastrado, conserva o zero identificado pelo juiz ou fica pendente. Essa distinção alcança o tratamento da ausência nos itens 05 e 11. `x_avais.txt:3,5` · `x_verif_c10_r.md:16–17`

## 2. As nove divergências da conferência 0105

| Nº | Veredito no 0115 | Conferência |
|---|---|---|
| 03 | **RESOLVIDO pelo aval — implementação pendente** | “um alinhamento pelo juiz” confere com a autoridade única da L-002. O segundo alinhamento da c10 é trabalho do construtor. `x_confere_0105_r.md:11` · `x_avais.txt:5` · `x_leis_vivo.md:60` · `x_verif_c10_r.md:14` |
| 04 | **RESOLVIDO pelo aval — implementação pendente** | “sem data civil” confere com a L-085, que atribui a jornada ao dia de início. Os conversores restantes pertencem à implementação. `x_confere_0105_r.md:12` · `x_avais.txt:5` · `x_leis_vivo.md:119` · `x_verif_c10_r.md:44` |
| 05 | **RESOLVIDO pelo aval quanto à pendência** | “nao sei so no periodo pendente, o lavrado fica” delimita a propagação. Permanecem os defaults da c10. A insuficiência específica do DNA sem chave está contada uma vez em D02. `x_confere_0105_r.md:13` · `x_avais.txt:3,5` · `x_verif_c10_r.md:15–17` |
| 08 | **RESOLVIDO pelo aval — implementação pendente** | “teto de HE por pausa suprimida volta a base (intervalo e da INTERVALO)” resolve a propriedade da alteração. `x_confere_0105_r.md:16` · `x_avais.txt:5` · `x_leis_vivo.md:65` · `x_verif_c10_r.md:13` |
| 09 | **RESOLVIDO quanto à obrigação anterior** | O 0115 substitui integralmente o 0105, mantém a porta existente e proíbe sumiço por exceção ou `continue`. A exigência anterior de ligar uma nova lista à porta perdeu seu fundamento nesse texto. A referência errada da nova redação está contada em D01. `x_confere_0105_r.md:17` · `x_avais.txt:1,3` · `x_verif_c10_r.md:43` |
| 11 | **RESOLVIDO pelo aval — implementação pendente** | “o lavrado fica” responde ao caso dos 30 minutos de HE50 decididos na mesma rubrica de outro período pendente. A L-095 manda todo leitor ler a lavratura. `x_confere_0105_r.md:19` · `x_avais.txt:5` · `x_leis_vivo.md:115` · `x_verif_c10_r.md:11` |
| 12 | **RESOLVIDO pelo aval** | “L-093 vence o dossie (4 min)”. O teto de pontualidade é `480 − 476 = 4`. A L-093 limita atraso e saída antecipada, sem determinar a HE50 dessa fixture. `x_confere_0105_r.md:20` · `x_avais.txt:5` · `x_leis_vivo.md:113` · `x_dossie.md:28–35` · `app/ponto/motor_calculo_v2.py:1334–1344` |
| 13 | **RESOLVIDO pelo aval — correção documental pendente** | “referencia de linha corrigida pelo construtor” atribui a correção. A linha 610 continua sendo `perg.fechar_por_admin(autor)`. A referência ao lote está em 1240 e a declaração dos dois campos em `regua_cct.py`. `x_confere_0105_r.md:21` · `x_avais.txt:5` · `app/chamados/services/validacao.py:610,1240` · `app/core/regua_cct.py:74–75` |
| 14 | **RESOLVIDO pelo aval quanto à lista** | “cada pausa do dia julgada pela mesma lista que intervalo_cadastrado ja le” identifica a lista interna `tipo_escala.pausas_do_dia(dia)`, inclusive o override de uma pausa. A soberania da célula permanece pela hierarquia. O retorno agregado atual do leitor é questão de implementação. `x_confere_0105_r.md:29` · `x_avais.txt:1,3` · `x_leis_vivo.md:71` · `app/ponto/juiz_batida.py:153–176` · `app/escala/models.py:298–308,1184–1219` |

## 3. Itens anteriormente resolvidos

| Nº | Veredito | Evidência |
|---|---|---|
| 01 | **CONFERE** | A L-031 complemento determina devido pelo cadastro, supressão integral sem tolerância e indenização independentemente da flag. `x_avais.txt:3,5` · `x_leis_vivo.md:80` |
| 02 | **CONFERE** | O estado da L-031 registra literalmente “leitura da flag adiada ate virar cadastro com trilha”. A L-032 determina o desconto cadastrado. A flag existe e nasce `False`. `x_avais.txt:3` · `x_leis_vivo.md:79,82` · `app/escala/models.py:108` · `app/ponto/juiz_batida.py:430` |
| 06 | **CONFERE** | “sem campo novo, C9 do juiz” coincide com os cortes do juiz único. `PeriodoCalculo` não declara `c9` e `_turnos_do_juiz` existe. `x_avais.txt:5` · `app/docs/PROMPTS.md:3658,3667` · `app/ponto/motor_calculo_v2.py:208–262,970–985` |
| 07 | **CONFERE** | O corte 529 escreve “antes de curar, dizer no RELATO o que o corpo faz hoje e DIFF na sombra comp 11; diferenca > 0 = PAREI com numero”. O 0115 recupera a parada literal. O `0 → 15` semanal do dossiê não concede dispensa. `x_avais.txt:5` · `x_cortes_obra.txt:529` · `x_dossie.md:8–11` · `x_leis_vivo.md:62` |
| 10 | **CONFERE** | A L-033 mantém pagável o dia com E/S e furo exclusivo de intervalo. A porta existente contém a exceção. O corte do miolo mantém a pergunta por lâmpada apagada e a exceção da pausa deslizante. `x_avais.txt:3` · `x_leis_vivo.md:83` · `app/docs/CORTES.md:424` · `app/folha/export.py:1274–1299` |

## 4. Cláusulas comuns e limites da obra

| Item | Conferência |
|---|---|
| Hierarquia | **CONFERE.** A precedência escrita resolve o conflito entre o RED de atraso do dossiê e a L-093, assim como a prevalência do corte 529 sobre a expectativa de impacto semanal. `x_avais.txt:1,5` · `x_leis_vivo.md:113` · `x_cortes_obra.txt:529` · `x_dossie.md:9,28–35` |
| Contrato da TOLERANCIA | **CONFERE.** Atraso e HE compartilham os dois campos do Sindicato. Ausência de valor da tolerância recebe 5/10. Tolerância por turno pertence a outra fatia. `x_backlog_linha.txt:1` · `app/docs/PROMPTS.md:3635` · `app/core/models.py:59–62` · `app/core/regua_cct.py:45–46` |
| Quatro invariantes do 2130 | A existência de quatro invariantes e a liberação do motor no escopo aparecem no BACKLOG vivo. O conteúdo integral e a correspondência individual dos quatro com o 0115 [nao verificado]. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `x_confere_0105_r.md:25` |
| Dia do par e HE | **CONFERE** nas interfaces da obra. L-085 atribui a jornada ao início, L-115 trata a saída posicional após pausa fechada e L-097 disciplina a classificação da HE e a pendência. `x_avais.txt:4–5` · `x_leis_vivo.md:117,119,155` · `app/ponto/turnos.py:255,621` |
| SDF | **CONFERE.** A L-031 SDF exige cadastro com leitor e gera zero de indenização. O aval restringe o uso do nome à lista de homologação. `x_avais.txt:3` · `x_leis_vivo.md:81` |
| Piso e O316 | **CONFERE** para o caso de 60 devidos. O316 exclui pares de zero ou um minuto. O código usa eco de até 60 segundos e piso de gozo de 900 segundos. O exemplo de 120 segundos tem teste que exige 60 indenizados. `x_avais.txt:3` · `app/docs/BACKLOG.md:1787` · `app/ponto/turnos.py:137–138,482,527–529` · `app/ponto/management/commands/detectar_par_relampago.py:13` · `app/ponto/tests/test_bug100_intra_da_autoridade.py:81–99` |
| Regra (d) | **DIVERGÊNCIA D01** na função citada. A preservação do colaborador e a manutenção da porta são obrigações distintas. `x_avais.txt:3` · `app/folha/views.py:182–188,231–237` |
| Guarda e flag da FOLHA | A guarda de 09/2026 confere. `--motivo-exportada` existe e a ajuda diz “Sem ela, competencia exportada recusa”. A implementação aceita vazio. A diferença entre exigência e execução pertence ao construtor da FOLHA, fora da contagem desta obra. `x_avais.txt:6` · `x_leis_vivo.md:158` · `app/ponto/services/fechamento.py:39–48,733–739` · `app/ponto/management/commands/recalcular_fechamento.py:87–88,127–132` |
| Pronto em cada uma | **CONFERE.** Bateria pela regra como certificado, verificador sem bloqueio, DIFF sombra da competência 11 por empresa 2, 3 e 4 como medida de impacto e opus final. A parada específica do corte 529 permanece. `x_avais.txt:5,8` · `x_leis_vivo.md:138,149,156` · `x_cortes_obra.txt:529` |
| Pouso | **CONFERE.** O BACKLOG vivo posiciona TOLERANCIA depois do comboio PAR+INTERVALO. A L-105 separa o pouso do instrumento daquele do produto. `x_backlog_linha.txt:1` · `x_avais.txt:7` · `x_leis_vivo.md:133` | [nao verificado]

## 5. TRABALHO DO CONSTRUTOR — fora da contagem

- **03 — Alinhamento.** Eliminar o segundo julgamento da volta e a seleção por posição sem turno único. `x_verif_c10_r.md:14` · `app/ponto/motor_calculo_v2.py:2370–2372` · `app/escala/utils.py:440–441`
- **04 — Dia do turno.** Retirar os retornos à data civil nas consultas e no mensal. `x_verif_c10_r.md:44` · `app/ponto/motor_calculo_v2.py:1054,1485,2663`
- **05 — Folga.** Tratar os 20 minutos de HE50 sem causa registrados fora da janela ativa. `x_verif_c10_r.md:15`
- **05 — Previsto.** Distinguir cadastro incompleto, ausência de resposta e zero efetivamente declarado. `x_verif_c10_r.md:16` · `app/escala/utils.py:2417–2432` · `x_leis_vivo.md:113,131`
- **05 — Intervalo.** Eliminar o zero produzido pela ausência de colaborador ou pela falha de leitura, observado o impedimento D02. `x_verif_c10_r.md:17` · `app/ponto/motor_calculo_v2.py:1490–1506`
- **08 — Escopo.** Devolver à base o teto de HE introduzido pela pausa suprimida. `x_verif_c10_r.md:13` · `app/ponto/motor_calculo_v2.py:3151–3156`
- **09 — Mensal/TXT.** Impedir que a exceção propagada pela obra termine no `continue` que omite o colaborador. `x_verif_c10_r.md:43` · `app/ponto/services/fechamento.py:630,1529–1537`
- **11 — Leitura.** Preservar os 30 minutos de HE50 lavrados quando outro período da mesma rubrica está pendente. `x_verif_c10_r.md:11` · `x_leis_vivo.md:115`
- **12 — RED misto.** Adequar a expectativa de atraso ao teto de quatro minutos e conferir separadamente a HE50 que a c10 alterou de quatro para zero. `x_avais.txt:5` · `x_verif_c10_r.md:38` · `x_leis_vivo.md:113`
- **13 — Referência documental.** Corrigir a indicação de `validacao.py:610` no diagnóstico. `x_backlog_linha.txt:1` · `app/chamados/services/validacao.py:610,1240` · `app/core/regua_cct.py:74–75`
- **14 — INTERVALO.** Consumir individualmente as pausas do dia, considerando a diferença existente entre a lista lida e o retorno agregado do leitor. `app/ponto/juiz_batida.py:159–176,367` · `app/escala/models.py:298–308`
- **Integração INTERVALO.** A cópia ainda usa `max(cadastro, piso)` e tolerância indenizatória de dez minutos. `app/ponto/motor_calculo_v2.py:2084,3084–3085,3289–3290` · `x_leis_vivo.md:80`

## 6. Limites da conferência

A c10 é identificada como `4bd0a9327` pelo BACKLOG e pelo laudo anexado. Seus resultados foram considerados evidência daquela revisão. `x_backlog_linha.txt:1` · `x_verif_c10_r.md:3`

Identidade Git da cópia `effbd15e44a89011d33a5620407b7ad195525e00`, brief integral, texto integral do 2130, caso c44, composição final do comboio, bateria integrada, DIFF sombra por empresa, população efetiva do TXT e opus final [nao verificado].

**Veredito: PAREI somente pelas duas divergências do texto do 0115.** Os demais desvios relacionados acima permanecem na classe trabalho do construtor. `x_avais.txt:2–3`

_12609 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
