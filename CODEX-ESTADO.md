# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 10:44** · publicado em **03/12/2026 10:48** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 10:44 · sessao 7507406e6e8e · FIO-DUP · construtor · origem=Code

RESUMO — FIO-DUP c5 ajustada em três arquivos de teste. O selo e o OS6 passaram com `rc=0`. Os mutantes `botao` e `update` deram `rc=1` por escrita fora da porta. O recorte completo e a inteira seguem [nao verificado]. [S143 e O168](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_fio_disputa_resolvido.py:118) · [BUG 31](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_laco_hx_x_bug31.py:133) · [Selo](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/e4b_c12_ast.py:18) · [OS6](/home/ronald/wt-codex-fio-dup-103832/app/ponto/tests/test_os6_turno_aberto_saida.py:90) [nao verificado]

| Item | Arquivo | Antes | Depois | rc |
|---|---|---|---|---|
| S143 e O168 | [test_fio_disputa_resolvido.py](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_fio_disputa_resolvido.py:118) | A resposta da fixture retinha o fecho antes do signal, conforme a triagem. | A pergunta muda exercita `reconciliar()`, o carimbo e o fecho da disputa nas três classes. O caso novo usa relógio fixo e exige retenção da resposta sem veredito mesmo com o marco aceso. | `1` no import |
| BUG 31 | [test_laco_hx_x_bug31.py](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_laco_hx_x_bug31.py:133) | O MORDE exigia que o pai fechasse. | Com relógio fixo, exige o crédito no destino vivo, lista vazia para o pai e retenção do pai na integração com a trilha O168. | `1` no import |
| Selo e identidade | [e4b_c12_ast.py](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/e4b_c12_ast.py:18) · [test_e4b_c12_selo.py](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_e4b_c12_selo.py:22) · [test_e4b_c12_base_sitio_mudou.py](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:52) | Sete coordenadas antigas provocavam oito falhas de asserção. | As sete chamadas mantêm função, alvo e argumentos. `CORPO` tem 9 entradas e `EXCECOES` está vazia. | `1 → 0`, 16 testes | [nao verificado]
| Mutantes do selo | [test_e4b_c12_selo.py](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_e4b_c12_selo.py:9) | Botão direto com `transicionar('fechado', request.user)` e escrita com `qs.update(status_local='fechado')`. | Cada mutante provocou uma falha por `Novo escritor fora da porta`. | `1` cada |
| C7 | [models.py](/home/ronald/wt-codex-fio-dup-103832/app/chamados/models.py:2113) · [test_c7_tela_admin_encerra.py](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_c7_tela_admin_encerra.py:786) | Fechamento por pergunta e `selecao_do_fechamento` no re-pouso `57796e460`. | Campo, sete métodos, view, migration, juízes e módulo de testes conferidos contra o re-pouso. | `0` no teste AST isolado, `1` no import do módulo |
| FECHAR3 | [test_fechar3_troca_escala_gate.py](/home/ronald/wt-codex-fio-dup-103832/app/ponto/tests/test_fechar3_troca_escala_gate.py:436) | Casos de resposta só na origem presentes na cópia. | Execução das asserções [nao verificado]. | `1` no import |
| OS6 | [test_os6_turno_aberto_saida.py](/home/ronald/wt-codex-fio-dup-103832/app/ponto/tests/test_os6_turno_aberto_saida.py:90) | 8 testes passaram antes do ajuste. | 8 testes passaram na árvore final. | `0 → 0` | [nao verificado]

Os quatro módulos Django pararam no import de `django.contrib` ou `django.conf`. O recorte com banco, a inteira e a repetição do smoke Chromium seguem [nao verificado]. [Imports do C7](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_c7_tela_admin_encerra.py:8) · [Configuração da suíte](/home/ronald/wt-codex-fio-dup-103832/app/config/settings/ci.py:6) · [Registro do smoke](/home/ronald/wt-codex-fio-dup-103832/app/docs/BACKLOG.md:842) [nao verificado]

**RED-CERTO para Code e opus**

- **S143.** Suprimir a chamada ao resolver no receiver. O RED esperado é o chamado resolvido com a pergunta muda ainda sem carimbo. Execução [nao verificado]. [Receiver](/home/ronald/wt-codex-fio-dup-103832/app/chamados/signals.py:121) · [Asserção](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_fio_disputa_resolvido.py:126)
- **O168 em todas as categorias.** Repor a isenção por categoria anterior à c4, ou forçar a guarda a liberar. O RED esperado é `reconciliar()` devolver `True` para `turno_aberto` com resposta sem veredito. Execução [nao verificado]. [Guarda](/home/ronald/wt-codex-fio-dup-103832/app/chamados/models.py:732) · [Asserção](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_fio_disputa_resolvido.py:143)
- **BUG 31 e origem.** Remover a exclusão do destino vivo na consulta do BUG 31 deve pôr o PK na lista do pai e derrubar a asserção de crédito. Omitir `incluir_origem=True` na carga compartilhada deve derrubar a asserção de retenção na integração. Execução [nao verificado]. [Crédito](/home/ronald/wt-codex-fio-dup-103832/app/chamados/juizes.py:2234) · [Carga compartilhada](/home/ronald/wt-codex-fio-dup-103832/app/chamados/models.py:717) · [Asserções](/home/ronald/wt-codex-fio-dup-103832/app/chamados/tests/test_laco_hx_x_bug31.py:140)

```text
OBRA: FIO-DUP

Ajustar os testes de S143, O168 e BUG 31 e alinhar o selo à árvore c5 [nao verificado]

LEI-AKITA: origem=app/chamados/models.py (reconciliar, O168), testemunha=app/chamados/tests/test_fio_disputa_resolvido.py:118 e :133 + app/chamados/tests/test_laco_hx_x_bug31.py:133, RED=coordenadas antigas e mutantes botao/update deram rc=1; mutantes de comportamento [nao verificado], quem-mais-le=CSF (app/ponto/supra_juiz.py:578) e retratação (app/chamados/reconciliador.py:440 e :606), juizes novos=0, padrao=juiz unico
```

## 03/12 10:44 · sessao 216c73f7026e · RAMO2-B-EM-TURNO-QUE-CRUZA · construtor · origem=Code

**RESUMO — c3 com os 10 casos verdes no recorte local, `rc=0`. A c2z reproduziu os mesmos 10 vermelhos, `rc=1` (4 `FAIL`, 6 `ERROR`). Diff restrito aos dois testes.** [test_feriado_l097_c11.py:102](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/tests/test_feriado_l097_c11.py:102) · [test_ramo2b_motor_reds.py:120](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/tests/test_ramo2b_motor_reds.py:120) [nao verificado]

| Item | Arquivo | Antes | Depois | Regra | rc |
|---|---|---|---|---|---|
| L-097, 6 casos | [test_feriado_l097_c11.py:102](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/tests/test_feriado_l097_c11.py:102) | `AttributeError` pela ausência do escritor no dublê | O dublê expõe a função estática real via AST. A nova asserção verifica a limpeza dos dois campos preenchidos. As asserções originais foram preservadas. | [L-097](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/docs/LEIS.md:115) · [motor, bloqueio](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/motor_calculo_v2.py:1682) · [motor, escritor](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/motor_calculo_v2.py:2000) | c2z `1`, c3 `0`, mutante `1` |
| Dobra de feriado, 4 subcasos | [test_ramo2b_motor_reds.py:123](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/tests/test_ramo2b_motor_reds.py:123) | Esperava `(320, 240)` e falhava na HE100 de feriado | Dos 560 min trabalhados, 20 ficam na intra indenizada do 2º par. Como esse par é todo noturno, o abatimento sai do diurno do 1º. A HE100 e a HE100 de feriado ficam em `(320 − 20, 240) = (300, 240)`. | [L-110](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/docs/LEIS.md:136) · [FERIADO-C1-LEIS-2511](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/docs/PROMPTS.md:2956) · [CLT art. 71 § 4º e aplicação no motor](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/motor_calculo_v2.py:776) | c2z `1`, c3 `0`, mutante `1` |

**Mutantes em memória**

- Troquei o escritor do dublê por um `lambda` vazio. Os seis casos falharam na asserção de limpeza porque os dois campos conservaram os valores iniciais. [test_feriado_l097_c11.py:126](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/tests/test_feriado_l097_c11.py:126)
- Passei zero como intervalo suprimido somente à função de dobra. Os quatro subcasos falharam na HE100 de feriado com `(320, 240)` em vez de `(300, 240)`. [motor_calculo_v2.py:2035](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/motor_calculo_v2.py:2035) · [test_ramo2b_motor_reds.py:100](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/tests/test_ramo2b_motor_reds.py:100)

O recorte conjunto rodou 13 métodos com `unittest` e substitutos em memória para dependências ausentes do Django. O módulo L-097 também rodou diretamente com `unittest`, 9 métodos e `rc=0`. O recorte com Django completo e a certificação independente ficam [nao verificado]. [test_ramo2b_motor_reds.py:8](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/tests/test_ramo2b_motor_reds.py:8) · [test_feriado_l097_c11.py:101](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/ponto/tests/test_feriado_l097_c11.py:101) [nao verificado]

Mensagem de commit proposta. [GLOSSARIO.md:12](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-084712/app/docs/GLOSSARIO.md:12) [nao verificado]

```text
OBRA: RAMO2-B-EM-TURNO-QUE-CRUZA

Exercita o escritor da base da HE no bloqueio da L-097
e corrige a expectativa da dobra de feriado pela regra escrita.

LEI-AKITA (7 e 13, juizes novos=0, padrao=escritor unico)
```

## 03/12 10:39 · sessao 2e8e55d89e9f · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO — A 8069 soma atraso e saída antecipada, a 0243 soma intervalo indenizado, a 0200 pode reunir três eventos de HE100 e a 8792 conta datas de faltas aprovadas. Os quatro sinais do DP seguem [nao verificado]. A sonda está abaixo, em texto, para respeitar a regra de só leitura. [app/folha/export.py:400–466,831–848; app/folha/export.py:215–220]

| sinal | n casos | traço comum previsto pelo código | regra Hasner arquivo:linha | hipótese DP × nosso | o que falta medir |
|---|---|---|---|---|---|
| S1 · 8069 | 59 só Hasner, 0 só Domínio, 0,11–0,23 h [nao verificado] | Uma ou mais pontas de jornada com desconto. O crédito e o teto diário podem deixar um residual pequeno. | `atraso_diurno` soma `DiaPago.horas_atraso` e `DiaPago.horas_saida_antecipada` via mensal. `app/ponto/services/dia_pago.py:197–210,291–298`; `app/ponto/services/fechamento.py:1119–1123`; `app/folha/export.py:400–416,465–466`. | Diferença no marco, na tolerância, na cobertura parcial ou no tratamento de uma batida órfã [nao verificado]. | Quais pontas compõem cada total e quais batidas e marcos o DP usou [nao verificado]. |
| S2 · 0243 | 64 só Hasner, maioria a 1,00 h [nao verificado] | Um turno acima de 6 h com mínimo de 60 min e pausa reconhecida zero pode gerar os 60 min inteiros. A soma de vários dias também pode chegar a 60 min. | `intrajornada_diurna` lê `horas_intra_indenizada`; soma `minutos_intrajornada_indenizada` dos períodos normais e de folgas trabalhadas. `app/ponto/motor_calculo_v2.py:363–370,2964–2984`; `app/ponto/services/dia_pago.py:209–210,238–240`; `app/ponto/services/fechamento.py:1125`; `app/folha/export.py:462`. | O DP pode ter tratado a pausa como pré-assinalada ou usado outro mapeamento da 243 [nao verificado]. | Um dia de 60 min ou vários dias, marcos de pausa, batidas reconhecidas e unidade no cadastro do DP [nao verificado]. |
| S3 · 0200 | 13 só Domínio, 6 a 22,00 h [nao verificado] | Plantão 12×36 pode ficar em horas normais. Folga 12×36 com previsto zero pode ter o par bloqueado pela L-097. | Eventos `hora_extra_100_diurna`, `hora_extra_feriado_diurna` e `folga_trabalhada_diurna`, conforme o mapa. Campos do dia `horas_extras_100`, `horas_extras_100_feriado` e `horas_folga_trabalhada`. `app/ponto/services/dia_pago.py:206–208,249–282`; `app/ponto/services/fechamento.py:1073–1098`; `app/folha/export.py:437–460`; `app/ponto/motor_calculo_v2.py:1604–1654`. | 22,00 h é compatível com dois plantões de 11 h líquidas. Os dias 02 e 20 são uma hipótese para uma mesma fase [nao verificado]. | Datas e evento efetivamente pagos pelo DP, CCT aplicável, fase da escala, calendário do turno e decisão HE [nao verificado]. |
| S4 · 8792 | 5 só Domínio, todos a 25 dias [nao verificado] | O TXT precisa de 25 ocorrências de datas cobertas por ausências aprovadas com efeito `desconta`, dentro do corte, e de um colaborador elegível para o mensal. | `falta_diurna` grava `len(datas)` no registro 10 e as datas nos registros 11. `DiaPago.horas_falta` tem somador próprio em horas. `app/folha/export.py:87–92,146–185,215–220,844–848`; `app/ponto/services/dia_pago.py:305–308`; `app/ponto/services/fechamento.py:1028–1030,1124`. | O DP pode ter usado outro conjunto de datas, classificado um afastamento de outro modo ou lançado pelo fluxo de rescisão [nao verificado]. | Datas que perfazem os 25 dias, status das ausências, vínculo, demissão e motivo gravado de exclusão do TXT [nao verificado]. |

O catálogo efetivo é `RubricaDominio`, com configuração ativa da empresa acima da global. O teste de exportação documenta as quatro correspondências e um override da 243 para 270. O catálogo neutro admite 243 em **horas ou dias**. O TXT guarda o valor cru e a linha não carrega a unidade. O escritor da cópia entregue é `ExportacaoDominio.registrar`, chamado pela view depois de montar o TXT com os fechamentos lidos naquele ato. [app/folha/models.py:46–62,173–188,261–272; app/folha/export.py:34–45,241–252,1102–1109; app/folha/tests/test_sm1_monster_export.py:72–83; app/folha/views.py:215–220,270–276,303–308]

### S1 · De onde saem os minutos

- **Atraso** é a entrada real menos o marco de entrada. **Saída antecipada** é o marco de saída menos a saída real. A régua de pontualidade aceita a diferença inteira quando passa de **10 min por ponta**. Se as duas pontas indicam que o cadastro não descreve o turno, o juiz devolve zero. A constante de 20 min/dia está declarada, mas o ramo de desconto usa as comparações por ponta. [app/ponto/motor_calculo_v2.py:47–61,2170–2210]
- **O par 5 min por marcação / 10 min por dia do art. 58 §1º não é aplicado à 8069.** Esses defaults existem na CCT, onde ambos estão declarados sem efeito no cálculo. O teto diário de 10 min tem uso no cálculo de HE. A tolerância de pontualidade entra **antes** da soma da 8069. Cobertura parcial, teto do previsto menos o realizado e crédito no próprio dia podem reduzir o que chega ao mensal. [app/core/models.py:59–62; app/core/regua_cct.py:72–79; app/ponto/motor_calculo_v2.py:1275–1336,2206–2210,3044–3048,3602–3608; app/ponto/services/fechamento.py:1119–1123]
- **Espúria** não tem parcela de desconto própria. A ata registra horários de órfãs e o motor exclui batidas retratadas da apuração. Uma batida órfã pode ajudar a explicar o pareamento, mas os campos gravados da 8069 não atribuem a ela um número de minutos. [app/ponto/services/cartorio.py:749–766; app/ponto/turnos.py:2941–2967; app/ponto/motor_calculo_v2.py:3253–3283; app/folha/export.py:400–416]

### S2 · Quatro caminhos a conferir

- **Intervalo sem batida completa.** No 12×36, o motor recorta as pausas à janela efetiva. Para turno acima de 360 min, calcula `máximo(0, mínimo − pausa reconhecida)`. Até 10 min suprimidos são zerados. Mínimo de 60 e pausa reconhecida zero gravam 60 min. O mínimo vem do maior entre cadastro e piso do dia, com fallback à duração bruta quando falta previsto. O comercial também tem ramo de supressão. [app/ponto/motor_calculo_v2.py:69,2005–2031,2959–2984,3433–3452; app/escala/models.py:6–20]
- **Pausa entre pares.** A pausa S→E precisa pertencer ao mesmo turno e atender ao piso de reconhecimento de 15 min. O 12×36 recebe as pausas reconhecidas pelo juiz. O cálculo explícito do vão entre períodos está no `MotorTurnoPartido`, inclusive o noturno. Um vão do mesmo turno sem pausa reconhecida pode deixar o gozo em zero nesse ramo. [app/ponto/turnos.py:495–555; app/ponto/motor_calculo_v2.py:716–748,3165–3205,3735–3762]
- **Pré-assinalado.** O juiz informa o intervalo cadastrado quando faltam batidas da pausa fixa e também identifica pausa prevista por duração. O motor importa janelas com extremos reais reconhecidos. A diferença entre a política de pré-assinalação e o cálculo sem batida está registrada na L-031/L-032 e no backlog. [app/ponto/juiz_batida.py:294–339; app/ponto/motor_calculo_v2.py:716–748; app/docs/LEIS.md:79–80,194; app/docs/BACKLOG.md:2759]
- **`intervalo_indenizavel` da escala.** O juiz devolve a flag de cadastro. O motor deixa a flag fora da apuração e usa os minutos suprimidos. A flag sozinha não explica uma linha de 1,00 h. [app/escala/models.py:103–110; app/ponto/juiz_batida.py:332–339; app/ponto/motor_calculo_v2.py:899–909,2966–2984]

### S3 · Quando o feriado trabalhado deixa a 0200 sem valor

