# CODEX-ESTADO

> Ultima resposta processada: **16/12/2026 20:34** · publicado em **16/12/2026 20:35** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 16/12 20:34 · sessao 8bd8aa242329 · PARALELO-1612-2024 · verificador · origem=Code

RESUMO: vermelho | proximo: explicitar o Resolver avulso e registrar as quatro linhas medidas | onde: app/docs/BACKLOG.md:3319

**1. Disputa de arquivos.** Cruzei os sete arquivos do censo, testes inclusive, com os 60 caminhos da PAR e os caminhos nomeados da O10-D. A interseção é zero nas duas comparações, contando `app/ponto/models.py` e `app/core/portas.py` entre os acréscimos da j3. A lista nominal dos testes adicionais da j3 está [nao verificado]. Pela regra de raias, consultar `views.py`, `models.py` ou `portas/celula.py` é compatível com a construção em paralelo. O critério é o arquivo que a fatia vai alterar. `x_arquivos_das_vizinhas.txt:28`, `x_arquivos_das_vizinhas.txt:89`, `.claude/skills/raias-e-pouso/SKILL.md:36`

**2. Aviso ao admin.** As duas portas comportam o aviso sem editar `app/ponto/views.py` se a fatia 1 disser **Resolver dia → Justificado, avulso**, mais **confirmação do Haiku**. Na cópia, os dois retornos ainda trazem apenas a confirmação atual. RED, verde e exibição executada estão [nao verificado]. `app/ponto/services/veredito_celula.py:535`, `app/core/views_ia.py:1005`

- **Resolver avulso.** A view junta `r['acoes']` em `oks[0]`, incorpora o texto à mensagem de sucesso e o entrega a `resposta_acao`. O lote **Justificados** usa `len(oks)` e só acrescenta detalhes das recusas. Com duas ou mais datas, anexar o aviso a `acoes` deixa o aviso invisível ao admin. O encaixe é levar **Justificados em lote** à fatia 2 junto das demais mudanças em `views.py`. `app/templates/ponto/partials/_veredito_dia.html:52`, `app/templates/ponto/partials/_veredito_lote_barra.html:13`, `app/ponto/views.py:3657`, `app/ponto/views.py:3670`, `app/ponto/views.py:3679`, `app/core/respostas.py:159`
- **Chamado e trilha.** O fecho usa `acoes` para montar o texto gravado no chamado. A auditoria usa a lista na descrição e em `valor_depois`. Para o `Justificado` bem-sucedido, monte uma **nova lista para o retorno** depois do fecho e da chamada de auditoria, com o aviso calculado sobre a ausência devolvida pelo ato. `app/ponto/services/veredito_celula.py:505`, `app/ponto/services/veredito_celula.py:243`, `app/ponto/services/veredito_celula.py:524`, `app/ponto/services/veredito_celula.py:532`, `app/ponto/services/veredito_celula.py:535`
- **Haiku e vigia.** O Haiku recebe a ausência já aprovada. Acrescente o aviso só ao JSON `resposta`, que a tela exibe. A trilha do intake lê `motivo`, que continua `escrita_aplicada`. A consulta comum lê o efeito vigente `ABONA` e usa `dias_da_ausencia` e `batidas_do_dia_turno`. O vigia usa as mesmas datas nas aprovadas, por período e `registrado_por`, na pauta semanal do DP. A frase deve preservar a regra do cálculo: as horas trabalhadas contam e o abono cobre só o previsto descoberto. `app/ponto/services/checar_ausencia.py:43`, `app/core/views_ia.py:889`, `app/core/views_ia.py:997`, `app/core/views_ia.py:1003`, `app/templates/core/_copiloto.html:187`, `app/ponto/models.py:854`, `app/ponto/turnos.py:2931`, `app/ponto/turnos.py:3425`, `app/ponto/services/vigia_ausencia.py:238`, `app/ponto/services/dia_pago.py:410`

**3. Item 2.** A leitura anexada sustenta **um fechamento no recorte medido e três encaminhamentos ao DP**. O pronto do aval literal exige uma linha por item no BACKLOG. As quatro linhas da cópia ainda estão em `FILA`, sem os números da sonda. A regra também pede registrar a saída simples no RELATO. Dinheiro errado já exportado está [nao verificado] nos quatro itens. `x_aval.txt:1`, `x_aval_v2.txt:6`, `app/docs/BACKLOG.md:3319`, `app/docs/BACKLOG.md:3320`, `app/docs/BACKLOG.md:3321`, `app/docs/BACKLOG.md:3322`, `CLAUDE.md:235`, `CLAUDE.md:238`

| Item | Linha para registro |
|---|---|
| AUSENCIA-REJEITA-COM-IRMA-APROVADA | **Fecha no recorte medido.** 0 intervalos, 0 colaboradores e 0 dias nos dois cruzamentos, aprovada + aberta e aprovada + rejeitada. A porta rejeita só as abertas. Tentativas históricas [nao verificado]. `x_leitura_dos_4_itens.md:7`, `app/ponto/views.py:2947`, `app/ponto/services/ausencia.py:1030` |
| AUSENCIA-PECA-NA-RAIZ | **Lista ao DP.** Fila atual: 0 intervalos, 0 colaboradores e 0 dias. Em qualquer estado: 2 intervalos, 2 colaboradores e 4 dias. Cobrança indevida no histórico [nao verificado]. `x_leitura_dos_4_itens.md:11`, `app/ponto/views.py:2216`, `app/ponto/services/ausencia.py:1358` |
| AUSENCIA-REENVIO-ANEXO-NO-FATO-CERTO | **Lista ao DP.** 53 anexos em 40 colaboradores. Edição próxima em 3, 5, 6 e 9 IDs nas janelas de 1, 10, 60 e 1.440 minutos, respectivamente. Edição entre os dois passos do mesmo reenvio, anexo indevido e colaboradores e dias afetados [nao verificado]. `x_leitura_dos_4_itens.md:15`, `app/api/views.py:1805`, `app/ponto/services/ausencia.py:1159` |
| ABANDONO-FRONTEIRA-DO-APPLY | **Lista ao DP.** 152 linhas em 9 colaboradores e 52 datas de criação. Leitura do laço em 21,7 s, com 543 varridos e 259 candidatos. Duração do `--apply`, espera efetiva do TXT e dias afetados [nao verificado]. `x_leitura_dos_4_itens.md:19`, `app/ponto/management/commands/marcar_abandono_provisorio.py:22`, `app/folha/export.py:599` |

## CENSO FECHADO

O censo fixa o recorte proposto, com o teste do Resolver na entrada HTTP, o da confirmação no Haiku e o da pauta no vigia. O diff do construtor está [nao verificado]. `app/ponto/tests/test_veredito_view.py:44`, `app/core/tests/test_haiku_cirurgico.py:93`, `app/ponto/tests/test_a6_vigia_familia_ausencia.py:178`

leitores:

- app/ponto/services/veredito_celula.py:535
- app/ponto/views.py:3657
- app/core/respostas.py:159
- app/core/views_ia.py:1005
- app/templates/core/_copiloto.html:187
- app/ponto/models.py:815
- app/ponto/models.py:854
- app/ponto/catalogo/ausencias.py:293
- app/ponto/turnos.py:2931
- app/ponto/turnos.py:3001
- app/ponto/turnos.py:3425
- app/ponto/services/vigia_ausencia.py:50
- app/ponto/services/vigia_ausencia.py:238
- app/ponto/management/commands/vigiar_familia_ausencia.py:24
- app/api/views_mensageria.py:1422
- app/api/views_mensageria.py:2219

escritores:

- app/ponto/services/veredito_celula.py:505
- app/ponto/services/veredito_celula.py:524
- app/ponto/services/veredito_celula.py:532
- app/ponto/services/checar_ausencia.py:46
- app/core/views_ia.py:1003
- app/ponto/models.py:882
- app/ponto/services/ausencia.py:666
- app/ponto/services/ausencia.py:776
- app/ponto/services/ausencia.py:1132
- app/ponto/services/ausencia.py:1940
- app/ponto/services/ausencia.py:1946
- app/ponto/registro_batida.py:223
- app/ponto/registro_batida.py:365
- app/ponto/registro_batida.py:402
- app/ponto/registro_batida.py:409
- app/chamados/services/nota.py:103
- app/ponto/portas/celula.py:1203
- app/core/observ.py:152
- app/pautas/semanal.py:276
- app/pautas/services.py:203

arquivos:

- app/ponto/services/ausencia.py:320
- app/ponto/services/veredito_celula.py:535
- app/core/views_ia.py:1005
- app/ponto/services/vigia_ausencia.py:50
- app/ponto/tests/test_veredito_view.py:44
- app/core/tests/test_haiku_cirurgico.py:93
- app/ponto/tests/test_a6_vigia_familia_ausencia.py:178

## 16/12 20:29 · sessao b3e70c12c652 · PARALELO-1612-2024 · verificador · origem=Code

RESUMO: vermelho | proximo: recortar o aviso fora de views.py e registrar o item 2 como medição pendente | onde: .claude/skills/raias-e-pouso/SKILL.md:36

## 1. Construção em paralelo

**O dossiê inteiro disputa arquivo com a PAR.** O diff fornecido mexe em `aprovar_colaborador`, e o aviso mexeria em outras funções de `app/ponto/views.py`. RAIAS 1 usa **arquivo em comum** como critério para construção simultânea. A L-107 rege o merge e o deploy. Deixar o pouso para depois da PAR resolve a ordem de publicação. Para construir agora, o diff precisa sair de `views.py`. `x_aval.txt:1`, `app/ponto/views.py:1539`, `app/ponto/views.py:2638`, `.claude/skills/raias-e-pouso/SKILL.md:36`, `app/docs/LEIS.md:135`

**Menor recorte com aviso visível ao DP já na cópia:** uma consulta informativa em `services/ausencia.py` e uma saída na confirmação de lançamento já existente no Haiku. Essa porta usa a mesma criação aprovada da tela e aceita um intervalo. É uma escolha de recorte para o brief. O botão **Lançar ausência** e as demais saídas de `views.py` entram depois da PAR. O trabalho de triagem automática do Haiku tem linha própria de só registro. `app/core/views_ia.py:983`, `app/core/views_ia.py:997`, `app/ponto/services/checar_ausencia.py:43`, `app/ponto/views.py:2694`, `app/docs/BACKLOG.md:2890`

O recorte abaixo fica fora dos arquivos fornecidos para PAR e O10-D j2. O RELATO localiza a junção da O10-D em `portas/celula.py` e registra a pendência de ordem de trava. A lista final de arquivos da j3 está [nao verificado]. `app/docs/RELATO.md:5809`, `app/docs/RELATO.md:5814`

## 2. Trava e vez de pouso [nao verificado]

**A trava da LOST caiu.** O anexo registra `1b3b1f618` em 14/12 às 23:17:06 com retorno `0`. O RELATO identifica esse merge como LOST-UPDATE-AUSENCIA e registra `health 200` e zero migrations pendentes. O merge `d0c687aea` é o da DP-LOTE. A espera que ficou escrita no BACKLOG do aviso está vencida. `app/docs/RELATO.md:5759`, `app/docs/RELATO.md:5761`, `app/docs/BACKLOG.md:2891`

**A vez “depois do pouso da ACORDA fatia 2” também já passou.** O RELATO identifica a queda dessa trava no pouso das 14:56, merge `01987fb8b`. A obra posterior `ACORDA-FATIA2-0612` também consta como pousada, em `4f68724a8`. Pode-se atualizar o brief e retirar as duas esperas vencidas, respeitada a prioridade da PAR. `app/docs/RELATO.md:7486`, `app/docs/RELATO.md:7509`, `app/docs/RELATO.md:1232`, `app/docs/RELATO.md:8`

## 3. Dossiê de 13/12 na cópia atual

**A regra do aviso confere.** A frase antiga ainda aparece na própria linha do BACKLOG, ao lado da correção. A opção simples é trocar o literal antigo pelo texto aprovado para o brief: “Atenção: há batidas de ponto apuráveis no período ({datas}). As horas trabalhadas continuam no cálculo. O abono cobre apenas a parte da jornada prevista que essas horas não cobrem.” A instrução de avisar sem travar está na linha da obra. O efeito no cálculo vem do B-B21. `app/docs/BACKLOG.md:2891`, `app/docs/PROMPTS.md:1370`, `app/ponto/services/dia_pago.py:410`, `app/ponto/services/dia_pago.py:428`

O RELATO registra **14 colaboradores, 14 dias e 21 lançamentos** para o aviso. Distribuição por porta, autor ou estado e efeito financeiro exportado estão [nao verificado]. O hash informado da cópia está [nao verificado] porque o diretório não expõe metadados Git. `app/docs/RELATO.md:4118`

| Sítio da seção 5 | Âncora atual |
|---|---|
| Efeito, férias, dias da ausência e batidas do turno | `app/ponto/catalogo/ausencias.py:95`, `app/ponto/catalogo/ausencias.py:293`, `app/ponto/models.py:854`, `app/ponto/services/ausencia.py:383`, `app/ponto/turnos.py:2931`, `app/ponto/turnos.py:3425` |
| Origem da criação, reabertura e edição de tipo ou faixa | `app/ponto/services/ausencia.py:320`, `app/ponto/services/ausencia.py:454`, `app/ponto/services/ausencia.py:666`, `app/ponto/services/ausencia.py:727`, `app/ponto/services/ausencia.py:776`, `app/ponto/services/ausencia.py:1454`, `app/ponto/services/ausencia.py:1484`, `app/ponto/services/ausencia.py:1515` |
| Origem da aprovação e da edição de período | `app/ponto/services/ausencia.py:1083`, `app/ponto/services/ausencia.py:1091`, `app/ponto/services/ausencia.py:1195`, `app/ponto/services/ausencia.py:1263`, `app/ponto/services/ausencia.py:1287` |
| Tela DP e respostas de criação, lote, aprovação individual, reabertura e edições | `app/ponto/views.py:2638`, `app/ponto/views.py:2694`, `app/ponto/views.py:2471`, `app/ponto/views.py:2485`, `app/templates/ponto/ausencias.html:316`, `app/ponto/views.py:2877`, `app/ponto/views.py:2902`, `app/ponto/views.py:2822`, `app/ponto/views.py:2831`, `app/ponto/views.py:2921`, `app/ponto/views.py:2924`, `app/ponto/views.py:3054`, `app/ponto/views.py:3076`, `app/core/respostas.py:143` |
| Resolver dia, PWA, API e Haiku | `app/ponto/services/veredito_celula.py:505`, `app/ponto/services/veredito_celula.py:535`, `app/ponto/views.py:3672`, `app/ponto/views.py:3679`, `app/ponto/views.py:2773`, `app/ponto/views.py:2794`, `app/api/views.py:1777`, `app/api/views.py:1809`, `app/api/views.py:1810`, `app/api/views.py:1814`, `app/core/views_ia.py:997`, `app/core/views_ia.py:1005` |
| Commands de correção e disputa | `app/ponto/services/ausencia.py:1929`, `app/ponto/management/commands/curar_ausencia_sem_fim.py:50`, `app/ponto/management/commands/curar_ausencia_sem_fim.py:67`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:171`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:277`, `app/chamados/services/materializacao.py:1082`, `app/chamados/services/materializacao.py:1105` |
| Vigia, autor e pauta semanal | `app/ponto/models.py:815`, `app/ponto/services/vigia_ausencia.py:50`, `app/ponto/services/vigia_ausencia.py:227`, `app/ponto/services/vigia_ausencia.py:238`, `app/config/crons.py:790`, `app/docs/BACKLOG.md:2890`, `app/docs/BACKLOG.md:2891` |
| Cruzamentos anotados no dossiê | LOST `app/docs/BACKLOG.md:2665`, LOTE7 `app/docs/BACKLOG.md:906`, RECUSA `app/docs/BACKLOG.md:825`, HAIKU `app/docs/BACKLOG.md:2890` |

