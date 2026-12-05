# CODEX-ESTADO

> Ultima resposta processada: **05/12/2026 18:48** · publicado em **05/12/2026 18:49** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 05/12 18:48 · sessao 7abd5cfd8d51 · OS6-BOTAO-DO-DIA · construtor · origem=Code

Apaguei somente as duas linhas do docstring que registravam os números da c18. O registro da f29 e `CONTAGENS_REGISTRADAS` foram preservados. [Diff aplicado em r.md](/home/ronald/wt-codex-os6-botao-do-dia-184800/app/r.md:6) [nao verificado]

RED e mutante são n/a. A conferência local confirmou que a árvore sintática fora do docstring permaneceu idêntica. A certificação segue para o Code e o opus verificador. [r.md](/home/ronald/wt-codex-os6-botao-do-dia-184800/app/r.md:1) · [LEI-AKITA](/home/ronald/wt-codex-os6-botao-do-dia-184800/app/msg_c19.txt:4)

A mensagem para a porta está em [msg_c19.txt](/home/ronald/wt-codex-os6-botao-do-dia-184800/app/msg_c19.txt:1).

## 05/12 18:47 · sessao e5eaa52b493c · RAZAO-DA-SOBRA · construtor · origem=Code

Reapliquei a intenção da obra nos nove arquivos. Onde houve incompatibilidade, preservei o lado da main e registrei o motivo, incluindo os dias julgados da batida e o histórico completo antes do recorte. [r.md](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:4) · [msg_c32.txt](/home/ronald/wt-codex-razao-da-sobra-183024/app/msg_c32.txt:1)

**Bloqueia 1.** O recorte de 25 testes sem banco passou. As rodadas mais amplas encontraram falhas em selos fora dos nove arquivos, incluindo dublês que não montam as travas nem aceitam o motivo do escritor. A suíte Django e os testes integrados do app ficam [nao verificado]. A certificação segue com o Code e o Opus. [r.md](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:23) [nao verificado]

Mutantes executados em memória, com falha por asserção:

- **Grade** — retirar a ata da montagem, o corte inclusivo ou o lote de batidas da chamada ao juiz. [r.md](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:26)
- **Mensal** — retirar as travas, trocar os dias julgados pelo dia civil, restaurar a contagem bruta ou suprimir a Pauta DP. [r.md](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:27)
- **App e calendário** — forçar o card a fechado, desligar os recortes de HE, retirar a carga da grade viva ou zerar os abertos publicados pelo espelho. [r.md](/home/ronald/wt-codex-razao-da-sobra-183024/app/r.md:29) [nao verificado]

## 05/12 18:40 · sessao fdc592fd93a8 · TRAVA-VENCIDA-JUIZ-CEGO-UI-RESCISAO · censo · origem=Code

RESUMO: achado | bloqueia 0 | proximo: entregar o censo à TRAVA-VENCIDA-FONTE | onde: app/docs/BACKLOG.md:1511  
leis lidas: L-002, L-003, L-105, L-111 e L-119 (`app/docs/LEIS.md:60`, `:61`, `:131`, `:137`, `:140`)

## 1. Censo

**34 pousadas + 65 com linha e `fechado=False` + 31 sem linha própria = 130 obras distintas.** O censo usa as 166 entradas do anexo, numeradas a partir do primeiro hash, e o bloco OBRAS da cópia. O campo `bloqueia 0` é o veredito deste laudo de medida. A quantidade de travas efetivamente afetadas em produção é [nao verificado]. `anexo_pousos.txt:1–166` · `app/docs/BACKLOG.md:714`, `:1510–1511`, `:2828` · `bin/rc_sem_colher.py:523–536`

Executei em memória `rc_sem_colher._linhas_obras()` e, para cada linha encontrada, `rc_sem_colher.H._item_fechado()`. `paradas()` usa esse predicado no ramo `pouso da ...` e na citação de obra sem essa expressão. O predicado procura estado terminal no começo da célula `[3]` ou `~~` nas células `[2]` ou `[3]`. O histórico de commits entra por `pousos()` em `encerradas()`. `bin/rc_sem_colher.py:136`, `:320–343`, `:453–485`, `:523–536` · `bin/hook_stop_fila1.py:65–66`, `:156`, `:173–175`

Agrupei os hashes por obra, contei as obras nomeadas nos comboios e usei os nomes completos quando a cópia permitiu ligar uma abreviação à sua linha. `FLUXO 2` reúne M1–M4. As três entradas sem obra de pouso identificada no assunto são `7c6644b26` (docs do marco), `6af6081d0` (selo do anexo órfão) e `aa4fa82e1` (instrumento de paralelismo e inventário). `anexo_pousos.txt:36`, `:58–59`, `:73`, `:110–113`, `:121–127`, `:156`, `:158`, `:159–166` · `app/docs/RELATO.md:11123`, `:11139`, `:11153`, `:11519`

**Conferência da trava.** CATRACA-SEM-LINHA (`619378aa5`) e RAMO2-B-EM-TURNO-QUE-CRUZA (`60b7c7c0a`) deram `False`. Em RAMO2-B, `POUSADA` aparece no meio da célula de estado. Para uma trava escrita como `pouso da CATRACA-SEM-LINHA`, esse `False` impede que o ramo explícito acrescente `OBRA PARADA`. O registro da UI-RESCISAO na cópia relata esse mesmo resultado. `anexo_pousos.txt:2`, `:6` · `app/docs/BACKLOG.md:1510`, `:2275`, `:2458` · `bin/hook_stop_fila1.py:65`, `:175` · `bin/rc_sem_colher.py:462–469`, `:479–486` · `app/docs/RELATO.md:72`

### (a) Pousada no BACKLOG — 34 com `fechado=True`

| Obra | Linha lida |
|---|---|
| E4C-F8-FILA-POS-POUSO | `app/docs/BACKLOG.md:2400` |
| INTERVALO-PRE-ASSINALADO-CONTRATO | `app/docs/BACKLOG.md:2808` |
| FIO-DUP-BUG31-PAI | `app/docs/BACKLOG.md:2200` |
| ESCALA-NAO-DESCREVE, também C8 no comboio | `app/docs/BACKLOG.md:2781`, `:2779` |
| CUSTO-DE-COORDENACAO-B3-POR-EFEITO | `app/docs/BACKLOG.md:2370` |
| RESOLVER-PASSA-NA-FRENTE | `app/docs/BACKLOG.md:2119` |
| CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA | `app/docs/BACKLOG.md:2368` |
| INVENTARIO-PELA-REGRA | `app/docs/BACKLOG.md:2314` |
| E4C-F8 | `app/docs/BACKLOG.md:2399` |
| AUSENCIA-EFEITO-PELO-ESTADO | `app/docs/BACKLOG.md:847` |
| CODEX-CONSTROI-MOTOR | `app/docs/BACKLOG.md:2359` |
| O30-LOTE-MINIMA | `app/docs/BACKLOG.md:2358` |
| V6-LISTA-ORFAS | `app/docs/BACKLOG.md:2357` |
| SUITE-ROTEIA-F2 | `app/docs/BACKLOG.md:2356` |
| SUITE-ROTEIA-PARA-PISTA | `app/docs/BACKLOG.md:2355` |
| A-TELA-DO-DIA-LE-UM-JUIZ, também A-TELA v18 | `app/docs/BACKLOG.md:2079` · `app/docs/RELATO.md:2720` |
| GUARDA-10-B | `app/docs/BACKLOG.md:2110` |
| A4-ESPELHO-AUSENCIA-ABERTA | `app/docs/BACKLOG.md:2095` |
| SIMPLIFICA-V3-2211-1726 | `app/docs/BACKLOG.md:2157` |
| [nome]-FERIADO-PELA-TELA-2211-1612 | `app/docs/BACKLOG.md:2125` · `anexo_pousos.txt:75` |
| CRON15-PRAZO-E-FOLGA-RELOGIO | `app/docs/BACKLOG.md:2383` |
| LEI-DESLIGADO-NAO-TRAVA | `app/docs/BACKLOG.md:732` |
| ISENTO-H10 | `app/docs/BACKLOG.md:1087` |
| COBPARC-FILA-ROTULO | `app/docs/BACKLOG.md:986` |
| COBERTURA-PARCIAL-UM-JUIZ, também COBERTURA-AUSENCIA de 28/10 | `app/docs/BACKLOG.md:912` · `app/docs/RELATO.md:9582` · `anexo_pousos.txt:103`, `:115–116` |
| E4-7-SAIDA-III | `app/docs/BACKLOG.md:974` |
| E4-7-LOTE-D4 | `app/docs/BACKLOG.md:960` |
| F1C4-3-EMISSORES | `app/docs/BACKLOG.md:1084` |
| O261 | `app/docs/BACKLOG.md:1663` |
| ATA-NAO-DISPENSA-JUSTIFICADA | `app/docs/BACKLOG.md:1685` |
| BO-ATESTADO-409-MUDO | `app/docs/BACKLOG.md:1670` |
| O320 | `app/docs/BACKLOG.md:1793` |
| O322 | `app/docs/BACKLOG.md:1794` |
| O200 | `app/docs/BACKLOG.md:1624` |

### (b) Commit de pouso no anexo e linha com `fechado=False` — 65 [nao verificado]

