# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 16:55** · publicado em **11/12/2026 16:54** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 11/12 16:55 · sessao 22ad8de0b26e · - · - · origem=Ronald (tmux)

- **JV1-MERGE-FILA** — O envelope deixa duas pontas de fora nos cortes 2 e 28. O registro de 7/7 empresas no corte 21 é histórico. Impacto atual e delta por rubrica ficam `PENDENTE-SONDA`. `app/ponto/services/fechamento.py:793`, `app/ponto/services/fechamento.py:854`.
- **O10** — O censo registrou 16 lançamentos, 12 aprovados e 2 registros datados de outubro. Outra sonda publicou 12 dias com ausência aprovada de troca na competência 11. O TXT agrupa a 0200 por colaborador e competência. Distintos e erro atribuído aos dias ficam `PENDENTE-SONDA`. `app/docs/RELATO-ARQUIVO.md:19789`, `app/docs/RELATO-ARQUIVO.md:46683`, `app/folha/export.py:224`.
- **O277** — A medição histórica encontrou 3 colabs, 3 dias e 35,64 h de dobra intermitente na 10 então aberta. A cura S6 mediu 5 colabs e 7 dias na sombra da 11, com 0200 estável no TXT simulado. O alcance SDF aguarda o cadastro e a conciliação das rubricas. `PENDENTE-SONDA`. `app/docs/RELATO-ARQUIVO.md:902`, `app/docs/RELATO-ARQUIVO.md:45027`, `app/docs/RELATO-ARQUIVO.md:45028`, `app/docs/BACKLOG.md:1745`.
- **INTERVALO-DECLARADO** — A 10 tinha 84 colabs, 132 dias e 131,4 h de intra indenizada no recorte pedido. `OBRA` pelo corte de alcance. Delta causal da aprovação e erro exportado [nao verificado]. `app/docs/CORTES.md:424`.

Enviei à coordenação sondas ORM para as quatro linhas, com escopo por competência e saída agregada. [nao verificado]

## 11/12 16:53 · sessao 5dcd9f618cb4 · - · - · origem=Ronald (tmux)

- **O243** tem 5/7 famílias com censo declarado. Faltam ausência/férias e folha/export. O placar estrutural é 19/20. O ranking dos 30 testes e as certidões GUARDA/ANDAIME continuam [nao verificado]. A medida de duração pertence à suíte de testes. `bin/esmeril_familias.py:35`, `bin/esmeril_familias.py:55`, `app/docs/TICKETS.md:30`, `app/docs/BACKLOG.md:1658`, `bin/suite.sh:895`.
- **INTERMITENTE-K-FORA-DO-DNA** depende da sonda de sensibilidade que varia uma pausa por modelo usando o vínculo oficial do dia. A largura da janela usa o maior `K`. O efeito em TXT e o de edições históricas continuam [nao verificado]. `app/escala/utils.py:1441`, `app/escala/utils.py:1483`, `app/escala/utils.py:1519`, `app/ponto/management/commands/gerar_celulas.py:104`.
- **ESMERIL-SEM-BORDA** depende da sonda que mede batidas perdidas nas frações finais do dia, falso “já bateu” à meia-noite e os dias de ausências anteriores à abertura da janela que o painel omite. O relatório identificou dez sítios. A incidência do access log e as demais janelas continuam [nao verificado]. `app/docs/RELATO-ARQUIVO.md:47581`, `app/ponto/services/dia_do_colab.py:57`, `app/ponto/services/abriu_nao_bateu.py:165`, `app/ponto/views.py:1024`.
- **ESMERIL-SEM-DIAS-PREVISTOS** tem dois colaboradores e nove dias a mais no recorte histórico da competência 08. A sonda para 10/11 confronta o gravado com `CelulaDia.trabalha=True`, identifica os dias atribuíveis entre os contadores e mantém nulos explícitos. O efeito monetário em 10/11 permanece [nao verificado]. `app/docs/RELATO-ARQUIVO.md:47572`, `app/docs/RELATO-ARQUIVO.md:47586`, `app/docs/BACKLOG.md:1592`, `app/ponto/services/fechamento.py:1291`.

## 11/12 16:53 · sessao 086821181ff5 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: achado | proximo: confirmar os aliases efetivos do deploy | onde: app/escala/models.py:798

### 1. Aliases e chamadores