**O que a LOST mudou no desenho.** A criação normal toma as travas dos donos antes de procurar o mesmo fato e escrever. Edição e decisão relêem a linha sob trava e gravam os campos do ato. Na aprovação individual, o intervalo passa por um único `atomic`, e a resposta de sucesso vem após a saída dele. O aviso deve ler a **linha devolvida pelo ato bem-sucedido**, com o tipo e o intervalo efetivos. Na aprovação em grupo, deve juntar só as datas das linhas efetivamente aprovadas quando essa porta entrar. O reenvio idempotente da API conserva `ja_recebido` e o mesmo ID. `app/ponto/services/ausencia.py:75`, `app/ponto/services/ausencia.py:88`, `app/ponto/services/ausencia.py:437`, `app/ponto/services/ausencia.py:480`, `app/ponto/services/ausencia.py:776`, `app/ponto/services/ausencia.py:1132`, `app/ponto/services/ausencia.py:1207`, `app/ponto/views.py:2858`, `app/ponto/views.py:2877`, `app/ponto/views.py:2902`, `app/api/views.py:1805`

**Primeira fatia proposta:** confirmação do lançamento aprovado no Haiku e leitura do **mesmo resultado** pelo vigia semanal, só para aprovadas, por período e `registrado_por`. O sentinela entra porque o quinto caso, como escrito, exige igualdade entre as datas do aviso e as do vigia. Se o pronto for reduzido ao aviso no retorno, a opção mais simples é levar a asserção do vigia inteira para a fatia seguinte. Para os cinco casos literais, basta o canal semanal existente. `app/core/views_ia.py:997`, `app/ponto/models.py:815`, `app/ponto/services/vigia_ausencia.py:238`, `app/docs/BACKLOG.md:2891`, `x_dossie.md: seção 6`

RED e verde na mesma porta, com efeito vigente `ABONA`, `dias_da_ausencia` e `batidas_do_dia_turno`. O lançamento tem sucesso nos cinco casos. `app/ponto/models.py:854`, `app/ponto/turnos.py:2931`, `app/ponto/turnos.py:3425`, `app/docs/BACKLOG.md:2891`

1. Uma batida apurável, inclusive pendente de validação → aviso com a data do turno. `app/ponto/turnos.py:3004`, `app/ponto/turnos.py:3444`
2. Dia sem batida → sucesso sem aviso. `app/ponto/turnos.py:3444`
3. Só retratadas → sucesso sem aviso. Uma marca apurável remanescente acende o aviso. `app/ponto/turnos.py:3023`, `app/ponto/tests/test_selo_f4_universo_do_dia.py:68`
4. Entrada às 19h em D e saída às 7h em D+1 → aviso só para D. `app/ponto/tests/test_selo_f4_universo_do_dia.py:77`
5. D a D+2, com marcas em D e D+2 → um aviso com essas duas datas, e o vigia encontra as mesmas datas na aprovada. `app/ponto/turnos.py:2931`, `app/ponto/turnos.py:3444`, `app/ponto/services/vigia_ausencia.py:238`, `app/docs/BACKLOG.md:2891`

## 4. ENTRADA-DE-OBRA

**Uma leitura única para quatro itens cabe.** Cada item precisa de três respostas próprias: **já faz?**, **quantos colaboradores e dias são afetados, com dinheiro errado já exportado?**, **cabe aviso ou cadastro na origem?** Abaixo de 10 colaboradores e sem dinheiro errado já exportado, a saída é cadastro ou lista ao DP. A saída simples vai ao **RELATO e ao BACKLOG**. Se passar nas três, o laudo pode indicar **candidata a obra**. A abertura fica para outro aval, pois este proíbe obra nova. `CLAUDE.md:233`, `CLAUDE.md:235`, `CLAUDE.md:237`, `x_aval.txt:1`

| Item | O que a cópia permite conferir | Medida que falta |
|---|---|---|
| Rejeita com irmã aprovada | A rejeição percorre as irmãs abertas. A aprovada fica fora do conjunto. `app/ponto/views.py:2947`, `app/ponto/views.py:2950` | Intervalos, colaboradores, dias e dinheiro errado já exportado [nao verificado]. `app/docs/BACKLOG.md:3319` |
| Peça na raiz | A tela serve a peça da raiz. O rejulgador e a reabertura consultam o documento da própria linha, e a fila consulta status e prazo da linha. `app/ponto/views.py:2216`, `app/ponto/services/ausencia.py:804`, `app/ponto/services/ausencia.py:1358`, `app/ponto/services/ausencia.py:1499` | Irmãs aguardando com peça na raiz, colaboradores, dias e efeito exportado [nao verificado]. `app/docs/BACKLOG.md:3320` |
| Reenvio no fato certo | Há identificação do mesmo fato na criação. O anexo posterior passa pela instância e confere a abertura sob trava, sem comparar o tipo e a data originais do envio. `app/ponto/services/ausencia.py:478`, `app/ponto/services/ausencia.py:1159`, `app/api/views.py:3096` | Reenvios com edição entre as etapas, colaboradores, dias e efeito exportado [nao verificado]. `app/docs/BACKLOG.md:3321` |
| Fronteira do apply de abandono | A transação envolve o `handle` inteiro e o laço de colaboradores. Mudar a unidade de rollback foi deixado para decisão explícita. `app/ponto/management/commands/marcar_abandono_provisorio.py:22`, `app/ponto/management/commands/marcar_abandono_provisorio.py:43`, `app/docs/BACKLOG.md:3322` | Duração, espera do TXT, colaboradores, dias e efeito exportado [nao verificado]. `app/docs/BACKLOG.md:3322` |

**Correção mais simples para o item 2:** nesta rodada, entregar a leitura estática e marcar as quatro medições como `[nao verificado]`. Os números fornecidos medem o aviso de abono. O pronto com quatro números exige as quatro sondas de leitura e seus resultados raspados. A existência dos `PROXIMO.md` dos quatro itens está [nao verificado]. `app/docs/RELATO.md:4118`, `app/docs/BACKLOG.md:3319`, `app/docs/BACKLOG.md:3322`, `CLAUDE.md:234`

## CENSO FECHADO

leitores:

- app/core/views_ia.py:1005
- app/ponto/models.py:854
- app/ponto/catalogo/ausencias.py:293
- app/ponto/turnos.py:2931
- app/ponto/turnos.py:3001
- app/ponto/turnos.py:3425
- app/ponto/services/vigia_ausencia.py:50
- app/ponto/services/vigia_ausencia.py:238
- app/ponto/management/commands/vigiar_familia_ausencia.py:24
- app/api/views_mensageria.py:1422
- app/api/views_mensageria.py:2219

escritores:

- app/ponto/services/checar_ausencia.py:46
- app/ponto/services/ausencia.py:666
- app/ponto/services/ausencia.py:776
- app/ponto/services/ausencia.py:1132
- app/ponto/services/ausencia.py:1940
- app/ponto/services/ausencia.py:1946
- app/ponto/registro_batida.py:171
- app/ponto/registro_batida.py:365
- app/ponto/registro_batida.py:383
- app/ponto/registro_batida.py:402
- app/ponto/registro_batida.py:477
- app/pautas/semanal.py:276
- app/pautas/services.py:203

arquivos:

- app/ponto/services/ausencia.py:454
- app/core/views_ia.py:1005
- app/ponto/services/vigia_ausencia.py:50
- app/core/tests/test_haiku_cirurgico.py:93
- app/ponto/tests/test_a6_vigia_familia_ausencia.py:124

## 16/12 20:27 · sessao 72555908f616 · ACORDA-NA-PORTA-USO · leitura · origem=Code

RESUMO: vermelho | proximo: puxar a cura do executor em fatia da SELOS-DE-HOST-VERMELHOS-NO-MAIN | onde: bin/suite_impacto_host.sh:55

**Dono.** A LEI-AKITA 6 manda tratar o bloqueio agora. A origem é a bateria de host, e o desenho já registrado para a **SELOS-DE-HOST-VERMELHOS-NO-MAIN** manda provar máquina viva na raiz viva e árvore candidata na jaula, com um executor. Recomendo reabrir essa obra em fatia própria. A ACORDA depende da cura e seu recorte excluiu mexer no executor. O aval geral venceu em 15/12 às 07:15. O 0612-2210 cobre dois testes nominais e o aval do B3 cobria uma árvore específica. [CLAUDE.md:24] [app/docs/RELATO.md:17] [app/docs/RELATO.md:5552] [app/docs/BACKLOG.md:3323] [app/docs/PROMPTS.md:3613] [app/docs/PROMPTS.md:3614] [app/docs/PROMPTS.md:3905] [nao verificado]

**Cura mínima.** Recomendo **(c)**. No próprio `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh`, explicitar os modos mundo e árvore, mantendo o juiz `_proibidos` compartilhado com o caso 4 e a execução direta completa. Em `bin/suite_impacto_host.sh`, o portão roda o caso 1 da **main confiável** fora da jaula, roda os casos 2–4 da candidata dentro e fecha com os dois resultados. Consulta falha ou vazia segue `NAO MEDIDO` e bloqueia. O portão conserva o rc fora da jaula, o glob continua inteiro e a candidata fica sem Docker. **(a)** preserva a medição, mas transportar o dado é dispensável. **(b)** exige ligar o selo às portas que o devem rodar, pois o pre-push atual só chama selos nominais. A cura proposta fica **fora da pétrea**. Incluir a medida no `bin/pre-push.sh` entraria na pétrea. [bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:30] [bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:38] [bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:89] [bin/suite_impacto_host.sh:10] [bin/suite_impacto_host.sh:55] [bin/pre-push.sh:12] [bin/codex_pergunta.sh:293] [CLAUDE.md:293]

**Outros selos com dependência viva na cópia**

| Selo | Quando a jaula tira o recurso |
|---|---|
| `test_inventario_pessoal_no_commit.sh` | Docker e rede do container. Sem o `run`, falta o `OK` e sai 1. Sem guarda de disponibilidade. [bin/tests/test_inventario_pessoal_no_commit.sh:20] [bin/tests/test_inventario_pessoal_no_commit.sh:31] |
| `test_publicacao_sem_nome.sh` | Docker e banco vivo. Sem a lista, sai 1 com `NAO PUDE MEDIR`. [bin/tests/test_publicacao_sem_nome.sh:43] |
| `test_prepush_testa_o_commit.sh` | Cai se `staticfiles` existir e o binário Docker estiver no PATH sem daemon. Só pula o caso 3 se faltar o diretório ou o binário. [bin/tests/test_prepush_testa_o_commit.sh:82] [bin/tests/test_prepush_testa_o_commit.sh:97] |
| `test_cpuset_de_teste.sh` | `docker ps` sem resposta deixa zero invasores. Pode sair verde com a parte viva sem medida. [bin/tests/test_cpuset_de_teste.sh:37] [bin/tests/test_cpuset_de_teste.sh:50] | [nao verificado]
| `test_fabricante_seco.sh` | `crontab -l` ilegível dá aviso por padrão e vermelho no modo estrito. [bin/tests/test_fabricante_seco.sh:237] |
| `test_codex_estado_evento.sh` | Pula o evento real se `systemctl --user` estiver indisponível. [bin/tests/test_codex_estado_evento.sh:99] |
| `test_handoff_sessao.sh` | Chama handoff com `git fetch`, cujo erro é ignorado pelo script. O teste do disco usa uma raiz de fixture. [bin/tests/test_handoff_sessao.sh:173] [bin/handoff_sessao.sh:37] [bin/tests/test_disco_estado.sh:571] | [nao verificado]

O anexo mostra a primeira falha. O executor para ali. O rc dos selos seguintes nessa rodada fica **[nao verificado]**. [x_volta.log:5] [bin/suite_impacto_host.sh:22]

**Cobertura hoje.** Fora da jaula, a régua roda a pasta quando passa do atalho `JA VERDE`. O RELATO também registra rodadas avulsas na raiz viva. Com a cura, o caso 1 roda em cada pouso pela porta de volta e em cada volta intermediária que aciona host. Push avulso e chamada direta da suite apenas com `--motivo` seguem sem essa garantia. [bin/regua.sh:84] [bin/regua.sh:138] [app/docs/RELATO.md:4418] [bin/volta_intermediaria.sh:72] [bin/suite_impacto.py:296] [bin/suite.sh:255] [bin/pre-push.sh:16] [nao verificado]

## CENSO FECHADO

- **ESCRITORES** — `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh` emite a medida e `bin/suite_impacto_host.sh` fecha o rc. [bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:38] [bin/suite_impacto_host.sh:16]
- **LEITORES** — `bin/volta_intermediaria.sh` consome saída e rc, `bin/suite_impacto.py` propaga o resultado, `bin/regua.sh` chama o selo direto e `INFRA.md` documenta o contrato. [bin/volta_intermediaria.sh:15] [bin/suite_impacto.py:301] [bin/regua.sh:138] [app/docs/INFRA.md:31]
- **PORTAS** — `--somente-host` e inteira de pre-opus/pouso convergem em `_roda_host`. A primeira prova da cura precisa exercitar o executor novo, pois a chamada usa o da raiz. [bin/volta_intermediaria.sh:17] [bin/volta_intermediaria.sh:29] [bin/volta_intermediaria.sh:72] [nao verificado]
- **TESTES** — Estender `bin/tests/test_suite_impacto.py`. RED com Docker falso disponível só fora, uma consulta da main e casos 2–4 da candidata na jaula. Mutante que aceita consulta vazia tem de cair. Execução da cura **[nao verificado]**. [bin/tests/test_suite_impacto.py:893] [bin/tests/test_suite_impacto.py:947] [bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:38]

## 16/12 20:27 · sessao 3c3f6aa8f69d · ENTRADA-AUSENCIA-4-1612 · leitura · origem=Code

RESUMO: achado 3 | proximo: registrar 1 fechamento e 3 listas ao DP | onde: app/docs/BACKLOG.md:3319

Avaliei o código da cópia e os números da sonda fornecida. Correspondência com a `main`, linhas de `sonda.py` e dinheiro errado já exportado [nao verificado]. Corte de entrada em `CLAUDE.md:233`.

