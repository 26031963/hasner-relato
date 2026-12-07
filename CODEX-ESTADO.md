# CODEX-ESTADO

> Ultima resposta processada: **07/12/2026 12:06** · publicado em **07/12/2026 12:09** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 07/12 12:06 · sessao 23ad62e9ae4c · INVENTARIO-PODA-CADASTRO-0712 · leitura · origem=Code

RESUMO: achado 45 | proximo: sessao aplica A/B | onde: A=28 B=17 C=2 D=34 E=14

| ID | classe | prova (commit + arquivo:linha, ou dona+lugar, ou dono/vez) | [nao verificado]
|---|---|---|
| O1 | A | `29386d87c` + `d07f8e74f`. A porta do TXT recusa divergência, e o PDF lê o juiz do turno. `app/folha/porta_export.py:1286`, `app/relatorios/pdf_espelho.py:250`, `app/docs/BACKLOG.md:1422` |
| O2 | A | `f71d1ec40`. A regra limita a data final a ontem e é usada no avulso e no lote. `app/relatorios/services.py:40`, `app/relatorios/views.py:1148`, `app/relatorios/views.py:1249` |
| O3 | E | O selo existe. `25c2ede3e` cita uma O3 de julho sobre outro assunto. Pouso deste selo [nao verificado]. `bin/tests/test_artefato_de_estado.sh:38`, `app/docs/BACKLOG.md:1424` |
| O4 | A | `2f522b8e0`. O replay fecha os seis itens segundo o registro, e o selo de credencial por evento está na árvore. `app/docs/BACKLOG.md:1425`, `app/api/tests/test_credencial_por_estado.py:1` |
| O5 | E | O BACKLOG registra a publicação do deck. Pouso com o ID e artefato na cópia [nao verificado]. `app/docs/BACKLOG.md:1426` |
| O6 | E | A porta humana de retratar e desfazer existe. Pouso com o ID no anexo [nao verificado]. `app/ponto/services/retratar_humano.py:146`, `app/ponto/services/retratar_humano.py:187`, `app/docs/BACKLOG.md:1427` |
| O7 | E | O BACKLOG registra as medições e uma cura estrutural. Pouso com o ID no anexo [nao verificado]. `app/docs/BACKLOG.md:1428` |
| O8 | B | Dona **O9 PDF-E-O-ESPELHO**. A O9 supera a O8 e incorpora seus casos de regressão. `app/docs/BACKLOG.md:1430` |
| O9 | D | Passo 1 fechado. O passo 3 aguarda o DIFF de frota, fora da ordem atual. `app/docs/BACKLOG.md:1430`, `app/docs/BACKLOG.md:9` |
| O10 | D | `fde354ace` pousou a porta da fatia B. A O10-C segue interrompida com a lista histórica e a porta de UI pendentes. `app/ponto/portas/celula.py:759`, `app/docs/BACKLOG.md:2737`, `app/docs/BACKLOG.md:2788` |
| O11 | A | `f49f2b250` + `ae32c5a9d`. O contrato deriva o contador da lista, e o registro da baixa documenta a retirada do ajuste manual. `app/ponto/tests/test_contract_juiz_feriado.py:96`, `app/core/registro_baixa.py:141` |
| O12 | A | `35803556a`. O selo barra o retorno das chaves mortas e verifica que o cartão lê o feriado. `app/relatorios/tests/test_chave_sem_leitor_nao_volta.py:75`, `app/relatorios/tests/test_chave_sem_leitor_nao_volta.py:101`, `app/docs/RELATO-ARQUIVO.md:19797` |
| O13 | A | `6e4251a67` + `1c1ac3e05`. A tela consulta o juiz do dia e o selo por AST verifica essa chamada. `app/ponto/services/espelho.py:470`, `app/ponto/tests/test_espelho_tela_le_o_juiz_do_dia.py:194` |
| O14 | A | `f55d5526d`. A API usa o dia apurado das batidas e lê do espelho as entradas em aberto. Smoke no celular pendente no registro. `app/api/views.py:1435`, `app/api/views.py:2002`, `app/docs/BACKLOG.md:1461` |
| O15 | E | O comando da pauta existe. `541a48780` registra conferência, e o pouso da implementação com o ID fica [nao verificado]. `app/pautas/management/commands/pauta_dia_em_aberto.py:64`, `app/docs/BACKLOG.md:1462` |
| O16 | E | O mapa de causas e donos existe. `ea5dd942f` registra a conferência dos pacotes, e o pouso da cura com o ID fica [nao verificado]. `bin/esteira_classes.py:51`, `app/docs/BACKLOG.md:1463` |
| O17 | A | `1e9520f72`. O contador distingue pausa com dono e está ligado ao placar. `bin/trava_a_vazia.sh:56`, `bin/placar_code.sh:355` |
| O18 | A | `65838e75c`. O status chama o classificador que publica as classes e conta pacotes sem classe. Quatro resíduos ficaram registrados. `bin/esteira_status.sh:121`, `bin/esteira_classes.py:268`, `app/docs/BACKLOG.md:1465` |
| O19 | E | O servidor consta como publicado, e o smoke de 16/11 encerrou o relato do erro de câmera. Pouso da implementação no app [nao verificado]. `app/docs/BACKLOG.md:1466`, `app/docs/RELATO-ARQUIVO.md:45469` |
| O20 | A | `4793cc106` + `3f09091b1`. O censo centraliza a leitura de código e de markup em `codigo_de` e `markup_de`. `app/core/censo_fonte.py:110`, `app/core/censo_fonte.py:136` |
| O21 | A | `f46938569`. A API copia veredito, palavra e cor da decisão já calculada no espelho. `app/api/views.py:1382`, `app/api/views.py:1389`, `app/docs/RELATO-ARQUIVO.md:25083` |
| O22 | E | `reverter_rejeicao` existe. `6b1ae4f96` é o registro da conferência, e o pouso da porta com o ID fica [nao verificado]. `app/ponto/services/ausencia.py:1249`, `app/docs/TICKETS.md:278` |
| O23 | A | `6e7a2d17f`. `contadores` aceita usuário e ações, e o selo delimita o universo do teste. `app/core/intake_conversa.py:90`, `app/core/tests/test_haiku_cirurgico.py:151` |
| O24 | B | Dona **O39 REABRIR-LINHA-UI**. A linha da O39 declara que supera a O24. `app/docs/BACKLOG.md:1488` |
| O25 | A | `b817f399b`. `piso_visual` usa o cadastro, e o selo de convergência ganhou linha própria na O155. `app/ponto/services/espelho.py:15`, `app/docs/CORTES.md:351`, `app/docs/BACKLOG.md:1591` |
| O26 | A | `3aa5e2b64`. O wizard lê `horarios_por_dia`, e o selo cobre o plantão 12x36 com horário próprio no domingo. `app/escala/views_wizard.py:53`, `app/escala/tests/test_w12x36_hpd.py:41`, `app/docs/BACKLOG.md:1475` |
| O27 | B | Dona **O156 CARTAO SOMA O EXIBIDO**. O corte reúne O27 e O33 na mesma entrega. `app/docs/BACKLOG.md:1592` |
| O28 | D | O corte pede DIFF na competência aberta antes do aval sobre dinheiro. A grade mantém a obra parada. `app/docs/BACKLOG.md:1477`, `app/docs/GRADE-MESTRA.md:208` |
| O29 | B | Dona **O30 AUSENCIAS-DRAWER-E-LOTE**, fatia 3. A absorção está escrita nas duas linhas. `app/docs/BACKLOG.md:1478`, `app/docs/BACKLOG.md:1479` |
| O30 | D | `59600163c` pousou o lote mínimo. O histórico segue no programa, e a F3 completa foi reprovada na divergência de contagem. `app/relatorios/views.py:347`, `app/docs/BACKLOG.md:2624`, `app/docs/RELATO-ARQUIVO.md:57393` |
| O31 | D | Obra da esteira e do fabricante, registrada fora da sessão pelo item 4. `app/docs/BACKLOG.md:1480`, `app/docs/GRADE-MESTRA.md:369` |
| O32 | D | Obra da esteira e do fabricante, subordinada à regra da O31. `app/docs/BACKLOG.md:1481`, `app/docs/GRADE-MESTRA.md:1263` |
| O33 | B | Dona **O156 CARTAO SOMA O EXIBIDO**. O corte reúne O33 e O27 na mesma entrega. `app/docs/BACKLOG.md:1592` |
| O34 | D | Causa medida, aguardando corte de desenho. `app/docs/BACKLOG.md:1483`, `app/docs/GRADE-MESTRA.md:1264` |
| O35 | D | Contratos parcialmente construídos, com famílias pendentes. `app/docs/BACKLOG.md:1484`, `app/docs/GRADE-MESTRA.md:949` |
| O36 | E | O BACKLOG registra a cura no ar e separa o trabalho sobre o fabricante seco. Pouso com o ID no anexo [nao verificado]. `app/docs/BACKLOG.md:1485`, `app/docs/GRADE-MESTRA.md:1718` |
| O37 | B | Dona **O54 ESPELHO-VERDADE**, etapa E1. A absorção inclui o passivo sujeito a DIFF e aval. `app/docs/BACKLOG.md:1507` |
| O38 | D | Censo concluído. A O39 absorve o item (a), e o restante segue registrado. `app/docs/BACKLOG.md:1487`, `app/docs/BACKLOG.md:1488`, `app/docs/GRADE-MESTRA.md:209` |
| O39 | D | A O44 suspendeu a obra. A grade mantém esse estado. `app/docs/BACKLOG.md:1493`, `app/docs/GRADE-MESTRA.md:505` |
| O40 | D | Tripwire no ar. A O44 cobre parte do trabalho, e a fronteira entre fechamento mensal e período fechado segue pendente. `app/docs/BACKLOG.md:1489`, `app/docs/GRADE-MESTRA.md:884` |
| O41 | B | Dona **O-GEO-DECISAO**. A etapa 1 declara a absorção da O41. `app/docs/BACKLOG.md:1315` |
| O42 | D | O BACKLOG registra oito de dez itens feitos. A grade registra divergência sobre a cura dos itens 1 e 2. `app/docs/BACKLOG.md:1491`, `app/docs/GRADE-MESTRA.md:370` |
| O43 | D | RASTRO-ADMIN fica na fila de BO, depois da ESTEIRA-SECA. `app/docs/BACKLOG.md:1492`, `app/docs/GRADE-MESTRA.md:210` |
| O44 | A | `70d159b9d` + `4c9cad930`. O pouso dos itens 2–8 está registrado, e o cartório usa o piso de emissão. `app/docs/BACKLOG.md:1493`, `app/ponto/services/cartorio.py:324`, `app/ponto/services/cartorio.py:1909` |
| O45 | D | A remedição localizou o problema na tela, e a cura segue registrada. `app/docs/BACKLOG.md:1494`, `app/docs/GRADE-MESTRA.md:1719` |
| O46 | D | Dois casos de abertura foram curados. O censo geral segue registrado depois da esteira e dos bugs. `app/docs/BACKLOG.md:1495`, `app/docs/GRADE-MESTRA.md:371` |
| O47 | B | Dona **O43 RASTRO-ADMIN**. A auditoria de IP está escrita dentro da O43 como parte da camada 1. `app/docs/BACKLOG.md:1496` |
| O48 | B | Dona **O53 JUIZ-UNICO-DA-BATIDA**, absorvida pelo **O54 ESPELHO-VERDADE**. O fecho V3 explicita o encaminhamento do fechamento lido. `app/docs/BACKLOG.md:1506`, `app/docs/BACKLOG.md:1507`, `app/docs/BACKLOG.md:2817` |
| O49 | B | Dona **O54 ESPELHO-VERDADE**, etapa E2. A absorção está escrita, e a ordem atual dá vez à fatia **INTERVALO-PRE-ASSINALADO-CONTRATO**. `app/docs/BACKLOG.md:1507`, `app/docs/RELATO.md:1506`, `app/docs/BACKLOG.md:1991` |
| O50 | B | Dona **O54 ESPELHO-VERDADE**, etapa E1. A absorção inclui a guarda de vigência e o saneamento do passivo. `app/docs/BACKLOG.md:1507` |
| O51 | B | Dona **O54 ESPELHO-VERDADE**, etapa E4. A absorção inclui a coluna de saída antecipada. `app/docs/BACKLOG.md:1507` |
| O52 | B | Dona **O54 ESPELHO-VERDADE**, etapa E4. A linha do programa inclui expressamente a O52. `app/docs/BACKLOG.md:1507` |
| O53 | B | Dona **O54 ESPELHO-VERDADE**. A absorção está explícita, com a F1 na E2 e as demais fases distribuídas pelo programa. `app/docs/BACKLOG.md:1507` |
| O54 | C | **Estrutura**, com remanescentes atribuídos ao programa no recenso de 07/12. A frente do oráculo está na ordem viva, com Codex na construção e a suíte da c9 como passo registrado. `app/docs/RELATO.md:1041`, `app/docs/BACKLOG.md:9`, `app/docs/RELATO.md:1002` |
| O55 | D | Ajuste da idade relativa registrado para o renderizador do placar. `app/docs/BACKLOG.md:1508`, `app/docs/GRADE-MESTRA.md:372` |
| O56 | A | `2ceaaefbb` + `48e408eda`. O pre-push monta o `app/` da árvore materializada para o SHA empurrado. `bin/pre-push.sh:39`, `bin/pre-push.sh:144`, `app/docs/BACKLOG.md:1509` |
| O57 | A | `a8fa5dcff`. A guarda de deleção está na árvore, e o wrapper faz commit com a lista explícita de caminhos. `bin/commit_so_o_declarado.sh:32`, `bin/codex_pergunta.sh:633` |
| O58 | D | A emissão livre já grava o PDF recuperável. O hash do período livre segue no parecer jurídico. `app/relatorios/services.py:101`, `app/relatorios/services.py:112`, `app/docs/BACKLOG.md:1511` |
| O59 | B | Dona **UI-RESCISAO**. A absorção está registrada no complemento de 13/11 e na linha da dona. `app/docs/BACKLOG.md:1512`, `app/docs/BACKLOG.md:1514` |
| O60 | B | Dona **O54 ESPELHO-VERDADE**, etapa E3. A linha da O60 identifica a obra como **O54-E3**. `app/docs/BACKLOG.md:1525`, `app/docs/BACKLOG.md:1507` |
| O61 | E | Cancelada pelo corte sobre competência paga fora do sistema. Pouso ou obra sucessora [nao verificado]. `app/docs/BACKLOG.md:1526` |
| O62 | A | `c9525109a` + `335650292`. O juiz consulta o intervalo cadastrado usando a data da célula. `app/ponto/juiz_batida.py:381`, `app/ponto/juiz_batida.py:389` |
| O63 | A | `9e608c513`. A leitura da lavra pelo snapshot está na árvore. A regra financeira posterior passou a medir a competência do dia. `app/ponto/services/esmeril_espelho.py:370`, `app/docs/RELATO-ARQUIVO.md:50658` |
| O64 | D | A divergência segue sem causa identificada, com o apply condicionado à explicação. `app/docs/BACKLOG.md:1529`, `app/docs/GRADE-MESTRA.md:374` |
| O65 | D | O juiz de geometria lê o papel da ata. O BACKLOG mantém uma frente de janela e classificação ainda aberta. `app/ponto/turnos.py:1910`, `app/docs/BACKLOG.md:1530`, `app/docs/GRADE-MESTRA.md:1724` |
| O66 | C | **BECO** está na ordem viva. O RELATO registra o repouso `703fa07b3`. Codex fez a leitura da fatia 3, cuja construção aguarda a ATELA. Pouso com o ID no anexo [nao verificado]. `app/docs/BACKLOG.md:9`, `app/docs/RELATO.md:882`, `app/docs/RELATO.md:933`, `app/docs/RELATO.md:942` |
| O67 | D | Medições por classe registradas. A linha histórica vincula a entrada à O66, e a ordem atual lista BECO. `app/docs/BACKLOG.md:1535`, `app/docs/BACKLOG.md:9`, `app/docs/GRADE-MESTRA.md:920` |
| O68 | D | Plano B medido. A grade mantém a obra registrada com dependências da O65 e O71 e aval para a parte de dinheiro. `app/docs/BACKLOG.md:1537`, `app/docs/GRADE-MESTRA.md:922` |
| O69 | A | `9b67131e1` + `a497ed37a`. Fechamento e espelho consultam `vinculo_do_dia` com as células. `app/ponto/services/fechamento.py:236`, `app/ponto/services/espelho.py:272`, `app/docs/TICKETS.md:602` |
| O70 | D | Geradora em toda célula segue registrada depois da O68, com DIFF pendente. `app/docs/BACKLOG.md:1540`, `app/docs/GRADE-MESTRA.md:923` |
| O71 | B | Dona **O67**, item 2. A O71 se identifica como essa fatia, que reúne contador e rejulgamento pelo cartório. `app/docs/BACKLOG.md:1541`, `app/docs/BACKLOG.md:1535` |
| O72 | E | A implementação usa a entrada para ancorar o marco. Pouso citando O72 no anexo [nao verificado]. `app/ponto/motor_calculo_v2.py:2455`, `app/docs/BACKLOG.md:1542`, `app/docs/RELATO-ARQUIVO.md:6997` |
| O73 | D | O núcleo da volta da pausa foi curado. O complemento de resíduos segue registrado e recebeu dois casos no recenso, com vez [nao verificado]. `app/ponto/tests/test_o73_volta_do_intervalo.py:88`, `app/docs/GRADE-MESTRA.md:925`, `app/docs/RELATO.md:720` |
| O74 | D | Mudança do rótulo da escala registrada, com smoke previsto. `app/docs/BACKLOG.md:1544`, `app/docs/GRADE-MESTRA.md:507` |
| O75 | D | Impressão do universo dos campos do DIFF segue registrada para os medidores. `app/docs/BACKLOG.md:1545`, `app/docs/GRADE-MESTRA.md:375` |
| O76 | A | `c6c3785b7`. O pouso em `origin/main` está documentado, e o motor usa o mapa de dia do juiz no cálculo da jornada. `app/docs/RELATO-ARQUIVO.md:7902`, `app/ponto/motor_calculo_v2.py:2643` |
| O77 | D | O selo específico da L-084 com o par de casos opostos segue registrado. `app/docs/BACKLOG.md:1547`, `app/docs/GRADE-MESTRA.md:1727` |
| O78 | E | O selo da L-086 existe. Pouso citando O78 no anexo [nao verificado]. `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:52`, `app/docs/BACKLOG.md:1548` |
| O79 | D | A cobertura atual é parcial. O selo de vocabulário por AST segue registrado. `app/docs/BACKLOG.md:1549`, `app/docs/GRADE-MESTRA.md:376` |
| O80 | E | `ae058f68c` registra a recusa histórica. O selo atual verifica o recálculo sob a L-113. Obra sucessora expressa [nao verificado]. `app/ponto/tests/test_o80_selo_l092.py:4`, `app/ponto/tests/test_o80_selo_l092.py:98`, `app/docs/LEIS.md:155` |
| O81 | A | `cfffd8de1`. A linha **ATA-SEM-LAMPADA** se declara o mesmo item da fila. O selo verifica o contador da degradação e a recusa do export. `app/docs/BACKLOG.md:1566`, `app/ponto/tests/test_o81_celula_da_competencia.py:60`, `app/ponto/tests/test_o81_celula_da_competencia.py:66` |
| O81 | A | `cfffd8de1`. A linha sobre a ata agregada de agosto registra a entrega. A leitura de células começa no recorte da competência. `app/docs/BACKLOG.md:1329`, `app/ponto/services/espelho.py:490`, `app/ponto/services/espelho.py:530` |
| O82 | D | O `--refazer` ainda usa o backup mais recente quando executado sem `--dump-agora`. A mudança automática segue registrada. `bin/sombra.sh:327`, `bin/sombra.sh:339`, `app/docs/GRADE-MESTRA.md:378` |
| O83 | D | A taxonomia E6 foi medida. A grade mantém este ID registrado, com andamento atual [nao verificado]. `app/docs/BACKLOG.md:1564`, `app/docs/GRADE-MESTRA.md:927` |
| O84 | A | `b93b05b05`. O juiz reconhece a forma posicional da ata e usa suas bordas para entrada e saída. `app/ponto/juiz_batida.py:247`, `app/ponto/juiz_batida.py:313`, `app/docs/BACKLOG.md:1563` |
| O85 | A | `237c9b168` + `80da23e69`. O fechamento inclui a passada dos dias órfãos, e o deploy da cura está registrado. `app/ponto/services/fechamento.py:1009`, `app/ponto/services/fechamento.py:1056`, `app/docs/RELATO-ARQUIVO.md:6999` |
| O86 | D | A taxonomia encaminhou parte dos casos para outras obras. A investigação das formas próprias da O86 segue registrada. `app/docs/BACKLOG.md:1553`, `app/docs/GRADE-MESTRA.md:929` |
| O87 | A | `dfb0418c6`. A validação do cadastro chama a guarda de intervalo dentro do turno. O passivo dos sete templates ficou registrado. `app/escala/models.py:353`, `app/escala/models.py:620`, `app/docs/RELATO-ARQUIVO.md:7002`, `app/docs/RELATO-ARQUIVO.md:6878` |
| O88 | D | Causa própria do pareamento, registrada para andar com a O86. `app/docs/BACKLOG.md:1551`, `app/docs/GRADE-MESTRA.md:930` |
| O89 | A | `96a8c0d72` + `d90b9338b`. O motor trabalha com cópias das batidas, e o smoke das passadas repetidas está registrado. `app/ponto/motor_calculo_v2.py:2489`, `app/ponto/motor_calculo_v2.py:2521`, `app/docs/RELATO-ARQUIVO.md:6706` |
| O90 | D | O placar ainda extrai o hash gravado do último push. A correção do renderizador segue registrada. `bin/tickets_placar.sh:32`, `app/docs/BACKLOG.md:1560`, `app/docs/GRADE-MESTRA.md:1226` |
| O91 | E | `c5337c0fa` e o RELATO registram encerramento pelo corte de não instalar. Pouso da instalação ou obra sucessora [nao verificado]. `app/docs/BACKLOG.md:1559`, `app/docs/RELATO-ARQUIVO.md:6621` |
| O92 | D | A alimentação em lote está presente para a tela. A grade registra os demais chamadores como pendentes. `app/ponto/services/espelho.py:1190`, `app/docs/GRADE-MESTRA.md:75` |
| O93 | A | `0a657eb06` + `acfa037f3`. O motor exige fim real para herdar o dia, e o RELATO registra a cura das duas portas. `app/ponto/motor_calculo_v2.py:2707`, `app/ponto/turnos.py:255`, `app/docs/RELATO-ARQUIVO.md:6263` |
| O94 | D | Cura de código registrada no ar. A decisão sobre o pagamento já gravado continua aguardando aval. `app/docs/BACKLOG.md:1556`, `app/docs/GRADE-MESTRA.md:933` |