- **Plantão previsto.** Para o Hasner, a regra padrão do ciclo 12×36 é pagar o feriado como hora normal. O excedente ordinário pode gerar HE100 na parcela que passa de 120 min. Com a régua CCT habilitada e `feriado_12x36_em_dobra` aplicável, um feriado reconhecido no início do turno pode gerar a dobra sobre o trabalhado, deduzido o intervalo suprimido. Um plantão que começou na véspera pertence à véspera. A política aplicável aos casos do DP segue [nao verificado]. [app/core/regua_cct.py:428–458,473–479; app/ponto/motor_calculo_v2.py:991–1028,1942–1963,2996–3056,3888–3889]
- **Par/ímpar e célula sem indicação de feriado.** A célula gravada responde se é dia de trabalho. Sem célula, a fase vem da foto de folgas ou da âncora. Em alternância contínua, 02 e 20 ficam na mesma fase e 15 na oposta. O motor consulta o calendário carregado para o vínculo do dia. Os três feriados constam do catálogo nacional previsto pelo código. Uma ata sem rótulo de feriado, por si só, não mostra o que o motor recebeu. [app/escala/models.py:1080–1107,1290–1306,1354–1375; app/core/views_config.py:113–122; app/core/feriados.py:135–166; app/ponto/motor_calculo_v2.py:1050–1061]
- **Folga, recusa e pendência.** Com janela vigente, previsto exatamente zero e sem autorização, a L-097 pode zerar o par e a HE. A exceção automática de folga-feriado exclui o 12×36. Com escala incerta, o par pode seguir como trabalhado simples. Uma folga certa pagável pode chegar à 0200 pelo evento de folga trabalhada. A recusa registra decisão e mantém o bloqueio dos minutos. Sem decisão, pendência acima do limite pode bloquear o TXT inteiro se a trava estiver ligada. O TXT ainda depende do evento mapeado e do valor emitível. [app/ponto/motor_calculo_v2.py:1553–1559,1575–1581,1604–1654; app/ponto/calculador/regras.py:313–321,370–376,426–448; app/folha/porta_export.py:205–242,695–706; app/folha/export.py:831–843,1138–1143]

### S4 · O que pode reduzir ou retirar os 25 dias

- O contador expande cada `Ausencia` aprovada com efeito `desconta`, recorta no período da empresa e concatena as datas. Registros sobrepostos podem repetir uma data. Com corte 21, a competência 11 cobre **21/10 a 20/11**. `DiaPago.furo_apurado` registra um dia previsto com par faltante. A 8792 usa a decisão de falta aprovada. [app/folha/export.py:87–92,146–185,215–220; app/ponto/turnos.py:2871–2887; app/ponto/janelas.py:10–21,36–57; app/ponto/models.py:356–374]
- Afastamento INSS e suspensão têm efeito padrão `suprime`. Férias, atestado abonado e licenças têm efeito `abona`. Ausências pendentes ou rejeitadas ficam fora do contador. A porta de lançamento veta `falta` se o vínculo vigente responder que é dia sem jornada. O export lê as ausências aprovadas já gravadas. [app/ponto/catalogo/ausencias.py:87–104,267–281,331–333; app/folha/export.py:87–92,159–162; app/ponto/precedencia.py:501–543]
- `situacao=afastado` por si só mantém a pessoa no universo do fechamento. `desligado` sem data de demissão ou com demissão anterior ao início fica fora desse universo. Demissão até o fim do corte vai para rescisão, inclusive quando o fechamento mensal existe. Código inválido ou ausente, férias com batida, cadastro zero com batida, espelho retido e rubrica sem homologação também podem retirar a pessoa do TXT. [app/ponto/services/fechamento.py:490–507; app/folha/export.py:54–60,974–1000,1077–1097]

### Sonda

**Caminho solicitado** `logs/INVENTARIO-PELA-REGRA/contraste1/sonda.py`. O arquivo não foi criado, e a sonda não foi executada. A sintaxe foi conferida em memória. Execução contra a base e identidade da árvore pelo hash informado seguem [nao verificado].

Com a conexão PostgreSQL de leitura já configurada para o cliente, o comando a partir da raiz é o seguinte. A sonda usa o schema `juliani`, como a porta de leitura do repositório. [app/requirements.txt:21; bin/sonda_leitura.sh:235–241]

```bash
PYTHONPATH=app python3 -B logs/INVENTARIO-PELA-REGRA/contraste1/sonda.py /caminho/restrito/casos.txt
```

Para S1/S2, `sinais_por_valor_cru` marca candidatos no TXT vigente. A unidade exibida vem do **cadastro atual**. O vínculo entre a cópia do TXT e o ID usa internamente empresa e código Domínio do cadastro atual, com diagnóstico de ambiguidade. Alteração histórica desse código ou da rubrica exige conferência com o CSV. Para S3/S4, linha ausente fica `null`; a sonda também mostra o mensal, as células e a lavra do dia, com seus carimbos. [app/folha/export.py:241–252,685–699,831–848; app/folha/models.py:46–62,75–86; app/colaboradores/models.py:311–325; app/ponto/models.py:314–340,376–383,457–467]