**AUSENCIA-REJEITA-COM-IRMA-APROVADA.** Já preserva a irmã aprovada e rejeita as abertas do intervalo sem travar o grupo. Cabe aviso simples de rejeição parcial se o caso aparecer. A sonda mede a coexistência de estados. Tentativas históricas de rejeição [nao verificado]. `app/ponto/views.py:2947`, `app/ponto/services/ausencia.py:1030`.

`| AUSENCIA-REJEITA-COM-IRMA-APROVADA | FECHA | 0 intervalos, 0 colabs, 0 dias tanto no recorte aprovada+aberta quanto em aprovada+rejeitada |` `app/docs/BACKLOG.md:3319`

**AUSENCIA-PECA-NA-RAIZ.** A tela serve a peça da raiz. A cobrança usa estado e prazo da irmã. Rejulgamento e reabertura olham o anexo local. Cabe conferência dos dois históricos pelo DP. A sonda mede diretamente a fila atual. Cobrança indevida no histórico [nao verificado]. `app/ponto/views.py:2216`, `app/ponto/services/ausencia.py:1358`, `app/ponto/services/ausencia.py:804`, `app/ponto/services/ausencia.py:1499`.

`| AUSENCIA-PECA-NA-RAIZ | LISTA AO DP | Hoje 0 intervalos, 0 colabs, 0 dias. Qualquer estado: 2 intervalos, 2 colabs, 4 dias |` `app/docs/BACKLOG.md:3320`

**AUSENCIA-REENVIO-ANEXO-NO-FATO-CERTO.** A API encontra o mesmo fato por colab, tipo e início. Depois, o anexo relê a linha sob trava e confere se falta documento, sem revalidar tipo e início. Validação de cadastro não cobre a corrida. Cabe conferir os IDs no DP. A sonda mede proximidade temporal. Edição entre os dois passos do mesmo reenvio, anexo indevido e colabs/dias dos candidatos [nao verificado]. `app/ponto/services/ausencia.py:478`, `app/api/views.py:1805`, `app/ponto/services/ausencia.py:1159`.

`| AUSENCIA-REENVIO-ANEXO-NO-FATO-CERTO | LISTA AO DP | 53 anexos em 40 colabs. Edição próxima em 3/5/6/9 IDs a 1/10/60/1440 min |` `app/docs/BACKLOG.md:3321`

**ABANDONO-FRONTEIRA-DO-APPLY.** O comando inteiro roda em uma transação. O TXT pode esperar até o fim se pedir a mesma trava de empresa enquanto o comando a detém. A execução declarada é ação de RH sob ordem, fora do cron. Cabe aviso ao RH para evitar rodar durante a geração do TXT. Executor real, duração do `--apply`, espera efetiva do TXT e dias afetados [nao verificado]. `app/ponto/management/commands/marcar_abandono_provisorio.py:22`, `app/ponto/services/ausencia.py:442`, `app/folha/export.py:599`, `app/folha/views.py:135`, `app/config/crons.py:1515`.

`| ABANDONO-FRONTEIRA-DO-APPLY | LISTA AO DP | 152 linhas em 9 colabs, 52 datas de criação. Leitura do laço: 21,7 s, 543 varridos, 259 candidatos. Conferir o passivo e avisar o RH |` `app/docs/BACKLOG.md:3322`

## 16/12 20:27 · sessao 56ae04ff98e7 · O10D-CARTA-PROPRIA-1612-2024 · verificador · origem=Code

RESUMO: verde | proximo: abrir a j3 pelo CENSO do V2 | onde: x_aval.txt:1 [nao verificado]

1. **Lei viva.** O registro comprova o ato de permuta aprovado exigido em 09/11. A `CelulaDia` continua soberana sobre trabalho e folga, e a L-089 rege o abono e o desconto em dia previsto. A LEI-AKITA 7 pede um escritor do estado documental, com trilha e selo. A 12 trata de regra variável por cliente, praça ou empresa. A aprovação da carta é decisão sobre um documento. O V2 se cumpre lendo as quatro cartas aprovadas no registro próprio. (x_aval.txt:1, x_aval_v2.txt:3, app/docs/PROMPTS.md:2013,2015, app/docs/LEIS.md:71,123, CLAUDE.md:26,37)

2. **Menor encaixe.** Proponho `CartaPermuta` em `app/ponto/models.py` e uma `0081_cartapermuta` após a `0080`. Uma carta por dono e dia dentro do mesmo identificador de permuta, com contraparte, papel de ceder ou assumir, documento, estado, decisor e instante da decisão. Uma porta documental em `app/ponto/portas/carta_permuta.py` registra e decide sob trava, com `LogAuditoria` no mesmo `atomic` e selo contra escrita por fora. Nesta fatia, um comando por tenant chama essa porta para registrar o anexo e aprovar por ato explícito do DP, com autor, permissão e motivo. A tela fica na fatia 2 do BACKLOG. (app/ponto/models.py:1320, app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:4, app/core/observ.py:156, app/ponto/views.py:2159, app/ponto/management/commands/rederivar_minutos_h06_comp11.py:31, app/docs/BACKLOG.md:2780, x_aval_v2.txt:4)

3. **Leitores.** `permutar_plantoes` relê as quatro cartas sob trava e exige o mesmo par, os quatro papéis, documento e aprovação antes da primeira edição. `trocar_plantao` também relê a carta: na O10-D, usa o registro próprio, inclusive na trilha e na chave de idempotência. A troca isolada O10-B segue lendo `Ausencia`. A guarda da permuta consulta ausências nos quatro dias-colaborador e informa colaborador, dia, tipo e estado, sem excluir PKs de cartas documentais. Migram fábrica, recusas, trilha e teste de ordem das travas da O10-D. Nenhum leitor de jornada, folha ou dinheiro precisa mudar. (app/ponto/portas/celula.py:838,875,1015,1103,1130,1147,1161, app/ponto/turnos.py:2950, app/ponto/tests/test_o10d_permuta_reciproca.py:75,140,295,354, x_aval.txt:1, x_confere_efeito.md:5)

4. **Selos.** Declarar modelo e porta em `FAMILIA_DE` e `PORTAS`, com teste que acusa escrita externa. Acrescentar a carta à prova de isolamento entre dois schemas, pois `ponto` já é app de tenant. Inventariar `documento` em `MARCADOR` da sombra. A `0081` entra nas guardas de migration por schema e de Mão Única. Hash Git, execução dos testes e comportamento em produção [nao verificado]. (app/core/portas.py:40,98, app/core/tests/test_censo_escritas.py:312,354, app/config/settings/saas.py:34, app/tenants/test_isolamento.py:22, bin/sombra_regras_pessoais.py:60,161, bin/inventario_pessoal_dos_modelos.py:65, bin/deploy.sh:166, bin/mao_unica.py:23)

## CENSO FECHADO

leitores:

- app/ponto/portas/celula.py:838
- app/ponto/portas/celula.py:1015
- app/ponto/portas/celula.py:1104
- app/ponto/portas/celula.py:1147
- app/ponto/tests/test_o10d_permuta_reciproca.py:140
- app/ponto/tests/test_o10d_permuta_reciproca.py:354

escritores:

- app/ponto/tests/test_o10b_editar_dia_troca.py:107
- app/ponto/tests/test_o10d_permuta_reciproca.py:299
- app/ponto/portas/celula.py:867
- app/ponto/portas/celula.py:878
- app/ponto/portas/celula.py:1168

## 16/12 20:25 · sessao 5824d77ef7fc · ESMERIL-3B-ORQUESTRADOR-1612-2012 · verificador · origem=Code

RESUMO: verde | proximo: registrar a reconferência no RELATO e seguir com o contrato e o mapa em leitura | onde: CLAUDE.md:222 [nao verificado]

Confirmo o verde da v3. As quatro divergências da v1 e os dois pontos pendentes da v2 foram resolvidos. A correção respeita o escopo literal do aval. `x_aval.txt:1`, `x_aval_v3.txt:1–7`, `CLAUDE.md:218–225`, `app/docs/LEIS.md:62`

1. **Divergência do Codex.** O item 1 manda corrigir pela lei escrita e registrar a decisão no RELATO. Só a lacuna real de lei sobe ao Ronald, e a fila independente segue. Quando exigível, a abertura do construtor depende de reconferência verde pelo wrapper com recibo válido ou de dispensa literal. `x_aval_v3.txt:2`, `CLAUDE.md:193–203`, `CLAUDE.md:218–225` [nao verificado]
2. **Quando a sessão acorda.** O item 2 limita a automação aos passos mecânicos já armados e preserva laço, aceite do RED, triagem do laudo, opus final, pouso e devoluções da espera única. O juiz atual já conta como colhido o rc zero consumido ou a consumir pela ACORDA dentro do prazo. A F2, que gravaria `colhido` no RELATO, segue congelada. `x_aval_v3.txt:3`, `CLAUDE.md:212–218`, `CLAUDE.md:250–260`, `bin/rc_sem_colher.py:399–410`, `app/docs/PROMPTS.md:3493`, `app/docs/BACKLOG.md:2539`
3. **Percentual, pendente na v2.** As cinco janelas `COLHE-AUTO` anteriores à abertura das 19:48 somam **276 turnos e 1,208 ponto percentual de cota estimada**. São **72,8%** dos 1,659 pontos do recorte. O `veraval` soma todo o trabalho de cada janela. O custo isolado da colheita fica [nao verificado]. `x_aval_v3.txt:4`, `x_veraval_antes.txt:2–11`, `x_veraval_fonte.txt:30–45`, `app/docs/LEIS.md:61`
4. **Critério de pronto.** O item 4 exige a medida depois, em janela comparável, e um `LANCADO` de volta real da 3b, com arquivo e hora no RELATO. Isso atende à exigência de primeiro efeito real em produção. A ocorrência desse efeito fica [nao verificado]. `x_aval_v3.txt:5`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`, `bin/acorda.py:227–245`
5. **Registro do corte, pendente na v2.** O wrapper corta o conjunto já raspado em **300.000 bytes**, sem aviso nem rc próprio de truncamento. O item 5 autoriza apenas o registro como fatia da mesma obra no BACKLOG, sem construtor e sem data, conforme o aval vigente. `x_aval_v3.txt:6`, `bin/codex_pergunta.sh:873–884`, `app/docs/PROMPTS.md:3914–3915`, `app/docs/BACKLOG.md:3332`

**Escopo e ordem.** Na comparação com a lei, o código e os números fornecidos, nenhuma divergência nova. A 3b usa o `--encadeia` existente, `bin/acorda.py`, `bin/rc_sem_colher.py` e seus selos. O contrato de sete etapas fica congelado, o construtor espera o pouso da ACORDA-NA-PORTA-USO e a PAR-PELO-TURNO tem prioridade. Se o diff tocar selo que nomeia item da lista fechada, vale o rito da pétrea, com mão única, opus final e `APROVA-DIFF` antes do merge. `x_aval.txt:1`, `x_aval_v3.txt:6–7`, `bin/acorda.py:4–14`, `bin/codex_pergunta.sh:293–302`, `app/docs/BACKLOG.md:2006`, `CLAUDE.md:293–305`, `app/docs/CORTES.md:681–682`

## 16/12 20:22 · sessao 1ece9b3e0fa5 · ESMERIL-3B-ORQUESTRADOR-1612-2012 · verificador · origem=Code

RESUMO: verde | proximo: registrar a reconferência no RELATO e seguir com o contrato e o mapa em leitura | onde: CLAUDE.md:222 [nao verificado]

**As quatro divergências da v1 e os dois pontos da v2 ficaram resolvidos. O texto corrigido está dentro do aval do Ronald.** `x_aval.txt:1`, `x_aval_v3.txt:1–7`, `app/docs/LEIS.md:62`.

1. **Divergência do Codex.** A lei escrita resolve o que já está previsto, a decisão fica no RELATO e só lacuna real de lei sobe ao Ronald. A fila independente segue. Quando exigível, a abertura do construtor continua condicionada à reconferência verde pelo wrapper com recibo válido ou à dispensa literal. `x_aval_v3.txt:2`, `CLAUDE.md:193–203`, `CLAUDE.md:218–225`, `app/docs/LEIS.md:140`.
2. **Quando a sessão acorda.** A automação fica nos passos mecânicos já armados. A sessão mantém o laço, o aceite do RED, a triagem do laudo, o opus final, o pouso e as devoluções da espera única. O juiz já conta como colhido o rc zero consumido pela ACORDA ou pendente dentro do teto de 180 s. A gravação automática de `colhido` no RELATO pertence à F2, que segue congelada. `x_aval_v3.txt:3`, `CLAUDE.md:212–218`, `CLAUDE.md:250–260`, `bin/rc_sem_colher.py:399–410`, `app/docs/PROMPTS.md:3493`, `app/docs/PROMPTS.md:3502`, `app/docs/BACKLOG.md:2539`.
3. **Medida antes, também pendente na v2.** As cinco janelas `COLHE-AUTO` anteriores à abertura das 19:48 somam **276 turnos e 1,208 ponto percentual de cota estimada**. O total das nove janelas é 1,659 ponto percentual, então `1,208 ÷ 1,659` dá **72,8%**. A fonte agrega o uso da sessão por janela. O custo isolado da colheita fica [nao verificado]. `x_aval_v3.txt:4`, `x_veraval_antes.txt:2–11`, `x_veraval_fonte.txt:30–47`, `app/docs/LEIS.md:61`.
4. **Critério de pronto.** A v3 exige a medida depois em janela comparável e um `LANCADO` de volta real na trilha da ACORDA, com arquivo e hora no RELATO. Isso atende à exigência de primeiro efeito real em produção. A ocorrência desse efeito para a 3b fica [nao verificado]. `x_aval_v3.txt:5`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`, `bin/acorda.py:227–245`.

**Registro do corte, o outro ponto da v2.** Os 300.000 bytes batem com o `head -c` aplicado depois da raspagem, sem aviso nem rc próprio de truncamento. O item 5 limita o achado a registro como fatia da mesma obra, sem construtor e sem data, conforme o aval que substituiu a autorização anterior. `x_aval_v3.txt:6`, `bin/codex_pergunta.sh:873–884`, `app/docs/PROMPTS.md:3914–3915`, `app/docs/BACKLOG.md:3332`.

**Escopo e ordem.** A 3b fica em `bin/acorda.py`, `bin/rc_sem_colher.py` e seus selos, pela entrada `--encadeia` existente e com o contrato de sete etapas congelado. Os selos que nomeiam itens da lista fechada seguem o rito da pétrea, com mão única, opus final e `APROVA-DIFF` antes do merge. O construtor da 3b espera o pouso da ACORDA-NA-PORTA-USO e a PAR-PELO-TURNO mantém a prioridade. `x_aval.txt:1`, `x_aval_v3.txt:6–7`, `bin/codex_pergunta.sh:145–146`, `bin/codex_pergunta.sh:293–302`, `CLAUDE.md:293–305`, `app/docs/CORTES.md:681–682`, `app/docs/BACKLOG.md:2006`.