## 07/12 12:04 · sessao d8d7bef40143 · INVENTARIO-PODA-CADASTRO-0712 · leitura · origem=Code

RESUMO: achado 75 | proximo: sessao aplica A/B | onde: A=24 B=15 C=1 D=23 E=12

| ID | classe | prova (commit + arquivo:linha, ou dona+lugar, ou dono/vez) | [nao verificado]
|---|---|---|
| O95 | A | `27c2dd85a` e `eb87a7c21` + resgate da saída após o pareamento, preservando a pausa em curso. `app/ponto/turnos.py:1091`, `app/ponto/turnos.py:1508` |
| O96 | D | Cadastro do limite de pausa fora da meta. O motor ainda declara o limite em constante. `app/docs/BACKLOG.md:1555`, `app/ponto/motor_calculo_v2.py:826` |
| O97 | E | O selo funcional existe. Commit de pouso citando O97 [nao verificado]. `app/colaboradores/tests/test_gate_disputa_isento.py:110`, `app/docs/BACKLOG.md:1421` |
| O98 | C | Dona da fatia de documentação: O98. Vez registrada no aval de 04/12 para o fim da sequência do ESMERIL-V2, após o disparo de 20/20. O glossário principal segue aguardando vaga. `app/docs/BACKLOG.md:1917`, `app/docs/PROMPTS.md:3509`, `app/docs/BACKLOG.md:1327` |
| O99 | B | PRIORIDADE-ESPELHO-VERDADE-E-TRES-CORTES, item 5. O corte encerrou a O99 e encaminhou os casos à lista do admin de Cadastro. `app/docs/BACKLOG.md:1420`, `app/docs/BACKLOG.md:2814` |
| O101 | E | A trilha estruturada está na cópia. Commit de pouso citando O101 [nao verificado]. `app/colaboradores/views.py:190`, `app/docs/BACKLOG.md:1418` |
| O102 | E | A classe do relógio de 10 px está na cópia. Commit de pouso citando O102 [nao verificado]. `app/static/css/hasner-ponto.css:600`, `app/docs/BACKLOG.md:1417` |
| O103 | E | A porta por dia está na cópia e a O105 recebeu o TXT residual. Commit de pouso da porta citando O103 [nao verificado]. `app/ponto/portas/celula.py:836`, `app/docs/BACKLOG.md:1416` |
| O104 | E | O emissor retroativo está na cópia. Commit de pouso citando O104 [nao verificado]. `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:52`, `app/docs/BACKLOG.md:1415` |
| O105 | D | Aguarda decisão sobre substituir o TXT ou investigar `datas_falta`. `app/docs/BACKLOG.md:1414` |
| O106 | E | `ace162dea` registra o fechamento por medição. Pouso de implementação [nao verificado]. `app/docs/BACKLOG.md:1413`, `app/docs/RELATO-ARQUIVO.md:31261` |
| O107 | A | `6bde56bac` + início da sombra calculado pela duração medida, com guarda para medida ausente. `app/config/crons.py:245`, `app/config/crons.py:259`, `app/config/crons.py:350` |
| O108 | D | DIFF publicado e aplicação ainda sujeita a autorização. A previsão de pouso conjunto com a O9 consta no relato. `app/docs/BACKLOG.md:1411`, `app/docs/RELATO-ARQUIVO.md:28315` |
| O109 | B | O111 assumiu a pergunta no DIFF refeito. O relato registra que isso dispensa item próprio. `app/docs/RELATO-ARQUIVO.md:31253` |
| O110 | A | `90120fa6b` + função única de distância circular que preserva a fração. `app/escala/regua_defesa.py:398`, `app/docs/TICKETS.md:279` |
| O111 | A | `0488d42bc` + DIFF agrupado por `dia_da_jornada`. `app/ponto/management/commands/diff_calculador.py:214`, `app/docs/TICKETS.md:275` |
| O112 | A | `6bde56bac` + o push chama o script que atualiza e registra o topo do TICKETS. `bin/push.sh:8`, `bin/pos_push.sh:29` |
| O113 | E | Consulta em lote e contagens presentes. Commit de pouso citando O113 [nao verificado]. `app/colaboradores/services/situacional.py:155`, `app/core/management/commands/lavrar_placar_situacional.py:79`, `app/docs/BACKLOG.md:1406` |
| O114 | A | `a2e903e16` + DNA da célula com as chaves `hii2` e `hfi2`. `app/ponto/management/commands/gerar_celulas.py:29`, `app/docs/BACKLOG.md:1405` |
| O115 | B | S5b-CALCULADOR-ESCREVE entregou as três rubricas e o ancoramento por período. `app/docs/BACKLOG.md:1404`, `app/docs/RELATO-ARQUIVO.md:24247`, `app/docs/RELATO-ARQUIVO.md:24635` |
| O116 | B | S5b-CALCULADOR-ESCREVE incorporou a composição do mapa do motor e sua leitura pela lavratura. `app/docs/RELATO-ARQUIVO.md:24625`, `app/ponto/services/dia_pago.py:109` |
| O117 | E | O censo registrou zero casos e dispensou o corte. Entrega de implementação [nao verificado]. `app/docs/TICKETS.md:253`, `app/docs/GRADE-MESTRA.md:70` |
| O118 | A | `96beb8035` + sequência da grade construída com todas as pausas do dia. `app/escala/utils.py:1739`, `app/docs/BACKLOG.md:1401` |
| O119 | A | `801253ed4` + leitura e soma de todas as pausas no cálculo. `app/ponto/juiz_batida.py:126`, `app/ponto/juiz_batida.py:364`, `app/docs/BACKLOG.md:1394` |
| O120 | E | `14b1de9c8` registra a aplicação na competência 09. O script está na cópia e seu pouso pelo commit [nao verificado]. `bin/relavrar_o120_col221_09.py:74`, `app/docs/RELATO-ARQUIVO.md:23850` |
| O121 | D | A1 ganhou item próprio. A2 e A3 seguem no escopo da O121. `app/docs/BACKLOG.md:1192`, `app/docs/BACKLOG.md:1396` |
| O122 | A | `1d6cadf34` + restauração da barra de gestão e do quadro Atalhos na etapa 1. `app/templates/escala/tipos_lista.html:21`, `app/escala/views.py:108`, `app/docs/RELATO-ARQUIVO.md:50640` |
| O123 | D | A raia registra como pendente a prova de que as consultas ficam constantes entre N e 2N disputas. `app/docs/RELATO-CHAMADO-EM-RAIA.md:101`, `app/docs/BACKLOG.md:1398` |
| O124 | A | `4088657e8` + consumo do cadastro de tipos médicos e retirada de 15 campos da edição. `app/relatorios/views.py:285`, `app/core/views_config.py:490`, `app/docs/BACKLOG.md:1399` |
| O125 | D | A lista de Cadastro e a cobrança dos casos de Batida seguem abertas. `app/docs/BACKLOG.md:1400` |
| O126 | A | `c7b05d592` + os três leitores do flip recebem a assinatura de três valores. `app/ponto/services/flip_auto.py:201`, `app/ponto/services/flip_auto.py:215`, `app/ponto/services/flip_auto.py:290`, `app/docs/TICKETS.md:244` |
| O127 | D | O flip ainda monta os marcos pelo primeiro intervalo. `app/docs/BACKLOG.md:1390`, `app/ponto/services/flip_auto.py:218` |
| O128 | B | O122, etapa 1. O backlog vincula a saída da O128 à restauração da barra ou ao smoke da própria O122. `app/docs/BACKLOG.md:1387`, `app/docs/RELATO-ARQUIVO.md:50640` |
| O129 | D | A declaração dos 28 campos do wizard segue pendente, com dependência registrada na O127. `app/docs/BACKLOG.md:1388`, `app/docs/GRADE-MESTRA.md:69` |
| O130 | A | `62492b220` e `879fc7a26` + o compositor nomeia o marco que falta e o calendário exibe a frase no `title`. `app/ponto/services/dia_decidido.py:88`, `app/templates/colaboradores/partials/_calendario_grade.html:69`, `app/docs/RELATO-ARQUIVO.md:50910` |
| O131 | A | `d4af46e8d` + carregador plural de vínculos, usado pela entrada singular. `app/escala/alimentacao.py:107`, `app/escala/alimentacao.py:188`, `app/docs/RELATO-ARQUIVO.md:30056` |
| O132 | D | As pendências do filtro de amostras e do cálculo do p95 seguem registradas. `app/docs/BACKLOG.md:1568`, `bin/crons_duracao.py:43`, `bin/crons_duracao.py:50` |
| O133 | B | AUTO-CLEAR-NO-MARCO incorporou a retomada da O133. O corte posterior passou a execução ao VIGIA-DO-TMUX. `app/docs/BACKLOG.md:3240`, `app/docs/CORTES.md:640` |
| O134 | E | O registro do corte está concluído. Commit de pouso citando O134 [nao verificado]. `app/docs/CORTES.md:384`, `app/docs/BACKLOG.md:1570` |
| O135 | A | `48805bbf6` e `5d31530f8` + teto calculado a partir das famílias com parâmetro editável. `app/core/contratos_estruturais.py:1043`, `app/docs/CORTES.md:385` |
| O136 | D | A consulta ao juiz continua restrita ao ramo cujo rótulo já indica turno partido. `app/ponto/motor_calculo_v2.py:3961`, `app/docs/BACKLOG.md:1572` |
| O137 | B | O134 ESPINHA-ANTES-DA-UI. O backlog define o esmeril como parte do fechamento de cada família da O134. `app/docs/BACKLOG.md:1573` |
| O138 | D | A cura de origem segue registrada e o script ainda grava dados do Git no rodapé. `app/docs/BACKLOG.md:1575`, `bin/tickets_rodape.sh:63` |
| O139 | A | `bb0bd0fa4` + papel `prazo` no cadastro e selo de delegação presente. Os pousos de produto e instrumento constam na O221. `app/config/crons.py:2058`, `app/config/crons.py:2221`, `bin/tests/test_papel_prazo_nao_deriva.sh:68`, `app/docs/BACKLOG.md:1383` |
| O140 | A | `aa12ad699` + `furo_apurado` gravado na lavratura, com porta de preenchimento retroativo. `app/ponto/models.py:372`, `app/ponto/services/dia_pago.py:378`, `app/ponto/services/dia_pago.py:631`, `app/docs/RELATO-ARQUIVO.md:44176` |
| O141 | B | FLUXO 2 do fechamento assumiu as baixas de K4 e a definição de K6 após a entrega de K1. `app/docs/BACKLOG.md:1578`, `app/docs/RELATO-ARQUIVO.md:50985`, `app/docs/RELATO-ARQUIVO.md:50990` |
| O142 | A | `5bdf439ce` + o pareamento consulta o vínculo do próprio dia. Pouso conjunto registrado no relato. `app/ponto/turnos.py:1931`, `app/docs/TICKETS.md:212`, `app/docs/RELATO-ARQUIVO.md:37752` |
| O143 | D | Cadastro é o dono indicado. Seguem pendentes o censo de frota e a pauta administrativa com prazo. `app/docs/BACKLOG.md:1582` |
| O144 | D | Os dois leitores limitam a contagem ao dia atual no código. A prova por execução do relatório irmão segue pendente no backlog. `app/relatorios/views.py:211`, `app/relatorios/views.py:298`, `app/docs/BACKLOG.md:1583` |
| O145 | A | `32782d0d4` + a Gestão de HE lê as pontas reportadas pelo motor. `app/ponto/services/espelho.py:747`, `app/docs/TICKETS.md:193` |
| O146 | A | `cfd4ff830` e `ce212bb80` + campos de extra declarada na escala e consumo no motor. `app/escala/models.py:78`, `app/escala/models.py:83`, `app/ponto/motor_calculo_v2.py:1830`, `app/docs/RELATO-ARQUIVO.md:54183` |
| O147 | D | Medição do efeito financeiro pendente na competência exportada. `app/docs/BACKLOG.md:1584` |
| O148 | D | `90bc68d6f` cobre o item da foto contínua, com cron presente. O restante da obra conjunta de UI segue pendente. `app/config/crons.py:425`, `app/docs/BACKLOG.md:1585` |
| O149 | D | A entrega da lista administrativa de vínculos ainda consta como pendente. `app/docs/BACKLOG.md:1586` |
| O150 | E | O backlog registra o furo sem identificar o caso. Reprodução e dono atual [nao verificado]. `app/docs/BACKLOG.md:1587` |
| O151 | D | Julgamento dos chamados e retratação pela porta constam como encaixe ainda não iniciado. `app/docs/BACKLOG.md:1588` |
| O152 | B | O148 CALENDARIO DE FOLGAS é a dona da obra conjunta de UI, que inclui a busca da O152. `app/docs/BACKLOG.md:1585`, `app/docs/BACKLOG.md:1589` |
| O153 | D | Selo de autorização registrado como encaixe ainda não iniciado. `app/docs/BACKLOG.md:1596` |
| O154 | A | `a62593f78` + busca pelo mesmo rótulo canônico que a tela exibe. `app/escala/views.py:231`, `app/docs/RELATO-ARQUIVO.md:28970` |
| O155 | B | ESMERIL-SEM-DIAS-PREVISTOS incorpora explicitamente o selo `espelho_x_fechamento_dias`. `app/docs/BACKLOG.md:2261` |
| O156 | D | A soma dos minutos exibidos e a linha de folga trabalhada seguem pendentes na entrega conjunta de O27 e O33. `app/docs/BACKLOG.md:1592` |
| O157 | D | A migração do art. 130 para o catálogo segue pendente. A projeção ainda filtra por `falta`. `app/docs/BACKLOG.md:1593`, `app/ferias/models.py:144`, `app/ferias/models.py:148` |
| O158 | A | `4d8e37f86` + o selo exige que o marcador aponte para uma obra existente e aberta. `bin/tests/test_hook_nao_cobra_congelado.sh:119`, `bin/tests/test_hook_nao_cobra_congelado.sh:143`, `app/docs/BACKLOG.md:1594` |
| O159 | B | H06-FALTA-PELA-GRADE assumiu o cálculo da falta integral pelo previsto da grade, com rederivação em LEI-H12H06-B-A. `app/docs/BACKLOG.md:2061`, `app/docs/BACKLOG.md:2082`, `app/docs/BACKLOG.md:2085`, `app/chamados/services/materializacao.py:1072` |
| O160 | E | A guarda está no deploy. `32346df6e` menciona o título em um registro do relato. Commit de pouso citando O160 [nao verificado]. `bin/deploy.sh:101`, `app/docs/BACKLOG.md:1597` |
| O161 | D | UI-EDITAR-RAIZ entregou Editar na raiz. Copiar segue pendente para a raiz e aparece na linha filha. `app/docs/BACKLOG.md:1598`, `app/docs/BACKLOG.md:2140`, `app/templates/escala/tipos_lista.html:58`, `app/templates/escala/tipos_lista.html:92` |
| O162 | B | O30 F2 recebe explicitamente os dois ajustes de rótulo do drawer de Ausências. `app/docs/BACKLOG.md:1599` |
| O163 | B | O137 ESMERIL-NO-RASTRO é a dona do SEXTO-BANCO, com pouso nomeado para o esmeril de Ausência. `app/docs/BACKLOG.md:1600`, `app/docs/RELATO-ARQUIVO.md:33163` |
| O164 | B | CHAMADO-EM-RAIA, parte 1, contém a sequência C2, C3, C4 e C1. O pouso da raia foi registrado na O221. `app/docs/BACKLOG.md:1577`, `app/docs/BACKLOG.md:1601`, `app/docs/BACKLOG.md:1383` |
| O165 | D | Censo de dependências aberto em outubro. Há resposta parcial registrada e o fechamento do censo [nao verificado]. `app/docs/BACKLOG.md:1602`, `app/docs/PROMPTS.md:860` |
| O166 | B | O139 PAPEL-PRAZO é a dona indicada para a implementação do papel e a migração dos crons. `app/docs/BACKLOG.md:1603`, `app/docs/BACKLOG.md:1576` |
| O167 | A | `e7dcd9701` + os quatro cadastros usam o mixin de somente leitura. `app/ponto/admin.py:38`, `app/escala/admin.py:19`, `app/colaboradores/admin.py:33`, `app/colaboradores/admin.py:48`, `app/docs/RELATO-ARQUIVO.md:33165` |
| O168 | A | `d33c0a899` + o evento e a varredura consultam a guarda de conversa. A agenda ainda declara `--executar` e o zero de `CSF_RETRATADO` [nao verificado]. `app/ponto/services/cartorio.py:1273`, `app/ponto/management/commands/supra_juiz.py:218`, `app/config/crons.py:599` |
| O169 | A | `bede09aad` e `ca978f65d` + fechamento por lastro na célula do próprio dia e tratamento dos encerrados sem lastro. `app/ponto/services/cluster_espurio.py:53`, `app/ponto/services/cluster_espurio.py:88`, `app/ponto/management/commands/detectar_cluster_espurio.py:46` |
| O170 | D | Plano dos 12 ganchos registrado. A migração posterior ainda cita C1 da O170 como dependência. `app/docs/BACKLOG.md:1608`, `app/docs/BACKLOG.md:1689`, `app/docs/GRADE-MESTRA.md:662` |

