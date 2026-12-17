# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 10:14** · publicado em **17/12/2026 10:14** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 10:14 · sessao 8b03ec3be9d8 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: vermelho | bloqueia 8 | fila 3 | proximo: PARADA pelo aval e levar ao Ronald a dupla lavra e a barreira de formato incompleta | onde: app/ponto/portas/regen_exportada.py:276

**BLOQUEIA**

1. **REGEN ainda lavra duas vezes.** No `materializar_passivo_validado --apply`, um complemento avulso aceito numa competência 11 entregue com mensal aberto planta a batida e agenda a lavra no commit. O mesmo ato passa pela REGEN e lavra antes do commit. Devida **1 lavra** da competência, alcançáveis **2**. `apos_julgar` suprime o agendamento comum da célula, mas o da batida sobrevive. A main já compunha os dois caminhos. `app/chamados/services/passivo_validado.py:534` · `app/chamados/services/materializacao.py:1703` · `app/ponto/registro_batida.py:228` · `app/ponto/portas/regen_exportada.py:276`

2. **Ordem de travas invertida.** O passivo toma **Colaborador** antes do plantio. Se a REGEN encontra cobrança viva no trecho, tenta tomar **Empresa**. O POST do TXT toma **Empresa → Colaborador**. Com o mesmo colaborador, o devido é serializar os atos, mas o interleaving fecha um ciclo de espera e um ato pode abortar. A inversão no plantio já existia com o evento de batida. A disputa com o POST é nova. Execução em banco [nao verificado]. `app/chamados/services/materializacao.py:2370` · `app/ponto/portas/celula.py:267` · `app/ponto/services/fechamento.py:2590` · `app/folha/views.py:138` · `app/folha/views.py:189`

3. **Formato ainda pode ser recusado depois de aprovar.** Cadastro aceita matrícula de 11 dígitos. Com uma rubrica emitível, ela produziu **44 caracteres** em memória. Numa empresa sem fatia elegível, o POST passa pela pré-conferência, aprova e audita, depois recusa o arquivo. Devido **0 aprovações**, sai **1** para um mensal aberto apto a carimbar. A main já tinha o furo. `app/colaboradores/views.py:1341` · `app/colaboradores/services/cadastro.py:53` · `app/folha/porta_export.py:1593` · `app/folha/views.py:253` · `app/folha/views.py:271`

4. **Turno aberto derruba TXT emitível.** Uma entrada de hoje sem saída, com HE respondida e sem retenção cadastral, entra em `periodos_he` sem partição. Reproduzi **“base da HE ausente”** com o dia já lavrado. Devido **zero erro de medida** por esse aberto e emissão das rubricas válidas. Sai recusa da empresa inteira. A main permitia turno aberto no TXT e o excluía do carimbo. `app/ponto/motor_calculo_v2.py:3401` · `app/ponto/services/fechamento.py:604` · `app/folha/export.py:1443` · `app/folha/porta_export.py:400` · `app/folha/views.py:212`

5. **Falha de disco deixa registro vigente sem `NOVO`.** Injetei `ENOSPC` no callback do `--aplicar` para duas empresas. Ficaram **1 registro confirmado, 0 `NOVO` e a segunda empresa sem execução**. O retry de bytes idênticos gravou só `ANTERIOR`. A cópia fiel segue baixável pelo histórico. Em aplicas simultâneos, Empresa serializa o banco e é liberada antes da publicação. O segundo pode ver **“idêntico”** enquanto o primeiro ainda tenta publicar. O dry publica `NOVO` sem registro por desenho. A main escrevia antes do commit e tinha o risco inverso. Disco real e concorrência [nao verificado]. `app/folha/management/commands/regerar_txt_dominio.py:72` · `app/folha/management/commands/regerar_txt_dominio.py:141` · `app/folha/management/commands/regerar_txt_dominio.py:165` · `app/folha/management/commands/regerar_txt_dominio.py:178` · `app/folha/views.py:570`

6. **Cron de HE pode alterar o acervo no pouso e confirmar meia revogação.** Com a 11 paga sem TXT, uma recusa automática vigente e medida nova acima do limite sobre as mesmas batidas, o cron alcança a competência. Devidas **0 regravações por efeito do pouso**, o código revoga e tenta relavrar. Se o previsto ou a HE falham após a revogação, confirma **1 revogação e 0 lavras**, preservando mensal, diária e retrato antigos. O cron já existia na main. A medida publicada e a aceitação desses dois vetos são novas. Cruzamento efetivo do limite [nao verificado]. `x_aval_volta22.txt:1` · `app/config/crons.py:1691` · `app/ponto/services/he_pendente_lavrado.py:200` · `app/ponto/services/he_pendente_lavrado.py:332` · `app/ponto/portas/he.py:542` · `app/ponto/services/fechamento.py:2497`

7. **Pauta da 09 compara o pago consigo mesmo.** Com TXT vigente e o caso do selo de **123 h gravadas e 0 h devidas**, `pauta_pago_x_devido_exportada` recebe **123/123** e classifica `sem_movimento`. O aval pede a regra nova em memória. O comando omite `calcular_devido` e, mesmo com a opção, a fábrica recebe a versão de setembro. Main [nao verificado]. `x_leis.txt:12` · `app/ponto/tests/test_par_pelo_turno_acervo.py:123` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126` · `app/ponto/services/fechamento.py:992` · `app/ponto/services/fechamento.py:1206` · `app/core/regua_cct.py:443`

8. **A corrida inversa ainda apaga a aprovação.** Em competência aberta, o botão de recálculo pode ler `aberto` sem travar o mensal. A aprovação individual relê, grava e confirma. Depois o recálculo salva seu objeto inteiro. Devido **`aprovado` com as cifras novas**, pode sair **`aberto` com as cifras novas**. A main já tinha essa corrida. O selo cobre a ordem em que a relavra confirma primeiro. `app/ponto/services/fechamento.py:1450` · `app/ponto/services/fechamento.py:1642` · `app/ponto/services/fechamento.py:1896` · `app/ponto/tests/test_par_pelo_turno_v6_volta22.py:223`

**FILA**

- **Formato no registro.** Em memória passaram TXT vazio, detalhe `11` órfão e **30/02** dentro de `8792`. O validador legado pula a inspeção dos detalhes quando confere a quantidade. Produtor canônico desses bytes inválidos [nao verificado]. `app/folha/export.py:231` · `app/folha/export.py:296` · `app/folha/porta_export.py:1605`
- **Dia e unidade.** Batida fornece instante e PK, o juiz fornece o dia da jornada, e fechamento e `DiaPago motor` lavram horas; espelho e ponta pequena leem segundos líquidos convertidos em minutos. O C9 do indicador usa o dia bruto do par para competência, vínculo e dono. Na herança de **20→21**, isso pode publicar **21/comp. 12** para um par creditado em **20/comp. 11**. Caso combinado [nao verificado]. `app/ponto/turnos.py:51` · `app/ponto/motor_calculo_v2.py:2940` · `app/ponto/janela_he.py:203` · `app/ponto/services/dia_pago.py:202` · `app/ponto/services/espelho.py:802` · `app/ponto/services/teto_na_lista.py:93`
- **Escopo do TXT.** O cotejo de matrículas e rubricas continua no POST e no comando. `teto_he_diagnostico` é persistido no carimbo, com leitor de produção [nao verificado]. O carimbo lê dia local, tentativa, versão e lista de faltas de medida. O registro guarda bytes, hash e instante, e o K6 escolhe o anterior pela vigência. `x_corte.md:12` · `app/folha/views.py:247` · `app/folha/management/commands/regerar_txt_dominio.py:121` · `app/folha/porta_export.py:914` · `app/folha/porta_export.py:1505` · `app/folha/models.py:185` · `app/folha/export.py:716`

**Prova.** Na rotina, fato novo na 11 entregue ou paga pode relavrar, setembro entregue conserva a guarda, e consulta elegível indisponível preserva a lavra da pessoa e deixa o lote seguir. O TXT recusa o omitido emitível. A segunda aprovação individual dá `ValueError` se chega ao `save`; o lote e a autoaprovação filtram `aberto` e repetem com zero escritas. Os gabaritos de 4 h e C9 **9/0/0 → 9/0/8** são literais, com relógio fixado nos selos centrais. O recorte informa **690 + 84 verdes** e mutantes mortos. Os novos selos de REGEN dublam a célula, e o de formato só cobre a fatia elegível. Suíte, banco, produção e comparação integral com a main nesta auditoria [nao verificado]. `app/ponto/services/fechamento.py:1210` · `app/ponto/services/fechamento.py:1345` · `app/folha/porta_export.py:1533` · `app/ponto/models.py:496` · `app/ponto/services/fechamento.py:1884` · `app/ponto/tests/test_par_pelo_turno_acervo.py:35` · `app/ponto/tests/test_par_pelo_turno_acervo.py:189` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:283` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:485` · `app/ponto/tests/test_par_pelo_turno_v6_volta22.py:76` · `app/ponto/tests/test_par_pelo_turno_v6_volta22.py:175` · `x_recorte.txt:1`

## 17/12 10:09 · sessao aaa37179e34e · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | obras prontas 0 | proximo: contar reaberturas evitáveis do backfill | onde: app/docs/BACKLOG.md:809

Cheguei a **`BO2910-ESTRUTURA`**, `app/docs/BACKLOG.md:1214`, última linha completa do bloco anexado. A linha seguinte, `PUBLICA-NO-EVENTO`, termina cortada no anexo e consta como pousada na cópia. Pulei os julgamentos visíveis das listas 1712u e 1712x. A continuação da 1712x e a correspondência Git da cópia com o hash informado ficam [nao verificado]. `app/docs/BACKLOG.md:1214–1215`

O corte exige defeito atual, colaboradores e dias medidos e uma solução que não caiba em validação de cadastro ou aviso simples. Abaixo de dez colaboradores e sem dinheiro errado já exportado, o destino é cadastro ou lista ao DP. **Nenhuma linha do recorte passou pelos três critérios com a evidência entregue.** `CLAUDE.md:233–238` [nao verificado]

### Linhas abertas, em ordem

As referências `x_arquivos_em_voo.md` contam a partir do primeiro cabeçalho do anexo. O marcador de 20/20 tem como última evidência na cópia **19/20**. A moratória geral do comboio foi dada como encerrada em 13/12. O anexo vivo ainda marca espera nas duas linhas de B3 ao fim do recorte. Rearme atual de outras obras [nao verificado]. `x_arquivos_em_voo.md:1` · `app/docs/HANDOFF-SESSAO.md:35` · `app/docs/RELATO.md:4469` · `app/docs/BACKLOG.md:1194`

| Linha | Veredito |
|---|---|
| FERIADO-1609-FILA, DESLIGAR-LIQUIDA-TUDO | O primeiro já tem dono em PREVISTO-ZERADO-SEM-GUARDA e deixa três achados para o DP. O segundo é o item (d) da O50 e cruza o desligamento e a porta de chamado em voo. `app/docs/BACKLOG.md:738,740` · `x_arquivos_em_voo.md:9,15,29–30,124` |
| RAIOX-DIAS-DERIVA-FILA | A leitura repetida e a legenda passam por `folha/views.py`, reservado por UI-SETAS, PAR e PREVISTO. O relógio de `classificar_export` cruza PAR. Docstring e dublê, isolados, têm efeito em colaboradores e dias [nao verificado]. `app/docs/BACKLOG.md:746` · `x_arquivos_em_voo.md:53,104,108,127` |
| OTIMIZA-1-COMPLEMENTO-CARGA, COERENCIA-DAS-LEIS, COERENCIA-POR-FAMILIA, COERENCIA-PELO-EFEITO, TRAVA-PELA-MORDIDA | O primeiro está registrado para depois da E3, com contrato próprio para o teto. As três COERENCIA são leitura ou ensaio sem vaga. TRAVA-PELA-MORDIDA espera a v5 do CORTE-DAS-TRAVAS. `app/docs/BACKLOG.md:750,755,762–764` |
| JANELA-NO-PRE-VOO, JANELA-NAO-SEGURA-POUSO, JANELA-VIRA-SMOKE | Instrumentos. O primeiro vem atrás de RMDIR-COM-GUARDA, o segundo tem pouso citado na própria fila residual, o terceiro está registrado para depois da E3 e começa por medir o deploy. `app/docs/BACKLOG.md:765–767,794` |
| E3-RESTO-R2; RMDIR-FILA, RMDIR-FILA-2, RMDIR-FILA-V5B, CODEX-ESTADO-E-PUSH | R2 espera lei de precedência e impacto na folha. As três RMDIR são fila do instrumento, com pouso próprio para v5b. CODEX-ESTADO-E-PUSH tem selo curado e condição de sincronismo com `origin/main`. Sincronismo atual [nao verificado]. `app/docs/BACKLOG.md:771,774–777` |
| PORTA-DO-ADMIN-NA-PERGUNTA-VENCIDA, JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO, BO-DISPUTA-DESENHO-RAIZ | A primeira espera lei sobre o ato do admin. **2.333 colab-dias** em sombra, pessoas distintas [nao verificado]. JUSTIFICATIVA é da obra-mãe e cruza `ponto/services/justificativa.py`. BO-DISPUTA ficou como insumo da RAIZ, com B3 sem rearme. `app/docs/BACKLOG.md:781,783–784` · `x_arquivos_em_voo.md:36,141` |
| BACKFILL-ATO-DO-DIA-REABRIR | A linha já determina saída simples no próprio comando manual. O código ainda passa pelo plano sem `agora` e põe toda resposta não nula na lista de reabertura. O anexo registra **911** com Responder e **716** recusas. Pessoas e dias distintos [nao verificado]. A sonda A mede o resíduo que pode reabrir a parte 2 de API-RETIDOS-ROTULO. `app/docs/BACKLOG.md:786,809` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:85–101` |
| HOOKMSG-CLEANUP, HOOKMSG-CONTRATO-TEXTO, HOOKMSG-SELO-MERGE-E-TRAVAS, SELOS-HOST-VERMELHOS-HEAD, [nome]-FILA-PORTAO-MARCADOR, JANELA-FILA-GUARDA | São sobras de instrumento com vez ou pouso próprios. A interpretação de `?` no marcador espera lei. Estado atual dos vermelhos daquele HEAD [nao verificado]. `app/docs/BACKLOG.md:789–794` |
| CAL09-FILA, FRAC5-MINIMO-5, INTEGRADOR-COMMIT-RECUSADO-SEGUE-AO-DEPLOY | CAL09 é limpeza de chaves sem leitor e acerto de texto na próxima obra do calendário. FRAC5 está guardada e espera corte novo. O integrador está registrado como dormente e a cura precede qualquer religamento. `app/docs/BACKLOG.md:795,798–799` |
| RC1-4, RC1-6, GRADE-RESOLVE, RAIA-PREPARACAO, BO-1311-ROTEIRO | Os dois RC1 esperam PAR, por motor/calculador e `folha/export.py`, respectivamente. GRADE-RESOLVE espera censo e lote. RAIA-PREPARACAO e o roteiro são leitura, com declarações ainda pendentes no roteiro. `app/docs/BACKLOG.md:800,802–805` · `x_arquivos_em_voo.md:104,110,113` |
| API-RETIDOS-ROTULO, LANCAR-AUSENCIA-AFASTA-DESLIGADO, FERIADO-RUBRICA-DO-FLAG-CORRENTE | API e furo pousaram segundo o anexo. **140 de 704** mede o rótulo já tratado. O backfill só reentra por contagem de reabertura evitável. LANÇAR já recusa o desligado. FERIADO mede **0 de 31 colab-competências** pelo flag e remete o único movimento à decisão G. `app/docs/BACKLOG.md:809–811` · `app/ponto/views.py:2630` |
| SELOS-CANON-I1-FILA, PILHA-DA-BATIDA-RECALCULO-INLINE, O-PROJECOES, IA-DOMINIO-POR-FERRAMENTA | I1-FILA tem pouso de instrumento próprio. PILHA ainda tem `on_commit` e cruza `fechamento.py` de PAR e PREVISTO. Os **234–258 SQL e 250–320 ms** são por batida, e o número de pessoas e dias fica [nao verificado]. PROJECOES espera REJULGAR-COMP10-RESTO e seu corte. IA é POS-20. `app/docs/BACKLOG.md:813,818,821,824` · `app/ponto/services/fechamento.py:2178–2216` · `x_arquivos_em_voo.md:118,124` |
| RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER, LISTA-DE-QUARENTENA, O148-EDITAR | RECUSA já foi julgada como aviso simples e espera LOST-UPDATE-AUSENCIA e DP-LOTE-SEM-TRAVA. LISTA depende do juiz da quarentena. O148 espera lei de versionamento e cruza o painel de vínculo reservado pelo WIZARD. `app/docs/BACKLOG.md:825,829–830` · `x_arquivos_em_voo.md:82` |
| EV-NA-BRECHA, PREPARA-F2-F4-F7, U163-NO-K6, E4C-F1-B2/B2b e PORTAS-HUMANAS, E4D-CONTRATO-ROTA-B | EV já encaminhou soma × desenho ao MOTOR e deixou aviso no wizard (**41 colabs**, dias [nao verificado]). PREPARA e U163 são preparação/revisão. B2a pousou, B2b depende da ordem da espinha e do próprio corte. R4b é medida, não abertura. A rota B da E4D está no ar segundo a linha e tem fila própria. `app/docs/BACKLOG.md:833–840` |
| REMEDE-FIM-DE-FESTA, ORDEM-PELO-R1, R1-SEM-DONO, ESCRITOR-UNICO-DE-CHAMADO e CHAMADO-PRESO, E4C-F1-B2a-FILA-OPUS | REMEDE espera E4B para a virada do 20/20. As linhas R1 são medida e atribuição de dono. CHAMADO-PRESO espera A-TELA. A fila de B2a é residual e inclui `disputa_emissao.py` reservado. `app/docs/BACKLOG.md:842,844–848` · `x_arquivos_em_voo.md:15` |
| FECHO-NAO-PROTESTA, CORTE-B2-MEIA-RESPOSTA, QUEIMA-UTIL, CODEX-NAO-FICA-OCIOSO, ORCAMENTO-CONTEXTO-JANELA-REAL | FECHO exige aval próprio e fixture decidida. MEIA-RESPOSTA espera desenho da porta com trilha. QUEIMA é leitura e registra a colisão B2/F3/F9. CODEX-NAO-FICA-OCIOSO espera revisão. ORCAMENTO tem ordem expressa de só registrar. `app/docs/BACKLOG.md:849–850,853–855` |
| CHECK-DESEMPENHO, UI-EDITOR-CAL-L7-TEXTO-FIXO, SELO-DIALOGO-CLIQUE-INTERNO, UI-EDITOR-CAL-DOCSTRING-MUTANTE, UI-EDITOR-CAL-ESPERA-NOMEIA-TESTE, UI-VALIDADO-POR, CONTADOR-CALENDARIO-GRADE-VAZIA | CHECK é medida de CPU. L7 é texto, o diálogo e a docstring são fila de teste/componente, e nomear teste é instrumento. UI-VALIDADO-POR já tem o autor no histórico. O contador depende de corte. Dias e pessoas afetados nos resíduos de UI [nao verificado]. `app/docs/BACKLOG.md:859,862–866,868` |
| LAUDO-COL94; SOMBRA-NAO-CABE e CRON-15; PAR-RELAMPAGO-RETROATIVO; COMPLEMENTO-LAUDO e CORTES-F2-F9 | LAUDO é medida. SOMBRA-NAO-CABE encaminha o resíduo ao portão por comando. CRON-15-B espera a trilha A no mesmo `crons.py`; o retroativo espera decisão. Os complementos de laudo/cortes são leitura, ato do admin ou itens dependentes de F1 B1. `app/docs/BACKLOG.md:873,877–883,885–886` |
| CENSO-FECHA-DE-VERDADE, GANCHO-PARADA-LACO, PERSPECTIVA-DA-ESPINHA, FOLHA-ENTRA-COM-DISPUTA-ABERTA | CENSO espera revisão e vaga fora da espinha. GANCHO é instrumento com revisão própria. PERSPECTIVA é medida. FOLHA-ENTRA tem o recorte decidido e ainda pede aval de construção após pré-desenho. `app/docs/BACKLOG.md:892,894–896` |
| LEIS-INDICE, S109-Z1, ANEXO-ORFAO, RELEITURA-SEM-MORDIDA, COMENTARIO-PONTO-VIEWS, ORDEM-GLOBAL-CONTADORPAUTA, LOTE7-ATOMIC, LOTE7-RELOGIO | Índice, rota de teste e releitura são fila de selo. Comentário é texto. ANEXO e ATOMIC cruzam `ponto/services/ausencia.py` de PREVISTO; ordem global cruza `chamados/models.py` de DESLIGADO. LOTE7-RELOGIO registra resultado correto e custo sem população medida. `app/docs/BACKLOG.md:899–904,906–907` · `x_arquivos_em_voo.md:9,32,39,140` |
| SOMBRA-PORTAO-POR-COMANDO, PENDENCIA-SEM-JUIZ-3, SILENCIO-VENCIDO-VOLTA, QUARENTENA-DO-COLAB | O primeiro é instrumento com universo ainda a medir. O único sítio pendente da PENDENCIA segue em SILENCIO, que espera QUARENTENA. QUARENTENA espera desenho após reprovação e toca `views_arquivar.py` reservado. **12 vencidos** foram medidos como chamados, pessoas e dias [nao verificado]. `app/docs/BACKLOG.md:911,918–920` · `x_arquivos_em_voo.md:26` |
| ATA-DEFASADA-COMP09, GRADE-POS-POUSO, COBPARC-CONTROLE e COBPARC-ATA-DEFASADA-09, COBPARC-FUROS-LEITOR-PARCIAL | As três linhas de divergência da 09 dependem de corte/desenho e guarda de exportada, com **um colab** ESTRUTURA no último recorte de ATA-DEFASADA-09. GRADE-POS-POUSO pede rebase ou prova pós-cron. O anexo vivo dá COBPARC-FUROS como **NO AR** e deixa recálculo e selo na fila. `app/docs/BACKLOG.md:923,925–929` |
| RECONCILIAR-SEM-GATILHO, CXR-PRONTO1, E1-ACERVO, REJULGAR-61, E1-A2-VAZIO, CXR-PRONTO5, CXR-MEDIDO-EM-AUTO-NOW, TETO-NA-LISTA-DOIS-RELOGIOS | RECONCILIAR registra **112 chamados**, ainda sem dono do disparo nem pessoas/dias. CXR-PRONTO1 espera ATA-X-TURNO-PAUSA. E1-ACERVO e REJULGAR-61 exigem porta/`!` da exportada. E1-A2 cruza `fio.py` e espera E1 mais medida. CXR-PRONTO5 espera definição da classe. O anexo vivo dá CXR-MEDIDO como rótulo e TETO como divergência fora do horário da lavra, ambos sem obra. `app/docs/BACKLOG.md:934,936–940,943–946,1927` · `x_arquivos_em_voo.md:18,121` |
| JUIZ-DO-PAR-GRUPO-1, MOTOR-PASSA-O-TURNO, DISPARAR-PERGUNTAS-NO-CONTRATO-20, O261-COMPLEMENTO | O grupo cruza `materializacao.py`, `declaracao_texto.py` e `cartorio.py`. MOTOR espera o grupo, cruza PAR e tem DIFF de dinheiro exigido. DISPARAR tem ordem após E3-A e PAR v5. O261 cruza `fio.py`, `models.py` e `disputa_emissao.py`; **2.970** é estoque de perguntas, pessoas e dias [nao verificado]. `app/docs/BACKLOG.md:949–951,953` · `x_arquivos_em_voo.md:9,14–19,113,115` |
| PROGRAMA-CELULA-DUAS-PISTAS, E4-CAL e E4-INCLUI-CONTRATO-20, GRADE-FOLGA-DO-VINCULO, REPROVA-E-DESENHO e CODEX, TRAVA-MENOS-FILA, PADRAO-DE-CIMA, DISJUNTOR-B1 e B3-CODEX | São fatias de programa já encaminhadas, trabalho em curso ou instrumentos com portão próprio. E4-CAL depende da L1, GRADE cruza PAR e as linhas de B3/PADRAO estão ligadas ao desenho ou à retomada do instrumento. `app/docs/BACKLOG.md:959–964,967–969,974–977` · `x_arquivos_em_voo.md:115,122` |
| E4-7-D4-ABERTO-SEM-TURNO; B3-RAIZ, B3-CHAVE, B3-NAO-SEI, B3-DISPARO-TARDIO, B3-CODEX-PREEXISTENTES, CODEX-CUSTO-POR-OBRA, E4-8 | Os **171** da E4-7 são do relato antigo. A regra atual distingue turno aberto de dia ainda **Em andamento**, inclusive com saída, de modo que `aberto` sozinho não prova defeito. Os resíduos B3/CODEX são instrumentos. E4-8 registra `!` de manter ou reverter. `app/docs/BACKLOG.md:985–992` · `app/ponto/status_dia.py:201–219,268–283` |
| E4-CALENDARIO-L1, PARCIAL-NA-PORTA e sobras COBPARC | L1 tem pouso registrado e resíduos próprios. PARCIAL-NA-PORTA espera L1 e medida e cruza `models.py`/`cartorio.py`. ROTULO-V2 mistura texto e cálculo; PORTAO-PARCIAL cruza `declaracao_texto.py`. RELOGIO está estacionada, MATERIALIZACAO cruza DESLIGADO, CENSO-V7 cruza PREVISTO e PAR, PARCIAL-DEMISSAO espera prova pós-cartório, VOCABULÁRIO registra **zero tipos**, PARCIAL-JUSTIF tem construtor parado, H10-09 pede fato novo ou REGEN, e COL926 vai à Pauta DP. `app/docs/BACKLOG.md:993–1007,1016` · `x_arquivos_em_voo.md:9,14,19,104,115,142` |
| D5-VIA-NULA; E4CAL-P1/P3; PAREADOR-JANELA-ORFA; E4CAL-CARD; STATUS-ESCALA-SUSPEITA; TT6; E4-APP-MAPA | D5 registra **zero** e cruza `portas/celula.py`; P1 tem reversão/selo próprios e **3 células** sem dono apurado. P3 já fecha a oferta quando a leitura falha e injeta o mesmo instante na tarefa; o ERROR restante é aviso/log na origem. PAREADOR cruza `turnos.py`; CARD/TT6 são texto ou leitura da L1; STATUS pede aval da lavra; APP-MAPA espera leitores 1–3. `app/docs/BACKLOG.md:1008–1023` · `app/colaboradores/services/calendario.py:613–614,892–895` · `app/chamados/services/vigia_fio.py:296–312,382–391` · `x_arquivos_em_voo.md:96,122,125` |
| CONTENCAO-V2-HORA-DE-LINHA, V3-LAVRAR-ATRASO-CREDITO, O261-E e F5, E1-PERGUNTA-AO-DP, E1-STATUS, DEGRAU-HE | HORA-DE-LINHA espera a contenção. ATRASO-CRÉDITO cruza `dia_pago.py`. O261-E/F5 têm dependências de porta, desenho e arquivos de DESLIGADO/PAR. E1-PERGUNTA é resposta do DP/contador; E1-STATUS segue E3/E4. DEGRAU-HE depende de cadastro por convenção. `app/docs/BACKLOG.md:1028,1030–1037,1042` · `x_arquivos_em_voo.md:5,15,19,103,116` |
| LENVIVOS-A6, SOBRAS, EMITIR-INERTE, CHAVE-DO-DIA; B3 e INSTR-FILA; ESMERIL-GRUPOS, BUGPAR103, REVERSAO-ANTES, CURA-FASE | A6 ainda deriva o alarme e o anexo só prova **3 colab-dias**, no máximo três pessoas. SOBRAS vão ao esmeril. EMITIR-INERTE registra parâmetro sem efeito. Para CHAVE-DO-DIA, os três leitores já usam `dia_do_fato(..., fortes=True)`. As linhas B3/INSTR são filas de instrumento; ESMERIL-GRUPOS é ramo morto; BUGPAR103 e REVERSAO são comandos manuais com impacto [nao verificado]; CURA-FASE é selo/documentação. `app/docs/BACKLOG.md:1045–1060` · `app/ponto/management/commands/supra_juiz.py:171–190,239–243` · `app/ponto/management/commands/emitir_furo_retroativo.py:75–86` · `app/ponto/services/cartorio.py:144–157` |
| LENVIVOS-COBRANCAS, MEMO-C6 e PREFETCH, V-FASE-AS-OF-UNIVERSO, F1C4-NONE-LEITORES, DST-2A, F1C4-RG, E3-GRADE-SUBTIPO/HASH-A2, EMIS | LENVIVOS e MEMO cruzam `cartorio.py` e o C6 reservado; o prefetch ainda pede prova. V-FASE já inclui quem **teve** 12×36, mesmo com último vínculo de outro ciclo. F1C4/DST/EMIS têm censo, fila de esmeril ou colisão com DESLIGADO/LASTRO. E3-GRADE/HASH dependem do produtor e da E2. EMIS-PAUTA ainda pede remedição na sombra e cruza a fábrica de DESLIGADO. `app/docs/BACKLOG.md:1061–1063,1067,1073–1083` · `app/ponto/management/commands/censo_fase_12x36.py:109–121,151–164` · `x_arquivos_em_voo.md:5,14,16,67,115` |
| E4-CARGA-PARIDADE, FECHAMENTO-PAD, SINGULAR-X-PLURAL, PDC, E4-NAO-LAVRADO, GRADE-09-PAUTA, E3-STATUS-EXPORTADA, ISENTO-H10-MENORES, BACKFILL-UNICO | CARGA-PARIDADE é selo associado ao BUG-ENC já no ar. PAD cruza `fechamento.py` e a frota dada é **7/7 fora dos cortes que disparam**. SINGULAR cruza `turnos.py` e só tem contraprova estática. PDC é instrumento. NAO-LAVRADO espera a migração de leitores. As linhas de exportada pedem ato/prova própria. ISENTO-MENORES cruza `cartorio.py`; BACKFILL-UNICO segue só registro e tem pergunta de lei sobre exportada. `app/docs/BACKLOG.md:1085–1095,1098–1100` · `x_arquivos_em_voo.md:115,118,122,124` |
| TELA-PREFIXO, ISENTO-FLAG-ATEMPORAL, E3-L02, B3-TOPO, CLAUDE-MD-PISTA/RACIONAL, CODEX-CONTEXTO-SEM-CONDUTA, V3-RETOMA e sobras de motor | TELA-PREFIXO é selo. FLAG espera desenho após ISENTO; L02 espera saída da v3. B3/CLAUDE/CODEX têm vez de instrumento, dependência ou pergunta de teto. V3-RETOMA e prorrogação cruzam PAR e exigem `!` onde tocam motor. HE-NOTURNA-POR-PECA registra **zero impacto** na frota medida. EMIS-FALSE-ATA registra **56/51/9 células** e pede censo. GRADE-FOLGA-GERADOR cruza O122 e pede `!` para passado. `app/docs/BACKLOG.md:1105,1109,1111–1127` · `x_arquivos_em_voo.md:85,109–116` |
| F1C4-EMISSORES-FILA, REVERTER-REGEN-TRIESTADO, E3-OPUS-FILA, V3-RETOMA-FILA, LEI-AKITA, HX-AUTOR, F1C4-FILA-OPUS, E6-POR-DONO | EMISSORES pede censo e cruza DESLIGADO/LASTRO. O triestado ainda é reduzido a booleano na reversão, mas a porta está reservada por O10-D/PREVISTO. E3-OPUS e F1C4 cruzam as portas reservadas; V3-FILA espera a v3. LEI-AKITA/HX-AUTOR são selos; E6 é medida. `app/docs/BACKLOG.md:1128–1137` · `app/ponto/portas/celula.py:878–935` · `x_arquivos_em_voo.md:9,67,96,125` |
| P14, F5-RELOGIO-DO-EXPORT, PERGUNTA-VIVA-LOGA, E2-D3, O261-V-FASE, DONO-NAO-VE-FASE e FOLGA-TRABALHADA-RESOLVE | P14 cruza validação e declaração de DESLIGADO. F5 cruza export de PAR. PERGUNTA-VIVA cabe em aviso/log na origem e cruza materialização. E2-D3 exige medir rejulgamentos, com interseções em cartório, sinais, vínculo, cadastro ou porta de célula. O261-V-FASE espera VETO A e cruza Cadastro × Realidade. DONO-NAO-VE-FASE cita três dias de um colab. FOLGA-TRABALHADA cruza PREVISTO. `app/docs/BACKLOG.md:1138,1140,1142–1155` · `x_arquivos_em_voo.md:14,19,24–25,31,96,103–104,115,137,142` |
| BO-[nome]-DESTRAVA | A regra atual já oferece **Plano de Folgas** ao admin para a indefinida 6×1 quando chega ao seletor. A tarefa preserva uma rota já publicada, e a gaveta ainda pode usar o texto “o colaborador responder”. Os **71 colabs e 159 dias** são a medida da sombra antiga, anterior ao leitor atual. O saldo que ainda recebe o texto incorreto é [nao verificado]. Sonda B. `app/docs/BACKLOG.md:1156` · `app/folha/portas_retencao.py:13–31` · `app/chamados/services/tarefa_do_dia.py:775–785` · `app/folha/retrato_folha.py:1100–1111` · `app/folha/tests/test_os6_fio_unico_sem_banco.py:237–242` |
| CCM-RESIDUO, VETO-IMPRESSAO/TRILHA, CLEAR-SEM-MARCO, ANALISAR-RELE-O-BANCO, VETO-ATO-HUMANO, DIAS-ENCERRADOS-CHAVE, VETO-NA-PORTA-POR-ELIMINACAO | CCM e CLEAR são instrumentos; VETO-IMPRESSAO e DIAS-ENCERRADOS cruzam PAR. TRILHA e ATO-HUMANO cruzam `models.py`/portas de DESLIGADO. ANALISAR cruza o detector e a emissão. VETO-NA-PORTA-POR-ELIMINACAO é rótulo na origem, que também cruza o detector. Pessoas e dias dos resíduos [nao verificado]. `app/docs/BACKLOG.md:1159,1162–1174` · `x_arquivos_em_voo.md:9,15,34,115,122` |
| FASE-12X36-SEM-PAPEL, PLANTIO-ENVELOPE, COL309-09, CAL-PREDICADO, CAL-CUSTO, CAL-DOIS-RELOGIOS, CAL-RODAPE-E-PDF | O detector `fora_de_fase` saiu. PLANTIO cruza `chamados/juizes.py`. COL309-09 espera o admin antes do `!`. CAL-PREDICADO cruza export. CAL-CUSTO ainda monta um calendário por cartão e falta contar; sonda C. CAL-DOIS-RELOGIOS já recebe um instante na borda. O rodapé já conta `sem_certidao`; no PDF a cor cai no padrão, ajuste simples de apresentação. `app/docs/BACKLOG.md:1177–1189` · `app/escala/services/fase_12x36.py:68–75` · `app/relatorios/furos.py:146–188` · `app/colaboradores/services/calendario.py:286–297,917` · `app/relatorios/furos_pdf.py:11–21,53–57` · `x_arquivos_em_voo.md:5,104` |
| DISJUNTOR-E-CLEAR-COMPLEMENTO, SUITE-POR-IMPACTO, SELOS-DE-HOST, B3-NAO-LE-SESSAO, SELO-B3-SOLTA-MASCARA-0X, CODEX-CONTEXTO-DA-CASA | Complemento em construção; SUITE tem fatia congelada/arquivada; SELOS tem comboio e fila residual. As duas linhas B3 trazem moratória explícita no anexo vivo. CONTEXTO espera os construtores cujos briefs usam o wrapper atual. Renovação de uma moratória geral [nao verificado]. `app/docs/BACKLOG.md:1191–1195,3318` · `app/docs/RELATO.md:4469` |
| O121-A1, POSICAO-TOTAL/FALTAS/PORTA, CODEX-CONSTRUTOR-PILOTO, VIGENCIA-FUTURA, RELOGIO-INJETADO, CODE-CHAMA-CODEX | O121 cruza vínculo e porta de célula. POSIÇÃO-TOTAL/FALTAS cruza o espelho; POSIÇÃO-PORTA segue residual do piloto, com existência de defeito na rota atual e alcance [nao verificado]. O WRAPPER é instrumento em cópia. VIGENCIA espera o complemento do grupo 1; RELOGIO segue com o grupo; C

