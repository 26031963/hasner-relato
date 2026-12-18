# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 17:53** · publicado em **18/12/2026 17:54** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 17:53 · sessao ca603e993001 · - · - · origem=Ronald (tmux)

- Universo e janelas: `universo_da_competencia` e `janela_fechamento`, conforme `app/ponto/services/fechamento.py:505-568,746-750`.
- Proteções reais: `empresas_exportadas_no_escopo` e `empresas_com_competencia_guardada`, em `app/ponto/services/fechamento.py:1867-1889,1932-1944`.
- Mensal efetivo: capturar o objeto retornado pela leitura em `app/ponto/services/fechamento.py:1389`, com `calcular_devido=True`.
- Diário efetivo: executar `dia_pago.lavrar` com os argumentos de `app/ponto/services/fechamento.py:1460-1499`, interceptando a linha 393 de `app/ponto/services/dia_pago.py` antes da persistência. A variável `novas` já contém todos os objetos calculados, inclusive o ajuste mensal sem dia.
- Campos financeiros e unidades: `app/ponto/services/dia_pago.py:34-44`. Eventos-horas do exportador: `app/folha/export.py:388-475`.
- Execução na sombra e resultados [nao verificado].

## 18/12 17:53 · sessao e375e2d5179f · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: redesenhar o momento do fecho autorizado e completar o DIFF financeiro | onde: app/ponto/turnos.py:1283-1286

**DECIDIDO PELA LEI L-085, L-123 e LEI-AKITA 9: redesenhar | contestavel.** O segundo laudo demonstra que restringir o predicado de elegibilidade foi insuficiente para preservar a pertença dos pares seguintes. `app/docs/LEIS.md:119,146`, `CLAUDE.md:30-31`.

A cópia disponível contém o fecho anterior à n1e. As referências à candidata correspondem ao patch x_6. Identidade Git e execução da n1e [nao verificado].

## 1. Bloqueio 1 — pertença

### Mesma família, outra geometria

Os dois verificadores encontraram regressões causadas pela alteração da lista de turnos que `_vespera` consulta durante o pareamento. A diferença está na elegibilidade do primeiro par.

| Laudo | Primeiro par | Segundo par prejudicado |
|---|---|---|
| x_1 | 390 min, teto da jornada 960 | 30 min |
| x_2 | 870 min, teto da jornada 732 | 180 min |

`app/ponto/turnos.py:85-89,1283-1286`, x_6, `app/ponto/turnos.py:1456-1460`.

A guarda da n1e resolveu a geometria específica de x_1. O primeiro par de x_2 satisfaz integralmente a classe autorizada. Portanto, apertar novamente a elegibilidade excluiria casos que o aval manda fechar. `app/docs/CORTES.md:730-733`.

### Menor cura local

Em `_vespera`, reconhecer que um turno fechado pela nova exceção ocupava a véspera quando permanecia aberto. O carimbo existente permite identificar esse fechamento. x_6, `app/ponto/turnos.py:176-180,1293-1299,1513-1514`.

Isso resolveria a geometria imediata de x_2:

- D recebe os 870 min do primeiro par, com excesso de 138 min.
- D+1 conserva os 180 min do segundo par.

`app/ponto/turnos.py:85-89,307-315,1283-1286`.

**Essa cura local é insuficiente para a família inteira.** Na main, a separação também produz uma saída órfã, cuja existência pode ocupar outro dia nas consultas posteriores. A n1e elimina essa ocupação ao fechar antecipadamente o par. `app/ponto/turnos.py:1459-1460,1283-1286`.

Um RED adicional deve exercitar justamente esse efeito. Conservar o primeiro par de x_2, cadastrar D+1 com marcos 21:30–05:42 e deslocar o segundo par de 05:00–08:00 para D+2. A saída órfã de D+1 ocupa aquele dia na main. O fechamento antecipado permite que o segundo par seja puxado para D+1. Derivação estática de `app/ponto/turnos.py:293-315,1283-1286,1459-1460`. Execução [nao verificado].

### Trajetórias alcançadas

- Os **11 pares de origem**, todos atravessando a meia-noite, passam pela nova trajetória de fechamento antecipado nas geometrias fornecidas.
- Os **3 domingos representativos da competência 10** também passam por ela.
- São **14 pares**, incluindo os dois de 29/11 já contados entre os onze. Todos podem alterar os insumos das consultas seguintes de `_vespera`.

x_6, `app/ponto/tests/test_teto_vira_aviso.py:22-75`.

O col879 sintético acrescenta outro controle dessa classe, com 1.287 min e excesso de 507 min. x_6, `app/ponto/tests/test_h_portao_teto_do_dia.py:33-42`.

Quantidade de pares seguintes efetivamente afetados na frota [nao verificado].

### Medida necessária

Comparar, pela identidade das batidas, os resultados completos de `turnos_do_colab` na main e na candidata, incluindo os dias seguintes a cada fechamento novo. Registrar dia julgado, abertura, orfandade, composição das batidas, realizado e C9. A contagem precisa abranger todas as ocorrências, inclusive mudanças de vínculo e de competência. `app/ponto/turnos.py:1955-1963`, `CLAUDE.md:26-27`.

Há também um efeito independente a conferir no motor. O fechamento novo disponibiliza um fim de período que pode acionar a herança de até seis horas. Preservar a pertença no pareador, isoladamente, é insuficiente para certificar o dia pago. `app/ponto/motor_calculo_v2.py:2663-2691,2707-2716`.

## 2. Bloqueio 2 — PRONTO financeiro

**O PRONTO é por colaborador da frota**, originalmente nas competências 10 e 11, estendido à medida das competências 10, 11 e 12 pelo corte de 13:20. A dobra de feriado devida pelo ciclo tem exclusão expressa. `app/docs/PROMPTS.md:3995,4001`, `app/docs/CORTES.md:732-733`.

O caso possível constitui teste adversarial e evidencia um caminho financeiro que precisa ser medido. Sua ocorrência em produção permanece [nao verificado]. [nao verificado]

### Contraexemplo da janela ativa

Com marcos 21:30–05:42 e batidas 00:00–22:00 em D:

| Medida | Minutos |
|---|---:|
| Vão | 1.320 |
| Teto | 732 |
| Distância circular da entrada, no pareador | 150 |
| Distância ancorada da entrada, no motor | 1.290 |
| Distância ancorada da saída, no motor | 462 |

O pareador permite o fechamento e o motor afasta a janela pela L-084. Com previsto líquido de 432 e intervalo suprimido de 60, a consequência potencial é **828 min de HE**, sendo 120 HE50 e 708 HE100. `app/ponto/turnos.py:333-346,1446-1453`, x_6, `app/ponto/turnos.py:1453-1460`, `app/ponto/janela_he.py:20-70`, `app/ponto/motor_calculo_v2.py:1746-1758,3151-3165`.

A execução deste caso [nao verificado].

### O DIFF da n1e precisa entregar

Para cada competência, colaborador e dia:

- Identidade dos pares, dia da jornada e vínculo.
- Vigência da janela, situação das duas pontas, piso, extra declarada e decisões vigentes.
- HE pendente e rubricas pagáveis antes/depois, incluindo HE50, HE100, componentes noturnos e de feriado, trabalhado, intrajornada e demais rubricas afetadas.
- Dobra efetivamente devida pelo ciclo e saldo de HE paga sem decisão após sua exclusão.

`app/ponto/services/espelho.py:741-768`, `app/ponto/services/he_pendente_lavrado.py:98-116`, `app/ponto/services/dia_pago.py:197-210`, `app/docs/CORTES.md:730-733`.

O fechamento exige **nenhum aumento residual de HE paga sem decisão por colaborador e competência**, com cada alteração diária explicada. A dobra integra HE100 e deve ser descontada uma única vez. `app/docs/PROMPTS.md:3995`, `app/ponto/motor_calculo_v2.py:349-357,1994-2016`.

Os 1.728 min citados no laudo anterior correspondem aritmeticamente a quatro dobras de 432. A incidência dessas quatro dobras na frota [nao verificado].

Portas da medida:

- `recalcular_fechamento_mes(..., somente_leitura=True)` para o mensal. `app/ponto/services/fechamento.py:648-670`.
- `espelho_do_colab` e `he_pendente_lavrado.apurar` para pendências e decisões. `app/ponto/services/espelho.py:1258`, `app/ponto/services/he_pendente_lavrado.py:125`.
- Resultado diário pela autoridade consumida por `dia_pago.lavrar`. `app/ponto/services/fechamento.py:1464-1478`, `app/ponto/services/dia_pago.py:197-210`.

O universo deve incluir colaboradores sem fechamento gravado anterior, excluídos pelo recorte atual de `diff_frota.medir`. `app/ponto/services/diff_frota.py:61-88`.

**x_7 ainda não entrega essa medida.** O `diverge=0` informado pertence ao carimbo da sombra da n1d. `bin/sombra.sh:545-553`. Resultado financeiro da n1d e da n1e [nao verificado].

## 3. Portão do PRINCÍPIO

| Bloqueio | Prova disponível | Prova faltante |
|---|---|---|
| 1 — pertença | Contraexemplo estático com produtor identificado em `app/ponto/turnos.py:1958-1961` | Reprodução pela porta `turnos_do_colab` com cadastro, batidas e vínculo, seguida de conferência do dia pago. [nao verificado] |
| 2 — dinheiro | Caminho até o escritor identificado e N9 escrito pela porta do espelho. x_6, `app/ponto/tests/test_teto_vira_aviso.py:441-453` | Execução dos controles financeiros, reprodução do caso de 828 min e DIFF integral. [nao verificado] |

O PRINCÍPIO exige reprodução por porta de produção ou dado real. A identificação estática de um produtor estabelece alcançabilidade candidata. A execução permanece necessária. A dúvida bloqueia. `CLAUDE.md:162-170`.

Uma reprodução com dados sintéticos pela porta real pode cumprir a prova da LEI-AKITA 6. A ocorrência na frota é uma medida adicional, exigida expressamente pelo aval financeiro. `CLAUDE.md:165-166`, `app/docs/CORTES.md:733`.

## 4. Contrato da próxima volta — redesenhar

### Desenho

A decisão do excesso permanece no fecho E→S. A materialização do fechamento autorizado deve ser adiada até que o pareador tenha julgado os pares seguintes, aproveitando a fronteira dos pós-passes que já existe. `app/ponto/turnos.py:1453-1463,1503-1508`.

O desenho candidato deve:

1. Determinar a admissibilidade e o dia do par pelo juiz existente, guardando a decisão e a identidade das pontas.
2. Conservar, durante o julgamento dos pares seguintes, os turnos aberto e órfão que sustentam a ocupação original.
3. Efetivar o fechamento autorizado na fronteira final, respeitando a sobrevivência das pontas e as decisões de pausa, O68b e O95.

`app/ponto/turnos.py:319-331,1014-1088,1162-1174,1283-1286`, `CLAUDE.md:11-16`.

Isso elimina a causa da família de regressões de ocupação em fluxo para os fechamentos efetivamente adiados. A interação com absorção, pós-passes, carimbo e herança do motor precisa dos REDs abaixo. Correção integral desse desenho [nao verificado].

### Sítios

- `parear_turnos`, fecho E→S e fronteira final. `app/ponto/turnos.py:1428-1511`.
- Escritor e leitor do carimbo, com identidade e sobrevivência do par. x_6, `app/ponto/turnos.py:176-219`.
- Bateria `test_teto_vira_aviso.py` e controles existentes do pareador. x_6, `app/ponto/tests/test_teto_vira_aviso.py:57-218`.
- Instrumentação da medida pelas portas reais, sobre a mesma sombra carimbada. `bin/sombra.sh:588-628`.

A alteração é de sequência técnica dentro do juiz único, nos limites da MENOS-E-MAIS. `CLAUDE.md:175-179`.

### REDs pela regra

| Caso | Resultado exigido |
|---|---|
| x_2, segundo par diurno | 870 min em D, excesso 138; 180 min em D+1 |
| x_2, dia seguinte sem marcos ou com marcos iguais | Mesma pertença do segundo par |
| Variante D+2 descrita acima | 870 min em D e 180 min em D+2 |
| x_1, duas geometrias | 390 min em D−1; respectivamente 30 ou 270 min em D |
| N7 | 480 min em D−1, zero C9 |
| 11 pares de origem | 778–783 min, excesso 46–51, uma C9 por par |
| 3 domingos representativos | 780 min, excesso 48 |
| col879 | 1.287 min, excesso 507, primeira entrada aberta |
| Bordas do teto 732 | 732 sem aviso; 733 e 1.560 com aviso; 1.561 separado |
| Previsto de 23 h | Teto 1.620, par de 1.561 min fechado sem aviso |
| Pausa deslocada N8 | Pontas aceitas, vão 960 min, um aviso |
| Janela integral comum | Base 492; 288 pendentes; HE50/100 zero; intra indenizada 60 |
| Feriado devido pelo ciclo | Dobra 432 min, HE50 zero |
| Saída desligada | Controle financeiro de 48 HE50 |
| Janela desligada ou sem vigência | Controle financeiro de 120 HE50 + 168 HE100 |
| Janela integral afastada pela L-084 | Controle adversarial de 120 HE50 + 708 HE100 |

`app/ponto/turnos.py:85-89,307-315,1070-1087`, x_6, `app/ponto/tests/test_teto_vira_aviso.py:22-260,367-393,441-453`, `app/ponto/motor_calculo_v2.py:1746-1758,1928-1948,3151-3165`.

Os três últimos controles financeiros documentam o risco pela regra atual. O aceite financeiro depende do DIFF e, caso haja saldo positivo real, da cura nos sítios já autorizados pelo `!`. `app/docs/PROMPTS.md:3985,3990,3995`.

Mutantes devem morder a antecipação indevida da materialização, a perda da identidade, a classe civil, a retirada das 26 h e o carimbo incorreto. RED executado, mutantes e inteira [nao verificado].

### Fora da fatia e donas

| Saldo | Destino |
|---|---|
| Comercial, L-084 geral, DIA e NOTURNO D+1 | MOTOR-LE-O-TURNO, fila k/N |
| Partido | Fora pelo aval de 10:13 |
| INTERVALO | INTERVALO-PRE-ASSINALADO-CONTRATO |
| Par longo de dono CADASTRO ou BATIDA | Lista do admin, L-099 |
| Filas 2, 4 e 5 do laudo, herdadas da C9 | ESMERIL |
| Fila 1, perda do carimbo ao reparear | Conferir produtor real; se comprovada regressão desta fatia, MOTOR 1/N |
| Comentários atingidos pelo diff | Própria MOTOR 1/N; restantes, ESMERIL |

`app/docs/BACKLOG.md:2538,2903`, `app/docs/PROMPTS.md:3990,3995`, `CLAUDE.md:162-170`, `app/docs/LEIS.md:124`.

Toda regressão de pertença ou dinheiro criada pela volta continua sendo responsabilidade da 1/N, inclusive se aparecer no consumidor do motor. `CLAUDE.md:162-168`.

A competência 09 conserva sua guarda. A 10 e a 11 recalculam pela L-113, com a diferença da 10 encaminhada ao DP. `app/ponto/services/fechamento.py:39-53`, `app/docs/LEIS.md:160`, `app/docs/CORTES.md:725,731`.

**LEI-AKITA:** origem=`parear_turnos`, testemunha=`_data_do_turno`, `_teto_da_jornada` e `turno_cruza_meia_noite`, RED=matriz acima, quem-mais-le=censo x_5, juízes novos=0, padrão=juiz único. `CLAUDE.md:59-65`, `app/docs/GLOSSARIO.md:12`.

Pouso condicionado à reprodução, REDs, mutantes, inteira, DIFF integral e opus final, conforme o rito de mão única. `CLAUDE.md:159-174`, `app/docs/CORTES.md:733`.

## 5. Perguntas de lei

**0.** A classe, a pertença, a exclusão da dobra e a condição financeira já possuem autoridade escrita. O problema remanescente é de desenho técnico e prova. `app/docs/LEIS.md:117,119,138,146`, `app/docs/CORTES.md:730-733`, `CLAUDE.md:199-220`.

## 18/12 17:51 · sessao 692f023250dc · AUDITA-REGISTROS · leitura · origem=Code

RESUMO: 2 dívidas de código e 7 obras decididas por entrega ou absorção | decididas 9 | sonda 8 | sem prova 15 | proximo: executar a sonda de leitura | onde: app/docs/BACKLOG.md:1459-2174.

| BACKLOG linha | obra | balde ou SONDA ou SEM PROVA | prova ou o que resolveria | dinheiro |
|---:|---|---|---|---|
| 1459 | FOLGA-TRABALHADA-TRES-NUMEROS | SEM PROVA | O novo split consta em `app/docs/BACKLOG.md:1132`. A causa da divergência original exige DIFF triplo da frota na sombra pelo instrumento `app/ponto/management/commands/diff_calculador.py:23-55,76-102`. | sim |
| 1462 | FECHAMENTO-ZERO-COM-BATIDA | SONDA | Remedir os sete colaboradores pelo pareador real e pelo gravado. `app/ponto/turnos.py:592-607,3295-3394`. | sim |
| 1522 | K6-SITIOS-FORA-DO-CARTORIO | DIVIDA | Há reabertura por `on_commit` em `app/ponto/signals.py:293-312`, passando por `app/chamados/services/materializacao.py:1375-1397` e `app/chamados/models.py:2672-2691`, fora da proteção K6. Classe autorizada em `app/docs/PROMPTS.md:3035`. Quantidade atual dos sítios [nao verificado]. | sim |
| 1549 | O67b | DIVIDA | O156 resolveu parte do item 6. O topo ainda lê totais com composição distinta da coluna paga, que inclui folga trabalhada. `app/relatorios/pdf_espelho.py:448,465,615-620,696-706`, `app/relatorios/cartao_pela_celula.py:89-106`, `app/ponto/services/dia_pago.py:926-949`. Itens 7 a 9 [nao verificado]. | sim |
| 1569 | O94 | SEM PROVA | Falta decisão nominal de dinheiro. Medida posterior de 12 colaboradores e 219,02 h, com aval pendente, em `app/docs/RELATO.md:11737-11742`. | sim |
| 1622 | O171 | SONDA | Comparar o realizado gravado do col369 com a derivação da grade usada pelo próprio escritor. `app/ponto/services/fechamento.py:1286,1334-1337`, `app/ponto/services/dia_pago.py:399-436`. | sim |
| 1660 | O210 | ABSORVIDA — FOLHA-ESTRATIFICA-1712-1845 | Remedição posterior encontrou 161 colaboradores na competência 10 e encaminhou as causas às respectivas obras. `app/docs/BACKLOG.md:2618-2619`, `app/docs/PROMPTS.md:3982`. Quitação financeira histórica [nao verificado]. | sim |
| 1663 | O215 | SEM PROVA | Exige comparação integral TXT a TXT na sombra e comprovação da entrega da pauta ao DP. `app/docs/BACKLOG.md:1663,1751`. | sim |
| 1674 | O246 | SONDA | Remedir o estoque de aceites sem folga materializada pelo juiz atual. Os 103 dias encaminhados ao DP constam em `app/docs/BACKLOG.md:1650`. Juiz em `app/ponto/precedencia.py:194-218`. | sim |
| 1794 | O311 | SEM PROVA | Smoke de recebimento nativo e cobrança efetiva de disputa. O canal mascarado da sombra consta em `app/docs/RELATO.md:8470`. | não |
| 1795 | O312 | SONDA | A matrícula sintética 1805 está identificada em `app/docs/BACKLOG.md:1789`. Consultar o universo autorizável da Gestão de HE por `app/ponto/services/gestao_he.py:397-434`. | não |
| 1815 | O319 | SEM PROVA | Smoke dos três passos, incluindo sair e voltar do aplicativo e conferir a fila do supervisor. `app/docs/BACKLOG.md:1815`. | não |
| 1826 | BO-CARTAO-ESTRELA-X-REALIZADO | SEM PROVA | Autópsia das batidas por PK, sobras, retrato da HE e censo dos vigilantes. `app/ponto/services/espelho.py:779-849`, `app/relatorios/pdf_espelho.py:592-617`, `app/ponto/services/he_pendente_lavrado.py:313-327`. | sim |
| 1832 | BO-CARTAO-ESTRELA-COMPLEMENTO-19-10 | SEM PROVA | Recuperar a foto histórica e medir as quatro variantes com o mesmo dado, além do RED nominal da estrela. `app/docs/BACKLOG.md:1832`. | sim |
| 1837 | LAVRA-REGUA-VAZIA-NO-GRAVADO-DA-09 | SONDA | Carimbo legado em `app/ponto/models.py:311-313,379`. Leitor oficial em `app/folha/porta_export.py:286-315`. | sim |
| 1909 | RELAMPAGO-DURACAO-REMEDIR | SEM PROVA | Recuperar medição de duração posterior ao pouso no placar de execução. O instrumento preserva amostras antigas em `bin/crons_duracao.py:101-118`. | não |
| 1914 | EMISSOR-COBRA-MARCO-DO-TURNO-VIZINHO | SONDA | Conferir os dois chamados literais pela autoridade dos marcos acesos e inexistentes. `app/ponto/services/lastro.py:100-117,180-211`, `app/ponto/services/cartorio.py:2294-2328`. | não |
| 1923 | C5-FALTA-MAIOR-QUE-PREVISTO | SONDA | Remedir o estoque e consultar o juiz de dono dos resíduos. `app/folha/export.py:125-143`, `app/ponto/management/commands/e6_oraculo.py:53-110,128-195`. | sim |
| 1945 | SELO-IMPORT-TARDIO-INSTAVEL | ABSORVIDA — SELOS-DE-HOST-VERMELHOS-NO-MAIN | Despacho específico do selo em `app/docs/RELATO.md:3916,5986,5996`. Desaparecimento da intermitência [nao verificado]. | não |
| 2044 | DESLIGADO-PORTA-DE-REVERSAO | SEM PROVA | Construção condicionada à decisão de aplicar o passivo. `app/chamados/management/commands/reparar_passivo_desligamento.py:19-39`, `app/docs/RELATO.md:10038,10099`. | sim |
| 2051 | SESSAO-LE-SO-O-RESUMO | ABSORVIDA — CODEX-FECHA-A-VOLTA-VIVA e COLHEITA-NUM-BASH | Conduta incorporada em `app/docs/BACKLOG.md:2316,1531` e `.claude/skills/codex-e-agentes/SKILL.md:61-71`. Aplicação registrada em `app/docs/RELATO-ARQUIVO.md:57308,57330`. | não |
| 2058 | PORTAO-DE-NAO-REGRESSAO | SEM PROVA | Recuperar o ato de ativação posterior à aprovação do rascunho. `app/docs/RELATO.md:11030,11061,11085-11086`. | não |
| 2077 | V3-IMPACTO-COM-DONO | SEM PROVA | DIFF integral na sombra e lista das exportadas. Permanecem 231 excluídos e cobertura falsa em `app/docs/RELATO-ARQUIVO.md:48645-48654`. | sim |
| 2092 | BO-[nome]-0511-CENSO | FEITA | Censo G1–G6 publicado em `app/docs/RELATO-ARQUIVO.md:55242-55252`, com tabela e lista do admin em `app/docs/RELATO-ARQUIVO.md:47703-47718`. | não |
| 2097 | MEDE-CLEAR-X-COMPACT | FEITA | Sete dias, 166 compacts, oito clears, pisos disponíveis, tokens por turno e repartição sessão/agentes publicados em `app/docs/RELATO-ARQUIVO.md:55203-55210`. | não |
| 2118 | CL14-FERIADO | SONDA | Quatro casos pelas autoridades de vínculo, feriado, escala certa e rubrica. `app/escala/alimentacao.py:346`, `app/core/feriados.py:70`, `app/escala/services/escala_certa.py:49`, `app/ponto/calculador/regras.py:370`. | sim |
| 2147 | PASTA-HOST-9-RED | ABSORVIDA — SELOS-DE-HOST-VERMELHOS-NO-MAIN, ATOMICIDADE-PORTA-NO-MAIN, ORFAOS-DOS-CENSOS-DE-HOST e GRADE-FONTE-EM-DADOS | Destinação dos nove vermelhos confrontada em `app/docs/RELATO.md:10448,2699,5412,3928,558,4383,3965,4068`. | não |
| 2150 | REG33-COMP08-PELA-L113 | SEM PROVA | DIFF anterior realizado em `app/docs/RELATO-ARQUIVO.md:55883-55896`. Falta prova do ato humano e do aviso ao DP exigido em `app/docs/RELATO.md:10503`. | sim |
| 2152 | E1-PREVISAO-24H-GUARDADAS | SEM PROVA | Recuperar pauta efetivamente emitida e hashes históricos dos fechamentos. Ensaio documentado em `app/docs/RELATO.md:10472,10482,10488`. | sim |
| 2153 | DXG-R1-RODA-2511 | SEM PROVA | Recuperar relatório da execução v11k e prova do rollback. `app/docs/RELATO.md:10474,10489-10490`. | sim |
| 2161 | MEDE-PRE-EXPORT-2511 | FEITA | Universo de 960 colaboradores por empresa e mesa dos quatro chamados, com 26/26 rollbacks, publicados em `app/docs/RELATO-ARQUIVO.md:48423-48443`. | não |
| 2174 | DESPERTADOR-HEARTBEAT | SEM PROVA | Recuperar código do despertador externo e trilha de heartbeat. Alvo em `app/docs/BACKLOG.md:2174`, congelamento e revogação em `app/docs/RELATO.md:14459,14463`. | não |

