# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 16:23** · publicado em **18/12/2026 16:24** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 16:23 · sessao af618b8fcece · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: fechar as lacunas e migrar os 8 decisores para o juiz declarado | onde: app/ponto/juiz_batida.py:375-441

A cópia analisada contém **8 sítios de decisão própria no motor**. O defeito central está na passagem entre o juiz e o motor. O juiz entrega os minutos cadastrados quando falta a batida de intervalo, mas o motor somente transporta as pausas com duas pontas correspondentes a batidas reais. Depois, cada família de motor decide novamente quanto descontar e indenizar. `app/ponto/juiz_batida.py:399-438`, `app/ponto/motor_calculo_v2.py:734-769,3057-3097,3253-3297,3515-3551`.

A confirmação do hash pelo Git ficou [nao verificado], pois a cópia disponibilizada não contém o repositório Git.

## 1. Mapa do motor — antes do corte

**Critério de inclusão.** Conta cada bloco que escolhe, restringe ou descarta minutos efetivos de pausa ou indenização, inclusive quando escolhe zero. Somar, transportar e aplicar valores já decididos fica fora da contagem.

Todas as referências da coluna «Linhas» pertencem a `app/ponto/motor_calculo_v2.py`.

| Nº | Função | Linhas | O que decide | De onde lê | Quem chama | Rubrica afetada | Quem decide hoje | O juiz já responde? |
|---:|---|---|---|---|---|---|---|---|
| 1 | `_periodos_pelo_marco` | 606–623, 657–725, 734–769 | Aceita a ata e transporta apenas pausas com duas pontas reais. Descarta o nominal sem batida | Ata, célula, batidas, geometria | `_periodos_via_autoridade`, 579 | Trabalhado, intra, noturno | Motor, sobre resposta da ata | Parcialmente. Entrega também o nominal |
| 2 | `_intra_minima` | 2058–2084 | Escolhe perfil, mínimo cadastrado, piso legal e uso do bruto quando falta previsto | Cadastro, perfil, previsto, bruto | 3076, 3286, 3540 | Intra indenizada | Motor | Não. Entrega apenas nominal e flag |
| 3 | `_intervalos_na_janela` | 2098–2142 | Recorta a pausa à janela efetiva integral ou à base da HE | Intervalos julgados, pontas efetivas | 3061, 3063, 3203, 3525, 3527 | Trabalhado, HE, noturno | Motor | Não recebe a janela |
| 4 | `Motor12x36.calcular_periodo` | 3057–3097 | Desconta se integral >360 min. Apura déficit se base bruta >360. Zera supressão até 10 min | Pausas, duração, mínimo | Base, 2742 e 2838. Plantão, 3833. CE, 3846 | Trabalhado, intra, HE | Motor 12x36 | Parcialmente |
| 5 | `MotorTurnoPartido.calcular_periodo` | 3198–3208 | Conserva trabalhado bruto mesmo quando recebe intervalos internos. Usa-os no noturno | Par e intervalos | Base, 2742 e 2838 | Trabalhado, noturno | Motor Partido | Não. Partido está excluído da leitura da ata em 606–619 |
| 6 | `MotorTurnoPartido.calcular_mes` | 3253–3297 | Exige dois períodos, reconhece o vão do mesmo turno, calcula déficit por vão e indeniza no período seguinte | Turnos, períodos, mínimo | Fechamento e espelho | Intra indenizada | Motor Partido, consultando juiz do turno | Não |
| 7 | `MotorComercial.calcular_periodo` | 3515–3551 | Desconta se integral >240 min. Indeniza se a base após desconto >360. Aplica tolerância de 10 min | Pausas, duração, mínimo | Base, 2742 e 2838 | Trabalhado, intra, HE | Motor Comercial | Parcialmente |
| 8 | `MotorBase.calcular_mes` | 2796–2857 | No dia aberto, condiciona o crédito da cauda à posição da pausa. Recalcula o par fechado, levando trabalhado e base, mas deixando sua intra apurada | Turnos, pausa posicional, períodos pagos | Fechamento e espelho | Trabalhado, base HE, intra | Motor Base, consultando juiz do turno | Parcialmente |

Chamadores externos confirmados em `app/ponto/services/fechamento.py:413,1065` e `app/ponto/services/espelho.py:1240`. A ocorrência produtiva do sítio 5 recebendo pausas internas [nao verificado].

**Total antes do corte = 8. Meta depois do corte = 0.** `app/ponto/motor_calculo_v2.py:606-769,2058-2142,2796-2857,3057-3097,3198-3208,3253-3297,3515-3551`, anexo `x_1_aval.txt:1`.

### Aplicadores e decisões adjacentes [nao verificado]

| Sítio | Papel |
|---|---|
| `motor_calculo_v2.py:934-968` | Lê nominal e perfil. A decisão de precedência acontece no sítio 2 |
| `motor_calculo_v2.py:2087-2095,2145-2165` | Carimba e soma as pausas recebidas |
| `motor_calculo_v2.py:1089-1125,121-199,399-463` | Aplica as pausas recebidas ao adicional noturno |
| `motor_calculo_v2.py:1479-1507,2018-2056` | Lê quanto o previsto descontou e usa a indenização apurada para evitar duplicação de HE |
| `motor_calculo_v2.py:774-813,1994-2015` | Aplica a indenização recebida à dobra |
| `motor_calculo_v2.py:3675-3701` | Deriva autonomamente o limite de HE descontando um par escalar cadastrado. É uma decisão sobre previsto e limite, fora da contagem do desconto efetivo |
| `motor_calculo_v2.py:1594-1675` | Controla autorização das rubricas do dia inteiro pela L-097 |
| `motor_calculo_v2.py:3831-3834,3845-3856` | Plantão e CE delegam a apuração de intervalo ao 12x36 |
| `motor_calculo_v2.py:501-554` | Alimenta a autoridade de geometria |

O sítio 3 merece entrar na contagem porque modifica a quantidade de pausa considerada. A soma de `_intra_real` apenas converte as janelas recebidas em minutos. `app/ponto/motor_calculo_v2.py:2098-2165`.

## 2. Decisores fora do motor

Aplicando o mesmo critério de escolha de quantidade, inclusive nas testemunhas diagnósticas, há **10 sítios fora do motor, além do juiz declarado**.

| Nº | Arquivo e função | Decisão própria | Entrada | Chamador e efeito | Juiz já responde? |
|---:|---|---|---|---|---|
| 1 | `ponto/turnos.py:485-530` — `intervalos_do_turno` | Filtra pares de pausa, com piso de 15 min | Pares marcados | Motor, adaptador e grade. Gozo reconhecido | Não aplica esse piso |
| 2 | `ponto/turnos.py:690-755` — `realizado_dos_turnos` | Desconta pausa posicional, batida ou nominal fixa recortada. Duração livre sem batida recebe zero | Turnos, janela cadastrada | `realizado_do_dia`, 757–778. Realizado | Não recorta |
| 3 | `ponto/calculador/periodo.py:195-209` — `Regua.minimo_de_intervalo` | Escolhe perfil, nominal e piso | Régua, cadastro, previsto, bruto | `intra_indenizada_do_dia`, 330 | Não |
| 4 | `ponto/calculador/periodo.py:307-331` — `intra_indenizada_do_dia` | Apura mínimo, déficit e tolerância | Bruto, gozado, régua, trabalhado | `periodo_do_dia`, 356. Intra indenizada | Não |
| 5 | `ponto/calculador/periodo.py:287-304` — `segmentos_do_par` | Aceita somente as pausas inteiramente internas e ordenadas | Par, intervalos | `periodo_do_dia`, 350 e `alimentacao.py:148,173`. Líquido | Parcialmente |
| 6 | `ponto/calculador/periodo.py:747-771` — `reler` | Volta a medir as pausas internas e apura intra | Carimbos e períodos do motor | Bateria de testes. Chamador produtivo [nao verificado] | Não |
| 7 | `ponto/calculador/nucleo.py:143-159` — `minutos_do_oraculo` | Mede vãos entre segmentos do dia | Segmentos | `periodo.py:350`, `alimentacao.py:518,522`. Gozado e líquido | Não |
| 8 | `ponto/calculador/nucleo.py:236-258` — `minutos_do_oraculo` | Deriva pausa da sequência de batidas cruas | Batidas | `e6_oraculo.py:153`, `diff_calculador.py:413` | Não |
| 9 | `ponto/calculador/regras.py:823-832` — `do_dia` | Calcula déficit de intervalo da folga trabalhada | Trabalho, pausa, cadastro, piso | `alimentacao.py:600-625`. Intra indenizada | Não |
| 10 | `ponto/calculador/regras.py:849-871` — `do_dia` | Calcula déficit normal e tolerância na base da HE | Trabalho, pausa e régua | `alimentacao.py:600-625`. Intra e limite de HE | Não |

Os caminhos da tabela são relativos a `app/`.

O titular da pergunta, `periodos_do_dia`, também escolhe entre valor nominal e batido. Essa decisão é a que deve ser completada na própria autoridade. `app/ponto/juiz_batida.py:375-441`.

### Outros leitores e autoridades relacionadas

| Local | Papel constatado |
|---|---|
| `app/ponto/turnos.py:393-477,621-687,781-871,1645-1830` | Decide geometria, reconhecimento de pausa, posição das batidas e precedência de ata |
| `app/ponto/services/fechamento.py:1271,1514-1529` | Soma e transporta rubricas do motor/calculador |
| `app/ponto/services/dia_pago.py:140-159,200-210,240,259-260` | Lavra os resultados recebidos |
| `app/ponto/services/espelho.py:262-289,826-859` | Exibe o realizado e valores fornecidos pelas autoridades |
| `app/escala/services/cadastro_realidade.py:270-305` | Subtrai o `intervalo.minutos` devolvido pelo juiz para o diagnóstico |
| `app/ponto/management/commands/e6_oraculo.py:153,215-239` | Chama o cálculo independente do oráculo e compara resultados |
| `app/ponto/management/commands/diff_calculador.py:169-170,413-416,483-499` | Alimenta calculador e compara rubricas |
| `app/escala/utils.py:2358-2391,2392-2480` | Calcula desconto no **previsto**. O primeiro leitor usa essencialmente o primeiro par, enquanto o segundo conhece múltiplas pausas |
| `app/core/templatetags/hasner_filters.py:185-235` | Rotula intervalo para exibição |
| `app/escala/services/cadastro_tipo.py:270-301` | Deriva jornada nominal no cadastro |

## 3. O juiz declarado

O registro distingue a pergunta sobre os períodos e intervalo do **dia** da pergunta sobre quanto vale um **par**. A primeira pertence a `periodos_do_dia`. A segunda pertence a `MotorBase.calcular_periodo`. `app/core/juizes.py:1214-1222`.

### `intervalo_cadastrado`

Recebe `tipo_escala`, dia opcional e, no caminho de validação cadastral, pares já selecionados. Devolve uma tupla. `app/ponto/juiz_batida.py:136-188`.

| Campo | Unidade | Significado |
|---|---|---|
| Primeiro elemento | Minutos inteiros | Duração nominal declarada |
| Segundo elemento | Texto | `janela declarada`, `duracao declarada`, `sem intervalo declarado` ou `sem cadastro` |

No caminho normal, consulta `pausas_do_dia(dia)` ou o dia do relógio quando a data é omitida. Soma as pausas quando existem mais de uma. Nos demais casos, cai nas horas escalares e depois na duração declarada. Consequentemente, informar a data ainda não garante respeito ao override de uma única pausa ou de nenhuma pausa. `app/ponto/juiz_batida.py:163-188`, `app/escala/models.py:290-317`.

Chamadores estáticos:

- Motor, `app/ponto/motor_calculo_v2.py:934-935`.
- Próprio juiz, `app/ponto/juiz_batida.py:375,417`.
- Validação do cadastro, `app/escala/models.py:611-623`.
- Calculador, `app/ponto/calculador/periodo.py:513-514`, `app/ponto/calculador/alimentacao.py:446,471,579`.
- Comparador, `app/ponto/management/commands/diff_calculador.py:169-170`.

### `periodos_do_dia`

Recebe célula, tipo de escala opcional, opção de calcular intervalo, vínculos previamente carregados, recusa da ata e opção de conferir tipo nominal. `app/ponto/juiz_batida.py:225-261`.

| Campo retornado | Unidade ou tipo |
|---|---|
| `papeis` | Lista de papéis E/S. Cada elemento contém chave, hora do marco, instante do marco, estado da lâmpada, luz, instante da luz, tipo real, divergência de tipo e indicação de borda externa |
| `entrada`, `saida` | Datetime local, precisão de minuto, ou `None` |
| `em_aberto`, `desalinhado` | Booleanos |
| `porque` | Texto, quando existe motivo |
| `orfas`, `nao_sei`, `perguntas` | Listas de textos ou chaves |
| `pausas_posicionais` | Lista de pares de datetimes, quando aplicável à ata posicional |
| `intervalo` | Dicionário descrito abaixo, ou `None` |

Fontes dos campos em `app/ponto/juiz_batida.py:89-122,241-255,290-370`.

Dentro de `intervalo`:

| Campo | Unidade | Conteúdo atual |
|---|---|---|
| `pausas` | Lista de pares datetime | Janelas reconhecidas pelas lâmpadas ou pela posição |
| `minutos` | Minutos inteiros | Batido, nominal, ou zero conforme o ramo |
| `fonte` | Texto | Origem do valor |
| `cadastrado_min` | Minutos inteiros | Nominal consultado |
| `cadastrado_fonte` | Texto | Origem do nominal |
| `indenizavel` | Booleano | Flag do cadastro |
| `inicio`, `fim` | Datetime ou `None` | Pontas da primeira pausa |