[truncado em 20000 de 30445 caracteres]

## 17/12 10:09 · sessao aafdaef36cf0 · UI-SETAS-CLASSE · construtor · origem=Code

RESUMO: achado | proximo: Code executar o RED e opus verificar | onde: app/core/tests/test_setas_voltar_origem.py:171

A Folha passou a registrar `periodo_escolhido` quando a URL contém mês e ano válidos ou quando há `change` em um desses seletores. Empresa válida segue na ida e na volta por conta própria. Em 25/12/2026, a prova com corte 21 exige `01/2027` na abertura e na reabertura do Fechamento. `app/folha/views.py:105`, `app/folha/views.py:462`, `app/templates/folha/index.html:17`, `app/templates/folha/index.html:45`, `app/ponto/views.py:1128`, `app/core/tests/test_setas_voltar_origem.py:171`

O visualizador usa o juiz comum de URL e aplica uma lista de destinos por perfil. Incluí a busca inteira porque ela abre o visualizador pelo fragmento de resultados, exige `ver_folha` e tem uma prova de ida e volta na base. Meus exige colaborador vinculado. A matriz e a busca exigem `ver_folha`. `app/holerite/views.py:1340`, `app/holerite/views.py:51`, `app/holerite/views.py:1110`, `app/holerite/views.py:1218`, `app/templates/holerite/busca_dp.html:6`, `app/templates/holerite/_busca_resultado.html:29`, `app/core/tests/test_setas_voltar_origem.py:373`

| Item | Arquivo:linha | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| Só empresa na ida, na volta e na reabertura | `app/folha/views.py:105`, `app/templates/folha/index.html:20` | `test_folha_so_com_empresa_abre_e_reabre_em_janeiro` em `app/core/tests/test_setas_voltar_origem.py:171` | Fechamento resolve a competência pela empresa em `app/ponto/views.py:1128` |
| Mês solto com empresa válida | `app/folha/views.py:465` | `test_folha_com_empresa_e_mes_solto_limpa_so_o_periodo_da_origem` em `app/core/tests/test_setas_voltar_origem.py:187` | Seletor recebe o mês exibido em `app/templates/folha/index.html:127` e a seta lê o envelope em `app/core/respostas.py:80` |
| Empresa inválida com par válido | `app/folha/views.py:99`, `app/folha/views.py:463` | `test_folha_com_periodo_valido_limpa_empresa_invalida_da_origem` em `app/core/tests/test_setas_voltar_origem.py:201` | Exportar compartilha o contexto dos seletores em `app/folha/views.py:117` e o Fechamento lê o par em `app/ponto/views.py:1129` |
| Empresa da URL limpa no Chromium | `app/templates/folha/index.html:45`, `app/templates/folha/index.html:64` | `test_clique_limpa_empresa_vinda_da_url_sem_escolher_o_periodo` em `app/core/tests/test_setas_voltar_origem.py:266` | O Fechamento lê a ida em `app/ponto/views.py:1123` e a seta lê os filtros em `app/core/respostas.py:97` |
| Volta do gestor sem `editar_folha` | `app/holerite/views.py:1345` | `test_gestor_sem_editar_folha_volta_a_lista_e_mantem_filtros_validos` em `app/core/tests/test_setas_voltar_origem.py:396` | A seta lê `voltar_url` em `app/templates/holerite/ver.html:56` e a matriz lê os filtros em `app/holerite/views.py:67` |

As duas expectativas ajustadas são a entrada só com empresa e o clique após escolher empresa. O formulário do TXT segue usando os seletores e o mesmo destino de POST. `app/core/tests/test_setas_voltar_origem.py:162`, `app/core/tests/test_setas_voltar_origem.py:252`, `app/templates/folha/index.html:107`, `app/folha/views.py:121`

A cópia está no hash `066a1ea9716a5fdc593c499bbd5e656a27ac59ef`, com diff limitado aos quatro arquivos da tabela e sem commit novo. Passei `git diff --check`, a análise sintática dos três arquivos Python, a do JavaScript do atalho e `git apply --check` para cada patch abaixo. Suite, banco, Chromium, falhas RED, morte dos mutantes e produção ficam [nao verificado]. `app/core/tests/test_setas_voltar_origem.py:171`, `app/folha/views.py:105`, `app/holerite/views.py:1345`, `app/templates/folha/index.html:45`

### Mutantes novos

**s7_01 — Empresa liga o período no servidor.** A prova deve encontrar `12/2026` na primeira abertura, onde exige `01/2027`. `app/core/tests/test_setas_voltar_origem.py:179` [nao verificado]

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -102,7 +102,7 @@
         'empresa_id': empresa_id if empresa_id is not None else '',
         'mes_atual': mes if mes is not None else agora.month,
         'ano_atual': ano if ano_valido else agora.year,
-        'periodo_escolhido': mes is not None and ano_valido,
+        'periodo_escolhido': empresa_id is not None or (mes is not None and ano_valido),
         'meses': range(1, 13),
         'anos': anos,
     }