## 07/12 12:03 · sessao cbeb156fdce2 · INVENTARIO-PODA-CADASTRO-0712 · leitura · origem=Code

RESUMO: achado 67 | proximo: sessao aplica A/B | onde: A=21 B=5 C=0 D=39 E=2

| ID | classe | prova (commit + arquivo:linha, ou dona+lugar, ou dono/vez) | [nao verificado]
|---|---|---|
| O171 | D | Dono ESTRUTURA. Falta conferir o gravado depois do primeiro evento. `app/docs/BACKLOG.md:1609`. Fora das raias da ordem vigente em `app/docs/BACKLOG.md:8` e `app/docs/BACKLOG.md:9`. |
| O172 | D | A data do dia ainda falta na composição da impressão. `app/docs/BACKLOG.md:1610`, `app/ponto/services/cartorio.py:498`. |
| O173 | D | O vermelho de outubro foi dado como resolvido. A verificação na direção ar → disco segue aberta. `app/docs/BACKLOG.md:1611`. |
| O174 | D | O backlog registra a diferença entre cron e worker e pede a documentação dos dois caminhos e do reload agendado. Pouso com o ID [nao verificado]. `app/docs/BACKLOG.md:1612`. |
| O175 | D | A remedição registrou a falta da guarda. O comando da cópia ainda chama `recompute_turnos` no intervalo inteiro. `app/docs/BACKLOG.md:1613`, `app/ponto/management/commands/materializar_turnos.py:24`. |
| O176 | D | A decisão registrada mantém a liberação por título e condiciona a retomada à reativação do fabricante. `app/docs/BACKLOG.md:2206`. |
| O177 | D | Falta a soma da segunda pausa nos dois caminhos de cálculo que ficaram fora da entrega de geometria. `app/docs/BACKLOG.md:1615`. |
| O178 | D | Continua aberta a definição de prazo e responsável pela leitura da pauta. `app/docs/BACKLOG.md:1616`. |
| O179 | E | A causa segue indeterminada entre ESTRUTURA e BATIDA. Dono, commit de cura e implementação [nao verificado]. `app/docs/BACKLOG.md:1617`. |
| O180 | D | Dono CADASTRO. A regeneração pelo DP depende de autorização. `app/docs/BACKLOG.md:1618`. |
| O181 | D | Dono ESTRUTURA. O contador está registrado e a trilha nominal continua pendente. `app/docs/BACKLOG.md:1619`. |
| O182 | A | `5eb61383f` e `2b7891ed0`. A porta da suíte chama `trava_teste.sh` em `bin/suite.sh:888`. O marco está registrado em `app/docs/RELATO-ARQUIVO.md:38151`. |
| O183 | D | `urgencia_declarada` está na árvore. A correção do estoque continua atribuída a ESTRUTURA e aguarda o DIFF e o apply. `app/chamados/juizes.py:2694`, `app/docs/BACKLOG.md:1621`. |
| O184 | B | Dona **CASA-ESCALA-E4**. O relato da obra registra a retirada de `minutos_previstos_periodo` com lápide, presente em `app/escala/utils.py:2267`. `app/docs/RELATO-ARQUIVO.md:50315`, `app/docs/RELATO-ARQUIVO.md:50318`. |
| O185 | D | O `--forcar` ficou para uma fatia própria após a passagem da O135 pela saída existente. `app/docs/BACKLOG.md:1623`. |
| O186 | D | O backlog registra fechamento e a chamada do selo está na árvore. Commit com O186 no anexo [nao verificado]. `app/docs/BACKLOG.md:1624`, `bin/pre-push.sh:16`. |
| O187 | D | O mapa de leitores está registrado na fila 2, com construção condicionada ao fechamento da matriz. `app/docs/BACKLOG.md:1625`. |
| O188 | D | O selo por chamada está registrado na fila 2, com ordem de aguardar o estrutural. `app/docs/BACKLOG.md:1626`. |
| O189 | D | A medição prometida está publicada. Commit com O189 no anexo [nao verificado]. `app/docs/BACKLOG.md:1627`, `app/docs/RELATO-ARQUIVO.md:37476`. |
| O190 | D | A chamada do núcleo pelo vigia ficou registrada na fila 2 para depois do CERT-AST. `app/docs/BACKLOG.md:1628`. |
| O191 | A | `fdd6f42cc` e `b9c7e68dd`. O montador consulta `realizado_do_dia` e trata o retorno sem turno em `app/escala/utils.py:2182` e `app/escala/utils.py:2195`. |
| O192 | B | Dona **CERT-AST**. O backlog atribui expressamente a correção da montagem ao pouso da CERT-AST. `app/docs/BACKLOG.md:1630`. |
| O193 | D | Instrumento com pouso próprio, previsto junto à janela do CERT-AST. Os dois trabalhos foram registrados como suspensos. `app/docs/BACKLOG.md:1631`, `app/docs/RELATO-ARQUIVO.md:35673`. |
| O194 | D | Dono ESTRUTURA. O teto da lavra está registrado como defeito separado, ainda por construir. `app/docs/BACKLOG.md:1632`. |
| O195 | A | `8fce49673` e `c8031f6d3`. A atribuição do dia usa o envelope em `app/ponto/turnos.py:255`, com caso de borda em `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:71`. A relavratura da 09 tem autorização separada em `app/docs/BACKLOG.md:1633`. |
| O196 | D | A ampliação da foto da porta de relavratura foi registrada sem construção. `app/docs/BACKLOG.md:1634`. |
| O197 | A | `faa783e1e`. O teto para faltas está em `app/ponto/services/fechamento.py:447`. A cobertura de futuro e de isenção está em `app/relatorios/tests/test_o197_futuro_nao_e_em_aberto.py:236` e `app/relatorios/tests/test_o197_futuro_nao_e_em_aberto.py:433`. |
| O198 | A | `2eb92a989`. A porta recusa falta em dia sem jornada em `app/ponto/precedencia.py:540`. O passivo ficou parado após o censo, conforme `app/docs/BACKLOG.md:1636`. |
| O200 | A | `d29b7f142`. O pino consulta `classificar_posicao` e `raio_do_posto` em `app/colaboradores/views.py:2590`. |
| O201 | D | A regra 2 do selo segue como questão de desenho na fila de instrumento. `app/docs/BACKLOG.md:1639`. |
| O202 | D | O cálculo dos pings ficou expressamente fora do escopo da O200 e registrado na fila 2. `app/docs/BACKLOG.md:1640`. |
| O203 | D | O caso de esvaziar a célula PROTEGE no mesmo commit está registrado como pendente do selo. `app/docs/BACKLOG.md:1641`. |
| O204 | A | `d2cf66065`. O leitor único de hora está em `app/api/hora_do_aparelho.py:98` e a validação em `app/api/hora_do_aparelho.py:124`. A linha do placar ficou em `DESCARTADAS-SEM-LEITOR`, em `app/docs/BACKLOG.md:1924`. |
| O205 | D | A verificação da árvore após a reversão ficou registrada, sem construção. `app/docs/BACKLOG.md:1643`. |
| O206 | A | `b5700cbb7` e `d6cadadb5`. A ação Cobrar está ligada no painel em `app/templates/chamados/partials/modal_fio.html:389`, com definição em `app/templates/chamados/partials/_js_cobranca.html:47`. |
| O207 | A | `353818c56`. O modo de início por data declarada está em `app/colaboradores/views_fase.py:23` e é aplicado em `app/colaboradores/views_fase.py:89`. |
| O209 | A | `212b25a7b`. O DIFF de frota pedido foi publicado em `app/docs/RELATO-ARQUIVO.md:34553`. A conferência da relavratura está registrada em `app/docs/RELATO-ARQUIVO.md:34516`. |
| O210 | D | A deriva do fechamento segue na fatia própria, com apply pendente no backlog e complementos atribuídos à O210. `app/docs/BACKLOG.md:1647`, `app/docs/BACKLOG.md:1231`. |
| O211 | A | `4adbbfff6` e `037ae7159`. O cadastro está em `app/core/models.py:119` e a régua consulta as aplicações por empresa em `app/core/regua_cct.py:253`. |
| O212 | D | A falta da FK foi contornada com dump completo. A correção do incremental segue registrada na fila 2. `app/docs/BACKLOG.md:1386`. |
| O213 | B | Dona **O306 — BUG-RESPOSTA-NAO-PERSISTE** para o censo pedido. O backlog registra que o censo foi entregue no trabalho da O306. `app/docs/BACKLOG.md:1648`, `app/docs/BACKLOG.md:1776`. |
| O214 | A | `bf83856d2` e `a28ca8cf3`. A recusa e a autorização em lote estão em `app/ponto/portas/he.py:317` e `app/ponto/portas/he.py:554`. A trava e o caso da pauta DP estão em `app/folha/porta_export.py:720` e `app/ponto/tests/test_o214_item4_dia_do_admin.py:299`. |
| O215 | D | A comparação dos dois TXTs está registrada como medição pendente na sombra, com decisão reservada ao solicitante. `app/docs/BACKLOG.md:1650`. |
| O216 | D | Falta republicar o número de entrada da L-103 após a cura da O195. `app/docs/BACKLOG.md:1651`. |
| O217 | B | Dona **O218 — BATERIA-DA-LAVRATURA**. O escopo da O218 inclui expressamente a cura na origem e a prova de ponto fixo. `app/docs/BACKLOG.md:1382`, `app/docs/BACKLOG.md:1652`. |
| O218 | A | `1b6d5d029` e `b43726155`. A bateria prova uma passada suficiente e igualdade entre uma e duas passadas em `app/ponto/tests/test_bateria_lavratura.py:169` e `app/ponto/tests/test_bateria_lavratura.py:193`. |
| O219 | A | `d20a0e452` e `1ceed412b`. A versão declarada entra na impressão em `app/ponto/services/cartorio.py:162` e `app/ponto/services/cartorio.py:527`. O TXT novo da 09 e a pauta DP foram registrados como ato separado em `app/docs/BACKLOG.md:1365`. |
| O220 | A | `cd37557ae`. A transferência das histórias está identificada em `app/docs/LAPIDES.md:3`, com o resultado da redução registrado em `app/docs/BACKLOG.md:1384`. |
| O221 | A | `bb0bd0fa4`, `d06253074` e `52bfc524b`. O cadastro de papéis está em `app/config/crons.py:2158`, o selo em `bin/tests/test_papel_prazo_nao_deriva.sh:68` e o comando da raia de chamados em `app/chamados/management/commands/reconciliar_chamados.py:1`. |
| O222 | A | `b92cbc7f2`. `julgar_colab` relê o dia após a emissão no mesmo ato em `app/ponto/services/cartorio.py:1136` e `app/ponto/services/cartorio.py:1142`. |
| O223 | A | `ae775a7b0` e `04392fe41`. O formulário da aplicação está em `app/core/views_config.py:390`, a gravação do regime em `app/colaboradores/views.py:538` e o censo de escritores em `app/core/tests/test_o223_porta_humana_da_aplicacao.py:219`. |
| O224 | A | `9cf555923` e `0093834b1`. As histórias movidas estão em `app/docs/LAPIDES.md:23`. As tabelas de consulta estão em `app/docs/JUIZES.md:17` e `app/docs/CRONS.md:19`. |
| O225 | D | A tag sem chamador segue registrada como achado do pouso A da O211, na fila de instrumento ou UI conforme a cura. `app/docs/BACKLOG.md:1380`. |
| O226 | D | O censo dos leitores dos dois predicados segue pendente na fila de instrumento. `app/docs/BACKLOG.md:1379`. |
| O227 | D | A recusa da leitura segue registrada na fila de instrumento posterior à O211. `app/docs/BACKLOG.md:1378`. |
| O228 | A | `cb6cd3425`, `31fce87c5` e `c1d3a6e49`. Os censos de célula e turno estão em `bin/esmeril_celula_censo.py:153` e `bin/esmeril_turno_censo.py:258`. O pareador recebe o envelope do chamador em `app/ponto/turnos.py:1178`. |
| O229 | D | Os sete achados ficaram em fila própria, com donos distintos por caso, sem início registrado. `app/docs/BACKLOG.md:1649`. |
| O230 | D | `e38d4039b` comprova o primeiro pouso, com a sonda na árvore. O segundo pouso e o selo prometido seguem sem prova [nao verificado]. `bin/sonda_leitura.sh:17`, `app/docs/BACKLOG.md:1653`. |
| O231 | B | Dona **LASTRO-PARTE-2**. O backlog passa o fechamento ao reconciliador e atribui ao comando a função de vigia. O comando usa o mesmo resultado de `julgar` para imprimir e vigiar. `app/docs/BACKLOG.md:2042`, `app/ponto/management/commands/fechar_cobranca_com_lastro.py:53`, `app/ponto/management/commands/fechar_cobranca_com_lastro.py:77`. |
| O232 | A | `c7b8bfdb2` e `a5ae50138`. O juiz da pausa e a guarda que aproveita a saída posicional estão em `app/ponto/turnos.py:898` e `app/ponto/turnos.py:1053`. |
| O233 | D | O contador de item aberto sem commit foi destinado ao segundo pouso da O230. O medidor presente conta a idade do commit à frente. A entrega do contador pedido [nao verificado]. `app/docs/BACKLOG.md:1655`, `bin/raias_estado.py:123`. |
| O234 | D | O selo que deve recusar contagem vencida está registrado na fila de instrumento, sem cura registrada. `app/docs/BACKLOG.md:1370`. |
| O235 | D | O conflito entre o rótulo e o valor que o wizard grava foi medido. A posição após a O207 era da raia de outubro. `app/docs/BACKLOG.md:1656`, `app/escala/services/cadastro_tipo.py:246`. |
| O236 | D | Falta abrir a retenção por motivo. A referência é `motivos_retencao_celula`, indicada em `app/docs/BACKLOG.md:1371`. |
| O237 | D | O censo das três cópias foi feito. A migração dos scripts e o selo seguem pendentes. `app/docs/BACKLOG.md:1372`. |
| O238 | D | A O219 recebeu o item sobre a leitura da mudança de valor. O item da trilha com modelo incorreto segue registrado em aberto. `app/docs/BACKLOG.md:1373`. |
| O239 | E | O diagnóstico foi registrado. O caminho e o dono das duas escritas, assim como um commit de cura, seguem [nao verificado]. `app/docs/BACKLOG.md:1374`. |