Fonte `app/ponto/juiz_batida.py:375-441`.

**Faltam na resposta o desconto efetivo, o devido válido no dia, a supressão indenizável e sua distribuição por período.** Também faltam o recorte da janela efetiva e a distinção entre pausa descontada do trabalhado integral e da base da HE. `app/ponto/juiz_batida.py:375-441`, `app/ponto/motor_calculo_v2.py:3057-3097`.

Chamadores atuais:

| Chamador | Uso |
|---|---|
| `app/ponto/motor_calculo_v2.py:664` | Períodos e pausas da ata |
| `app/ponto/turnos.py:1645` | Papéis, com `com_intervalo=False` |
| `app/chamados/juizes.py:1107` | Papéis |
| `app/escala/services/cadastro_realidade.py:301-304` | Minutos da pausa para diagnóstico |
| `app/folha/export.py:1330-1335` | Distinção do furo exclusivamente de intervalo |

### O que falta entre o juiz e o motor

| Situação | Juiz hoje | Motor hoje |
|---|---|---|
| Célula ausente | Pressupõe objeto com `ata`, `dna` e data | Prossegue pela geometria. `juiz_batida.py:241-246`, `motor_calculo_v2.py:605-624,657-674` |
| Ata recusada | Entrega `desalinhado`, motivo e intervalo `None` | Conserva o pareamento geométrico. `juiz_batida.py:347-350`, `motor_calculo_v2.py:664-674` |
| Par sem célula | Não recebe o par bruto | Possui batidas e turnos apuráveis. `motor_calculo_v2.py:2594-2610` |
| Dia sem vínculo | Pode receber tipo `None` e nominal zero. A flag devolvida assume `False` | Fechamento possui caminho próprio para os dias órfãos. `juiz_batida.py:153-154,438`, `services/fechamento.py:1030-1081` |
| Virada de meia-noite | Reconstrói a data pela ordem e pelos marcos | Recupera os segundos reais e o dia geométrico. `juiz_batida.py:89-106,302-321`, `motor_calculo_v2.py:631-652,745-769` |
| Duas pausas | Conhece todos os pares de DNA, mas há ramos que voltam ao nominal inteiro quando só parte está batida | Transporta a lista quando passa pela guarda das pontas reais. `juiz_batida.py:377-406`, `motor_calculo_v2.py:737-769` |
| Override semanal | O leitor nominal perde certos overrides simples | Possui vínculo e células alimentados, mas consulta nominal no construtor. `escala/models.py:290-317,1313-1357`, `motor_calculo_v2.py:934-950,2562` |

Nesta tabela, os caminhos abreviados de ponto e escala referem-se a `app/ponto/` e `app/escala/`, respectivamente.

## 4. Casos pela regra

Valores em minutos. **Sai** significa tempo de pausa retirado do trabalhado. A coluna **Pergunta** distingue a necessidade prevista pela regra. A emissão efetiva de cobrança em produção está [nao verificado].

As regras aplicáveis são:

- **L-031.** Na ausência de batida do intervalo, a flag decide. Pausa batida a menor indeniza exatamente o déficit, independentemente da flag e sem tolerância. `app/docs/LEIS.md:79-80`.
- **L-032.** A pausa cadastrada sai da jornada e a batida reconhecida dentro do envelope vale como pausa. `app/docs/LEIS.md:82`.
- **L-033.** Furo exclusivo de intervalo mantém o dia pagável e a pergunta aberta. `app/docs/LEIS.md:83`.
- **L-084 e L-093.** Duas pontas estritamente acima de 180 minutos caracterizam cadastro que não descreve o turno. A pontualidade é limitada pelo déficit diário. `app/docs/LEIS.md:118,113`.
- **Turno curto.** Duração cadastrada sem horário, ausência de pausa batida e jornada de até 240 minutos resultam em trabalho integral. Acima de 240 minutos aplica-se a regra de pausa. `app/docs/CORTES.md:708`.

### Casos fundamentais

| Nº | Cadastro e batidas | Sai | Indeniza | Pergunta | Regra | Juiz atual |
|---:|---|---:|---:|---|---|---|
| 1 | 08–17, pausa 12–13, `False`, E08/S17 | 60 | 0 | Sim, falta do miolo | L-031/032/033, `LEIS.md:79-83` | Nominal 60 e flag. Falta valor efetivo |
| 2 | Mesmo cadastro, `True`, E08/S17 | 0 | 60 | Sim | L-031, `LEIS.md:79` | Nominal e flag. Não indenização |
| 3 | Pausa de 60, E08/S12/E12:20/S17 | 20 | 40 | Não por falta de ponta | `LEIS.md:80` | Gozo 20, sem déficit indenizado |
| 4 | Pausa de 30 válida, E08/S12/E12:20/S17 | 20 | 10 | Não por falta de ponta | `LEIS.md:80` | Parcial |
| 5 | Pausa de 60, E08/S12/E12:50/S17 | 50 | 10 | Não por falta de ponta | `LEIS.md:80` | Parcial. Motor ainda zera débitos até 10 |
| 6 | Pausa fixa 12–13, `False`, E08/S11 | 0 | 0 | Conforme lâmpadas do dia | `CORTES.md:708`, `LEIS.md:79-82` | Pode entregar nominal 60 mesmo sem alcance |
| 7 | Duração 60, sem horário, `False`, E08/S12 | 0 | 0 | Não pelo modo duração | `CORTES.md:708`, `juiz_batida.py:407-417` | Entrega 60. Falta guarda de 240 |
| 8 | Duração 60, sem horário, `False`, E08/S13 | 60 | 0 | Não pelo modo duração | `CORTES.md:708`, `PROMPTS.md:3652` | Entrega 60. Falta valor efetivo |
| 9 | Cadastro 08–17, pausa 12–13, `False`, E08/S12/S17, uma ponta interna faltante | 60 | 0 | Sim | `LEIS.md:79-83`, `CORTES.md:449` | Nominal e indicação de falta |
| 10 | 19–07, pausa fixa 01–02, `False`, E19/S07 | 60 | 0 | Sim | `LEIS.md:79-82` | Nominal sem janela efetivamente descontada |
| 11 | SDF identificado por cadastro, pausa 60, batida de 20 | 20 | 0 | Não por falta de ponta | `LEIS.md:81` | Sem tratamento SDF |
| 12 | Três blocos 08–12, 12:15–14, 14:15–16:30. Devido 60 | 30 | 30 | Não por falta de ponta | L-131, `LEIS.md:154` | Não atribui indenização. O gabarito por bloco é 0/0/30 |
| 13 | Pausa nominal 60, duas batidas internas afastadas 2 minutos, reconhecidas como abaixo do piso | 0 | 60 | Conforme julgamento das lâmpadas | `PROMPTS.md:3718`, `turnos.py:485-530` | Pode devolver 2 pela ata. Falta convergência |
| 14 | Cadastro inválido, jornada acima de 6h, mínimo declarado abaixo do permitido, sem exceção aplicável | Conforme gozo | Mínimo legal menos gozo | Pendência cadastral | `PROMPTS.md:3744-3759`, `escala/models.py:598-623` | Não apura indenização |

Os caminhos `LEIS.md`, `CORTES.md` e `PROMPTS.md` referem-se a `app/docs/`. As respostas atuais do juiz decorrem de `app/ponto/juiz_batida.py:375-441`.

A pergunta do miolo vem da lâmpada apagada, continua pelo caminho existente e a resposta validada registra o intervalo. A L-031 determina o efeito financeiro conforme a flag. O modo de pausa por duração segue sem essa pergunta. `app/docs/CORTES.md:449`, `app/docs/LEIS.md:79,83`, `app/ponto/juiz_batida.py:407-417`.

### Caso col1023 — 06/11

| Medida | Minutos |
|---|---:|
| Batidas 10:00–18:20 | 500 |
| Pausa cadastrada 18:00–19:00 | 60 |
| Parte alcançada entre 18:00 e 18:20 | **20** |
| Sai do dia | **20** |
| Trabalhado | **480** |
| Indenização | **0** |

Dados de entrada fornecidos no pedido. A resposta decorre da pré-assinalação, do recorte ao período efetivo e da regra de não descontar a pausa que a jornada não alcançou. `app/docs/LEIS.md:79-82`, `app/docs/CORTES.md:708`, `app/ponto/motor_calculo_v2.py:2098-2142`.

A testemunha `realizado_dos_turnos` consegue recortar essa janela a 20 minutos. O juiz de hoje, recebendo a ata com ambas as lâmpadas internas apagadas, entrega o nominal de 60, a flag e a necessidade de pergunta. `app/ponto/turnos.py:743-747`, `app/ponto/juiz_batida.py:399-406`.

A ata efetivamente gravada e a rubrica mensal de col1023 estão [nao verificado].

### Sete controles de x₂

Os gabaritos a seguir vêm do anexo fornecido. As referências ao motor correspondem aos sítios encontrados nesta cópia.

| Nº | Controle | Sai / indeniza / pergunta | Conferência |
|---:|---|---|---|
| 15 | **D12/B2.** Comercial e CE, 08–17, pausa 12–13, `False`, E08/S17 | **60 / 0 / sim**. Trabalhado 480 | Julgar também a resposta negativa da L-084. Exatamente 180 minutos ou apenas uma ponta distante mantém o julgamento ordinário. `LEIS.md:79-82,118`, `motor_calculo_v2.py:2186-2201` |
| 16 | **D13/B1b.** Partido 08–12/14–18, E03/S04, E09/S10, E14:30/S16, E20/S21:20 | Trabalho bruto dos quatro pares = 290. Desconto adicional de pausa = 0 nesses pares. Indenização depende dos vãos reconhecidos [nao verificado] | Pontualidade dos blocos, se selecionados conforme a fixture, tem teto 190 e rateio aproximado 51,82/138,18. `LEIS.md:113,118`, `motor_calculo_v2.py:3253-3297,3301-3371` |
| 17 | **D14/B1c.** 14–23, pausas 16–16:30/19–20, override de uma pausa, E06/S13 | **0 / 60 / [nao verificado]**, trabalhado 420, HE 0, pelo controle legado do anexo | O leitor sem dia desta cópia consulta as pausas de hoje e pode usar o escalar. `juiz_batida.py:163-188`, `motor_calculo_v2.py:2058-2084`. A regra geral para pausa em dia

[truncado em 20000 de 27865 caracteres]

## 18/12 16:22 · sessao f85649fc80b2 · ORDEM-VIVA-1712-1320 · leitura · origem=Code

RESUMO: achado 1 | proximo: medir e consolidar com APP-MENSAGENS-MSG-0 | onde: app/api/views.py:1981

## A. Contagem na barra — VERDE [nao verificado]

**1. JÁ FAZ?** Sim. Quando falham a lavra e o cálculo ao vivo, retorna `None`, registra advertência e exibe **“Chamados — Contagem indisponível”**, sem número na bolinha. (`app/core/context_processors.py:87-93`, `app/templates/base.html:175-176`).

O contador secundário ainda retorna zero em caso de falha, podendo apresentar “0 registrados” quando o contador principal funciona. (`app/core/context_processors.py:147-152`).

**2. QUANTO AFETA?** [nao verificado]. A sonda mede Validar + Decidir, a fila completa e a diferença entre ambas, usando os juízes reais. (`app/chamados/services/verbos.py:25-62`, `app/chamados/services/painel.py:158-190`, `app/chamados/juizes.py:90`).

```python
import logging

from django.utils import timezone
from chamados.juizes import dia_do_fato
from chamados.services.painel import qs_vivos, qs_na_fila
from chamados.services.verbos import (
    particionar_verbos, exige_o_admin, VERBOS_DO_ADMIN,
)

logging.disable(logging.CRITICAL)

agora = timezone.now()
vivos = qs_vivos()
particao = particionar_verbos(vivos, agora=agora)

admin = {
    pk for pk, verbo in particao["mapa"].items()
    if verbo in VERBOS_DO_ADMIN
}
fila = set(qs_na_fila(agora=agora).values_list("pk", flat=True))

dias = {
    ch.pk: (ch.colaborador_id, dia_do_fato(ch))
    for ch in vivos.filter(pk__in=admin | fila)
    .prefetch_related(None).select_related("celula")
}

def medir(rotulo, conjunto):
    pares = [dias[pk] for pk in conjunto]
    print(rotulo, {
        "chamados": len(conjunto),
        "colabs": len({c for c, d in pares}),
        "colab_dias": len({(c, d) for c, d in pares if d is not None}),
        "chamados_sem_dia": sum(d is None for c, d in pares),
    })

print("badge_correto", exige_o_admin(particao["contagens"]))
print("delta_fila_admin", len(fila) - len(admin))
medir("admin", admin)
medir("fila", fila)
medir("somente_fila", fila - admin)
medir("somente_admin", admin - fila)
```

**3. CABE NA ORIGEM?** Sim. O aviso simples já existe e tem testes específicos para distinguir falha, zero legítimo e soma correta. (`app/chamados/tests/test_badge_topo_coerente.py:49-86`).

**4. Obra no BACKLOG?** `BO-PILULA-DISSONANTE-FALLBACK`, **FECHADA** em 17/12, commit `654962a5d`. A obra `SILENCIO-VENCIDO-VOLTA`, interrompida, compartilha `qs_na_fila` e a partição por verbos. (`app/docs/BACKLOG.md:1343`, `app/docs/BACKLOG.md:920`).

## B. POST da justificativa — ACHADO

**1. JÁ FAZ?** A aprovação e a rejeição pelas portas normais do DP estão serializadas com o POST do app pela trava do mesmo colaborador. A gravação integral permanece. (`app/api/views.py:1944-1945`, `app/api/views.py:1973-1981`, `app/ponto/services/justificativa.py:155-173`, `app/ponto/services/justificativa.py:348-360`).