| Obra | Hash(es) do anexo | Linha lida |
|---|---|---|
| DIA-DA-BATIDA-JUIZ-UNICO | `0747ffc92` | `app/docs/BACKLOG.md:1898` |
| **CATRACA-SEM-LINHA** | `619378aa5` | `app/docs/BACKLOG.md:2458` |
| TELA-LINK-CALENDARIO | `d316db234` | `app/docs/BACKLOG.md:2798` |
| RESOLVER-F1 | `880cabf6b` | `app/docs/BACKLOG.md:2467` |
| **RAMO2-B-EM-TURNO-QUE-CRUZA** | `60b7c7c0a` | `app/docs/BACKLOG.md:2275` |
| CRON-15-PRAZO-1212 | `9fff11652` | `app/docs/BACKLOG.md:2361` |
| ROTA-PISTA-PRIMEIRO | `e4dc3c948` | `app/docs/BACKLOG.md:2286` |
| E4C-F5-82-FALTA | `c28aaafc6` | `app/docs/BACKLOG.md:2165` |
| TELA-VOLTA-AO-CONTEXTO | `aea235ee5`, `7869d27e3` | `app/docs/BACKLOG.md:2797` |
| FIM-DE-SEMANA-JA-OS-6-DO-RETRATO | `a062568df`, `a3627cfe1`, `dc4b9867d`, `f75961342` | `app/docs/BACKLOG.md:2137` |
| FIO-DUP | `be537f593` | `app/docs/BACKLOG.md:2199` |
| SITUACAO-LEITOR-CRU | `c06ed46c7` | `app/docs/BACKLOG.md:739` |
| INSTRUMENTO-SO-COM-EFEITO | `0dc008ed3` | `app/docs/BACKLOG.md:2293` |
| PISTA3-NA-ESTEIRA | `d7c36fda1` | `app/docs/BACKLOG.md:2285` |
| C7-TELA-ADMIN-ENCERRA | `b2643bfd2` | `app/docs/BACKLOG.md:1669` |
| DASHBOARD-V2-ROTULO-A-MAO | `cd4f90648` | `app/docs/BACKLOG.md:1296` |
| FERIADO-L097-MOTOR | `b81fa076e` | `app/docs/BACKLOG.md:2282` |
| RAIZ-DA-DISPUTA-17-SEM-PORTA | `7313080f5` | `app/docs/BACKLOG.md:2129` |
| CODEX-FAZ-TUDO-WRAPPER-2 | `c8fe9d364` | `app/docs/BACKLOG.md:1997` |
| FERIADO-UM-JUIZ | `a497c0cce` | `app/docs/BACKLOG.md:2281` |
| RETRATO-PDF-CORTA-POR-QUE | `b82a5ef08` | `app/docs/BACKLOG.md:2130` |
| CODIGO-DOMINIO-VALIDO | `3545ebc07` | `app/docs/BACKLOG.md:2131` |
| FERIADO-BOTAO-CORTADO | `627303c71` | `app/docs/BACKLOG.md:2126` |
| VIGIA-DISCO | `c335fc504` | `app/docs/BACKLOG.md:2266` |
| CLEAR-NAO-PARA-A-NOITE | `b4798cbf4` | `app/docs/BACKLOG.md:2354` |
| PORTA-CONFERE-TRAVA | `eb76e7be7`, `c982a99f7` | `app/docs/BACKLOG.md:2077` |
| ABONO-X-SAIDA-ANTECIPADA | `19810f51c` | `app/docs/BACKLOG.md:2261` |
| PAR-RELAMPAGO-A-LISTA-DO-ADMIN | `e216b756a` | `app/docs/BACKLOG.md:2564` |
| PARCIAL-BORDA-SEMIABERTA, também PARCIAL-BORDA v2 | `c314c099f` | `app/docs/BACKLOG.md:2099` · `anexo_pousos.txt:56` |
| WRAPPER-N-VAGAS, pela linha sucessora CODEX-N-VAGAS-SIMPLES-2211-1724 | `a8623781e` | `app/docs/BACKLOG.md:2009` · substituição em `:2008` |
| REGUA-TICKETS-SO-PADRAO-DE-FATIA | `0f9029406` | `app/docs/BACKLOG.md:2083` |
| NOTURNO-A-JANELA-NO-DIA-DO-TURNO | `0d1e5ddf5` | `app/docs/BACKLOG.md:2082` |
| ESPURIA-TELA-RETRATAR-ORFA-ABRE | `08dc9f14a` | `app/docs/BACKLOG.md:2220` |
| CLASSE-D-NA-FRENTE-DA-E4D | `16630e80c` | `app/docs/BACKLOG.md:2428` |
| E4C-F1-B2b-F0 | `7a4e79eef` | `app/docs/BACKLOG.md:2398` |
| PISTA-CAMADAS | `051e1b5b4` | `app/docs/BACKLOG.md:2586` |
| UI-EDITAR-RAIZ | `be0bf6863` | `app/docs/BACKLOG.md:2115` |
| ESPURIAS-VAGA-2 | `335650292` | `app/docs/BACKLOG.md:2779` |
| O62 | `335650292` | `app/docs/BACKLOG.md:1516`, `:2779` |
| DIA-SEM-TRABALHO-PORTA-L1-PELA-HE, também DSTL1 no comboio | `335650292` | `app/docs/BACKLOG.md:2213` · `app/docs/RELATO.md:2627` |
| DST-L2-JZ1 | `1c4e50fce`, `c5ea4e5d7` | `app/docs/BACKLOG.md:2348` |
| E3-RESTO-R3, R3 c17 no anexo de 15/11 | `d401e7010`, `73b5207ef` | `app/docs/BACKLOG.md:772`, `:2006`, `:2421` |
| JANELA-NAO-SEGURA-POUSO | `ac431c506` | `app/docs/BACKLOG.md:758` |
| O168, O168-JUIZ-DO-VEREDITO no anexo | `d33c0a899` | `app/docs/BACKLOG.md:1591`, `:2565` · `app/docs/RELATO.md:15592` |
| HJ-090 | `31fd9faf9`, `149d43e86` | `app/docs/BACKLOG.md:2250` |
| TIPO-NA-FONTE | `4533b5ae6` | `app/docs/BACKLOG.md:2066` |
| E4-CALENDARIO-L1 | `c960973b1`, `cc0dd4df8` | `app/docs/BACKLOG.md:984` |
| NOREVERSE-UI-NO-CORE | `499b250b5` | `app/docs/BACKLOG.md:1096` |
| CODS-DO-ATO | `97b43098e` | `app/docs/BACKLOG.md:1086` |
| GRADE-FOLGA-JUIZ | `6f583cbc2` | `app/docs/BACKLOG.md:972` |
| V3-DOBRA-SEM-NOTURNA | `424632fd1` | `app/docs/BACKLOG.md:1019` |
| V3-P5-PRORROGACAO-POR-INTERVALO | `16c27de8c` | `app/docs/BACKLOG.md:1110` |
| O261-E-F1C4-LEN-VIVOS | `f9b89feaa` | `app/docs/BACKLOG.md:1034` |
| REPROVA-E-DESENHO | `e1ed614dc` | `app/docs/BACKLOG.md:957` |
| REPROVA-E-DESENHO-CODEX | `e1ed614dc` | `app/docs/BACKLOG.md:958` |
| LEI-AKITA-UNIVERSO-DO-PUSH, abreviada no comboio | `5693e4622` | `app/docs/BACKLOG.md:1122` · `app/docs/RELATO.md:8397`, `:8440` |
| CLAUDE-MD-RACIONAL | `5693e4622` | `app/docs/BACKLOG.md:1105` |
| PENDENCIA-SEM-JUIZ-3 | `511b6cada` | `app/docs/BACKLOG.md:908` |
| VIVA-DELEGA-AO-JUIZ | `051c3370d` | `app/docs/BACKLOG.md:1688` |
| BO-B-DIAPAGO-SE-CONTRADIZ | `02bcfd971` | `app/docs/BACKLOG.md:1671` · `app/docs/RELATO.md:11224` |
| O137 | `aa6d4ba7c`, `8fddf8874` | `app/docs/BACKLOG.md:1559` |
| ESCRITOR-UNICO-DE-CHAMADO | `4fdca7bfc`, `f7c6a62a0`, `9ffa5e681` | `app/docs/BACKLOG.md:837` |
| BUG-DIA-SEM-SAIDA, também DIA-SEM-SAIDA | `fd58a37db`, `3c6dab5dc`, `d9e386849` | `app/docs/BACKLOG.md:1666` |
| C7-DISPUTA-FECHA-POR-UM-JUIZ, C7 nos assuntos de 22/10 | `68a66c0be`, `10ecf54b5`, `c5b8c7ac2` | `app/docs/BACKLOG.md:1665` · `app/docs/RELATO.md:11510`, `:11530` |
| O40, correspondente a K8 | `8c3035bc9` | `app/docs/BACKLOG.md:1484` · `anexo_pousos.txt:166` |

### (c) Obra do commit sem linha própria no bloco OBRAS — 31 [nao verificado]

A ausência é no mapa produzido por `_linhas_obras()` para o bloco inteiro. A referência por item identifica a entrada do anexo. `bin/rc_sem_colher.py:523–536` · `app/docs/BACKLOG.md:714`, `:2828`

| Obra | Hash(es) e fonte |
|---|---|
| N-PELA-MEDIDA | `4c9321cdc` · `anexo_pousos.txt:32` |
| CRON-15-PRAZO-0412 | `93e305860` · `anexo_pousos.txt:42` |
| AGENTE-NO-MODELO-NA-FONTE | `78cb8aee4` · `anexo_pousos.txt:47` |
| BATERIA-4O-PARAMETRO | `558de6bd4` · `anexo_pousos.txt:55` |
| PONTA-PEQUENA-NA-BORDA | `71efa33d7`, `b8f12a692` · `anexo_pousos.txt:64–65` · `app/docs/RELATO.md:2869` |
| E4C-F5 | `ce4a9887e` · `anexo_pousos.txt:70` · `app/docs/BACKLOG.md:2119` |
| B1-30-CONSTRUTOR | `f82d53543` · `anexo_pousos.txt:72` |
| FERIADO-P4-MINIMO-V2-2211-1105 | `df7cd9d29` · `anexo_pousos.txt:76` |
| HJ-091 | `8376da7aa`, `0389cf649` · `anexo_pousos.txt:82`, `:87` |
| RMDIR-COM-GUARDA | `8dbe7db20` · `anexo_pousos.txt:83` |
| [nome]-ANDAM-JUNTO | `2b0f888d5` · `anexo_pousos.txt:85` · correspondência em `app/docs/BACKLOG.md:785` e `app/docs/RELATO.md:6343` |
| CAL09 | `9990a5d2f` · `anexo_pousos.txt:86` · fila do opus em `app/docs/BACKLOG.md:787` |
| BUG-CADASTRO-C5E | `691269ce2` · `anexo_pousos.txt:92` |
| TRANCA-VIVAS-08 | `78994522d` · `anexo_pousos.txt:93` |
| AUDITORIA | `0a747193e` · `anexo_pousos.txt:95` |
| CRON-15-NOMEADOS | `ab85e7367` · `anexo_pousos.txt:96` |
| O261-E-F2 | `a8709a532` · `anexo_pousos.txt:104` |
| CLAUDE-MD-NO-RELATO | `e0bdbc8e9` · `anexo_pousos.txt:108` |
| K6 parcial | `5dee1afda` · `anexo_pousos.txt:117` · registrado na linha conjunta `app/docs/BACKLOG.md:1676` |
| FLUXO 2, M1–M4 | `8730e310d`, `abc33bca4`, `7a1b0c346`, `ea035793c` · `anexo_pousos.txt:121–122`, `:124`, `:127` |
| CALENDARIO-MOSTRA-O-CARRO | `4bd622f74` · `anexo_pousos.txt:123` |
| BUG-CONCORDE-SEM-ENTRADA | `c97dc2051`, `6b3ef750c` · `anexo_pousos.txt:128–129` |
| VARREDURA balde 2 | `b8dab2a77` · `anexo_pousos.txt:130` |
| ORDEM-REGEN | `6033ff192` · `anexo_pousos.txt:132` |
| VARREDURA classe B | `f3459f8f8`, `8341d5391`, `50fdebbb5`, `88c074487`, `aa36219d7`, `6f189ffce` · `anexo_pousos.txt:134`, `:138`, `:140–141`, `:147–148` |
| BO-RESOLVER-DIA-MUDO, produto e instrumento da mesma raia | `c40813656`, `9fe8d7e98` · `anexo_pousos.txt:136–137` · `app/docs/RELATO.md:11262`, `:11270–11271` |
| VARREDURA balde 1 | `af5051f46`, `2c75650be` · `anexo_pousos.txt:145–146` |
| VARREDURA classe A | `3c101c231`, `da8654924` · `anexo_pousos.txt:149–150` |
| Retrato (b) | `68a66c0be` · `anexo_pousos.txt:159` · `app/docs/RELATO.md:11508` |
| Escala E2 | `c5b8c7ac2` · `anexo_pousos.txt:161` · registrado na linha conjunta `app/docs/BACKLOG.md:1676` |
| K5 | `8c3035bc9` · `anexo_pousos.txt:166` · `app/docs/RELATO.md:15260` |

