# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 10:18** · publicado em **21/12/2026 10:19** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 10:18 · sessao 43722904486a · NOTURNO-NAO-APURADO · leitura · origem=Code

RESUMO: achado | proximo: corrigir o mock de 5 pontas e atualizar as 8 expectativas pelo aval de 17/12 | onde: app/ponto/tests/test_ramo2b_c2_base_da_he.py:492; app/docs/CORTES.md:766

## 1. Autópsia dos 14 vermelhos

Há duas causas distintas. Os seis ERROR decorrem de uma incompatibilidade de aridade. Os oito FAIL decorrem da recuperação da entrada autorizada pelo corte de 17/12. `app/ponto/motor_calculo_v2.py:1981-1989,3084,3541`

### Seis ERROR

O mock em `app/ponto/tests/test_ramo2b_c2_base_da_he.py:492` devolve cinco elementos. O diff passou a exigir seis nos motores 12x36 e Comercial, acrescentando a entrada da base da HE. `app/ponto/motor_calculo_v2.py:3084-3085,3541-3542`

| Teste e subcasos | Regra que protege | [nao verificado]
|---|---|
| `test_RED_pausa_que_cruza_o_marco_abate_so_a_parte_da_base` — 12x36 e Comercial (2) | Integral 760, base 700, pausa na base 20, indenização 40. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:514-522` |
| `test_RED_pausa_que_cruza_o_marco_com_previsto_zero_preserva_a_base_bruta` — 12x36 e Comercial (2) | Com previsto zero, o piso incide sobre a base bruta de 720 minutos. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:529-533` |
| `test_a_pausa_que_comeca_ou_termina_no_marco_fica_do_lado_certo` — 07:00–07:20 e 06:40–07:00 (2) | Gozo dentro da base de 0 e 20 minutos, indenização de 60 e 40, respectivamente. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:535-543` |

**Veredito pela regra:** os seis casos protegem a L-031, a L-032, o art. 71 §4 da CLT e a decisão específica RAMO2-B-C2-RESPOSTA-PAUSA-2611-1600. A evidência de x_2 termina no desempacotamento, antes da apuração da pausa. Violação dessas regras pelos seis ERROR [nao verificado]. `app/docs/LEIS.md:79,82,117`; `app/docs/PROMPTS.md:3071`

### Oito FAIL

A linha causal comum é `e, fe = entrada, 0.0`, em `app/ponto/motor_calculo_v2.py:1982`. Ela recupera a entrada integral, conservando `_e_he` como início da base da HE. A saída mantém o alcance anterior do RAMO2-B. `app/ponto/motor_calculo_v2.py:1952-1959,1978-1989`

| Teste e subcasos | Mecanismo da falha | [nao verificado]
|---|---|
| `test_RED_as_duas_pontas_juntas_nao_geram_HE` (1) | Recupera 9 minutos antes das 19h. Trabalhado 666 → 675; base líquida 660. A asserção de HE zero passou antes do FAIL. `app/ponto/tests/test_janela_he_saida.py:82-91` |
| `test_RED_so_a_entrada_18h51_conta_do_marco` (1) | Recupera os mesmos 9 minutos, sem cauda de saída. Trabalhado 660 → 669. `app/ponto/tests/test_janela_he_saida.py:100-104` |
| `test_pausa_colada_na_entrada_efetiva_e_a_mesma_do_motor` — 12x36 e Comercial (2) | Entrada 18:40 recuperada acrescenta 20 minutos brutos e 10 de pausa descontada. Trabalhado 780 → 790; pausa 20 → 30; base 700 e indenização 40. `app/ponto/tests/test_ramo2b_c2h_saida.py:228-256`; `app/ponto/motor_calculo_v2.py:3090-3126,3557-3584` |
| `test_segmentos_descontam_a_pausa_colada_na_entrada_efetiva` — 12x36 e Comercial (2) | Entrada efetiva passa de 19:00 para 18:40. O intervalo integral passa a começar às 18:50. O FAIL ocorre antes da medição dos segmentos. `app/ponto/tests/test_ramo2b_c2h_saida.py:266-283`; `app/ponto/motor_calculo_v2.py:3092-3095,3557-3560` |
| `test_releitura_e_alimentacao_seguem_desconto_do_motor` — fim 00:00 e 07:00 (2) | O carimbo da pausa passa de 19:00–19:20 para 18:50–19:20. O FAIL antecede a releitura e a alimentação. `app/ponto/tests/test_ramo2b_c2u_escopo.py:38-58`; `app/ponto/motor_calculo_v2.py:3092-3105` |

## 2. Julgamento pela regra — L-110

**Os oito FAIL guardam expectativas de entrada superadas pelo aval vigente.** O corte ENTRADA-IGUAL-SAIDA-V2-1712-1915 autoriza a entrada anterior ao marco no trabalhado e no noturno, para turnos que cruzam a meia-noite no 12x36 e no Comercial. `app/docs/CORTES.md:766`

A autorização alcança inclusive as antecipações diurnas das fixtures. O critério escrito é o horário do **turno previsto**, cuja autoridade verifica `hf <= hi`. `app/escala/servico_jornada.py:104-111`

A L-097 continua exigindo classificação da HE pela janela. As regras de pausa dentro da base e indenização continuam aplicáveis pela L-031, L-032 e pelo aval de 26/11. `app/docs/LEIS.md:79,82,117`; `app/docs/PROMPTS.md:3071`

Portanto, restaurar os oito números antigos pelo motor violaria o corte posterior. Certificá-los novamente exige aplicar a regra vigente, conforme a L-110. `app/docs/CORTES.md:766`; `app/docs/LEIS.md:138`

## 3. Menor ajuste para recuperar a inteira

**Nos seis ERROR**, alterar uma linha da fixture:

`app/ponto/tests/test_ramo2b_c2_base_da_he.py:492`

```diff
- return_value=(entrada, saida, 0, 0, marco)
+ return_value=(entrada, saida, 0, 0, marco, entrada)
```

A entrada da fixture já coincide com o marco das 19h. Todas as asserções permanecem válidas pela regra. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:474-477,514-543`

**Nos oito FAIL**, atualizar as expectativas e os comentários pela emenda autorizada.

| Local | Expectativa derivada da regra vigente |
|---|---|
| `app/ponto/tests/test_janela_he_saida.py:90,103` | Trabalhado 675 e 669. Preservar HE zero. |
| `app/ponto/tests/test_ramo2b_c2h_saida.py:256` | `(790, 700, 30, 40)`. Preservar HE zero na releitura. |
| `app/ponto/tests/test_ramo2b_c2h_saida.py:272-283` | Entrada 18:40, pausa 18:50–19:20. Medidas integral/base 790/700, pausas 30/20, divergências zero. |
| `app/ponto/tests/test_ramo2b_c2u_escopo.py:42-58` | Pausa carimbada desde 18:50 nos dois casos. Até 00:20, `(340, 0)`; até 07:20, `(730, 30)`. |

Valores derivados dos portões de desconto e das duas pontas da base. `app/ponto/motor_calculo_v2.py:3088-3126,3545-3584`; `app/ponto/calculador/alimentacao.py:152-185`; `app/ponto/calculador/periodo.py:759-773`

Preservar integralmente as testemunhas:

- **Col200, par cru:** uma única parcela de `180 × 8/7` minutos legais, sem duplicação na releitura. `app/ponto/tests/test_o280_bateria_da_lei.py:5585-5611`
- **Folga noturna:** 240 minutos de relógio, adicional pela régua cadastrada, bloqueio de HE preservado. `app/ponto/tests/test_he100_dia_sem_previsto.py:370-395`
- **Entrada noturna:** 390 minutos trabalhados e noturnos, base 360, HE zero, teto de pontualidade respeitado e controle dos regimes excluídos. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:326-365`

O menor ajuste identificado para os 14 vermelhos está nos testes. O retorno efetivo ao verde e a inteira integrada [nao verificado]. [nao verificado]

## 4. Dinheiro se a e5b pousar como está

| Classe de dia | Efeito deduzido do código |
|---|---|
| Folga noturna bloqueada, HE pendente ou recusada | Passa a pagar adicional noturno. Trabalhadas, FT pagável e HE continuam zeradas pelo bloqueio. `app/ponto/motor_calculo_v2.py:1660-1678` |
| Mesmo par cru repetido na mesma jornada de folga bloqueada | Adicional contado uma vez. Na fixture sintética do col200, 205,7143 minutos legais. `app/ponto/motor_calculo_v2.py:2764-2776`; `app/ponto/tests/test_o280_bateria_da_lei.py:5585-5598` |
| Turno que cruza com entrada antecipada | Aumenta o trabalhado líquido e, quando houver sobreposição noturna, o adicional conforme CCT. A HE continua calculada pela base recortada. `app/ponto/motor_calculo_v2.py:1092-1115,3088-3133,3545-3588` |
| Antecipação diurna dos oito FAIL | Aumenta o trabalhado líquido. A própria cabeça recuperada está fora da faixa noturna das 22h–05h. `app/ponto/motor_calculo_v2.py:82-119`; `app/ponto/tests/test_janela_he_saida.py:82-104` |

O adicional chega à lavratura e à rubrica 25 do TXT. O fator de redução é 8/7 ou 1 conforme o cadastro. `app/ponto/services/dia_pago.py:203,238-240`; `app/folha/export.py:437-462`; `app/ponto/motor_calculo_v2.py:1110-1115`

**Ressalva de alcance monetário:** recuperar a entrada pode fazer o par ultrapassar o gatilho de desconto de pausa de 360 minutos no 12x36 ou 240 no Comercial. Nessa classe limítrofe, a pausa dentro da base passa a ser descontada e a HE pode cair indiretamente. Isso merece conferência pelo alcance do aval, que destina a entrada recuperada ao trabalhado e ao noturno. `app/ponto/motor_calculo_v2.py:3099-3115,3563-3573`; `app/docs/CORTES.md:766`

O registro anterior do corte indica 9 colaboradores e 862 minutos de noturno na competência 11. `app/docs/CORTES.md:766` O impacto efetivo da e5b nas competências 11 e 12, os valores em reais, a unidade dos 205 minutos de produção do col200 e a incidência da classe limítrofe [nao verificado].

**Conclusão:** corrigir o contrato do mock, adequar as oito expectativas à regra já autorizada e conferir o efeito limítrofe antes do pouso. A base normativa está nos cortes existentes, observada a L-117. `app/docs/CORTES.md:755,766`; `app/docs/LEIS.md:140`

## 21/12 10:18 · sessao b8166cf0387e · - · - · origem=Ronald (tmux)

- **HE zero, noturno recuperado:** folga com previsto zero, janela ativa e autorização pendente ou recusada conserva o adicional, mantendo bloqueado o trabalhado e a HE. Feriado isolado conserva o bloqueio integral. `app/ponto/motor_calculo_v2.py:1624-1678`, `app/docs/CORTES.md:755`.
- **Turnos que cruzam a meia-noite, 12x36 e Comercial:** a entrada recuperada aumenta o trabalhado líquido e o noturno quando incide na janela noturna. A base da HE conserva o marco de entrada e a pausa dentro dos marcos. `app/docs/CORTES.md:766`, `app/ponto/motor_calculo_v2.py:3084-3133`, `:3541-3588`.
- Nos oito FAIL, os valores divergentes representam a aplicação da regra superveniente da entrada. A HE dos exemplos permanece zero onde testada, com base de 700 minutos no c2h. `app/ponto/tests/test_janela_he_saida.py:85-104`, `app/ponto/tests/test_ramo2b_c2h_saida.py:247-284`, `app/docs/CORTES.md:766`.
- Há possibilidade de alteração indireta da base quando a recuperação atravessa o limiar de desconto de pausa. Incidência concreta [nao verificado]. `app/ponto/motor_calculo_v2.py:3100-3115`, `:3563-3573`.
- O adicional chega à rubrica 25 em horas legais. A conversão usa 8/7 ou 1 conforme a régua cadastrada. HE noturna permanece subconjunto da HE exportada. `app/ponto/motor_calculo_v2.py:1106-1115`, `app/ponto/services/fechamento.py:1215-1244`, `app/folha/export.py:441-462`, `app/docs/LEIS.md:85-86`.
- O impacto financeiro efetivo da e5b por colaborador, competência e valor monetário permanece [nao verificado].

## 21/12 10:17 · sessao 5ce42e2996cf · - · - · origem=Ronald (tmux)

Os oito FAIL decorrem diretamente da recuperação de entrada em `app/ponto/motor_calculo_v2.py:1981-1982`, autorizada pelo corte posterior `app/docs/CORTES.md:766`.

| Vermelhos | Expectativa revista pela regra |
|---|---|
| `test_janela_he_saida.py:90,103` (2) | Trabalhado 675 e 669, respectivamente. HE zero. Base 660. |
| `test_ramo2b_c2h_saida.py:256` (2) | `(790,700,30,40)` — trabalhado, base, pausa descontada, indenização. |
| `test_ramo2b_c2h_saida.py:272` (2) | Entrada 18:40, pausa 18:50–19:20. Segmentos integral/base 790/700, pausas 30/20. |
| `test_ramo2b_c2u_escopo.py:47` (2) | Pausa carimbada 18:50–19:20 nos dois casos. Até 00:20, `(340,0)`; até 07:20, `(730,30)`. |

Cálculos deduzidos de `app/ponto/motor_calculo_v2.py:3088-3126,3545-3584`, `app/ponto/calculador/alimentacao.py:152-185` e `app/ponto/calculador/periodo.py:759-771`. Execução das expectativas revistas [nao verificado].

O menor ajuste compatível com o aval é atualizar essas expectativas antigas, preservando as asserções de HE, recorte de base, pausa e concordância entre leitores. Forçar os números antigos pela produção contrariaria `app/docs/CORTES.md:766` e a L-110, `app/docs/LEIS.md:138`.

Apenas os dias de turno que cruza no 12x36 e Comercial entram nesse alcance. Nas fixtures vermelhas, a antecipação é anterior às 22h, sem ganho de noturno pela entrada recuperada. `app/escala/servico_jornada.py:104-111`, `app/ponto/motor_calculo_v2.py:1092-1114`.

Há uma classe limítrofe a conferir: recuperar entrada pode acionar o desconto de pausa pelo limiar de duração integral, reduzindo indiretamente a base HE. `app/ponto/motor_calculo_v2.py:3094-3115,3560-3573`. Frequência e dinheiro em produção [nao verificado].

## 21/12 10:16 · sessao 643a5fa5c4e5 · - · - · origem=Ronald (tmux)

Seis ERROR têm a mesma causa: o mock de `_janela_do_par` devolve cinco elementos, enquanto os dois motores passaram a pedir e desempacotar seis. A porta real mantém a aridade determinada pelas opções. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:492`, `app/ponto/motor_calculo_v2.py:1961-1989,3084,3541`.