Se uma decisão conseguir entrar por outro escritor entre a leitura e o `save()`, seus campos podem ser sobrescritos pela instância antiga. (`app/api/views.py:1973-1981`, `app/ponto/models.py:164-183`).

Travas e filtros presentes hoje:

- App autenticado, colaborador do próprio usuário e transação atômica com trava do colaborador. (`app/api/views.py:1914-1920`, `app/api/views.py:1944-1945`, `app/chamados/models.py:3304`).
- Recusa de vínculo encerrado e de cobrança ambígua. (`app/api/views.py:1946-1950`, `app/ponto/services/justificativa.py:16-34`).
- Busca por colaborador, dia e `status='pendente'`. Restrição de unicidade de pendente por colaborador/dia. (`app/api/views.py:1973-1975`, `app/ponto/models.py:192-198`).
- Aprovação avulsa, em lote, rejeição e materialização adquirem a trava comum antes de travar a própria justificativa. (`app/ponto/services/justificativa.py:167-173`, `app/ponto/views.py:1870-1877`, `app/ponto/services/justificativa.py:348-360`, `app/ponto/services/justificativa.py:525-527`).
- Django Admin já é somente leitura. (`app/ponto/admin.py:19`, `app/core/admin.py:59-67`).

**2. QUANTO AFETA?** [nao verificado]. A sonda mede o universo alcançável pelo POST, usando `esta_desligado` e `cobranca_da_justificativa`, e procura pendentes com rastros de decisão anterior. Esses rastros, isoladamente, não comprovam a corrida. (`app/colaboradores/services/desligamento.py:27`, `app/ponto/services/justificativa.py:16`, `app/ponto/services/justificativa.py:257`, `app/ponto/services/justificativa.py:596`).

```python
import logging
from collections import defaultdict

from core.models import LogAuditoria
from ponto.models import Justificativa
from ponto.services.justificativa import cobranca_da_justificativa
from colaboradores.services.desligamento import esta_desligado

logging.disable(logging.CRITICAL)

grupos = defaultdict(set)

pendentes = Justificativa.objects.filter(status="pendente")
decisoes = LogAuditoria.objects.filter(
    modelo="Justificativa",
    acao__in=("aprovar", "mat_saida_retro"),
    objeto_id__in=pendentes.values("pk"),
)
com_decisao = set(decisoes.values_list("objeto_id", flat=True))

for j in pendentes.select_related("colaborador"):
    par = (j.colaborador_id, j.data_turno)
    grupos["pendentes"].add(par)

    if j.pk in com_decisao:
        grupos["pendente_com_log_de_decisao"].add(par)

    if j.aprovada_em or j.aprovada_por_id or j.motivo_rejeicao:
        grupos["pendente_com_marca_de_decisao"].add(par)

    if not j.colaborador.usuario_id:
        grupos["sem_usuario"].add(par)
        continue

    if esta_desligado(j.colaborador):
        grupos["vinculo_encerrado"].add(par)
        continue

    chamado, erro = cobranca_da_justificativa(
        j.colaborador, j.data_turno,
    )
    if erro:
        grupos["recusa_cobranca_ambigua"].add(par)
    elif chamado is None:
        grupos["candidato_ao_wrapper"].add(par)
    else:
        grupos["alcancavel_com_cobranca"].add(par)

for rotulo in (
    "pendentes",
    "pendente_com_log_de_decisao",
    "pendente_com_marca_de_decisao",
    "sem_usuario",
    "vinculo_encerrado",
    "recusa_cobranca_ambigua",
    "candidato_ao_wrapper",
    "alcancavel_com_cobranca",
):
    pares = grupos[rotulo]
    print(rotulo, {
        "colabs": len({c for c, d in pares}),
        "colab_dias": len(pares),
    })
```

**3. CABE NA ORIGEM?** Sim. A correção local seria gravar apenas os campos da resposta e conferir `pendente` sob trava da justificativa, seguindo a porta existente do DP. (`app/api/views.py:1973-1981`, `app/ponto/services/justificativa.py:327-359`). Dinheiro exportado incorretamente [nao verificado].

**4. Obra viva no BACKLOG?** Sim.

- `APP-MENSAGENS-MSG-0`, **ABERTA**, prevê justamente a função única de gravação da justificativa compartilhada pelo app e pela web. (`app/docs/BACKLOG.md:2693`).
- `DP-LOTE-ACHADOS-FILA` registra expressamente a gravação integral da justificativa pela API. (`app/docs/BACKLOG.md:3331`).

**Veredito de entrada:** A já resolvida. B deve ser consolidada na obra existente, após a medida exigida pela entrada de obra. (`CLAUDE.md:233-238`).

Sondas entregues em texto, sem execução. Resultados em produção [nao verificado].

## 18/12 16:20 · sessao 224012b109bd · - · - · origem=Ronald (tmux)

Mapa das leis entregue ao agente principal, incluindo os sete controles do anexo, casos quantitativos, limites do juiz atual e quatro lacunas normativas identificáveis na cópia.

A precedência entre atas permanece uma questão de atribuição anterior à apuração da pausa. `app/docs/LEIS.md:118,121`, `app/ponto/juiz_batida.py:340-346`.

A incidência das lacunas nas competências 10, 11 e 12 está [nao verificado]. A consulta foi descrita pela porta de fechamento em modo somente leitura. `app/ponto/services/fechamento.py:505-568,648-676`.

Nenhum arquivo foi alterado.

## 18/12 16:19 · sessao 4770db043707 · - · - · origem=Ronald (tmux)

**Contagem antes do corte: 8 sítios decisores.** Critério: cada bloco que escolhe, restringe ou descarta o valor efetivo da pausa ou da sua indenização, inclusive a escolha de zero. Leituras, somas e distribuição de rubricas previamente calculadas ficam fora dessa contagem.

Todas as linhas da tabela referem-se a `app/ponto/motor_calculo_v2.py`.

| Nº | Função e linhas | Decisão própria | Entrada | Chamador | Rubrica alterada | Autoridade atual | `periodos_do_dia` |
|---:|---|---|---|---|---|---|---|
| 1 | `_periodos_pelo_marco`, 606–623, 657–725, 734–769 | Aceita ou recusa a ata, substitui os períodos geométricos e só transporta pausas com ambas as pontas correspondentes a batidas reais | Célula, ata, batidas, geometria | `_periodos_via_autoridade`:579 | Trabalho, intervalo, reflexos | Motor decide a aceitação e descarta a informação nominal | Parcialmente. Entrega também os minutos cadastrados sem pontas batidas |
| 2 | `_intra_minima`, 2058–2084 | Prioridade do perfil, máximo do nominal e piso, substituição do previsto ausente pela duração bruta | Cadastro, previsto, duração do par | 3076, 3286, 3540 | Indenização | Motor, com leitor do cadastro e piso externo | Não |
| 3 | `_intervalos_na_janela`, 2098–2142 | Interseção das pausas com janela integral ou base da HE, inclusive janela vazia | Pausas julgadas, pontas efetivas | 3061, 3063, 3203, 3525, 3527 | Trabalho, base HE, noturno | Motor | Não recebe a janela |
| 4 | `Motor12x36.calcular_periodo`, 3057–3097 | Integral >360 para desconto, base bruta >360 para indenização, déficit menos gozo da base, tolerância de 10 min | Intervalos, duração, cadastro | Base:2742, 2838, Plantão:3833, CE:3846 | Trabalho, intra, HE | Motor | Parcialmente, só geometria/minutos da pausa |
| 5 | `MotorTurnoPartido.calcular_periodo`, 3198–3208 | Trabalho bruto mesmo quando recebe intervalos, que são carimbados e usados no noturno | Par e intervalos | Base:2742,2838 | Trabalho e noturno | Motor | Regime explicitamente excluído pelo motor:607–619 |
| 6 | `MotorTurnoPartido.calcular_mes`, 3253–3297 | Exige dois períodos, procura o vão no mesmo turno, mede déficit por vão e atribui ao próximo par, tolerância de 10 min | Geometria, períodos, mínimo | Fechamento e espelho | Intra | Motor com juiz de turno | Não |
| 7 | `MotorComercial.calcular_periodo`, 3515–3551 | Integral >240 para desconto, base líquida >360 para indenização, déficit menos gozo da base, tolerância de 10 min | Intervalos, duração, cadastro | Base:2742,2838 | Trabalho, intra, HE | Motor | Parcialmente |
| 8 | `MotorBase.calcular_mes`, 2796–2857 | Crédito de dia aberto condicionado à coincidência da pausa com fim do par pago. Recalcula o par e transporta trabalho/base/fora, descartando intra e desconto apurados nele | Turnos, posição, pausas e períodos pagos | Fechamento e espelho | Trabalho e intra | Motor com juiz de turno | Parcialmente |

Chamadores externos confirmados em `app/ponto/services/fechamento.py:413,1065` e `app/ponto/services/espelho.py:1240`. Incidência produtiva do item 5 quando entregue lista de intervalos não vazia [nao verificado].

O motor atual não consome a resposta nominal da ata para a pausa não batida. O juiz entrega `intervalo.minutos`, `cadastrado_min`, `indenizavel` e perguntas (`app/ponto/juiz_batida.py:399–438`), enquanto o motor só transporta janelas com pontas reais (`app/ponto/motor_calculo_v2.py:737–769`).

**Aplicações e decisões adjacentes fora da contagem**

- `__init__:934–968` lê cadastro e perfil. A precedência é decidida no item 2.
- `_intra_real:2145–2165` soma intervalos julgados.
- `_carimbar_segmento:2087–2095` copia janelas e intervalos.
- `calcular_noturnas:1089–1108`, `_escrever_noturnas:1114–1125`, `minutos_noturnos_dos_intervalos:121–199` e `he_noturna:399–463` aplicam intervalos recebidos ao adicional.
- `_intervalo_descontado_no_dia:1479–1507`, `_limite_com_suprimido:2018–2056`, `_escrever_dobra_do_dia:1994–2015` e `dobra_sem_o_suprimido:774–813` aplicam valores recebidos à HE e dobra.
- `MotorComercial.calcular_mes:3675–3701` calcula autonomamente o **limite da HE** subtraindo um par escalar cadastrado.
- `_dia_sem_previsto_fora_da_janela:1594–1675` bloqueia todas as rubricas, incluindo indenização, pela autorização da jornada inteira.
- CE:3845–3856 e Plantão:3831–3834 delegam o intervalo ao 12x36.
- `turnos_via_autoridade:501–554` alimenta a autoridade de geometria com parâmetros das classes (826–828,3172–3173,3806–3810).

**Sítio único proposto**

`MotorBase.calcular_mes`, na preparação do mapa geométrico e dos períodos (`2598–2609`), com a resposta associada às jornadas e usada na publicação/atribuição (`2663–2743`). A resposta precisa preceder a substituição dos pares pela ata, hoje feita em `664`. O dia geométrico é preservado para as janelas, enquanto o dia pago segue pela atribuição existente.

Migrações propostas, sujeitas à conferência dos casos pela lei:

1. Seleção da evidência e recorte no juiz existente. Itens 1 e 3, **8 → 6**.
2. Mínimo e regras dos períodos contínuos. Itens 2, 4 e 7, **6 → 3**.
3. Regime Partido. Itens 5 e 6, **3 → 1**.
4. Crédito de dia aberto. Item 8, **1 → 0**.

A resposta deve incluir as janelas efetivamente descontadas, por trecho e na base da HE, além dos totais e indenização. Atualmente o adicional noturno recebe a lista mesmo quando não há desconto no trabalhado (`3061–3101,3203–3208`). A migração precisa alimentar ambos com a decisão do mesmo juiz.

Nenhum arquivo alterado.

## 18/12 16:19 · sessao edfa8375399a · - · - · origem=Ronald (tmux)

**Mapa externo entregue ao agente principal.** Identificados 10 sítios candidatos de cálculo próprio fora do motor, com uma fronteira de contagem explícita para `segmentos_do_par`, e o juiz declarado, que possui resposta parcial. As referências e distinções entre cálculo, geometria, cadastro, aplicação e diagnóstico foram remetidas.

O principal achado é que `periodos_do_dia` fornece minutos nominais ou batidos e a flag `indenizavel`, mas ainda carece do desconto efetivo e do valor indenizável. (`app/ponto/juiz_batida.py:375-441`)

No caso col1023, a testemunha `realizado_dos_turnos` pode descontar precisamente os 20 minutos alcançados, enquanto o juiz retorna os 60 minutos nominais, dadas as lâmpadas internas apagadas. (`app/ponto/turnos.py:743-747`, `app/ponto/juiz_batida.py:403-406`)

Nenhum arquivo criado, editado ou apagado. Uma janela de leitura excedeu a dieta, conforme comunicado ao agente principal.

## 18/12 16:19 · sessao 645097eb6959 · AVISO-ABONO-EM-DIA-TRABALHADO · construtor · origem=Code

**Fatia 2 construída.**

- Aviso integrado às seis portas do DP, com datas ordenadas e sem repetição. `app/ponto/views.py:2474,2667,2900,2952,3103,3703`.
- Resolver entrega datas estruturadas. `app/ponto/services/veredito_celula.py:540`.
- Rótulos corrigidos para oito contadores e segunda-feira às 08:42. `app/api/views_mensageria.py:1424,1445,2222`.

O [r.md](/home/ronald/wt-codex-aviso-abono-em-dia-trabalhado-160847/app/r.md) contém nove testes novos, os REDs esperados, a decisão de atomicidade, o censo de leitores e onze mutantes descritos com diffs aplicáveis. [nao verificado]

**Validação estática:** AST, `git diff --check` e aplicabilidade dos mutantes conferidos. `app/r.md:7,63`.