## 2. Quem lê a marca no BACKLOG

| Leitor | O que faz com a marca |
|---|---|
| `bin/rc_sem_colher.py:466`, `:485`, `:545`, `:643`, `:674–685` | Em `paradas`, usa o fechamento para julgar a trava. Em `cabecas`, pula fechadas para escolher a primeira obra de cada raia que pode entrar em `OBRA OCIOSA`. Em `frescor_raias`, recebe do hook o veredito do ponteiro em duas leituras, árvore e HEAD, para validar o carimbo de RAIAS. |
| `bin/hook_stop_fila1.py:175`, `:187`, `:281`, `:306`, `:397`, `:428`, `:1723–1738`, `:1841–1849` | Aplica o predicado ao ponteiro da ORDEM VIVA e à fila andável. Usa o resultado para desconsiderar `PAREI` de item parado, tirar fechadas da lista de travas e compor o aviso de fila 1 no Stop. |
| `bin/handoff_sessao.sh:71–87`, `:139–142`, `:190–193`, `:235–238`, `:311–319`, `:333–339` | Usa o hook para publicar topo, item em curso, efeito do `PAREI`, lista travada e próximo passo. Chama `_item_fechado` também para filtrar os avais abertos do dia e as linhas abertas da raia do Contrato 20. |
| `bin/disjuntor.py:2824–2835`, `:2868–2869`, `:2935–2943`, `:3876–3885` | Lê os andáveis pelo hook. Usa essa fila para identificar a obra pelo caminho da cópia e decidir se exige censo antes da vaga, nas vias Agent e `--censo`. |
| `bin/backlog_estado.py:56–69` | Consulta o hook antes e depois da troca de estado. Imprime `FECHADO`, `PARADO` e a mudança do veredito da fila. |
| `bin/interrompidas_estado.py:89–106`, `:121–137` · `bin/gerar_estado.py:237–245` | Marca uma interrompida elegível como `VOLTOU: a obra FECHOU` e a retira das contagens de abertas e atrasadas. `gerar_estado.py` publica as linhas e as contagens devolvidas pelo medidor. |

A busca estática encontrou esses leitores operacionais em `bin/`. Em `app/`, os acessos executáveis ao BACKLOG encontrados foram os selos de existência da linha do CRON-15 e do padrão da FIO-E0-V4-E4B. Ambos verificam conteúdo específico da linha. `app/core/tests/test_marca_cron15.py:93–95` · `app/chamados/tests/e4b_c4_verificar.py:208–215`

Há três leituras paralelas de **outros** estados do BACKLOG. `gerar_backlog_topo.py` filtra obras `O<n>` por `FEITO` e `NO AR`. `fabricante_alvo.py` filtra candidatos por `livre` e, no escalonamento, exclui estados com `no ar`, `feito` ou `fechad`. `alarme_sessao_ociosa.py` conta sua fila por `☑`, `FEITO` e `FECHAD`; o uso de `_ESTADO_TERMINAL` ali ocorre sobre o topo do RELATO. `bin/gerar_backlog_topo.py:6`, `:19–31` · `bin/fabricante_alvo.py:255–280` · `bin/alarme_sessao_ociosa.py:89–116`, `:119–145`

Os selos de host exercitam a marca em fixtures para o Stop, `OBRA PARADA`, cabeça de raia e frescor da ORDEM VIVA. Foram lidos em código. `bin/tests/test_hook_stop_borda.sh:133–155` · `bin/tests/test_rc_sem_colher_trava_vencida.sh:117–131` · `bin/tests/test_rc_sem_colher.sh:405–419`, `:1175`, `:1262` · `bin/tests/test_raias_viva.sh:55–84`

## 05/12 18:38 · sessao d76d8b87379a · UI-RESCISAO · leitura · origem=Code

RESUMO: achado | proximo: repetir os dois smokes com stdout e stderr completos | onde: app/core/tests/smoke_feriado_chromium.js:58  
leis lidas: LEI-AKITA 5 (RED evidenciado, CLAUDE.md:22), LEI-AKITA 8 (medição na fonte, CLAUDE.md:29) e LEI-SO-QUANDO-NOVA (CLAUDE.md:180).

### `test_salvar_atestado_como_falta_retira_linha_do_filtro_abona`

**(a) nao toca.** Conferi as rotas de lista, painel e edição (`app/ponto/urls.py:53`, `:72`, `:78`), as views de filtro, painel e gravação (`app/ponto/views.py:2324`, `:2111`, `:2978`) e os templates de lista, formulário e casca (`app/templates/ponto/ausencias.html:1`, `:246`, `app/templates/ponto/partials/painel_ausencia.html:148`, `app/templates/base.html:399`). O GET do smoke renderiza a lista de ausências. A chamada de `calendario.py` a `folha_manda` pertence ao GET do calendário (`app/core/tests/test_smoke_clique_ausencia_efeito.py:115`, `:144`, `app/colaboradores/views.py:2020`, `app/colaboradores/services/calendario.py:722`).

**(b) INSTRUMENTO.** O POST Django já havia passado pelas checagens de HTTP 204 e de gravação como `falta` aprovada. O driver reportou `Invalid InterceptionId.` com `pronto=False`, ainda aguardando o GET. A falha ocorreu na checagem de `motivo`, antes da asserção de retirada da linha do filtro (`app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `:168`, `:186`, `app/core/tests/smoke_feriado_chromium.js:51`, `:58`, `falhas.txt:8099`). Qual requisição recebeu o ID inválido e o estado da tela após a recarga ficam [nao verificado].

### `test_MORDE_gatilho_ausente`

**(a) Toca.** O GET de calendário do teste chama `contexto_calendario`, que no caminho padrão consulta `folha_manda`. O `anexo.diff` muda a assinatura, a leitura do dia civil e o cálculo do fim do recorte nesse caminho (`app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:633`, `app/colaboradores/views.py:2020`, `app/colaboradores/services/calendario.py:698`, `:722`, hunks `app/relatorios/cartao_pela_celula.py:289`, `:313`, `:380`). O anexo não tem hunks nas URLs e views da ficha, do calendário e do painel, nem nos templates da ficha, da grade, do gatilho e de `base.html` (`app/colaboradores/urls.py:23`, `:48`, `app/colaboradores/views.py:492`, `:1029`, `:2040`, `app/templates/colaboradores/detalhe.html:1`, `app/templates/colaboradores/partials/_calendario_grade.html:97`, `app/templates/ponto/partials/_feriado_vira_trabalho.html:7`, `app/templates/base.html:409`).

**(b) INSTRUMENTO.** A falha registrada é a saída `1` do Node na checagem de `_mede`. A asserção que deveria reconhecer `Gatilho ausente no calendário` só roda depois que `_mede` retorna (`falhas.txt:8140`, `:8152`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:305`, `:574`, `:764`). A causa exata da saída e o resultado da sonda do mutante ficam [nao verificado].