| Teste | ERROR | Regra preservada | [nao verificado]
|---|---:|---|
| `test_RED_pausa_que_cruza_o_marco_abate_so_a_parte_da_base` | 2 | Integral 760, base 700, pausa na base 20, suprimido 40. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:514-522` |
| `test_RED_pausa_que_cruza_o_marco_com_previsto_zero_preserva_a_base_bruta` | 2 | Piso do Art. 71 sobre base bruta 720 quando previsto é zero. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:529-533`, `app/ponto/calculador/regras.py:841-859` |
| `test_a_pausa_que_comeca_ou_termina_no_marco_fica_do_lado_certo` | 2 | Pausa após marco abate zero da base, pausa anterior abate 20. Indenização respectivamente 60 e 40. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:535-543` |

Esses testes guardam L-031, L-032, L-097 emendada e o aval específico RAMO2-B-C2-RESPOSTA-PAUSA-2611-1600. `app/docs/LEIS.md:79,82,117`, `app/docs/PROMPTS.md:3071`.

**Ajuste mínimo** em `app/ponto/tests/test_ramo2b_c2_base_da_he.py:492`, acrescentar a sexta ponta ao mock:

```python
return_value=(entrada, saida, 0, 0, marco, entrada)
```

A fixture começa no próprio marco, às 19:00. A recuperação autorizada de entrada não altera suas medidas. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:474-477`, `app/ponto/motor_calculo_v2.py:3087-3126,3545-3584`.

Preservar todas as asserções e o contrato de quatro e cinco elementos dos demais chamadores. `app/ponto/tests/test_ramo2b_c2x_janela.py:28-42`. Resultado após o ajuste [nao verificado].

## 21/12 10:15 · sessao 16ba80576820 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: incorporar os achados da guarda após o pouso da jp4 e fechar as lacunas de prova | onde: app/docs/CORTES.md:918-921

## 1. Placar da reconciliação

A lista nominal recuperada pelo x_2 coincide com o lote de 35 fichas registrado pela P2. A permanência agora exige violação comprovada, conforme o corte V3. `app/docs/RELATO.md:3747`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:61-68`.

| Disposição | Fichas |
|---|---:|
| Permanecem | 22 |
| Saíram | 2 |
| Duplicadas | 4 |
| Lacunas de prova | 7 |
| **Total reconciliado** | **35** |

**Lacunas nominais = 0.** A soma fecha sobre os 35 IDs do x_2, com as provas individualizadas abaixo.

## 2. Reconciliação ficha a ficha

A camada indicada corresponde ao papel da função onde ocorre a violação. Quando necessário, indico também a camada da autoridade consultada, seguindo `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:24-40`.

### Colaboradores e API

| ID | Pergunta | Camada | Disposição e sítio vivo |
|---|---|---|---|
| CO18 | Quantos dias úteis multiplicam VT e VA? | 3 | **Duplicada de IN07.** Os dias úteis já vêm da autoridade. O recálculo encontrado é o do custo do VT. `app/inteligencia/views.py:148,152,452,460`, `app/colaboradores/models.py:821-826,993-1006`. |
| CO45 | Que lançamentos entram na conferência, CSV e consulta pessoal? | 3 | **[nao verificado].** CSV por competência e ativos, consulta pessoal de todas as competências. Equivalência dos universos e cura histórica sem prova. `app/colaboradores/views.py:2044-2046,2072`, `app/docs/RELATO.md:1790`. |
| CO48 | Que linha de VT e valor de VA entram na configuração? | 3 | **Duplicada de IN07** quanto aos sítios R, que repetem o custo. A configuração permanece em `app/colaboradores/views.py:2269-2293,2310-2341`. A fórmula está em `app/inteligencia/views.py:152,460`, `app/colaboradores/models.py:826`. |
| AP12 | De quem é o PDF e quando o download sela o visto? | 0/3 | **Duplicada de HL26** quanto ao primeiro visto. As guardas de acesso dos canais possuem recortes próprios. `app/api/views.py:1215-1218,1235-1240`, `app/holerite/views.py:1236-1249,1296`. |
| AP13 | Quando o titular pode assinar ciência? | 0/3 | **Duplicada de HL28** quanto ao ato persistente da ciência. `app/api/views.py:1274-1291`, `app/holerite/views.py:1521-1537`. |
| AP20 | Que opção de hora é ofertável? | 3 | **Permanece.** `_opcoes_servidas` reproduz a recusa de `OUTRO_MOTIVO` da guarda da resposta. `app/api/views.py:2480-2487,2500`, `app/chamados/services/disputa_emissao.py:1604-1622`. |
| AP24 | Quando prontidão vem de snapshot, empresa ao vivo ou frota? | 3 | **[nao verificado].** Os caminhos agregam recortes diferentes e consultam vereditos publicados. A equivalência necessária para provar o recálculo permanece aberta. `app/api/views_mensageria.py:206-245,261-314`, `app/inteligencia/calculadores.py:182-235`. |
| AP28 | Quem aparece sem plano, adesão ou código cadastral? | 3 | **Permanece** pela componente adesão, com os leitores irregulares identificados no x_1. A API já consulta `ids_com_adesao`. O R histórico relativo à validade do código continua [nao verificado], pois código ausente e código inválido são perguntas distintas. `app/api/views_mensageria.py:1234-1263,1289-1302`, `app/ponto/services/faltas_de_hoje.py:55`, `app/ponto/services/deslogados.py:161`, `app/colaboradores/services/cadastro.py:53-60`. |

### Relatórios e holerite

| ID | Pergunta | Camada | Disposição e sítio vivo |
|---|---|---|---|
| RL09 | Em qual universo medir e publicar divergência? | 3 | **Saiu.** LIMPEZA-1 retirou `bin/gate_cobranca.sh`. Os leitores atuais preservam a ausência de medição como `None` ou `?`. `app/docs/LAPIDES.md:1010`, `app/docs/CORTES.md:747`, `app/folha/porta_export.py:691-700`, `bin/placar_code.sh:330-332`. |
| RL18 | Que pessoas compõem o lote conforme situação? | 3 | **[nao verificado].** Seleção explícita de IDs e seleção por situação representam recortes diferentes. `app/relatorios/views.py:1263-1269`, `app/relatorios/services.py:124-130,247`, `app/relatorios/lote_espelho.py:200-208`. |
| HL07 | Quem conta como publicado, ausente ou transferido? | 3 | **Permanece.** Com primeira sequência assinada e segunda sem ciência, a matriz pode produzir âmbar e o resumo indicar zero sem ciência. `app/holerite/matriz.py:59-76,154-160,207,262-265,455-475`, `app/holerite/views.py:295-305`. |
| HL23 | Quando avulso publica ou substitui? | 1/2 | **[nao verificado].** Substituição avulsa e publicação incremental possuem guardas e atos distintos. A identidade do R histórico permanece sem demonstração. `app/holerite/views.py:1169-1201`, `app/holerite/motor.py:433-448,490-510`. |
| HL26 | Que entrega carimba sessão ou visto? | 0 | **Permanece.** Dois escritores do primeiro visto. `app/holerite/views.py:1296`, `app/api/views.py:1239-1240`. |
| HL27 | Que fato satisfaz a prova de entrega? | 3 | **Permanece.** O JavaScript habilita a ação de ciência pelo clique, enquanto a porta consulta a prova de entrega. `app/templates/holerite/meus.html:24-36,49-55`, `app/holerite/views.py:1486-1503,1526`. |
| HL28 | Quando o titular assina e qual ato único fica? | 0 | **Permanece.** Dois escritores da assinatura. `app/holerite/views.py:1533-1537`, `app/api/views.py:1287-1291`. |
| HL31 | Que estados entram no CSV da célula? | 3 | **Permanece.** CSV usa igualdade individual de estado onde a gaveta usa o conjunto de estados do filtro. `app/holerite/views.py:397-413,434,1079`, `app/holerite/matriz.py:379-380`. |

### Férias

| ID | Pergunta | Camada | Disposição e sítio vivo |
|---|---|---|---|
| FE05 | Qual ciclo permite oferecer agendamento? | 3 | **Permanece.** O template repete `pode_agendar`. `app/ferias/models.py:233-234`, `app/templates/ferias/saldo.html:46`. |
| FE06 | Quando oferecer venda e qual quantidade gravar? | 3 | **[nao verificado].** A prévia consulta o teto publicado e calcula a quantidade solicitada. Equivalência integral com o predicado de oferta sem prova. `app/core/views_ia.py:544-552`, `app/ferias/models.py:237-242`, `app/ferias/services.py:337-357`. |
| FE07 | Que ciclo pode ser excluído? | 3, porta | **Permanece.** Coordenada recuperada. A porta reproduz a condição de inexistência de agendamentos vivos. `app/ferias/models.py:245-246,296-307`, `app/ferias/services.py:881-894`. |
| FE08 | Qual agendamento oferece cancelamento comum? | 3 | **Permanece.** `saldo.html` oferece pelo estado gravado, sem considerar o início do gozo conforme o juiz temporal. `app/templates/ferias/saldo.html:70-77`, `app/ferias/models.py:334-341`, `app/ferias/views.py:846`. |
| FE09 | Que estado admite correção administrativa? | 3, porta | **Permanece.** Duplicidade entre `RECUSA_*` e `pode_cancelar_admin` expressamente registrada. A cura `96796e7a` impediu cancelamento duplo, mas a regra duplicada segue aberta. `app/ferias/models.py:344-355`, `app/ferias/services.py:695-696`, `app/docs/BACKLOG.md:2321,2558`. |
| FE25 | Que empresa e situação selecionam o PDF? | 3 | **Permanece.** Lista e PDF recompõem o filtro de vencendo, e há repetição também no recorte sem agendamento. `app/ferias/views.py:40,65-75`, `app/relatorios/services.py:312-321`, `app/ferias/models.py:255-261`. |

### Pautas, configuração e inteligência

| ID | Pergunta | Camada | Disposição e sítio vivo |
|---|---|---|---|
| PA03 | Que universo compara pago e devido e em qual grupo cai a pessoa? | 2/3 | **[nao verificado].** O comando mede lista explícita e o corretor de folgas mede competências afetadas pela edição. Ambos consultam o recálculo de fechamento. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:97-144`, `app/escala/folgas.py:794-853`. |
| PA10 | Quando gravar leitura, conclusão automática ou cancelamento? | 3 | **Permanece** pela oferta de cancelamento. A view repete `not p.feito_em` no universo que a porta já verifica. `app/pautas/views.py:58`, `app/pautas/services.py:322-338,352-371`. |
| CF02 | Que elos rodam depois da raiz, com qual ordem? | 3 | **Permanece** no componente de ordenação. A sombra reconstrói o percurso dos gatilhos cuja ordem deve acompanhar a cadeia real. `app/config/crons.py:1962-2007,2077-2095`. |
| IN06 | Que datas e empresa o painel aceita ou assume? | 3 | **Permanece.** Autoridade devolve `data_fim`, mas o template transmite `hoje`, podendo alterar o recorte do detalhe. `app/inteligencia/views.py:32-51,72,240,517`, `app/templates/inteligencia/index.html:33,255`. |
| IN07 | Quais valores de VA e VT compõem total e detalhe? | 3 | **Permanece.** VT repete `custo_mensal` e VA possui duas fórmulas respondedoras do custo. `app/colaboradores/models.py:821-826`, `app/inteligencia/views.py:152-160,460-481`. |
| IN08 | Que indicadores e limites de jornada entram no detalhe e PDF? | 3 | **Permanece.** Limiar de extras acima de dez horas repetido no painel e detalhe. `app/inteligencia/views.py:126,388`. |

### Fichas c5

| ID | Pergunta | Camada | Disposição e sítio vivo |
|---|---|---|---|
| H15 | Quantos minutos fixos de HE declara a escala? | 1, autoridade | **Permanece.** O produtor de DNA repete a conversão do juiz e é efetivamente chamado pela porta da célula. Camada formal do produtor [nao verificado]. `app/escala/models.py:319-333`, `app/ponto/management/commands/gerar_celulas.py:128-131,349`, `app/ponto/portas/celula.py:1419,1471,1480`. |
| NE2 | Qual é a data-limite da âncora do vínculo? | 1, com caminho consumidor 3 | **Permanece.** Dois respondedores da mesma expressão. `app/escala/models.py:1113`, `app/escala/services/fase_na_tela.py:23-25`. |
| NC4 | Qual resposta admite validação em lote sob trava? | 3 | **Permanece.** O comando usa o juiz genérico, que classifica em A escolha afirmativa classificada em C pelo juiz específico do lote. `app/chamados/juizes.py:2244-2257`, `app/chamados/services/validacao.py:1347-1383`, `app/chamados/management/commands/validar_classe_a.py:41,79-82`. |
| NK25 | Quando a associação do código é inequívoca e qual unidade fica? | 3 | **Permanece.** O PDF escolhe descrição arbitrariamente quando a associação é ambígua e a FK está ausente. `app/folha/rubricas.py:11-31`, `app/folha/pdf_export.py:86-101`, `app/folha/models.py:54-61,261-277`. |
| NK28 | Quando a tentativa é falha, divergente ou zero? | 2/3 | **[nao verificado].** Leitor atual consome `estado_da_porta`. Ocorrência do R histórico e cura correspondente sem prova. `app/folha/porta_export.py:1237-1254,1367,1428-1434`, `app/docs/RELATO.md:1790`. |
| NK30 | Como repartir vigências e combinar resultados? | 2/3 | **Saiu.** Ambos os caminhos consultam `apurar_por_fatia`. O ramo sem vigência preserva o universo de batidas da tela por corte explícito. `app/ponto/services/fechamento.py:167-209,991-994`, `app/ponto/services/espelho.py:1223-1246`. Commit específico posterior ao P0 [nao verificado]. |
| NK31 | Quando aplicações empatam e qual consequência? | 3 | **Permanece.** A apresentação considera todas as aplicações ativas, mas o juiz exige vigência na competência. `app/core/services/aplicacao_convencao.py:51-64`, `app/core/regua_cct.py:254-274`, `app/templates/core/config/aplicacoes.html:47-51,67-71`. |

**Conferência do subtotal:** 22 + 2 + 4 + 7 = **35**.

HL19 permanece uma remissão a HL31, conforme x_2, e a divergência do CSV continua demonstrada em `app/holerite/views.py:1079`.

## 3. Casamento das nove perguntas do x_1