**Balanço das decididas:** 3 FEITAS, 4 ABSORVIDAS, 2 DIVIDAS e 0 MORTAS, conforme a tabela.

## Resultado da sonda → balde

Os critérios abaixo são fixados antes da execução. Universo insuficiente, erro ou limite excedido deixam a respectiva obra SEM PROVA.

| BACKLOG | medida | resultado → balde |
|---:|---|---|
| 1462 | `zero_ausente_sem_vinculo` | Tupla com contagem de fechamentos zerados com par, ausentes com par e casos com par sem vínculo. Todos zero em universo 7 → MORTA quanto ao achado nominal atual. Positivo → SEM PROVA até determinar o dono e eventual ato financeiro. `app/ponto/services/espelho.py:1229-1239`. |
| 1622 | `delta_min` | Zero em universo 1 → FEITA quanto à convergência atual do col369. Diferente de zero → DIVIDA no gravado frente à ata. Identidade do primeiro evento posterior [nao verificado]. `app/ponto/services/fechamento.py:1334-1337`. |
| 1674 | `aceite_sem_folga` | Zero em universo positivo → MORTA quanto ao estoque atual. Positivo → SEM PROVA até decisão sobre competência, precedência e trilha do lote. `app/ponto/services/declarar_dia.py:78-95`, `app/docs/BACKLOG.md:1650,1674`. |
| 1795 | `casos_autorizaveis` | Positivo → FEITA, insumo sintético disponível. Zero → SEM PROVA, precisa localizar outro sintético ou preparar o caso. `app/ponto/services/gestao_he.py:397-434`. |
| 1837 | `dias_sem_carimbo` | Zero em universo positivo → MORTA quanto ao estoque atual. Positivo → SEM PROVA quanto ao dono histórico e eventual tratamento da competência paga. `app/folha/porta_export.py:286-315`. |
| 1914 | `encerrados_vizinhos_outros` | Dois encerrados → MORTA quanto aos chamados nominais. Vizinho indevidamente cobrado ainda vivo → DIVIDA. Outros casos → SEM PROVA. Cura geral do emissor depende de RED próprio. `app/ponto/services/lastro.py:100-117,180-211`. |
| 1923 | `excesso_e_donos` | Zero em universo positivo → MORTA quanto ao estoque. Excesso com dono ESTRUTURA → DIVIDA, dinheiro sim. Excesso somente CADASTRO, BATIDA ou dono indeterminado → SEM PROVA até tratar os casos. `app/ponto/management/commands/e6_oraculo.py:53-110,128-195`. |
| 2118 | `casos` | Quatro casos concordantes com a rubrica indicada pelo juiz → ABSORVIDA por FERIADO-UM-JUIZ. Cadastro inconsistente → ação do admin, SEM PROVA. Rubrica divergente ou assinatura alterada → SEM PROVA até apurar dono e efeito. `app/ponto/calculador/regras.py:370-377`. |

## Script único

Envelope seguido: `bin/sonda_leitura.sh:235-240` abre o Django no tenant `juliani`, conforme o exemplo de `bin/sonda_frota.sh:42-47`. A credencial de leitura está definida em `bin/sonda_leitura.sh:136-164`.

A proposta limita cada obra a 20 segundos e 80 consultas, com oito execuções independentes e transações somente leitura. O tempo efetivo e os resultados em produção estão [nao verificado]. O limite de consultas pode deixar um julgamento parcial, expressamente como ERRO ou dono indeterminado.