## 07/12 12:03 · sessao d247318eabc0 · INVENTARIO-PODA-CADASTRO-0712 · leitura · origem=Code

RESUMO: achado 43 | proximo: sessao aplica A/B | onde: A=29 B=14 C=2 D=42 E=0

| ID | classe | prova (commit + arquivo:linha, ou dona+lugar, ou dono/vez) | [nao verificado]
|---|---|---|
| O240 | D | Correção do veredito da suíte registrada na fila de instrumento. `app/docs/BACKLOG.md:1375` |
| O241 | D | Medição dos 7+7 commits registrada para decidir o destino das duas raias. `app/docs/BACKLOG.md:1376` |
| O242 | D | Medição e correção do selo da corrente aguardam pouso próprio de instrumento. `app/docs/BACKLOG.md:1377` |
| O243 | C | A liberação cabe ao responsável pelo aval. A ordem vigente marca `PAREI` até os contratos chegarem a 20/20 e haver liberação. `app/docs/BACKLOG.md:9`, `app/docs/BACKLOG.md:838`, `app/docs/BACKLOG.md:1657` |
| O244 | D | Documentação dos contratos por família registrada, com gatilho de 20/20. `app/docs/BACKLOG.md:1659` |
| O245 | D | `0bfbb7f60` cobre a camada de cobertura do mapa. O diagrama completo segue condicionado a 20/20. `app/docs/BACKLOG.md:926`, `app/docs/BACKLOG.md:1660` |
| O246 | D | Backfill registrado atrás da O48, do RECALC-09 e da O219. `app/docs/BACKLOG.md:1661` |
| O247 | A | `fb3f6ad98`. Pareador lê `batidas_apuraveis` e o tripwire cobre o universo. `app/ponto/management/commands/reconciliar_fantasmas.py:96`, `bin/tests/test_esmeril_batida_censo.sh:46`, `app/docs/BACKLOG.md:1662` |
| O248 | B | O258, CHAMADO-X-JUIZ-EM-PARALELO, absorve o juiz do dia encerrado no item 1. `app/docs/BACKLOG.md:1663`, `app/docs/BACKLOG.md:1671` |
| O249 | B | O258, CHAMADO-X-JUIZ-EM-PARALELO, absorve o juiz do par completo como complemento. `app/docs/BACKLOG.md:1664`, `app/docs/BACKLOG.md:1671` |
| O250 | A | `30d48a4d9`. Leitor da declaração por raia integrado ao gerador de estado. `bin/raias_estado.py:89`, `bin/gerar_estado.py:216`, `app/docs/TICKETS.md:172` |
| O251 | D | Prévia e campo de cadastro seguem registrados em duas frentes, com DIFF e reversão para o cadastro. `app/docs/BACKLOG.md:1666` |
| O252 | B | O141 assumiu o crivo do botão, O48 passo 5 assumiu a migração, e FLUXO 2 M1 assumiu a baixa do carimbo como conforme. `app/docs/BACKLOG.md:1578`, `app/docs/BACKLOG.md:477`, `app/docs/RELATO-ARQUIVO.md:50935`, `app/core/juizes.py:546` |
| O253 | B | O256, UI-RETRATO-TRIAGEM, substitui o aval anterior e absorve a parte entregue na E1. `app/docs/BACKLOG.md:1250`, `app/docs/BACKLOG.md:1668` |
| O254 | A | `27c1b4f6a` e `850d4eecb`. Leitor registrado no contrato de batida e tratamento do furo só de pausa na retenção. `app/core/contratos_estruturais.py:380`, `app/folha/export.py:1238`, `app/docs/TICKETS.md:164`, `app/docs/TICKETS.md:167` |
| O255 | A | `4242f1ddc`. O hook obtém o próximo item pelo marcador. `bin/hook_stop_fila1.py:368`, `app/docs/BACKLOG.md:1249` |
| O256 | C | Dona da construção é a raia de UI. O despacho de 05/12 registra a fatia do próximo responsável por dia, com vez depois da espinha. `app/docs/BACKLOG.md:1250`, `app/docs/RELATO.md:239` |
| O257 | B | CONTRATOS-RESTANTES-E1-E2-FOLHA-K6 assumiu a autoridade e os leitores de `gerar_celulas`, incluindo o ramo de holerite no K9. `app/docs/BACKLOG.md:1690`, `app/docs/CORTES.md:427` |
| O258 | D | `f1249fa83` cobre o item 1. A própria linha mantém o item 2 e os predicados restantes como pendentes. `app/docs/BACKLOG.md:1671` |
| O259 | A | `7834b94d1` e `649a9e7b5`. Autoridade do cálculo do par declarada e pendentes da família baixados. `app/core/juizes.py:1221`, `app/core/juizes.py:1301`, `app/docs/BACKLOG.md:1672` |
| O260 | A | `c2ab8cf58`. Retorno de `motivos_retencao_celula` respeita `com_dias=True`. `app/folha/export.py:1332`, `app/folha/export.py:1334`, `app/docs/TICKETS.md:161` |
| O261 | A | `bc37d1c60`. Marco de fechamento e elo do vigia com `--alarme-passivo` na árvore. `app/docs/BACKLOG.md:1677`, `app/config/crons.py:1774` |
| O262 | A | `3bf5337ec`. A declaração da família escala tem teste e exceção registrados na matriz. `app/core/contratos_estruturais.py:449`, `app/docs/BACKLOG.md:1730` |
| O263 | A | `5d157d1f4`. O desconto do intervalo está no cálculo comum do noturno. `app/ponto/motor_calculo_v2.py:1105`, `app/docs/BACKLOG.md:1731` |
| O264 | B | O277, SDF-FERIADO-SEM-DOBRA, recebeu o resíduo após o corte que cancelou a cura anterior. `app/docs/BACKLOG.md:1733`, `app/docs/BACKLOG.md:1746` |
| O265 | B | O48, FECHAMENTO-ONLINE, passo 6. O corte põe a atualização da foto pelo dia encerrado nesse passo. `app/docs/PROMPTS.md:1214`, `app/docs/BACKLOG.md:1497`, `app/docs/BACKLOG.md:1734` |
| O266 | B | CONTRATOS-RESTANTES-E1-E2-FOLHA-K6, itens E1/E2. Os cortes atribuem as duas autoridades à CASA-ESCALA-E5 e à CASA-ESCALA-E4. `app/docs/BACKLOG.md:1690`, `app/docs/CORTES.md:435`, `app/docs/CORTES.md:438` |
| O267 | B | O256, UI-RETRATO-TRIAGEM, etapa E2. O corte atribui à E2 a coluna que conta os dias que seguram a folha. `app/docs/PROMPTS.md:1217`, `app/docs/BACKLOG.md:1250`, `app/docs/BACKLOG.md:1736` |
| O268 | B | O258, CHAMADO-X-JUIZ-EM-PARALELO, item 3. O corte põe os três juízes de instante nesse item. `app/docs/PROMPTS.md:1216`, `app/docs/BACKLOG.md:1671`, `app/docs/BACKLOG.md:1737` |
| O269 | D | Relavra da 09 registrada com prova do retrato, DIFF, reversão e autorização para aplicar. Aplicação [nao verificado]. `app/docs/BACKLOG.md:1738`, `app/docs/RELATO.md:5209` |
| O270 | D | Registrada atrás da O263-FT. O motor comercial ainda condiciona o trecho à duração superior a seis horas. `app/docs/BACKLOG.md:1739`, `app/ponto/motor_calculo_v2.py:3538` |
| O271 | A | `7ea7d4028`. O comercial chama a régua comum de pontualidade. `app/ponto/motor_calculo_v2.py:3600`, `app/docs/RELATO-ARQUIVO.md:1569` |
| O272 | A | `aad64415a`. Recorte dos intervalos pela janela efetiva do turno. `app/ponto/motor_calculo_v2.py:2098`, `app/docs/BACKLOG.md:1741` |
| O273 | A | `d9a32f552`. A porta marca a recusa de sistema como revogada. O acervo de revogações ficou para o cron. `app/ponto/portas/he.py:461`, `app/docs/BACKLOG.md:1742` |
| O274 | D | Correção do alvo do fio no drawer registrada na fila de UI, com smoke de clique pendente. `app/docs/BACKLOG.md:1743` |
| O275 | D | Obra interrompida. O corte posterior mantém a necessidade de aval próprio e os pré-requisitos de retomada. `app/docs/BACKLOG.md:1744`, `app/docs/CORTES.md:276` |
| O276 | B | R1-H-PORTAO-DE-26H é a entrega sob outro nome, com o teto do dia no pareador. `app/docs/RELATO-ARQUIVO.md:46507`, `app/ponto/turnos.py:1440` |
| O277 | D | O lado SDF depende do pouso da O275 para ler o flag. `app/docs/BACKLOG.md:1746` |
| O278 | A | `587a55d57`. O hook julga o fechamento pela coluna de estado e pelo tachado da descrição. `bin/hook_stop_fila1.py:156`, `app/docs/BACKLOG.md:1747` |
| O279 | D | Religamento registrado e parado na decisão sobre a forma de execução. `app/docs/BACKLOG.md:1748`, `app/docs/GRADE-MESTRA.md:405` |
| O280 | D | `2d8bfd1f8` comprova o pouso do módulo. A troca do motor prevista pela obra segue parada no portão e no aval. `app/ponto/calculador/periodo.py:334`, `app/docs/BACKLOG.md:1749`, `app/docs/GRADE-MESTRA.md:1850` |
| O281 | D | A medição do bloco A permanece registrada como leitura antiga. A transferência para O280 cobre o bloco B. `app/docs/BACKLOG.md:1751`, `app/docs/GRADE-MESTRA.md:235` |
| O282 | D | Construção depende da medição do item A3 da O281. `app/docs/BACKLOG.md:1752` |
| O283 | D | O selo das duas cascas depende da O274 e da correção dos destinos nos hosts. `app/docs/BACKLOG.md:1753`, `app/docs/GRADE-MESTRA.md:406` |
| O284 | A | `8c545a89f`. Job do espelho e deduplicação do pedido em curso. A parte de consultas foi atribuída à O280. `app/relatorios/lote_espelho.py:98`, `app/docs/BACKLOG.md:1754`, `app/docs/TICKETS.md:135` |
| O285 | D | Suporte a `--lido` registrado. O script de simulação ainda chama `--recalcular`. `app/docs/BACKLOG.md:1755`, `bin/simular_folha.sh:73` |
| O286 | A | `ba2892190`. A sombra está configurada para o host `sombra_db`. `app/config/settings/sombra.py:47`, `app/docs/RELATO-ARQUIVO.md:1551` |
| O287 | B | O280, MOTOR-V3-UM-PERIODO, é a dona do esmeril adversarial da V3. `app/docs/BACKLOG.md:1757` |
| O288 | A | `bb3e47f20`. A rubrica 8069 compara a soma de atraso e saída antecipada. `app/relatorios/cartao_pela_celula.py:261`, `app/docs/BACKLOG.md:1758` |
| O289 | A | `691f1a35d`. A sétima testemunha devolve um motivo explícito quando a medição falha. `app/folha/porta_export.py:85`, `app/docs/BACKLOG.md:1759` |
| O290 | A | `53872a001`. O selo agrega os campos `_nao_medido` pelos motivos retornados. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:262`, `app/docs/BACKLOG.md:1760` |
| O291 | B | O292, FALHAS-SOMA-NUMERO-DA-COMPETENCIA, incorporou a correção documental no mesmo commit. `app/docs/BACKLOG.md:1761`, `app/docs/RELATO-ARQUIVO.md:1445` |
| O292 | A | `2613da74a`. O portão separa `falhas_proprias` de `falhas_da_competencia`. `app/folha/porta_export.py:798`, `app/docs/BACKLOG.md:1762` |
| O293 | D | A separação no snapshot segue aberta. O registro ainda grava a soma. `app/docs/BACKLOG.md:1763`, `app/folha/porta_export.py:817` |
| O294 | D | Investigação da alteração do TXT da 09 aguarda leitura da trilha e decisão sobre Pauta DP. `app/docs/BACKLOG.md:1764`, `app/docs/GRADE-MESTRA.md:409` |
| O295 | A | `579d40d36`. O detector casa tokens sem distinção de caixa e valida a forma do achado. `bin/nome_no_texto.py:74`, `bin/nome_no_texto.py:86`, `app/docs/BACKLOG.md:1765` |
| O296 | D | A correção dos comentários segue aberta, com aval específico pendente para o sítio protegido. `app/docs/BACKLOG.md:1766`, `app/docs/RELATO.md:5298` |
| O297 | D | Vigia da retenção segue registrado. `5fdb03e50` cobre o complemento de Stop e commit. `app/docs/BACKLOG.md:1767`, `app/docs/RELATO-ARQUIVO.md:50628` |
| O298 | D | Guarda da medição declarada segue registrada após correções parciais. `app/docs/BACKLOG.md:1768`, `app/docs/GRADE-MESTRA.md:412` |
| O299 | D | O leitor do topo ainda busca marcas na prosa. `app/docs/BACKLOG.md:1769`, `bin/gerar_backlog_topo.py:30` |
| O300 | D | Alimentação da régua e do feriado registrada para o passo 5 da O280. `app/docs/BACKLOG.md:1770` |
| O301 | D | Guarda de unicidade das chaves de `CASOS` registrada na fila de instrumento. `app/docs/BACKLOG.md:1771`, `app/docs/GRADE-MESTRA.md:414` |
| O302 | D | Identificação e atribuição de responsável à suíte órfã registradas na fila de instrumento. `app/docs/BACKLOG.md:1772` |
| O303 | D | Selo do invariante de `sem_carimbo` registrado na fila de instrumento. `app/docs/BACKLOG.md:1773` |
| O304 | D | Deduplicação da pontualidade espera o aval da reancoragem. `app/docs/BACKLOG.md:1774` |
| O305 | D | Correção das referências registrada para o próximo toque em `periodo.py`. `app/docs/BACKLOG.md:1775` |
| O306 | A | `4ae5d677a`. A cura da escolha do marco está em `entrada_de_marco`. `app/chamados/juizes.py:600`, `app/docs/TICKETS.md:123` |
| O307 | A | `5b52ff7f0`. O rodapé distingue o estado em curso do caderno encerrado. `app/templates/relatorios/_lote_espelho_progresso.html:73`, `app/templates/relatorios/_lote_espelho_progresso.html:79`, `app/docs/BACKLOG.md:1777` |
| O308 | D | Correção do contexto do vínculo segue aberta. O registro de dezembro trata a volta ao contexto em obra própria. `app/docs/BACKLOG.md:1778`, `app/docs/BACKLOG.md:2842` |
| O309 | A | `5b52ff7f0`. A tela explica a queda ao piso legal e mostra o alerta no escopo do empate. `app/templates/core/config/aplicacoes.html:48`, `app/templates/core/config/aplicacoes.html:67`, `app/docs/BACKLOG.md:1779` |
| O310 | A | `5b52ff7f0` levou “O que fazer” ao cabeçalho. `3ea519d7f` entregou a lente. `app/templates/colaboradores/partials/painel_colaborador.html:26`, `app/folha/views_retrato.py:492`, `app/docs/BACKLOG.md:1789` |
| O311 | D | Push nativo e cobrança de disputa seguem abertos na fila de UI. `app/docs/BACKLOG.md:1781` |
| O312 | D | Falta o caso sintético de HE para o smoke da O214. `app/docs/BACKLOG.md:1782` |
| O313 | A | `077ffaa49`. O medidor de obras interrompidas está integrado ao gerador de estado. `bin/interrompidas_estado.py:85`, `bin/gerar_estado.py:237`, `app/docs/TICKETS.md:129` |
| O314 | D | Medição de possível cobrança em dobro segue aberta. `app/docs/BACKLOG.md:1784`, `app/docs/GRADE-MESTRA.md:237` |
| O315 | D | Recorte da mensagem para a classe P segue registrado como aberto. `app/docs/BACKLOG.md:1785`, `app/docs/GRADE-MESTRA.md:1034` |
| O316 | D | Entregas parciais documentadas. O item I17 segue retido até a troca do motor. `app/docs/BACKLOG.md:1786`, `app/docs/RELATO-ARQUIVO.md:362` |
| O317 | B | O261, BUG-FIO-MORTO-CHAMADO, incorpora o passivo pela porta como item 2. `app/docs/BACKLOG.md:188`, `app/docs/BACKLOG.md:1796` |
| O318 | A | `7678542a6` e `bcc8a8ba9`. O card usa a resposta da porta para ocultar o formulário quando o caso está em regularização. `app/chamados/services/declaracao_texto.py:536`, `app/templates/chamados/partials/_card_atendimento.html:222` |
| O319 | D | Smoke de gravação separado, registrado com dependências da O317 e da O318. `app/docs/BACKLOG.md:1802` |
| O320 | A | `fade91bd6`. Comando e serviço da pauta de discordantes por dono presentes. A reconciliação do universo em produção segue [nao verificado]. `app/ponto/management/commands/pautas_discordantes.py:56`, `app/ponto/services/pautas_dos_discordantes.py:168`, `app/docs/RELATO-ARQUIVO.md:44074` |
| O322 | A | `f2375ab00`. Os dois portões do cartório verificam o afastamento antes de cobrar. `app/ponto/services/cartorio.py:1944`, `app/ponto/services/cartorio.py:1996` |
| O323 | A | `e876a6e27`. Campo editável na tela e gravação com trilha de auditoria. `app/templates/core/config/sindicato_form.html:98`, `app/core/views_config.py:300`, `app/core/views_config.py:255`, `app/docs/TICKETS.md:120` |
| O324 | D | O placar ainda conta erro de interpretação do juiz como falha. `app/docs/BACKLOG.md:1843`, `eval/juiz.py:331` |
| O325 | D | ESTRUTURA é a dona registrada na fila histórica. A ordem vigente não tem posição para a obra. `app/docs/BACKLOG.md:1844`, `app/docs/BACKLOG.md:9` |
| O326 | D | Campo próprio de nascimento e migração seguem registrados como pendentes. `app/docs/BACKLOG.md:1845`, `app/docs/GRADE-MESTRA.md:426` |
| O327 | D | A competência 10 segue com a trava de ancoramento registrada. A baixa de novembro cobre a fatia O327-C11-93. `app/docs/BACKLOG.md:1846`, `app/docs/BACKLOG.md:1847` |

## 07/12 12:02 · sessao 7b586e26dd88 · - · - · origem=Ronald (tmux)

O240–O269 somam A=9, B=11, C=2, D=8, E=0.

| ID | Classe | Prova |
|---|---|---|
| O240 | D | Correção do veredito da suíte registrada na fila de instrumento. `app/docs/BACKLOG.md:1375` |
| O241 | D | Leitura dos commits das duas raias ainda pendente no registro. `app/docs/BACKLOG.md:1376` |
| O242 | D | Correção do selo registrada na fila de instrumento. `app/docs/BACKLOG.md:1377` |
| O243 | C | ESMERIL, na raia `PAREI` da ordem vigente, com gatilho 20/20. `app/docs/BACKLOG.md:9`, `app/docs/BACKLOG.md:1657` |
| O244 | D | Documentos das famílias registrados para o gatilho 20/20. `app/docs/BACKLOG.md:1659` |
| O245 | D | Cobertura é a camada entregue. Leis, obras e camadas visuais seguem no gatilho 20/20. `app/docs/BACKLOG.md:926`, `app/docs/BACKLOG.md:1660` |
| O246 | D | Backfill de folga registrado, ainda por construir. `app/docs/BACKLOG.md:1661` |
| O247 | A | `fb3f6ad98`, filtro comum com janela opcional e guarda da leitura crua. `app/ponto/turnos.py:2997`, `bin/esmeril_batida_censo.py:281`, `app/docs/BACKLOG.md:1662` |
| O248 | B | O258 CHAMADO-X-JUIZ-EM-PARALELO absorve o juiz do dia encerrado. `app/docs/BACKLOG.md:1663`, `app/docs/BACKLOG.md:1671` |
| O249 | B | O258 CHAMADO-X-JUIZ-EM-PARALELO absorve o juiz do par completo. `app/docs/BACKLOG.md:1664`, `app/docs/BACKLOG.md:1671` |
| O250 | A | `30d48a4d9`, medidor de raias lido pelo gerador de estado. `bin/raias_estado.py:89`, `bin/gerar_estado.py:216`, `app/docs/RELATO-ARQUIVO.md:39292` |
| O251 | D | Prévia e campo de cadastro na fila de UI histórica, atrás da O207. `app/docs/BACKLOG.md:1666` |
| O252 | B | O141 recebe o crivo do botão, O48 passo 5 recebe a migração do crivo 375, e FLUXO 2 M1 dá a baixa CONFORME. `app/docs/BACKLOG.md:1578`, `app/docs/BACKLOG.md:477`, `app/docs/RELATO-ARQUIVO.md:50935` |
| O253 | B | O256 UI-RETRATO-TRIAGEM absorve a parte feita da E1. `app/docs/BACKLOG.md:1250`, `app/docs/BACKLOG.md:1668` |
| O254 | A | `27c1b4f6a` e `850d4eecb`, leitor do contrato e retenção que consulta `periodos_do_dia`. `app/ponto/tests/test_contract_juiz_batida.py:159`, `app/folha/export.py:1272`, `app/docs/RELATO-ARQUIVO.md:1010`, `app/docs/BACKLOG.md:1669` |
| O255 | A | `4242f1ddc`, `_proximo_da_fila` lê o marcador. `bin/hook_stop_fila1.py:368`, `app/docs/BACKLOG.md:1249` |
| O256 | C | UI, depois da espinha, com aval de registro em 05/12. `app/docs/RELATO.md:239`, `app/docs/PROMPTS.md:3547` |
| O257 | B | CONTRATOS-RESTANTES-E1-E2-FOLHA-K6 recebe a autoridade e a migração dos leitores de `gerar_celulas`. `app/docs/BACKLOG.md:1690`, `app/docs/CORTES.md:427` |
| O258 | B | CADEIA-DO-CONTRATO-20 é a dona nomeada da célula `chamado × um juiz por pergunta`. O censo dos crons segue em VARREDURA-VIRA-EVENTO-24-CRONS e o item 2 em PAR-RELAMPAGO-PELO-TURNO. `app/docs/RELATO.md:1021`, `app/docs/BACKLOG.md:1689`, `app/docs/BACKLOG.md:1870` |
| O259 | A | `649a9e7b5`, autoridade do par declarada e lista de pendentes vazia. `app/core/juizes.py:1221`, `app/core/juizes.py:1301`, `app/docs/RELATO-ARQUIVO.md:42964` |
| O260 | A | `c2ab8cf58`, retorno em par quando `com_dias=True`. `app/folha/export.py:1332`, `app/folha/export.py:1334`, `app/docs/RELATO-ARQUIVO.md:43083` |
| O261 | A | `bc37d1c60`, alarme passivo no elo do vigia. `app/config/crons.py:1774`, `app/chamados/management/commands/vigiar_fio_morto.py:215`, `app/docs/BACKLOG.md:1677` |
| O262 | A | `3bf5337ec`, contrato da família escala declara a exceção. `app/core/contratos_estruturais.py:451`, `app/docs/BACKLOG.md:1730` |
| O263 | A | `5d157d1f4`, desconto do intervalo no cálculo noturno comum e leitores comercial e partido. `app/ponto/motor_calculo_v2.py:1105`, `app/ponto/motor_calculo_v2.py:3208`, `app/ponto/motor_calculo_v2.py:3555`, `app/docs/BACKLOG.md:1731` |
| O264 | B | O277 SDF-FERIADO-SEM-DOBRA assume a correção do intermitente após o corte do DP. `app/docs/BACKLOG.md:1746`, `app/docs/RELATO-ARQUIVO.md:737` |
| O265 | B | O48 FECHAMENTO-ONLINE passo 6 recebe o desenho da foto. `app/docs/PROMPTS.md:1214`, `app/docs/BACKLOG.md:1497` |
| O266 | B | CONTRATOS-RESTANTES-E1-E2-FOLHA-K6 recebe os dois juízes de vínculo, detalhados em CASA-ESCALA-E5 e E4. `app/docs/BACKLOG.md:1690`, `app/docs/CORTES.md:435`, `app/docs/CORTES.md:438` |
| O267 | B | O256 UI-RETRATO-TRIAGEM E2 recebe a coluna e sua fonte. `app/docs/BACKLOG.md:1250`, `app/docs/PROMPTS.md:1217` |
| O268 | B | O258 CHAMADO-X-JUIZ-EM-PARALELO item 3 recebe os três juízes. `app/docs/RELATO-ARQUIVO.md:919`, `app/docs/PROMPTS.md:1216` |
| O269 | D | Relavratura da competência exportada depende de autorização própria. `app/docs/BACKLOG.md:1738`, `app/docs/RELATO.md:5209` |

## 07/12 12:02 · sessao 73a3036fff39 · - · - · origem=Ronald (tmux)

O146–O170: A=6 B=7 C=0 D=10 E=2. A ordem vigente está em `app/docs/BACKLOG.md:8`, `:9` e `:1991`.

| ID | Classe | Prova |
|---|---|---|
| O146 | A | `cfd4ff830` e `ce212bb80`, pouso registrado em `app/docs/RELATO-ARQUIVO.md:54183`. Cadastro em `app/escala/models.py:78` e `:83`, motor em `app/ponto/motor_calculo_v2.py:1830`. |
| O147 | D | Encaixe parado na competência exportada, medição pendente em `app/docs/BACKLOG.md:1584`. |
| O148 | D | `90bc68d6f` cobre a foto contínua, com cron em `app/config/crons.py:425`. O restante consta como não começado em `app/docs/BACKLOG.md:1585`. |
| O149 | D | Lista administrativa ainda não iniciada em `app/docs/BACKLOG.md:1586`. |
| O150 | E | `app/docs/BACKLOG.md:1587` registra o furo sem identificar o caso. Reprodução e dona atual [nao verificado]. |
| O151 | D | Encaixe para julgar os chamados, registrado como não começado em `app/docs/BACKLOG.md:1588`. |
| O152 | B | **O148** é a dona da obra conjunta de UI do calendário, com a busca da O152, explicitada em `app/docs/BACKLOG.md:1585` e `:1589`. |
| O153 | D | Encaixe para o selo de autorização, registrado como não começado em `app/docs/BACKLOG.md:1596`. |
| O154 | A | `a62593f78`, pouso conjunto registrado em `app/docs/RELATO-ARQUIVO.md:28970` e `:28980`. Busca pelo rótulo canônico em `app/escala/views.py:231`. |
| O155 | B | **ESMERIL-SEM-DIAS-PREVISTOS** incorpora explicitamente o selo da O155 em `app/docs/BACKLOG.md:2261`. |
| O156 | D | A entrega conjunta da O27 e O33 é a própria O156 e está registrada como não começada em `app/docs/BACKLOG.md:1592`. |
| O157 | D | `app/docs/BACKLOG.md:1593` registra a mudança pendente. O leitor ainda filtra apenas `falta` em `app/ferias/models.py:144` e `:148`. |
| O158 | A | `4d8e37f86`, fechamento em `app/docs/BACKLOG.md:1594`. Selo consulta a autoridade em `bin/tests/test_hook_nao_cobra_congelado.sh:119` e exige os vereditos em `:143`. |
| O159 | B | **H06-FALTA-PELA-GRADE** assume a troca dos 720 fixos pelo previsto da grade, `app/docs/BACKLOG.md:2061` e `:2082`, com DIFF e rederivação em **LEI-H12H06-B-A**, `app/docs/BACKLOG.md:2085`. A origem corrigida está em `app/chamados/services/materializacao.py:1072` e `app/ponto/models.py:758`. |
| O160 | E | Guarda presente em `bin/deploy.sh:101`; fechamento relatado em `app/docs/BACKLOG.md:1597`. O assunto de `32346df6e` menciona o nome da obra em registro de RELATO. Commit de pouso citando O160 [nao verificado]. |
| O161 | D | `app/docs/BACKLOG.md:1598`. O botão Editar da raiz entrou por **UI-EDITAR-RAIZ** em `app/docs/BACKLOG.md:2140` e `app/templates/escala/tipos_lista.html:58`. Copiar consta na linha filha em `app/templates/escala/tipos_lista.html:92`. |
| O162 | B | **O30 F2** recebe explicitamente os dois ajustes em `app/docs/BACKLOG.md:1599`. |
| O163 | B | **O137 / SEXTO-BANCO** responde pelos entregáveis em `app/docs/BACKLOG.md:1600`, com pouso nomeado em `app/docs/RELATO-ARQUIVO.md:33163`. |
| O164 | B | **CHAMADO-EM-RAIA** contém a mesma sequência de portas C2/C3/C4/C1 em `app/docs/BACKLOG.md:1577` e `:1601`. O pouso dessa raia consta em `app/docs/BACKLOG.md:1383`. |
| O165 | D | Censo antigo em `app/docs/BACKLOG.md:1602`. Resposta parcial registrada em `app/docs/PROMPTS.md:860`. |
| O166 | B | **O139 PAPEL-PRAZO**, identificação explícita em `app/docs/BACKLOG.md:1603` e `app/docs/CORTES.md:387`. Cadastro e queda do contador registrados em `app/docs/RELATO-ARQUIVO.md:34037`. |
| O167 | A | `e7dcd9701`, pouso em `app/docs/RELATO-ARQUIVO.md:33165`. Mixin em `app/core/admin.py:53` e registros em `app/ponto/admin.py:38`, `app/escala/admin.py:19` e `app/colaboradores/admin.py:33` e `:48`. |
| O168 | A | `d33c0a899`, guarda no evento em `app/ponto/services/cartorio.py:1273` e na varredura em `app/ponto/management/commands/supra_juiz.py:218`. A agenda ainda contém `--executar` em `app/config/crons.py:599`. Medição de `CSF_RETRATADO` em zero [nao verificado]. |
| O169 | A | `bede09aad`, fechamento avalia a célula do próprio dia em `app/ponto/services/cluster_espurio.py:53` e `:74`. |
| O170 | D | Plano dos 12 ganchos e pré-requisitos em `app/docs/BACKLOG.md:1608`. `app/docs/BACKLOG.md:1689` registra migração posterior com dependência do C1 da O170. |

## 07/12 12:01 · sessao 664799a10679 · - · - · origem=Ronald (tmux)

O120–O145 totalizam 26 linhas. A=12 B=4 C=0 D=9 E=1. As raias da ordem de 07/12 não trazem nenhum desses IDs. `app/docs/BACKLOG.md:8` e `app/docs/BACKLOG.md:9`.

| ID | Classe | Prova |
|---|---|---|
| O120 | A | `14b1de9c8` + recálculo da competência 09 em `bin/relavrar_o120_col221_09.py:74`. Aplicação registrada em `app/docs/RELATO-ARQUIVO.md:23850`. |
| O121 | D | A1 ganhou item próprio em `app/docs/BACKLOG.md:1192`. O escopo original inclui A2 e A3, e o wizard mantém `12x36` como padrão em `app/escala/views_wizard.py:50`. `app/docs/BACKLOG.md:1396`. |
| O122 | A | `1d6cadf34` + barra de gestão em `app/templates/escala/tipos_lista.html:21` e quadro Atalhos em `app/escala/views.py:108`. Restauração registrada em `app/docs/RELATO-ARQUIVO.md:50640`. |
| O123 | D | O relatório da raia registra o critério N contra 2N pendente. `app/docs/RELATO-CHAMADO-EM-RAIA.md:101`. |
| O124 | A | `4088657e8` + leitura dos tipos médicos em `app/ponto/services/alertas_ausencia.py:49` e retirada de campos das telas em `app/templates/colaboradores/praca_form.html:32` e `app/templates/colaboradores/posto_form.html:114`. Fechamento do conjunto em `app/docs/BACKLOG.md:1399`. |
| O125 | D | A lista de cadastro e a cobrança de batidas seguem abertas em `app/docs/BACKLOG.md:1400`. |
| O126 | A | `c7b05d592` + desempacotamento em três valores em `app/ponto/services/flip_auto.py:201`, `app/ponto/services/flip_auto.py:215` e `app/ponto/services/flip_auto.py:290`. `app/docs/TICKETS.md:244`. |
| O127 | D | O flip ainda monta os slots pelo primeiro intervalo em `app/ponto/services/flip_auto.py:218`. `app/docs/BACKLOG.md:1390`. |
| O128 | A | `1d6cadf34` + consumo dos quadros na barra em `app/templates/escala/tipos_lista.html:21`. Restauração registrada em `app/docs/RELATO-ARQUIVO.md:50640`. |
| O129 | D | Declaração dos campos do wizard segue como obra própria em `app/docs/BACKLOG.md:1388`. |
| O130 | A | `879fc7a26` + frase do dia em aberto no calendário em `app/templates/colaboradores/partials/_calendario_grade.html:69` e compositor em `app/ponto/services/dia_decidido.py:88`. Comboio registrado em `app/docs/RELATO-ARQUIVO.md:50910`. |
| O131 | A | `d4af46e8d` + carregador plural e delegação da entrada singular em `app/escala/alimentacao.py:107` e `app/escala/alimentacao.py:188`. Hash ligado ao deploy em `app/docs/RELATO-ARQUIVO.md:30056`. |
| O132 | D | O medidor ainda aceita corridas sem filtro se o import falhar e mantém o cálculo de p95 descrito na obra. `bin/crons_duracao.py:43`, `bin/crons_duracao.py:50` e `app/docs/BACKLOG.md:1568`. |
| O133 | B | Dona AUTO-CLEAR-NO-MARCO, cuja aprovação registra a retomada da O133 com escopo revisto. `app/docs/BACKLOG.md:3240` e `app/docs/RELATO.md:4525`. |
| O134 | E | Registro do corte em `app/docs/CORTES.md:384` e fechamento documental em `app/docs/BACKLOG.md:1570`. Commit de pouso citando O134 [nao verificado]. |
| O135 | A | `48805bbf6` e `5d31530f8` + teto calculado em `app/core/contratos_estruturais.py:1043`. `app/docs/CORTES.md:385`. |
| O136 | D | O despacho ainda consulta o juiz dentro do ramo `turno_partido`. `app/ponto/motor_calculo_v2.py:3961` e `app/docs/BACKLOG.md:1572`. |
| O137 | B | Dona O134 ESPINHA-ANTES-DA-UI. O backlog estabelece que o esmeril integra o fechamento de cada família da O134. `app/docs/BACKLOG.md:1573`. |
| O138 | D | A cura de origem segue registrada, e o modo `--escrever` ainda grava os dados do Git no rodapé. `app/docs/BACKLOG.md:1575` e `bin/tickets_rodape.sh:63`. |
| O139 | A | `bb0bd0fa4` + papel `prazo` em `app/config/crons.py:2058` e selo em `bin/tests/test_papel_prazo_nao_deriva.sh:68`. Produto e instrumento registrados na O221 em `app/docs/BACKLOG.md:1383`. |
| O140 | A | `aa12ad699` + campo em `app/ponto/models.py:372`, lavratura em `app/ponto/services/dia_pago.py:378` e backfill em `app/ponto/services/dia_pago.py:631`. Comboio no main registrado em `app/docs/RELATO-ARQUIVO.md:44176`. |
| O141 | B | Dono FLUXO 2 do fechamento, com K1, K4 e K6 distribuídos nos marcos. `app/docs/RELATO-ARQUIVO.md:50990`, `app/docs/RELATO-ARQUIVO.md:50935` e `app/docs/RELATO-ARQUIVO.md:50857`. |
| O142 | A | `5bdf439ce` + consulta ao vínculo do próprio dia em `app/ponto/turnos.py:1931`. Cura ligada ao commit em `app/docs/TICKETS.md:212` e ato de pouso em `app/docs/RELATO-ARQUIVO.md:37752`. |
| O143 | D | A lista do admin e a pauta com prazo seguem como entrega aberta de Cadastro em `app/docs/BACKLOG.md:1582`. |
| O144 | B | Donas CONTRATOS-14, item A12, e AUS-ESPELHO-2. `app/docs/RELATO-ARQUIVO.md:19108`, `app/docs/RELATO-ARQUIVO.md:19115` e `app/docs/RELATO-ARQUIVO.md:19126`. Ambas as telas limitam a contagem ao dia atual em `app/relatorios/views.py:211` e `app/relatorios/views.py:298`. |
| O145 | A | `32782d0d4` + uso de `pontas_do_relato` em `app/ponto/services/espelho.py:747`. A ligação da cura ao pouso está em `app/docs/TICKETS.md:193`. |

## 07/12 12:01 · sessao 27673241bc4a · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

Entreguei a volta c10 com o censo, os REDs e os mutantes descritos no [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:1).

- **Flip:** a saída de 21/11 às 02h permanece `S` quando novembro, competência do turno de 20/11, está exportado. O mutante remove `data_turno` da consulta ao F6. Com ele, o flip consulta dezembro e troca `S` por `E`. [Código](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/ponto/services/flip_batida.py:39) · [RED](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/ponto/tests/test_dia_batida_leitores_c10.py:17)
- **Passivo:** preserva `data_evento` quando declarado. Sem essa data, lê o juiz para a batida de origem. O mutante restaura a conversão civil do slot e devolve 21/11 para uma batida do turno de 20/11. [Código](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/chamados/services/passivo_validado.py:105) · [RED](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/ponto/tests/test_dia_batida_leitores_c10.py:49)

Na checagem local, passaram **94 testes em memória e 21 testes de contratos de fonte**. Os 16 mutantes falharam por asserção. O Ruff 0.17.4 deu zero apontamentos nos 19 arquivos Python tocados. A versão pinada, a suíte completa, a produção e a certificação pelo Code e pelo opus ficam como [nao verificado]. [Checagem local](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:44) [nao verificado]

## 07/12 12:01 · sessao 404cc9f2e1ef · - · - · origem=Ronald (tmux)

O270–O298 somam A=11, B=3, C=0, D=15, E=0. Ordem vigente em `app/docs/BACKLOG.md:8` e `app/docs/BACKLOG.md:9`.

| ID | Classe | Prova |
|---|---|---|
| O270 | D | Aguarda O263-FT em `app/docs/BACKLOG.md:1739`. O motor comercial ainda condiciona a indenização a mais de seis horas em `app/ponto/motor_calculo_v2.py:3538`. |
| O271 | A | `7ea7d4028` no anexo. O comercial usa a régua comum em `app/ponto/motor_calculo_v2.py:3600`. Pouso em `app/docs/RELATO-ARQUIVO.md:1569`. |
| O272 | A | `aad64415a` no anexo. Recorte central em `app/ponto/motor_calculo_v2.py:2098`. Pouso em `app/docs/RELATO-ARQUIVO.md:42600`. |
| O273 | A | `d9a32f552` no anexo. Revogação com marca em `app/ponto/portas/he.py:441` e `app/ponto/portas/he.py:461`. Pouso em `app/docs/RELATO-ARQUIVO.md:42596`. |
| O274 | D | Fila 2, aguarda smoke de clique em `app/docs/BACKLOG.md:1743`. O formulário conserva o alvo em `app/templates/chamados/partials/modal_fio.html:50`. |
| O275 | D | Interrompida em `app/docs/BACKLOG.md:1744`. O corte de 20/11 exige aval próprio após F5, CADEIA e FERIADO em `app/docs/CORTES.md:276`. |
| O276 | B | Dona R1-H-PORTAO-DE-26H, identificada como a entrega sob outro nome em `app/docs/RELATO-ARQUIVO.md:46507`. Teto do dia em `app/ponto/turnos.py:1440`. |
| O277 | D | O lado SDF aguarda o pouso da O275 em `app/docs/BACKLOG.md:1746`. |
| O278 | A | `587a55d57` no anexo. Leitura da coluna de estado em `bin/hook_stop_fila1.py:156`. Pouso em `app/docs/RELATO-ARQUIVO.md:42572`. |
| O279 | D | Parada na decisão sobre o religamento em `app/docs/BACKLOG.md:1748` e `app/docs/GRADE-MESTRA.md:405`. |
| O280 | D | `2d8bfd1f8` no anexo e `app/ponto/calculador/periodo.py:334` comprovam o módulo. A troca prevista em `app/docs/BACKLOG.md:1749` segue parada no aval e no portão em `app/docs/GRADE-MESTRA.md:1850`. |
| O281 | D | Bloco A registrado como leitura antiga em `app/docs/GRADE-MESTRA.md:235`. A O280 recebeu o bloco B em `app/docs/BACKLOG.md:1751`. |
| O282 | D | Abertura registrada, construção depende da medição do item A3 da O281 em `app/docs/BACKLOG.md:1752`. |
| O283 | D | Selo das duas cascas depende da O274 e dos hosts corrigidos em `app/docs/BACKLOG.md:1753` e `app/docs/GRADE-MESTRA.md:406`. |
| O284 | A | `8c545a89f` no anexo. O job devolve pedido em curso em `app/relatorios/lote_espelho.py:98`. A parte B ficou com a O280 em `app/docs/BACKLOG.md:1754`. |
| O285 | D | Pendente em `app/docs/BACKLOG.md:1755`. O script ainda usa `--recalcular` em `bin/simular_folha.sh:73`. |
| O286 | A | `ba2892190` no anexo. `sombra_db` configurado em `app/config/settings/sombra.py:47`. Pouso em `app/docs/RELATO-ARQUIVO.md:1551`. |
| O287 | B | Dona O280, MOTOR-V3-UM-PERIODO, identificada em `app/docs/BACKLOG.md:1757`. |
| O288 | A | `bb3e47f20` no anexo. Comparação da rubrica composta em `app/relatorios/cartao_pela_celula.py:264`. Fecho em `app/docs/BACKLOG.md:1758`. |
| O289 | A | `691f1a35d` no anexo. Motivo de falha de medição em `app/folha/porta_export.py:85`. Fecho em `app/docs/BACKLOG.md:1759`. |
| O290 | A | `53872a001` no anexo. Agregação das chaves `_nao_medido` em `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:262`. Entrega em `app/docs/BACKLOG.md:1760`. |
| O291 | B | Dona O292, que entregou a correção documental no seu marco em `app/docs/RELATO-ARQUIVO.md:1445` e `app/docs/RELATO-ARQUIVO.md:1455`. |
| O292 | A | `2613da74a` no anexo. Falhas da empresa e da competência separadas em `app/folha/porta_export.py:798`. Fecho em `app/docs/BACKLOG.md:1762`. |
| O293 | D | Aberta em `app/docs/BACKLOG.md:1763`. O snapshot ainda grava a soma em `app/folha/porta_export.py:817`. |
| O294 | D | Aguarda leitura da trilha e definição sobre Pauta DP em `app/docs/BACKLOG.md:1764` e `app/docs/GRADE-MESTRA.md:409`. |
| O295 | A | `579d40d36` no anexo. Predicado de caixa para texto gerado em `bin/nome_no_texto.py:86`. Fecho em `app/docs/BACKLOG.md:1765`. |
| O296 | D | Aval específico pendente para o sítio protegido em `app/docs/BACKLOG.md:1766` e `app/docs/RELATO.md:5298`. |
| O297 | D | Vigia registrado em `app/docs/BACKLOG.md:1767`. O pouso do complemento cobre Stop e commit em `app/docs/RELATO-ARQUIVO.md:50628`. |
| O298 | D | Guarda geral registrada, com correções parciais, em `app/docs/BACKLOG.md:1768` e `app/docs/GRADE-MESTRA.md:412`. |

## 07/12 12:01 · sessao 479214b494f1 · - · - · origem=Ronald (tmux)

| ID | Classe | Prova |
|---|---|---|
| O95 | A | `27c2dd85a` + resgate após o pareamento em `app/ponto/turnos.py:1091` e `app/ponto/turnos.py:1508`. O DIFF posterior identifica a função como resgate da O95 em `app/docs/RELATO-ARQUIVO.md:45643`. |
| O96 | D | Cadastro do limite ficou fora da meta. O motor ainda declara o limite em constantes. `app/docs/BACKLOG.md:1555`, `app/ponto/motor_calculo_v2.py:826`. |
| O97 | E | Os casos funcionais estão na cópia. Pouso citando o ID [nao verificado]. `app/colaboradores/tests/test_gate_disputa_isento.py:110`, `app/docs/BACKLOG.md:1421`. |
| O98 | D | Glossário parcial, esperando vaga. A fatia futura de entrada de desenvolvedores está vinculada ao disparo manual do ESMERIL-V2. `app/docs/BACKLOG.md:1327`, `app/docs/BACKLOG.md:1917`, `app/docs/CORTES.md:441`. |
| O99 | B | PRIORIDADE-ESPELHO-VERDADE-E-TRES-CORTES, item 5, encerrou a obra com encaminhamento ao CADASTRO. `app/docs/BACKLOG.md:1420`, `app/docs/BACKLOG.md:2814`, `app/docs/RELATO-ARQUIVO.md:45494`. |
| O101 | E | Trilha estruturada presente. Pouso citando o ID [nao verificado]. `app/colaboradores/views.py:190`, `app/docs/BACKLOG.md:1418`. |
| O102 | E | Ícone de 10 px presente. Pouso citando o ID [nao verificado]. `app/static/css/hasner-ponto.css:600`, `app/docs/BACKLOG.md:1417`. |
| O103 | E | Porta por dia presente. Pouso citando o ID [nao verificado]. O105 recebe o TXT residual. `app/ponto/portas/celula.py:836`, `app/docs/BACKLOG.md:1416`. |
| O104 | E | Emissor retroativo presente. Pouso citando o ID [nao verificado]. `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:52`, `app/docs/RELATO-ARQUIVO.md:31265`. |
| O105 | D | Parada aguardando decisão sobre substituir o TXT ou investigar `datas_falta`. `app/docs/BACKLOG.md:1414`, `app/folha/export.py:844`. |
| O106 | E | `ace162dea` registra o fecho por medição. Pouso de implementação [nao verificado]. `app/docs/BACKLOG.md:1413`, `app/docs/RELATO-ARQUIVO.md:31261`. |
| O107 | A | `6bde56bac` + guarda para ausência de duração e cron da sombra calculado pela medida. `app/config/crons.py:259`, `app/config/crons.py:350`. |
| O108 | D | DIFF publicado e correção revertida na raia. O pouso conjunto com a O9 foi previsto, com absorção [nao verificado]. `app/docs/BACKLOG.md:1411`, `app/docs/RELATO-ARQUIVO.md:28315`. |
| O109 | B | O111 assume a pergunta no DIFF refeito, com a dispensa de item próprio registrada. `app/docs/RELATO-ARQUIVO.md:31253`. |
| O110 | A | `90120fa6b` + `distancia_do_marco`. `app/escala/regua_defesa.py:398`, `app/docs/TICKETS.md:279`. |
| O111 | A | `0488d42bc` + DIFF lê `dia_da_jornada`. `app/ponto/management/commands/diff_calculador.py:214`, `app/docs/TICKETS.md:275`. |
| O112 | A | `6bde56bac` + o push chama o script que grava o topo. `bin/push.sh:8`, `bin/pos_push.sh:29`. |
| O113 | E | Consulta em lote e contagens presentes. Pouso citando o ID [nao verificado]. `app/colaboradores/services/situacional.py:155`, `app/core/management/commands/lavrar_placar_situacional.py:79`, `app/docs/BACKLOG.md:1406`. |
| O114 | A | `a2e903e16` + geração da célula com `hii2` e `hfi2`. `app/ponto/management/commands/gerar_celulas.py:29`. |
| O115 | B | S5b-CALCULADOR-ESCREVE entrega as rubricas e o ancoramento. `app/docs/BACKLOG.md:1404`, `app/docs/RELATO-ARQUIVO.md:24247`. |
| O116 | B | S5b-CALCULADOR-ESCREVE incorpora a composição e a leitura do mapa pela lavratura. `app/docs/RELATO-ARQUIVO.md:24625`, `app/ponto/services/dia_pago.py:109`. |
| O117 | E | A medição encerrou a necessidade do corte, com a entrega [nao verificado]. `app/docs/TICKETS.md:253`, `app/docs/GRADE-MESTRA.md:70`. |
| O118 | A | `96beb8035` + sequência do dia construída com todas as pausas. `app/escala/utils.py:1739`. |
| O119 | A | `801253ed4` + leitura e soma de todas as pausas. `app/ponto/juiz_batida.py:126`, `app/ponto/juiz_batida.py:364`, `app/docs/BACKLOG.md:1394`. |

## 07/12 12:00 · sessao fe473afce803 · - · - · origem=Ronald (tmux)

O299–O327, com O321 ausente do lote. A=9, B=1, C=0, D=18, E=0. Ordem vigente em `app/docs/BACKLOG.md:8`, `:9`, `:1990` e `:1991`.

| ID | classe | prova |
|---|---|---|
| O299 | D | Leitor ainda procura marcas na prosa. `bin/gerar_backlog_topo.py:30`, `app/docs/BACKLOG.md:1769` |
| O300 | D | Alimentação da régua e do feriado registrada para o passo 5 da O280. `app/docs/BACKLOG.md:1770`, `app/ponto/calculador/periodo.py:510` |
| O301 | D | Guarda AST de unicidade das chaves de `CASOS` registrada. `app/docs/BACKLOG.md:1771`, `app/ponto/tests/test_o280_bateria_da_lei.py:284` |
| O302 | D | Identificação do contêiner órfão registrada. `app/docs/BACKLOG.md:1772`, `bin/suite.sh:890` |
| O303 | D | Selo do invariante de `sem_carimbo` pendente. `app/docs/BACKLOG.md:1773`, `app/ponto/calculador/periodo.py:652` |
| O304 | D | Deduplicação da pontualidade espera reancoragem. `app/docs/BACKLOG.md:1774`, `app/ponto/calculador/alimentacao.py:241` |
| O305 | D | Correção das referências registrada para o próximo toque em `periodo.py`. `app/docs/BACKLOG.md:1775` |
| O306 | A | `4ae5d677a` e `app/chamados/juizes.py:600`. Pouso registrado em `app/docs/TICKETS.md:123`, que mantém o smoke pendente. |
| O307 | A | `5b52ff7f0` e `app/templates/relatorios/_lote_espelho_progresso.html:73`, `:79`. |
| O308 | D | Tela ainda pendente na linha registrada, distinta da obra de retorno ao contexto. `app/docs/BACKLOG.md:1778`, `:2842`, `app/colaboradores/views_fase.py:93` |
| O309 | A | `5b52ff7f0` e `app/templates/core/config/aplicacoes.html:48`, `:67`. |
| O310 | A | `5b52ff7f0` e `app/templates/colaboradores/partials/painel_colaborador.html:26`. A lente também pousou em `3ea519d7f` e está em `app/folha/views_retrato.py:492`. |
| O311 | D | Restam push nativo e cobrança de disputa. `app/docs/BACKLOG.md:1781` |
| O312 | D | Resta o caso sintético para o smoke da O214. `app/docs/BACKLOG.md:1782` |
| O313 | A | `077ffaa49` e `bin/interrompidas_estado.py:85`, com publicação pelo leitor em `bin/gerar_estado.py:237`. `app/docs/TICKETS.md:129` |
| O314 | D | Medição da eventual cobrança em dobro pendente. `app/docs/BACKLOG.md:1784` |
| O315 | D | Recorte para a classe P registrado como aberto. `app/docs/BACKLOG.md:1785` |
| O316 | D | Pousos parciais e item I17 retido até a troca. `app/docs/BACKLOG.md:1786`, `app/docs/RELATO-ARQUIVO.md:362` |
| O317 | B | O261, BUG-FIO-MORTO-CHAMADO, incorpora a O317 como item 2. `app/docs/BACKLOG.md:188`, `:1796` |
| O318 | A | `bcc8a8ba9` e `app/chamados/services/declaracao_texto.py:536`, `app/templates/chamados/partials/_card_atendimento.html:222`. |
| O319 | D | Smoke próprio de gravação registrado à espera das dependências. `app/docs/BACKLOG.md:1802`, `app/docs/RELATO-ARQUIVO.md:44312` |
| O320 | A | `fade91bd6` e `app/ponto/management/commands/pautas_discordantes.py:56`, `app/ponto/services/pautas_dos_discordantes.py:168`. Limites do pouso em `app/docs/RELATO-ARQUIVO.md:44074`. |
| O322 | A | `f2375ab00` e `app/ponto/services/cartorio.py:1944`, `:1996`, `app/escala/services/cadastro_realidade.py:643`. |
| O323 | A | `e876a6e27` e `app/core/views_config.py:255`, `:300`, `app/templates/core/config/sindicato_form.html:98`. Pouso registrado em `app/docs/TICKETS.md:120` e `app/docs/RELATO-ARQUIVO.md:535`. |
| O324 | D | Placar ainda trata `erro_parse` como falha. `app/docs/BACKLOG.md:1843`, `eval/juiz.py:276`, `:331` |
| O325 | D | ESTRUTURA nomeada na fila histórica, sem posição vigente. `app/docs/BACKLOG.md:1844`, `:9`, `app/ponto/services/fechamento.py:2006` |
| O326 | D | Carimbo de nascimento registrado como pendente. `app/docs/BACKLOG.md:1845`, `app/chamados/models.py:2923` |
| O327 | D | Trava de ancoramento registrada. Fechamento de novembro cobre a fatia O327-C11-93. `app/docs/BACKLOG.md:1846`, `:1847` |

## 07/12 11:51 · sessao 4aa2a186352b · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

Implementei a cura c7 e atualizei os sete casos da triagem. `reler` preserva o trabalhado, o desconto e a intra gravados pelo motor, inclusive com desconto zero ou duração sem janela. A HE lê a base gravada. [periodo.py](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-092125/app/ponto/calculador/periodo.py:746)

O teste novo falhou nos oito subcasos antes da cura, passou com a guarda e voltou a falhar quando o mutante trocou a guarda por `if True`. No ensaio em memória, o B-I28 deu **675 min trabalhados, 60 min de desconto e zero de intra, HE e HE50**. [Evidências e mutante](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-092125/app/r.md:25) [nao verificado]

O [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-092125/app/r.md:1) traz os REDs por caso, os seletores renomeados, o censo de leitores e a linha LEI-AKITA. A suíte Django e o `PINADO` integrado ficam **[nao verificado]**. A certificação cabe ao Code e ao opus verificador. [Limites da execução](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-092125/app/r.md:42) [nao verificado]

## 07/12 11:50 · sessao 9cceb2aa252a · PAR-PELO-TURNO · construtor · origem=Code

Entreguei as cinco curas da c5 em testes. O [r.md](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:1) registra as funções alteradas, a lei de cada caso, os REDs e a linha LEI-AKITA. O Ruff passou nos cinco arquivos e no selo da árvore. Os casos alterados passaram no recorte local, com dublês em memória onde havia ORM. [Verificação local](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:5) [nao verificado]

Mutantes reproduzidos:

- Restaurar `coding: ascii` rejeita a docstring UTF-8. Restaurar a lambda que captura `bs` dispara B023. [Codificação](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:9) · [Captura](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:11)
- Recuar só até D-2 perde três dos seis PKs e faz prevalecer a célula gravada em D-4. Projetar pelo dia civil atribui a saída a 21/10, quando o juiz a atribui a 20/10. [PKs](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:10) · [Dia do par](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:11) · [Células](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:16)
- Nos dois partidos, retirar a exclusão diária lança 465 minutos de HE em dia comum e 780 no feriado. Somar o C9 à semana eleva a HE de 60 para 1.005 minutos. Alterar só o lançamento transfere os 60 minutos da sexta para o sábado. [Casos de HE](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:12)

Suíte Django com banco, renderização do PDF e certificação pelo Code e pelo opus: [nao verificado]. [nao verificado]

## 07/12 11:49 · sessao a2e8ea9f26f4 · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

Entreguei na cópia o patch para as oito causas do `red_c6`. Dos 19 casos pendentes, 18 foram rastreados ao adiamento da lavra. O Ramo E I20 reproduziu na base e na obra em memória, com D4 dublado. [r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/r.md:18)

Passaram **122 testes sem banco** e **21 verificações recompiladas em memória**. A catraca do relógio passou com o teto de K6 reduzido de 3 para 1, sem alteração dos assertos. A suíte Django e a concorrência real das travas ficam **[nao verificado]**. [r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/r.md:44) [nao verificado]

Os três testes novos falharam no HEAD c12, passaram com a cura e voltaram a falhar com seus mutantes: [nao verificado]

- Derivar `hoje` do relógio do processo em vez do instante recebido. [Teste do relógio](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/tests/test_cartorio_c13_sem_banco.py:46) [nao verificado]
- Voltar a adiar a lavra ordinária quando o Colaborador já está travado. [Teste da lavra](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/tests/test_cartorio_c13_sem_banco.py:55) [nao verificado]
- Voltar a exigir no C6 o alinhamento do turno inteiro para cotejar a luz nominal. [Teste do C6](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/tests/test_cartorio_c13_sem_banco.py:64) [nao verificado]

O commit ficou pendente por causa da proibição explícita de `git commit`. O corpo solicitado está no relatório para o Code. [Corpo do commit](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/r.md:51) [nao verificado]

## 07/12 11:39 · sessao 990b354668f9 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 5 | proximo: corrigir os cinco testes da obra antes do pouso | onde: app/relatorios/tests/test_pdf_sem_regra_propria.py:1

`relatorios.tests.test_pdf_sem_regra_propria` (ERROR) | classe: OBRA | O diff introduziu UTF-8 na docstring sob `coding: ascii`, causando o erro no byte 6412, enquanto o módulo do main é ASCII e passa pela análise sintática. | onde: `app/relatorios/tests/test_pdf_sem_regra_propria.py:1`, `app/relatorios/tests/test_pdf_sem_regra_propria.py:128` | Declarar UTF-8 no próprio arquivo. O teste afirma a L-085, premissa do NOTURNO-A. A cura é só no teste, sem efeito sobre exportada ou HE do vão C9. `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:10`

`DiaDaBatidaEstavelNaJanelaTest.test_serie_de_saidas_orfas_tem_um_dia_so` | classe: OBRA | Para `D=25/10`, o pad do main começa em 23/10 e o da obra começa em 21/10, incluindo exatamente as três marcas extras da fixture. | onde: `app/ponto/turnos.py:1859` (main e obra), `app/ponto/turnos.py:3209`, `app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:66` | Esperar os seis PKs em `[D,D]` e preservar a checagem do dia por PK entre janelas e entre leitura singular e lote. Essa é a regra do juiz único, premissa da L-085 e do NOTURNO-A. A contagem de três caracteriza o pad antigo. Cura só no teste, sem efeito sobre exportada ou HE do vão C9. `app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:51`

`ContratoEsmerilTest.test_ruff_zero` | classe: OBRA | A fixture nova, ausente no main, captura `bs` do laço numa lambda e dispara B023. | onde: `app/ponto/tests/test_par_pelo_turno.py:148`, `app/ponto/tests/test_par_pelo_turno.py:151`, `app/core/tests/test_contract_esmeril.py:22` | Vincular `bs` ao construir o dublê em cada iteração. O teste vermelho cobra lint. O cenário corrigido cobra o dia único do par pela L-085. Cura só no teste, sem efeito sobre exportada ou HE do vão C9. `app/ponto/tests/test_par_pelo_turno.py:162`

`EscopoDaCaudaTest.test_partido_e_partido_noturno_tem_o_corpo_do_main` (`MotorTurnoPartido`) | classe: OBRA | A exclusão de C9 das apurações diária, de feriado e semanal mudou o SHA-256 de `5bd1c976…` no main para `c54cd2d8…` na obra, enquanto o corpo de `MotorTurnoPartidoNoturno` conserva o hash esperado. | onde: `app/ponto/tests/test_ramo2b_c2u_escopo.py:72`, `app/ponto/motor_calculo_v2.py:3383`, `app/ponto/motor_calculo_v2.py:3463`, `app/ponto/motor_calculo_v2.py:3871` | Substituir o hash integral do Partido por verificações de comportamento nos dois partidos, com controles de HE regular e HE zero no vão C9, inclusive na soma e no lançamento semanal. O hash caracteriza o motor antigo. A cura cobre C9 no teste, sem efeito sobre exportada ou pagamento do vão. `app/ponto/tests/test_motor_he_c9.py:75`, `app/ponto/tests/test_motor_he_c9.py:125`

`Fatia2RegistroTest.test_MORDE_a_fatia_2_segue_REGISTRADA_com_o_pedido_de_patch` | classe: BASE | O teste e o `RELATO.md` são idênticos no main e na obra, e `limite_decisao_rotulo` é o primeiro dos nomes exigidos que falta nos dois. | onde: `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:59`, `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254`, `app/docs/RELATO.md:952` | Repor o pedido de patch completo em um registro estável e fazer o selo ler esse registro diretamente. Liberado pelo VERMELHO-DE-BASE. `app/docs/RELATO.md:844`

`JuizUnicoEventosTest.test_rf4_6_celulas_fornecidas_substituem_janela_declarada` | classe: OBRA | `fora=D-4` (21/10) ficava fora do pad do main e entra no da obra, então a célula fornecida `pk=2` substitui a gravada `pk=1` conforme o contrato. | onde: `app/ponto/tests/test_juiz_unico_eventos.py:727`, `app/ponto/turnos.py:1859`, `app/ponto/turnos.py:3188` | Mover `fora` para `D-5` e testar `D-4` como borda inclusiva, preservando a checagem da célula gravada fora do pad e da substituição dentro dele. A expectativa antiga caracteriza a borda da carga de atas. Cura só no teste, sem efeito sobre exportada ou HE do vão C9. `app/ponto/turnos.py:1867`

As curas dos cinco bloqueios ficam nos testes. `motor_calculo_v2.py:2691` e `motor_calculo_v2.py:1935–1947` são intocáveis, assim como a guarda da exportada. O selo do alarme tem a exceção indicada no pedido e está fora das seis ocorrências do anexo. Seu resultado nesta execução é [nao verificado]. `app/ponto/services/fechamento.py:747`, `bin/tests/test_alarme_vigia_a_sessao.sh:30`

O conteúdo de `r.md` está nesta resposta. A sessão é somente leitura e nenhum arquivo foi gravado. Resultado pós-cura e impacto em produção [nao verificado].

## 07/12 11:37 · sessao 9a415d0bcc88 · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

A cura c9 está na cópia. O [r.md](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:1) traz o diff por item, o censo de `mi` e a lista de esperados revistos.

- **Motor:** as portas juiz e períodos voltaram a dar **780 min** no caso com `intervalo2`. O pareamento e o alcance das 26 h seguem a base `eff4a728f`. [Teste do motor](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:335) · [Fecho em fluxo](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/ponto/turnos.py:1497)
- **Oráculo:** o E6 mede pelas batidas apuráveis e pelo cadastro. A mudança de método gerou a versão `batida-cadastro-v3`. O texto protegido do cron ainda descreve a medição anterior. [Leitura do E6](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/ponto/management/commands/e6_oraculo.py:145) · [Versão do R1](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/core/placar_estrutural.py:45) · [Cron](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/config/crons.py:1083)
- **RED e mutantes:** reintroduzir a tupla aninhada derrubou as duas portas para **0 min**. Trocar o piso pelo realizado do juiz disparou a guarda do teste. Apagar a pré-assinalação com `pre_assinaladas = []` elevou o piso de **500 para 560 min** e fez o teste da janela perder o acordo em **540 min**. [Evidência dos REDs](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:23) [nao verificado]

Passaram **91 testes com dependências Django substituídas em memória**, **43 testes da catraca AST** e o selo de host do R1. A suíte Django nativa ficou bloqueada por imports ausentes. Sombra, DIFF por rubrica e reversão de folha ficam **[nao verificado]**. [Execução e pendências](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:31) [nao verificado]

## 07/12 11:37 · sessao 359ce5b84830 · - · - · origem=Ronald (tmux)

A guarda de c12 adia toda lavra sob uma trava de Colaborador quando falta a trava da Empresa. Os selos de c12 exigem esse adiamento no caso sem prova disponível e no caso da ata sem-par entregue. A lavra ordinária pode voltar a ser síncrona sob C, reservando E para a fronteira sem-par, que já consulta a competência entregue. `ponto/services/cartorio.py:1427`, `:1594`, `:2370` · `ponto/tests/test_cartorio_adiamento.py:53` · `ponto/tests/test_atela_pergunta_sem_par_lote.py:67`

Os pontos que podem preparar E antes de C são edição e troca de plantão, aprovação de justificativa, nascimento avulso de pergunta e transições de chamado. A preparação deve ocorrer na primeira trava da transação. A matrícula usa como trava a maior matrícula global e pode registrar C de outra empresa. Isso impede resolver todos os casos antecipando E somente nas portas de chamados. `ponto/portas/celula.py:701`, `:805` · `ponto/services/justificativa.py:110`, `:129` · `chamados/models.py:294`, `:3347`, `:3379` · `chamados/reconciliador.py:569` · `colaboradores/models.py:427`

A trava genérica de C deve continuar independente de E. Os selos exigem C sozinho e rejeitam E tomada depois de C, inclusive em lotes com duas empresas. A cobertura dos casos com banco permanece [nao verificado]. `chamados/tests/test_e4c_f5_c4_red.py:1148`, `:1161`, `:1181`

## 07/12 11:36 · sessao 7b2922bf73a2 · - · - · origem=Ronald (tmux)

Cinco falhas vêm da guarda de adiamento do cartório. A criação de colaboradores registra a trava usada para alocar matrícula, e `julgar_celula` usa esse registro para adiar toda lavra quando falta a trava da Empresa. O passe retroativo perde a absolvição em dois casos, o O10B chega à troca sem `folga_trabalhada`, o Haiku conserva `espelho_furo` e o retrato fica sem `nunca_bateu`. [Alocação da matrícula](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/colaboradores/models.py:427) · [Guarda do cartório](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/services/cartorio.py:2370) · [Leitura da absolvição](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/chamados/reconciliador.py:1210).

O caso Ramo E I20 é de base no recorte reproduzido. Executei C6, a oferta do calendário e a publicação da tarefa em memória nas duas revisões, com D4 dublado em `sem_certidao`. As duas mantiveram a pergunta viva e publicaram `porta_acao` com `resolver_dia`. O texto sem instante faz C6 pular o degrau de comparação com a luz alterado pela obra. A execução integrada em banco fica [nao verificado]. [C6](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/chamados/juizes.py:1613) · [Oferta](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/colaboradores/services/calendario.py:185) · [Publicação](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/chamados/services/tarefa_do_dia.py:850). [nao verificado]

## 07/12 11:36 · sessao 49a4b68b5126 · - · - · origem=Ronald (tmux)

Classifiquei os 13 casos examinados como OBRA pelo fluxo do código. Nos sete casos de `TetoPorInstanteParaToda_a_Data`, a alocação de matrícula registra colaboradores anteriores na transação. A guarda da obra adia a lavra inclusive para o último colaborador, que ficou fora desse registro. A reprodução por AST chamou o produtor na base `e0455b932` e registrou apenas o callback em `b59df8dee`. [colaboradores/models.py](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/colaboradores/models.py:427) · [test_pergunta_do_dia_em_curso.py](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/chamados/tests/test_pergunta_do_dia_em_curso.py:217) · [cartorio.py](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/services/cartorio.py:2370)

Nos seis casos de O330, a mesma guarda deixa a declaração sem a ata que o sinal do chamado deveria lavrar. Conferi em memória que a leitura do diurno sem ata produz `sem_celula`, que a declaração traduz para `indeterminado`. O noturno sem fase chega como `indefinido`, fica sem candidatos e retorna `nao_casa`. [test_o330_plantio_nao_abre_turno.py](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/chamados/tests/test_o330_plantio_nao_abre_turno.py:76) · [signals.py](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/chamados/signals.py:230) · [leitor_celula.py](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/escala/services/leitor_celula.py:480) · [declaracao_texto.py](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/chamados/services/declaracao_texto.py:347)

A execução dos 13 testes Django com banco segue [nao verificado]. [nao verificado]

## 07/12 11:35 · sessao e4c2c1448198 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: preservar a decisão de intervalo na releitura v3 | onde: app/ponto/calculador/periodo.py:747

### 1. Classificação dos oito resultados

| causa | classe | n | testes | arquivo:linha | [nao verificado]
|---|---|---:|---|---|
| O ramo novo sem célula chama `_intervalo_livre()`. O dublê recebeu a flag e `pausas_do_dia`, mas ficou sem esse método. | OBRA | 1 | `test_RED_pdf_comp12_le_a_apuracao_da_tela_com_a_vespera_inteira` | Diff `app/ponto/motor_calculo_v2.py:2136–2137` e `app/ponto/tests/test_ramo2_heranca_vao.py:684–687`. Erro na chamada do teste em `app/ponto/tests/test_ramo2_heranca_vao.py:723`. |
| A nova dedução de 60 min faz o total online arredondar para as mesmas 11,0 h da foto de teste. Cai a asserção que exige contraste entre as fontes. | OBRA | 1 | `test_MORDE_com_fechamento_gravado_o_payload_diz_FOLHA` | Diff `app/ponto/motor_calculo_v2.py:2136–2141,3130–3133`. Fixture e assert em `app/api/tests/test_espelho_app_fonte_e_geometria.py:95–123`. |
| A célula de trabalho tem DNA sem pausa e flag `False`. O ramo comercial passa a devolver zero de intra. Isso muda a dobra e deixa o vigia sem a segunda rubrica para acusar. | OBRA | 2 | `test_DISCRIMINA_declarado_zero_a_dobra_tira_o_suprimido_inteiro` e `test_V1_MORDE_medir_acusa_a_dobra_que_paga_o_suprimido` | Diff `app/ponto/motor_calculo_v2.py:2115–2142,3597–3600`. Fixture `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:237–252`, asserts `:336–338` e `:378–382`. Filtro do vigia em `app/folha/porta_export.py:349–362`. |
| O dia assumido passa a descontar 23:00–00:00 do noturno. O controle do teste é uma folga trabalhada e fica fora da pré-assinalação. | OBRA | 1 | `test_G03_substituto_dia_assumido_e_normal_sem_HE100_e_deixa_de_ser_folga_trabalhada` | Diff `app/ponto/motor_calculo_v2.py:2115–2132,3163–3164`. Escala e comparação em `app/ponto/tests/test_o10b_editar_dia_troca.py:79–82,170–186`. |
| A dedução por duração baixa a base da HE. A v3 lê essa base líquida, mas recompõe o trabalhado e a intra a partir das janelas, que vieram vazias. | OBRA | 1 | `test_v3_B_I28_o_par_da_CAUDA_nao_tem_janela_e_o_dia_paga_HE` | Diff `app/ponto/motor_calculo_v2.py:2136–2141,3130–3133,3159–3160`. Releitura em `app/ponto/calculador/periodo.py:747–771,847–851`. Assert em `app/ponto/tests/test_o280_bateria_da_lei.py:5262–5265`. |
| O 12x36 do controle fica com 11 h líquidas após a dedução de 60 min por duração. O primeiro assert ainda cobra 12 h brutas. | OBRA | 1 | `test_CONTROLE_12x36_feriado_em_dobra_segue_dobrando` | Diff `app/ponto/motor_calculo_v2.py:2136–2141,3130–3133`. Fixture e asserts em `app/ponto/tests/test_s6_intermitente_feriado.py:81–83,168–181`. |
| O selo abre `RELATO.md` e procura os nomes do contrato da fatia 2. O diff fornecido deixa intactos o leitor e o documento que ele consulta. | BASE | 1 | `test_MORDE_a_fatia_2_segue_REGISTRADA_com_o_pedido_de_patch` | `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254–259`, `app/docs/RELATO.md:1,788`. |

São **7 OBRA, 1 BASE e 0 AMBIENTE**. O `RELATO` registra no main o mesmo teste no mesmo assert, com outro nome ausente. O adendo define identidade pelo teste e pelo assert. A reprodução nesta rodada contra o main atual fica **[nao verificado]**. `app/docs/RELATO.md:788,839`, `app/docs/PROMPTS.md:3613,3616`.

### 2. O que cada teste deve afirmar [nao verificado]

- **PDF comp. 12.** O contrato é manter os dois pares de **660 e 480 min** na jornada da véspera e publicar **0 h** na comp. 12, com igualdade entre tela e PDF. Complete na origem o dublê da escala sem pausa, com `_intervalo_livre()` retornando `False`, e preserve esses asserts. O traceback para antes deles. `app/docs/LEIS.md:117`, `app/ponto/tests/test_ramo2_heranca_vao.py:684–687,723–731`, `app/ponto/motor_calculo_v2.py:2136–2142`.
- **Payload `folha`.** O rótulo e a leitura pela autoridade online continuam sendo o contrato. Os **12,0 h** descritos no teste eram o bruto arredondado. Pela L-031/L-032, a escala da fixture salva em modo duração com 60 min e o par de 721 min dá **661 min líquidos**, exibidos como **11,0 h**. Grave uma foto de **10,0 h** na fixture, afirme os **11,0 h** online e preserve o selo de diferença na precisão de uma casa. `app/docs/LEIS.md:79–80`, `app/escala/models.py:108–110,790–799`, `app/api/tests/test_espelho_app_fonte_e_geometria.py:95–125`.
- **Dobra regular com declarado zero.** Para o cadastro atual (`False`, DNA sem pausa), **1 h de intra e 8 h de dobra** caracterizam a conta anterior. O teste deve afirmar **0 min de intra e 540 min de HE100-feriado (9 h)** no mensal, na lavra e no evento. A L-031 governa a indenização e a dobra incide sobre os minutos trabalhados sem repetir os indenizados. `app/docs/LEIS.md:79–80`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:249–252,328–338`, `app/ponto/motor_calculo_v2.py:1997–2008,2134–2142`.
- **Vigia da porta real.** O teste afirma um invariante válido. Com **60 min de intra indenizada** pela L-031 e pelo art. 71 §4 citado na lei, adulterar a dobra para **540 min** deve acusar um teto de **480 min**. Declare `intervalo_indenizavel=True` na fixture do vigia, preserve o positivo `(540, 480)` e o controle limpo `[]`. Com `False`, a intra vale zero e a porta descarta o caso antes de comparar o teto. `app/docs/LEIS.md:79`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:341–382`, `app/folha/porta_export.py:349–367`.
- **G03, plantão assumido.** A igualdade com as **8 h legais** da folga trabalhada caracterizava o cálculo anterior. Afirme **360 min de relógio**, ou **6,857142857 h noturnas legais**, no dia assumido e mantenha **zero de HE100 e de folga trabalhada**. A L-032 retira os 60 min de 23:00–00:00 da faixa de 420 min. O selo de 01:00–02:00 também cobra **360 min** para o par 19:00–07:00. `app/docs/LEIS.md:80`, `app/ponto/motor_calculo_v2.py:1098–1107`, `app/ponto/tests/test_o10b_editar_dia_troca.py:79–82,175–186`, `app/ponto/tests/test_noturno_desconta_intervalo.py:75–97`.
- **B-I28.** O próprio teste chama **11 min de HE50** de gêmeo medido. A L-097 e a âncora do NOTURNO-A dão **`extra=0`, `he50=0`** para o par inteiro depois das 07:00. O zero observado convive com **735 min trabalhados e 60 min indenizados**, porque a releitura perde a pré-assinalação por duração. Com a mesma geometria efetiva do anexo e a dedução de 60 min, a conta fica em **675 min trabalhados e 0 de intra**. Esse total é condicional à geometria atual. O resultado do teste `PINADO` na rodada é **[nao verificado]**. `app/docs/LEIS.md:79–80,115`, `app/docs/CORTES.md:654`, `app/ponto/tests/test_o280_bateria_da_lei.py:5220–5227,5258–5293`, `app/ponto/calculador/periodo.py:747–771`.
- **S6, dobra do 12x36.** As **12 h trabalhadas** caracterizavam o bruto anterior à L-031. Para a fixture salva em modo duração, afirme **660 min trabalhados, 0 de intra e 660 min tanto de HE100 quanto de HE100-feriado**, com a dobra explicitamente ligada. `app/docs/LEIS.md:79–80`, `app/escala/models.py:108–110,790–799`, `app/ponto/motor_calculo_v2.py:3130–3133,3184–3187`, `app/ponto/tests/test_s6_intermitente_feriado.py:168–181`.

**Cura de código para o construtor.** Em `reler`, preserve a decisão do motor sobre a pré-assinalação, inclusive quando o desconto é zero ou vem em minutos sem janela. Use o desconto e a base gravados pelo motor e preserve a intra decidida nesse ramo. Sele o caso por duração com HE, trabalhado e intra no mesmo assert, sem fabricar horário de pausa nem mexer na âncora da HE. `app/ponto/motor_calculo_v2.py:2081–2087,2134–2142,3130–3160`, `app/ponto/calculador/periodo.py:747–771`, `app/ponto/tests/test_he_intra_dobrada.py:139–179`.

### 3. Competência exportada e vão C9

- **Dinheiro exportado: não nos oito casos.** A API passa pela porta de leitura da comp. **09/2026**, mas a fixture cria um mensal com status padrão `aberto`. A guarda exige exportação da empresa e, nesse caso, devolve a linha gravada. Os testes da comp. 11 exercitam mensal, lavra e eventos de folha com dados de teste. Qualquer efeito em dinheiro exportado de produção é **[nao verificado]**. `app/api/tests/test_espelho_app_fonte_e_geometria.py:78,91–111`, `app/ponto/models.py:401–415`, `app/ponto/services/fechamento.py:39–45,766–783,1866–1878,2103–2111`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:225–243,259–288`.
- **HE de vão C9: não.** O B-I28 tem dois pares fechados, com **28 min de vão** e **11 min no segundo par**, fora do marco da jornada. O PDF testa herança entre dois pares fechados com **5 h de vão**. C9 é o sinal do pareador para o vão acima do teto do dia, levado à Gestão com **0 HE automática**. A cura indicada fica na releitura, fora de `motor_calculo_v2.py:2691` e `:1935–1947`. `app/ponto/tests/test_o280_bateria_da_lei.py:5152–5161,5212–5227`, `app/ponto/tests/test_ramo2_heranca_vao.py:68–77,684,727–731`, `app/ponto/turnos.py:73–89,190–219`, `app/docs/PROMPTS.md:3618`.

_11189 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