```python
import json
import re
import sys
from collections import Counter, defaultdict
from datetime import date
from pathlib import Path

from psycopg import connect
from psycopg.rows import dict_row

from core.identifiers import formatar_cpf
from folha.export import partes_da_linha
from ponto.catalogo.ausencias import CATALOGO
from ponto.janelas import periodo_apuracao

ANO, MES = 2026, 11
FERIADOS = tuple(date(ANO, MES, d) for d in (2, 15, 20))
CODIGOS = ("8069", "0243", "0200", "8792")


def ler_txt(conteudo):
    valores, faltas = defaultdict(Counter), defaultdict(list)
    dono_falta = None
    for linha in conteudo.splitlines():
        item = partes_da_linha(linha)
        if item and item["reg"] == "11" and dono_falta is not None:
            faltas[dono_falta].append(item["data"])
            continue
        dono_falta = None
        if item and item["reg"] == "10" and item["competencia"] == "202611":
            codigo, chave = item["rubrica"], item["matricula"]
            valores[chave][codigo] += item["valor"]
            if codigo == "8792":
                dono_falta = chave
    return valores, faltas


def identificar(db, caminho):
    ids, avisos = set(), Counter()
    for linha in caminho.read_text(encoding="utf-8-sig").splitlines():
        caso = linha.strip()
        if not caso:
            continue
        if re.fullmatch(r"[0-9.\s-]+", caso):
            cpf = re.sub(r"[^0-9]", "", caso)
            if len(cpf) != 11:
                avisos["entrada_invalida"] += 1
                continue
            achados = db.execute(
                "SELECT id FROM colaboradores_colaborador WHERE cpf IN (%s,%s)",
                (cpf, formatar_cpf(cpf)),
            ).fetchall()
        else:
            achados = db.execute(
                "SELECT id FROM colaboradores_colaborador WHERE lower(nome)=lower(%s)",
                (caso,),
            ).fetchall()
        if len(achados) == 1:
            ids.add(achados[0]["id"])
        else:
            avisos["sem_match" if not achados else "match_ambiguo"] += 1
    return ids, avisos


def dias_gravados(db, colab_id, datas, listar_dias_pagos):
    return db.execute("""
        WITH pago AS (
            SELECT data, lavrado_em, versao_motor, furo_apurado, minutos_previstos,
                   minutos_realizados, horas_trabalhadas, horas_extras_100,
                   horas_extras_100_feriado, horas_folga_trabalhada,
                   horas_atraso * 60 AS atraso_min, horas_saida_antecipada * 60 AS antecipada_min,
                   horas_intra_indenizada * 60 AS intra_indenizada_min, horas_falta * 60 AS falta_min,
                   detalhe->'credito_parcial_min' AS credito_parcial_min
            FROM ponto_diapago
            WHERE colaborador_id=%s AND ano=%s AND mes=%s AND tipo='dia' AND versao='motor'
        ), datas AS (
            SELECT unnest(%s::date[]) AS data UNION SELECT data FROM pago WHERE %s
        )
        SELECT datas.data, c.id IS NOT NULL AS tem_celula, c.trabalha, c.julgada_em, c.veredito,
               c.ata->'tipo_dia' AS tipo_dia, c.ata->'orfas' AS orfas,
               c.ata->'lampadas' AS lampadas, c.ata->'minutos_previstos' AS previsto_ata_min,
               c.ata->'minutos_realizados' AS realizado_ata_min,
               c.dna->'tipo_ciclo' AS ciclo, c.dna->'tipo_escala_id' AS tipo_escala_id,
               c.dna->'vinculo_id' AS vinculo_id, c.dna->'marcos' AS marcos,
               c.dna->'intervalo_livre' AS intervalo_livre, c.ausencia_id,
               p.lavrado_em, p.versao_motor, p.furo_apurado, p.minutos_previstos,
               p.minutos_realizados, p.horas_trabalhadas, p.horas_extras_100,
               p.horas_extras_100_feriado, p.horas_folga_trabalhada,
               p.atraso_min, p.antecipada_min, p.intra_indenizada_min, p.falta_min,
               p.credito_parcial_min, NULL AS espuria_min
        FROM datas LEFT JOIN pago p USING (data)
        LEFT JOIN escala_celuladia c ON c.colaborador_id=%s AND c.data=datas.data
        ORDER BY datas.data
    """, (colab_id, ANO, MES, datas, listar_dias_pagos, colab_id)).fetchall()


def contexto(db, colab_id, emp, ini, fim):
    vinculos = db.execute("""
        SELECT v.id AS vinculo_id, v.data_inicio, v.data_fim, v.ativa,
               v.data_ancora_colaborador, v.trabalha_em_feriado,
               e.id AS tipo_escala_id, e.tipo_ciclo, e.tipo_base, e.intervalo_modo,
               e.intervalo_duracao_min, e.intervalo_indenizavel
        FROM escala_escalacolaborador v JOIN escala_tipoescala e ON e.id=v.tipo_escala_id
        WHERE v.colaborador_id=%s AND v.data_inicio<=%s AND (v.data_fim IS NULL OR v.data_fim>=%s)
        ORDER BY v.data_inicio, v.id
    """, (colab_id, max(fim, FERIADOS[-1]), min(ini, FERIADOS[0]))).fetchall()
    ausencias = db.execute("""
        SELECT tipo, status, data, data_fim, minutos, hora_ini, hora_fim
        FROM ponto_ausencia WHERE colaborador_id=%s AND data<=%s
          AND (data_fim>=%s OR data_fim IS NULL) ORDER BY data,id
    """, (colab_id, fim, ini)).fetchall()
    catalogo = db.execute("SELECT codigo, efeito, fim FROM ponto_tipoausencia WHERE ativo").fetchall()
    efeitos = ({t["codigo"]: (t["efeito"], t["fim"]) for t in catalogo}
               or {k: (v[0], v[5]) for k, v in CATALOGO.items()})
    for a in ausencias:
        a["efeito_atual"], a["fim_tipo_atual"] = efeitos.get(a["tipo"], (None, None))
    ausencias = [a for a in ausencias if a["data_fim"] or a["data"] >= ini
                 or a["fim_tipo_atual"] == "indeterminado"]
    afastamentos = db.execute("""
        SELECT motivo,data_inicio,data_retorno_real FROM ferias_afastamento
        WHERE colaborador_id=%s AND data_inicio<=%s
          AND (data_retorno_real IS NULL OR data_retorno_real>=%s) ORDER BY data_inicio,id
    """, (colab_id, fim, ini)).fetchall()
    decisoes = db.execute("""
        SELECT data,estado,origem,minutos_na_decisao,revogada_em FROM ponto_decisaohe
        WHERE colaborador_id=%s AND data=ANY(%s::date[]) ORDER BY data
    """, (colab_id, list(FERIADOS))).fetchall()
    snapshot = db.execute("""
        SELECT calculado_em, d->>'data' AS data, d->>'estado' AS estado, d->'minutos' AS minutos
        FROM inteligencia_metricasnapshot s
        CROSS JOIN LATERAL jsonb_array_elements(s.detalhe->'colabs') AS c
        CROSS JOIN LATERAL jsonb_array_elements(c->'dias') AS d
        WHERE chave='he_pendente' AND escopo='empresa' AND escopo_id=%s
          AND data_ini=%s AND data_ref=%s AND c->'colab'=to_jsonb(%s::bigint)
          AND d->>'data'=ANY(%s::text[]) ORDER BY d->>'data'
    """, (emp, ini, fim, colab_id, [str(d) for d in FERIADOS])).fetchall()
    retrato = db.execute("""
        SELECT lavrado_em, r->>'status' AS status, r->>'motivo' AS motivo
        FROM folha_retratofolha f CROSS JOIN LATERAL jsonb_array_elements(f.linhas) AS r
        WHERE empresa_id=%s AND ano=%s AND mes=%s AND r->'colab'=to_jsonb(%s::bigint)
    """, (emp, ANO, MES, colab_id)).fetchone()
    return {"vinculos": vinculos, "ausencias": ausencias, "afastamentos": afastamentos,
            "decisoes_he": decisoes, "retrato_he": snapshot, "retrato_folha": retrato}


def main(db, caminho):
    casos, avisos = identificar(db, caminho)
    colabs = db.execute("""
        SELECT c.id, c.empresa_id, c.codigo_dominio, c.situacao, c.data_admissao,
               c.data_demissao, e.dia_inicio_competencia, e.janela_he_ativa,
               e.janela_he_desde, e.limite_decisao_he_min, e.he_pendente_trava_export
        FROM colaboradores_colaborador c JOIN colaboradores_empresa e ON e.id=c.empresa_id
        ORDER BY c.id
    """).fetchall()
    chaves = {}
    for c in colabs:
        codigo = c.pop("codigo_dominio").strip()
        if re.fullmatch(r"[0-9]{1,10}", codigo):
            chaves[c["id"]] = (c["empresa_id"], codigo.zfill(10))
    freq = Counter(chaves.values())
    exportes = {}
    for x in db.execute("""
        SELECT DISTINCT ON (empresa_id) id,empresa_id,gerado_em,invalidada_em,conteudo
        FROM folha_exportacaodominio WHERE ano=%s AND mes=%s
        ORDER BY empresa_id,gerado_em DESC,id DESC
    """, (ANO, MES)):
        conteudo = x.pop("cont

[truncado em 20000 de 24162 caracteres]

## 03/12 10:39 · sessao 42a5f7b4e909 · RAMO2-B-EM-TURNO-QUE-CRUZA · leitura · origem=Code

**RESUMO — CURA-NO-TESTE, 10 de 10.** Seis `ERROR` pedem o ajuste do dublê da L-097. Quatro `FAIL` pedem a correção da expectativa de dobra pela regra que já está na base. [test_feriado_l097_c11.py:102](/home/ronald/codex_ws/5555e694ad27c18f177f1dd7145bb8208cca4910/app/ponto/tests/test_feriado_l097_c11.py:102) · [test_ramo2b_motor_reds.py:123](/home/ronald/codex_ws/5555e694ad27c18f177f1dd7145bb8208cca4910/app/ponto/tests/test_ramo2b_motor_reds.py:123) · [motor_calculo_v2.py:753 na base](/home/ronald/codex_ws/57796e46069723f2bef312484fef88060963fa77/app/ponto/motor_calculo_v2.py:753)

| Teste | Base `57796e460`? | Causa | Sítio | Cura |
|---|---|---|---|---|
| `test_RED_12x36_mantem_os_240_minutos…`, `recusa_revogada=False` | Só c2z¹ | `AttributeError`¹ no bloqueio do 12x36 | `test_feriado_l097_c11.py:268` → `:120` → `motor_calculo_v2.py:1682` | NO-TESTE | [nao verificado]
| `test_RED_12x36_mantem_os_240_minutos…`, `recusa_revogada=True` | Só c2z¹ | `AttributeError`¹ no bloqueio do 12x36 | `test_feriado_l097_c11.py:268` → `:120` → `motor_calculo_v2.py:1682` | NO-TESTE | [nao verificado]
| `test_RED_a_falha_da_consulta_e_distinta_de_mapa_vazio`, `resultado='RuntimeError'` | Só c2z¹ | A falha simulada põe o mapa em `None`; o bloqueio chega ao `AttributeError`¹. `motor_calculo_v2.py:1613` | `test_feriado_l097_c11.py:163` → `:124` → `:120` → `motor_calculo_v2.py:1682` | NO-TESTE | [nao verificado]
| `test_RED_b_recusa_do_sistema_envelhecida_segue_bloqueando_o_feriado` | Só c2z¹ | `AttributeError`¹ no primeiro cálculo do bloqueio pela recusa | `test_feriado_l097_c11.py:175` → `:124` → `:120` → `motor_calculo_v2.py:1682` | NO-TESTE | [nao verificado]
| `test_RED_c_so_o_ato_do_admin_troca_o_bloqueio_por_pagamento` | Só c2z¹ | `AttributeError`¹ no cálculo anterior ao ato do admin | `test_feriado_l097_c11.py:191` → `:124` → `:120` → `motor_calculo_v2.py:1682` | NO-TESTE | [nao verificado]
| `test_RED_o_espelho_le_cada_ponta_publicada_sem_rejulgar_o_dia` | Só c2z¹ | `AttributeError`¹ ao calcular a primeira ponta, antes de montar o espelho | `test_feriado_l097_c11.py:282` → `:120` → `motor_calculo_v2.py:1682` | NO-TESTE | [nao verificado]
| `test_partidos_preservam_intra_he_legal_e_dobra`, feriado, `MotorTurnoPartido`, `07:00` | Teste ausente² | `AssertionError`: `(300, 240)` obtido, `(320, 240)` esperado | `test_ramo2b_motor_reds.py:123` → `:131` → `:100` | NO-TESTE | [nao verificado]
| Mesmo teste, feriado, `MotorTurnoPartido`, `07:30` | Teste ausente² | `AssertionError`: `(300, 240)` obtido, `(320, 240)` esperado | `test_ramo2b_motor_reds.py:123` → `:131` → `:100` | NO-TESTE | [nao verificado]
| Mesmo teste, feriado, `MotorTurnoPartidoNoturno`, `07:00` | Teste ausente² | `AssertionError`: `(300, 240)` obtido, `(320, 240)` esperado | `test_ramo2b_motor_reds.py:123` → `:131` → `:100` | NO-TESTE | [nao verificado]
| Mesmo teste, feriado, `MotorTurnoPartidoNoturno`, `07:30` | Teste ausente² | `AssertionError`: `(300, 240)` obtido, `(320, 240)` esperado | `test_ramo2b_motor_reds.py:123` → `:131` → `:100` | NO-TESTE | [nao verificado]

**¹ L-097.** A exceção exata nos seis blocos é `AttributeError: 'types.SimpleNamespace' object has no attribute '_escrever_base_da_he'`. O diff mantém `_rodar_motor` com o mesmo dublê e acrescenta ao bloqueio a chamada ao escritor que limpa os dois campos da base da HE. O método existe no `MotorBase`; o dublê carrega outros métodos, mas deixa esse de fora. Na base, esse trecho vai direto de acumular os minutos fora da janela a zerar os minutos do período. Isso exclui o mesmo `AttributeError` na base. O resultado integral de cada teste na base é [nao verificado]. [test_feriado_l097_c11.py:102](/home/ronald/codex_ws/5555e694ad27c18f177f1dd7145bb8208cca4910/app/ponto/tests/test_feriado_l097_c11.py:102) · [motor_calculo_v2.py:1682](/home/ronald/codex_ws/5555e694ad27c18f177f1dd7145bb8208cca4910/app/ponto/motor_calculo_v2.py:1682) · [motor_calculo_v2.py:2000](/home/ronald/codex_ws/5555e694ad27c18f177f1dd7145bb8208cca4910/app/ponto/motor_calculo_v2.py:2000) · [motor_calculo_v2.py:1649 na base](/home/ronald/codex_ws/57796e46069723f2bef312484fef88060963fa77/app/ponto/motor_calculo_v2.py:1649)

**² Partidos.** É teste da própria obra, adicionado na c2v (`368363b16`) e presente na c2z. O diff `57796e460..5555e694a` marca o arquivo como adicionado. A asserção que cai fixa o número da paridade antiga com `59600163c`. O cenário continua válido pela regra. São 560 minutos trabalhados e 20 de intra indenizada no segundo par. Como o segundo par é todo noturno, a regra tira os 20 do diurno do primeiro par. A dobra fica `(320 − 20, 240) = (300, 240)`, total de 540. A base já chama a mesma regra, então, por leitura, a expectativa velha também divergiria se o teste fosse levado à base. [test_ramo2b_motor_reds.py:1](/home/ronald/codex_ws/5555e694ad27c18f177f1dd7145bb8208cca4910/app/ponto/tests/test_ramo2b_motor_reds.py:1) · [test_ramo2b_motor_reds.py:129](/home/ronald/codex_ws/5555e694ad27c18f177f1dd7145bb8208cca4910/app/ponto/tests/test_ramo2b_motor_reds.py:129) · [motor_calculo_v2.py:778](/home/ronald/codex_ws/5555e694ad27c18f177f1dd7145bb8208cca4910/app/ponto/motor_calculo_v2.py:778) · [motor_calculo_v2.py:3301 na base](/home/ronald/codex_ws/57796e46069723f2bef312484fef88060963fa77/app/ponto/motor_calculo_v2.py:3301) · [test_o280_bateria_da_lei.py:6161 na base](/home/ronald/codex_ws/57796e46069723f2bef312484fef88060963fa77/app/ponto/tests/test_o280_bateria_da_lei.py:6161)

### Brief c3 do construtor

**OBJETIVO**

- Em `FeriadoL097C13Test._rodar_motor`, carregar pela AST o escritor estático real `_escrever_base_da_he` e expô-lo no `SimpleNamespace` como função sem `self`. Preservar as asserções da L-097 e exercitar a limpeza real dos dois campos. `test_feriado_l097_c11.py:19`, `:102`; `motor_calculo_v2.py:1682`, `:1999`.
- Em `test_ramo2b_motor_reds.py`, corrigir a expectativa e o comentário do caso de feriado. Explicitar `320 − 20` no primeiro par e `240` no segundo. Preservar a cobertura de trabalhado, noturno, intra, HE50, cauda e as duas classes. `test_ramo2b_motor_reds.py:93`, `:120`; `motor_calculo_v2.py:773`.

**PRONTO**

- Os seis blocos da L-097 chegam às asserções originais e passam. Os quatro subcasos de feriado validam a dobra de `(300, 240)` em HE100 e HE100 de feriado, com os 20 minutos de intra na rubrica própria. Diff restrito aos dois arquivos de teste. `test_feriado_l097_c11.py:154`, `:171`, `:188`, `:260`, `:279`; `test_ramo2b_motor_reds.py:99`, `:123`. Verificação dinâmica da c3 [nao verificado]. [nao verificado]

**PROIBIDO: try/except novo (nenhum except no diff)** [nao verificado]. Alterar `ponto/motor_calculo_v2.py` exige aval explícito. [motor_calculo_v2.py:1616](/home/ronald/codex_ws/5555e694ad27c18f177f1dd7145bb8208cca4910/app/ponto/motor_calculo_v2.py:1616)

## 03/12 10:37 · sessao 1145ed5262e6 · FIO-DUP · leitura · origem=Code

**RESUMO — MISTO: 12 CURA-NO-TESTE, 1 BASE, 0 CURA-NO-CODIGO.** `app/chamados/tests/test_fio_disputa_resolvido.py:123` · `app/chamados/tests/test_laco_hx_x_bug31.py:136` · `app/chamados/tests/test_e4b_c12_selo.py:32` · `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:57` · `app/docs/BACKLOG.md:842`

A coluna **base?** é o veredito por leitura do diff contra `57796e460`. Execução nessa base e causa raiz da saída do Chromium [nao verificado].

| Teste | Base? | Causa | Sítio | Cura | [nao verificado]
|---|---|---|---|---|
| `FioDisputaResolvidoTest.test_reconciliar_resolve_pergunta_orfa_via_signal` | Não. A base dispensava O168 para `categoria='turno_aberto'`. `app/chamados/models.py:743` (base) | `_disputa_com(ch)` cria resposta com texto e instante, pendente de veredito. Na c4, O168 recusa o fechamento antes do `save` de status que acordaria S143. `app/chamados/tests/test_fio_disputa_resolvido.py:32`, `:56`, `:117` · `app/chamados/models.py:682`, `:717`, `:2045` · `app/chamados/signals.py:93` | `ChamadoColaborador._gate_conversa_do_pai`, `app/chamados/models.py:732` | NO-TESTE. Usar `respondidas=(False,)` no caso do signal e exigir que `reconciliar()` retorne `True` antes de conferir o carimbo e o fecho da disputa. `app/chamados/tests/test_fio_disputa_resolvido.py:56`, `:117` |
| `FecharBecosCommandTest.test_reconciliar_resolve_pergunta_orfa_via_signal` | Não. Mesmo desvio por categoria na base. `app/chamados/models.py:743` (base) | Herda a mesma fixture respondida e a mesma asserção. `app/chamados/tests/test_fio_disputa_resolvido.py:117`, `:146` | `app/chamados/models.py:717` | NO-TESTE. Corrigir o método herdado. `app/chamados/tests/test_fio_disputa_resolvido.py:117` |
| `DataEventoNuncaNoneTest.test_reconciliar_resolve_pergunta_orfa_via_signal` | Não. Mesmo desvio por categoria na base. `app/chamados/models.py:743` (base) | Herda a mesma fixture respondida e a mesma asserção. `app/chamados/tests/test_fio_disputa_resolvido.py:117`, `:194` | `app/chamados/models.py:717` | NO-TESTE. Corrigir o método herdado. `app/chamados/tests/test_fio_disputa_resolvido.py:117` |
| `test_laco_hx_x_bug31.test_MORDE_destino_vivo_nao_segura_o_pai` | Não. A fixture passa `modulo_origem='disputa_supervisao'` e deixa `categoria` no padrão vazio, que dispensava O168. `app/chamados/tests/test_laco_hx_x_bug31.py:64` · `app/chamados/models.py:56`, `:743` (base) | O destino vivo continua recebendo o crédito do BUG 31. A pergunta pertence também à disputa de origem, então O168 retém o pai por resposta sem veredito. `retratar()` passa pelos dois gates. Os REDs da obra exigem essa retenção de origem com outro destino aberto. `app/chamados/juizes.py:2231` · `app/chamados/reconciliador.py:588`, `:606` · `app/ponto/tests/test_fechar3_troca_escala_gate.py:392`, `:455`, `:489` | Crédito em `app/chamados/juizes.py:2231`. Recusa em `app/chamados/models.py:717`, `:742`. Asserção em `app/chamados/tests/test_laco_hx_x_bug31.py:136` | NO-TESTE. Fazer o MORDE provar o crédito diretamente no juiz do BUG 31 e conferir a recusa O168 no teste de integração. `app/chamados/juizes.py:2231` · `app/chamados/models.py:742` |
| `test_smoke_clique_feriado_vira_trabalho.test_MORDE_excecao_na_medicao` | BASE intermitente. O teste e o instrumento são iguais nas duas árvores, e a assinatura já está registrada. Ocorrência em `57796e460` [nao verificado]. `app/docs/BACKLOG.md:842` | O Chromium saiu com código `0`, o processo Node devolveu `1`, e `_mede()` falhou antes da asserção que confere a exceção simulada. Causa da saída [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:41` · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574`, `:764` | Processo do Chromium em `app/core/tests/smoke_feriado_chromium.js:41` | BASE. Repetir o cenário na pista e registrar o resultado. `app/docs/BACKLOG.md:842` |
| `test_RED_um_subTest_por_sitio` · `_aplicar` | Não. `app/chamados/tests/e4b_c12_ast.py:20` | Mesma chamada a `_gravar_estado`, linha `476 → 479`. | `app/chamados/models.py:476` (base) → `:479` (c4) | NO-TESTE. Atualizar a entrada nominal em `app/chamados/tests/e4b_c12_ast.py:20`. |
| `test_RED_um_subTest_por_sitio` · `analisar` | Não. `app/chamados/tests/e4b_c12_ast.py:24` | Mesma chamada, `880 → 876`. | `app/chamados/models.py:880` (base) → `:876` (c4) | NO-TESTE. `app/chamados/tests/e4b_c12_ast.py:24` |
| `test_RED_um_subTest_por_sitio` · `cancelar` | Não. `app/chamados/tests/e4b_c12_ast.py:23` | Mesma chamada, `862 → 858`. | `app/chamados/models.py:862` (base) → `:858` (c4) | NO-TESTE. `app/chamados/tests/e4b_c12_ast.py:23` |
| `test_RED_um_subTest_por_sitio` · `encerrar` | Não. `app/chamados/tests/e4b_c12_ast.py:26` | Mesma chamada, `1792 → 1788`. | `app/chamados/models.py:1792` (base) → `:1788` (c4) | NO-TESTE. `app/chamados/tests/e4b_c12_ast.py:26` |
| `test_RED_um_subTest_por_sitio` · `encerrar_por_competencia_trancada` | Não. `app/chamados/tests/e4b_c12_ast.py:27` | Mesma chamada, `1812 → 1808`. | `app/chamados/models.py:1812` (base) → `:1808` (c4) | NO-TESTE. `app/chamados/tests/e4b_c12_ast.py:27` |
| `test_RED_um_subTest_por_sitio` · `reabrir` | Não. `app/chamados/tests/e4b_c12_ast.py:25` | Mesma chamada, `1516 → 1512`. | `app/chamados/models.py:1516` (base) → `:1512` (c4) | NO-TESTE. `app/chamados/tests/e4b_c12_ast.py:25` |
| `test_RED_um_subTest_por_sitio` · `reconciliar` | Não. `app/chamados/tests/e4b_c12_ast.py:22` | Mesma chamada, `682 → 685`. | `app/chamados/models.py:682` (base) → `:685` (c4) | NO-TESTE. `app/chamados/tests/e4b_c12_ast.py:22` |
| `test_e4b_c12_base_sitio_mudou.test_fora_da_base_a_identidade_segue_a_arvore_de_hoje` | Não. Na árvore da base, as sete chamadas casam com `CORPO`. `app/chamados/tests/e4b_c12_ast.py:18` | A asserção cobra `outros == []`. São as mesmas sete entradas fora de `CORPO` por mudança de linha. `app/chamados/tests/e4b_c12_base_sitio_mudou.py:54` · `app/chamados/tests/e4b_c12_verificar.py:153` | `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:57` | NO-TESTE. A atualização de `CORPO` cura os dois testes do selo. `app/chamados/tests/e4b_c12_ast.py:221` |

**Escritor único.** As sete chamadas tinham a mesma função, o mesmo alvo e os mesmos argumentos nas duas árvores. O `save(update_fields=campos)` do escritor canônico continua em `app/chamados/models.py:312`. A comparação exata está em `app/chamados/tests/e4b_c12_ast.py:222`, que inclui `n.lineno` na tupla, e em `:223`, que compara essa tupla com `CORPO`. A mensagem **“Novo escritor fora da porta”** sai de `app/chamados/tests/test_e4b_c12_selo.py:32`.

### Brief c5 — FIO-DUP

**OBJETIVO** — Reaplicar o delta FIO-DUP sobre `57796e460`, preservando o fechamento C7 por pergunta que já está na base. Manter O168 em `reconciliar()` para todas as categorias e a carga compartilhada com C6. `app/chamados/models.py:2095` (base) · `app/chamados/models.py:717`, `:732`, `:2058` (c4)

**PRONTO**

- Os três casos do signal passam com pergunta muda, fechamento efetivo, carimbo e disputa fechada. O caso com resposta vigente sem veredito continua retido, inclusive quando a pergunta de origem aponta para outro chamado vivo. `app/chamados/tests/test_fio_disputa_resolvido.py:117` · `app/ponto/tests/test_fechar3_troca_escala_gate.py:392`, `:436`, `:468`
- O MORDE do BUG 31 prova que o destino vivo recebe o crédito e que o pai fica fora da lista desse juiz. O teste de integração confirma a retenção do pai por O168. `app/chamados/tests/test_laco_hx_x_bug31.py:132` · `app/chamados/juizes.py:2231` · `app/chamados/models.py:742`
- Os dois testes do selo passam com as sete coordenadas da árvore final conferidas no diff. `CORPO` segue com nove entradas, `EXCECOES` vazia, e os mutantes de botão direto e `update` continuam vermelhos. Rodar o recorte e a inteira da c5. Se o Chromium repetir a assinatura, registrar o recibo da repetição na pista. `app/chamados/tests/test_e4b_c12_selo.py:22`, `:34`, `:48` · `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:52` · `app/docs/BACKLOG.md:842`

**PROIBIDO: try/except novo (nenhum except no diff)**  
Preservar a guarda O168, o escritor canônico e a detecção de escritas fora da porta. Manter a correção do smoke fora da c5. `app/chamados/models.py:213`, `:732` · `app/chamados/tests/e4b_c12_ast.py:221` · `app/docs/BACKLOG.md:842`

## 03/12 10:36 · sessao 6de2d827cc95 · RAMO2-B-EM-TURNO-QUE-CRUZA · leitura · origem=Code

**RESUMO — [nao verificado].** O recorte de `falhas.txt` não traz IDs de testes, blocos `FAIL:`/`ERROR:` nem as asserções que falharam. O `rc=1` informado não permite escolher entre `CURA-NO-CODIGO`, `CURA-NO-TESTE`, `BASE` e `MISTO`. [nao verificado] [nao verificado]

Comparei as cópias de `57796e460` e `5555e694` com `git diff --no-index`, pois a cópia não tem metadados Git. Não rodei a suíte nem alterei arquivos. [nao verificado]

| Teste | Cai na base? | Causa | Sítio | Cura proposta | [nao verificado]
|---|---|---|---|---|
| `test_MORDE_falha_na_premissa_deixa_o_evento_do_colab_pendente` | [nao verificado] | O teste injeta `RuntimeError: juiz da premissa` nas duas cópias. O reconciliador registra a exceção e o teste confere se o evento ficou pendente. | WT e base `app/chamados/tests/test_c20_juiz3_outbox.py:325`; WT `app/chamados/reconciliador.py:1622`; base `app/chamados/reconciliador.py:1658` | A mensagem injetada já existia na base. A falha do teste está [nao verificado]. |
| `test_MORDE_lista_sem_resposta_nao_e_sem_porta_elegivel` e `test_MORDE_C_falha_da_C5_e_sem_resposta_no_vigia` | [nao verificado] | Os dois injetam `RuntimeError: c5` nas duas cópias. A lista registra a exceção. | WT e base `app/chamados/tests/test_e4_backfill.py:158` e `app/escala/tests/test_classe_d_c5_por_dia.py:194`; WT `app/escala/services/cadastro_realidade.py:1048`; base `app/escala/services/cadastro_realidade.py:1046` | A mensagem injetada já existia na base. A falha dos testes está [nao verificado]. |
| `test_RED_c7_recusa_rollback_nao_entrega` nos módulos ORM e memória | [nao verificado] | As duas versões do teste injetam `ValueError: resolver falhou depois de coletar` para conferir o rollback. | WT e base `app/chamados/tests/test_e4b_c6_orm.py:312` e `app/chamados/tests/test_e4b_c6_memoria.py:284`; WT `app/chamados/signals.py:116`; base `app/chamados/signals.py:120` | A mensagem injetada já existia na base. A falha dos testes está [nao verificado]. |
| `RuntimeError: boom` e tracebacks sem mensagem final — testes [nao verificado] | [nao verificado] | `boom` tem várias origens possíveis, inclusive duas injeções em testes distintos. | `app/ponto/tests/test_b5_registro_julga.py:23`; `app/ponto/tests/test_fio_resolve_cron.py:94` | [nao verificado] |
| `AttributeError` em `SimpleNamespace.celula_id` — teste [nao verificado] | [nao verificado] | Há um caminho compatível nas duas cópias. A guarda do plantio acessa `pergunta.celula_id` e registra a exceção antes de devolver `False`. A origem desse traceback está [nao verificado]. | WT e base `app/chamados/services/materializacao.py:450` e `app/chamados/services/materializacao.py:478` | [nao verificado] |
| `KeyError: modulo fora do catalogo: ponto` — teste [nao verificado] | [nao verificado] | O catálogo pode lançar a exceção nas duas cópias. A abertura do chamado tem um caminho que a registra e prossegue. | WT e base `app/chamados/catalogo/modulos.py:216`; WT `app/chamados/models.py:1014`; base `app/chamados/models.py:1022` | [nao verificado] |

A linha do diff que muda a conta é `return saida, 0.0, marco`. Para os motores que optam pela regra, a saída real entra no trabalhado e o marco limita a base da HE. A fixture da saída às 07:06 já passou de **660 para 666 minutos** na WT e continua exigindo **zero HE**. A fixture de extra declarada já passou de **780 para 787 minutos trabalhados** e mantém **120 minutos de HE**. Para uma asserção que ainda cobre esses valores antigos, a cura é **CURA-NO-TESTE**. A presença de tal falha na pre-opus está [nao verificado]. WT `app/ponto/motor_calculo_v2.py:1971`; base `app/ponto/motor_calculo_v2.py:1927`; base e WT `app/ponto/tests/test_janela_he_saida.py:94` e `app/ponto/tests/test_janela_he_saida.py:97`, respectivamente; base e WT `app/ponto/tests/test_o146_extra_declarada_da_escala.py:531` e `app/ponto/tests/test_o146_extra_declarada_da_escala.py:537`, respectivamente.

## 03/12 10:34 · sessao 4712c8bae5e8 · - · - · origem=Ronald (tmux)

S1 usa `horas_atraso + horas_saida_antecipada`. O motor compara batidas reais com marcos previstos, aceita o delta integral acima de 10 minutos por marcação, zera casos excluídos e pode reduzir o valor com cobertura parcial, teto do previsto menos trabalhado e crédito do próprio dia. O `5` e o teto diário de `10` do art. 58 aparecem em outros contextos. A constante de 20 minutos para conformidade diária está declarada, sem ponto de aplicação encontrado. Batida espúria aparece como evidência de batida órfã ou retratação, sem campo de desconto próprio. `app/ponto/motor_calculo_v2.py:47-61`, `:1179-1199`, `:1240-1253`, `:1275-1336`, `:2170-2210`, `:3253-3283`, `app/ponto/services/fechamento.py:1119-1125`, `app/folha/export.py:400-416`, `app/ponto/services/cartorio.py:749-766`, `app/ponto/turnos.py:2941-2967`.

S2 soma o suprimido dos períodos normais e de folga trabalhada. Em 12x36, a jornada bruta acima de 360 minutos com mínimo de 60 e pausa reconhecida zero gera 60 minutos. A pausa reconhecida entra pelo conjunto de pares julgados e recortados à janela. Há ramo explícito de gap no `MotorTurnoPartido`, que exige o mesmo turno para ambos os extremos. O juiz cadastral informa intervalo fixo incompleto ou pausa por duração e devolve a flag, mas o motor importa janelas de batidas efetivas e deixa a flag fora da conta. A discrepância com L-031/L-032 está registrada no repositório e existe uma mudança pendente. `app/ponto/motor_calculo_v2.py:363-370`, `:716-748`, `:899-909`, `:2005-2031`, `:2959-2984`, `:3165-3205`, `:3433-3452`, `:3735-3752`, `app/ponto/turnos.py:495-546`, `app/ponto/juiz_batida.py:294-339`, `app/escala/models.py:6-20`, `app/docs/LEIS.md:79-80`, `:194`, `app/docs/BACKLOG.md:2759`.

A sonda deve ler `DiaPago` `versao='motor'`, `CelulaDia.ata`, `FechamentoMensal` e o conteúdo de `ExportacaoDominio` vigente. A janela varia pelo corte empresarial. O TXT conserva valores crus e omite a unidade, que depende do mapeamento por empresa. Use apenas a associação interna de empresa/código Dominio, com identificação externa pelo CPF ou nome e saída pelo ID. `app/ponto/models.py:314-340`, `app/ponto/services/fechamento.py:1299-1327`, `app/escala/models.py:1783-1791`, `app/folha/export.py:224-255`, `:661-699`, `:834-848`, `:1102-1109`, `app/folha/models.py:261-273`, `app/ponto/janelas.py:10-21`, `:36-57`, `app/colaboradores/models.py:311-320`.

## 03/12 10:34 · sessao 513b0cc1edb9 · - · - · origem=Ronald (tmux)

S3, rubrica 0200. Os 13 casos e os seis valores de 22,00 h vêm da auditoria relatada [não verificado].

- A 0200 reúne HE100 ordinária, HE100 de feriado quando mapeada e folga trabalhada a 100%. O mensal soma `minutos_extra_100` e seu subconjunto de feriado, acrescenta a dobra classificada da folga-feriado e soma o trabalhado das folgas com escala certa. O TXT emite a diferença entre HE100 total e feriado, a parcela feriado e a parcela folga como eventos separados. O mapa por empresa prevalece sobre o global. [motor_calculo_v2.py:328](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/ponto/motor_calculo_v2.py:328) [fechamento.py:1073](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/ponto/services/fechamento.py:1073) [dia_pago.py:206](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/ponto/services/dia_pago.py:206) [export.py:437](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/folha/export.py:437) [export.py:1102](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/folha/export.py:1102)
- O plantão previsto 12×36 no feriado é hora simples por padrão do ciclo. A cláusula CCT `feriado_12x36_em_dobra` habilita HE100 de feriado sobre o trabalhado com a exclusão do intervalo suprimido. Mesmo sem dobra, o excedente ordinário acima de 120 minutos gera HE100 sobre a parcela excedente. O feriado é julgado pelo dia de início do turno. [regua_cct.py:473](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/core/regua_cct.py:473) [motor_calculo_v2.py:3888](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/ponto/motor_calculo_v2.py:3888) [motor_calculo_v2.py:1011](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/ponto/motor_calculo_v2.py:1011) [motor_calculo_v2.py:1950](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/ponto/motor_calculo_v2.py:1950) [motor_calculo_v2.py:3037](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/ponto/motor_calculo_v2.py:3037)
- A célula gravada define trabalho ou folga. Sem célula, a foto e a âncora determinam a fase. Numa fase sem troca, 02/11 e 20/11 ficam do mesmo lado e 15/11 do outro. As três datas constam do cadastro de feriados nacionais previsto pelo importador. O motor usa o calendário injetado pelo posto do vínculo de cada dia. [models.py:1105](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/escala/models.py:1105) [models.py:1300](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/escala/models.py:1300) [models.py:1354](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/escala/models.py:1354) [views_config.py:119](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/core/views_config.py:119) [feriados.py:135](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/core/feriados.py:135)
- Em folga 12×36 de previsto zero, janela ativa e vigente sem autorização, a L-097 bloqueia o par e zera a HE, mesmo com dobra CCT ligada. Com escala incerta, o trecho pode ficar como trabalhado simples. Se o par em folga certa for pagável, pode ir à parcela de folga trabalhada, também mapeada à 0200. Recusa mantém o bloqueio dos minutos. Pendência acima do limite pode travar o TXT inteiro quando a configuração estiver ligada. [motor_calculo_v2.py:1553](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/ponto/motor_calculo_v2.py:1553) [motor_calculo_v2.py:1604](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/ponto/motor_calculo_v2.py:1604) [regras.py:370](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/ponto/calculador/regras.py:370) [regras.py:426](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/ponto/calculador/regras.py:426) [porta_export.py:205](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/folha/porta_export.py:205) [porta_export.py:695](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/folha/porta_export.py:695)

Dois plantões líquidos de 11 h, possivelmente 02 e 20/11, são uma hipótese para 22,00 h [não verificado]. A leitura útil é o `DiaPago.versao_motor` com `fd=0/1/?`, os minutos e a classificação gravados dos três dias, a decisão HE e o TXT arquivado. A cláusula aplicável e as datas efetivamente pagas pelo DP seguem [não verificado]. [regua_cct.py:396](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/core/regua_cct.py:396) [views.py:303](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/folha/views.py:303)

## 03/12 10:34 · sessao f0125028e397 · - · - · origem=Ronald (tmux)

A 8792 conta datas de `Ausencia` aprovada com efeito vigente `desconta`, dentro do corte da empresa. O exportador expande cada período, concatena as datas e grava `len(datas)` no registro 10, com um registro 11 por data. Sem deduplicação, períodos sobrepostos podem repetir datas. Com corte 21, a competência 11 vai de 21/10 a 20/11. [app/folha/export.py:87](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/folha/export.py:87) [app/folha/export.py:159](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/folha/export.py:159) [app/folha/export.py:179](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/folha/export.py:179) [app/folha/export.py:215](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/folha/export.py:215) [app/ponto/turnos.py:2871](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/ponto/turnos.py:2871) [app/ponto/janelas.py:10](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/ponto/janelas.py:10)

O evento usado é `falta_diurna`, que lê a rubrica ativa da empresa com fallback global. Os minutos de falta têm rateio próprio em `DiaPago.horas_falta` e `detalhe['falta_min']`, e somam em horas no fechamento mensal. O export usa diretamente a lista de datas. [app/folha/export.py:844](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/folha/export.py:844) [app/folha/export.py:1102](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/folha/export.py:1102) [app/ponto/services/dia_pago.py:305](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/ponto/services/dia_pago.py:305) [app/ponto/services/fechamento.py:1028](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/ponto/services/fechamento.py:1028) [app/ponto/services/fechamento.py:1124](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/ponto/services/fechamento.py:1124)

Causas previstas incluem datas fora do corte, ausência pendente ou rejeitada e efeito `abona` ou `suprime`. O catálogo padrão põe afastamento INSS em `suprime` e férias e licenças em `abona`. A porta humana veta `falta` quando o vínculo vigente responde que o dia está fora da jornada, e o contador do TXT ainda lê diretamente ausências aprovadas já armazenadas. O universo mensal inclui status `afastado` e exclui `desligado` com demissão anterior ao início ou sem data. O TXT manda demissão até o fim ao módulo de rescisão e aplica os demais filtros de código, férias com batida, cadastro zero com batida, espelho e homologação. [app/ponto/catalogo/ausencias.py:87](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/ponto/catalogo/ausencias.py:87) [app/ponto/catalogo/ausencias.py:331](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/ponto/catalogo/ausencias.py:331) [app/ponto/precedencia.py:536](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/ponto/precedencia.py:536) [app/ponto/services/fechamento.py:490](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/ponto/services/fechamento.py:490) [app/folha/export.py:54](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/folha/export.py:54) [app/folha/export.py:974](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/folha/export.py:974) [app/folha/export.py:1077](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/folha/export.py:1077)

Os cinco casos e o critério do DP são [não verificado]. A comparação exige as datas correspondentes aos 25 dias no Domínio e as datas dos registros 11 do TXT gravado ou o motivo gravado de exclusão em `RetratoFolha`. [app/folha/export.py:233](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/folha/export.py:233) [app/folha/models.py:298](/home/ronald/codex_ws/654fc5b2911263321450003c0d3c1f5b69bce916/app/folha/models.py:298)

## 03/12 10:33 · sessao c9395b9f07cc · FIO-DUP · leitura · origem=Code

**CURA-NO-TESTE** para o caso rastreável pelo código. Classificação da inteira [nao verificado]. [app/chamados/tests/test_fio_disputa_resolvido.py:117](/home/ronald/codex_ws/a7bf3fe8c92d6405e8101399185057920677a9c8/app/chamados/tests/test_fio_disputa_resolvido.py:117)

Comparei as duas cópias locais com `git diff --no-index`, em modo somente leitura e sem rodar a suíte. O recorte traz `rc=1`, mas omite os nomes dos testes que falharam, as linhas das pilhas e o resumo de `FAIL` e `ERROR`. A lista efetiva de falhas e o resultado da execução na base ficam [nao verificado]. [nao verificado]

| Teste | Cai na base? | Causa | Sítio | Cura proposta | [nao verificado]
|---|---|---|---|---|
| `test_reconciliar_resolve_pergunta_orfa_via_signal` | **Não, pela leitura do caminho.** A base dispensava a guarda de conversa para a categoria `turno_aberto`. Presença entre as falhas do recorte [nao verificado]. [base/app/chamados/models.py:743](/home/ronald/codex_ws/57796e46069723f2bef312484fef88060963fa77/app/chamados/models.py:743) | A fixture cria uma pergunta com resposta e sem veredito. A batida coincide com a resposta, o que permitia ao C6 liberar o fecho na base. Na WT, a guarda recusa antes da mudança de estado que dispararia o S143. [test_fio_disputa_resolvido.py:47](/home/ronald/codex_ws/a7bf3fe8c92d6405e8101399185057920677a9c8/app/chamados/tests/test_fio_disputa_resolvido.py:47) [app/chamados/juizes.py:1529](/home/ronald/codex_ws/a7bf3fe8c92d6405e8101399185057920677a9c8/app/chamados/juizes.py:1529) [app/chamados/models.py:681](/home/ronald/codex_ws/a7bf3fe8c92d6405e8101399185057920677a9c8/app/chamados/models.py:681) | `app/chamados/models.py:717–720` passa a carga ao juiz e interrompe o fecho na recusa. `:739–744` estende a guarda aos chamados com PK, incluindo `turno_aberto`. [models.py:717](/home/ronald/codex_ws/a7bf3fe8c92d6405e8101399185057920677a9c8/app/chamados/models.py:717) [models.py:739](/home/ronald/codex_ws/a7bf3fe8c92d6405e8101399185057920677a9c8/app/chamados/models.py:739) | **No teste.** Usar `_disputa_com(ch, respondidas=(False,))` e manter a batida e as asserções do S143. Assim a fixture usa uma pergunta muda para exercitar a cascata. [test_fio_disputa_resolvido.py:56](/home/ronald/codex_ws/a7bf3fe8c92d6405e8101399185057920677a9c8/app/chamados/tests/test_fio_disputa_resolvido.py:56) |
| `test_MORDE_falha_na_premissa_deixa_o_evento_do_colab_pendente` | Queda [nao verificado]. | A fixture injeta `RuntimeError: juiz da premissa` nas duas cópias. O reconciliador captura a exceção e a registra em `falhas`, que o teste confere. [test_c20_juiz3_outbox.py:323](/home/ronald/codex_ws/a7bf3fe8c92d6405e8101399185057920677a9c8/app/chamados/tests/test_c20_juiz3_outbox.py:323) | [app/chamados/reconciliador.py:1657](/home/ronald/codex_ws/a7bf3fe8c92d6405e8101399185057920677a9c8/app/chamados/reconciliador.py:1657) | A exceção injetada já existe na base e é alheia à obra. Cura para uma eventual falha do teste [nao verificado]. [teste na base:323](/home/ronald/codex_ws/57796e46069723f2bef312484fef88060963fa77/app/chamados/tests/test_c20_juiz3_outbox.py:323) |
| `test_MORDE_lista_sem_resposta_nao_e_sem_porta_elegivel` e `test_MORDE_C_falha_da_C5_e_sem_resposta_no_vigia` | Queda [nao verificado]. | Ambos injetam `RuntimeError: c5`. A lista registra a exceção e, quando chamada pelo vigia, a propaga para a captura do vigia. [test_e4_backfill.py:149](/home/ronald/codex_ws/a7bf3fe8c92d6405e8101399185057920677a9c8/app/chamados/tests/test_e4_backfill.py:149) [test_classe_d_c5_por_dia.py:187](/home/ronald/codex_ws/a7bf3fe8c92d6405e8101399185057920677a9c8/app/escala/tests/test_classe_d_c5_por_dia.py:187) | [app/escala/services/cadastro_realidade.py:1044](/home/ronald/codex_ws/a7bf3fe8c92d6405e8101399185057920677a9c8/app/escala/services/cadastro_realidade.py:1044) [app/chamados/services/vigia_fio.py:196](/home/ronald/codex_ws/a7bf3fe8c92d6405e8101399185057920677a9c8/app/chamados/services/vigia_fio.py:196) | A injeção já existe na base e é alheia à obra. Cura para uma eventual falha [nao verificado]. [backfill na base:158](/home/ronald/codex_ws/57796e46069723f2bef312484fef88060963fa77/app/chamados/tests/test_e4_backfill.py:158) [C5 na base:194](/home/ronald/codex_ws/57796e46069723f2bef312484fef88060963fa77/app/escala/tests/test_classe_d_c5_por_dia.py:194) |
| `test_RED_c7_recusa_rollback_nao_entrega` nas versões ORM e memória | Queda [nao verificado]. | As duas fixtures levantam `ValueError: resolver falhou depois de coletar` para verificar o rollback. O S143 captura a exceção. [test_e4b_c6_orm.py:305](/home/ronald/codex_ws/a7bf3fe8c92d6405e8101399185057920677a9c8/app/chamados/tests/test_e4b_c6_orm.py:305) [test_e4b_c6_memoria.py:281](/home/ronald/codex_ws/a7bf3fe8c92d6405e8101399185057920677a9c8/app/chamados/tests/test_e4b_c6_memoria.py:281) | [app/chamados/signals.py:118](/home/ronald/codex_ws/a7bf3fe8c92d6405e8101399185057920677a9c8/app/chamados/signals.py:118) | A injeção já existe na base e é alheia à obra. Cura para uma eventual falha [nao verificado]. [ORM na base:312](/home/ronald/codex_ws/57796e46069723f2bef312484fef88060963fa77/app/chamados/tests/test_e4b_c6_orm.py:312) [memória na base:284](/home/ronald/codex_ws/57796e46069723f2bef312484fef88060963fa77/app/chamados/tests/test_e4b_c6_memoria.py:284) |
| `test_abrir_liga_celula`, compatível com o `KeyError` do recorte | Queda e correspondência com o recorte [nao verificado]. | A fixture chama `abrir()` com `modulo_origem='ponto'`. A abertura captura o `KeyError` do catálogo, registra o traceback e segue para o vínculo com a célula. [test_f1b_celula.py:17](/home/ronald/codex_ws/a7bf3fe8c92d6405e8101399185057920677a9c8/app/chamados/tests/test_f1b_celula.py:17) [app/core/observ.py:73](/home/ronald/codex_ws/a7bf3fe8c92d6405e8101399185057920677a9c8/app/core/observ.py:73) | [app/chamados/catalogo/modulos.py:216](/home/ronald/codex_ws/a7bf3fe8c92d6405e8101399185057920677a9c8/app/chamados/catalogo/modulos.py:216) [app/chamados/models.py:1013](/home/ronald/codex_ws/a7bf3fe8c92d6405e8101399185057920677a9c8/app/chamados/models.py:1013) | O caminho de captura já existe na base e é alheio à obra. Cura para uma eventual falha [nao verificado]. [base/app/chamados/models.py:1017](/home/ronald/codex_ws/57796e46069723f2bef312484fef88060963fa77/app/chamados/models.py:1017) |
| `RuntimeError: boom` | Teste e queda [nao verificado]. | A mensagem é usada por mais de uma fixture, inclusive nos testes do registro da batida e do cron. [test_b5_registro_julga.py:22](/home/ronald/codex_ws/a7bf3fe8c92d6405e8101399185057920677a9c8/app/ponto/tests/test_b5_registro_julga.py:22) [test_fio_resolve_cron.py:91](/home/ronald/codex_ws/a7bf3fe8c92d6405e8101399185057920677a9c8/app/ponto/tests/test_fio_resolve_cron.py:91) | [nao verificado] | [nao verificado] |
| `AttributeError` em `SimpleNamespace.celula_id` e tracebacks sem mensagem | Teste e queda [nao verificado]. | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado]

## 03/12 10:23 · sessao 51a77c009845 · ABONO-X-SAIDA-ANTECIPADA · construtor · origem=Code

**RESUMO** Itens 4 e 5 implementados. A falha na leitura anterior interrompe o `save`, e o abono usa a saída selecionada por `realizado_dos_turnos`. [app/ponto/signals.py:165](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/ponto/signals.py:165) · [app/escala/utils.py:2150](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/escala/utils.py:2150)

| Item | Sítio | RED na base `29478d2c7` | Mutante | rc no ensaio |
|---|---|---|---|---|
| 4 | [app/ponto/signals.py:165](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/ponto/signals.py:165) | O `save` prossegue após a consulta lançar `DatabaseError`. [Teste:27](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/ponto/tests/test_abono_pre_save_leitura_anterior.py:27) | Recoloca `with engolir(...)` ao redor da consulta. A exceção volta a ser absorvida. | Base `1` · cura `0` · mutante `1` | [nao verificado]
| 5 | [app/ponto/turnos.py:726](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/ponto/turnos.py:726) · [app/escala/utils.py:2150](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/escala/utils.py:2150) | `E08 S12 E13 E16`, parcial 13h–15h, dá 420 realizados e abona 60. A cura dá 420 e abono 0. O controle com `S16` e parcial 16h–17h dá 420 e abono 60 na base e na cura. [Teste:100](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/escala/tests/test_abono_parcial_sem_par_fechado.py:100) | Faz a grade voltar a buscar a saída com `_fim_fechado`. O abono posicional volta a 60. | Base `1` · cura `0` · mutante `1` | [nao verificado]

Os códigos da tabela são do ensaio em memória com dependências Django simuladas. Nesse ensaio, 37 testes de abono e 38 da autoridade do realizado passaram (`rc=0`). O runner Django saiu com `rc=1` na importação de `django.core`, antes de executar testes. Suíte completa dos vizinhos e certificação pelo Code e pelo opus [nao verificado]. [app/manage.py:11](/home/ronald/wt-codex-abono-x-saida-antecipada-045441/app/manage.py:11) [nao verificado]

```text
OBRA: ABONO-X-SAIDA-ANTECIPADA