```python
import io
import logging
import signal
from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import date, timedelta

from django.db import connection, transaction
from django.utils import timezone


class TempoExcedido(BaseException):
    pass


class ConsultasExcedidas(BaseException):
    pass


class SaidaReservada(io.TextIOBase):
    def write(self, texto):
        return len(texto)


def executar(numero, funcao):
    consultas = 0

    def contar(execute, sql, params, many, context):
        nonlocal consultas
        consultas += 1
        if consultas > 80:
            raise ConsultasExcedidas()
        return execute(sql, params, many, context)

    def alarme(signum, frame):
        raise TempoExcedido()

    anterior = signal.signal(signal.SIGALRM, alarme)
    nivel = logging.root.manager.disable

    try:
        signal.setitimer(signal.ITIMER_REAL, 20)
        logging.disable(logging.CRITICAL)

        with redirect_stdout(SaidaReservada()), \
             redirect_stderr(SaidaReservada()), \
             transaction.atomic():

            with connection.cursor() as cursor:
                cursor.execute("SET TRANSACTION READ ONLY")
                cursor.execute("SET LOCAL statement_timeout = '5s'")

            with connection.execute_wrapper(contar):
                medida, valor, universo = funcao()

        print(f"BACKLOG {numero} | {medida}={valor} | universo={universo}")

    except (Exception, TempoExcedido, ConsultasExcedidas) as erro:
        print(
            f"BACKLOG {numero} | ERRO={type(erro).__name__}"
            " | universo=?"
        )

    finally:
        signal.setitimer(signal.ITIMER_REAL, 0)
        signal.signal(signal.SIGALRM, anterior)
        logging.disable(nivel)


def obra1462():
    # app/ponto/turnos.py:592-607,3295-3394
    from colaboradores.models import Colaborador
    from ponto.models import FechamentoMensal
    from ponto.janelas import janela_fechamento
    from ponto.turnos import CargaDaJanela, _fim_fechado

    ids = (43, 924, 882, 968, 947, 30, 643)
    pessoas = list(
        Colaborador.objects.filter(pk__in=ids)
        .select_related("empresa")
    )
    mensais = {
        f.colaborador_id: f
        for f in FechamentoMensal.objects.filter(
            colaborador_id__in=ids, mes=10, ano=2026
        )
    }

    grupos = defaultdict(list)
    for pessoa in pessoas:
        grupos[janela_fechamento(10, 2026, pessoa.empresa)].append(pessoa)

    zero = ausente = sem_vinculo = 0

    for (ini, fim), grupo in grupos.items():
        carga = CargaDaJanela(grupo, ini, fim)

        for pessoa in grupo:
            pares = [
                turno for turno in carga.turnos(pessoa)
                if ini <= turno.data_turno <= fim
                and _fim_fechado(turno) is not None
            ]
            if not pares:
                continue

            fechamento = mensais.get(pessoa.pk)

            if fechamento is None:
                ausente += 1
            elif not any((
                fechamento.horas_trabalhadas,
                fechamento.horas_folga_trabalhada,
                fechamento.horas_extras_50,
                fechamento.horas_extras_100,
                fechamento.horas_extras_100_feriado,
            )):
                zero += 1

            if any(
                carga.vinculo(pessoa, turno.data_turno) is None
                for turno in pares
            ):
                sem_vinculo += 1

    return (
        "zero_ausente_sem_vinculo",
        (zero, ausente, sem_vinculo),
        len(pessoas),
    )


def obra1622():
    # app/folha/export.py:329-339
    # app/ponto/services/dia_pago.py:399-436
    from ponto.models import FechamentoMensal
    from folha.export import grade_do_fechamento
    from ponto.services.dia_pago import por_dia_da_grade

    fechamento = (
        FechamentoMensal.objects.filter(
            colaborador_id=369, mes=10, ano=2026
        )
        .select_related("colaborador__empresa")
        .first()
    )

    if fechamento is None or fechamento.minutos_realizados is None:
        return "delta_min", 0, 0

    grade = grade_do_fechamento(fechamento)
    _, previsto, realizado = por_dia_da_grade(grade)

    if not previsto:
        return "delta_min", 0, 0

    campo = fechamento._meta.get_field("minutos_realizados")
    devido = campo.get_prep_value(sum(realizado.values()))

    return (
        "delta_min",
        devido - fechamento.minutos_realizados,
        1,
    )


def obra1674():
    # app/chamados/models.py:4164-4176
    # app/chamados/services/validacao.py:509-511
    # app/ponto/precedencia.py:194-218
    from chamados.models import PerguntaDisputa
    from chamados.services.validacao import _e_aceite_de_folga
    from escala.alimentacao import vinculos_dos_dias
    from escala.models import FolgaDia
    from ponto.precedencia import folga_lancada_do_dia

    perguntas = PerguntaDisputa.objects.filter(
        PerguntaDisputa.q_validada_pelo_ato(),
        data_evento__isnull=False,
    ).only("colaborador_id", "data_evento", "resposta_colab")

    dias = {
        (p.colaborador_id, p.data_evento)
        for p in perguntas.iterator(chunk_size=1000)
        if _e_aceite_de_folga(p)
    }

    if not dias:
        return "aceite_sem_folga", 0, 0

    ids = {cid for cid, _ in dias}
    ini = min(d for _, d in dias)
    fim = max(d for _, d in dias)

    vinculos = vinculos_dos_dias(dias)
    folgas = defaultdict(list)

    for folga in (
        FolgaDia.objects.filter(
            escala_colaborador__colaborador_id__in=ids,
            data__range=(ini, fim),
        )
        .select_related("escala_colaborador")
        .order_by("pk")
    ):
        chave = (folga.escala_colaborador.colaborador_id, folga.data)
        folgas[chave].append(folga)

    pendentes = sum(
        folga_lancada_do_dia(folgas.get(chave), vinculos[chave]) is None
        for chave in dias
    )

    return "aceite_sem_folga", pendentes, len(dias)


def obra1795():
    # app/docs/BACKLOG.md:1789
    # app/ponto/views.py:668-676
    # app/ponto/services/gestao_he.py:397-434
    from colaboradores.models import Colaborador
    from ponto.services.gestao_he import (
        competencia_de_hoje,
        itens_sem_decisao,
    )
    from folha.export import competencia_entregue

    pessoa = (
        Colaborador.objects.select_related("empresa")
        .filter(matricula_hasner=1805)
        .first()
    )

    if pessoa is None:
        return "casos_autorizaveis", 0, 0

    mes, ano = competencia_de_hoje(pessoa.empresa)

    if competencia_entregue(pessoa.empresa_id, mes, ano):
        return "casos_autorizaveis", 0, 0

    itens = itens_sem_decisao(
        pessoa.empresa,
        mes,
        ano,
        limite=int(pessoa.empresa.limite_decisao_he_min or 0),
        so_acima=True,
        colab=pessoa.pk,
    )

    return "casos_autorizaveis", len(itens), 1


def obra1837():
    # app/folha/porta_export.py:286-315
    from django.db.models import Count, Q
    from ponto.models import DiaPago
    from folha.porta_export import regua_das_linhas

    grupos = list(
        DiaPago.objects.filter(
            colaborador__empresa_id=2,
            mes=9,
            ano=2026,
            versao="motor",
            tipo=DiaPago.TIPO_DIA,
        )
        .values("colaborador_id")
        .annotate(
            n=Count("pk"),
            vazio=Count("pk", filter=Q(versao_motor="")),
        )
    )

    exemplo = next((g for g in grupos if g["vazio"]), None)

    if exemplo is not None:
        carimbos = regua_das_linhas(
            exemplo["colaborador_id"], 9, 2026
        )["lavra_regua"]

        if carimbos.get("", 0) != exemplo["vazio"]:
            raise ValueError()

    return (
        "dias_sem_carimbo",
        sum(g["vazio"] for g in grupos),
        sum(g["n"] for g in grupos),
    )


def obra1914():
    # app/ponto/services/lastro.py:100-117,180-211
    # app/chamados/services/cobranca_folha.py:29-36
    from chamados.models import ChamadoColaborador
    from chamados.catalogo.motor import VIVOS
    from chamados.services.cobranca_folha import dia_do_chamado
    from escala.models import CelulaDia
    from ponto.services.lastro import marcos_acesos, marcos_inexistentes

    encerrados = vizinhos = outros = universo = 0

    for chamado in ChamadoColaborador.objects.filter(
        pk__in=(34548, 29292), colaborador_id=868
    ):
        universo += 1

        if chamado.status_local not in VIVOS:
            encerrados += 1
            continue

        dia = dia_do_chamado(chamado)
        if dia is None:
            outros += 1
            continue

        vespera = dia - timedelta(days=1)
        celulas = {
            c.data: c
            for c in CelulaDia.objects.filter(
                colaborador_id=868, data__in=(dia, vespera)
            )
        }

        atual = celulas.get(dia)
        anterior = celulas.get(vespera)

        if (
            atual is not None
            and anterior is not None
            and marcos_inexistentes(chamado, atual)
            and marcos_acesos(chamado, anterior) is True
        ):
            vizinhos += 1
        else:
            outros += 1

    return (
        "encerrados_vizinhos_outros",
        (encerrados, vizinhos, outros),
        universo,
    )


def obra1923():
    # app/ponto/models.py:330-356
    # app/folha/export.py:125-143
    # app/ponto/management/commands/e6_oraculo.py:53-110,128-195
    from decimal import Decimal
    from colaboradores.models import Colaborador
    from ponto.models import DiaPago
    from escala.models import CelulaDia
    from ponto.janelas import janela_fechamento
    from ponto.services.cxr_na_lista import cxr_lavrado
    from ponto.management.commands.e6_oraculo import InsumosDoDono

    linhas = list(
        DiaPago.objects.filter(


[truncado em 20000 de 26499 caracteres]

## 18/12 17:50 · sessao 6c4f1d521e98 · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 7 | proximo: invalidar o Raio-X quando mudar o recorte e selar a resposta atrasada | onde: app/templates/folha/exportar.html:23-55

## 1. PRONTO — os quatro bloqueios anteriores

| Bloqueio de s12b | Resultado na s13 | Evidência |
|---|---|---|
| D1 — Menu do Retrato perdia o recorte | **Fechou** | O Retrato fornece o recorte inicial e vincula o menu ao formulário vigente. `app/templates/folha/retrato_folha.html:28-50` |
| D2 — Atalho e menu discordavam | **Fechou** | Ambos consultam o mesmo formulário no clique. `app/templates/ponto/fechamento.html:3-4,50,88` `app/templates/base.html:345-356` |
| D3 — Ano válido substituído silenciosamente | **Fechou** | O ano solicitado passa a integrar as opções. `app/folha/views.py:99-105` |
| D4 — Prévia antiga conservava POST errado | **Fechou** | A troca elimina a prévia, sincroniza as requisições e mantém os formulários separados. `app/templates/folha/exportar.html:23-25` `app/templates/folha/index.html:86-99` |

O clique específico do aval, empresa visível em 11/2026, preserva o trio tanto pelo menu oficial do Retrato quanto pelo atalho do Fechamento anterior. `app/templates/base.html:153,259` `app/templates/folha/retrato_folha.html:28-29` `app/templates/ponto/fechamento.html:88` `app/folha/views.py:95-105`

A volta direta para Folha também preserva o recorte empacotado. As voltas condicionais pela prévia e pelo Raio-X receberam o mesmo tratamento, embora dependam de um motivo órfão, tratado na fila 4. `app/templates/folha/index.html:18-24,44-57` `app/folha/views.py:405-414,738-745` `app/core/respostas.py:97-120`

### FILA 1 — Navegação e recortes parciais

- Todas as empresas em 11/2026 abre Folha sem empresa e em 12/2026. O comportamento está expressamente selado pelo teste. `app/folha/views.py:93-105` `app/folha/tests/test_fechamento_para_folha.py:292-294`
- Filtrar dentro do Fechamento descarta o envelope de volta. As setas de competência conservam o envelope original, portanto Voltar recupera a competência de origem. `app/templates/ponto/fechamento.html:37-60`
- Abrir o link em outra aba pelo menu de contexto pode utilizar o endereço anterior, pois sua atualização depende do evento `click`. `app/templates/base.html:345-356`

## 2. SEMÂNTICA

| Etapa | Escritor ou leitor |
|---|---|
| Chegada | `_seletores_folha` sanitiza e resolve o GET. `app/folha/views.py:88-113` |
| Formulário | Os seletores recebem os valores resolvidos. `app/templates/folha/index.html:95-129` `app/templates/folha/exportar.html:28-49` |
| Prévia | HTMX transmite o trio e `dias_que_seguram` classifica aquele recorte. `app/folha/views.py:348-365` |
| POST | O formulário da prévia contém o trio consultado. Folha também possui formulário próprio com os seletores vigentes. `app/folha/views.py:465-472` `app/templates/folha/index.html:87-137` |
| TXT | A porta valida o POST, recalcula e monta as linhas para a empresa e competência recebidas. `app/folha/views.py:127-158,204-210,257-303` |

Competência designa o mês de encerramento da janela de apuração. Com corte 21, 11/2026 corresponde a 21/10–20/11. O mês civil permanece como valor padrão da chegada sem recorte. `app/ponto/janelas.py:22-45,66-76` `app/folha/views.py:93-105`

O contraexemplo anterior de geração pelo formulário antigo da prévia está corrigido. `app/templates/folha/exportar.html:23-25` `app/folha/tests/test_fechamento_para_folha.py:324-379`

### BLOQUEIA 1 — Raio-X de outra empresa permanece na tela de Exportar

Contraexemplo pelo caminho existente da interface.

1. Abrir Exportar em E, 11/2026, e consultar o Raio-X.
2. Trocar a empresa para F, mantendo 11/2026. A troca limpa exclusivamente `preview-box`.
3. O Raio-X de E permanece em `raiox-box`, enquanto a nova prévia e o formulário do TXT passam a representar F. `app/templates/folha/exportar.html:23-55`

O cabeçalho do Raio-X identifica somente mês e ano. Assim, a mesma tela pode apresentar silenciosamente os colaboradores e contadores de E junto da prévia de F. O produtor é a view efetiva, que consulta `dias_que_seguram` para a empresa recebida. `app/folha/views.py:622-636,674-685`

O atalho Raio-X do próprio Fechamento também conserva a empresa anterior quando se troca o seletor antes de Filtrar. `app/templates/ponto/fechamento.html:53-59,88-89`

O teste novo verifica os parâmetros enviados ao Raio-X, porém troca a empresa sem entregar sua resposta e sem conferir a permanência do conteúdo anterior. `app/folha/tests/test_fechamento_para_folha.py:381-412`

A classificação é **BLOQUEIA** pela mistura silenciosa de dados entre empresas na interface. Um TXT efetivamente incorreto em produção permanece [nao verificado].

## 3. VISIBILIDADE

Na chegada a Folha e Exportar:

| Entrada | Resultado |
|---|---|
| Usuário sem a ação exigida | Redirecionamento ao dashboard |
| Empresa inexistente, inativa ou de diagnóstico | Empresa vazia e competência civil |
| Empresa textual ou ID fora da faixa | Empresa vazia e competência civil |
| Empresa válida, mês 0 ou 13 | Mês civil |
| Empresa válida, ano fora de 2000–2100 | Ano civil |
| Somente empresa válida | Mês e ano civis |
| Somente mês e ano | Empresa vazia e competência civil |

`app/folha/views.py:88-122,480-493` `app/core/sanitiza.py:11-35` `app/colaboradores/queries.py:78-87`

### FILA 2 — Visibilidade e sanitização das portas diretas

A visibilidade do dropdown considera empresas ativas e exclui empresas de diagnóstico. A autorização RBAC verifica ações do usuário. `app/colaboradores/queries.py:78-87` `app/colaboradores/mixins.py:322-331`

Contraexemplos:

- A prévia direta aceita o ID de uma empresa excluída do dropdown e converte mês 13 sem validação de faixa, podendo falhar ao construir a janela. `app/folha/views.py:348-361` `app/ponto/janelas.py:22-33`
- O POST valida mês e ano, mas resolve a empresa pelo gerente geral de objetos. `app/folha/views.py:134-145`
- O Retrato também resolve a empresa da URL ou preferência pelo gerente geral. `app/folha/views_retrato.py:149-166`

A própria documentação de `empresas_visiveis` distingue exportação de visibilidade de UI. Uma proibição de acesso individual por empresa permanece [nao verificado]. `app/colaboradores/queries.py:78-83`

O SaaS configura isolamento por schema. Vazamento entre clientes em produção [nao verificado]. `app/config/settings/saas.py:34-53,68,83-95`

## 4. CHEGADA SEM RECORTE

A entrada pelo menu de outra tela administrativa conserva o comportamento civil descrito na main pelo anexo x_1. O menu tem os blocos vazios por padrão e a prévia automática exige empresa selecionada. `app/templates/base.html:259` `app/folha/views.py:93-105` `app/templates/folha/index.html:97` `app/templates/folha/exportar.html:28`

### FILA 3 — Custo da prévia automática

Entrar com uma empresa válida passa a executar a classificação da competência e o detalhamento por colaborador retido. `app/folha/views.py:361` `app/folha/fora_da_folha.py:150-178`

O custo real para J.A em 11/2026 permanece [nao verificado].

A prévia consulta o estado da porta. O disparo da medição, a aprovação e o registro da exportação ficam no caminho POST. `app/folha/porta_export.py:1367-1407,1420-1459` `app/folha/views.py:127-158,237-247,298-303`

## 5. CASCAS

`base.html` é a casca administrativa. `base_app.html` possui estrutura própria. As quatro telas examinadas estendem diretamente `base.html`. `app/core/context_processors.py:195-210` `app/templates/base_app.html:84-95` `app/templates/folha/index.html:1` `app/templates/folha/exportar.html:1` `app/templates/folha/retrato_folha.html:1` `app/templates/ponto/fechamento.html:1`

- **Demais telas administrativas:** os blocos vazios conservam o destino padrão. O manipulador retorna quando inexiste formulário vinculado. `app/templates/base.html:259,345-348`
- **HTMX do Retrato:** funciona para a troca parcial da barra e lista, pois o formulário permanece e o manipulador consulta seus valores no clique. `app/templates/folha/retrato_folha.html:34-55` `app/folha/tests/test_fechamento_para_folha.py:245-294`
- **Duas trocas consecutivas:** os testes conferem os dois destinos após mudanças do seletor. `app/folha/tests/test_fechamento_para_folha.py:296-310`
- **Voltar do navegador:** há recarga no `pageshow` para páginas restauradas do bfcache. O Retrato pode retornar ao recorte original da URL depois de uma troca HTMX. Incluído na fila 1. `app/static/pwa.js:431` `app/templates/folha/retrato_folha.html:41-44` `app/folha/views_retrato.py:155-159`

Smoke integral nas duas cascas, restauração real pelo navegador e inserção de página inteira via HTMX [nao verificado].

## 6. SELO

O anexo x_3 registra controle com 44 testes verdes, RED com 11 falhas e cinco mutantes mortos, incluindo a reaplicação de `s13_atalho_parado`. `x_3_red_mutantes.txt:1-8` [nao verificado]

Há mordida pela regra. Os testes comparam parâmetros estruturados, opções selecionadas, envelopes, cancelamento de requisição e dados submetidos pelo formulário. `app/folha/tests/test_fechamento_para_folha.py:42-56,284-310,342-379` `app/core/tests/test_setas_voltar_origem.py:111-120`

### FILA 4 — Fixture sem produtor vivo

As setas da prévia e do Raio-X ainda dependem do motivo `nao_aprovado`, fabricado pelo mock. O juiz vivo retirou a aprovação das condições de entrada no TXT. `app/folha/tests/test_volta_do_fechamento.py:186-193` `app/folha/export.py:879-892,968-972`

Essas setas permanecem órfãs. `app/folha/views.py:405-414,738-745`

### FILA 5 — Limites do selo

As empresas da fixture são representáveis pelo modelo. Um universo com colaborador elegível também é possível pelo juiz vivo. `app/folha/tests/test_fechamento_para_folha.py:23-26,127-134` `app/colaboradores/models.py:40-44` `app/folha/export.py:954-967`

Restam lacunas:

- O teste fabrica a elegibilidade e intercepta o POST antes do envio efetivo. `app/folha/tests/test_fechamento_para_folha.py:127-134,361-379`
- A preferência testada usa a chave artificial `teste`, enquanto o Retrato usa `retrato_folha_empresa`. O relógio congelado também reduz a capacidade de detectar uma regravação pelo timestamp. `app/folha/tests/test_fechamento_para_folha.py:17,137,167-170` `app/folha/views_retrato.py:59,155-159`

## 7. CLASSES HISTÓRICAS

### FILA 6 — Competência civil e relógio fora da borda

O seletor foi consolidado, mas seu valor padrão permanece registrado como pendência do juiz de competência. `app/folha/views.py:93-105` `app/core/juizes.py:757,837`

Contraexemplo em 25/12/2026, com corte 21 e GET contendo somente empresa. Folha seleciona 12/2026 e `janela_atual` responde 01/2027. `app/ponto/janelas.py:36-45,72-75`

Permanece também o relógio independente da classificação da prévia, declarado no próprio serviço. `app/folha/fora_da_folha.py:141-144` `app/folha/export.py:1432-1439`

### FILA 7 — Comentário falso

O Retrato ainda afirma que fica fora do menu, embora seja o destino do botão Fechamento da navbar. `app/templates/folha/retrato_folha.html:26` `app/folha/views_retrato.py:255` `app/templates/base.html:153`

| Classe | Resultado |
|---|---|
| Segundo juiz do seletor | Chegadas consolidadas. Fila 6. |
| Derivação paralela | D2 e D3 fechados. |
| Relógio fora da borda | Fila 6. |
| Selo sem mordida | Cinco mutantes mortos. Filas 4 e 5. |
| Campo com dois significados | Bloqueia 1 e fila 6. |
| Órfão deixado pela volta | Fila 4. |
| Comentário falso | Filas 4 e 7. |

**Veredito:** o item específico do aval está atendido, mas a certificação permanece bloqueada pela coexistência do Raio-X antigo com o novo recorte de Exportar. `app/templates/folha/retrato_folha.html:28-29` `app/templates/folha/exportar.html:23-55`

Verificação exclusivamente por leitura da cópia e dos anexos. Identidade Git, execução independente dos testes e efeitos reais em produção [nao verificado]. [nao verificado]

## 18/12 17:49 · sessao 8d7106f8b06a · INTERVALO-REFATORA-NO-JUIZ-1812-1615 · verificador · origem=Code

RESUMO: vermelho | proximo: medir impacto efetivo da fatia 1 | onde: app/docs/CORTES.md:706

**A. Conferência do aval**

- Conferem o juiz declarado, o leitor cadastral único, a LEI-AKITA 4, a L-031, a L-084, a L-099 e o corte TURNO-CURTO. (`app/core/juizes.py:1220`, `app/ponto/juiz_batida.py:136`, `CLAUDE.md:17`, `app/docs/LEIS.md:79,118,124`, `app/docs/CORTES.md:708`)
- Os seis verificadores, bloqueios 4,1,0,3,2,4, sete controles da c71 e o caso col1023 de 06/11 permanecem [nao verificado]. x_2 reconhece a primeira limitação. O hash também permanece [nao verificado].
- Os 59.213 dias, zero não lidos e partição completa são coerentes aritmeticamente com x_3. Execução na sombra [nao verificado]. A cobertura não resolve o portão de impacto. (`app/docs/CORTES.md:706`)
- O mapa de oito sítios está ausente do x_2 fornecido. A contagem 8 → 0 permanece [nao verificado].

**B. Escopo**

A migração da decisão para o juiz existente cabe no aval. O toque no motor está limitado à leitura dessa decisão. (`CLAUDE.md:28,119,190-192`)

A dispensa das sondas c71/c73 encolhe o item 1 literal. A equivalência da medida substituta permanece [nao verificado]. O congelamento adicional no DNA, proposto em x_5, exige fundamentação própria de escopo. (`CLAUDE.md:28-29`)

**C. Leis vivas**

O redesenho é compatível com a LEI-AKITA. A abertura imediata do construtor contraria a ENTRADA-DE-OBRA e o LACO-MEDE-IMPACTO. (`CLAUDE.md:233-238`, `app/docs/CORTES.md:706`)

As decisões anteriores de 18/12 invocadas em x_5 permanecem [nao verificado]. Os anexos x_3 e x_4 fornecidos são a medida e seu script, respectivamente.

**D. PRONTO**

Verificável mediante bateria pela regra, quatro propriedades fixas, censo antes/depois, DIFF das três competências por dono e proteção das exportadas. O censo deve incluir a dedução noturna ainda existente. (`app/docs/LEIS.md:124,159`, `app/ponto/motor_calculo_v2.py:1105`, `CLAUDE.md:171-174`)

**E. ENTRADA-DE-OBRA**

1. **JÁ FAZ?** Não. F7c cobra 270 trabalhados e 60 descontados. A guarda `_liq > 360` conserva os 330 minutos integrais na main. O `expectedFailure` confirma o defeito documentado. Execução do teste [nao verificado]. (`app/ponto/tests/test_o280_bateria_da_lei.py:2086-2110`, `app/ponto/motor_calculo_v2.py:3068-3093`)

2. **QUANTO AFETA?** x_3 relata candidatos da família 12x36, com os seguintes minutos de pausa carimbada e colaboradores distintos.

   | Comp. | Colabs | Minutos |
   |---|---:|---:|
   | 10 | 2 | 162,99 |
   | 11 | 2 | 38,46 |
   | 12 | 1 | 60,86 |

   Todos [nao verificado]. Há inclusive um candidato L-084 e outro com bruto zero, compatível com o colapso posterior da janela. (`app/ponto/motor_calculo_v2.py:1660-1670`)

   **Falta medir**, por competência, colaboradores e dias distintos com delta efetivo, somando os minutos alterados por rubrica. O predicado inicial é a execução de `Motor12x36.calcular_periodo`, inclusive delegações, com par fechado, `0 < (s-e) ≤ 360 min` após `_janela_do_par`, e `_intra_real(_intervalos_na_janela(e,s,intervalos)) > 0`. Aplicar a classificação L-084 real, as exclusões contratuais e conferir o efeito no resultado mensal, inclusive créditos admitidos. (`app/ponto/motor_calculo_v2.py:1950-1975,2186-2201,2838-2857,3057-3097,3831-3868`)

   A decisão depende dessa medida e da condição de dinheiro exportado errado. (`app/docs/CORTES.md:706`)

3. **CABE NA ORIGEM?** O cadastro válido de F7c já descreve a pausa. O defeito nasce na valoração financeira. Cadastro ou aviso simples não corrigem essa conta. (`app/ponto/tests/test_o280_bateria_da_lei.py:2090-2098`, `app/ponto/motor_calculo_v2.py:3068-3083`)

**Conclusão:** mede antes. O corte manda refatorar, sem dispensar nenhuma das três perguntas. Abaixo do limite legal de entrada, aplica-se a saída simples. (`CLAUDE.md:233-238`, `app/docs/CORTES.md:706`)

As pendências desta decisão são de medição e comprovação documental. (`CLAUDE.md:199-203`)

perguntas de lei: 0

## 18/12 17:48 · sessao d611b4f63f03 · ESTOQUE-PARADO-1812-1700 · verificador · origem=Code

RESUMO: verde | proximo: concluir os registros apos a auditoria | onde: app/docs/BACKLOG.md:9

**A. Conferencia**

1. **REMEDE:** encerrada conforme RELATO.md:817. **ACORDA:** divergencia corrigida por x_2, com aprovacao da c8 e pouso `4f68724a8` (RELATO.md:1331-1332). A prova do efeito permanece pendente (RELATO.md:6036). A retirada da fila vale pelo corte literal.
2. **EV:** PAR encerrada e medida de 36/242 tipos, 41 colaboradores registrada (BACKLOG.md:2165, RELATO.md:4767). Medicao em producao [nao verificado]. Dono adequado (BACKLOG.md:2950). As ressalvas do cadastro conferem (cadastro_tipo.py:110,166-173,231; test_jm_derivado.py:77; limbo_folgas.py:92).
3. **CUSTO:** item 2 confirmado (bin/disjuntor.py:589,692). O efeito das 13:13 pertence à ACORDA-NA-PORTA-USO (BACKLOG.md:2546). Zero ocorrencias em 885 agentes [nao verificado]. Esse numero determina o encerramento.
4. **PREVISTO:** x_3 sustenta a independencia tecnica. Guarda e travas existem (fechamento.py:1106,1932; folha/export.py:599,668). Serie com O317 correta (PISTA.md:48). Censo de arquivos em voo e medida 697/653/602 pares com zero alteracoes [nao verificado]. A disponibilidade dos arquivos determina a liberacao.
5. **LIMPEZA:** maquina e guardas historicamente registradas (RELATO.md:4794,5171). Inventario de 886/490 copias e scripts do seco4 [nao verificado]. Os numeros alteram a lista, permanecendo necessario o `!` (CLAUDE.md:188-191).

**B.** A execucao cabe no aval. O destino do aviso atende MENOS-E-MAIS (CLAUDE.md:175-180). A subida do inventario preserva a ordem de construcao (BACKLOG.md:2967).

**C.** Nenhuma oposicao de lei identificada (LEIS.md:62,67,140; CLAUDE.md:207-209). Em x_6, «Segue a fila» e «a obra de reorganizar e limpar nasce depois» permitem continuar as obras preexistentes. A cronologia dos commits e dos despachos permanece [nao verificado]. [nao verificado]

**D.** PRONTO verificavel pela linha RAIAS (BACKLOG.md:9; bin/tests/test_raias_viva.sh:2), lista nominal das copias, destino do aviso e despacho da PREVISTO no RELATO. Cumprimento posterior à copia fornecida [nao verificado].

perguntas de lei: 0

## 18/12 17:47 · sessao db24fe1fd79e · AUDITA-REGISTROS · leitura · origem=Code

RESUMO: 2 FEITAS, 7 ABSORVIDAS, 1 DIVIDA documental, 0 MORTAS | decididas 10 | sonda 3 | sem prova 18 | proximo: rodar a sonda de leitura | onde: bin/sonda_leitura.sh:239

| BACKLOG linha | Obra | Balde | Prova ou o que resolveria | Dinheiro |
|---:|---|---|---|---|
| 2357 | FIM-DE-SEMANA-JA | SEM PROVA | Recuperar laudo de domingo com Retrato pós-lavra e zero por classe. app/docs/BACKLOG.md:2357,2187 | Sim |
| 2425 | E4C-RAJADA-DA-REGENERACAO | ABSORVIDA | E4C-F5-INSTANTE recebeu expressamente o achado 7 e pousou. app/docs/RELATO-ARQUIVO.md:56771, app/docs/BACKLOG.md:2424. Cura específica [nao verificado]. | Não |
| 2446 | SONDA-ESPURIAS-RAMO2 | FEITA | Quatro lados concluídos, 963 colaboradores, 99 sobras, RAMO2 mudou 0 dos 14. app/docs/RELATO-ARQUIVO.md:56288,57318 | Não |
| 2461 | FALTA-APROVADA-MOVE-O-TXT-ENTREGUE | SEM PROVA | Ensaio com rollback dos 19 casos e decisão do DP para os 34. app/docs/BACKLOG.md:2461, app/docs/RELATO.md:11125 | Sim |
| 2478 | POSTMORTEM-POR-OBRA-SUMIU | DIVIDA | A obrigação da medida por pouso permanece em .claude/skills/cura-e-selos/SKILL.md:58-64. Pouso A4 registrado sem a medida completa em app/docs/RELATO.md:9331. Série integral [nao verificado]. | Não |
| 2488 | C11-OPUS-3-MOTIVO-FAIXA-151 | SEM PROVA | Recuperar o fila.md identificado em app/docs/BACKLOG.md:2485 e conferir o motivo próprio publicado por app/ponto/services/espelho.py:176-187. | Não |
| 2522 | F5-BECO-PENDENTE-SEM-ACAO | SEM PROVA | Recuperar os 37 PKs originais para sondar a tarefa em lote. O universo integral tinha 10.092 pendentes. app/docs/RELATO-ARQUIVO.md:44908-44909 | Não |
| 2537 | V2-I2-COL270-DONO | SEM PROVA | Recuperar fotografia ou trilha de 29/10. Ata histórica declarada irrecuperável. app/docs/RELATO-ARQUIVO.md:48634, app/docs/BACKLOG.md:2537 | Sim |
| 2541 | CONTRATO-MOTOR-LE-O-TURNO | SEM PROVA | Recuperar o dossiê integral das quatro entregas do aval. app/docs/RELATO.md:10677,990-991 | Sim |
| 2543 | SELOS-HOST-VERMELHOS-NO-ORIGIN | ABSORVIDA | SELOS-DE-HOST-VERMELHOS-NO-MAIN, ATOMICIDADE-PORTA-NO-MAIN e ORFAOS-DOS-CENSOS-DE-HOST receberam os quatro selos e seus resíduos. app/docs/RELATO.md:3916,3945,4055,4540, app/docs/BACKLOG.md:2674,3351 | Não |
| 2563 | E1-FILA-OPUS6-FILA | SEM PROVA | Acervo V2-2 medido e repasse pousado. Restam ensaio de concorrência e medida do custo. app/docs/RELATO-ARQUIVO.md:47312,47275, app/docs/BACKLOG.md:2565-2566 | Não |
| 2573 | E4B-D3-ARQUIVAR-PRESCRITOS | SONDA | Cron desligado em app/config/crons.py:1566. Medir estoque e verbos pelo juiz chamado em app/chamados/management/commands/arquivar_prescritos.py:43-63. | Não |
| 2577 | E3-X2-NUNCA-JULGADAS | ABSORVIDA | CLASSE-D/LU2-07. Medição posterior com zero nunca lavrados e exclusão operacional da empresa 1. app/docs/RELATO-ARQUIVO.md:46017, app/docs/CORTES.md:609, app/chamados/services/vigia_fio.py:282-293 | Não |
| 2578 | E3-COL962-C6-X-LAMPADA | SONDA | Caso identificado em 25/10, intervalo_saida. app/docs/RELATO-ARQUIVO.md:46947-46948. Juízes em app/chamados/juizes.py:974,1042 | Não |
| 2581 | ORDEM-ATE-O-ZERO | SEM PROVA | Recuperar três medições em dias distintos com alcance, hoje+ e alarme zero. app/docs/BACKLOG.md:2581 | Não |
| 2603 | BO-0611-05-DESLIGADO-FERIAS | SEM PROVA | DP precisa decidir as duas regras de pagamento e abono. app/docs/BACKLOG.md:2603, app/docs/LEIS.md:78 | Sim |
| 2613 | DECLARADO-X-GRAVADO-PASSIVO-11 | FEITA | Lista e DIFF entregues no escopo original de leitura. app/docs/RELATO.md:10658,10663. Conclusão do APPLY posterior [nao verificado], app/docs/BACKLOG.md:2153. | Sim |
| 2616 | DXG-DONOS-ESTRUTURA-390-920-941 | ABSORVIDA | FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO recebeu expressamente os três casos e encerrou por medida zero da comp 11. app/docs/PROMPTS.md:2925, app/docs/BACKLOG.md:2618, app/docs/CORTES.md:713 | Sim |
| 2631 | TELA-DIZ-NAO-ALCANCA-O-ANDROID | SEM PROVA | Smoke no APK nativo dos três retornos da API. app/docs/RELATO-ARQUIVO.md:45618 | Não |
| 2640 | ALCANCE-X-RETRATO | SEM PROVA | Corte decidindo as competências de cada leitor. A diferença permanece em app/ponto/services/he_pendente_lavrado.py:330-345 e app/folha/retrato_folha.py:1432-1447. | Não |
| 2659 | E3-IMPACTO-E-CONTRATOS-DE-ENTRADA | ABSORVIDA | E3-POUSA-O-VERDE e E3-RESTO-R3 reescoparam o aceite. A1-A3 medidos em app/docs/RELATO-ARQUIVO.md:46304-46305,46338,46284. B/C registrados em app/docs/BACKLOG.md:2855-2856. Completude do censo [nao verificado]. | Não |
| 2753 | PERGUNTA-VIVA-COM-CELULA-ABSOLVEU | SONDA | PK 54831, C6, carimbo, elegibilidade da porta automática e tarefa atual. app/docs/RELATO-ARQUIVO.md:46818,46824, app/chamados/services/relavra_via.py:174-187 | Não |
| 2819 | E4-8-COMP-ANTIGA | ABSORVIDA | E4CAL-L1-P1 abrangeu as competências antigas, 35.435 nulas passaram a zero, FM06–10 e TXT preservados. app/docs/BACKLOG.md:995, app/docs/RELATO-ARQUIVO.md:48099-48100 | Não |
| 2836 | V3-E1 | SEM PROVA | Recuperar a raia interrompida, decidir a lei pendente e executar a validação. app/docs/BACKLOG.md:2836, app/docs/RELATO-ARQUIVO.md:48355-48356 | [nao verificado] |
| 2852 | TIPO-ITEM3-CONTRACT | SEM PROVA | Aguardar Expand e contador real. A leitura tolerante permanece em app/ponto/marcos.py:20-29. Pré-requisito pendente em app/docs/RELATO.md:901,3185. | Não |
| 2862 | ESPELHO-VERDADE-FECHO-V2 | ABSORVIDA | APOSENTA-ORACULO-1112-1645 substituiu o portão E6/R1 por casos, ponta a ponta e reprocessamento. app/docs/PROMPTS.md:3766, app/docs/BACKLOG.md:2905. Cura particular E1/E3 [nao verificado]. | Sim |
| 2902 | PISTA3-CHROMIUM-SAI | SEM PROVA | Smoke na pista3 com árvore recomposta, causa medida ou exclusão formal. app/docs/RELATO.md:6181,7345 | Não |
| 2909 | JUIZ-DO-DIA-LE-A-LAMPADA-DA-ATA | SEM PROVA | Sonda concordou nos 28 dias. Falta decisão do destino após a medida seguinte. app/docs/RELATO-ARQUIVO.md:44823,44758 | Não |
| 2913 | SONDA-CHEGA-A-FROTA | SEM PROVA | Recuperar foto posterior à cura e anterior ao cron de 19/11 ou saída da v3. app/docs/RELATO-ARQUIVO.md:44802-44803,45002 | Não |
| 2916 | AUDITORIA-ESPURIAS-FECHA | SEM PROVA | Recuperar predicado perdido dos 73 turnos e concluir item 6. app/docs/RELATO-ARQUIVO.md:44693,44746 | Não |
| 2918 | RESPOSTAS-DE-LEI-1811-1010 | SEM PROVA | Corte do item 7 e prova da obra que cobre o item 8. app/docs/RELATO-ARQUIVO.md:44956-44961 | Não |

### Resultado da sonda → balde

| BACKLOG | Resultado | Balde | Fundamento |
|---:|---|---|---|
| 2573 | Universo positivo, sem_dono=0 | FEITA — medição | app/chamados/services/verbos.py:30-62 |
| 2573 | sem_dono>0 | DIVIDA | app/chamados/catalogo/natureza.py:36-74 |
| 2578 | divergentes>0 | DIVIDA | app/chamados/juizes.py:1633-1731 |
| 2578 | comparaveis>0, divergentes=0 | FEITA — divergência atual zerada | app/chamados/juizes.py:974,1042 |
| 2578 | comparaveis=0 | SEM PROVA | Caso original em app/docs/RELATO-ARQUIVO.md:46947 |
| 2753 | Mesmo caso, viva=1, via_celula=1, fato_em_ausencia=1, elegivel_auto=0, rota=0 e acoes=0 | DIVIDA | app/chamados/services/relavra_via.py:174-187, app/chamados/services/tarefa_do_dia.py:1198-1218 |
| 2753 | Mesmo caso, viva=0, trancada=0 | FEITA — saída do estoque atual | app/chamados/juizes.py:1633-1731 |
| 2753 | Trancada, mecanismo alterado ou viva com porta | SEM PROVA | app/chamados/juizes.py:1130-1155 |
| Todas | Universo=0 ou ERRO | SEM PROVA | Ausência de testemunho suficiente [nao verificado]. |

### Script único

O envelope já configura Django no schema `juliani`, conforme `bin/sonda_leitura.sh:235-240`. A sonda segue o exemplo de `app/chamados/tests/cef_c3_sonda.py:21-22`, com `schema_context` e transação READ ONLY.

Teto programado de 40 consultas de aplicação e 50 segundos por obra. Execução e duração real [nao verificado]. Nenhuma sonda foi executada contra produção.

```python
import io
import logging
import signal
from contextlib import redirect_stdout, redirect_stderr
from datetime import date, timedelta
from time import monotonic

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from core.observ import engolidos


class LimiteConsultas(Exception):
    pass


class LimiteTempo(Exception):
    pass


class ErroRegistradoPeloJuiz(Exception):
    pass