## 16/12 20:20 · sessao b8dd99a8246d · ESMERIL-3B-ORQUESTRADOR-1612-2012 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o percentual de cota, explicitar o registro do corte e reconferir | onde: x_aval_v2.txt:4

1. **Divergência volta ao chat — resolvida.** O item 1 manda corrigir pela lei escrita e registrar no RELATO. Só a lacuna real de lei sobe ao Ronald, e a fila independente segue. Quando exigível, a abertura do construtor depende de reconferência verde pelo wrapper e recibo válido, ou de dispensa literal. `x_aval_v2.txt:2`, `CLAUDE.md:193–203,218–225`, `app/docs/LEIS.md:140`
2. **Quando a sessão acorda — resolvida.** O item 2 automatiza os passos mecânicos já armados e preserva o laço, as devoluções da espera única, o aceite do RED, a triagem, o opus final e o pouso. O juiz atual já trata como colhido o rc zero consumido ou a consumir no prazo. A escrita automática de `colhido` no RELATO continua congelada na F2. `x_aval_v2.txt:3`, `CLAUDE.md:212–218,250–260`, `bin/rc_sem_colher.py:399–410`, `app/docs/PROMPTS.md:3493,3502`, `app/docs/BACKLOG.md:2539`
3. **Medida antes — ainda divergente.** Das 18:09 até a fronteira de 19:48, `COLHE-AUTO` soma **276 turnos e 1,208 ponto percentual de cota estimada**. Isso dá **72,8% da cota estimada** do recorte (`1,208 ÷ 1,659`). São **5 de 9 linhas** (55,6%). A décima linha abre às 19:48. O `veraval` atribui à janela todo o trabalho feito nela. O custo isolado da colheita fica [nao verificado]. `x_aval_v2.txt:4`, `x_veraval_antes.txt:2–11`, `x_veraval_fonte.txt:30–47`, `app/docs/LEIS.md:61`
4. **Critério de pronto — resolvido.** O item 4 exige a medida depois em janela comparável e um `LANCADO` de volta real com arquivo e hora no RELATO. O primeiro efeito da 3b em produção fica [nao verificado]. `x_aval_v2.txt:5`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`, `bin/acorda.py:227–245`

**Escopo.** Os dois arquivos da 3b e o `--encadeia` já compõem o fluxo existente. A ordem preserva a prioridade da PAR e a dependência do pouso da ACORDA. Se o diff tocar selos que nomeiam itens da lista fechada, esses selos também seguem o rito da pétrea. `x_aval_v2.txt:6–7`, `bin/acorda.py:4–14,215–245`, `app/docs/BACKLOG.md:2006,2539`, `bin/codex_pergunta.sh:293–302`, `bin/tests/test_acorda.sh:59–61`, `bin/tests/test_rc_sem_colher.sh:2–3`, `CLAUDE.md:297–305`

**Corte de 300.000 bytes.** O literal autoriza registrar o achado como fatia da mesma obra. A expressão **“a última”** só cabe como posição no registro. Se for usada para enfileirar a execução ou liberar edição do wrapper, amplia o aval: o corte vigente deixa o achado só registrado, sem construtor e sem data. Mão única, opus final e `APROVA-DIFF` são requisitos para um eventual diff autorizado. `x_aval.txt:1`, `x_aval_v2.txt:6`, `bin/codex_pergunta.sh:883–884`, `app/docs/PROMPTS.md:3914–3915`, `app/docs/BACKLOG.md:3332`, `app/docs/LEIS.md:62`, `app/docs/CORTES.md:681–682`

## 16/12 20:17 · sessao 04f4699a44d5 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado 4 | proximo: colher volta_vp2 e, se verde, abrir verif_vp2 | onde: x_acorda_proximo.md:1 [nao verificado]

**Ponto de partida.** O aval libera mapa e contrato em leitura. A construção da 3b espera o pouso da ACORDA-NA-PORTA-USO, com prioridade total da PAR-PELO-TURNO. O último registro fornecido espera a volta pela porta da candidata, depois `verif_vp2` e pouso próprio. A identidade Git da cópia e os resultados posteriores ficam [nao verificado]. (`x_aval.txt:1`, `x_acorda_proximo.md:1–4`) [nao verificado]

## 1. Mapa da volta hoje

| Passo | Quem lança e quem colhe | O que acorda a sessão |
|---|---|---|
| **Construtor** | A sessão despacha Codex pelo wrapper ou abre o agente Opus conforme o rito. `rito.py abertura` valida e imprime o comando, sem opção `--encadeia`. No caminho destacado, o lançador grava `r.rc`. A sessão colhe a entrega sem próximo mecânico utilizável. | Entrega do agente, falha ou recibo que a ACORDA deixa para a sessão. (`bin/rito.py:50–83,115–125`, `bin/codex_pergunta.sh:95–106`, `CLAUDE.md:241–264`, `x_acorda_proximo.md:19–24`) |
| **Conferência e commit** | O dado mostra entrega → conferência/ruff → commit pela sessão. Com `--encadeia`, a porta grava `construindo` no GO, confere inventário e resposta nova, commita por caminho com hooks e arma o SHA em `PROXIMO.md`. A ACORDA colhe o `r.rc` verde do lançador. | Conferência manual, falha de commit ou `NAO armou`, que hoje pode sair com rc 0. A armação pode falhar depois de o commit já existir. (`x_acorda_proximo.md:24–26`, `bin/codex_pergunta.sh:587–638,1054–1066,1185–1194`, `bin/acorda.py:81–105`) |
| **Recorte, RED e mutantes** | A sessão prepara os lançadores. No plano armado, `acorda.py` lança RED e os elos mecânicos a partir dos recibos anteriores. O lançador publica o resultado e a prova da volta. O dado também mostra recorte destacado que abriu sozinho o verificador. | A sessão ainda confere o motivo real do RED e a mordida do mutante. Recibo vermelho, elo vencido ou devolução da cadeia também chegam à sessão. (`bin/acorda.py:81–105,215–245`, `bin/volta_intermediaria.sh:7–12,84–106`, `.claude/skills/codex-e-agentes/SKILL.md:21–23`, `app/docs/RELATO.md:5735`) |
| **Verificador Codex** | Lançador do recorte pode abri-lo após verde, como na j18. Pelo plano ACORDA, o elo tipado `verificador` exige mão dupla. Mão única ou classificação incerta devolve o despacho à sessão. O wrapper publica laudo e `.id` após sucesso. A sessão confere achados e faz a triagem. | Laudo que exige triagem, falha da chamada ou decisão de LAÇO. `rc=0` pode trazer `bloqueia N`. (`bin/acorda.py:85–105`, `app/docs/BACKLOG.md:2539`, `bin/codex_pergunta.sh:1171–1183`, `app/docs/RELATO.md:5735–5740`) |
| **Inteira** | A sessão pode armar o lançador ou despachá-lo. A ACORDA admite `inteira` mecânica, e o contrato da base prevê inteira de pré-Opus após aceite do verificador. O lançador entrega a prova da suíte e o rc. | Fila ou falha devolvida, ou inteira verde no ponto em que cabe à sessão abrir o final. Execução desse caminho no vp3 [nao verificado]. (`bin/acorda.py:85–105`, `app/docs/BACKLOG.md:2539`, `bin/volta_intermediaria.sh:66–106`, `x_acorda_proximo.md:1–3`) |
| **Opus final** | Quando exigido, a sessão abre e colhe o agente após a inteira verde. O Opus final assina `APROVA-DIFF` do diff que pousará. Reprovação volta à pré-verificação. | O ponto de abrir o Opus e a entrega `APROVADO` ou `REPROVADO`. (`.claude/skills/cura-e-selos/SKILL.md:48–57`, `.claude/skills/codex-e-agentes/SKILL.md:28–36,68`, `bin/codex_pergunta.sh:579–582`) |
| **Pouso** | A sessão confere a árvore e os portões, abre um `lanca.sh` destacado para merge e deploy e colhe o rc com o motivo. O lançador executa o revert e o deploy do revert se o deploy falhar. Instrumento fecha com o primeiro efeito real medido. | Decisão de pousar, resultado do pouso e comprovação do efeito. (`.claude/skills/raias-e-pouso/SKILL.md:57–72`, `bin/disjuntor.py:2549–2589`) |

## 2. Buracos

1. **A sessão ainda monta o próximo passo e julga a entrega.** `rito.py colheita` devolve `executar-proximo`. `colher_rc.py` recebe o plano e a marca V6 prontos, grava `PROXIMO.md` e depois a marca no RELATO. A sessão ainda reúne rc, RESUMO, cauda, próximo e hora, confere o RED e tria todo achado. (`bin/rito.py:41–47`, `bin/colher_rc.py:86–168`, `.claude/skills/relato-e-pendentes/SKILL.md:28–39`, `.claude/skills/cura-e-selos/SKILL.md:42–50`)
2. **O relógio do plano pode vencer enquanto o elo trabalha.** `vai_consumir()` conta 180 s desde a publicação do plano inteiro e a própria ACORDA exige esse predicado para lançar. Um recibo que chega após o teto pode deixar o próximo elo sem lançamento. O dado registra selos de 270 e 348 s e uma medição de 704 s. (`bin/rc_sem_colher.py:351–369,399–411`, `bin/acorda.py:233–245`, `x_acorda_proximo.md:6–9`)
3. **Acordar e lançar são atos de portas diferentes.** A espera consulta `rc_sem_colher.py`: rc 3 lista pendências, rc 1 indica defeito e o teto de 300 s encerra a espera. O Stop confere `ESPERANDO` e avisa por mudança da fila. `COLHE-AUTO` chega como aval para colher, despachar pela ORDEM VIVA e rearmar a espera. `RETOMA-VAGA` é atribuído ao despertador e aparece abrindo construtor. A configuração lista o `acorda_code.sh` externo a cada cinco minutos e `acorda.py` a cada minuto. O emissor literal de `COLHE-AUTO` e os predicados vivos do host ficam [nao verificado]. Se o produtor morre sem rc, o ramo de `OBRA PARADA` que exige o arquivo também pode deixá-la pendurada. (`bin/disjuntor.py:3918–3932`, `bin/hook_stop_fila1.py:1903–1971`, `app/docs/PROMPTS.md:3795,3899,3907`, `app/config/crons.py:345–347`, `bin/rc_sem_colher.py:630–675`, `app/docs/BACKLOG.md:1526`)
4. **O wrapper corta o envelope raspado e segue para o CLI.** O consumidor pode receber um laudo ou anexo incompleto com o rodapé normal de fim do dado. (`bin/codex_pergunta.sh:873–884,909–912`)

## 3. Contrato proposto para a 3b

**Núcleo mínimo.** Estender `bin/acorda.py` para reconciliar, colher e despachar os passos já autorizados, e `bin/rc_sem_colher.py` para devolver somente as exceções dessas voltas. Usar `PROXIMO.md`, recibos das etapas e `disparos.tsv` sob a trava atual. A rotina grava em `logs/`. `rito.py` e `colher_rc.py` continuam como portas da sessão nos pontos de decisão. O `--encadeia`, os lançadores e os crons existentes dão a entrada. O comando concreto dos lançadores de produção fica [nao verificado]. (`x_aval.txt:1`, `bin/acorda.py:215–245`, `bin/rc_sem_colher.py:287–310,383–411`, `bin/rito.py:41–47,94–101`, `bin/colher_rc.py:137–168`)

| Evento | Quem age, o que grava e quando acorda |
|---|---|
| **rc verde** | Lançador publica `r.rc` atômico com etapa e identidade. ACORDA cruza obra, volta, SHA, recibo e papel do lançador, registra a colheita na trilha e abre o elo permitido. A janela de 180 s do despacho começa no recibo elegível, com reserva preservada. Sessão dorme com o próximo comprovado. `NAO armou`, SHA trocado, aceite ausente ou rc final divergente acordam para conferência. (`bin/acorda.py:81–113,215–245`, `bin/rc_sem_colher.py:351–411`, `bin/codex_pergunta.sh:800–829,1185–1194`) |
| **Candidata vermelha ou mutante vivo** | Lançador grava caso, motivo, SHA e prova. ACORDA segura verificador e inteira, registra a devolução e abre só uma tentativa de correção já autorizada para aquele caso. Sessão dorme nessa rota. Motivo novo, ausência de prova ou correção fora do combinado acordam como divergência. No construtor, a lease vem só da porta do wrapper. (`CLAUDE.md:146–150`, `bin/volta_intermediaria.sh:84–106`, `bin/acorda.py:147–208`, `bin/codex_pergunta.sh:695–710,897`) |
| **Verificador verde, bloqueia ou fila** | ACORDA aceita verde com laudo da chamada, `.id` e recibo vinculados e portões anteriores satisfeitos. Registra e abre inteira. Fila já triada segue com destino registrado. Bloqueio já confirmado só abre cura autorizada depois do LAÇO. Achado ou fila inéditos acordam para a sessão conferir e gravar pela triagem existente. LAÇO confirmado acorda e segura o construtor. (`bin/disjuntor.py:1580–1628`, `.claude/skills/cura-e-selos/SKILL.md:42–53`, `.claude/skills/codex-e-agentes/SKILL.md:61–70`, `CLAUDE.md:212–218`) |
| **75 `LIMITE`** | Wrapper registra `limite.log` e o lançador preserva rc, papel e evidência. ACORDA encaminha só se já houver rota Sonnet autorizada para leitura, censo ou sonda, com o DESPACHO exigido pelo rito. Sessão dorme nesse caso. Construtor, verificador ou ausência dessa rota acordam como divergência. A chamada Codex fica encerrada. (`bin/codex_pergunta.sh:1143–1167`, `CLAUDE.md:284–287`, `bin/disjuntor.py:4051–4084`) |
| **`SEM_VAGA` ou suíte sem vez** | ACORDA preserva a posição e guarda motivo e tentativa na trilha. Reconsidera pela ORDEM VIVA, nas portas atuais de vaga ou pista, sem promover a etapa. Sessão dorme. Motivo ilegível ou recibos contraditórios acordam como divergência. (`bin/codex_pergunta.sh:683–710`, `bin/acorda.py:147–189`, `bin/volta_intermediaria.sh:89–93`, `app/docs/PROMPTS.md:3906–3907`) |
| **rc 3 ou timeout** | Lançador guarda rc, origem e diagnóstico. Inventário, lease perdida ou trilha quebrada acordam como divergência e barram uso da WT. Lease perdida exige preservá-la. Suíte rc 3 significa que ela ficou sem executar. `124` do executor e `71` de infra da volta pedem diagnóstico. Só uma retomada previamente autorizada e com estado anterior comprovado segue em silêncio. O rc 3 do juiz é o aviso de pendência. (`bin/codex_pergunta.sh:800–829,1123–1167`, `bin/volta_intermediaria.sh:84–101`, `bin/disjuntor.py:3918–3932`) |
| **Morte sem rc** | ACORDA reconcilia identidade do processo, lease e recibo antes de decidir. Terminada a execução sem recibo, publica uma vez um `.rc` de supervisão com origem e motivo, preservando o `r.rc` do lançador. O juiz expõe a divergência, e a sessão acorda. Prova incerta segura novo GO. O leitor do titular hoje descarta o valor recebido. (`bin/acorda.py:195–209,233–245`, `bin/rc_sem_colher.py:465–484,630–650,735–763`, `bin/disjuntor.py:3923–3932`) |

**Limite do contrato.** RED-CERTO exige que a sessão confira o motivo observado e o mutante. Reusar somente aceite já conferido e ligado à prova da mesma volta. Se o RED novo exigir aceite antes do verificador, haverá passagem pela sessão nesse ponto. Eliminar também essa passagem exige decisão de rito. Para o objetivo valer no host, o despertador precisa respeitar o veredito da mesma porta. Esse vínculo fica [nao verificado]. (`.claude/skills/codex-e-agentes/SKILL.md:21–23`, `app/docs/BACKLOG.md:2539`, `app/config/crons.py:345–347`, `x_aval.txt:1`)

## 4. Invariantes e pétrea

- **Um DISPARO por rc.** Preservar `lanca.lock`, par gatilho/lançador, SHA, geração, `RESERVADO` antes de GO e `LANCADO` com PID depois. Após reserva vencida, só repetir com prova de que o GO anterior ficou sem execução. (`bin/acorda.py:109–113,215–245`, `bin/rc_sem_colher.py:287–310,351–397`)
- **Um run por banco, inclusive push.** Usar `suite.sh`, a trava e os recibos da pista. Preservar N configurado, meta, pausa, `CONFERE` e lease. A preparação do despacho do construtor não toma uma segunda vaga antes do wrapper. (`CLAUDE.md:142–150`, `bin/suite.sh:417–429,856–888`, `bin/codex_pergunta.sh:683–710`, `bin/acorda.py:147–189`)
- **Opus final e pouso ficam com a sessão.** O esquema da porta veda esses elos. Vincular também os lançadores ao papel previsto, pois o primeiro `- lanca` do plano legado passa sem teste de tipo. B3 continua no merge, com uma reprovação final ou três voltas Codex procedentes. LAÇO compara mesmo arquivo em `onde:` e bloqueios sem queda, ou mesmos testes na inteira de duas voltas. Com prova, segura construtor até a sessão conferir e aplicar a decisão do Codex leitura. (`bin/codex_pergunta.sh:578–582`, `bin/acorda.py:85–105`, `bin/disjuntor.py:151–154,1854–1875,2419–2459`, `CLAUDE.md:212–218`)
- **Pétrea.** `bin/codex_pergunta.sh`, `bin/disjuntor.py`, `bin/hook_stop_fila1.py` e selos que nomeiam itens fechados na base ou na candidata passam pelo `JUIZ-FECHADA`. Isso alcança `test_acorda.sh`, `test_rc_sem_colher.sh` e `test_codex_sonda.sh`. Todo diff pétreo é mão única, com Opus final completo e `APROVA-DIFF` da árvore do pouso. Para obra nova pós-0950, o Codex constrói a parte que lhe cabe após pousar a mudança própria do wrapper, disjuntor e selo. A guarda da cópia ainda recusa essa parte. (`bin/codex_pergunta.sh:293–303,347–357`, `bin/tests/test_acorda.sh:59–69`, `bin/tests/test_rc_sem_colher.sh:3–14`, `bin/tests/test_codex_sonda.sh:2–6`, `CLAUDE.md:293–307`)

## 5. Medida antes/depois

Comparar janelas fechadas de 99 min com o mesmo fuso, régua de `%COTA`, conjunto de sessões e carga de voltas comparável. Somar `TURNOS` e `%COTA` de `COLHE-AUTO`, registrar quantidade de acordadas e conferir também `RETOMA-VAGA` e o total da janela. Cada linha soma **todo** uso de assistente até o aval seguinte ou 60 min, inclusive `SUB`, despacho, rearme e trabalho intercalado. A fonte varre todos os projetos do Code. (`x_veraval_fonte.txt:6–11,18–47`, `app/docs/PROMPTS.md:3907`)

Em `[18:09, 19:48)`, as cinco linhas `COLHE-AUTO` somam **276 turnos**, dos quais **18 SUB**, e **1,208 pontos de `%COTA`**. O total das linhas da janela é **333 turnos e 1,659 pontos**, dando **72,8%** de cota. A linha iniciada às 19:48 segue por mais 19 min. O denominador dos **62%** citados no aval e a medição depois ficam [nao verificado]. (`x_veraval_antes.txt:1–11`, `x_aval.txt:1`)

## 6. Fatias de construção, em ordem

1. **Recibo, relógio e disparo** — `bin/acorda.py`, `bin/rc_sem_colher.py`, `bin/tests/test_acorda.sh`. RED: recorte termina após 180 s e o próximo abre uma vez, inclusive com duas passagens concorrentes. Mutantes: relógio pelo mtime original do plano e deduplicação sem o gatilho. (`bin/acorda.py:215–245`, `bin/rc_sem_colher.py:351–411`)
2. **Vez, falha e morte** — mesmos dois módulos e `bin/tests/test_rc_sem_colher.sh`. RED: `SEM_VAGA` preserva posição, `LIMITE` segue só na rota autorizada, morte sem rc aparece uma vez e lease viva segura o novo GO. Mutantes: tratar todo 75 como limite e exigir `r.rc` para reconhecer morte. (`bin/codex_pergunta.sh:463–476,697–710`, `bin/rc_sem_colher.py:630–650,735–763`)
3. **RED e laudo antes da inteira** — mesmos módulos e `bin/tests/test_acorda.sh`. RED: aceite com motivo divergente, laudo de outra chamada ou `rc=0` com bloqueio seguram a inteira. Controle verde avança, fila confirmada preserva destino, LAÇO segura construtor e finais voltam à sessão. Mutante: promover pelo zero sem conferir a prova. (`bin/acorda.py:81–105`, `bin/disjuntor.py:1580–1628`, `CLAUDE.md:212–218`, `app/docs/BACKLOG.md:2539`)
4. **Corte do envelope** — `bin/codex_pergunta.sh` e `bin/tests/test_codex_sonda.sh`, pelo rito pétreo acima. (`bin/codex_pergunta.sh:293–303,873–884`, `bin/tests/test_codex_sonda.sh:105–123`)

## 7. Fatia do corte

O `head -c 300000` fica **depois** de juntar sonda e anexos e raspar `SESSAO.md`, **antes** de montar o prompt. Afeta qualquer chamada com `--anexo` ou `--sonda` cujo envelope raspado exceda o teto, inclusive um verificador que receba laudo como anexo. Um corte pode partir UTF-8 e omitir a evidência no fim. Ocorrência concreta em produção [nao verificado]. (`bin/codex_pergunta.sh:873–884,904–912`)

**Cura mínima proposta:** conferir leitura e tamanho do envelope raspado. Até 300.000 bytes, entregar todos os bytes. Acima do teto, sair com rc 4 antes do CLI, informar tamanho total e identificar os insumos por nome e tamanho, preservando a raspagem. **RED:** executor falso recebe a sentinela final com 299.999 e 300.000 bytes e fica sem chamada com 300.001, inclusive com UTF-8 na borda. **Mutante:** restaurar o `head` silencioso. A ficha proposta para o BACKLOG é **ESMERIL-DA-FABRICA — corte silencioso do envelope, `bin/codex_pergunta.sh:884`**. O registro anterior de espera era só registro e conduta de dividir anexos. (`bin/codex_pergunta.sh:873–884`, `bin/tests/test_codex_sonda.sh:105–123`, `app/docs/PROMPTS.md:3914–3915`, `app/docs/BACKLOG.md:3332`, `x_aval.txt:1`)

Leitura apenas. Uma contagem percorreu 134 linhas de `bin/rc_sem_colher.py:279–412` antes da leitura em duas janelas, e uma janela auxiliar de `bin/disjuntor.py:3991–4120` passou dez linhas do alvo.

## 16/12 20:16 · sessao f54cbeb46742 · - · - · origem=Ronald (tmux)

- A porta arma a volta, faz o commit por caminho com hooks e publica o SHA em `PROXIMO.md`. O lançador publica `r.rc`. A ACORDA verifica `r.rc`, admite pelo titular, registra `SHA_PLANO` e `RESERVADO` antes de GO e `LANCADO` depois de receber PID. O juiz cala somente o verde com consumo demonstrado ou pendência fresca. (`bin/codex_pergunta.sh:95–106,570–638,1054–1066,1185–1194`, `bin/acorda.py:81–113,148–212,215–245`, `bin/rc_sem_colher.py:351–410`)
- A janela de 180 s começa no `mtime` do plano inteiro. Se o antecessor demora mais, a mesma guarda que deixa o rc acordar a sessão impede a ACORDA de lançar o elo tardio. O contrato deve renovar a pendência por elo sob a trava e preservar identidade, consumo e reserva por rc. O RED põe o rc verde após 180 s do plano. O mutante volta a usar a publicação inicial. (`bin/rc_sem_colher.py:351–369,399–410`, `bin/acorda.py:233–245`)
- O leitor destacado hoje descarta o RC do titular. Morte sem `r.rc` exige reconciliação fora do produtor com identidade da execução, lease e prova de pista quando houver. GO ambíguo vira divergência e conserva a reserva. Uma recusa de vaga comprovadamente anterior ao GO aguarda nova passagem. (`bin/acorda.py:195–212,239–245`, `bin/codex_admissao.py:24–31,295–306`, `bin/rc_sem_colher.py:365–368`)
- A ACORDA só encadeia verificador de mão dupla. A ponta documenta outro caminho com `lanca.sh` que abre o verificador após o recorte. Conservar a distinção e preservar `RED-CERTO` com sessão conferindo o motivo e o mutante. B3 de fato recusa merge, com uma reprovação final ou três verificações Codex procedentes. LACO exige mesmo arquivo com bloqueios sem queda ou mesmos testes vermelhos na inteira em duas voltas. (`bin/acorda.py:85–105`, `x_acorda_proximo.md:36`, `.claude/skills/codex-e-agentes/SKILL.md:22–24`, `bin/disjuntor.py:151–152,1864–1870,4255–4277`, `CLAUDE.md:212–217`)
- Uma resposta Codex com execução rc 0 pode trazer bloqueios ou fila. Usar a primeira linha estruturada e provar `.id`, SHA e chamada. Preservar conferência dos achados e triagem pelo disjuntor. Itens só de fila podem seguir até o próximo limite humano previsto, com os itens preservados para conferência antes de aprovar o pouso. (`.claude/skills/codex-e-agentes/SKILL.md:61–70`, `.claude/skills/cura-e-selos/SKILL.md:42–57`, `bin/disjuntor.py:1580–1632`)
- O cron da ACORDA é de minuto. O despertador do host roda a cada cinco minutos e a cópia atribui a ele `RETOMA-VAGA`. `COLHE-AUTO` inclui colher, despachar pela ordem e rearmar a espera. A emissão e os predicados exatos do script externo ficam [nao verificado]. (`app/config/crons.py:341–347`, `app/docs/PROMPTS.md:3795,3896,3899,3907`)

## 16/12 20:15 · sessao fb60c3cedcfd · ESMERIL-3B-ORQUESTRADOR-1612-2012 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a medida e o rito no aval, reconferir e seguir a fila | onde: CLAUDE.md:221

### Divergências

1. **“Divergência volta ao chat.”** Pela PARADA 3, divergência respondida pela lei escrita se corrige e se registra no RELATO. O chat recebe lacuna real de lei, com candidatas lidas, duas opções e seus custos. Pela PARADA 1, `lei:` e `PAREI: !` estacionam a obra, e a fila independente segue. **Opção simples:** aplicar a lei escrita e, quando exigível, reconferir o aval corrigido pelo wrapper e gravar o recibo existente. `x_aval.txt:1`, `CLAUDE.md:187–188`, `CLAUDE.md:193–225`, `app/docs/LEIS.md:140`

2. **“A sessão só acorda em lei, laço, divergência ou pouso.”** A lista literal deixa de fora devoluções da espera única, como `RC SEM PRÓXIMA` e `OBRA OCIOSA`, e decisões previstas no contrato v2, como o aceite de RED-CERTO, a triagem do laudo e a passagem ao opus final. O laço também tem gatilho escrito e exige que o Code confira a decisão antes de novo construtor. **Opção simples:** automatizar o avanço dos passos mecânicos já armados e manter as devoluções do juiz atual e os aceites da sessão. A gravação automática de `colhido` no RELATO é a F2, que segue congelada. `x_aval.txt:1`, `CLAUDE.md:212–221`, `CLAUDE.md:248–267`, `app/docs/BACKLOG.md:2539`, `app/docs/PROMPTS.md:3493,3546`

3. **“A colheita é 62% do gasto.”** De 18:09 até a fronteira de 19:48, as linhas `COLHE-AUTO` somam **1,208 ponto percentual de cota estimada**, de **1,659** no intervalo, ou **72,8%**. Incluir a linha que começa às 19:48 soma trabalho posterior à fronteira e dá **60,8%** (`1,208 ÷ 1,986`). A fonte atribui todo o trabalho da janela à mensagem que a abriu. **Opção simples:** escrever “276 turnos e 1,208 p.p. nas janelas abertas por `COLHE-AUTO`”. O custo isolado da colheita fica [nao verificado]. `x_veraval_antes.txt:2–11`, `x_veraval_fonte.txt:30–47`, `app/docs/LEIS.md:61`

4. **O `Pronto` fica só no antes/depois do veraval.** A skill exige o primeiro efeito real em produção, com arquivo e hora no RELATO. **Opção simples:** manter `TURNOS/%COTA` como medida de custo e exigir também um `LANCADO` de volta real na trilha da ACORDA. `x_aval.txt:1`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`, `bin/acorda.py:227–245`