Propagar falha na leitura anterior da parcial e recortar o abono pela saída do realizado.

LEI-AKITA (origem=app/ponto/signals.py:165 e app/ponto/turnos.py:726, testemunha=realizado_dos_turnos, RED=app/ponto/tests/test_abono_pre_save_leitura_anterior.py:27 e app/escala/tests/test_abono_parcial_sem_par_fechado.py:190, quem-mais-le=ata_do_dia em app/ponto/services/cartorio.py:788 e espelho em app/ponto/services/espelho.py:289, juizes novos=0, padrao=juiz unico)
```

## 03/12 10:21 · sessao 30d5fd9564c2 · PISTA3-CHROMIUM-SAI · verificador · origem=Code

RESUMO: LIBERA | proximo: confirmar a suíte em Node e Chromium real [nao verificado] | onde: app/core/tests/smoke_feriado_chromium.js:330

### 1. Os dois bloqueios da c10

- **Falha CDP durante o encerramento — curado.** Na c10, o lançador escrevia `pronto:true` antes de iniciar a limpeza, e a guarda `!encerrando` descartava o crash da sessão. Se o filho fechasse em `0`, o lançador também saía em `0`. Na c11, `Inspector.targetCrashed` e `Inspector.detached` inesperado da sessão medida registram falha mesmo durante o encerramento. O lançador espera o fechamento, preserva as medidas e publica `pronto:false` com o motivo e saída `1`. O parser também continua lendo o lote após um quadro inválido, preservando o diagnóstico CDP seguinte. [r.md, seção 3](#1-os-dois-bloqueios-da-c10) · `smoke_feriado_chromium_sonda.js:17,27,41,105` · `smoke_feriado_chromium.js:330`
- **Controles de falha esperada — curado.** Na c10, o lançador já invalidava os terminais com motivo, mas `_mede` exigia saída `0` e o validador exigia `pronto:true`. Na c11, o motivo esperado chega a `_mede`, que exige saída `1`. O validador exige o booleano `false`, as medidas e a etapa previstas para o controle e o motivo exato no JSON. `smoke_feriado_chromium.js:182` · `test_smoke_clique_feriado_vira_trabalho.py:532,537,546,548,613,799`

### 2. Publicação de sucesso

**Nenhum caminho encontrado no fluxo revisado.** A única escrita do veredito em stdout vem depois de `await cdp.encerra()` e da leitura de `cdp.erro`. A promessa resolve no `close` do filho, depois da verificação do seu código ou sinal. Erros de resposta, de pipe e de sessão registram saída `1`. Em memória, o fechamento normal publicou `pronto:true` e saída `0` depois do `close`. Crash, perda inesperada da sessão, saída `2` do filho e falhas nos pipes publicaram `pronto:false` e saída `1`. `smoke_feriado_chromium.js:324–335` · `smoke_feriado_chromium_sonda.js:17,39,90,105,118–139,153–159`

### 3. Os três controles

**Gatilho ausente, drawer fechado e exceção na medição exigem os três itens** — saída `1`, `pronto:false` e o motivo exato. Saída `0` falha na linha 614. Um JSON que só traz o motivo falha na linha 537. As medidas parciais previstas para cada falha são obrigatórias como evidência do controle. O caminho de sucesso exige `pronto:true` e etapa `medição concluída`. `test_smoke_clique_feriado_vira_trabalho.py:120–131,532–548,613–615,637–652,767–768`

### 4. Onde os testes mordem [nao verificado]

Conferi em memória os cenários JS com filho e pipes simulados e os cinco testes do validador extraídos para `unittest`. A execução integral em Node, Django e Chromium real fica [nao verificado]. `test_smoke_feriado_chromium.py:451–553` · `test_smoke_clique_feriado_vira_trabalho.py:812–856` [nao verificado]

| Caso | Primeira asserção que acusa a regressão |
|---|---|
| Crash e sessão interrompida no encerramento | `test_smoke_feriado_chromium.py:458` exige `1`. Com a guarda e a publicação da c10, ambos saem em `0`. |
| Quadro inválido seguido de erro no mesmo lote | `test_smoke_feriado_chromium.py:488` exige o diagnóstico de `Runtime.evaluate`. Com o parser da c10, só aparece o erro de JSON do fd 4. |
| Filho sai em `2`, erro nos fd 3/4 e fechamento prematuro dos fd 3/4 | `test_smoke_feriado_chromium.py:603`, chamada por `:493,510,531,553`, reprova o `pronto:true` publicado pela c10. A linha 608 também confere o JSON completo com o motivo. | [nao verificado]
| Três controles de falha esperada | `test_smoke_clique_feriado_vira_trabalho.py:614` reprova a saída `1` com a expectativa antiga. As linhas 817–820 verificam a aceitação de `false` e a rejeição de `true`. |
| Etapa final, motivo no JSON, medidas obrigatórias e booleano estrito | `test_smoke_clique_feriado_vira_trabalho.py:827,836,847,855`, respectivamente. Os cinco testes passam com a c11. O teste de medidas ausentes também podia passar na c10 por rejeitar `pronto:false` antes de conferir as chaves. Na c11, retirar a exigência das chaves derruba esse teste. | [nao verificado]

### 5. Capturas e escopo

A rejeição nova no lançador passa por `falha`, e a do parser registra o fd. O callback vazio novo está no teste e consome a rejeição da promessa cuja falha o próprio teste exige ver no diagnóstico. `smoke_feriado_chromium.js:324–326` · `smoke_feriado_chromium_sonda.js:17–24,41–46` · `test_smoke_feriado_chromium.py:479–490` [nao verificado]

O delta anexo contém só os três `smoke_feriado_chromium*.js` e os dois `test_smoke_*.py` indicados. Os cinco hashes de blob conferem com a cópia. A completude de `HEAD~1..HEAD` fica [nao verificado], pois a cópia veio sem metadados Git. `delta.diff:1`

## 03/12 10:21 · sessao 920ef28d466f · E4C-F5-82-FALTA · verificador · origem=Code

RESUMO — No RED_base, devem cair `chamados.tests.test_e4c_f5_82c3c_cartao_misto` pela recusa do POST e `api.tests.test_chamados_v2_destino` pela pergunta ausente no destino resolvido. [app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:431] [app/api/tests/test_chamados_v2_destino.py:73] Os três trechos `antes` ocorrem uma vez cada e as trocas compilam em memória. [app/chamados/views.py:1338] [app/api/views.py:2707] [app/api/views.py:1020] A lista inclui os três módulos com fixtures ajustadas e os quatro arquivos de código indicados no anexo. [app/chamados/tests/test_b8_smoke_portas.py:34] [app/chamados/tests/test_chamados_views_s109.py:118] [app/chamados/tests/test_regressao_etapa7.py:149] [app/chamados/services/fio.py:262] [app/chamados/views.py:1338] [app/api/views.py:1020] [app/templates/chamados/partials/_card_atendimento.html:202] A cópia não traz metadados Git. SHA pai, diff exato e execução dos testes Django [nao verificado]. [nao verificado]

```json
{
  "pai": "[nao verificado]",
  "modulos": [
    "chamados.tests.test_e4c_f5_82c3c_cartao_misto",
    "api.tests.test_chamados_v2_destino",
    "chamados.tests.test_b8_smoke_portas",
    "chamados.tests.test_chamados_views_s109",
    "chamados.tests.test_regressao_etapa7"
  ],
  "codigo_da_volta": [
    "app/api/views.py",
    "app/chamados/services/fio.py",
    "app/chamados/views.py",
    "app/templates/chamados/partials/_card_atendimento.html"
  ],
  "mutantes": [
    {
      "nome": "MUT_POST_WEB",
      "arquivo": "app/chamados/views.py",
      "antes": "    estado = recusa_da_solicitacao_de_correcao(d, request.POST.get('chamado_id'))",
      "depois": "    estado = None",
      "deve_cair": "chamados.tests.test_e4c_f5_82c3c_cartao_misto"
    },
    {
      "nome": "MUT_POST_REST",
      "arquivo": "app/api/views.py",
      "antes": "    estado = recusa_da_solicitacao_de_correcao(d, dados.get('chamado_id'))",
      "depois": "    estado = None",
      "deve_cair": "chamados.tests.test_e4c_f5_82c3c_cartao_misto"
    },
    {
      "nome": "MUT_HX_ALVO_VIVO",
      "arquivo": "app/api/views.py",
      "antes": "        alvo = chamado_que_lista(p, p.disputa)",
      "depois": "        alvo = p.disputa.chamado_id\n        if p.chamado_destino_id and p.chamado_destino.status_local in VIVOS:\n            alvo = p.chamado_destino_id",
      "deve_cair": "api.tests.test_chamados_v2_destino"
    }
  ]
}
```

## 03/12 10:17 · sessao 32dcfdc5df1b · RAZAO-DA-SOBRA · construtor · origem=Code

RESUMO: a c16 restaura a marca de espúria com a razão do juiz e corrige a comparação do espelho por linha. Os cenários #1/#2 passaram em memória. A suíte de 14 módulos e o HTML==PDF integral na c16 ficam [nao verificado]. (`templates/colaboradores/partials/_calendario_grade.html:135`, `ponto/tests/test_razao_sobra_leitores.py:108`, `ponto/tests/test_razao_sobra_c11_sem_banco.py:128`, `ponto/tests/test_razao_sobra_c11_sem_banco.py:145`)

| Item | Sítio | Causa | Correção | rc |
|---|---|---|---|---|
| (a) 10/11 e 11/11 | `ponto/tests/test_razao_sobra_leitores.py:108` | O `assertIn` comparava o dicionário inteiro, e o espelho acrescentava `hora`. | Comparar `batida_id`, `instante` e `razao` na linha do dia. `hora` é apresentação: o formatador compartilhado lê a hora lavrada ou extrai `HH:MM` do instante da própria ocorrência. (`ponto/services/espelho.py:874`, `escala/services/leitor_celula.py:180`) | `0` em sonda com o coletor em memória |
| (b) Com `pode_veredito` | `templates/colaboradores/partials/_calendario_grade.html:136`, `colaboradores/tests/test_espuria_tela_retratar_orfa.py:39` | Os títulos passaram a publicar só a razão. | Publicar a marca e a razão no título da batida e no do menu. As duas portas continuam cobertas pelo teste. | `0` em Jinja adaptado. Django [nao verificado] |
| (b) Sem `pode_veredito` | `templates/colaboradores/partials/_calendario_grade.html:136`, `colaboradores/tests/test_espuria_tela_retratar_orfa.py:46` | O título direto também passou a publicar só a razão. | Publicar a marca e a razão no título direto. O template usa `orfa` e `razao_orfa` já entregues pelo serviço. (`colaboradores/services/calendario.py:658`) | `0` em Jinja adaptado. Django [nao verificado] |

**RED e mutantes.** No espelho, apaguei em memória um campo de cada vez da ocorrência publicada, mantendo `hora`. Cada mutante derrubou os dois subtestes com `rc=1`. Na grade, removi a marca dos três títulos e, em outro mutante, removi a razão. Cada mutante derrubou os dois testes de publicação com `rc=1` na sonda adaptada. (`ponto/tests/test_razao_sobra_leitores.py:108`, `templates/colaboradores/partials/_calendario_grade.html:136`, `colaboradores/tests/test_espuria_tela_retratar_orfa.py:39`)

**Execução local.** Passaram 25 testes com `unittest`, incluindo #1/#2, quatro verificações AST da S3 com `unittest.TestCase` e cinco testes da grade na sonda Jinja. A renderização Django ficou bloqueada pela ausência de `django.template`. (`ponto/tests/test_razao_sobra_c11_sem_banco.py:128`, `ponto/tests/test_c7_razao_sobra_sem_banco.py:24`, `ponto/tests/test_razao_sobra_porta_pdf.py:174`, `ponto/tests/test_s3_leitor_nao_chama_motor.py:29`, `colaboradores/tests/test_espuria_tela_retratar_orfa.py:14`)

**Suíte com banco para o Code.** O anexo identifica dois módulos nas falhas e omite a lista completa do `--only` [nao verificado]. O comando recebe em `MODULOS_RED_C15` os 14 labels originais, separados por espaço. (`bin/suite.sh:26`, `bin/suite.sh:219`)

```bash
PYTHONDONTWRITEBYTECODE=1 ../bin/suite.sh \
  --dir /home/ronald/wt-codex-razao-da-sobra-121013 \
  --only "${MODULOS_RED_C15:?informe os 14 labels do --only original}"