A triagem foi estática. Os smokes escrevem arquivos temporários durante a execução (`app/core/tests/test_smoke_clique_ausencia_efeito.py:152`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:562`). O diff exato usado na `tri_c1w` fica [nao verificado].

## 05/12 18:37 · sessao da941c5b824c · - · - · origem=Ronald (tmux)

- O selo do app em memória passou. O mutante `if False` em `api/views.py:1387` falhou na asserção do card aberto, sem erro de fixture. `api/tests/test_espelho_app_aberto_publicado_sem_banco.py:65`
- Quatro selos de calendário passaram com a importação pendente de `leitor_celula` suprida em memória. Apagar o recorte HE, retirar a carga compartilhada da grade ou zerar os abertos publicados matou o respectivo mutante por asserção. `ponto/tests/test_razao_sobra_c11_sem_banco.py:73`, `:110`, `:370`, `:400`
- As fixtures antigas do mensal e da carga isolada precisam de atualização fora dos nove caminhos ou de testemunhas equivalentes dentro deles. A primeira devolve lista em vez de queryset. A segunda omite o carregador canônico exigido pela main. `ponto/tests/test_razao_sobra_fechamento.py:87`, `ponto/services/fechamento.py:812`, `ponto/tests/test_razao_sobra_c11_sem_banco.py:130`, `:141`
- A suíte Django e os testes ORM ficaram [não verificado]. O ambiente local apresentou apenas o namespace Django, sem `django.template`, e o import de `freezegun` falhou. `requirements.txt:43` [nao verificado]

## 05/12 18:36 · sessao 74284553f1b8 · CUSTO-DE-COORDENACAO-PROXIMO-DONO · censo · origem=Code

RESUMO: achado 10 | proximo: colher o censo | onde: app/docs/BACKLOG.md:2372  
leis lidas: LEI-AKITA 2 e 8 (`CLAUDE.md:14`, `CLAUDE.md:29`), L-096 (`app/docs/LEIS.md:114`) e PROXIMO-DONO (`app/docs/BACKLOG.md:2372`, `app/docs/PROMPTS.md:3545`).

| Pedido | Resultado no corte de 05/12/2026 às 18:30 (−03) |
|---|---|
| **(a) Obras vivas no anexo** | **58 confirmadas**. A pasta `[nome]-NA-IMPRESSAO` tem uma candidata viva no BACKLOG, mas o nome raspado deixa o vínculo [nao verificado]. Se casar, são **59**. `anexo_mtimes.tsv:7`, `app/docs/BACKLOG.md:2812` |
| **(b) `PROXIMO.md` mais velho que o último `r.rc`** | **10**. A pasta com vínculo incerto tem `PROXIMO.md` posterior ao `r.rc`, então o total permanece **10**. `anexo_mtimes.tsv:7`, `anexo_mtimes.tsv:17` a `anexo_mtimes.tsv:82` |
| **(c) Obras vivas sem `PROXIMO.md` no anexo** | **1.606** linhas vivas sem pasta confirmada, de **1.664** linhas vivas. Se o vínculo raspado for confirmado, ficam **1.605**. A ausência em produção é [nao verificado]. `app/docs/BACKLOG.md:714`, `app/docs/BACKLOG.md:2828`, `anexo_mtimes.tsv:1` a `anexo_mtimes.tsv:86` |
| **(d) Pastas sem obra correspondente no BACKLOG** | Das **86** pastas, **6** ficaram sem linha própria no arquivo inteiro e **1** ficou com vínculo [nao verificado] por causa da raspagem. No bloco OBRAS, há **7** sem linha, pois `CLAUDE-MD-ENXUTO-2` aparece fora dele. `app/docs/BACKLOG.md:2828`, `app/docs/BACKLOG.md:3189`, `anexo_mtimes.tsv:1` a `anexo_mtimes.tsv:86` |

**Regra do censo.** Contei cada linha de obra entre os marcadores em linhas próprias. Para fechamento, apliquei `_item_fechado`, que lê `celulas[3]` e reconhece `FECHADA`, `POUSADA`, `SUPERADA`, `RESPONDIDA`, seus masculinos e `NO AR` no início da célula, além de `~~` na descrição ou no estado. Também excluí congeladas e registros com instrução explícita de não construir. Para as linhas com estado deslocado, aceitei o marcador terminal no início da célula seguinte ou logo após data e hora. Título riscado ou marcado como substituído também saiu da conta. Espera, fila 2 e `PAREI` por si só preservaram a classificação da obra neste censo. `bin/hook_stop_fila1.py:65`, `bin/hook_stop_fila1.py:102`, `bin/hook_stop_fila1.py:156`, `bin/hook_stop_fila1.py:175`, `bin/hook_stop_fila1.py:187`, `app/docs/BACKLOG.md:1262`, `app/docs/BACKLOG.md:1797`, `app/docs/BACKLOG.md:2008`

`GRADE-FONTE-EM-DADOS` entrou pelo descongelamento explícito de 05/12 na própria linha. `SITUACAO-LEITOR-CRU` saiu pelo estado `03/12 19:55: POUSADA`. `DIA-DA-BATIDA-JUIZ-UNICO` entrou pelo estado no bloco OBRAS. O RELATO da cópia registra o pouso às 18:25. `app/docs/BACKLOG.md:2323`, `app/docs/BACKLOG.md:739`, `app/docs/BACKLOG.md:1898`, `app/docs/RELATO.md:56`

**Obras com `mtime(PROXIMO.md) < mtime(r.rc)`**

A idade é o tempo entre o mtime do `PROXIMO.md` e o corte, em minutos. O caminho do `r.rc` é relativo a `logs/<obra>/` e o horário está em UTC−03. `app/docs/PROMPTS.md:3545`, `anexo_mtimes.tsv:1` a `anexo_mtimes.tsv:86`

| Obra | Idade (min) | Último `r.rc` | Horário (−03) | Fonte |
|---|---:|---|---|---|
| `RAIZ-DA-DISPUTA-17-SEM-PORTA` | 9.111,90 | `pouso/inteira/r.rc` | 29/11 18:51:23 | `app/docs/BACKLOG.md:2129`, `anexo_mtimes.tsv:63` |
| `TELA-DIZ-TIPO-DO-TOQUE` | 7.412,73 | `tipo17/pouso/r.rc` | 30/11 15:37:33 | `app/docs/BACKLOG.md:2539`, `anexo_mtimes.tsv:77` |
| `CUSTO-DE-COORDENACAO` | 4.297,07 | `deploy_ba5074c/r.rc` | 02/12 22:37:06 | `app/docs/BACKLOG.md:2366`, `anexo_mtimes.tsv:20` |
| `INSTRUMENTO-SO-COM-EFEITO` | 2.937,33 | `pouso4/r.rc` | 03/12 18:10:38 | `app/docs/BACKLOG.md:2293`, `anexo_mtimes.tsv:42` |
| `TELA-VOLTA-AO-CONTEXTO` | 2.379,53 | `pouso_pc2/r.rc` | 04/12 06:01:22 | `app/docs/BACKLOG.md:2797`, `anexo_mtimes.tsv:79` |
| `OS6-BOTAO-DO-DIA` | 224,98 | `inteira_c18/r.rc` | 05/12 18:16:39 | `app/docs/BACKLOG.md:2326`, `anexo_mtimes.tsv:55` |
| `CRON-NAO-CABE-SOMBRA-87-MIN` | 196,83 | `c7u/r.rc` | 05/12 18:17:04 | `app/docs/BACKLOG.md:869`, `anexo_mtimes.tsv:17` |
| `GRADE-FONTE-EM-DADOS` | 31,37 | `pouso_c24/r.rc` | 05/12 18:00:19 | `app/docs/BACKLOG.md:2323`, `anexo_mtimes.tsv:41` |
| `UI-RESCISAO` | 22,43 | `tri_c1w/r.rc` | 05/12 18:23:35 | `app/docs/BACKLOG.md:1509`, `anexo_mtimes.tsv:82` |
| `DIA-DA-BATIDA-JUIZ-UNICO` | 13,08 | `pouso_f35/r.rc` | 05/12 18:24:01 | `app/docs/BACKLOG.md:1898`, `anexo_mtimes.tsv:22` |

No cruzamento, aceitei os vínculos documentados de `RAZAO-DA-SOBRA`, `TURNO-ABERTO-CLASSE`, `ORFAS-FOLHA-E-ALARME` e `WRAPPER-N-VAGAS`. As seis pastas sem linha própria foram `BO-[nome]-719`, `CODEX-FAZ-TUDO-WRAPPER`, `FLAKE-SMOKE-CHROMIUM`, `PUSH-0412`, `RITO-DOIS-NIVEIS` e `TRIAGEM-DAS-PENDURADAS`. Esta última é a linha do anexo com `ULTIMO_RC` vazio. `app/docs/BACKLOG.md:2008`, `app/docs/BACKLOG.md:2138`, `app/docs/BACKLOG.md:2194`, `app/docs/BACKLOG.md:2197`, `app/docs/PROMPTS.md:3141`, `anexo_mtimes.tsv:4`, `anexo_mtimes.tsv:13`, `anexo_mtimes.tsv:40`, `anexo_mtimes.tsv:60`, `anexo_mtimes.tsv:71`, `anexo_mtimes.tsv:80`

## 05/12 18:36 · sessao 0714b5fd5851 · - · - · origem=Ronald (tmux)

A margem civil da obra conflita com o recálculo pelos dias julgados na main. Uma saída noturna pode pertencer apenas à competência anterior, e uma correção pode afetar competências fora da margem. A sugestão enviada mantém os dias julgados e incorpora apenas as datas de células que efetivamente compartilharam o evento da batida. [ponto/tests/test_juiz_unico_eventos.py:305] [ponto/tests/test_juiz_unico_eventos.py:357] [ponto/tests/test_juiz_unico_eventos.py:409] [ponto/portas/celula.py:1061]

Quatro testes do mensal passaram sem banco com o dublê ajustado em memória para aceitar `select_related`. O mutante da contagem bruta falhou com `2 != 1`, e o mutante sem publicação da Pauta DP falhou com `0 != 1`. A execução direta continua bloqueada pelo dublê fora dos nove arquivos. [ponto/services/fechamento.py:812] [ponto/tests/test_razao_sobra_fechamento.py:79] [ponto/tests/test_razao_sobra_fechamento.py:124] [ponto/tests/test_razao_sobra_fechamento.py:155] [nao verificado]

## 05/12 18:35 · sessao 9f5ed4588a98 · - · - · origem=Ronald (tmux)

O calendário pode reaplicar a leitura das sobras e do resumo do espelho preservando o corte inclusivo `ate=agora` da main. O mesmo corte alimenta o D4. `colaboradores/services/calendario.py:345`, `ponto/status_dia.py:273`, `ponto/services/espelho.py:375`.

A grade pode reutilizar os vínculos e as células da carga e consultar o juiz histórico com as atas fornecidas. O recorte das batidas antes do pareamento, exigido pelo selo antigo, é incompatível com o histórico completo e o recorte posterior da main. `escala/utils.py:1418`, `escala/utils.py:1696`, `ponto/turnos.py:3010`, `ponto/tests/test_razao_sobra_c11_sem_banco.py:114`.

O teste de carga histórica da main passou sem banco. Os dois testes C11 selecionados pararam na base por assinaturas ausentes, antes de avaliar a regra. `chamados/tests/test_e3_c8b_sem_banco.py:528`, `ponto/tests/test_razao_sobra_c11_sem_banco.py:108`, `ponto/tests/test_razao_sobra_c11_sem_banco.py:140`.

## 05/12 18:32 · sessao f77ba1482aa3 · CUSTO-DE-COORDENACAO-B3-POR-EFEITO · leitura · origem=Code

RESUMO: achado | proximo: encerrar a medição | onde: bin/disjuntor.py:1278  
leis lidas: TRES-NUM-0512-1830 item 1 (`app/docs/PROMPTS.md:3545`), REPROVA-E-DESENHO (`bin/disjuntor.py:147`), B3-SOLTA-E-CLEAR (`bin/disjuntor.py:681`) e B3-POR-EFEITO (`bin/disjuntor.py:1739`).

### 1. Qual decisão recusou e o que solta

- A mensagem “reprovada pelo verificador final” é o `rc=3` de `merge_obra` quando `estado_b3` devolve `PARADA`. `_aprovacao_que_solta` aparece em comentários. O caminho executado é `decide_b3` → `_candidata_solta` → `_prova_solta`. Uma divergência entre a árvore já liberada e a do commit emite `DISJUNTOR B3-ARVORE`. (`pouso_c24/pouso.log:1–4`, 18:00:18; `bin/disjuntor.py:1646–1674`, `bin/disjuntor.py:2173–2193`, `bin/disjuntor.py:2353–2359`)
- Para `ACHADO`, cada reprovação ativa precisa trazer `CLASSE-REPROVACAO: ACHADO arvore=<tree inteiro>`. Um verificador final Opus da mesma obra, independente e sem reprovação própria, precisa abrir e aprovar depois da última reprovação. O `SubagentHandback` deve começar com `APROVADO` e conter `ERRO-BOBO <obra>: <motivo> arvore=<tree inteiro>`, com uma única obra no cabeçalho, motivo com letra ou dígito e um único hash de 40 ou 64 hexadecimais minúsculos. A prova exige árvores vinculadas à obra e veta a aprovação se ela for igual a uma árvore reprovada fora de `app/docs/`. (`bin/disjuntor.py:675–745`, `bin/disjuntor.py:1259–1289`, `bin/disjuntor.py:1322–1334`, `bin/disjuntor.py:1744–1789`)
- O B3 procura `ERRO-BOBO` no transcript do subagente. O hook do commit julga sem transcript e depende da soltura gravada pela sessão. No topo do `RELATO`, o código aceita `DESENHO <obra>: lei=<lei> pergunta=<texto> <arquivo>:<linha>` ou, para a soltura automática de `DESENHO`, a pergunta `RESPONDIDA por <aval>` válido, sem pergunta aberta da obra e com a aprovação posterior no handback. A leitura de `logs/<OBRA>/final/` é para `APROVA-DIFF <OBRA> guardado=<sha256>` quando o merge toca `bin/` ou `migrations/`. Qualquer recibo com digest correspondente serve. O mtime dos laudos não decide essa leitura. (`bin/disjuntor.py:456–460`, `bin/disjuntor.py:804–831`, `bin/disjuntor.py:964–981`, `bin/disjuntor.py:1139–1157`, `bin/disjuntor.py:1651–1687`, `bin/disjuntor.py:1758–1771`, `bin/disjuntor.py:2286–2332`, `bin/disjuntor.py:3364–3367`)

### 2. O que os horários mostram

- **17:58.** O log arquivado tem mtime **17:58:27.492** e o `r.rc`, **17:58:27.515**. A versão anexada de `laudo_c24c.md` tem mtime **18:00:18.861**. Pela ordem dos atos registrada, essa versão veio depois da primeira tentativa. A existência de uma versão anterior do arquivo e o horário do `SubagentHandback` são [nao verificado]. (`anexo.txt:7`, `anexo.txt:75–78`, `bin/disjuntor.py:688–691`, `bin/disjuntor.py:729–745`)
- **18:00.** Pela sequência registrada, **sim**, o `c24c` já estava gravado antes do commit. O mtime do laudo é **18:00:18.861**, o primeiro backup é **18:00:19.004** e `fora.txt` é de **18:00:19.209**. O script faz os backups e gera `fora.txt` antes de chamar `git commit`. O próprio laudo diz `~18:01`, mas esse texto é aproximado. O instante em que a sessão leu o handback e o estado que ela gravou são [nao verificado]. (`anexo.txt:7`, `anexo.txt:13–18`, `pouso_c24/lanca.sh:8–13`, `final/laudo_c24c.md:2`, `bin/disjuntor.py:1651–1659`, `bin/disjuntor.py:1720–1727`)
- **Por que o `c24c` não basta.** A linha anexada tem o formato aceito. O `c24`, com mtime **17:54:00.213**, é anterior e reprova exatamente o mesmo `arvore=5ca94a8118de3f4a80d90d82f27b94697183e4da` que o `c24c` aprova. Se o handback do `c24` entrou no histórico, essa igualdade basta para vetar a soltura, mesmo com aprovação posterior. A mensagem das **18:00** confirma `PARADA`. O predicado específico que falhou na sessão, o conteúdo do `c24b` e qualquer reprovação posterior ao `c24c` são [nao verificado]. (`anexo.txt:6–8`, `final/laudo_c24.md:6–8`, `final/laudo_c24c.md:10–13`, `pouso_c24/pouso.log:3–4`, `bin/disjuntor.py:697–705`, `bin/disjuntor.py:1259–1289`, `bin/disjuntor.py:1753–1759`, `bin/disjuntor.py:2173–2176`)

### 3. O efeito de um pouso de outra obra [nao verificado]

- **A regra é sobre a árvore resultante.** Para uma soltura automática com `arvore_solta`, `_difere_da_solta` compara a árvore aprovada com o `git write-tree` do índice do merge. Qualquer diferença que permaneça fora de `app/docs/` barra o uso daquela aprovação, inclusive em arquivo de outra obra. Se o resultado continuar igual fora de `app/docs/`, a aprovação pode sobreviver. Às **18:00**, o anexo mostra `fora.txt` vazio e o `c24c` relata diferenças apenas em três arquivos de `app/docs/`. A mensagem registrada foi a de `PARADA`. (`bin/commit_msg.sh:20`, `bin/commit_msg.sh:36–41`, `bin/disjuntor.py:1203–1215`, `bin/disjuntor.py:2183–2193`, `anexo.txt:13`, `final/laudo_c24c.md:3`, `pouso_c24/pouso.log:3`)
- **`APROVA-DIFF` pode sobreviver a uma mudança de código alheia.** Ele mede o diff de `HEAD` até a árvore do merge. Uma alteração já incorporada aos dois lados preserva o recibo se o digest do diff ficar igual. O B3 também tem liberações sem amarra de árvore pelo `DESENHO` do Ronald e pelo rearme. (`bin/disjuntor.py:2243–2255`, `bin/disjuntor.py:2327–2332`, `bin/disjuntor.py:1682–1687`, `bin/disjuntor.py:1947–1954`)

## 05/12 18:23 · sessao e79a86a7d591 · UI-RESCISAO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: anexar o diff da merge-base e o fim do stderr do Node no feriado | onde: bin/codex_pergunta.sh:864  
leis lidas: LEI-AKITA 6 (`CLAUDE.md:24`), ler antes de afirmar (`CLAUDE.md:147-148`), verificação de escopo (`.claude/skills/cura-e-selos/SKILL.md:38-47`), certificação pela inteira (`.claude/skills/suite-e-pistas/SKILL.md:45`).

O diff exato fica **[nao verificado]** para os dois testes. A cópia contém o snapshot de `git archive`, sem o histórico necessário para resolver a merge-base. Os dois smokes passam por `base.html`, que resolve links no mesmo módulo de URLs que registra a Rescisão. Essa dependência compartilhada é visível na cópia. (`bin/codex_pergunta.sh:860-865`, `app/templates/ponto/ausencias.html:1`, `app/templates/colaboradores/detalhe.html:1`, `app/templates/base.html:153`, `app/templates/base.html:255`, `app/folha/urls.py:7-14`.)

### 1. `test_salvar_atestado_como_falta_retira_linha_do_filtro_abona`

- **(a) Diff.** O smoke usa a lista de ausências, o painel e o POST de edição. Além da dependência de URLs compartilhada acima, alterações do diff nesse fluxo ficam **[nao verificado]**. (`app/core/tests/test_smoke_clique_ausencia_efeito.py:115-159`.)
- **(b) Intermitência do instrumento.** O Django já havia confirmado o POST `204` e gravado `falta/aprovada`. O Node retornou `0` com JSON contendo `Invalid InterceptionId.` durante a espera pelo GET. O teste parou antes de conferir o filtro. Esse erro chega pelo tratamento de rejeição do CDP e tem mensagem distinta da saída por timeout. O mesmo teste já apresentou a mesma assinatura em outras obras. A requisição que perdeu o ID fica **[nao verificado]**. (`falhas.txt:8087-8099`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:138-143`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161-192`, `app/core/tests/smoke_feriado_chromium.js:49-64`, `app/core/tests/smoke_feriado_chromium.js:113-119`, `app/docs/RELATO.md:19879`.)
- **(c) INSTRUMENTO.** A asserção que caiu verifica o erro reportado pelo driver. (`app/core/tests/test_smoke_clique_ausencia_efeito.py:168`, `falhas.txt:8099`.)

### 2. `test_MORDE_gatilho_ausente` — `base.html`, feriado, 1366

- **(a) Diff.** Há sobreposição indireta documentada. O smoke abre o calendário real, que chama `folha_manda` no modo padrão. O histórico da obra registra a alteração nessa função para ativar a lavratura parcial por opção da Rescisão. Os trechos do diff exato ficam **[nao verificado]**. (`app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:633-639`, `app/colaboradores/views.py:2015-2020`, `app/colaboradores/services/calendario.py:698-722`, `app/relatorios/cartao_pela_celula.py:292`, `app/docs/RELATO.md:838-841`.)
- **(b) Defeito do driver preexistente na `main`, conforme a triagem registrada.** O cenário fornece respostas HTMX e deixa `urlRecarga` vazio. Nesse modo, a promessa de `Fetch` fica sem `.catch()` e `encerrando` permanece falso no fechamento. O RELATO registra a cura na OS6 c15 e uma ocorrência anterior do mesmo teste que passou ao ser repetido no mesmo SHA. Nesta c1w, o anexo prova `rc=1` do Node antes de o Python ler o JSON ou conferir o mutante. Emissão de JSON, timeout interno e exceção que causou esse `rc=1` ficam **[nao verificado]**. (`app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561-586`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:730-769`, `app/core/tests/smoke_feriado_chromium.js:58-65`, `app/core/tests/smoke_feriado_chromium.js:108-134`, `app/docs/RELATO.md:894-895`, `app/docs/RELATO.md:1124-1132`, `falhas.txt:8140-8173`.)
- **(c) INSTRUMENTO.** O FAIL observado é no código de saída do subprocesso. O resultado esperado, `Gatilho ausente no calendário`, ainda não tinha sido conferido. (`app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:606-607`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:764-767`.)

## 05/12 18:23 · sessao e3b41badaf41 · - · - · origem=Ronald (tmux)

- **Diff dos dois smokes [nao verificado].** A cópia é um `git archive` de um único commit e o comando Git retornou que o diretório não é um repositório. O escopo documentado da UI-RESCISAO está na gaveta da folha, no PDF e no saldo. O escopo não substitui a comparação de árvores, pois ambos os smokes usam `base.html`. `bin/codex_pergunta.sh:860-865`, `app/docs/PROMPTS.md:3523-3524`, `app/docs/PROMPTS.md:3527`, `app/templates/ponto/ausencias.html:1`, `app/templates/colaboradores/detalhe.html:1`.
- **Ausência — INSTRUMENTO.** O Node retornou zero e o Python leu o JSON com `Invalid InterceptionId.` ao aguardar o GET. O POST de teste, seu 204 e a gravação de `falta` já haviam sido verificados pelo cliente Django. A confirmação da retirada da linha vem depois e ficou [nao verificado]. Há precedente da assinatura e da etapa em outras árvores, incluindo diff restrito à documentação. `falhas.txt:8087-8099`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:136-168`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:184-192`, `app/docs/RELATO.md:1289`, `app/docs/RELATO.md:19879`.
- **Feriado — INSTRUMENTO no fail observado, com defeito PRE-EXISTENTE no driver como hipótese.** A ficha real usa o calendário como resposta interceptada e o chamador passa o JSON de respostas sem `urlRecarga`. O driver tem `catch` condicionado a essa URL e só sinaliza encerramento quando ela existe. A triagem da OS6 registrou o driver idêntico na main e os REDs da cura. O Node retornou 1 e a asserção abortou antes de verificar stdout ou interpretar JSON. Não se sabe se o Node chegou a emitir JSON, qual erro provocou o retorno ou se essa execução reproduziu o defeito já conhecido [nao verificado]. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561-582`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:731-743`, `app/core/tests/smoke_feriado_chromium.js:58-65`, `app/core/tests/smoke_feriado_chromium.js:128-134`, `app/docs/RELATO.md:1124`, `app/docs/RELATO.md:1128`, `falhas.txt:8140-8152`. O mesmo mutante tem precedente com `Chromium encerrou (0)` explícito em `app/docs/RELATO.md:33`.
- Leis e protocolo lidos em `CLAUDE.md:11-34`, `app/docs/LEIS.md:99`, `app/docs/LEIS.md:122`, `.claude/skills/codex-e-agentes/SKILL.md:16-20`, `.claude/skills/codex-e-agentes/SKILL.md:59`. O wrapper recebe a resposta em arquivo próprio. `bin/codex_pergunta.sh:1014-1017`.

## 05/12 18:23 · sessao b42045dc2913 · - · - · origem=Ronald (tmux)

**Ausência — INSTRUMENTO.** O erro desta execução é `Invalid InterceptionId.` na etapa de espera pelo GET (`falhas.txt:8099`). O POST Django já respondeu 204, confirmou a mudança para `falta/aprovada`, e o Node retornou 0 com JSON legível. A asserção do filtro só viria depois (`app/core/tests/test_smoke_clique_ausencia_efeito.py:138-143,161-168,184-192`). O argumento `urlRecarga` está presente e habilita o tratamento de rejeições de Fetch (`app/core/tests/test_smoke_clique_ausencia_efeito.py:162`, `app/core/tests/smoke_feriado_chromium.js:51-64`). O prazo do driver produz outra mensagem (`app/core/tests/smoke_feriado_chromium.js:113-119`). O histórico local registra a mesma assinatura em outras inteiras (`app/docs/RELATO.md:1256,20714`). A requisição CDP concreta e a causa exata da invalidação ficam [nao verificado].

**Feriado — INSTRUMENTO na execução observada.** Node retornou 1 antes de a sonda validar o JSON e o resultado esperado do mutante (`falhas.txt:8140-8152`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574-582,764-767`). A ficha real deste cenário fornece `respostas_htmx`; o comando omite `urlRecarga`, de modo que o driver ativa Fetch e deixa a promessa sem tratamento (`app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:566-572,730-741`, `app/core/tests/smoke_feriado_chromium.js:58-65,108-110,128-134`). O defeito do driver foi registrado como preexistente na main em uma triagem de outro teste (`app/docs/RELATO.md:1109,1128`), e a correção da OS6 consta em `app/docs/RELATO.md:1124,1132`. A rejeição como causa específica, timeout, intermitência deste cenário e stdout vazio ficam [nao verificado].