**Nenhum caminho da cópia destinado a produção grava `TipoEscala` em um alias diferente de `default`.** Os dois perfis de produção versionados declaram apenas esse alias. (`app/config/settings/saas.py:83`, `app/config/settings/prod.py:9`, `app/core/portas.py:477`, `app/escala/services/cadastro_tipo.py:134`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/services/cadastro_tipo.py:411`, `app/escala/services/cadastro_tipo.py:425`, `app/escala/services/cadastro_tipo.py:472`)

| Perfil | Aliases declarados |
|---|---|
| `config.settings.saas`, padrão do WSGI, ASGI e `manage.py` | `default`. A separação dos tenants é por schema na conexão PostgreSQL. (`app/config/wsgi.py:14`, `app/config/asgi.py:14`, `app/manage.py:9`, `app/config/settings/saas.py:20`, `app/config/settings/saas.py:68`, `app/config/settings/saas.py:83`, `app/config/settings/saas.py:93`) |
| `config.settings.prod`, perfil on-prem | `default`, com banco `juliani`. (`app/config/settings/prod.py:9`, `app/config/settings/prod.py:33`) |
| `config.settings.ci` e `config.settings.ci_tenants` | `ci` declara `default` e `calendario`, com `TEST.NAME` distintos. `ci_tenants` ativa os dois com `C56_DOIS_ALIASES=1` e declara só `default` no outro ramo. (`app/config/settings/ci.py:8`, `app/config/settings/ci.py:28`, `app/config/settings/ci_tenants.py:7`, `app/config/settings/ci_tenants.py:17`) |

Chamadores de gravação encontrados na cópia:

| Chamador | Gravação de `TipoEscala` |
|---|---|
| Wizard, criação e edição | `salvar_tipo` → `tipo.save()`. (`app/escala/urls.py:26`, `app/escala/urls.py:27`, `app/escala/views_wizard.py:109`, `app/escala/services/cadastro_tipo.py:309`) |
| Aceite de folga no chamado de limbo | `aceitar_sugestao` → `salvar_tipo` → `tipo.save()`. (`app/chamados/views.py:435`, `app/chamados/services/limbo_folgas.py:88`, `app/chamados/services/limbo_folgas.py:93`, `app/escala/services/cadastro_tipo.py:309`) |
| Django admin | `salvar_tipo_no_admin` → `tipo.save()`. (`app/escala/admin.py:15`, `app/escala/services/cadastro_tipo.py:411`) |
| Cópia pela UI | `copiar_tipo` → `TipoEscala.objects.create(...)`. (`app/escala/views.py:151`, `app/escala/services/cadastro_tipo.py:425`) |
| Comando `ajustar_escalas_auto` | `aplicar_no_vinculo` → `derivar_template` → `derivar_tipo` → `novo.save()`. (`app/escala/management/commands/ajustar_escalas_auto.py:95`, `app/escala/services/escala_auto_executor.py:102`, `app/escala/services/escala_auto_executor.py:84`, `app/escala/services/cadastro_tipo.py:472`) |
| Comando `diff_reclassificar_partido`, com opção `--aplicar` | `reclassificar_base` → `tipo.save(update_fields=['tipo_base'])`. (`app/ponto/management/commands/diff_reclassificar_partido.py:45`, `app/ponto/management/commands/diff_reclassificar_partido.py:255`, `app/escala/services/cadastro_tipo.py:134`) |
| Fixture `FolhaOnlineAliasesC56Test.setUpTestData` | `TipoEscala.objects.using(alias).create(...)` para `default` e `calendario`. É o único chamador encontrado que grava esse modelo em `calendario`. (`app/ponto/tests/test_folha_online_defasagem.py:43`, `app/ponto/tests/test_folha_online_defasagem.py:55`, `app/ponto/tests/test_folha_online_defasagem.py:69`) |

### 2. Censo de modelos

**Zero outros modelos com o mesmo desenho.** A varredura da AST da cópia encontrou somente `TipoEscala.save()` executando `full_clean()` antes de `super().save()`. As demais chamadas de aplicação a `full_clean()` ficam em views ou serviços de `Comunicado`, `Sindicato`, `AgendamentoFerias` e `Ausencia`. (`app/escala/models.py:761`, `app/escala/models.py:798`, `app/escala/models.py:799`, `app/comunicados/views.py:154`, `app/core/views_config.py:332`, `app/core/views_config.py:351`, `app/ferias/services.py:785`, `app/ponto/services/ausencia.py:533`)

### 3. Onde mordeu

**A única ocorrência comprovada é a recusa na fixture da c59.** Segundo o anexo, a fixture gravou `pk=7601` e `codigo='C56-6X1'` em `default` e repetiu os valores em `calendario`. A validação consultou `default` e levantou `ValidationError` para os dois campos antes do `INSERT`. Os bancos de teste foram descartados separadamente. A fixture da cópia usa PK e código distintos por alias. (`x_erro_c59.txt:814`, `x_erro_c59.txt:826`, `x_erro_c59.txt:832`, `x_erro_c59.txt:841`, `app/config/settings/ci.py:13`, `app/ponto/tests/test_folha_online_defasagem.py:69`)

No perfil de produção versionado, falta a condição que disparou essa recusa, pois leitura e gravação têm um único alias configurado. A configuração efetiva do deploy e qualquer gravação recusada ou aceita incorretamente em produção ficam **[nao verificado]**. (`app/config/settings/saas.py:83`, `app/config/settings/prod.py:9`, `app/escala/models.py:798`)

### 4. Origem, leitores e RED

O item da cura em produção é condicional à ocorrência em produção, que fica **[nao verificado]**. A origem do RED observado é `TipoEscala.save()`. Na fixture, o tipo alimenta `EscalaColaborador.tipo_escala`, e os testes consomem esse vínculo para conferir a partição da folga e a leitura das folgas no alias do ato. O RED descrito no anexo é repetir PK e código nos dois bancos e observar a recusa na segunda criação. A reexecução desse RED no ORM fica **[nao verificado]**. (`app/escala/models.py:798`, `app/ponto/tests/test_folha_online_defasagem.py:74`, `app/ponto/tests/test_folha_online_defasagem.py:100`, `app/ponto/tests/test_folha_online_defasagem.py:116`, `x_erro_c59.txt:826`)

## 11/12 16:53 · sessao 24ec57bbae40 · - · - · origem=Ronald (tmux)

- **JUIZ-DE-DONO-DO-DIA — PENDENTE-SONDA.** 787 perguntas em 394 dias-colab foram medidas em 27/10. Para recensear, filtre `PerguntaDisputa` pelas vias `VIA_ADESAO` e `VIA_CADASTRO_FOLGA` e pelas janelas da empresa. Confirme a vitalidade com `pergunta_viva` e conte os pares sem classificação publicada em `dias_na_lista`. A contagem de colabs distintos e o dinheiro errado exportado seguem [nao verificado]. `app/docs/RELATO-ARQUIVO.md:49373`, `app/chamados/models.py:4058`, `app/chamados/juizes.py:971`, `app/escala/services/cadastro_realidade.py:1245`.
- **O54 — PENDENTE-SONDA.** O mapa atribui 4 dias à competência 11. A triagem posterior cita outros dois dias civis em novembro, que precisam ser enquadrados pela janela de cada empresa. O E6 mede `ESTRUTURA`, categoria mais ampla que O54. Para o resíduo, filtre as divergências por leitores de turno e de pagamento, depois cruze colabs com o TXT vigente. O TXT dá delta mensal por rubrica. A atribuição causal desses deltas à O54 segue [nao verificado]. `app/docs/RELATO.md:1612`, `app/docs/RELATO.md:696`, `app/core/espelho_verdade.py:76`, `app/ponto/management/commands/e6_oraculo.py:331`, `app/folha/porta_export.py:26`, `app/folha/export.py:224`, `app/folha/export.py:310`, `app/folha/export.py:661`, `app/folha/export.py:795`.
- **FIO-E0-V4-E3-LEITORES — PENDENTE-SONDA para o resíduo pedido.** Os 232 pares são o universo histórico. O BACKLOG registra absorção pelo commit `90f3fa66b` e retirada do item de silêncio de E3, que pertence à SILENCIO-VENCIDO-VOLTA. A sonda pode comparar `qs_na_fila` e a lista padrão pela diferença simétrica, verificar a face `verbos` da tarefa nos mesmos chamados e agregar pela competência do chamado. `app/docs/BACKLOG.md:2542`, `app/docs/BACKLOG.md:2553`, `app/docs/RELATO-ARQUIVO.md:58186`, `app/chamados/services/painel.py:188`, `app/chamados/services/painel.py:328`, `app/chamados/services/tarefa_do_dia.py:801`.
- **SILENCIO-VENCIDO-VOLTA — PENDENTE-SONDA.** O histórico registra 12 chamados em cobrança que o contador incluía e a lista omitira. Consulte `qs_na_fila` com `silenciado_ate__lte=agora`, conserve os chamados cujo verbo é `HISTORICO` e use `competencia_do_chamado` para agregar colabs e pares dia-colab das competências 10 e 11. `app/docs/BACKLOG.md:915`, `app/chamados/services/verbos.py:51`, `app/chamados/services/painel.py:328`, `app/chamados/juizes.py:2668`.
- **O58 — PENDENTE-SONDA.** O censo registra 1.709 espelhos livres sem hash. O total de espelhos sem hash era 1.716 de 1.720, incluindo sete PDFs emitidos por competência. A sonda de `RegistroPDFAuditavel` deve selecionar `ESPELHO_LIVRE` com hash nulo ou vazio e intersectar as datas de cada registro com a janela da empresa. A trilha nova mede as emissões registradas. Emissões antigas sem trilha seguem [nao verificado]. `app/docs/RELATORIOS-PLANO.md:464`, `app/relatorios/models.py:23`, `app/relatorios/models.py:49`, `app/relatorios/services.py:112`, `app/ponto/janelas.py:66`.

## 11/12 16:52 · sessao 031f3621c885 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: decidir o dono dos 300 min na virada sem marcos | onde: app/ponto/tests/test_par_pelo_turno_p1.py:358

**LACUNA REAL** para a virada da fixture, em que o feriado cadastrado é 02/11. Falta um corte que diga se, fora do feriado, o vão de **4 h** basta para manter em D um segundo par fechado quando D tem célula sem marcos e o par inteiro antecede a abertura prevista de D+1. Se D for feriado para o vínculo, o corte escrito decide **CAUDA de D, 540/0**. A condição de feriado em produção está [nao verificado]. `app/docs/LEIS.md:117` · `app/docs/CORTES.md:658` · `app/docs/BACKLOG.md:2150` · `app/docs/BACKLOG.md:2379` · `app/ponto/tests/test_feriado_um_juiz.py:10` · `app/ponto/tests/test_feriado_um_juiz_porta.py:35`

| Fonte | O que decide neste caso |
|---|---|
| **L-085** | **nao responde porque** fixa o dia **depois** de identificada a jornada. Se 06–11 é continuação, pertence ao dia em que começou às 22h. Se é nova jornada, o início é às 06h de D+1. A mesma atribuição vale para falta e DSR. `app/docs/LEIS.md:117` · `app/docs/LEIS.md:120` |
| **Célula soberana, L-020** | **nao responde porque** fixa o previsto. D tem `dna_versao` sem marcos. O `06–11` do vínculo encerrado em D é horário de template. Em D+1, o par acaba às 11h, oito horas antes do marco inicial das 19h, e cai inteiro fora do envelope `21/11 19h → 22/11 07h`. Isso deixa a continuidade sem âncora noturna em D e deixa aberta a hipótese de uma jornada fora da escala em D+1. `app/docs/LEIS.md:71` · `app/escala/models.py:1683` · `app/escala/utils.py:104` · `app/ponto/tests/test_feriado_um_juiz_porta.py:44` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1286` |
| **Corte de feriado** | **responde porque** manda a herança vencer a borda no feriado quando o vão é menor que 6 h e dá exatamente este exemplo, **240+300 em D**. A própria cláusula delimita a decisão ao feriado. `app/docs/CORTES.md:658` |
| **Matriz PAR, casos 2, 4–7, 10 e 14** | **nao responde porque** o caso 2 fixa os primeiros **240 min** em D. Os casos 4, 5 e 10 têm jornada e pausa previstas. Os casos 6 e 7 tratam de saída órfã, com e sem marcos da véspera. O caso 14 trata do C9 de **um** par fechado dentro de 26 h. Nenhum fixa o dia do segundo par completo desta troca de vínculo. `x_matriz_r.md:31` · `x_matriz_r.md:33–36` · `x_matriz_r.md:39` · `x_matriz_r.md:43` |
| **Vão por classe, herança e art. 66** | **nao responde porque** há três réguas com efeitos distintos. O V6 mantém `AUT_INTRA_MAX_S` por classe, **Base 3 h, Partido 0, Plantão 8 h**, com pausa da ata sem teto. No 12×36 da fixture, **4 h excedem a régua de 3 h para inferir pausa por duração**. A herança de até **6 h** é aplicada no `MotorBase`, com exceções de cobertura e virada. O V2 chegou a usar **11 h** como separador e a prever cadastro de duração por empresa. O V6 deixa o art. 66 na obra `INTERJORNADA-ALERTA`, registrada à parte. Separdor de 11 h por cadastro ativo [nao verificado]. `app/docs/CORTES.md:645` · `app/docs/BACKLOG.md:2150` · `app/docs/BACKLOG.md:2152` · `app/docs/PROMPTS.md:2852` · `app/docs/PROMPTS.md:3481` · `app/ponto/motor_calculo_v2.py:852` · `app/ponto/motor_calculo_v2.py:3253` · `app/ponto/motor_calculo_v2.py:3910` · `app/ponto/motor_calculo_v2.py:2733` |

**O custo das duas opções**

- **Cauda em D — 540/0 min.** Os **300 min** ficam no vínculo de D. Na janela isolada de D+1, o teste da porta espera **11 h de falta e uma semana de DSR perdido**. Esse é o gabarito escrito no teste. A publicação desses valores em produção está [nao verificado]. `app/ponto/tests/test_feriado_um_juiz_porta.py:1306` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1315`
- **Nova jornada em D+1 — 240/300 min brutos.** Os **300 min** passam ao vínculo novo, fora do previsto `19–07`. Se o período entrar como trabalho normal na janela isolada da fixture, o motor registra presença em D+1 e afasta a falta integral e a perda de DSR por esse dia. Se as duas forem jornadas distintas, as **4 h** de descanso ficam **7 h** abaixo das 11 h do art. 66. A classificação efetiva dos 300 min e o resultado em folha estão [nao verificado]. `app/ponto/tests/test_feriado_um_juiz_porta.py:1292` · `app/ponto/motor_calculo_v2.py:2942` · `app/ponto/motor_calculo_v2.py:2964` · `app/docs/CORTES.md:645` · `app/docs/BACKLOG.md:2152`

**Na cópia, os dois testes esperam D para o segundo par.** O teste puro afirma D/D e o da porta afirma 540/0, além de falta e DSR. Reproduzi em memória, com fuso dublado, o pareador fechando **D/D+1** com DNA parcial e **D/D** no controle com DNA noturno também em D. Na porta, o fechamento alimenta o motor com dois juízos de borda. O motor pode reatribuir o dia pelo vão e só depois recorta a janela. O recorte fornecido confirma **240 min na consulta de D**. A publicação dos outros 300 nas demais janelas e a execução integrada em Django estão [nao verificado]. `app/ponto/tests/test_par_pelo_turno_p1.py:354` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1308` · `app/ponto/turnos.py:1266` · `app/ponto/turnos.py:1459` · `app/ponto/services/fechamento.py:363` · `app/ponto/motor_calculo_v2.py:2733` · `app/ponto/motor_calculo_v2.py:2789` · `x_r_p15.md:10`

O próximo passo é escrever o corte deste caso na matriz antes de escolher o gabarito. O `!` de PAR cobre a leitura do C9 e o tratamento da cauda **já julgada**. A guarda geral de herança tem dono registrado em `VAO-DA-JORNADA-JUIZ`. Os casos **7, 10 e 14** e as travas **1–6, 8, 9 e 11** servem de regressão para o corte que vier. `app/docs/LEIS.md:136` · `app/docs/BACKLOG.md:2379` · `app/docs/PROMPTS.md:3609` · `app/docs/PROMPTS.md:3667` · `x_matriz_r.md:30–43`

## 11/12 16:50 · sessao 842900343265 · APOSENTA-ORACULO-1112-1645 · censo · origem=Code

RESUMO: achado 8 | proximo: preservar o juiz L-099 e retirar o E6/R1 em pouso proprio depois do comboio | onde: app/escala/services/cadastro_realidade.py:1194

**Contagem por destino, em linhas da tabela:** REMOVE 15 · CORTA-LIGACAO 35 · REESCREVE-DOC 28 · MANTEM 37 · [nao verificado] 3. Cada linha conta um sítio ou um grupo de referências com a mesma função e destino. Os **8 achados** do resumo são os imports de produção que quebrariam se `e6_oraculo.py` fosse apagado diretamente. `app/escala/services/cadastro_realidade.py:219,533,1194` · `app/ferias/management/commands/listar_ferias_com_batida.py:31` · `app/ponto/services/teto_na_lista.py:46` · `app/ponto/services/cxr_na_lista.py:56` · `app/ponto/management/commands/censo_fase_12x36.py:280` · `app/ponto/management/commands/pautas_discordantes.py:70`

**Símbolos do módulo.** Definidos nele: `dono_da_divergencia` (:53), `InsumosDoDono` (:113), `batida_fora_de_turno` (:198), `diferenca_e_a_janela_declarada` (:215), `minutos_do_espelho` (:242) e `Command` (:273). `Veredito` e `minutos_do_oraculo` entram no namespace por import do núcleo (:42). Os demais nomes de módulo importados são `collections`, `d`, `BaseCommand`, `tz` e `_tz_ato` (:33–43). `app/ponto/management/commands/e6_oraculo.py:33,42,53,113,198,215,242,273`

**Base da leitura.** Usei a cópia indicada pelo hash `7f73a7391c96f750cd43a91eef97c7acc2b70baa`. A cópia não tem `.git` para autenticar o HEAD, condição compatível com a exportação por `git archive` descrita no projeto. O aval fornecido é `x_aval.txt:1`. O estado de produção, o crontab instalado e os artefatos de `logs/` ficam [nao verificado]. ` .claude/skills/codex-e-agentes/SKILL.md:16` · `.gitignore:53`

| Arquivo:linha | Tipo | O que faz com o oráculo | Destino na remoção |
|---|---|---|---|
| `app/ponto/management/commands/e6_oraculo.py:273,284,316,328,342,354,406,425,442` | CHAMA | Entrada Django. Lê espelho e batidas por competência, compara minutos, classifica deltas e publica percentual, donos, SOMA e CSV opcional. `--so-txt` filtra o universo pela exportação. | REMOVE — sai o comando com o relatório inteiro, depois de repontar os consumidores do juiz. |
| `app/ponto/management/commands/e6_oraculo.py:215,242,342,354` | LE-RESULTADO | Adaptadores da comparação. Um explica delta por janela declarada, o outro lê minutos do espelho com fallback para `pago_h`. | REMOVE — saem os dois adaptadores do comparador. |
| `app/ponto/management/commands/e6_piso_autopsia.py:1,49,67,95,130` | CHAMA | Autópsia do método legado `/tmp/e6b.py`, com cálculo próprio de dedup, corte, paridade e diferença contra o espelho. | REMOVE — sai a autópsia do instrumento legado. |
| `app/config/crons.py:769,1082,1088` | CRON | Registra `e6_oraculo` em `FORA_DE_PIPELINE`, para execução por ato. | REMOVE — sai a entrada manual. |
| `app/config/crons.py:1102` | CRON | Registra a autópsia manual do E6-PISO. | REMOVE — sai a entrada correspondente. |
| `app/core/placar_estrutural.py:126` | PLACAR | Linha R1 com cadência, glob da medição, percentual, donos e prova. É a única linha de `RESULTADOS` com papel `TERMOMETRO`. | REMOVE — sai a linha R1 inteira. |
| `app/core/placar_estrutural.py:116,121` | PLACAR | Linha SOMA consome a mesma rodada R1 e verifica a partição da saída do comando por dono e classe. | REMOVE — sai esta linha do placar. A propriedade aritmética continua aplicável aos dados que o painel efetivamente publicar. |
| `app/core/espelho_verdade.py:169,173,180,184,186,188,190` | PLACAR | Cabeçalho de certificação independente e itens de existência do E6, concordância, exportação certificada, comparador íntegro, ímpares certificados e piso por colab. | REMOVE — saem esses critérios de certificação E6. As regras de produto nas linhas 182 e 192 têm destino próprio abaixo. |
| `app/core/espelho_verdade.py:200,220` | LE-RESULTADO | `placar(caminho_e6)` abre o JSON legado e injeta `E6.calculador`. | REMOVE — saem a leitura JSON, o argumento exclusivo e a chave calculada a partir dele. |
| `bin/gerar_estado.py:32` | LE-RESULTADO | `_medido_em` busca `fonte_do_medido` por glob e extrai a maior data dos nomes dos arquivos R1. | REMOVE — sai a função que alimenta a cadência R1. |
| `app/core/tests/test_r1_termometro_uma_medicao.py:22,40,49` | TESTE | Exige a mesma referência de medição no R1, na SOMA e nas provas do ESPELHO-VERDADE. | REMOVE — sai o selo exclusivo da série R1. |
| `app/ponto/tests/test_e6_nao_lavrado_nao_e_zero.py:28,32` | TESTE | Exercita exclusivamente `minutos_do_espelho`, inclusive zero explícito e fallback. | REMOVE — sai a suíte do adaptador. |
| `app/ponto/tests/test_e6_oraculo_le_a_retratacao.py:50,54` | TESTE | Inspeciona a AST do comando para cobrar `batidas_apuraveis`. | REMOVE — sai a inspeção do comando. Os casos aritméticos do mesmo arquivo ficam. |
| `app/ponto/tests/test_e6_oraculo_julga_impar.py:110,119` | TESTE | Inspeciona em conjunto a AST do comando e do núcleo para vedar aritmética duplicada no certificador. | REMOVE — sai essa inspeção do certificador. |
| `app/ponto/tests/test_e6_janela_declarada_nao_e_divergencia.py:90,96,108,114` | TESTE | Cobra a exclusão do delta pela janela declarada no comparador E6. | REMOVE — saem esses quatro casos do filtro E6. |
| `bin/gerar_estado.py:61,81,90,106,416` | PLACAR | Renderiza o placar principal, a cadência e o painel R1 no ESTADO. | CORTA-LIGACAO — ficam a leitura e a tabela do placar principal, sem o bloco exclusivo do R1. |
| `bin/gerar_estado.py:128,146,166` | LE-RESULTADO | Passa `logs/e6_placar.json` e renderiza percentual legado ou aviso de rodada ausente. | CORTA-LIGACAO — ficam as tabelas de etapas, itens e provas do ESPELHO-VERDADE. |
| `app/core/placar_estrutural.py:63,631,654,661,679,683,701` | PLACAR | Propaga data e vencimento e colore o placar pela semana do R1. `veredito()` hoje retornaria “termometro em dia” com a lista vazia. | CORTA-LIGACAO — saem cadência, vencimento e veredito exclusivo. Ficam estado efetivo, prova e contagem do principal. |
| `app/core/espelho_verdade.py:60` | PLACAR | `E1-sem-previsao` usa o contador de espelho zero do R1 como prova. | CORTA-LIGACAO — fica a pergunta sobre previsão válida. |
| `app/core/espelho_verdade.py:93` | PLACAR | `E3-turno-aberto` usa contagens de ímpares e faixa do R1. | CORTA-LIGACAO — fica o requisito de turno aberto, sem essa medição. |
| `app/core/placar_estrutural.py:138,146` | PLACAR | R2 cita sonda da cauda E6 e aponta para a lista Cadastro x Realidade. | CORTA-LIGACAO — fica o destino operacional de CADASTRO/BATIDA pela lista e pelo fio. |
| `app/core/placar_estrutural.py:149,200,207` | PLACAR | R3 cita o R1 antigo na prova de ímpares e tem prova própria da palavra do dia. | CORTA-LIGACAO — fica o selo de turno aberto nos leitores reais. |
| `app/core/placar_estrutural.py:214,274,279` | PLACAR | R4 cita o oráculo de dia na prova antiga dos REDs e tem os cruzamentos próprios de leitores. | CORTA-LIGACAO — ficam os cruzamentos e seus REDs de produto. |
| `app/escala/services/cadastro_realidade.py:219,239,242` | IMPORTA | C5 instancia `InsumosDoDono` e publica o dono por dia da lâmpada. | CORTA-LIGACAO — reponta o import. Ficam C5 e dono diário. |
| `app/escala/services/cadastro_realidade.py:533,591,597` | IMPORTA | C11 instancia `InsumosDoDono` e publica o dono da folga indefinida. | CORTA-LIGACAO — reponta o import. Ficam C11 e dono diário. |
| `app/escala/services/cadastro_realidade.py:1194,1221,1225,1227` | IMPORTA | Resolve assinaturas com donos diferentes, usando CXR lavrado e `sem_motor=True` no request. | CORTA-LIGACAO — reponta o import. Fica a consolidação, inclusive o retorno sem dono quando falta insumo. |
| `app/ponto/services/teto_na_lista.py:46,72,86` | IMPORTA | C9 instancia o juiz por competência e grava o dono do par separado pelo teto. | CORTA-LIGACAO — reponta o import. Fica a lavra C9. |
| `app/ponto/services/cxr_na_lista.py:56,99,103` | IMPORTA | C12 monta `InsumosDoDono` com o espelho já carregado e grava o dono dos dias publicados pelo motor. | CORTA-LIGACAO — reponta o import. Fica a lavra C12. |
| `app/ponto/management/commands/censo_fase_12x36.py:280,287,289` | IMPORTA | C10 passa a fase julgada na própria rodada ao juiz e grava dono por dia. | CORTA-LIGACAO — reponta o import. Fica o censo/lavra da fase. |
| `app/ferias/management/commands/listar_ferias_com_batida.py:31,53,57` | IMPORTA | Classifica dias de férias com batida via `InsumosDoDono`, em leitura e com CXR lavrado. | CORTA-LIGACAO — reponta o import. Fica a listagem com dono. |
| `app/ponto/management/commands/pautas_discordantes.py:70,86,87,102,106` | IMPORTA | Importa `InsumosDoDono` e `dono_da_divergencia`. Usa `.horas` e fase para decidir se precisa carregar CXR antes da classificação final. | CORTA-LIGACAO — reponta ambos. Ficam as pautas, o proprietário do dia e a retenção quando falta leitura. |
| `app/core/tests/test_l114_placar_papel_e_termometro.py:30,48,69,84,96,112` | TESTE | Fixa R1/SOMA, idade, cor e fonte do termômetro. Também cobra que número sem prova caia. | CORTA-LIGACAO — sai a parte exclusiva de R1/SOMA e cadência. Fica a prova do principal. |
| `app/core/medida_leitor_do_dia.py:278,282` | CITA-DOC | A exceção `NAO_E_LEITOR` identifica a autópsia como medição interna. | CORTA-LIGACAO — sai a entrada da autópsia. Fica a classificação dos demais leitores. |
| `app/core/tests/test_medida_turno_do_par.py:192,258,405,414,1037` | TESTE | Censos e selos de AST esperam E6 e/ou autópsia no inventário. | CORTA-LIGACAO — saem as expectativas dos comandos apagados. Ficam os leitores e o cálculo compartilhado. |
| `bin/esmeril_batida_censo_de_hoje.txt:96` · `bin/tests/test_esmeril_batida_censo.sh:16,55` | TESTE | Baseline do censo é conferida pelo selo e contém a autópsia. | CORTA-LIGACAO — atualiza a baseline pela saída do próprio censo. Fica o selo. |
| `app/ponto/tests/test_dono_le_a_tela.py:18,27,53,63` | TESTE | Importa o juiz e `batida_fora_de_turno`. Cobra aberto real, paridade e precedência do cadastro. | CORTA-LIGACAO — reponta ambos. Ficam os casos do juiz. |
| `app/ponto/tests/test_e6_janela_declarada_nao_e_divergencia.py:28,118,150` | TESTE | Testa `dono_da_divergencia`, incl. folga indefinida e vínculo ausente. | CORTA-LIGACAO — separa do filtro E6 e reponta o import. Ficam as regras L-099. |
| `app/ponto/tests/test_cxr_tela_le_o_motor.py:255,277,289,320,403` | TESTE | Importa o portador e usa patches do juiz para testar CXR, inclusive request sem motor. | CORTA-LIGACAO — reponta import e patches. Ficam os testes CXR. |
| `app/escala/tests/test_classe_d_c5_por_dia.py:7,123,146,158` | TESTE | Instancia o portador e intercepta a montagem de dono da C5. | CORTA-LIGACAO — reponta import e patch. Ficam os casos por dia. |
| `app/escala/tests/test_f3_beco1_folga_na_lista.py:7,360,379` | TESTE | Importa e intercepta `InsumosDoDono` na lista de folga indefinida. | CORTA-LIGACAO — reponta. Fica o beco C11. |
| `app/escala/tests/test_o261_v_fase_na_lista.py:208,415,429,446,456` | TESTE | Cobra rótulo da autoridade, intercepta juiz e testa fase/precedência com símbolos do comando. | CORTA-LIGACAO — reponta imports, patch e rótulo. Ficam os casos C10. |
| `app/escala/tests/test_selo_grade_pede_o_instante.py:27,33` | TESTE | Mapeia `InsumosDoDono` ao caminho do comando no selo de instante. | CORTA-LIGACAO — reponta o mapa. Fica o selo temporal. |
| `app/escala/tests/test_vfase_dono_as_of.py:34,202` | TESTE | Importa `InsumosDoDono` nos dois testes da leitura de fase as-of. | CORTA-LIGACAO — reponta. Ficam os casos de vigência. |
| `app/chamados/tests/test_e3_degrau_dono_e_porta.py:525` | TESTE | Dublê do módulo do comando para o dono e a porta. | CORTA-LIGACAO — reponta o dublê. Fica o teste de chamados. |
| `app/chamados/tests/test_e3_r3_c14_sem_banco.py:221` | TESTE | Dublês do portador e do juiz para a pauta que depende de CXR. | CORTA-LIGACAO — reponta os dois dublês. Fica o caso de falha de leitura. |
| `app/chamados/tests/test_e3_r3_c5_sem_banco.py:188` | TESTE | Dublê do portador para o caso C5 sem banco. | CORTA-LIGACAO — reponta. Fica o caso C5. |
| `app/chamados/tests/test_e3_r3_c6_sem_banco.py:313` | TESTE | Dublê do portador no fluxo de pauta/fio. | CORTA-LIGACAO — reponta. Fica o caso C6. |
| `app/chamados/tests/test_e3_volta7_sem_banco.py:51` | TESTE | Registra o nome do módulo em `sys.modules` no teste sem banco. | CORTA-LIGACAO — atualiza a montagem do teste. Fica o cenário de fluxo. |
| `app/folha/tests/test_os6_fio_unico_sem_banco.py:97` | TESTE | Dublê de `InsumosDoDono` para o fio do OS6. | CORTA-LIGACAO — reponta. Ficam os leitores e a lavra do OS6. |
| `bin/tests/test_lei_akita.sh:154,173` | TESTE | Nomeia os campos medidos do placar, inclusive `fonte_do_medido` e `nota_do_papel`. | CORTA-LIGACAO — saem da expectativa os campos descartados. Fica o selo dos dados medidos. |
| `CLAUDE.md:203,210` | CITA-DOC | Nomeia a obra, `verif_c36`, `verif_c37` e `test_oraculo_r1_c33.py` no disparo de implantação do 0750. | REESCREVE-DOC — retira o disparo específico do E6 e preserva o rito geral. |
| `.claude/skills/estrutural/SKILL.md:14` | CITA-DOC | Liga L-099, o juiz e a ordem do placar ao E6/R1. | REESCREVE-DOC — preserva L-099 e atualiza juiz e ordem. |
| `app/docs/LEIS.md:122,154,203` | CITA-DOC | L-099 aponta para o comando e o selo. L-114 prescreve a cadência/semáforo e a leitura do R1. | REESCREVE-DOC — reponta L-099 e retira a obrigação específica do R1 conforme o aval. |
| `app/docs/ESTRUTURAL.md:36,40,42,43` | CITA-DOC | Documenta o juiz, percentual aberto por dono e ordem de R1 a R6. | REESCREVE-DOC — atualiza o placar e o endereço da autoridade operacional. |
| `app/docs/GRADE-MESTRA.json:38,55,244,567,568,713,1241` · `app/docs/GRADE-MESTRA.md:73,90,303,728,729,946,1769` | CITA-DOC | Ficha dos 43, dependências do O54, termômetro, segundo número E6 e tarefas só de publicação R1. O gerador lê o JSON. | REESCREVE-DOC — encerra a obra e as tarefas exclusivas. Atualiza a fonte e a projeção. `bin/placar_grade.py:56` |
| `app/docs/BACKLOG.md:9,1995,1996` | CITA-DOC | Ordem viva e raia de sobra ainda nomeiam ORÁCULO/REMEDE. | REESCREVE-DOC — dá baixa no E6/R1 no pouso autorizado. |
| `app/docs/BACKLOG.md:830,1508,1707,2820,2824` | CITA-DOC | EV, O54, fecho e remedição usam achados do oráculo e o critério antigo do ESPELHO-VERDADE. | REESCREVE-DOC — preserva os achados de produto e atualiza o critério. |
| `app/docs/BACKLOG.md:841,842,1133,1324,2059,2060,2061,2299` | CITA-DOC | Fila por dono, REMEDE, segundo número, rótulos e complementos derivados do R1. | REESCREVE-DOC — fecha o trabalho exclusivo do instrumento e preserva casos do motor já atribuídos. |
| `app/docs/PENDENTES_RONALD.json:330,333,335` | CITA-DOC | Pergunta ainda registrada sobre contar a faixa dos ímpares como certificação. | REESCREVE-DOC — registra a perda de objeto com a aposentadoria. |
| `app/docs/RELATO.md:1,24` | CITA-DOC | Topo ativo apresenta a obra congelada e a pergunta de redesenho do R1. | REESCREVE-DOC — atualiza o estado ativo. As atas datadas ficam. |
| `app/config/crons.py:1828,1836` | CRON | Elo `lavrar_cxr_do_motor` grava C12. O comentário aponta para o juiz alojado no comando. | REESCREVE-DOC — reponta o comentário e preserva o elo. |
| `app/config/crons.py:1628,2223,2226` | CRON | Cadastro do vigia TXT atribui a ele uma leitura do juiz. O corpo só publica Q1/Q2. | REESCREVE-DOC — corrige a descrição e preserva o vigia. `app/folha/services/vigia_txt.py:355,367` |
| `app/ponto/services/espelho.py:835,837,848,852` | CITA-DOC | Publica o desconto de janela lido pelo E6 e cita o E6 em comentário sobre `falta_marcos`. | REESCREVE-DOC — retira a referência do comentário. `falta_marcos` tem contrato próprio em `app/ponto/tests/test_impar_em_aberto.py:97`. |
| `app/ponto/motor_calculo_v2.py:2247` | CITA-DOC | Explica por que a acusação CXR inclui `dia`, que o juiz usa. | REESCREVE-DOC — reponta a autoridade. Ficam a chave e a acusação. |
| `app/folha/services/vigia_txt.py:355,362,367` | CITA-DOC | A docstring cita o juiz L-099. O corpo retorna as duas perguntas do TXT sem atribuir dono. | REESCREVE-DOC — atualiza o endereço. Ficam Q1 e Q2. |
| `app/chamados/services/vigia_fio.py:93,506,885,896` | CITA-DOC | Comentários e texto emitido nomeiam o juiz do dono. | REESCREVE-DOC — atualiza a procedência na saída do vigia. |
| `app/escala/services/cadastro_realidade.py:78,103,107,116,119,125,128,132,134,477,1173,1252` | CITA-DOC | Rótulos de C5/C9–C12 e comentários apontam ao juiz, parte deles exposta na lista. | REESCREVE-DOC — atualiza os rótulos e o endereço da autoridade. |
| `app/ponto/services/cxr_na_lista.py:17,135,138,167,170` | CITA-DOC | Procedência no metadado da lavra e contrato de leitura dos dias publicados pelo motor. | REESCREVE-DOC — reponta a procedência da lavra. |
| `app/ponto/services/teto_na_lista.py:18,67,103,106` | CITA-DOC | A lavra C9 publica o caminho do juiz e descreve os insumos. | REESCREVE-DOC — reponta o metadado. |
| `app/escala/services/fase_12x36.py:81` · `app/ponto/management/commands/lavrar_cxr_do_motor.py:8` | CITA-DOC | Documentam a relação entre o juiz e as lavras C10/C12. | REESCREVE-DOC — atualiza os ponteiros. |
| `app/ponto/services/pautas_dos_discordantes.py:17,20,25` | CITA-DOC | Cita o juiz na lei. O serviço recebe um dono já julgado para escrever a pauta. | REESCREVE-DOC — reponta a referência. Fica o escritor. |
| `app/ponto/management/commands/tripwire_celulas.py:217` · `app/ponto/turno_leitura.py:17` | CITA-DOC | Citam o juiz do dono como procedência da classificação. | REESCREVE-DOC — atualiza os ponteiros. Ficam os leitores de turno e célula. |
| `bin/r3_turno_aberto_alcanca.py:8,45,63` | CITA-DOC | Cita a paridade E6. A sonda R3 consulta batidas apuráveis e espelho diretamente. | REESCREVE-DOC — atualiza a referência. Fica a sonda R3. |
| `bin/fio_estado.py:24` | CITA-DOC | Compara a origem da data do vigia com `_medido_em` do R1. | REESCREVE-DOC — sai a referência à função retirada. Fica a data contida na prova do vigia. |
| `app/chamados/management/commands/vigiar_fio_morto.py:14,22` | CITA-DOC | Usa `logs/e6_placar.json` como analogia de publicação. | REESCREVE-DOC — retira a analogia. Fica o censo do fio. |
| `app/core/placar_estrutural.py:2,10,19,47,53,58` | CITA-DOC | Cabeçalho e comentários apresentam R1, percentual e cadência como partes do placar. | REESCREVE-DOC — ajusta a descrição aos itens que ficam. |
| `app/relatorios/tests/test_palavra_do_dia.py:346` · `app/ponto/tests/test_col129_teto_vira_lista.py:90,99` · `app/chamados/tests/test_o261_vigia_fio.py:569` · `app/folha/tests/test_l113_a0b_vigia_do_txt.py:485` · `app/ponto/tests/test_l084_acusa_com_dia.py:4` | TESTE | Comentários, docstrings e mensagem de asserção citam a antiga sede do juiz. Os testes cobrem contratos do produto. | REESCREVE-DOC — atualiza os ponteiros. Ficam as asserções operacionais. |
| `app/ponto/calculador/__init__.py:2,9` · `app/ponto/calculador/nucleo.py:4,11,62,101,178,275` | CITA-DOC | Registra a origem da derivação e descreve o comando como consumidor atual. | REESCREVE-DOC — preserva a origem e atualiza a relação entre os componentes. |
| `app/ponto/management/commands/e6_oraculo.py:53,113,149,182,198` | CHAMA | O juiz L-099, seu portador e o teste de batida fora do turno vivem no mesmo arquivo que o comando. | MANTEM — preserva estas três peças compartilhadas em sede importável fora do comando. |
| `app/ponto/calculador/nucleo.py:28,42,110,161,258` | CHAMA | Define `Veredito` e a aritmética, com ramo de pares fornecidos e ramo posicional. | MANTEM — produção usa pares; juiz e DIFF também usam o ramo posicional. |
| `app/ponto/calculador/alimentacao.py:444,518,522` · `app/ponto/calculador/periodo.py:141,350,353` · `app/ponto/calculador/regras.py:514,717` | IMPORTA | Usam ou documentam a aritmética do núcleo para minutos, pausa, envelope e base de HE. | MANTEM — são cálculo a partir dos pares da autoridade. |
| `app/ponto/models.py:306,326` · `app/ponto/migrations/0067_diapago.py:23` | CITA-DOC | `'

[truncado em 20000 de 37813 caracteres]

## 11/12 16:49 · sessao 48926961b178 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o recorte PostgreSQL e reaplicar mx1..mx16 | onde: app/escala/models.py:798

**Causa (a).** O `save()` recebe `using`, mas a checagem de unicidade do `full_clean()` consulta pelo manager padrão. Ao criar o tipo em `calendario`, ela encontra o PK e o código já cadastrados em `default`. O CI configura bancos de teste distintos, e o anexo confirma o descarte separado dos dois. `app/escala/models.py:798` · `app/config/settings/ci.py:14` · `x_erro_c59.txt:814` · `x_erro_c59.txt:826` · `x_erro_c59.txt:832`

**Fixture: 1 linha saiu, 2 entraram.** Cada alias agora tem PK e código próprios para `TipoEscala` e segue pelo `create()` real. A comparação da AST confirmou que todas as asserções e a classe irmã foram preservadas. O mutante de reversão restaura `pk=7601` e `codigo='C56-6X1'` nos dois aliases. `app/ponto/tests/test_folha_online_defasagem.py:69` · `app/r.md:11` · `app/r.md:17`

A compilação em memória, `git diff --check` e **74 testes sem banco** passaram. O sandbox estava sem `django.db` e sem `ruff` no PATH. Recorte PostgreSQL e `mx1..mx16` [nao verificado]. [Relatório e mensagem de commit](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/r.md:14) [nao verificado]

## 11/12 16:47 · sessao 4f534891a79e · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: medir duplicatas por clique e dias-colab atingidos | onde: app/ponto/registro_batida.py:171

OBRA 10 · SAIDA-SIMPLES 31 · MEDIR 14 · total 55. Conteúdo de `r.md`, em só leitura. Hash Git da cópia [nao verificado]. As referências usam a numeração da cópia, como exemplifica o registro de BATIDA-ID-DO-CLIQUE em `app/docs/BACKLOG.md:2672`.

```tsv
id	ja_faz	afeta	origem	veredito	prova
RAIA-INTERVALO-1811-1650	PARCIAL — há crivo no plantio. O lote ainda veta por proximidade e a leitura da lâmpada segue em aberto.	COLAB — comp. 11: 52 colabs na preliminar; 14 plantios em 13 colabs no recorte de vizinhança. Exportado errado: nao consta.	NAO: precisa casar a irmã pela pergunta de origem e ler a lâmpada da ata.	OBRA	app/chamados/services/validacao.py:1332; app/docs/BACKLOG.md:2583; app/docs/BACKLOG.md:2865; app/docs/BACKLOG.md:2866; app/docs/BACKLOG.md:2871
BATIDA-ID-DO-CLIQUE	PARCIAL — deduplica por instante e janela de tempo. Falta ID estável por clique.	COLAB [medir] — contar colabs/dias com reenvio do mesmo clique que escapou da deduplicação. Exportado errado: nao consta.	NAO: precisa reconhecer o mesmo clique no cliente e na gravação, inclusive em reenvios.	MEDIR	app/ponto/registro_batida.py:171; app/ponto/registro_batida.py:195; app/docs/BACKLOG.md:2672
ADMIN-FECHA-SEM-MOTIVO	PARCIAL — disputa exige motivo; fechar chamado ainda aceita resolução vazia.	COLAB — 18 dias, 2 colabs na sonda. Exportado errado: nao consta.	validacao na porta humana ChamadoColaborador.fechar, antes da transição, com a trilha já existente.	SAIDA-SIMPLES	app/chamados/models.py:479; app/chamados/models.py:2343; app/docs/BACKLOG.md:2684
CICLO-C-CEL-TEMPLATE	NAO — o caminho do template pede Chamado na regeneração; o fechamento começa pelo Chamado.	COLAB [medir] — contar colabs/dias das transações com espera cruzada nas duas portas. Exportado errado: nao consta.	NAO: precisa alinhar a ordem das travas entre regeneração e fechamento.	MEDIR	app/docs/BACKLOG.md:2790; app/chamados/models.py:304; app/ponto/portas/celula.py:369; app/ponto/management/commands/gerar_celulas.py:264
EFEITO-SEM-FALLBACK-CATALOGO	NAO — exceção na leitura do banco devolve None e o leitor usa o catálogo congelado.	COLAB/DINHEIRO [medir] — cruzar falhas com efeitos divergentes por colab/dia e rubrica. Exportado errado: nao consta.	NAO: precisa distinguir falha de leitura de catálogo vazio no leitor vigente.	MEDIR	app/ponto/catalogo/ausencias.py:240; app/ponto/catalogo/ausencias.py:253; app/ponto/catalogo/ausencias.py:278; app/docs/BACKLOG.md:2792
TRANCA-VIVAS-08-FILA	PARCIAL — o comando publica o residual; a resposta do colab também carimba resgate e o placar segue sem o residual.	COLAB [medir] — 0 vivas resgatadas na sonda; contar colabs/dias por origem do resgate e no residual. Exportado errado: nao consta.	NAO: precisa alinhar o carimbo e seus leitores à origem efetiva do resgate.	MEDIR	app/chamados/services/materializacao.py:1420; app/chamados/management/commands/chamados_em_competencia_trancada.py:22; app/docs/BACKLOG.md:2808
SETNULL-ORFA-DNA	NAO — a FK usa SET_NULL e a limpeza exige a geradora ainda ligada ao vínculo.	COLAB — 0 células com geradora nula em 144.202; 1 divergência em dia passado, lateral. Exportado errado: nao consta.	lista DP de células futuras órfãs na revisão de vínculos. A sonda publicada não encontrou casos para corrigir.	SAIDA-SIMPLES	app/escala/models.py:1704; app/ponto/portas/celula.py:716; app/docs/BACKLOG.md:2812
EMPRESAS-EM-OPERACAO-LE-CADASTRO	PARCIAL — há cron que segue em_rollout; a expansão por empresa ainda usa a tupla fixa.	INSTRUMENTO — expansão do crontab; divergência atual cadastro × tupla [nao verificado]. Exportado errado: nao consta.	validacao na origem: tirar a lista duplicada da expansão e usar diretamente Empresa.em_rollout, campo já cadastrado.	SAIDA-SIMPLES	app/config/crons.py:1842; app/config/crons.py:1936; app/colaboradores/models.py:45; app/docs/BACKLOG.md:2502
ORACULO-E6-43-DEFEITOS	PARCIAL — o E6 mede, mas a rota ainda chama o núcleo por marcas, com corte por vão e pareamento posicional.	INSTRUMENTO — 43 dias de falso alerta: 17 madrugada, 11 pareamento, 3 vão, 12 pausa. Exportado errado: nao consta.	NAO: precisa corrigir as quatro classes no oráculo e preservar sua independência em relação ao espelho.	OBRA	app/ponto/management/commands/e6_oraculo.py:153; app/ponto/calculador/nucleo.py:219; app/docs/GRADE-MESTRA.md:303; app/docs/RELATO.md:24
DESLIGADOS-RETIDOS-UNIVERSO	PARCIAL — conta desligados em furo_espelho e testa um caso; a prova de igualdade do universo ainda é a entrega pedida.	INSTRUMENTO [medir] — comparar os IDs do contador com os desligados retidos pelo export por competência. Exportado errado: nao consta.	NAO: a entrega remanescente é provar igualdade dos conjuntos pelo leitor existente.	MEDIR	app/folha/fora_da_folha.py:160; app/folha/tests/test_lei_desligado_nao_trava.py:172; app/docs/RELATO.md:2081
RAIA-PREPARACAO	SIM — matriz do LASTRO, briefs, triagem e censo dos contratos entregues como leitura.	INSTRUMENTO — 17 interrupções triadas e 66 entradas conferidas. Exportado errado: nao consta.	fecha: ja faz os levantamentos e a triagem registrados no RELATO.	SAIDA-SIMPLES	app/docs/RELATO-ARQUIVO.md:46258; app/docs/RELATO-ARQUIVO.md:46267; app/docs/RELATO-ARQUIVO.md:46269; app/docs/RELATO-ARQUIVO.md:46274
BO-[nome]-1311-ROTEIRO	PARCIAL — roteiro dos 10 casos; faltam declarações ou projeção do retentor.	COLAB — 10 casos, 8 dias-colab retidos medidos; 40 perguntas sem classe. Exportado errado: nao consta.	lista DP: completar o roteiro existente com a declaração e a causa de retenção de cada caso.	SAIDA-SIMPLES	app/docs/BACKLOG.md:803; app/docs/RELATO-ARQUIVO.md:46283; app/docs/RELATO-ARQUIVO.md:46287
TRAVA-MENOS-FILA	PARCIAL — suite inteira exige motivo, e a trava informa o ocupante. Consolidação por obra em 24 h [nao verificado].	INSTRUMENTO — 5 inteiras fora da regra antes da guarda; [medir] espera atual por obra em 24 h. Exportado errado: nao consta.	NAO: a série por obra exige consolidar as esperas da própria trava.	MEDIR	bin/suite.sh:290; bin/suite.sh:340; bin/trava_teste.sh:37; app/docs/BACKLOG.md:965
PADRAO-DE-CIMA	NAO — a trava da segunda reprovação por desenho ficou na cópia; o harness foi reprovado.	INSTRUMENTO — 9 voltas registradas; [medir] repetições por entidade em 24 h evitáveis com a regra. Exportado errado: nao consta.	NAO: o bloqueio automático precisa identificar recorrência pela mesma entidade e provar por que o teste falha.	MEDIR	app/docs/BACKLOG.md:970; app/docs/GRADE-MESTRA.md:1823; app/docs/RELATO-ARQUIVO.md:48167
HX-AUTOR-MUDO-REGEX	PARCIAL — o teste acha atribuições pelo texto e aceita qualquer atribuição ao autor na janela, inclusive None.	INSTRUMENTO — ponto cego verificável no teste; zero efeito de cálculo atribuído. Exportado errado: nao consta.	NAO: precisa verificar o valor atribuído no selo existente, por AST.	OBRA	app/chamados/tests/test_contract_autor_muda.py:25; app/chamados/tests/test_contract_autor_muda.py:53; app/docs/BACKLOG.md:1131
CODEX-CONTEXTO-DA-CASA	NAO — geração com hashes e brief neutro estão documentados numa cópia interrompida.	INSTRUMENTO [medir] — conferir briefs atuais que divergem das fontes ou revelam o achado no texto. Exportado errado: nao consta.	NAO: geração verificável exige conferir fontes e neutralidade na montagem do brief.	MEDIR	app/docs/BACKLOG.md:1190; app/docs/GRADE-MESTRA.md:1812
O98	PARCIAL — o glossário liga termos e sítios. A entrega integral dos termos e do card gerado [nao verificado].	INSTRUMENTO — documentação do domínio. Exportado errado: nao consta.	aviso/edição no GLOSSARIO e no PRIMER: usar os links do glossário e completar os verbetes no documento.	SAIDA-SIMPLES	app/docs/GLOSSARIO.md:9; CLAUDE.md:61; app/docs/BACKLOG.md:1328
O18	SIM — o status mostra as quatro classes e o fabricante varre caídas e verdes em espera.	INSTRUMENTO — 0 sem classe; 8 resíduos removidos e 4 pendentes por permissão, classificados. Exportado errado: nao consta.	fecha: ja faz em bin/esteira_status.sh:121 e bin/fabricante.sh:136.	SAIDA-SIMPLES	bin/esteira_status.sh:121; bin/fabricante.sh:131; app/docs/BACKLOG.md:1466
O31	PARCIAL — o vigia aplica teto, relança e alarma; a meta da esteira e o agrupamento por pergunta [nao verificado].	INSTRUMENTO [medir] — contar pousos por noite e minutos com item livre sem fabricação, junto do teto ativo. Exportado errado: nao consta.	NAO: cumprir o contrato inteiro depende da seleção e dos alarmes do fabricante.	MEDIR	app/core/esteira_vigia.py:377; app/core/esteira_vigia.py:496; app/core/esteira_vigia.py:539; app/docs/BACKLOG.md:1481
O57	PARCIAL — os fluxos usam commit por caminhos; a guarda de caminhos é opcional e a de deleções já existe.	INSTRUMENTO — duas deleções alheias registradas. Exportado errado: nao consta.	validacao no commit: usar a lista explícita de caminhos e a guarda de caminhos que a casa já oferece.	SAIDA-SIMPLES	bin/codex_pergunta.sh:633; bin/commit_so_o_declarado.sh:31; bin/commit_so_o_declarado.sh:42; app/docs/BACKLOG.md:1511
O133	PARCIAL — há handoff e guarda de CLEAR; o vigia que enviaria as teclas foi congelado.	INSTRUMENTO — 9 avisos de CLEAR sem operador em 24 h. Exportado errado: nao consta.	aviso: retirar o lembrete de CLEAR conforme o corte e usar o handoff existente no fecho manual.	SAIDA-SIMPLES	bin/handoff_sessao.sh:29; bin/hook_stop_fila1.py:1506; app/docs/BACKLOG.md:2157; app/docs/BACKLOG.md:2421
O176	NAO — presença do rótulo no título ainda basta para dar a fatia como subida.	INSTRUMENTO — 0 liberações indevidas em 47 rótulos na sonda; [medir] liberar por título sem conteúdo correspondente hoje. Exportado errado: nao consta.	NAO: precisa comparar a identidade/conteúdo da fatia antes de liberar o alvo.	MEDIR	app/core/esteira_vigia.py:306; app/core/esteira_vigia.py:317; app/docs/BACKLOG.md:1615
O192	PARCIAL — os tmpfs cobrem /app. A mesma proteção para a outra raiz continua faltando nesse caminho.	INSTRUMENTO — 19 entradas de root numa cópia, com falha de limpeza; 20 de 31 cópias com entrada de root. Exportado errado: nao consta.	NAO: precisa aplicar isolamento de cache e bytecode às duas raízes na porta de montagem.	OBRA	bin/arvore_do_push.sh:80; app/docs/BACKLOG.md:1631
O279	PARCIAL — o keepalive protege o spinner, mas decide pelo texto do painel e envia mesmo sem sinal explícito de queda.	INSTRUMENTO — 37 ticks como parada legítima em 6 h de esteira parada. Exportado errado: nao consta.	NAO: a retomada automática precisa confirmar queda e consultar a parada legítima no RELATO.	OBRA	bin/keepalive.sh:5; bin/alarme_sessao_ociosa.py:120; app/docs/BACKLOG.md:1749
O296	NAO — a baixa dos comentários na cópia atual [nao verificado]; o BACKLOG registra os sítios e a restrição no motor.	INSTRUMENTO — 10 comentários medidos no marco, 1 na zona inviolável. Exportado errado: nao consta.	lista de revisão: anonimizar os comentários por edição pontual, com o aval registrado para o sítio do motor.	SAIDA-SIMPLES	app/docs/BACKLOG.md:1767
PROTEGE-VAZIA-EM-55-LEIS	PARCIAL — o selo confere sítios preenchidos e pula cada célula PROTEGE vazia.	INSTRUMENTO — 55 leis medidas com sítio no dono e PROTEGE vazio. Exportado errado: nao consta.	validacao na origem: preencher PROTEGE nos casos autorizados em LEIS.md e reutilizar o selo.	SAIDA-SIMPLES	bin/tests/test_lei_protege_sitio.sh:58; bin/tests/test_lei_protege_sitio.sh:78; app/docs/BACKLOG.md:1818
RESIDUO-PREMIG-NO-BIND-MOUNT	PARCIAL — o censo distingue ignorados; a destinação do acervo [nao verificado].	INSTRUMENTO — 64 arquivos medidos, 28 fora de staticfiles/logs/media. Exportado errado: nao consta.	lista dos resíduos para decisão de descarte no bind mount, com a autorização registrada.	SAIDA-SIMPLES	app/docs/BACKLOG.md:1824
ESMERIL-V2	PARCIAL — há vulture, Hypothesis e teste stateful de perguntas; a cobertura do pacote completo [nao verificado].	INSTRUMENTO [medir] — contar invariantes e mutantes do ciclo que passam sem o pacote proposto. Exportado errado: nao consta.	NAO: ampliar a cobertura depende de casos executáveis dos juízes e do ciclo de chamados.	MEDIR	bin/esmeril_da_copia.sh:24; app/chamados/tests/test_pvmuda_carimbo_em_voo.py:181; app/docs/BACKLOG.md:1920
ESMERIL-SEMANTICA	SIM — o inventário já foi publicado; os censos existentes organizam famílias e o BACKLOG aponta as correções.	INSTRUMENTO — 5 classes e cerca de 33 campos. Exportado errado: nao consta.	fecha: ja faz o inventário publicado em app/docs/BACKLOG.md:2266.	SAIDA-SIMPLES	bin/esmeril_familias.py:35; app/docs/BACKLOG.md:2266
HOOK-B3-PAREI-LEGITIMO	PARCIAL — Stop lê as travas por obra, mas PAREI b3 sem ! não entra no juízo de parada.	INSTRUMENTO — 9 bloqueios no episódio de 18/11; o BACKLOG registra uma ocorrência anterior. Exportado errado: nao consta.	NAO: o Stop precisa reconhecer a espera B3 legítima nas travas que já lê.	OBRA	bin/hook_stop_fila1.py:1765; bin/hook_stop_fila1.py:1798; app/docs/BACKLOG.md:2624
RAIA-2-BO-VISIVEL	SIM — sequência, dependência de O169 e condição da regressão do lote já estão escritas.	INSTRUMENTO — ordem de 3 itens na raia. Exportado errado: nao consta.	fecha: ja faz em app/docs/BACKLOG.md:2646.	SAIDA-SIMPLES	app/docs/BACKLOG.md:2646; app/docs/BACKLOG.md:2688
BO-ROTULO-FILA-DA-FORMA	PARCIAL — rótulos compartilham fonte; o seletor GLPI oferece uma mudança que o POST ignora.	INSTRUMENTO — 4 opções inoperantes no detalhe GLPI, na leitura registrada. Exportado errado: nao consta.	validacao na origem: remover o seletor inerte do GLPI e conferir os controles restantes pela matriz existente.	SAIDA-SIMPLES	app/chamados/templatetags/chamados_tags.py:87; app/chamados/views.py:289; app/docs/BACKLOG.md:2679; app/docs/BACKLOG.md:2794
SEGREDO-ARGV-RESIDUO	PARCIAL — a suíte usa env-file; o arranque do banco de teste e o reteste do vigia ainda passam senha em argv.	INSTRUMENTO — exposição de argumento nos caminhos registrados. Exportado errado: nao consta.	validacao na origem: usar o env-file protegido já adotado pela suíte e remover os argumentos com senha.	SAIDA-SIMPLES	bin/suite.sh:834; bin/db_teste.sh:55; app/core/esteira_vigia.py:751; app/docs/LEIS.md:103; app/docs/BACKLOG.md:2734
SOMBRA-CARIMBO-MENTE	PARCIAL — recriar valida a captura; --lavra ainda abre uma escrita avulsa sem invalidar o carimbo nesse ramo.	INSTRUMENTO — caminho de escrita avulsa fica fora da atualização da prova. Exportado errado: nao consta.	NAO: precisa vincular validade do carimbo a todas as mutações da sombra.	OBRA	bin/sombra.sh:136; bin/sombra.sh:537; bin/sombra.sh:594; app/docs/BACKLOG.md:2735
CODEX-2-RAIAS-PORTAO-CPU	SIM — vagas adicionais têm lease, janela e porta de saúde; o limiar de load antigo foi substituído pelo corte posterior.	INSTRUMENTO — admissão de construtores adicionais. Exportado errado: nao consta.	fecha: ja faz em bin/codex_admissao.py:224 e bin/codex_pergunta.sh:711.	SAIDA-SIMPLES	bin/codex_admissao.py:224; bin/codex_pergunta.sh:69; bin/codex_pergunta.sh:711; app/docs/BACKLOG.md:2738
CRONS-MARCA-RELOGIO	SIM — no_prazo lê o relógio em Brasília no ato da chamada, ou recebe hoje.	INSTRUMENTO — vigência da exceção temporária do cron. Exportado errado: nao consta.	fecha: ja faz em app/core/tests/marca_cron15.py:58, chamado por crons.py.	SAIDA-SIMPLES	app/core/tests/marca_cron15.py:58; app/core/management/commands/crons.py:97; app/docs/BACKLOG.md:2766
CORTES-JSON-DEFASADO	PARCIAL — 341 IDs em cada fonte, 0 exclusivos no MD nesta cópia; --conferir ainda não compara as fontes.	INSTRUMENTO — 68 cortes só no MD na medida histórica; 0 IDs exclusivos na leitura atual. Exportado errado: nao consta.	validacao na origem: usar só CORTES.json para editar e recusar perda de linha antes da escrita já existente.	SAIDA-SIMPLES	app/docs/CORTES.json:1; app/docs/CORTES.md:3; bin/gerar_cortes.py:114; bin/gerar_cortes.py:143; app/docs/BACKLOG.md:2788
NAO-LAVRADA-PASSADO	NAO — a célula guarda a ata; falta publicar no ESTADO o contador de dias passados com ata nula.	INSTRUMENTO — 75 células de dias passados sem ata na sonda. Colabs distintos [nao verificado]. Exportado errado: nao consta.	NAO: a falta nasce na lavratura; o vigia precisa tornar o residual visível.	OBRA	app/escala/services/leitor_celula.py:4; bin/gerar_estado.py:232; app/docs/BACKLOG.md:2809
SOMBRA-COM-TETO	NAO — a porta de execução limita CPU, mas não passa limite de memória ao contêiner.	INSTRUMENTO — pico de 8,6 GB RSS com 3 GB livres na VM. Exportado errado: nao consta.	NAO: precisa impor o teto no docker run da porta comum.	OBRA	bin/sombra.sh:182; app/docs/BACKLOG.md:2811
SOMBRA-LEITURA-V3	PARCIAL — há serialização; --rodar ainda usa exclusão, e /sombra é montado com escrita.	INSTRUMENTO — E3 e TIPO rodaram em série; as duas propostas de concorrência foram reprovadas. Exportado errado: nao consta.	NAO: precisa separar leituras concorrentes de escritas e ligar a prova ao conteúdo lido.	OBRA	bin/sombra_trava.sh:21; bin/sombra.sh:190; bin/sombra.sh:619; app/docs/BACKLOG.md:2814
ROTA-DA-PISTA-NO-SUITE	PARCIAL — recortes e pré-opus com --dir vão à pista; a regra posterior também certifica pousos na pista.	INSTRUMENTO — roteamento de suites e espera na trava. Exportado errado: nao consta.	aviso de operação no contrato da suíte: usar --dir para a lateral e seguir a rota de pouso já aprovada.	SAIDA-SIMPLES	bin/suite.sh:397; bin/suite.sh:821; app/docs/BACKLOG.md:2320; app/docs/BACKLOG.md:2629
PISTA-CERTIFICA-POUSO	PARCIAL — compara camadas e prova da execução, limita a estimativa de fila. Paridade no início do job e cancelamento [nao verificado].	INSTRUMENTO [medir] — conferir no lançador jobs com digest/árvore divergentes no início ou vencidos sem cancelar. Exportado errado: nao consta.	NAO: o lançador precisa garantir a paridade antes de executar e cumprir o limite da fila.	MEDIR	bin/pista_certifica.sh:48; bin/suite.sh:546; app/docs/RELATO.md:4759; app/docs/BACKLOG.md:2630
TIPO-DE-BATIDA-DE-PERGUNTA-SEM-AVISO	PARCIAL — já recusa marco oposto em intervalo e avisa admin sem marco; falta aviso para toda troca efetiva de tipo.	COLAB [medir] — contar colabs/dias com tipo trocado no plantio sem mensagem. Exportado errado: nao consta.	aviso no retorno da validação/plantio: exibir o tipo perguntado e o tipo que será gravado.	SAIDA-SIMPLES	app/chamados/services/materializacao.py:759; app/chamados/services/materializacao.py:770; app/docs/BACKLOG.md:805
API-RETIDOS-ROTULO	NAO — a API soma todo status fora em retidos, inclusive rescisão de módulo próprio.	COLAB [medir] — contar rescisões e outras exclusões exibidas sob retidos. Exportado errado: nao consta.	aviso/rotulo na resposta da API: distinguir retenção de exclusão pela classificação já disponível.	SAIDA-SIMPLES	app/api/views_mensageria.py:301; app/docs/BACKLOG.md:807
RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER	PARCIAL — o juiz acha a sobreposição e a porta recusa; faltam detalhes e próximos passos uniformes na tela.	COLAB — 1 colab no caso documentado; [medir] alcance total. Exportado errado: nao consta.	aviso nos retornos de criar, editar e aprovar ausência: mostrar conflito, período, status e ação disponível.	SAIDA-SIMPLES	app/ponto/services/ausencia.py:451; app/ponto/services/ausencia.py:468; app/ponto/views.py:3043; app/docs/BACKLOG.md:823
O122	SIM — barra Atalhos e wizard estão ligados no Plano de Escalas, escopo da etapa 1.	COLAB [medir] — usuários da tela e vínculos consultados. Exportado errado: nao consta.	fecha: ja faz em app/templates/escala/tipos_lista.html:21 e app/escala/views.py:107.	SAIDA-SIMPLES	app/templates/escala/tipos_lista.html:21; app/escala/views.py:107; app/docs/BACKLOG.md:1398; app/docs/BACKLOG.md:1904
O30	SIM — a guia mostra o histórico e o relatório de lote oferece PDF, CSV e ZIP.	COLAB [medir] — pessoas e dias com ausências nos lotes. Exportado errado: nao consta.	fecha: ja faz em app/templates/ponto/partials/painel_ausencia.html:188 e app/relatorios/views.py:386.	SAIDA-SIMPLES	app/templates/ponto/partials/painel_ausencia.html:188; app/templates/relatorios/atestados_lote.html:47; app/relatorios/views.py:386
PDF-UNIAO-HHMM-ENTRE-DATAS	SIM — o aviso de turno a

[truncado em 20000 de 25381 caracteres]

## 11/12 16:47 · sessao 5074a7986d7c · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: medir os residuos em sondas de leitura | onde: app/docs/BACKLOG.md:2360

OBRA 10 | SAIDA-SIMPLES 28 | MEDIR 18 | total 56. Hash da cópia [nao verificado].

```tsv
id	ja_faz	afeta	origem	veredito	prova
O261-E-F5C-PERGUNTA-SEM-ACAO-POSSIVEL	SIM: o Fio retira a ação de pergunta já materializada	COLAB [medir] colabs/dias do Fio, exportado errado: nao consta	A guarda do Fio já resolve no clique	SAIDA-SIMPLES: fecha: ja faz app/chamados/services/raiox.py:177	app/chamados/services/fio.py:539, app/docs/BACKLOG.md:1030
JUIZ-DE-DONO-DO-DIA	PARCIAL: Cadastro x Realidade classifica casos, falta classificar o dia de cada pergunta	COLAB: 394 dias/787 perguntas, distintos [medir], exportado errado: nao consta	NAO: precisa julgar cadastro, batida e estrutura no dia antes de encaminhar	MEDIR: contar colabs distintos nos dias de perguntas sem dono	app/escala/services/cadastro_realidade.py:1180, app/docs/BACKLOG.md:1231, app/docs/CORTES.md:623
VINCULO-LINHA-DO-TEMPO	PARCIAL: a porta recorta vigências, a restrição do modelo só valida a ordem das datas	COLAB: 2 históricos, passivo registrado 0, exportado errado: nao consta	Validar também a reativação na porta de vínculo e listar sobreposições ao DP	SAIDA-SIMPLES: validacao app/colaboradores/services/vinculo.py:53	app/colaboradores/services/vinculo.py:255, app/escala/models.py:1048, app/docs/BACKLOG.md:1278,2216
PLACAR-ESTRUTURAL	SIM: o placar exibe a coerência medida, inclusive os três resultados parciais	INSTRUMENTO: placar. Ele registra ~11,9 h a mais no TXT da 09, sem efeito financeiro do próprio placar	O placar já avisa onde cada resultado diverge	SAIDA-SIMPLES: fecha: ja faz app/core/placar_estrutural.py:701	bin/gerar_estado.py:84, app/docs/BACKLOG.md:342,1324, app/core/placar_estrutural.py:310
O54	PARCIAL: há comparação entre leitores, E6 ainda encontra divergências	COLAB: 4 dias atribuídos no mapa de 06/12 e mais 2 na triagem, frota [medir], erro exportado desses casos: nao consta	NAO: precisa alinhar previsão, turno, fechamento e leitores	MEDIR: contar colabs e dias ainda atribuíveis ao O54, com delta no TXT	app/core/espelho_verdade.py:122,180, app/docs/BACKLOG.md:1508,2360, app/docs/RELATO.md:696
O95	NAO: proximidade do marco pode absorver a saída como pausa sem retorno	COLAB: 1 colab/7 dias, −38,02 h no caso medido, exportado errado: nao consta	Lista DP em Cadastro x Realidade com a escala e as batidas dos 7 dias	SAIDA-SIMPLES: lista DP	app/ponto/turnos.py:1363, app/escala/views.py:515, app/docs/BACKLOG.md:1555
O142	SIM: julga o histórico antes de recortar a janela pedida	COLAB: 33 dias históricos, 22 na 09 exportada, distintos [medir], dinheiro errado exportado: nao consta	A leitura do histórico já resolve a diferença de janela	SAIDA-SIMPLES: fecha: ja faz app/ponto/turnos.py:3233	app/ponto/turnos.py:1933,3237, app/docs/BACKLOG.md:1582
O327	PARCIAL: E6 informa dias comparados, falta publicar cobertura por colab e motivo de recusa	INSTRUMENTO: comp. 10 em sombra, 501/608 avaliados, 107 recusados, exportado errado: nao consta	NAO: o ensaio precisa demonstrar quem conseguiu avaliar e por que se absteve	OBRA	app/ponto/management/commands/e6_oraculo.py:406, app/ponto/services/dia_pago.py:353, app/docs/BACKLOG.md:1847
R1-ESTRUTURA-91	PARCIAL: E6 separa os donos e parte das famílias foi curada, restam divergências do motor e do oráculo	COLAB: 91 dias/38 colabs/444,9 h no censo, 26 dias/16 colabs na sombra da 10 em 24/11, exportado errado: nao consta	NAO: precisa corrigir as divergências de estrutura no cálculo ou no oráculo	OBRA	app/ponto/management/commands/e6_oraculo.py:378, app/docs/BACKLOG.md:1955,2360, app/docs/RELATO.md:4727
MOTOR-LE-O-TURNO	PARCIAL: DiaPago já lê mapa de dias, o motor ainda pode atribuir o dia pelo par anterior	COLAB: 16 dias/12 colabs distintos nas duas medições, exportado errado: nao consta	NAO: cálculo e lavra precisam ler o mesmo par e dia oficiais	OBRA	app/ponto/services/dia_pago.py:128, app/ponto/motor_calculo_v2.py:2691, app/docs/BACKLOG.md:2510, app/docs/RELATO.md:696
FIO-E0-V4-E1-ENTRADAS	SIM: a emissão liga motivo, dia do turno e chamado-destino	COLAB: 0 de 38.326 destinos de outro colab, total de colabs/dias [medir], exportado errado: nao consta	A porta de emissão já liga a pergunta ao fato no nascimento	SAIDA-SIMPLES: fecha: ja faz app/chamados/services/disputa_emissao.py:454	app/chamados/services/disputa_emissao.py:421, app/docs/BACKLOG.md:2528
PRE-MAPA-E4D	PARCIAL: há censo genérico em bin, script específico e matriz na cópia [nao verificado]	INSTRUMENTO: 25 campos, 1.697 leitores, 48 perguntas e 25 portas documentados, exportado errado: nao consta	NAO: a entrega de leitura pede mapa por porta e script reexecutável	MEDIR: conferir se o script específico reproduz o mapa e a matriz	bin/leitores_de_chave.py:748, app/docs/BACKLOG.md:2556, app/docs/RELATO-ARQUIVO.md:48491,48519
ESPURIAS-PRE-MAPA	SIM: medidor no app e leitura registrada, com a segunda sonda registrada para depois	INSTRUMENTO: 94 sítios do medidor, 11 DST-L1, 4 de fixture, exportado errado: nao consta	O registro da leitura atende ao passo autorizado	SAIDA-SIMPLES: fecha: ja faz app/core/medida_turno_do_par.py:447	app/docs/BACKLOG.md:2557, app/docs/RELATO-ARQUIVO.md:48498,48503
RAIZ-DA-DISPUTA	PARCIAL: o fechamento repercute em alguns atos, a regeneração ainda deixa perguntas sem fundamento	COLAB: F4 mediu 77 dias/48 colabs, recontou 52 pares, 66 perguntas pós-regeneração, exportado errado: nao consta	NAO: perguntas e disputa precisam reagir ao mesmo fato na regeneração	OBRA	app/chamados/services/disputa_emissao.py:2037, app/docs/BACKLOG.md:2576,2577,2857
JV1-MERGE-FILA	PARCIAL: o espelho usa janela de feriado, faltam células nas pontas da apuração	DINHEIRO [medir] dias, colabs e rubricas, exportado errado: nao consta	NAO: precisa alimentar as células da borda na apuração	MEDIR: contar dias e colabs afetados nas bordas e somar o delta por rubrica	app/ponto/services/espelho.py:1065, app/ponto/services/fechamento.py:854, app/docs/BACKLOG.md:2774
O168	SIM: o cartório consulta a guarda antes de retratar a cobrança	COLAB [medir] dias e colabs com resposta pendente, exportado errado: nao consta	A guarda do cartório já protege a resposta sem veredito	SAIDA-SIMPLES: fecha: ja faz app/ponto/services/cartorio.py:1341	app/ponto/supra_juiz.py:754, app/docs/BACKLOG.md:1606
O169	SIM: fecha por lastro, conserva a cobrança quando falta medição	COLAB: 11 chamados encerrados com assinatura ainda no dia, 3 colabs no corte de 14 dias, exportado errado: nao consta	O fechamento já depende do fato do dia	SAIDA-SIMPLES: fecha: ja faz app/ponto/services/cluster_espurio.py:78	app/ponto/services/cluster_espurio.py:55,189, app/docs/BACKLOG.md:1608,2721
FIO-E0-V4-E3-LEITORES	PARCIAL: API e vigia leem a tarefa, lista e contador ainda divergem no silêncio vencido	COLAB: 232 pares dia-colab na E3, distintos no resíduo [medir], exportado errado: nao consta	NAO: lista e contadores precisam consultar a mesma tarefa	MEDIR: comparar as projeções e contar colabs/dias divergentes	app/api/views.py:2481, app/chamados/services/painel.py:328, app/docs/BACKLOG.md:2542,2553
E3-CADASTRO-ADMIN	PARCIAL: Cadastro x Realidade lista casos e há sinal de parcial sem período	COLAB: classes P=8 e X3=16 registradas, distintos [medir], exportado errado: nao consta	Lista DP no Cadastro x Realidade para decidir os casos registrados	SAIDA-SIMPLES: lista DP	app/escala/views.py:515, app/chamados/services/disputa_emissao.py:935, app/docs/BACKLOG.md:2548
E3-ENTRADA-ORFA-SEM-TURNO	PARCIAL: espelho encaminha à HE quando há minutos, entrada solta ainda pode gerar pergunta	COLAB [medir] colabs/dias de entrada solta, exportado errado: nao consta	Lista DP no espelho para as entradas soltas, com decisão pela porta existente	SAIDA-SIMPLES: lista DP	app/ponto/views.py:179, app/chamados/services/disputa_emissao.py:289, app/docs/BACKLOG.md:2246, app/docs/RELATO.md:4467
HJ-092	PARCIAL: o marco cobrado prevalece e o Fio já recebe casos ambíguos para decisão	COLAB: 617 ocorrências, 15 com ata certa, colabs [medir], exportado errado: nao consta	Lista DP dos casos ambíguos para decisão no Fio	SAIDA-SIMPLES: lista DP	app/chamados/services/materializacao.py:611, app/chamados/services/fio.py:599, app/docs/BACKLOG.md:804
LANCAR-AUSENCIA-AFASTA-DESLIGADO	SIM: no lançamento de INSS, bloqueia a transição do desligado antes de criar a ausência	COLAB [medir] colabs/dias que acionam a trava, exportado errado: nao consta	A validação e o aviso já existem no lançamento de ausência	SAIDA-SIMPLES: fecha: ja faz app/ponto/views.py:2630	app/ponto/views.py:2663, app/colaboradores/services/colaborador.py:65, app/docs/BACKLOG.md:808
TROCA-DE-POSTO-SEM-VINCULO	PARCIAL: salva o posto cadastral, o vínculo vigente pode conservar outro posto	COLAB: 45 com postos diferentes, exportado errado: nao consta	Aviso em Vincular posto e lista DP dos vínculos divergentes	SAIDA-SIMPLES: aviso app/colaboradores/views.py:329	app/colaboradores/views.py:352, app/escala/alimentacao.py:240, app/docs/BACKLOG.md:880
SILENCIO-VENCIDO-VOLTA	PARCIAL: o contador inclui vencidos, o verbo Histórico ainda os tira da lista	COLAB: 12 chamados vencidos, colabs/dias [medir], exportado errado: nao consta	NAO: lista e contador precisam da mesma leitura no vencimento	MEDIR: contar colabs/dias com cobrança vencida omitida na lista	app/chamados/services/painel.py:190,328, app/chamados/services/verbos.py:51, app/docs/BACKLOG.md:915
PERGUNTA-VIVA-LOGA-PREVISTO-COMO-FALHA	NAO: divergência prevista ainda é registrada como ERROR	INSTRUMENTO: 729 ERROR em 24 h, 125 perguntas, 0 HTTP 500, exportado errado: nao consta	Retirar o ERROR esperado na materialização, manter aviso simples se houver necessidade de trilha	SAIDA-SIMPLES: aviso app/chamados/services/materializacao.py:604	app/core/observ.py:79, app/docs/BACKLOG.md:1138
CAL-CUSTO-NO-MAPA-DE-FUROS	PARCIAL: há carga em lote e o calendário repete carga por card	INSTRUMENTO: consulta por card visível no código, +750/request estimado, exportado errado: nao consta	NAO: precisa reaproveitar a carga nas janelas compatíveis	OBRA	app/relatorios/furos.py:148,185, app/colaboradores/services/calendario.py:354, app/ponto/turnos.py:3330, app/docs/BACKLOG.md:1182
HE-DE-14H-NUM-DIA (col945 12/09)	SIM: causa localizada no par de 24 h, a leitura atual deixa aberto e calcula HE zero	DINHEIRO: 1 colab/dia, indício de 890,29 min HE gravados na 09 exportada, valor no TXT [medir]	Lista DP da folga indefinida e da batida para revisar o caso histórico	SAIDA-SIMPLES: fecha: ja faz app/ponto/turnos.py:1453	app/docs/BACKLOG.md:1254, app/docs/GRADE-MESTRA.md:190
O-JANELA-HE	SIM: pontas passam pelo marco, pela decisão de HE e pelo portão de exportação	DINHEIRO: −226,42 h no ajuste, 72 atos, colabs/valor [medir], exportado errado: nao consta	A conferência cabe na Gestão de HE existente	SAIDA-SIMPLES: fecha: ja faz app/ponto/motor_calculo_v2.py:1966	app/ponto/views.py:528, app/folha/porta_export.py:894, app/docs/BACKLOG.md:1256,1285
O-GEO-DECISAO	PARCIAL: autoriza/retrata e classifica ping, faltam ato único e aviso por episódio	COLAB: 444/480 sem ping, 6.143/6.177 turnos sem ping na janela medida, exportado errado: nao consta	NAO: o cliente precisa emitir sinal confiável antes do aviso por turno	OBRA	app/chamados/services/acoes_chamado.py:171,251, app/ponto/presenca.py:29, app/docs/BACKLOG.md:1316, app/docs/RELATO-ARQUIVO.md:985,989
O101	SIM: Passe Livre exige motivo e grava antes e depois	COLAB: 15 isentos, 2 com trilha no censo, exportado errado: nao consta	O Passe Livre já valida o motivo no ato	SAIDA-SIMPLES: fecha: ja faz app/colaboradores/views.py:170	app/colaboradores/views.py:190, app/docs/BACKLOG.md:1419
O99	PARCIAL: rege­ra TXT com histórico, a correção dos vínculos foi encaminhada ao admin	DINHEIRO: DNA 7 colabs/84 dias, S84 relavrou 12, TXT da 09 não regerado no ato, erro no TXT: nao consta	Lista DP dos vínculos do COL900, conforme corte B	SAIDA-SIMPLES: lista DP	app/folha/management/commands/regerar_txt_dominio.py:123, app/docs/BACKLOG.md:1421, app/docs/RELATO-ARQUIVO.md:1810
O10	PARCIAL: a porta confirma o par com anexos e trilha, falta opção no Resolver dia	DINHEIRO: 16 lançamentos, 12 aprovados, 33,22 h na 0200 antes do TXT 09, erro exportado [nao verificado]	NAO: a confirmação precisa gravar os dois dias no mesmo ato	MEDIR: cruzar as trocas por colab/dia com a rubrica no TXT vigente	app/ponto/portas/celula.py:763, app/docs/BACKLOG.md:1432,2747, app/docs/RELATO-ARQUIVO.md:16325,19789
O28	PARCIAL: o rótulo já explica desconto, a regra congelada ainda suprime	DINHEIRO: 1 dia/300 min sem desconto, frota [medir], exportado errado: nao consta	Cadastrar DESCONTA para saída antecipada em Tipos de Ausência	SAIDA-SIMPLES: validacao app/ponto/views_tipos_ausencia.py:64	app/ponto/catalogo/ausencias.py:91, app/ponto/services/dia_decidido.py:254, app/docs/BACKLOG.md:1478
O58	PARCIAL: registra a emissão de PDF livre, hash livre ainda espera parecer	COLAB: 1.709 de 1.720 espelhos sem hash no censo, distintos [medir], exportado errado: nao consta	NAO: o hash auditável exige geração e verificação do PDF	MEDIR: contar colabs distintos com emissão livre sem hash	app/relatorios/services.py:101,115, app/docs/BACKLOG.md:1512
O175	NAO: o comando recompõe turnos sem travar a competência entregue	COLAB: 998 turnos/402 colabs na 09 exportada, em sombra, dinheiro errado exportado: nao consta	NAO: precisa impedir a escrita conforme a competência de cada turno	OBRA	app/ponto/management/commands/materializar_turnos.py:24, app/ponto/nucleo.py:40,62, app/docs/BACKLOG.md:1614
O213	SIM: a sonda conta divergências e expõe os IDs	COLAB: 213 perguntas divergentes no censo, colabs/dias [medir], exportado errado: nao consta	O censo existente serve de aviso para revisão	SAIDA-SIMPLES: fecha: ja faz app/chamados/management/commands/medir_ramo_slot_celula.py:203	app/chamados/management/commands/medir_ramo_slot_celula.py:214, app/docs/BACKLOG.md:1649
O243	PARCIAL: existem censos por família, faltam revisão e ranking de duração dos testes	INSTRUMENTO: revisão por família, marco registrado 19/20, efeito da lacuna [nao verificado], exportado errado: nao consta	NAO: poda de teste requer prova de que o selo cobre a mesma regra	MEDIR: cronometrar testes e conferir cobertura pelos selos	bin/esmeril_familias.py:32, bin/esmeril_turno_censo.py:3, app/docs/BACKLOG.md:839,1658
INTERVALO-DECLARADO	PARCIAL: a célula cobra a saída e a validação aciona recálculo, efeito exato na indenização [nao verificado]	DINHEIRO: 84 colabs/132 dias/131,4 h de intra na 10, exportado errado: nao consta	NAO: a aprovação precisa atualizar o registro e a indenização do mesmo dia	MEDIR: rastrear saída ausente com retorno batido, da aprovação até a rubrica	app/chamados/services/fabrica_da_celula.py:207, app/chamados/services/validacao.py:811, app/docs/BACKLOG.md:1688
INTERMITENTE-K-FORA-DO-DNA	NAO: réguas antigas ainda leem a largura da pausa no template vivo	COLAB [medir] colabs/dias históricos que dependem do template, exportado errado: nao consta	NAO: a largura histórica precisa sair do DNA do dia	MEDIR: comparar dias antigos antes e depois de uma mudança de pausa em leitura	app/escala/utils.py:1483,1494, app/docs/BACKLOG.md:1712
INTERMITENTE-CONVOCACAO-CADASTRO	NAO: o tipo deixa o dia sem previsão e a leitura infere convocação da batida	COLAB: 1 caso registrado, frota [medir], exportado errado: nao consta	Cadastrar o dia convocado na Grade pela porta de edição do dia	SAIDA-SIMPLES: validacao app/ponto/portas/celula.py:643	app/escala/models.py:820, app/escala/utils.py:1613, app/docs/BACKLOG.md:1713,2554,2747
O275	PARCIAL: há cadastro por vínculo e ato avulso no calendário, falta a regra recorrente no tipo SDF	COLAB [medir] colabs/dias SDF, exportado errado: nao consta	Lista DP no calendário para marcar os feriados avulsos como dias previstos	SAIDA-SIMPLES: lista DP	app/ponto/views.py:3714, app/colaboradores/services/calendario.py:882, app/escala/models.py:1380, app/docs/BACKLOG.md:1745
O277	PARCIAL: motor já corta a dobra intermitente, faltam a regra SDF e seu reflexo no cartão	DINHEIRO: SDF [medir]. Intermitente: 24,60 h pagas a 2 na 09 exportada e 35,64 h a 3 na 10 então aberta	NAO: cálculo e cartão precisam ler a regra SDF do cadastro da O275	MEDIR: cruzar feriados SDF e horas em dobro por colab/dia no TXT	app/ponto/motor_calculo_v2.py:3883,3996, app/docs/BACKLOG.md:1747,2489, app/docs/RELATO-ARQUIVO.md:902,904
CARIMBO-POR-ORIGEM	PARCIAL: há campo auto_now, reabrir grava estado e deixa seu carimbo parado	INSTRUMENTO: 105 sítios censados em 23 modelos, dois defeitos de carimbo registrados, exportado errado: nao consta	NAO: o escritor precisa atualizar estado e carimbo no mesmo ato	OBRA	app/ponto/models.py:482, app/ponto/services/fechamento.py:1615,1620, app/docs/BACKLOG.md:1789
EMPATES-SEM-VIGENCIA	PARCIAL: o juiz filtra vigência, o contador da tela agrupa todas as linhas ativas	COLAB [medir] universo dos grupos marcados em falso, exportado errado: nao consta	Aviso na lista de Aplicações de CCT pela vigência do juiz, retirando a contagem paralela	SAIDA-SIMPLES: aviso app/core/views_config.py:377	app/core/services/aplicacao_convencao.py:51, app/core/regua_cct.py:259, app/templates/core/config/aplicacoes.html:67, app/docs/BACKLOG.md:1792
GRAVADO-NAO-CARIMBA-A-REGUA	PARCIAL: DiaPago carimba por dia, FechamentoMensal sem DiaPago fica sem régua identificável	COLAB: 17 de 17 fechamentos retidos sem régua identificável pelo carimbo, exportado errado: nao consta	NAO: precisa gravar a régua na própria lavra para poder auditar depois	OBRA	app/ponto/models.py:377,401, app/folha/porta_export.py:286, app/docs/BACKLOG.md:1815
JANELA-DO-NOTURNO-CRAVADA	NAO: calcula 22h–05h e trata prorrogação, falta cadastrar os limites da CCT	DINHEIRO [medir] delta da rubrica 25 só pela janela da CCT, exportado errado: nao consta	NAO: o motor precisa consumir os limites cadastrados no cálculo	MEDIR: comparar rubrica 25 por colab/dia mantendo a posição da pausa fixa	app/ponto/motor_calculo_v2.py:82,99, app/core/models.py:72, app/docs/BACKLOG.md:1832, app/docs/RELATO.md:58
TOLERANCIA-SEM-LEITOR	NAO: Sindicato guarda 5/10 configuráveis, a apuração de HE ainda lê constante	DINHEIRO [medir] colabs/dias e rubricas, há caso de teste semanal de 0 a 15 min, exportado errado: nao consta	NAO: atraso e HE precisam consumir a tolerância vigente no cálculo	MEDIR: comparar atraso e HE com as tolerâncias cadastradas por CCT e dia	app/core/models.py:59, app/ponto/motor_calculo_v2.py:3436, app/docs/BACKLOG.md:1834, app/docs/RELATO.md:1165
BO-HE-RECUSAR-LOTE-500	SIM: a decisão do dia é atômica e o lote chama essa mesma porta	COLAB: 71 atos após a cura, 0 erros de HE no relato, distintos [medir], exportado errado: nao consta	A transação já cobre a trava de cada decisão	SAIDA-SIMPLES: fecha: ja faz app/ponto/portas/he.py:177	app/ponto/portas/he.py:215,285, app/docs/BACKLOG.md:1849
LAUDO-col33-0310	SIM: cartório permite rejulgar o dia antigo, universo A aplicado com col33 fora da retenção	COLAB: 13 colabs/18 células no universo A, delta dinheiro 0, exportado errado: nao consta	A porta do cartório já executa o rejulgamento do recorte	SAIDA-SIMPLES: fecha: ja faz app/ponto/services/cartorio.py:2396	app/docs/BACKLOG.md:1908
EFEITO-NONE-UM-LEITOR	PARCIAL: a entrada atual valida o tipo, os leitores ainda divergem para o legado fora do catálogo	COLAB: 6 registros, até 6 colabs, 3 aprovados em entregue e 0 em aberta, dinheiro errado exportado: nao consta	Lista DP dos tipos legados na Central de Ausências, com a validação existente na entrada	SAIDA-SIMPLES: lista DP	app/ponto/services/ausencia.py:326, app/ponto/services/fechamento.py:909, app/ponto/services/dia_decidido.py:523, app/docs/BACKLOG.md:2079
DIA-SEM-TRABALHO-PORTA	SIM: espelho mostra o estado do dia e leva o admin à decisão de HE em folga/feriado	COLAB: 3 dias sem publicação examinados na L1, total de colabs/dias [medir], exportado errado: nao consta	O aviso do espelho já leva à Gestão de HE	SAIDA-SIMPLES: fecha: ja faz app/templates/pon

[truncado em 20000 de 23892 caracteres]

## 11/12 16:46 · sessao a6e9ad7d642c · - · - · origem=Ronald (tmux)

- **REESCREVE-DOC.** `CLAUDE.md:210-211` cita a obra e `test_oraculo_r1_c33.py` no gatilho inicial 0750. Sai a referência à implantação. O rito geral está em `CLAUDE.md:185-207`. `.claude/skills/estrutural/SKILL.md:14` e `app/docs/ESTRUTURAL.md:34-44` devem retirar R1/ordem/percentual e atualizar o endereço do juiz preservado. `app/docs/LEIS.md:122,154,203` cita comando, selo, cadência e amarelo. Preservar as regras de dono, bateria e invariantes.
- **REESCREVE-DOC.** `app/docs/BACKLOG.md:9,1996` mantém ORACULO/REMEDE na ordem viva. `:830,841-842,1133,1324,1508,1707,2059-2061,2299,2360,2820,2824` registra R1 como atividade, destino ou evidência. Fechar a obra e referências operacionais, preservando medições datadas e bugs de motor. `app/docs/GRADE-MESTRA.json:38,55,244,567-568,713,1241` e sua projeção `app/docs/GRADE-MESTRA.md:73,90,303,728-729,946,1769` repetem ficha dos 43, termômetro, tarefas de placar e O54. A fonte editável é o JSON. `bin/placar_grade.py:56`.
- **MANTEM.** `app/docs/CORTES.md:379,623` e `app/docs/CORTES.json:34-35,2198` são registros literais da implantação e da regra do juiz de dono. O JSON é a fonte do Markdown. `bin/gerar_cortes.py:23,99`. `app/docs/CORTES.md:242,590` e `app/docs/CORTES.json:1926` usam R1 para fila de reserva Codex. `app/docs/CORTES.md:484` e `app/docs/CORTES.json:1195` usam “SOMA/R1” como referência de propriedade de motor. `app/docs/LEIS.md:153,435` registra origem histórica da L-115. `app/docs/LEIS.md:177` refere-se à versão de lavratura de `DiaPago`. `.claude/skills/dinheiro-e-exportacao/SKILL.md:25-29` trata do ESPELHO-ONLINE operacional. `app/docs/PLANO-PADROES.md:11,28-34` é O-PROJECOES, aplicado à antiga série de R1 por `app/docs/PROMPTS.md:3609`.
- **MANTEM.** Em `app/docs/TICKETS.md:247,254,260-262,296,314` estão fatos históricos do estrutural e E6. `app/docs/TICKETS.md:502,585,1014`, `app/docs/ARVORE-NAO-COMMITADA.md:235,293` e `eval/README.md:3-4` citam o oráculo do copiloto, implementado independentemente em `eval/oraculo.py:1,120-121` e usado por `eval/harness.py:12,75`. `app/docs/TICKETS.md:840,843,849` usa R1 para LIMBO-PLANO-FOLGAS. `app/templates/chamados/partials/modal_fio.html:423` e `app/chamados/tests/fixtures/rota_b_legacy/modal_fio.html:411` usam R1 para reabertura E4C-F5. `app/docs/PROMPTS.md:203,231,351,353,1110,3516,3582,3606,3609-3611,3623,3626,3647,3658` e `app/docs/RELATO-ARQUIVO.md:339,639,784,862,55766,55768,56563,56853` são atas históricas. Atualização do estado ativo caberia em `app/docs/RELATO.md:1,24`.
- **Pétrea.** `CLAUDE.md:249-259,268-278` e `.claude/skills/codex-e-agentes/SKILL.md:16-30` distinguem censo de construção. `bin/codex_pergunta.sh:283-287` aplica a guarda a `crons.py`, pacote `models/`, `CLAUDE.md`, `.claude/` e `.git*`. `CLAUDE.md:255` distingue `models.py` de `models/`.
- **43 dias.** A ficha lista 17 madrugada, 11 posicional, 3 vão e 12 pausa. `app/docs/GRADE-MESTRA.md:303`. As quatro classes têm leis indicadas em `app/docs/RELATO.md:706`. Os documentos registram dois casos de corte acima de 14 h sem chaves na foto anterior e 43 dos 57 na última classificação, com outros 12 sem nome. `app/docs/BACKLOG.md:2820,2824`. `app/docs/RELATO.md:694` registra ausência de `causas.md` e do aviso 1611. As oito chaves de `app/docs/RELATO.md:696` são de um anexo, e a correspondência com o conjunto original fica em aberto em `app/docs/RELATO.md:4400`. Há três casos sintéticos decididos na L-032, com resultados 480 min, 300 min e 510/90 min. `app/docs/PROMPTS.md:3647`, `app/docs/RELATO.md:32,56`. Correspondência nominal dos 43 [nao verificado].
- **Testes.** `app/docs/BACKLOG.md:2150` anuncia matriz PAR de 29 casos com entrada e cópias externas. Há casos do motor real em `app/ponto/tests/test_ramo2b_turno_que_cruza.py:243-302`, matriz e controle da O280 em `app/ponto/tests/test_o280_bateria_da_lei.py:199,1110,2872`, e regras de madrugada, pausas e posição em `app/ponto/tests/test_bateria_lavratura.py:501,904,1292`. O E2E sintético de competência exercita batidas, apuração e valores literais de gabarito em `app/folha/tests/test_inventario_competencia.py:120-141,288-295`. O FOL-13 existe em `app/folha/tests/test_inventario_folha.py:333-354`. Faz dois POSTs reais, cada qual recalcula em leitura (`app/folha/views.py:181-183`), e compara bytes, total e HE50 esperada. Há uma lavratura explícita inicial via `app/ponto/tests/test_inventario_escala.py:159-162`. Um teste de duas relavraturas persistentes seguidas de comparação do TXT não foi localizado.

## 11/12 16:46 · sessao 773b1403086f · PAR-PELO-TURNO · construtor · origem=Code

**Achado 2.** Corrigi os dois erros de fixture usando `Turno` real. As asserções originais passaram em memória, e cada mutante produziu uma falha de negócio. [Teste da bateria](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_bateria_lavratura.py:1513) · [Mutantes](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:19) [nao verificado]

Parei nos dois testes de virada e preservei os gabaritos. O primeiro par vale 240 min e o segundo vale 300 min, após um vão de 4 h. Falta à matriz decidir se, com DNA parcial, os 300 min pertencem a 20/11 ou a 21/11. [Conta e evidências](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:8) [nao verificado]

O recorte Django, a matriz completa e a bateria L-114 seguem [nao verificado]. A execução local parou antes da coleta por falta de `django.core`. [manage.py](/home/ronald/wt-codex-par-pelo-turno-075322/app/manage.py:11)

## 11/12 16:45 · sessao 3390e039aaec · - · - · origem=Ronald (tmux)

O principal bloqueio para apagar `e6_oraculo.py` é `InsumosDoDono`: o objeto de produção ainda executa `minutos_do_oraculo(ts)` sem `pares=` e usa a paridade de `horas` para julgar o dono. A lista Cadastro x Realidade e as pautas consomem essa classificação. O `diff_calculador` também usa a sequência como padrão. [app/ponto/management/commands/e6_oraculo.py:149](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/ponto/management/commands/e6_oraculo.py:149), [app/escala/services/cadastro_realidade.py:1076](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/escala/services/cadastro_realidade.py:1076), [app/ponto/management/commands/pautas_discordantes.py:86](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/ponto/management/commands/pautas_discordantes.py:86), [app/ponto/management/commands/diff_calculador.py:275](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/ponto/management/commands/diff_calculador.py:275).

O registro manual E6 e a autópsia independente saem. No gerador do ESTADO, saem a coleta de data exclusiva do R1, o painel do termômetro e a leitura de `logs/e6_placar.json`. Seguem o placar estrutural principal, as etapas restantes e o publicador do ESTADO. [app/config/crons.py:1082](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/config/crons.py:1082), [app/config/crons.py:1102](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/config/crons.py:1102), [bin/gerar_estado.py:32](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/bin/gerar_estado.py:32), [bin/gerar_estado.py:146](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/bin/gerar_estado.py:146).

`vigiar_txt_dominio` segue contando suas duas perguntas. O comentário do cadastro de crons afirma leitura do juiz do dono, mas a implementação apenas o cita. A tela e o PDF de Cadastro x Realidade seguem exibindo o dono vindo da lista. [app/config/crons.py:2223](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/config/crons.py:2223), [app/folha/services/vigia_txt.py:355](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/folha/services/vigia_txt.py:355), [app/templates/escala/cadastro_x_realidade.html:31](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/templates/escala/cadastro_x_realidade.html:31), [app/escala/services/cadastro_realidade.py:1311](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/escala/services/cadastro_realidade.py:1311).

## 11/12 16:44 · sessao ecc5ca798dc4 · - · - · origem=Ronald (tmux)

Auditoria dos 14 IDs enviada à raiz. O-GEO-DECISAO e O175 têm alcance documentado e lacunas de código. Em O277, as 24,60 h na competência exportada pertencem ao ramo intermitente, já tratado no motor. O ramo SDF segue para medição. [app/docs/RELATO-ARQUIVO.md:985,989,902,904] [app/docs/BACKLOG.md:1614,1747,2489] [app/ponto/motor_calculo_v2.py:3883,3996]

## 11/12 16:44 · sessao b60cc93e591c · - · - · origem=Ronald (tmux)

**(c) Os 43 dias.** Há quatro causas registradas por classe. Madrugada atribuída ao dia do turno, 17 casos, L-085/L-020. Pareamento posicional, 11, L-087/BUG-144/L-115. Corte por vão, 3, L-084. Pausa curta com intervalo pré-assinalado, 12, L-032, col252. A classificação agregada aparece em `app/docs/GRADE-MESTRA.md:303`, `app/docs/RELATO-ARQUIVO.md:45487–45488` e `app/docs/RELATO.md:706`. A lista original dia a dia [nao verificado]. `app/docs/RELATO.md:694` registra que `causas.md` e o aviso 1611 citados pela GRADE já faltavam em `logs/`. As chaves R32, R47–48 e R63–64 vinculadas a col746/col112 por pareamento e col252 por pausa são candidatas em `app/docs/BACKLOG.md:830`. Os 15 encaminhados em `app/docs/BACKLOG.md:842` e os dois casos noturnos agregados depois em `app/docs/BACKLOG.md:2299` vêm de outros recortes. Identidade desses casos no conjunto original [nao verificado].

Há enunciados de lei prontos para reproduzir. O corte L-032 decide 480 min com duas pausas fixas, uma batida, 300 min com janela de pausa parcialmente atravessada, e 510 min realizados com 90 min de pausa no turno 07–17 com dois intervalos fixos. `app/docs/PROMPTS.md:3647`, `app/docs/RELATO.md:32` e `app/docs/RELATO.md:56`. Para corte, o registro inicial destinou dois casos à bateria sem listar as chaves em `app/docs/RELATO-ARQUIVO.md:45588`. A cópia contém casos nomeados da mesma classe, col109 26/08 e col830 06/09, em `app/ponto/calculador/nucleo.py:171–175`. Para col109, o relato fecha a conta em 704 min, com jornada de 729 min e 25 min de pausa, e explica a saída orfanada pelo corte. `app/docs/RELATO-ARQUIVO.md:4590`, `app/docs/RELATO-ARQUIVO.md:4596–4601`. Col830 tem uma reprodução do sintoma antigo em `app/ponto/tests/test_e6_turno_nao_cresce_sem_fim.py:101–118`. O vínculo nominal desses casos da competência 09 com o lote V0 das competências 10/11 [nao verificado]. `app/ponto/calculador/nucleo.py:16`, `app/docs/RELATO-ARQUIVO.md:45590`.

**(d) Testes existentes.** `test_par_pelo_turno_matriz.py` não foi encontrado na cópia. A matriz RED 22/22 da PAR é registrada fora do main, e o RELATO também registra uma suíte de matriz mais noturno com 39 testes verdes na árvore de trabalho. `app/docs/RELATO.md:704–705`, `app/docs/RELATO.md:824–826`. O motor real já tem os casos de noturno sem cabeça, entrada depois da meia-noite, controles diurnos, feriado no dia do turno e saída após meia-noite, pela chamada de produção a `calcular_mes`. `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:147–156`, `:178–193`, `:305–314`, `:438–450`. Há bateria ampla em `app/ponto/tests/test_o280_bateria_da_lei.py:1110` e `:2849`. O Inventário pela Regra contém gabaritos da bateria anexa, batidas sintéticas explícitas e materialização, recálculo, `DiaPago` e rubricas no TXT. `app/ponto/tests/test_inventario_escala.py:1`, `:125–137`, `:159–173`, `app/folha/tests/test_inventario_folha.py:88–106`, `:292–331` e `app/folha/tests/test_inventario_competencia.py:1`, `:85–118`. Competência real de produção com gabarito independente conferido [nao verificado].

**Repetição do TXT existe.** `FOL-13` fecha uma vez, faz dois POSTs de exportação, compara bytes e totais e confere a HE50 de 60 minutos pela soma lida no TXT. `app/folha/tests/test_inventario_folha.py:97–106`, `:333–354`. Há recálculo repetido separado, conferindo 10 h de falta e uma única linha de fechamento. `app/ponto/tests/test_ferias_dia21.py:122–148`. Um único teste recalculando duas vezes com a mesma entrada e também comparando os dois TXTs [nao verificado].

## 11/12 16:44 · sessao 2318927f190a · - · - · origem=Ronald (tmux)

Auditoria dos 14 IDs enviada em TSV. Para `MOTOR-LE-O-TURNO`, as duas medições documentam 16 dias de 12 colaboradores distintos. O total atual permanece [nao verificado]. app/docs/BACKLOG.md:2510; app/docs/RELATO.md:696

## 11/12 16:43 · sessao dfd3afdddd5b · - · - · origem=Ronald (tmux)

Auditei os 14 IDs atribuídos e enviei o TSV ao agente principal. A proposta soma 1 OBRA, 10 SAÍDA-SIMPLES e 3 MEDIR.

A O169 já fecha chamados de cluster por lastro do dia. O código consulta células dos chamados vivos de qualquer idade e conserva o chamado quando falta medição. O registro histórico aponta 18 chamados, 11 encerrados com a assinatura ainda presente e 3 encerrados pelo sistema aos 14 dias, de 3 colaboradores distintos. [app/ponto/services/cluster_espurio.py:55](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/ponto/services/cluster_espurio.py:55) · [app/docs/BACKLOG.md:1608](/home/ronald/codex_ws/7f73a7391c96f750cd43a91eef97c7acc2b70baa/app/docs/BACKLOG.md:1608)

## 11/12 16:38 · sessao 2ce9e9c407ed · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: conferir divergencias de pouso e destino | onde: app/docs/BACKLOG.md:1515

VIVA 30 | POUSADA 11 | ABSORVIDA 9 | RENOMEADA 0 | MORTA 65 | Total 115

```tsv
id	classe	destino_ou_commit	ultima_mexida	prova
O303	MORTA	-	2026-10-17	BACKLOG:1774
CITACAO-POR-LINHA-DERIVA	MORTA	-	2026-10-18	BACKLOG:1793
TRAVA-FILA1-STRING-E-TRUTHY	MORTA	-	2026-10-19	BACKLOG:1811
CELULA-DE-ESTADO-TEM-FORMA	MORTA	-	2026-10-19	BACKLOG:1812
PROTEGE-VAZIA-EM-55-LEIS	VIVA	-	2026-11-20	RELATO:5888, RELATO:5646
RESIDUO-PREMIG-NO-BIND-MOUNT	VIVA	-	2026-11-20	RELATO:5880, RELATO:5646
REVERSAO-DA-10-NAO-COBRE-O-CARIMBO-DO-ESPELHO	MORTA	-	2026-10-19	BACKLOG:1826
APLICACAO-ATIVA-EM-EMPRESA-SEM-CCT	MORTA	-	2026-10-19	BACKLOG:1828
CENSO-PRATICA-DECLARADA-X-LEI-E-CCT	MORTA	-	2026-10-19	PROMPTS:1294
O324	MORTA	-	2026-10-22	BACKLOG:1844
O326	MORTA	-	2026-10-22	BACKLOG:1846
BREAKER-COSMETICO-DISPARA-SEM-CONTADOR	MORTA	-	2026-10-22	BACKLOG:1853
PAPEL-PRAZO-CABECALHO	MORTA	-	2026-10-27	BACKLOG:1898
ESMERIL-V2	VIVA	-	2026-12-06	PROMPTS:3611
SELO-FASE-12X36-MEIA-NOITE	MORTA	-	2026-10-27	BACKLOG:1923
DEPLOY-SEM-SOMBRA-SO-NO-1O-ARG	MORTA	-	2026-10-27	BACKLOG:1924 [nao verificado]
FOTOS-SO-A-DE-HOJE-SEM-LEITOR	MORTA	-	2026-10-26	BACKLOG:1934
PASTA-DE-SELOS-NO-PUSH	MORTA	-	2026-10-26	BACKLOG:1941 [nao verificado]
CRONS-DURACAO-CRESCERAM	MORTA	-	2026-10-25	BACKLOG:1953
AUDITOR-ESPELHO	MORTA	-	2026-10-25	BACKLOG:1958
AUDIT-[nome]-0311	MORTA	-	2026-11-04	BACKLOG:1967
VERIFICADOR-EM-FABLE	POUSADA	4377684ae	2026-11-11	4377684ae (item 1), contradiz BACKLOG:2551
CODEX-CONSTRUTOR-NEGOCIO	POUSADA	a1d70f619	2026-11-07	a1d70f619, contradiz BACKLOG:2066
CODEX-BANCO-DIRETO	MORTA	-	2026-11-06	PROMPTS:1903
CONFIG-RAIZ-INERTE-EM-APP	MORTA	-	2026-11-05	PROMPTS:1877
CODEX-PRE-DESENHO-PILOTO	MORTA	-	2026-11-05	PROMPTS:1886
BO-[nome]-0511-CENSO	MORTA	-	2026-11-05	BACKLOG:2078
CODEX-QUEIMA-B	MORTA	-	2026-11-05	BACKLOG:2084
HJ-INGESTAO-0511	MORTA	-	2026-11-05	BACKLOG:2089
ESPURIA-E-O-QUE-E	MORTA	-	2026-11-06	PROMPTS:1909
ESMERIL-SEMANTICA	VIVA	-	2026-11-22	PROMPTS:2804
E-SEM-VIVA-B-VIGIA-POR-DIA	MORTA	-	2026-11-06	BACKLOG:2277
BO-[nome]-0611	ABSORVIDA	BO-[nome]-0611-V2	2026-11-06	BACKLOG:2279, BACKLOG:2278
BUG-DEPLOY-PORTAO-ANTES-DO-MIGRATE	POUSADA	9c07f08a7	2026-11-09	9c07f08a7
DEPLOY-RESPAWN-SEM-PORTAO	MORTA	-	2026-11-09	PROMPTS:1998 [nao verificado]
ATOMICIDADE-DA-PORTA-DIVIDA	MORTA	-	2026-11-08	BACKLOG:2532
SIGPIPE-PRINTF-CAT-GREP-Q	MORTA	-	2026-11-08	BACKLOG:2533
PORTA-QUE-NAO-AGE	ABSORVIDA	MAPA-DO-FIO-MORTO	2026-11-12	PROMPTS:2160, BACKLOG:2580
RESPOSTAS-1211-1230	POUSADA	0a747193e	2026-11-12	0a747193e (item 2), contradiz BACKLOG:2582
HOOK-B3-PAREI-LEGITIMO	VIVA	-	2026-11-19	PROMPTS:2612
RAIA-2-BO-VISIVEL	VIVA	-	2026-11-11	BACKLOG:2646
AUDITORIA-TRAVAS-POS-RESET-PADRAO-NA	MORTA	-	2026-11-10	BACKLOG:2653
BO-ROTULO-FILA-DA-FORMA	VIVA	-	[nao verificado]	[nao verificado]
BRIEF-COM-PROCEDENCIA	ABSORVIDA	AUDITORIA-DE-TRAVAS-2111	2026-11-21	BACKLOG:2045
PLACAR-PNA-ESPERADO-POR-DONO	MORTA	-	2026-11-10	BACKLOG:2701
SELO-MENSAGEM-NO-COMMIT-MSG	MORTA	-	2026-11-09	BACKLOG:2722 [nao verificado]
PAUTA-PREFIXO-IDENTIDADE-NO-TEXTO	MORTA	-	2026-11-10	BACKLOG:2724
ACHADO-POR-CASA-TOKEN-EM-PROSA	MORTA	-	2026-11-09	BACKLOG:2728
AUDITORIA-0911	MORTA	-	2026-11-09	BACKLOG:2733
SEGREDO-ARGV-RESIDUO	VIVA	-	2026-11-30	BACKLOG:2734
SOMBRA-CARIMBO-MENTE	VIVA	-	2026-11-30	BACKLOG:2735
CODEX-2-RAIAS-PORTAO-CPU	VIVA	-	2026-11-21	RELATO:5154, BACKLOG:2042
PECAS-APOSENTAVEIS-NO-ESTADO	ABSORVIDA	ESMERIL-V2	2026-11-30	BACKLOG:2741, PROMPTS:2021
AKITA-MERGE-SEM-LINHA	MORTA	-	2026-11-06	BACKLOG:2754
E-SEM-VIVA-CACA	MORTA	-	2026-11-06	BACKLOG:2757
CRONS-MARCA-RELOGIO	VIVA	-	2026-11-20	BACKLOG:2766
CRIVO-AINDA-VALE	MORTA	-	2026-11-05	PROMPTS:1865
MARCO-DE-CLEAR-NAO-GRAVOU	MORTA	-	2026-11-05	PROMPTS:1873
TOAST-SELO-APELIDO	MORTA	-	2026-11-04	BACKLOG:2784
OTIMIZA-DUPLA	MORTA	-	2026-11-04	PROMPTS:1848, fe7fa8259
CORTES-JSON-DEFASADO	VIVA	-	2026-11-11	BACKLOG:2788
PROPORCAO-FILA-OPUS-V11	ABSORVIDA	AUDITORIA-DE-TRAVAS-2111	2026-11-21	BACKLOG:2045
NAO-LAVRADA-PASSADO	VIVA	-	2026-11-12	BACKLOG:2809
SOMBRA-COM-TETO	VIVA	-	2026-11-12	BACKLOG:2811
SOMBRA-LEITURA-V3	VIVA	-	2026-11-13	BACKLOG:2814
ROTA-DA-PISTA-NO-SUITE	VIVA	-	2026-11-16	BACKLOG:2629 [nao verificado]
PISTA-CERTIFICA-POUSO	VIVA	-	2026-11-21	RELATO:5152 [nao verificado]
TIPO-DE-BATIDA-DE-PERGUNTA-SEM-AVISO	VIVA	-	2026-11-13	PROMPTS:2239
API-RETIDOS-ROTULO	VIVA	-	2026-11-13	BACKLOG:807
RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER	VIVA	-	2026-11-29	PROMPTS:3289
TENTATIVA-DO-ADMIN-VIRA-COBRANCA	MORTA	-	2026-10-27	BACKLOG:911
CAL-RODAPE-E-PDF-SEM-CERTIDAO	MORTA	-	2026-10-30	BACKLOG:1185
O256	POUSADA	914fba409	2026-12-05	914fba409, PROMPTS:3547
AVISO-ENTRADA-ANTECIPADA	MORTA	-	2026-09-28	BACKLOG:1273
AVISO-ESPURIA-JANELA (desenho)	MORTA	-	2026-09-28	BACKLOG:1274
BUG-APP-SESSAO-401	MORTA	-	2026-09-30	66f46a269, BACKLOG:1299
UI-PAINEL-MOSTRA-O-APP	POUSADA	29e201d0c	2026-11-11	29e201d0c, contradiz BACKLOG:1301
AVISO-DO-DONO	MORTA	-	2026-09-28	PROMPTS:225
O223	POUSADA	04392fe41	2026-12-07	04392fe41, BACKLOG:1367
O225	MORTA	-	2026-10-08	BACKLOG:1381
O122	VIVA	-	2026-12-07	BACKLOG:1398
O8	ABSORVIDA	O9	2026-12-07	BACKLOG:1430, PROMPTS:94
F2	MORTA	-	2026-10-03	PROMPTS:357 (VISAO-FALTAS-FERIAS)
O30	VIVA	-	2026-11-28	0f16e9470
O39	MORTA	-	2026-09-25	BACKLOG:1489
UI-RESCISAO	POUSADA	30ed57d31	2026-12-06	30ed57d31, PROMPTS:3606, contradiz BACKLOG:1515
O74	MORTA	-	2026-10-24	1d6cadf34
O148	POUSADA	90bc68d6f	2026-11-20	90bc68d6f (item 1), RELATO:5797, RELATO:5646, contradiz BACKLOG:1586
O161	MORTA	-	2026-10-03	BACKLOG:1599
O206	POUSADA	b5700cbb7	2026-12-07	b5700cbb7, RELATO:968, RELATO:969
O235	MORTA	-	2026-10-10	BACKLOG:1657
O251	MORTA	-	2026-10-12	BACKLOG:1667
FOLGA-CONTESTA-DIZ-MANDAR-PARA-CADASTRO	MORTA	-	2026-10-23	BACKLOG:1705
O274	MORTA	-	2026-10-15	PROMPTS:1235
O308	MORTA	-	2026-10-18	BACKLOG:1779
O310-RAIOX	ABSORVIDA	O310	2026-11-20	RELATO:5845, RELATO:5646
O318	POUSADA	bcc8a8ba9	2026-12-07	bcc8a8ba9, BACKLOG:1798
UI-MARQUE-AS-CAIXAS-E-PDF-POSTO	MORTA	-	2026-10-27	BACKLOG:1912
HOLERITE-SHARE-WEBVIEW	MORTA	-	2026-11-04	BACKLOG:1966
PWA-OFFLINE-APP-SHELL	MORTA	-	2026-11-05	BACKLOG:2074
PDF-UNIAO-HHMM-ENTRE-DATAS	VIVA	-	2026-11-12	BACKLOG:2239
ESPURIA-TELA (+ESPELHO-DECIDIU-ICONE)	VIVA	-	2026-11-23	RELATO:4880, RELATO:4874
APP-MENSAGENS (MSG-1..4)	VIVA	-	2026-11-28	PROMPTS:3276
BO-0611-10-TELA-DA-TROCA	MORTA	-	2026-11-10	BACKLOG:2691
G6-PAGINA	MORTA	-	2026-11-06	BACKLOG:2746
BO-ROTULO-REABRIR-SO-NO-DETALHE	VIVA	-	2026-11-20	RELATO:5807, RELATO:5646
ESPELHO-LE-A-DECISAO-HE	ABSORVIDA	DST-L1	2026-11-18	BACKLOG:2841, BACKLOG:2840
RETRATO-HE-DIZ-A-IDADE	VIVA	-	2026-11-18	BACKLOG:2842, BACKLOG:2840
PDF-MOSTRA-O-PRE-ASSINALADO	ABSORVIDA	INTERVALO-DECLARADO	2026-11-18	BACKLOG:2843, BACKLOG:2840
JORNADA-EXCEPCIONAL-POR-DATA	MORTA	-	2026-10-28	BACKLOG:825
ADMIN-ESCREVE-EMPRESA-FORA-DA-PORTA	MORTA	-	2026-10-10	BACKLOG:1368
CARIMBO-QUE-A-CELULA-DESMENTE	MORTA	-	2026-10-19	BACKLOG:1802
PLANO-JANELA-POS-RESET	VIVA	-	2026-11-11	PROMPTS:2082
FUNIL-28-PROCEDENTES	VIVA	-	[nao verificado]	[nao verificado]
AEJ-GERADOR	VIVA	-	2026-11-18	BACKLOG:2844, BACKLOG:2840
```

- `CODEX-CONSTRUTOR-NEGOCIO`, `UI-PAINEL-MOSTRA-O-APP` e `UI-RESCISAO` têm pouso no anexo e seguem com estado aberto no BACKLOG. `a1d70f619`, `29e201d0c`, `30ed57d31`, `BACKLOG:2066`, `BACKLOG:1301`, `BACKLOG:1515`.
- Os pousos de `VERIFICADOR-EM-FABLE`, `RESPOSTAS-1211-1230` e `O148` cobrem o item 1, o item 2 do aval e o item 1, respectivamente. As linhas do BACKLOG ainda trazem etapas abertas. `4377684ae`, `0a747193e`, `90bc68d6f`, `BACKLOG:2551`, `BACKLOG:2582`, `BACKLOG:1586`.
- A grade indica publicação parcial para `BUG-APP-SESSAO-401`, `O30` e `O310-RAIOX`. Merge ou pouso com esses IDs no anexo `[nao verificado]`. `GRADE-MESTRA:496`, `GRADE-MESTRA:504`, `GRADE-MESTRA:516`. [nao verificado]
- `MAPA-DO-FIO-MORTO`, `AUDITORIA-DE-TRAVAS-2111` e `DST-L1` são destinos sem registro próprio na grade. `PROMPTS:2160`, `BACKLOG:2045`, `BACKLOG:2841`, `GRADE-MESTRA:453`, `GRADE-MESTRA:459`, `GRADE-MESTRA:477`, `GRADE-MESTRA:527`.

Conferido contra `x_ids.tsv:1`. O bloco TSV tem exatamente **115 linhas de dados**, com cinco colunas e na ordem do anexo.

## 11/12 16:37 · sessao c451504ddc5b · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: revisar divergencias de estado | onde: app/docs/BACKLOG.md:2523

VIVA 34, POUSADA 18, ABSORVIDA 1, RENOMEADA 0, MORTA 65. Total 118. [x_ids.tsv:2–119, TSV abaixo]

```tsv
id	classe	destino_ou_commit	ultima_mexida	prova
AVISO-ATIVO-SEM-VINCULO-NO-DIA	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1161
REABRIR-DISPUTA-ADMIN-IGNORA-RETORNO	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1165
CXR-FALHA-CALADA	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1172
COL309-SETEMBRO	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1177
CAL-CUSTO-NO-MAPA-DE-FUROS	VIVA	-	2026-11-20	app/docs/RELATO.md:5328, app/docs/BACKLOG.md:2222
ENTRADA-BLOQUEADA-SEM-DATA-TURNO	MORTA	-	2026-10-29	app/docs/BACKLOG.md:1198
POSICAO-FALTAS-E-AUSENCIAS	MORTA	-	2026-10-29	app/docs/BACKLOG.md:1200
POSICAO-FERIAS-ATE-A-DATA	MORTA	-	2026-10-29	app/docs/BACKLOG.md:1201
BO2910-ESTRUTURA	MORTA	-	2026-10-29	app/docs/BACKLOG.md:1209
GRADE-DEPENDE-DA-JANELA	MORTA	-	2026-10-29	app/docs/BACKLOG.md:1218
PAUTAS-PREFILTRO-REPETIDO	MORTA	-	2026-10-29	app/docs/BACKLOG.md:1220
OUTBOX-EVENTO-DUPLO	MORTA	-	2026-10-29	app/docs/BACKLOG.md:1221
JUSTIFICATIVA-ENCERRA-ORIGEM	POUSADA	77eb28ced	2026-10-29	app/docs/BACKLOG.md:1224
BO-ATESTADO-ANDROID-ERRO-AO-ENVIAR	POUSADA	51cc49842	2026-11-16	app/docs/BACKLOG.md:1242 (pouso do item 2)
REABRIR-NAO-DESTROI	POUSADA	0204513c4	2026-11-20	app/docs/RELATO.md:5813, app/docs/RELATO.md:5646, app/docs/BACKLOG.md:1245
HE-DE-14H-NUM-DIA (col945 12/09)	VIVA	-	2026-11-16	app/docs/BACKLOG.md:1254
BUG-ANCORA-NAO-REGENERA	POUSADA	b1da952f4	2026-11-16	app/docs/BACKLOG.md:1269
O-HAIKU-INVESTIGA	MORTA	-	2026-10-05	app/docs/PROMPTS.md:1065, app/docs/BACKLOG.md:1279 (juiz DESVIO-DE-CADASTRO → FAMILIA-FASE-12x36)
O-JANELA-HE	VIVA	-	2026-11-20	app/docs/RELATO.md:5661, app/docs/RELATO.md:5646
CHAMADO-NASCE-EM-EXPORTADA	MORTA	-	2026-09-30	app/docs/BACKLOG.md:1288
COL369-TRES-RESTANTES	MORTA	-	2026-10-01	app/docs/BACKLOG.md:1307
O-GEO-DECISAO	VIVA	-	2026-11-16	app/docs/BACKLOG.md:1316
O146	POUSADA	cfd4ff830	2026-12-07	app/docs/BACKLOG.md:1322
O236	MORTA	-	2026-10-13	app/docs/PROMPTS.md:1211
O121	MORTA	-	2026-10-30	app/docs/PROMPTS.md:1674
O123	MORTA	-	2026-10-03	16aa27929
O118	POUSADA	96beb8035	2026-12-07	app/docs/BACKLOG.md:1402
O101	VIVA	-	2026-11-20	app/docs/RELATO.md:5905, app/docs/RELATO.md:5904
O99	VIVA	-	2026-12-07	app/docs/BACKLOG.md:1421
O10	VIVA	-	2026-11-19	app/docs/PROMPTS.md:2624
HE-OCORRENCIA-COMO-LINHA	MORTA	-	2026-10-02	83cc01c27
LOTE-1-PENDENTES	MORTA	-	2026-10-01	app/docs/BACKLOG.md:1448
LOTE-ATRASO-ADMITIDO	MORTA	-	2026-10-01	app/docs/BACKLOG.md:1453
O28	VIVA	-	2026-11-16	app/docs/BACKLOG.md:1478
O38	MORTA	-	2026-10-02	d21f59f66, app/docs/BACKLOG.md:1489 (item a → O39)
O43	MORTA	-	2026-09-25	app/docs/BACKLOG.md:1493
O58	VIVA	-	2026-12-06	app/docs/RELATO.md:1942
O96	MORTA	-	2026-09-27	app/docs/BACKLOG.md:1556
O144	MORTA	-	2026-10-03	app/docs/BACKLOG.md:1584
O147	MORTA	-	2026-10-03	app/docs/BACKLOG.md:1585
O151	MORTA	-	2026-10-03	app/docs/BACKLOG.md:1589
O157	MORTA	-	2026-10-03	app/docs/BACKLOG.md:1594
O175	VIVA	-	2026-11-16	app/docs/BACKLOG.md:1614
O199	POUSADA	447bb013a	2026-11-16	app/docs/BACKLOG.md:1638
O202	MORTA	-	2026-10-05	app/docs/BACKLOG.md:1641
O204	POUSADA	d2cf66065	2026-12-07	app/docs/BACKLOG.md:1643
O213	VIVA	-	2026-12-07	app/docs/BACKLOG.md:1649
O243	VIVA	-	2026-12-06	app/docs/PROMPTS.md:3611
PORTA-CELULA-EDITADA	MORTA	-	2026-10-23	app/docs/BACKLOG.md:1687
INTERVALO-DECLARADO	VIVA	-	2026-11-18	app/docs/BACKLOG.md:1688, app/docs/PROMPTS.md:2537
REGEN-EXPORTADA-SEM-EFEITO	MORTA	-	2026-10-25	app/docs/BACKLOG.md:1697
INTERMITENTE-BATIDA-SOLTA	MORTA	-	2026-10-24	app/docs/BACKLOG.md:1711
INTERMITENTE-K-FORA-DO-DNA	VIVA	-	2026-11-16	app/docs/BACKLOG.md:1712, app/docs/PROMPTS.md:2410
INTERMITENTE-CONVOCACAO-CADASTRO	VIVA	-	2026-11-19	app/docs/BACKLOG.md:1713
O269	MORTA	-	2026-10-19	app/docs/PROMPTS.md:1286
O270	MORTA	-	2026-10-13	app/docs/BACKLOG.md:1740
O271	POUSADA	7ea7d4028	2026-12-07	app/docs/BACKLOG.md:1741
O273	POUSADA	d9a32f552	2026-12-07	app/docs/BACKLOG.md:1743
O275	VIVA	-	2026-11-20	app/docs/RELATO.md:7611
O277	VIVA	-	2026-11-20	app/docs/RELATO.md:5683, app/docs/RELATO.md:5646
O281	MORTA	-	2026-10-15	app/docs/BACKLOG.md:1752
O282	MORTA	-	2026-10-15	app/docs/BACKLOG.md:1753
O314	MORTA	-	2026-10-18	app/docs/BACKLOG.md:1785
CARIMBO-POR-ORIGEM	VIVA	-	2026-11-16	app/docs/BACKLOG.md:1789, app/docs/PROMPTS.md:2410
EMPATES-SEM-VIGENCIA	VIVA	-	2026-11-16	app/docs/BACKLOG.md:1792, app/docs/PROMPTS.md:2410
EXPIRA-EM-ANDA-COM-HOJE	MORTA	-	2026-10-18	app/docs/BACKLOG.md:1794
FIO-MORTO-NASCE-NO-DIA-21	MORTA	-	2026-10-18	app/docs/BACKLOG.md:1796
GRAVADO-NAO-CARIMBA-A-REGUA	VIVA	-	2026-11-16	app/docs/BACKLOG.md:1815, app/docs/PROMPTS.md:2410
ESCREVER-CORTA-PAUTA-EM-SILENCIO	MORTA	-	2026-10-19	app/docs/BACKLOG.md:1821
COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA	MORTA	-	2026-10-19	app/docs/BACKLOG.md:1829
ABRANGENCIA-DOS-QUATRO-INSTRUMENTOS-SEM-PDF	MORTA	-	2026-10-19	app/docs/BACKLOG.md:1830
PERCENTUAL-DO-NOTURNO-SEM-LEITOR	MORTA	-	2026-10-19	app/docs/BACKLOG.md:1831
JANELA-DO-NOTURNO-CRAVADA	VIVA	-	2026-11-20	app/docs/RELATO.md:5693, app/docs/RELATO.md:5646
EXCEDENTE-IGNORA-O-SINDICATO	MORTA	-	2026-10-19	app/docs/BACKLOG.md:1833
TOLERANCIA-SEM-LEITOR	VIVA	-	2026-12-11	5ef852250
INTERVALO-MINIMO-SEM-LEITOR	MORTA	-	2026-10-19	app/docs/BACKLOG.md:1835
TETO-SEMANAL-12X36-INEXISTENTE	MORTA	-	2026-10-19	app/docs/BACKLOG.md:1836
RUBRICA-DE-PRONTIDAO-INEXISTENTE	MORTA	-	2026-10-19	app/docs/BACKLOG.md:1837
FURO-APURADO-FALSE-EM-VEZ-DE-NONE	MORTA	-	2026-10-19	app/docs/BACKLOG.md:1838
TRES-GRAFIAS-DE-HOJE-MENOS-UM	MORTA	-	2026-10-19	app/docs/BACKLOG.md:1839
BO-HE-RECUSAR-LOTE-500	VIVA	-	2026-11-20	app/docs/RELATO.md:5667, app/docs/RELATO.md:5646
SEM-CELULA-11-DEVE-TER-CELULA	POUSADA	a391c6e4e	2026-10-25	app/docs/BACKLOG.md:1850
ORIGEM-DISPUTA-S84-RETRO	MORTA	-	2026-10-25	app/docs/BACKLOG.md:1856
FALTA-EM-FOLGA-VIRA-NUNCA-BATEU	MORTA	-	2026-10-25	app/docs/BACKLOG.md:1861
SILENCIO-SEM-PRAZO	MORTA	-	2026-10-26	app/docs/BACKLOG.md:1890
HE100-SEM-PREVISTO-SOZINHA	MORTA	-	2026-10-27	app/docs/BACKLOG.md:1891
PERIODO-RELER-SEM-CHAMADOR	MORTA	-	2026-10-27	app/docs/BACKLOG.md:1896
ESMERIL-EXIGE-MEMOS-NO-TRY	MORTA	-	2026-10-27	app/docs/BACKLOG.md:1899
LAUDO-col33-0310	VIVA	-	2026-11-20	app/docs/RELATO.md:5732, app/docs/RELATO.md:5646
PRACA-TOLERANCIA-SEM-LEITOR	MORTA	-	2026-10-26	app/docs/BACKLOG.md:1940
RBAC-ESCRITA-POR-PAPEL	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1959
TOAST-CORRIDA-2O-POST	MORTA	-	2026-11-04	app/docs/BACKLOG.md:1970
PEP-REENTRADA-FILA	MORTA	-	2026-11-06	app/docs/BACKLOG.md:2055
EFEITO-NONE-UM-LEITOR	VIVA	-	2026-11-20	app/docs/RELATO.md:5821, app/docs/RELATO.md:5646
SNC2-FILA	MORTA	-	2026-11-05	app/docs/BACKLOG.md:2080
H12H06-SEPARA-E-CRONTAB	MORTA	-	2026-11-05	app/docs/BACKLOG.md:2091
DIA-SEM-TRABALHO-PORTA	VIVA	-	2026-11-20	app/docs/RELATO.md:5659, app/docs/RELATO.md:5646
[nome]-NAO-DESFAZ-O-PAPEL	POUSADA	94bb5c8f4	2026-11-18	app/docs/BACKLOG.md:2833
ESCALA-NAO-DESCREVE	POUSADA	315a4a194	2026-12-05	app/docs/PROMPTS.md:3533
AUSENCIA-UMA-VIGENTE	VIVA	-	[nao verificado]	[nao verificado]
PAINEL-SITUACIONAL-UM-MONTADOR	MORTA	-	2026-11-06	app/docs/BACKLOG.md:2261
ESMERIL-SEM-INSTANTE	POUSADA	db5560789	2026-11-06	19aeede11, app/docs/BACKLOG.md:2267 (fatia 1)
ESMERIL-SEM-BORDA	VIVA	-	[nao verificado]	[nao verificado]
ESMERIL-SEM-DIAS-PREVISTOS	VIVA	-	[nao verificado]	[nao verificado]
V2-BUGS-DO-MOTOR	POUSADA	8ba232561	2026-11-07	ffbda473e, app/docs/BACKLOG.md:2272 (pouso do item 2)
LOTE-VALIDAR-VIRA-JOB	MORTA	-	2026-11-06	app/docs/BACKLOG.md:2276
HJ-090	POUSADA	149d43e86	2026-11-14	0a567a225, app/docs/BACKLOG.md:2284
FRAC5	ABSORVIDA	FRAC5-MINIMO-5	2026-11-14	app/docs/BACKLOG.md:794 (transferência da cura)
JUSTIFICATIVA-PAGA-O-PERIODO	VIVA	-	2026-11-19	app/docs/RELATO.md:6469
HOLERITE-ZIP-MATRICULA	POUSADA	052418abf	2026-12-10	app/docs/PROMPTS.md:3649, app/docs/BACKLOG.md:2523
BO-0611-05	POUSADA	fb9269ea9	2026-11-24	18826e297, app/docs/BACKLOG.md:2570
DECLARADO-X-GRAVADO	VIVA	-	2026-11-18	app/docs/PROMPTS.md:2579
RAIA-INTERVALO-1811-1650	VIVA	-	2026-11-18	app/docs/PROMPTS.md:2569
BATIDA-ID-DO-CLIQUE	VIVA	-	2026-11-11	app/docs/BACKLOG.md:2672
ADMIN-FECHA-SEM-MOTIVO	VIVA	-	2026-11-11	app/docs/BACKLOG.md:2684
G3G4-ESTRUTURA-RESIDUO	MORTA	-	2026-11-06	app/docs/BACKLOG.md:2761
C6-IDENTITY-MAP	MORTA	-	2026-11-05	app/docs/PROMPTS.md:1864
FUROS-EMPRESA-TIMEOUT	MORTA	-	2026-11-04	app/docs/BACKLOG.md:2783
```

- `HOLERITE-ZIP-MATRICULA` contradiz BACKLOG:2523, que mantém `ABERTA`. [052418abf, app/docs/BACKLOG.md:2523]
- `HJ-090` contradiz BACKLOG:2284, que mantém `ABERTA`. [149d43e86, app/docs/BACKLOG.md:2284]
- `[nome]-NAO-DESFAZ-O-PAPEL` contradiz BACKLOG:2833, que mantém a obra em construção com pouso pendente. [94bb5c8f4, app/docs/BACKLOG.md:2833]
- `BO-0611-05` contradiz BACKLOG:2570 para o escopo sem GPS. O aval separou os casos de desligado e férias. [fb9269ea9, app/docs/BACKLOG.md:2570, app/docs/PROMPTS.md:2066]
- `ESMERIL-SEM-INSTANTE` contradiz BACKLOG:2267 quanto à fatia 1, que já pousou. [19aeede11, app/docs/BACKLOG.md:2267]
- `V2-BUGS-DO-MOTOR` tem pouso parcial. O BACKLOG registra o item 2 no ar e os itens 1, 3, 4 e 5 abertos. [ffbda473e, app/docs/BACKLOG.md:2272]
- `FRAC5-MINIMO-5`, destino da cura de `FRAC5`, consta apenas no rescaldo histórico, fora da contagem de obras da Grade. O texto pousou sob `FRAC5-TEXTO`. [app/docs/BACKLOG.md:794, app/docs/GRADE-MESTRA.md:1808, app/docs/GRADE-MESTRA.md:1816, 14b61c124]

Conferido: **118 linhas de dados**, cinco colunas por linha e a mesma ordem do anexo. [x_ids.tsv:2–119]

## 11/12 16:36 · sessao 730813a7f7da · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: conferir a marca NO AR do wrapper | onde: app/docs/GRADE-MESTRA.md:334

VIVA 22 · POUSADA 10 · ABSORVIDA 2 · RENOMEADA 0 · MORTA 84 · **Total 118** — contagem do TSV sobre `x_ids.tsv:2–119`.

```tsv
id	classe	destino_ou_commit	ultima_mexida	prova
CICLO-C-CEL-TEMPLATE	VIVA	-	2026-11-11	app/docs/BACKLOG.md:2790
EFEITO-SEM-FALLBACK-CATALOGO	VIVA	-	2026-11-12	app/docs/BACKLOG.md:2792
TRANCA-VIVAS-08-FILA	VIVA	-	2026-11-12	app/docs/BACKLOG.md:2808
SETNULL-ORFA-DNA	VIVA	-	2026-11-13	app/docs/BACKLOG.md:2812
EMPRESAS-EM-OPERACAO-LE-CADASTRO	VIVA	-	2026-11-17	app/docs/BACKLOG.md:2502
ORACULO-E6-43-DEFEITOS	VIVA	-	2026-12-11	02f3034b2
DESLIGADOS-RETIDOS-UNIVERSO	VIVA	-	2026-12-03	a1835862a
RAIA-PREPARACAO	VIVA	-	2026-11-13	app/docs/BACKLOG.md:802
BO-[nome]-1311-ROTEIRO	VIVA	-	2026-11-30	app/docs/BACKLOG.md:803
SELOS-CANON-I1	POUSADA	3803e6623	2026-11-09	3803e6623
SELOS-CANON-I3	MORTA	-	2026-11-09	app/docs/PROMPTS.md:2025
SELOS-CANON-I2	MORTA	-	2026-11-08	app/docs/BACKLOG.md:813
ADR-NAS-LEIS	MORTA	-	2026-10-27	app/docs/BACKLOG.md:820
LAUDO-[nome]-COL94-1610	MORTA	-	2026-10-27	app/docs/PROMPTS.md:1549
SOMBRA-X-PROD-COL988-124639	MORTA	-	2026-10-28	app/docs/BACKLOG.md:872
SOMBRA-NAO-CABE-ANTES-DO-VIZINHO	MORTA	-	2026-10-28	app/docs/BACKLOG.md:874
ODOMETRO-DE-REGRAS	MORTA	-	2026-10-31	app/docs/BACKLOG.md:962
TRAVA-MENOS-FILA	VIVA	-	2026-11-11	app/docs/BACKLOG.md:3284
TRAVA-COBERTURA	MORTA	-	2026-10-31	4af418e12
ADR-0003-CELULA-TRES-NATUREZAS	MORTA	-	2026-10-31	app/docs/PROMPTS.md:1747
PADRAO-DE-CIMA	VIVA	-	2026-11-15	app/docs/BACKLOG.md:970
LEI-AKITA-RESIDUO	MORTA	-	2026-10-31	app/docs/BACKLOG.md:972
FASE-CONFLITANTE-VINCULO-DO-DIA	MORTA	-	2026-11-01	app/docs/BACKLOG.md:979
CONTENCAO-QUE-MORDE-V2	MORTA	-	2026-11-01	app/docs/PROMPTS.md:1806
E3-GRADE-POR-TURNO-MEDIR	MORTA	-	2026-10-31	app/docs/BACKLOG.md:1075
RELATO-ESCRITOR-FORA-DO-FLOCK	MORTA	-	2026-10-31	app/docs/BACKLOG.md:1084
E4-S4-ENCERRADOS	MORTA	-	2026-10-31	app/docs/BACKLOG.md:1087
CODS-ORFAO14H-SEM-GATILHO	MORTA	-	2026-11-02	app/docs/BACKLOG.md:1097
ENCADEADO-0111-SEM-CARIMBO	MORTA	-	2026-11-02	app/docs/BACKLOG.md:1098
DEPLOY-RELOAD-RESIDUOS	MORTA	-	2026-11-04	app/docs/BACKLOG.md:1100
REVERSAO-PELA-PORTA	MORTA	-	2026-11-02	app/docs/BACKLOG.md:1106
CODEX-LICOES	MORTA	-	2026-10-31	app/docs/BACKLOG.md:1113
SELO-SETUP-COPIADO-DE-FREEZE	MORTA	-	2026-10-31	app/docs/BACKLOG.md:1130
HX-AUTOR-MUDO-REGEX	VIVA	-	[nao verificado]	[nao verificado]
FIO-ESTADO-LE-O-ALCANCE	MORTA	-	2026-10-31	e3fc551ac + app/docs/BACKLOG.md:1135
ALERTA-DESCARTES-DO-CODEX	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1153
CODEX-ESCREVE-RED-WRAPPER	ABSORVIDA	CCM-OPCAO-A	2026-11-27	app/docs/BACKLOG.md:1154
FIO-DO-ADMIN-NO-ESTADO	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1156
VETO-VIGIA-NO-PLACAR	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1160
TESTES-QUE-NAO-PROVAM-[nome]	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1162
TESTE-DESLIGADO-C2-VACUO	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1167
SELO-CARIMBO-VIRADA	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1171
CAL-PALAVRA-BANDAID	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1180
CAL-TESTE-HOJE-SEM-PREVISTO	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1184
DISJUNTOR-E-CLEAR-RAPIDO	MORTA	-	2026-10-30	48958eea7 + app/docs/RELATO-ARQUIVO.md:48295
SUITE-POR-IMPACTO	POUSADA	08928f59b	2026-12-05	08928f59b + 6d8513b8d
CODEX-CONTEXTO-DA-CASA	VIVA	-	2026-11-15	app/docs/BACKLOG.md:1190
CODEX-ASTRA-NA-VOLTA-FINAL	MORTA	-	2026-10-30	app/docs/BACKLOG.md:1191
CODEX-SONDA-LEITURA	POUSADA	2cc71cc8a	2026-10-29	2cc71cc8a + app/docs/RELATO-ARQUIVO.md:49045
CODEX-PADRAO-PRO	POUSADA	2cc71cc8a	2026-10-29	2cc71cc8a + app/docs/RELATO-ARQUIVO.md:49045
MAIS-CODEX-PLACAR	MORTA	-	2026-10-29	app/docs/PROMPTS.md:1640
ESPERA-SEM-TURNO	POUSADA	bdcad6193	2026-10-29	bdcad6193 + app/docs/BACKLOG.md:1197
CODEX-RETORNO-0511	MORTA	-	2026-10-29	app/docs/BACKLOG.md:1204
SELO-DIA-PELO-SIGNIFICADO	ABSORVIDA	JUIZ-DO-PAR-GRUPO-1	2026-10-29	app/docs/BACKLOG.md:1206 + app/docs/BACKLOG.md:945
PUBLICA-NO-EVENTO	POUSADA	8ea0a691d	2026-10-29	8ea0a691d + app/docs/RELATO-ARQUIVO.md:49085
RELATO-ETAPAS-DO-CUSTO	MORTA	-	2026-10-29	app/docs/BACKLOG.md:1217
GATE-EXPORT-10	MORTA	-	2026-10-22	app/docs/BACKLOG.md:1246
FILA-FORA-DO-BLOCO-QUE-O-HOOK-LE	MORTA	-	2026-10-21	app/docs/BACKLOG.md:1247
~~PROVA-DOMINIO~~	MORTA	-	2026-09-28	app/docs/BACKLOG.md:1268
O98	VIVA	-	2026-12-04	app/docs/PROMPTS.md:3509
SUITE-DO-NUCLEO-ENTRA-NA-REGUA	MORTA	-	2026-10-04	cb84a4ac2
SOMBRA_BLOCO_NA_JANELA-SEM-LEITOR	MORTA	-	2026-10-22	app/docs/BACKLOG.md:1333
O234	MORTA	-	2026-10-09	app/docs/BACKLOG.md:1371
O237	MORTA	-	2026-10-10	app/docs/BACKLOG.md:1373
O240	MORTA	-	2026-10-10	app/docs/BACKLOG.md:1376
O241	MORTA	-	2026-10-10	app/docs/BACKLOG.md:1377
O242	MORTA	-	2026-10-10	app/docs/BACKLOG.md:1378
O226	MORTA	-	2026-10-08	app/docs/BACKLOG.md:1380
O212	MORTA	-	2026-10-08	app/docs/PROMPTS.md:1086
HIGIENE-DE-CONTEXTO	POUSADA	d6cb0c06b	2026-11-20	d6cb0c06b + app/docs/RELATO.md:5915 + app/docs/RELATO.md:5904
O18	VIVA	-	2026-12-07	app/docs/BACKLOG.md:1466
O31	VIVA	-	2026-11-20	app/docs/RELATO.md:5854 + app/docs/RELATO.md:5646
O42	MORTA	-	2026-09-25	app/docs/PROMPTS.md:149
O46	MORTA	-	2026-09-25	app/docs/BACKLOG.md:1496
O55	MORTA	-	2026-09-26	app/docs/BACKLOG.md:1509
O57	VIVA	-	2026-12-07	app/docs/BACKLOG.md:1511
O64	MORTA	-	2026-09-26	app/docs/BACKLOG.md:1530
O75	MORTA	-	2026-09-27	app/docs/BACKLOG.md:1546
O79	MORTA	-	2026-09-27	app/docs/BACKLOG.md:1550
O91	MORTA	-	2026-09-27	c5337c0fa + app/docs/BACKLOG.md:1560
O82	MORTA	-	2026-09-27	fb20381f5 + app/docs/BACKLOG.md:1566
O132	MORTA	-	2026-10-03	app/docs/BACKLOG.md:1569
O133	VIVA	-	2026-12-07	app/docs/BACKLOG.md:1570
O137	POUSADA	aa6d4ba7c	2026-12-07	aa6d4ba7c + app/docs/BACKLOG.md:1574
O138	MORTA	-	2026-10-03	app/docs/BACKLOG.md:1576
O150	MORTA	-	2026-10-03	app/docs/BACKLOG.md:1588
O153	MORTA	-	2026-10-03	app/docs/BACKLOG.md:1597
O165	MORTA	-	2026-10-03	app/docs/BACKLOG.md:1603
O173	MORTA	-	2026-10-04	app/docs/BACKLOG.md:1612
O174	MORTA	-	2026-10-04	app/docs/BACKLOG.md:1613
O176	VIVA	-	2026-11-20	app/docs/PROMPTS.md:2698
O187	MORTA	-	2026-10-04	app/docs/BACKLOG.md:1626
O188	MORTA	-	2026-10-04	app/docs/BACKLOG.md:1627
O192	VIVA	-	2026-12-07	app/docs/RELATO.md:1075
O196	MORTA	-	2026-10-05	app/docs/BACKLOG.md:1635
O203	MORTA	-	2026-10-05	app/docs/BACKLOG.md:1642
O205	MORTA	-	2026-10-05	app/docs/BACKLOG.md:1644
O230	POUSADA	e38d4039b	2026-10-23	e38d4039b + app/docs/PROMPTS.md:1366
O233	MORTA	-	2026-10-09	app/docs/BACKLOG.md:1656
RELATO-CURTO-SELO	MORTA	-	2026-10-10	app/docs/BACKLOG.md:1659
O244	MORTA	-	2026-10-10	app/docs/BACKLOG.md:1660
O245	MORTA	-	2026-10-28	app/docs/BACKLOG.md:927
HAIKU-CELULA-E-FOLGA	MORTA	-	2026-10-24	app/docs/BACKLOG.md:1715
PORTAO-FATURAMENTO-A1	MORTA	-	2026-10-24	app/docs/BACKLOG.md:1722
PORTAO-FATURAMENTO-RESTO	MORTA	-	2026-10-24	app/docs/BACKLOG.md:1723
SOMBRA-SH-PROSA-DA-LAVRA	MORTA	-	2026-10-24	app/docs/BACKLOG.md:1724
VIGIA-FIO-BEST-EFFORT-TIPO-MARCO	MORTA	-	2026-10-24	app/docs/BACKLOG.md:1730
O279	VIVA	-	2026-11-18	app/docs/PROMPTS.md:2514
O283	MORTA	-	2026-10-15	app/docs/BACKLOG.md:1754
O285	MORTA	-	2026-10-15	app/docs/BACKLOG.md:1756
O293	MORTA	-	2026-10-16	app/docs/BACKLOG.md:1764
O294	MORTA	-	2026-10-16	app/docs/BACKLOG.md:1765
O296	VIVA	-	2026-11-20	app/docs/RELATO.md:5917 + app/docs/RELATO.md:5904
O297	POUSADA	5fdb03e50	2026-10-24	5fdb03e50 + app/docs/RELATO-ARQUIVO.md:50628
O298	MORTA	-	2026-10-16	app/docs/BACKLOG.md:1769
O299	MORTA	-	2026-10-16	app/docs/BACKLOG.md:1770
O301	MORTA	-	2026-10-16	app/docs/BACKLOG.md:1772
O302	MORTA	-	2026-10-16	app/docs/BACKLOG.md:1773
```

- `CODEX-ESCREVE-RED-WRAPPER` consta como NO AR em `app/docs/GRADE-MESTRA.md:334`. Pouso do ID no anexo [nao verificado]. O destino `CCM-OPCAO-A`, citado em `app/docs/BACKLOG.md:1154`, está ausente como ID da grade.
- `SUITE-POR-IMPACTO` (`08928f59b`) contradiz BACKLOG:1188, que registra a reabertura em 04/12 e o congelamento em 05/12.
- `CODEX-SONDA-LEITURA` e `CODEX-PADRAO-PRO` (`2cc71cc8a`) contradizem BACKLOG:1194 e BACKLOG:1195, que ainda registram ambas em construção.
- `PUBLICA-NO-EVENTO` (`8ea0a691d`) contradiz BACKLOG:1210, que ainda mostra a parte 1 em construção.
- `ESPERA-SEM-TURNO` pousou nos itens 1 e selo (`bdcad6193`). O item 3 segue na fila em `app/docs/BACKLOG.md:1197`.
- `HIGIENE-DE-CONTEXTO` teve pouso parcial (`d6cb0c06b`). O item 5 segue pendente em `app/docs/BACKLOG.md:1436`.
- `O230` teve o pouso 1 (`e38d4039b`). O pouso 2 segue pendente em `app/docs/BACKLOG.md:1654`.
- `O297` teve pouso de complemento (`5fdb03e50`). O vigia segue registrado em `app/docs/BACKLOG.md:1768`.

Conferência final do TSV contra `x_ids.tsv:2–119` — **exatamente 118 linhas de dados**, na ordem do anexo.

## 11/12 16:35 · sessao 0f5851a43112 · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: conferir as divergencias da grade contra os hashes e destinos citados | onde: app/docs/GRADE-MESTRA.md:39

VIVA 25 · POUSADA 28 · ABSORVIDA 5 · RENOMEADA 0 · MORTA 60 · total 118 (x_ids.tsv:2, x_ids.tsv:119; r.md:7, r.md:124).

```tsv
id	classe	destino_ou_commit	ultima_mexida	prova
PERGUNTA-SEM-SELO	POUSADA	2359b756d	2026-11-08	PROMPTS:1991, classe [5], contradiz BACKLOG:814
JUIZ-DO-PAR-DUAS-ENTRADAS	MORTA	-	2026-10-29	BACKLOG:908
COBERTURA-PARCIAL-UM-JUIZ	POUSADA	97bcb01c3	2026-12-07	RELATO:968 e RELATO:964, contradiz BACKLOG:918
FIO-LE-O-JUIZ	POUSADA	7c9e4c274	2026-10-28	BACKLOG:926 (complemento de FECHAR-PERGUNTA-A-PREMISSA)
CXR-TELA-LE-O-MOTOR	POUSADA	94d41ea56	2026-11-08	94d41ea56
C6-TETO-MARCO-PENDENTE	MORTA	-	2026-10-30	BACKLOG:951
PASSIVO-VALIDADO-K6	MORTA	-	2026-10-30	BACKLOG:952
PROGRAMA-CELULA-E-O-DIA	POUSADA	7da04cc63	2026-10-30	7da04cc63, item 5, contradiz BACKLOG:954
GRADE-FOLGA-JUIZ	POUSADA	6f583cbc2	2026-11-01	6f583cbc2, contradiz BACKLOG:978
A2-RAISE-NO-FUROS	MORTA	-	2026-11-02	BACKLOG:1017
O261-E-F5C-PERGUNTA-SEM-ACAO-POSSIVEL	VIVA	-	2026-11-20	RELATO:5714 e RELATO:5646
E1-PERGUNTA-AO-DP-CONTADOR	MORTA	-	2026-10-31	BACKLOG:1032
V-FASE-AS-OF-CADASTRO-SEM-LINHA	MORTA	-	2026-10-31	BACKLOG:1037
BUG-ENC-CELULAS-FORMA	POUSADA	7825fec5b	2026-11-25	RELATO:4603 e RELATO:4602
MODO-COMUM-OUT-DO-LOTE	POUSADA	fc62165a2	2026-11-05	BACKLOG:1095
BACKFILL-UNICO	MORTA	-	2026-11-04	PROMPTS:1831
ISENTO-PONTO-JUIZ-REGISTRADO	MORTA	-	2026-11-02	BACKLOG:1104
RESPONDIDA-SEM-TEXTO-DUAS-COPIAS	MORTA	-	2026-10-30	BACKLOG:1137
DIA-DA-PERGUNTA-E-O-TURNO	ABSORVIDA	O261	2026-10-30	BACKLOG:1175
O261-VETO-NA-PORTA	POUSADA	af811fe3c	2026-10-30	BACKLOG:1176 (pouso A, complemento de O261)
EXPIRACAO-DA-ABERTA-COPIA-ANTIGA	POUSADA	20fc5accd	2026-12-07	BACKLOG:1226
JUIZ-PERGUNTA-VIVA-MUDA-SEM-FATO	POUSADA	4be784ffb	2026-10-28	BACKLOG:1227
JUIZ-DE-DONO-DO-DIA	VIVA	-	2026-11-20	PROMPTS:2698
VINCULO-LINHA-DO-TEMPO	VIVA	-	2026-11-20	RELATO:5346
O-DIA-PAGO	MORTA	-	2026-09-30	PROMPTS:283
PLACAR-ESTRUTURAL	VIVA	-	2026-12-04	PROMPTS:3477
L111-ORFAOS-DO-MOTOR	MORTA	-	2026-10-15	BACKLOG:1332
O219	POUSADA	374b77123	2026-12-07	BACKLOG:1366
O228	POUSADA	31fce87c5	2026-12-07	BACKLOG:1370
O218	POUSADA	1b6d5d029	2026-12-07	BACKLOG:1383, contradiz BACKLOG:1383
O221	POUSADA	52bfc524b	2026-12-07	BACKLOG:1384
O129	MORTA	-	2026-10-03	BACKLOG:1389
O117	MORTA	-	2026-10-02	626186b16
O105	MORTA	-	2026-09-30	BACKLOG:1415
O44	POUSADA	70d159b9d	2026-12-07	BACKLOG:1494
O54	VIVA	-	2026-12-06	PROMPTS:3611
O95	VIVA	-	2026-12-07	BACKLOG:1555
O92	MORTA	-	2026-10-03	BACKLOG:1559
O136	MORTA	-	2026-10-03	BACKLOG:1573
CHAMADO-EM-RAIA	POUSADA	23450e7e9	2026-10-08	c28d1c15b, contradiz BACKLOG:1578
DOSSIES-DAS-CELULAS	MORTA	-	2026-10-03	PROMPTS:521
O142	VIVA	-	2026-12-07	BACKLOG:1582
O177	MORTA	-	2026-10-04	BACKLOG:1616
O178	MORTA	-	2026-10-04	BACKLOG:1617
O179	MORTA	-	2026-10-04	BACKLOG:1618
O180	MORTA	-	2026-10-04	BACKLOG:1619
O183	MORTA	-	2026-10-04	BACKLOG:1622
O229	MORTA	-	2026-10-08	BACKLOG:1650
O216	MORTA	-	2026-10-08	PROMPTS:1086
SOBRA-NA-BORDA-O-QUE-FICOU	MORTA	-	2026-10-15	BACKLOG:1677
ATA-NAO-DISPENSA-JUSTIFICADA	POUSADA	44e268a89	2026-10-23	da54d3a3e
CONCORDE-PREVISTO-ZERO	MORTA	-	2026-10-23	BACKLOG:1702
ESPELHO-VERDADE-REMEDIDO	MORTA	-	2026-10-24	PROMPTS:1405
C5-LISTA-DE-FROTA	ABSORVIDA	BUG-FERIADO	2026-10-24	BACKLOG:1714
FERIADO-DIA-CHAVE	MORTA	-	2026-10-24	BACKLOG:1717
LISTA-POR-COMPETENCIA	ABSORVIDA	ESCALA-CERTA-DETERMINISTICA	2026-10-24	BACKLOG:1719
REGUA-DO-PERIODO-COMPLEMENTO-19-10	ABSORVIDA	REGUA-DO-PERIODO	2026-11-30	BACKLOG:1819
O327	VIVA	-	2026-11-26	RELATO:4408
RETIFICACAO-DA-10-8069-PRIMEIRO	MORTA	-	2026-10-22	BACKLOG:1852
REABRIR-PERGUNTA-A-PREMISSA	POUSADA	bdfad18fe	2026-10-31	PROMPTS:1705, BACKLOG:1872
LOTE-VAZA-ENTRE-COLABS	MORTA	-	2026-10-27	BACKLOG:1895
PASSADO-SEM-MARCOS-SEM-TETO	MORTA	-	2026-10-27	BACKLOG:1907
LEGADO-51-ACESAS	MORTA	-	2026-10-27	BACKLOG:1910
DIA-DA-BATIDA-JUIZ-UNICO	POUSADA	1bed50241	2026-12-10	3a19d37ec
PERGUNTA-DO-DIA-EM-CURSO	POUSADA	165fee20c	2026-10-27	165fee20c, contradiz BACKLOG:1919
R1-ESTRUTURA-91	VIVA	-	2026-12-04	RELATO:2509
BATERIA-QUEIXAS-ADMIN	MORTA	-	2026-11-05	PROMPTS:1863
TIPO-NA-FONTE	POUSADA	4533b5ae6	2026-12-10	RELATO:1354 e PROMPTS:3649, item 1, contradiz BACKLOG:2100
MOTOR-LE-O-TURNO	VIVA	-	2026-12-10	RELATO:1313 e RELATO:1298
FIO-E0-V4-E1-ENTRADAS	VIVA	-	2026-11-15	BACKLOG:2528
FIO-E0-V4-E4-ESCRITORES	MORTA	-	2026-11-09	PROMPTS:2034
PRE-MAPA-E4D	VIVA	-	2026-11-19	PROMPTS:2633
ESPURIAS-PRE-MAPA	VIVA	-	2026-11-18	83c40f4b1
RAIZ-DA-DISPUTA	VIVA	-	2026-12-06	RELATO:1678
LAVRA-PREMATURA-CONCORDE	MORTA	-	2026-11-10	PROMPTS:2044
RETRATO-POR-EVENTO	MORTA	-	2026-11-09	PROMPTS:2025
JV1-MERGE-FILA	VIVA	-	[nao verificado]	[nao verificado]
O168	VIVA	-	2026-12-07	BACKLOG:1606
O169	VIVA	-	2026-12-07	BACKLOG:1608
FIO-E0-V4-E3-LEITORES	VIVA	-	2026-11-30	BACKLOG:2542 (absorção por 90f3fa66b, ID destino [nao verificado])
E3-CADASTRO-ADMIN	VIVA	-	2026-11-11	BACKLOG:2548
E3-ENTRADA-ORFA-SEM-TURNO	VIVA	-	2026-11-17	BACKLOG:2727
CADEIA-DO-CONTRATO-20	POUSADA	a0311aab1	2026-12-10	PROMPTS:3658, p4, contradiz BACKLOG:2101
FERIADO-ESCALA	ABSORVIDA	FERIADO-USA-A-LEI-DE-1609	2026-11-15	PROMPTS:2327, BACKLOG:736
HJ-092	VIVA	-	2026-11-13	PROMPTS:2239
LANCAR-AUSENCIA-AFASTA-DESLIGADO	VIVA	-	2026-11-13	BACKLOG:808
PILHA-DA-BATIDA-RECALCULO-INLINE	MORTA	-	2026-10-28	BACKLOG:816
O-BITEMPORAL-2	MORTA	-	2026-10-27	BACKLOG:821
IA-DOMINIO-POR-FERRAMENTA	MORTA	-	2026-10-27	PROMPTS:1546
REJULGAR-COMP10-4-REVERTIDOS	MORTA	-	2026-10-28	b9f2bb564
TROCA-DE-POSTO-SEM-VINCULO	VIVA	-	2026-11-16	PROMPTS:2389
LAVRAR-HE-PENDENTE-ESCALA	POUSADA	95544d221	2026-11-04	95544d221
N1-ALIMENTACAO-UNICA	POUSADA	e44d7efad	2026-11-13	PROMPTS:2241, contradiz BACKLOG:906
BO-ADMIN-2710	MORTA	-	2026-10-27	PROMPTS:1553
TRILHA-DO-VINCULO-MENTE	POUSADA	ec00263bb	2026-10-28	BACKLOG:910
REGISTRADO-NAO-E-VIVO	POUSADA	475318fa9	2026-10-27	BACKLOG:912
SILENCIO-VENCIDO-VOLTA	VIVA	-	2026-11-15	BACKLOG:915
FECHAR3-SOBREVIVENTE-NO-RECONCILIAR	MORTA	-	2026-10-28	BACKLOG:929
V-FASE-AS-OF-TRANSFERIDO	MORTA	-	2026-10-31	BACKLOG:1034
V-FASE-AS-OF-PARIDADE-UNIVERSO	MORTA	-	2026-10-31	BACKLOG:1035
V-FASE-AS-OF-CUSTO	MORTA	-	2026-10-31	BACKLOG:1036
DEGRAU-HE-100-CADASTRO	MORTA	-	2026-10-31	BACKLOG:1038
V-FASE-AS-OF-SEM-CELULA	MORTA	-	2026-10-31	BACKLOG:1039
V-FASE-AS-OF-ATRASO	MORTA	-	2026-10-31	BACKLOG:1062
V-FASE-AS-OF-SOBREPOSTA	MORTA	-	2026-10-31	BACKLOG:1064
V-FASE-AS-OF-INTRADIA	MORTA	-	2026-10-31	BACKLOG:1065
PROPOSITOR-JANELA-LONGA	MORTA	-	2026-10-31	BACKLOG:1066
FILA-POR-CAUSA-AS-OF	MORTA	-	2026-10-31	BACKLOG:1067
GRADE-09-PAUTA	MORTA	-	2026-10-31	BACKLOG:1089
NOREVERSE-UI-NO-CORE	POUSADA	499b250b5	2026-11-02	499b250b5, contradiz BACKLOG:1102
ISENTO-FLAG-ATEMPORAL	MORTA	-	2026-11-02	BACKLOG:1105
GRADE-FOLGA-C5	MORTA	-	2026-10-31	BACKLOG:1119
GRADE-FOLGA-GERADOR	MORTA	-	2026-11-01	PROMPTS:1800
P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO	MORTA	-	2026-10-30	BACKLOG:1134
PERGUNTA-VIVA-LOGA-PREVISTO-COMO-FALHA	VIVA	-	2026-11-17	BACKLOG:1138
JUIZ-UNICO-DA-ANCORA	MORTA	-	2026-10-30	BACKLOG:1149
BO-[nome]-DESTRAVA	MORTA	-	2026-10-30	BACKLOG:1152
FIO-DO-ADMIN-LAVRA-VELHA	MORTA	-	2026-10-30	BACKLOG:1157
```

- **NO AR na grade, pouso [nao verificado] no anexo** — JUIZ-DO-PAR-DUAS-ENTRADAS, PASSIVO-VALIDADO-K6 e RESPONDIDA-SEM-TEXTO-DUAS-COPIAS (GRADE-MESTRA:39, GRADE-MESTRA:44, GRADE-MESTRA:55). [nao verificado]
- **NO AR na grade, pouso [nao verificado] no anexo** — O142, O177 e PASSADO-SEM-MARCOS-SEM-TETO (GRADE-MESTRA:79, GRADE-MESTRA:80, GRADE-MESTRA:99). [nao verificado]
- **NO AR na grade, pouso literal [nao verificado] no anexo** — FIO-E0-V4-E1-ENTRADAS e O168. Os assuntos trazem `FIO-E0-V4-E1` em `a5df8ed58` e `O168-JUIZ-DO-VEREDITO` em `d33c0a899` (GRADE-MESTRA:107, GRADE-MESTRA:120).
- **NO AR na grade, pouso [nao verificado] no anexo** — PRE-MAPA-E4D e ESPURIAS-PRE-MAPA têm leitura e registro fechados em `aaa4daf76` (GRADE-MESTRA:109, GRADE-MESTRA:110).
- **Pouso com BACKLOG aberto** — PERGUNTA-SEM-SELO, COBERTURA-PARCIAL-UM-JUIZ, PROGRAMA-CELULA-E-O-DIA, GRADE-FOLGA-JUIZ e O218 (BACKLOG:814, BACKLOG:918, BACKLOG:954, BACKLOG:978, BACKLOG:1383). [nao verificado]
- **Pouso com BACKLOG aberto** — CHAMADO-EM-RAIA, PERGUNTA-DO-DIA-EM-CURSO, TIPO-NA-FONTE, CADEIA-DO-CONTRATO-20, N1-ALIMENTACAO-UNICA e NOREVERSE-UI-NO-CORE (BACKLOG:1578, BACKLOG:1919, BACKLOG:2100, BACKLOG:2101, BACKLOG:906, BACKLOG:1102). [nao verificado]
- **Destinos ausentes como IDs na grade** — O261, BUG-FERIADO, ESCALA-CERTA-DETERMINISTICA, REGUA-DO-PERIODO, FERIADO-USA-A-LEI-DE-1609 e FECHAR-PERGUNTA-A-PREMISSA (GRADE-MESTRA.json:2, BACKLOG:1175, BACKLOG:1714, BACKLOG:1719, BACKLOG:1819, BACKLOG:736, BACKLOG:926).

Conferido: o TSV tem exatamente **118 linhas de dados**, na ordem do anexo (r.md:7, r.md:124; x_ids.tsv:2, x_ids.tsv:119).

_12004 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