### O que cabe na porta atual

- **`--encadeia` arma a volta.** Só aceita construtor com `--construtor`. Exige RED primeiro, aceita depois `mutantes`, `inteira` e `verificador`, e confere lançadores e ausência de `r.rc` antigo. No GO escreve `PROXIMO.md` como `construindo`. Com rc 0, resposta nova e inventário aceito, a porta faz o commit por caminho e arma o plano com o SHA. Se o commit ou a armação falhar, emite `NAO armou`. `bin/codex_pergunta.sh:145–146,570–638,1054–1066,1123–1139,1185–1194`
- **A ACORDA dispara a etapa armada.** Lê `PROXIMO.md` e o `r.rc` do lançador. Para avançar depois da primeira etapa, exige zero, lançamento anterior na trilha e tipo mecânico. Para `verificador`, consulta o juiz de mão única existente. Usa o titular e o portão de admissão atuais e registra `RESERVADO` e `LANCADO`. O juiz da espera já trata como colhido o zero consumido ou pendente dentro do teto de 180 s. Cabe orquestrar essa parte com o protocolo existente. O despacho geral de construtor por vaga e ordem é uma frente já registrada, com pré-requisitos próprios. `bin/acorda.py:44–105,116–131,147–180,215–245`, `bin/rc_sem_colher.py:351–369,386–410`, `app/docs/BACKLOG.md:2008,2539`
- **Estender `bin/codex_pergunta.sh` é tocar a pétrea.** A lei dá essa classificação e o rito. A expressão “trocar o wrapper” do aval fica sem definição na lei lida. Para obra de pétrea aberta depois do corte das 09:50, o Codex constrói a parte que lhe foi entregue após o pouso da mudança habilitadora do wrapper/disjuntor. Nesta cópia, o inventário ainda recusa o próprio wrapper. Todo diff pétreo é mão única, com opus final completo e `APROVA-DIFF` antes do merge. O pouso da ACORDA é a dependência da 3b, e a habilitação da pétrea é a dependência de um eventual construtor Codex para esse diff. `x_aval.txt:1`, `CLAUDE.md:293–305`, `app/docs/CORTES.md:681–682`, `bin/codex_pergunta.sh:293–302,355–357,1123–1139`, `.claude/skills/codex-e-agentes/SKILL.md:25–38`