```

```text
RAZAO-DA-SOBRA c16: restaurar a marca de espúria e conferir a ocorrência por linha

OBRA: RAZAO-DA-SOBRA
LEI-AKITA: origem=ata e projeção da ocorrência (app/escala/services/leitor_celula.py:191), testemunha=grade do calendário (app/templates/colaboradores/partials/_calendario_grade.html:135) e espelho (app/ponto/services/espelho.py:874), RED=red_c15 GREEN 4 falhas, quem-mais-le=PDF (app/relatorios/pdf_espelho.py:841) e supra (app/ponto/supra_juiz.py:539), juizes novos=0, padrao=Single Source of Truth
```

## 03/12 10:16 · sessao 3111aedcfda2 · INTERVALO-SEM-PREVISTO · sonda · origem=Code

**RESUMO** — (1) 41733 e 42642 têm escala 1648, tipo 35, `intervalo_indenizavel=True`, 720 min previstos e 0 marcos faltantes na ata atual. As quatro perguntas são anteriores à regeneração e o caminho pela ata é o mais compatível. `DADO RASPADO:3-9`, `app/chamados/services/fabrica_da_celula.py:52`, `app/ponto/services/cartorio.py:881`. (2) **66 abertas**, **26 na comp 11**, **0 sem dia**, **27 sem escala**. `DADO RASPADO:10-12`. (3) Mesma classe emissora de 40588 e contagem dessa classe **[nao verificado]**.

| Empresa | Abertas em dia com `intervalo_indenizavel=True` | Dessas, na comp 11 | Sem dia | Sem escala | Fonte |
|---|---:|---:|---:|---:|---|
| 2 | 28 | 9 | 0 | 19 | `DADO RASPADO:10` |
| 3 | 34 | 17 | 0 | 8 | `DADO RASPADO:11` |
| 4 | 4 | 0 | 0 | 0 | `DADO RASPADO:12` |
| **Total** | **66** | **26** | **0** | **27** | `DADO RASPADO:10-12` |

A comp 11 vai de 21/10 a 20/11/2026. As referências a `DADO RASPADO` contam a partir da linha `sonda_leitura`. `DADO RASPADO:10-12`.

| Chamado e célula do dia | Escala e ata atuais | Emissão registrada e regeneração (`−03:00`) |
|---|---|---|
| **41733**, célula **156953**, 28/11/2026 | Escala **1648**, tipo **35** (12×36), `True`, **720 min** (07:00–19:00), **0 min** de pausa prevista e **0** marcos faltantes. | Em 28/11, **63862** (`intervalo_saida`) às **12:30:12.132523** e **63911** (`intervalo_volta`) às **13:30:10.616600**. Regeneração em 03/12 às **09:41:26.607887**. `DADO RASPADO:3-5`. |
| **42642**, célula **156957**, 02/12/2026 | Escala **1648**, tipo **35** (12×36), `True`, **720 min** (07:00–19:00), **0 min** de pausa prevista e **0** marcos faltantes. | Em 02/12, **65807** (`intervalo_saida`) às **12:30:11.444188** e **65843** (`intervalo_volta`) às **13:30:11.993996**. Regeneração em 03/12 às **09:41:26.613451**. `DADO RASPADO:7-9`. |

**Caminho emissor.** Para os dois chamados, a hipótese mais compatível é **pela ata**. O DNA anterior guardado traz o tipo **297** e a pausa **12:00–13:00**. As perguntas saíram logo após o limite de **30 min** de cada marco, como prevê a fábrica pela ata. O repasse de `intervalo_ausente` exige a categoria e `marcos_faltantes` no contexto, ambos ausentes no retrato da sonda. O caminho efetivamente executado, os marcos faltantes e o valor cadastral no instante da emissão ficam **[nao verificado]**. `DADO RASPADO:3-9`, `app/chamados/services/fabrica_da_celula.py:52`, `app/ponto/services/cartorio.py:881`, `app/chamados/services/disputa_emissao.py:1149`.

**Comparação com 40588.** Pelo critério pedido, é preciso comprovar o **mesmo caminho emissor** e a **mesma falta de leitura de `TipoEscala.intervalo_indenizavel`**. No código, a fábrica decide pelos marcos vencidos da ata e o repasse decide pelos marcos do contexto. Ambos os trechos formam os motivos sem uma consulta explícita ao campo. O número demonstrado para os dois chamados é **4 perguntas anteriores à regeneração**. Os totais **66** e **26** medem o cadastro atual da escala. A coincidência com 40588 pelo critério completo e o número de perguntas dessa classe ficam **[nao verificado]**. `app/chamados/services/fabrica_da_celula.py:52`, `app/chamados/services/disputa_emissao.py:1149`, `app/escala/models.py:108`, `DADO RASPADO:3-12`.

## 03/12 10:16 · sessao 1a6a03c7f890 · ESCALA-NAO-DESCREVE · sonda · origem=Code

**RESUMO — col991, 11/2026.** (1) HE 100% em 02/11, 15/11 e 20/11, toda em feriado, com 0 de folga trabalhada e de HE noturna (`DADO RASPADO:15`, `:24`, `:29`, `:30`). (2) DiaPago soma **21h04min / 21,058994166666666 h** e o FechamentoMensal grava **21h04min / 21,06 h**. Ante as **21h00min / 21,00 h** do holerite, a diferença é **+0h04min** na exibição, **+0,058994166666666 h** pela soma diária e **+0,06 h** pelo fechamento. Diferença por dia com o holerite [nao verificado] (`ENUNCIADO:9`, `DADO RASPADO:4`, `:30`). (3) 01/11 ficou fora da soma, com **0 min / 0h00min / 0,0 h** (`DADO RASPADO:32`). (4) Reflexo de DSR gravado **0h00min / 0,0 h**. HE 100% e DSR no TXT arquivado [nao verificado] (`DADO RASPADO:4`, `:31`, `:37`). (5) Falta gravada **0h00min / 0,00 h**, sem datas de falta (`DADO RASPADO:4`, `:30`).

| Data | HE 100% (min) | HE 100% (h+min) | HE 100% (h decimal) | Feriado (min) | Folga trabalhada (min) | HE noturna (min) | Fonte |
|---|---:|---:|---:|---:|---:|---:|---|
| 21/10 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:5` |
| 23/10 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:6` |
| 24/10 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:7` |
| 25/10 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:8` |
| 26/10 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:9` |
| 27/10 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:10` |
| 28/10 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:11` |
| 30/10 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:12` |
| 31/10 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:13` |
| 01/11 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:14` |
| **02/11** | **423** | **7h03min** | **7,042927222222222** | **423** | 0 | 0 | `DADO RASPADO:15` |
| 03/11 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:16` |
| 04/11 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:17` |
| 06/11 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:18` |
| 07/11 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:19` |
| 09/11 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:20` |
| 10/11 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:21` |
| 11/11 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:22` |
| 13/11 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:23` |
| **15/11** | **422** | **7h02min** | **7,026201944444444** | **422** | 0 | 0 | `DADO RASPADO:24` |
| 16/11 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:25` |
| 17/11 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:26` |
| 18/11 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:27` |
| **20/11** | **419** | **6h59min** | **6,989865** | **419** | 0 | 0 | `DADO RASPADO:28` |
| **Soma DiaPago** | **1.264** | **21h04min** | **21,058994166666666** | **1.264** | 0 | 0 | `DADO RASPADO:30` |
| **FechamentoMensal** | **1.264** | **21h04min** | **21,06** | **1.264** | 0 | 0 | `DADO RASPADO:4` |