**Certificação pendente:** suíte Django, REDs na BASE e morte dos mutantes [nao verificado]. [nao verificado]

## 18/12 16:18 · sessao fbc3bf00e636 · INTERVALO-REFATORA-NO-JUIZ-1812-1615 · verificador · origem=Code

RESUMO: vermelho | proximo: conferir impacto estratificado antes do construtor | onde: app/docs/CORTES.md:713

**A. Conferência**

- Juiz declarado e leitor único conferem exatamente: `app/core/juizes.py:1220` e `app/ponto/juiz_batida.py:136`.
- A derivação própria permanece no motor: `app/ponto/motor_calculo_v2.py:2082`, `:3072`, `:3286` e `:3533`. O redesenho tem fundamento.
- L-031, L-084, L-099 e INTERVALO-TURNO-CURTO conferem (`app/docs/LEIS.md:79`, `:118`, `:124`; `app/docs/CORTES.md:708`).
- Seis verificadores, bloqueios 4,1,0,3,2,4, col1023 em 06/11, sete casos do c71 e rumo de 18/12: [nao verificado]. x_2 reconhece a limitação dos laudos. Os casos ainda precisam de evidência.

**B. Escopo**

x_2 cabe no aval literal quanto ao encerramento da c73 e à migração da decisão da pausa. O toque restrito no motor tem autorização expressa em x_1, conforme `CLAUDE.md:119`. Preservar a autoridade do cálculo financeiro do par (`app/core/juizes.py:1221`).

**C. Lei viva**

Há uma condição pendente: LACO-MEDE-IMPACTO exige medir colaboradores e minutos por competência antes da decisão, com estratificação por causa (`app/docs/CORTES.md:706`, `:713`). x_2 prevê sondas, mas seu resultado está [nao verificado]. O número pode mudar a decisão: abaixo de 10 colaboradores e sem dinheiro exportado errado, aplica-se a saída por lista ou aviso.

**D. PRONTO**

Verificável mediante casos RED/verde pela regra, propriedades fixas, mapa antes/depois demonstrando zero derivação própria e uma leitura, DIFF das três competências classificado por dono e integridade do gravado exportado (`CLAUDE.md:22`, `:38`; `app/ponto/services/diff_frota.py:45`; `app/docs/LEIS.md:124`, `:160`). Execução pendente [nao verificado].

perguntas de lei: 0

## 18/12 16:18 · sessao 87c67917bdfc · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: bloqueia 4 | fila 6 | proximo: corrigir os produtores do recorte e selar o POST depois da troca dos seletores | onde: app/templates/base.html:259

## 1. PRONTO

O caso específico do aval, empresa visível e competência 11/2026, está corrigido no atalho da tela anterior do Fechamento. O trio chega aos seletores de Exportar e Folha. `app/templates/ponto/fechamento.html:87` `app/folha/views.py:88-124,490`

**BLOQUEIA 1 — O Fechamento oficial ainda perde o recorte.**

O item Fechamento da navbar abre `folha:retrato_folha`. O Retrato possui empresa e competência próprias, mas seu template não preenche `menu_folha_recorte`.

Contraexemplo: selecionar J.A em 11/2026 no Retrato e clicar Gestão → Folha/Exportação. O destino recebe uma URL sem parâmetros e abre empresa vazia, 12/2026. É o mesmo defeito descrito no aval, por outra porta existente. `app/templates/base.html:153,259` `app/templates/folha/retrato_folha.html:1,39-48` `app/folha/views.py:93-105`

**BLOQUEIA 2 — Atalho e menu discordam depois da troca da empresa.**

Contraexemplo: abrir Fechamento em E, trocar o seletor para F sem clicar Filtrar.

- Gestão → Folha/Exportação leva F. `app/templates/ponto/fechamento.html:296-303`
- Folha / Exportar continua levando E. `app/templates/ponto/fechamento.html:87`
- A tabela continua sendo a consulta realizada para E. `app/ponto/views.py:1136,1174`

O teste novo certifica apenas a primeira saída desse estado divergente. `app/folha/tests/test_fechamento_para_folha.py:148-165`

**BLOQUEIA 3 — Fechamento produz competências que Folha substitui silenciosamente.**

Contraexemplo: estando em 01/2024, usar a seta anterior para 12/2023 e abrir Exportar em dezembro de 2026. O destino mantém a empresa e substitui o ano por 2026. O Fechamento aceita 2023, enquanto Folha limita os anos selecionáveis a 2024–2027. `app/ponto/views.py:1129-1153` `app/templates/ponto/fechamento.html:37-45,87` `app/folha/views.py:99-105`

### Volta

Com o recorte original, o envelope transporta empresa, mês e ano corretamente. A volta utiliza os filtros empacotados. `app/templates/folha/index.html:18-24,44-57` `app/core/respostas.py:99-120`

**FILA 1 — Recortes parciais e navegação dentro do Fechamento.**

- Fechamento em Todas as empresas, 11/2026, perde também o mês ao chegar à Folha. A chegada sem empresa válida descarta mês e ano. `app/folha/views.py:96-105`
- Filtrar no Fechamento descarta o envelope de origem. As setas de competência preservam o envelope anterior, de modo que Voltar retorna ao recorte original. `app/templates/ponto/fechamento.html:37-59`

A ocorrência desses casos em produção permanece [nao verificado].

## 2. SEMÂNTICA

| Etapa | Escritor ou leitor |
|---|---|
| Chegada | `_seletores_folha` resolve o GET. `app/folha/views.py:88-113` |
| Formulário | Os templates selecionam os valores resolvidos. `app/templates/folha/index.html:93-128` `app/templates/folha/exportar.html:26-47` |
| Prévia | HTMX transmite os campos e `preview_exportacao` consulta o trio recebido. `app/folha/views.py:341-360` |
| POST | A prévia escreve campos ocultos com o trio consultado. Folha possui também formulário próprio. `app/folha/views.py:465-471` `app/templates/folha/index.html:86-128` |
| TXT | `gerar_dominio_txt` lê o POST, resolve empresa, recalcula e monta as linhas para aquela competência. `app/folha/views.py:133-145,204-209,257-260` |

A competência é identificada pelo mês em que termina a janela de apuração. Com corte 21, competência 11 corresponde a 21/10–20/11. O mês civil é usado como default dos seletores de Folha. `app/ponto/janelas.py:22-46,66-76` `app/folha/views.py:99-105`

**BLOQUEIA 4 — A prévia pode conservar um POST de outro recorte.**

Contraexemplo: abrir Exportar em E, 11/2026, aguardar uma prévia elegível, trocar para F e clicar no botão de geração enquanto a nova prévia está pendente. O formulário antigo ainda contém E. O servidor recebe E e pode gerar para E se a porta autorizar. `app/templates/folha/exportar.html:26-54` `app/folha/views.py:133-162,465-471`

Há outra interferência no mesmo fluxo. Os seletores globais por `name` em Exportar incluem também os campos ocultos da prévia anterior. Uma segunda troca durante a atualização pode transmitir valores duplicados, inclusive valores antigos. `app/templates/folha/exportar.html:26,36,44,52` `app/folha/views.py:468-470` `app/core/tests/vendor/htmx-1.9.10.min.js:1`

A geração efetiva de TXT errado em produção está [nao verificado].

## 3. VISIBILIDADE

Na chegada às duas telas:

| Entrada | Resultado |
|---|---|
| Usuário sem a ação exigida | Redirecionamento ao dashboard |
| Empresa inexistente, inativa, diagnóstico ou ID textual | Empresa vazia e competência civil |
| Empresa válida, mês 0 ou 13 | Mês civil |
| Empresa válida, ano absurdo | Ano civil |
| Somente empresa válida | Mês e ano civis |
| Somente mês e ano | Empresa vazia e competência civil |

`app/folha/views.py:88-124,480-492` `app/core/sanitiza.py:11-35` `app/colaboradores/queries.py:78-88`

**FILA 2 — As portas diretas possuem validações diferentes da chegada.**

Contraexemplo: chamar diretamente a prévia com uma empresa de diagnóstico e mês 13. A empresa é consultada pelo gerente de objetos geral e o mês é convertido sem validação de faixa. A construção posterior da janela pode levantar erro. O TXT valida mês e ano, mas também resolve empresa pelo gerente geral. `app/folha/views.py:133-145,341-360` `app/ponto/janelas.py:22-33`

`empresas_visiveis` implementa visibilidade de dropdown. A autorização de tela é por ação RBAC. `app/colaboradores/queries.py:78-88` `app/colaboradores/mixins.py:322-331`

O isolamento entre clientes está configurado por schema no SaaS. Vazamento efetivo entre clientes [nao verificado]. `app/config/settings/saas.py:34-53,68,83-95`

## 4. CHEGADA SEM RECORTE

A entrada comum pelo menu de outra tela conserva o comportamento civil da main e deixa a empresa vazia. O disparo `load` da prévia depende da empresa selecionada. `app/folha/views.py:93-105` `app/templates/base.html:259` `app/templates/folha/index.html:95` `app/templates/folha/exportar.html:26`

**FILA 3 — Custo da prévia automática.**

A chegada com recorte válido passa a executar `dias_que_seguram`, que consulta e classifica o universo da competência. Existe trabalho por colaborador retido. O custo real dessa abertura para J.A está [nao verificado]. `app/folha/views.py:359-360` `app/folha/fora_da_folha.py:129-177`

A geração e o registro do TXT permanecem na porta POST. A prévia consulta o estado da porta. `app/folha/views.py:127-162,289-303,395-397` `app/folha/porta_export.py:1420-1455`

## 5. CASCAS

`base.html` é a casca administrativa. `base_app.html` possui árvore própria, selecionada pelo processador de contexto nas telas que utilizam `base_tpl`. As telas examinadas estendem diretamente `base.html`. `app/core/context_processors.py:195-210` `app/templates/base_app.html:84-95` `app/templates/folha/index.html:1` `app/templates/folha/exportar.html:1` `app/templates/ponto/fechamento.html:1`

O bloco novo é vazio por padrão. A alteração comum às demais telas administrativas é o ID do link. `app/templates/base.html:259`

- **Duas trocas consecutivas:** o manipulador reconstrói a query inteira a cada evento `change`. `app/templates/ponto/fechamento.html:296-303`
- **HTMX:** o Fechamento usa navegação comum para a página inteira e HTMX para carregar lotes de linhas. A execução após inserção integral por HTMX está [nao verificado]. `app/templates/ponto/fechamento.html:37-59,280`
- **Voltar do navegador:** o PWA possui recarga no `pageshow` quando restaurado pelo bfcache. A preservação do recorte em navegador real está [nao verificado]. `app/static/pwa.js:431`

## 6. SELO

O anexo x_3 registra controle com 27 testes verdes, RED na base e quatro mutantes mortos. `x_3_red_mutantes.txt:1-6` [nao verificado]

Há mordida comportamental na seleção, nos parâmetros HTMX efetivos e no envelope, mediante comparação de valores estruturados. `app/folha/tests/test_fechamento_para_folha.py:42-55,77-94` `app/core/tests/test_setas_voltar_origem.py:113-120`

**FILA 4 — Fixture sem produtor vivo e setas órfãs.**

Os testes de volta pela prévia e pelo Raio-X fabricam o motivo `nao_aprovado`. O juiz vivo `classificar_export` deixou de utilizar a aprovação como condição de entrada no TXT. Seus motivos publicados não incluem `nao_aprovado`. `app/folha/tests/test_volta_do_fechamento.py:187-194` `app/folha/export.py:879-892,968-1001,1088-1145`

Consequentemente, as duas setas condicionadas a esse motivo são órfãs do produtor vivo. O teste prova uma volta possível sob mock. `app/folha/views.py:405-414,738-744`

**FILA 5 — Cobertura do selo insuficiente para a sequência real.**

A sonda cancela a requisição HTMX, consulta a prévia separadamente e inspeciona o formulário do fragmento. Não executa o POST no DOM depois da troca dos seletores. `app/folha/tests/test_fechamento_para_folha.py:77-94`

Também cria uma preferência com chave artificial `teste`, enquanto o Retrato utiliza `retrato_folha_empresa`. `app/folha/tests/test_fechamento_para_folha.py:66,96-99` `app/folha/views_retrato.py:59,155-159`

As empresas da fixture são representáveis pelo modelo. A existência do universo elegível fabricado para J.A em 11/2026 permanece [nao verificado]. `app/colaboradores/models.py:40-46` `app/folha/tests/test_fechamento_para_folha.py:23-26,89`

## 7. CLASSES

**FILA 6 — Competência civil e relógio fora do juiz.**

A chegada consolidou os dois seletores em `_seletores_folha`. Entretanto, para recorte parcial, continua derivando competência a partir de `timezone.now().month/year`. A pendência do juiz foi deslocada para esse endereço. `app/folha/views.py:88-105` `app/core/juizes.py:757,837`

Contraexemplo: em 25/12/2026, empresa com corte 21 e GET contendo somente empresa. Folha seleciona 12/2026, embora `janela_atual` responda 01/2027. `app/ponto/janelas.py:36-46,72-76`

Existe ainda o relógio independente da classificação da prévia, expressamente registrado como resíduo anterior. `app/folha/fora_da_folha.py:140-144` `app/folha/export.py:1439`