| Pergunta | Correspondência no lote nominal | Prova viva |
|---|---|---|
| Pode agendar férias? | **FE05, mesma** | `app/ferias/models.py:234`, `app/templates/ferias/saldo.html:46` |
| Quem pertence ao filtro da célula? | **HL31, mesma** | `app/holerite/views.py:434,1079` |
| Silêncio continua vigente? | **TELA-26, nova perante as 35** | `app/chamados/models.py:561-565`, `app/templates/chamados/partials/_busca_arquivados.html:48` |
| Quais batidas apuráveis determinam a última marca viva? | **Nova perante as 35** | `app/ponto/turnos.py:2992-3024`, `app/colaboradores/services/ficha.py:145`, `app/ponto/services/deslogados.py:174-175` |
| Já aderiu ao ponto? | **AP28, mesma componente** | `app/ponto/services/adesao.py:48-65`, `app/api/views_mensageria.py:1254-1263`, `app/ponto/services/faltas_de_hoje.py:55`, `app/ponto/services/deslogados.py:161` |
| Período está vencido? | **TELA-49, nova expressão de apresentação perante as 35**, relacionada ao estado selecionado em FE25 | `app/ferias/models.py:98-105`, `app/templates/relatorios/ferias_vencendo.html:50-53` |
| Período está vencendo nos próximos 60 dias? | **FE25 / TELA-107, mesma componente** | `app/ferias/views.py:65`, `app/relatorios/services.py:319,352`, `app/ferias/models.py:255-261` |
| Pode enviar para confirmação? | **Nova perante as 35** | `app/ferias/views.py:946-956`, `app/templates/ferias/_secao_colab.html:124-125` |
| Pode oferecer cancelamento normal? | **FE08, mesma** | `app/ferias/models.py:340-341`, `app/templates/ferias/saldo.html:70-77` |

**Subtotal do casamento:** cinco correspondências com o lote nominal e quatro perguntas adicionais. O inventário nominal das demais 588 fichas da P0 permanece [nao verificado]. Portanto, a novidade perante toda a P0 permanece [nao verificado].

## 4. NE2

| Elemento | Identificação |
|---|---|
| Pergunta | Qual é a data-limite admissível da âncora? |
| Autoridade | `EscalaColaborador.recusa_ancora_futura`, que calcula o limite em `app/escala/models.py:1085-1118`. |
| Respondedor redundante | `teto_da_ancora(hoje, data_inicio)`, função autônoma que devolve a mesma data em `app/escala/services/fase_na_tela.py:23-25`. |
| Leitor direto do redundante | `ancora_da_marcacao`, `app/escala/services/fase_na_tela.py:28-37`. |
| Leitores indiretos | `fase_sugerida`, `app/escala/services/fase_na_tela.py:72,86`, e `app/colaboradores/views_fase.py:60,64,119-134`. |
| Leitores da autoridade | `app/colaboradores/services/vinculo.py:162-165`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:185-189`. |
| Apresentação | `app/templates/colaboradores/partials/_fase_12x36.html:19,26,34,38,43`, `app/templates/colaboradores/painel_vinculo.html:172-174`. |

**Classificação:** pergunta elementar de camada 1, com segundo respondedor utilizado pelo caminho de camada 3. A identidade é contada uma vez, na camada 1. `app/escala/models.py:1113`, `app/escala/services/fase_na_tela.py:23-37`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:24`.

Consumidores dinâmicos ou externos [nao verificado].

## 5. Camada 0 — revisão do censo anterior

O x_4 demonstra irregularidades de escrita que o x_1 deixou fora do placar. A L-007 exige escritor canônico por estado. `app/docs/LEIS.md:65`.

| Pergunta violada | Escritores vivos | Ficha |
|---|---|---|
| Quando ocorreu o primeiro visto do holerite? | `app/holerite/views.py:1296`, `app/api/views.py:1239-1240` | HL26 / AP12 |
| Quando foi registrada a ciência? | `app/holerite/views.py:1533-1537`, `app/api/views.py:1287-1291` | HL28 / AP13 |
| Quando houve aviso bem-sucedido do holerite? | `app/holerite/servicos.py:112-114`, `app/holerite/views.py:1762-1772`, `app/holerite/management/commands/lembrar_holerites.py:94-104` | Adicional ao lote de 35 |

**Camada 0 = 3 perguntas violadas, envolvendo sete sítios de escrita.**

O universo examinado compreende as 12 perguntas factuais do x_1, acrescidas de primeiro visto e aviso de holerite. Das 14, três possuem irregularidade comprovada. As outras onze correspondem aos fatos abaixo, nos sítios examinados.

| Fato | Referência |
|---|---|
| Batida | `app/ponto/models.py:25-72`, `app/ponto/registro_batida.py:171-230` |
| Publicação de holerite | `app/holerite/models.py:103-123`, `app/holerite/motor.py:490-510` |
| Lote de holerites | `app/holerite/models.py:7-30` |
| TXT entregue | `app/folha/models.py:75-101,145-188` |
| Célula editada | `app/escala/models.py:1793-1801,1837-1861` |
| Ausência | `app/ponto/models.py:665-779` |
| Vínculo | `app/escala/models.py:1007-1039` |
| Histórico do vínculo | `app/colaboradores/models.py:548-582` |
| Tipo de escala | `app/escala/models.py:23-79` |
| Folga pontual | `app/escala/models.py:1740-1763`, `app/ponto/precedencia.py:226-250`, `app/escala/alimentacao.py:83-104` |
| Silêncio do chamado | `app/chamados/models.py:104,561-565` |

Duas questões de escrita ainda merecem classificação:

- Publicação avulsa e incremental, com identidade dos atos [nao verificado]. `app/holerite/views.py:1169-1201`, `app/holerite/motor.py:433-510`.
- Leitura e conclusão de pauta, com operações humanas e automáticas numa mesma porta. A equivalência de seus atos para efeito da contagem permanece [nao verificado]. `app/pautas/services.py:245-319`, `app/pautas/tests/test_contract_um_escritor.py:18-19,35-60`.

## 6. Camada 3 — contador fechado do universo reconciliado

Às nove perguntas do x_1 somam-se as seguintes quinze, deduplicadas pelos sítios e perguntas comprovados.

| Pergunta adicional | Ficha | Prova |
|---|---|---|
| Opção de hora ofertável | AP20 | `app/api/views.py:2480-2487` |
| Universo de documentos e ciência | HL07 | `app/holerite/matriz.py:154-160,262-265` |
| Prova de entrega para oferecer ciência | HL27 | `app/templates/holerite/meus.html:49-55` |
| Elegibilidade de exclusão de período | FE07 | `app/ferias/services.py:881-894` |
| Elegibilidade da correção administrativa | FE09 | `app/ferias/services.py:695-696` |
| Oferta de cancelamento de pauta | PA10 | `app/pautas/views.py:58` |
| Ordem dos elos encadeados | CF02 | `app/config/crons.py:2077-2095` |
| Recorte temporal do painel | IN06 | `app/inteligencia/views.py:32-51`, `app/templates/inteligencia/index.html:255` |
| Custo do VT | IN07 / CO18 / CO48 | `app/inteligencia/views.py:152,460`, `app/colaboradores/models.py:821-826` |
| Custo do VA | IN07 | `app/inteligencia/views.py:155-160,474-481` |
| Limiar de alerta de HE | IN08 | `app/inteligencia/views.py:126,388` |
| Elegibilidade da validação em lote | NC4 | `app/chamados/management/commands/validar_classe_a.py:41`, `app/chamados/services/validacao.py:1347-1383` |
| Associação de rubrica no PDF | NK25 | `app/folha/pdf_export.py:86-101` |
| Consequência do empate de aplicações | NK31 | `app/core/services/aplicacao_convencao.py:51-64`, `app/core/regua_cct.py:254-274` |
| Competência pré-selecionada | Pendência já registrada | `app/core/juizes.py:837-838`, `app/folha/views.py:100-109`, `app/ponto/janelas.py:36-45,72-75` |

A última pendência possui contraprova estática. Em empresa com corte dia 21, no dia 21/12 a competência corrente termina em janeiro, enquanto o seletor assume dezembro. `app/ponto/janelas.py:22-45`, `app/folha/views.py:100-103`.

**Camada 3 = 9 + 15 = 24 perguntas violadas.** IN07 contribui com duas perguntas componentes independentes, VT e VA. NE2 está reservado à camada 1 e H15 aguarda classificação do produtor derivado. `app/inteligencia/views.py:152-160,460-481`, `app/escala/services/fase_na_tela.py:23-25`, `app/ponto/management/commands/gerar_celulas.py:128-131`.

## 7. Totais por camada

| Camada | Contador comprovado | Universo contado |
|---|---:|---|
| 0 — Fato cru | **3** | Perguntas de escrita comprovadamente violadas entre os 14 fatos e carimbos examinados. |
| 3 — Consumidor | **24** | União deduplicada das nove perguntas do x_1, das violações consumidoras demonstradas na reconciliação das 35 e da competência pré-selecionada. |
| **Total C0 + C3** | **27** | As 27 perguntas individualizadas nas seções 3, 5 e 6. |

O contador fecha sobre esse universo nominal comprovado. A cobertura exaustiva das 623 fichas da P0 e de todos os escritores e consumidores da aplicação permanece [nao verificado]. O P0 registrou 1.031 faces em 623 fichas. `app/docs/RELATO.md:90,503,4332`.

## 8. Reservado para depois do pouso da jp4 [nao verificado]

- Extrair as arestas proibidas, ciclos, respondedores redundantes e recalculadores efetivamente encontrados pela guarda. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:69-78`.
- Reconciliar as 101 de 103 perguntas classificadas na P3a, o passivo de `status_do_dia_lavrado` e as 175 arestas da P3d, com uma proibida registrada e zero cicl

[truncado em 20000 de 20887 caracteres]

## 21/12 10:12 · sessao eafd1aef3baf · - · - · origem=Ronald (tmux)

**16 fichas reconciliadas nominalmente.** 6 permanecem, 1 saiu, 4 duplicam outras fichas e 5 têm comprovação semântica pendente.

| ID | Camada do sítio | Disposição e prova |
|---|---:|---|
| CO18 | 3 | Duplicada de IN07. Os dias úteis já vêm da autoridade. O recálculo é do custo mensal de VT. `app/inteligencia/views.py:148,152,452,460`, `app/colaboradores/models.py:821-826,993-1006` |
| CO45 | 3 | [nao verificado]. CSV por competência e ativos, consulta pessoal de todas as competências. `app/colaboradores/views.py:2044-2046,2072` |
| CO48 | 3 | Duplicada de IN07 nos sítios R. `app/inteligencia/views.py:152,460`, `app/colaboradores/models.py:826` |
| AP12 | 0 | Duplicada de HL26 quanto ao visto. A guarda de acesso distingue expressamente API e web. `app/api/views.py:1215-1218,1235-1240`, `app/holerite/views.py:1236-1249,1296` |
| AP13 | 0 | Duplicada de HL28. `app/api/views.py:1274-1291`, `app/holerite/views.py:1521-1537` |
| AP20 | 3 | Permanece. Opções de hora filtradas pelo consumidor, repetindo a recusa de `OUTRO_MOTIVO`. `app/api/views.py:2480-2487,2500`, `app/chamados/services/disputa_emissao.py:1604-1622` |
| AP24 | 3 | [nao verificado]. Agregação de prontidão por snapshot ou consulta ao juiz, sem equivalência indevida demonstrada. `app/api/views_mensageria.py:206-245,261-314`, `app/inteligencia/calculadores.py:182-235` |
| AP28 | 3 | [nao verificado]. Ausência de código e validade numérica são perguntas distintas. Adesão já consulta sua autoridade. `app/api/views_mensageria.py:1234-1263,1289-1302`, `app/colaboradores/services/cadastro.py:53-60`, `app/folha/export.py:989-997` |
| RL09 | 3 | Saiu pela LIMPEZA-1. Script removido e ausência de medição preservada nos leitores. `app/docs/LAPIDES.md:1010`, `app/docs/CORTES.md:747`, `app/folha/porta_export.py:691-700`, `bin/placar_code.sh:330-332` |
| RL18 | 3 | [nao verificado]. Escolha explícita de IDs distinta da seleção por situação. `app/relatorios/views.py:1263-1269`, `app/relatorios/services.py:124-130,247`, `app/relatorios/lote_espelho.py:200-208` |
| HL07 | 3 | Permanece. Matriz conta pessoa com documento sem ciência, resumo/drawer considera primeira sequência. Primeira assinada e segunda sem ciência produzem âmbar e zero pessoas sem ciência no resumo. `app/holerite/matriz.py:59-76,154-160,207,262-265,455-475`, `app/holerite/views.py:295-305`, `app/templates/holerite/_quadrinho_celula.html:13-15` |
| HL23 | 1/2 | [nao verificado]. Guardas vivas, mas publicação incremental e substituição avulsa são atos distintos. `app/holerite/views.py:1169-1201`, `app/holerite/motor.py:433-448,490-510` |
| HL26 | 0 | Permanece. Dois escritores do primeiro visto. `app/holerite/views.py:1296`, `app/api/views.py:1239-1240` |
| HL27 | 3 | Permanece na oferta da ciência. JS habilita por clique, independentemente da prova que o servidor consulta. `app/templates/holerite/meus.html:24-36,49-55`, `app/holerite/views.py:1486-1503,1526` |
| HL28 | 0 | Permanece. Dois escritores da assinatura. `app/holerite/views.py:1533-1537`, `app/api/views.py:1287-1291` |
| HL31 | 3 | Permanece. CSV diverge do filtro universal. `app/holerite/views.py:397-413,434,1079`, `app/holerite/matriz.py:379-380` |

**Camada 0 adicional.** O carimbo de aviso do holerite possui três escritores vivos. `app/holerite/models.py:134-135`, `app/holerite/servicos.py:112-114`, `app/holerite/views.py:1762-1772`, `app/holerite/management/commands/lembrar_holerites.py:94-104`. A operação representa um push entregue ao titular. As rotas estão em `app/holerite/urls.py:14-15,39`. A execução automática do lembrete em produção permanece [nao verificado], conforme `app/config/crons.py:1495`.

Total comprovado neste recorte, fora das perguntas de outros exploradores, de três perguntas violadas de C0 — visto, assinatura e aviso — e quatro de C3 — AP20, HL07, HL27 e HL31.

## 21/12 10:12 · sessao 244cf8438bb3 · - · - · origem=Ronald (tmux)

**Subtotal 12/12 fichas nominais:** 10 permanecem, 0 saíram, 0 duplicadas internas e 2 com violação ou cura [nao verificado]. Base nominal x_2, conferida em `app/docs/RELATO.md:3747`.

| ID | Pergunta e camada do leitor irregular | Disposição e código vivo |
|---|---|---|
| FE05 | Oferta de agendamento, C3 | Permanece. `app/ferias/models.py:233-234`, `app/templates/ferias/saldo.html:46`. |
| FE06 | Venda e quantidade, C3 | [nao verificado]. O preview calcula quantidade solicitada e consulta teto publicado. `app/core/views_ia.py:544-552`, `app/ferias/models.py:237-242`, `app/ferias/services.py:337-357`. |
| FE07 | Elegibilidade da exclusão, C3/porta | Permanece. A porta decide pela contagem do mesmo conjunto de estados vivos. `app/ferias/models.py:245-246,296-307`, `app/ferias/services.py:881-894`. |
| FE08 | Oferta de cancelamento comum, C3 | Permanece no template. `app/templates/ferias/saldo.html:70-77`, `app/ferias/models.py:334-341`, `app/ferias/views.py:846`. Escritor sob trava possui universo próprio. `app/ferias/services.py:661-674`. |
| FE09 | Estado elegível para cancelamento administrativo, C3/porta | Permanece. A fila declara a duplicidade entre `RECUSA_*` e `pode_cancelar_admin`. `app/docs/BACKLOG.md:2558`, `app/ferias/models.py:296-307,344-355`, `app/ferias/services.py:695-696`. A cura `96796e7a` impediu cancelamento duplo e preservou a dívida da regra. `app/docs/BACKLOG.md:2321`. |
| FE25 | Seleção dos períodos vencendo, C3 | Permanece. `app/ferias/views.py:65-75,761-776`, `app/relatorios/services.py:312-321`, `app/ferias/models.py:255-261`. |
| PA03 | Universo pago/devido e classificação, C2/C3 | [nao verificado]. Comando mede lista explícita e correção de folgas mede competências afetadas pela edição. Ambos chamam autoridade de recálculo. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:97-144`, `app/escala/folgas.py:794-853`. |
| PA10 | Oferta de cancelamento, C3 | Permanece. A vista de autoria filtra enviadas e não canceladas antes de decidir `not p.feito_em`. A porta decide pela mesma condição nesse universo. `app/pautas/services.py:322-338,352-371`, `app/pautas/views.py:58`. |
| CF02 | Ordem dos elos encadeados, C3 | Permanece. A sombra percorre novamente o grafo de gatilhos, exigindo mesma ordem. `app/config/crons.py:1962-2007,2077-2095`. Igualdade integral do universo simulado [nao verificado]. |
| IN06 | Recorte temporal aceito, C3 | Permanece. A autoridade devolve `data_fim` e o template transmite `hoje`, alterando o recorte do detalhe e PDF. `app/inteligencia/views.py:32-51,72,166-199,240,517`, `app/templates/inteligencia/index.html:33,255`. |
| IN07 | Custo VT e custo VA, C3 | Permanece. VT possui autoridade `custo_mensal` em `app/colaboradores/models.py:821-826`, repetida em `app/inteligencia/views.py:152,460`. VA possui dois respondedores, painel e detalhe em `app/inteligencia/views.py:155-160,474-481`. Autoridade VA independente [nao verificado]. |
| IN08 | Limiar de alerta HE, C3 | Permanece. Mesmo limiar `horas_extras__gt=10` no painel e detalhe. `app/inteligencia/views.py:126,388`. |