- **DSR.** O FechamentoMensal `6051` e o ajuste DiaPago `3135324` registram **0h00min / 0,0 h** de reflexo. O fechamento registra **4 semanas OK e 1 perdida**. (`DADO RASPADO:4`, `:31`; [app/ponto/models.py:468](/home/ronald/codex_ws/29af96c2e617238189c56a9f2c1edf3a359b697d/app/ponto/models.py:468))
- **TXT.** A sonda aponta o código **0200**, tipo **horas**, no cadastro atual de HE 100% diurna, HE de feriado diurna e folga trabalhada diurna. O exportador da cópia deixa o cálculo do reflexo de DSR para o Domínio. A sonda não encontrou registro do TXT para a empresa atual e a competência, então as linhas e quantidades efetivamente exportadas de HE 100% e DSR ficam [nao verificado]. (`DADO RASPADO:33–37`; [app/folha/export.py:453](/home/ronald/codex_ws/29af96c2e617238189c56a9f2c1edf3a359b697d/app/folha/export.py:453), [app/folha/export.py:467](/home/ronald/codex_ws/29af96c2e617238189c56a9f2c1edf3a359b697d/app/folha/export.py:467))

`DADO RASPADO` conta as linhas do bloco fornecido a partir de `sonda_leitura`, incluindo a linha em branco. `ENUNCIADO` conta as linhas do pedido a partir de `OBRA`. Os minutos inteiros seguem a apresentação h+min da sonda. Dias sem linha no trecho fornecido ficam [nao verificado].

## 03/12 10:13 · sessao 2c05ca2db878 · TELA-VOLTA-AO-CONTEXTO · leitura · origem=Code

**RESUMO: 75 views administrativas inventariadas. 70 têm pelo menos um fluxo sem o contexto completo, 11 podem redirecionar para destino recebido sem validação equivalente à do Django, e 1 usa a validação de host e protocolo.** `app/core/portas_da_tela.py:103`, `app/core/respostas.py:63`, `app/chamados/views.py:56`, `app/ponto/views.py:3602`

A unidade é **uma view de escrita**, incluindo os verbos que ela despacha e os clientes JavaScript que consomem JSON. O recorte cobre regularização de chamados, ponto, ausências, HE, fechamento, folgas, escala, agenda, cobertura e férias. Criar e editar calendário de folgas são duas rotas da mesma view. A leitura é estática. A execução no navegador e a correspondência do checkout com o hash informado ficam [nao verificado]. `app/core/portas_da_tela.py:103`, `app/config/urls.py:26`, `app/escala/urls.py:36`

**Como ler.** **SEM** marca perda de pelo menos um dos quatro elementos aplicáveis em um fluxo da porta, mesmo quando parte do contexto sobrevive. `—` indica que a resposta não transporta o campo. `Em tela` indica permanência no DOM de origem. `Scroll da base` depende de um evento de submit e do mesmo path no POST clássico. Em HTMX, a base restaura a janela e o scroll de um alvo com `id`. Nas portas que usam `resposta_acao`, **302** descreve o ramo clássico. O ramo HTMX devolve **204 + `HX-Trigger`**. `app/templates/base.html:401`, `app/templates/base_app.html:157`, `app/core/respostas.py:63`

| Porta | Arquivo:linha | Devolve para | Colab | Mês/ano | Filtros | Posição | `next` validado |
|---|---|---|---|---|---|---|---|
| **SEM** · Detalhe local: responder, aprovar exceção, aceitar folga de limbo, corroborar/realocar escala, pedir confirmação, regularizar disputa, aplicar declaração, validar/recusar/corrigir pergunta, decidir geofence | `app/chamados/views.py:359` | 302 ao detalhe local por padrão. Validar, recusar e corrigir podem renderizar só o cartão em HX. `app/chamados/views.py:394`, `:419`, `:434`, `:475`, `:531`, `:546` | Pelo chamado ou cartão | Em tela no cartão | Em tela no cartão. O 302 padrão perde a query | Cartão no lugar em HX. Scroll condicional no clássico | POST `next_url`, teste de prefixo apenas. `app/chamados/views.py:56` |
| **SEM** · Fio completo: responder/mudar status, decidir proposta de escala, pedidos de confirmação, atos de disputa e geofence | `app/chamados/views.py:667` | 302 ao fio do colaborador ou render do fragmento de modal, conforme o verbo. `app/chamados/views.py:675`, `app/chamados/services/fio.py:645`, `:660`, `:684`, `:709`, `:874` | Sim | — | O 302 descarta a query de origem | Scroll da base no mesmo path. Ramo de fragmento pode devolver o modal como documento | GET `next`/`voltar` sem validação no **link** Voltar. O POST não o usa. `app/chamados/views.py:698`, `app/templates/chamados/fio_colaborador.html:10` |
| **SEM** · Modal do fio: responder/mudar status, validar/recusar/corrigir, regularizar/reabrir disputa, iniciar disputa de órfãos, decidir proposta e geofence | `app/chamados/views.py:877` | Render HX do fio no painel lateral. `app/chamados/views.py:935`, `:959`, `app/chamados/services/fio.py:645`, `:700`, `:732`, `:791`, `:809` | Sim | Em tela, se aplicável | Central em tela. O render recompõe `modo` pela query do POST | Scroll do alvo. Geofence pede foco no **próximo** chamado. `app/templates/chamados/partials/modal_fio.html:69`, `:543` | — |
| **SEM** · Conferir data da pergunta | `app/chamados/views.py:1295` | HX 204, `hx-swap="none"`. Clássico 302 ao Referer ou `/`. `app/chamados/views.py:1317`, `app/templates/chamados/partials/modal_fio.html:175` | Em tela no HX, variável no 302 | Idem | Idem | Em tela no HX. Sem âncora no 302 | `HTTP_REFERER` sem validação no clássico. `app/core/respostas.py:70` |
| **SEM** · Reabrir ou recobrar disputa pela supervisão | `app/chamados/views.py:1375` | 302 ao detalhe local ou render HX do modal do mesmo colaborador. `app/chamados/views.py:1399` | Sim | Em tela no HX | Em tela no HX. 302 sem query | Painel em HX. 302 sem âncora | O formulário do modal envia `next_url`, que a view ignora. `app/templates/chamados/partials/modal_fio.html:405` |
| **SEM** · Encerrar disputa e decidir perguntas selecionadas | `app/chamados/views_disputa_admin.py:63` | Render de `chamados/disputa_admin.html` na URL do POST. `app/chamados/views_disputa_admin.py:43`, `:110` | Sim | — | Só `app=1` no formulário, quando presente | Sem foco na disputa selecionada. `app/templates/chamados/disputa_admin.html:14` | — |
| Validar inline na Central | `app/chamados/views_cobrar.py:145` | JSON e aviso. O JS só pede refresh da lista se o alvo tiver `hx-get`, ausente no contêiner da Central. `app/chamados/views_cobrar.py:231`, `app/templates/chamados/partials/_lista_chamados.html:143`, `:163`, `app/templates/chamados/painel_gestao.html:237` | Em tela | Em tela | Em tela | Em tela no retorno imediato | — |
| **SEM** · Validar lote pelo Copiloto | `app/chamados/views_cobrar.py:250` | JSON, resultado no chat. `app/chamados/views_cobrar.py:283`, `app/templates/core/_copiloto.html:247` | Em tela de origem, lote múltiplo | Em tela | Em tela | Chat rola ao fim. `app/templates/core/_copiloto.html:157` | — |
| Validar lote pela prévia da Central | `app/chamados/views_cobrar.py:390` | Render HX do resultado no lugar da prévia. `app/chamados/views_cobrar.py:404`, `app/templates/chamados/partials/_lote_preview.html:21` | Origem em tela, lote múltiplo | Em tela | Em tela | Mesmo painel e alvo | — |
| **SEM** · Criar lote de regularização externa | `app/chamados/views_regularizacao.py:42` | 302 ao editor do lote. `app/chamados/views_regularizacao.py:55` | Pelo lote | — | — | Troca de página | — |
| **SEM** · Adicionar, corrigir ou retirar marcação dentro do lote externo | `app/chamados/views_regularizacao.py:74` | 302 ao editor. `app/chamados/views_regularizacao.py:102`, `:131` | Pelo lote | — | — | Scroll da base, sem foco no item | — |
| **SEM** · Remover item do lote externo | `app/chamados/views_regularizacao.py:137` | 302 ao editor. `app/chamados/views_regularizacao.py:148` | Pelo lote | — | — | Scroll da base, sem foco no item | — |
| **SEM** · Enviar lote externo ao colaborador | `app/chamados/views_regularizacao.py:154` | 302 ao painel de regularizações do colaborador. `app/chamados/views_regularizacao.py:182` | Sim | — | — | Troca de página | — |
| **SEM** · Cobrar pergunta pelo dia do calendário | `app/chamados/views_cobrar.py:324` | 302 por `volta`, padrão ficha do colaborador. `app/chamados/views_cobrar.py:342`, `app/templates/ponto/partials/_veredito_dia.html:19` | Sim na ficha | — no formulário do calendário | — | Sem foco no dia | POST `volta` sem validação. Recusas antecipadas admitem Referer. `app/chamados/views_cobrar.py:331` |
| **SEM** · Regularização manual no diagnóstico do colaborador | `app/colaboradores/views.py:3025` | 302 ao Painel Situacional sem query. `app/colaboradores/views.py:3063`, `:2643` | — | — | Perde período/filtros do painel | Fecha o contexto do colaborador | — |
| **SEM** · Inverter tipo de marcação | `app/ponto/views.py:3443` | 302 por `volta`. Na grade, ficha. Na fila de flip, a própria fila. Padrão da view, espelho por `colab`. `app/ponto/views.py:3450`, `app/colaboradores/views.py:2032`, `app/templates/ponto/flip_fila.html:16` | Sim na ficha/espelho. Fila sem seleção | — | Só `dias` na fila de flip | Sem foco na marcação | POST `volta` sem validação. Referer na recusa de permissão |
| **SEM** · Retratar marcação | `app/ponto/views.py:3457` | 302 por `volta`. Grade envia ficha. Padrão, espelho por `colab`. `app/ponto/views.py:3465`, `app/templates/colaboradores/partials/_calendario_grade.html:134` | Sim | — | — | Sem foco na marcação | POST `volta` sem validação. Referer na recusa de permissão |
| **SEM** · Desfazer retratação | `app/ponto/views.py:3469` | Mesmo retorno da retratação. `app/ponto/views.py:3476`, `app/templates/colaboradores/partials/_calendario_grade.html:134` | Sim | — | — | Sem foco na marcação | POST `volta` sem validação. Referer na recusa de permissão |
| **SEM** · Decidir par-relâmpago | `app/ponto/views.py:3482` | 302 a Cadastro × Realidade. `app/ponto/views.py:3489`, `:3503` | — | — | — | Scroll da base, sem âncora na linha | — |
| **SEM** · Resolver dia ou lote: trabalhou, faltou, justificou/abonou | `app/ponto/views.py:3521` | 302 por `volta`. Grade e diagnóstico mandam a ficha. Sem `volta`, espelho com `colab`, mês e ano do primeiro dia recebido. `app/ponto/views.py:3541`, `app/colaboradores/views.py:2032`, `app/colaboradores/services/drawer.py:162` | Sim | Só no fallback. É o mês do ato | Perde modo, dia em foco e demais filtros da grade | Sem foco na célula | POST `volta` sem validação. Referer nas recusas sem destino |
| **SEM** · Tornar feriado dia de trabalho | `app/ponto/views.py:3596` | 302 para `volta` validado. A grade manda ficha do colaborador, também usada como fallback. `app/ponto/views.py:3602`, `:3621`, `app/colaboradores/views.py:2037` | Sim | — | — | Sem âncora na célula | **Sim**, host atual e protocolo. `app/ponto/views.py:3604` |
| **SEM** · Aprovar justificativa | `app/ponto/views.py:1943` | 302 à fila de justificativas. `app/ponto/views.py:1950` | — | — | Perde `status`, `empresa`, `q`. `app/ponto/views.py:1732` | Perde painel do item | — |
| **SEM** · Rejeitar justificativa | `app/ponto/views.py:1955` | 302 à fila de justificativas. `app/ponto/views.py:1962` | — | — | — | Perde painel do item | — |
| **SEM** · Aprovar justificativas em lote | `app/ponto/views.py:1795` | 302 à fila de justificativas. `app/ponto/views.py:1888` | — | — | — | Scroll da base, sem seleção do lote | — |
| **SEM** · Rejeitar justificativas em lote | `app/ponto/views.py:1891` | 302 à fila de justificativas. `app/ponto/views.py:1940` | — | — | — | Scroll da base, sem seleção do lote | — |
| **SEM** · Materializar saída retroativa | `app/ponto/views.py:3289` | 302 à fila no aceite. Recusa volta ao formulário `jid`. `app/ponto/views.py:3330` | Pelo `jid` só na recusa | — | — | Sem foco na fila | — |
| **SEM** · Lançar ausência ou abono | `app/ponto/views.py:2505` | 302 ao formulário de lançamento. Há recusas por render da página. `app/ponto/views.py:2607`, `:2632` | — | — | — | Scroll da base, sem foco no lançamento | — |
| **SEM** · Aprovar ausência | `app/ponto/views.py:2774` | 302 à lista de ausências. `app/ponto/views.py:2832` | — | — | — | Perde painel | — |
| **SEM** · Rejeitar ausência | `app/ponto/views.py:2858` | 302 à lista de ausências. `app/ponto/views.py:2893` | — | — | — | Perde painel | — |
| **SEM** · Cancelar ausência individual | `app/ponto/views.py:2901` | 302 à lista de ausências. `app/ponto/views.py:2923` | — | — | — | Perde painel | — |
| **SEM** · Declarar/editar horário de ausência parcial | `app/ponto/views.py:2840` | 302 à lista de ausências. `app/ponto/views.py:2846`, `:2854` | — | — | — | Perde painel | — |
| **SEM** · Editar ausência | `app/ponto/views.py:2934` | O drawer faz POST com `HX-Request`, recebe 204 e recarrega a mesma URL. Clássico 302 à lista sem query. `app/ponto/views.py:2998`, `app/templates/ponto/ausencias.html:257` | Reabre o registro se a linha ainda existir | Sim no reload | Sim no reload | Reabre condicionalmente pelo ID, sem restaurar a posição interna. `app/templates/ponto/ausencias.html:201` | — |
| **SEM** · Anexar/substituir documento de ausência | `app/ponto/views.py:2169` | 302 à lista de ausências. `app/ponto/views.py:2191` | — | — | — | Perde painel | — |
| **SEM** · Reverter rejeição de ausência | `app/ponto/views.py:2744` | 302 por `volta` ou à lista. O template pede `volta_url`, que a view do painel não fornece. `app/ponto/views.py:2756`, `:2111`, `app/templates/ponto/partials/painel_ausencia.html:294` | — no retorno padrão | — | — | Perde painel | POST `volta` sem validação |
| **SEM** · Aprovar ausências em lote | `app/ponto/views.py:2384` | JSON, depois reload da URL atual. `app/ponto/views.py:2420`, `app/templates/ponto/ausencias.html:308` | Se já filtrado na URL | Sim, pela URL | Sim, pela URL | Seleção e posição do lote sem restauro explícito | — |
| **SEM** · Rejeitar ausências em lote | `app/ponto/views.py:2425` | JSON, depois reload da URL atual. `app/ponto/views.py:2456`, `app/templates/ponto/ausencias.html:321` | Se já filtrado na URL | Sim, pela URL | Sim, pela URL | Seleção e posição do lote sem restauro explícito | — |
| **SEM** · Cancelar ausências em lote | `app/ponto/views.py:2461` | JSON, depois reload da URL atual. `app/ponto/views.py:2500`, `app/templates/ponto/ausencias.html:278` | Se já filtrado na URL | Sim, pela URL | Sim, pela URL | Seleção e posição do lote sem restauro explícito | — |
| **SEM** · Decidir HE de um dia | `app/ponto/views.py:515` | 302 por `voltar` ou para Gestão de HE. A tela envia `get_full_path`. `app/ponto/views.py:540`, `app/templates/ponto/gestao_he.html:260` | Se `colab` já estava na URL | Pela query | Pela query | Sem foco novo. `form.submit()` passa fora do listener de scroll. `app/templates/ponto/gestao_he.html:422` | POST `voltar` sem validação |
| **SEM** · Recusar/dar ciência de HE em lote | `app/ponto/views.py:565` | 302 por `voltar` ou para Gestão de HE. `app/ponto/views.py:588`, `app/templates/ponto/gestao_he.html:76`, `:150` | Se já filtrado na URL | Pela query | Pela query | Sem foco novo. Envio por `form.submit()`. `app/templates/ponto/gestao_he.html:349`, `:359` | POST `voltar` sem validação |
| **SEM** · Autorizar HE do período | `app/ponto/views.py:744` | 302 por `voltar` retransmitido pela prévia. `app/ponto/views.py:667`, `:784`, `app/templates/ponto/gestao_he_periodo_previa.html:86` | Se já filtrado na URL | Pela query | Pela query | A prévia troca o path e envia por `form.submit()`. `app/templates/ponto/gestao_he_periodo_previa.html:111` | POST `voltar` sem validação |
| **SEM** · Recalcular fechamento | `app/ponto/views.py:1258` | 302 a `/ponto/fechamento/`. `app/ponto/views.py:1272`, `:1285` | — | Sim | Só `empresa` | Sem alvo para reabrir linha/painel | — |
| **SEM** · Aprovar fechamento em lote | `app/ponto/views.py:1289` | 302 ao fechamento. `app/ponto/views.py:1411` | — | Sim | Só `empresa` | Sem foco no lote | — |
| **SEM** · Reavaliar fechamentos vazios | `app/ponto/views.py:1415` | 302 ao fechamento. `app/ponto/views.py:1460` | — | Sim | Só `empresa` | Sem foco no lote | — |
| **SEM** · Reabrir fechamento de um colaborador | `app/ponto/views.py:1466` | 302 ao fechamento geral. `app/ponto/views.py:1487` | — | Sim | Só `empresa` | Perde painel do colaborador | — |
| **SEM** · Aprovar fechamento de um colaborador | `app/ponto/views.py:1493` | 302 ao fechamento geral. `app/ponto/views.py:1548` | — | Sim | Só `empresa` | Perde painel do colaborador | — |
| **SEM** · Reabrir competência | `app/ponto/views.py:1552` | 302 ao fechamento. `app/ponto/views.py:1580` | — | Sim | Só `empresa` | Sem foco explícito | — |
| Lançar/retirar folga individual na grade | `app/escala/views_plano_folgas.py:103` | JSON, JS repinta a mesma célula. `app/escala/views_plano_folgas.py:156`, `app/templates/escala/plano_folgas.html:144` | Mesma linha | Em tela | Em tela | Mesma célula | — |
| Aplicar folgas em lote na grade | `app/escala/views_plano_folgas.py:161` | JSON, JS repinta as células aceitas. `app/escala/views_plano_folgas.py:207`, `app/templates/escala/plano_folgas.html:203` | Mesmas linhas | Em tela | Em tela | Mesma grade | — |
| Vincular calendário de folga ao colaborador | `app/colaboradores/views.py:218` | HX 200 com aviso e `hx-swap="none"`. JSON para cliente comum. `app/colaboradores/views.py:257`, `app/templates/colaboradores/partials/painel_vinculo.html:191` | Em tela no fluxo HX | Em tela | Em tela | Mesmo painel no fluxo HX | — |
| **SEM** · Aplicar calendário de folga ao tipo de escala | `app/escala/views.py:379` | JSON de resultado. Cliente de tela [nao verificado]. `app/escala/views.py:425`, `app/escala/urls.py:39` | — | — | — | Sem posição na resposta | — |
| **SEM** · Criar/editar calendário de folgas | `app/escala/views.py:319` | 302 à lista de calendários. Na recusa, volta ao `request.path`. `app/escala/views.py:363` | — | — | — | Sem foco no calendário salvo | — |
| **SEM** · Corroborar régua em Cadastro × Realidade | `app/escala/views.py:459` | 302 à lista. `app/escala/views.py:443`, `:455` | — | — | — | Scroll da base, sem alvo da linha | — |
| **SEM** · Realocar pela régua em Cadastro × Realidade | `app/escala/views.py:466` | 302 à lista. `app/escala/views.py:455`, `:475` | — | — | — | Scroll da base, sem alvo da linha | — |
| **SEM** · Aplicar proposta de escala da lista | `app/escala/views.py:479` | 302 à lista. `app/escala/views.py:511` | — | — | — | Scroll da base, sem alvo da linha | — |
| **SEM** · Corrigir vínculo de posto | `app/colaboradores/views.py:328` | Render HX da linha ou 302 a Vínculos. `app/colaboradores/views.py:392`, `:394`, `app/templates/colaboradores/partials/painel_vinculo.html:112` | No HX | Em tela no HX | Em tela no HX. 302 sem query | Mesma linha no HX. Sem foco no 302 | — |
| **SEM** · Corrigir vínculo de escala ou enviar para aceite | `app/colaboradores/views.py:398` | Render da linha no aceite e no HX. Ramo clássico comum 302 a Vínculos. `app/colaboradores/views.py:450`, `:473` | No render | Em tela no HX | Em tela no HX. 302 sem query | Mesma linha no HX. Sem foco no 302 | — |
| **SEM** · Criar bloco de agenda | `app/colaboradores/views.py:2338` | JSON. Cliente recria o editor do mesmo dia. `app/colaboradores/views.py:2381`, `app/templates/colaboradores/partials/agenda_edit_dia.html:176`, `:217` | Sim | Pelo dia editado | Página de fundo em tela | O editor é substituído inteiro | — |
| **SEM** · Remover bloco de agenda, `DELETE` | `app/colaboradores/views.py:2392` | JSON. Cliente recria o editor do mesmo dia. `app/colaboradores/views.py:2412`, `app/templates/colaboradores/partials/agenda_edit_dia.html:197`, `:217` | Sim | Pelo dia editado | Página de fundo em tela | O editor é substituído inteiro | — |
| **SEM** · Enviar agenda para aceite | `app/colaboradores/views.py:2417` | JSON. Cliente fecha o modal. `app/colaboradores/views.py:2469`, `app/templates/colaboradores/partials/agenda_modal.html:201` | Sai do modal do colab | Perde semana do modal | Página de fundo em tela | Fecha o modal | — |
| **SEM** · Designar cobertura | `app/ponto/views.py:3220` | JSON. Cliente fecha o modal e dispara refresh do painel ou reload. `app/ponto/services/cobertura.py:22`, `app/templates/core/painel_operacional.html:423`, `:431` | Sem foco no titular/substituto | Sem a janela do modal | Página de fundo ou URL atual | Fecha o modal | — |
| **SEM** · Desvincular colaborador de uma escala | `app/escala/views.py:259` | JSON `ok`. Cliente de tela [nao verificado]. `app/escala/views.py:282`, `app/escala/urls.py:33` | — | — | — | Sem posição na resposta | — |
| **SEM** · Agendar férias | `app/ferias/views.py:288` | Render HX da seção de férias ou 302 ao saldo do colab. `app/ferias/views.py:329`, `:876` | Sim | Em tela no HX | Em tela no HX. 302 sem query | Seção em HX. Clássico sem foco | — |
| **SEM** · Cancelar agendamento de férias | `app/ferias/views.py:348` | Seção HX ou 302 ao saldo. `app/ferias/views.py:366` | Sim | Em tela no HX | Em tela no HX. 302 sem query | Seção em HX. Clássico sem foco | — |
| **SEM** · Cancelar férias como admin | `app/ferias/views.py:371` | Seção HX ou 302 ao saldo. `app/ferias/views.py:382` | Sim | Em tela no HX | Em tela no HX. 302 sem query | Seção em HX. Clássico sem foco | — |
| **SEM** · Corrigir férias concluídas | `app/ferias/views.py:420` | Seção HX ou 302 ao saldo. `app/ferias/views.py:430` | Sim | Em tela no HX | Em tela no HX. 302 sem query | Seção em HX. Clássico sem foco | — |
| **SEM** · Corrigir datas de férias como admin | `app/ferias/views.py:470` | Seção HX ou 302 ao saldo. `app/ferias/views.py:493` | Sim | Em tela no HX | Em tela no HX. 302 sem query | Seção em HX. Clássico sem foco | — |
| **SEM** · Cancelar férias em massa | `app/ferias/views.py:574` | 302 ao próprio can