**Diff para ambos.** A cópia é gerada por `git archive` (`bin/codex_pergunta.sh:864`). O cruzamento do diff com a merge-base fica [nao verificado]. Há uma dependência indireta demonstrável mesmo com o recorte funcional concentrado na Folha. Os dois templates herdam `base.html` (`app/templates/ponto/ausencias.html:1`, `app/templates/colaboradores/detalhe.html:1`), cujo menu resolve dois nomes da Folha (`app/templates/base.html:153,255`). O URLconf monta o namespace (`app/config/urls.py:34`) e carrega no mesmo módulo as rotas do menu e as da Rescisão (`app/folha/urls.py:2,7-14,31`). O acionador da Rescisão fica na página da Folha (`app/templates/folha/index.html:14-16`).

## 05/12 18:22 · sessao 36fa6ac0606f · - · - · origem=Ronald (tmux)

**Feriado — INSTRUMENTO.** O anexo registra Node com `rc=1` em `_mede`, antes de o teste ler o JSON ou conferir o resultado esperado do mutante. O trecho capturado não registra a exceção final, se houve JSON no stdout ou se a execução atingiu o prazo interno. O prazo do `subprocess.run` não é a falha exibida. `falhas.txt:8140–8152`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:571–586`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:764–769`, `app/core/tests/smoke_feriado_chromium.js:113–130`.