def obra_2573(agora):
    # chamados/management/commands/arquivar_prescritos.py:43-63
    # chamados/services/verbos.py:30-62
    from chamados.catalogo.motor import VIVOS
    from chamados.catalogo.natureza import VERBOS, eh_acionavel
    from chamados.services.painel import montar_qs_filtrado
    from chamados.services.verbos import particionar_verbos

    vivos = montar_qs_filtrado().filter(status_local__in=VIVOS)
    mapa = particionar_verbos(vivos, agora=agora)["mapa"]

    alvos = list(
        vivos.filter(
            criado_em__lt=agora - timedelta(days=30),
            silenciado_ate__isnull=True,
            resgatado_em__isnull=True,
        ).values_list("pk", "modulo_origem")
    )

    medidas = {
        verbo: sum(mapa.get(pk) == verbo for pk, _ in alvos)
        for verbo in VERBOS
    }
    medidas["elegiveis"] = sum(medidas.values())
    medidas["sem_dono"] = sum(
        eh_acionavel(modulo) and mapa.get(pk) not in VERBOS
        for pk, modulo in alvos
    )

    return medidas, len(alvos)


def obra_2578(agora):
    # docs/RELATO-ARQUIVO.md:46947-46948
    # chamados/juizes.py:974,1042,1130,1783
    # chamados/models.py:5149-5163
    from chamados.models import DecisaoPergunta, PerguntaDisputa
    from chamados.juizes import (
        dia_da_pergunta_trancado,
        fato_do_marco_no_espelho,
        pergunta_respondida,
        pergunta_viva,
        tranca_da_consulta,
    )

    perguntas = list(
        PerguntaDisputa.objects.filter(
            colaborador_id=962,
            data_evento=date(2026, 10, 25),
            motivo="intervalo_saida",
            conversa=False,
        ).select_related(
            "celula",
            "disputa__colaborador__empresa",
            "chamado_destino",
        ).prefetch_related("decisoes")
    )

    medidas = dict(
        comparaveis=0,
        divergentes=0,
        sem_lampada=0,
        respondidas=0,
        trancadas=0,
        validadas=0,
    )

    with tranca_da_consulta(perguntas):
        for p in perguntas:
            leitura = DecisaoPergunta.composta(p, agora=agora)
            respondida = pergunta_respondida(leitura)
            trancada = dia_da_pergunta_trancado(p)
            validada = leitura.validada_em is not None
            luz = fato_do_marco_no_espelho(p)
            viva = pergunta_viva(p, agora=agora)

            medidas["sem_lampada"] += int(luz is None)
            medidas["respondidas"] += int(respondida)
            medidas["trancadas"] += int(trancada)
            medidas["validadas"] += int(validada)

            # Recorte comparável ao testemunho original.
            if luz is True and not (
                respondida or trancada or validada
            ):
                medidas["comparaveis"] += 1
                medidas["divergentes"] += int(viva)

    return medidas, len(perguntas)


def obra_2753(agora):
    # chamados/models.py:5149-5163
    # chamados/juizes.py:974,1130
    # chamados/services/relavra_via.py:174-187
    # chamados/services/tarefa_do_dia.py:1198-1218,1264-1275
    from chamados.models import DecisaoPergunta, PerguntaDisputa
    from chamados.juizes import (
        dia_da_pergunta_trancado,
        pergunta_viva,
    )
    from chamados.services.fio import chamado_que_lista
    from chamados.services.relavra_via import q_carimbo_desfazivel
    from chamados.services.tarefa_do_dia import (
        tarefa_do_dia,
        porta_da_tarefa,
    )

    qs = PerguntaDisputa.objects.filter(pk=54831)
    p = qs.select_related(
        "celula",
        "disputa__colaborador__empresa",
        "chamado_destino",
    ).prefetch_related("decisoes").first()

    if p is None:
        return {"encontrada": 0}, 0

    leitura = DecisaoPergunta.composta(p, agora=agora)
    mesmo_caso = (
        p.colaborador_id == 237
        and p.data_evento == date(2026, 11, 7)
        and not p.conversa
    )

    medidas = {
        "id": p.pk,
        "mesmo_caso": int(mesmo_caso),
        "viva": int(pergunta_viva(p, agora=agora)),
        "trancada": int(dia_da_pergunta_trancado(p)),
        "validada": int(leitura.validada_em is not None),
        "via_celula": int(
            leitura.via_resolucao
            == PerguntaDisputa.VIA_CELULA_ABSOLVEU
        ),
        "materializada": int(leitura.materializada_em is not None),
        "fato_em_ausencia": int(
            p.celula_id is not None
            and p.celula.veredito == "fato_em_ausencia"
        ),
        "elegivel_auto": int(
            qs.filter(
                q_carimbo_desfazivel(so_disputa_aberta=True)
            ).exists()
        ),
        "ancora": chamado_que_lista(p) or 0,
        "rota": 0,
        "acoes": 0,
    }

    if mesmo_caso:
        tarefa = tarefa_do_dia(
            p.disputa.colaborador,
            p.data_evento,
            agora,
        )
        porta = porta_da_tarefa(tarefa) or {}
        medidas["rota"] = int(bool(porta.get("rota")))
        medidas["acoes"] = sum(
            len(instancia["acoes"])
            for instancia in tarefa["instancias"]
            if instancia["pergunta_id"] == p.pk
        )
        medidas["nao_sei"] = int(bool(tarefa.get("nao_sei")))

    return medidas, 1


def executar(numero, funcao):
    consultas = 0
    falha_sql = None
    inicio = monotonic()

    def expirar(signum, frame):
        raise LimiteTempo()

    def limitar(execute, sql, params, many, context):
        nonlocal consultas, falha_sql
        consultas += 1

        try:
            if consultas > 40:
                raise LimiteConsultas()
            if monotonic() - inicio >= 50:
                raise LimiteTempo()
            return execute(sql, params, many, context)
        except Exception as exc:
            falha_sql = exc
            raise

    anterior = signal.signal(signal.SIGALRM, expirar)
    nivel_log = logging.root.manager.disable

    try:
        signal.setitimer(signal.ITIMER_REAL, 50)

        # Impede que saídas transitivas exponham dados pessoais.
        logging.disable(logging.CRITICAL)
        antes = engolidos()["total"]

        with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
            with schema_context("juliani"), transaction.atomic():
                with connection.cursor() as cursor:
                    cursor.execute(
                        "SET TRANSACTION ISOLATION LEVEL "
                        "REPEATABLE READ, READ ONLY"
                    )
                    cursor.execute("SET LOCAL statement_timeout = '8s'")

                with connection.execute_wrapper(limitar):
                    medidas, universo = funcao(timezone.now())

                if falha_sql is not None:
                    raise falha_sql

                # core/observ.py:60-79
                if engolidos()["total"] != antes:
                    raise ErroRegistradoPeloJuiz()

                if monotonic() - inicio >= 50:
                    raise LimiteTempo()

                transaction.set_rollback(True)

        saida = ",".join(
            f"{chave}:{int(valor)}"
            for chave, valor in sorted(medidas.items())
        )
        print(f"BACKLOG {numero} | medida={saida} | universo={universo}")

    except Exception as exc:
        print(
            f"BACKLOG {numero} | medida=ERRO:{type(exc).__name__}"
            " | universo=NA"
        )

    finally:
        signal.setitimer(signal.ITIMER_REAL, 0)
        signal.signal(signal.SIGALRM, anterior)
        logging.disable(nivel_log)