[truncado em 20000 de 23704 caracteres]

## 03/12 10:13 · sessao 5b4370a4feb6 · E4C-F5-82-FALTA · construtor · origem=Code

RESUMO — c18 aplica a regra do cartão inteiro aos POSTs web e API e usa a âncora do fio para listar a pergunta no destino terminal. [app/chamados/services/fio.py:262] [app/chamados/views.py:1338] [app/api/views.py:1020] [app/api/views.py:2707]

| Item | Sítio | RED | rc sem cura / com cura / mutante |
|---|---|---|---|
| POST web | `app/chamados/views.py:1338`, `app/api/views.py:2707` | Com `p1` pendente em outra disputa, a web recusa como a API e preserva a resposta de `p2` e o contador. `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:431` | `1 / 0 / 1` |
| Âncora da lista | `app/chamados/services/fio.py:97`, `app/api/views.py:1020` | O destino resolvido lista a pergunta e oferece correção. O pai fica sem pergunta e sem botão. `app/api/tests/test_chamados_v2_destino.py:73` | `1 / 0 / 1` |

Os rc são de ensaios em memória com as funções da cópia e dependências de banco substituídas. No mutante web, troquei a chamada à guarda por `estado = None`. O contador passou de `1` para `2` e a data da resposta foi limpa. No mutante da lista, restaurei o desvio `HX-ALVO-VIVO` para o pai. O destino voltou a listar `[]` com o botão ativo. A execução dos testes Django e a certificação pelo Code e pelo opus estão [nao verificado]. [app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:446] [app/api/tests/test_chamados_v2_destino.py:81] [nao verificado]

O formulário web envia o `chamado_id` já aceito pela API. Sem ID, a solicitação procura um cartão vinculado elegível. Sem cartão, a guarda recusa. Atualizei três fixtures antigas para exercitar disputas vinculadas. A lista da API preserva a seleção pelo C6 e usa a âncora do fio para o agrupamento. [app/templates/chamados/partials/_card_atendimento.html:202] [app/chamados/services/fio.py:262] [app/chamados/tests/test_b8_smoke_portas.py:34] [app/chamados/tests/test_chamados_views_s109.py:118] [app/chamados/tests/test_regressao_etapa7.py:149] [app/api/views.py:998] [app/api/views.py:1020]

**Quem mais lê (`rg`)**

- `pode_solicitar_correcao` é lido pelo montador web, pelo GET da API e pela guarda comum dos POSTs web e REST. O formulário consome o resultado do montador. [app/chamados/services/fio.py:551] [app/api/views.py:1162] [app/chamados/services/fio.py:277] [app/chamados/views.py:1320] [app/api/views.py:2707] [app/templates/chamados/partials/_card_atendimento.html:199]
- A lista `perguntas_disputa` é lida pelo cartão web, pelo modal e pela projeção de proposta no fio. A API agrupa pela mesma `chamado_que_lista` usada na carga do fio. [app/templates/chamados/partials/_card_atendimento.html:76] [app/templates/chamados/partials/modal_fio.html:159] [app/chamados/services/proposta_no_fio.py:75] [app/api/views.py:1020] [app/chamados/services/fio.py:368]

```text
Unifica a guarda de correção e a âncora da lista da API

OBRA: E4C-F5-82-FALTA
LEI-AKITA (origem=app/chamados/services/fio.py:97 e :254,
testemunha=app/chamados/services/fio.py:277 e :368,
RED=app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:431 e app/api/tests/test_chamados_v2_destino.py:73,
quem-mais-le=app/chamados/views.py:1320, app/api/views.py:1020, :1162 e :2707, app/chamados/services/fio.py:551,
juizes novos=0, padrao=Single Source of Truth)
```

## 03/12 10:11 · sessao bedd284ed2fe · INTERVALO-SEM-PREVISTO · leitura · origem=Code

RESUMO — O emissor pela ata lê a célula, mas não aplica `TipoEscala.intervalo_indenizavel`. O repasse de `intervalo_ausente` aceita os marcos do chamado sem conferi-los na célula. Qual caminho gerou as perguntas dos chamados 41733 e 42642, a classe dos dois casos e o total nas empresas 2, 3 e 4 estão [nao verificado]. `app/chamados/services/fabrica_da_celula.py:52`, `app/chamados/services/disputa_emissao.py:1149`

### Mapa do emissor

| Caminho | O que a cópia faz |
|---|---|
| **Cartório → fábrica pela ata** | O cartório chama `perguntar_pela_celula`. A fábrica lê `_ata_do_dia` → `_marcos_faltantes` → `grade_da_celula`, usa os marcos `missing` e converte saída e volta em `intervalo_saida` e `intervalo_volta`. A lista ainda passa pelo teto de vencimento antes de chegar a `gerar_perguntas_disputa` → `PerguntaDisputa.abrir`. Esse caminho lê a célula e deixa passar motivos de intervalo sem consultar a flag. `app/ponto/services/cartorio.py:1073`, `app/chamados/services/fabrica_da_celula.py:52`, `app/chamados/services/fabrica_da_celula.py:172`, `app/chamados/services/declaracao_texto.py:43`, `app/chamados/services/declaracao_texto.py:101`, `app/chamados/services/declaracao_texto.py:131`, `app/chamados/services/disputa_emissao.py:453` |
| **Repasse de chamados órfãos** | O ramo `intervalo_ausente` lê `contexto_json.marcos_faltantes`, deriva o motivo e chama `_criar_pergunta_se_couber`. A função checa cobertura por ausência e deduplicação, depois chama `PerguntaDisputa.abrir`. O ramo seguinte, de `batida_ausente` de dia passado com marcos nomeados, consulta a ata. `app/chamados/services/disputa_emissao.py:736`, `app/chamados/services/disputa_emissao.py:837`, `app/chamados/services/disputa_emissao.py:1149`, `app/chamados/services/disputa_emissao.py:1180` |
| **Porta comum** | `PerguntaDisputa.abrir` chega a `_nascer`, que resolve o dia do fato e busca a célula por colaborador e dia. Usa a célula para identidade e vínculo da pergunta, sem exigir que o marco de intervalo ainda esteja previsto e sem ler a flag. O comando `detectar_intervalo_ausente` lê DNA e ata para detectar furos, mas seu ramo de emissão foi aposentado. `app/chamados/models.py:3241`, `app/chamados/models.py:3345`, `app/chamados/models.py:3363`, `app/chamados/models.py:3483`, `app/ponto/management/commands/detectar_intervalo_ausente.py:46`, `app/ponto/management/commands/detectar_intervalo_ausente.py:150` |

**Onde aplicar O49 e a célula soberana.** Na seleção de `intervalo_saida` e `intervalo_volta`, o emissor deve resolver `escala_vigente(colaborador, dia)`, que dá precedência à geradora da célula dentro da vigência, e ler `tipo_escala.intervalo_indenizavel`. Para os motivos ainda elegíveis, o marco precisa existir no DNA do dia e estar faltante na ata. O ponto comum para conferir isso na cobrança automática é depois de resolver a célula do fato em `_nascer`, antes de inserir ou reapontar. O DNA guarda o tipo e os pares de pausa, mas o produtor não congela a flag. `app/docs/LEIS.md:79`, `app/escala/models.py:108`, `app/escala/servico_jornada.py:15`, `app/escala/alimentacao.py:269`, `app/ponto/management/commands/gerar_celulas.py:85`, `app/chamados/models.py:3363`

**Por que pode escapar.** Uma escala com a flag ligada ainda pode ter horários de pausa no DNA, pois `marcos_do_dia` suprime esses horários pelo modo de duração. A fábrica pela ata pode cobrar a pausa se a lâmpada estiver apagada, e o repasse pode cobrar um marco que só consta no contexto do chamado. Se a ata já estava sem faltantes quando a pergunta nasceu, o caminho pela ata não explica a emissão. O dado dos dois chamados não traz a ata da época, o contexto nem os carimbos necessários para atribuir a execução a um desses caminhos [nao verificado]. `app/escala/models.py:243`, `app/escala/models.py:326`, `app/chamados/services/declaracao_texto.py:131`, `app/chamados/services/disputa_emissao.py:1157`

### Comparação com 40588

No 40588, as perguntas 61520 e 61521 nasceram às 12:36, quando a célula 122468 previa a pausa de 11:00–12:00. Às 12:42, a regeneração retirou a pausa. Isso caracteriza **ÓRFÃ-DE-REGENERAÇÃO**. `app/docs/BACKLOG.md:2755`

A sonda compara `criada_em` da pergunta com `regenerada_em` da **célula do dia perguntado**. `criada_em < regenerada_em` torna a pergunta candidata à mesma classe. Para fechar o diagnóstico, é preciso evidência de que o marco cobrado existia e foi retirado. `criada_em > regenerada_em` exclui a última regeneração como causa de uma pergunta já existente. Empate, ausência de célula ou falta de carimbo de emissão deixam a comparação inconclusiva. A sonda também mostra `editada_em` e `dna_anterior`, que guarda só a versão imediatamente anterior à última regeneração. Para 41733 e 42642, **mesma classe ou outra permanece [nao verificado]**. `app/chamados/models.py:3494`, `app/escala/models.py:1725`, `app/ponto/portas/celula.py:305`

### Sonda somente leitura

Cole o bloco na entrada do `manage.py shell` da cópia, com Python em modo `-B`, sem gravar o script em arquivo. A sonda abre uma transação PostgreSQL `READ ONLY`. A sintaxe foi conferida em memória. Execução com banco, PKs e totais de produção [nao verificado]. `app/config/settings/prod.py:9`

`PerguntaDisputa` não tem coluna `criada_em` na cópia. A saída usa esse rótulo para o primeiro `LogAuditoria.criado_em` com `acao='pergunta_emitida'` e o PK da pergunta. É o carimbo de auditoria do nascimento, em hora local. Se a trilha faltar, a saída marca `[nao verificado]`. `app/chamados/models.py:2863`, `app/chamados/models.py:3486`, `app/core/models.py:295`, `app/core/models.py:307`, `app/config/settings/base.py:94`

Para o censo, **ABERTA** significa sem materialização e sem validação vigente. Isso inclui perguntas aguardando resposta e respostas sem desfecho. É uma leitura do estado gravado. A vitalidade C6 é uma medida distinta, cujo caminho pode importar constantes do cálculo. O censo usa a empresa do colaborador e a data do fato, com total geral e recorte da competência 11/2026 pelo corte de cada empresa. `app/chamados/models.py:3966`, `app/chamados/models.py:4021`, `app/chamados/models.py:4050`, `app/chamados/juizes.py:1479`, `app/chamados/juizes.py:2036`, `app/colaboradores/models.py:321`, `app/ponto/janelas.py:54`