| Classe histórica | Resultado |
|---|---|
| Segundo juiz do seletor | Chegadas consolidadas. Fila 6 para o default. `app/folha/views.py:88-124,490` |
| Derivação paralela | Bloqueia 2 e 3. `app/templates/ponto/fechamento.html:87,296-303` `app/folha/views.py:99-105` |
| Relógio fora da borda | Fila 6. `app/folha/export.py:1439` |
| Selo sem mordida | Mordida nos quatro mutantes, com lacunas nas filas 4 e 5. `x_3_red_mutantes.txt:1-6` |
| Campo com dois significados | Bloqueia 4 e fila 6. `app/folha/views.py:99-105,468-470` |
| Órfão deixado pela volta | Fila 4. `app/folha/views.py:405-414,738-744` |
| Comentário que ficou falso | A promessa de aprovação exibida nas setas antigas perdeu seu produtor. Fila 4. `app/folha/export.py:879-892` `app/folha/views.py:411-414,744` |

**Veredito:** o clique direto da tela anterior está curado, mas a preservação do recorte ainda falha por caminhos existentes da interface. `app/templates/ponto/fechamento.html:87,296-303` `app/templates/base.html:153,259`

A execução independente dos testes, a identidade Git da cópia e os efeitos reais em produção permanecem [nao verificado]. [nao verificado]

## 18/12 16:17 · sessao 1523617a5c69 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | proximo: retirar o ramo sem pergunta pela L-111 | onde: app/chamados/services/materializacao.py:453

## 1. Chamadores de produção

**Zero chamadores sem pergunta identificados na árvore.** Os três chamadores encontrados passam `pergunta=p`.

- `par_do_intervalo` — `app/chamados/services/materializacao.py:236`.
- `estado_aplicacao_pergunta` — `app/chamados/services/materializacao.py:1032`.
- `_materializar_resposta_hora` — `app/chamados/services/materializacao.py:1607`.

O reexport em `app/chamados/models.py:5589` tem chamadas diretas nos testes de `app/ponto/tests/test_plantio_adapter.py:45-65`.

O censo incluiu commands, scripts e referências parciais ao nome. O carregador dinâmico de intenções tampouco declara essa função entre seus alvos (`app/core/intake.py:34-122`, `:482-494`). Chamadas externas à árvore ou por nomes construídos dinamicamente [nao verificado].

## 2. Destino pela lei viva

**DECIDIDO PELA LEI L-111: retirar o ramo órfão, com lápide, tornando `pergunta` obrigatória.** `app/docs/LEIS.md:139`.

| Lei candidata | Aplicação ao caso |
|---|---|
| **L-111** — `app/docs/LEIS.md:139` | Determina apagar o sítio sem chamador de produção, seus testes exclusivos e seu pendente. |
| `app/docs/BACKLOG.md:1080` e `:2711` | Confirmam expressamente a aplicação da L-111 a **ramos** órfãos dentro de funções vivas. |
| **TRAVA-E-SITIO-1911** — `app/docs/CORTES.md:599` | Prescreve o dia civil para plantio sem pergunta enquanto esse caminho existir. A existência do caminho órfão é regida pela L-111. A exigência dos selos O261 e O317 continua aplicável. |
| **LEIS-AGRUPA-87-0612-1900** — `app/docs/CORTES.md:690` | O item 2 manda recusar com `DATA_EM_DISPUTA` quando faltam célula e dia forte. Seu escopo são os 14 sítios C.1, registrados como pousados em `app/docs/BACKLOG.md:1928`. |
| **DIA-DA-BATIDA-DIVIDA-A-ZERO-1812-1410** | Literal específico [nao verificado]. O corte de 16/12 determina que a catraca `DIVIDA_DIA_DA_BATIDA` só desça (`app/docs/BACKLOG.md:3370`). |

A migração para `ponto/turnos.py` conservaria um caminho sem consumidor de produção. A L-111 determina sua retirada. Os chamadores vivos já selecionam a célula da pergunta ou seu dia forte (`app/chamados/services/materializacao.py:455-461`, `:643-662`).

## 3. Testes [nao verificado]

### Cobertura exclusiva do comportamento civil extinto

- `test_MEDIDA_noturno_a_chave_civil_nao_e_observavel_o_propositor_abstem` — medida histórica da chave civil, `app/chamados/tests/test_bug_par_projetado.py:1357`.
- As duas asserções sem pergunta de `test_5644_celula_dona_furo_21_plantio_22` — `app/chamados/tests/test_bug_par_sem_banco.py:77-78`. As demais asserções desse teste continuam necessárias.

### Testes sem pergunta atualmente, cujo comportamento deve ser preservado com pergunta [nao verificado]

| Arquivo:linha | Teste | [nao verificado]
|---|---|
| `app/chamados/tests/test_o261_vespera_nao_absolve.py:76` | `test_RED_vespera_em_furo_NAO_absolve_plantio_de_hoje` |
| Mesmo arquivo `:85` | `test_MORDE_furo_do_PROPRIO_dia_segue_absolvendo` |
| `app/ponto/tests/test_plantio_adapter.py:44` | `test_caso_32_vizinha_mentirosa_libera` |
| Mesmo arquivo `:52` | `test_par_real_recusa` |
| Mesmo arquivo `:61` | `test_sem_escala_recusa` |
| `app/chamados/tests/test_hx_plantio_celula.py:33` | `test_plantio_ocupa_o_slot_em_furo` |
| Mesmo arquivo `:36` | `test_nao_toca_batida` |
| `app/chamados/tests/test_f1c4_3_emissores.py:100` | `test_RED_materializacao_limbo_furo_absolve_o_plantio` |
| Mesmo arquivo `:103` | `test_materializacao_folga_nao_absolve` |
| Mesmo arquivo `:106` | `test_MORDE_materializacao_dia_de_trabalho_absolve` |
| Mesmo arquivo `:109` | `test_RED_materializacao_ausencia_lavrada_com_trabalha_true_nao_absolve` |
| `app/chamados/tests/test_o261_paridade_respeita_a_lampada.py:148` | `test_a_fixture_muda_SO_a_lampada` |

Esses testes protegem regras executadas também com pergunta. A adaptação deve conservar as asserções e os dados das fixtures, conforme `app/chamados/services/materializacao.py:463-483` e `app/docs/CORTES.md:599`.

### Selos que já exercitam o caminho com pergunta

| Arquivo:linha | Teste | [nao verificado]
|---|---|
| `app/chamados/tests/test_bug_par_sem_banco.py:42` | `test_5644_celula_dona_furo_21_plantio_22` |
| Mesmo arquivo `:83` | `test_5644_eixo_do_turno_pela_data_real_nao_pela_hora` |
| `app/chamados/tests/test_bug_par_volta.py:437` | `test_5644_plantio_real_par_completa_celula_21` |
| `app/chamados/tests/test_dia_batida_c1.py:364` | `test_furo_le_o_dia_forte_do_chamado_sem_celula_na_pergunta` |
| `app/chamados/tests/test_o261_paridade_respeita_a_lampada.py:174` | `test_RED_lampada_APAGADA_nao_ganha_a_via_que_ABSOLVE` |
| Mesmo arquivo `:183` | `test_MORDE_lampada_ACESA_segue_absolvendo_como_hoje` |
| Mesmo arquivo `:192` | `test_MORDE_lampada_NONE_tambem_nao_absolve` |
| `app/chamados/tests/test_o317_passivo_pela_porta.py:376` | `test_a_RECUSA_DA_UNIDADE_conta_como_recusa_e_nunca_como_plantio` |

O mutante `dia_civil` precisa ser readequado para continuar mordendo a escolha indevida da célula civil. Seu alvo textual desaparece com o ramo (`app/chamados/tests/bug_par_mutantes.py:29-30`).

## 4. Ocorrência 2, classe P

**A expressão permanece. Seu ordinal muda de 2 para 1.**

- `loc.date() - cel.data` projeta o instante no eixo da célula já escolhida (`app/chamados/services/materializacao.py:475-482`).
- O selo distingue essa projeção P do julgamento J (`app/ponto/tests/test_contract_no_batida_date.py:182-183`).
- Ao retirar J, deve-se renumerar P pelo ordinal AST. A dívida baixa uma ocorrência, pois somente J integra `DIVIDA_DIA_DA_BATIDA` (`app/ponto/tests/test_contract_no_batida_date.py:125-128`, `:422`).
- A catraca B1 também deve passar de duas ocorrências para uma (`app/core/tests/test_medida_turno_do_par.py:268`).

Resultado dos testes após a retirada [nao verificado]. Leitura exclusivamente estática. [nao verificado]

## 18/12 16:16 · sessao 8ae5566f1489 · - · - · origem=Ronald (tmux)

**Testes que chamam exclusivamente sem pergunta:** [nao verificado]

- `test_o261_vespera_nao_absolve.py:76` — `test_RED_vespera_em_furo_NAO_absolve_plantio_de_hoje`; :85 — `test_MORDE_furo_do_PROPRIO_dia_segue_absolvendo`. Ambos devem preservar a regra da célula própria, exercitada com pergunta.
- `app/chamados/tests/test_bug_par_projetado.py:1357` — `test_MEDIDA_noturno_a_chave_civil_nao_e_observavel_o_propositor_abstem`. Medida específica da antiga chave civil.
- `app/ponto/tests/test_plantio_adapter.py:44` — `test_caso_32_vizinha_mentirosa_libera`; :52 — `test_par_real_recusa`; :61 — `test_sem_escala_recusa`. Comportamentos comuns a preservar.
- `app/chamados/tests/test_hx_plantio_celula.py:33` — `test_plantio_ocupa_o_slot_em_furo`; :36 — `test_nao_toca_batida`. Preservam leitura da ata e ausência de consultas a batidas.
- `app/chamados/tests/test_f1c4_3_emissores.py:100` — `test_RED_materializacao_limbo_furo_absolve_o_plantio`; :103 — `test_materializacao_folga_nao_absolve`; :106 — `test_MORDE_materializacao_dia_de_trabalho_absolve`; :109 — `test_RED_materializacao_ausencia_lavrada_com_trabalha_true_nao_absolve`. Preservam o juiz de dia sem trabalho.
- `app/chamados/tests/test_o261_paridade_respeita_a_lampada.py:148` — `test_a_fixture_muda_SO_a_lampada`. A chamada direta de :159 deve exercitar o caminho com pergunta.

**Testes com pergunta:** [nao verificado]

- `app/chamados/tests/test_bug_par_sem_banco.py:42` — `test_5644_celula_dona_furo_21_plantio_22`. Preserva FK soberana, fallback e precedência da FK. Somente :77-78 exigem especificamente o ramo civil sem pergunta.
- `app/chamados/tests/test_bug_par_sem_banco.py:83` — `test_5644_eixo_do_turno_pela_data_real_nao_pela_hora`.
- `app/chamados/tests/test_bug_par_volta.py:437` — `test_5644_plantio_real_par_completa_celula_21`.
- `app/chamados/tests/test_dia_batida_c1.py:364` — `test_furo_le_o_dia_forte_do_chamado_sem_celula_na_pergunta`.
- `app/chamados/tests/test_o261_paridade_respeita_a_lampada.py:174`, :183 e :192 — controles de lâmpada apagada, acesa e `None`.
- `app/chamados/tests/test_o317_passivo_pela_porta.py:376` — `test_a_RECUSA_DA_UNIDADE_conta_como_recusa_e_nunca_como_plantio`.

**Ocorrência P:** permanece semanticamente intacta. É a projeção sobre o eixo da célula previamente escolhida (`app/chamados/services/materializacao.py:475-482`, `app/ponto/propositor.py:87-91`). Seu ordinal muda de 2 para 1 após a retirada de J, conforme a contagem AST em `app/ponto/tests/test_contract_no_batida_date.py:125-128` e o registro de :182-183. O contador B1 também passa de duas para uma ocorrência (`app/core/tests/test_medida_turno_do_par.py:268`).

O mutante `dia_civil` precisaria acompanhar a retirada do ramo textual; os mutantes `eixo_civil` e `eixo_pela_hora` continuam pertinentes (`app/chamados/tests/bug_par_mutantes.py:29-30`, :127-132).

## 18/12 16:16 · sessao ca10b7ed2376 · - · - · origem=Ronald (tmux)

**DECIDIDO PELA LEI L-111: retirar o ramo sem pergunta**, condicionada à comprovação de zero chamador de produção. A aplicação da L-111 a ramos órfãos também está documentada em `app/docs/BACKLOG.md:1080` e `:2711`.

- `app/docs/LEIS.md:139` e `app/docs/CORTES.md:417` determinam a retirada do sítio órfão, com lápide, testes exclusivos e baixa da dívida.
- `app/docs/CORTES.md:599` preserva expressamente o dia civil para plantios sem pergunta. Essa regra descreve o comportamento do caminho existente. Sua retirada por ausência de chamadores segue a L-111.
- `app/docs/CORTES.md:690` determina recusa `DATA_EM_DISPUTA` sem célula nem dia forte. Seu escopo são os 14 sítios C.1, registrados como pousados em `app/docs/BACKLOG.md:1928`.
- `app/docs/CORTES.md:445` e `:599` preservam a proibição de absolvição genérica pela véspera, inclusive para chamadas com pergunta.
- `app/docs/BACKLOG.md:3370` determina que a catraca somente desça. O texto específico `DIA-DA-BATIDA-DIVIDA-A-ZERO-1812-1410` está [nao verificado].

`CLAUDE.md:206–221` autoriza decidir pela lei viva, enquanto `CLAUDE.md:168` determina retirar órfãos deixados pela volta no mesmo commit. [nao verificado]

## 18/12 16:15 · sessao 5163b39c8867 · - · - · origem=Ronald (tmux)

Na árvore pesquisada, existem três chamadas de produção, todas passando `pergunta=p`.

- `par_do_intervalo` — `app/chamados/services/materializacao.py:236`.
- `estado_aplicacao_pergunta` — `app/chamados/services/materializacao.py:1032`.
- `_materializar_resposta_hora` — `app/chamados/services/materializacao.py:1607`.