executar(2573, obra_2573)
executar(2578, obra_2578)
executar(2753, obra_2753)
```



## 18/12 17:47 · sessao d755b71360f4 · - · - · origem=Ronald (tmux)

| BACKLOG linha | obra | balde | prova ou condição | dinheiro |
|---|---|---|---|---|
| 1795 | O312 | SONDA | Sintético 1805 identificado em `app/docs/BACKLOG.md:1789`; universo autorizável pelo juiz `app/ponto/services/gestao_he.py:397–434`. | não |
| 1815 | O319 | SEM PROVA | Smoke completo dos três passos exigido em `app/docs/BACKLOG.md:1815`. | não |
| 1826 | BO-CARTAO-ESTRELA-X-REALIZADO | SEM PROVA | Autópsia dos pares, sobras, retrato HE e censo dos vigilantes. `app/ponto/services/espelho.py:779–849` e `app/relatorios/pdf_espelho.py:592–617`. | sim |
| 1832 | BO-CARTAO-ESTRELA-COMPLEMENTO-19-10 | SEM PROVA | Replay da foto histórica, quatro variantes e RED identificado pela batida. `app/docs/BACKLOG.md:1832`. | sim |
| 1837 | LAVRA-REGUA-VAZIA-NO-GRAVADO-DA-09 | SONDA | Leitor `app/folha/porta_export.py:286–315`; carimbo legado `app/ponto/models.py:311–313`. | sim |
| 1909 | RELAMPAGO-DURACAO-REMEDIR | SEM PROVA | Valor 30 s em `app/config/crons_duracao.json:21,127`; amostra antiga preservada em `bin/crons_duracao.py:101–118`. Falta placar pós-pouso. | não |
| 1914 | EMISSOR-COBRA-MARCO-DO-TURNO-VIZINHO | SONDA | Juízes em `app/ponto/services/cartorio.py:2294–2328` e `app/ponto/services/lastro.py:100–117,180–211`. | não |
| 1923 | C5-FALTA-MAIOR-QUE-PREVISTO | SONDA | Falta decidida em `app/folha/export.py:125–143`; dono em `app/ponto/management/commands/e6_oraculo.py:53–110,128–195`. | sim |
| 1945 | SELO-IMPORT-TARDIO-INSTAVEL | ABSORVIDA | SELOS-DE-HOST-VERMELHOS-NO-MAIN, despacho explícito em `app/docs/RELATO.md:3916,5986,5996`. Instabilidade específica [nao verificado]. | não |
| 2044 | DESLIGADO-PORTA-DE-REVERSAO | SEM PROVA | Porta condicionada à necessidade do apply. `app/chamados/management/commands/reparar_passivo_desligamento.py:19–39`, `app/docs/RELATO.md:10038,10099`. | sim |
| 2051 | SESSAO-LE-SO-O-RESUMO | ABSORVIDA | CODEX-FECHA-A-VOLTA-VIVA e COLHEITA-NUM-BASH, `app/docs/BACKLOG.md:2316,1531`; `.claude/skills/codex-e-agentes/SKILL.md:61–71`. Frequência integral [nao verificado]. | não |

As funções propostas e os critérios de interpretação foram enviados ao agente principal. Nenhum arquivo foi alterado.

## 18/12 17:46 · sessao 32760e195f03 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: preservar a pertença dos pares seguintes e completar o DIFF financeiro de frota | onde: app/ponto/turnos.py:1293-1299

## 1. Conferência dos achados anteriores

| Achado de x_5 | Situação atual |
|---|---|
| BLOQUEIA 1 — Regressão de pertença | **Contraexemplos anteriores resolvidos.** Permanece outra geometria regressiva, demonstrada abaixo. `app/ponto/turnos.py:1456-1460` |
| BLOQUEIA 2 — HE paga sem decisão | **Permanece.** O N9 ainda prevê 288 min de HE automática. `app/ponto/tests/test_teto_vira_aviso.py:441-453` |
| FILA 1 — Carimbo perdido ao reparear | Permanece. `app/ponto/turnos.py:1304-1305` |
| FILA 2 — Lavra parcial substitui retrato | Permanece. `app/ponto/management/commands/lavrar_teto_do_dia.py:33-36` |
| FILA 3 — Comentários falsos | Parcialmente resolvida. `app/ponto/turnos.py:1442-1443`, `app/config/crons.py:556-558` |
| FILA 4 — Dia do turno com marcos civis | Permanece. `app/ponto/turnos.py:1444-1446,1463-1465,206-219` |

## 2. CLASSE

### BLOQUEIA 1 — Um fechamento autorizado altera o dia de outro par, diurno

A guarda acrescentada nesta volta resolve a família específica indicada pelo laço. Ainda existe uma regressão de pertença causada pelo fechamento de um primeiro par efetivamente pertencente à classe autorizada. `app/ponto/turnos.py:1293-1299,1456-1460,1503-1504`

**Contraexemplo concreto**, sem ata interveniente, com bordas do template 21:30–05:42 e sem intervalo declarado.

| Dia | Marcos | Batidas |
|---|---|---|
| D | 21:30–05:42 | 14:00 E |
| D+1 | 05:00–08:00 | 04:30 S, 05:00 E, 08:00 S |

O primeiro par dura 870 min, excede seu teto de 732 min e cabe nas 26 h. A saída está a 72 min do marco noturno. L-084 não se aplica e a saída não é absorvida como pausa. O segundo par dura 180 min, dentro do teto diurno de 420 min. `app/ponto/turnos.py:85-89,332-346,392-444,1240-1249`

| Resultado | Main, reconstruída pelo diff | Atual |
|---|---|---|
| Primeiro par | Aberto + S órfã | Fechado com aviso |
| Segundo par | Dia D+1 | **Dia D** |
| Realizado livre em D+1 | 180 min | Sem turno |

Derivação de `app/ponto/turnos.py:307-328,689-704,1070-1087,1293-1299,1453-1468,1503-1514`.

- Na main, a entrada aberta ocupa D e impede que o segundo par seja atribuído à véspera.
- Na candidata, a primeira saída está em D+1. A guarda de ocupação deixa D disponível.
- A segunda entrada, às 05:00, antecede o `hf` da véspera. Sua saída, às 08:00, cabe no envelope da véspera, que termina às 09:42.

`app/ponto/turnos.py:235-237,307-315,1293-1299`

O segundo par pertence a uma jornada diurna e sequer excede seu teto. Perde sua pertença original. O mesmo mecanismo alcança um segundo dia sem marcos ou com marcos iguais, pois o julgamento de pertença consulta a véspera. `app/ponto/turnos.py:85-89,294-315,1444-1452`

Há produtor de produção. `turnos_do_colab` seleciona o resultado pelo dia julgado, e o motor usa esse dia para atribuir períodos à competência. O próprio motor também passa a dispor do fim do primeiro par para aplicar a herança de até seis horas. `app/ponto/turnos.py:1973-1976`, `app/ponto/motor_calculo_v2.py:2657-2691,2707-2713`

Este contraexemplo já era alcançável antes da guarda adicional de x_2. Sua ocorrência na frota está [nao verificado].

### Alcance direto do fecho

Para uma mesma trajetória anterior à candidata, a nova exceção exige simultaneamente:

- Separação pela regra civil da main.
- Vão de até 1.560 min.
- Excesso sobre o teto diário efetivo da jornada.
- Jornada que cruza a meia-noite, pelo juiz existente.

`app/ponto/turnos.py:1444-1460`, `app/escala/servico_jornada.py:104-111`

A guarda resolve a família anterior porque, quando `_data_do_turno` atribui o par à véspera, a saída precisa caber no envelope ancorado no início cadastrado daquela véspera. A entrada é posterior a essa âncora. Logo, o vão do par é estritamente menor que o teto da véspera. `app/ponto/turnos.py:85-89,235-237,307-315`

| Controle isolado | Conferência estática |
|---|---|
| Diurno, inclusive saída após meia-noite | Conserva o teto civil. |
| Marcos iguais | Conserva o envelope, com `do_dia=False`. |
| 24x48 sem jornada declarada | Conserva o envelope. |
| Folga sem marcos | Conserva o envelope. |
| Véspera com teto suficiente | Conserva a trajetória da main, incluindo recuperação pelo O68b quando aplicável. |

`app/ponto/turnos.py:85-89,1070-1087,1444-1468`

Os onze pares de origem, com durações de 778–783 min e teto de 732 min, permanecem elegíveis ao fechamento com aviso. Os três da competência 10 estão representados pela geometria sintética de 780 min. `app/ponto/tests/test_teto_vira_aviso.py:22-40,57-75`

A cobertura dos horários e cadastros reais dos quatorze pares está [nao verificado].

Para o fecho isolado, não encontrei omissão de uma candidata que satisfaça simultaneamente as condições autorizadas. Segmentos sem mapa diário, inclusive o caminho de intervalo2, continuam usando o envelope da main. `app/ponto/turnos.py:85-89,1453-1460,1966-1976`

## 3. ORDEM E LIMITES

**Ordem conforme para uma mesma trajetória.** `_vespera` depende da entrada, dos turnos anteriores e dos marcos. Os ramos que consomem ou alteram a candidata antes do fechamento terminam em `continue`. O `append(b)` final não interfere nesses insumos. O valor antecipado e o consultado no fechamento normal da main coincidem. `app/ponto/turnos.py:1251-1261,1293-1299,1479-1504`

A alteração dos turnos anteriores demonstrada no BLOQUEIA 1 interfere na chamada seguinte de `_vespera`. `app/ponto/turnos.py:1293-1299`

| Guarda | Conferência |
|---|---|
| L-084 | Conserva a distância circular, o predicado das duas pontas e a leitura civil original. `app/ponto/turnos.py:332-346,1240-1249` |
| 732/733 min | Para o cadastro 21:30–05:42, fecha sem aviso em 732 e com aviso em 733. `app/ponto/turnos.py:1453-1460,1511-1514` |
| 1.560/1.561 min | Para teto de 732, fecha com aviso em 1.560 e separa em 1.561. `app/ponto/turnos.py:1448-1468` |
| O68b | Corpo preservado. Recebe uma lista potencialmente diferente. `app/ponto/turnos.py:1070-1087,1523` |
| O95 | Corpo preservado. Recebe uma lista potencialmente diferente. `app/ponto/turnos.py:1161-1173,1524` |
| Absorção | Guardas preservadas, inclusive o `continue` da pausa deslocada antes do carimbo. `app/ponto/turnos.py:1368-1395,1479-1492` |
| Degenerado | Conserva a entrada corrente aberta e a saída órfã. `app/ponto/turnos.py:1498-1501` |

**Previsto de 23 h e vão de 1.561 min:** fecha diretamente no E→S em ambas as versões. O teto diário é de 1.620 min, L-084 fica inaplicável e o aviso não nasce. O68b é dispensável. `app/ponto/turnos.py:85-89,1240-1249,1452-1453,1503-1514`, `app/ponto/tests/test_teto_vira_aviso.py:121-129`

## 4. CARIMBO

O escritor único é `_declara_excesso_do_teto`. Seus dois chamadores declaram a separação e o fechamento efetivamente aceito. A limpeza ocorre no início do processamento de cada batida. `app/ponto/turnos.py:176-180,1304-1305,1463-1464,1513-1514`

O leitor:

- Exige entrada aberta e saída órfã para o separado.
- Exige as duas pontas correspondentes para o fechado.
- Deduplica pela identidade de ambas as batidas, usando PK e, na ausência dele, a instância.
- Descarta a declaração cujo par foi desfeito pelos pós-passes.

`app/ponto/turnos.py:191-219`

As cópias por segmento preservam os PKs e a lavra lê os turnos resultantes. `app/ponto/turnos.py:1962-1976`, `app/ponto/services/teto_na_lista.py:61`

A busca na cópia não encontrou leitor Python de `_separada_pelo_teto`. O leitor atual usa `_excesso_do_teto`. `app/ponto/turnos.py:199`

**FILA 1 — Carimbo perdido no resultado anterior.** Parear 17:30–06:30, conservar o turno fechado com aviso e reparear as mesmas instâncias com cadastro corrigido apaga o aviso também do primeiro resultado. O N8 verifica somente o resultado novo. `app/ponto/turnos.py:199,1304-1305`, `app/ponto/tests/test_teto_vira_aviso.py:199-218`

Consumidor C9 de produção que retenha simultaneamente esses resultados [nao verificado].

## 5. DINHEIRO

### BLOQUEIA 2 — Permanece o caminho de HE paga sem decisão

Para jornada prevista líquida de 432 min, intervalo suprimido de 60 min, marcos 21:30–05:42 e batidas 17:30–06:30:

| Configuração | Base efetiva da HE | HE nova sem decisão individual |
|---|---:|---:|
| Janela ativa nas duas pontas, piso e extra zero | 492 min | 0 |
| Entrada ativa, saída desligada | 540 min | 48 HE50 |
| Janela desligada | 780 min | 120 HE50 + 168 HE100 |
| Cadastro ou vigência da janela ausente | 780 min | 120 HE50 + 168 HE100 |

`app/ponto/motor_calculo_v2.py:1562-1567,1876-1878,1928-1948,3044-3105,3147-3162`

O N9 continua documentando o terceiro caso. Quando `minutos_base_da_he=None`, o leitor consome o próprio trabalhado. A conta é `780 − 432 − 60 = 288`. `app/ponto/motor_calculo_v2.py:281-285,1987-1992`, `app/ponto/tests/test_teto_vira_aviso.py:441-453`

Com janela integralmente ativa, piso de 60 permite os 48 min posteriores ao marco. Extra fixa de 60 min permite HE expressamente autorizada pelo cadastro. O DIFF precisa identificar cada uma dessas configurações e sua autorização. `app/colaboradores/models.py:69-73`, `app/escala/models.py:77-85`, `app/ponto/janela_he.py:127-136,197-200`

### Contraexemplo mesmo com janela integralmente ativa

Com os mesmos marcos e batidas em D às 00:00 E e 22:00 S, sem véspera apta:

- Vão de 1.320 min.
- O pareador mede a entrada a 150 min do marco mais próximo. L-084 fica inaplicável e o par fecha com aviso.
- O motor mede a entrada a 1.290 min do marco de D e a saída a 462 min do marco de D+1. Sua L-084 desativa a janela.
- Mantidos previsto de 432 min e suprimido de 60, a HE resultante é de **828 min**, sendo 120 HE50 e 708 HE100.

`app/ponto/turnos.py:332-346,1240-1249,1453-1460`, `app/ponto/janela_he.py:20-70`, `app/ponto/motor_calculo_v2.py:1743-1758,2184-2202,3147-3162`

Execução e ocorrência dessa geometria na frota [nao verificado].

### Caminho até o gravado

| Etapa | Produtor ou leitor |
|---|---|
| Formação dos períodos | `app/ponto/adaptador_motor.py:60-86`, `app/ponto/motor_calculo_v2.py:551-579` |
| Atribuição do dia | `app/ponto/motor_calculo_v2.py:2657-2666,2740-2745` |
| Cálculo das rubricas | `app/ponto/motor_calculo_v2.py:3053-3162` |
| Pendência no espelho | `app/ponto/services/espelho.py:741-768,817,956-965` |
| Lavra da pendência | `app/ponto/services/he_pendente_lavrado.py:98-116` |
| Soma e gravação mensal | `app/ponto/motor_calculo_v2.py:345-353`, `app/ponto/services/fechamento.py:1216-1221,1417-1426` |
| Gravação diária | `app/ponto/services/fechamento.py:1461-1478`, `app/ponto/services/dia_pago.py:197-210,394-395` |

Com a janela desligada, a pendência deixa de nascer. A retenção por HE sem decisão consulta o retrato dessas pendências, portanto esse motivo de retenção não intercepta os 288 min. `app/ponto/services/espelho.py:740-768`, `app/folha/export.py:1128-1145`

Com a janela integral da fixture, as pontas de 240 e 48 min ficam pendentes, HE50 e HE100 ficam zeradas e há 60 min de intrajornada indenizada em rubrica própria. `app/ponto/tests/test_teto_vira_aviso.py:367-384`, `app/ponto/motor_calculo_v2.py:3083-3094`

### Dobra autorizada

A fixture N4 prevê 432 min de dobra, correspondentes a 492 menos 60. A rubrica integra HE100 e é somada uma vez. `app/ponto/tests/test_teto_vira_aviso.py:386-393`, `app/ponto/motor_calculo_v2.py:1994-2016,349-357`

A classificação efetiva dos feriados, os 1.728 min mencionados no laudo anterior e o saldo residual da frota permanecem [nao verificado].

### Competência exportada

**Sim, o gravado pode ser tocado** pelo caminho genérico de recálculo, inclusive por evento, fora da guarda. A competência 09/2026 permanece protegida nas empresas que a exportaram. `app/ponto/services/fechamento.py:39-53,773-775,855-857,1417-1426,2266-2267`

A L-113 autoriza o recálculo fora da guarda. O aval permite recalcular a 10 e a 11, com a diferença da 10 destinada ao DP. `app/docs/LEIS.md:160-161`, `app/docs/CORTES.md:714`, `x_7_aval.txt:2`

Alteração efetiva do gravado, entrega da lista ao DP e preservação da 09 em produção [nao verificado].

## 6. LISTA C9

| Item | Conferência |
|---|---|
| Contador | `total=len(itens)` e uma ocorrência por assinatura apresentada. Igualdade para o mesmo universo visível, sujeito aos filtros da lista. `app/ponto/services/teto_na_lista.py:86-93`, `app/escala/services/cadastro_realidade.py:1077-1079,1136-1138` |
| Dono | Insumos pelo juiz existente, por competência do dia, com vínculo daquele dia. `app/ponto/services/teto_na_lista.py:62-80`, `app/ponto/management/commands/e6_oraculo.py:182-193` |
| Snapshot antigo | Ausência de `situacao` recebe `separado`. `app/ponto/services/teto_na_lista.py:111-123` |
| Idempotência | Chave histórica e `update_or_create` preservados. Idempotência sequencial de identidade demonstrável pelo código. Concorrência com `escopo_id=None` [nao verificado]. `app/ponto/services/teto_na_lista.py:101-108`, `app/inteligencia/models.py:89-105` |
| Texto | Horário real, cadastrado e situação individual em português. `app/escala/services/cadastro_realidade.py:427-441` |

**FILA 2 — Lavra parcial substitui o retrato anterior.** Uma falha num colaborador elimina seus itens da nova medição. O cron grava o retrato parcial antes de sinalizar erro. Herdado da main. `app/ponto/services/teto_na_lista.py:81-93`, `app/ponto/management/commands/lavrar_teto_do_dia.py:33-36`, `app/config/crons.py:561-562`

**FILA 4 — Dia do turno com marcos civis.** Véspera 23:00–01:30, dia civil 04:00–06:00, batidas 00:00–08:00. O par permanece separado. A C9 publica a data e o vínculo da véspera com os marcos civis 04:00–06:00. Herdado da main. `app/ponto/turnos.py:307-315,1070-1079,1444-1465,206-219`, `app/ponto/services/teto_na_lista.py:62-80`

**FILA 5 — Excesso inferior a um minuto fica invisível no texto.** Com E às 17:30:00 e S às 05:42:01, o par fecha com aviso. O descarte dos segundos faz a lista mostrar duração de 732 min e teto de 732 min, pedindo conferência do excesso. A perda de precisão já existia na apresentação dos separados. `app/ponto/turnos.py:1447-1449,1511-1514,219`, `app/escala/services/cadastro_realidade.py:438-440`

## 7. Classes de reprovação

| Classe | Resultado |
|---|---|
| Segundo juiz | A classe consulta a autoridade existente. `app/ponto/turnos.py:1450,1459` |
| Segundo escritor | Carimbo e snapshot conservam seus escritores próprios. `app/ponto/turnos.py:176-180`, `app/ponto/services/teto_na_lista.py:101-108` |
| Relógio fora da borda | A consulta do fecho deriva do timestamp da entrada. `app/ponto/turnos.py:1444` |
| Derivação paralela | Permanece a divergência circular versus ancorada da L-084, demonstrada no BLOQUEIA 2. `app/ponto/turnos.py:332-346`, `app/ponto/janela_he.py:20-70` |
| Campo com dois significados | Pertença regressiva e marcos civis associados ao dia da véspera. BLOQUEIA 1 e FILA 4. |
| Selo sem mordida | N7 agora exige o resultado final correto. Os novos REDs exercitam primeiros pares dentro do teto da véspera. Falta a geometria do primeiro fechamento legitimamente autorizado que altera o segundo par. `app/ponto/tests/test_teto_vira_aviso.py:131-159` |

**FILA 3 — Documentação restante.**

- O cron ainda descreve a C9 exclusivamente como pares separados. `app/config/crons.py:556-558`
- Comentários da lista continuam usando C9 como referência de cardinalidade por dia. `app/escala/services/cadastro_realidade.py:78,107,120`
- `_cabe_na_jornada_da_vespera` afirma que o juiz da classe garante marcos distintos, embora ele aceite igualdade. `app/ponto/turnos.py:229-230`, `app/escala/servico_jornada.py:104-111`

Os registros de composição e projeção civil correspondem aos sítios existentes. `app/core/tests/test_medida_turno_do_par.py:159,188-189`, `app/ponto/tests/test_contract_no_batida_date.py:401`

## 8. Cumprimento da decisão do LAÇO x_6

**Incompleto.**

| Exigência | Resultado |
|---|---|
| Recuperar o teto da jornada e exigir excesso | Cumprida. `app/ponto/turnos.py:1456-1460` |
| Restaurar V1, V2 e as duas variantes de pertença | Cumprida por análise estática. `app/ponto/tests/test_teto_vira_aviso.py:142-197` |
| Corrigir N7 | Cumprida. Cobra forma final, dia, 480 min e ausência de C9. `app/ponto/tests/test_teto_vira_aviso.py:131-140` |
| Conservar os 14 casos | Elegibilidade preservada nas geometrias fornecidas. `app/ponto/tests/test_teto_vira_aviso.py:22-75` |
| Preservar as outras classes | **Descumprida**, pelo BLOQUEIA 1. `app/ponto/turnos.py:1293-1299,1503-1504` |
| Controles financeiros | Parcialmente cumprida. N3, N4 e N9 estão escritos. Faltam os controles específicos de saída desligada, ausência de vigência e a geometria financeira de 828 min na bateria nova. `app/ponto/tests/test_teto_vira_aviso.py:367-393,441-453` |
| Preservar carimbo e C9 por par | Cumprida nas geometrias cobertas, com as filas registradas. `app/ponto/turnos.py:176-219`, `app/ponto/services/teto_na_lista.py:61-80` |
| DIFF completo, por colaborador, dia e rubrica nas competências 10–12 | [nao verificado]. O instrumento existente ainda parte das linhas mensais gravadas. `app/ponto/services/diff_frota.py:45-87` |
| Guarda da 09 | Preservada estaticamente. `app/ponto/services/fechamento.py:39-53` |
| RED, mutantes, inteira e opus final | [nao verificado] |

O próximo passo é resolver a regressão de pertença após um fechamento autorizado e obter o DIFF exigido pelo aval, incluindo os dois pares de 29/11 e o saldo de HE sem decisão por colaborador, descontada a dobra devida uma única vez. `app/ponto/turnos.py:1293-1299,1503-1504`, `x_7_aval.txt:3-4`

Identidade Git da cópia [nao verificado]. Conferência realizada exclusivamente por leitura, sem alteração de arquivos.

## 18/12 17:46 · sessao 75db6cd1724d · - · - · origem=Ronald (tmux)

| BACKLOG linha | obra | balde | prova ou condição | dinheiro |
|---:|---|---|---|---|
| 1459 | FOLGA-TRABALHADA-TRES-NUMEROS | SEM PROVA | DIFF triplo da frota atual na sombra, pelas autoridades de `app/ponto/management/commands/diff_calculador.py:23–55,76–102`. V3-RETOMA-FILA registra novo split em `app/docs/BACKLOG.md:1132`, sem provar convergência do gravado. | sim |
| 1462 | FECHAMENTO-ZERO-COM-BATIDA | SONDA | Remedir os sete IDs por `CargaDaJanela`, `app/ponto/turnos.py:3295–3394`, e `_fim_fechado`, :592–607. Dono de casos sem vínculo consta em `app/ponto/services/espelho.py:1229–1239`. | sim |
| 1522 | K6-SITIOS-FORA-DO-CARTORIO | DIVIDA | O `on_commit` em `app/ponto/signals.py:293–312` reabre perguntas e disputas por `app/chamados/services/materializacao.py:1375–1397`, chegando à reabertura em `app/chamados/models.py:2672–2691` sem K6. Classe autorizada em `app/docs/PROMPTS.md:3035`; censo nominal dos 61 [nao verificado]. | sim |
| 1549 | O67b | DIVIDA | O156 soma rodapé em `app/relatorios/pdf_espelho.py:615–620,696–706`, enquanto topo lê totais distintos :448,465; `app/relatorios/cartao_pela_celula.py:89–106` exclui folga do total, `app/ponto/services/dia_pago.py:926–949` inclui folga na coluna paga. Outros três itens [nao verificado]. | sim |
| 1569 | O94 | SEM PROVA | Decisão financeira nominal ainda não respondida conforme `app/docs/RELATO.md:11737–11742`. | sim |
| 1622 | O171 | SONDA | Medir col369 gravado contra a grade pela mesma função do escritor em `app/ponto/services/fechamento.py:1286,1334–1337`, `app/ponto/services/dia_pago.py:399–436`. | sim |
| 1660 | O210 | ABSORVIDA | FOLHA-ESTRATIFICA recebeu estoque reavaliado da comp10 de 161 colaboradores em `app/docs/BACKLOG.md:2618–2619`; o aval posterior encaminha as divergências às donas em `app/docs/PROMPTS.md:3982`. Quitacão financeira histórica [nao verificado]. | sim |
| 1663 | O215 | SEM PROVA | TXT x TXT por matrícula e rubrica mais entrega da pauta; `app/docs/PENDENTES_RONALD.json:2265–2276`, `app/docs/BACKLOG.md:1663,1751`. Exige DIFF integral na sombra. | sim |
| 1674 | O246 | SONDA | Estoque atual pelo juiz de folga `app/ponto/precedencia.py:194–218`; O199 registrou 103 dias antigos destinados ao DP em `app/docs/BACKLOG.md:1650`. | sim |
| 1794 | O311 | SEM PROVA | Smoke de recebimento nativo e cobrança efetiva de disputa. Sombra mascarada constatada em `app/docs/RELATO.md:8470`. | não |

Sondas e critérios encaminhados ao agente principal. Nenhum arquivo alterado.

## 18/12 17:45 · sessao abc1d9f31308 · - · - · origem=Ronald (tmux)

| BACKLOG | Obra | Balde | Prova ou condição | Dinheiro |
|---|---|---|---|---|
| 2659 | E3-IMPACTO-E-CONTRATOS-DE-ENTRADA | ABSORVIDA — E3-POUSA-O-VERDE e E3-RESTO-R3 | A1, A2 e A3 medidos em app/docs/RELATO-ARQUIVO.md:46304,46305,46338,46284. Aceite final por novo escopo em :45977, deploy :45958. Complementos B/C registrados em app/docs/BACKLOG.md:2855-2856. Completude do censo [nao verificado]. | não |
| 2753 | PERGUNTA-VIVA-COM-CELULA-ABSOLVEU | SONDA | Caso confirmado historicamente em app/docs/RELATO-ARQUIVO.md:46818,46824. Medir C6, composição, tranca, elegibilidade automática e tarefa atual. | não |
| 2819 | E4-8-COMP-ANTIGA | ABSORVIDA — E4CAL-L1-P1 | Apply nas entregues de 06–09 abrangido por app/docs/BACKLOG.md:995 e app/docs/RELATO-ARQUIVO.md:48099-48100. Nulas 35.435→0 nas 12 competências, FM06–10 e TXT preservados. | não |
| 2836 | V3-E1 | SEM PROVA | Falta validar os casos C06/C16/C17 e recuperar a raia interrompida, app/docs/BACKLOG.md:2836 e RELATO-ARQUIVO.md:48355-48356. | [nao verificado] |
| 2852 | TIPO-ITEM3-CONTRACT | SEM PROVA | Expand aguarda ATELA, app/docs/RELATO.md:901,3185. Leitura tolerante app/ponto/marcos.py:20-29 e app/escala/services/leitor_celula.py:177. Aferir contador real após pouso do Expand. | não |
| 2862 | ESPELHO-VERDADE-FECHO-V2 | ABSORVIDA — APOSENTA-ORACULO-1112-1645 | Corte app/docs/PROMPTS.md:3766 substitui critério E6/R1 por casos, ponta a ponta e reprocessamento; app/docs/BACKLOG.md:2905. Cura particular dos casos E1/E3 [nao verificado]. | sim |
| 2902 | PISTA3-CHROMIUM-SAI | SEM PROVA | Ainda viva após SMOKE-CHROMIUM, app/docs/RELATO.md:6181; c15 certificada na pista2, :7345. Falta smoke da própria obra na pista3 após recomposição ou exclusão formal. | não |
| 2909 | JUIZ-DO-DIA-LE-A-LAMPADA-DA-ATA | SEM PROVA | Grade e ata concordaram nos 28 dias, app/docs/RELATO-ARQUIVO.md:44823. A medida seguinte deixou a pergunta de desenho em aberto, :44758. Falta corte do destino. | não |
| 2913 | SONDA-CHEGA-A-FROTA | SEM PROVA | Parte (a) medida; quatro colaboradores e 76 células na cura, app/docs/RELATO-ARQUIVO.md:45002. Parte (b) exige foto de 19/11 anterior ao cron, :44802-44803. `regenerada_em` e `julgada_em` retêm últimos carimbos, app/escala/models.py:1865-1904. | não |
| 2916 | AUDITORIA-ESPURIAS-FECHA | SEM PROVA | Falta recuperar predicado dos 73 turnos, explicitamente perdido em app/docs/RELATO-ARQUIVO.md:44693,44746. | não |
| 2918 | RESPOSTAS-DE-LEI-1811-1010 | SEM PROVA | Item 7 exige corte e item 8 cobertura por obra ainda sem prova, app/docs/RELATO-ARQUIVO.md:44956-44961. | não |

2753 — C6 viva, carimbo e veredito originais, porta automática inelegível e tarefa sem ação alcançável indicam DIVIDA. Morte pelo C6 sem tranca comprova saída do estoque atual. Tranca, desaparecimento do PK ou mudança do mecanismo deixam o aceite histórico SEM PROVA. Funções em `app/chamados/juizes.py:974,1130`, `app/chamados/models.py:5149`, `app/chamados/services/relavra_via.py:174-187` e `app/chamados/services/tarefa_do_dia.py:1264-1275`.

## 18/12 17:45 · sessao f825a9d138b7 · - · - · origem=Ronald (tmux)

| BACKLOG linha | obra | balde | prova | dinheiro |
|---|---|---|---|---|
| 2058 | PORTAO-DE-NAO-REGRESSAO | SEM PROVA | Aprovação do rascunho e congelamento em `app/docs/RELATO.md:11030,11061`; falta ato de ativação exigido em :11085–11086. | não |
| 2077 | V3-IMPACTO-COM-DONO | SEM PROVA | `app/docs/RELATO-ARQUIVO.md:48645–48654` registra 231 excluídos e cobertura falsa; exige DIFF integral na sombra e lista de exportadas. | sim |
| 2092 | BO-[nome]-0511-CENSO | FEITA | Censo G1–G6 e sonda G1 publicados em `app/docs/RELATO-ARQUIVO.md:55242–55252`; tabela de 46 casos e lista do admin em :47703–47718. | não |
| 2097 | MEDE-CLEAR-X-COMPACT | FEITA | Sete dias, 166 compacts, oito clears, pisos, tokens por turno e repartição sessão/agentes em `app/docs/RELATO-ARQUIVO.md:55203–55210`. | não |
| 2118 | CL14-FERIADO | SONDA | Juízes de vínculo, feriado, escala certa e rubrica em `app/escala/alimentacao.py:346`, `app/core/feriados.py:70`, `app/escala/models.py:1529`, `app/escala/services/escala_certa.py:49`, `app/ponto/calculador/regras.py:370`. | sim |
| 2147 | PASTA-HOST-9-RED | ABSORVIDA | SELOS-DE-HOST-VERMELHOS-NO-MAIN, ATOMICIDADE-PORTA-NO-MAIN, ORFAOS-DOS-CENSOS-DE-HOST e GRADE-FONTE-EM-DADOS. Correspondência dos nove nomes em `app/docs/RELATO.md:10448,2699,5412,3928,558,4383,3965,4068`. | não |
| 2150 | REG33-COMP08-PELA-L113 | SEM PROVA | DIFF anterior realizado em `app/docs/RELATO-ARQUIVO.md:55883–55896`. Falta comprovar ato humano e aviso ao DP exigidos por `app/docs/RELATO.md:10503,4924`. | sim |
| 2152 | E1-PREVISAO-24H-GUARDADAS | SEM PROVA | Ensaiada sem aplicar, `app/docs/RELATO.md:10472,10482,10488`; falta Pauta efetiva e hashes históricos. | sim |
| 2153 | DXG-R1-RODA-2511 | SEM PROVA | DRY3 sem COMMIT, v11k em voo em `app/docs/RELATO.md:10474,10489–10490`. Falta relatório de execução e rollback. | sim |
| 2161 | MEDE-PRE-EXPORT-2511 | FEITA | Universo de 960 colaboradores por empresa e mesa dos quatro chamados, 26/26 rollback, publicados em `app/docs/RELATO-ARQUIVO.md:48423–48443`. | não |
| 2174 | DESPERTADOR-HEARTBEAT | SEM PROVA | Alvo externo à cópia em `app/docs/BACKLOG.md:2174`; vigia congelado e instalação revogada em `app/docs/RELATO.md:14459,14463`. Falta fonte e trilha do heartbeat. | não |

Sonda 2118 e critérios enviados ao agente principal. Nenhum arquivo alterado.

## 18/12 17:44 · sessao 769c46931456 · - · - · origem=Ronald (tmux)

| BACKLOG | Balde | Prova | Dinheiro |
|---|---|---|---|
| 2563 | SEM PROVA | Acervo medido e repasse pousado, RELATO-ARQUIVO.md:47312,47275. Restam concorrência e custo, BACKLOG.md:2565-2566. | Não |
| 2573 | SONDA | Cron desligado, app/config/crons.py:1566. Medir candidatos e dono pelo juiz `particionar_verbos`, chamado em arquivar_prescritos.py:43-63. | Não |
| 2577 | ABSORVIDA pela CLASSE-D/LU2-07 | Medição com 0 nunca lavrados, RELATO-ARQUIVO.md:46017. Empresa 1 fora de operação, CORTES.md:609, vigia_fio.py:282-293,560-562. Pouso RELATO.md:10635. | Não | [nao verificado]
| 2578 | SONDA | Caso original identificado em RELATO-ARQUIVO.md:46947-46948. Comparar `pergunta_viva` e `fato_do_marco_no_espelho`, chamados/juizes.py:974,1042. | Não |
| 2581 | SEM PROVA | BACKLOG.md:2581 exige três dias distintos e alarme zero. Última remedida encontrada ainda com 579, RELATO-ARQUIVO.md:46908. | Não |
| 2603 | SEM PROVA | Duas decisões de pagamento dependem do DP, LEIS.md:78 e BACKLOG.md:2603. | Sim |
| 2613 | FEITA quanto à lista e DIFF | RELATO.md:10658. Apply posterior separado em BACKLOG.md:2153, sem prova de conclusão. | Sim |
| 2616 | ABSORVIDA pela FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO | PROMPTS.md:2925 atribui causa da defasagem à sucessora. Encerrada por medida de zero na comp 11, BACKLOG.md:2618 e CORTES.md:713. | Sim |
| 2631 | SEM PROVA | Smoke dos três retornos no APK necessário, RELATO-ARQUIVO.md:45618. | Não |
| 2640 | SEM PROVA | Decisão de escopo pendente, BACKLOG.md:2640 e RELATO-ARQUIVO.md:45653. Divergência das funções preservada em he_pendente_lavrado.py:330-345 e retrato_folha.py:1432-1447. | Não |

Nenhum arquivo alterado. Código e critérios das duas sondas enviados ao agente principal.

## 18/12 17:43 · sessao af7ecc234459 · - · - · origem=Ronald (tmux)

| BACKLOG | Obra | Balde | Prova ou resolução | Dinheiro |
|---:|---|---|---|---|
| 2357 | FIM-DE-SEMANA-JA | SEM PROVA | BACKLOG.md:2357 exige aceite histórico pós-lavra com zero por classe; :2187 prova somente o pouso da OS6. Recuperar o laudo de domingo. | Sim | [nao verificado]
| 2425 | E4C-RAJADA-DA-REGENERACAO | ABSORVIDA | RELATO-ARQUIVO.md:56771 atribui expressamente o achado à E4C-F5-INSTANTE, pousada conforme BACKLOG.md:2424. Cura específica [nao verificado]. | Não |
| 2446 | SONDA-ESPURIAS-RAMO2 | FEITA | RELATO-ARQUIVO.md:56288,57318: quatro lados concluídos, 963 colaboradores, 99 sobras, RAMO2 mudou zero dos 14. | Não |
| 2461 | FALTA-APROVADA-MOVE-O-TXT-ENTREGUE | SEM PROVA | BACKLOG.md:2461 e RELATO.md:11125. Ensaiar os 19 com rollback e obter decisão do DP para os 34. | Sim |
| 2478 | POSTMORTEM-POR-OBRA-SUMIU | DIVIDA | .claude/skills/cura-e-selos/SKILL.md:58–64 exige medida completa por pouso. RELATO.md:9331 registra pouso de A4 sem essa medida; :31 registra reprovação e aprovação. Série integral [nao verificado]. | Não |
| 2488 | C11-OPUS-3-MOTIVO-FAIXA-151 | SEM PROVA | BACKLOG.md:2485 identifica o documento como logs/ESPURIA-TELA-C11/fila.md. Recuperá-lo e verificar o motivo próprio, confirmado no leitor em app/ponto/services/espelho.py:176–187. | Não |
| 2522 | F5-BECO-PENDENTE-SEM-ACAO | SEM PROVA | RELATO-ARQUIVO.md:44908–44909 registra 37 dentre 368, no universo de 10.092 pendentes. Recuperar os PKs de BACKLOG.md:2522 para sondar a tarefa real em lote, app/chamados/services/tarefa_do_dia.py:1259–1275. | Não |
| 2537 | V2-I2-COL270-DONO | SEM PROVA | RELATO-ARQUIVO.md:48634 declara a ata histórica irrecuperável e o juiz incapaz de discriminar a causa. Recuperar fotografia ou trilha de 29/10. | Sim |
| 2541 | CONTRATO-MOTOR-LE-O-TURNO | SEM PROVA | RELATO.md:10677 despacha quatro entregas, :990–991 registra matriz parcial, :6739 mede outro corte. Recuperar dossiê e sonda do aval original. | Sim |
| 2543 | SELOS-HOST-VERMELHOS-NO-ORIGIN | ABSORVIDA | SELOS-DE-HOST-VERMELHOS-NO-MAIN, ORFAOS-DOS-CENSOS-DE-HOST e ATOMICIDADE-PORTA-NO-MAIN. RELATO.md:3916,3945,4055,4540 e BACKLOG.md:2674,3351 registram destino e tratamento dos quatro selos. | Não |

Resultado do lote: quatro decididas, seis SEM PROVA. Nenhuma sonda integral viável dentro das restrições solicitadas.

## 18/12 17:42 · sessao 82b50483185a · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

Entreguei a cura no escopo fechado e o [r.md](r.md:1).

- C19 preservado, com aviso cadastral datado. `app/folha/portas_retencao.py:359`
- A11 datada, C15 removida e desempate F6 restaurado. `app/escala/services/cadastro_realidade.py:644,1267`
- REDs documentados e cinco mutantes aplicáveis, cobrindo dono, ausência parcial, leitura comum, desempate e apresentação da data. `app/r.md:18,40`

O resíduo textual do leitor individual permanece registrado por estar fora do escopo autorizado. `app/folha/fora_da_folha.py:355`

Sintaxe Python e aplicabilidade dos patches conferidas. Execução Django, REDs e morte dos mutantes **[nao verificado]**. Certificação pendente com o Code e o Opus.

## 18/12 17:41 · sessao 5fc7c726f0ac · ESTOQUE-PARADO-1812-1700 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir contrato do wizard e explicitar espera da auditoria | onde: app/escala/services/cadastro_tipo.py:173

**A. Conferência**

- **REMEDE:** encerramento confirmado. **ACORDA:** x_2 corrige corretamente a premissa de x_1. Reprovada na c4, pousada na c8 em `4f68724a8`. `app/docs/RELATO.md:817,1032,1332`. Cron atualmente ativo [nao verificado].
- **EV:** os 36/242 tipos e 41 colaboradores conferem com os registros, mas a medição de produção é [nao verificado]. Isso não altera o destino. PAR encerrada e dona escolhida compatível. `app/docs/RELATO.md:4767`, `app/docs/BACKLOG.md:834,2165,2950`.
- **Wizard:** conferem a porta POST, o apagamento da pausa e os consumidores diretos. **Divergência:** na personalizada sob pai, a base vem de `tipo_base_ref` do POST. A herança citada por x_2 ocorre no outro ramo. Corrigir o contrato e acrescentar esse caso ao RED. `app/escala/services/cadastro_tipo.py:166-175,231`, `app/escala/views_wizard.py:98-108`, `app/escala/tests/test_jm_derivado.py:77`, `app/chamados/services/limbo_folgas.py:92`.
- **CUSTO:** manter aberta procede. O efeito registrado pertence à ACORDA-NA-PORTA-USO. Zero ocorrências em 885 agentes [nao verificado], portanto falta prova para encerrar. `bin/disjuntor.py:589,692`, `app/docs/RELATO.md:8926,8976`.
- **PREVISTO:** a classificação de INTERVALO como ordem e O317 como arquivo comum é sustentada pelo código. `app/ponto/services/fechamento.py:994,1106,2019`, `app/ponto/portas/celula.py:118,617`. Medida 697/653/602 pares, zero alterações e censo em voo [nao verificado]. Não impedem a decisão de sequência, condicionada ao censo atualizado.
- **LIMPEZA:** 886/490 e execução do seco4 [nao verificado]. O inventário precisa confirmar a lista. `app/docs/BACKLOG.md:2967`.

**B. Escopo**

O aviso cabe no aval, preservadas as validações existentes inclusive após confirmação. `app/escala/services/cadastro_tipo.py:302-309`. A abertura do construtor PREVISTO deve esperar o resumo da auditoria, conforme a proibição literal de x_6. A cronologia do commit `5f5967071` está [nao verificado].

**C. Leis**

MENOS-E-MAIS, L-001, L-002, L-004 e RAIA-NAO-FICA-PARADA sustentam o encaminhamento, observadas as correções acima. `CLAUDE.md:175-192`, `app/docs/LEIS.md:59-62`, `app/docs/PISTA.md:48`. O fechamento da O317 segue seu rito próprio. `app/docs/CORTES.md:706`.

**D. PRONTO**

Verificável por RAIAS atualizada, destinos registrados, inventário nominal no RELATO e PREVISTO reapontada. `app/docs/BACKLOG.md:9,1533,2010`. A execução posterior do aviso exige os REDs de x_2 corrigidos. CUSTO exige primeiro efeito real registrado.

perguntas de lei: 0

## 18/12 17:37 · sessao 4601edf40308 · AUDITA-REGISTROS · leitura · origem=Code

RESUMO: 37 dívidas persistentes, 18 com efeito em dinheiro | feita 25 | absorvida 24 | divida 37 (dinheiro 18) | morta 8 | sem prova 5 | proximo: priorizar as 18 dívidas de dinheiro e medir os 5 casos sem prova | onde: app/docs/BACKLOG.md:2180–2356.

### Classificação das 99 obras

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---:|---|---|---|---|---|
| 2180 | RETRATO-PDF-CORTA-POR-QUE | FEITA | Motivo, ordenação, quebra de linha e attachment implementados em app/folha/views_retrato.py:406–490. Pouso b82a5ef08. | — | não |
| 2183 | CDV-D2-ROTULO-MENSAGERIA | ABSORVIDA | BO-TRI-R6-6-CDV-D2-ROTULO, BACKLOG.md:1357. Sonda de 18/12 registrou fechamento sem obra, conforme anexo. | — | sim |
| 2184 | CDV-D3-SAVE-INTEGRAL | DIVIDA | Instância carregada anteriormente sofre gravação integral em app/colaboradores/views.py:348–367 e services/colaborador.py:152–160. | sim | não |
| 2190 | OS6-CSF-UNIVERSO-B2b | ABSORVIDA | E4C-F1-B2b, BACKLOG.md:839,2190. Transferência registrada em acd0e673c, 02/12. | — | sim |
| 2191 | OS6-RELOGIO-DO-ATO-E4C | ABSORVIDA | E4C no modelo da F8, BACKLOG.md:2191,2480. Transferência em acd0e673c, 02/12. | — | sim |
| 2193 | [nome]-PRECEDENCIA-FERIADO-EDITADA | DIVIDA | app/ponto/precedencia.py:358–383 ainda usa a condição do vínculo para inserir feriado. | sim | não |
| 2194 | [nome]-FILA-OPUS | DIVIDA | Aviso de posto fechado ausente em app/templates/ponto/partials/_feriado_vira_trabalho.html:11 e calendário em app/colaboradores/services/calendario.py:871–873. | não | não |
| 2195 | [nome]-VIEW-EMPRESAS-VISIVEIS | DIVIDA | app/ponto/views.py:3702–3736 altera o dia sem conferir empresa visível. | sim | não |
| 2196 | [nome]-BOTAO-EM-FOLGA-DA-ESCALA | DIVIDA | app/colaboradores/services/calendario.py:871–873 oferece botão em qualquer célula falsa no feriado. app/ponto/portas/celula.py:728–758 permite a edição. | sim | não |
| 2197 | FERIADO-VINCULO-CHAVE-PELA-TELA | DIVIDA | app/colaboradores/views.py:428–480 não oferece a chave. Escritor existente em services/vinculo.py:897–951. | sim | não |
| 2198 | FERIADO-MARCA-DO-POSTO-NO-POST | DIVIDA | app/colaboradores/views.py:898–930 não recebe a marca no POST. Porta existente em services/feriado_do_posto.py:325–375. | sim | não |
| 2200 | P4-SYNC-FERIADO | DIVIDA | app/colaboradores/management/commands/sincronizar_feriado_admin.py:45–73 grava a partir de snapshot sem a sequência de travas requerida. | sim | não |
| 2201 | MAPA-TRAVAS | DIVIDA | Ordens de trava diferentes em app/colaboradores/services/vinculo.py:1054–1074 e app/ponto/portas/celula.py:728–737. | não | não |
| 2202 | WATCHDOG-NOS-LANCADORES | DIVIDA | bin/regua.sh:165–169 e bin/pre-push.sh:142–146 conservam lançadores próprios sem watchdog. | não | não |
| 2203 | FERIADO-P4-MINIMO-2211-1016 | ABSORVIDA | FERIADO-P4-MINIMO-V2-2211-1105, BACKLOG.md:2117. P4 residual em BACKLOG.md:2200. | — | não |
| 2204 | SUITE-OOM-ESTADOS-ANTES-2211-1025 | FEITA | Especificação entregue, conforme RELATO.md:10881 e BACKLOG.md:2204. Reverificação das três lacunas [nao verificado]. | — | não | [nao verificado]
| 2205 | SIMPLIFICA-2211-1040 | ABSORVIDA | SIMPLIFICA-V2-2211-1202, BACKLOG.md:2206. | — | não |
| 2206 | SIMPLIFICA-V2-2211-1202 | ABSORVIDA | SIMPLIFICA-V3-2211-1726, BACKLOG.md:2207 e CORTES.md:663. | — | não |
| 2208 | SIMPLIFICA-FILA-OPUS | DIVIDA | B3 ainda julga operações por caminhos limitados em bin/disjuntor.py:2472–2478,2573–2577. | não | não |
| 2209 | PODA-7B | ABSORVIDA | CLAUDE-MD-ENXUTO-2, BACKLOG.md:3383. Redução registrada em RELATO.md:9837,9932, com pouso em 02/12. | — | sim | [nao verificado]
| 2210 | QUARENTENA-VENCIDA | DIVIDA | As três entradas continuam em app/core/testes_em_quarentena.txt:6–8. | não | não |
| 2212 | UMA-OBRA-FERIADO-2211-0107 | MORTA | Despacho pontual de paralelização P2/P3 superado pela execução e encerramento daquele foco, RELATO.md:10925–10927 e BACKLOG.md:2119. | — | não |
| 2213 | UMA-OBRA-FERIADO-2211-0109 | FEITA | Trava em app/colaboradores/services/feriado_do_posto.py:321–326 e teste concorrente em app/colaboradores/tests/test_feriado_matriz_p3_trava.py:65–131. | — | não |
| 2214 | FERIADO-A5-PREVIA | FEITA | Guarda de sombra e rollback em app/colaboradores/services/feriado_do_posto.py:390–427. Teste em test_feriado_previa_da_marca.py:158–163. | — | não |
| 2216 | REABERTURA-QUE-A-PORTA-RECUSA | DIVIDA | app/chamados/services/fio.py:510–514 e app/templates/chamados/partials/modal_fio.html:424–425 ainda permitem formulário sem alvo reabrível. | não | não |
| 2217 | EXPLICADOR-EM-LOTE | DIVIDA | app/chamados/services/fio.py:571–572 passa carga ausente e services/explicador.py:164–166 recarrega por disputa. | não | não |
| 2218 | E4C-F5-SILENCIO-ADMIN | DIVIDA | CORTES.md:623 exige dono admin para ressuscitada na aberta. app/chamados/services/tarefa_do_dia.py:193–194,411–413 conserva silêncio sem essa ação. | não | não |
| 2219 | ATO-EM-ESCRITOR-UNICO | FEITA | Porta HLC em app/chamados/models.py:5237–5263,5295–5334. Delegações em services/disputa_emissao.py:1716–1720 e services/validacao.py:177–180. | — | não |
| 2220 | MEDIDA-FOLHA11-2111 | SEM PROVA | Anexos ausentes, BACKLOG.md:2220. Sonda de leitura dos casos nominais e competência 11 basta. Resultado [nao verificado]. | — | não |
| 2222 | E4C-F5-A1C-E-SILENCIO-V1 | ABSORVIDA | E4C-F5-CONSTROI, BACKLOG.md:2421, E4C-F5-SILENCIO-ADMIN, BACKLOG.md:2218, e E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2414. | — | não |
| 2223 | CADERNO-DE-CORTES-2011 | FEITA | Entrega e publicação integral registradas em RELATO.md:11421,11607–11608. | — | não |
| 2224 | CORTES-DO-CADERNO-2011-1330 | FEITA | Cinco cortes registrados em CORTES.md:646–650. | — | não |
| 2225 | FORCA-NA-F5-E-CADEIA-2011-1340 | MORTA | Despacho pontual sucedido pela resposta 1355 em RELATO.md:11296–11297. CADEIA com baixa de 11/12 em BACKLOG.md:2115. | — | sim |
| 2227 | CRUZA-O-PRE-MAPA | FEITA | Entrega da leitura registrada em RELATO.md:11304 e BACKLOG.md:2227. | — | não |
| 2228 | RAIZ-DA-DISPUTA-F1-RASCUNHO | ABSORVIDA | CORTE-1450-RAIZ-F1-REABRE-A-MAIS-RECENTE, CORTES.md:651. RAIZ-DA-DISPUTA, BACKLOG.md:2605. | — | não |
| 2230 | BRIEF-ABRE-COM-MAPAS-CONSULTADOS | FEITA | Conduta registrada em BACKLOG.md:2230 e aplicada no brief CADEIA-20-PASSO-1, RELATO.md:11165. Aplicação universal [nao verificado]. | — | não | [nao verificado]
| 2231 | O176-DECISAO-1330 | FEITA | Decisão pelo título em app/core/esteira_vigia.py:306–318. Retirada posterior do fabricante em CORTES.md:696. | — | não |
| 2232 | COL515-DECISAO-1330 | ABSORVIDA | VINCULO-LINHA-DO-TEMPO, BACKLOG.md:1286, e VIGENCIA-SOBREPOSTA-COL515, BACKLOG.md:1261. | — | não |
| 2233 | E4D-F5-LINHA-FISICA-VALIDACAO | ABSORVIDA | E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2233,2414. Escrita de validação em app/chamados/services/validacao.py:172–180. | — | não |
| 2235 | REGENERA-TOMA-CELULA-DE-OUTRO-VINCULO | DIVIDA | app/ponto/portas/celula.py:343–357 troca escala geradora de célula existente sem julgamento do dono do dia. | sim | não |
| 2236 | FERIADO-PREVISTO-EM-SEM-RECORTE | DIVIDA | app/escala/signals.py:137–146 e app/ponto/services/fechamento.py:2019–2025 invalidam por colaborador sem recorte de competência exportada. | sim | não |
| 2237 | GRADE-ATUALIZA-PELO-GIT | ABSORVIDA | GRADE-FONTE-EM-DADOS, BACKLOG.md:2395, e INVENTARIO-PELA-REGRA, BACKLOG.md:2366. | — | não |
| 2238 | CODEX-FECHA-A-VOLTA-V1 | MORTA | V1 ficou como estudo em RELATO.md:11424. V2 aprovado em BACKLOG.md:2238. | — | não |
| 2239 | FERIADO-NASCER-ACHADOS-V1 | DIVIDA | app/colaboradores/services/feriado_do_posto.py:209–224 ainda exclui vínculos futuros. Critérios da marca divergem em app/escala/models.py:1055–1063. | sim | não |
| 2240 | FERIADO-NASCER-ACHADOS-V2 | DIVIDA | app/colaboradores/services/vinculo.py:1163–1177 reabre vínculo antigo sem atualizar chave. app/escala/services/vigencia_sem_trilha.py:43–47 mantém alcance amplo. | sim | não |
| 2241 | PONTA-ACHADOS-OPUS-V4 | DIVIDA | app/ponto/services/ponta_pequena.py:83–107 aplica limite atual a evento antigo. Docstring residual em :12. | sim | não |
| 2242 | CADEIA20-V2M-ACHADOS | MORTA | Relógio corrigido em app/ponto/services/cartorio.py:2405. Script apontado retirado pela LIMPEZA-1-1212-0850, RELATO.md:4496. | — | sim |
| 2243 | TIPO-ITEM3-NAOBLOQ-V5C | ABSORVIDA | TIPO-NA-FONTE item 3, BACKLOG.md:2114. Resíduos da ata ainda presentes em app/escala/utils.py:2038–2047. | — | não |
| 2245 | RAZAO-CASO-COL306 | ABSORVIDA | RAZAO-DA-SOBRA, BACKLOG.md:2244. Classe em app/escala/orfa_classe.py:63–100 e teste nominal em app/ponto/tests/test_razao_sobra_lavra.py:194–232. | — | não |
| 2246 | CASO-LITERAL-14 | FEITA | Homologação registrada em BACKLOG.md:2246 e commits 3e765506b, aff4260b2. | — | não |
| 2247 | ORFAS-VOLTOU | SEM PROVA | Porta em app/chamados/reconciliador.py:1890. Anexo demonstra recorte verde em 18/12, 6f9362074. Sonda de leitura das 16 perguntas, quatro células e trilha basta. Resultado nominal [nao verificado]. | — | sim |
| 2248 | TIPO-ITEM1-DIMENSAO | FEITA | bin/leitores_de_chave.py:3–40 e bin/tests/test_leitores_de_chave.sh:154–188,303–308 cobrem as lacunas e mutantes. | — | não |
| 2254 | LASTRO-FAIXA-SEM-DEFAULT | DIVIDA | app/ponto/precedencia.py:52–79 mantém fallback literal `atestado` para tipo desconhecido. Dossiê colhido em 12/12, conforme anexo. | sim | sim |
| 2256 | TRIAGEM-FILA-OPUS-V6 | DIVIDA | app/templates/ponto/triagem/apto.html:124,244 conserva selfie obrigatória. app/scripts/check_a_lei_batida.py:15,21 mantém regex do gate. | não | não |
| 2259 | C20-FIO-MUDO-FILA-CODEX | DIVIDA | app/chamados/models.py:3658–3666 ainda reaponta diretamente, existindo porta em services/fio.py:1114. | não | não |
| 2260 | C20-FIO-MUDO-FILA-OPUS | DIVIDA | app/chamados/management/commands/disparar_perguntas_competencia.py:130–150 ainda lê relógio próprio sem `--agora`. | não | não |
| 2261 | LEI-FIO-MUDO-B | ABSORVIDA | FIO-E0-V4-E4A-2, BACKLOG.md:2593. Varredura sem apply em app/config/crons.py:1662,2186. Fechamento registrado em 17/12. | — | sim |
| 2264 | SAIDA-MADRUGADA-VESPERA-DSTL1-7 | ABSORVIDA | MOTOR-LE-O-TURNO, BACKLOG.md:2538, cobre dia do par, motor e DiaPago. | — | não |
| 2265 | DIAPAGO-REALIZADO-FOLGA-FERIADO | FEITA | Pedido era medir. Medida registrada em BACKLOG.md:2265. Soma correspondente em app/ponto/services/dia_pago.py:583–600. | — | não |
| 2266 | FOLHA-JULGA-DIA-ORFAO-COL741 | DIVIDA | app/ponto/services/fechamento.py:1045–1084 apura órfãos e services/espelho.py:1220–1226 apura fatias cobertas. Caso nominal atual [nao verificado]. | sim | não |
| 2269 | ESPURIA-TELA-DECLARADA-X-LANCADA | DIVIDA | app/templates/ponto/espelho.html:206–210 exibe tipo, período e decisor, faltando distinção de origem e número da disputa. | não | não |
| 2271 | ESPURIA-TELA-FERIADO-CARD | DIVIDA | app/templates/ponto/espelho.html:181 omite `dia.feriado` na condição do card, embora services/espelho.py:895 publique o campo. | não | não |
| 2276 | CLASSE-D-FILA-OPUS-2411 | DIVIDA | app/chamados/management/commands/vigiar_fio_morto.py:81 ainda importa `_em_operacao` privado. | não | não |
| 2283 | SELO-SEM-RELOGIO-JULGA-ARQUIVO | DIVIDA | app/core/tests/test_selo_teste_sem_relogio.py:32–35 aceita arquivo inteiro quando encontra qualquer `freeze_time`. | não | não |
| 2286 | ESMERIL-SEM-DIA-DO-TURNO | ABSORVIDA | DIA-DA-BATIDA-JUIZ-UNICO, BACKLOG.md:1925, e MOTOR-LE-O-TURNO, BACKLOG.md:2538. Passos de dezembro registrados nessas linhas. | — | sim |
| 2289 | PUSH-PRESO-14 | MORTA | Despacho pontual para push daquele marco, BACKLOG.md:2289. Estado remoto [nao verificado]. | — | não | [nao verificado]
| 2292 | ESMERIL-V2-PLACAR-DADO-GERADO | DIVIDA | app/core/espelho_verdade.py:61,94,181 conserva medidas literais no código. | não | não |
| 2293 | ESMERIL-SEM-POLITICA (SILENCIADO-ATE-E-PRAZO) | DIVIDA | Relógio duplicado em app/chamados/services/verbos.py:48–51 e services/painel.py:190. Parâmetros sem consumo em services/juizes_do_dia.py:75–100. | não | não |
| 2296 | BO-[nome]-0611 | ABSORVIDA | BO-[nome]-0611-V2, BACKLOG.md:2297, substitui o quadro anterior. | — | não |
| 2306 | LEI-AKITA-POR-COMMIT | DIVIDA | bin/tests/test_lei_akita.sh:442–448 aceita commit sem linha LEI-AKITA. bin/commit_msg.sh:43 usa esse juiz. | não | não |
| 2307 | COTA-JSON-VOLTA | FEITA | Escrita atômica em bin/statusline_cota.py:49–54. Chamador em .claude/settings.json:74–76. | — | não |
| 2308 | COL451-VIGIA-X-ATO-DO-DIA | SEM PROVA | Sonda dos três dias pelas funções de app/chamados/management/commands/backfill_fio_morto_e4b.py:85–123 e app/chamados/services/vigia_fio.py:524–534 basta. Divergência atual [nao verificado]. | — | não |
| 2310 | FURO-COM-ABONO-NO-MESMO-DIA | SEM PROVA | Sonda de leitura de 31/10 com cobertura integral/parcial e `datas_falta` do motor basta. Sítios app/ponto/services/fechamento.py:1141–1145 e app/ponto/supra_juiz.py:330. Causa nominal [nao verificado]. | — | não |
| 2311 | ABONO-LE-O-CATALOGO | DIVIDA | app/escala/utils.py:1337–1345 e app/ponto/services/dia_pago.py:423–431 somam ausência como abono. Catálogo manda SUPRIME em app/ponto/catalogo/ausencias.py:92–93. | sim | não |
| 2317 | R1-NOTURNO-DOIS-CASOS | ABSORVIDA | ORACULO-E6-43-DEFEITOS recebeu dono propagado em BACKLOG.md:2004, com aposentadoria em :2904–2905. MOTOR-LE-O-TURNO-DIA-DO-PAR recebe `_vespera`, BACKLOG.md:2132. | — | sim |
| 2318 | VIGIA-DISCO | FEITA | Commits c335fc504 e 2bdf699ce. Implementação em bin/disco_estado.py:44–46, bin/relato.sh:48–50 e bin/gerar_estado.py:302. | — | não |
| 2319 | FAXINA-E-N4 | FEITA | Teto quatro em bin/codex_admissao.py:51–55, bin/codex_vagas.conf:1 e selo bin/tests/test_teto_construtores_fonte_unica.sh:63–65. Faxina registrada em RELATO.md:10333. Rajada real [nao verificado]. | — | não |
| 2320 | PORTAO-MEDE-A-PRODUCAO | ABSORVIDA | N4-CONTRATO-V2, BACKLOG.md:1997, que redefine o portão pela saúde do cliente. bin/codex_pergunta.sh:712–732. | — | não |
| 2321 | COMBOIO-INSTRUMENTO | MORTA | Comboio pontual de 26/11, com prazo às 23h, BACKLOG.md:2321. Ordem posterior em :1997,2001. | — | não |
| 2323 | CODEX-PUXA-PAR-E-RED-E4D | ABSORVIDA | E4D-CONTRATO-ROTA-B, BACKLOG.md:841 e RELATO.md:10516. PAR-PELO-TURNO posteriormente encerrada em BACKLOG.md:2165. | — | não |
| 2324 | CODEX-3-JA | FEITA | Commit f69a1cebf implementou três vagas. Configuração posteriormente ampliada em bin/codex_vagas.conf:1. | — | não |
| 2325 | VAGA-NUNCA-OCIOSA | DIVIDA | Conduta em CLAUDE.md:260. bin/codex_vagas_estado.py:22–64 publica aberturas, faltando minutos ociosos. Despacho posterior em RELATO.md:7371. | não | sim |
| 2326 | B4-CODEX-VIRA-AVISO | ABSORVIDA | CUSTO-DE-COORDENACAO, BACKLOG.md:2447. Orçamento continua medido em bin/disjuntor.py:4802–4809. | — | não |
| 2328 | PAUSA-INTERNA-NO-PARTIDO | DIVIDA | app/ponto/motor_calculo_v2.py:3199–3205 recorta intervalos, mas grava duração integral. BACKLOG.md:2328 registra exposição zero na comp 11 medida. | sim | não |
| 2330 | PAR-RELAMPAGO-ACHADOS-OPUS-2611 | DIVIDA | Comentário residual em app/ponto/motor_calculo_v2.py:1241–1247. app/ponto/turnos.py:3170–3184 reapresenta uma batida por vez. Trava permanece em app/folha/export.py:599–618 e views.py:135,183. | sim | não |
| 2333 | FERIADO-UM-JUIZ | FEITA | Juízo em app/ponto/motor_calculo_v2.py:1017–1037, partição em app/ponto/calculador/regras.py:397–455 e folha em services/fechamento.py:1223–1245. | — | não |
| 2336 | CCM-AUTO-REVERT-ABORT | FEITA | app/core/esteira_vigia.py:1331–1334 executa `git revert --abort` quando o revert falha. | — | não |
| 2337 | PISTA3-NA-ESTEIRA | FEITA | Pouso d7c36fda1, 03/12. Seleção por host e vaga em bin/suite.sh:552–607. | — | sim |
| 2338 | ROTA-PISTA-PRIMEIRO | FEITA | Pouso e4dc3c948, 04/12. Rota e certificação em bin/suite.sh:552–607,790–797. Medida posterior em 535c444d3. | — | sim |
| 2339 | ACORDA-LIGA | FEITA | bin/acorda.py:215–245 dispara e registra cadeia. bin/rc_sem_colher.py:406–411,630–677 reconhece consumido e trava satisfeita. Efeito posterior registrado em BACKLOG.md:2546. | — | sim |
| 2340 | ROTA-E-COLHEITA | MORTA | Despacho pontual de 03/12, BACKLOG.md:2340. Rota posteriormente pousada em e4dc3c948. | — | sim |
| 2341 | PISTA2-JA | MORTA | Conduta temporária até a rota, BACKLOG.md:2341. Fechada em 8b07c8ea2, 03/12. | — | sim |
| 2342 | DESENHO-SEIS | FEITA | Decisões escritas em PROMPTS.md:3435. Item 3 sucedido pelo corte de CORTES.md:688. | — | sim |
| 2343 | ESPELHO-ONLINE | FEITA | Corte registrado e aplicações publicadas em CORTES.md:688, commits 54f9b267e, c45e9d33a, 315a4a194. | — | sim |
| 2344 | ACORDA-NO-CRON | SEM PROVA | Registro de conferência em BACKLOG.md:2344 e RELATO.md:6411. Crontab vigente [nao verificado]. Sonda de leitura do agendamento basta. | — | sim |
| 2346 | SELOS-VERMELHOS-DA-BASE | ABSORVIDA | SELOS-DE-HOST-VERMELHOS-NO-MAIN, BACKLOG.md:1195, e SELOS-DE-HOST-SALDO-M10, BACKLOG.md:3336. | — | sim |
| 2347 | CODEX-4-VAGAS | ABSORVIDA | FAXINA-E-N4, BACKLOG.md:2319. Teto e configuração atuais em bin/codex_admissao.py:54 e bin/codex_vagas.conf:1. | — | não |
| 2350 | E1C-LIMITE-COMERCIAL | DIVIDA | app/ponto/motor_calculo_v2.py:3676–3699 ainda calcula limite pelos marcos com fallback de 480 minutos. | sim | não |
| 2356 | FOLGA-TRAB-COMERCIAL-PREVISTO-0 | FEITA | Pagamento da FT soma o trabalhado integral em app/ponto/motor_calculo_v2.py:320–321 e services/fechamento.py:1243–1245. Caso comercial coberto na bateria em app/ponto/tests/test_o280_bateria_da_lei.py:4624–4651. | — | não |

### Contagem

| Balde | Quantidade |
|---|---:|
| FEITA | 25 |
| ABSORVIDA | 24 |
| DIVIDA — dinheiro | 18 |
| DIVIDA — demais | 19 |
| MORTA | 8 |
| SEM PROVA | 5 |
| **TOTAL** | **99** |

Contagem das 99 linhas classificadas acima, correspondentes ao recorte de BACKLOG.md:2180–2356.

### Dívidas — dinheiro primeiro

**18 dívidas de dinheiro**

1. **CDV-D3-SAVE-INTEGRAL** — restringir campos gravados ou recarregar a instância sob trava. app/colaboradores/services/colaborador.py:152.
2. **[nome]-PRECEDENCIA-FERIADO-EDITADA** — fazer a precedência respeitar o dia editado. app/ponto/precedencia.py:358.
3. **[nome]-VIEW-EMPRESAS-VISIVEIS** — conferir a empresa autorizada antes de editar o feriado. app/ponto/views.py:3702.
4. **[nome]-BOTAO-EM-FOLGA-DA-ESCALA** — distinguir feriado de folga própria antes de permitir conversão. app/colaboradores/services/calendario.py:871.
5. **FERIADO-VINCULO-CHAVE-PELA-TELA** — ligar a tela ao escritor da chave, mediante corte previsto. app/colaboradores/views.py:428.
6. **FERIADO-MARCA-DO-POSTO-NO-POST** — integrar marca e trilha ao formulário do posto. app/colaboradores/views.py:898.
7. **P4-SYNC-FERIADO** — serializar sincronização com a ordem de travas definida. app/colaboradores/management/commands/sincronizar_feriado_admin.py:45.
8. **REGENERA-TOMA-CELULA-DE-OUTRO-VINCULO** — consultar o dono do dia antes de trocar vínculo gerador. app/ponto/portas/celula.py:343.
9. **FERIADO-PREVISTO-EM-SEM-RECORTE** — limitar invalidação às competências elegíveis. app/ponto/services/fechamento.py:2019.
10. **FERIADO-NASCER-ACHADOS-V1** — alinhar alcance temporal e critérios da marca. app/colaboradores/services/feriado_do_posto.py:209.
11. **FERIADO-NASCER-ACHADOS-V2** — respeitar a marca na reativação e restringir a busca de trilha. app/colaboradores/services/vinculo.py:1163.
12. **PONTA-ACHADOS-OPUS-V4** — resolver aplicação retroativa do limite de cadastro. app/ponto/services/ponta_pequena.py:83.
13. **LASTRO-FAIXA-SEM-DEFAULT** — dar faixa explícita aos tipos ativos e recusar tipo desconhecido. app/ponto/precedencia.py:52.
14. **FOLHA-JULGA-DIA-ORFAO-COL741** — unificar o julgamento de dias órfãos entre folha e espelho. app/ponto/services/fechamento.py:1045.
15. **ABONO-LE-O-CATALOGO** — consultar o efeito do catálogo antes de somar abonos. app/ponto/services/dia_pago.py:423.
16. **PAUSA-INTERNA-NO-PARTIDO** — descontar pausa interna do realizado. app/ponto/motor_calculo_v2.py:3205.
17. **PAR-RELAMPAGO-ACHADOS-OPUS-2611** — permitir julgar conjuntamente as duas 

[truncado em 20000 de 22753 caracteres]

## 18/12 17:37 · sessao eec5da284ee2 · AUDITA-REGISTROS · leitura · origem=Code

RESUMO: achado | feita 28 | absorvida 12 | divida 39 (dinheiro 12) | morta 8 | sem prova 10 | proximo: priorizar as 12 dividas de dinheiro | onde: app/docs/BACKLOG.md:2735–2964.

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---:|---|---|---|---|---|
| 2735 | FIO-E0-V4-VIGIA-FABRICA-POR-EVENTO-CRESCE | FEITA | C5 respondeu a causa de 129 dos 139 itens. RELATO-ARQUIVO.md:47058 e app/chamados/services/fabrica_da_celula.py:87,105,185. Estoque dos 10 restantes [nao verificado]. | — | nao |
| 2737 | E4A1-C6-X-PASSADO-SEM-TURNO | DIVIDA | app/chamados/services/fabrica_da_celula.py:203-211 retorna antes de desfazer. app/chamados/juizes.py:1688-1691 ainda considera viva a pergunta. | nao | nao |
| 2738 | E4A2-RELOGIO-FIO-VIVO | DIVIDA | app/chamados/juizes.py:663-666 relê o relógio. app/chamados/services/disputa_emissao.py:1581 chama sem injetar o corte temporal. | nao | nao |
| 2740 | O169-JUIZES-760 | ABSORVIDA | F5-CONTRATO-V2, BACKLOG.md:2124. Guarda implementada em app/chamados/juizes.py:894-906. Alcance do fallback histórico [nao verificado]. | — | nao |
| 2744 | REVERTER-IDA-TRILHA-FRACA | DIVIDA | app/ponto/management/commands/aplicar_col900.py:207-213,236-254 mantém trilha sem hash por ato, exceção automática à lavra e recálculo repetido. | sim | nao |
| 2745 | REVERTER-ANTES-LOG-ANTES-DO-JSON | DIVIDA | app/ponto/management/commands/aplicar_col900.py:78-89 registra auditoria antes de gravar a reversão. | nao | nao |
| 2746 | O169-NAO-MEDIDO-ESCAPA | DIVIDA | app/ponto/services/cluster_espurio.py:116-128,150-152 exclui casos não mensuráveis sem contador próprio. | nao | nao |
| 2747 | O169-RC2-ENGOLIDO | DIVIDA | app/core/services/crons_quebrados.py:16,46 e app/core/management/commands/pipeline_placar.py:144-150 deixam o alarme do cluster fora da falha agregada. | nao | nao |
| 2748 | O169-TESTE-ORM-RC2 | DIVIDA | app/ponto/tests/test_o169_cluster_encerrado_sem_lastro.py:388-396 usa dublê. test_varredura_cluster_evento.py:64-84 cobre outro desfecho. | nao | nao |
| 2749 | O169-DONO-VOCABULARIO | DIVIDA | app/ponto/services/cluster_espurio.py:150 devolve PONTO, fora do vocabulário de LEIS.md:124. | nao | nao |
| 2750 | O169-CRONS-MD-ALARME | FEITA | app/docs/CRONS.md:49 já declara `--alarme`. app/ponto/tests/test_varredura_cluster_evento.py:90-95 confere. | — | nao |
| 2752 | O169-V5-SEM-TESTE-CONCORRENTE | DIVIDA | app/ponto/tests/test_o169_legado_encerrado_por_idade.py:122-124,149-157,195-216 testa aplicação sequencial. | nao | nao |
| 2753 | PERGUNTA-VIVA-COM-CELULA-ABSOLVEU | SEM PROVA | Caso histórico específico. app/chamados/reconciliador.py:805-818 e services/relavra_via.py:181-185 restringem o alcance. Medir ato, C6 e rota da pergunta 54831. Sonda de leitura basta. [nao verificado] | — | nao |
| 2754 | PLACAR-A5-RC2-SEM-ALARME | DIVIDA | app/core/management/commands/pipeline_placar.py:132-145,171-176 permite ALARME individual e A5 OK. | nao | nao |
| 2755 | PLACAR-FABRICA-UNIDADE | DIVIDA | app/chamados/management/commands/disparar_perguntas_competencia.py:186-216 soma perguntas e pautas. bin/placar_code.sh:382-384 rotula perguntas. | nao | nao |
| 2757 | E4A2-LIMBO-EXPORTADO-COMO-ALVO | DIVIDA | app/chamados/management/commands/disparar_perguntas_competencia.py:117-126 conta ESTRUTURA. services/fabrica_da_celula.py:216-233 encaminha à Pauta DP. | nao | nao |
| 2758 | E4A2-SELO-6G-SUBSTRING | DIVIDA | app/chamados/tests/test_selo_emissor_fio_mudo.py:272 continua aceitando substring numérica. | nao | nao |
| 2761 | PAUTA-SEM-TURNO-PREFIXO-RESERVADO | DIVIDA | app/pautas/views.py:76-82 e services.py:176-208 aceitam texto livre. app/chamados/services/fabrica_da_celula.py:327-330 identifica pelo prefixo. | nao | nao |
| 2763 | PASSADO-SEM-TURNO-SEM-PAUTA-NAO-CONTADO | DIVIDA | app/chamados/services/fabrica_da_celula.py:48,58-61,244-247,355-367 mantém a saída sem contador de pauta faltante. | nao | nao |
| 2769 | SONDA-SEM-GRANT | DIVIDA | bin/sonda_leitura.sh:140-143,153-164,191-193 contém alteração de role e concessão de privilégios na sonda. | nao | nao |
| 2770 | SONDA-MATRIZ-DE-TRANSICOES | FEITA | RELATO-ARQUIVO.md:47157 registra matriz de 50 células, rc 0 e triagem T1–T7. Construção derivada permanece em SONDA-SEM-GRANT. | — | nao |
| 2774 | SOMBRA-HOJE-NA-BORDA | DIVIDA | bin/sombra.sh:83 lê antes da trava de :573,586 e relê em :427. app/core/sombra_cobertura.py:34 mantém fallback temporal. | nao | nao |
| 2775 | PLACAR-RETIDO-DO-LASTRO | ABSORVIDA | SELOS-HOST-VERMELHOS-HEAD e SELOS-DE-HOST-VERMELHOS-NO-MAIN, BACKLOG.md:793,1195. Prova da fatia em RELATO.md:4068,4072 e pouso 13/12 em :4540. | — | sim | [nao verificado]
| 2778 | CODEX-ALIVIA-3-ESMERIL | ABSORVIDA | ESMERIL-V2, BACKLOG.md:1932, contém as ferramentas e propriedades pedidas, com triagem em dezembro. | — | sim |
| 2780 | PLANTIO-SILENCIO-SEM-DIA | DIVIDA | app/chamados/services/disputa_emissao.py:453-457 descarta motivo de horário sem dia com logger. | sim | nao |
| 2782 | PWA-FILA-OFFLINE-400 | DIVIDA | app/static/pwa.js:166-173 remove batida HTTP 400. app/templates/ponto/bater_ponto_v2.html:366-381 encerra falha 5xx sem enfileirar. | sim | nao |
| 2783 | CXR-NA-FILA | FEITA | Tabela de cobertura entregue em RELATO-ARQUIVO.md:47721. | — | nao |
| 2786 | DIA-CONVOCADO-GERADA-T-EM-FERIADO | FEITA | BACKLOG.md:2786 contém o registro solicitado dos 19 dias. Dono [nao verificado]. | — | nao |
| 2787 | TRABALHA-EM-FERIADO-SEM-TELA | ABSORVIDA | FERIADO-POR-POSTO, BACKLOG.md:2117. app/colaboradores/services/feriado_do_posto.py:367-371 propaga a configuração pela porta. | — | nao |
| 2788 | O10-B-FILA | DIVIDA | app/ponto/portas/celula.py:710-727 ainda consulta a lavra antes da transação e trava. | sim | nao |
| 2794 | BO-0511-G2-TRIAGEM | FEITA | Tabela dos 46 entregue em RELATO-ARQUIVO.md:47703. | — | nao |
| 2798 | G1-PORTA | FEITA | RELATO-ARQUIVO.md:47692-47694 registra cinco casos, 12 retentoras com porta e zero bug provado. | — | nao |
| 2799 | H12H06-B-FILA-OPUS | DIVIDA | Predicado repetido em app/ponto/services/efeito_ausencia.py:48,55, credito_parcial.py:30 e fechamento.py:931. | sim | nao |
| 2801 | C20-O168 | FEITA | app/ponto/supra_juiz.py:777 e app/ponto/services/cartorio.py:1341 usam a guarda. Fecho de 11/12 em BACKLOG.md:1618. | — | sim |
| 2807 | CODEX-FUNIL-28 | FEITA | Entrega documentada em RELATO-ARQUIVO.md:55325. | — | nao |
| 2809 | G3G4-DONO-MEDIDO | FEITA | BACKLOG.md:2809 registra tabela dos 19, amostra 9/9 e destino do residual ESTRUTURA. | — | nao |
| 2810 | CODEX-RED-POR-EXEMPLO | FEITA | Entregas do piloto registradas em RELATO-ARQUIVO.md:55451-55453. | — | nao |
| 2811 | F-346-FILA-OPUS | DIVIDA | app/ferias/services.py:743-748 mantém remarcação sem registro de log próprio e conserva confirmação. | nao | nao |
| 2812 | CODEX-PRE-CODIGO-DUPLO | FEITA | Comparações PC entregues em RELATO-ARQUIVO.md:55338-55344,55353-55354. | — | nao |
| 2815 | TOAST-B-SELO-FINO | DIVIDA | app/templates/core/_dialogo.html:69-72 aceita JSON curto cru. app/core/tests/test_toast_le_o_motivo.py:25-34 carece dos casos 200 caracteres, HTTP 401 e 502. | nao | nao |
| 2817 | SELOS-HOST-VERMELHOS-NO-MAIN | ABSORVIDA | SELOS-HOST-VERMELHOS-HEAD e SELOS-DE-HOST-VERMELHOS-NO-MAIN, BACKLOG.md:793,1195. Comboio de dezembro registrado em RELATO.md:4540. | — | sim |
| 2818 | E4-8-FORA-VINCULO | DIVIDA | app/relatorios/furos.py:140-148 consulta a janela sem excluir célula irregular fora do vínculo. Quantidade na frota [nao verificado]. | nao | nao |
| 2819 | E4-8-COMP-ANTIGA | SEM PROVA | app/ponto/status_dia.py:294,316 prevê `sem_certidao` sem lavra. Medir cobertura das competências 06–09. Sonda de leitura basta. [nao verificado] | — | nao |
| 2820 | E4-8-FORMA | DIVIDA | Homônimos em app/relatorios/furos.py:39-42 e app/ponto/services/lastro.py:120. Estados inline em app/inteligencia/calculadores.py:65-72. | nao | nao |
| 2821 | E4-8-ROTULO-OK | DIVIDA | app/ponto/status_dia.py:31 descreve batidas registradas. app/relatorios/furos.py:127-128 usa ausência de cobrança. | nao | nao |
| 2825 | OTIMIZA-2-WRAPPER-CODEX | MORTA | Comboio original OTIMIZA-DUPLA encerrado na conciliação de 11/12, BACKLOG.md:2824. Novo contrato do wrapper em :2045. | — | sim |
| 2826 | O261-E-F3-DORMENTE | ABSORVIDA | BACKFILL-UNICO recebe expressamente os dormentes, BACKLOG.md:1101. Becos com linhas próprias em :2802-2803. Revisão do BACKFILL em 11/12. | — | sim |
| 2828 | CONGELA-O-20 | MORTA | Premissa do MAPA-20-DERIVADO substituída pela GRADE-MESTRA, BACKLOG.md:2650,2712. Corte histórico em CORTES.md:546. | — | nao |
| 2830 | FAIXA-NO-CADASTRO | DIVIDA | app/ponto/precedencia.py:52-79 ainda mantém mapa fixo. app/ponto/models.py:567-615 mantém cadastro sem faixa. | sim | nao |
| 2832 | LASTRO-FILA-PREVERIF-C11 | DIVIDA | app/escala/services/semana_do_posto.py:177-179 trata exceção como trabalho. app/ponto/management/commands/reconciliar_grade.py:120 registra GRADE_FAIL. | sim | nao |
| 2835 | O261-PAI-TERMINAL | MORTA | Desenho de religar pai vivo vedado em app/chamados/models.py:432. Residual com obra própria em BACKLOG.md:1033. | — | nao |
| 2836 | V3-E1 | SEM PROVA | Arnês da raia interrompida fora da cópia, BACKLOG.md:2836. RELATO-ARQUIVO.md:48356 registra validação sem casos. Conferir ref, lei e execução dos testes. Sonda de banco não basta. [nao verificado] | — | nao | [nao verificado]
| 2837 | O10-C | DIVIDA | app/ponto/portas/celula.py:813-842 contém porta de troca, sem chamador UI direto identificado. RELATO-ARQUIVO.md:47629 registra censo. | sim | nao |
| 2838 | OTIMIZA-1 | ABSORVIDA | SUITE-POR-IMPACTO incorporou expressamente a métrica, BACKLOG.md:1193. bin/gerar_estado.py:304-305,379 contém leitor. Falta de recibos operacionais documentada em RELATO.md:6768-6769. | — | sim |
| 2840 | RELOGIO-NA-BORDA | DIVIDA | app/escala/signals.py:67,119 e app/colaboradores/services/pos_vinculo.py:62 relêem o dia no caminho de regeneração. | sim | nao |
| 2841 | RELOGIO-NA-BORDA-OPUS-C5E | DIVIDA | app/escala/management/commands/corrigir_vinculo_vigencia.py:86 chama sem hoje. app/colaboradores/services/vinculo.py:768,780 relê o relógio. | sim | nao |
| 2842 | VIGIA-PAREADOR-DIA-CIVIL | DIVIDA | app/ponto/services/vigia_pareador_celula.py:111 procura pelo dia civil. app/escala/utils.py:2115-2123 atribui pelo turno. | nao | nao |
| 2844 | TIPO-ATA-12-CHAVES-B | DIVIDA | app/ponto/services/cartorio.py:744-756,780 ainda grava horas de fatos sem instante com fuso. | sim | nao |
| 2845 | TIPO-DNA-9-CHAVES | DIVIDA | app/ponto/management/commands/gerar_celulas.py:68-69 grava instante sem fuso. services/lastro.py:170-173 lê DNA cru. | sim | nao |
| 2849 | E3-PENDENTE-NAO-BOOL | ABSORVIDA | TIPO-ATA-12-CHAVES-A, BACKLOG.md:2843,2849. Divergência ainda visível em app/ponto/services/lastro.py:162 e app/chamados/models.py:4267. | — | nao |
| 2852 | TIPO-ITEM3-CONTRACT | SEM PROVA | Leitura tolerante em app/ponto/services/lastro.py:135-138. Censo de estados ausente do tripwire em app/ponto/management/commands/tripwire_celulas.py:361-399. Medir o portão de zero legado. Sonda de leitura basta para a condição. [nao verificado] | — | nao |
| 2854 | TIPO-V5-NAO-BLOQUEANTES | DIVIDA | app/ponto/management/commands/tripwire_celulas.py:85,249 lê relógio internamente. Divergência do vigia em app/ponto/services/vigia_pareador_celula.py:111. | nao | nao |
| 2857 | ESPINHA-NA-FRENTE | MORTA | Ordem pontual de vagas substituída por ordens posteriores, BACKLOG.md:1986,2010,2054. | — | nao |
| 2858 | PRODUCAO-MAXIMA | MORTA | Regime de vagas de 15/11 substituído, BACKLOG.md:2874,2010. | — | nao |
| 2859 | ESPELHO-VERDADE-FECHO-V0 | ABSORVIDA | EV-NA-BRECHA-1611 e R1-SEM-DONO-2611, BACKLOG.md:834,846. Medidas posteriores em RELATO.md:6774,5380. | — | sim |
| 2860 | ESPELHO-VERDADE-FECHO-V1 | FEITA | Quatro cortes registrados em PROMPTS.md:2411,2412,2415,2416 e RELATO-ARQUIVO.md:45464,45473,45475,45476. | — | nao |
| 2862 | ESPELHO-VERDADE-FECHO-V2 | SEM PROVA | Caso encaminhado à V2 em 06/12, RELATO.md:1053. Medir zero ESTRUTURA nas classes E1 e E3. Sonda de leitura basta. [nao verificado] | — | sim |
| 2863 | PRIORIDADE-ESPELHO-VERDADE-E-TRES-CORTES | FEITA | RELATO-ARQUIVO.md:45486-45495 registra entregas. Commit ac92221af. | — | nao |
| 2864 | LATERAIS-SEGUNDA-LEVA-1611 | FEITA | Leituras e registros em RELATO-ARQUIVO.md:45480-45485. Commit ac92221af. | — | nao |
| 2865 | RESPOSTAS-MAPA-V0-1611 | FEITA | Commit d45c06bd7 e cortes registrados em PROMPTS.md:2411,2412,2415,2416. | — | nao |
| 2866 | ESPELHO-VERDADE-FECHO-V3 | ABSORVIDA | O48, O252, O254 e O257, BACKLOG.md:1506,1680,1682,1683. | — | nao |
| 2867 | ESPELHO-VERDADE-FECHO-V4 | ABSORVIDA | L-120, LEIS.md:143, e PORTAO-FATURAMENTO-RESTO, BACKLOG.md:1735, com triagem de 11/12. | — | sim |
| 2869 | RESPOSTAS-BO-1611-C1 | FEITA | Quadro e pedidos concluídos, RELATO-ARQUIVO.md:45601. | — | nao |
| 2870 | MIUDOS-NA-FILA-DE-LOTES | ABSORVIDA | MIUDOS-REABRE-O-ITEM-3 substitui o item de construção, BACKLOG.md:2871. | — | nao |
| 2871 | MIUDOS-REABRE-O-ITEM-3 | FEITA | Quadro revisto, elegíveis zero, RELATO-ARQUIVO.md:45503. | — | nao |
| 2873 | ESPURIAS-VAGA-2 | FEITA | Commit 335650292. RELATO.md:10838 confirma C8, O62 e DSTL1 no ar. | — | nao |
| 2874 | LATERAIS-EM-PARALELO | MORTA | Ordem substituída, BACKLOG.md:2010. PAR encerrou em 17/12, :2165. Pista 2 em :2678. | — | sim |
| 2878 | HE-MAPA-DE-VIGENTES-NA-JANELA | FEITA | app/ponto/services/he_pendente_lavrado.py:205-235 recarrega vigentes e reconfere antes da publicação. app/ponto/management/commands/recusar_ponta_pequena.py:99-112 usa a porta por dia em dry-run. | — | nao |
| 2879 | LAUDO-[nome]-1811-1340 | FEITA | Quatro laudos e ressalvas registrados em RELATO-ARQUIVO.md:48543-48549. | — | nao |
| 2884 | SELO-CORTE-CITADO-EXISTE | DIVIDA | bin/tests/test_leis_indice.sh:39-58 compara CORTES com LEIS. bin/tests/test_cortes_registrados.sh:15-35 confere registro, sem cruzar citações dos testes Python. | nao | nao |
| 2885 | POUSOS-COMBOIO-1811-1332 | FEITA | Pousos 8ae23ad62, b9ba42282 e 94bb5c8f4. ESCALA no comboio posterior 335650292. BACKLOG.md:2885,2873. | — | nao |
| 2886 | RAIA-ESPURIAS-1811-1410 | MORTA | Ordem substituída expressamente por SANDUICHE-DO-20, BACKLOG.md:2886. Medida DST-L2 entregue no commit e5f2b2c4b. | — | nao |
| 2887 | SONDA-ESPURIAS-TXT11 | FEITA | Teto do TXT medido por empresa, com reversão conferida, RELATO-ARQUIVO.md:56254-56256. | — | nao |
| 2888 | F6F7-LEI3-PELA-LEITURA | FEITA | app/chamados/services/tarefa_do_dia.py:150-179,450-451 usa leitura do ato. Teste em app/chamados/tests/test_e4c_f6f7_c14_lei3_pela_leitura.py:40-81. Pouso registrado em BACKLOG.md:2497. | — | nao |
| 2902 | PISTA3-CHROMIUM-SAI | SEM PROVA | c15 aprovada em 04/12, RELATO.md:7345,7352, e obra ainda viva em :6181. Falta comprovar smoke estável na pista3 ou exclusão formal da inteira de pouso. Sonda de banco não basta. [nao verificado] | — | sim | [nao verificado]
| 2909 | JUIZ-DO-DIA-LE-A-LAMPADA-DA-ATA | SEM PROVA | Sonda28 constatou concordância grade/ata nos 28 dias, RELATO-ARQUIVO.md:44823. Falta definir o destino dos casos após :44758. Sonda de leitura ajuda, mas depende de decisão do desenho. [nao verificado] | — | nao |
| 2912 | PRONTO-CHEGA-A-FROTA | FEITA | Condição de pronto registrada em BACKLOG.md:2912 e PROMPTS.md:2578. | — | nao |
| 2913 | SONDA-CHEGA-A-FROTA | SEM PROVA | Parte (a) medida, parte (b) inválida pela foto anterior à cura, RELATO-ARQUIVO.md:44802-44803. Falta rodar a v3 em base posterior. Sonda de leitura basta. [nao verificado] | — | nao |
| 2914 | DECLARADO-X-GRAVADO | FEITA | 14 pares de 13 colaboradores medidos, todos fora da guarda de 60 min, RELATO-ARQUIVO.md:44769. | — | nao |
| 2915 | BATIDA-DEDUP | FEITA | Medida dos pares opostos nas três faixas concluída em RELATO-ARQUIVO.md:44752. | — | nao |
| 2916 | AUDITORIA-ESPURIAS-FECHA | SEM PROVA | Entregas parciais em RELATO-ARQUIVO.md:44743-44747,44752,44769. Item 6 depende da recuperação do predicado dos 73 turnos e base posterior à cura. Sonda isolada não basta. [nao verificado] | — | nao |
| 2917 | ORDEM-VIVA-1811-MANHA | MORTA | Ordem pontual de 18/11 substituída pelas raias posteriores, BACKLOG.md:2886,2010. | — | nao |
| 2918 | RESPOSTAS-DE-LEI-1811-1010 | SEM PROVA | Cortes procedentes e devoluções em CORTES.md:638,642 e RELATO-ARQUIVO.md:44956-44961. Falta conferir encerramento de todos os itens do aval. Sonda de leitura sozinha não basta. [nao verificado] | — | nao |
| 2920 | C6-PROJECAO-X-QVIVAS-ATO | FEITA | app/chamados/juizes.py:1633-1641 usa leitura composta. app/chamados/models.py:4275-4276,5149-5161 usa a validação do ato nos dois leitores. | — | nao |
| 2925 | CURA-DE-FASE-REVERSAO-POR-MINUTO | DIVIDA | app/ponto/management/commands/censo_fase_12x36.py:398-399 abre em `w` arquivo com precisão de minuto antes do NO_OP. | nao | nao |
| 2926 | DISJUNTOR-CENSO-SO-BRIEF-VIVO | DIVIDA | bin/disjuntor.py:3196-3219 seleciona decisões do vivo, porém lê todos os briefs e nega por erro de leitura de um antigo. :3253 coleta toda a pasta. Complemento posterior em BACKLOG.md:2934. | nao | sim |
| 2964 | CRON-FILA-DO-LAUDO-C26 | DIVIDA | bin/sombra.sh:529-542 pode retornar zero após falha no carimbo. bin/trava.sh:25-37 mantém janela fixa. Margem em app/config/crons.py:801-803. Marco do cron em BACKLOG.md:879, 12/12. | nao | sim |

## Contagem

| Balde | Obras |
|---|---:|
| FEITA | 28 |
| ABSORVIDA | 12 |
| DIVIDA | 39 |
| MORTA | 8 |
| SEM PROVA | 10 |
| **Total** | **97** |

## Dívidas — dinheiro SIM (12)

- **2744 REVERTER-IDA-TRILHA-FRACA** — completar a reversibilidade por ato e eliminar recálculo duplicado. BACKLOG.md:2744.
- **2780 PLANTIO-SILENCIO-SEM-DIA** — dar destino mensurável ao motivo que pode gerar plantio de horário. BACKLOG.md:2780.
- **2782 PWA-FILA-OFFLINE-400** — preservar o desfecho da batida recusada e tratar falhas 5xx. BACKLOG.md:2782.
- **2788 O10-B-FILA** — fechar a corrida da guarda da lavra na porta de edição. BACKLOG.md:2788.
- **2799 H12H06-B-FILA-OPUS** — unificar o predicado de ausência parcial paga. BACKLOG.md:2799.
- **2830 FAIXA-NO-CADASTRO** — levar a precedência ao cadastro de tipos de ausência. BACKLOG.md:2830.
- **2832 LASTRO-FILA-PREVERIF-C11** — eliminar fallbacks silenciosos que podem alterar a leitura da jornada. BACKLOG.md:2832.
- **2837 O10-C** — permitir troca histórica pela porta existente, acessível ao administrador. BACKLOG.md:2837.
- **2840 RELOGIO-NA-BORDA** — injetar uma única referência temporal nos caminhos de cadastro. BACKLOG.md:2840.
- **2841 RELOGIO-NA-BORDA-OPUS-C5E** — propagar o dia pelas portas e correções de vigência. BACKLOG.md:2841.
- **2844 TIPO-ATA-12-CHAVES-B** — gravar instantes com fuso nos fatos horários da ata. BACKLOG.md:2844.
- **2845 TIPO-DNA-9-CHAVES** — tipar o DNA e preservar o instante completo das lâmpadas. BACKLOG.md:2845.

## Dívidas — dinheiro NAO (27)

- **2737 E4A1-C6-X-PASSADO-SEM-TURNO** — desfazer o carimbo sem lastro também no passado sem turno. BACKLOG.md:2737.
- **2738 E4A2-RELOGIO-FIO-VIVO** — injetar a referência temporal nos leitores do fio. BACKLOG.md:2738.
- **2745 REVERTER-ANTES-LOG-ANTES-DO-JSON** — garantir a existência da reversão antes da referência de auditoria. BACKLOG.md:2745.
- **2746 O169-NAO-MEDIDO-ESCAPA** — contar os casos não mensuráveis. BACKLOG.md:2746.
- **2747 O169-RC2-ENGOLIDO** — propagar o alarme ao placar. BACKLOG.md:2747.
- **2748 O169-TESTE-ORM-RC2** — provar o rc 2 mediante ORM real. BACKLOG.md:2748. [nao verificado]
- **2749 O169-DONO-VOCABULARIO** — adequar o dono à L-099. BACKLOG.md:2749.
- **2752 O169-V5-SEM-TESTE-CONCORRENTE** — testar dois aplicadores concorrentes. BACKLOG.md:2752. [nao verificado]
- **2754 PLACAR-A5-RC2-SEM-ALARME** — incluir o rc 2 no alarme agregado. BACKLOG.md:2754.
- **2755 PLACAR-FABRICA-UNIDADE** — corrigir a unidade anunciada pelo placar. BACKLOG.md:2755.
- **2757 E4A2-LIMBO-EXPORTADO-COMO-ALVO** — alinhar o contador ao destino efetivo da Pauta DP. BACKLOG.md:2757.
- **2758 E4A2-SELO-6G-SUBSTRING** — conferir o contador inteiro no s

[truncado em 20000 de 21913 caracteres]

## 18/12 17:37 · sessao a55c4d94f2da · ESTOQUE-PARADO-1812-1700 · verificador · origem=Code

RESUMO: vermelho | proximo: ajustar o contrato do wizard e a sequência dos registros | onde: app/escala/services/cadastro_tipo.py:110

**A — Conferência**

1. REMEDE encerrada e ACORDA pousada em `4f68724a8`. x_2 corrige a premissa antiga. O orquestrador corresponde especificamente à fatia **3b** da ESMERIL. O cron está declarado no código, sua execução atual é [nao verificado]. `app/docs/RELATO.md:817`, `:1332`, `app/docs/BACKLOG.md:2965`, `app/config/crons.py:346`.
2. Os 36/242 tipos e 41 colaboradores conferem com o registro. PAR encerrada e dona escolhida existente. `app/docs/BACKLOG.md:834`, `:2165`, `:2950`.
3. CUSTO deve permanecer aberta. O efeito de 13:13 pertence à ACORDA-NA-PORTA-USO. `app/docs/RELATO.md:8926`, `:8976`, `:8986`.
4. A guarda da PREVISTO independe do cálculo do intervalo. A O317 compartilha escritores, justificando construção em série. `app/ponto/services/fechamento.py:1106`, `:1932`, `app/ponto/portas/celula.py:118`, `:617`, `app/docs/PISTA.md:48`.
5. LIMPEZA mantém inventário e ato sujeitos às guardas existentes. `app/docs/BACKLOG.md:2967`.

**B — Divergências restantes**

- O contrato do wizard precisa tratar o cadastro resultante. `descreve_turno_partido` recupera a pausa antiga quando recebe campos vazios, mas `salvar_tipo` apaga esses campos. O RED de edição precisa cobrir essa situação e a base efetiva herdada. `app/escala/services/cadastro_tipo.py:110`, `:173`, `:231`.
- x_2 reconhece uma proibição de escrever no BACKLOG, mas prevê alterar RAIAS e ESMERIL. Aguardar a liberação também para esses registros. O aval AUDITA íntegro está [nao verificado].

**C — Leis**

MENOS-E-MAIS, L-001, L-002 e o corte de 27/09 comportam a confirmação no wizard, preservadas as validações existentes e a escolha real do motor. `CLAUDE.md:175`, `app/docs/LEIS.md:59`, `:60`, `:126`, `app/escala/tests/test_jm_derivado.py:77`, `app/chamados/services/limbo_folgas.py:92`.

**D — PRONTO verificável**

Conferir RAIAS pelo leitor existente, destino e inventário no RELATO, reapontamento da c12 e, posteriormente, os REDs do wizard, incluindo a edição acima. `bin/rc_sem_colher.py:679`, `app/docs/BACKLOG.md:1533`, `app/escala/tests/test_wizard_views.py:29`.

**Medidas de produção:** 36/242, 41 colaboradores, 0/885 ocorrências, 697/653/602 pares com zero alteração, 886/490 cópias e estado dos construtores [nao verificado]. Os números fornecidos sustentam as decisões condicionais, sem liberar exclusões nem comprovar o primeiro efeito do CUSTO.

perguntas de lei: 0

## 18/12 17:35 · sessao 18087bad7555 · - · - · origem=Ronald (tmux)

Faixa 2778–2838, 31 obras. Recomendo 9 FEITAS, 6 ABSORVIDAS, 11 DIVIDAS (7 dinheiro), 3 MORTAS, 2 SEM PROVA.

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---:|---|---|---|---|---|
| 2778 | CODEX-ALIVIA-3-ESMERIL | ABSORVIDA | ESMERIL-V2, BACKLOG.md:1932, plano revisto em 04/12 | — | sim |
| 2780 | PLANTIO-SILENCIO-SEM-DIA | DIVIDA | chamados/services/disputa_emissao.py:452-457, api/views.py:742-747, api/views_core.py:730-735 descartam motivo sem dia, sem contador | sim | não |
| 2782 | PWA-FILA-OFFLINE-400 | DIVIDA | static/pwa.js:166-173 apaga rejeitada e bater_ponto_v2.html:366-381 devolve 5xx sem enfileirar | sim | não |
| 2783 | CXR-NA-FILA | FEITA | RELATO-ARQUIVO.md:47721, tabela devolvida | — | não |
| 2786 | DIA-CONVOCADO-GERADA-T-EM-FERIADO | FEITA | BACKLOG.md:2786 registra medida dos 19 dias, tarefa de registro | — | não |
| 2787 | TRABALHA-EM-FERIADO-SEM-TELA | ABSORVIDA | FERIADO-POR-POSTO, BACKLOG.md:2117, colaboradores/services/feriado_do_posto.py:367-371 | — | não |
| 2788 | O10-B-FILA | DIVIDA | ponto/portas/celula.py:710-727, guarda da lavra antes da transação e trava | sim | não |
| 2794 | BO-0511-G2-TRIAGEM | FEITA | RELATO-ARQUIVO.md:47703, tabela dos 46 | — | não |
| 2798 | G1-PORTA | FEITA | RELATO-ARQUIVO.md:47692-47694, cinco casos e portas medidas | — | não |
| 2799 | H12H06-B-FILA-OPUS | DIVIDA | ponto/services/efeito_ausencia.py:48,55, credito_parcial.py:30 e fechamento.py:931 replicam predicado; curador já delega a ausência.py:1929-1943 | sim | não |
| 2801 | C20-O168 | FEITA | ponto/supra_juiz.py:777, ponto/services/cartorio.py:1341, BACKLOG.md:1618 registra fecho em 11/12 | — | sim |
| 2807 | CODEX-FUNIL-28 | FEITA | RELATO-ARQUIVO.md:55325, entrega do funil | — | não |
| 2809 | G3G4-DONO-MEDIDO | FEITA | BACKLOG.md:2809, tabela dos 19 | — | não |
| 2810 | CODEX-RED-POR-EXEMPLO | FEITA | RELATO-ARQUIVO.md:55451-55453, cinco respostas devolvidas | — | não |
| 2811 | F-346-FILA-OPUS | DIVIDA | ferias/views.py:744-754 sem trilha de remarcação; ferias/services.py:743-748 preserva confirmação anterior; corrida e ValidationError tratados | não | não |
| 2812 | CODEX-PRE-CODIGO-DUPLO | FEITA | RELATO-ARQUIVO.md:55338-55344,55353-55354, três comparações | — | não |
| 2815 | TOAST-B-SELO-FINO | ABSORVIDA | fila expressa de ESMERIL-V2, BACKLOG.md:1932,2815; residual em templates/core/_dialogo.html:69-72 e core/tests/test_toast_le_o_motivo.py:25-34 | — | não |
| 2817 | SELOS-HOST-VERMELHOS-NO-MAIN | ABSORVIDA | SELOS-HOST-VERMELHOS-HEAD, BACKLOG.md:793, explicitamente os dois selos, e SELOS-DE-HOST-VERMELHOS-NO-MAIN, BACKLOG.md:1195, comboio 13/12 | — | sim |
| 2818 | E4-8-FORA-VINCULO | DIVIDA | relatorios/furos.py:140-148 cobre todos os dias irregulares, sem filtro de vida do vínculo; alcance [nao verificado] | não | não |
| 2819 | E4-8-COMP-ANTIGA | SEM PROVA | ponto/status_dia.py:294,316 fornece sem_certidao quando falta lavra. Sonda de leitura das competências 06–09 basta | — | não |
| 2820 | E4-8-FORMA | DIVIDA | relatorios/furos.py:39-42 e ponto/services/lastro.py:120 têm homônimos; inteligencia/calculadores.py:65-72 conta categorias inline | não | não |
| 2821 | E4-8-ROTULO-OK | DIVIDA | ponto/status_dia.py:31 ainda imprime todas as batidas previstas registradas; relatorios/furos.py:8 usa ok como nada a cobrar | não | não |
| 2825 | OTIMIZA-2-WRAPPER-CODEX | MORTA | comboio original OTIMIZA-DUPLA encerrado em BACKLOG.md:2824, wrapper sob contrato posterior em BACKLOG.md:2045 | — | sim |
| 2826 | O261-E-F3-DORMENTE | ABSORVIDA | BACKFILL-UNICO, BACKLOG.md:1101, F3-BECO-1-VOLTA-3 em :2802 e residual F3-BECO-2 em :2803 | — | sim |
| 2828 | CONGELA-O-20 | MORTA | selo pedido para MAPA-20-DERIVADO, substituído por GRADE-MESTRA, BACKLOG.md:2712,2650 | — | não |
| 2830 | FAIXA-NO-CADASTRO | DIVIDA | ponto/precedencia.py:52-79 mapa fixo; ponto/models.py:567-615 cadastro sem faixa | sim | não |
| 2832 | LASTRO-FILA-PREVERIF-C11 | DIVIDA | escala/services/semana_do_posto.py:177-179 engole exceção retornando trabalho; ponto/management/commands/reconciliar_grade.py:117-121 pula grade falha | sim | não |
| 2835 | O261-PAI-TERMINAL | MORTA | desenho explicitamente vedado chamados/models.py:432; residual BACKLOG.md:1033 | — | não |
| 2836 | V3-E1 | SEM PROVA | RELATO-ARQUIVO.md:48356 registra arnês em raia externa e zero casos validados. Conferir ref, leis e testes; sonda de leitura do banco insuficiente | — | não | [nao verificado]
| 2837 | O10-C | DIVIDA | ponto/portas/celula.py:813-842 porta sem chamada da UI, RELATO-ARQUIVO.md:47629 comprova lacuna e BACKLOG.md:2789 confirma permuta posterior ainda sem chamador | sim | não |
| 2838 | OTIMIZA-1 | ABSORVIDA | SUITE-POR-IMPACTO, BACKLOG.md:1193, assume a mesma métrica, reaberta 04/12 pelo recibo ausente; bin/gerar_estado.py:304-305,379 publica leitor, bin/suite_impacto_estado.py:28-34 depende de recibos cujo produtor não aparece na cópia | — | sim |

**Dívida dinheiro sim**

- 2780: falta contabilizar e dar destino à pergunta de hora descartada sem dia de turno.
- 2782: falta destino persistente para o 400 e retenção da batida online rejeitada por 5xx.
- 2788: falta conferir a lavra sob a trava da escrita.
- 2799: falta centralizar o predicado de crédito parcial pago.
- 2830: falta cadastrar faixa de precedência e fazer leitor consumir cadastro.
- 2832: falta tratamento explícito da falha de leitura de grade, sem fabricar trabalho nem abandonar a análise.
- 2837: falta alcançar a porta de troca pela UI e tratar o lote histórico.

**Dívida dinheiro não**

- 2811: falta trilha da remarcação e revisão da confirmação preservada.
- 2818: falta filtrar a cobrança de auditoria pela vida do vínculo.
- 2820: falta eliminar a duplicidade nominal e a classificação inline.
- 2821: falta ajustar o rótulo do estado ok e tratar a relavra.

_4421 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