O mapa e o contrato em leitura, a prioridade da PAR, o limite de escopo e a construção depois do pouso da ACORDA são compatíveis com a fila. MENOS-E-MAIS pede conferir antes de construir o que a porta já resolve. Para abrir construtor, mão única exige o dossiê completo. Se houver mudança no wrapper, o contrato de instrumento tem cinco linhas no RELATO e vai uma vez ao Codex pelo wrapper. O pouso do instrumento é próprio, com merge e deploy no mesmo ato. `x_aval.txt:1`, `CLAUDE.md:175–180,233–238`, `app/docs/BACKLOG.md:2006,2539`, `.claude/skills/codex-e-agentes/SKILL.md:16–21`, `.claude/skills/fila-e-dossie/SKILL.md:16–36`, `app/docs/PISTA.md:173–179`, `app/docs/CORTES.md:397`, `app/docs/LEIS.md:133–135`

### Conta e corte dos anexos

As cinco linhas `COLHE-AUTO`, em **turnos / %COTA**, são **18:09** `1 / 0,006`, **18:20** `4 / 0,023`, **18:35** `97 / 0,424`, **19:00** `17 / 0,096` e **19:01** `157 / 0,659`. São 276 de 333 turnos no recorte, com 18 marcados `SUB`. A fonte deduplica mensagens de assistente com `usage`, conta subagentes na mesma janela e soma tokens ponderados, dividindo por 4,1 milhões por padrão. A janela começa no aval e termina antes do seguinte, com teto de 60 minutos. A economia “zero” da troca congelada e a economia futura da 3b ficam [nao verificado]. `x_aval.txt:1`, `x_veraval_antes.txt:2–11`, `x_veraval_fonte.txt:6–11,17–47`

O corte fica em **`bin/codex_pergunta.sh:884`**. `head -c 300000` limita o conjunto da sonda e dos anexos **depois da raspagem**, sem aviso de truncamento nem rc próprio. O `rc 4` da linha anterior é da falha de raspagem. O prompt recebe o arquivo já cortado. O BACKLOG já tem `ANEXO-CORTADO`, só registrado, sem construtor nem data. Cabe referenciá-lo na linha da ESMERIL, mantendo a conduta de somar e dividir os anexos. Na cópia, o nome ESMERIL-DA-FABRICA aparece na linha de outra fatia. O `grep` das 20:10 e a identidade Git da cópia ficam [nao verificado]. `bin/codex_pergunta.sh:873–884,909–911`, `app/docs/BACKLOG.md:3332,3351`, `app/docs/PROMPTS.md:3914–3915`

## 16/12 20:15 · sessao c6b79dd72713 · - · - · origem=Ronald (tmux)

- `rito.py` valida e imprime o comando de abertura, delega a colheita ao escritor existente e manda a sessão executar o próximo. Sua espera roda a `ESPERA_UNICA` e devolve a ação à sessão. `bin/rito.py:41-47,50-83,94-101,115-125`
- A sessão confere os achados do verificador, registra classe, motivo e destino. B3 recebe só procedimento confirmado por chamada, com `.id`, SHA e trava compartilhada. O limiar é uma reprovação final ou três voltas Codex procedentes. Fila e improcedência entram como `descartado`. `.claude/skills/cura-e-selos/SKILL.md:35-57`, `bin/disjuntor.py:151-154,1580-1628,1854-1875`
- LACO compara arquivo de `onde:` e contagem em dois verificadores, ou os mesmos testes vermelhos na inteira de duas voltas. Sem prova não dispara. Quando dispara, segura o construtor até a sessão conferir e aplicar a decisão do Codex leitura. `CLAUDE.md:212-225` [nao verificado]
- RED-CERTO exige conferência do motivo e do mutante pela sessão. Toda alteração pétrea exige mão única, opus final completo e `APROVA-DIFF` no diff do pouso. Para obra pós-0950, a guarda da cópia ainda depende de pousar a mudança do wrapper/disjuntor/selo antes de aceitar o diff no Codex. `.claude/skills/codex-e-agentes/SKILL.md:21-36`, `CLAUDE.md:293-307`, `bin/disjuntor.py:2464-2475,2549-2578`
- Um run por banco continua pelas portas existentes. A volta intermediária devolve `1` para vermelho, `75` para sem vez, `3` quando a suíte não rodou, e escreve `.log`, `.porque`, `.fim`. A inteira de pouso roda pela própria cópia e a prova vincula job e SHA. `CLAUDE.md:171-174`, `bin/volta_intermediaria.sh:63-106`, `bin/suite.sh:863-896`, `.claude/skills/suite-e-pistas/SKILL.md:15-25,46`
- `COLHE-AUTO` pede colher, despachar vagas na ordem e rearmar espera. `RETOMA-VAGA` aparece oferecendo vaga e acionando despacho; o despertador externo aparece no registro, a implementação viva fica [nao verificado]. `app/docs/PROMPTS.md:3795,3896,3899,3907`, `app/docs/BACKLOG.md:2169,2465`
- Para o corte, o `rc 4` e a listagem de nomes/tamanhos são proposta mínima fundamentada na tentativa anterior, substituída por só registrar e dividir. O aval enviado reinscreve o achado na ESMERIL. `bin/codex_pergunta.sh:873-884`, `app/docs/PROMPTS.md:3914-3915`, `app/docs/BACKLOG.md:3332`, `x_aval.txt:1`
- As cinco linhas `COLHE-AUTO` visíveis antes de 19:48 somam 276 turnos, dos quais 18 sub, e 1.208 pontos de `%COTA`; a janela visível semiaberta soma 333 turnos e 1.659 pontos. O denominador dos 62% do aval fica [nao verificado]. `x_veraval_antes.txt:2-10`, `x_veraval_fonte.txt:38-47`
- Uma janela auxiliar de `disjuntor.py:3991-4120` passou do alvo por dez linhas. Leitura apenas. [nao verificado]

## 16/12 20:15 · sessao 5e241ff054df · - · - · origem=Ronald (tmux)

- A sessão colhe com `rito.py colheita`, que usa `colher_rc.colher`, lê o rc do produtor e devolve `proximo=executar-proximo`. O escritor valida a marca V6 por obra, caminho e mtime, toma `lanca.lock` e publica `PROXIMO.md` antes da marca no RELATO. A abertura do rito só imprime o comando. A espera só grava a prova e devolve `proximo=colher`. (`bin/rito.py:41-83`, `bin/rito.py:94-101`, `bin/colher_rc.py:86-134`, `bin/colher_rc.py:137-168`)
- A espera pergunta ao juiz no começo e volta a perguntar a cada 5 s quando há `.rc` recente. Juiz 3 significa pendência. Juiz 1 é defeito. O teto de 300 s encerra a espera com sucesso de transporte. O rc verde consumido ou com plano fresco elegível fica fora. Falta de `r.rc` pode deixar a trava pendurada, pois o ramo exige arquivo existente. OCIOSA só protege a cabeça da raia elegível após 600 s. (`bin/disjuntor.py:3918-3932`, `bin/rc_sem_colher.py:383-411`, `bin/rc_sem_colher.py:630-675`, `bin/rc_sem_colher.py:799-825`, `bin/rc_sem_colher.py:892-926`, `app/docs/BACKLOG.md:1526`)
- Stop valida prova no RELATO e `ESPERANDO`, aplica B4/orçamento, respeita estacionadas e só avisa por borda da fila. B3 bloqueia o merge. (`bin/hook_stop_fila1.py:1842-1928`, `bin/hook_stop_fila1.py:1931-1971`)
- COLHE-AUTO é recebido como aval de colher tudo, despachar pela ORDEM VIVA e rearmar a espera. RETOMA-VAGA vem documentado como despertador e deu despacho de construtor. O cron histórico do host aponta para `/home/ronald/despertador/acorda_code.sh`, fora da cópia. Código literal de emissão e condições exatas [nao verificado]. (`app/docs/PROMPTS.md:3795`, `app/docs/PROMPTS.md:3896`, `app/docs/PROMPTS.md:3899`, `app/docs/PROMPTS.md:3907`, `app/docs/RELATO.md:2493`, `app/docs/RELATO.md:9129`)
- A sessão continua dona do motivo certo do RED, da confirmação de todo achado, da triagem B3 e da aplicação da decisão de LAÇO. A 3b pode consumir aceite já conferido e vinculado ao resultado. Sem prova, devolve divergência. O LAÇO requer mesmo arquivo `onde:` e contagem sem queda ou os mesmos testes vermelhos na inteira por duas voltas. Sem prova, fica suspenso e nenhum construtor abre durante o LAÇO confirmado. (`app/docs/BACKLOG.md:2539`, `.claude/skills/cura-e-selos/SKILL.md:41-50`, `CLAUDE.md:211-220`)
- As cinco linhas COLHE-AUTO anteriores à linha 19:48 somam 276 TURNOS, 18 SUB e 1,208 %COTA. Frente a 1,659 %COTA da janela semiaberta, são 72,8%. A linha iniciada às 19:48 acrescenta 0,327 e avança 19 minutos, o que dá 60,8% se incluída. Os 62% do aval ficam [nao verificado] com o recorte fornecido. A fonte agrega todo uso de assistente, inclusive SUB, até o próximo aval ou o teto de 60 min. (`x_veraval_antes.txt:1-11`, `x_veraval_fonte.txt:18-43`, `x_aval.txt:1`)

## 16/12 20:12 · sessao d83e454bda46 · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar o teste com a base, o mutante e o recorte | onde: app/folha/tests/test_causas.py:833