O reexport de compatibilidade em `app/chamados/models.py:5587-5589` tem chamadas diretas nos testes `app/ponto/tests/test_plantio_adapter.py:45-65`.

A busca incluiu commands, scripts, referências parciais ao nome e mecanismos de importação dinâmica. O carregador em `app/core/intake.py:482-494` resolve os caminhos declarados na tabela de intenções, cujos alvos não incluem esse helper (`app/core/intake.py:34-122`).

Chamadas externas à árvore ou com nomes construídos dinamicamente [nao verificado].

## 18/12 16:09 · sessao 03200a34e235 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

F6 construída na cópia autorizada.

- Sítio 08 usa o dia da jornada julgado por PK. [limbo_folgas.py:19](chamados/services/limbo_folgas.py:19)
- Sítios 09 e 10 usam os limites civis por instantes locais. [limbo_folgas.py:137](chamados/services/limbo_folgas.py:137)
- Catraca medida por AST com **39 → 36 J**, zero ocorrências sem registro. [r.md:56](r.md:56)
- Nove testes escritos, cobrindo R1–R8, e sete mutantes com diffs aplicáveis. [r.md:13](r.md:13) [nao verificado]

**Ressalva D4.** Retirei também as duas chaves P obsoletas da carga do sítio 08. A autorização específica dessa retirada está [nao verificado]. [r.md:59](r.md:59)

**Entrega** — [r.md](r.md), com resultados esperados, consumidores, custo em consultas e mutantes.

Certificação Django, RED-CERTO, suite e morte dos mutantes [nao verificado]. [nao verificado]

## 18/12 16:00 · sessao 18fee7c18878 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

F5 construída nos sítios 20, 22 e 23. A dívida registrada baixou de **39 para 36 sítios J** (`app/ponto/tests/test_contract_no_batida_date.py:422`).

O [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-154902/app/r.md) contém os nove casos de teste, o achado D4, a estimativa de consultas e os seis mutantes: [nao verificado]

- `f5_*_civil` restaura o piso pela data civil.
- `f5_*_crua` restaura a seleção da primeira marca pelo universo cru.

Os seis diffs passaram na verificação de aplicabilidade com `git apply --check` (`r.md:76-187`).

Execução dos REDs, mutantes e suíte [nao verificado]. A certificação fica com o Code e o opus verificador. [nao verificado]

## 18/12 15:59 · sessao 3d1fada46b48 · MOTOR-LE-O-TURNO · construtor · origem=Code

**RESUMO: achado.** Cura construída e casos V1/V2 adicionados. [Relatório r.md](/home/ronald/wt-codex-motor-le-o-turno-154901/app/r.md:1).

- Leitura civil restaurada, com exceção restrita à classe autorizada. `app/ponto/turnos.py:1445`
- N1–N9 preservados pela leitura estática. Execução [nao verificado].
- V3 incompatível com N7, pois 480 min cabem no teto de 732 min. `app/ponto/tests/test_teto_vira_aviso.py:131`

Os quatro mutantes constam do relatório em diffs aplicáveis.

- `n1d_dia_da_jornada_no_teto` restaura a regressão civil.
- `n1d_sem_classe` retira a guarda da classe.
- `n1d_sem_l084` retira a L-084 da exceção.
- `n1d_sem_26h` retira o limite de 26 horas.

Sintaxe e `git apply --check` conferidos. RED executado, morte dos mutantes, atualização das catracas e PRONTO financeiro [nao verificado].

## 18/12 15:55 · sessao 1b4085ecd3d6 · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

Cura entregue nos três arquivos de teste, com o relato completo em [r.md](./r.md).

- As negativas do DP verificam a rota inteira.
- O editor e a col476 exigem os cinco parâmetros por igualdade exata, independentemente da ordem.

Os três mutantes estão documentados em `r.md:28-83` e passaram pela checagem de aplicabilidade com `git apply --check`.

A view já consome `ec` e `posto` (`app/escala/views_plano_folgas.py:44-57`).

**Certificação dos cinco verdes e morte dos mutantes:** [nao verificado]. Django não foi executado.

## 18/12 15:36 · sessao aeba72bdb707 · ORFAS-VOLTOU · censo · origem=Code

RESUMO: bloqueia 1 | proximo: rodar a sonda do complemento antes do construtor da fatia 2 | onde: app/chamados/reconciliador.py:1842

## 1. Universo

O contador do vigia exige simultaneamente quatro condições de `PerguntaDisputa`.

- Destino nulo.
- Disputa aberta.
- Materialização nula.
- Motivo pertencente a `MOTIVOS_DO_DIA_SEM_FECHAR`.

A definição está em `app/chamados/reconciliador.py:1842-1863`. O contador efetivamente publicado utiliza essa função em `app/chamados/management/commands/reconciliar_chamados.py:113-114`.

O complemento deve ser partido pela seguinte precedência, escolhida para que cada pergunta entre exatamente uma vez.

| Classe de exclusão | Pode conter pergunta ainda exigível? | Fundamento |
|---|---|---|
| Disputa fechada | Sim | O fio administrativo admite perguntas vivas de disputas fechadas. `app/chamados/services/fio.py:323-345` |
| Materializada | Sim | A resposta pode vencer o carimbo e o juiz pode reconhecer materialização sem lastro. `app/chamados/juizes.py:1656-1732` |
| Destino vivo | Sim | A existência do destino não garante formulário de validação. `app/chamados/services/fio.py:405-445` |
| Destino terminal | Sim | C6 pode conservar a pergunta viva, embora a consulta de formulários exclua chamados terminais. `app/chamados/juizes.py:1633-1732`, `app/chamados/services/fio.py:415-417` |
| Motivo fora do conjunto | Sim | O conjunto reatável contém somente quatro motivos. A publicação no app lê C6 e a resposta. `app/chamados/models.py:4659`, `app/chamados/services/pergunta_no_app.py:48-80,107-119` |

**Nenhuma dessas cinco classes constitui, por si, encerramento da pergunta.** Quem resolve a vitalidade é C6, que reconhece validação, vias terminais, concordância com a luz e materialização efetiva. C7 ainda protege respostas sem veredito. `app/chamados/juizes.py:1633-1732`, `app/chamados/models.py:2082-2146`.

A tranca é reversível e deve aparecer como classe própria, inclusive quando a competência ainda não foi entregue. `app/chamados/juizes.py:1130-1142`.

O dado fornecido mede 4.762 perguntas **dentro** do contador. A quantidade de falsos negativos no complemento permanece [nao verificado].

## 2. Sonda

A sonda conserva o contador oficial, mede todo o seu complemento e usa `q_vivas()` como pré-filtro de contenção do C6. Preserva também as perguntas sem carimbo que ainda podem estar trancadas ou sem veredito. `app/chamados/models.py:2082-2146,4231-4280`.

Há uma adaptação necessária para conversas. Elas possuem data civil de emissão, mas nenhum dia de turno. Para respondidas desse grupo, a sonda consulta diretamente o leitor do cartão e a mesma guarda do formulário utilizada por `alvos_disponiveis_no_fio`. `app/chamados/juizes.py:351`, `app/chamados/services/fio.py:380-445,448-602`.