```python
import json
import logging
from functools import lru_cache

from django.db import connection, transaction
from django.db.models import Min, Q
from django.utils import timezone

from chamados.juizes import dia_do_fato
from chamados.models import ChamadoColaborador, PerguntaDisputa
from core.models import LogAuditoria
from escala.models import CelulaDia
from escala.servico_jornada import escala_vigente
from ponto.janelas import janela_fechamento

CASOS = {41733: (63862, 63911), 42642: ()}
EMPRESAS = (2, 3, 4)
MOTIVOS = ("intervalo_saida", "intervalo_volta")
NAO_VERIFICADO = "[nao verificado]"


def imprimir(**dados):
    print(json.dumps(dados, ensure_ascii=False, default=str))


def local(instante):
    return timezone.localtime(instante).isoformat() if instante else None


@lru_cache(maxsize=4096)
def dia_escalado(colab_pk, dia):
    if dia is None:
        return None, None, None
    cel = (CelulaDia.objects.filter(colaborador_id=colab_pk, data=dia)
           .select_related("escala_geradora__tipo_escala").first())
    mapa = {(colab_pk, dia): cel} if cel else {}
    ec = escala_vigente(colab_pk, dia, celulas=mapa)
    return cel, ec, ec.tipo_escala if ec else None


def dna_publico(dna):
    if not isinstance(dna, dict):
        return None
    chaves = ("dna_versao", "vinculo_id", "tipo_escala_id", "tipo_ciclo",
              "minutos_jornada", "intervalo_livre")
    marcos = dna.get("marcos") or {}
    return {**{k: dna.get(k) for k in chaves},
            "marcos": {k: marcos.get(k) for _, k in CelulaDia.chaves_do_turno()},
            "intervalo": [[marcos.get(a), marcos.get(b)]
                          for a, b in CelulaDia.PARES_PAUSA_DNA
                          if marcos.get(a) or marcos.get(b)]}


def foto(colab_pk, dia):
    cel, ec, te = dia_escalado(colab_pk, dia)
    return {
        "dia": dia,
        "celula_pk": cel.pk if cel else None,
        "dna": dna_publico(cel.dna) if cel else None,
        "dna_anterior": dna_publico(cel.dna_anterior) if cel else None,
        "n_missing_ata": (cel.ata or {}).get("n_missing") if cel else None,
        "regenerada_em": local(cel.regenerada_em) if cel else None,
        "editada_em": local(cel.editada_em) if cel else None,
        "escala_colaborador_pk": ec.pk if ec else None,
        "tipo_escala_pk": te.pk if te else None,
        "tipo_ciclo": te.tipo_ciclo if te else None,
        "intervalo_indenizavel": te.intervalo_indenizavel if te else None,
    }


def ordem_temporal(nascimento, cel):
    if nascimento is None or cel is None:
        return NAO_VERIFICADO
    regen = cel.regenerada_em
    if regen is None:
        return "sem_regeneracao_carimbada"
    if nascimento < regen:
        return "pergunta_anterior_a_regeneracao"
    if nascimento > regen:
        return "pergunta_posterior_a_regeneracao"
    return "mesmo_instante"


def casos():
    chamados = ChamadoColaborador.objects.select_related("celula").in_bulk(CASOS)
    imprimir(mesmo_colaborador=(
        len({ch.colaborador_id for ch in chamados.values()}) == 1
        if len(chamados) == len(CASOS) else NAO_VERIFICADO
    ))
    for chamado_pk, perguntas_dadas in CASOS.items():
        ch = chamados.get(chamado_pk)
        if ch is None:
            imprimir(chamado_pk=chamado_pk, resultado=NAO_VERIFICADO)
            continue
        elos = (
            Q(chamado_destino_id=ch.pk) | Q(disputa__chamado_id=ch.pk)
            | Q(chamados_relacionados_ids__contains=[ch.pk])
            | Q(pk__in=perguntas_dadas)
        )
        perguntas = list(PerguntaDisputa.objects.filter(
            elos, colaborador_id=ch.colaborador_id,
        ).order_by("pk"))
        datas = {p.data_evento for p in perguntas if p.data_evento and not p.conversa}
        dia = dia_do_fato(ch, fortes=True)
        if dia is None and len(datas) == 1:
            dia = next(iter(datas))
        imprimir(chamado_pk=ch.pk, colab_pk=ch.colaborador_id,
                 chamado_celula_pk=ch.celula_id,
                 categoria_intervalo_ausente=ch.categoria == "intervalo_ausente",
                 contexto_tem_marcos_faltantes=bool((ch.contexto_json or {}).get("marcos_faltantes")),
                 pks_informados_ausentes=sorted(set(perguntas_dadas) - {p.pk for p in perguntas}),
                 **foto(ch.colaborador_id, dia))
        trilha = dict(LogAuditoria.objects.filter(
            acao="pergunta_emitida", modelo="PerguntaDisputa",
            objeto_id__in=[p.pk for p in perguntas],
        ).values("objeto_id").annotate(
            nascimento=Min("criado_em"),
        ).order_by().values_list("objeto_id", "nascimento"))
        for p in perguntas:
            dia_p = None if p.conversa else p.data_evento
            cel, _, _ = dia_escalado(ch.colaborador_id, dia_p)
            nascimento = trilha.get(p.pk)
            imprimir(chamado_pk=ch.pk, pergunta_pk=p.pk, tipo=p.motivo,
                     tipo_resposta=p.tipo_resposta, chamado_destino_pk=p.chamado_destino_id,
                     pergunta_celula_pk=p.celula_id,
                     criada_em=local(nascimento) or NAO_VERIFICADO,
                     ordem_temporal=ordem_temporal(nascimento, cel),
                     **foto(ch.colaborador_id, dia_p))


def censo():
    base = PerguntaDisputa.objects.filter(
        PerguntaDisputa.q_nao_validada_pelo_ato(),
        conversa=False, motivo__in=MOTIVOS, materializada_em__isnull=True,
    ).order_by("pk")
    for empresa_pk in EMPRESAS:
        inicio, fim = janela_fechamento(11, 2026, empresa_pk)
        pks, pks_comp11, sem_escala, sem_dia = [], [], [], []
        linhas = base.filter(colaborador__empresa_id=empresa_pk).values_list(
            "pk", "colaborador_id", "data_evento",
        )
        for pk, colab_pk, dia in linhas.iterator(chunk_size=500):
            if dia is None:
                sem_dia.append(pk)
                continue
            _, _, te = dia_escalado(colab_pk, dia)
            if te is None:
                sem_escala.append(pk)
            elif te.intervalo_indenizavel:
                pks.append(pk)
                if inicio <= dia <= fim:
                    pks_comp11.append(pk)
        imprimir(empresa_pk=empresa_pk, total=len(pks), pks=pks,
                 comp11_inicio=inicio, comp11_fim=fim,
                 total_comp11=len(pks_comp11), pks_comp11=pks_comp11,
                 pks_sem_dia=sem_dia, pks_sem_escala=sem_escala)


nivel_anterior = logging.root.manager.disable
logging.disable(logging.CRITICAL)
try:
    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        casos()
        censo()
finally:
    logging.disable(nivel_anterior)
```

Perguntas de lei: 0

## 03/12 10:10 · sessao 1500f564885c · ESCALA-NAO-DESCREVE · leitura · origem=Code

**RESUMO** — Sonda pronta para col991 em 11/2026. Os totais reais, os dias de falta e os minutos de 01/11 em produção seguem [nao verificado].

- **`ponto.DiaPago`** guarda a apuração pela competência e pela `data` da jornada. A sonda lê `versao='motor'` e mostra HE100, feriado, subconjunto noturno e folga trabalhada. Feriado e noturno já integram `horas_extras_100`. A folga tem campo próprio e pode sair na mesma rubrica do TXT. As faltas lavradas aparecem em `horas_falta` e `detalhe['falta_min']`. O reflexo de DSR fica em horas na linha `tipo='ajuste', data=NULL`, inclusive quando zero. [app/ponto/models.py:318] [app/ponto/services/dia_pago.py:249] [app/ponto/services/dia_pago.py:305] [app/ponto/services/dia_pago.py:380] [app/ponto/services/dia_pago.py:934]
- **`ponto.FechamentoMensal`** guarda `horas_extras_100`, os subconjuntos, `horas_folga_trabalhada` e `horas_falta` em horas decimais. Guarda também `horas_reflexo_dsr` e as semanas de DSR OK e perdido. A consulta usa a linha gravada por `colaborador_id`, `mes` e `ano`. [app/ponto/models.py:408] [app/ponto/models.py:420] [app/ponto/models.py:467] [app/ponto/models.py:488]
- **`folha.ExportacaoDominio`**, **`folha.RubricaDominio`** e **`colaboradores.Colaborador`** dão o TXT arquivado, o mapeamento ativo de rubricas e a chave de busca. A sonda usa empresa e código Domínio atuais, mantém a matrícula fora da saída e mostra o arquivo vigente e o histórico. O registro 10 traz quantidade mensal por rubrica, em centésimos quando o tipo é `horas`. O registro 11 traz as datas de falta. A emissão usa fechamentos derivados em memória, por isso o TXT arquivado é a evidência do que saiu. Qual arquivo o Domínio efetivamente importou [nao verificado]. [app/colaboradores/models.py:311] [app/folha/models.py:46] [app/folha/models.py:75] [app/folha/export.py:34] [app/folha/export.py:215] [app/folha/export.py:661] [app/folha/export.py:1102] [app/folha/views.py:215] [app/folha/views.py:270] [app/folha/views.py:305]
- **Conferência do holerite** — A referência informada é 30 dias e R$ 1.900,00, HE100 de 21 h e R$ 486,51, DSR de R$ 148,07, sem falta [nao verificado]. A sonda confere as 21 h com a `0200` quando o cadastro atual identifica a unidade como horas. O reflexo em reais é calculado no Domínio. O sistema guarda seu reflexo em horas e a emissão omite esse evento do TXT. [app/folha/migrations/0009_evento_he100_rubrica_200.py:7] [app/folha/export.py:467] [app/ponto/models.py:470]

Validei a sintaxe e exercitei a leitura com dados sintéticos em memória. A execução em produção segue [nao verificado]. O envelope já abre o shell Django no schema `juliani` e, quando acionado, atualiza arquivos operacionais. A sonda abaixo usa `timezone.localtime` para os carimbos e exibe as datas civis como gravadas. [bin/sonda_leitura.sh:121] [bin/sonda_leitura.sh:235] [bin/sonda_leitura.sh:245] [app/ponto/models.py:322] [app/config/settings/base.py:94]

```python
from collections import Counter, defaultdict
from datetime import date
from decimal import Decimal, ROUND_HALF_UP

from django.utils import timezone

from colaboradores.models import Colaborador
from folha.export import _rubricas_map, partes_da_linha
from folha.models import ExportacaoDominio
from ponto.models import DiaPago, FechamentoMensal


PK, MES, ANO = 991, 11, 2026
DIA_ALVO = date(ANO, MES, 1)
COMP_TXT = f"{ANO:04d}{MES:02d}"
HE, FERIADO, NOTURNA, FOLGA, FALTA, DSR = (
    "horas_extras_100", "horas_extras_100_feriado", "horas_extras_100_noturna",
    "horas_folga_trabalhada", "horas_falta", "horas_reflexo_dsr",
)
CAMPOS = (HE, FERIADO, NOTURNA, FOLGA, FALTA, DSR)


def dec(valor):
    return Decimal(str(valor))


def horas(valor):
    valor = dec(valor)
    minutos = int((abs(valor) * 60).to_integral_value(rounding=ROUND_HALF_UP))
    h, m = divmod(minutos, 60)
    sinal = "-" if valor < 0 else ""
    return f"{valor:f} h ({sinal}{h}h{m:02d}min)"


def local(instante):
    return timezone.localtime(instante).isoformat(timespec="seconds") if instante else "NULL"


def parcelas(linha):
    he, feriado, noturna, folga = (dec(linha[k]) for k in (HE, FERIADO, NOTURNA, FOLGA))
    return (
        f"HE100={horas(he)} | normal={horas(he - feriado)}"
        f" | feriado={horas(feriado)} | subconjunto_noturno={horas(noturna)}"
        f" | folga={horas(folga)} | HE100+folga={horas(he + folga)}"
    )


def imprimir_lavratura(filtro):
    linhas = list(
        DiaPago.objects.filter(**filtro, versao="motor")
        .order_by("data", "pk")
        .values("pk", "tipo", "data", "lavrado_em", "detalhe", *CAMPOS)
    )
    dias = [r for r in linhas if r["tipo"] == DiaPago.TIPO_DIA and r["data"] is not None]
    ajustes = [r for r in linhas if r["tipo"] == DiaPago.TIPO_AJUSTE and r["data"] is None]
    faltas = []
    for r in dias:
        falta_min = (r["detalhe"] or {}).get("falta_min")
        if falta_min is not None or r[FALTA] > 0:
            faltas.append(r["data"].isoformat())
        print(f"DiaPago pk={r['pk']} data={r['data'].isoformat()}"
              f" lavrado_em={local(r['lavrado_em'])} | {parcelas(r)}"
              f" | falta={horas(r[FALTA])} falta_min_gravado={falta_min}"
              f" | coluna_DSR={horas(r[DSR])}")

    if dias:
        somas = {k: sum((dec(r[k]) for r in dias), Decimal(0)) for k in CAMPOS}
        print(f"Soma DiaPago ({len(dias)} dias gravados) | {parcelas(somas)}"
              f" | falta={horas(somas[FALTA])} | datas_de_falta={faltas}")
    else:
        print("DiaPago sem linhas de dia nesta competência [nao verificado]")

    for r in ajustes:
        print(f"DiaPago ajuste pk={r['pk']} data=NULL lavrado_em={local(r['lavrado_em'])}"
              f" | DSR mensal={horas(r[DSR])}")
    if len(ajustes) != 1:
        print(f"DSR no DiaPago | ajustes gravados={len(ajustes)} [nao verificado]")

    alvo = next((r for r in dias if r["data"] == DIA_ALVO), None)
    if alvo is None:
        print(f"{DIA_ALVO} sem DiaPago de dia nesta competência [nao verificado]")
    else:
        he, folga = dec(alvo[HE]), dec(alvo[FOLGA])
        print(f"{DIA_ALVO} DiaPago pk={alvo['pk']} | entra no campo HE100={he > 0}"
              f" | HE100_min={he * 60:.6f} | folga_min={folga * 60:.6f}"
              f" | HE100_com_folga_min={(he + folga) * 60:.6f}")


def imprimir_txt(empresa_id, matricula):
    rubricas = _rubricas_map(empresa_id)
    por_codigo = defaultdict(list)
    for evento, r in rubricas.items():
        por_codigo[r.codigo_fopag.zfill(4)].append((evento, r.tipo))
    for evento in ("hora_extra_100_diurna", "hora_extra_feriado_diurna",
                   "folga_trabalhada_diurna", "falta_diurna", "dsr"):
        r = rubricas.get(evento)
        if r is not None:
            print(f"Rubrica atual pk={r.pk} evento={evento} código={r.codigo_fopag.zfill(4)} tipo={r.tipo}")

    if not matricula or len(matricula) > 10 or not matricula.isdecimal():
        print("TXT sem chave Domínio utilizável no cadastro atual [nao verificado]")
        return
    matricula = matricula.zfill(10)
    exports = list(
        ExportacaoDominio.objects.filter(empresa_id=empresa_id, mes=MES, ano=ANO)
        .order_by("-gerado_em", "-pk")
        .values("pk", "gerado_em", "invalidada_em", "conteudo")
    )
    if not exports:
        print("TXT sem registro para empresa atual e competência [nao verificado]")
    for indice, export in enumerate(exports):
        vigente = indice == 0 and export["invalidada_em"] is None
        print(f"TXT pk={export['pk']} vigente={vigente} gerado_em={local(export['gerado_em'])}"
              f" invalidada_em={local(export['invalidada_em'])}")
        if not export["conteudo"]:
            print("TXT sem conteúdo para leitura [nao verificado]")
            continue

        totais = Counter()
        faltas = []
        pai = None
        for numero, linha in enumerate(export["conteudo"].splitlines(), 1):
            parte = partes_da_linha(linha)
            if parte is None:
                pai = None
            elif parte["reg"] == "10":
                pai = None
                if parte["competencia"] == COMP_TXT and parte["matricula"] == matricula:
                    pai = parte["rubrica"]
                    totais[pai] += parte["valor"]
                    print(f"  reg10 linha={numero} rubrica={pai} valor_cru={parte['valor']}")
            elif pai is not None:
                d = parte["data"]
                data_iso = f"{d[:4]}-{d[4:6]}-{d[6:]}"
                faltas.append(data_iso)
                print(f"  reg11 linha={numero} rubrica_pai={pai} data_falta={data_iso}")

        if not totais:
            print("  Nenhum reg10 para a chave atual e a competência [nao verificado]")
            continue
        for codigo, cru in sorted(totais.items()):
            mapeamento = sorted(por_codigo[codigo])
            tipos = {tipo for _, tipo in mapeamento}
            print(f"  total rubrica={codigo} cru={cru} | cadastro_atual={mapeamento}")
            if tipos == {"horas"}:
                quantidade = Decimal(cru) / 100
                print(f"  rubrica={codigo} em horas pelo cadastro atual | {horas(quantidade)}")
                if codigo == "0200":
                    print(f"  rubrica=0200 | bate com as 21 h informadas={quantidade == Decimal(21)}")
        print(f"  rubrica_0200_presente={'0200' in totais} | datas_falta_reg11={sorted(set(faltas))}")


def sonda():
    print(f"RESUMO col{PK} {MES:02d}/{ANO} | DiaPago, FechamentoMensal e TXT arquivado")
    filtro = {"colaborador_id": PK, "mes": MES, "ano": ANO}
    col = (Colaborador.objects.filter(pk=PK).order_by()
           .values("empresa_id", "codigo_dominio").first())
    if col is None:
        print(f"Colaborador pk={PK} ausente no schema desta leitura [nao verificado]")
        return

    mensal = (FechamentoMensal.objects.filter(**filtro).order_by()
              .values("pk", "status", "derivado_em", "atualizado_em",
                      "semanas_dsr_ok", "semanas_dsr_perdido", *CAMPOS).first())
    if mensal is None:
        print("FechamentoMensal sem linha [nao verificado]")
    else:
        print(f"FechamentoMensal pk={mensal['pk']} status={mensal['status']}"
              f" derivado_em={local(mensal['derivado_em'])} atualizado_em={local(mensal['atualizado_em'])}"
              f" | {parcelas(mensal)} | falta={horas(mensal[FALTA])}"
              f" | DSR={horas(mensal[DSR])} semanas_ok={mensal['semanas_dsr_ok']}"
              f" semanas_perdidas={mensal['semanas_dsr_perdido']}")
    imprimir_lavratura(filtro)
    imprimir_txt(col["empresa_id"], (col["codigo_dominio"] or "").strip())


sonda()
```

Perguntas de lei: 0

_9867 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