**Contagem C3 neste recorte:** 10 fichas, 11 perguntas componentes se contabilizados VT e VA individualmente. Dessas, três pertencem às nove perguntas do x_1 — FE05, FE08 e FE25/TELA-107. As outras oito são adicionais. As fórmulas de CO18/CO48 incidem nos mesmos sítios de custo da IN07. `app/inteligencia/views.py:147-161,451-486`.

TELA-49 e envio de confirmação possuem perguntas diferentes das 35 fichas nominais. `app/ferias/models.py:98-105`, `app/templates/relatorios/ferias_vencendo.html:50-53`, `app/ferias/views.py:938-956`, `app/templates/ferias/_secao_colab.html:124-125`. Correspondência com as demais 588 fichas da P0 [nao verificado].

PA10 tem escritas humanas e automáticas de `feito_em` e `lido_em` em funções distintas do mesmo service. O tripwire existente considera o arquivo como escritor canônico. A equivalência dos atos humano e automático para contagem de C0 requer resolução [nao verificado]. `app/pautas/services.py:245-258,274-319`, `app/pautas/tests/test_contract_um_escritor.py:18-19,41-60`.

## 21/12 10:11 · sessao f9df125ba133 · - · - · origem=Ronald (tmux)

| ID | Pergunta | Camada e disposição | Prova viva |
|---|---|---|---|
| H15 | Quantos minutos fixos de HE declara o template? | C1 autoridade, **permanece**. Camada formal do produtor de DNA [nao verificado]. | O produtor repete a conversão do juiz, sendo chamado pela porta de geração. `app/escala/models.py:319-333`, `app/ponto/management/commands/gerar_celulas.py:128-131,349`, `app/ponto/portas/celula.py:1419,1471,1480`. |
| NE2 | Qual o limite da âncora? | C1, **permanece**, dois respondedores elementares, um usado no caminho C3. | `app/escala/models.py:1085-1118`, `app/escala/services/fase_na_tela.py:23-25`. |
| NC4 | Qual resposta admite validação em lote sob trava? | C2 autoridade, C3 CLI, **permanece**. | O CLI usa classe genérica, que aceita escolha afirmativa em A, enquanto o lote a classifica em C. `app/chamados/juizes.py:2244-2257`, `app/chamados/services/validacao.py:1223,1244,1347-1383`, `app/chamados/management/commands/validar_classe_a.py:41,79-82,128-132`. |
| NK25 | Qual associação de código é inequívoca e qual unidade fica? | C1 autoridade, C3 PDF, **permanece** quanto ao rótulo. | O vínculo recusa catálogo ambíguo, porém o PDF escolhe descrição por sobrescrita do dicionário quando não há FK. A unidade vem corretamente de `r.tipo`. `app/folha/rubricas.py:11-31`, `app/folha/models.py:54-61,261-277`, `app/folha/pdf_export.py:86-101,117-119`. |
| NK28 | Quando a tentativa é falha, divergente ou zero? | C2/C3, **[nao verificado]**. | Sítio atual consome estado publicado. Prova de ocorrência histórica ou cura ausente. `app/folha/porta_export.py:1237-1254,1367,1428-1434`, `app/docs/RELATO.md:1790`. |
| NK30 | Como repartir vigências e combinar resultados? | C2 autoridade, C3 consumidor, **saiu**. | Extração de `apurar_por_fatia` descrita em `app/ponto/services/fechamento.py:167-209`, chamado pela folha `:991-994` e pelo espelho `app/ponto/services/espelho.py:1223-1229`. Ramo sem vigência preserva universo explicitamente autorizado de batidas `:1231-1246`. A data de retirada posterior ao P0 [nao verificado]. |
| NK31 | Quando aplicações empatam e qual consequência? | C1 autoridade, C3 apresentação, **permanece**. | Contador considera apenas linhas ativas, enquanto juiz exige vigência na competência. Alerta anuncia piso legal mesmo quando uma linha não é vigente. `app/core/services/aplicacao_convencao.py:51-64`, `app/core/views_config.py:377-385`, `app/core/regua_cct.py:254-274`, `app/templates/core/config/aplicacoes.html:47-51,67-71`. |

**Subtotal C5:** cinco permanecem, uma saiu, uma [nao verificado], zero duplicadas.