**(a)** Há sobreposição indireta documentada. O smoke pede o calendário, cuja view chama `contexto_calendario`, que usa `folha_manda` no modo padrão. A obra alterou `folha_manda` para reservar a lavratura parcial à rescisão. O predicado de oferta do feriado lê feriado e célula. Antes de chamar Chromium, o smoke já tinha conferido a oferta e as marcações. Lista de arquivos e hunks do diff exato contra a main [nao verificado]. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:633–639`, `app/colaboradores/views.py:2015–2020`, `app/colaboradores/services/calendario.py:698–722`, `app/colaboradores/services/calendario.py:900–908`, `app/relatorios/cartao_pela_celula.py:292`, `app/docs/RELATO.md:838–841`, `falhas.txt:8140–8144`.

**(b)** O caso passa um arquivo de respostas ao driver, habilitando `Fetch`, e deixa `urlRecarga` vazio. Nesse modo, a promessa não recebe `.catch()` e o `finally` encerra Chromium com a guarda `encerrando` falsa. O RELATO registra esse defeito na main, a cura pela OS6 c15 e uma falha anterior do mesmo teste seguida de execução isolada verde no mesmo SHA. Isso documenta a preexistência do defeito e a intermitência anterior, enquanto a exceção específica da c1w segue [nao verificado]. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:565–573`, `app/core/tests/smoke_feriado_chromium.js:10`, `app/core/tests/smoke_feriado_chromium.js:58–65`, `app/core/tests/smoke_feriado_chromium.js:108–110`, `app/core/tests/smoke_feriado_chromium.js:128–134`, `app/docs/RELATO.md:894–895`, `app/docs/RELATO.md:1128–1132`.

## 05/12 18:21 · sessao af5fbb8325e7 · COLHEITA-NUM-BASH · censo · origem=Code

RESUMO: achado 1 | proximo: incorporar o rito no item 6 de relato-e-pendentes | onde: .claude/skills/relato-e-pendentes/SKILL.md:28  
leis lidas: `CLAUDE.md:187`, `.claude/skills/relato-e-pendentes/SKILL.md:28`, `.claude/skills/codex-e-agentes/SKILL.md:59`, `.claude/skills/raias-e-pouso/SKILL.md:57`, `.claude/skills/fila-e-dossie/SKILL.md:22`.

leitores:

- O selo `test_claude_md_regras_preservadas.sh` lê o composto `CLAUDE.md` + skills e confere nomes e hashes de linhas. A lista de nomes cita `CODEX-FECHA-A-VOLTA-VIVA`, `COLHEITA-UM-COMANDO` e `SESSAO-NAO-BLOQUEIA-0303-0250`. `bin/tests/test_claude_md_regras_preservadas.sh:66`, `bin/tests/test_claude_md_regras_preservadas.sh:93`, `bin/tests/test_claude_md_regras_preservadas.sh:116`, `bin/tests/claude_md_regras.ref:35`, `bin/tests/claude_md_regras.ref:41`, `bin/tests/claude_md_regras.ref:168`.
- O selo `test_agente_no_modelo.sh` lê RAIAS 3 e compara a espera escrita com `ESPERA_UNICA`. O disjuntor aplica as travas de espera e polling ao comando Bash recebido. `bin/tests/test_agente_no_modelo.sh:337`, `bin/tests/test_agente_no_modelo.sh:360`, `bin/disjuntor.py:3285`, `bin/disjuntor.py:3354`.
- Os demais resultados de `COLHEITA` e `segundo plano` tratam da marca de rc, da coleta de outro log, de esperadores de deploy e do selo do placar. `bin/rc_sem_colher.py:424`, `bin/lavrar_abriu_nao_bateu.sh:6`, `bin/deploy_agendado.sh:6`, `bin/reverter_o122.sh:7`, `bin/tests/test_placar_conta_o_retido_do_lastro.sh:438`. A busca por `run_in_background` em `bin/` retornou zero linhas [nao verificado].

escritores:

- **COLHEITA-UM-COMANDO** manda reunir rc, trecho decisivo do `r.md`, log e `date` no mesmo Bash, com cabeçalhos entre as leituras. `.claude/skills/relato-e-pendentes/SKILL.md:28`.
- **CODEX-FECHA-A-VOLTA-VIVA** exige `RESUMO` na primeira linha, remete ao Bash único e reserva a leitura integral para achado, bloqueio, vermelho, decisão de lei, `!` ou pouso, além do pré-verificador e do opus final. `.claude/skills/codex-e-agentes/SKILL.md:59`.
- **SESSAO-NAO-BLOQUEIA** manda destacar deploy, ensaio da sombra, suite e push, gravar o rc em arquivo e deixar a colheita a cargo da espera única. `.claude/skills/raias-e-pouso/SKILL.md:58`.
- **RAIAS item 3** define quem acorda a espera e manda colher tudo o que chegou e preencher as vagas livres antes de esperar de novo. `CLAUDE.md:196`, `CLAUDE.md:205`. `CODEX-ASSUME` também cita a acordada para o preenchimento das vagas. `.claude/skills/fila-e-dossie/SKILL.md:22`.

DECISOES:

- **Fonte única: `COLHEITA-UM-COMANDO`, item 6 de `relato-e-pendentes`.** Incorporar ali o rito de cada acordada: um Bash com rc, `RESUMO`, `PROXIMO.md`, cauda do log e `date`, com o comando curto em primeiro plano. Usar a remissão ao item 6 em RAIAS 3 e fazer o “só” de CODEX-FECHA-A-VOLTA-VIVA qualificar a leitura do `r.md` na colheita comum. `.claude/skills/relato-e-pendentes/SKILL.md:28`, `CLAUDE.md:205`, `.claude/skills/codex-e-agentes/SKILL.md:59`, `.claude/skills/raias-e-pouso/SKILL.md:59`.
- **O selo prende as cinco linhas do item 6.** Os hashes das linhas 28 a 32 aparecem na referência, na ordem 283, 457, 658, 606 e 255. Uma reescrita avalizada exige atualizar a referência no mesmo commit. A checagem acusa hashes antigos ausentes. `bin/tests/claude_md_linhas.ref:283`, `bin/tests/claude_md_linhas.ref:457`, `bin/tests/claude_md_linhas.ref:658`, `bin/tests/claude_md_linhas.ref:606`, `bin/tests/claude_md_linhas.ref:255`, `bin/tests/test_claude_md_regras_preservadas.sh:116`, `bin/tests/test_claude_md_regras_preservadas.sh:125`.

perguntas de lei:

nenhuma. `CLAUDE.md:180`.

## 05/12 18:17 · sessao 1ec52f1c85bc · CRON-NAO-CABE-SOMBRA-87-MIN · construtor · origem=Code

RESUMO: vermelho | proximo: opus ajustar os minutos dos três pares da cópia e Code repetir os selos | onde: app/chamados/tests/test_contract_crons.py:309  
leis lidas: LEI-AKITA 1, 5 e 6 (`CLAUDE.md:11`, `:22`, `:24`), L-126 e WRAPPER-JA-2811-1840 (`app/docs/LEIS.md:147`), RED-CERTO (`.claude/skills/codex-e-agentes/SKILL.md:21`).

O B6 agora compara disparos de horário fixo nos dias em que ambos rodam, preservando o critério `início do próximo < fim do atual`. O selo da agenda fica **vermelho como esperado**, pelos três pares abaixo. `app/config/orcamento_cron.py:59`, `app/chamados/tests/test_contract_crons.py:291`.

| Dia | Primeiro cron | Segundo cron | Origem |
| --- | --- | --- | --- |
| Segunda 06:52 | `reconciliar_vinculo` (`app/config/crons.py:518`) | `detectar_vinculo_divergente` (`app/config/crons.py:631`) | Criada pelo diff |
| Segunda 07:53 | `escalonar_documentos_ausencia` (`app/config/crons.py:762`) | `vigiar_familia_ausencia` (`app/config/crons.py:786`) | Criada pelo diff |
| Domingo 07:18 | `auditar_invariantes_chamados` (`app/config/crons.py:571`) | `vigiar_motor_autoridade` (`app/config/crons.py:630`) | Já existia na `main` |

O [censo em r.md](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-173339/app/r.md:10) lista também os **16 pares renderizáveis na `main`**. A `sombra.sh` da `main` levanta `CronNaoCabe` antes de produzir um horário. Isolei essa entrada em memória para medir as demais. `main:app/config/crons.py:266`, `:350`.

A regressão falhou antes da cura e passou depois. O mutante que restaura `dow == '*'` deixou o B6 da agenda verde por engano e derrubou a regressão. O [log do RED pré-cura](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-173339/app/r.md:66) está em `r.md` porque o destino pedido fica fora das raízes graváveis e `logs/` é ignorado (`.gitignore:53`). Os [três mutantes](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-173339/app/r.md:49) estão descritos no relatório. [nao verificado]

No recorte local, **27 testes Python passaram**, e só o B6 da agenda falhou pelas colisões do censo. Os **6 testes de host passaram**. Nove métodos que dependem de Django ficaram [nao verificado], pois `django.core` e `django.test` estão indisponíveis no ambiente. A lista dos selos e os resultados por arquivo estão em [r.md](/home/ronald/wt-codex-cron-nao-cabe-sombra-87-min-173339/app/r.md:55). [nao verificado]

## 05/12 18:05 · sessao 18b230b7fc22 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · construtor · origem=Code

**Volta bloqueada.** Toquei temporariamente o selo geral antes de confirmar que ele é protegido pelo conteúdo. Restaurei o arquivo byte a byte ao HEAD. A regra do brief determina o descarte da volta nesse caso. [Registro em r.md](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-175035/app/r.md:40)

OBRA PARADA e FIM DA OBRA passaram a compartilhar uma única leitura de `pousos()`. O leitor reconhece a grafia `Pouso` dos dois commits citados. `cabecas()` segue consultando o BACKLOG para escolher o primeiro item aberto de cada raia. [Fonte compartilhada](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-175035/bin/rc_sem_colher.py:731) · [Cabeças das raias](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-175035/bin/rc_sem_colher.py:539) [nao verificado]

Na reprodução com o HEAD real da cópia, `SMOKE-CHROMIUM-ENCERRA-0` e `VAO-DA-JORNADA-JUIZ` saíram em **OBRA PARADA**, com `rc 3`. A retomada em produção fica [nao verificado]. O censo listou **46 obras** com pouso vigente e linha aberta no BACKLOG. [Reprodução](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-175035/app/r.md:12) · [Censo](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-175035/app/r.md:42) [nao verificado]

- `PYTHONDONTWRITEBYTECODE=1 bash bin/tests/test_rc_sem_colher_trava_vencida.sh` deu **rc 0** após a cura. Na base, `--sem-mutantes` deu **rc 1** com cinco vereditos errados. Restaurar a leitura de `_item_fechado()` em cada ramo reproduziu os erros. Restringir a caixa no filtro Git ou no leitor fez `Pouso` sumir, e tratar o revert como pouso ativo fez a parada indevida reaparecer. [RED e mutantes](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-175035/app/r.md:21)
- `PYTHONDONTWRITEBYTECODE=1 bash tests/test_rc_sem_colher.sh`, a partir de `bin/`, deu **rc 2, quatro falhas** no selo restaurado, com Git de fixture simulado e escrita de bytecode interceptada. As falhas vêm das expectativas e dos mutantes ligados à leitura antiga do BACKLOG. [Comando e diagnóstico](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-175035/app/r.md:34)

A mensagem de commit proposta está no fim do relatório. [Mensagem](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-175035/app/r.md:117) [nao verificado]

## 05/12 17:45 · sessao e4e6faae37d7 · UI-RESCISAO · leitura · origem=Code

RESUMO: achado 1 | proximo: registrar a medicao na fatia TRAVA VENCIDA | onde: bin/rc_sem_colher.py:466  
leis lidas: LEI-AKITA 8 e 9 (`CLAUDE.md:29`, `CLAUDE.md:31`), RAIAS E POUSO 3 (`CLAUDE.md:197`), ACORDA-SEM-LACO-0412-0700 (`app/docs/PROMPTS.md:3469`), TRAVA-VENCIDA-0512-1306 (`app/docs/PROMPTS.md:3537`).

**A condição suficiente foi `_item_fechado(CATRACA-SEM-LINHA) == False`.** O pouso foi registrado às 16:24, mas a coluna de estado da primeira linha da CATRACA no bloco OBRAS começa com `app/core/tests/test_medida_turno_do_par.py` e as colunas `[2]` e `[3]` não contêm `~~`. Isso derruba o ramo (a). O ramo (c) também falha, pois a trava contém `pouso da` e não cita uma volta. Na medição em memória com as funções reais, `paradas` devolveu `[]` com a UI admitida como viva, sem job, lease ou fim próprio, tanto com a pasta da CATRACA simulada como presente quanto como ausente. `app/docs/RELATO.md:45`, `app/docs/BACKLOG.md:2455`, `bin/hook_stop_fila1.py:65`, `bin/hook_stop_fila1.py:175`, `bin/rc_sem_colher.py:466`, `bin/rc_sem_colher.py:482`, `bin/rc_sem_colher.py:485`.

| Predicado | Valor para o caso |
|---|---|
| **Obra viva** | O nome `UI-RESCISAO` passa na regex e não tem prefixo excluído. A pasta `logs/UI-RESCISAO` precisa existir como diretório com mtime `>= agora − 86400 s`. O anexo traz o mtime do **arquivo**, `14:32:13`, então a admissão da pasta na foto fica [nao verificado]. `bin/rc_sem_colher.py:139`, `bin/rc_sem_colher.py:143`, `bin/rc_sem_colher.py:164`, `bin/rc_sem_colher.py:206`, `PROXIMO_ui_rescisao.md:4`. |
| **`ja` e trava** | `UI-RESCISAO in ja = False` na saída anexada, que lista duas outras obras em `RC SEM COLHER`. Se a UI entrou na foto, `_travada_por` devolve `pouso da CATRACA-SEM-LINHA`. `juiz_agora.txt:1`, `juiz_agora.txt:2`, `PROXIMO_ui_rescisao.md:2`, `bin/rc_sem_colher.py:438`, `bin/rc_sem_colher.py:459`, `bin/rc_sem_colher.py:735`. |
| **Job ou lease viva** | Job vivo exige um `argv` do `ps` que cite a pasta da obra sob a raiz, ou um caminho relativo com `cwd` nessa raiz. Lease viva exige obter `meta.lock`, ler um JSON de vaga com `obra == UI-RESCISAO` e encontrar o flock da vaga ocupado. Qualquer um corta antes de (a). Os dois valores em produção ficam [nao verificado]. `bin/rc_sem_colher.py:354`, `bin/rc_sem_colher.py:460`, `bin/rc_sem_colher.py:570`, `bin/rc_sem_colher.py:582`, `bin/codex_admissao.py:186`. |
| **(a) Pouso e (b) caminho** | `_POUSO_RE` casa, `ids = ['CATRACA-SEM-LINHA']`, `ob not in ids = True` e a linha existe. `_item_fechado = False`, então o `all(...)` falha antes de comparar o mtime. O ramo (b) percorre zero caminhos porque houve match de pouso. `bin/rc_sem_colher.py:462`, `bin/rc_sem_colher.py:466`, `bin/rc_sem_colher.py:470`, `bin/rc_sem_colher.py:523`, `app/docs/BACKLOG.md:2455`. |
| **FIM DA OBRA** | `_fim_no_proximo(UI-RESCISAO) = None`, pois o estado começa com `RED-CERTO`. O outro candidato a fim próprio vem do evento mais novo de `POUSO` ou `RE-POUSO` no `HEAD`, descartado se o evento mais novo for um revert. Esse evento da UI fica [nao verificado]. O corte em (c) exige `mtime(PROXIMO da UI) <= fim[UI-RESCISAO]`. O fim da CATRACA pertence a outro ID, mesmo com o `PROXIMO` dela declarado `POUSADA` às 16:52. `PROXIMO_ui_rescisao.md:1`, `bin/rc_sem_colher.py:306`, `bin/rc_sem_colher.py:320`, `bin/rc_sem_colher.py:337`, `bin/rc_sem_colher.py:349`, `bin/rc_sem_colher.py:477`, `app/docs/RELATO.md:39`. |
| **(c) Trava vencida** | Se passar pelo corte de fim próprio, a única citação é `(CATRACA-SEM-LINHA, None)`. Pasta ausente pula a citação. Pasta presente dá `vencida = False` porque `not pouso = False`. Com `volta = None`, a busca de volta posterior também fica desativada. Nenhuma linha é acrescentada. `PROXIMO_ui_rescisao.md:2`, `bin/rc_sem_colher.py:479`, `bin/rc_sem_colher.py:482`, `bin/rc_sem_colher.py:485`, `bin/rc_sem_colher.py:495`. |