```python
# ORFAS-VOLTOU — complemento do contador.
# Django shell, SELECT, PostgreSQL READ ONLY.
# Derivada de x_1. Nenhum identificador ou texto na saida.

from collections import defaultdict
from itertools import groupby
import logging

from django.db import connection, transaction
from django.db.models import Exists, OuterRef, Q
from django.utils import timezone

from chamados import reconciliador as R
from chamados import juizes as J
from chamados.catalogo.motor import VIVOS, TERMINAIS
from chamados.models import (
    DisputaSupervisao as DS,
    PerguntaDisputa as PD,
    DecisaoPergunta as DP,
    MOTIVOS_DO_DIA_SEM_FECHAR,
)
from chamados.services.pergunta_no_app import consulta_do_app
from chamados.services.fio import (
    chamado_que_lista,
    alvos_disponiveis_no_fio,
    montar_chamados_fio,
    pode_validar_pergunta_no_fio,
)
from chamados.services.apresentacao_resposta import RespostaParaTela
from chamados.services.tarefa_do_dia import (
    carga_da_tarefa,
    tarefa_do_dia,
    porta_da_tarefa,
)
from chamados.services.carga_pergunta_viva import carga_da_vida
from chamados.services.vigia_fio import (
    ListaDoAdmin,
    dono_fora_do_fio,
    competencia_do_dia_entregue,
)
from core.observ import engolidos
from escala.models import CelulaDia


class FalhaInternaDeLeitura(Exception):
    pass


def executar():
    agora = timezone.now()
    hoje = timezone.localdate(agora)
    lista = ListaDoAdmin(hoje, agora=agora)
    memo_comp = {}

    identidades = {}
    causas = {}
    vigia_ids = set()
    fora_ids = set()
    particao = {}
    medidas = defaultdict(set)

    def numeros(ids):
        pares = [identidades[pk] for pk in ids]
        return {
            "perguntas": len(ids),
            "colaboradores": len({cid for cid, _ in pares}),
            "dias": len({(cid, dia) for cid, dia in pares if dia}),
        }

    def conta(pk, estado, classe, detalhe=()):
        if pk in particao:
            raise RuntimeError("pergunta_repetida")
        chave = (causas[pk], estado, classe, detalhe)
        particao[pk] = chave
        medidas[chave].add(pk)

    def causa_exclusao(destino, status, fechada, materializada, motivo):
        # Particao do complemento; nao julga vitalidade.
        if fechada is not None:
            return "disputa_fechada"
        if materializada is not None:
            return "materializada"
        if destino is not None:
            if status in VIVOS:
                return "destino_vivo"
            if status in TERMINAIS:
                return "destino_terminal"
            return "destino_status_desconhecido"
        if motivo not in MOTIVOS_DO_DIA_SEM_FECHAR:
            return "motivo_fora"
        raise RuntimeError("complemento_inconsistente")

    # Autoridade do contador, sem reproduzir seu filtro.
    # app/chamados/reconciliador.py:1842-1863
    base = PD.objects.annotate(
        no_vigia=Exists(
            R.perguntas_orfas_reatavies(
                OuterRef("disputa__colaborador_id")
            ).filter(pk=OuterRef("pk"))
        )
    ).order_by()

    # Leitura leve de todo o acervo para conferir a particao.
    linhas = base.values_list(
        "pk",
        "disputa__colaborador_id",
        "data_evento",
        "chamado_destino_id",
        "chamado_destino__status_local",
        "disputa__fechada_em",
        "materializada_em",
        "motivo",
        "no_vigia",
    )

    for linha in linhas.iterator(chunk_size=2000):
        pk, cid, dia, dest, status, fechada, mat, motivo, no_vigia = linha
        identidades[pk] = (cid, dia)

        if no_vigia:
            vigia_ids.add(pk)
        else:
            fora_ids.add(pk)
            causas[pk] = causa_exclusao(
                dest, status, fechada, mat, motivo
            )

    # Face SQL oficial, mais o estoque sem veredito materializado
    # e sem validacao vigente.
    # app/chamados/models.py:2082-2146,4225-4280
    candidatas = (
        base.filter(no_vigia=False)
        .filter(
            PD.q_vivas()
            | (
                Q(materializada_em__isnull=True)
                & PD.q_nao_validada_pelo_ato()
            )
        )
        .select_related(
            "disputa__colaborador__empresa",
            "disputa__chamado",
            "chamado_destino",
            "celula",
        )
        .prefetch_related("decisoes")
        .order_by("disputa__colaborador_id", "pk")
    )

    lidas = set()

    for cid, grupo in groupby(
        candidatas.iterator(chunk_size=512),
        key=lambda p: p.disputa.colaborador_id,
    ):
        ps = list(grupo)
        colab = ps[0].disputa.colaborador

        ps = list(J.um_colaborador_por_identidade(
            ps, {cid: colab}
        ))

        lidas.update(p.pk for p in ps)

        # Dia do turno pela autoridade; conversa nao tem turno.
        # app/chamados/juizes.py:351
        dia_por_pk = {
            p.pk: J._dia_de_turno_da_pergunta(p) for p in ps
        }

        fatos = [p for p in ps if dia_por_pk[p.pk] is not None]
        dias = sorted({dia_por_pk[p.pk] for p in fatos})

        carga = (
            carga_da_tarefa([colab], dias[0], dias[-1], agora)
            if dias else None
        )
        vida = carga_da_vida(carga, fatos) if dias else None

        ativos = []
        estados = {}
        respostas = {}

        # Tranca e C6 pelas autoridades, com alimentacao em lote.
        # app/chamados/juizes.py:974,1346,1633
        with J.tranca_da_consulta(ps):
            sem_veredito = {
                p.pk for p in DS.sem_veredito_entre(
                    ps, agora=agora
                )
            }

            for p in ps:
                lido = DP.composta(p)
                respostas[p.pk] = J.pergunta_respondida(lido)

                viva = J.pergunta_viva(
                    p,
                    agora=agora,
                    carga=vida if dia_por_pk[p.pk] else None,
                )

                if viva:
                    estado = "viva"
                elif p.pk in sem_veredito:
                    estado = "resposta_sem_veredito_C7"
                elif lido.validada_em is not None:
                    conta(p.pk, "validada", "encerrada_C6")
                    continue
                elif J.dia_da_pergunta_trancado(p):
                    estado = (
                        "trancada_sem_carimbo"
                        if lido.materializada_em is None
                        else "trancada_com_carimbo"
                    )
                else:
                    conta(p.pk, "morta", "encerrada_C6")
                    continue

                estados[p.pk] = (
                    estado,
                    "respondida" if respostas[p.pk] else "muda",
                )
                ativos.append(p)

        if not ativos:
            continue

        # Porta propria do colaborador: exatamente x_1.
        # app/chamados/services/pergunta_no_app.py:70-119
        app_ids = {
            p.pk for p in consulta_do_app(
                colab, agora=agora
            )["pendentes"]
        }

        # Porta propria do administrador: chave dia + pergunta.
        # app/chamados/services/fio.py:405-445
        consultas = []

        for p in ativos:
            dia = dia_por_pk[p.pk]
            chamado_id = chamado_que_lista(p)

            if dia and chamado_id is not None and respostas[p.pk]:
                consultas.append((
                    (dia, p.pk),
                    {
                        "colab_id": cid,
                        "chamado_id": chamado_id,
                        "pergunta_id": p.pk,
                    },
                    "validar",
                ))

        formularios = alvos_disponiveis_no_fio(
            cid, consultas, agora=agora
        ) if consultas else {}

        validaveis = {
            chave[1]
            for chave, (_ch, tem_formulario) in formularios.items()
            if tem_formulario
        }

        # Conversa/legado sem dia de turno: a autoridade de alvos
        # exige uma data. Le o proprio cartao e o mesmo guarda
        # de formulario, sem fabricar uma data de fato.
        # app/chamados/services/fio.py:380-387,448-602
        sem_turno = {
            p.pk for p in ativos
            if dia_por_pk[p.pk] is None
            and respostas[p.pk]
            and estados[p.pk][0] == "viva"
        }

        if sem_turno:
            for ch in montar_chamados_fio(colab):
                if ch.status_local in TERMINAIS or not ch.disputa_obj:
                    continue
                for q in ch.perguntas_disputa:
                    if q.pk in sem_turno and pode_validar_pergunta_no_fio(
                        q, RespostaParaTela(q), q.estado_aplicacao
                    ):
                        validaveis.add(q.pk)

        residual = [
            p for p in ativos
            if p.pk not in app_ids and p.pk not in validaveis
        ]
        dias_residuais = {
            dia_por_pk[p.pk] for p in residual
            if dia_por_pk[p.pk] is not None
        }

        # DIA INTEIRO: todas as perguntas, inclusive as ja
        # validadas, materializadas e pertencentes ao vigia.
        # Inclui tambem as perguntas datadas sem FK de celula.
        # app/chamados/services/vigia_fio.py:252-279,616-620
        todas = defaultdict(dict)

        if dias_residuais:
            celulas = dict(CelulaDia.objects.filter(
                colaborador=colab, data__in=dias_residuais
            ).values_list("pk", "data"))

            qs = PD.objects.filter(
                Q(celula_id__in=celulas)
                | Q(
                    disputa__colaborador=colab,
                    data_evento__in=dias_residuais,
                    conversa=False,
                )
            ).select_related(
                "disputa", "celula", "chamado_destino"
            ).prefetch_related("decisoes")

            for q in J.um_colaborador_por_identidade(qs, {cid: colab}):
                dia_q = J._dia_de_turno_da_pergunta(q)
                if dia_q in dias_residuais:
                    todas[dia_q][q.pk] = q
                if q.celula_id in celulas:
                    todas[celulas[q.celula_id]][q.pk] = q

        por_dia = {}

        for dia in sorted(dias_residuais):
            pt = porta_da_tarefa(
                tarefa_do_dia(colab, dia, agora, carga=carga)
            ) or {}

            no_dia = lista.dia_na_lista(cid, dia.isoformat())

            balde, _papel = dono_fora_do_fio(
                colab,
                dia,
                list(todas[dia].values()),
                lista,
                com_papel=True,
            )

            if no_dia is None:
                raise FalhaInternaDeLeitura("lista_sem_resposta")

            if not no_dia[0]:
                dono = "fora_da_lista"
            elif no_dia[1] in ("BATIDA", "CADASTRO", "ESTRUTURA"):
                dono = no_dia[1]
            elif no_dia[1] is None:
                dono = "lista_sem_dono"
            else:
                dono = "lista_dono_desconhecido"

            por_dia[dia] = (
                pt.get("rota"),
                bool(pt.get("nao_sei")),
                dono,
                balde,
            )

        for p in ativos:
            pk = p.pk
            dia = dia_por_pk[pk]
            estado, resp = estados[pk]

            entregue = competencia_do_dia_entregue(
                dia, colab.empresa, memo_comp
            )
            comp = (
                "sem_dia" if entregue is None
                else "entregue" if entregue
                else "aberta"
            )

            if pk in app_ids or pk in validaveis:
                classe = (
                    "app_e_validacao"
                    if pk in app_ids and pk in validaveis
                    else "app" if pk in app_ids
                    else "validacao"
                )
                conta(pk, estado, classe, (comp, resp))
                continue

            if dia is None:
                conta(
                    pk, estado, "sem_porta_sem_dia_de_turno",
                    (comp, resp)
                )
                continue

            rota, nao_sei, dono, balde = por_dia[dia]

            # Rotulos das respostas das autoridades.
            # A rota do dia nao prova alcance da pergunta.
            if rota:
                classe = "sem_porta_propria_com_porta_do_dia"
            elif dono in ("BATIDA", "CADASTRO"):
                classe = "sem_porta_propria_dono_admin_na_lista"
            elif dono == "ESTRUTURA":
                classe = "sem_porta_propria_dono_sistema_na_lista"
            elif balde in ("aguarda_decisao_de_ausencia", "pauta_dp"):
                classe = "sem_porta_propria_outra_mesa"
            elif nao_sei or dono == "lista_dono_desconhecido":
                classe = "alcance_indeterminado"
            elif comp == "entregue":
                classe = "entregue_sem_dono_publicado"
            elif estado == "trancada_sem_carimbo":
                classe = "passivo_trancado_sem_dono"
            elif estado == "trancada_com_carimbo":
                classe = "trancada_carimbada_sem_dono"
            else:
                classe = "falso_negativo"

            conta(
                pk, estado, classe,
                (comp, resp, rota or "sem_rota", dono,
                 balde or "sem_balde"),
            )

    # Fora do pre-filtro oficial de vida e do estoque nao
    # materializado/nao validado. Encerramento de leitura.
    for pk in fora_ids - lidas:
        conta(pk, "fora_da_face_viva", "encerrada_C6")

    # Conferencia independente de disjuncao e cobertura.
    soma = sum(len(ids) for ids in medidas.values())
    if (
        set(particao) != fora_ids
        or soma != len(fora_ids)
        or vigia_ids.intersection(fora_ids)
        or len(vigia_ids) + len(fora_ids) != len(identidades)
    ):
        raise RuntimeError("particao_inconsistente")

    # Observacoes internas que as autoridades registraram
    # como falhas de leitura nao podem virar falsos negativos.
    if engolidos()["total"] != engolidos_antes:
        raise FalhaInternaDeLeitura("autoridade_registrou_falha")

    if connection.needs_rollback:
        raise FalhaInternaDeLeitura("transacao_marcada_para_rollback")

    for chave, ids in sorted(
        medidas.items(), key=lambda item: repr(item[0])
    ):
        print("PARTICAO", chave, numeros(ids))

    por_classe = defaultdict(set)
    por_causa = defaultdict(set)

    for pk, (causa, estado, classe, detalhe) in particao.items():
        por_classe[classe].add(pk)
        por_causa[causa].add(pk)

    for classe, ids in sorted(por_classe.items()):
        print("TOTAL_CLASSE", classe, numeros(ids))

    for causa, ids in sorted(por_causa.items()):
        print("TOTAL_CAUSA", causa, numeros(ids))

    print("RESULTADO_FALSO_NEGATIVO",
          numeros(por_classe["falso_negativo"]))

    print("RESULTADO_PASSIVO_TRANCADO_SEM_DONO",
          numeros(por_classe["passivo_trancado_sem_dono"]))

    print("UNIVERSO_COMPLEMENTO", numeros(fora_ids))
    print("CONTADOR_VIGIA", numeros(vigia_ids))
    print("INTERSECAO", numeros(fora_ids & vigia_ids))
    print("CONFERENCIA_PARTICAO_OK", numeros(set(particao)))
    print("TOTAL_ACERVO", numeros(set(identidades)))


nivel_anterior = logging.root.manager.disable
logging.disable(logging.CRITICAL)

try:
    engolidos_antes = engolidos()["total"]

    if connection.in_atomic_block:
        raise RuntimeError("transacao_externa_ativa")

    if connection.vendor != "postgresql":
        raise RuntimeError("conexao_nao_postgresql")

    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL "
                "REPEATABLE READ, READ ONLY"
            )
        executar()

except Exception as exc:
    print("ERRO", type(exc).__name__)

else:
    print("FIM")

finally:
    logging.disable(nivel_anterior)
```

**Volume estimado.** O acervo inteiro passa por uma leitura estreita. A carga completa concentra-se nas candidatas do juiz. Há uma consulta do app, um lote de formulários e uma carga da tarefa por colaborador candidato, com consultas administrativas residuais por dia distinto. A lista é carregada uma vez na rodada. `app/chamados/services/pergunta_no_app.py:48-80`, `app/chamados/services/fio.py:405-445`, `app/chamados/services/tarefa_do_dia.py:542-600`, `app/chamados/services/vigia_fio.py:166-248`.

Como referência de ordem de grandeza, houve 13.910 emissões em 30 dias numa medida histórica registrada em `app/docs/RELATO-ARQUIVO.md:45107`. O volume atual, a amplitude das janelas e o tempo de execução da nova sonda estão [nao verificado].

## 3. Como ler a saída

- **`RESULTADO_FALSO_NEGATIVO`** — pergunta viva ou resposta sem veredito, em competência aberta, sem porta própria, sem porta publicada do dia e sem dono reconhecido pelas autoridades da lista e das outras mesas. É o falso negativo confirmado pelo critério de alcance solicitado. `app/chamados/models.py:2082-2146`, `app/chamados/services/vigia_fio.py:210-279`.

- **`RESULTADO_PASSIVO_TRANCADO_SEM_DONO`** — complemento adicional que

[truncado em 20000 de 25202 caracteres]

## 18/12 15:33 · sessao e5819505d729 · INVENTARIO-PELA-REGRA · censo · origem=Code

RESUMO: bloqueia 1 | proximo: rodar sonda FOLGA e registrar impossibilidade de censo retroativo da P14 | onde: app/chamados/services/validacao.py:177, app/colaboradores/services/calendario.py:892.

## 1. P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO

**JÁ FAZ? Não.**

- `validar_pergunta` recebe a confirmação booleana e prossegue sem exigir motivo escrito quando o juiz retorna implausibilidade. `app/chamados/services/validacao.py:705-707,794-809`.
- O carimbo grava autor, instante e resposta validada. O registro `val_perg_disp` também omite o resultado do juiz, a confirmação e o motivo. `app/chamados/services/validacao.py:172-180,872-875`.

Portas conferidas:

| Porta | Permissão e confirmação |
|---|---|
| Detalhe do chamado | Gestor e permissão contextual antes da validação. `app/chamados/views.py:388-394,455,516`. |
| Fio e modal | Gestor na view, `pode_agir_chamado` antes da ação. `app/chamados/views.py:697,907`, `app/chamados/services/fio.py:826,882`. |
| Declaração em texto | Gestor na view. Confirmação passada como `True` fixo pelo serviço. `app/chamados/views.py:511-513`, `app/chamados/services/declaracao_texto.py:747-748`. |
| Resolver horário | Permissão `regularizar_batida` na view e confirmação booleana encaminhada ao escritor. `app/ponto/views.py:3605,3638`, `app/ponto/services/veredito_celula.py:310-314`. |
| Inline | Permissão `gerir_chamados` e guarda de área. Encaminha à mesma ação de validação. `app/chamados/views_cobrar.py:149-159,226`. |

**QUANTO AFETA? Bloqueado.**

A contagem histórica exata é irrecuperável pelos registros identificados no código:

- `DecisaoPergunta.VALIDACAO` registra o texto validado, porém não registra o resultado da implausibilidade nem a porta que confirmou. `app/chamados/services/validacao.py:177-180`.
- O juiz consulta o chamado de destino e, quando necessário, a escala ativa. Executá-lo retrospectivamente sobre o registro atual pode produzir classificação diferente daquela do ato original. `app/chamados/juizes.py:2303-2323,2128-2154`.
- A trilha de auditoria da validação não recebe os atributos necessários para reconstruir esse julgamento. `app/chamados/services/validacao.py:872-875`, `app/core/auditoria.py:8-22`.

| Competência | Colaboradores | Dias | Porta |
|---|---|---|---|
| 10/2026 | [nao verificado] | [nao verificado] | [nao verificado] |
| 11/2026 | [nao verificado] | [nao verificado] | [nao verificado] |
| 12/2026 | [nao verificado] | [nao verificado] | [nao verificado] |

Sem sonda quantitativa para esta obra, pela impossibilidade de reconstruir fielmente a confirmação histórica. `app/chamados/services/validacao.py:794-809,872-875`.

**CABE NA ORIGEM?** Sim. Exige ampliar o contrato da porta existente com motivo obrigatório quando houver implausibilidade confirmada, recusa antes do carimbo e trilha do ato. Um aviso isolado é insuficiente, pois a escrita já prossegue após a confirmação booleana. `app/chamados/services/validacao.py:794-809,872-875`.

## 2. FOLGA-TRABALHADA-RESOLVE

**JÁ FAZ? Não.**

- O juiz da oferta admite `falta`, `irregular`, `aberto` e `sem_certidao`. O status `folga_trabalhada` fica fora dessa lista. `app/colaboradores/services/calendario.py:93-103`.
- Mesmo alcançando diretamente o ramo `trabalhou`, a porta recusa dias cuja grade não indique trabalho. `app/ponto/services/veredito_celula.py:385-401`.
- O escritor único de inversão já existe e registra autor, motivo e tipos anterior e posterior. `app/ponto/services/flip_batida.py:10-26,46-54`.