**NE2.** `teto_da_ancora`, função autônoma que retorna uma data, repete a expressão interna de `recusa_ancora_futura`. O único chamador direto encontrado é `ancora_da_marcacao`, que alimenta `fase_sugerida` e a view. A tela consome a âncora proposta. `app/escala/services/fase_na_tela.py:23-37,72,86`, `app/colaboradores/views_fase.py:60,64,119-134`, `app/templates/colaboradores/partials/_fase_12x36.html:19,26,34,38,43`. Leitores diretos da recusa canônica são a porta de vínculo e comando retroativo. `app/colaboradores/services/vinculo.py:162-165`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:185-189`.

Contar NE2 uma vez, na pergunta elementar C1, com o recálculo situado no caminho C3. Impacto produtivo [nao verificado].

## 21/12 10:07 · sessao 184af391904d · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

## 1. Mutantes

Reconstruí cinco mutantes a partir de x_2. Os cinco passaram individualmente por `git apply --check --recount --unidiff-zero` sobre os arquivos da cópia. Os nomes foram atribuídos neste recorte. O conteúdo exato dos mutantes originais em memória e a certificação do SHA permanecem [nao verificado].

```diff
# mut: CartorioAdesaoCivil
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1429,2 +1429,4 @@
-    from ponto.turnos import dia_das_batidas
-    adesao = next(iter(dia_das_batidas(c, None, None).values()), None)
+    from ponto.models import Batida
+    _p = Batida.objects.filter(
+        colaborador=c, retratada_em__isnull=True).order_by('timestamp').first()
+    adesao = _tz.localdate(_p.timestamp) if _p else None
```

Testemunha comportamental em `app/ponto/tests/test_pisos_adesao_f5.py:134-138`.

```diff
# mut: NucleoDiaCivil
--- a/app/ponto/calculador/nucleo.py
+++ b/app/ponto/calculador/nucleo.py
@@ -120 +120 @@
-            k = str(_dia_do_par)
+            k = str(_e.date())
```

Testemunhas em `app/ponto/tests/test_e6_oraculo_julga_impar.py:151-170` e `:207-214`.

```diff
# mut: NucleoAceitaSemDia
--- a/app/ponto/calculador/nucleo.py
+++ b/app/ponto/calculador/nucleo.py
@@ -115,3 +115,5 @@
-            if len(_par) < 3 or _par[2] is None:
-                raise ValueError('cobertura incompleta: par sem dia_da_jornada')
-            _e, _s, _dia_do_par = _par[:3]
+            if len(_par) >= 3:
+                _e, _s, _dia_do_par = _par[0], _par[1], _par[2]
+            else:
+                _e, _s = _par
+                _dia_do_par = None
@@ -120 +122 @@
-            k = str(_dia_do_par)
+            k = str(_dia_do_par) if _dia_do_par is not None else str(_e.date())
```

Testemunhas em `app/ponto/tests/test_e6_oraculo_julga_impar.py:172-186`.

```diff
# mut: AlimentacaoSemGuarda
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -441,2 +440,0 @@
-    if insumos['contadores'].get('sem_dia_da_jornada'):
-        raise RecusaDeProcedencia('cobertura incompleta: sem_dia_da_jornada nos períodos do motor')
```

Testemunha em `app/ponto/tests/test_e6_oraculo_julga_impar.py:188-205`.

```diff
# mut: DiaPagoCivil
--- a/app/ponto/services/dia_pago.py
+++ b/app/ponto/services/dia_pago.py
@@ -114,3 +113,0 @@
-    dia = mapa.get(id(p)) if mapa is not None else None
-    if dia is None:
-        raise RecusaDeProcedencia('sem_dia_da_jornada: período sem dia atribuído pelo motor')
@@ -119 +116 @@
-    return dia
+    return timezone.localtime(p.entrada).date()
```

Este mutante cobre os três casos de x_2 relativos a DiaPago, testemunhas e lavratura. Todos passam pelo mesmo ponto em `app/ponto/services/dia_pago.py:112-119,181,233,245,259` e `app/folha/porta_export.py:109,351`.

A restituição civil mesmo quando existe mapa permite reproduzir também a falha de atribuição das rubricas relatada em x_2. `app/ponto/tests/test_dia_pago_soma.py:297-345`.

## 2. RED

Retornar à base `5a7e7f6c6` os cinco arquivos de produção do diff x_1, conservando os testes da cura.

| Arquivo | Ponto revertido |
|---|---|
| `app/ponto/services/cartorio.py` | 1429-1430 |
| `app/ponto/calculador/nucleo.py` | 115-120 |
| `app/ponto/calculador/alimentacao.py` | 439-443 |
| `app/ponto/services/dia_pago.py` | 112-119 |
| `app/folha/porta_export.py` | 107-115 |

**O RED literal é suficiente por inspeção.** Os novos testes exigem a recusa de pares e períodos sem dia, comportamento ausente na base mostrada em x_1. `app/ponto/tests/test_e6_oraculo_julga_impar.py:172-205`, `app/ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py:64-103`, `app/ponto/tests/test_dia_pago_soma.py:327-345`.

O veredito do RED na pista permanece [nao verificado].

## 3. N e NM

Recorte proposto com testemunhas, catracas e vizinhos dos pontos alterados, incluindo fixtures incompatíveis identificados na leitura.

```text
N="ponto.tests.test_pisos_adesao_f5 ponto.tests.test_e6_oraculo_julga_impar ponto.tests.test_o116_lavratura_le_o_dia_do_motor ponto.tests.test_dia_pago_soma ponto.tests.test_contract_no_batida_date core.tests.test_medida_turno_do_par ponto.tests.test_calculador_regras ponto.tests.test_o140_furo_lavrado folha.tests.test_porta_do_export ponto.tests.test_ramo2b_c2u_export ponto.tests.test_feriado_um_juiz ponto.tests.test_feriado_um_juiz_porta ponto.tests.test_feriado_sem_limite_do_suprimido ponto.tests.test_ramo2b_turno_que_cruza ponto.tests.test_ramo2_heranca_vao ponto.tests.test_ramo2b_porta_7a_testemunha ponto.tests.test_ramo2b_c2_base_da_he ponto.tests.test_ramo2b_c2u_escopo ponto.tests.test_ramo2b_c2t_escopo ponto.tests.test_ramo2b_c2h_saida ponto.tests.test_bob_b2_abono_feriado_guarda ponto.tests.test_s5b_porta_unica ponto.tests.test_s5b_vinculo_do_dia_efeito ponto.tests.test_s5b_regra_pontualidade ponto.tests.test_esmeril_espelho ponto.tests.test_lote_de_celulas_nao_troca_de_colaborador ponto.tests.test_o280_bateria_da_lei ponto.tests.test_v3_dobra_split_noturno_porta ponto.tests.test_e6_oraculo_le_a_retratacao ponto.tests.test_motor_partido_dia_do_turno ponto.tests.test_e6_turno_nao_cresce_sem_fim ponto.tests.test_razao_sobra_fechamento ponto.tests.test_chamador_do_calculador_aplica_a_janela ponto.tests.test_he100_dia_sem_previsto ponto.tests.test_selo_b5d_retratada_fora_do_juizo ponto.tests.test_selo_b5u_nunca_bateu_ve_ausencia ponto.tests.test_cartorio_nb_readesao ponto.tests.test_bo_inss_nunca_bateu_le_a_precedencia ponto.tests.test_c1_cartorio_pergunta_a_juiza ponto.tests.test_celula_concorde_meio_turno ponto.tests.test_hx_nbat_dia_turno ponto.tests.test_hx_cartorio_universo ponto.tests.test_veredito_celula ponto.tests.test_selo_chokepoint_escrita ponto.tests.test_grade_v5_cartorio_rejulga_a_exportada chamados.tests.test_o66_classe_c_memoria chamados.tests.test_e3_pos_suite_sem_banco ponto.tests.test_c7_razao_sobra_sem_banco ponto.tests.test_e3_nb_impressao_memoria ponto.tests.test_ausencia_ata_dispensa ponto.tests.test_e4b_c5_sem_banco chamados.tests.test_o317_passivo_pela_porta chamados.tests.test_o317_b1_lavra_unica relatorios.tests.test_lavratura_parcial"
NM="ponto.tests.test_e6_oraculo_julga_impar ponto.tests.test_contract_no_batida_date"
```

### Cobertura de NM por inspeção

| Mutante | Módulo que deve matá-lo |
|---|---|
| CartorioAdesaoCivil | `test_contract_no_batida_date.py:316,428-434` |
| NucleoDiaCivil | `test_e6_oraculo_julga_impar.py:151-170` |
| NucleoAceitaSemDia | `test_e6_oraculo_julga_impar.py:172-186` |
| AlimentacaoSemGuarda | `test_e6_oraculo_julga_impar.py:188-205` |
| DiaPagoCivil | `test_contract_no_batida_date.py:322,428-434` |

NM usa a catraca para reduzir o conjunto a dois módulos. Para morte exclusivamente comportamental, o conjunto de testemunhas é `test_pisos_adesao_f5`, `test_e6_oraculo_julga_impar` e `test_o116_lavratura_le_o_dia_do_motor`, pelos casos citados junto aos patches. A minimalidade empírica e os cinco vereditos na pista permanecem [nao verificado].

### Referências dos vizinhos de N

Considerando os arquivos sob `app/ponto/tests/`:

- Calculador e alimentação — `test_s5b_porta_unica.py:26,50`, `test_s5b_vinculo_do_dia_efeito.py:97,111`, `test_s5b_regra_pontualidade.py:653`, `test_esmeril_espelho.py:121`, `test_lote_de_celulas_nao_troca_de_colaborador.py:106,114`, `test_o280_bateria_da_lei.py:3093`, `test_v3_dobra_split_noturno_porta.py:61`, `test_e6_oraculo_le_a_retratacao.py:22`, `test_motor_partido_dia_do_turno.py:168`, `test_e6_turno_nao_cresce_sem_fim.py:159`, `test_razao_sobra_fechamento.py:127`, `test_chamador_do_calculador_aplica_a_janela.py:99`, `test_he100_dia_sem_previsto.py:299`.
- Ramos e lavratura — `test_ramo2b_c2u_escopo.py:52`, `test_ramo2b_c2t_escopo.py:39`, `test_ramo2b_c2h_saida.py:100`, `test_ramo2b_c2_base_da_he.py:191,775`, `test_ramo2_heranca_vao.py:218,223`, `test_ramo2b_turno_que_cruza.py:299`, `test_ramo2b_porta_7a_testemunha.py:53`, `test_feriado_sem_limite_do_suprimido.py:471`, `test_feriado_um_juiz_porta.py:443,1327`, `test_bob_b2_abono_feriado_guarda.py:154`.
- Cartório e adesão — `test_selo_b5d_retratada_fora_do_juizo.py:89`, `test_selo_b5u_nunca_bateu_ve_ausencia.py:134`, `test_cartorio_nb_readesao.py:11`, `test_bo_inss_nunca_bateu_le_a_precedencia.py:103`, `test_c1_cartorio_pergunta_a_juiza.py:31`, `test_celula_concorde_meio_turno.py:31`, `test_hx_nbat_dia_turno.py:40`, `test_hx_cartorio_universo.py:34`, `test_veredito_celula.py:131`, `test_selo_chokepoint_escrita.py:151,463`, `test_grade_v5_cartorio_rejulga_a_exportada.py:95,107`.

Demais leitores em `app/chamados/tests/test_o317_passivo_pela_porta.py:693`, `app/chamados/tests/test_o317_b1_lavra_unica.py:96-111` e `app/relatorios/tests/test_lavratura_parcial.py:173`.

A completude do censo transitivo permanece [nao verificado].

## 4. Achados que comprometem o controle

A leitura revela incompatibilidades que precisam aparecer no resultado do recorte.

| Fixture | Incompatibilidade com a cura |
|---|---|
| `app/ponto/tests/test_calculador_regras.py:171,187` | Pares de dois elementos. |
| `app/ponto/tests/test_o140_furo_lavrado.py:81,97,107,157,160,171,175` | Períodos sem mapa. |
| `app/folha/tests/test_porta_do_export.py:502` | Período sem mapa. |
| `app/ponto/tests/test_ramo2b_c2u_export.py:22-34` | Exige expressamente a derivação civil. |
| `app/ponto/tests/test_feriado_um_juiz.py:916-934` | Insumos sem `contadores`, exigidos em `alimentacao.py:441`. |

Cinco fixtures ainda passam o argumento `Batida`, retirado da assinatura de `app/ponto/services/cartorio.py:1279`.

- `app/chamados/tests/test_o66_classe_c_memoria.py:177`
- `app/chamados/tests/test_e3_pos_suite_sem_banco.py:185`
- `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:141`
- `app/ponto/tests/test_e3_nb_impressao_memoria.py:201`
- `app/ponto/tests/test_ausencia_ata_dispensa.py:162`

Há também mock sem a nova dependência `dia_das_batidas` em `app/ponto/tests/test_e4b_c5_sem_banco.py:1246-1248`, requerida em `app/ponto/services/cartorio.py:1429`.

**Controle verde [nao verificado].** [nao verificado]

Exijo de mim que a PRIMEIRA linha do `r.md` siga literalmente este molde.

`RESUMO: verde|vermelho|achado | proximo: <passo> | onde: arquivo:linha` [nao verificado]

## 21/12 10:07 · sessao dbe4deb2d22c · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: lacuna | proximo: recuperar o inventário nominal P0/P2 e incorporar os achados da P3 após o pouso | onde: app/docs/CORTES.md:918-921

## 1. Placar comprovado nesta leitura

| Camada | Violações comprovadas | Total fechado |
|---|---:|---|
| 0 — Fato cru | 0 nos fatos examinados | [nao verificado] |
| 1 — Juiz de fato | Espera consolidação da P3 | [nao verificado] |
| 2 — Juiz composto | Espera consolidação da P3 | [nao verificado] |
| 3 — Consumidor | **9 perguntas**, demonstradas abaixo | [nao verificado] |

A unidade de contagem é a pergunta respondida e sua função. A matriz e o lote vigente estão em `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:25-44,61-68`.

## 2. Camada 0 — censo dos fatos examinados

| Ficha | Pergunta | Camada | Fonte | Escritor | Leitores | Aresta | Condição da matriz | Prova | Destino |
|---|---|---:|---|---|---|---|---|---|---|
| Batida | Qual marcação foi registrada? | 0 | `app/ponto/models.py:25-72` | `app/ponto/registro_batida.py:171-230,330-469` | `app/ponto/turnos.py:2992-3024` | 0→0, 1→0 | C, P | Escritor confere duplicata. Juiz seleciona universo apurável. | Conforme |
| Holerite | Há documento publicado? | 0 | `app/holerite/models.py:103-123` | `app/holerite/motor.py:490-510`, `app/holerite/views.py:1192-1202` | `app/folha/export.py:709-741` | 2→0 | C | O fato responde uma metade da composição K9. ADR:46 | Conforme |
| Lote de holerites | Quando foi publicado? | 0 | `app/holerite/models.py:7-30` | `app/holerite/management/commands/processar_lote_holerite.py:124-147` | `app/folha/export.py:709-741` | 2→0 | C | Carimbo e relacionamento lidos diretamente. | Conforme |
| Ciência de holerite | O titular confirmou ciência? | 0 | `app/holerite/models.py:192-201` | `app/holerite/views.py:1517-1545`, `app/api/views.py:1268-1300` | `app/holerite/matriz.py:455-489` | 0→0, 1→0 | C, P | `get_or_create` na escrita; ciência como fato do ciclo. | Conforme nas arestas examinadas |
| TXT entregue | Qual exportação está registrada? | 0 | `app/folha/models.py:75-101` | `app/folha/models.py:145-188` | `app/folha/export.py:668-706` | 1→0 | P | Juiz de entrega lê o registro de exportação. | Conforme |
| Célula editada | Qual decisão humana foi registrada? | 0 | `app/escala/models.py:1793-1801,1837-1861` | `app/ponto/portas/celula.py:729-758` | `app/escala/models.py:1216-1244` | 0→0 | C | Identidade e idempotência da edição. | Conforme |
| Ausência | Qual ausência foi declarada e decidida? | 0 | `app/ponto/models.py:665-779` | `app/ponto/services/ausencia.py:704-748,793-839,1307-1331` | `app/ponto/turnos.py:2867-2901` | 1→0 | P | Juiz lê ausência gravada para determinar cobertura. | Conforme |
| Vínculo | Qual vínculo foi cadastrado? | 0 | `app/escala/models.py:1007-1039` | `app/colaboradores/services/vinculo.py:285-328,854-873,1002-1018` | `app/escala/alimentacao.py:240-295` | 1→0 | P | Juiz determina vigência sobre fatos cadastrados. | Conforme |
| Histórico do vínculo | Qual evento cadastral ocorreu? | 0 | `app/colaboradores/models.py:548-582` | `app/colaboradores/services/historico_vinculo.py:7-27` | `app/colaboradores/views.py:313-316` | 0→0, 3→0 | C, C | Identidade na escrita e exibição do evento. | Conforme |
| Tipo de escala | Quais horários foram declarados? | 0 | `app/escala/models.py:23-79` | `app/escala/services/cadastro_tipo.py:143-185,300-309` | `app/escala/models.py:1246-1249` | 1→0 | P | Leitura dos marcos declarados. | Conforme |
| Folga pontual | Qual folga foi lançada? | 0 | `app/escala/models.py:1740-1763` | `app/escala/folgas.py:355-385` | Inventário completo [nao verificado] | 0→0 | C | Identidade e idempotência do lançamento. | Completar leitores |
| Silêncio do chamado | Até quando foi silenciado? | 0 | `app/chamados/models.py:104` | `app/chamados/services/arquivo.py:161-172,202-211` | `app/chamados/models.py:561-565` | 0→0, 1→0 | C, P | Escrita idempotente e juiz temporal do silêncio. | Conforme |

**Projeções que exigem classificação por pergunta.** Os escritores demonstram a natureza derivada de `TurnoMaterializado`, `DiaPago` e dos campos calculados de `CelulaDia` e `FechamentoMensal`. Atribuir camada 0 indiscriminadamente a esses registros distorceria o censo. `app/ponto/nucleo.py:40-71`, `app/ponto/services/dia_pago.py:380-396`, `app/ponto/portas/celula.py:1453-1484,1646-1726`, `app/ponto/services/fechamento.py:1168-1224`.

## 3. Camada 3 — violações comprovadas

Os IDs TELA pertencem ao inventário disponível no BACKLOG. Sua correspondência com os IDs nominais da P0 permanece [nao verificado].

| Ficha | Pergunta | Camada | Fonte | Escritor dos insumos | Leitores | Aresta | Condição violada | Prova | Destino |
|---|---|---:|---|---|---|---|---|---|---|
| **FE05** | Pode agendar férias? | 3 | `app/ferias/models.py:233-234` | `app/ferias/services.py:563-603,661-675` | `app/templates/ferias/saldo.html:46` | 3→0/1 | C, resposta recalculada | Mesmo predicado `status == 'adquirido' and dias_saldo > 0`. | P4 |
| **HL31** | Quais pessoas pertencem ao filtro da célula? | 3 | `app/holerite/views.py:397-410`, `app/core/filtro.py:159-205` | `app/holerite/motor.py:490-510` | `app/holerite/views.py:434,1070-1079` | 3→ universo publicado | Regra de negócio refeita | CSV usa igualdade de estado e perde os agrupamentos do filtro universal. | P4 |
| **TELA-26** | O silêncio do chamado continua vigente? | 3 | `app/chamados/models.py:561-565` | `app/chamados/services/arquivo.py:161-172,202-211` | `app/templates/chamados/partials/_busca_arquivados.html:48` | 3→0 | C, predicado próprio | Repete `silenciado_ate > agora`. | P4 |
| ID P0 [nao verificado] | Quais batidas são apuráveis para obter a última marca viva? | 3 | `app/ponto/turnos.py:2992-3024` | `app/ponto/registro_batida.py:171-230` | `app/colaboradores/services/ficha.py:145-148`, `app/ponto/services/deslogados.py:174-186` | 3→0 | C, universo recalculado | Reproduz `retratada_em__isnull=True`. A autoridade aceita a vida inteira do colaborador. | P4 |
| ID P0 [nao verificado] | O colaborador já aderiu ao ponto? | 3 | `app/ponto/services/adesao.py:46-61` | `app/ponto/registro_batida.py:171-230` | `app/ponto/services/faltas_de_hoje.py:51-59`, `app/ponto/services/deslogados.py:159-165` | 3→0 | C, predicado próprio | Os contadores reconstroem por `exists()` a existência de batida viva. | P4 |
| **TELA-49** | O período de férias está vencido? | 3 | `app/ferias/models.py:98-105` | `app/ferias/services.py:367-402` | `app/templates/relatorios/ferias_vencendo.html:50-53` | 3→0 | C, regra temporal recalculada | Template usa `<= hoje`. Juiz usa `< hoje`. | P4 |
| **TELA-107** | O período está vencendo nos próximos 60 dias? | 3 | `app/ferias/models.py:252-261` | `app/ferias/services.py:367-402` | `app/relatorios/services.py:298-323` | 3→ estado gravado e prazo | Predicado próprio | Seleção do PDF usa estado gravado e limite. O próprio PDF usa `vencendo` para colorir, na linha 352. | P4 |
| ID P0 [nao verificado] | Pode enviar agendamento para confirmação? | 3 | `app/ferias/views.py:936-956` | `app/ferias/services.py:897-931` | `app/templates/ferias/_secao_colab.html:124-125` | 3→0 | C, condição da ação repetida | Predicados equivalentes no domínio declarado em `app/ferias/models.py:317-327`. | P4 |
| ID P0 [nao verificado] | Pode oferecer cancelamento normal do agendamento? | 3 | `app/ferias/models.py:334-341` | `app/ferias/services.py:661-675` | `app/templates/ferias/saldo.html:70-77` | 3→ estado gravado | Condição da ação recalculada | Exibe pelo estado `agendado`. A outra tela usa o juiz temporal para oferecer a mesma ação. `app/ferias/views.py:846`, `app/templates/ferias/_secao_colab.html:159-160`. | P4 |

### Contraprovas estáticas

- **HL31.** Uma linha hipotética no estado `lido`, com filtro `chip=sem_ciencia`, pertence ao conjunto da gaveta e fica fora do CSV. Resultado lógico de uma linha contra zero. `app/core/filtro.py:68-91,185-192`, `app/holerite/matriz.py:368-382`, `app/holerite/views.py:1077-1079`.
- **TELA-49.** Com saldo positivo, período aquisitivo encerrado e limite de concessão igual a hoje, o juiz devolve `adquirido` e o template exibe `Vencido!`. `app/ferias/models.py:98-105`, `app/templates/relatorios/ferias_vencendo.html:50-53`.
- **TELA-107.** Período com limite anterior a hoje e estado ainda gravado como `adquirido` entra pelo filtro do PDF e sai pelo juiz `vencendo`. `app/relatorios/services.py:318-319`, `app/ferias/models.py:101-105,255-261`.

Ocorrência efetiva desses exemplos em produção [nao verificado].

## 4. Camada 3 — controles conformes

| Ficha | Pergunta | Fonte | Escritor | Leitor | Aresta e condição | Destino |
|---|---|---|---|---|---|---|
| Marcação | Qual marcação ocorreu? | `app/ponto/models.py:25-43` | `app/ponto/registro_batida.py:171-230` | `app/core/cell.py:7-18`, `app/ponto/views.py:208-224` | 3→0 C, leitura expressamente autorizada pelo ADR:46-48 | Controle negativo |
| Apuração | Quantas batidas apuráveis existem? | `app/ponto/turnos.py:2992-3024` | `app/ponto/registro_batida.py:171-230` | `app/core/views.py:106-114` | 3→1 C, juiz responde a pergunta | Controle negativo |
| FE05, leitor conforme | Pode agendar? | `app/ferias/models.py:233-234` | `app/ferias/services.py:563-603` | `app/templates/ferias/_secao_colab.html:57` | 3→ autoridade da pergunta | Controle negativo |
| TELA-63 | Quais totais constam do espelho? | `app/ponto/services/espelho.py:54-121,1364-1375` | `app/ponto/services/fechamento.py:1239-1242,1385` | `app/relatorios/pdf_espelho.py:239-250` | 3→ composição do espelho, transporte dos valores | Controle negativo |

## 5. Reconciliação obrigatória das 35 fichas

A P0 registrou 4.344 candidatos, 124 fichas relativas a dinheiro e 51 sítios de recálculo em 34 fichas. HL31 completa o conjunto de 35. O RELATO registra a conferência da lista nominal pela P2. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:9-12`, `app/docs/RELATO.md:3736,4293,4302,4321`.