A saída anexada confirma a omissão nessa chamada. O `rc=3` é explicado pelas duas linhas `RC SEM COLHER`. A presença de filtros adicionais em produção e o estado de cada chamada entre 16:24 e 17:42 ficam [nao verificado]. `juiz_agora.txt:1`, `juiz_agora.txt:2`, `juiz_agora.txt:3`, `bin/rc_sem_colher.py:739`, `bin/rc_sem_colher.py:749`, `bin/rc_sem_colher.py:757`.

**Outras obras hoje.** O mesmo critério omite uma obra que passe pelos filtros iniciais, tenha `pouso da <ID>` como trava, encontre ao menos um alvo sem linha reconhecida como fechada no bloco OBRAS e não tenha nenhuma citação de volta comprovadamente superada. Isso se aplica mesmo quando o pouso do alvo consta no RELATO. Quais outras obras cumprem esse critério hoje fica [nao verificado]. `bin/rc_sem_colher.py:458`, `bin/rc_sem_colher.py:462`, `bin/rc_sem_colher.py:477`, `bin/rc_sem_colher.py:485`.

## 05/12 17:40 · sessao 6140e8d56440 · RAZAO-DA-SOBRA · construtor · origem=Code

A triagem atribuiu **10 das 11 falhas à obra**. A c31 corrige oito em fixtures e selos. As outras duas somem com a regeração de `ARQUITETURA.mmd` e `MAPA.md`, como conferido em memória com o resolvedor de rotas substituído. A falha `Chromium encerrou (0)` já estava registrada na base e ficou fora da cura. [Tabela das 11 falhas](/home/ronald/wt-codex-razao-da-sobra-173020/app/r.md:8)

Passaram **87 testes sem banco** e o teste isolado de restauração. Os mutantes em memória omitiram o comparador do gravado, removeram a passagem de `pautas_dp` na VOLTA e forçaram um `UPDATE` para uma linha ausente. Os três produziram os vermelhos esperados. [Evidência dos testes e mutantes](/home/ronald/wt-codex-razao-da-sobra-173020/app/r.md:38) [nao verificado]

Os controles da pista são retirar o vínculo do remetente de TI, suprimir o callback serializado e voltar a contar as pautas antes do recálculo. A execução desses controles, a regeração oficial e a suíte inteira da c31 estão **[nao verificado]**. [Controles da pista](/home/ronald/wt-codex-razao-da-sobra-173020/app/r.md:42) [nao verificado]

A mensagem para o commit está em [msg_c31.txt](/home/ronald/wt-codex-razao-da-sobra-173020/app/msg_c31.txt:1). [nao verificado]

## 05/12 17:35 · sessao 0019ce367cfa · OS6-BOTAO-DO-DIA · construtor · origem=Code

RESUMO: verde | proximo: Code roda o recorte pendente com Django e Node.js e encaminha ao opus verificador | onde: app/core/tests/test_medida_turno_do_par.py:258
leis lidas: LEI-AKITA (CLAUDE.md:8), zonas invioláveis (CLAUDE.md:118), cláusula pétrea (CLAUDE.md:239), L-126 (app/docs/LEIS.md:147), RED-CERTO (app/docs/PROMPTS.md:3225), CODEX-FAZ-TUDO (app/docs/PROMPTS.md:3258), WRAPPER-JA (app/docs/PROMPTS.md:3265).

Resolvi o conflito e gerei `CONTAGENS_REGISTRADAS` chamando `m.censo(_app())` e `_ocorrencias` do próprio selo. A medição deu **9 pares e 9 ocorrências** de pareadores e **74 pares e 134 ocorrências** de derivações de dia. O selo mediu A1=6, A2=15, B1=71, B2=192 e três sítios nomeados. Nenhum par contado era novo ou superou ambos os lados. A varredura de `app/` e `bin/` encontrou zero marcadores de conflito. `app/core/medida_turno_do_par.py:447`, `app/core/tests/test_medida_turno_do_par.py:21`, `app/core/tests/test_medida_turno_do_par.py:258`, `app/core/tests/test_medida_turno_do_par.py:576`.

As seis diferenças abaixo explicam as 134 ocorrências medidas frente às 120 do lado da obra. Cada valor medido coincide com o da main.

| Sítio B1 | Obra | Main e c18 | Registro |
|---|---:|---:|---|
| `autoridade_do_periodo` | 2 | 4 | `app/core/tests/test_medida_turno_do_par.py:325` |
| `_so_a_data` | 1 | 2 | `app/core/tests/test_medida_turno_do_par.py:326` |
| `recalcular_fechamento_mes` | 8 | 14 | `app/core/tests/test_medida_turno_do_par.py:328` |
| `diff_extrato_parcial.Command._antes` | 6 | 7 | `app/core/tests/test_medida_turno_do_par.py:339` |
| `diff_extrato_parcial.Command.handle` | 3 | 6 | `app/core/tests/test_medida_turno_do_par.py:340` |
| `extrato_parcial` | 2 | 3 | `app/core/tests/test_medida_turno_do_par.py:341` |

**Testes locais** [nao verificado]

- **Catraca**. Os 43 testes passaram pelo roteiro em memória documentado no selo. Repeti cinco verificações no arquivo final. O mutante que deduplica ocorrências na mesma linha fez falhar a comparação do registro e os dois subcasos de chamadas B1 na mesma linha. `app/core/tests/test_medida_turno_do_par.py:35`, `app/core/tests/test_medida_turno_do_par.py:590`, `app/core/tests/test_medida_turno_do_par.py:611`, `app/core/medida_turno_do_par.py:228`.
- **Folha**. Os sete módulos `test_os6_*.py` registraram `Ran 108` e `OK (skipped=4)`. Três skips vieram da falta de Node.js e um da falta do renderizador Django. `app/folha/tests/test_os6_botao_do_dia_c6.py:262`, `app/folha/tests/test_os6_botao_do_dia_c6.py:345`.
- **Cartão c17 e grade F1-a**. `nao rodei` as suítes completas porque `django.template` está indisponível. Rodei isoladamente o RED do Resolver dia, substituindo em memória a inicialização do renderizador que esse teste não usa. Passou na c18 e falhou por publicar `acao='validar_hora'` sob pendência administrativa com cada mutante: retirar a pendência da guarda compartilhada ou retirar a consulta à guarda no Resolver dia. `app/chamados/tests/test_botao_do_dia_c17.py:5`, `app/ponto/tests/test_resolver_f1a_grade.py:23`, `app/ponto/tests/test_resolver_f1a_grade.py:167`, `app/chamados/services/fio.py:381`, `app/colaboradores/services/calendario.py:129`.

**RED-CERTO da c17**. O anexo fornecido registra cinco falhas na base e zero na c17. Restaurar a lista própria do cartão derrubou quatro subcasos. Ignorar a pendência administrativa na guarda derrubou três casos. Liberar `invalida` derrubou os dois subcasos de resposta inválida. Omitir a guarda no Resolver dia derrubou seu RED. A renderização do cartão na c18 fica [nao verificado]. `placar.txt:1`, `placar.txt:7`, `placar.txt:8`, `placar.txt:13`, `placar.txt:17`, `placar.txt:20`.

Mensagem de commit em [app/msg_c18.txt:1](/home/ronald/wt-codex-os6-botao-do-dia-172557/app/msg_c18.txt:1). Este texto é o conteúdo do `r.md` para captura pelo wrapper. `bin/codex_pergunta.sh:1078`, `bin/codex_pergunta.sh:1097`.

## 05/12 17:32 · sessao dbda28816659 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

Entreguei a c22. Na frota sem recálculo, o evento agora leva a folga reescrita ao cartório antes de o reconciliador ler a lavra. Na edição humana, reescrevi o teste para exigir que `trabalhou/admin` prevaleça e o chamado siga em análise. [reconciliador.py:1585](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-172100/app/chamados/reconciliador.py:1585) · [test_e2_celula_regenerada_reavalia.py:309](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-172100/app/chamados/tests/test_e2_celula_regenerada_reavalia.py:309) [nao verificado]

Os dois ramos do cartório passam pelo mesmo carregador. O censo AST passou de 2 para 3 chamadas explícitas, com 3 entradas na lista nominal. A contagem legada lê `qs_na_fila`, e a função passada ao recorte captura `vivos` na iteração, corrigindo a origem do B023. [cartorio.py:1225](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-172100/app/ponto/services/cartorio.py:1225) · [cartorio.py:1607](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-172100/app/ponto/services/cartorio.py:1607) · [cartorio.py:2202](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-172100/app/ponto/services/cartorio.py:2202) [nao verificado]

**Verificação local.** Passaram 90 testes sem banco e 22 checagens AST. Os três mutantes falharam por asserção ao retirar, respectivamente, a entrega ao cartório, o carregador de cadastro e a leitura da fila. [mut_c22.json:1](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-172100/app/mut_c22.json:1) [nao verificado]

A suíte Django e o Ruff ficam **[nao verificado]** neste host. As duas falhas de diagrama ficam com a sessão. A certificação cabe ao Code e ao Opus final. [manage.py:11](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-172100/app/manage.py:11) · [test_contract_esmeril.py:22](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-172100/app/core/tests/test_contract_esmeril.py:22) · [test_selo_diagrama_do_codigo.py:46](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-172100/app/core/tests/test_selo_diagrama_do_codigo.py:46) [nao verificado]

[Relato da volta](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-172100/app/r.md) · [msg_c22.txt](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-172100/app/msg_c22.txt:1)

_10722 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