**QUANTO AFETA?** [nao verificado]. Sonda abaixo.

Critérios da medição:

- Natureza do dia pela autoridade A2, com `folga` e `feriado` discriminados conforme a faixa vencedora. `app/ponto/precedencia.py:379-405`.
- Batidas apuráveis atribuídas ao dia pelo mapa oficial, contando cada PK uma vez. `app/ponto/turnos.py:2992-3024,3380-3383`.
- Oferta pelo próprio calendário, que chama `resolver_dia_oferecido`. Uma oferta desconhecida permanece desconhecida. `app/colaboradores/services/calendario.py:889-893`.
- Competência conforme o corte empresarial e entrega pelo juiz K6. `app/ponto/janelas.py:66-75`, `app/chamados/services/vigia_fio.py:839-861`.

```python
# Sonda FOLGA-TRABALHADA-RESOLVE — Django shell.
# Somente leitura. Saída de classes e contagens.

from collections import defaultdict
import logging

from django.db import connection, transaction
from django.db.models import Exists, OuterRef
from django.utils import timezone

from colaboradores.models import Colaborador
from colaboradores.services.calendario import contexto_calendario
from chamados.services.vigia_fio import competencia_do_dia_entregue
from ponto.janelas import janela_fechamento
from ponto.precedencia import fatos_do_periodo
from ponto.turnos import CargaDaJanela, batidas_apuraveis


def executar():
    agora = timezone.now()
    ano = 2026
    meses = (10, 11, 12)
    medidas = defaultdict(set)
    memo_comp = {}

    # Baldes principais, inclusive quando a contagem for zero.
    for mes in meses:
        for comp in ("aberta", "exportada"):
            for natureza in ("folga", "feriado"):
                for paridade in ("par", "impar"):
                    medidas[
                        (mes, comp, natureza, paridade, "sem_oferta")
                    ]

    # Universo apurável pelo juiz único.
    # app/ponto/turnos.py:2992-3024
    marcas = batidas_apuraveis(None).filter(
        colaborador_id=OuterRef("pk"),
        timestamp__lte=agora,
    )
    colabs = Colaborador.objects.filter(
        Exists(marcas)
    ).select_related("empresa").order_by("pk")

    for colab in colabs.iterator(chunk_size=100):
        # Competências da empresa.
        # app/ponto/janelas.py:66-69
        janelas = {
            mes: janela_fechamento(mes, ano, colab.empresa)
            for mes in meses
        }
        ini = janelas[10][0]
        fim = janelas[12][1]

        # Dia de cada batida apurável.
        # app/ponto/turnos.py:3341-3361,3380-3383
        carga = CargaDaJanela(
            [colab], ini, fim, dias_anteriores=1
        )
        por_dia = defaultdict(set)

        for pk, dia in carga.dia_das_batidas(
            colab, ate=agora
        ).items():
            if ini <= dia <= fim:
                por_dia[dia].add(pk)

        if not por_dia:
            continue

        # Natureza pela A2.
        # app/ponto/precedencia.py:328-416
        fatos = fatos_do_periodo(
            colab,
            ini,
            fim,
            celulas_geradoras=carga.celulas_de(
                colab.pk, ini, fim
            ),
        )

        for mes, (inicio, termino) in janelas.items():
            candidatos = {
                dia: pks
                for dia, pks in por_dia.items()
                if inicio <= dia <= termino
                and fatos[dia]["faixa"] in ("folga", "feriado", None)
            }
            if not candidatos:
                continue

            # Mesmo modo de competência do calendário.
            # O serviço chama resolver_dia_oferecido internamente.
            # app/colaboradores/services/calendario.py:308-313,889-893
            contexto = contexto_calendario(
                colab,
                {
                    "modo": "competencia",
                    "mes": str(mes),
                    "ano": str(ano),
                },
                agora=agora,
            )
            ofertas = {
                d["data"]: d["resolver_dia_oferecido"]
                for d in contexto["dias"]
            }

            for dia, pks in candidatos.items():
                oferta = ofertas[dia]

                if oferta is True:
                    continue

                natureza = fatos[dia]["faixa"]
                if natureza is None:
                    natureza = "natureza_nao_verificada"

                classe = (
                    "sem_oferta" if oferta is False
                    else "oferta_nao_verificada"
                )

                # Autoridade de entrega da competência do dia.
                # app/chamados/services/vigia_fio.py:839-861
                entregue = competencia_do_dia_entregue(
                    dia, colab.empresa, memo_comp
                )
                comp = {
                    True: "exportada",
                    False: "aberta",
                    None: "competencia_nao_verificada",
                }[entregue]

                paridade = "par" if len(pks) % 2 == 0 else "impar"
                medidas[
                    (mes, comp, natureza, paridade, classe)
                ].add((colab.pk, dia))

    for chave, pares in sorted(medidas.items()):
        mes, comp, natureza, paridade, classe = chave
        print(
            "%02d/%d" % (mes, ano),
            comp,
            natureza,
            paridade,
            classe,
            {
                "colaboradores": len({cid for cid, _ in pares}),
                "dias": len(pares),
            },
        )


nivel_anterior = logging.root.manager.disable
logging.disable(logging.CRITICAL)

try:
    if connection.in_atomic_block:
        print("ERRO", "transacao_externa_ativa")
    elif connection.vendor != "postgresql":
        print("ERRO", "conexao_nao_postgresql")
    else:
        with transaction.atomic():
            with connection.cursor() as cursor:
                cursor.execute(
                    "SET TRANSACTION ISOLATION LEVEL "
                    "REPEATABLE READ, READ ONLY"
                )
            executar()

except Exception as exc:
    print("ERRO", type(exc).__name__)

finally:
    logging.disable(nivel_anterior)
    print("FIM")
```

A classe `sem_oferta` corresponde à negativa do juiz, inclusive sua guarda temporal para o dia corrente. `app/colaboradores/services/calendario.py:102-103`. A execução em produção permanece [nao verificado].

**CABE NA ORIGEM?** Exige uma nova capacidade da porta humana existente. O caminho é ampliar a oferta de Resolver dia e o ramo `trabalhou`, reutilizando `flip_tipo` para efetivar a decisão do administrador. Uma validação de cadastro ou aviso não efetiva essa decisão. `app/colaboradores/services/calendario.py:96-103`, `app/ponto/services/veredito_celula.py:385-401`, `app/ponto/services/flip_batida.py:10-26`.

## 18/12 15:32 · sessao 71008fc8f280 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

F4 implementada. A leitura estática do registro indica a redução de **46 para 44 sítios J**. [Catraca](ponto/tests/test_contract_no_batida_date.py:436)

O [r.md](r.md:1) contém os três REDs esperados, duas caracterizações, custos de consulta e os mutantes aplicáveis:

- `f4_diff_civil` — restaura a data civil no DIFF.
- `f4_autopsia_civil` — restaura a data civil na autópsia.
- `f4_sem_dia_calado` — elimina os contadores da parcela omitida.

**Bloqueio identificado:** o selo `CLASSIFICAR` ainda exige os dois sítios retirados. Foi preservado conforme solicitado. [Selo](core/tests/test_medida_turno_do_par.py:635)

Execução Django, RED-CERTO e certificação pelo Code e pelo opus permanecem [nao verificado].

## 18/12 15:31 · sessao 8be452abcdb9 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | proximo: aplicar diff e repetir controle e mutantes | onde: app/api/tests/test_dia_da_batida_f2.py:142

## 1. Origem da primeira chamada

A emissão com `origem='julgamento_celula'` ocorre **antes da retratação**.

O caminho é:

- As duas rotas chamam `registrar_batida` (`app/api/views.py:660`, `app/api/views_core.py:648`).
- `registrar_batida` executa `Batida.objects.create` (`app/ponto/registro_batida.py:223`).
- O `post_save` aciona `_julgar_dias`, que chama `cartorio.julgar_celula` (`app/ponto/signals.py:167`, `app/ponto/signals.py:114`).
- O cartório chama `perguntar_pela_celula`, que emite com `origem='julgamento_celula'` (`app/ponto/services/cartorio.py:1171`, `app/chamados/services/fabrica_da_celula.py:221`, `app/chamados/services/fabrica_da_celula.py:174`).
- Depois da gravação, a rota chama o detector interceptado pelo teste. Nesse momento ocorre a retratação (`app/api/views.py:701`, `app/api/views_core.py:689`, `app/api/tests/test_dia_da_batida_f2.py:125-129`).

A emissão da célula é legítima naquele instante. A saída ainda é apurável e falta o marco de entrada vencido. A fábrica lê os marcos faltantes da ata, conforme `app/chamados/services/fabrica_da_celula.py:35-74` e `app/chamados/services/declaracao_texto.py:44`.

**A chamada já existe no controle**, conforme `x_1_falha_controle.txt:13-15`. Sua presença independe da mutação da F2. A correspondência exata do controle com o commit `4f401acdf` é [nao verificado], pois a cópia veio sem histórico Git.

A retratação artificial do teste usa `QuerySet.update`. A porta real de retratação passa por `save(update_fields=...)`, acionando novamente o julgamento. Portanto, o teste não permite concluir que exista um defeito do produto na reconciliação após a retratação real (`app/api/tests/test_dia_da_batida_f2.py:128`, `app/ponto/registro_batida.py:380`, `app/ponto/registro_batida.py:392-401`).

## 2. O que R5 deve exigir

HTTP 200, batida preservada no banco e ausência da emissão de `saida_sem_entrada` pela rota após a retratação. Esse comportamento está expresso em `app/api/tests/test_dia_da_batida_f2.py:78-87`, `app/api/views.py:733-746` e `app/api/views_core.py:721-734`.

Conferência das afirmações:

| Linha do teste | Veredito | Fundamentação | [nao verificado]
|---|---|---|
| 142 | Corrigir | Contar somente chamadas da rota, cuja origem é explícita (`app/api/views.py:759`). |
| 143 | Manter | A rota continua emitindo `foto_ausente` (`app/api/views.py:459`). |
| 144 | Manter | O contexto da rota deve excluir `saida_sem_entrada` (`app/api/views.py:742`). |
| 145 | Manter | `_postar` relê a batida no banco após o POST (`app/api/tests/test_dia_da_batida_f2.py:81`). |
| 146 | Manter | O juiz exclui marcas retratadas (`app/ponto/turnos.py:3017`). |
| 147 | Manter | A resposta utiliza os motivos locais da rota (`app/api/views.py:812`, `app/api/views_core.py:800`). |
| 148-149 | Corrigir | O emissor agrega contextos na disputa aberta, preservando chaves das emissões anteriores (`app/chamados/services/disputa_emissao.py:560-600`). |

O último assert merece atenção especial. A emissão da célula contém `saida_sem_entrada` com `data`. A emissão posterior da rota acrescenta `ultima_batida` ao contexto agregado. Filtrar também pelo ID da batida continuaria sujeito à mesma contaminação. O campo `hora_tentativa` identifica o contexto de saída sem entrada produzido pelas rotas neste cenário (`app/chamados/services/fabrica_da_celula.py:174`, `app/api/views.py:631-633`, `app/api/views_core.py:619-621`).

O conteúdo efetivamente persistido no controle permanece [nao verificado]. O anexo termina na falha da linha 142.

## 3. Patch

```diff
diff --git a/app/api/tests/test_dia_da_batida_f2.py b/app/api/tests/test_dia_da_batida_f2.py
--- a/app/api/tests/test_dia_da_batida_f2.py
+++ b/app/api/tests/test_dia_da_batida_f2.py
@@ -139,11 +139,20 @@
                     batida, resposta = self._postar(kernel, colab, instante(D + UM, 6, 50))
                 intercalamento.assert_called_once()
                 # A foto ausente do PWA ainda leva o contexto ao emissor real.
-                emissor.assert_called_once()
-                self.assertIn('foto_ausente', emissor.call_args.args[1])
-                self.assertNotIn('saida_sem_entrada', emissor.call_args.args[2])
+                chamadas_rota = [
+                    chamada for chamada in emissor.call_args_list
+                    if chamada.kwargs.get('origem') == 'api_bater_ponto'
+                ]
+                self.assertEqual(len(chamadas_rota), 1)
+                motivos, contexto = chamadas_rota[0].args[1:]
+                self.assertIn('foto_ausente', motivos)
+                self.assertNotIn('orfao_14h', motivos)
+                self.assertNotIn('saida_sem_entrada', motivos)
+                self.assertNotIn('saida_sem_entrada', contexto)
                 self.assertEqual(batida.retratada_em, recebimento)
                 self.assertNotIn(batida.pk, dia_das_batidas(colab, D, D + UM))
                 self.assertNotIn('orfao_14h', resposta.data['motivos_disputa'])
+                # A celula grava a data; a rota acrescenta hora_tentativa.
                 self.assertFalse(DisputaSupervisao.objects.filter(
-                    colaborador=colab, contexto__has_key='saida_sem_entrada').exists())
+                    colaborador=colab,
+                    contexto__saida_sem_entrada__has_key='hora_tentativa').exists())
```

**Qual afirmação morde:** `self.assertNotIn('saida_sem_entrada', contexto)` captura diretamente a regressão da emissão pela rota. A afirmação sobre `orfao_14h` também captura a permanência do motivo correspondente (`app/api/views.py:738-746`, `app/api/views_core.py:726-734`).

R1 a R4 permanecem íntegros (`app/api/tests/test_dia_da_batida_f2.py:78-119`).

`git apply --check` do diff retornou código 0. Nenhum arquivo foi alterado. Resultado dos testes após o patch [nao verificado]. [nao verificado]

_4327 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