O conteúdo dos laudos nominais em `logs/PIRAMIDE-DOS-JUIZES` está indisponível nesta cópia [nao verificado].

| Ficha anterior | Disposição | Evidência |
|---|---|---|
| FE05 | **Permanece** | `app/templates/ferias/saldo.html:46`, `app/ferias/models.py:234` |
| HL31 | **Permanece** | `app/holerite/views.py:434,1079` |
| FE07 | Lacuna | Coordenada deslocada já registrada na P2. `app/docs/RELATO.md:3736` |
| NK28 | Lacuna | Violação sem comprovação na conferência V2. `app/docs/RELATO.md:1779` |
| CO45 | Lacuna | Violação sem comprovação na conferência V2. `app/docs/RELATO.md:1779` |
| 30 fichas restantes | Lacuna nominal | Identidades e correspondências individuais [nao verificado] |

**Subtotal da reconciliação** — 2 permanências comprovadas, 0 saídas comprovadas e 33 lacunas. As sete outras perguntas demonstradas neste censo ainda podem corresponder a fichas da P0 [nao verificado].

## 6. Evolução em relação às leituras anteriores

| Registro anterior | Situação nesta cópia |
|---|---|
| P2 — 35 fichas conferidas | FE05 e HL31 reconfirmadas. Inventário nominal restante indisponível. `app/docs/RELATO.md:3736` |
| P3a — 101 de 103 perguntas classificadas, 26 arestas | Passivos registrados FE05, HL31 e `status_do_dia_lavrado`. `app/docs/RELATO.md:1060` |
| P3d — 175 arestas, zero ciclos | Uma aresta proibida registrada após seguir auxiliares. `app/docs/RELATO.md:1750`. Prova nominal final [nao verificado] |
| JP4 | Consta em espera da volta e verificadores. `app/docs/RELATO.md:3,1326` |

A linha `lei:` da P1 já consta como RESPONDIDA nesta cópia. `app/docs/RELATO.md:503`.

## 7. Lacunas restantes

- **NE2.** Inclusão expressamente exigida pelo corte, com identidade, função, leitores e camada [nao verificado]. `app/docs/CORTES.md:918`.
- **Escritores de fatos.** A exaustividade do inventário permanece [nao verificado]. Há, por exemplo, caminhos distintos de gravação de aviso de holerite que merecem cotejo. `app/holerite/servicos.py:78-133`, `app/holerite/views.py:1743-1778`.
- **Competência pré-selecionada.** O registro aponta leitura esperada de `janela_atual`, enquanto o seletor usa mês civil. A equivalência das perguntas requer confirmação pelo corte. `app/core/juizes.py:835-836`, `app/folha/views.py:100-109`, `app/ponto/janelas.py:72-76`.
- **Impacto produtivo, financeiro e quantidade de colaboradores afetados.** [nao verificado].

## 8. Entrada da P4

Após o pouso da P3, incorporar os achados efetivos da guarda, reconciliar as 35 fichas individualmente, deduplicar pelas perguntas e funções e fechar os totais das quatro camadas. A ordem da P4 permanece da base para cima, respeitando as obras donas e os limites de autorização. `app/docs/CORTES.md:918-921`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:61-68`.

**P4 fechada até concluir essa medida.** `app/docs/CORTES.md:919-920`.

## 21/12 10:06 · sessao 3f26dd9f619e · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

## (1) Mutantes -U0

Os cinco patches reconstituem os comportamentos descritos em `x_2_construtor_gd.md:9-13`, com as linhas removidas conferidas na cópia em `app/folha/export.py:501-530`. Identidade textual com os mutantes em memória e aplicação na pista [nao verificado].

**Selecionar presença pelo dia do turno** — `app/folha/export.py:516-520`.

```diff
# mut: Selecionar presença pelo dia do turno
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -516,0 +517 @@
+        dias_julgados = dia_das_batidas(por_colab[cid], ini - _dt.timedelta(days=1), fim)
@@ -519,2 +520,2 @@
-            d = _tz.localdate(b.timestamp)
-            if any(a <= d <= z for a, z in faixas):
+            d = dias_julgados.get(b.pk)
+            if d is not None and any(a <= d <= z for a, z in faixas):
```

**Consultar batidas cruas** — preserva os filtros de colaborador e janela, retirando a exclusão de retratadas (`app/folha/export.py:501,517`, `app/ponto/turnos.py:3016-3024`).

```diff
# mut: Consultar batidas cruas
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -501 +501,2 @@
-    from ponto.turnos import batidas_apuraveis, dia_das_batidas
+    from ponto.models import Batida
+    from ponto.turnos import dia_das_batidas
@@ -517 +518,2 @@
-        for b in batidas_apuraveis(por_colab[cid], de, ate):
+        for b in Batida.objects.filter(colaborador=por_colab[cid], timestamp__gte=de,
+                                       timestamp__lte=ate).order_by('timestamp'):
```

**Remover recorte da competência** — `app/folha/export.py:509`.

```diff
# mut: Remover recorte da competência
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -509 +509 @@
-            (max(ag.data_inicio, ini), min(ag.data_fim, fim)))
+            (ag.data_inicio, ag.data_fim))
```

**Substituir o mapa do juiz pela data civil** — `app/folha/export.py:501,519-530`.

```diff
# mut: Substituir o mapa do juiz pela data civil
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -501 +501 @@
-    from ponto.turnos import batidas_apuraveis, dia_das_batidas
+    from ponto.turnos import batidas_apuraveis
@@ -529,2 +529 @@
-            por_batida = dia_das_batidas(por_colab[cid], ini - _dt.timedelta(days=1), fim)
-            turnos[cid] = sorted({por_batida[pk] for pk in batidas_retidas if pk in por_batida})
+            turnos[cid] = sorted(dias)
```

**Usar timestamp.date()** — `app/folha/export.py:519`.

```diff
# mut: Usar timestamp.date()
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -519 +519 @@
-            d = _tz.localdate(b.timestamp)
+            d = b.timestamp.date()
```

## (2) RED

Lista de produção para retorno à base `5a7e7f6c6`, conforme x_1 (`app/folha/export.py:518,527-528`).

```text
app/folha/export.py
```

**O RED literal passou nos três casos novos**, conforme a execução relatada em `x_2_construtor_gd.md:17`. O diff de produção contém somente alterações de comentários. [nao verificado]

Para a fila, usar como `RED.patch` o mutante **Selecionar presença pelo dia do turno**. A testemunha exige retenção pela presença de 07/11 e endereço do turno de 06/11 (`app/folha/tests/test_retrato_portas_ferias_com_batida.py:79-91`).

## (3) N e NM

N proposto reúne as duas testemunhas novas, as catracas obrigatórias e os vizinhos identificados do gate do TXT e dos consumidores de suas datas.

| Inclusão | Evidência |
|---|---|
| Testemunhas | `app/folha/tests/test_ferias_com_batida.py:197,206`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:76` |
| Catracas | `app/ponto/tests/test_contract_no_batida_date.py:244`, `app/core/tests/test_medida_turno_do_par.py:31`, `app/ponto/tests/test_tripwire_bocais_apuracao.py:16,29` |
| Gate e precedência | `app/folha/tests/test_classificar_export.py:37`, `app/folha/tests/test_codigo_dominio_invalido.py:154`, `app/folha/tests/test_contrato_export_um_juiz.py:129`, `app/folha/tests/test_cadastro_zero_com_batida.py:94` |
| Demais leitores diretos do gate | `app/folha/tests/test_inventario_competencia.py:153`, `app/folha/tests/test_dono_cadastral_do_dia.py:392`, `app/folha/tests/test_he_retem_so_o_colab.py:170`, `app/folha/tests/test_integracao.py:147`, `app/folha/tests/test_lei_desligado_nao_trava.py:64`, `app/folha/tests/test_rescisao_modulo_proprio.py:29`, `app/folha/tests/test_txt_le_a_celula_e_o_juiz.py:271`, `app/ponto/tests/test_feriado_um_juiz.py:826`, `app/ponto/tests/test_feriado_um_juiz_porta.py:176`, `app/chamados/tests/test_e3_portas_tarefa.py:370` |
| Contagem, fechamento e lavra | `app/ponto/tests/test_fech_tique_pelo_juiz.py:88`, `app/folha/tests/test_raiox_dias_deriva.py:40-42`, `app/folha/tests/test_retrato_folha_contador.py:297`, `app/folha/tests/test_retrato_folha_quadros.py:1467-1478`, `app/folha/tests/test_retrato_por_que_por_dia.py:349-356` |
| Portas e publicação | `app/folha/tests/test_retrato_destinos_no_core.py:76`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:178,218`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:387-406`, `app/folha/tests/test_os6_botao_do_dia_c3.py:243`, `app/folha/tests/test_os6_botao_do_dia_c6.py:176-177` |

```text
N="folha.tests.test_ferias_com_batida folha.tests.test_retrato_portas_ferias_com_batida ponto.tests.test_contract_no_batida_date core.tests.test_medida_turno_do_par ponto.tests.test_tripwire_bocais_apuracao folha.tests.test_classificar_export folha.tests.test_codigo_dominio_invalido folha.tests.test_contrato_export_um_juiz folha.tests.test_cadastro_zero_com_batida folha.tests.test_inventario_competencia folha.tests.test_dono_cadastral_do_dia folha.tests.test_he_retem_so_o_colab folha.tests.test_integracao folha.tests.test_lei_desligado_nao_trava folha.tests.test_rescisao_modulo_proprio folha.tests.test_txt_le_a_celula_e_o_juiz ponto.tests.test_feriado_um_juiz ponto.tests.test_feriado_um_juiz_porta chamados.tests.test_e3_portas_tarefa ponto.tests.test_fech_tique_pelo_juiz folha.tests.test_raiox_dias_deriva folha.tests.test_retrato_folha_contador folha.tests.test_retrato_folha_quadros folha.tests.test_retrato_por_que_por_dia folha.tests.test_retrato_destinos_no_core folha.tests.test_retrato_porta_pelo_motivo folha.tests.test_os6_fio_unico_sem_banco folha.tests.test_os6_botao_do_dia_c3 folha.tests.test_os6_botao_do_dia_c6"
NM="folha.tests.test_ferias_com_batida"
```

**NM mínimo por leitura estática, um módulo.** A borda 20–21/11 testemunha quatro mutantes, e a saída retratada testemunha o quinto.

| Mutante | Falha esperada em `test_ferias_com_batida.py` |
|---|---|
| Selecionar presença pelo dia do turno | Dezembro perde a retenção da saída — `app/folha/tests/test_ferias_com_batida.py:211-214` |
| Consultar batidas cruas | Retém a saída retratada — `app/folha/tests/test_ferias_com_batida.py:200-204` |
| Remover recorte da competência | Retém as duas datas — `app/folha/tests/test_ferias_com_batida.py:215` |
| Substituir mapa do juiz pela data civil | Dezembro recebe turno 21/11 — `app/folha/tests/test_ferias_com_batida.py:216` |
| Usar timestamp.date() | Perde a presença física de 20/11 — `app/folha/tests/test_ferias_com_batida.py:132-137,214-215`, `app/config/settings/base.py:94-96` |

Veredito efetivo de N, NM, RED e dos cinco patches na pista [nao verificado]. Exaustividade dos leitores indiretos [nao verificado].

**Exigência para a primeira linha de `r.md`**, no molde `RESUMO: verde|vermelho|achado | proximo: <passo> | onde: arquivo:linha`. [nao verificado]

```text
RESUMO: achado | proximo: aplicar os cinco patches e rodar N/NM na pista | onde: app/folha/export.py:519
```

## 21/12 10:05 · sessao 3fb43a36019b · - · - · origem=Ronald (tmux)

**Camada 0 — zero violações comprovadas na amostra. Total exaustivo [nao verificado].**

| Fato | Escritor | Leitor / prova | Aresta e destino |
|---|---|---|---|
| Batida | `app/ponto/registro_batida.py:171-230,330-421` | `app/ponto/turnos.py:2992-3024` | 0→0 C para idempotência, 1→0 P. |
| Holerite publicado | `app/holerite/motor.py:490-510`, `app/holerite/management/commands/processar_lote_holerite.py:124-147` | `app/folha/export.py:709-741` | 2→0 C, expressamente autorizado pelo ADR:46. |
| TXT entregue | `app/folha/models.py:145-188` | `app/folha/export.py:668-706` | 1→0 P. |
| Edição humana de célula | `app/ponto/portas/celula.py:729-758` | `app/escala/models.py:1216-1244` | 0→0 C identidade/idempotência. |
| Ausência e decisão humana | `app/ponto/services/ausencia.py:704-748,1307-1331` | `app/ponto/turnos.py:2867-2901` | 1→0 P. |
| Vínculo cadastrado | `app/colaboradores/services/vinculo.py:285-328` | `app/escala/alimentacao.py:240-295` | 1→0 P. |
| Evento do vínculo | `app/colaboradores/services/historico_vinculo.py:7-27` | `app/colaboradores/views.py:313-316` | 3→0 C, exibição de fato. |