```

**s7_02 — Empresa liga o período no JS.** A prova deve encontrar mês e ano no link mesmo após limpar a empresa da URL. `app/core/tests/test_setas_voltar_origem.py:272` [nao verificado]

```diff
--- a/app/templates/folha/index.html
+++ b/app/templates/folha/index.html
@@ -42,12 +42,13 @@
   document.addEventListener('DOMContentLoaded', function(){
     var b=document.getElementById('btn-fechamento-nav');
     if(!b) return;
-    var periodoEscolhido=b.dataset.periodoEscolhido==='true';
+    var periodoEscolhido=b.dataset.periodoEscolhido==='true' || !!folhaSel().e;
     function atualizarAtalho(event){
       if(event.type==='change' && (event.target.id==='sel-mes' || event.target.id==='sel-ano')){
         periodoEscolhido=true;
       }
       var v=folhaSel();
+      if(v.e) periodoEscolhido=true;
       var url=new URL(b.href);
       var envelope=new URLSearchParams(url.searchParams.get('contexto_volta') || '');
       var filtros=new URLSearchParams(envelope.get('filtros') || '');
```

**s7_03 — Metade da URL se junta à metade civil.** A prova deve encontrar `8/2026` na ida, onde espera apenas a empresa. `app/core/tests/test_setas_voltar_origem.py:194` [nao verificado]

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -102,7 +102,8 @@
         'empresa_id': empresa_id if empresa_id is not None else '',
         'mes_atual': mes if mes is not None else agora.month,
         'ano_atual': ano if ano_valido else agora.year,
-        'periodo_escolhido': mes is not None and ano_valido,
+        'periodo_escolhido': (mes is not None and ano_valido)
+        or (empresa_id is not None and (mes is not None or ano_valido)),
         'meses': range(1, 13),
         'anos': anos,
     }
```

**s7_04 — O visualizador aceita qualquer página interna.** O clique com origem em Exportar deve receber o redirecionamento da guarda em vez do `200` esperado da matriz. O caso de lista filtrada verifica a preservação da query. `app/folha/views.py:115`, `app/core/tests/test_setas_voltar_origem.py:354`, `app/core/tests/test_setas_voltar_origem.py:396` [nao verificado]

```diff
--- a/app/holerite/views.py
+++ b/app/holerite/views.py
@@ -1347,8 +1347,8 @@
         lista_dp: pode_ver_folha,
         reverse('holerite:buscar_colab'): pode_ver_folha,
     }
-    voltar_url = destino_volta(request)
-    if not destinos_permitidos.get(urlsplit(voltar_url).path):
+    voltar_url = destino_volta(request, meus if titular else lista_dp)
+    if False and not destinos_permitidos.get(urlsplit(voltar_url).path):
         voltar_url = meus if titular else lista_dp
     return render(request, 'holerite/ver.html', {
         'holerite': holerite, 'no_webview': em_webview(request),
```

### Mutantes de x_2 reescritos

**m01_ida_civil — Manda o mês civil na ida sem parâmetros.** Cobra a competência do Fechamento na primeira abertura. `app/core/tests/test_setas_voltar_origem.py:130` [nao verificado]

```diff
--- a/app/templates/folha/index.html
+++ b/app/templates/folha/index.html
@@ -21,7 +21,7 @@
         {% envelope_volta origem_fechamento empresa=empresa_id as volta_fechamento %}
         {% next_para 'ponto:fechamento' envelope=volta_fechamento empresa=empresa_id as fechamento_url %}
       {% else %}
-        {% next_para 'ponto:fechamento' origem=origem_fechamento as fechamento_url %}
+        {% next_para 'ponto:fechamento' origem=origem_fechamento mes=mes_atual ano=ano_atual as fechamento_url %}
       {% endif %}
       <a id="btn-fechamento-nav" href="{{ fechamento_url }}" data-periodo-escolhido="{{ periodo_escolhido|yesno:'true,false' }}" class="hx-btn" style="font-size:11px;padding:4px 12px;">Fechamento</a>
       <button type="button" class="hx-btn hx-btn-primary" style="font-size:11px;padding:4px 12px;"
```

**m02_envelope_civil — Grava o mês civil nos filtros da volta.** Cobra a competência da reabertura sem parâmetros. `app/core/tests/test_setas_voltar_origem.py:139` [nao verificado]

```diff
--- a/app/templates/folha/index.html
+++ b/app/templates/folha/index.html
@@ -21,7 +21,8 @@
         {% envelope_volta origem_fechamento empresa=empresa_id as volta_fechamento %}
         {% next_para 'ponto:fechamento' envelope=volta_fechamento empresa=empresa_id as fechamento_url %}
       {% else %}
-        {% next_para 'ponto:fechamento' origem=origem_fechamento as fechamento_url %}
+        {% envelope_volta origem_fechamento empresa=empresa_id mes=mes_atual ano=ano_atual as volta_civil %}
+        {% next_para 'ponto:fechamento' envelope=volta_civil as fechamento_url %}
       {% endif %}
       <a id="btn-fechamento-nav" href="{{ fechamento_url }}" data-periodo-escolhido="{{ periodo_escolhido|yesno:'true,false' }}" class="hx-btn" style="font-size:11px;padding:4px 12px;">Fechamento</a>
       <button type="button" class="hx-btn hx-btn-primary" style="font-size:11px;padding:4px 12px;"
```

**m03_mes_ou_ano — Aceita mês ou ano isolado.** Cobra as entradas incompletas também sem empresa. `app/core/tests/test_setas_voltar_origem.py:150` [nao verificado]

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -102,7 +102,7 @@
         'empresa_id': empresa_id if empresa_id is not None else '',
         'mes_atual': mes if mes is not None else agora.month,
         'ano_atual': ano if ano_valido else agora.year,
-        'periodo_escolhido': mes is not None and ano_valido,
+        'periodo_escolhido': mes is not None or ano_valido,
         'meses': range(1, 13),
         'anos': anos,
     }
```

**m04_sem_empresa — Retira a empresa do atalho quando ela é a única escolha.** A versão literal de x_2 deixou de fazer sentido porque sua expressão virou a regra correta de `periodo_escolhido`. A adaptação elimina o ramo que encaminha a empresa sozinha. `app/folha/views.py:105`, `app/templates/folha/index.html:20`, `app/core/tests/test_setas_voltar_origem.py:180` [nao verificado]

```diff
--- a/app/templates/folha/index.html
+++ b/app/templates/folha/index.html
@@ -17,9 +17,6 @@
       {% if periodo_escolhido %}
         {% envelope_volta origem_fechamento empresa=empresa_id mes=mes_atual ano=ano_atual as volta_fechamento %}
         {% next_para 'ponto:fechamento' envelope=volta_fechamento empresa=empresa_id mes=mes_atual ano=ano_atual as fechamento_url %}
-      {% elif empresa_id %}
-        {% envelope_volta origem_fechamento empresa=empresa_id as volta_fechamento %}
-        {% next_para 'ponto:fechamento' envelope=volta_fechamento empresa=empresa_id as fechamento_url %}
       {% else %}
         {% next_para 'ponto:fechamento' origem=origem_fechamento as fechamento_url %}
       {% endif %}
```

**m05_empresa_inexistente — Encaminha o ID fora do seletor.** Cobra a query da ida e os filtros do envelope com par válido. `app/core/tests/test_setas_voltar_origem.py:208` [nao verificado]

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -95,8 +95,6 @@
     ano = ano_ou(request.GET.get('ano'))
     ano_valido = ano in anos
     empresa_id = int_ou(request.GET.get('empresa'), minimo=1)
-    if empresa_id is not None and not any(empresa.pk == empresa_id for empresa in empresas):
-        empresa_id = None
     return {
         'empresas': empresas,
         'empresa_id': empresa_id if empresa_id is not None else '',
```

**m06_origem_crua — Mantém parâmetros rejeitados na origem.** Cobra a origem do envelope com empresa inválida e a URL de volta com mês solto. `app/core/tests/test_setas_voltar_origem.py:198`, `app/core/tests/test_setas_voltar_origem.py:211` [nao verificado]

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -459,17 +459,7 @@
                      .order_by('-gerado_em')[:40])
     exportacoes_recentes = so_vigentes(anotar_vigencia(_recentes))[:10]
     selecao = _selecao_competencia(request)
-    query = request.GET.copy()
-    if not selecao['empresa_id']:
-        query.pop('empresa', None)
-    if not selecao['periodo_escolhido']:
-        query.pop('mes', None)
-        query.pop('ano', None)
     origem_fechamento = request.get_full_path()
-    if query != request.GET:
-        origem_fechamento = origem_fechamento.partition('?')[0]
-        if query:
-            origem_fechamento += '?' + query.urlencode()
     return render(request, 'folha/index.html', {
         **selecao,
         'origem_fechamento': origem_fechamento,
```

**m07_js_sem_guarda — Envia o par exibido a cada clique.** Cobra o clique sem tocar nos seletores. `app/core/tests/test_setas_voltar_origem.py:251` [nao verificado]

```diff
--- a/app/templates/folha/index.html
+++ b/app/templates/folha/index.html
@@ -53,7 +53,7 @@
       var filtros=new URLSearchParams(envelope.get('filtros') || '');
       var selecao={};
       if(v.e || periodoEscolhido) selecao.empresa=v.e;
-      if(periodoEscolhido){
+      if(true){
         selecao.mes=v.m;
         selecao.ano=v.a;
       }
```

**m08_js_nao_ve_mudanca — Perde a escolha explícita por `change`.** Cobram os casos de mudança de mês e de ano. `app/core/tests/test_setas_voltar_origem.py:255` [nao verificado]

```diff
--- a/app/templates/folha/index.html
+++ b/app/templates/folha/index.html
@@ -45,7 +45,6 @@
     var periodoEscolhido=b.dataset.periodoEscolhido==='true';
     function atualizarAtalho(event){
       if(event.type==='change' && (event.target.id==='sel-mes' || event.target.id==='sel-ano')){
-        periodoEscolhido=true;
       }
       var v=folhaSel();
       var url=new URL(b.href);
```

**m09_js_ignora_servidor — Descarta a escolha que veio da URL.** Cobra a atualização do par no clique a partir de uma escolha já válida. `app/core/tests/test_setas_voltar_origem.py:257` [nao verificado]

```diff
--- a/app/templates/folha/index.html
+++ b/app/templates/folha/index.html
@@ -42,7 +42,7 @@
   document.addEventListener('DOMContentLoaded', function(){
     var b=document.getElementById('btn-fechamento-nav');
     if(!b) return;
-    var periodoEscolhido=b.dataset.periodoEscolhido==='true';
+    var periodoEscolhido=false;
     function atualizarAtalho(event){
       if(event.type==='change' && (event.target.id==='sel-mes' || event.target.id==='sel-ano')){
         periodoEscolhido=true;
```

**m10_js_sem_restaurar — Deixa a empresa anterior na ida e nos filtros.** Cobram a desmarcação após escolher empresa e a limpeza de empresa vinda da URL. `app/core/tests/test_setas_voltar_origem.py:254`, `app/core/tests/test_setas_voltar_origem.py:266` [nao verificado]

```diff
--- a/app/templates/folha/index.html
+++ b/app/templates/folha/index.html
@@ -62,8 +62,6 @@
         filtros.set(par[0], par[1]);
       });
       if(!v.e && !periodoEscolhido){
-        url.searchParams.delete('empresa');
-        filtros.delete('empresa');
         var origem=new URL(envelope.get('destino'), b.href);
         if(origem.searchParams.has('empresa')){
           origem.searchParams.delete('empresa');
```

**m11_js_null — Serializa a ausência de filtros como `null=`.** A mera remoção de `|| ''` da versão de x_2 deixou de ser um controle efetivo, pois `new URLSearchParams(null)` produz parâmetros vazios. A adaptação converte a ausência em texto para que o clique sem toque produza um filtro indevido. `app/templates/folha/index.html:53`, `app/core/tests/test_setas_voltar_origem.py:118`, `app/core/tests/test_setas_voltar_origem.py:251` [nao verificado]

```diff
--- a/app/templates/folha/index.html
+++ b/app/templates/folha/index.html
@@ -50,7 +50,7 @@
       var v=folhaSel();
       var url=new URL(b.href);
       var envelope=new URLSearchParams(url.searchParams.get('contexto_volta') || '');
-      var filtros=new URLSearchParams(envelope.get('filtros') || '');
+      var filtros=new URLSearchParams(String(envelope.get('filtros')));
       var selecao={};
       if(v.e || periodoEscolhido) selecao.empresa=v.e;
       if(periodoEscolhido){
```

## 17/12 10:04 · sessao 461405ac4d2a · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e pelo opus verificador | onde: app/folha/tests/test_retrato_folha_quadros.py:251

A varredura pula toda a condição dos ternários que fornecem um valor de causa e colhe as duas pontas, inclusive em ternários aninhados. O teste novo cobra a exclusão de `so_condicao` quando vem de um dicionário ou de uma keyword. Também confirma que essas duas formas continuam sendo colhidas em condições fora de um valor de causa. A docstring descreve esse recorte. `app/folha/tests/test_retrato_folha_quadros.py:216`, `:234`, `:251`, `:339`.

Os 9 testes de `CausaExaustivaTest` passaram em um recorte com `unittest`, usando a varredura e o mapa reais. Na base, com apenas o teste novo acrescentado, os dois subcasos falharam pela presença de `so_condicao`. Módulo completo e suíte [nao verificado]. A importação normal parou na dependência `django.test`. `app/folha/tests/test_retrato_folha_quadros.py:36`, `:316`, `:339`, `app/folha/retrato_folha.py:267`.

| Item | Arquivo:linha | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| Exclusão da condição do ternário | `app/folha/tests/test_retrato_folha_quadros.py:251` | `test_dict_e_keyword_na_condicao_do_ternario_nao_viram_causa` (`:339`) | Os selos fonte → mapa e mapa → fonte (`:369`, `:376`) |
| Coleta da atribuição simples | `app/folha/tests/test_retrato_folha_quadros.py:264` | `test_colhe_causa_de_atribuicao_simples` (`:324`) | O selo de exaustividade (`:369`) usa `TIPO_POR_CAUSA`, também consultado por `_tipo_cru` em `app/folha/retrato_folha.py:427` |

### Patches RED da s2

Executei cada mutante em memória sobre a versão final e conferi a aplicação dos patches com `git apply --check`. Os dois subcasos da condição falharam quando `so_condicao` voltou à coleta. `app/folha/tests/test_retrato_folha_quadros.py:251`, `:339`.

```diff
--- a/app/folha/tests/test_retrato_folha_quadros.py
+++ b/app/folha/tests/test_retrato_folha_quadros.py
@@ -248,8 +248,6 @@
     _pendentes = deque([ast.parse(fonte)])
     while _pendentes:
         _no = _pendentes.popleft()
-        if _no in _condicoes_de_causa:
-            continue
         if isinstance(_no, ast.keyword) and _no.arg == 'causa':
             _colher(_no.value)
         elif isinstance(_no, ast.Dict):
```

Restringir a coleta do nome `causa` à atribuição anotada fez o teste da atribuição simples falhar pela ausência de `nova_simples`. O teste da anotada passou. `app/folha/tests/test_retrato_folha_quadros.py:264`, `:324`, `:327`.

```diff
--- a/app/folha/tests/test_retrato_folha_quadros.py
+++ b/app/folha/tests/test_retrato_folha_quadros.py
@@ -261,7 +261,7 @@
             for _alvo in _alvos:
                 if not isinstance(_alvo, ast.Name):
                     continue
-                if _alvo.id == 'causa':
+                if _alvo.id == 'causa' and isinstance(_no, ast.AnnAssign):
                     _colher(_no.value)
                 elif _alvo.id == 'DA_REGUA' and isinstance(_no.value, ast.Dict):
                     for _valor in _no.value.values:
```

### Patches RED restantes da s1

Ao remover a segunda ponta, o teste correspondente falhou pela ausência de `nova_segunda`. `app/folha/tests/test_retrato_folha_quadros.py:237`, `:331`.

```diff
--- a/app/folha/tests/test_retrato_folha_quadros.py
+++ b/app/folha/tests/test_retrato_folha_quadros.py
@@ -234,7 +234,6 @@
         if isinstance(_valor, ast.IfExp):
             _condicoes_de_causa.add(_valor.test)
             _colher(_valor.body)
-            _colher(_valor.orelse)
             return
         if isinstance(_valor, ast.Name) and _valor.id == 'causa':
             return
```

Ao suprimir o erro para um valor desconhecido, os quatro subcasos falharam pela ausência de `AssertionError`. `app/folha/tests/test_retrato_folha_quadros.py:245`, `:353`.

```diff
--- a/app/folha/tests/test_retrato_folha_quadros.py
+++ b/app/folha/tests/test_retrato_folha_quadros.py
@@ -242,8 +242,6 @@
                 and isinstance(_valor.value, ast.Name) and _valor.value.id == 'DA_REGUA'
                 and isinstance(_valor.slice, ast.Name) and _valor.slice.id == 'cls'):
             return
-        raise AssertionError(f'Valor de causa desconhecido na linha {_valor.lineno}: '
-                             f'{type(_valor).__name__}')
 
     _pendentes = deque([ast.parse(fonte)])
     while _pendentes:
```

Com `causa_nova_parcial` introduzida em memória na fonte do classificador parcial, o selo apontou essa causa como ausente do mapa. `app/folha/causas.py:160`, `app/folha/tests/test_retrato_folha_quadros.py:369`.

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -157,7 +157,7 @@
     elif not furos and not orfas and any(
         (dias[data].get('minutos_realizados') or 0) > 0 for data in previstos
     ):
-        causa = 'sem_furo'  # (vii)
+        causa = 'causa_nova_parcial'  # (vii)
     else:
         causa = 'indeterminado'  # (ix)
 
```

## 17/12 10:03 · sessao 261050c7709e · HJ-071 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: entregar o par do crachá no espelho nativo e selar os dois retornos da API | onde: app/api/views.py:1372

## BLOQUEIO — volta sobre a c1

1. **c1.1 fechado — o PDF usa o horário da ausência que deu a palavra.** Crachá e papel usam o mesmo juiz de cobertura, com duas políticas. `cobranca` inclui pendentes, `folha` exige aprovação, e em cada política vence o maior `(data, pk)`. `do_dia` devolve a palavra e o ID da cobertura que a produziu. O espelho só publica o par do papel quando esse ID confere, e o PDF consome o par publicado. Na sobreposição do teste, o crachá mostra o atestado pendente e o PDF mostra `Declaração (abonado) | 09:05-10:20`. Pelo fluxo lido, quando há par no PDF, palavra e horário vêm da mesma ausência. `app/ponto/turnos.py:2608`, `app/ponto/turnos.py:2897`, `app/ponto/services/espelho.py:601`, `app/ponto/services/espelho.py:333`, `app/ponto/services/dia_decidido.py:488`, `app/relatorios/pdf_espelho.py:667`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:120`
2. **c1.2 fechado — o par sai uma vez, no dia inicial.** O formatador exige `dia == ausencia.data`. A noturna `23:00-07:00` fica no dia de início do turno, com o fim na madrugada seguinte. Se a declaração for ampliada, os dias seguintes que ela cobrir podem conservar o rótulo, sem repetir o horário. `app/ponto/services/dia_decidido.py:439`, `app/ponto/turnos.py:2727`, `app/ponto/turnos.py:2910`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:134`
3. **c1.3 fechado — o horário deixou de consumir o limite das observações.** O PDF recorta o texto anterior em 120 caracteres e depois insere ` | HH:MM-HH:MM` junto à palavra. O teste exige que, retirado esse acréscimo, o texto extraído seja igual ao da linha sem horário, inclusive o trecho `37 min depois` do segundo aviso de HE. `app/relatorios/pdf_espelho.py:665`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:152`
4. **c1.4 aberto — falta o espelho nativo.** Mantive o escopo da c1, com WebView e cliente nativo. A WebView usa `base_app.html` e recebe o mesmo crachá da web. `/api/espelho/v2/` omite o par tanto nos dias com cartão quanto nos dias sem batida. O teste de duas cascas renderiza o mesmo template HTML. A exibição no cliente instalado fica [nao verificado]. `app/core/utils.py:67`, `app/core/context_processors.py:194`, `app/templates/ponto/espelho.html:207`, `app/api/urls.py:81`, `app/api/views.py:1372`, `app/api/views.py:1493`, `app/api/views.py:1558`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:65`, `app/docs/AVAIS.md:9`

## FILA — dois pontos da base

1. **Integridade do cadastro.** As pontas são anuláveis independentemente no modelo, o validador do serviço não checa fuso explicitamente e o painel decide se avisa «sem período» olhando só o início. A edição geral pode mudar tipo, data e duração conservando as horas. A c2 limita a exibição à data inicial gravada. Escrita operacional de uma ponta, de hora com fuso ou de `00:00` como vazio em produção [nao verificado]. `app/ponto/models.py:772`, `app/ponto/services/ausencia.py:765`, `app/ponto/services/ausencia.py:1176`, `app/templates/ponto/partials/painel_ausencia.html:313`, `app/ponto/services/dia_decidido.py:441`
2. **Sobreposição na reabertura.** A edição geral veta sobreposição. A reversão de rejeição reabre a linha sem esse veto, e a unicidade por colaborador, tipo e data admite duas linhas vivas de tipos diferentes. A correção da c1.1 cobre a exibição quando as duas políticas elegem linhas diferentes. `app/ponto/services/ausencia.py:752`, `app/ponto/services/ausencia.py:1479`, `app/ponto/services/ausencia.py:1507`, `app/ponto/models.py:841`, `app/ponto/services/espelho.py:333`

## Escrita, estados e acesso

- **Quem grava e quem lê.** A aprovação do DP e a correção da aprovada leem `HH:MM` como hora local sem fuso e passam pela mesma porta, `decidir`. O lançamento inicial nasce sem horas. Se uma ponta for fornecida, a porta exige as duas, distintas, numa parcial de um dia, grava o par no mesmo ato e audita antes/depois. `00:00` é aceito como ponta. Leem o par o painel, o insumo da folha, a auditoria e o juiz de período usado pela grade e pelo crédito parcial. Crachá e PDF usam o mesmo formatador, que exibe o par completo à precisão de minuto. A data é a do início do turno em todas essas leituras de período. `app/ponto/views.py:2869`, `app/ponto/views.py:2919`, `app/ponto/services/ausencia.py:588`, `app/ponto/services/ausencia.py:1176`, `app/ponto/services/ausencia.py:1262`, `app/ponto/services/ausencia.py:157`, `app/templates/ponto/partials/painel_ausencia.html:314`, `app/ponto/turnos.py:2696`, `app/ponto/turnos.py:2724`, `app/escala/utils.py:1296`, `app/ponto/services/credito_parcial.py:58`, `app/ponto/services/dia_decidido.py:439`
- **Pendente, folga, feriado, recusa e cancelamento.** A pendente eleita com par completo mostra espera e horário no crachá. Quando ela fornece a palavra do PDF, o papel mostra a espera, sem horário nem abono. Isso respeita o contrato de cobertura e a L-038. Em folga ou feriado, a declaração eleita ainda pode aparecer no crachá. A cobertura aprovada tem precedência na palavra do PDF, e o feriado conserva a estrela na data. Recusada e cancelada, que vira `rejeitada`, ficam fora das duas coberturas e sem crachá ou par próprios. Quando a recusa dá a palavra, o PDF exibe «rejeitado». O papel cobre até ontem. `app/ponto/services/dia_decidido.py:403`, `app/ponto/services/dia_decidido.py:479`, `app/ponto/services/dia_decidido.py:252`, `app/ponto/turnos.py:2613`, `app/ponto/views.py:2993`, `app/relatorios/pdf_espelho.py:562`, `app/relatorios/cartao_pela_celula.py:37`, `app/docs/LEIS.md:88`
- **Dado pessoal acrescentado.** O par de horas já aparecia no painel de ausências. Agora aparece associado ao titular no espelho web e na WebView, inclusive em consultas por `staff` e pelos grupos `dp_rh`, `gestor` e `admin_ti`. Nos PDFs novos, chega a quem tem `ver_relatorios` no avulso ou lote, ao titular que baixa o anexo do chamado e a quem tem `ver_folha` e acesso à rescisão. O papel já identificava o colaborador. Distribuição efetiva por perfil em produção [nao verificado]. `app/templates/ponto/partials/painel_ausencia.html:310`, `app/ponto/views.py:114`, `app/chamados/views.py:26`, `app/chamados/views.py:37`, `app/relatorios/views.py:21`, `app/relatorios/views.py:1094`, `app/relatorios/views.py:1111`, `app/relatorios/views.py:1367`, `app/folha/views_rescisao.py:88`, `app/relatorios/pdf_espelho.py:411`

## Largura, selos e classes

- **Largura e UI.** O crachá tem largura automática, numa faixa `flex` sem `flex-wrap`, dentro de cartão com `overflow:hidden`. Corte em viewport estreito [nao verificado]. No PDF, **Motivo** usa `Paragraph` de 5,5 pt, com coluna de 64–109 mm. A célula admite quebra de linha. Paginação e corte visual [nao verificado]. A mudança acrescenta texto ao crachá existente e preserva ícone, tamanho e controles, em conformidade com as regras de UI aplicáveis ao diff. Os testes antigos localizados conferem tipo e espera no crachá ou `palavra_dia` antes da montagem do PDF. Dependência de outro template ou teste do texto renderizado completo [nao verificado]. `app/templates/ponto/espelho.html:182`, `app/templates/ponto/espelho.html:206`, `app/relatorios/pdf_espelho.py:374`, `app/relatorios/pdf_espelho.py:675`, `app/relatorios/pdf_espelho.py:681`, `app/docs/LEIS-UI.md:23`, `app/docs/LEIS-UI.md:77`, `app/docs/LEIS-UI.md:120`, `app/docs/LEIS-UI.md:174`, `app/ponto/tests/test_a4_espelho_ausencia_aberta.py:93`, `app/relatorios/tests/test_a4_pdf_espera_da_ausencia.py:32`
- **Os sete testes têm RED registrado.** Os dois básicos perdem os pares com a retirada da exibição (`m8a`, `m8b`) e acusam ponta solta e atestado com hora (`m5`, `m6`, `m9`). A sobreposição acusa a fonte errada (`m1`), a noturna ampliada acusa repetição (`m2`), o teste de HE acusa a volta do corte (`m3`), meia-noite acusa o teste de verdade com a subclasse de `time` falsa (`m4`), e A2 acusa publicação sem fatos (`m7`). Os motivos correspondem às asserções lidas. A candidata tem 37 verdes no anexo. Tracebacks completos e execução independente [nao verificado]. `x_9_red.txt:1–41`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:95`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:120`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:134`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:152`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:178`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:207`
- **Mutante faltante.** No nativo, retirar o par de cada ramo do JSON separadamente, com um dia com cartão e um sem batida. O teste também deve distinguir o par do crachá da cobertura de folha num dia com vencedoras diferentes. As fixtures atuais gravam `Ausencia` diretamente com `minutos` omitido e provam exibição. O caminho de uma parcial gravada pela porta fica [nao verificado]. `app/api/views.py:1493`, `app/api/views.py:1558`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:42`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:65`, `app/ponto/models.py:759`, `app/ponto/turnos.py:2696`
- **Classes recorrentes.** O juiz de cobertura é único. O montador entrega o par já associado à palavra, e o render só o posiciona. A exibição usa a data e as horas gravadas e introduz zero escritores ou leituras novas de relógio. Os dois campos de saída distinguem crachá e palavra. O vínculo das horas gravadas com edições posteriores do cadastro segue na fila 1. Os selos mordem web, WebView e PDF informacional, com a lacuna nativa descrita acima. `app/ponto/turnos.py:2874`, `app/ponto/services/espelho.py:322`, `app/ponto/services/dia_decidido.py:439`, `app/ponto/services/ausencia.py:765`, `app/ponto/services/ausencia.py:1188`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:65`, `app/ponto/tests/test_hj071_periodo_da_declaracao_no_espelho.py:86`

A cópia está no diretório do hash solicitado, sem metadados Git. A identidade do commit, o vínculo dos REDs com ele e a frequência dos casos em produção ficam [nao verificado]. [nao verificado]

## 17/12 10:01 · sessao 42cb206da3d4 · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 8 | proximo: separar empresa escolhida de período escolhido e validar a tela de volta do holerite por perfil | onde: app/folha/views.py:105, app/holerite/views.py:1348

## BLOQUEIO

1. **O mês civil ainda chega ao Fechamento quando só a empresa veio na URL.** Em 25/12/2026, para uma empresa com corte 21, a s6 envia `12/2026` no `href` inicial, com ou sem JavaScript. A janela da empresa é `01/2027`. Se a pessoa limpar a empresa, o JavaScript mantém `selecaoEscolhida=true` e continua enviando `12/2026`, agora para todas as empresas. A seta também grava o período inferido na URL de volta, de modo que a Folha passa a lê-lo como um par válido. Com empresa válida e período incompleto ou inválido, a s6 ainda pode combinar a metade válida da URL com a metade civil. É o mesmo defeito do x_4 por outra entrada. `app/folha/views.py:92`, `app/folha/views.py:105`, `app/templates/folha/index.html:17`, `app/templates/folha/index.html:43`, `app/templates/folha/index.html:56`, `app/core/respostas.py:97`, `app/ponto/views.py:1128`, `app/ponto/janelas.py:36`
   
   **Na main do x_1**, o GET da Folha ignorava `empresa`, `mes` e `ano`, abria com empresa em branco e mostrava o mês e o ano civis. O botão apontava para o Fechamento sem query. Só o clique com JavaScript e empresa selecionada na tela enviava o período dos seletores. Esse último comportamento já existia e fica em fila. A s6 estende o efeito ao GET com empresa, inclusive ao clique sem JavaScript e à desmarcação de uma empresa pré-selecionada. O teste da s6 espera `09/2026` para uma entrada só com empresa em 25/09. O teste de desmarcação começa com URL vazia e deixa passar o ramo que falha. `app/folha/views.py:426` e `app/templates/folha/index.html:17` e `:33` na base do x_1, `app/core/tests/test_setas_voltar_origem.py:148`, `app/core/tests/test_setas_voltar_origem.py:173`

2. **O visualizador de Holerite pode renderizar uma seta que o perfil não pode seguir.** Para quem tem `ver_folha`, a nova seta aceita um destino interno fornecido no contexto. Um gestor com `ver_folha` e sem `editar_folha` pode receber **Voltar** apontando para Exportar. Ao clicar, a guarda de Exportar o envia ao Dashboard. O juiz comum verifica a URL e o visualizador só restringe o caminho no ramo do titular sem `ver_folha`. Na main do x_1, a seta apontava fixamente para Meus. A guarda de acesso ao documento continua sendo aplicada. É uma regressão de navegação da entrada com origem fornecida. `app/holerite/views.py:1236`, `app/holerite/views.py:1338`, `app/holerite/views.py:1343`, `app/core/respostas.py:62`, `app/folha/views.py:115`, `app/templates/holerite/ver.html:56`

## Entradas, escritores e exportação

| Entrada da Folha | Resultado pela leitura da s6 |
|---|---|
| Sem parâmetros, parâmetro incompleto ou inválido sem empresa válida | A ida fica sem empresa e sem período. O Fechamento consulta `janela_atual`. A origem perde os três campos rejeitados, conserva os outros parâmetros e a reabertura segue pelo juiz. O clique JS sem toque conserva o `href` inicial. `app/folha/views.py:461`, `app/templates/folha/index.html:21`, `app/templates/folha/index.html:49`, `app/ponto/views.py:1128` |
| Par válido, com ou sem empresa válida | A ida e a volta preservam o par. Empresa inexistente ou fora do seletor vira vazia. O JS usa os valores atuais dos seletores quando há seleção. Sem JS, o link leva os valores renderizados pelo servidor. `app/folha/views.py:93`, `app/templates/folha/index.html:17`, `app/templates/folha/index.html:29`, `app/templates/folha/index.html:56` |
| Mudança de mês ou ano no navegador | O `change` marca escolha explícita. A ida e os filtros da volta passam a carregar o par exibido. Escolher e limpar empresa numa página aberta sem parâmetros restaura o link inicial se mês e ano ficaram intocados. A empresa que já veio na URL cai no bloqueio 1. `app/templates/folha/index.html:43`, `app/templates/folha/index.html:64`, `app/core/tests/test_setas_voltar_origem.py:173` |

- **`selecao_escolhida`** é escrita por `_selecao_competencia`, lida pela view para limpar a origem e pelo template para decidir o `href` e preencher o `data-*`. O JS lê esse valor e mantém sua própria variável, que também passa a representar um `change` de mês ou ano. **`origem_fechamento`** é escrita pela Folha a partir da URL do GET e pelo Retrato a partir de `qs_do_recorte`. Os consumidores são o link da Folha e a barra do Retrato. `app/folha/views.py:105`, `app/folha/views.py:461`, `app/templates/folha/index.html:17`, `app/templates/folha/index.html:43`, `app/folha/views_retrato.py:321`, `app/folha/views_retrato.py:343`, `app/templates/folha/_retrato_barra.html:93`
- **`contexto_volta`** é montado por `envelope_volta` e gravado na URL por `next_para`. A Folha também regrava `filtros` e o envelope no JS. `contexto_volta()` lê POST ou GET e adapta os nomes legados. `destino_volta()` valida e recompõe a volta. Fechamento e Detalhe o consomem pela tag `voltar`, o visualizador o chama na view e as setas de competência herdam o envelope. `app/core/templatetags/nav_extras.py:41`, `app/core/templatetags/nav_extras.py:60`, `app/core/templatetags/nav_extras.py:91`, `app/core/respostas.py:38`, `app/core/respostas.py:80`, `app/templates/folha/index.html:53`, `app/templates/ponto/fechamento.html:6`, `app/templates/ponto/fechamento.html:35`, `app/templates/colaboradores/detalhe.html:9`, `app/holerite/views.py:1343`
- **Empresa, mês e ano do TXT.** Folha e `tela_exportar_dominio` leem a mesma seleção inicial. O formulário principal da Folha posta os próprios seletores. Em Exportar, a prévia mostra o recorte do GET que a gerou e cria um formulário com esses mesmos valores em campos ocultos. O gerador lê o POST, aplica o portão e usa essa empresa e esse período no conteúdo, nome e registro do TXT. **Sim, uma prévia antiga ainda clicável pode postar o recorte anterior enquanto os seletores mostram outro.** Esse caminho já existia no diff fornecido. O seletor filtra empresas visíveis e o gerador busca a empresa pelo PK do POST. Exportação efetiva em produção [nao verificado]. `app/folha/views.py:87`, `app/folha/views.py:117`, `app/folha/views.py:129`, `app/folha/views.py:153`, `app/folha/views.py:254`, `app/folha/views.py:268`, `app/folha/views.py:283`, `app/folha/views.py:324`, `app/folha/views.py:375`, `app/folha/views.py:435`, `app/templates/folha/index.html:93`, `app/templates/folha/exportar.html:26`

## Entradas hostis e demais links

- O juiz recusa host externo, `//host`, `javascript:`, barras invertidas e controles no destino. URL absoluta do próprio host passa conforme o esquema da requisição. Nos `href` guardados em variável, `next_para` devolve texto comum e a interpolação aplica **um escape HTML**. Na tabela da Inteligência, `escape|escapejs` protege duas camadas distintas, o atributo HTML e a string JS. Prévia e Raio-X escapam explicitamente ao gerar HTML. A sonda da Inteligência verifica a volta com aspas, acento e `</script>` na query. `app/core/respostas.py:51`, `app/core/tests/test_destino_volta.py:16`, `app/core/templatetags/nav_extras.py:105`, `app/templates/folha/index.html:23`, `app/templates/core/_btn_pdf.html:35`, `app/templates/inteligencia/index.html:315`, `app/folha/views.py:389`, `app/folha/views.py:718`, `app/core/tests/test_setas_voltar_origem.py:234`
- **Repetidos:** no GET da Folha, `.get()` usa o último valor. O envelope também reduz chaves externas repetidas ao último valor, inclusive `destino`. Dentro da query de origem e de `filtros`, o juiz mantém listas e os filtros substituem os valores da mesma chave na origem. O JS usa `.set()` para empresa, mês e ano. As asserções da s6 que convertem `parse_qsl` em `dict` deixam passar uma duplicata se o último valor for o esperado. `app/folha/views.py:94`, `app/core/respostas.py:44`, `app/core/respostas.py:73`, `app/core/respostas.py:86`, `app/core/respostas.py:97`, `app/core/respostas.py:112`, `app/templates/folha/index.html:56`, `app/core/tests/test_setas_voltar_origem.py:110`
- O **Retrato** reaproveita a query do PDF e do Raio-X na página inteira e na barra OOB. As setas anterior e próxima do **Fechamento** preservam o envelope e trocam a competência da tela. **Prévia e Raio-X** passam os três campos do fragmento e pedem a origem da página pai ao mecanismo comum. Na **Inteligência**, o alerta recebe o endereço pronto e a tabela substitui somente o ID da rota já resolvida. O **Histórico** usa o include existente e escolhe Folha ou Exportar segundo a permissão. A busca inteira de **Holerite** leva a própria busca. Os fragmentos levam a URL do pai quando ela chega pelo `Referer`. `app/folha/views_retrato.py:321`, `app/folha/views_retrato.py:338`, `app/folha/views_retrato.py:351`, `app/templates/ponto/fechamento.html:35`, `app/folha/views.py:382`, `app/folha/views.py:713`, `app/templates/inteligencia/index.html:62`, `app/templates/inteligencia/index.html:315`, `app/folha/views.py:563`, `app/templates/holerite/_busca_resultado.html:7`, `app/templates/holerite/_celula_lista.html:11`

## Provas e classes de reprovação

| Teste novo da s6 | O que a asserção verifica | [nao verificado]
|---|---|
| Sem parâmetros | Segue o `href` em 25/09 e 25/12, exige `10/2026` e `01/2027` e verifica que a ida não manda seleção. O login ocorre dentro do relógio fixo. `app/core/tests/test_setas_voltar_origem.py:128` |
| Volta e reabre | Segue a seta, exige a URL limpa da Folha e confere novamente a competência de destino. É a prova contra transformar o mês civil em escolha na volta sem seleção. `app/core/tests/test_setas_voltar_origem.py:137` |
| Entradas válidas e inválidas | Compara ida, envelope e query da volta. O caso só com empresa consagra o período civil. Faltam empresa válida com apenas metade do período e empresa inválida junto de um par válido. `app/core/tests/test_setas_voltar_origem.py:148` |
| Clique no Chromium | Executa `change` e `click`, captura o `href` e compara os campos. A sonda cancela a navegação e o HTMX. Falta começar com empresa pré-selecionada, limpá-la e seguir o link até conferir a competência. `app/core/tests/test_setas_voltar_origem.py:173`, `app/core/tests/test_setas_voltar_origem.py:189` |

O x_9 registra 3.440 testes verdes na candidata e 11 mutantes mortos. Os nomes das falhas são compatíveis com as asserções de ida civil, envelope, validação do par e ramos do JS. Os patches dos mutantes, o traceback de cada falha, a causa exata de `m11_js_null`, a execução direta na main e a ligação dos resultados ao hash solicitado estão [nao verificado]. A verificação foi estática, em cópia sem metadados Git acessíveis. A identidade Git e o comportamento em produção ficam [nao verificado]. [nao verificado]

Os mutantes faltantes mais importantes são **manter a seleção ligada depois de limpar uma empresa vinda da URL** e **aceitar como retorno do visualizador uma página interna negada ao papel**. Para os selos, faltam duplicar um campo mantendo o valor esperado por último, retirar só a origem do Retrato inteiro e trocar a abertura do PDF da célula real para `_blank`. O selo de includes tem controle com literal ausente. O O48 e o smoke verificam rota e presença da âncora, e o teste de ida e volta do Retrato verifica o recorte. `app/core/tests/test_setas_voltar_origem.py:48`, `app/core/tests/test_setas_voltar_origem.py:110`, `app/core/tests/test_setas_voltar_origem.py:173`, `app/core/tests/test_setas_voltar_origem.py:333`, `app/folha/tests/test_volta_do_fechamento.py:158`, `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:344`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:383`, `app/holerite/tests/test_selo_ha_download_attachment.py:144`

O juiz de destino continua único. A derivação paralela está na escrita do envelope pelo JS, e o campo com dois sentidos é `selecao_escolhida`, que mistura empresa válida com período válido e acaba tratando ambos como período escolhido. O relógio tem uma leitura por GET no helper de contexto HTTP, que ainda lê `now()` internamente. A regressão de L2 e do calendário está em promover esse mês civil a período efetivo no bloqueio 1. O registro em `juizes.py` apenas muda a âncora do pendente. O Retrato reutiliza o filtro existente, conforme L6, e os links de PDF alterados usam o partial comum de L9. As violações de L4 aparecem no bloqueio 2 e nos atalhos legados em fila. `app/core/juizes.py:757`, `app/core/juizes.py:764`, `app/core/juizes.py:837`, `app/folha/views.py:87`, `app/templates/folha/index.html:43`, `app/templates/folha/index.html:53`, `app/folha/views_retrato.py:321`, `app/docs/PLANO-PADROES.md:97`, `app/docs/LEIS.md:77`, `app/docs/LEIS-UI.md:23`, `app/docs/LEIS-UI.md:39`, `app/docs/LEIS-UI.md:68`, `app/docs/LEIS-UI.md:95`

## FILA

1. **Pai sem `Referer`.** Prévia e Raio-X caem na Folha com seleção. Busca parcial e célula caem na lista DP sem a query do pai. A Prévia testa e espera a queda mesmo com `HX-Current-URL`. Ausência do cabeçalho no uso real [nao verificado]. `app/core/respostas.py:82`, `app/folha/tests/test_volta_do_fechamento.py:180`, `app/folha/tests/test_volta_do_fechamento.py:191`, `app/templates/holerite/_busca_resultado.html:9`, `app/templates/holerite/_celula_lista.html:11`
2. **Escrita local do envelope.** O JS da Folha passou a reempacotar os filtros em paralelo com a tag. A substituição de ID na Inteligência reutiliza a rota e o envelope renderizados pelo servidor. `app/templates/folha/index.html:53`, `app/core/templatetags/nav_extras.py:60`, `app/templates/inteligencia/index.html:315`
3. **Filtrar no Fechamento.** O GET do formulário continua descartando a origem. As setas anterior e próxima preservam o envelope. `app/templates/ponto/fechamento.html:35`, `app/templates/ponto/fechamento.html:48`
4. **Exportação legada.** Prévia anterior clicável, padrão civil ao escolher empresa na tela e **Gerar TXT** visível a quem só consulta. Falta a prova do seletor restaurado até o POST. `app/folha/views.py:123`, `app/folha/views.py:435`, `app/core/juizes.py:837`, `app/templates/folha/index.html:137`, `app/folha/tests/test_volta_do_fechamento.py:203`
5. **Atalhos legados de Exportar.** Fechamento oferece Exportar a quem só tem `ver_folha`. Exportar volta para Rubricas e o link de entrada do Histórico segue fora de `content`. `app/templates/ponto/fechamento.html:86`, `app/folha/views.py:115`, `app/templates/folha/exportar.html:6`, `app/templates/folha/exportar.html:58`
6. **Inteligência.** As células continuam interpoladas em `innerHTML`, o modal e o PDF usam `hoje` como fim do período e o Detalhe continua exigindo `ver_cadastro` separadamente da permissão da Inteligência. `app/templates/inteligencia/index.html:255`, `app/templates/inteligencia/index.html:313`, `app/inteligencia/views.py:28`, `app/inteligencia/views.py:45`, `app/colaboradores/views.py:502`
7. **Estado e apresentação de Holerite.** A volta à matriz restaura a URL, enquanto busca digitada, filtros locais e drawer aberto ficam no fragmento. Meus mantém o botão próprio com emoji e a Folha mantém o emoji do Raio-X, casos legados de L9/L10. O teste da casca app envia o contexto manualmente. O clique em aparelho fica [nao verificado]. `app/templates/holerite/matriz_dp.html:28`, `app/holerite/views.py:428`, `app/templates/holerite/meus.html:22`, `app/templates/folha/index.html:24`, `app/core/tests/test_setas_voltar_origem.py:351`, `app/docs/LEIS-UI.md:95`, `app/docs/LEIS-UI.md:120`
8. **Alcance dos selos antigos.** O O48 pode deixar passar um atalho extra com outro rótulo fora da barra. O selo `_blank` varre Meus e a lista legada, enquanto a rota DP serve a matriz. O teste da lista legada renderiza o template à mão e o da célula verifica a volta, sem conferir o `target`. `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:93`, `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:210`, `app/holerite/tests/test_selo_ha_download_attachment.py:144`, `app/holerite/views.py:95`, `app/core/tests/test_setas_voltar_origem.py:299`

## 17/12 10:00 · sessao 014e1362d3ae · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | proximo: excluir a condição do ternário da coleta e completar o RED | onde: app/folha/tests/test_retrato_folha_quadros.py:244

1. **Bloqueia — um dicionário usado só na condição pode virar causa.** `_colher` visita as duas pontas do ternário, mas o `ast.walk` também chega à condição e aplica ali a regra geral de dicionário. Por leitura estática, `causa = 'resultado' if {'causa': 'so_condicao'} else 'resultado'` colhe também `so_condicao`. O contrato exclui o teste da condição, e o teste novo usa apenas uma string solta na condição, caso que já funciona. `x_2_brief.txt:18`, `app/folha/tests/test_retrato_folha_quadros.py:231–250`, `app/folha/tests/test_retrato_folha_quadros.py:326–328`.
2. **Bloqueia — entrega RED incompleta.** O contrato pede o mutante sem a forma de atribuição e os patches unificados com três linhas de contexto. O recorte traz `m2_perde_a_anotada`, que demonstra a perda da anotada. A execução sem a atribuição simples e os quatro patches exigidos ficam [nao verificado]. Por leitura estática, retirar o tratamento da atribuição simples faria o teste de `nova_simples` falhar. `x_2_brief.txt:26–32`, `x_9_red.txt:4–6`, `app/folha/tests/test_retrato_folha_quadros.py:251–260`, `app/folha/tests/test_retrato_folha_quadros.py:315–316`.

### 1. O que a varredura colhe hoje

**Colhe as 16 causas distintas de `app/folha/causas.py`.** As cinco atribuições com literal e as duas pontas do ternário do parcial repetem valores do legado. Por isso, a igualdade com o mapa, sozinha, passa mesmo com a perda da forma de atribuição. `app/folha/causas.py:13–19`, `app/folha/causas.py:70–115`, `app/folha/causas.py:148–162`, `app/folha/retrato_folha.py:267–291`, `app/folha/tests/test_retrato_folha_quadros.py:346–355`.

| Forma | Sítios em `app/folha/causas.py` |
|---|---|
| Dicionário literal com valor de texto | `app/folha/causas.py:33` `indeterminado`; `app/folha/causas.py:36` `sem_furo`. |
| Keyword com valor de texto no legado | `app/folha/causas.py:70` `sem_previsao_escala`; `:73` `sem_escala`; `:85` `orfa_isolada`; `:89` `indeterminado`; `:95` `realizado_zero`; `:98` `sem_furo`; `:102` `adesao_zero`; `:105` `escala_fase_nao_declarada`; `:112` `dias_trocados`; `:115` `falta_real`. |
| Valores do literal `DA_REGUA` | `app/folha/causas.py:14` `escala_sem_folga_definida`; `:15` `escala_fase_deslocada`; `:16` `escala_horario_errado`; `:17` `escala_ciclo_errado`; `:18` `escala_intervalo_errado`; `:19` `escala_template_degenerado`. |
| Atribuição local com ternário | `app/folha/causas.py:148` `sem_previsao_escala` e `sem_escala`. |
| Atribuição local com literal | `app/folha/causas.py:152` `escala_fase_nao_declarada`; `:154` `indeterminado`; `:156` `orfa_isolada`; `:160` `sem_furo`; `:162` `indeterminado`. |
| Repasses | `app/folha/causas.py:79` keyword com `DA_REGUA[cls]`; `:150` atribuição com `DA_REGUA[cls]`; `:183` dicionário com o nome `causa`. |

Ficam fora da coleta a docstring, os textos de evidência e a comparação de `causa` em `:171`. A atribuição anotada é coberta pela varredura e exercitada com fonte sintética. **Fila 1:** se a fonte passar a produzir causa por atributo, desempacotamento de tupla, escrita em chave ou mutação de `DA_REGUA`, o filtro de alvos pode deixar a escrita passar em silêncio. Nenhuma dessas formas produz causa no arquivo atual. `app/folha/causas.py:28–37`, `app/folha/causas.py:58–116`, `app/folha/causas.py:119–183`, `app/folha/tests/test_retrato_folha_quadros.py:244–260`, `app/folha/tests/test_retrato_folha_quadros.py:318–320`.

### 2. As duas isenções

**Nenhuma esconde uma causa hoje.** O `causa` devolvido em `:183` vem dos ramos de `:148–162`. Os dois `DA_REGUA[cls]` têm guarda de pertinência ao mapa e repassam os seis valores colhidos em `:14–19`. `app/folha/causas.py:14–19`, `app/folha/causas.py:77–80`, `app/folha/causas.py:148–162`, `app/folha/causas.py:182–183`.

### 3. Quem mais escreve ou lê

- O fechamento atribui a `causa_espelho` o resultado do classificador ou `None` em caso de exceção. Persiste pelo `save()` ou pelo `update()`. A lista repassa o JSON na chave `'causa'`, e o template lê `r.causa.causa`. São portas de persistência e apresentação do resultado que o selo já cobra na origem. `app/ponto/services/fechamento.py:1323–1328`, `app/ponto/services/fechamento.py:1370`, `app/ponto/services/fechamento.py:1413`, `app/ponto/services/fechamento_lista.py:126`, `app/templates/ponto/_fech_linha.html:29–31`.
- O retrato desempacota `(colaborador_id, causa_espelho)`, lê a chave com `.get('causa')`, escreve no mapa por colaborador e passa o valor a `_tipo_cru`, que consulta `TIPO_POR_CAUSA`. O selo deve ver os valores na origem e cobrar sua correspondência nesse mapa. `app/folha/retrato_folha.py:1171–1174`, `app/folha/retrato_folha.py:1254`, `app/folha/retrato_folha.py:425–427`, `app/folha/tests/test_retrato_folha_quadros.py:346–355`.
- A tupla do diagnóstico de previsto cego, a chave `'causa'` do chamado de régua degenerada e a tupla de faltas do dia carregam outros diagnósticos. Ficam fora do selo do classificador de espelho. `app/escala/services/previsto_cego.py:114`, `app/escala/services/previsto_cego.py:236–253`, `app/escala/regua_defesa.py:68–76`, `app/ponto/services/faltas_de_hoje.py:67–70`, `app/folha/retrato_folha.py:182–184`.

### 4. O que os testes demonstram [nao verificado]

O recorte registra **117 verdes na candidata**. `m1` derruba o teste da segunda ponta, `m2` derruba a coleta da anotada e o subcaso de erro da anotada, `m3` derruba os quatro subcasos que exigem `linha 2: Call`, e `m4` derruba o selo fonte → mapa. As falhas nomeadas correspondem às regras esperadas. `x_9_red.txt:1–13`, `app/folha/tests/test_retrato_folha_quadros.py:318–335`, `app/folha/tests/test_retrato_folha_quadros.py:346–351`.

O teste da condição também passa em `m1`, pois as duas pontas têm o mesmo valor, e passa com o furo da condição estruturada descrito acima. O teste da segunda ponta cobre a primeira perda. A segunda fica sem teste. Reexecução local e identidade da cópia pelo hash [nao verificado]. `x_9_red.txt:2–3`, `app/folha/tests/test_retrato_folha_quadros.py:244–250`, `app/folha/tests/test_retrato_folha_quadros.py:322–328`.

## 17/12 09:58 · sessao bbc8b532818b · PREVISTO-ZERADO-SEM-GUARDA · leitura · origem=Code

RESUMO: inteiro | fatias 1 | proximo: conferir o desenho limitado aos escritores e abrir os REDs pelas portas reais | onde: app/docs/BACKLOG.md:1530

## 1. Tamanho da próxima volta

- **MENOS-E-MAIS-1112-1615** manda resolver erro de cadastro na origem, com validação e aviso simples, e exige corte com custo escrito para mecanismo novo de casuísmo. Aqui, editar um vínculo válido já é suficiente para atingir um mensal de competência anterior. A origem da falha é a autorização da escrita no mensal. O menor desenho admissível reaproveita a trava de entrega, o K6 e o calendário da casa, nas bordas que podem chegar a essa escrita. `CLAUDE.md:175` `app/docs/BACKLOG.md:2933` `app/docs/BACKLOG.md:1530` `app/ponto/services/fechamento.py:1960` `app/folha/export.py:599` `app/docs/CORTES.md:434`
- **ENTRADA-DE-OBRA-1112-1620** vale para abrir obra nova. Pergunta se o sistema já faz, quantos colaboradores e dias afeta e se cabe validação ou aviso na origem. Abaixo de dez colaboradores, sem dinheiro errado já exportado, a saída prevista é cadastro ou lista ao DP. Esta obra já está aberta por escrita indevida no gravado de dois mensais da 09. O número de dias afetados e dinheiro exportado errado estão [nao verificado]. Os dois casos registrados delimitam o dano conhecido. `CLAUDE.md:233` `app/docs/BACKLOG.md:2934` `app/docs/BACKLOG.md:1530`
- **PRINCÍPIO 7b e PRONTO.** O caminho decide o rito de mão única. O achado decide o bloqueio. Bloqueiam dinheiro errado, alteração indevida de exportada, corrupção ou mistura silenciosa, falta de volta, regressão da candidata, bug provado no caminho e entrega obrigatória ou PRONTO faltante. A prova vem de porta de produção ou dado real. Caso apenas em memória vai para saldo quando se demonstra ausência de produtor pertinente. Dúvida bloqueia. Fora do marco segue ao ESMERIL, Cadastro e Batida vão à lista do admin e só saldo elegível de Estrutura vira fatia da mesma obra, com nome canônico e `k/N`. O PRONTO aqui exige **só REGEN escrevendo `FechamentoMensal` guardado, com RED e mutante, e hash da 09 estável após editar vínculo**. `CLAUDE.md:158` `CLAUDE.md:162` `CLAUDE.md:165` `CLAUDE.md:168` `app/docs/BACKLOG.md:3337` `app/docs/BACKLOG.md:1530`

Se a solução curta deixa um escritor genérico alcançar uma guardada, **vence o portão do PRONTO**, porque o próprio PRINCÍPIO manda sobre as regras abaixo e trata o PRONTO faltante como bloqueio. MENOS-E-MAIS limita a implementação. A ENTRADA controla a abertura de outra obra. A L-113 prevalece fora do cadastro de guarda. Dentro do cadastro, o K6 decide pela tripla empresa, mês e ano, e o último TXT revogado sem substituta libera a tripla. `CLAUDE.md:158` `CLAUDE.md:164` `CLAUDE.md:175` `CLAUDE.md:233` `app/docs/LEIS.md:160` `app/docs/LEIS.md:161` `app/docs/CORTES.md:434` `app/ponto/services/fechamento.py:1867` `app/folha/export.py:700`

## 2. Ordens que sobram na variante local

A variante do anexo é hipotética. Restaurar o pré-veto da frota preserva B1 **na ordem em que o pré-veto já viu A guardada**. Usar o mesmo corte da instância no agrupamento e na delegação preserva outubro em B2 na ordem do laudo. Manter a seleção por colaborador e competência evita a perda da c10 na transferência livre → livre com corte igual. Nenhuma dessas três propriedades torna a leitura de K6 e o `UPDATE` um ato indivisível. `x_3_diff_c11.patch:23` `x_3_diff_c11.patch:103` `app/ponto/services/fechamento.py:1923` `app/ponto/services/fechamento.py:2026` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:346`

| Ordem restante | Main e porta real | Gravado e ocorrência |
|---|---|---|
| **K6 vê A livre → TXT de A confirma → invalidador escreve.** Na frota, o pré-veto também precisa ter visto A livre. | **Já existia na main.** Os dois escritores diretos gravavam sem consultar guarda. Na frota da main, havia a janela do pré-veto até a escrita. Para o previsto, o POST de `vincular_folga` ou de remoção da escala chega ao `post_save`. Para o derivado, a aprovação de justificativa inclusive sem saída informada chega ao escritor. Do outro lado entram `gerar_dominio_txt` e o comando `regerar_txt_dominio --aplicar`, quando efetivamente registra o TXT. A regeneração da frota sem cobrança viva também oferece caminho de código para testar a janela, com dias realmente tocados. `x_3_diff_c11.patch:23` `x_3_diff_c11.patch:70` `x_3_diff_c11.patch:103` `app/colaboradores/views.py:220` `app/escala/views.py:270` `app/escala/signals.py:147` `app/ponto/services/justificativa.py:232` `app/folha/views.py:135` `app/folha/views.py:266` `app/folha/management/commands/regerar_txt_dominio.py:64` `app/folha/management/commands/regerar_txt_dominio.py:123` `app/ponto/portas/celula.py:268` | Previsto vira `NULL` e o derivado fica como estava, ou o derivado vira `NULL` e o previsto fica como estava. Os dois escritores avançam o toque. Se ambos gravam, caem os dois carimbos e fica o toque do último `UPDATE`. O registro de 04/12 prova o dano do **previsto** em col612 e col935. Confirmação de TXT entre consulta e escrita, ocorrência pelo derivado e timestamp relativo ao TXT estão [nao verificado]. `app/ponto/services/fechamento.py:1970` `app/ponto/services/fechamento.py:1975` `app/ponto/services/fechamento.py:2031` `app/ponto/services/fechamento.py:2039` `app/docs/BACKLOG.md:1530` |
| **K6 consulta A → transferência para B já guardada confirma → invalidador escreve.** Com A livre, não há exclusão. Com A guardada, a exclusão dinâmica cobre A e pode deixar passar a linha agora em B. O pré-veto da frota cobre o ramo em que ele próprio já viu A guardada. | **A escrita direta equivalente já existia na main.** A porta de troca é o POST `transferir_posto`, que grava empresa e histórico no mesmo ato. `editar_colaborador` também muda a FK. Para o previsto, `vincular_folga` grava o vínculo e dispara o sinal sem tomar a trava de Colaborador nessa borda. Para o derivado, o caminho a provar é a delegação da frota, pelo wizard ou pelo Limbo, sem cobrança viva que já tenha travado Colaborador. Aprovação direta de justificativa toma Colaborador antes de invalidar. A transferência **naquela** janela da justificativa fica [nao verificado]; o teste c11 contorna a porta de transferência e usa destino livre. `x_3_diff_c11.patch:103` `app/ponto/services/fechamento.py:1968` `app/ponto/services/fechamento.py:2034` `app/colaboradores/views.py:1419` `app/colaboradores/views.py:1478` `app/colaboradores/views.py:1501` `app/colaboradores/services/vinculo.py:448` `app/escala/views_wizard.py:98` `app/chamados/views.py:433` `app/ponto/portas/celula.py:268` `app/ponto/services/justificativa.py:155` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:319` | A linha é identificada por colaborador e competência. O carimbo cai e o toque muda na linha cujo colaborador agora pertence a B. O hash por empresa também muda de composição quando o colaborador troca de empresa, então a prova precisa comparar os campos da mesma linha e hashes com a mesma composição. Ocorrência dessa ordem em produção [nao verificado]. `app/ponto/models.py:489` `app/ponto/services/fechamento.py:1975` `app/ponto/services/fechamento.py:2026` `app/ponto/services/fechamento.py:2039` `app/ponto/management/commands/lavrar_dias_pagos.py:68` `app/ponto/management/commands/lavrar_dias_pagos.py:73` |

**Efeito e volta.** Os invalidadores escrevem carimbos. O `previsto_em` nulo pode trocar o snapshot pela grade ao vivo, o `derivado_em` nulo põe a linha no recorte das vencidas e o toque pode marcar um retrato como desatualizado. O hash de `lavrar_dias_pagos` inclui previsto, derivado e status e exclui o toque. A REGEN nominal tem volta documentada para o previsto dos dois casos da 09, com hash `074370a06688` registrado. Essa porta grava previsto e um novo toque. Volta exata do derivado, do toque anterior ou de outra linha guardada [nao verificado]. `app/folha/export.py:1176` `app/ponto/services/fechamento.py:2080` `app/folha/retrato_folha.py:1425` `app/ponto/management/commands/lavrar_dias_pagos.py:68` `app/docs/BACKLOG.md:1531` `app/ponto/services/fechamento.py:1625` `app/ponto/services/fechamento.py:1642`

O anexo reporta 604 de 607 protegidos, três livres, duas candidatas a previsto e zero a derivado. A sonda primária, a ocorrência das corridas, o efeito em dinheiro ou no conteúdo de TXT e a latência em produção ficam [nao verificado]. A prova dessa volta precisa vir dos REDs pelas portas reais. `CLAUDE.md:165` `app/docs/LEIS.md:159`

## 3. Pouso [nao verificado]

**Um pouso para o PRONTO inteiro.** A variante local deixaria as duas ordens acima e ainda permitiria escrita de estado pelas aprovações e reaberturas, inclusive o carimbo do POST de TXT na reentrega. Aprovação em lote e reabertura individual ou em lote podem preservar os três carimbos e ainda alterar o mensal. A exclusividade da REGEN abrange essa escrita. O impedimento é `CLAUDE.md:162–170`, aplicado ao PRONTO de `app/docs/BACKLOG.md:1530`. `app/ponto/services/fechamento.py:1590` `app/ponto/services/fechamento.py:1611` `app/ponto/services/fechamento.py:1755` `app/folha/views.py:215`

O saldo a registrar é a medição da espera em produção, com **Ponto/Folha**, e as inversões de trava demonstradas fora das bordas alcançadas pelo mensal, com **Estrutura/Escala**. Nas bordas desta obra, ciclo, salto por contenção e escritor que escapa à guarda continuam no portão. Qualquer reparo do gravado ou exceção ao veto fica com **Ronald**, pela autorização literal da PARADA 2. `CLAUDE.md:162` `CLAUDE.md:168` `CLAUDE.md:189` `app/folha/export.py:599` `app/colaboradores/services/vinculo.py:840` `app/ponto/portas/celula.py:268` `app/escala/views_plano_folgas.py:119`

## 4. Brief da próxima volta

### CENSO FECHADO

| Superfície | Escritores e leitores na cópia |
|---|---|
| `previsto_em` | **Escrevem** os dois ramos do recálculo, `invalidar_previsto`, a REGEN nominal e a restauração genérica quando recebe o campo. **Leem** a seleção do invalidador, a prontidão usada pela lista e pelo simulador e a conferência da REGEN. `app/ponto/services/fechamento.py:1332` `app/ponto/services/fechamento.py:1345` `app/ponto/services/fechamento.py:1370` `app/ponto/services/fechamento.py:1414` `app/ponto/services/fechamento.py:1642` `app/ponto/services/fechamento.py:1672` `app/ponto/services/fechamento.py:1960` `app/ponto/services/fechamento.py:1975` `app/folha/export.py:1176` `app/ponto/services/fechamento_lista.py:89` `app/folha/management/commands/simular_folha.py:87` `app/ponto/portas/regen_exportada.py:158` |
| `derivado_em` | **Escrevem** o recálculo, `invalidar_fechamento` e a restauração genérica, que o zera por padrão. **Leem** a seleção do invalidador, a lista e o contador das vencidas e o teto da ausência sem fim. `app/ponto/services/fechamento.py:1369` `app/ponto/services/fechamento.py:1415` `app/ponto/services/fechamento.py:1685` `app/ponto/services/fechamento.py:2027` `app/ponto/services/fechamento.py:2039` `app/ponto/services/fechamento.py:2080` `app/ponto/services/fechamento.py:2105` `app/ponto/management/commands/projecoes_vencidas.py:64` `app/ponto/services/ausencia.py:185` |
| `atualizado_em` e provas | **Escrevem** criação e `save()` completo via `auto_now`, recálculo explícito, aprovação individual, REGEN, restauração, reabertura de período e os dois invalidadores. **Leem** retrato e REGEN. Foto E4B e snapshot da REGEN registram os três. Os hashes de valores da REGEN e de `carimbo_gravado` excluem os três. `app/ponto/models.py:483` `app/ponto/services/fechamento.py:1171` `app/ponto/services/fechamento.py:1370` `app/ponto/services/fechamento.py:1387` `app/ponto/services/fechamento.py:1607` `app/ponto/services/fechamento.py:1642` `app/ponto/services/fechamento.py:1696` `app/ponto/services/fechamento.py:1758` `app/ponto/services/fechamento.py:1975` `app/ponto/services/fechamento.py:2039` `app/folha/retrato_folha.py:1425` `app/chamados/services/foto_e4b.py:301` `app/ponto/portas/regen_exportada.py:37` `app/ponto/portas/regen_exportada.py:166` `app/ponto/portas/regen_exportada.py:173` `app/ponto/management/commands/carimbo_gravado.py:29` |
| Estado, nascimento e exclusão | **Escrevem** `aprovar`, `aprovar_lote`, `reabrir`, `reabrir_lote`, `reabrir_periodo` e o recálculo que cria o mensal. **Chamam** os cinco POSTs de Ponto e `gerar_dominio_txt`. A restauração genérica já recusa chave cadastrada. A exclusão explícita exige banco de ensaio, e a FK do mensal protege contra exclusão do colaborador. O selo de folha identifica a porta de escrita do modelo. `app/ponto/services/fechamento.py:1165` `app/ponto/services/fechamento.py:1590` `app/ponto/services/fechamento.py:1602` `app/ponto/services/fechamento.py:1611` `app/ponto/services/fechamento.py:1616` `app/ponto/services/fechamento.py:1675` `app/ponto/services/fechamento.py:1738` `app/ponto/services/fechamento.py:2146` `app/ponto/models.py:409` `app/ponto/views.py:1281` `app/ponto/views.py:1407` `app/ponto/views.py:1458` `app/ponto/views.py:1485` `app/ponto/views.py:1544` `app/folha/views.py:221` `app/folha/tests/test_chokepoint_folha_gate.py:72` |
| Vigência, empresa e corte | **Vigência** é escrita pelo POST e pelo `--aplicar`, que também revoga o anterior quando substitui. K6 lê o último por `(gerado_em, pk)` e a revogação. Recálculo, mensal, REGEN e Plano consomem a guarda. A célula usa K9. **FK** é escrita intencionalmente por editar e transferir. `vincular_posto`, desligamento e reativação também levam a FK carregada pelo `save()` inteiro. **Corte** é escrito pelo formulário de Empresa e é editável no Django Admin. O calendário oficial lê a Empresa. `app/folha/views.py:266` `app/folha/management/commands/regerar_txt_dominio.py:123` `app/folha/export.py:676` `app/folha/export.py:700` `app/core/juizes.py:352` `app/core/juizes.py:362` `app/escala/folgas.py:830` `app/colaboradores/views.py:365` `app/colaboradores/views.py:564` `app/colaboradores/views.py:1419` `app/colaboradores/views.py:1503` `app/colaboradores/services/colaborador.py:152` `app/colaboradores/services/colaborador.py:184` `app/colaboradores/services/desligamento.py:171` `app/colaboradores/services/desligamento.py:285` `app/colaboradores/admin.py:8` `app/colaboradores/admin.py:19` `app/ponto/janelas.py:48` |

**Bordas do patch.**

- **Previsto** tem um chamador, o sinal. As oito operações que chegam a ele por `save()` ou `create()` são `executar_vinculo` e seu auxiliar de cópia de folga, `trocar_calendario_de_folga`, `encerrar_vinculo`, `marcar_trabalha_em_feriado`, `criar_trecho_retroativo`, `corrigir_vinculo_retroativo`, `ajustar_vinculo_pelo_sistema` e `desfazer_ajuste_do_sistema` no ramo que cria. Cobrir seus chamadores compostos antes da primeira trava. `fechar_vigencia` por `update()` é controle sem sinal. `app/escala/signals.py:137` `app/colaboradores/services/vinculo.py:152` `app/colaboradores/services/vinculo.py:285` `app/colaboradores/services/vinculo.py:448` `app/colaboradores/services/vinculo.py:639` `app/colaboradores/services/vinculo.py:824` `app/colaboradores/services/vinculo.py:867` `app/colaboradores/services/vinculo.py:972` `app/colaboradores/services/vinculo.py:982` `app/colaboradores/services/vinculo.py:1110` `app/colaboradores/services/vinculo.py:1127`
- **Derivado** tem cinco chamadas, contando a delegação. São `_acordar_projecao`, aprovação individual e materialização de saída de justificativa, lote de justificativas e frota. O Resolver chega pela materialização. Ausência alcança criação, edição, mudança/decisão de estado, espelhamento, limpeza e rejeição das férias e `rederivar_fim`. O apagador de ensaio também chama o acordador. `app/ponto/services/ausencia.py:233` `app/ponto/services/ausencia.py:704` `app/ponto/services/ausencia.py:781` `app/ponto/services/ausencia.py:1137` `app/ponto/services/ausencia.py:1285` `app/ponto/services/ausencia.py:1561` `app/ponto/services/ausencia.py:1588` `app/ponto/services/ausencia.py:1648` `app/ponto/services/ausencia.py:1693` `app/ponto/services/ausencia.py:1924` `app/ponto/services/ausencia.py:1941` `app/ferias/services.py:636` `app/ponto/services/veredito_celula.py:345` `app/ponto/services/justificativa.py:242` `app/ponto/services/justificativa.py:571` `app/ponto/views.py:1884` `app/ponto/portas/celula.py:134`
- **Frota** tem três entradas de escrita: propagação corrente, propagação futura com invalidação habilitada e callback pós-commit. Wizard e Limbo passam por `salvar_tipo`. A sonda chama em leitura. `salvar_tipo_no_admin` usa a propagação futura com o valor padrão de invalidação desligado. `app/escala/services/cadastro_tipo.py:143` `app/escala/services/cadastro_tipo.py:325` `app/escala/services/cadastro_tipo.py:330` `app/escala/services/cadastro_tipo.py:353` `app/escala/services/cadastro_tipo.py:370` `app/escala/services/cadastro_tipo.py:382` `app/chamados/services/limbo_folgas.py:92` `app/ponto/portas/celula.py:602` `app/scripts/medir_custo_frota_razao.py:55`

### Decisões

1. **Aplicar D só às bordas do censo.** Em transação, adquirir Empresas por PK e depois Colaboradores por PK, antes dos demais donos. Reusar `travar_entrega`, `exigir_entrega_travada` e a releitura sob trava. Confirmar conjunto, FK e corte antes da primeira escrita. Mudou durante a aquisição, refazer na borda. Lotes que hoje têm um atomic por item conservam essa unidade. Wizard/Limbo adquirem o conjunto do ato antes da edição do template. Callback abre ato novo e relê os donos. Ausência, Férias e Resolver com dono já travado exigem corrigir a borda externa. `app/folha/export.py:599` `app/folha/export.py:650` `app/chamados/services/trava_do_colaborador.py:87` `app/escala/views_plano_folgas.py:115` `app/escala/services/cadastro_tipo.py:142` `app/ponto/views.py:1867` `app/ponto/services/ausencia.py:75` `app/ferias/services.py:636` `app/ponto/services/veredito_celula.py:200`
2. **Estabilizar a autoridade de cadastro.** Edição e transferência intencionais travam origem e destino e conferem a FK vigente pela porta de Colaborador. Nos saves de posto, situação e reativação que carregam a empresa sem intenção de mudá-la, preservar a FK vigente sob a trava existente. Na escrita do corte, conferir a mesma disciplina em `form_empresa` → `atualizar_empresa` e no `EmpresaAdmin`. `app/colaboradores/views.py:365` `app/colaboradores/views.py:564` `app/colaboradores/views.py:1448` `app/colaboradores/views.py:1501` `app/colaboradores/services/colaborador.py:72` `app/colaboradores/services/colaborador.py:152` `app/colaboradores/services/colaborador.py:184` `app/colaboradores/services/estrutura.py:18` `app/colaboradores/admin.py:8`
3. **Guardar a escrita em Ponto.** `invalidar_previsto` cobre todas as competências cadastradas alcançáveis pelo colaborador, inclusive antigas. `invalidar_fechamento` usa a Empresa já estabilizada para o recorte e para o K6. Repor em `invalidar_mensal_da_frota` o agrupamento e pré-veto da main, com a mesma Empresa no escritor. Consultar K6 depois da espera. Adquirir a trava antes de depender da existência de um mensal. Preservar buracos do intervalo, paridade da sonda no mesmo estado e savepoints. Para falha no derivado, usar o contrato da main de aviso e encerramento na primeira falha. `app/ponto/services/fechamento.py:1084` `app/ponto/services/fechamento.py:1165` `app/ponto/services/fechamento.py:1923` `app/ponto/services/fechamento.py:1960` `app/ponto/services/fechamento.py:2006` `app/ponto/services/fechamento.py:2035` `x_3_diff_c11.patch:23` `x_3_diff_c11.patch:124`
4. **Fechar as cinco operações administrativas e o sexto chamador.** Aplicar o veto sob trava em `aprovar`, `aprovar_lote`, `reabrir`, `reabrir_lote` e `reabrir_periodo`. Individual guardada recebe recusa. Lote misto devolve gravadas e puladas reais, com trilha e mensagem correspondentes. Aprovação parcial mantém a condição que impede trancar o período. Reabertura guardada recusa antes de salvar `PeriodoFechado`. No POST de TXT, a primeira entrega livre pode carimbar, a reentrega guardada conserva a linha e segue pela porta de TXT. REGEN nominal continua com validação, snapshot e trilha próprios. `app/ponto/services

[truncado em 20000 de 26312 caracteres]

## 17/12 09:47 · sessao c894c9143ea4 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda no shell Django do modelo | onde: app/docs/BACKLOG.md:2605

```python
import sys
sys.dont_write_bytecode = True

import json
import logging
from collections import defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import timedelta
from multiprocessing import get_context

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import get_public_schema_name, get_tenant_model, schema_context

LIMITE_S = 120
PROCESSOS = get_context("fork")


class Medida:
    def __init__(self):
        self.casos = 0
        self.registros = set()
        self.pessoas = set()
        self.dias = set()
        self.pessoa_dias = set()
        self.operadores = set()

    def somar(self, registro, pessoa, dia, operador=None):
        self.casos += 1
        self.registros.add(registro)
        self.pessoas.add(pessoa)
        if dia is not None:
            self.dias.add(dia)
            self.pessoa_dias.add((pessoa, dia))
        if operador is not None:
            self.operadores.add(operador)

    def totais(self):
        return {
            "casos": self.casos,
            "registros_distintos": len(self.registros),
            "pessoas_distintas": len(self.pessoas),
            "dias_distintos": len(self.dias),
            "pessoa_dias": len(self.pessoa_dias),
            "operadores_distintos": len(self.operadores),
        }


def totais(tabela):
    return {chave: medida.totais() for chave, medida in tabela.items()}


def tabela_com(*chaves):
    return {chave: Medida() for chave in chaves}


def competencia_aberta(colaborador, dia, hoje, janelas):
    from ponto.janelas import janela_atual
    from ponto.services.fechamento import competencia_trancada

    empresa = colaborador.empresa
    if empresa.pk not in janelas:
        ini, fim = janela_atual(hoje, empresa)
        aberta = not competencia_trancada(empresa.pk, fim.month, fim.year)
        janelas[empresa.pk] = ini, aberta
    ini, aberta = janelas[empresa.pk]
    return aberta and ini <= dia <= hoje


def bloco_a(agora):
    from chamados.juizes import (
        MARCO_DA_PERGUNTA,
        _dia_de_turno_da_pergunta,
        instantes_dos_marcos_para_texto,
        pergunta_viva,
    )
    from chamados.models import PerguntaDisputa
    from escala.servico_jornada import turno_cruza_meia_noite
    from ponto.juiz_batida import _time

    hoje = timezone.localdate(agora)
    janelas = {}
    r = tabela_com(
        "saidas_vivas_na_janela", "sem_pontas_aferiveis", "universo_24h",
        "dia_da_celula_divergente", "texto_D", "texto_D1",
        "texto_com_as_duas_datas", "texto_sem_as_duas_datas",
        "juiz_D", "juiz_D1", "juiz_sem_uma_data_comparavel", "texto_D_e_juiz_D",
    )
    motivos = [motivo for motivo, (_, chave) in MARCO_DA_PERGUNTA.items() if chave == "hf"]
    perguntas = PerguntaDisputa.objects.filter(
        motivo__in=motivos,
        tipo_resposta="hora",
        conversa=False,
        data_evento__range=(hoje - timedelta(days=31), hoje),
    ).select_related(
        "celula", "disputa__colaborador__empresa", "chamado_destino",
    ).prefetch_related("decisoes")

    for p in perguntas.iterator(chunk_size=500):
        dia = _dia_de_turno_da_pergunta(p)
        colab = p.disputa.colaborador
        if not competencia_aberta(colab, dia, hoje, janelas):
            continue
        if not pergunta_viva(p, agora=agora):
            continue

        args = p.pk, colab.pk, dia
        r["saidas_vivas_na_janela"].somar(*args)
        dna = p.celula.dna if p.celula is not None else None
        marcos = (dna or {}).get("marcos") or {}
        hi, hf = _time(marcos.get("hi")), _time(marcos.get("hf"))
        if hi is None or hf is None:
            r["sem_pontas_aferiveis"].somar(*args)
            continue
        if hi != hf or not turno_cruza_meia_noite(hi, hf):
            continue
        r["universo_24h"].somar(*args)
        if p.celula.data != dia:
            r["dia_da_celula_divergente"].somar(*args)
            continue

        dia1 = dia + timedelta(days=1)
        tem_D = dia.strftime("%d/%m/%Y") in p.pergunta
        tem_D1 = dia1.strftime("%d/%m/%Y") in p.pergunta
        classe_texto = {
            (True, False): "texto_D",
            (False, True): "texto_D1",
            (True, True): "texto_com_as_duas_datas",
            (False, False): "texto_sem_as_duas_datas",
        }[tem_D, tem_D1]
        r[classe_texto].somar(*args)

        instantes = instantes_dos_marcos_para_texto(p)
        datas = {i.date() if i is not None else None for i in instantes}
        if datas == {dia}:
            r["juiz_D"].somar(*args)
            if classe_texto == "texto_D":
                r["texto_D_e_juiz_D"].somar(*args)
        elif datas == {dia1}:
            r["juiz_D1"].somar(*args)
        else:
            r["juiz_sem_uma_data_comparavel"].somar(*args)
    return totais(r)


def gestores_ativos():
    from django.contrib.auth.models import User

    from chamados.views import _is_gestor
    from colaboradores.mixins import COMPETENCIAS_VALIDAS, get_perfil
    from colaboradores.models import Colaborador

    perfis = COMPETENCIAS_VALIDAS | {valor for valor, _ in Colaborador.PERFIL_CHOICES}
    for usuario in User.objects.filter(is_active=True).select_related("colaborador"):
        if _is_gestor(usuario):
            perfil = get_perfil(usuario)
            yield usuario, perfil, perfil if perfil in perfis else "outro_perfil"


def bloco_b(_agora):
    from chamados.models import ChamadoColaborador
    from chamados.services.fio import pode_mover_chamado_no_fio
    from chamados.utils import pode_agir_chamado

    estados = dict(ChamadoColaborador.STATUS_CHOICES)
    gestores = list(gestores_ativos())
    chaves = ("universo", "oferecido", "oferecido_e_recusado")
    geral = tabela_com(*chaves)
    por_estado_perfil = defaultdict(lambda: tabela_com(*chaves))
    locais = ChamadoColaborador.objects.filter(ticket_id_glpi__isnull=True).only(
        "ticket_id_glpi", "status_local", "colaborador", "criado_em", "area", "modulo_origem",
    )

    for ch in locais.iterator(chunk_size=1000):
        if not pode_mover_chamado_no_fio(ch):
            continue
        estado = ch.status_local if ch.status_local in estados else "outro_estado"
        dia = timezone.localdate(ch.criado_em)
        for usuario, perfil, rotulo in gestores:
            chaves_do_par = ["universo"]
            if pode_agir_chamado(usuario, ch):
                chaves_do_par.append("oferecido")
                permitido, _ = ch.pode_transicionar("aberto", perfil)
                if not permitido:
                    chaves_do_par.append("oferecido_e_recusado")

            recorte = por_estado_perfil[f"{estado}/{rotulo}"]
            args = ch.pk, ch.colaborador_id, dia, usuario.pk
            for chave in chaves_do_par:
                geral[chave].somar(*args)
                recorte[chave].somar(*args)
    return {
        "gestores_ativos": len(gestores),
        **totais(geral),
        "por_estado_e_perfil": {k: totais(v) for k, v in por_estado_perfil.items()},
    }


def bloco_c(agora):
    from chamados.juizes import dias_do_fato
    from chamados.services.fila_por_causa import particionar
    from chamados.services.fio import alvos_disponiveis_no_fio, pode_decidir_geofence_no_fio
    from chamados.services.painel import qs_na_fila, qs_vivos
    from chamados.services.verbos import particionar_verbos
    from chamados.utils import pode_agir_chamado
    from colaboradores.mixins import tem_perfil

    supervisores = [g for g in gestores_ativos() if tem_perfil(g[0], "supervisao")]
    hoje = timezone.localdate(agora)
    mapa = particionar_verbos(qs_vivos(), agora=agora)["mapa"]
    ids = [pk for pk, verbo in mapa.items() if verbo == "decidir"]
    fila = qs_na_fila(agora=agora).filter(pk__in=ids).order_by().prefetch_related(None)
    fila = fila.select_related("celula")
    chamados = list(fila)
    dias = dias_do_fato(chamados)
    janelas = {}
    corte = tabela_com("decidir_na_fila", "sem_dia_do_fato", "fora_da_janela", "decidir_na_janela")
    ids_na_janela = []

    for ch in chamados:
        dia = dias.get(ch.pk)
        args = ch.pk, ch.colaborador_id, dia
        corte["decidir_na_fila"].somar(*args)
        if dia is None:
            corte["sem_dia_do_fato"].somar(*args)
        elif not competencia_aberta(ch.colaborador, dia, hoje, janelas):
            corte["fora_da_janela"].somar(*args)
        else:
            corte["decidir_na_janela"].somar(*args)
            ids_na_janela.append(ch.pk)

    chaves = (
        "universo", "alvo_ausente", "formulario_decidir_vetado", "sem_ato_nas_guardas",
        "veto_da_porta", "sem_formulario_coberto", "sem_destino_na_matriz", "com_ato_nas_guardas",
    )
    geral = tabela_com(*chaves)
    por_causa_perfil = defaultdict(lambda: tabela_com(*chaves))
    por_colab = defaultdict(list)
    if ids_na_janela:
        gavetas = particionar(base=fila.filter(pk__in=ids_na_janela))["gavetas"]
        for causa, itens in gavetas.items():
            for ch in itens:
                por_colab[ch.colaborador_id].append((causa, ch, dias[ch.pk]))

    # Destinos do seletor em app/templates/chamados/partials/modal_fio.html:707-712.
    destinos = ("em_analise", "resolvido", "fechado")
    for colab_id, itens in por_colab.items():
        consultas = (
            ((dia, ch.pk), {"colab_id": colab_id, "chamado_id": ch.pk}, "decidir")
            for _, ch, dia in itens
        )
        alvos = alvos_disponiveis_no_fio(colab_id, consultas, agora=agora)
        for causa, ch, dia in itens:
            alvo, mover = alvos.get((dia, ch.pk), (None, False))
            geofence = alvo is not None and pode_decidir_geofence_no_fio(alvo)
            for usuario, perfil, rotulo in supervisores:
                chaves_do_par = ["universo"]
                if alvo is None:
                    chaves_do_par.extend(("alvo_ausente", "sem_ato_nas_guardas"))
                elif not pode_agir_chamado(usuario, alvo):
                    chaves_do_par.extend(("veto_da_porta", "sem_ato_nas_guardas"))
                    if mover:
                        chaves_do_par.append("formulario_decidir_vetado")
                elif geofence or (mover and any(alvo.pode_transicionar(d, perfil)[0] for d in destinos)):
                    chaves_do_par.append("com_ato_nas_guardas")
                else:
                    chaves_do_par.append("sem_ato_nas_guardas")
                    chaves_do_par.append("sem_destino_na_matriz" if mover else "sem_formulario_coberto")

                recorte = por_causa_perfil[f"{causa}/{rotulo}"]
                args = ch.pk, colab_id, dia, usuario.pk
                for chave in chaves_do_par:
                    geral[chave].somar(*args)
                    recorte[chave].somar(*args)
    return {
        "supervisores_ativos_com_acesso_a_central": len(supervisores),
        **totais(corte),
        **totais(geral),
        "por_causa_e_perfil": {k: totais(v) for k, v in por_causa_perfil.items()},
    }


class DescartarSaida:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def ler_no_schema(schema, funcao, canal):
    logging.disable(logging.CRITICAL)
    saida = DescartarSaida()
    with canal, redirect_stdout(saida), redirect_stderr(saida):
        try:
            with schema_context(schema), transaction.atomic(durable=True):
                with connection.cursor() as cursor:
                    cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
                    cursor.execute("SET LOCAL statement_timeout = '110s'")
                resultado = funcao(timezone.now())
        except Exception as exc:
            resultado = {"erro": type(exc).__name__}
        canal.send(resultado)


def rodar(schema, funcao):
    leitura, escrita = PROCESSOS.Pipe(duplex=False)
    with leitura, escrita:
        processo = PROCESSOS.Process(target=ler_no_schema, args=(schema, funcao, escrita))
        try:
            processo.start()
            escrita.close()
            if leitura.poll(LIMITE_S):
                return leitura.recv()
            return {"erro": "TempoLimite", "limite_s": LIMITE_S}
        except Exception as exc:
            return {"erro": type(exc).__name__}
        finally:
            if processo.pid is not None:
                if processo.is_alive():
                    processo.kill()
                processo.join()
                processo.close()


def listar_tenants(_agora):
    return list(get_tenant_model().objects.exclude(
        schema_name=get_public_schema_name(),
    ).order_by("pk").values_list("pk", "schema_name"))


def main():
    connection.close()
    tenants = rodar(get_public_schema_name(), listar_tenants)
    if isinstance(tenants, dict):
        print(json.dumps({"envelope": tenants}, ensure_ascii=False), flush=True)
        return
    for tenant_pk, schema in tenants:
        blocos = {"A": bloco_a, "B": bloco_b, "C": bloco_c}
        relatorio = {chave: rodar(schema, funcao) for chave, funcao in blocos.items()}
        print(json.dumps({"tenant": tenant_pk, **relatorio}, ensure_ascii=False), flush=True)


main()
```

### A — Saída de turno de 24 h

- **O número.** `texto_D / universo_24h` mede perguntas vivas que cobram a saída, com pontas iguais no DNA e o dia da entrada presente no texto gravado, sem D+1 nesse texto. `texto_D_e_juiz_D` conta quantas dessas perguntas também recebem D do juiz atual. O recorte vai do início da competência corrente e destrancada da empresa até hoje, inclusive. O denominador inclui as divergências entre o dia da célula e o da pergunta, que saem em contador próprio. A unidade é a pergunta. Pessoas e dias do turno são deduplicados. [BACKLOG.md:2605](app/docs/BACKLOG.md#L2605) · [juizes.py:351, 971, 1031, 1110](app/chamados/juizes.py#L1110) · [janelas.py:22, 72](app/ponto/janelas.py#L72) · [fechamento.py:1779](app/ponto/services/fechamento.py#L1779)
- **Alcance e código existente.** Total de pessoas escaladas em 24 h sem pergunta viva, texto efetivamente lido no app e efeitos da validação em produção [nao verificado]. `turno_cruza_meia_noite` já reconhece pontas iguais e `fim_turno` usa marcos encadeados. Para datar o texto, o nascimento ainda usa `instantes_dos_marcos_para_texto`, que chega a `montar_lampadas` pela ponta nominal. Esse caminho mantém a saída de 24 h em D, comportamento fixado pelo teste. [servico_jornada.py:69–111](app/escala/servico_jornada.py#L69) · [models.py:3558](app/chamados/models.py#L3558) · [juiz_batida.py:125](app/ponto/juiz_batida.py#L125) · [gerar_celulas.py:63–69](app/ponto/management/commands/gerar_celulas.py#L63) · [test_lampadas_turno_de_24h.py:39](app/escala/tests/test_lampadas_turno_de_24h.py#L39)
- **Campos e chamadas.** `PerguntaDisputa` declara `celula`, `disputa`, `motivo`, `pergunta`, `data_evento`, `conversa`, `tipo_resposta` e `chamado_destino`. `decisoes` é a relação reversa usada pela leitura composta. A pessoa vem de `disputa.colaborador`, a empresa de `Colaborador.empresa`, e `CelulaDia` fornece `data` e `dna`. A sonda passa os marcos `hi` e `hf` a `_time(s)`, no mesmo formato consumido pelo juiz da ponta. [chamados/models.py:2931–2963, 4156, 4705, 5003](app/chamados/models.py#L2931) · [chamados/models.py:1910](app/chamados/models.py#L1910) · [colaboradores/models.py:321](app/colaboradores/models.py#L321) · [escala/models.py:1824–1839](app/escala/models.py#L1824) · [gerar_celulas.py:88–109](app/ponto/management/commands/gerar_celulas.py#L88) · [juiz_batida.py:84](app/ponto/juiz_batida.py#L84)

### B — “Reabrir” oferecido a quem recebe recusa

- **O número.** `oferecido_e_recusado / oferecido` mede pares chamado–gestor para os quais o detalhe local oferece `aberto` e a matriz recusa a transição. `universo` conta os pares antes do filtro de área, sobre todo o acervo local com formulário de mudança de estado e todos os gestores ativos. A quebra é por estado e perfil efetivo. Dias são datas locais de criação do chamado. A condição de formulário do fio equivale à do detalhe dentro do recorte `ticket_id_glpi IS NULL`. [BACKLOG.md:2708](app/docs/BACKLOG.md#L2708) · [BACKLOG.md:2826](app/docs/BACKLOG.md#L2826) · [views.py:356–369](app/chamados/views.py#L356) · [detalhe_local.html:370–395](app/templates/chamados/detalhe_local.html#L370) · [fio.py:400](app/chamados/services/fio.py#L400) · [models.py:132](app/chamados/models.py#L132)
- **Alcance e código existente.** Cliques, recusas recebidas e respostas gravadas em produção [nao verificado]. O detalhe local oferece `aberto` quando o gestor passa pelo filtro de área. A matriz já veta `resolvido → aberto` ao perfil comum. O fluxo pode gravar a resposta antes da recusa. O seletor do modal do fio já omite `aberto`. [acoes_chamado.py:292–334](app/chamados/services/acoes_chamado.py#L292) · [acoes_chamado.py:421–422](app/chamados/services/acoes_chamado.py#L421) · [motor.py:98–106](app/chamados/catalogo/motor.py#L98) · [motor.py:139–156](app/chamados/catalogo/motor.py#L139) · [modal_fio.html:707–712](app/templates/chamados/partials/modal_fio.html#L707)
- **Campos e chamadas.** `ChamadoColaborador` fornece `STATUS_CHOICES`, `colaborador`, `ticket_id_glpi`, `area`, `modulo_origem`, `status_local` e `criado_em`. A sonda usa `_is_gestor(user)`, `get_perfil(user)`, `pode_agir_chamado(user, chamado)` e `pode_transicionar(novo_status, perfil=None)`, que devolve `(permitido, motivo)`. `User.is_active` tem uso na cópia e `User.colaborador` é a relação reversa declarada no cadastro. [models.py:40–80](app/chamados/models.py#L40) · [models.py:132–145](app/chamados/models.py#L132) · [views.py:37–40](app/chamados/views.py#L37) · [utils.py:32–72](app/chamados/utils.py#L32) · [mixins.py:54, 154–179](app/colaboradores/mixins.py#L154) · [core/views.py:726](app/core/views.py#L726) · [colaboradores/models.py:284, 351](app/colaboradores/models.py#L351) · [tenants/bootstrap.py:6](app/tenants/bootstrap.py#L6)

### C — HJ-073, “Decidir” sem ato para a supervisão

- **O número.** `formulario_decidir_vetado / universo` mede a divergência direta entre o formulário indicado por `alvos_disponiveis_no_fio` e a permissão da porta. O universo é cada par entre um chamado da pílula **Decidir**, com dia do fato na competência corrente destrancada até hoje, e uma conta ativa com acesso de gestor à Central e `tem_perfil(user, "supervisao")`. `decidir_na_fila` dá o total de chamados antes do corte. `sem_dia_do_fato` explicita a perda de cobertura. `sem_ato_nas_guardas` inclui também alvo ausente e casos em que as guardas consultadas para mover ou decidir geofence não deixam ato. A quebra usa a causa da fila e o perfil efetivo. [BACKLOG.md:3423](app/docs/BACKLOG.md#L3423) · [painel.py:135–190](app/chamados/services/painel.py#L135) · [painel.py:227–230, 316–323](app/chamados/services/painel.py#L316) · [views.py:720–739](app/chamados/views.py#L720) · [mixins.py:76–82, 184–196](app/colaboradores/mixins.py#L184) · [fio.py:389–445](app/chamados/services/fio.py#L389)
- **Alcance e código existente.** Resultado do POST, guardas adicionais de encerramento, atos específicos de outros formulários e cliques em produção [nao verificado]. O formulário de mover no modal e seu POST já aplicam `pode_agir_chamado`. A tarefa por data já cruza formulário e permissão antes de publicar o botão. A linha **Decidir** da Central ainda abre o fio pelo chamado, enquanto o ramo `decidir` de `alvos_disponiveis_no_fio` só devolve a disponibilidade estrutural. [modal_fio.html:586–694](app/templates/chamados/partials/modal_fio.html#L586) · [fio.py:979–995](app/chamados/services/fio.py#L979) · [models.py:148–212](app/chamados/models.py#L148) · [tarefa_do_dia.py:1034–1058](app/chamados/services/tarefa_do_dia.py#L1034) · [_lista_resumo.html:59–72](app/templates/chamados/partials/_lista_resumo.html#L59) · [fio.py:435–445](app/chamados/services/fio.py#L435)


[truncado em 20000 de 22116 caracteres]

## 17/12 09:44 · sessao e49bd6c948ec · PREVISTO-ZERADO-SEM-GUARDA · leitura · origem=Code

RESUMO: redesenhar | bloqueios confirmados 2 | proximo: fechar o desenho D e provar as duas ordens pelas portas reais | onde: app/docs/BACKLOG.md:1530

Os dois bloqueios são regressões da c11, confirmadas por leitura. Voltar a frota à main resolve o primeiro na ordem do laudo. Para resolver o segundo, o agrupamento e a invalidação precisam usar o mesmo corte. Essas duas correções ainda deixam escritas genéricas depois de o TXT confirmar, inclusive pelas portas administrativas. O PRONTO exige exclusividade da REGEN no mensal guardado. Execução concorrente, suíte e identidade do commit inteiro [nao verificado]. `app/ponto/portas/celula.py:127` `app/ponto/services/fechamento.py:1607` `app/ponto/services/fechamento.py:1755` `app/ponto/services/fechamento.py:2031` `app/docs/BACKLOG.md:1530`

## 1. Os dois bloqueios contra a main

| Ordem | c11 | Main, lado anterior do diff | Veredito |
|---|---|---|---|
| **B1.** A frota acumula dias com A livre. O TXT de A confirma antes da consulta. B já tem TXT vigente. O juiz responde **A guardada**, e a transferência para B confirma antes do `UPDATE`. | A frota delega. O invalidador exclui apenas a linha **se ela ainda estiver em A**. A linha agora em B passa pelo filtro, perde `derivado_em` e ganha novo `atualizado_em`. `app/ponto/portas/celula.py:127` `app/ponto/portas/celula.py:134` `app/ponto/services/fechamento.py:2031` `app/ponto/services/fechamento.py:2039` | O pré-veto recebe **A guardada** e encerra a passagem antes da delegação. Os três carimbos ficam intactos. Main `app/ponto/portas/celula.py:127` e `:128`, lado anterior de `x_3_diff_c11.patch:23`. | **Regressão.** O teste mais próximo transfere para B livre, com o mesmo corte, e usa `QuerySet.update()` na segunda conexão. A porta real é a transferência de posto. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:312` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:319` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:375` `app/colaboradores/views.py:1478` |
| **B2.** A e B livres. A, corte 21, agrupa `22/09` e `15/10` em outubro. A transferência para B, corte 25, confirma **depois do agrupamento e antes da delegação**. | A frota retém só `22/09`. A releitura em B manda esse dia para setembro. Outubro fica carimbado, embora `15/10` ainda caia em outubro em B. `app/ponto/portas/celula.py:130` `app/ponto/services/fechamento.py:2013` `app/ponto/services/dia_pago.py:748` `app/ponto/janelas.py:36` | Com a empresa A já carregada na instância, a frota e o adaptador usam seu corte. O representante continua em outubro e a escrita por colaborador e competência invalida outubro. Main `app/ponto/portas/celula.py:124` e `:129`, `app/ponto/services/fechamento.py:1998` e `:2007`, lados anteriores do diff. O adaptador lê a empresa da instância em `app/ponto/services/fechamento.py:1923`. | **Regressão.** O teste c11 troca a empresa antes do agrupamento. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:137` |

A perda da **c10** é outra ordem. Com A e B livres e cortes iguais, a transferência confirma entre a seleção e a escrita. Exigir `empresa=A` no `UPDATE` perde a linha que a main alcançava por colaborador e competência. A c11 remove essa exigência positiva e seus testes cobrem a transferência durante o juiz e fora da chave. Isso explica por que restaurar o filtro positivo troca um bloqueio por outro. `x_2_laudo_c10.md:5` `app/ponto/services/fechamento.py:1960` `app/ponto/services/fechamento.py:2026` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:346` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:356`

## 2. O PRONTO e o que o diff entrega

> “pronto = escritor de FechamentoMensal em comp guardada so pela porta REGEN (RED + mutante), hash da 09 estavel diante de edicao de vinculo” — `app/docs/BACKLOG.md:1530`

A chave cadastrada delimita onde a guarda pode agir. Dentro dela, o juiz existente decide pela tripla empresa, mês e ano. O último TXT revogado sem substituta libera a tripla. Fora do cadastro, vale a L-113. O veto pelo par mês/ano de todo o cadastro, proposto no brief inicial, também bloquearia a parte livre que o código distingue. `app/docs/LEIS.md:160` `app/docs/LEIS.md:161` `app/ponto/services/fechamento.py:39` `app/ponto/services/fechamento.py:1867` `app/folha/export.py:668` `app/folha/export.py:700`

| Função alterada | Se voltar ao texto da main |
|---|---|
| `invalidar_previsto` | **Cai.** O `post_save` volta a zerar o previsto e avançar o toque na 09 guardada. A guarda é exigida. A pré-seleção, a montagem do `Q` e a exclusão por empresa são escolhas de implementação da c11. `app/escala/signals.py:137` `app/ponto/services/fechamento.py:1954` `app/ponto/services/fechamento.py:1975` `x_3_diff_c11.patch:70` |
| `invalidar_fechamento` | **Cai.** As chamadas diretas voltam a zerar o derivado e tocar o mensal guardado. A guarda do escritor é exigida. Recalcular o corte pela FK relida e continuar após a falha de uma competência são mudanças adicionais. `app/ponto/services/ausencia.py:233` `app/ponto/services/justificativa.py:242` `app/ponto/services/fechamento.py:2013` `app/ponto/services/fechamento.py:2041` `x_3_diff_c11.patch:103` |
| `invalidar_mensal_da_frota` | **O PRONTO não exige o diff desta função.** O corpo da main pode ser usado com cadastro estabilizado na borda e guarda no escritor. A c11 adiciona releitura, altera o agrupamento efetivo e retira o pré-veto. Reverter só este corpo deixa B2 se a delegação recalcular pelo corte de B. `app/ponto/portas/celula.py:115` `app/ponto/portas/celula.py:127` `app/ponto/services/fechamento.py:2013` `x_3_diff_c11.patch:23` |
| `aprovar` | **A c11 já fica aquém do PRONTO aqui.** Voltar ao `save()` inteiro também permite regravar carimbos e valores de uma instância antiga. `update_fields` corrige essa regravação, mas a função ainda altera aprovação e toque em linha guardada. O requisito é o veto sob a guarda. `app/ponto/services/fechamento.py:1602` `app/ponto/models.py:483` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:213` `x_3_diff_c11.patch:56` |
| `_ec_invalida_previsto` | **Não cai pelo retorno do docstring.** A chamada e o tratamento de erro são os mesmos. A documentação deve descrever a regra que pousar. `app/escala/signals.py:138` `app/escala/signals.py:147` `x_3_diff_c11.patch:5` |
| Teste da falta movida e `EventoDoMensalTest.setUp` | **Não alteram a regra de produção.** O primeiro prova que a competência do meio fica intacta e corrige as mensagens. O segundo acomoda o `.filter().first()` novo da frota. Voltar todo o arquivo de testes novo à main, que não o tem, deixa o PRONTO sem o RED e os mutantes exigidos. `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:61` `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:403` `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:56` `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:71` `app/docs/BACKLOG.md:1530` |

## 3. Desenhos e tamanho

`+/-` conta linhas de produção adicionadas e retiradas contra a main no corpo indicado. Os números das variantes pequenas se referem à substituição descrita. O tamanho de um patch integrado ainda é [nao verificado]. O diff fornecido tem frota `+9/-4`, previsto `+20/-5`, derivado `+33/-17` e aprovação `+2/-2`. `x_3_diff_c11.patch:23` `x_3_diff_c11.patch:56` `x_3_diff_c11.patch:70` `x_3_diff_c11.patch:103`

| Frota e releitura no derivado | B1, B2 e perda c10 | Delta contra a main |
|---|---|---|
| **Frota e derivado da main.** | B1 preserva. B2 invalida outubro. Livre → livre com cortes iguais alcança a linha. A chamada direta ainda escreve em guardada. `x_3_diff_c11.patch:23` `x_3_diff_c11.patch:124` | `0/0` nos dois corpos. |
| **Frota da main, derivado c11 inteiro.** | B1 preserva pelo pré-veto. B2 ainda perde outubro pela releitura na delegação. A perda c10 não volta. `x_3_diff_c11.patch:23` `app/ponto/services/fechamento.py:2013` `app/ponto/services/fechamento.py:2026` | Frota `0/0`, derivado `+33/-17`. |
| **Frota c11, derivado c11 sem releitura.** Remover o import de `Colaborador` e o `get` dá ao corte e ao juiz a instância recebida. | B1 ainda escreve em B, pois exclui A. B2 preserva o agrupamento de A e invalida outubro. A perda por filtro positivo da c10 não volta, mas uma instância antiga pode levar a consulta de guarda para a empresa errada já na entrada. `app/ponto/portas/celula.py:127` `app/ponto/services/fechamento.py:2013` `app/ponto/services/fechamento.py:2031` | Frota `+9/-4`, derivado `+31/-17`. |
| **Frota da main, corte da instância, releitura da FK só para K6.** Conservar o filtro de escrita da c11. | B1 preserva o pré-veto. B2 invalida outubro. Livre → livre com cortes iguais invalida. Ainda sobram TXT e transferência depois da consulta direta. `x_3_diff_c11.patch:23` `app/ponto/services/fechamento.py:1923` `app/ponto/services/fechamento.py:2013` `app/ponto/services/fechamento.py:2034` | Frota `0/0`. No derivado, substituir o `get` por leitura de `empresa_id` e usar esse ID nos dois predicados mantém `+33/-17`. |
| **Frota relê e mantém o pré-veto**, com derivado c11. | B1 preserva. B2 ainda perde outubro nas duas leituras. A perda c10 não volta. Acrescenta uma leitura e conserva a consulta da frota. `x_3_diff_c11.patch:23` `app/ponto/portas/celula.py:127` `app/ponto/services/fechamento.py:2013` | Frota `+6/0` se acrescentar só o import e o bloco de cinco linhas. Derivado `+33/-17`. |
| **Delegar cada dia**, com derivado c11. | B1 ainda escreve em B. Em B2, se a transferência confirma antes da primeira delegação, B recebe ambos os dias e invalida setembro e outubro. Transferir entre delegações ainda mistura cortes. A perda c10 não volta. O trabalho passa de uma chamada por competência para uma por dia distinto. `app/ponto/portas/celula.py:130` `app/ponto/services/fechamento.py:2013` `x_3_diff_c11.patch:23` | Trocar as seis linhas de agrupamento e pré-veto por duas de iteração, e ajustar o import, dá frota `+3/-7`. Derivado `+33/-17`. |
| **Uma decisão de corte por frota.** Passar as competências explícitas ao escritor, ou entregar o conjunto de dias a Ponto para agrupar uma vez. | Fecha B2 e limita a escrita aos dias tocados. Sem trava, B1 continua aberto se a guarda observada é de A e a escrita alcança B. O pré-veto da main fecha a ordem específica de B1. Reintroduzir o filtro positivo para proteger B traz de volta a perda c10. `app/ponto/portas/celula.py:130` `app/ponto/services/fechamento.py:2026` `x_2_laudo_c10.md:5` | Altera a delegação e a entrada do escritor. Linhas do patch [nao verificado]. |
| **Veto estático pelo cadastro**, com frota e corte da main. | Preserva B1 e invalida outubro em B2. Em setembro livre → livre, conserva o carimbo que a main derrubava. O preço é estender a guarda à empresa livre, inclusive após revogação. `app/ponto/services/fechamento.py:39` `app/ponto/services/fechamento.py:1867` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:152` | Frota `0/0`. No derivado, a variante mínima insere duas linhas de veto antes da escrita. No previsto, ainda exige excluir todas as chaves cadastradas. |
| **D. Empresa antes dos donos, K6 sob trava e um corte por ato.** | B1 preserva com A ou B na frente. Em B2, se a frota ganha, usa A e vence outubro. Se a transferência ganha, usa B e vence setembro e outubro. Livre → livre com cortes iguais invalida na mesma chamada. `app/folha/export.py:599` `app/ponto/services/fechamento.py:1084` `app/ponto/services/fechamento.py:1105` `app/ponto/janelas.py:72` | Corpo da frota da main `0/0` é possível. Muda as bordas, os escritores e a transferência. Linhas de implementação [nao verificado]. |

Travar **só o Mensal**, desenho E do anexo, resolve as duas ordens entre TXT e invalidador quando ambos disputam a mesma linha existente e o K6 é consultado em novo comando após a espera. B1 ainda precisa estabilizar a empresa, B2 ainda precisa de um corte e o nascimento do mensal escapa à seleção dos PKs existentes. Adotar E nas duas portas de TXT também amplia a disputa por mensais que hoje escapam do carimbo do POST. Linhas de implementação [nao verificado]. `app/ponto/services/fechamento.py:1165` `app/ponto/models.py:409` `app/folha/views.py:215` `app/folha/management/commands/regerar_txt_dominio.py:64` `app/colaboradores/views.py:1501`

## 4. Escolha e ordem que sobra

**Nenhuma combinação local cumpre o PRONTO.** A menor combinação da tabela que corrige B1, B2 e a perda c10 é frota da main com corte da instância e FK relida só para o juiz. Ainda sobra **juiz responde livre → TXT confirma → invalidador escreve**. Também sobra **juiz consulta A livre → transferência confirma para B guardada → escrita direta**. A main já permitia ambas nas chamadas diretas. Ponto/Folha é dono da primeira, e Ponto/Folha com Estrutura é dono da segunda. A exclusividade escrita impede dar essas ordens por resolvidas. `app/ponto/services/fechamento.py:1970` `app/ponto/services/fechamento.py:1996` `app/ponto/services/fechamento.py:2031` `app/colaboradores/views.py:1501` `app/docs/BACKLOG.md:1530`

**Escolho D com a frota de volta ao corpo da main e o cadastro estabilizado na borda.** O desenho fecha as três ordens analisadas e a corrida direta pelo mesmo protocolo de entrega. A espera adicional por Empresa, inclusive atrás de TXT de outra competência, é uma diferença concreta contra a main. A ausência de ciclos novos e o custo dessa espera ficam [nao verificado]. O rito da obra exige levar o desenho ao Code antes de outro construtor. `app/folha/export.py:599` `app/folha/export.py:653` `app/folha/views.py:135` `app/escala/views_plano_folgas.py:115` `CLAUDE.md:162` `CLAUDE.md:212`

## 5. Brief fechado

### CENSO FECHADO

| Superfície | Escritores e leitores |
|---|---|
| **`previsto_em`** | Escrevem o recálculo nos dois ramos, `invalidar_previsto`, a REGEN nominal e a restauração quando o campo é pedido. Leem a pré-seleção do invalidador, prontidão, lista, simulador e conferência da REGEN. `app/ponto/services/fechamento.py:1332` `app/ponto/services/fechamento.py:1370` `app/ponto/services/fechamento.py:1414` `app/ponto/services/fechamento.py:1642` `app/ponto/services/fechamento.py:1672` `app/ponto/services/fechamento.py:1960` `app/ponto/services/fechamento.py:1975` `app/folha/export.py:1176` `app/ponto/services/fechamento_lista.py:89` `app/folha/management/commands/simular_folha.py:87` `app/ponto/portas/regen_exportada.py:158` |
| **`derivado_em`** | Escrevem o recálculo, `invalidar_fechamento` e a restauração, que o zera por padrão. Leem a seleção do invalidador, a lista e o contador das vencidas e o teto da ausência sem fim. `app/ponto/services/fechamento.py:1369` `app/ponto/services/fechamento.py:1415` `app/ponto/services/fechamento.py:1685` `app/ponto/services/fechamento.py:2027` `app/ponto/services/fechamento.py:2039` `app/ponto/services/fechamento.py:2080` `app/ponto/services/fechamento.py:2105` `app/ponto/management/commands/projecoes_vencidas.py:64` `app/ponto/services/ausencia.py:185` |
| **`atualizado_em` e prova do gravado** | Escrevem criação e `save()` via `auto_now`, recálculo explícito, aprovação individual, REGEN, restauração, reabertura do período e os dois invalidadores. Leem o frescor do retrato e a REGEN. A foto E4B e o snapshot da REGEN leem os três. O hash do lavrador inclui previsto, derivado e `status` e exclui o toque. Os hashes de valores da REGEN e de `carimbo_gravado` excluem os três carimbos. `app/ponto/models.py:483` `app/ponto/services/fechamento.py:1171` `app/ponto/services/fechamento.py:1370` `app/ponto/services/fechamento.py:1387` `app/ponto/services/fechamento.py:1607` `app/ponto/services/fechamento.py:1642` `app/ponto/services/fechamento.py:1696` `app/ponto/services/fechamento.py:1758` `app/ponto/services/fechamento.py:1975` `app/ponto/services/fechamento.py:2039` `app/folha/retrato_folha.py:1425` `app/chamados/services/foto_e4b.py:258` `app/chamados/services/foto_e4b.py:301` `app/ponto/portas/regen_exportada.py:37` `app/ponto/portas/regen_exportada.py:173` `app/ponto/management/commands/lavrar_dias_pagos.py:68` `app/ponto/management/commands/carimbo_gravado.py:29` |
| **Outras escritas do mensal** | Aprovação em lote e reaberturas individual e em lote escrevem estado e metadados. O POST de TXT também chama aprovação em lote. A restauração genérica já veta a chave cadastrada. A exclusão explícita está na porta de ensaio. `app/ponto/services/fechamento.py:1590` `app/ponto/services/fechamento.py:1611` `app/ponto/services/fechamento.py:1675` `app/ponto/services/fechamento.py:2146` `app/folha/views.py:215` |
| **Vigência, empresa e corte** | POST e `--aplicar` registram o TXT sob Empresa. O comando também revoga. K6 lê o último pela ordem `(gerado_em, pk)` e consulta a revogação. Recálculo, invalidadores, REGEN e Plano consomem a guarda. A célula tem sua decisão própria por K9. A FK muda pela edição do colaborador e pela transferência de posto. O formulário de Empresa escreve o corte pela porta de estrutura. `app/folha/views.py:135` `app/folha/views.py:266` `app/folha/management/commands/regerar_txt_dominio.py:64` `app/folha/management/commands/regerar_txt_dominio.py:123` `app/folha/models.py:143` `app/folha/models.py:203` `app/folha/export.py:700` `app/ponto/services/fechamento.py:766` `app/ponto/services/fechamento.py:1084` `app/ponto/services/fechamento.py:1867` `app/ponto/portas/regen_exportada.py:146` `app/escala/folgas.py:830` `app/core/juizes.py:362` `app/colaboradores/views.py:1419` `app/colaboradores/views.py:1503` `app/colaboradores/views.py:564` |

**Chamadas de produção a cobrir.** Um sítio para previsto, cinco para derivado, contando a delegação da frota, e três entradas da frota. A sonda é leitura. O censo dos atos inclui os oito produtores de vínculo do desenho c10, justificativas e Resolver, wizard e limbo, callback, ausências e atos compostos, férias e as seis entradas administrativas. A trava entra antes do primeiro dono nessas bordas, inclusive nos lotes. `app/escala/signals.py:147` `app/ponto/services/ausencia.py:233` `app/ponto/services/justificativa.py:242` `app/ponto/services/justificativa.py:571` `app/ponto/views.py:1884` `app/ponto/portas/celula.py:134` `app/ponto/portas/celula.py:607` `app/escala/services/cadastro_tipo.py:353` `app/escala/services/cadastro_tipo.py:370` `app/scripts/medir_custo_frota_razao.py:55` `x_4_desenho_c10.md:11`

### DECISÕES

1. **Ordem na borda do ato.** Usar `folha/export.py::travar_entrega` e a conferência de precedência existente. Nas bordas do censo, adquirir Empresas por PK, depois Colaboradores por PK, depois os demais donos. Confirmar o conjunto, a FK e o corte antes da primeira escrita. Mudança durante a aquisição manda refazer a partir da borda. Tanto `editar_colaborador` quanto `transferir_posto` entram na ordem com origem e destino, usando a porta de `Colaborador`. O corte é lido depois da trava de Empresa. `app/folha/export.py:599` `app/folha/export.py:653` `app/escala/views_plano_folgas.py:115` `app/colaboradores/views.py:1419` `app/colaboradores/views.py:1501` `app/colaboradores/services/colaborador.py:152` `app/colaboradores/services/estrutura.py:18`
2. **Escritores de Ponto.** `invalidar_previsto` decide pelas candidatas de todas as chaves cadastradas. `invalidar_fechamento` usa a empresa e o corte estabilizados na borda para decidir o recorte e consultar K6. Repor o corpo da main de `invalidar_mensal_da_frota` e passar o cadastro conferido pelos dois produtores do wizard e pelo callback, que é um ato novo. Preservar sonda, buracos entre dias e savepoints. Fica o contrato de erro do derivado da main, com aviso e encerramento do laço na primeira falha. A continuação introduzida pela c11 sai deste escopo. `app/ponto/services/fechamento.py:1923` `app/ponto/services/fechamento.py:1954` `app/ponto/services/fechamento.py:2006` `app/ponto/portas/celula.py:115` `app/ponto/portas/celula.py:602` `app/escala/services/cadastro_tipo.py:353` `x_3_diff_c11.patch:124`
3. **Alcance e nascimento.** Com chave cadastrada alcançável, tomar a trava antes de depender da presença de um mensal. O previsto percorre com

[truncado em 20000 de 27572 caracteres]

## 17/12 09:36 · sessao 5032901df723 · PREVISTO-ZERADO-SEM-GUARDA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: corrigir a guarda e o agrupamento da frota durante transferência e provar as duas ordens com duas conexões | onde: app/ponto/portas/celula.py:127

## BLOQUEIO

1. **A frota pode invalidar o derivado de um destino já guardado.** Considere uma frota que acumulou dias de setembro enquanto A estava livre. O TXT de A confirma antes da consulta da frota, e B já tem TXT vigente. O juiz responde que A está guardada. Se a transferência para B confirma antes do `UPDATE`, a c11 exclui só A e zera `derivado_em` na linha que agora pertence a B, além de tocar `atualizado_em`. Na mesma ordem, o pré-veto da main encerrava a passagem ao receber a resposta sobre A. O teste novo cobre saída de A guardada para B **livre**, com o mesmo corte. A ordem com B guardada é demonstrável pela seleção. Execução concorrente e ocorrência em produção [nao verificado]. `app/ponto/portas/celula.py:123` `app/ponto/portas/celula.py:511` `app/ponto/services/fechamento.py:2031` `app/colaboradores/views.py:1501` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:312` `x_1_diff.patch:16`

2. **A frota pode perder uma competência se a transferência mudar o corte entre o agrupamento e a delegação.** Com A no corte 21, `22/09` e `15/10` caem em outubro. A frota guarda só `22/09` como representante. Se B, com corte 25, entra depois do agrupamento, `invalidar_fechamento` relê B, converte `22/09` em setembro e deixa outubro carimbado, embora `15/10` continue em outubro em B. Com ambas as empresas livres e a instância de A carregada, a main invalidava outubro. O teste da frota transfere **antes** do agrupamento. Execução concorrente e ocorrência em produção [nao verificado]. `app/ponto/portas/celula.py:127` `app/ponto/services/fechamento.py:2013` `app/ponto/services/dia_pago.py:748` `app/ponto/janelas.py:72` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:137` `x_1_diff.patch:16`

## FILA

1. **Resposta livre que envelhece antes da escrita.** Se o TXT confirma depois da consulta, os dois invalidadores diretos ainda podem tocar a competência entregue. Transferir para um destino guardado que ficou fora da consulta também permite a escrita direta. A main já fazia essas escritas pelo colaborador, sem consultar a guarda. O caso em que a frota da main já vetava está no bloqueio 1. `app/ponto/services/fechamento.py:1968` `app/ponto/services/fechamento.py:1996` `app/ponto/services/fechamento.py:2031` `x_1_diff.patch:48`
2. **Aprovação individual toca `atualizado_em` em competência guardada.** A leitura padrão entrega o mensal gravado, e a aprovação pode prosseguir se passar pelas travas de aprovação. O toque já existia no `save()` inteiro da main. `app/ponto/services/fechamento.py:766` `app/ponto/views.py:1504` `app/ponto/views.py:1529` `app/ponto/services/fechamento.py:1602` `x_1_diff.patch:36`
3. **Reabertura da competência toca `atualizado_em` nos aprovados sem consultar a guarda.** O caminho já existia. Aprovação em lote e reaberturas individual e em lote preservam os três carimbos. `app/ponto/services/fechamento.py:1590` `app/ponto/services/fechamento.py:1611` `app/ponto/services/fechamento.py:1755` `x_3_laudo_c10.md:12`
4. **Ordem antiga Vínculo → Empresa.** O encerramento grava o vínculo e o sinal pode pedir Empresa durante a regeneração com cobrança viva. O Plano toma Empresa → Colaborador → Vínculo. A aresta antecede os invalidadores. Reprodução [nao verificado]. `app/colaboradores/services/vinculo.py:840` `app/escala/signals.py:69` `app/ponto/portas/celula.py:268` `app/escala/views_plano_folgas.py:119`
5. **RED incompleto.** Faltam no anexo os mutantes que aceitam o último TXT revogado ou qualquer TXT antigo sem revogação, e os dois mutantes que reintroduzem, separadamente, o salto por contenção de Empresa. A proteção em outra chave tem asserções próprias. O RED de chave fixa fica [nao verificado] para esta cópia da c11. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:152` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:195` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:385` `x_9_red.txt:2`

As três mensagens do teste da falta movida e o docstring do sinal foram corrigidos. O docstring do derivado passou a registrar a janela de confirmação do TXT. `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:415` `app/escala/signals.py:138` `app/ponto/services/fechamento.py:1996`

## Carimbos, leitores e ordem do TXT

| Campo | Escritores | Leitores |
|---|---|---|
| `previsto_em` | Recálculo nos dois ramos de persistência, sinal da escala via `invalidar_previsto`, REGEN nominal e restauração se o campo for pedido. `app/ponto/services/fechamento.py:1332` `app/ponto/services/fechamento.py:1370` `app/ponto/services/fechamento.py:1414` `app/ponto/services/fechamento.py:1642` `app/ponto/services/fechamento.py:1672` `app/ponto/services/fechamento.py:1975` `app/escala/signals.py:145` | Seleção do próprio invalidador, prontidão usada pela lista e pela simulação e conferência da REGEN. `app/ponto/services/fechamento.py:1960` `app/folha/export.py:1176` `app/ponto/services/fechamento_lista.py:89` `app/folha/management/commands/simular_folha.py:87` `app/ponto/portas/regen_exportada.py:158` |
| `derivado_em` | Recálculo, invalidação por evento e restauração, que zera por padrão. `app/ponto/services/fechamento.py:1369` `app/ponto/services/fechamento.py:1415` `app/ponto/services/fechamento.py:1685` `app/ponto/services/fechamento.py:2039` | Seleção do próprio invalidador, lista e contador de vencidas e teto da ausência sem fim. `app/ponto/services/fechamento.py:2027` `app/ponto/services/fechamento.py:2080` `app/ponto/services/fechamento.py:2105` `app/ponto/management/commands/projecoes_vencidas.py:64` `app/ponto/services/ausencia.py:185` |
| `atualizado_em` | `auto_now` na criação, no recálculo com `save()` e na aprovação individual. Escrita explícita no outro ramo do recálculo, REGEN, restauração, reabertura da competência e nos dois invalidadores. `app/ponto/models.py:483` `app/ponto/services/fechamento.py:1171` `app/ponto/services/fechamento.py:1370` `app/ponto/services/fechamento.py:1387` `app/ponto/services/fechamento.py:1607` `app/ponto/services/fechamento.py:1642` `app/ponto/services/fechamento.py:1696` `app/ponto/services/fechamento.py:1758` `app/ponto/services/fechamento.py:1975` `app/ponto/services/fechamento.py:2039` | Frescor do retrato e registro e fuso da projeção na REGEN. `app/folha/retrato_folha.py:1425` `app/ponto/portas/regen_exportada.py:166` |

A REGEN e a foto E4B registram os três. O recálculo consulta a guarda e reconfirma na escrita da chave. A REGEN nominal consulta sob trava, e a restauração genérica veta a chave cadastrada. Os escritores que ainda atingem uma linha guardada sem veto são os dois atos de aprovação individual e reabertura de competência já listados na fila. A invalidação concorrente consulta a guarda, mas pode escrever com uma resposta vencida ou referente à empresa anterior. `app/ponto/portas/regen_exportada.py:148` `app/ponto/portas/regen_exportada.py:173` `app/chamados/services/foto_e4b.py:258` `app/chamados/services/foto_e4b.py:301` `app/ponto/services/fechamento.py:1084` `app/ponto/services/fechamento.py:1675` `app/ponto/services/fechamento.py:1970` `app/ponto/services/fechamento.py:2031`

**TXT confirma entre a resposta livre e o `UPDATE`.** Com empresa estável e os dois carimbos preenchidos, o sinal da escala deixa `(NULL, derivado anterior, hora do toque)`. A invalidação do derivado deixa `(previsto anterior, NULL, hora do toque)`. Se ambos escrevem, os dois ficam `NULL` e prevalece o toque do último `UPDATE`. Com a edição concluída antes de gerar o TXT, caem os mesmos carimbos e o toque antecede `gerado_em`, dado um relógio crescente. Na corrida, o toque pode ficar antes ou depois de `gerado_em`, pois o TXT recebe a data na criação e o invalidador amostra a hora antes de executar o SQL. Com TXT já visível ao juiz e empresa estável, a c11 preserva os três. A main direta invalidava nas três ordens. A frota da main já tinha pré-veto e também tinha uma janela entre sua consulta e a escrita. `app/ponto/services/fechamento.py:1970` `app/ponto/services/fechamento.py:2031` `app/folha/models.py:80` `app/folha/models.py:182` `x_1_diff.patch:16` `x_1_diff.patch:48`

**O que muda para os leitores.** Sem `previsto_em`, a prontidão troca o snapshot pela grade ao vivo quando usaria o snapshot. Sem `derivado_em`, a linha entra no recorte das vencidas e pode reduzir o teto da ausência sem fim. Entre “edição antes de gerar” e “TXT confirma durante a invalidação”, a diferença para os leitores é o toque. O frescor pode marcar `desatualizado` se o maior toque da competência cruzar `RetratoFolha.lavrado_em`. O vigia do TXT compara hashes. Leitor que compare diretamente `FechamentoMensal.atualizado_em` com `ExportacaoDominio.gerado_em` [nao verificado]. `app/folha/export.py:1176` `app/folha/export.py:1226` `app/ponto/services/fechamento.py:2080` `app/ponto/services/ausencia.py:185` `app/folha/retrato_folha.py:1425` `app/folha/export.py:785`

## Aprovação, empresa, erros e custo

- **`aprovar`.** O chamador de produção localizado carrega a instância persistida, usa outro objeto para a leitura das travas e chama a porta sem atribuir outro campo à instância original. O `save()` do modelo continua checando o status e encaminha `update_fields`. A trilha da aprovação pelo TXT é explícita na rota em lote. Dependência de sinal ou trilha do save inteiro [nao verificado]. `app/ponto/views.py:1494` `app/ponto/views.py:1504` `app/ponto/views.py:1539` `app/ponto/models.py:496` `app/folha/views.py:220`
- **Transferência e trava.** A perda específica da c10 desaparece nos casos testados, inclusive livre → livre durante o juiz, guardada → livre e derivado fora da chave. Os dois bloqueios acima cobrem ordens diferentes. A busca na cópia não localizou referência à variante sem espera em chamador, teste, docstring ou import. O diff contra a main deixa `travar_entrega` intacto. Os chamadores mantêm o contrato de abrir transação, esperar pelo `FOR NO KEY UPDATE`, registrar Empresa na ordem da transação e receber `None` no sucesso. O teste novo usa essa trava para ocupar Empresa, enquanto os invalidadores seguem sem pedi-la. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:282` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:346` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:385` `app/folha/export.py:599` `app/folha/views.py:134` `x_1_diff.patch:1` `x_9_red.txt:27`
- **Empresa e recorte.** O previsto lê a FK atual na pré-seleção, alcança todas as competências já carimbadas do colaborador e consulta o juiz só nas chaves da guarda. O derivado relê o cadastro para escolher o corte e consulta pela empresa relida em cada competência tocada com candidata. A frota agrupa por uma releitura própria. O recálculo recebe mês e ano explícitos, usa a empresa carregada e, na escrita da chave, volta a ler a empresa sob trava de Colaborador e recusa `empresa_alterada` se ela mudou. Com o mesmo cadastro e a mesma competência, o último TXT revogado sem substituta libera os três caminhos, ainda que exista TXT antigo sem revogação. Sem mensal, os invalidadores afetam zero e dispensam o juiz. O recálculo consulta mesmo sem mensal, devolve ausência de resposta na leitura padrão guardada e pode criar a linha se a escrita estiver livre e dentro do universo. `app/ponto/services/fechamento.py:1960` `app/ponto/services/fechamento.py:2013` `app/ponto/services/fechamento.py:2028` `app/ponto/portas/celula.py:127` `app/ponto/services/fechamento.py:766` `app/ponto/services/fechamento.py:833` `app/ponto/services/fechamento.py:1084` `app/ponto/services/fechamento.py:1105` `app/ponto/services/fechamento.py:1171` `app/folha/export.py:700`
- **Erro e paridade.** No previsto, erro do juiz reverte o bloco inteiro do invalidador e chega ao aviso do sinal, com o ato da escala fora desse rollback. No derivado, erro na releitura inicial avisa e retorna zero. Erro no juiz reverte só a competência, avisa com a chave e segue somando as bem-sucedidas. `somente_leitura` faz `count()` sobre o mesmo queryset da escrita. A igualdade vale para o mesmo estado, e duas chamadas separadas podem observar commits diferentes. `app/ponto/services/fechamento.py:1965` `app/escala/signals.py:145` `app/ponto/services/fechamento.py:2013` `app/ponto/services/fechamento.py:2023`
- **Custo por `post_save`.** Com a única chave atual, sobre o `UPDATE` da main, são **+1 `SELECT`** sem candidata, **+5** com candidata sem histórico de TXT e **+6** com histórico vigente ou revogado. É uma pré-seleção mais quatro ou cinco consultas da guarda. Com mapa vazio, são **+0 `SELECT`**. Some o controle de transação ou savepoint. Em lote, o custo soma por `save()` ou `create()`, inclusive quando o mesmo colaborador dispara o sinal mais de uma vez. O `QuerySet.update()` de vigência dispensa o sinal. Os selos inspecionados do gerador e da batida criam o vínculo fora da captura. Estouro de outro teto e custo medido [nao verificado]. `app/ponto/services/fechamento.py:39` `app/ponto/services/fechamento.py:1841` `app/ponto/services/fechamento.py:1965` `app/folha/models.py:203` `app/colaboradores/services/vinculo.py:285` `app/colaboradores/services/vinculo.py:639` `app/escala/tests/test_gerador_lote.py:19` `app/ponto/tests/test_selo_chokepoint_escrita.py:338`

## Gravado, provas e classes de falha

**09 exportada.** Onde a guarda é aplicada, a invalidação preserva a linha. Nas janelas descritas, o diff pode mudar o gravado de controle. `lavrar_dias_pagos` inclui previsto e derivado no hash e exclui o toque. A REGEN e `carimbo_gravado` excluem os três. Os invalidadores escrevem só carimbos, sem recalcular valor, escrever `DiaPago` ou alterar conteúdo do TXT. Há mudança no recorte operacional da frota e na continuação após erro. O laudo anterior reporta 604 de 607 protegidas, três livres, duas candidatas a previsto e zero a derivado. A sonda primária e o efeito em produção da c11 ficam [nao verificado]. `app/ponto/services/fechamento.py:1975` `app/ponto/services/fechamento.py:2039` `app/ponto/portas/celula.py:127` `app/ponto/management/commands/lavrar_dias_pagos.py:68` `app/ponto/portas/regen_exportada.py:37` `app/ponto/management/commands/carimbo_gravado.py:29` `x_3_laudo_c10.md:63`

**Mordida dos testes.** O anexo reporta **101 testes verdes** na candidata. Os seis testes novos de transferência aparecem vermelhos sob `m8`, `m9` ou `m10`. As asserções exigem uma linha afetada ou contada, que é justamente o que o filtro antigo ou o `continue` perde. Os demais REDs atingem os vetos dos dois campos, a aprovação com instância antiga e seu toque, os savepoints, a continuação após erro e os dois comportamentos da frota. A transferência **anterior** à entrada tem um controle mais fraco. `m7` derruba o teste do corte, mas o anexo não mostra RED no teste que apenas transfere antes e usa um dia comum aos dois cortes. TXT fora da chave é controle, e a prova de ausência de candidata usa um mensal com os carimbos já nulos. O teste de Empresa guardada ocupada pode carregar a alteração do primeiro subteste para o segundo. O RED que falta para os bloqueios é a frota com **destino também guardado** e a frota com **troca de corte depois do agrupamento**. As falhas exatas de cada execução e uma execução independente ficam [nao verificado]. `x_9_red.txt:1` `x_9_red.txt:16` `x_9_red.txt:25` `x_9_red.txt:27` `x_9_red.txt:35` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:113` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:137` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:170` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:181` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:346` `app/ponto/tests/test_previsto_zerado_sem_guarda.py:401`

**Classes que já reprovaram.** A decisão de entrega segue no K6 e a da célula no K9. A escrita segue na porta do mensal, e o intervalo usa o calendário oficial. O erro de agrupamento vem de duas leituras do cadastro em momentos diferentes. O relógio do toque continua amostrado na escrita, com a janela diante do TXT descrita na fila. Os campos mantêm seus sentidos de frescor do previsto, frescor da derivação e toque da linha. A ordem antiga de trava e as lacunas dos selos ficaram registradas acima. `app/core/juizes.py:352` `app/core/juizes.py:362` `app/core/portas.py:503` `app/ponto/services/dia_pago.py:748` `app/ponto/portas/celula.py:127` `app/ponto/services/fechamento.py:1975` `app/ponto/models.py:457` `app/ponto/models.py:483`

Os seis blobs alterados conferem com os índices do diff fornecido. O vínculo com o commit Git inteiro, a suíte completa e a produção ficam [nao verificado]. `x_1_diff.patch:1` `x_9_red.txt:1` [nao verificado]

## 17/12 09:29 · sessao 682e31e5222b · LASTRO-PARTE-2-FILA-OPUS · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e pelo Opus verificador | onde: app/core/tests/testes_sem_relogio.txt:15

O diff remove apenas as entradas `api/tests/test_dia_do_colab.py` e `api/tests/test_diagnostico_escala.py`. O contador acompanha o tamanho da lista, conforme o cabeçalho. [app/core/tests/testes_sem_relogio.txt:15](/home/ronald/wt-codex-lastro-parte-2-fila-opus-092815/app/core/tests/testes_sem_relogio.txt:15) · [app/core/tests/testes_sem_relogio.txt:3](/home/ronald/wt-codex-lastro-parte-2-fila-opus-092815/app/core/tests/testes_sem_relogio.txt:3)

Na prova em memória, `lista − soltos` retornou os dois arquivos antes da edição e `[]` depois. `soltos − lista` retornou `[]` nos dois casos. [app/core/tests/test_selo_teste_sem_relogio.py:67](/home/ronald/wt-codex-lastro-parte-2-fila-opus-092815/app/core/tests/test_selo_teste_sem_relogio.py:67)

O mutante recolocou as duas entradas em memória. `test_a_lista_so_encolhe` voltou a falhar com os dois caminhos. [app/core/tests/test_selo_teste_sem_relogio.py:74](/home/ronald/wt-codex-lastro-parte-2-fila-opus-092815/app/core/tests/test_selo_teste_sem_relogio.py:74)

A prova executou os métodos do selo com `unittest.TestCase` no lugar da classe base do Django. Suíte completa após a edição [nao verificado]. [nao verificado]

## 17/12 09:14 · sessao adc63145dfd0 · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: verde | proximo: Code conferir a suíte e os REDs | onde: app/folha/tests/test_retrato_folha_quadros.py:214

A varredura agora lê atribuições simples e anotadas a `causa`, colhe os dois resultados do ternário e ignora o texto da condição. Expressões desconhecidas falham com a linha e o tipo do nó da AST. A fonte de teste é opcional. O diff ficou restrito a [app/folha/tests/test_retrato_folha_quadros.py:214](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:214). [nao verificado]

Rodei os testes de `CausaExaustivaTest` e `MotivoExaustivoTest` em memória, sem banco, com `unittest.TestCase` no lugar de `SimpleTestCase` e o mapa real. Antes da cura, com a entrada opcional já disponível, falharam os cinco testes novos, com oito falhas contando os subtestes. Depois da cura, os 11 testes passaram. Cada um dos seis mutantes produziu as falhas esperadas. A execução do módulo completo pelo Django e a certificação estão [nao verificado]. [CausaExaustivaTest:307](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:307) · [MotivoExaustivoTest:360](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:360) [nao verificado]

| Item | Arquivo:linha | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| Atribuição simples | [test_retrato_folha_quadros.py:256](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:256) | [`test_colhe_causa_de_atribuicao_simples`:315](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:315) | [Selo de cobertura do mapa:346](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:346) |
| Atribuição anotada | [test_retrato_folha_quadros.py:251](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:251) | [`test_colhe_causa_de_atribuicao_anotada`:318](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:318) | [Selo de cobertura do mapa:346](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:346) |
| Segunda ponta do ternário | [test_retrato_folha_quadros.py:233](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:233) | [`test_colhe_causa_da_segunda_ponta_do_ternario`:322](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:322) | [Selo de cobertura do mapa:346](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:346) |
| Condição do ternário | [test_retrato_folha_quadros.py:231](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:231) | [`test_texto_da_condicao_do_ternario_nao_e_causa`:326](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:326) | [Selo de cobertura do mapa:346](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:346) |
| Expressão desconhecida | [test_retrato_folha_quadros.py:241](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:241) | [`test_valor_de_causa_desconhecido_acusa_a_linha`:330](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:330) | [Selo de cobertura:346](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:346) e [selo de chaves excedentes:353](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:353) |
| Causa nova só na parcial | [causas.py:156](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/causas.py:156) | [`test_toda_causa_da_fonte_esta_no_mapa`:346](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:346) | [`_tipo_cru` consulta `TIPO_POR_CAUSA`:427](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/retrato_folha.py:427) |

### Patches dos mutantes

**M1. Remove a leitura de atribuições a `causa`.** O teste de atribuição simples falhou porque `nova_simples` sumiu do conjunto. [test_retrato_folha_quadros.py:315](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:315) [nao verificado]

```diff
--- a/app/folha/tests/test_retrato_folha_quadros.py
+++ b/app/folha/tests/test_retrato_folha_quadros.py
@@ -253,9 +253,7 @@
             for _alvo in _alvos:
                 if not isinstance(_alvo, ast.Name):
                     continue
-                if _alvo.id == 'causa':
-                    _colher(_no.value)
-                elif _alvo.id == 'DA_REGUA' and isinstance(_no.value, ast.Dict):
+                if _alvo.id == 'DA_REGUA' and isinstance(_no.value, ast.Dict):
                     for _valor in _no.value.values:
                         _colher(_valor)
     return _out
```

**M2. Lê só a primeira ponta do ternário.** O teste da segunda ponta falhou pela falta de `nova_segunda`. [test_retrato_folha_quadros.py:322](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:322) [nao verificado]

```diff
--- a/app/folha/tests/test_retrato_folha_quadros.py
+++ b/app/folha/tests/test_retrato_folha_quadros.py
@@ -230,7 +230,6 @@
             return
         if isinstance(_valor, ast.IfExp):
             _colher(_valor.body)
-            _colher(_valor.orelse)
             return
         if isinstance(_valor, ast.Name) and _valor.id == 'causa':
             return
```

**M3. Descarta silenciosamente expressões desconhecidas.** Os quatro subtestes falharam pela ausência do `AssertionError` esperado com `linha 2: Call`. [test_retrato_folha_quadros.py:330](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:330)

```diff
--- a/app/folha/tests/test_retrato_folha_quadros.py
+++ b/app/folha/tests/test_retrato_folha_quadros.py
@@ -238,8 +238,7 @@
                 and isinstance(_valor.value, ast.Name) and _valor.value.id == 'DA_REGUA'
                 and isinstance(_valor.slice, ast.Name) and _valor.slice.id == 'cls'):
             return
-        raise AssertionError(f'Valor de causa desconhecido na linha {_valor.lineno}: '
-                             f'{type(_valor).__name__}')
+        return
 
     for _no in ast.walk(ast.parse(fonte)):
         if isinstance(_no, ast.keyword) and _no.arg == 'causa':
```

**M4. Cria uma causa só em `_classificar_com_parcial`.** Injetei a fonte mutada em memória. O selo da base passou. Com a cura, o mesmo selo falhou e listou `causa_nova_so_na_parcial` entre as causas sem tipo. [causas.py:156](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/causas.py:156) · [test_retrato_folha_quadros.py:346](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:346) [nao verificado]

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -153,7 +153,7 @@
     elif not furos and (cadastro_apagado or sem_apuracao_previstos):
         causa = 'indeterminado'  # (v)
     elif not furos and 1 <= len(orfas) <= 2:
-        causa = 'orfa_isolada'  # (vi)
+        causa = 'causa_nova_so_na_parcial'  # (vi)
     elif not furos and not orfas and any(
         (dias[data].get('minutos_realizados') or 0) > 0 for data in previstos
     ):
```

**M5. Colhe o literal da condição como causa.** O teste da condição falhou pela presença indevida de `texto_da_condicao`. [test_retrato_folha_quadros.py:326](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:326) [nao verificado]

```diff
--- a/app/folha/tests/test_retrato_folha_quadros.py
+++ b/app/folha/tests/test_retrato_folha_quadros.py
@@ -229,6 +229,8 @@
             _out.add(_valor.value)
             return
         if isinstance(_valor, ast.IfExp):
+            if isinstance(_valor.test, ast.Constant) and isinstance(_valor.test.value, str):
+                _colher(_valor.test)
             _colher(_valor.body)
             _colher(_valor.orelse)
             return
```

**M6. Remove só a leitura de atribuições anotadas.** O teste de atribuição anotada falhou pela falta de `nova_anotada`. O subteste da expressão desconhecida em atribuição anotada também falhou. [test_retrato_folha_quadros.py:318](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:318) · [test_retrato_folha_quadros.py:330](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-090949/app/folha/tests/test_retrato_folha_quadros.py:330) [nao verificado]

```diff
--- a/app/folha/tests/test_retrato_folha_quadros.py
+++ b/app/folha/tests/test_retrato_folha_quadros.py
@@ -248,9 +248,8 @@
             for _chave, _valor in zip(_no.keys, _no.values):
                 if isinstance(_chave, ast.Constant) and _chave.value == 'causa':
                     _colher(_valor)
-        elif isinstance(_no, (ast.Assign, ast.AnnAssign)) and _no.value is not None:
-            _alvos = _no.targets if isinstance(_no, ast.Assign) else (_no.target,)
-            for _alvo in _alvos:
+        elif isinstance(_no, ast.Assign):
+            for _alvo in _no.targets:
                 if not isinstance(_alvo, ast.Name):
                     continue
                 if _alvo.id == 'causa':
```

## 17/12 09:08 · sessao 114c9b7e841b · FILA-LIVRE · leitura · origem=Code

RESUMO: nenhuma OBRA JA confirmada | proximo: medir quem fica sem retrato na competência aberta | onde: app/docs/BACKLOG.md:2626

A lista de **OBRA JA** ficou vazia. As falhas com alcance demonstrado cruzam arquivos em voo ou dependem de um corte registrado. Para o texto técnico do Retrato, a correção cabe num único partial, mas o alcance ainda está [nao verificado]. O corte de entrada pede pessoas e dias medidos. `CLAUDE.md:233` · `app/docs/BACKLOG.md:2626` · `app/templates/folha/_retrato_lista.html:17`

| Candidata | Veredito e o que o código já faz | Quanto afeta, menor correção e arquivos |
|---|---|---|
| **Retrato aceita empresa fora do seletor** · `app/docs/BACKLOG.md:2633` | **TRAVADA POR `ui-setas-classe`.** O seletor usa `empresas_visiveis()`, que exclui empresas inativas ou de diagnóstico. O recorte consulta a empresa pelo PK fora desse conjunto. Tela e PDF leem o mesmo recorte. `app/colaboradores/queries.py:78` · `app/folha/views_retrato.py:149–166,252–260,394` | Sonda de leitura que compare o conjunto de empresas de `_recorte_da_barra` com `empresas_visiveis()` nas competências abertas e conte empresas e colaboradores fora do conjunto. Acessos efetivos [nao verificado]. Resolver a empresa no conjunto já carregado, antes de gravar a preferência. `app/folha/views_retrato.py`, **única**. `app/folha/views_retrato.py:149–166` |
| **Saldo de rescisão lê fechamento fora do universo** · `app/docs/BACKLOG.md:2378,2385` | **TRAVADA POR arquivos em voo e alcance em exportadas.** A aprovação selecionada grava os PKs abertos que recebeu. O leitor da rescisão pega o fechamento aprovado ou exportado mais recente. A lista mensal já consulta `universo_da_competencia`. `app/ponto/views.py:1136–1137,1386` · `app/ponto/services/fechamento.py:1590–1598` · `app/folha/services/rescisao.py:71–84` | O BACKLOG registra **8 de 475 fechamentos** fora do universo. Pessoas distintas e diferença de saldo [nao verificado]. Sonda `saldo_banco_da_rescisao` e `universo_da_competencia` nas rescisões, contando fechamentos divergentes e saldos diferentes, com exportados identificados. O encaixe é usar o universo existente na aprovação e na escolha do saldo, após delimitar o ramo exportado. `app/ponto/views.py` e `app/folha/services/rescisao.py`, **única**. `app/docs/BACKLOG.md:2385` |
| **Troca de posto pode ser desfeita por edição concorrente** · `app/docs/BACKLOG.md:3327`, itens 2 e 4 | **TRAVADA POR `desligado-porta-do-chamado`.** Posto e trilha já são gravados no mesmo bloco atômico. A edição geral ainda salva o cadastro inteiro, inclusive o posto lido antes. Na resposta HTMX, a renderização vem depois da gravação. `app/colaboradores/views.py:364–367,395–407,1447–1448` · `app/colaboradores/services/colaborador.py:152–161` | Sonda pela leitura de `HistoricoVinculo` no universo das transferências, contando pessoas cujo posto atual diverge do último posto registrado; a divergência sozinha não prova corrida. Frequência de falha de renderização [nao verificado]. Na edição geral, gravar só os campos do formulário pela porta `gravar`. `app/colaboradores/views.py`, **dupla**. `app/colaboradores/services/colaborador.py:126–136` |
| **HJ-071, declaração sem horário no espelho** · `app/docs/BACKLOG.md:3422` | **TRAVADA POR `hj-071-072849`.** `Ausencia` já guarda as duas pontas e o montador entrega a ausência associada ao dia. O chip web mostra tipo e estado. O PDF acrescenta a palavra do dia às observações. `app/ponto/models.py:771–775` · `app/ponto/services/espelho.py:868` · `app/templates/ponto/espelho.html:206` · `app/relatorios/pdf_espelho.py:625–626` | O BACKLOG registra **14 pessoas e 19 dias**. Sonda `espelho_do_colab` nas competências abertas com declarações que têm ambas as pontas, contando dias e pessoas cujo intervalo fica oculto. Exibir o intervalo já carregado no dia do turno. `app/templates/ponto/espelho.html` e `app/relatorios/pdf_espelho.py`, **única**. `app/docs/BACKLOG.md:3422` · `app/ponto/services/espelho.py:1246` |
| **Saída de turno de 24 h com data da entrada** · `app/docs/BACKLOG.md:2605` | **TRAVADA POR `desligado-porta-do-chamado`**, além da medida pedida na fila. A autoridade reconhece pontas iguais como turno que cruza a meia-noite, mas o teste fixa a saída nominal no dia da entrada. A origem da pergunta usa esse instante para montar o texto gravado. `app/escala/servico_jornada.py:104–111` · `app/escala/tests/test_lampadas_turno_de_24h.py:39–41` · `app/chamados/juizes.py:1110–1124` · `app/chamados/models.py:3558–3566` | Sonda `instantes_dos_marcos_para_texto` nas perguntas vivas de saída com pontas iguais e competência aberta, contando textos datados em D e pessoas distintas. Incidência [nao verificado]. Usar o fim do turno já previsto na composição do texto. `app/chamados/juizes.py`, **dupla**. `app/escala/servico_jornada.py:69–101` |
| **Reabrir oferecido a quem recebe recusa** · `app/docs/BACKLOG.md:2708,2826` | **TRAVADA POR corte próprio e `desligado-porta-do-chamado`.** O detalhe local oferece `aberto` ao gestor. A matriz veta `resolvido → aberto` ao perfil comum. A ação pode enviar a resposta antes de tentar mudar o estado. O modal do fio já omite essa opção. `app/templates/chamados/detalhe_local.html:384–395` · `app/chamados/catalogo/motor.py:98–105,142–155` · `app/chamados/services/acoes_chamado.py:306–332` · `app/templates/chamados/partials/modal_fio.html:707–712` | Sonda `pode_transicionar('aberto', perfil)` nos chamados que alimentam o detalhe local, por estado e perfil de gestor, contando opções oferecidas e vetadas. Tentativas reais [nao verificado]. Publicar no contexto a resposta da própria matriz para filtrar a opção. `app/chamados/services/acoes_chamado.py` e `app/templates/chamados/detalhe_local.html`, **dupla**. `app/chamados/models.py:132–145` |
| **HJ-073, “Decidir” pode abrir sem ato disponível ao supervisor** · `app/docs/BACKLOG.md:3423` | **TRAVADA POR censo, F0 e arquivo em voo.** `alvos_disponiveis_no_fio` já verifica se há formulário, mas o ramo `decidir` usa uma regra de estado e de tipo de chamado que não recebe o perfil. Falha para uma causa específica [nao verificado]. `app/chamados/services/fio.py:400–407,435–444` · `app/docs/BACKLOG.md:3417,3423` | Sonda `alvos_disponiveis_no_fio` sobre os chamados acionáveis da janela aberta, cruzando causa e perfil real de supervisor com a permissão da porta, e contando divergências. Se houver saldo, condicionar a oferta à permissão existente. `app/chamados/services/fio.py`, **dupla**, como ponto inicial. `app/chamados/services/fio.py:400–444` |
| **Retrato “todas” usa a janela da primeira empresa** · `app/docs/BACKLOG.md:2631` | **TRAVADA POR `ui-setas-classe`.** A abertura para uma empresa usa sua própria referência. Em “todas”, a primeira empresa define o mês e o ano padrão para o conjunto. `app/folha/views_retrato.py:161–166,179–194` | Sonda `janela_atual` para todas as empresas visíveis nos dias de virada, contando empresas e pessoas cuja competência padrão diverge da exibida. Incidência [nao verificado]. Perguntar à mesma função por empresa no recorte padrão. `app/folha/views_retrato.py`, **única**. `app/ponto/janelas.py:72` · `app/folha/views_retrato.py:181–194` |
| **Retrato parcial esconde empresa sem foto** · `app/docs/BACKLOG.md:2632` | **TRAVADA POR `ui-setas-classe`.** `frescor_dos_retratos` já devolve `nunca lavrado`. A view filtra os avisos pelas empresas que têm foto e, assim, descarta justamente esse caso. `app/folha/retrato_folha.py:1399–1438` · `app/folha/views_retrato.py:210–214` | Sonda `frescor_dos_retratos` nas competências abertas em “todas”, contando empresas e pessoas sem foto que ficam sem aviso. Incidência [nao verificado]. Recortar o aviso pelas empresas selecionadas e exibir o estado existente na barra. `app/folha/views_retrato.py` e `app/templates/folha/_retrato_barra.html`, **única**. `app/folha/views_retrato.py:166,210–214` · `app/templates/folha/_retrato_barra.html:19–22` |
| **Retrato sem foto mostra comando de terminal ao DP** · `app/docs/BACKLOG.md:2626` | **MEDIR ANTES.** O comando aparece sempre que `tem_retrato` é falso, na página inteira e no parcial. A leitura de frescor já nomeia a situação em linguagem de tela. `app/templates/folha/_retrato_lista.html:17–21` · `app/templates/folha/retrato_folha.html:53` · `app/templates/folha/_retrato_parcial.html:7` · `app/folha/retrato_folha.py:1444–1453` | Sonda `frescor_dos_retratos` nas competências abertas, cruzando os recortes inteiramente sem foto com `universo_da_competencia` e contando empresas e pessoas distintas. Alcance [nao verificado]. Se passar pelo corte, deixar no aviso só a falta do retrato para a competência. `app/templates/folha/_retrato_lista.html`, **única**. `app/ponto/services/fechamento.py:505` · `app/templates/folha/_retrato_lista.html:17–21` |

**Censo de leitores e escritores.** Nenhuma linha recebeu `OBRA JA`. A mão indicada vale para os arquivos propostos em cada linha. `CLAUDE.md:233–238` · `bin/mao_unica.py:199–237`

**JA FAZ, com prova na cópia**

- `app/docs/BACKLOG.md:1965` — O carimbo da convenção já vem das réguas usadas por fatia e aparece no espelho web e no PDF. `app/ponto/services/espelho.py:981,1375–1380` · `app/templates/ponto/espelho.html:28` · `app/relatorios/pdf_espelho.py:413–415`
- `app/docs/BACKLOG.md:2624` — A confirmação online já mostra o tipo e o horário da resposta do servidor e distingue toque ignorado de registro confirmado. `app/api/views_core.py:782–798` · `app/templates/ponto/bater_ponto_v2.html:167–176,366–372`
- `app/docs/BACKLOG.md:1787` — O texto do caderno já acompanha a porta: pedido igual reaproveita o job em curso e abre outro depois que ele termina. `app/relatorios/lote_espelho.py:92–105` · `app/templates/relatorios/_lote_espelho_progresso.html:73–80`
- `app/docs/BACKLOG.md:1789` — A tela de aplicações já explica o piso legal por empate e por falta de convenção vigente. `app/templates/core/config/aplicacoes.html:42–52`

**Leitura até `app/docs/BACKLOG.md:3450`, fim da cópia.** Como o laudo anterior já chegava ali, percorri o índice do bloco OBRAS na ordem de `app/docs/BACKLOG.md:721–2958` e reabri os recortes de triagem, BO, devolutiva e UI. A devolutiva de `app/docs/BACKLOG.md:2861–2862` registra rascunhos prontos. As passagens fora dos recortes, a incidência atual em produção e a correspondência Git da cópia com o hash informado ficam [nao verificado].

## 17/12 09:05 · sessao 3eb86d3894c7 · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code executar os testes sem banco na base, na cura e com os seis mutantes | onde: app/chamados/tests/test_rotulo_do_estado_um_nome.py:5

As três telas agora mostram o texto e o `title` de `rotulo_para_pessoa` via `|espera`. O filtro do histórico conserva os quatro valores e distingue `Encerrado · Resolvido` de `Encerrado · Fechado`. A pauta do DP diz `ja encerrado`. O censo em `app/` fora dos testes encontrou `get_status_local_display` apenas no registro do backlog. A busca nos testes existentes não encontrou cobrança pela grafia antiga nas três telas. `app/chamados/services/verbos.py:162`, `app/chamados/templatetags/chamados_tags.py:73`, `app/chamados/templatetags/chamados_tags.py:87`, `app/relatorios/views.py:799`, `app/chamados/services/resposta_tardia.py:64`, `app/docs/BACKLOG.md:2709`, `app/chamados/tests/test_item21_a_tela_rotula_por_chamado.py:28`, `app/colaboradores/tests/test_rbac_aliases_s100.py:100`

| Item | Arquivo:linha | Teste que cobra em `app/chamados/tests/test_rotulo_do_estado_um_nome.py` | Quem mais lê |
|---|---|---|---|
| Cartão | `app/templates/chamados/partials/_card_atendimento.html:18` | `test_cartao_mostra_rotulo_e_title` :37 | Pendências e Solicitações em `app/templates/chamados/meu_atendimento.html:127` e `:144` |
| Painel da justificativa | `app/templates/ponto/partials/painel_justificativa.html:79` | `test_painel_da_justificativa_mostra_rotulo_e_title` :43 | View em `app/ponto/views.py:1764` |
| Linha do histórico | `app/templates/relatorios/historico_chamados.html:122` | `test_linha_do_historico_mostra_rotulo_e_title` :49 | View em `app/relatorios/views.py:820` |
| Opções do filtro | `app/templates/relatorios/historico_chamados.html:57` | `test_filtro_do_historico_usa_rotulo_da_linha` :65 | Busca por `status_local` em `app/relatorios/views.py:800` |
| Distinção entre encerrados | `app/chamados/templatetags/chamados_tags.py:94` | `test_filtro_do_historico_distingue_os_encerrados_pelo_title` :72 | Seletor em `app/templates/relatorios/historico_chamados.html:57` |
| Pauta tardia | `app/chamados/services/resposta_tardia.py:64` | `test_pauta_tardia_usa_rotulo_da_pessoa` :86 | Resposta do colaborador em `app/chamados/views.py:1054` e pauta para o DP em `app/chamados/services/resposta_tardia.py:66` |

A sintaxe dos três arquivos Python passou, `git diff --check` passou e os seis patches passaram em `git apply --check`. O Python local parou no import do Django. Resultado dos testes na base, na cura e com os mutantes: **[nao verificado]**. `app/manage.py:11`, `app/requirements.txt:13`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:5`

### Mutantes RED-CERTO

**1. Cartão volta a exibir o texto cru.** O teste deve encontrar `Aberto` onde espera `Com o DP`. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:37`, `app/chamados/models.py:42`, `app/chamados/services/verbos.py:115`

```diff
--- a/app/templates/chamados/partials/_card_atendimento.html
+++ b/app/templates/chamados/partials/_card_atendimento.html
@@ -21,7 +21,7 @@
         {% elif chamado.status_local == 'em_analise' %}background:#fef9c3;color:#854d0e;
         {% elif chamado.status_local == 'resolvido' %}background:#dbeafe;color:#1e40af;
         {% else %}background:#f1f5f9;color:#64748b;{% endif %}">
-        {{ esp.0 }}
+        {{ chamado.get_status_local_display }}
       </span>
       {% endwith %}
     </div>
```

**2. Painel da justificativa volta a exibir o texto cru.** O teste compara o texto do estado, mesmo com o `title` presente. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:28`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:43`

```diff
--- a/app/templates/ponto/partials/painel_justificativa.html
+++ b/app/templates/ponto/partials/painel_justificativa.html
@@ -77,7 +77,7 @@
     <div style="background:#f0f6ff;border-radius:8px;padding:10px 12px;margin-bottom:12px;">
       <div style="font-weight:600;color:#0f172a;">Chamado #{{ chamado.pk }} — {{ chamado.assunto|default:chamado.titulo }}</div>
       {% with esp=chamado.status_local|espera %}
-      <div style="color:#64748b;font-size:11px;margin-top:2px;"><span title="{{ esp.1 }}">{{ esp.0 }}</span> · {{ chamado.get_urgencia_display }}</div>
+      <div style="color:#64748b;font-size:11px;margin-top:2px;"><span title="{{ esp.1 }}">{{ chamado.get_status_local_display }}</span> · {{ chamado.get_urgencia_display }}</div>
       {% endwith %}
       <a href="{% url 'chamados:painel_gestao' %}?colab={{ colab.pk }}" target="_blank"
          style="font-size:11px;color:#0078d4;text-decoration:none;display:inline-block;margin-top:6px;">
```

**3. Linha do histórico volta a exibir o texto cru.** O teste compara o texto da linha com o rótulo da pessoa para cada estado. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:28`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:49`

```diff
--- a/app/templates/relatorios/historico_chamados.html
+++ b/app/templates/relatorios/historico_chamados.html
@@ -120,7 +120,7 @@
             <div style="font-size:11px;color:#64748b;margin-top:3px;">
               <span style="display:inline-block;padding:2px 8px;background:#eff6ff;color:#0078d4;border-radius:4px;font-weight:600;">{{ c.area|default:"—" }}</span>
               {% with esp=c.status_local|espera %}
-              <span title="{{ esp.1 }}" style="display:inline-block;padding:2px 8px;background:#f1f5f9;color:#475569;border-radius:4px;margin-left:4px;">{{ esp.0 }}</span>
+              <span title="{{ esp.1 }}" style="display:inline-block;padding:2px 8px;background:#f1f5f9;color:#475569;border-radius:4px;margin-left:4px;">{{ c.get_status_local_display }}</span>
               {% endwith %}
               {% if c.modulo_origem %}<span style="margin-left:8px;color:var(--hx-slate-500);">{{ c.modulo_origem }}</span>{% endif %}
             </div>
```

**4. Filtro volta às opções escritas à mão.** O teste espera `Com o DP` e `Em apuracao` nos valores existentes. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:65`, `app/chamados/services/verbos.py:115`

```diff
--- a/app/templates/relatorios/historico_chamados.html
+++ b/app/templates/relatorios/historico_chamados.html
@@ -54,10 +54,10 @@
         <label style="font-size:11px;color:#64748b;font-weight:600;display:block;margin-bottom:4px;">Status</label>
         <select name="status" style="width:100%;padding:6px 10px;border-radius:8px;border:1px solid #e2e8f0;font-size:12px;background:white;">
           <option value="">Todos</option>
-          {% opcoes_status_historico as opcoes_status %}
-          {% for status, texto in opcoes_status %}
-            <option value="{{ status }}" {% if f_status == status %}selected{% endif %}>{{ texto }}</option>
-          {% endfor %}
+          <option value="aberto"     {% if f_status == 'aberto' %}selected{% endif %}>Aberto</option>
+          <option value="em_analise" {% if f_status == 'em_analise' %}selected{% endif %}>Em análise</option>
+          <option value="resolvido"  {% if f_status == 'resolvido' %}selected{% endif %}>Resolvido</option>
+          <option value="fechado"    {% if f_status == 'fechado' %}selected{% endif %}>Fechado</option>
         </select>
       </div>
 
```

**5. As duas opções encerradas ficam com o mesmo texto.** O teste exige o `title` de cada estado no texto visível da opção. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:72`

```diff
--- a/app/chamados/templatetags/chamados_tags.py
+++ b/app/chamados/templatetags/chamados_tags.py
@@ -91,8 +91,6 @@
     opcoes = []
     for status in ('aberto', 'em_analise', 'resolvido', 'fechado'):
         texto, title = rotulo_para_pessoa(status)
-        if status in ('resolvido', 'fechado'):
-            texto = f'{texto} · {title}'
         opcoes.append((status, texto))
     return opcoes
 
```

**6. Pauta tardia volta ao texto cru.** Para `resolvido`, o texto passa a dizer `ja resolvido` e o teste espera `ja encerrado`. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:86`, `app/chamados/models.py:44`, `app/chamados/services/verbos.py:118`

```diff
--- a/app/chamados/services/resposta_tardia.py
+++ b/app/chamados/services/resposta_tardia.py
@@ -61,7 +61,7 @@
         from chamados.services.verbos import rotulo_para_pessoa
         from pautas.services import escrever
         autor = User.objects.filter(is_superuser=True, is_active=True).order_by('pk').first()
-        rotulo, _ = rotulo_para_pessoa(chamado.status_local)
+        rotulo = chamado.get_status_local_display()
         pauta = escrever(
             autor_user=autor, destinatario_departamento='dp', ancora_tipo='chamado', ancora_id=str(chamado.pk),
             remetente_informado='ti',
```

## 17/12 08:57 · sessao 52e5aa10d623 · WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o recorte Django e os sete mutantes | onde: app/escala/services/fase_na_tela.py:182

A prévia busca folgas com margem de 31 dias em cada lado. Quando o mês tem uma folga cadastrada, a folga mais próxima está a no máximo 30 dias. O apoio dos testes deriva o mês da data examinada e continua conferindo todos os dias exibidos e os limites da consulta de células. Diff na cópia, sem commit. `app/escala/services/fase_na_tela.py:175` · `app/escala/models.py:1421` · `app/escala/models.py:1492` · `app/colaboradores/tests/test_fase_12x36_tela.py:406`

Com consultas e renderização substituídas em memória, os dois testes novos falharam na base porque a leitura diária indicava plantão e a prévia marcava folga. Os sete casos passaram com a correção, e cada mutante derrubou a asserção indicada abaixo. Os sete patches passaram em `git apply --check` sobre o arquivo final. O Python local falhou no import de `django.contrib`. Recorte Django e suíte [nao verificado]. `app/colaboradores/tests/test_fase_12x36_tela.py:15` · `app/colaboradores/tests/test_fase_12x36_tela.py:406` · `app/escala/services/fase_na_tela.py:182`

### Mutantes independentes

**Margem anterior de 1 dia.** Em 01/03/2026, a prévia perde a folga de 31/01, a 29 dias, e marca folga pela de 31/03, a 30 dias. `app/colaboradores/tests/test_fase_12x36_tela.py:428`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -180,5 +180,5 @@
     margem = datetime.timedelta(days=31)
     # Com folga no próprio mês, a mais próxima está a no máximo 30 dias.
-    folgas = folgas_do_periodo([ec.pk], primeiro - margem, ultimo + margem)
+    folgas = folgas_do_periodo([ec.pk], primeiro - datetime.timedelta(days=1), ultimo + margem)
     feriados = set()
     if not ec.trabalha_em_feriado and ec.tipo_escala.tipo_ciclo in ec.tipo_escala.CICLOS_FERIADO_VIRA_FOLGA:
```

**Margem seguinte de 1 dia.** Em 31/01/2026, a prévia perde a folga de 01/03, a 29 dias, e marca folga pela de 01/01, a 30 dias. `app/colaboradores/tests/test_fase_12x36_tela.py:433`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -180,5 +180,5 @@
     margem = datetime.timedelta(days=31)
     # Com folga no próprio mês, a mais próxima está a no máximo 30 dias.
-    folgas = folgas_do_periodo([ec.pk], primeiro - margem, ultimo + margem)
+    folgas = folgas_do_periodo([ec.pk], primeiro - margem, ultimo + datetime.timedelta(days=1))
     feriados = set()
     if not ec.trabalha_em_feriado and ec.tipo_escala.tipo_ciclo in ec.tipo_escala.CICLOS_FERIADO_VIRA_FOLGA:
```

**Sem margem anterior.** A prévia marca 01/10 como folga. `app/colaboradores/tests/test_fase_12x36_tela.py:420`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -180,5 +180,5 @@
     margem = datetime.timedelta(days=31)
     # Com folga no próprio mês, a mais próxima está a no máximo 30 dias.
-    folgas = folgas_do_periodo([ec.pk], primeiro - margem, ultimo + margem)
+    folgas = folgas_do_periodo([ec.pk], primeiro, ultimo + margem)
     feriados = set()
     if not ec.trabalha_em_feriado and ec.tipo_escala.tipo_ciclo in ec.tipo_escala.CICLOS_FERIADO_VIRA_FOLGA:
```

**Sem margem seguinte.** A prévia marca 31/10 como folga. `app/colaboradores/tests/test_fase_12x36_tela.py:424`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -180,5 +180,5 @@
     margem = datetime.timedelta(days=31)
     # Com folga no próprio mês, a mais próxima está a no máximo 30 dias.
-    folgas = folgas_do_periodo([ec.pk], primeiro - margem, ultimo + margem)
+    folgas = folgas_do_periodo([ec.pk], primeiro - margem, ultimo)
     feriados = set()
     if not ec.trabalha_em_feriado and ec.tipo_escala.tipo_ciclo in ec.tipo_escala.CICLOS_FERIADO_VIRA_FOLGA:
```

**Sem limite do início.** O aviso de zero aparece quando o início proposto alcança o vínculo anterior. `app/colaboradores/tests/test_fase_12x36_tela.py:438`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -229,5 +229,5 @@
         plantao = {d for d in dias_mes if d in (plantoes_atuais if desde and d < desde else novo_mes)}
         if (ec_atual is not None and ec_atual.ativa and te.pk == ec_atual.tipo_escala_id
-                and desde is not None and desde >= ec_atual.data_inicio):
+                and desde is not None):
             dias_que_mudam = len(plantao ^ plantoes_atuais)
     else:
```

**Sem igualdade de tipo.** O aviso de zero aparece na troca de tipo com a mesma paridade. `app/colaboradores/tests/test_fase_12x36_tela.py:454`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -228,5 +228,5 @@
             plantoes_atuais = plantoes_do_vinculo_no_mes(ec_atual, mes, ano)
         plantao = {d for d in dias_mes if d in (plantoes_atuais if desde and d < desde else novo_mes)}
-        if (ec_atual is not None and ec_atual.ativa and te.pk == ec_atual.tipo_escala_id
+        if (ec_atual is not None and ec_atual.ativa
                 and desde is not None and desde >= ec_atual.data_inicio):
             dias_que_mudam = len(plantao ^ plantoes_atuais)
```

**Contagem sempre `None`.** O aviso de zero some nas duas datas do controle. `app/colaboradores/tests/test_fase_12x36_tela.py:461`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -230,5 +230,5 @@
         if (ec_atual is not None and ec_atual.ativa and te.pk == ec_atual.tipo_escala_id
                 and desde is not None and desde >= ec_atual.data_inicio):
-            dias_que_mudam = len(plantao ^ plantoes_atuais)
+            dias_que_mudam = None
     else:
         plantao = {d for d in dias_mes if (d in novo_mes if (desde is None or d >= desde)
```

## 17/12 08:57 · sessao 55ffd7a2067d · O122-ETAPA-2 · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte e os quatro RED | onde: app/escala/models.py:837

O `clean()` recusa dias fora de 0 a 6 e texto não numérico em todos os ciclos. A validação usa o leitor existente, que aceita espaços e vírgula sobrando. [app/escala/models.py:410](/home/ronald/wt-codex-o122-etapa-2-085109/app/escala/models.py:410) · [app/escala/models.py:837](/home/ronald/wt-codex-o122-etapa-2-085109/app/escala/models.py:837)

- **Cadastro e busca.** O teste exige que o wizard recuse `7` e `seg`, que a raiz inválida fique fora do cadastro e que lista e JSON ainda encontrem a escala válida pelo nome canônico. POST real, busca com banco e impacto em fixtures [nao verificado]. [app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:269](/home/ronald/wt-codex-o122-etapa-2-085109/app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:269) [nao verificado]
- **Clique antes do settle.** O teste clica no novo contador de A em `htmx:afterSwap` e cancela a navegação no `document`, depois da delegação. Na simulação, A seguiu aberta e guardada na candidata. Com m01, ficou aberta e saiu da memória. Chromium com HTMX real [nao verificado]. [app/escala/tests/test_o122_etapa2_clique.py:87](/home/ronald/wt-codex-o122-etapa-2-085109/app/escala/tests/test_o122_etapa2_clique.py:87) · [app/escala/tests/test_o122_etapa2_clique.py:201](/home/ronald/wt-codex-o122-etapa-2-085109/app/escala/tests/test_o122_etapa2_clique.py:201) [nao verificado]
- **Custo do JSON textual.** O teste compara um tipo personalizado com quatro. Na simulação com ORM substituído, a contagem de consultas a blocos ficou de 1 para 1 na candidata e subiu de 1 para 4 sem o prefetch, acima do teto de 2. Consultas reais [nao verificado]. [app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:397](/home/ronald/wt-codex-o122-etapa-2-085109/app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:397) [nao verificado]

**Mutante 1 — tirar o limite.** Na prova isolada, passaram os 21 subcasos na candidata. Na base, falharam os 21. Este mutante deixou `-1` e `7` passarem e falhou em 14 subcasos. [app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:35](/home/ronald/wt-codex-o122-etapa-2-085109/app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:35)

```diff
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -848,5 +848,5 @@
         if dias_preenchidos:
             dias = self._dias_trabalho_semana_set()
-            if dias is None or any(not 0 <= dia <= 6 for dia in dias):
+            if dias is None:
                 raise ValidationError(
                     "Dias de trabalho da semana devem ser números inteiros "
```

**Mutante 2 — aceitar texto não numérico.** Na prova isolada, este mutante deixou `seg` passar e falhou em 7 subcasos. [app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:35](/home/ronald/wt-codex-o122-etapa-2-085109/app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:35)

```diff
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -848,5 +848,5 @@
         if dias_preenchidos:
             dias = self._dias_trabalho_semana_set()
-            if dias is None or any(not 0 <= dia <= 6 for dia in dias):
+            if dias is not None and any(not 0 <= dia <= 6 for dia in dias):
                 raise ValidationError(
                     "Dias de trabalho da semana devem ser números inteiros "
```

**Mutante 3 — m01.** O clique no link passa a remover A dos grupos guardados. [app/templates/escala/tipos_lista.html:110](/home/ronald/wt-codex-o122-etapa-2-085109/app/templates/escala/tipos_lista.html:110)

```diff
--- a/app/templates/escala/tipos_lista.html
+++ b/app/templates/escala/tipos_lista.html
@@ -108,5 +108,5 @@
       resultado.addEventListener('click', evento => {
         const resumo = evento.target.closest('summary');
-        if (!resumo || evento.defaultPrevented || evento.target.closest('a, button')) return;
+        if (!resumo || evento.defaultPrevented) return;
         const grupo = resumo.parentElement;
         if (!grupo.matches(seletor)) return;
```

**Mutante 4 — tirar o prefetch dos blocos.** Cada tipo personalizado passa a carregar seus blocos separadamente na busca textual. [app/escala/views.py:139](/home/ronald/wt-codex-o122-etapa-2-085109/app/escala/views.py:139) · [app/escala/models.py:450](/home/ronald/wt-codex-o122-etapa-2-085109/app/escala/models.py:450)

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -136,8 +136,4 @@
         if tipos is None:
             tipos = {p['escala'].pk: p['escala'] for p in recorte}.values()
-            if not so_hora:
-                prefetch_related_objects(
-                    [t for t in tipos if t.tipo_ciclo == TipoEscala.CICLO_PERSONALIZADO], 'blocos_ciclo',
-                )
         if so_hora:
             tipos_encontrados = {t.pk for t in tipos if _hora_inicio_casa(hora, t.hora_inicio)}
```

## 17/12 08:57 · sessao b3ea139f99ae · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | bloqueia 8 | proximo: Code rodar os 8 casos com banco e conferir os REDs | onde: app/ponto/tests/test_par_pelo_turno_v6_volta22.py:56

Implementei o recorte da volta 22. **33 testes sem banco passaram.** Cada um dos seis testes novos falhou contra a base e voltou a falhar com seu mutante aplicado em memória. A execução com banco, a comparação com a suíte da volta 20, Ruff e mypy ficam **[nao verificado]**. A certificação cabe ao Code e ao opus verificador. `app/ponto/tests/test_par_pelo_turno_v6_volta22.py:56` · `app/ponto/tests/test_e3_nb_impressao_memoria.py:159` · `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:69`

### Censo da entrega

| Decisão | Onde | Prova | Quem mais lê |
|---|---|---|---|
| 1. C9 e plano B | `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:354` e `:494` | Mensal, diária `motor`, indicador e snapshot antes e depois do SIM. PKs e dias donos com e sem atas. Execução **[nao verificado]**. | `app/ponto/services/fechamento.py:1466`, `app/escala/services/cadastro_realidade.py:430`, `app/ponto/management/commands/plano_b_no_dinheiro.py:158` |
| 2. REGEN | `app/ponto/portas/regen_exportada.py:265` | Reúne os dias de `apos_julgar`, inclui a competência nominal e faz uma lavra por competência. Falha, veto ou ausência de lavra interrompem o ato. Acervo confere diária e ajuste `motor`, Pauta L-113 e TXT intacto. | `app/ponto/portas/celula.py:563`, `app/chamados/services/passivo_validado.py:534`, `app/ponto/services/fechamento.py:1704`. Provas em `app/ponto/tests/test_par_pelo_turno_v6_volta22.py:56` e `:76`, e `app/ponto/tests/test_par_pelo_turno_acervo.py:211` **[nao verificado]** |
| 3. Escolha do TXT anterior | `app/folha/management/commands/regerar_txt_dominio.py:77` | Último TXT revogado sem substituta. `app/ponto/tests/test_par_pelo_turno_v6_volta22.py:136` | K6 em `app/folha/export.py:716`, também lido em `app/folha/export.py:784` e `app/folha/views.py:375` |
| 4. Publicação do TXT | `app/folha/management/commands/regerar_txt_dominio.py:141` e `:178` | Depois do commit, recria a pasta, escreve o temporário no mesmo diretório e publica por `replace`. `app/ponto/tests/test_par_pelo_turno_v6_volta22.py:147` | A virada com commit real está em `app/folha/tests/test_porta_do_export.py:995` **[nao verificado]** |
| 5. Formato e registro | `app/folha/porta_export.py:1585` e `:1605`, `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:110` | O formato inválido na emissão elegível para no POST antes da autoaprovação. A consulta sem resposta continua recusando a emissão. A cobrança positiva do aviso administrativo sai do teste. `app/ponto/tests/test_par_pelo_turno_v6_volta22.py:175` | POST em `app/folha/views.py:195` e `:242`, regerador em `app/folha/management/commands/regerar_txt_dominio.py:99` e `:119`, registro canônico em `app/folha/models.py:186`. A certificação semântica segue na fatia indicada pelo aval, registrada em `app/docs/BACKLOG.md:3323` |
| 6. Aprovação individual | `app/ponto/services/fechamento.py:1896` | Relê a linha mensal no ato e grava `status`, `aprovado_por` e `aprovado_em`. O teste intercala a relavra em memória e cobra `ValueError` na segunda aprovação. `app/ponto/tests/test_par_pelo_turno_v6_volta22.py:223` | `app/ponto/views.py:1494` e `:1539`, `app/ponto/models.py:496`. Prova com banco em `app/folha/tests/test_porta_folha.py:58` **[nao verificado]** |
| 7. O140 | Fora do recorte, conforme `x_aval_volta22.txt:1` | Execução **[nao verificado]**. | `app/ponto/management/commands/apurar_furo_da_exportada.py:82`, `app/ponto/services/dia_pago.py:635` |
| 8. Cartório em memória | `app/ponto/tests/test_e3_nb_impressao_memoria.py:159` | Voltaram os dublês de batidas, ausências, encerramento, cadastro e transições. Os gabaritos foram preservados. | Corpo real em `app/ponto/services/cartorio.py:1289` e `:1383` |
| 9. Rótulo `volta17_retrato` | `x_novas.txt:22` | O pedido aparece na falha de importação do runner. A busca literal em `app/` e `bin/` retornou zero citações ao módulo. A origem da seleção está **[nao verificado]**. Nenhum módulo foi criado. | A cópia contém `app/folha/tests/test_par_pelo_turno_v6_volta17_txt.py:96` |

### Os 32 resultados de `x_novas.txt`

| Resultado | O que endereça o vermelho |
|---|---|
| 11. Fato novo, `exportada` | A fixture tem signatário de TI. O teste cobra a Pauta L-113, diária e ajuste `motor` e TXT anterior intacto. `app/ponto/tests/test_par_pelo_turno_acervo.py:39` e `:159` **[nao verificado]** |
| 12. Fato novo, `paga_com_exportacao` | A mesma prova cobre a competência paga com TXT, com a Pauta e o registro anterior preservado. `app/ponto/tests/test_par_pelo_turno_acervo.py:166` e `:197` **[nao verificado]** |
| 13. Fato novo, `paga_sem_exportacao` | A seleção da versão `motor` resolve o desempacotamento de diária e ajuste. A fixture cobra ausência da Pauta de exportada nesse caso. `app/ponto/tests/test_par_pelo_turno_acervo.py:189` **[nao verificado]** |
| 22. `test_par_pelo_turno_v6_volta17_retrato` | O rótulo veio de `x_novas.txt:22`. O runner ainda precisa localizar e corrigir a seleção que o pediu **[nao verificado]**. |
| 28. Virada com recusa de registro | Na fase de sucesso, o callback recria a pasta removida antes do commit externo e publica o novo TXT. `app/folha/management/commands/regerar_txt_dominio.py:142`, `app/folha/tests/test_porta_do_export.py:1040` **[nao verificado]** |
| 29. C9 antes e depois do SIM | O teste conserva as cifras oficiais, o indicador e o snapshot em ambos os estados. A HE da sombra segue com O-DIA-PAGO S5. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:462`, `app/docs/BACKLOG.md:1288` **[nao verificado]** |
| 30. Previsto sem resposta | Sai a expectativa positiva de aviso. Continuam as cobranças da reserva legada, da lavra preservada para a pessoa vetada e das 4 h para a outra pessoa. `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:57` e `:110` **[nao verificado]** |
| 31. REGEN da 11 entregue | A lavra é explícita e o teste confere mensal, diária e ajuste `motor`, Pauta L-113 e TXT anterior. `app/ponto/tests/test_par_pelo_turno_acervo.py:211` **[nao verificado]** |
| 32. Plano B e duas atas | A prova dos PKs e dias donos roda com e sem as atas. A cobrança do stdout acompanha MOTOR-LE-O-TURNO-DIA-DO-PAR. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:339`, `app/docs/BACKLOG.md:2128` **[nao verificado]** |

Os outros **23 resultados passaram** com as bordas do Cartório repostas. Os números abaixo seguem a ordem de `x_novas.txt` e as linhas são de `app/ponto/tests/test_e3_nb_impressao_memoria.py`. A reposição está em `app/ponto/tests/test_e3_nb_impressao_memoria.py:159`.

| Resultado | Teste e linha | [nao verificado]
|---|---|
| 1 | `test_B5u_cobertura_cega_nao_tem_outro_marcador_que_a_salve` `:427` |
| 2 | `test_B5u_cobertura_visivel_rejulga` `:443` |
| 3 | `test_c2b_folga_com_ausencia_parcial_aprovada_guarda_o_marcador` `:401` |
| 4 | `test_c4b_comp10_paga_fora_preserva_foto_nb` `:326` |
| 5 | `test_c4_comp09_exportada_preserva_foto_nb` `:323` |
| 6 | `test_comp09_forcado_nao_introduz_isento_pelo_marcador` `:244` |
| 7 | `test_completar_status_nao_classifica_nem_carrega` `:258` |
| 8 | `test_F1_costura_do_isento_e_unica` `:212` |
| 9 | `test_F2_comp09_nao_rejulga` `:235` |
| 10 | `test_F3_pulada_nao_classifica_nem_carrega` `:252` |
| 14 | `test_folga_com_ausencia_aprovada_segue_precedencia_sem_marcador` `:391` |
| 15 | `test_folga_vai_pelo_juiz_e_guarda_a_fonte` `:295` |
| 16 | `test_forcar_chama_classificador_e_carregadores_uma_vez` `:289` |
| 17 | `test_indeterminado_nao_vira_folga` `:415` |
| 18 | `test_inicio_comp11_em_outubro_ja_muda_folga` `:329` |
| 19 | `test_isento_no_horizonte_rejulga` `:227` |
| 20 | `test_leitura_sem_lavra_nao_classifica_nem_carrega` `:285` |
| 21 | `test_parcial_com_resto_segue_nunca_bateu` `:421` |
| 23 | `test_RED_competencia_fechada_preserva_lavra_fora_do_vinculo_sem_adesao` `:264` |
| 24 | `test_trabalho_em_curso_segue_nunca_bateu_e_hash_legado` `:374` |
| 25 | `test_trabalho_justificado_segue_nunca_bateu_e_hash_legado` `:367` |
| 26 | `test_trabalho_parcial_sem_resto_segue_nunca_bateu_e_hash_legado` `:381` |
| 27 | `test_trabalho_segue_nunca_bateu_e_hash_legado` `:361` |

### REDs e patches dos mutantes

**1. REGEN ignora a recusa.** O veto e o retorno sem lavra deixam de levantar `RegenRecusada`. Na base, a falha técnica simulada também deixou de propagar. `app/ponto/tests/test_par_pelo_turno_v6_volta22.py:56`

```diff
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -279,7 +279,4 @@
                 pauta_dp_propria=pauta_dp_propria and (mes_tocado, ano_tocado) == (mes, ano),
             )
-            if barrados or not lavrados:
-                razao = barrados.get(colaborador.pk, 'nenhuma lavra')
-                raise RegenRecusada(f'Regen sem lavra em {mes_tocado:02d}/{ano_tocado}: {razao}.')
         _h_depois = hash_do_gravado(colaborador, mes, ano)
         _depois = valores_do_gravado(colaborador, mes, ano)
```

**2. REGEN repete a competência.** A união vira uma lista que inclui duas vezes a competência nominal. O teste acusa a chamada extra. `app/ponto/tests/test_par_pelo_turno_v6_volta22.py:76`

```diff
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -272,5 +272,5 @@
         # A lavra nominal inclui a competência do ato mesmo quando as células já estão em dia.
         # O fechamento grava mensal, grade diária e ajuste no mesmo ato.
-        competencias = {(mes, ano)} | {competencia_do_fato(colaborador, dia) for dia in dias_tocados}
+        competencias = [(mes, ano), *{competencia_do_fato(colaborador, dia) for dia in dias_tocados}]
         for mes_tocado, ano_tocado in sorted(competencias, key=lambda competencia: competencia[::-1]):
             lavrados, barrados = recalcular_fechamento_mes(
```

**3. O regerador escolhe o anterior sem K6.** A seleção própria usa o PK revogado e a conferência aborta em `1 x None`. `app/ponto/tests/test_par_pelo_turno_v6_volta22.py:136`

```diff
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -75,5 +75,9 @@
                 e = Empresa.objects.get(pk=eid)
                 # K6 é a autoridade do TXT vigente (L-113).
-                velho = competencia_entregue(eid, MES, ANO, registro=True)
+                from folha.models import anotar_vigencia, so_vigentes
+
+                vigentes = so_vigentes(anotar_vigencia(
+                    list(ExportacaoDominio.objects.filter(empresa=e, mes=MES, ano=ANO))))
+                velho = vigentes[0] if vigentes else None
                 # O ANTERIOR SE GUARDA EM ARQUIVO ANTES DE QUALQUER COISA (passo 4 da ordem: reversao em logs/).
                 # Ele ja esta no banco em `conteudo`, e guardar de novo em disco nao e redundancia: a reversao
```

**4. O callback deixa a pasta faltar.** A abertura do temporário falha com `FileNotFoundError`. `app/ponto/tests/test_par_pelo_turno_v6_volta22.py:147`

```diff
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -140,5 +140,4 @@
 
                 def publicar_novo(caminho=_pn, texto=conteudo, empresa_id=eid, hash_txt=_h, total=len(linhas)):
-                    caminho.parent.mkdir(parents=True, exist_ok=True)
                     temporario = None
                     try:
```

**5. O formato inválido chega à autoaprovação.** Sem a barreira elegível, o POST chama `aprovar_lote` antes da validação de layout que já existia na view. `app/ponto/tests/test_par_pelo_turno_v6_volta22.py:175` · `app/folha/views.py:271`

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -1603,10 +1603,4 @@
     if sem_medida != []:
         return f'TXT recusado: HE NÃO MEDIDA, casos sem medida ou lista ausente ({sem_medida}).'
-    linhas = conteudo.splitlines()
-    erros = validar_layout_dominio(linhas)
-    if erros:
-        return f'TXT recusado: {erros[0]}'
-    if linhas and not linhas[0].startswith('10'):
-        return 'TXT recusado: registro sem rubrica reconhecida.'
     return ''
 
```

**6. A aprovação faz `save()` inteiro sobre a cópia antiga.** O carimbo repõe 123 h sobre as 4 h da relavra simulada. `app/ponto/tests/test_par_pelo_turno_v6_volta22.py:223`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1899,9 +1899,8 @@
 
     with transaction.atomic():
-        fechamento.refresh_from_db(from_queryset=type(fechamento).objects.select_for_update())
         fechamento.status = 'aprovado'
         fechamento.aprovado_por = por
         fechamento.aprovado_em = timezone.now()
-        fechamento.save(update_fields=['status', 'aprovado_por', 'aprovado_em'])
+        fechamento.save()
     return fechamento
 
```

## 17/12 08:56 · sessao b884304edc76 · O10-D-PERMUTA-RECIPROCA · verificador · origem=Code

RESUMO: verde | proximo: certificar a junção com a máscara sobre a main após a COBPARC | onde: x_aval.txt:1, app/docs/CORTES.md:678

**1. Conferência do aval.** A única divergência com a regra geral é a exceção expressa à L-105, que manda separar instrumento de produto. A exceção resolve o bloqueio do plano anterior e cabe no corte da carta documental própria, fora de `Ausencia` e sem efeito em jornada, folha ou leitor. Nenhuma outra divergência pede correção no texto. `x_aval.txt:1` · `x_conferencia_anterior.md:9` · `app/docs/LEIS.md:133` · `.claude/skills/raias-e-pouso/SKILL.md:48` · `app/docs/PROMPTS.md:3926` · `app/docs/BACKLOG.md:3365`

O patch acrescenta uma única entrada ao `MARCADOR`. Essa regra troca o valor preenchido por `sombra/mascarado` e preserva nulo e vazio. A prova fornecida mostra uma coluna descoberta com o modelo sem a linha, zero com ambos e erro de modelo inexistente com a linha sem o modelo. O inventário lê os campos do modelo, por isso uma tabela vazia também exige cobertura. O verde do script completo na árvore final fica [nao verificado]. O script ainda exige que seu teste de controle detecte a retirada de `DecisaoHE`. `x_diff_bin.patch:9` · `bin/sombra_regras_pessoais.py:59` · `bin/sombra_mascara_pessoal.py:22` · `x_prova_selo.txt:1-10` · `bin/inventario_pessoal_dos_modelos.py:53-79` · `bin/tests/test_inventario_pessoal_no_commit.sh:40-67`

**2. Alcance literal.** O 0855 autoriza `('ponto', 'CartaPermuta'): ('documento',)` no mesmo merge da `0081_cartapermuta`, desfaz a volta 15 somente nesse ponto, proíbe qualquer outra linha de `bin/` na obra e acrescenta ao pronto o verde de `test_inventario_pessoal_no_commit.sh` na árvore que pousa. `x_aval.txt:1` [nao verificado]

Do 0840 vale o `!` de escala para pousar com migrate da `0081` a junção refeita sobre a main viva após o pouso da COBPARC. Qualquer hash serve sob as condições de inteira verde e opus final `APROVADO` para essa árvore. Continua proibido gravar célula, escala ou vínculo em produção, preencher a tabela nova ou ligar tela ou chamador. O pronto ainda exige deploy OK, migration aplicada, zero linhas na tabela nova e `sombra diverge=0`. O deploy aplica as migrations pendentes dos tenants, então o plano precisa caber no `!` da `0081`. `x_aval_anterior.txt:1` · `x_aval.txt:1` · `app/docs/LEIS.md:62` · `app/docs/BACKLOG.md:3363` · `bin/deploy.sh:187` · `bin/deploy.sh:295`

**3. Recibo e portões que continuam valendo.**

- **Recibo do merge.** O verificador final da própria obra grava `APROVA-DIFF O10-D-PERMUTA-RECIPROCA guardado=<sha256>` em `logs/O10-D-PERMUTA-RECIPROCA/final/laudo_*.md`, um recibo por obra declarada. `bin/` ou `migrations/` dispara a exigência. O digest cobre o diff de `HEAD` à árvore do merge, inteiro salvo `app/docs/`. Com `MERGE_HEAD`, `bin/commit_msg.sh` passa a árvore do índice ao disjuntor, que exige `OBRA:` e recusa recibo ausente, sem a linha ou de outro diff. `.claude/skills/codex-e-agentes/SKILL.md:28-35` · `bin/disjuntor.py:2477-2499` · `bin/disjuntor.py:2573-2589` · `bin/commit_msg.sh:29-43`
- **Portão de pouso.** Migration é mão única. A junção passa pela bateria completa de host, pela inteira certificada e depois pelo opus final. O `cmp` vincula a árvore certificada à que pousa, o commit leva `LEI-AKITA` e, se o B3 estiver armado, vale a liberação da PARADA 4. A falha de inventário mostrada é da combinação da obra e fica fora da dispensa de vermelho idêntico de base. `CLAUDE.md:59-60` · `CLAUDE.md:160-173` · `app/docs/CORTES.md:678` · `app/docs/PROMPTS.md:3614` · `.claude/skills/suite-e-pistas/SKILL.md:46` · `.claude/skills/cura-e-selos/SKILL.md:50-54` · `.claude/skills/raias-e-pouso/SKILL.md:41-42` · `.claude/skills/paradas-e-avais/SKILL.md:20-34`
- **Portão do deploy.** Merge e deploy são um ato só. Antes do migrate, `sombra.sh --conferir` exige carimbo de hoje com status `OK` e banco de ensaio que responda com migrations. Para fechar o pronto, o `diverge=0` precisa abranger o esquema e as migrations após a `0081`. Se o migrate cair depois do dump do dia, a regra manda `--refazer --dump-agora` e `--bloco` depois do cron da sombra. `app/docs/LEIS.md:135` · `bin/deploy.sh:144-147` · `bin/sombra.sh:545-568` · `bin/sombra.sh:404-431` · `.claude/skills/infra-operacional/SKILL.md:17`

Pouso da COBPARC, árvore candidata final, conteúdo integral da `0081`, histórico da volta 15 (`02100c2ee`), inteira, opus, recibo, estado do B3, janela do dump e resultados em produção: [nao verificado].

## 17/12 08:56 · sessao 4a72e21969a6 · FILA-LIVRE · leitura · origem=Code

RESUMO: 3 obras de produto podem andar já | proximo: unificar os rótulos visíveis de chamados | onde: app/docs/BACKLOG.md:2709

Ordenei pelo efeito demonstrável para o usuário. A incidência em produção está [nao verificado]. As sondas abaixo são propostas de leitura. A classificação de mão foi conferida para os arquivos indicados pelo juiz da cópia. [bin/mao_unica.py:220](/home/ronald/codex_ws/c9ff1c38b021187836336922707dc1dfa9723ca1/bin/mao_unica.py:220)

| Candidata | Veredito e prova na cópia | Quanto afeta e menor correção |
|---|---|---|
| **Registro offline da triagem** · `BACKLOG.md:2686,3416` | **TRAVADA POR prova headless e smoke.** A navegação tenta a rede e consulta o cache na falha, mas esse ramo deixa de guardar o HTML aberto com rede. Na tela já aberta, a falha da câmera esconde o botão de captura offline. `app/static/sw.js:29–50` · `app/templates/ponto/triagem/apto.html:242–257` | São dois caminhos reproduzíveis no navegador. A frequência de recarga offline e de câmera negada está [nao verificado]. Reusar o fluxo de cache existente no ramo de navegação da triagem, conforme o teste exigido pela fila. Arquivo inicial `app/static/sw.js`, **dupla**. `app/static/sw.js:67–80` · `app/docs/BACKLOG.md:3416` |
| **Seletor do GLPI aceita uma escolha que não executa** · `BACKLOG.md:2707` | **TRAVADA POR aval próprio.** O detalhe oferece quatro destinos em `novo_status`. A rota envia `conteudo` ao GLPI e devolve o resultado da mensagem. O seletor já lê os rótulos comuns. `app/templates/chamados/detalhe.html:124–144` · `app/chamados/views.py:289–307` | Quatro opções afetadas. Tentativas de mudança estão [nao verificado]. Se o corte for retirar a promessa, basta suprimir o seletor no formulário de mensagem. `app/templates/chamados/detalhe.html`, **dupla**. `app/docs/BACKLOG.md:2707` |
| **HJ-068, histórico misturado com o acionável no fio lateral** · `BACKLOG.md:3421` | **TRAVADA POR desligado-porta-do-chamado.** O modal percorre `chamados` numa lista só. O GET já usa `qs_na_fila` para contar ativos e `proximo_do_fio` para a âncora. O contexto do pós-ação também entrega a lista inteira. `app/templates/chamados/partials/modal_fio.html:15–20,69` · `app/chamados/views.py:890,901–903,928–948` · `app/chamados/services/fio.py:719–739` | Sonda `montar_chamados_fio` e `qs_na_fila` nos colaboradores visíveis ao gestor, contando cartões fora da fila e fios que misturam os dois grupos. Publicar os dois grupos e o contador no contexto comum e usar o Histórico no modal. `app/chamados/views.py`, `app/chamados/services/fio.py` e `app/templates/chamados/partials/modal_fio.html`, **dupla**. `app/docs/BACKLOG.md:3421` |
| **BO da pílula, contador muda de sentido na contingência** · `BACKLOG.md:1340` | **MEDIR ANTES.** A lavra e o cálculo ao vivo já usam o sentido Validar + Decidir. Se ambos falharem, a navbar mostra `qs_na_fila().count()`, que responde a outra pergunta. `app/core/context_processors.py:68–93` · `app/chamados/services/verbos.py:25–30` | Sonda `exige_o_admin(particionar_verbos(qs_vivos())['contagens'])` e `qs_na_fila().count()` por tenant, contando onde os totais divergem e de quanto. A frequência da contingência está [nao verificado]. Exibir contador indisponível pelo padrão que a Central de Relatórios já usa. `app/core/context_processors.py` e o leitor da navbar, cujo arquivo efetivo está [nao verificado]. O contexto sozinho é **dupla**. `app/relatorios/views.py:49–57` · `app/templates/relatorios/index.html:124` |
| **Três telas dão nomes diferentes ao mesmo estado de chamado** · `BACKLOG.md:2709` | **OBRA JA**, para os rótulos de exibição. O cartão do colaborador, o painel da justificativa e o Histórico usam `get_status_local_display`. O fio já usa `espera`, que devolve “Encerrado” para quatro estados e conserva o detalhe no tooltip. `app/templates/chamados/partials/_card_atendimento.html:18–24` · `app/templates/ponto/partials/painel_justificativa.html:75–82` · `app/templates/relatorios/historico_chamados.html:114–122` · `app/chamados/services/verbos.py:113–122,162–166` | Sonda `rotulo_para_pessoa` nos chamados que alimentam os três leitores, contando divergências por estado e colaboradores distintos. Aplicar `espera` aos rótulos exibidos, preservando os valores do filtro de auditoria. Os três templates citados, **única** pelo caminho `ponto/`. `app/chamados/templatetags/chamados_tags.py:72–83` · `app/templates/relatorios/historico_chamados.html:53–59` · `bin/mao_unica.py:23` |
| **Auditoria de férias pode registrar a foto errada do cancelamento** · `BACKLOG.md:2530`, item 4 | **OBRA JA.** O saldo já é alterado com agendamento e período travados. As duas ações individuais do admin montam o “antes” antes de entrar nessa trava e leem o “depois” após a saída. Uma remarcação concorrente usa a mesma trava e pode mudar dias e datas entre essas leituras. `app/ferias/views.py:393–417,447–465` · `app/ferias/services.py:645–658,691–708,723–733` | Sonda `log_auditoria` para cancelamentos administrativos, contando trilhas em que a variação do saldo diverge dos dias devolvidos e agendamentos com edição próxima ao cancelamento. A corrida histórica está [nao verificado]. Capturar os valores antes e depois dentro da trava e devolvê-los às duas views para a trilha existente. `app/ferias/services.py` e `app/ferias/views.py`, **dupla**. `app/core/views.py:682–708` · `app/core/auditoria.py:8–22` |
| **Legenda do copiloto agrupa toda marcação riscada como decisão humana** · `BACKLOG.md:3328`, item 1 | **OBRA JA**, para o verbete. A grade reúne todas as marcações com `retratada_em`. O ícone com autoria já exige um ato humano correspondente. A legenda web põe a hora riscada nas faixas, mas a resposta do copiloto ainda a devolve em `decisoes_humanas`. `app/ponto/services/marcacao_exibida.py:22–27` · `app/ponto/services/retratar_humano.py:85–105` · `app/templates/colaboradores/partials/_calendario_legenda.html:15–28` · `app/colaboradores/legenda_calendario.py:28–48` | Sonda `retratadas_por_dia` e `decisao_de` nos calendários da janela aberta, contando marcações riscadas sem ato humano correspondente. Publicar o verbete genérico junto das marcas da legenda que a tela já exibe e alinhar o selo existente à resposta. `app/colaboradores/legenda_calendario.py` e `app/colaboradores/tests/test_legenda_calendario.py`, **dupla**. O alcance dos demais itens do saldo está [nao verificado]. `app/colaboradores/tests/test_legenda_calendario.py:14–32` |
| **HJ-058, arquivos fora dos formatos reconhecidos** · `BACKLOG.md:3428` | **MEDIR ANTES.** `tipo_real_documento` já reconhece PDF, JPEG, PNG e HEIC pelo conteúdo. `normalizar_nome_documento` conserva o upload quando o tipo fica indeterminado. A presença de um arquivo no diretório, isoladamente, não demonstra falha para o usuário. `app/ponto/services/ausencia.py:820–860` | Sonda `tipo_real_documento` nos documentos associados a ausências, contando por canal de entrada os arquivos vazios, ilegíveis ou desconhecidos ligados a registros visíveis. O menor ponto a corrigir depende de qual entrada aceitou o arquivo [nao verificado]. Se for a normalização comum, `app/ponto/services/ausencia.py`, **única**. `app/ponto/services/ausencia.py:827–860` |
| **Comando antigo encerra pergunta fora da trava do colaborador** · `BACKLOG.md:3337` | **MEDIR ANTES.** O comando seleciona o alvo antes da transação. A porta já impede repetir a mesma via e preserva as vias terminais fora do fato, mas toma essa decisão na instância carregada. O comando é de acervo, com dry-run padrão. `app/chamados/management/commands/encerrar_perguntas_com_fato.py:27–56,65–77` · `app/chamados/models.py:3968–3977` · `app/config/crons.py:1445–1450` | Sonda `fato_do_marco_no_espelho` no universo do dry-run, contando alvos da janela aberta, e conte os atos `pergunta_encerrada_por_fato` na trilha para medir uso efetivo. Se houver uso no recorte aberto, reler e revalidar sob a trava existente no comando. Arquivo candidato `app/chamados/management/commands/encerrar_perguntas_com_fato.py`, **dupla**. `app/chamados/management/commands/encerrar_perguntas_com_fato.py:28–52,68–77` |

### Censo das três primeiras OBRA JA

- **Rótulos de chamado.** Leem o estado `meu_atendimento`, nas abas Pendências e Solicitações, `painel_justificativa` e `historico_chamados`. O modal já lê o texto comum. A transição parte de `ChamadoColaborador.transicionar` e grava `status_local` no modelo. A mudança proposta fica nos três leitores HTML. `app/chamados/views.py:560–570,608–615` · `app/templates/chamados/meu_atendimento.html:127,144` · `app/ponto/views.py:1761–1764` · `app/relatorios/views.py:790–800,817–823` · `app/templates/chamados/partials/modal_fio.html:103–113` · `app/chamados/models.py:141,242–243`
- **Auditoria de férias.** Leem o resultado as duas ações individuais e o cancelamento em lote. `executar_cancelamento_admin` grava saldo e estado e entrega a rejeição de ausências à porta existente. Cancelamento pelo DP e remarcação são escritores concorrentes. As views individuais entregam a foto a `registrar_log`, e a tela de auditoria lê `LogAuditoria`. `app/ferias/views.py:398,411–418,452,460–467,618` · `app/ferias/services.py:661–676,679–708,723–748` · `app/core/auditoria.py:8–22` · `app/core/views.py:682–708`
- **Legenda da marcação retratada.** A ficha inclui a legenda web. O copiloto lê `legenda()` pela API de mensageria. O calendário já consulta as trilhas para saber quais marcas têm autoria humana. `retratar_batida` grava o estado da marcação e recebe chamadas da retratação humana e da recusa por geofence. A correção fica na apresentação da legenda. `app/templates/colaboradores/calendario_partial.html:69` · `app/api/views_mensageria.py:1791–1799` · `mensageria/nucleo/ferramentas.py:743–750` · `app/colaboradores/services/calendario.py:368–370` · `app/ponto/registro_batida.py:377–384` · `app/ponto/services/retratar_humano.py:185` · `app/chamados/services/acoes_chamado.py:277`

### Já faz, com prova no código

- **`BACKLOG.md:856,871`** — A lista de ausências já usa o veredito por tipo e estado nos chips, no filtro e na coluna Efeito. O teste cobre a rejeitada fora de ABONA. `app/ponto/views.py:2332,2357–2379` · `app/templates/ponto/ausencias.html:161` · `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:146`
- **`BACKLOG.md:861`** — Repetir sobre grade preenchida já pede confirmação, e o diálogo preserva a quebra de linha. `app/templates/escala/folga_calendario_editar.html:124–134,149–155` · `app/templates/core/_dialogo.html:123`
- **`BACKLOG.md:1948`** — O Mapa de Furos já exige dígitos decimais ASCII antes de converter o identificador da empresa. `app/relatorios/views.py:1591–1592`
- **`BACKLOG.md:2159`** — A raiz editável já abre o wizard, e copiar escala volta para a lista pela rota existente. `app/templates/escala/tipos_lista.html:97–98` · `app/escala/views.py:163`
- **`BACKLOG.md:2295`** — O cancelamento repetido já é recusado sob trava, antes de devolver dias ao saldo. `app/ferias/services.py:645–654,661–674`

**Leitura até `app/docs/BACKLOG.md:3450`.** Percorri o bloco OBRAS de `:721` a `:2958` na ordem do arquivo e busquei as linhas de BO, devolutiva e UI fora dele. A execução em produção, o vínculo Git desta cópia ao hash informado e as passagens fora dos recortes consultados ficam [nao verificado].

_3685 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