Sim, a condição muda a resposta. O montador do intermitente casa uma entrada sozinha, a cobertura parcial preserva essa célula e o realizado fica em zero sem par fechado. O leitor entrega a hora e o zero juntos. [escala/utils.py:1691](escala/utils.py#L1691), [escala/utils.py:1352](escala/utils.py#L1352), [ponto/turnos.py:716](ponto/turnos.py#L716), [escala/services/leitor_celula.py:549](escala/services/leitor_celula.py#L549)

Acrescentei o teste pela mesma porta da c11, com a folga parcial e outra parcial furada. A regra (iii) dá `adesao_zero`, com 1 dia previsto e 1 furo. A alteração ficou no teste. [folha/tests/test_causas.py:833](folha/tests/test_causas.py#L833), [folha/causas.py:160](folha/causas.py#L160)

Na prova em memória, a asserção passou com a base. O mutante remove `minutos_realizados > 0` da alternativa que aceita célula com hora. Com ele, a mesma asserção falhou com `falta_real`, 2 dias previstos e 2 furos. O `TestCase` completo pelo vigia e o recorte ficam [nao verificado]. [folha/causas.py:51](folha/causas.py#L51), [folha/tests/test_causas.py:845](folha/tests/test_causas.py#L845)

## 16/12 20:10 · sessao f6d9a19def2f · O10D-EFEITO-PERMUTA-1612-2008 · verificador · origem=Code

RESUMO: vermelho | proximo: decidir se a carta fica em Ausencia com filtro na origem ou em registro documental próprio | onde: app/ponto/services/fechamento.py:911

**Não existe efeito neutro no cadastro.** O catálogo e `TipoAusencia` oferecem só `abona`, `desconta` e `suprime`. `bloqueia_ponto=False` deixa a carta fora do aviso de batida. As células trocadas gravam o dia cedido como folga e o assumido como trabalho. (`app/ponto/catalogo/ausencias.py:44,326`, `app/ponto/models.py:575,589`, `app/ponto/services/aviso_da_batida.py:79`, `app/ponto/portas/celula.py:865`)

**Carta aprovada com um quarto efeito hipotético `neutro`, `parcial=False` e leitores intactos**

| Leitor | Dia cedido | Dia assumido | Linha que decide |
|---|---|---|---|
| Precedência | **Sim.** `permuta` ganha da folga na faixa `atestado`. | **Sim.** Ganha do trabalho. O campo `era_dia_previsto` continua vindo da célula. | `app/ponto/precedencia.py:46,79,363,381,396–407` |
| Grade | **Sim.** Troca `folga` por `ausencia`. | **Sim.** Troca `trabalho` por `ausencia`. Nos dois dias limpa células e órfãs. | `app/escala/utils.py:1310,1332–1345,1379–1381` |
| Fechamento | **Não** no previsto do motor, que já era folga. | **Sim.** O quarto valor cai no `!= DESCONTA` e retira o dia do previsto do motor. | `app/ponto/services/fechamento.py:904–912,940–943` |
| Abono pela grade | **Não** em minutos de abono numa folga com zero previsto. | **Sim**, se faltar realizado. `tipo_dia='ausencia'` abona a diferença entre previsto e realizado, inclusive com efeito `neutro`. | `app/ponto/services/dia_pago.py:422–436`, `app/ponto/services/fechamento.py:1306–1310` |
| Exportação 8792 e 8932 | **Não** com `neutro`. `desconta` entra na 8792 e `abona` entra na 8932. | **Não** com `neutro`. As duas rubricas usam o mesmo filtro por tipo e aprovação, sem testar o previsto da célula. | `app/folha/export.py:87–92,169–181,193–205` |
| `efeito_ausencia` | **Não** diretamente. | **Não** diretamente. Só `ABONA` justifica e só `SUPRIME` retira o previsto neste serviço. O mapa escolhe uma carta por dia antes desse teste e pode encobrir outra ausência se houver sobreposição. | `app/ponto/services/efeito_ausencia.py:48–65`, `app/ponto/turnos.py:2832–2833,2897–2899,2925–2927` |
| Crédito parcial | **Não.** | **Não.** Exige tipo pago e cobertura parcial. | `app/ponto/services/credito_parcial.py:29–31` |
| Motor, pela alimentação do fechamento | **Não** no ramo de falta, abono e DSR, pois o dia já era folga. | **Sim.** Recebe o previsto filtrado e deixa de apurar falta nesse dia se estiver sem trabalho. | `app/ponto/services/fechamento.py:942–951`, `app/ponto/motor_calculo_v2.py:2888–2904` |
| Espelho/PDF | **Sim.** Muda ícone e palavra do dia. | **Sim.** Mesma regra. O quarto efeito cai em `ABONADO` e a palavra sai com “(abonado)”. | `app/ponto/services/espelho.py:325–331,868–873,895`, `app/ponto/services/dia_decidido.py:278,403–404,479–482,523–528`, `app/relatorios/pdf_espelho.py:625–626` |
| Lâmpadas, aviso e pergunta | **Não** há lâmpada a mudar na folga sem marcos. **Não** há novo aviso nem cobrança normal de furo. | **Sim** nas lâmpadas e na pergunta. A ata dispensa marcos apagados e a cobertura integral pode calar a cobrança. **Não** há novo aviso ao registrar a batida. | `app/ponto/services/cartorio.py:872–884`, `app/chamados/juizes.py:522,544–546`, `app/chamados/services/materializacao.py:83–87`, `app/ponto/services/aviso_da_batida.py:79` |

**Divergência.** Semente, catálogo e faixa não neutralizam a carta. A precedência inclui toda ausência não rejeitada e a cobertura da folha inclui toda aprovada. `FORA_DO_8932` resolve só essa rubrica. Para manter a carta em `Ausencia`, é preciso autorizar a exclusão na origem dos fatos do dia e na cobertura que alimenta a folha, hoje protegida pelo aval. (`x_aval.txt:1`, `app/ponto/precedencia.py:273–279,381`, `app/ponto/turnos.py:2613–2616,2897`, `app/ponto/services/fechamento.py:894`, `app/folha/export.py:198`)

**Pergunta.** A carta deve **(a)** ficar em `Ausencia`, autorizando o filtro documental nos pontos de origem que alimentam jornada, folha e cobrança, ou **(b)** ir para um registro documental próprio, revendo a exigência de `Ausencia.tipo='permuta'`? (`x_aval.txt:1`, `app/ponto/precedencia.py:381`, `app/ponto/turnos.py:2613–2616`)

**Menor encaixe se for (a).** Além do filtro, acrescentar o efeito em `TipoAusencia.EFEITO_CHOICES` e `permuta` em `Ausencia.TIPO_CHOICES`. Incluir `permuta` no catálogo de fallback e no cadastro ativo por nova migration com `AlterField` para os dois campos e semente `RunPython` idempotente após a `0080`. O encaixe da carta é dia único, anexo obrigatório, sem bloqueio e sem parcial. O agrupamento do catálogo também precisa de rótulo próprio, pois hoje todo efeito diferente de `abona` aparece como “desconta ou suprime”. (`app/ponto/models.py:575–592,604,665,753`, `app/ponto/catalogo/ausencias.py:87,278,314–323`, `app/ponto/migrations/0052_seed_tipoausencia.py:30–47`, `app/ponto/migrations/0070_alter_ausencia_tipo.py:19`, `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:4`)

Mudam as asserções dos três efeitos, da partição e dos grupos em `app/ponto/tests/test_catalogo_ausencias.py:18,39,56`, e a fábrica da O10-D em `app/ponto/tests/test_o10d_permuta_reciproca.py:75`, que hoje herda carta `declaracao` em espera de `app/ponto/tests/test_o10b_editar_dia_troca.py:106`. Os selos de paridade dos choices, da semente e da API já enumeram suas fontes e devem passar com o cadastro novo. (`app/ponto/tests/test_catalogo_ausencias.py:10–16`, `app/ponto/tests/test_cadastro_tipo.py:14–18`, `app/api/tests/test_api_ausencias_tipos.py:46–51`)

Hash Git, execução dos testes e efeito observado em produção [nao verificado]. [nao verificado]

**CENSO FECHADO deste ponto**

leitores:

- app/ponto/catalogo/ausencias.py:267,293 e app/ponto/models.py:854 — efeito vigente
- app/ponto/turnos.py:2608,2651,2832,2897 e app/ponto/precedencia.py:79,381 — cobertura e precedência
- app/escala/utils.py:1310 e app/escala/services/leitor_celula.py:525,541 — grade e ata
- app/ponto/services/ausencia.py:176 e app/ponto/services/fechamento.py:904,1307 — insumo e fechamento
- app/ponto/services/dia_pago.py:430 e app/folha/export.py:140,169,193 — abono de grade e rubricas
- app/ponto/services/efeito_ausencia.py:48,59 e app/ponto/services/credito_parcial.py:30 — efeitos e crédito
- app/ponto/motor_calculo_v2.py:1187,2888 — pontualidade, falta, abono e DSR
- app/ponto/services/espelho.py:597,603,326,1114 e app/ponto/services/dia_decidido.py:403,523 — espelho e palavra
- app/ponto/services/aviso_da_batida.py:79, app/ponto/services/cartorio.py:872, app/chamados/juizes.py:522,544 e app/chamados/services/materializacao.py:83 — aviso, lâmpadas e pergunta

escritores:

- app/ponto/migrations/0052_seed_tipoausencia.py:33 e app/ponto/services/ausencia.py:1957,1959 — semente e cadastro
- app/ponto/services/ausencia.py:666,776,1132 e app/ponto/tests/test_o10b_editar_dia_troca.py:107 — cartas e aprovação
- app/ponto/portas/celula.py:731,740,867,1161 — células trocadas
- app/ponto/services/cartorio.py:773,880,2183,2386 e app/ponto/portas/celula.py:1742,1757 — ata, lâmpadas e precedência
- app/ponto/services/fechamento.py:1386 e app/ponto/services/dia_pago.py:395 — fechamento e lavratura por dia

## 16/12 20:09 · sessao fd8cc7f5538d · API-RETIDOS-ROTULO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir o RED e os mutantes, seguido do opus verificador | onde: app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:19

Atualizei sete arquivos de teste do censo para `responder_no_app` por instância. Na revalidação, a oferta é `False` no plano inicial e `True` sob a trava. O dublê de `consulta_do_app` ficou no teste que prova a ausência da segunda leitura. Isolei também o teste do relógio padrão com os mesmos dublês do caso vizinho. A contagem dos asserts do selo conferiu. [backfill](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:143) · [consulta](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_e3_degrau_dono_e_porta.py:283) · [selo](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_e4c_f5_duble_conforme.py:89) [nao verificado]

Os casos de formato falharam na base e passaram na candidata. A rodada ampliada passou **218 testes em memória**, com um substituto de `freezegun` para o relógio do backfill e as classes ORM fora da execução. [relógio](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:41) · [esquema](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_e3_c8b_sem_banco.py:107) · [matriz](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_e3_portas_tarefa.py:767) [nao verificado]

- **Ignorar a oferta no backfill** fez o plano devolver `[30, 31]` em vez de `[31]` e reabrir o credor na revalidação. [plano](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:251) · [revalidação](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:150)
- **Propagar a oferta para todas as instâncias do dia** fez o plano devolver `[]` em vez de `[31]`. [asserção](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:251)
- **Retirar a exceção de `absorcao_rejeitada`** produziu `sem_porta_de_sistema:responder/colaborador` em vez de `reabrir_credor`. [asserção](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:277)
- **Retirar a publicação da chave e preservar o cálculo da rota** fez cair as asserções de formato. [instâncias](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_e3_portas_v6_sem_banco.py:53) · [esquema](/home/ronald/wt-codex-api-retidos-rotulo-200703/app/chamados/tests/test_e3_c8b_sem_banco.py:107)

Suíte completa, ORM e produção [nao verificado]. [nao verificado]

## 16/12 20:03 · sessao 07a97ae8a42c · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir os REDs e mutantes, depois Opus verificar | onde: app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:376

Os cinco testes novos passaram na candidata e falharam por asserção na base `7b1c25fb4cb7303054ece6493a2beb6b329a0f91`. Os quatro mutantes falharam nos testes correspondentes. Também passaram 54 testes das catracas em memória. Suíte Django com banco, concorrência em PostgreSQL e efeito em produção [nao verificado]. `app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:376` · `app/core/tests/test_medida_turno_do_par.py:492` · `app/ponto/tests/test_contract_no_batida_date.py:465`

| Decisão | Causa, cura e leitores | Motivo do RED |
|---|---|---|
| B1 | A classificação já excluía A sem código, mas o selo ainda contava sua HE desconhecida. A medição e a recusa das portas agora leem o mesmo critério. POST e `--aplicar` emitiram somente B com `0150=50` e uma pauta de A. Com código em A, as duas portas emitiram zero TXT. `app/folha/export.py:986` · `app/folha/porta_export.py:576` · `app/folha/porta_export.py:1579` · `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219` | A reaparece em `sem_medida_he` e torna o selo vermelho. `app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:376` |
| B3 | A conferência de emissão barrava o ensaio. O ensaio valida o layout e gera um `NOVO` com `0150=50` por empresa entregue ou paga, com zero registros novos. O comparador continua lendo o vigente e `--aplicar` continua vetando essas competências na fatia elegível. `app/folha/management/commands/regerar_txt_dominio.py:129` · `app/folha/management/commands/regerar_txt_dominio.py:169` · `app/folha/export.py:743` | Saem zero arquivos em vez de dois, um para cada competência da fixture. `app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:403` |
| B4 | O rollback da emissão levava a pauta junto. POST e comando agora chamam o escritor existente depois de encerrar a transação da emissão. O comando relata o `OSError` por empresa, segue o lote e relança o primeiro erro ao final. Os testes preservaram 8 h no mensal e na diária, uma raiz com motivo, duas batidas e uma escala. A empresa seguinte emitiu. `app/folha/views.py:127` · `app/folha/porta_export.py:1539` · `app/folha/management/commands/regerar_txt_dominio.py:82` · `app/folha/management/commands/regerar_txt_dominio.py:232` | A pauta cai de uma para zero tanto na falha de `makedirs` quanto na falha de registro pelo POST. `app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:431` · `app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:446` |
| B4, repetição | O escritor comparava só o último bloco. Agora compara todos os blocos completos ativos da raiz. O fechamento também usa esse escritor. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:92` · `app/ponto/services/fechamento.py:1218` | HE → previsto → mesma HE volta a gerar três blocos em vez de dois. `app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:473` |

**Mutantes contra a candidata**

B1, medir todos os elegíveis classificados. `app/folha/porta_export.py:575`

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -575,6 +575,5 @@
     ids_classificados = {it['colaborador_id'] for it in itens}
-    ids_impedidos = {it['colaborador_id'] for it in itens if it['motivo'] in _IMPEDIMENTOS_INDEPENDENTES_DO_TXT}
     sem_medida_he.extend({'colab': cid, 'motivo': 'sem fechamento para a classificação'}
                          for cid in sorted(elegiveis_he - ids_classificados))
-    ids_a_medir = (elegiveis_he & ids_classificados) - ids_impedidos
+    ids_a_medir = elegiveis_he & ids_classificados
     dias_elegiveis_he = {}
```

B3, voltar a conferir a emissão no ensaio. `app/folha/management/commands/regerar_txt_dominio.py:172`

```diff
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -172,4 +172,3 @@
                         break
-                if linhas and o['aplicar']:
-                    recusa = conferir_emissao_he(e, MES, ANO, conteudo, travar=True)
+                    recusa = conferir_emissao_he(e, MES, ANO, conteudo, travar=o['aplicar'])
                     if recusa:
```

B4, publicar o aviso dentro da transação da emissão. `app/folha/porta_export.py:1543`

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -1543,7 +1543,7 @@
     avisos = {}
-    try:
-        with transaction.atomic():
+    with transaction.atomic():
+        try:
             yield avisos
-    finally:
-        if avisos:
-            publicar_avisos_consulta_do_txt(empresa_id, mes, ano, avisos, elegiveis)
+        finally:
+            if avisos:
+                publicar_avisos_consulta_do_txt(empresa_id, mes, ano, avisos, elegiveis)
```

B4, comparar só o último bloco. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:100`

```diff
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -99,3 +99,3 @@
             cabeca_antiga = f'{chave}. Motivo: {motivo}. {fecho}'
-            for bloco in blocos:
+            for bloco in blocos[-1:]:
                 if any(cancelado_em is not None for _, cancelado_em in bloco):
```

## 16/12 20:03 · sessao 974ffe4dd4a3 · API-RETIDOS-ROTULO · construtor · origem=Code

RESUMO: vermelho | proximo: Code conferir o RED, os mutantes e os testes de formato | onde: app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:19

A tarefa publica `responder_no_app` por instância e usa esse campo para atribuir a porta ao colaborador. O backfill lê a oferta publicada em ambos os planejamentos. A instância com `absorcao_rejeitada` continua candidata a `reabrir_credor`, mesmo quando a tarefa exibe `Responder`. Retirei `LavrarFuroSemCanalRotulosTest` e seu import de `StringIO`. `app/chamados/services/tarefa_do_dia.py:815` `app/chamados/management/commands/backfill_fio_morto_e4b.py:90,447,532` `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:183`

**RED observado em memória**

- Na base, a consulta injetada interrompeu o plano. Com a cura, o plano terminou com apenas a irmã do histórico em `reabrir_credor`. `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:241`
- Na base, a absorção rejeitada com carimbo vigente saiu como `sem_porta_de_sistema`. Com a cura, a mesma pergunta entrou em `reabrir_credor` e conservou `porta_app` com dono `colab`. `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:236,256`
- Os dois testes novos e os quatro controles de recusa, bang e limbo passaram. Como `freezegun` estava indisponível, usei um substituto em memória para fixar o relógio dos controles antigos. `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:86,93,160,172,241,256`

**Testes de formato preservados** [nao verificado]

| Teste ou dublê | Valor esperado com a publicação nova | [nao verificado]
|---|---|
| Dublê em `test_backfill_ato_do_dia_rotulos.py:19`, usado nos testes das linhas 41, 113 e 145 | `True` na oferta simulada. Na revalidação, `False` no plano inicial e `True` sob trava. | [nao verificado]
| Comparações em `test_e3_portas_v6_sem_banco.py:53,83,95` | `responder_no_app=False` nas instâncias comparadas. As asserções anteriores de rota e dono passaram. |
| Esquema em `test_e3_c8b_sem_banco.py:107` | Incluir a chave `responder_no_app`. |
| Comparações em `test_e3_portas_tarefa.py:550,767` | `True` na linha 550 e `False` na linha 767. As duas matrizes passaram com esses valores acrescentados aos esperados apenas em memória. |
| Dublês em `test_e4b_classe_e_memoria.py:618` e `test_e4b_c4_orm_protocolo.py:115` | `False`. Os dois casos passaram com a leitura da chave ausente como falsa. |

O recorte ampliado registrou 14 falhas de formato, contando subtestes, e dois erros de importação por Django indisponível. Suíte completa, ORM e produção [nao verificado]. `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:19` `app/chamados/tests/test_e3_portas_v6_sem_banco.py:53,83,95` `app/chamados/tests/test_e3_c8b_sem_banco.py:107` `app/chamados/tests/test_e3_degrau_dono_e_porta.py:287` `app/chamados/tests/test_e3_portas_tarefa.py:21`

**Mutantes executados em memória**

1. O backfill ignora a oferta publicada. `test_plano_usa_oferta_da_instancia_sem_segunda_consulta` falhou com `[30, 31]` em vez de `[31]`. `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:251`

```diff
--- a/app/chamados/management/commands/backfill_fio_morto_e4b.py
+++ b/app/chamados/management/commands/backfill_fio_morto_e4b.py
@@ -91,7 +91,7 @@
     # A oferta da tarefa substitui a reabertura quando o escritor pode receber a resposta.
     responder_no_app = {
         i['pergunta_id'] for i in t['instancias']
-        if i.get('responder_no_app') and i['razao'] != 'absorcao_rejeitada'
+        if False
     }
     atos, pids, humanos = [], {}, []
     for p in (PerguntaDisputa.objects.filter(disputa__colaborador=colab, data_evento=dia)
```

2. A oferta vale para o dia inteiro. `test_plano_usa_oferta_da_instancia_sem_segunda_consulta` falhou com `[]` em vez de `[31]`. `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:251`

```diff
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -818,6 +818,8 @@
             any(a['acao'] == RESPONDER and a['de'] == COLABORADOR for a in i['acoes'])
         )
     colab_tem_porta = any(i['responder_no_app'] for i in out['instancias'])
+    for i in out['instancias']:
+        i['responder_no_app'] = colab_tem_porta
     terminais = alimentacao.get('ancoras_terminais', ())
     admin_alcancavel = [
         (a, i['pergunta_id']) for i in out['instancias'] for a in i['acoes']
```

3. O backfill ignora `absorcao_rejeitada`. `test_absorcao_rejeitada_com_carimbo_vigente_continua_no_plano` falhou com `sem_porta_de_sistema:responder/colaborador` em vez de `reabrir_credor`. `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:277`

```diff
--- a/app/chamados/management/commands/backfill_fio_morto_e4b.py
+++ b/app/chamados/management/commands/backfill_fio_morto_e4b.py
@@ -91,7 +91,7 @@
     # A oferta da tarefa substitui a reabertura quando o escritor pode receber a resposta.
     responder_no_app = {
         i['pergunta_id'] for i in t['instancias']
-        if i.get('responder_no_app') and i['razao'] != 'absorcao_rejeitada'
+        if i.get('responder_no_app')
     }
     atos, pids, humanos = [], {}, []
     for p in (PerguntaDisputa.objects.filter(disputa__colaborador=colab, data_evento=dia)
```

## 16/12 20:02 · sessao 70d9e355b093 · O10D-RESPOSTAS-V2-1612-2000 · verificador · origem=Code

RESUMO: vermelho | proximo: decidir o efeito da carta permuta na jornada e na folha | onde: x_aval.txt:4

**1. As duas divergências anteriores ficaram respondidas.** As quatro cartas ficam fora da regra (2) e passam por validação própria. A fatia 1 fecha com RED e recusa na fonte, a tela do admin fica na fatia 2 e o app nativo fica fora da obra. Mesmo dia já é recusado. Falta acertar a mensagem, a docstring, o teste e o BACKLOG da cópia. (x_confere_anterior.md:1, x_aval.txt:3–5, app/ponto/portas/celula.py:1068,1096, app/ponto/tests/test_o10d_permuta_reciproca.py:323, app/docs/BACKLOG.md:2780)

**2. Tipo gravado.** A cópia não define `Ausencia.tipo='permuta'`. `troca_turno` é de `Justificativa`, inclusive no contrato da API. Nos testes, `_cartas` chama a fábrica da O10-B, que grava as quatro como `declaracao`, `aguardando_decisao`, em nome do admin de teste. A porta recebe os registros prontos. O par simples exige documento e recusa rejeitadas, sem exigir tipo nem aprovação. O10-C-SOLO prevê dois anexos fornecidos pelo admin. Tipo ativo e cartas em produção [nao verificado]. (app/ponto/models.py:130,665, app/ponto/catalogo/ausencias.py:87, app/api/views.py:1959,2001, app/ponto/tests/test_o10d_permuta_reciproca.py:45,75, app/ponto/tests/test_o10b_editar_dia_troca.py:106, app/ponto/portas/celula.py:838,851,1104, app/docs/PROMPTS.md:1907)

O menor caminho para um `Ausencia.tipo` novo é cadastrar `permuta` ativo, de dia único e com anexo obrigatório. O cadastro vivo dispensa migration de esquema e mudança de `choices`. Para distribuir o tipo de forma versionada, acrescente a semente e uma migration de dados. Se alterar os `choices` estáticos, registre também o `AlterField`. Esse encaixe é técnico. O efeito exige lei: `abona` entra no fechamento e na rubrica 8932, `desconta` entra como falta e `suprime` retira o previsto. Mesmo com `bloqueia_ponto=False`, a precedência padrão classifica o tipo novo na faixa de atestado. (app/ponto/models.py:575,753, app/ponto/views_tipos_ausencia.py:64,94, app/ponto/catalogo/ausencias.py:267, app/ponto/services/ausencia.py:381,610, app/ponto/migrations/0052_seed_tipoausencia.py:30, app/ponto/migrations/0070_alter_ausencia_tipo.py:19, app/ponto/services/fechamento.py:904, app/folha/export.py:169,193, app/ponto/precedencia.py:76,381, CLAUDE.md:193–201)

**Divergência.** A carta `permuta` aprovada deve **(a)** servir só de prova, sem efeito na jornada ou folha, ou **(b)** abonar o dia como ausência aprovada, inclusive na 8932? (x_aval.txt:4, app/docs/PROMPTS.md:2015, app/ponto/models.py:575, app/folha/export.py:193)

**3. Regra (2).** O juiz existente resolve: consultar as quatro células, excluir os quatro IDs e usar `esta_aberta` para as duas esperas, além de `aprovada`. A consulta já descarta rejeitadas e devolve as linhas para avisar colaborador, dia, tipo e status. Na cópia, ela só consulta os dias assumidos e projeta o tipo. Pelo aval, atestado aprovado no dia cedido também barra. A L-089 trata do efeito da ausência no dia previsto e é compatível com essa recusa. (x_aval.txt:4, app/ponto/portas/celula.py:1015, app/ponto/turnos.py:2972, app/ponto/models.py:715, app/ponto/services/ausencia.py:1030, app/docs/LEIS.md:123)

**4. Avisos e testes.** Hoje a recíproca lista **sem documento → rejeitada** e aceita espera com anexo. O par simples verifica **rejeitada → sem documento**. Para a recíproca, o encaixe é acumular **espera** (“carta da permuta ainda nao aprovada pelo DP”) **→ sem documento → rejeitada**, antes da primeira escrita. Usam `declaracao` em espera como sucesso os testes G01–G03, o de ordem das travas e o de pós-commit da O10-D, além dos testes de par simples na O10-B. (x_aval.txt:4, app/ponto/portas/celula.py:851,1130, app/ponto/tests/test_o10d_permuta_reciproca.py:130,150,162,379,477, app/ponto/tests/test_o10b_editar_dia_troca.py:106,146,239)

**5. Lei viva.** Nos trechos lidos, juiz único, escrita pela porta e `!` de escala são compatíveis com a entrega. A L-111 trata de função que perdeu o último chamador. O corte da recusa administrativa trata de criar, editar e aprovar ausência. O literal integral de 09/11 [nao verificado]. (CLAUDE.md:126,189, app/docs/LEIS.md:60,139, .claude/skills/cura-e-selos/SKILL.md:23, app/docs/CORTES.md:497,597)

**CENSO FECHADO da cura**

leitores:

- app/ponto/portas/celula.py:1015,1104,1147 — sobreposição, cartas e repetição do ato
- app/ponto/turnos.py:2931,2950 e app/ponto/models.py:715 — cobertura, interseção e estado
- app/ponto/catalogo/ausencias.py:267, app/api/views.py:1823 e app/ponto/forms.py:61 — tipo vigente
- app/ponto/precedencia.py:381, app/escala/utils.py:1310, app/ponto/services/fechamento.py:904, app/folha/export.py:193 e app/ponto/services/aviso_da_batida.py:79 — efeitos do tipo
- app/ponto/tests/test_o10d_permuta_reciproca.py:83 — chamador da recíproca na cópia

escritores:

- app/ponto/services/ausencia.py:666,1091,1946 — criação, estado e cadastro de tipo
- app/ponto/tests/test_o10b_editar_dia_troca.py:106 — cartas dos testes
- app/ponto/portas/celula.py:1161,867,731 — duas trocas e quatro edições pela porta
- app/ponto/portas/celula.py:743,878,1168,1182 — trilhas e avisos

## 16/12 20:01 · sessao aef00f935758 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os REDs pelas portas e a suíte, depois conferir com o opus | onde: app/ponto/tests/test_par_pelo_turno_v6_volta17_portas.py:32

- **A1.** O feriado simples era condição para manter o marco após o `sim`. Com janela vigente, base e ponta agora usam as 07h antes e depois da decisão em dia comum. Em memória, T ficou em 1.020 min, a base ficou em 660 min, a pendência caiu de 360 para zero e a HE passou de 0/0 para 120/240. O mutante voltou a pagar 120/180. O controle em feriado simples passou. A publicação alimenta o Espelho e a Gestão, cujo `sim` dispara a relavra. `app/ponto/motor_calculo_v2.py:3399` · `app/ponto/motor_calculo_v2.py:2147` · `app/ponto/services/espelho.py:430` · `app/ponto/services/gestao_he.py:426` · `app/ponto/portas/he.py:255`
- **A2.** O par fechado das 12h–16h escondia o aberto das 05h porque o fechamento consultava só o último turno. A borda agora cruza todos os `Turno.aberto` julgados com o dia financeiro da fatia. Em memória, a apuração manteve 4 h e entregou as três marcas ao ramo que veta a lavra e chama a Pauta. O mutante entregou zero marcas. O teste do POST exige zero processados, 4 h preservadas no mensal e na diária e uma pauta com as três marcas. `app/ponto/services/fechamento.py:602` · `app/ponto/services/fechamento.py:649` · `app/ponto/services/fechamento.py:1200` · `app/ponto/tests/test_par_pelo_turno_v6_volta17_portas.py:64`
- **A3.** A dupla distância apagava o C9 no juiz. O caminho elegível agora sinaliza pelo teto declarado, e a L-084 continua afastando a janela no motor. Em memória, o par 15h–11h fechou com C9 960/1.200, T 1.200 e HE 0/0. O mutante fechou sem C9. Os controles no teto, no ciclo 6x1 e na competência 10 passaram. O motor usa o sinal para reter a HE automática e a lista de teto lê o mesmo C9. `app/ponto/turnos.py:61` · `app/ponto/motor_calculo_v2.py:1069` · `app/ponto/motor_calculo_v2.py:1890` · `app/ponto/motor_calculo_v2.py:2182` · `app/ponto/services/teto_na_lista.py:93` · `app/ponto/tests/test_par_pelo_turno_v6_volta17.py:11`

**Verificação local.** Passaram 25 casos em memória com dublês e 54 testes de análise estática. Os três mutantes abaixo foram aplicados individualmente em memória e cada um fez falhar apenas seu caso. Execução dos testes A1 e A2 pelas portas Django, suíte inteira e certificação pelo Code e pelo opus [nao verificado]. O Python disponível não carrega `django.test`. `app/ponto/tests/test_par_pelo_turno_fronteira.py:63` · `app/ponto/tests/test_contract_no_batida_date.py:466` · `app/core/tests/test_medida_turno_do_par.py:511` · `app/ponto/tests/test_par_pelo_turno_v6_volta17_portas.py:5`

**A1 — restaura a condição de feriado simples**

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3398,14 +3398,16 @@ class Motor12x36(MotorBase):
                 periodo.entrada, periodo.saida, _j=padrao, com_base_da_he=True)
             marco_da_ponta = _s_he
             if (periodo.c9 is not None and _s_he == periodo.saida
-                    and (periodo.he_retida_c9 or autorizado)
                     and (not janela or not janela['saida_ativa'] or janela['marco_saida'] is None)):
                 from ponto.janela_he import marco_de_saida
 
                 c9 = periodo.c9
-                marco_da_ponta = marco_de_saida(
-                    periodo.saida, c9['hi'], c9['hf'], periodo.entrada, c9['data_turno']) or _s_he
-                if janela:
+                feriado_simples = (janela and self.eh_feriado(dia_decisao)
+                                   and not self._feriado_dobra_no_dia(dia_decisao))
+                if periodo.he_retida_c9 or (autorizado and feriado_simples):
+                    marco_da_ponta = marco_de_saida(
+                        periodo.saida, c9['hi'], c9['hf'], periodo.entrada, c9['data_turno']) or _s_he
+                if feriado_simples:
                     _s_he = marco_da_ponta
             e_base = min(e, periodo.saida)
             s_base = min(max(_s_he, e_base), periodo.saida)
```

**A2 — volta a consultar só o último turno**

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -599,13 +599,12 @@ def apurar_por_fatia(colab, ini, fim, batidas, escalas, celulas, montar_motor, *
                     if elegivel:
                         creditados = (*r_fatia.periodos, *r_fatia.periodos_ft)
                         periodos_he.extend(creditados)
-                        entradas_abertas = {t.entrada.timestamp for t in turnos_da_fatia if t.aberto}
-                        if entradas_abertas:
+                        if turnos_da_fatia and turnos_da_fatia[-1].aberto:
+                            entrada_aberta = turnos_da_fatia[-1].entrada.timestamp
                             dias_pendentes = {
                                 r_fatia.dia_da_jornada[id(p)] for p in creditados
-                                if p.turno_aberto and p.entrada in entradas_abertas
-                                and dias_civis[p.entrada] > fatia_fim
-                                and r_fatia.dia_da_jornada[id(p)] in _dias_da_fatia
+                                if p.turno_aberto and p.entrada == entrada_aberta
+                                and dias_civis[entrada_aberta] > fatia_fim
                                 and motor.eh_feriado(r_fatia.dia_da_jornada[id(p)])
                             }
                             if dias_pendentes:
```

**A3 — repõe a dupla distância no sinalizador**

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -63,7 +63,12 @@ def _sinalizar_teto_do_par(entrada, saida, marcos, data_turno):
     vao_s = (saida.timestamp - entrada.timestamp).total_seconds()
     if not declarado or vao_s <= teto_s:
         return
+    from ponto.motor_calculo_v2 import MotorBase
+
     hi, hf = marcos[:2]
+    if (_dist_marco(entrada.timestamp, [hi]) > MotorBase.CADASTRO_NAO_DESCREVE_MIN
+            and _dist_marco(saida.timestamp, [hf]) > MotorBase.CADASTRO_NAO_DESCREVE_MIN):
+        return
     saida._c9_fechado = {
         'data_turno': data_turno, 'entrada': entrada, 'saida': saida, 'hi': hi, 'hf': hf,
         'teto_min': teto_s / 60, 'vao_min': vao_s / 60, 'estado': 'fechado_acima_do_teto',
```

_3380 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