Os registros `TurnoMaterializado`, `DiaPago` e os campos calculados de `CelulaDia` e `FechamentoMensal` são projeções demonstráveis pelos respectivos escritores. Classificação automática como camada 0 seria inadequada por unidade de pergunta do ADR:25. `app/ponto/nucleo.py:40-71`, `app/ponto/services/dia_pago.py:380-396`, `app/ponto/portas/celula.py:1453-1484,1646-1726`, `app/ponto/services/fechamento.py:1168-1224`.

**Achado adicional de camada 3.** A ficha do colaborador recalcula o universo de batidas apuráveis ao buscar a última marca viva, repetindo `retratada_em__isnull=True`. A autoridade já aceita consulta sem limites temporais. `app/colaboradores/services/ficha.py:145-148,267-277`, `app/ponto/turnos.py:2992-3024`. Destino P4 por recálculo comprovado da pergunta, deduplicando com o timestamp exibido por `app/ponto/services/deslogados.py:174-186`.

Inventário exaustivo dos escritores, classificação das demais perguntas e equivalência entre universos de marcação e de apuração permanecem [nao verificado].

## 21/12 10:05 · sessao 5657d48ec282 · - · - · origem=Ronald (tmux)

```diff
# mut: cartorio_adesao_civil
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1429,2 +1429,4 @@
-    from ponto.turnos import dia_das_batidas
-    adesao = next(iter(dia_das_batidas(c, None, None).values()), None)
+    from ponto.models import Batida
+    _p = Batida.objects.filter(
+        colaborador=c, retratada_em__isnull=True).order_by('timestamp').first()
+    adesao = _tz.localdate(_p.timestamp) if _p else None
```

NM do mutante: `ponto.tests.test_pisos_adesao_f5`, testemunha em `app/ponto/tests/test_pisos_adesao_f5.py:134-138`. Execução integrada [nao verificado].

**Achado no controle:** cinco fixtures ainda repassam o argumento `Batida`, retirado da assinatura em `app/ponto/services/cartorio.py:1279`.

- `chamados.tests.test_o66_classe_c_memoria:177`
- `chamados.tests.test_e3_pos_suite_sem_banco:185`
- `ponto.tests.test_c7_razao_sobra_sem_banco:141`
- `ponto.tests.test_e3_nb_impressao_memoria:201`
- `ponto.tests.test_ausencia_ata_dispensa:162`

O mock de `ponto.turnos` também exige atenção em `app/ponto/tests/test_e4b_c5_sem_banco.py:1246-1248`, pois a nova importação ocorre em `app/ponto/services/cartorio.py:1429`. Execução [nao verificado].

Vizinhos relevantes enviados ao agente principal, com respectivas referências.

## 21/12 10:05 · sessao c9cedc9c76eb · - · - · origem=Ronald (tmux)

Mutante único para os três casos DiaPago, testemunhas e lavratura. A reprodução compatível com as cinco falhas relatadas ignora o mapa, inclusive quando completo (`app/ponto/tests/test_dia_pago_soma.py:312-316,327-345`). A implementação original em memória permanece [nao verificado].

```diff
# mut: dia_pago_civil
--- a/app/ponto/services/dia_pago.py
+++ b/app/ponto/services/dia_pago.py
@@ -114,3 +113,0 @@
-    dia = mapa.get(id(p)) if mapa is not None else None
-    if dia is None:
-        raise RecusaDeProcedencia('sem_dia_da_jornada: período sem dia atribuído pelo motor')
@@ -119 +116 @@
-    return dia
+    return timezone.localtime(p.entrada).date()
```

O ponto é compartilhado pelas testemunhas (`app/folha/porta_export.py:109,351`) e pelas quatro classes de período da lavratura (`app/ponto/services/dia_pago.py:181,233,245,259`). NM comportamental `ponto.tests.test_o116_lavratura_le_o_dia_do_motor` (`:53-111`).

Achado no controle: `ponto.tests.test_ramo2b_c2u_export:22-34` exige expressamente o fallback civil que a cura removeu. Outros fixtures sem mapa em `app/ponto/tests/test_o140_furo_lavrado.py:81,97,107,157,160,171,175` e `app/folha/tests/test_porta_do_export.py:502`. Veredito na pista [nao verificado].

## 21/12 10:04 · sessao be8cd428bbdd · - · - · origem=Ronald (tmux)

### Mutantes

```diff
# mut: NucleoDiaCivil
--- a/app/ponto/calculador/nucleo.py
+++ b/app/ponto/calculador/nucleo.py
@@ -120 +120 @@
-            k = str(_dia_do_par)
+            k = str(_e.date())
```

Testemunhas em `app/ponto/tests/test_e6_oraculo_julga_impar.py:151-170,207-214`.

```diff
# mut: NucleoAceitaSemDia
--- a/app/ponto/calculador/nucleo.py
+++ b/app/ponto/calculador/nucleo.py
@@ -115,3 +115,5 @@
-            if len(_par) < 3 or _par[2] is None:
-                raise ValueError('cobertura incompleta: par sem dia_da_jornada')
-            _e, _s, _dia_do_par = _par[:3]
+            if len(_par) >= 3:
+                _e, _s, _dia_do_par = _par[0], _par[1], _par[2]
+            else:
+                _e, _s = _par
+                _dia_do_par = None
@@ -120 +122 @@
-            k = str(_dia_do_par)
+            k = str(_dia_do_par) if _dia_do_par is not None else str(_e.date())
```

Testemunhas em `app/ponto/tests/test_e6_oraculo_julga_impar.py:172-186`.

```diff
# mut: AlimentacaoSemGuarda
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -441,2 +440,0 @@
-    if insumos['contadores'].get('sem_dia_da_jornada'):
-        raise RecusaDeProcedencia('cobertura incompleta: sem_dia_da_jornada nos períodos do motor')
```

Testemunha em `app/ponto/tests/test_e6_oraculo_julga_impar.py:188-205`.

NM comum aos três mutantes é `ponto.tests.test_e6_oraculo_julga_impar`, pelos casos acima. Execução na pista [nao verificado].

### Controle

Há incompatibilidades estáticas dos fixtures do controle com a cura.

- Pares de dois elementos em `app/ponto/tests/test_calculador_regras.py:171,187` acionam a recusa de `app/ponto/calculador/nucleo.py:115-116`.
- Fixture sem `contadores` em `app/ponto/tests/test_feriado_um_juiz.py:916-917,932-934` aciona `KeyError` em `app/ponto/calculador/alimentacao.py:441`.

Vizinhos com respectivas linhas de leitura direta já enviados ao coordenador. Controle integral [nao verificado].

## 21/12 10:04 · sessao a3e685287be0 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: lacuna | proximo: conferir as interfaces da a16c e da fatia b apos o pouso do registro | onde: app/docs/CORTES.md:778

## 1. Etapa e atualização do contrato anterior

O orquestrador é a etapa 3 do mapa original e a etapa 2 na redação do aval das 10:00. O objeto coincide pelo nome e pela dependência do registro do job. `app/docs/CORTES.md:775-799`; `app/docs/RELATO.md:1362-1363`.

A leitura anterior foi entregue em 19/12 às 19:38, com sete dependências da a13. Seu conteúdo integral, em `logs/ESMERIL-DA-FABRICA/contratos_345_1/r.md`, está [nao verificado]. Aproveito a síntese registrada em `app/docs/RELATO.md:3717`.

**Mudanças desde aquela leitura**

| Antes | Atualização |
|---|---|
| Dependências da a13 | Redesenho a16 retira o registro do caminho do executor, preservando universo e PRONTO. `app/docs/RELATO.md:1783-1788` |
| Registro em construção | Identidade do recibo, árvore executada, RC bruto da volta e publicação da sombra após soltar a trava passam a integrar o desenho. `app/docs/RELATO.md:1800-1815` |
| Provas da a13 | A16 construída em 12 arquivos, com 44 mutantes mortos, segundo o RELATO. `app/docs/RELATO.md:1844-1849` |
| Volta pendente | A16c corrigiu três guardas de diretório. A volta caiu por infraestrutura e foi retomada às 09:50:53. `app/docs/RELATO.md:2170-2172,1251,1364` |
| Ordem de despacho | Duas raias, duas vagas de construtor com empréstimo e precedência explícita da VM. `app/docs/RELATO.md:1362-1364` |

O pouso do registro, sua API definitiva e a satisfação individual das sete dependências anteriores estão [nao verificado]. [nao verificado]

## 2. Mapa dos leitores e escritores

| Sítio | Responsabilidade existente |
|---|---|
| `bin/codex_pergunta.sh:650-675` | Escreve o PROXIMO armado ou em construção, sob trava e publicação atômica. |
| `bin/acorda.py:44-105,109-113,215-245` | Lê plano, seleciona passo, despacha e escreve a trilha `disparos.tsv`. |
| `bin/rc_sem_colher.py:229-276,287-410,465-501` | Lê RELATO, PROXIMO, trilha, RC, mtime e processos vivos. Reconhece colheita e pendência. |
| `bin/colher_rc.py:86-134,137-168` | Publica PROXIMO e marca de colheita no RELATO, preservando plano com passo utilizável. |
| `bin/hook_stop_fila1.py:1732-1801` | Julga obras estacionadas, despacháveis e parada da fila. |
| `bin/codex_admissao.py:148-176,288-306` | Admissão, execução, identidade do processo, lease e RC bruto. |
| `bin/suite.sh:669-748,907-943` | Aceite e recibo da pista, identidade do job e preservação do RC. |
| `bin/volta_intermediaria.sh:68-109` | Julga o resultado da volta e produz seu RC. |
| `bin/suite_impacto_host.sh:16-67` | Executa e julga cada selo de host. |
| `bin/sombra.sh:571-628`; `bin/sombra_trava.sh:21-39` | Execução da sombra e posse da trava. |
| `bin/disjuntor.py:4026-4038`; `app/config/crons.py:343-346` | Espera única da sessão e disparo periódico da ACORDA. |

**Política delegada aos juízes existentes**

- Vagas e leases: `bin/codex_pergunta.sh:618-623,729-770`.
- Pétrea: `bin/codex_pergunta.sh:338-359`; `CLAUDE.md:293-307`.
- B3: `bin/hook_stop_fila1.py:1687-1725`; `bin/commit_msg.sh:31-51`.
- Cota e orçamento: `bin/hook_stop_fila1.py:1871-1892`.
- Prova de espera: `bin/hook_stop_fila1.py:867-907,965-1020`.

O orquestrador recebe as decisões desses juízes e executa a mecânica autorizada. `app/docs/CORTES.md:776-778`.

## 3. Contrato de entrada e saída

**Entrada**

- Unidade: job individual, identificado por declaração imutável contendo obra, tipo, comando, insumos, recurso e árvore.
- Estado: reservado, rodando ou terminado.
- Resultado: verde, CODIGO, AMBIENTE, SUPERADO ou SEM CAUSA, com evidência e escritor único. [nao verificado]

Fonte normativa: `app/docs/CORTES.md:769`.

O universo compreende suite, volta, ACORDA, sombra, selos de host e entrada executa. O RC bruto sem decisão da porta jamais constitui verde. A falha do registro preserva o RC do executor, com limite de dois segundos por operação e contabilização como DESCOBERTA. `app/docs/RELATO.md:13433,13443-13447`.

**Saída proposta para o orquestrador**

| Condição | Saída |
|---|---|
| Passo pronto e admitido | Despacho vinculado à identidade do job. |
| Espera comprovada pelo juiz | Dependência, recurso ou decisão pendente identificados. |
| Resultado terminal consumível | Próximo passo da mesma obra. |
| Decisão da sessão necessária | Evidência e motivo para acordá-la: lei, laço, divergência ou pouso. | [nao verificado]

Fundamento: `app/docs/CORTES.md:769,775-778`; `bin/rc_sem_colher.py:547-573`.

A representação concreta desses campos depende da interface a16/b [nao verificado].

**Padrão**: máquina de estados, escritor único e despacho idempotente, derivados do contrato do registro. `app/docs/CORTES.md:769,776`.

## 4. Matriz de transições e REDs obrigatórios

Contratos propostos para a construção futura, com a origem de cada caso na cópia.

| Caso RED | Resultado exigido | Origem |
|---|---|---|
| Dois despachantes concorrentes | Um único lançamento efetivo por identidade. | `bin/acorda.py:215-245` |
| Queda após GO, antes de LANCADO | Retomar o executor existente, inclusive após vencer a reserva ou republicar o plano. | `bin/acorda.py:195-212,242-245`; `bin/rc_sem_colher.py:358-369` |
| Causa ausente | RC bruto preservado. Avanço condicionado ao veredito da porta, com lacuna de evidência explícita. | `app/docs/RELATO.md:13433,13445` |
| RC órfão ou de tentativa anterior | Recibo sem identidade correspondente jamais libera o sucessor. | `bin/acorda.py:98-105`; `bin/rc_sem_colher.py:365-398` |
| Job vivo com despachante morto | Reconhecer o job já iniciado; conservar a tentativa. | `bin/codex_admissao.py:148-176`; `bin/rc_sem_colher.py:465-501` |
| Retomada após aceite remoto | Reutilizar o ID aceito, inclusive quando o SSH devolveu erro após o aceite. | `bin/suite.sh:669-678,688-748` |
| Vaga livre com passo pronto | Consultar admissão e despachar na oportunidade disponível, inclusive com plano envelhecido. | `bin/rc_sem_colher.py:399-404`; `app/docs/CORTES.md:777` |
| Colheita interrompida | Retomar publicação de PROXIMO e marca sem duplicar despacho nem sobrescrever plano utilizável. | `bin/colher_rc.py:104-134,155-168` |
| Obra encerrada sem pouso | Reexaminar dependentes no mesmo ato, dando passo ou trava viva a cada uma. | `app/docs/RELATO.md:1362` |
| Verificador com bloqueio | Encaminhar à sessão para conferência, triagem e eventual LACO. RC zero do verificador sozinho é insuficiente. | `.claude/skills/cura-e-selos/SKILL.md:38-50`; `app/docs/CORTES.md:867-870` |

Reaproveitar os casos existentes de concorrência, queda antes de GO, encadeamento e retomada em `bin/tests/test_acorda.sh:155-270,723-811`, e de RC órfão e histórico em `bin/tests/test_rc_sem_colher.sh:945-955,1079-1111`.

## 5. RED reservado ao isolamento da volta

Há um caminho que executa bateria de host antes de adquirir a trava da suite. `bin/suite.sh:269-274,886-896`. A volta também possui entrada direta para os selos. `bin/volta_intermediaria.sh:74-82`.

**RED da etapa 4:** com uma bateria de host viva, uma segunda volta solicita execução. A segunda aguarda sua vez antes de iniciar qualquer selo. Esgotamento da espera conserva a classificação emitida pela porta. `bin/trava_teste.sh:35-42`.

O RELATO registra o caso de bateria antecipada e espera segurando a vez. `app/docs/RELATO.md:1332-1340`. O texto integral de `x_2_aval_0930.txt` está [nao verificado].

## 6. Dependências e fronteiras de arquivo

| Dependência | Fecho |
|---|---|
| Registro fatias a e b | Pré-requisito obrigatório do construtor do orquestrador. A fatia b abrange wrapper e leitor `_prova_censo`. `app/docs/RELATO.md:13412`; `app/docs/CORTES.md:778-799`. |
| ACORDA e colheita | Núcleo candidato: `bin/acorda.py`, `bin/rc_sem_colher.py`, `bin/colher_rc.py` e selos correspondentes. Reaproveitam as portas existentes. `app/docs/RELATO.md:3988,3999`. |
| TRAVA-DA-VM-POR-CHEGADA | T3 toca `bin/trava_teste.sh`, `bin/handoff_sessao.sh` e dois selos. Respeitar sua composição no comboio. `app/docs/RELATO.md:840,1355-1357`. |
| PROVA-POR-ENTRADA | Precede o runner na vez da VM. Sete arquivos registrados, relação integral [nao verificado]. `app/docs/RELATO.md:1331,1362`. |
| Pétrea | Qualquer alteração efetiva passa pelo rito próprio, com opus final e APROVA-DIFF. `CLAUDE.md:293-307`. |
| Isolamentos e desligamento de leitores X | Etapas posteriores do mapa. `app/docs/CORTES.md:799`. |

O cruzamento definitivo de arquivos requer os diffs das etapas pousadas. Os doze arquivos da a16 e os sete da PROVA-POR-ENTRADA não estão integralmente identificados nesta leitura [nao verificado].

## 7. Aval das 10:00 e perguntas de lei

O marcador das duas raias consta em `app/docs/BACKLOG.md:9`. O leitor atual aceita nomes genéricos de raia, mas seleciona somente a primeira obra aberta de cada uma. `bin/rc_sem_colher.py:679-726`.

A seleção futura exige cobrir os passos elegíveis de toda a fila, incluindo empréstimo de vaga e devolução ao primeiro passo pronto da dona, conforme o aval fornecido, itens (1), (2) e (6), registrado em `app/docs/RELATO.md:1362-1364`. O dial da cópia contém duas vagas. `bin/codex_vagas.conf:1`.

**Perguntas de lei novas identificadas: 0.**

As três perguntas do contrato anterior já tiveram resposta registrada:

1. Conferência de RED e achados pela sessão.
2. Rota nova somente quando a obra precisar.
3. Exclusividade da VM durante bateria de host.

`app/docs/RELATO.md:3717`.

As lacunas restantes são de interface, evidência e dependência técnica. Aplicam-se PARADA 5 e o rito do dossiê. `CLAUDE.md:199-220`; `.claude/skills/fila-e-dossie/SKILL.md:32-35`.

## 8. PRONTO da construção futura

- Comparação nas mesmas janelas COLHE-AUTO, com referência de 276 turnos e 1,208 ponto de cota. Janela histórica registrada das 18:09 às 19:48. `app/docs/RELATO.md:9082,9092`.
- Turnos e ponto de cota por hora antes e depois, zero passo pronto parado com vaga disponível. `app/docs/CORTES.md:777`.
- REDs da matriz demonstrados pela evidência do registro e da porta correspondente. `CLAUDE.md:162-174`.

Resultado medido da etapa [nao verificado].

**Fecho:** contrato funcional delineado para o orquestrador. A lacuna que impede fechar o dossiê de construção é a conferência da interface definitiva do registro e dos cruzamentos de arquivos após seu pouso. `app/docs/CORTES.md:778`; `.claude/skills/fila-e-dossie/SKILL.md:32-35`.

## 21/12 10:04 · sessao 81eb98fc922f · - · - · origem=Ronald (tmux)

**Camada 3 — três recalculadores adicionais identificados na cópia**, com IDs históricos P0/P2 [nao verificado].

| Ficha | Pergunta | Camada | Fonte | Escritor | Leitor | Aresta / condição | Prova | Destino |
|---|---|---:|---|---|---|---|---|---|
| TELA-49 (`app/docs/BACKLOG.md:3066`) | Período está vencido? | 3 | `app/ferias/models.py:98-105` | `app/ferias/services.py:367-402` | `app/templates/relatorios/ferias_vencendo.html:50-53` | 3→0, recalcula status | Com saldo positivo, ciclo adquirido e limite igual a hoje, juiz responde “adquirido”, template exibe “Vencido!”. A view fornece os períodos pelo juiz (`app/relatorios/views.py:428-450`). O relatório anterior registra a rederivação (`app/docs/RELATORIOS-PLANO.md:50`). | P4 |
| TELA-107 (`app/docs/BACKLOG.md:3124`) | Período está vencendo em 60 dias? | 3 | `app/ferias/models.py:252-261` | `app/ferias/services.py:367-402` | `app/relatorios/services.py:298-323` | 3→0, predicado próprio | PDF combina estado gravado “adquirido” e limite ≤ hoje+60. Juiz exige estado calculado pela data e saldo. Prazo vencido ontem com estado ainda gravado “adquirido” entra no PDF e sai pelo juiz. A janela comum ao KPI, relatório e PDF está declarada no modelo. Chamador `app/ferias/views.py:765-776`. | P4 |
| ID P0 [nao verificado] | Agendamento pode ser enviado para confirmação? | 3 | `app/ferias/views.py:936-956` | `app/ferias/services.py:897-931` | `app/templates/ferias/_secao_colab.html:124-125` | 3→0, predicado replicado | View exige agendado e confirmação em `nao_enviado` ou `recusado`. Template exige agendado e confirmação diferente de `aguardando` e `confirmado`. Equivalência no domínio das quatro escolhas declaradas em `app/ferias/models.py:317-327`. | P4 |

### Leituras conformes verificadas

| Ficha | Pergunta | Fonte/escritor | Leitor e condição |
|---|---|---|---|
| TELA-01 (`app/docs/BACKLOG.md:3018`) | Qual foi a última batida dentro de 14 h? Há turno aberto vivo? | Batida e `app/ponto/turnos.py:2327-2348`, escritor completo [nao verificado] | `app/colaboradores/painel_cell.py:25-35,48-63` consulta a última marcação diretamente e usa `turno_aberto_de` para o LED amarelo. Perguntas distintas, leitura conforme. |
| TELA-63 (`app/docs/BACKLOG.md:3080`) | Quais os totais do cartão/espelho, inclusive noturno? | `app/ponto/services/espelho.py:54-121,1364-1375`, `app/relatorios/cartao_pela_celula.py:292-367`, fechamento em `app/ponto/services/fechamento.py:1239-1242,1385` | PDF atual consulta `_espelho` e transporta suas rubricas (`app/relatorios/pdf_espelho.py:239-250`). A recomposição de quantidade de turnos na linha 252 requer exame próprio [nao verificado]. |

### Lacunas

- NE2 nominal [nao verificado]. O código e os registros consultados não fornecem sua definição. A obrigação está em `app/docs/CORTES.md:918`.
- TELA-27 e TELA-30 exibem limites de duas reaberturas. Há comparações no consumidor e na porta (`app/templates/chamados/partials/_card_atendimento.html:209`, `app/templates/chamados/partials/modal_fio.html:430`, `app/chamados/models.py:2646,2705`). Equivalência entre pergunta de disponibilidade integral e apresentação do motivo parcial [nao verificado].
- O `periodos_vencendo` usado pela API declara incluir vencidos, enquanto `vencendo` exige período adquirido (`app/ferias/services.py:256-270`, `app/ferias/models.py:256-261`). Equivalência de universo [nao verificado].
- Impactos em produção, inventário exaustivo dos escritores, equivalência com as fichas nominais P0/P2 e total fechado da camada 3 [nao verificado].

## 21/12 10:03 · sessao 692ea0687fa6 · - · - · origem=Ronald (tmux)

### Reconciliação nominal das 35 fichas

P0 registrou 4.344 candidatos, 1.031 faces b e 124 fichas relativas a dinheiro, com 51 recálculos em 34 fichas. HL31 completa as 35. A lista nominal foi conferida na P2, mas seu conteúdo integral nesta cópia permanece [nao verificado]. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:9-12`; `app/docs/RELATO.md:4293,4302,4321,3736`.

| Ficha | Evidência anterior | Reconciliação |
|---|---|---|
| FE05 | Violação registrada na P3. `app/docs/RELATO.md:1068` | Conferência atual pelo agente principal |
| HL31 | Divergência CSV/gaveta. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:51-52` | Conferência atual pelo agente principal |
| FE07 | Coordenada deslocada, registrada na P2. `app/docs/RELATO.md:3736` | Lacuna de pergunta, função e coordenada atual [nao verificado] |
| NK28 | Conferência V2 não comprovou violação. `app/docs/RELATO.md:1779` | Lacuna [nao verificado] |
| CO45 | Conferência V2 não comprovou violação. `app/docs/RELATO.md:1779` | Lacuna [nao verificado] |
| 30 posições restantes | Lote nominal de 35 registrado em `app/docs/RELATO.md:3736` | Identidades e situação individual [nao verificado] |

NE2 aparece expressamente no corte vigente. Seu vínculo com qualquer posição das 35 permanece [nao verificado]. `app/docs/CORTES.md:918`.

### Evolução registrada da P3

- P3a registrou 101/103 perguntas classificadas, 26 arestas e três passivos, FE05, HL31 e `status_do_dia_lavrado`. `app/docs/RELATO.md:1060`.
- P3d registrou 175 arestas, zero ciclos e uma aresta proibida no passivo, após seguir auxiliares. `app/docs/RELATO.md:1750`.
- JP4 ainda consta em volta. `app/docs/RELATO.md:3,1326`.

| Ficha | Pergunta | Camada | Fonte | Escritor | Leitores | Aresta e condição | Prova e destino |
|---|---|---|---|---|---|---|---|
| D4 | Qual o status do dia? | 2, composição | Status lavrado, encerramento, turno, natureza A2 | `lavrar_veredito` | Calendário, espelho, painel e API | 2→0/1/2, conforme pergunta inteira ou composição distinta | `app/ponto/status_dia.py:17-25,219,272,282-299,308,324-325`; `app/ponto/turnos.py:3358-3378`; `app/core/juizes.py:203-207,888,910`; `app/core/services/painel_op.py:308`; `app/api/views.py:1467`. Identidade com alguma das 35 e aresta exata do passivo [nao verificado]. Incorporar após P3. |

O mapa disponível registra autoridades por pergunta. `app/docs/MAPA-JUIZES.md:1,58`. Correspondência nominal com o inventário externo P0/P2 [nao verificado]. O fechamento das quatro camadas permanece condicionado à reconciliação e à extração dos achados da P3 pelo corte vigente. `app/docs/CORTES.md:918-920`.

## 21/12 10:02 · sessao f385bcaf5f87 · - · - · origem=Ronald (tmux)

O contrato do registro está estabelecido em `app/docs/CORTES.md:769` e `app/docs/RELATO.md:13433,13443-13447`. Sua implementação a16, esquema e API permanecem **[nao verificado]** na cópia.

Desde a leitura anterior, houve redesenho para retirar o registro do caminho do executor, preservando o RC e acrescentando garantias de identidade do recibo, posse da trava da sombra e árvore executada. `app/docs/RELATO.md:3717,1787,1800-1815`.

Pontos de integração comprovados:

- Executor e RC bruto: `bin/codex_admissao.py:148-176,288-306`.
- Motivo, recibo e trilha legados: `bin/codex_pergunta.sh:522-535,569-599,874-890`.
- Veredito da volta: `bin/volta_intermediaria.sh:68-109`.
- Julgamento dos selos: `bin/suite_impacto_host.sh:16-67`.
- Porta e posse da trava da sombra: `bin/sombra.sh:571-596,618-628` e `bin/sombra_trava.sh:21-39`.

O despacho futuro depende do registro terminado com veredito único, causa e evidência. RC bruto sem decisão da porta nunca fornece verde. Falha do registro preserva o RC original e conta como descoberta. `app/docs/CORTES.md:769`; `app/docs/RELATO.md:13433,13443-13447`.

A a16c foi documentada em espera de julgamento e retomada da volta. Pouso e resultado final **[nao verificado]**. `app/docs/RELATO.md:1251,1364,2170-2172`.

## 21/12 10:02 · sessao 8a7a55e32058 · - · - · origem=Ronald (tmux)

- Juiz das obras estacionadas: `bin/hook_stop_fila1.py:1732-1777`. Consome RELATO e universo de obras andáveis, retorna travas `!` e `lei` por ID inteiro. O mapa vazio também significa leitura ausente. O orquestrador deverá preservar essa distinção.
- Juízes existentes: prova de espera e censo (`bin/hook_stop_fila1.py:867-907,965-1020`), B3 (`bin/hook_stop_fila1.py:1687-1725`, `bin/commit_msg.sh:31-51`), B4 e orçamento (`bin/hook_stop_fila1.py:1871-1892`), pétrea e vagas (`bin/codex_pergunta.sh:322-358,618-623,729,745-770`).
- Despacho remoto: ID aceito permanece válido mesmo com RC SSH adverso. A coleta exige recibo do mesmo job, SHA e evidência consistente. RED de retomada deverá demonstrar ausência de novo pedido após aceite. `bin/suite.sh:669-678,688-748`.
- Bateria antecipada: `bin/suite.sh:269-274` executa seleção e bateria antes da trava da suite em `:888-896`. A volta final possui caminho semelhante em `bin/volta_intermediaria.sh:74-82`. RED pertence ao isolamento da volta, exigindo exclusividade desde o primeiro selo de host. O histórico registra bateria fora da vez e espera segurando trava em `app/docs/RELATO.md:1332-1340`.
- RC: o executor preserva o RC do processo por arquivo temporário e espera integral. `bin/suite.sh:907-943`. RC remoto 3/75 pode ser traduzido para 1. `bin/suite.sh:391`. Causa e evidência devem acompanhar o RC bruto.
- Dependência: a cópia mantém `flock -w` em `bin/trava_teste.sh:35-42`; o comboio com t3 está registrado em `app/docs/RELATO.md:1355`. Pouso atual e conjunto efetivo de arquivos em conflito [nao verificado].

Nenhuma pergunta de lei nova identificada nesses trechos. Estado de produção e execução dos REDs [nao verificado].

_6139 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
