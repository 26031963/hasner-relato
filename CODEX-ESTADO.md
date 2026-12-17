# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 16:16** · publicado em **17/12/2026 16:20** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 16:16 · sessao 27c102fce023 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 3 | fila 1 | proximo: invalidar o OK antes da medição e eliminar os rastros da coleta | onde: bin/regua.sh:84

**BLOQUEIA**

- **x_3 nº 2 — OK sobrevive ao vermelho.** `bash -uC` com remoção disponível apaga o carimbo, mas, se escrita e remoção falham, a régua só avisa e sai. Um sinal após imprimir o vermelho e antes de abrir o carimbo também preserva o OK. Falta de espaço após truncar deixa arquivo vazio ou parcial. Os moldes ignoram o retorno e consultam o carimbo. `bin/regua.sh:97–117` `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:185–203` `bin/molde_fatia/cadeia.sh:70–72` `bin/molde_autocura/cadeia.sh:67–69`
- **x_3 nº 4 — escrita indireta no container.** A coleta direta agora usa stdout. O dublê barra `docker cp` e escrita explícita, e lista vazia ou sem marca cai. Com os settings padrão, porém, o próprio `manage.py` inicializa logging que pode criar arquivos em `/app/logs`. O efeito no container vivo fica [nao verificado]. `bin/tests/test_publicacao_sem_nome.sh:63–79,103–106,125–157` `app/manage.py:7–18` `app/config/settings/saas.py:117–143,160–167`
- **Nome na saída de falha — contraexemplo além dos onze.** Um arquivo rastreado, ausente do disco, com nome de colaborador no caminho sai literalmente no diagnóstico e na saída da régua. O JSON bruto também fica em `$TMP/coleta` no host até o `EXIT`. Um `SIGKILL` pode deixá-lo lá. `bin/tests/test_publicacao_sem_nome.sh:125–137,169–190` `bin/regua.sh:97–100`

**CONFERIDO**

- **x_3 nº 1 e nº 3 curados na origem.** Retirar só o selo de publicação barra antes de `JA VERDE`. `grep` com rc 2 barra no vivo e na candidata. `bin/regua.sh:92–100,121` `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:39–42,97–98,206–212,229–232,291–295`
- **Carimbo.** `FP` e `ARVORE_FP` são calculados antes do `source` e alimentam a escrita final. O par `REGUA_FP`/`REGUA_ARVORE` antigo fica fora dessa escrita com o carimbo canônico. Como `. "$STAMP"` executa shell, conteúdo fora do formato pode alterar `APP`, `FP` ou `STAMP` antes dos usos seguintes. `bin/regua.sh:38–45,84–112,226–238`
- A busca na cópia retornou zero ocorrências de `SELO_HOST_VIVA`, `/tmp/nomes_selo.json` e `/tmp/n_selo.py`. A régua chama os dois selos literalmente. `bin/regua.sh:89–97`

**FILA 1** — Lançador efetivo do pouso [nao verificado]. O caminho lido da jaula chama os selos sem argumento. `bin/volta_intermediaria.sh:74–78` `bin/suite_impacto_host.sh:24–25,68–70`

Execução dos contraexemplos e reexecução dos onze mutantes [nao verificado]. Usei o resultado fornecido em `x_5_red.txt:1–36`.

## 17/12 16:15 · sessao d22ff432c279 · DESLIGADO-PORTA-DO-CHAMADO · verificador · origem=Code

RESUMO: bloqueia 6 | fila 8 | proximo: restaurar a retomada pós-commit da regularização confirmada | onde: app/chamados/signals.py:143

### BLOQUEIO

1. **A cascata deixa regularização confirmada sem batida.** A web e a API gravam `confirmada` antes de tentar materializar. Se existe disputa aberta, a tentativa devolve sem inserir a batida. Na base, fechar a disputa pela cascata acionava a retomada pós-commit. A obra pula esse receiver e fecha a última disputa sem chamar a retomada por outra via. O teste existente prova que o fechamento comum retoma o lote e insere a batida. A regressão tem produtor real para o mesmo colaborador e pode deixar o espelho sem uma marcação já confirmada. Valor em folha em produção [nao verificado]. `app/chamados/views_regularizacao.py:192` `app/api/views.py:2978` `app/chamados/services/regularizacao_ext.py:121` `app/chamados/services/regularizacao_ext.py:360` `app/colaboradores/services/desligamento.py:257` `app/chamados/signals.py:133` `app/chamados/tests/test_reg_externa_disputa_beco.py:150`

2. **O contrato do passo N pode transformar o reuso em erro.** A identidade por episódio segue o dia que o juiz atribui à batida, mesmo quando a pergunta conserva outra data gravada. `_nascer` devolve a encerrada intacta com o dia atual do juiz. Se as datas divergem, `_sob_contrato` levanta `SemDiaNaSaida` antes de o chamador poder reconhecer a via. No trecho anterior de x_3, o retorno da encerrada passava sem erro. O comando real de selfie retroativa reapresenta o mesmo episódio e não captura essa exceção. O teste novo cobre a igualdade entre o dia gravado e o do juiz. O percurso com a divergência e a via juntos [nao verificado] por execução. `app/ponto/turnos.py:3079` `app/ponto/turnos.py:3114` `app/chamados/services/fio.py:1463` `app/chamados/services/fio.py:2332` `app/chamados/models.py:3470` `app/chamados/models.py:3582` `app/ponto/management/commands/marcar_foto_ausente_retro.py:96` `app/chamados/tests/test_raiz_disputa_costura.py:164`

3. **A costura direta ainda grava sobre pergunta encerrada.** `reapontar_resolvedora` trava C, mas não barra a via antes de salvar destino e lavra. O `--reverter` de `reatar_beco_folga_ao_limbo` é um chamador real: o apply gera o arquivo e a reversão aceita a linha se ela ainda aponta para o pai. Se houve desligamento entre os dois atos e o destino anterior era nulo, a reversão passa pela guarda do destino nulo, troca a âncora e relavra a pergunta encerrada. O mesmo buraco de guarda existe em `rechavear_data_evento`, que relê a linha antes de gravar. Execução desses casos em produção [nao verificado]. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:87` `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:123` `app/chamados/juizes.py:2595` `app/chamados/services/fio.py:1190` `app/chamados/services/fio.py:1254` `app/chamados/services/fio.py:1340` `app/chamados/services/fio.py:1092`

4. **A pergunta protegida ainda dá resultado incorreto na emissão e no repasse.** Na emissão, a recusa é acumulada por motivo. Uma identidade encerrada pode abortar o agregado antes da leitura de `entradas_pendentes`, ou retirar da leitura todos os dias daquele motivo. O detector real entrega vários dias no mesmo `orfao_14h`, e a leitura posterior julga cada dia separadamente. No repasse do caso `i_14`, a porta conserva o chamado de origem aberto, mas persiste a disputa sem perguntas, fecha-a com a justificativa de que o juiz não apontou marco faltante e devolve um objeto. A ação web anuncia sucesso e que o colaborador foi notificado, embora esse ramo retorne antes do push. O próprio teste demonstra dois marcos faltantes e zero perguntas na nova disputa. `app/chamados/detector_anomalias.py:32` `app/chamados/services/disputa_emissao.py:261` `app/chamados/services/disputa_emissao.py:732` `app/chamados/services/disputa_emissao.py:753` `app/chamados/services/disputa_emissao.py:1396` `app/chamados/services/acoes_disputa.py:228` `app/chamados/tests/test_desligado_porta_do_chamado.py:300` `app/chamados/tests/test_desligado_porta_do_chamado.py:341`

5. **Uma recusa de status passou a descartar a mensagem do DP.** No diff fornecido, a base gravava a mensagem antes de tentar a transição. Agora, no detalhe e no fio, um `ValueError` devolve a resposta antes da gravação da mensagem. Isso vale também para colaborador ativo e para recusas que já existiam. O formulário permite enviar os dois campos no mesmo POST. `app/templates/chamados/detalhe_local.html:381` `app/chamados/models.py:166` `app/chamados/services/acoes_chamado.py:298` `app/chamados/services/acoes_chamado.py:315` `app/chamados/services/fio.py:987` `app/chamados/services/fio.py:1000`

6. **O informativo que substitui S89 pode perder dia, pergunta ou resposta no histórico entregue ao DP.** A cascata concatena todos os itens e corta o texto em 400 caracteres. A lista integral fica no JSON de auditoria, enquanto a URL do push abre o painel cujo histórico usa `h.obs`. Várias perguntas ou uma resposta longa bastam para cortar o conteúdo exigido pela D4 nesse destino. `app/chamados/models.py:3050` `app/colaboradores/services/desligamento.py:264` `app/colaboradores/services/desligamento.py:273` `app/colaboradores/views.py:325` `app/templates/colaboradores/partials/painel_vinculo.html:59`

### FILA

| Item | Resultado |
|---|---|
| 1. Laudo anterior **3**, ordem composta | O S143 já segura C, disputas abertas e chamados quando chama o resolvedor. A reabertura ainda pode acrescentar uma disputa fechada depois do chamado. O ciclo entre dois donos exige uma ligação cruzada. x_7 informa zero ligações cruzadas nas três relações medidas e 466 perguntas de disputa fechada com âncora viva. Os 466 mostram a forma do estoque. Deadlock, falha de commit ou alteração financeira nesse estoque [nao verificado]. `app/chamados/services/disputa_emissao.py:2142` `app/chamados/services/disputa_emissao.py:2322` `app/chamados/models.py:1560` `app/chamados/tests/test_selo_ordem_de_trava_disputa_colaborador.py:20` |
| 2. Laudo anterior **4**, conversa estrangeira | A cascata pode preservar a linha estrangeira e fechar a disputa que a contém. O app deixa de oferecer a muda como pendente quando a disputa fecha. x_7 informa zero âncoras estrangeiras. As portas normais de criação e costura recusam o destino de outro dono. Produtor normal do cruzamento e dano financeiro [nao verificado]. `app/colaboradores/services/desligamento.py:256` `app/colaboradores/services/desligamento.py:299` `app/chamados/services/pergunta_no_app.py:106` `app/chamados/models.py:3490` `app/chamados/services/fio.py:1175` |
| 3. Laudo anterior **7**, matrícula nula | O ramo de `save` da matrícula vazia tenta travar o dono da maior matrícula. Se ele está fora do fecho da cascata, a reentrada recusa e as três tentativas podem terminar em erro. O campo admite nulo, mas x_7 não mede matrícula e um produtor nas portas normais [nao verificado]. A falha desfaz a efetivação inteira. `app/colaboradores/models.py:302` `app/colaboradores/models.py:427` `app/chamados/models.py:3270` `app/colaboradores/services/desligamento.py:154` |
| 4. Backfill da lavra | `--apply` calcula na leitura e grava `veredito_lavrado`, `julgado_em` e `janela_expira_em` por `bulk_update`, sem C. O escritor já existia na base conforme o diff fornecido. A obra muda o resultado do juiz para a nova via, portanto muda quais linhas podem entrar no lote. A janela de corrida do escritor permanece e dano adicional atribuível ao diff [nao verificado]. `app/chamados/management/commands/backfill_veredito_lavrado.py:102` `app/chamados/management/commands/backfill_veredito_lavrado.py:143` `app/chamados/veredito_lavrado.py:237` `app/chamados/juizes.py:774` |
| 5. Batida de chão nas bordas antigas | A porta de registro conserva dedup e colisão e não veta pela situação. As duas APIs já recusavam o cadastro lido como desligado antes do registro. Assim, uma batida já admitida segue apesar da recusa do sinal, mas entrada por todas as bordas após o bloqueio de acesso [nao verificado]. `app/ponto/registro_batida.py:186` `app/ponto/registro_batida.py:213` `app/api/views.py:409` `app/api/views_core.py:392` `app/ponto/tests/test_desligado_recusa_sinalizacao.py:90` |
| 6. Mutante `c_06` | x_9 registra que o teste o derruba. O caso força `_veto_da_regua` para um chamado de ativo cujo contexto real contém `pendentes` e `total`, sem dia. O juiz real exige dia forte e, sem ele, devolve `None` para o veto. A outra guarda exige célula, também ausente nesse percurso. O teste prova o tratamento de um retorno forçado. A corrida com desligamento e a preservação da batida têm cobertura própria. `app/ponto/tests/test_desligado_recusa_sinalizacao.py:114` `app/ponto/views.py:302` `app/chamados/models.py:1213` `app/chamados/models.py:1237` `app/chamados/juizes.py:118` `app/chamados/tests/test_desligado_porta_do_chamado_corrida.py:103` |
| 7. Escritor de resposta legada | `carimbar_resposta_pela_trilha` relê sob C e grava o instante da resposta sem ler a via. Seu comando exige o conjunto histórico exato de PKs e uma nota correspondente. Linha encerrada que ainda satisfaça esse recorte em produção [nao verificado]. `app/chamados/services/disputa_emissao.py:1904` `app/chamados/services/disputa_emissao.py:1920` `app/chamados/management/commands/curar_perguntas_em_limbo.py:46` |
| 8. Token FCM na FK carregada | A atualização na instância alcança empresa e situação. O push ainda pode ler o token da instância original, como na base indicada pelo diff. Uso de token velho em produção [nao verificado]. `app/chamados/services/trava_do_colaborador.py:148` `app/chamados/services/disputa_emissao.py:2028` `app/chamados/fcm_utils.py:101` |

### Bloqueios anteriores e passo N

| Bloqueio anterior | Veredito na cópia |
|---|---|
| **1** | **Curado.** `abrir` trava e julga antes do primeiro SELECT de chamado. O teste captura SQL e exige a ausência dessa busca no veto. O sinal web também serializa a guarda, a busca e a renovação do contexto. `app/chamados/models.py:1000` `app/chamados/tests/test_desligado_porta_do_chamado.py:65` `app/ponto/views.py:306` |
| **2** | **Curado para a corrida descrita.** A sonda de estoque roda depois de C e depois da guarda de desligamento. Os dois testes cobrem estoque que cresce enquanto o emissor espera C, com dono ativo e com desligamento vencedor. `app/chamados/services/disputa_emissao.py:678` `app/chamados/tests/test_desligado_porta_do_chamado_corrida.py:153` |
| **5** | **Curado nas portas nomeadas, parcial no conjunto de escritores.** Validar, recusar, conferir data, foto e resposta automática leem a via sob a trava. A canônica encerrada sai antes da costura de `_nascer`. A costura direta ainda está no bloqueio 3 deste laudo. `app/chamados/services/validacao.py:768` `app/chamados/services/validacao.py:989` `app/chamados/services/validacao.py:1109` `app/api/foto_recebida.py:71` `app/chamados/services/disputa_emissao.py:1873` `app/chamados/models.py:3582` |
| **6** | **Curado.** O memo voltou a usar `estampa_das_travas`. O selo audita o próprio módulo da trava e tem casos que rejeitam alias fora do memo e uso da estampa como booleano. `app/chamados/services/trava_do_colaborador.py:116` `app/chamados/tests/test_estampa_nao_decide.py:143` `app/chamados/tests/test_estampa_nao_decide.py:164` |
| **8** | **Curado na ciência.** `analisar` relê sob C antes de consultar o motor. Se o desligamento ganhou, a view deixa de anexar a nota porque a transição retorna falso. O teste confere estado, via, notas e trilha. `app/chamados/models.py:788` `app/chamados/models.py:893` `app/chamados/views.py:1548` `app/chamados/tests/test_desligado_porta_do_chamado_corrida.py:188` |

`encerrada_desligamento` entrou em `ESTADOS`. O dublê compartilhado executa o método real da via. Ainda há simplificações relevantes: a `composta` do dublê devolve colunas sem reduzir decisões no corte, e o teste sem banco de foto substitui `_validar_pelo_dono` por um validador que trata toda a lista. Os testes ORM de foto e desligamento exercitam a guarda omitida nesses dublês. As asserções atuais de identidade, dia, ausência de costura e ausência de escrita estão na árvore. Remoção de asserção em relação à base nos arquivos de teste de x_3 [nao verificado], pois o anexo traz a lista e o tamanho do delta, sem o diff dos corpos. `app/chamados/services/validacao.py:57` `app/chamados/tests/duble_pergunta.py:10` `app/chamados/tests/duble_pergunta.py:33` `app/chamados/models.py:5149` `app/chamados/tests/test_cef_c1_sem_banco.py:242` `app/colaboradores/tests/test_desligamento_liquida_fio.py:150` `app/chamados/tests/test_raiz_disputa_costura.py:164`

`i_14` usa portas reais de pergunta, desligamento, reativação, chamado e repasse. A fixture monta a ata, e o juiz real confirma os dois marcos antes de emitir. Isso prova a condição que o mutante viola e expõe o resultado residual do bloqueio 4. x_8 e x_9 registram a sobrevivência inicial e a falha posterior dos dois mutantes. A execução integral após o passo N [nao verificado]. `app/chamados/tests/test_desligado_porta_do_chamado.py:282` `app/chamados/tests/test_desligado_porta_do_chamado.py:313` `app/chamados/tests/test_desligado_porta_do_chamado.py:341`

### Atomicidade, leitores e corridas

- **Rollback.** O `@transaction.atomic` atual abre um savepoint dentro de um atomic saudável. O `None` sai depois de desfazer o agregado provisório, e o chamador pode continuar. Mesmo com `savepoint=False` no chamador, a função ainda pede seu próprio savepoint. Se o bloco **da função** tiver `savepoint=False`, o rollback fica pendente até o savepoint ancestral ou a transação inteira, e o `None` pode chegar com a transação inutilizável para novas consultas. O sentinela `on_commit` cai junto com o rollback do savepoint de `atomic`; uma trava anterior ao savepoint conserva sua estampa. O dicionário externo pode guardar o objeto antigo, mas só o entrega por uma estampa ainda registrada. Um savepoint manual pode deixar sentinela indevido se o chamador não limpar a fila. O backfill que usa essa forma faz a limpeza explicitamente. `app/chamados/services/disputa_emissao.py:692` `app/chamados/services/disputa_emissao.py:734` `app/chamados/services/trava_do_colaborador.py:33` `app/chamados/services/trava_do_colaborador.py:76` `app/chamados/services/trava_do_colaborador.py:113` `app/chamados/management/commands/backfill_fio_morto_e4b.py:574`

- **Via, silêncio e assinatura.** A cascata escreve a via e a trilha estrita. `fechar_por_desligamento` anexa `SILENCIO` só quando o juiz não reconhece resposta no corte. C6 e `q_vivas` retiram a cobrança, o juiz de testemunha devolve falso, e o estado de aplicação expõe o encerramento. A tarefa lê `SILENCIO` como fim da cobrança. O histórico especial do app seleciona a via `admin_decidiu` para os atos de decisão que exibe. A assinatura é outro registro: `transicionar` e `reabrir` passam autor e motivo para `estado_chamado`, depois de conferir usuário ativo e permissão. I5e–i leem a última passagem e `efetivado_em`, incluem `registrado` e contam a trilha de recusa em 30 dias. Os escritores ainda divergentes estão no bloqueio 3 e na fila 7. `app/colaboradores/services/desligamento.py:250` `app/chamados/models.py:3743` `app/chamados/juizes.py:774` `app/chamados/juizes.py:1650` `app/chamados/models.py:4264` `app/chamados/services/materializacao.py:978` `app/chamados/services/tarefa_do_dia.py:193` `app/chamados/services/pergunta_no_app.py:96` `app/chamados/models.py:329` `app/chamados/models.py:1549` `app/chamados/services/trilha_reabertura.py:29` `app/chamados/services/trilha_reabertura.py:60` `app/chamados/management/commands/auditar_invariantes_chamados.py:680`

- **Retornos.** `gerar_perguntas_disputa` pula `None` e a encerrada. `_criar_pergunta_se_couber` converte `None` em recusa do repasse e devolve falso para a encerrada. As declarações barram a canônica encerrada antes da abertura; as aberturas de conversa administrativa e de âncora tratam `None`. As APIs traduzem o `None` do emissor para resposta sem disputa, o PWA ignora o retorno e segue, e o cron de foto só conta resultado presente. Essas guardas operam depois do contrato ou em torno do retorno. A exceção do bloqueio 2 ainda escapa, e o repasse mantém o efeito do bloqueio 4. `app/chamados/services/disputa_emissao.py:472` `app/chamados/services/disputa_emissao.py:918` `app/chamados/services/declaracao_texto.py:378` `app/chamados/services/declaracao_texto.py:698` `app/chamados/services/acoes_disputa.py:279` `app/chamados/services/disputa_emissao.py:1503` `app/api/views.py:759` `app/api/views_core.py:747` `app/ponto/services/triagem_batida.py:747` `app/ponto/management/commands/marcar_foto_ausente_retro.py:104`

- **Ordens de commit.** Emissor ou repasse primeiro confirma o conjunto que a cascata relê; desligamento primeiro faz o emissor devolver `None` e o repasse devolver `REPASSE_RECUSADO`. No sinal web, se o sinal ganhou, a cascata fecha o chamado; se o desligamento ganhou, a busca e a renovação são vetadas. A batida já admitida é independente desse veto. Na ciência, se `analisar` ganhou, a cascata fecha depois e a nota pode ser anexada em seguida ao estado já fechado. Se o desligamento ganhou, `analisar` relê fechado e a nota não sai. Na reabertura, se a reabertura ganhou, a cascata a alcança; se o desligamento ganhou, a reabertura de chamado exige assinatura e a disputa continua vedada. Há testes em duas conexões para `abrir`, `criar`, estoque do emissor, sinal web e ciência. As duas ordens ponta a ponta para repasse e reabertura [nao verificado]. A cascata adquire C → D → Chamado → Pergunta, e a inversão por composição está na fila 1. O backfill da fila 4 é o escritor confirmado sem C. `app/colaboradores/services/desligamento.py:158` `app/chamados/services/disputa_emissao.py:1084` `app/chamados/services/disputa_emissao.py:1146` `app/ponto/views.py:306` `app/chamados/views.py:1548` `app/chamados/models.py:1493` `app/chamados/models.py:2693` `app/chamados/tests/test_desligado_porta_do_chamado_corrida.py:91` `app/chamados/tests/test_desligado_porta_do_chamado_corrida.py:182`

### Gravado, tetos e migration

- **Agendado, desfeito, retroativo e readmissão.** Agendar registra a intenção. O cron reconfere data e motivo sob C; o teste de reagendamento mantém o cadastro ativo. A reativação limpa a demissão e libera acesso, sem reativar escala nem apagar carimbos. No retroativo, o fim do vínculo usa a data da demissão e o encerramento das perguntas usa o corte do ato. Os testes comparam todas as colunas de `ExportacaoDominio` e `FechamentoMensal` e verificam a tranca em disputa aberta e residual. Alteração de exportada fora desses recortes [nao verificado]. A falta da retomada de regularização e os efeitos do reuso após readmissão estão nos bloqueios. `app/colaboradores/services/desligamento.py:161` `app/colaboradores/services/desligamento.py:193` `app/colaboradores/services/desligamento.py:238` `app/colaboradores/services/desligamento.py:308` `app/colaboradores/tests/test_desligamento_liquida_fio_corrida.py:69` `app/colaboradores/tests/test_desligamento_liquida_fio.py:454` `app/chamados/tests/test_e4b_c12_orm.py:204`

- **Tetos.** **148 e 224** continuam cobrados sobre SQL capturado, com contagem exata de `on_commit` onde declarada. O caso com três chamados exige pelo menos um vivo ao final. x_8 dá evidência de mordida para `e_02` e `e_03`. O total de SQL medido no hash final e uma mudança nessa asserção em relação à base [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:277` `app/ponto/tests/test_selo_chokepoint_escrita.py:291` `app/ponto/tests/test_selo_chokepoint_escrita.py:343` `app/ponto/tests/test_selo_chokepoint_escrita.py:520`

- **0061.** Acrescenta a escolha ao mesmo `CharField`, com o mesmo tamanho e default. O `AlterField` é reversível até 0060. A reversão de esquema deixa os valores `desligamento` já gravados e os efeitos da cascata no banco. Downgrade executado [nao verificado]. `app/chamados/migrations/0051_decisao_pergunta.py:110`

[truncado em 20000 de 21265 caracteres]

## 17/12 16:14 · sessao c4d15fb212d6 · RECALCULO-APAGA-APROVACAO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a suíte e os mutantes, depois encaminhar ao opus | onde: app/ponto/tests/test_razao_sobra_fechamento.py:17

O diff está na cópia e passa em `git diff --check`. Os dublês agora validam a PK e as colunas do modelo e aplicam o `update` à linha gravada em memória. As asserções leem essa linha, inclusive na transição de turno aberto para zero. A simulação de rollback restaura também a linha mensal, e as falhas injetadas continuam em `bulk_create` e `rubricas_por_dia`, com as mensagens esperadas. `app/ponto/tests/test_razao_sobra_fechamento.py:17` · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:149` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:551` · `app/ponto/tests/test_feriado_um_juiz.py:287` · `app/ponto/tests/test_feriado_um_juiz.py:310` · `app/ponto/tests/test_feriado_um_juiz.py:320` · `app/ponto/tests/test_feriado_um_juiz.py:615`

Reproduzi as 27 ocorrências de x_2 na base. As 26 funções de teste correspondentes passaram com o diff, incluindo as duas variantes de revisão. Para Feriado, supri em memória as importações de relógio, comando e modelos do Django ausente. Para o caso integrado de C11, carreguei `_hoje` da fonte com o fuso da configuração. Os 16 testes de Fechamento, C15N e retorno da exportada passaram no executor local direto. Suíte inteira e execução com Django instalado [nao verificado]. `app/ponto/tests/test_feriado_um_juiz.py:154` · `app/ponto/motor_calculo_v2.py:14` · `app/chamados/veredito_lavrado.py:95` · `app/config/settings/base.py:94` · `app/ponto/tests/test_reverter_exportada_sem_banco.py:304`

Na busca por outros dublês, li `test_reverter_exportada_sem_banco.py`, que chama o mesmo auxiliar pelo ramo entregue, e rodei esse caso. Li também `test_e5_fechamento_como_leitura.py`, `test_razao_sobra_c6_txt_sem_banco.py`, `test_os6_fio_unico_sem_banco.py`, `test_e4b_c4v7_memoria.py` e `test_ramo2_c15_pdf.py`. Nesses trechos, o mensal é usado em leitura, ou o próprio recálculo é dublado. `app/ponto/tests/test_reverter_exportada_sem_banco.py:304` · `app/ponto/tests/test_e5_fechamento_como_leitura.py:73` · `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:40` · `app/folha/tests/test_os6_fio_unico_sem_banco.py:372` · `app/chamados/tests/test_e4b_c4v7_memoria.py:211` · `app/chamados/tests/test_e4b_c4v7_memoria.py:476` · `app/relatorios/tests/test_ramo2_c15_pdf.py:193`

### 27 vermelhos de x_2

- `test_RED_c10_R2_fechado_nao_declara_dono_para_o_aberto` — a PK ausente abortava o mensal antes da lavra motor e deixava zero linhas para desempacotar. `app/ponto/tests/test_feriado_um_juiz.py:480` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c13_recusa_de_procedencia_nao_propaga_na_revisao` — a revisão propagava o erro de PK antes de chegar à recusa de procedência. `app/ponto/tests/test_feriado_um_juiz.py:642` · `app/ponto/services/fechamento.py:1532`
- `test_anotacao_que_destroca_tipo_publica_o_mensal` — o dublê sem `filter` abortava a gravação inicial do cenário. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:214` · `app/ponto/services/fechamento.py:1386`
- `test_entrada_depois_do_recalculo_publica_um_aberto` — o dublê sem `filter` abortava o primeiro recálculo, antes da entrada concorrente. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:170` · `app/ponto/services/fechamento.py:1386`
- `test_saida_depois_de_gravado_tres_publica_zero` — o dublê sem `filter` impedia a publicação inicial dos três turnos. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:181` · `app/ponto/services/fechamento.py:1386`
- `test_grava_so_o_turno_que_a_sobra_nao_cobre` — o dublê sem `filter` abortava a publicação do único turno restante. `app/ponto/tests/test_razao_sobra_fechamento.py:191` · `app/ponto/services/fechamento.py:1386`
- `test_RED_batida_sem_foto_veta_o_mesmo_turno_ao_gravar_e_exibir` — o dublê sem `filter` impedia gravar o zero a comparar com tela, PDF e calendário. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:551` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c10_R1_aberto_preserva_357_min_e_conta_recusa` — a PK ausente derrubava o processado de um para zero antes da lavra. `app/ponto/tests/test_feriado_um_juiz.py:469` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c10_R3_antecipada_sem_trabalhado_tambem_exige_dono` — a PK ausente zerava o processado antes de conferir a saída antecipada. `app/ponto/tests/test_feriado_um_juiz.py:514` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c10_falha_sql_da_alimentacao_reverte_o_savepoint` — a PK ausente abortava o recálculo antes do savepoint e da falha SQL injetada. `app/ponto/tests/test_feriado_um_juiz.py:609` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c13_falha_na_alimentacao_propaga_quando_solicitado` — o erro de PK ocupava a causa esperada para a falha SQL da alimentação. `app/ponto/tests/test_feriado_um_juiz.py:635` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c13_revisao_propaga_falha_de_escrita_nas_duas_lavras` (`motor`) — o erro de PK chegava antes de `falha injetada na lavra motor`. `app/ponto/tests/test_feriado_um_juiz.py:154` · `app/ponto/tests/test_feriado_um_juiz.py:310`
- `test_RED_c13_revisao_propaga_falha_de_escrita_nas_duas_lavras` (`oraculo`) — o erro de PK chegava antes de `falha injetada na lavra oraculo`. `app/ponto/tests/test_feriado_um_juiz.py:154` · `app/ponto/tests/test_feriado_um_juiz.py:310`
- `test_RED_c13_value_error_generico_na_alimentacao_e_falha_tecnica` — a PK ausente zerava o processado antes do `ValueError` injetado. `app/ponto/tests/test_feriado_um_juiz.py:612` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c14_resumo_publica_zero_falhas_tecnicas` — a PK ausente impedia processar o colaborador do cenário de sucesso. `app/ponto/tests/test_feriado_um_juiz.py:590` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c14_resumo_soma_duas_falhas_tecnicas_na_mesma_passada` — a PK ausente abortava os dois colaboradores antes da alimentação. `app/ponto/tests/test_feriado_um_juiz.py:597` · `app/ponto/services/fechamento.py:1386`
- `test_RED_c5_falha_na_primeira_lavra_desfaz_o_mensal_e_preserva_as_duas_lavras` — o log registrava a PK ausente antes da falha injetada no motor. `app/ponto/tests/test_feriado_um_juiz.py:151` · `app/ponto/tests/test_feriado_um_juiz.py:310`
- `test_RED_c7_oraculo_recusa_par_de_4h_sem_procedencia` — a PK ausente abortava o mensal antes de o oráculo recusar o par. `app/ponto/tests/test_feriado_um_juiz.py:568` · `app/ponto/services/fechamento.py:1386`
- `test_c10_R5_sem_pares_grava_as_duas_linhas_de_ajuste` — a PK ausente barrava o mensal antes das duas linhas de ajuste. `app/ponto/tests/test_feriado_um_juiz.py:578` · `app/ponto/services/fechamento.py:1386`
- `test_c10_R7_duas_passadas_preservam_os_valores_e_o_retorno` — a PK ausente fazia a primeira passada devolver zero processados. `app/ponto/tests/test_feriado_um_juiz.py:647` · `app/ponto/services/fechamento.py:1386`
- `test_c10_falha_no_bulk_create_do_oraculo_preserva_o_pago` — o log registrava a PK ausente antes da falha injetada no `bulk_create` do oráculo. `app/ponto/tests/test_feriado_um_juiz.py:148` · `app/ponto/tests/test_feriado_um_juiz.py:310`
- `test_batida_agrupa_a_lavra_dos_dias_que_seu_mensal_cobre` — os callbacks chegaram ao escritor sem `filter`, e a lista ficou sem as duas competências. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:234` · `app/ponto/services/fechamento.py:2227`
- `test_batida_retroativa_em_trancada_publica_e_a_guardada_conserva_o_gravado` — o `filter` ausente impedia atualizar novembro de zero para um. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:204` · `app/ponto/services/fechamento.py:1386`
- `test_geracao_publica_uma_vez_por_competencia` — o escritor chamado pela geração falhava no `filter` e dezembro ficava fora da lista de escritas. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:269` · `app/ponto/services/fechamento.py:2227`
- `test_lavra_isolada_agenda_pelo_id_sem_ler_a_fk` — o callback chegava ao escritor, que falhava no `filter` antes de registrar dezembro. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:254` · `app/ponto/services/fechamento.py:2227`
- `test_regeneracao_em_frota_publica_mesmo_sem_julgamento_previo` — a publicação da frota chegava ao escritor sem `filter` e deixava a lista vazia. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:305` · `app/ponto/services/fechamento.py:2227`
- `test_regeneracao_sem_julgamento_usa_um_evento_pos_commit` — o callback pós-commit chegava ao escritor sem `filter` e a gravação de dezembro abortava. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:313` · `app/ponto/services/fechamento.py:2227`

### Mutantes independentes

Conferi os oito blocos com `git apply --check`. Executei (a) e (b) em memória. A execução dos mutantes da c1 nos casos com PostgreSQL fica [nao verificado]. `app/ponto/tests/test_razao_sobra_fechamento.py:156` · `app/ponto/tests/test_razao_sobra_fechamento.py:206` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:11`

**(a) Omitir `turnos_abertos`.** `test_grava_so_o_turno_que_a_sobra_nao_cobre` caiu com zero gravado onde esperava um. O caso da batida sem foto também caiu, com um gravado onde esperava zero. `app/ponto/tests/test_razao_sobra_fechamento.py:206` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:553`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1398,7 +1398,6 @@
                         horas_saida_antecipada=fechamento.horas_saida_antecipada,
                         horas_falta=fechamento.horas_falta,
                         horas_intra_indenizada=fechamento.horas_intra_indenizada,
-                        turnos_abertos=fechamento.turnos_abertos,
                         inconsistencias=fechamento.inconsistencias,
                         semanas_dsr_ok=fechamento.semanas_dsr_ok,
                         semanas_dsr_perdido=fechamento.semanas_dsr_perdido,
```

**(b) Pular a gravação do mensal aberto sem TXT vigente.** `test_grava_so_o_turno_que_a_sobra_nao_cobre` caiu na contagem de escritas, com zero onde esperava uma. `app/ponto/tests/test_razao_sobra_fechamento.py:156` · `app/ponto/tests/test_razao_sobra_fechamento.py:191`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1368,6 +1368,8 @@
                     # segundo juiz de "isto grava?".
                     fechamento.derivado_em = timezone.now()
                     fechamento.save()
+                elif fechamento.status == 'aberto':
+                    pass
                 else:
                     # P2 posologia (04/08): status='aprovado' e carimbo AUTOMATICO
                     # do Gerar TXT (lei-gestao 31/07), nao decisao humana — carimbo
```

**c1 (a) Voltar ao `save()` integral no recálculo que leu aberto.** C2 e C3 devem cair na comparação final do carimbo, que em C3 inclui a observação do lote. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:212` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:230`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1360,7 +1360,7 @@
                     # `motivos_espelho`/`causa_espelho`/`previsto_em`. Nao ha segunda derivacao aqui: e a
                     # escolha entre entregar o objeto ou uma fatia dele.
                     leitura[colab.pk] = _forma_da_leitura(fechamento, retornar_objeto)
-                elif fechamento.status == 'aberto' and colab.empresa_id in _exportadas:
+                elif fechamento.status == 'aberto':
                     # O48 passo 6: o carimbo da lavra vai AQUI, no ramo que ESCREVE, e nao junto da
                     # derivacao do previsto (linha ~671), que mora dentro de um `try`: carimbar la daria
                     # registro gravado SEM carimbo quando a grade falha, que e exatamente a ambiguidade
```

**c1 (b) Voltar ao `save()` integral na aprovação.** C4 deve cair ao comparar as cifras e os carimbos de derivação depois da aprovação atrasada. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:248`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1600,31 +1600,12 @@
 
 
 def aprovar(fechamento, *, por):
-    """Carimba um mensal e devolve a linha gravada."""
-    from django.db import transaction
-    from folha.export import competencia_entregue
-    from ponto.models import FechamentoMensal
-
-    if competencia_entregue(fechamento.colaborador.empresa_id, fechamento.mes, fechamento.ano):
-        fechamento.status = 'aprovado'
-        fechamento.aprovado_por = por
-        fechamento.aprovado_em = timezone.now()
-        fechamento.save()
-        return fechamento
-
-    linha = FechamentoMensal.objects.filter(pk=fechamento.pk)
-    with transaction.atomic():
-        alterados = linha.exclude(status='aprovado').update(
-            status='aprovado', aprovado_por=por,
-            aprovado_em=timezone.now(), atualizado_em=timezone.now(),
-        )
-        gravado = linha.get()
-        if not alterados:
-            raise ValueError(
-                'Fechamento aprovado nao pode ser alterado. '
-                'Reabra explicitamente antes de editar.'
-            )
-    return gravado
+    """Um colaborador (aprovar_colaborador): save inteiro, como sempre foi."""
+    fechamento.status = 'aprovado'
+    fechamento.aprovado_por = por
+    fechamento.aprovado_em = timezone.now()
+    fechamento.save()
+    return fechamento
 
 
 def reabrir_lote(qs):
```

**c1 (c) Retirar a condição de estado da aprovação.** C5 deve cair porque o segundo POST passa sem levantar o `ValueError` esperado. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:255`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1614,7 +1614,7 @@
 
     linha = FechamentoMensal.objects.filter(pk=fechamento.pk)
     with transaction.atomic():
-        alterados = linha.exclude(status='aprovado').update(
+        alterados = linha.update(
             status='aprovado', aprovado_por=por,
             aprovado_em=timezone.now(), atualizado_em=timezone.now(),
         )
```

**c1 (d) Omitir `horas_trabalhadas`.** C1–C4 e C6 devem cair na conferência das oito horas gravadas. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:109`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1385,7 +1385,6 @@
                     # secao 4 do CLAUDE.md ja descreve ("a forense le a versao nova achando que le a original").
                     FechamentoMensal.objects.filter(pk=fechamento.pk).update(
                         atualizado_em=timezone.now(),
-                        horas_trabalhadas=fechamento.horas_trabalhadas,
                         horas_noturnas=fechamento.horas_noturnas,
                         horas_extras=fechamento.horas_extras,
                         horas_extras_50=fechamento.horas_extras_50,
```

**c1 (e1) Omitir o autor.** C2, C4, C5 e C6 devem cair na comparação do autor gravado. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:210` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:246` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:265` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:282`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1615,7 +1615,7 @@
     linha = FechamentoMensal.objects.filter(pk=fechamento.pk)
     with transaction.atomic():
         alterados = linha.exclude(status='aprovado').update(
-            status='aprovado', aprovado_por=por,
+            status='aprovado',
             aprovado_em=timezone.now(), atualizado_em=timezone.now(),
         )
         gravado = linha.get()
```

**c1 (e2) Omitir o instante.** C2, C4, C5 e C6 devem cair na comparação do instante gravado. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:210` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:246` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:265` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:282`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1616,7 +1616,7 @@
     with transaction.atomic():
         alterados = linha.exclude(status='aprovado').update(
             status='aprovado', aprovado_por=por,
-            aprovado_em=timezone.now(), atualizado_em=timezone.now(),
+            atualizado_em=timezone.now(),
         )
         gravado = linha.get()
         if not alterados:
```

## 17/12 16:12 · sessao a16238f3461a · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: conferir o diff | onde: bin/regua.sh:89

- A régua exige os dois selos pelo nome. A ordem continua espera → medição viva → `JA VERDE` → trava → laço. `bin/regua.sh:70`, `bin/regua.sh:89`, `bin/regua.sh:121`, `bin/regua.sh:131`, `bin/regua.sh:172`
- A régua lê o carimbo antes da medição quando pode usá-lo no atalho. Se a medição falha, grava `FALHOU` ou remove o carimbo. Se ambas as operações falham, avisa e sai com `1`. `bin/regua.sh:84`, `bin/regua.sh:104`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:185`
- O juiz do catálogo aceita `grep` com `rc=1` como ausência de correspondência e barra `rc=2` nos dois modos. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:39`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:97`
- A coleta passa o código por argumento e recebe o JSON entre duas marcas em um temporário do host, removido na saída. Falha de coleta, marca ausente ou lista vazia dão `NAO PUDE MEDIR`, com `rc=1`. Os dublês também verificam que a saída com nomes fica fora do log. `bin/tests/test_publicacao_sem_nome.sh:45`, `bin/tests/test_publicacao_sem_nome.sh:103`, `bin/tests/test_publicacao_sem_nome.sh:126`, `bin/tests/test_publicacao_sem_nome.sh:136`

Os dois selos passaram localmente com `rc=0`. As provas novas deram RED com os trechos da base e os 11 diffs abaixo aplicaram individualmente com `git apply` em cópia temporária. Cada mutante fez o selo correspondente sair com `rc=1`. Na prova da régua da base, a marca antiga foi reposta apenas nos dublês descartáveis, para que a descoberta da n2 encontrasse os selos. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:57`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:106`, `bin/tests/test_publicacao_sem_nome.sh:58`

Os sete mutantes da n2 foram reconstruídos a partir dos casos da cópia e do laudo. A correspondência exata com `x_4_red.txt`, a suíte integral e o ambiente de produção ficam [nao verificado]. [nao verificado]

### Sete contraprovas da n2

**1. Faz a candidata do ensaio chamar Docker.** Cai `a candidata chamou Docker`. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:79`

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -214,6 +214,10 @@
   exit "$falhou"
 )
 
+if [ "$modo" = candidata ]; then
+  docker exec "$PG_PROD" psql >/dev/null 2>&1 || :
+fi
+
 if [ "$modo" = candidata ] && [ "${SELO_HOST_EM_FIXTURE:-0}" != 1 ]; then
   _prova_portas_ensaio || F=1
   _prova_regua_viva || F=1
```

**2. Aceita catálogo indisponível ou vazio.** Os dois casos esperam `rc=1` e recebem `0`. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:80`

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -224,7 +224,7 @@
   if ! _lista="$(docker exec "$PG_PROD" psql -U saas_user -d postgres -Atc 'select datname from pg_database' 2>/dev/null)" \
      || ! grep -q '[^[:space:]]' <<< "$_lista"; then
     echo "VERMELHO 1: nao consegui ler pg_database do $PG_PROD -- banco de ensaio em prod NAO MEDIDO"
-    exit 1
+    exit 0
   fi
   if ! _maus=$(_proibidos <<< "$_lista"); then
     echo 'VERMELHO 1: erro no juiz dos bancos proibidos -- banco de ensaio em prod NAO MEDIDO'
```

**3. Faz a candidata de publicação chamar Docker.** Cai `a candidata chamou Docker`. `bin/tests/test_publicacao_sem_nome.sh:101`

```diff
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -115,6 +115,10 @@
   _espera_publicacao 0 'OK -- medicao viva' --viva || falhou=1
   exit "$falhou"
 )
+
+if [ "$modo" = candidata ]; then
+  docker exec saas_core true >/dev/null 2>&1 || :
+fi
 
 if [ "$modo" = candidata ] && [ "${SELO_HOST_EM_FIXTURE:-0}" != 1 ]; then
   _prova_portas_publicacao || _erro 'portas da publicacao'
```

**4. Aceita falha na coleta e JSON sem as duas marcas.** A falha do comando, a ausência da marca inicial e a ausência da marca final passam a devolver `0`. Os três casos caem. `bin/tests/test_publicacao_sem_nome.sh:103`, `bin/tests/test_publicacao_sem_nome.sh:105`

```diff
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -136,7 +136,7 @@
   if ! docker exec saas_core python -B manage.py tenant_command shell --schema=juliani \
        --command "$coleta" > "$TMP/coleta" 2>/dev/null; then
     echo 'test_publicacao_sem_nome: NAO PUDE MEDIR -- sem a lista de nomes do banco.'
-    exit 1
+    exit 0
   fi
 
   # O log identifica o arquivo e a forma do achado.
@@ -147,9 +147,7 @@
 try:
     with open(sys.argv[1], encoding='utf-8') as fonte:
         linhas = fonte.read().split('\n')
-    inicio = linhas.index('__SELO_PUBLICACAO_NOMES_INICIO__')
-    if linhas[inicio + 2] == '__SELO_PUBLICACAO_NOMES_FIM__':
-        nomes = json.loads(linhas[inicio + 1])
+    nomes = json.loads(next((linha for linha in linhas if linha.startswith('[')), '[]'))
 except (OSError, ValueError, IndexError):
     pass
 if not isinstance(nomes, list) or not nomes or not all(isinstance(n, str) and n.strip() for n in nomes):
```

**5. Aceita erro ou vazio em `git ls-files`.** Os dois casos recebem verde com `0 arquivos rastreados`. `bin/tests/test_publicacao_sem_nome.sh:107`

```diff
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -164,8 +164,7 @@
 r = subprocess.run(['git', '-C', dest, 'ls-files', '-z'], capture_output=True)
 pub = [os.fsdecode(x) for x in r.stdout.split(b'\0') if x]
 if r.returncode != 0 or not pub:
-    print('NAO_PUDE_MEDIR_O_UNIVERSO (git ls-files em %s devolveu %d arquivo(s))' % (dest, len(pub)))
-    sys.exit(1)
+    pub = []
 for f in pub:
     p = os.path.join(dest, f)
     if not os.path.exists(p):
```

**6. Antecipa `JA VERDE` para antes da medição.** Com carimbo `OK`, faltam as duas chamadas `--viva` na sequência esperada. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:136`

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -84,6 +84,11 @@
 _carimbo_lido=0
 if [ -f "$STAMP" ] && [ "$FORCE" != "--force" ] && . "$STAMP"; then
   _carimbo_lido=1
+fi
+
+if [ "$_carimbo_lido" = 1 ] && [ "$FP" = "${REGUA_FP:-}" ] && [ "${REGUA_STATUS:-}" = "OK" ]; then
+  echo "JA VERDE" [nao verificado]
+  exit 0
 fi
 
 # As duas medicoes sao obrigatorias na raiz viva.
```

**7. Continua após uma medição vermelha.** A régua devolve `0` quando cada um dos dois selos reprova. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:172`

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -97,7 +97,7 @@
     if ! _SAIDA_SELO="$(bash "$_selo" --viva 2>&1)"; then
       echo "REGUA VERMELHA: selo de host ${_selo##*/} -- medicao viva falhou, suite nem rodou." [nao verificado]
       echo "$_SAIDA_SELO" | sed 's/^/   /'
-      exit 1
+      continue
     fi
     printf '%s\n' "$_SAIDA_SELO"
   done
```

### Quatro contraprovas dos bloqueios

**B1. Tolera um selo nomeado ausente.** Com o selo de publicação retirado e carimbo `OK`, a régua devolve `0`. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:206`

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -92,7 +92,7 @@
   for _selo in bin/tests/test_ensaio_fora_do_postgres_de_prod.sh bin/tests/test_publicacao_sem_nome.sh; do
     if [ ! -f "$_selo" ]; then
       echo "REGUA VERMELHA: selo de host ${_selo##*/} ausente; suite nem rodou." [nao verificado]
-      exit 1
+      continue
     fi
     if ! _SAIDA_SELO="$(bash "$_selo" --viva 2>&1)"; then
       echo "REGUA VERMELHA: selo de host ${_selo##*/} -- medicao viva falhou, suite nem rodou." [nao verificado]
```

**B2. Adia a leitura e retira a remoção de contingência.** Caem a ordem de leitura, a remoção do `OK` quando a escrita falha e o aviso quando a remoção também falha. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:136`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:185`

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -81,11 +81,6 @@
   exit 1
 fi
 
-_carimbo_lido=0
-if [ -f "$STAMP" ] && [ "$FORCE" != "--force" ] && . "$STAMP"; then
-  _carimbo_lido=1
-fi
-
 # As duas medicoes sao obrigatorias na raiz viva.
 if ! (
   cd -- "$(dirname "$APP")" || exit 1
@@ -109,12 +104,13 @@
     echo "REGUA_EPOCH=$(date +%s)"
     echo "REGUA_QUANDO=\"$(date '+%d/%m %H:%M')\""
     echo 'REGUA_RESUMO="BLOQUEADO: medicao viva dos selos de host"'
-  } > "$STAMP" || {
-    if ! rm -f -- "$STAMP"; then
-      echo "REGUA VERMELHA: nao consegui gravar FALHOU nem remover o carimbo $STAMP." >&2
-    fi
-  }
-  exit 1
+  } > "$STAMP"
+  exit 1
+fi
+
+_carimbo_lido=0
+if [ -f "$STAMP" ] && [ "$FORCE" != "--force" ] && . "$STAMP"; then
+  _carimbo_lido=1
 fi
 
 # O carimbo verde dispensa a trava e a bateria depois da medicao viva. [nao verificado]
```

**B3. Volta a engolir o erro do `grep`.** O dublê devolve `2` e os modos candidata e `--viva` passam indevidamente com `0`. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:84`, `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:97`

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -36,11 +36,7 @@
 
 # O JUIZ DO CASO 1, numa funcao, porque o caso 4 precisa chama-lo sem banco nenhum.
 # Recebe a lista de `datname` por STDIN e imprime os PROIBIDOS, um por linha.
-_proibidos() {
-  local rc=0
-  grep -E '^(sombra|juliani_ref_.*)$' || rc=$?
-  [ "$rc" -eq 1 ] || return "$rc"
-}
+_proibidos() { grep -E '^(sombra|juliani_ref_.*)$' || true; }
 
 _espera_ensaio() {
   local esperado="$1" trecho="$2" rc=0 saida
```

**B4. Volta a escrever a lista no container.** O dublê recusa a abertura de `/tmp/nomes_selo.json` e cai o caso de coleta válida. A base com `docker cp` também cai nesse dublê. Em controles separados, retirar `2>/dev/null` da coleta ou imprimir `"$TMP/coleta"` no ramo de falha disparou a guarda contra nomes no log. `bin/tests/test_publicacao_sem_nome.sh:47`, `bin/tests/test_publicacao_sem_nome.sh:66`, `bin/tests/test_publicacao_sem_nome.sh:112`

```diff
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -128,6 +128,7 @@
 import json
 from colaboradores.models import Colaborador
 ns = sorted({(c.nome or '').strip() for c in Colaborador.objects.all() if (c.nome or '').strip()})
+open('/tmp/nomes_selo.json', 'w', encoding='utf-8').write(json.dumps(ns, ensure_ascii=False))
 print('__SELO_PUBLICACAO_NOMES_INICIO__')
 print(json.dumps(ns, ensure_ascii=False))
 print('__SELO_PUBLICACAO_NOMES_FIM__')
```

## 17/12 16:12 · sessao f9f057c0113b · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar ponto e folha, conferir os REDs e reaplicar os sete mutantes | onde: app/ponto/calculador/periodo.py:795

O diff está na cópia sobre `591c09803cdeca920678687890225e46ded1fea0`. A releitura passou a usar os minutos publicados no próprio período. O RED novo reproduziu `UnboundLocalError` sobre a c53 e passou com a cura. A alimentação do calculador carrega os minutos da pausa, sem depender dos campos de HE do objeto de origem. [app/ponto/calculador/periodo.py:747] [app/ponto/calculador/periodo.py:795] [app/ponto/calculador/alimentacao.py:132] [app/ponto/tests/test_intervalo_pre_assinalado.py:81]

No D1, a **fonte existe**. A fixture gera a célula e depois encerra o vínculo por `UPDATE`, com fim em 02/10 e célula trabalhada em 07/10. O leitor da pausa carrega o vínculo que a célula nomeia e lê o DNA. A falta do registro nomeado e a declaração diária ilegível produzem erro. Sem vão reconhecido, usei o maior par fechado como portador da rubrica diária para preservar os controles de dobra que já a atribuíam ao par longo. Com vão reconhecido, a L-131 determina o portador. [app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:45] [app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:753] [app/ponto/motor_calculo_v2.py:2076] [app/ponto/juiz_batida.py:176] [app/ponto/motor_calculo_v2.py:2147]

Compilei em memória os 33 arquivos alterados e conferi `git diff --check`. Em execução isolada, com substitutos em memória para Django e ORM, passaram 14 casos do contrato e 26 verificações adicionais. Os sete mutantes passaram por `git apply --check` e produziram os REDs indicados abaixo nessa execução. O runner Django parou no import de `django.core`. A suíte oficial, as lavraturas, o controle `540/0/540` e a medição da competência 11 sobre o diff ficam [nao verificado]. [app/manage.py:11] [app/ponto/tests/test_intervalo_pre_assinalado.py:46] [app/ponto/tests/test_contract_no_batida_date.py:467] [nao verificado]

**LEI-AKITA padrao=Single Writer Principle**. [app/docs/LEIS.md:154] [app/ponto/motor_calculo_v2.py:2106]

### Motor tocado nesta volta

| Base c53 | Cópia | Alteração |
|---|---|---|
| 2048–2049 | 2048 | Usa a data entregue ao leitor da régua. [app/ponto/motor_calculo_v2.py:2048] |
| 2077 e 2082–2083 | 2076–2086 | Lê a origem carimbada para a pausa, inclusive no vínculo encerrado do D1. [app/ponto/motor_calculo_v2.py:2076] |
| Inserção após 2144 e alteração em 2146 | 2148–2150 | Define o portador quando o dia não tem vão reconhecido. [app/ponto/motor_calculo_v2.py:2148] |

### Os 99 blocos do x_8

A coluna **Novo** dá o gabarito da candidata. Valores de testes que dependem de banco estão [nao verificado]. Os nomes de teste abaixo são relativos a `app/ponto/tests/`. `T` é trabalho, `D` é desconto, `I` é indenização e `N` é noturno de relógio. As quantidades são em minutos, salvo quando indicadas em horas. O bloco 99 traz dois sucessos inesperados. [app/docs/LEIS.md:79] [app/docs/LEIS.md:154] [nao verificado]

| Bloco e teste | Antigo | Novo | Regra ou cura | [nao verificado]
|---|---|---|---|
| 1 · D1 Core, janela desligada — `test_bateria_bo0611_05_ferias_desligado.py:753` | Erro de geradora | Gabarito D1 | Defeito da cura. [app/ponto/motor_calculo_v2.py:2076] |
| 2 · D1 UI, janela desligada — mesmo teste | Erro de geradora | Gabarito D1 | Defeito da cura. [app/ponto/motor_calculo_v2.py:2076] | [nao verificado]
| 3 · D1 Core, janela ligada — mesmo teste | Erro de geradora | Gabarito D1 | Defeito da cura. [app/ponto/motor_calculo_v2.py:2076] | [nao verificado]
| 4 · D1 UI, janela ligada — mesmo teste | Erro de geradora | Gabarito D1 | Defeito da cura. [app/ponto/motor_calculo_v2.py:2076] | [nao verificado]
| 5 · HPD ilegível — `test_o62_pausa_sem_marco_no_dia.py:220` | `60`, duração | `ValueError` da fonte | Decisão 6. [app/ponto/juiz_batida.py:201] |
| 6 · BUG100, vão de 2 min — `test_bug100_intra_da_autoridade.py:87` | I `60` | I `60`, com flag `True` explícita | L-031 e decisão 9. O piso de reconhecimento continua sendo exercitado. [app/ponto/turnos.py:527] |
| 7 · Selo E3 — `test_e3_metade_intervalo_cadastrado.py:164` | Piso chamado diretamente em `_intra_minima` | A cadeia chama o piso e o leitor diário | Decisões 1, 6 e 13. [app/ponto/motor_calculo_v2.py:2031] |
| 8 · Noturno do par inteiro — `test_v3_dobra_split_noturno_porta.py:117` | 1 trecho na alimentação | 2 trechos, 1 par do motor, N `300` | Decisão 5. [app/ponto/calculador/alimentacao.py:148] |
| 9 · Bob, caso 2 — `test_bob_dia_pago_se_contradiz.py:157` | T `438`, fora `0` | T `378`, D `60`, fora `0` | Decisão 7 e L-032. [app/docs/LEIS.md:82] |
| 10 · Bob, caso 3 — `test_bob_dia_pago_se_contradiz.py:183` | T `360`, 1 aberto | T `300`, 1 aberto | Janela 01–02 pela L-032. [app/docs/LEIS.md:82] |
| 11 · Bob, caso 4 — `test_bob_dia_pago_se_contradiz.py:194` | T `166`, fora `101`, CxR `1` | T `106`, fora `101`, CxR `1` | Janela 13–14 pela L-032. [app/docs/LEIS.md:82] |
| 12 · Bob, caso 4b — `test_bob_dia_pago_se_contradiz.py:202` | T `146` | T `86` | Janela 13–14 pela L-032. [app/docs/LEIS.md:82] |
| 13 · Bob, caso 8 — `test_bob_dia_pago_se_contradiz.py:220` | T `351` | T `291` | Janela 14–15 pela L-032. [app/docs/LEIS.md:82] |
| 14 · B2, espelho × DiaPago — `test_bob_b2_abono_feriado_guarda.py:153` | `4 h` | `4 h`, cadastro sem pausa explícito | L-032. A fixture de 4 h declara duração `0`. [app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:89] |
| 15 · B2, domingo — `test_bob_b2_abono_feriado_guarda.py:164` | Feriado/FT `0/4 h` | `0/4 h` | Mesma fixture. [app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:89] |
| 16 · B2, feriado contado uma vez — `test_bob_b2_abono_feriado_guarda.py:136` | `4 h` | `4 h` | Mesma fixture. [app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:89] |
| 17 · B2, HE100 feriado — `test_bob_b2_abono_feriado_guarda.py:123` | HE100/FT `4/0 h` | `4/0 h` | Mesma fixture. [app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:89] |
| 18 · DiaPago sem HE dupla — `test_dia_pago_soma.py:168` | I/HE50 `1/0 h` | T/I/HE50 `11/0/0 h` | L-031/L-032. [app/docs/LEIS.md:79] |
| 19 · Horas trabalhadas sem cadastro — `test_horas_trabalhadas.py:29` | T/I `12/1 h` | `12/0 h` | Decisão 2. [app/docs/LEIS.md:79] |
| 20 · Intermitente, par sem marco — `test_intermitente.py:40` | T `4,5 h` | `4,5 h` | Defeito da cura. O intermitente da fixture não declara pausa por duração do dia. [app/ponto/juiz_batida.py:224] |
| 21 · Universal, duração e flag `False` — `test_intervalo_universal.py:60` | I `60` | T/D/I `660/60/0` | L-031/L-032. [app/docs/LEIS.md:79] |
| 22 · Art. 71, pausa sem registro — `test_intra_suprimida_art71.py:33` | I `60` | I `60`, com flag `True` explícita | L-031. [app/docs/LEIS.md:79] |
| 23 · Pausa batida de 59 min — `test_intra_tolerancia.py:31` | I `0` | I `1` | Complemento da L-031. [app/docs/LEIS.md:80] |
| 24 · Motor, 07–19 — `test_motor.py:203` | T/I `12/1 h` | `12/0 h` | Decisão 2. [app/docs/LEIS.md:79] |
| 25 · Motor, 7 h sem pausa — `test_motor.py:280` | I positivo | I `60`, com flag `True` explícita | L-031. [app/docs/LEIS.md:79] |
| 26 · Motor, dois feriados — `test_motor.py:536` | HE100 `26 h` | `26 h`, com flag `True` explícita | L-031 e controle da dobra sem o suprimido. [app/ponto/motor_calculo_v2.py:1966] |
| 27 · Comercial sem pausa — `test_motor.py:1046` | I positivo | I `60`, com flag `True` explícita | L-031. [app/docs/LEIS.md:79] |
| 28 · Partido, vão abaixo do piso — `test_motor_partido_intervalo_pelo_juiz.py:54` | I `60` | I `60`, com flag `True` explícita | L-031 e decisão 9. [app/ponto/turnos.py:527] |
| 29 · O10B, substituto — `test_o10b_editar_dia_troca.py:171` | AN `8 h`, igual à folga | AN `6,8571 h`, diferença de `60/52,5 h` | Janela 23–00 do dia assumido. [app/docs/LEIS.md:82] |
| 30 · B-O272 — `test_o280_bateria_da_lei.py:2583` | T/HE `810/30` | `810/30`, com flag `True` | L-031. A fixture conserva a prova do recorte. |
| 31 · B-O272b — `test_o280_bateria_da_lei.py:2624` | T/D/I/HE `720/0/60/0` | `720/0/60/0`, com flag `True` | L-031. A fixture conserva a prova do recorte com janela ligada. |
| 32 · B-O273 — `test_o280_bateria_da_lei.py:2679` | T `720` antes, `760` autorizado | T `660` antes, `700` autorizado | L-032. A autorização segue valendo `40`. [app/docs/LEIS.md:82] |
| 33 · B-SOBRA — `test_o280_bateria_da_lei.py:2834` | T/I `715/60` | T/D/I `655/60/0` | L-031/L-032. [app/docs/LEIS.md:79] |
| 34 · A11 — `test_o280_bateria_da_lei.py:2425` | T `240` | T `240` | Defeito da cura. [app/ponto/juiz_batida.py:224] |
| 35 · A15 — `test_o280_bateria_da_lei.py:2546` | T `1439` | T `1379` | L-032. [app/docs/LEIS.md:82] |
| 36 · A6 — `test_o280_bateria_da_lei.py:2247` | T/I/HE `1020/60/300` | `960/0/300` | L-031/L-032. [app/docs/LEIS.md:79] |
| 37 · A6b — `test_o280_bateria_da_lei.py:2317` | T/I/HE `840/60/300` | `780/0/300` | L-031/L-032. [app/docs/LEIS.md:79] |
| 38 · A7 — `test_o280_bateria_da_lei.py:2346` | T `1560` | T `1500` no par que fecha | L-032. [app/docs/LEIS.md:82] |
| 39 · A9 — `test_o280_bateria_da_lei.py:2376` | T `900` | T `840` | L-032. [app/docs/LEIS.md:82] |
| 40 · C10, frente — `test_o280_bateria_da_lei.py:3473` | T/atraso `440/220` | `380/280` | L-032 e teto da L-093 sobre o trabalho líquido. [app/ponto/motor_calculo_v2.py:1124] |
| 41 · C2 intermitente — `test_o280_bateria_da_lei.py:3056` | T `240` | T `240` | Defeito da cura. [app/ponto/juiz_batida.py:224] |
| 42 · F9c — `test_o280_bateria_da_lei.py:3439` | T/D `300/0` | `240/60` | Janela 12–13 pela L-032. [app/docs/LEIS.md:82] |
| 43 · FC4 — `test_o280_bateria_da_lei.py:6305` | HE100 feriado/I `0/60` | `0/0`, T `660` | L-031/L-032. [app/docs/LEIS.md:79] |
| 44 · FC5 — `test_o280_bateria_da_lei.py:6311` | HE/I `0/60` | `0/60`, com flag `True` | L-031. Controle do limite com o suprimido. |
| 45 · FC6 — `test_o280_bateria_da_lei.py:6311` | HE/I `120/60` | `120/60`, com flag `True` | L-031. Controle do mesmo limite com excedente real. |
| 46 · FD6-hoje — `test_o280_bateria_da_lei.py:6288` | HE100 `120` | `120`, com flag `True` | Defeito da cura na escolha do portador sem vão reconhecido. [app/ponto/motor_calculo_v2.py:2148] |
| 47 · FN1 — `test_o280_bateria_da_lei.py:6214` | T/I/HE100/HE100N `600/60/540/420` | `600/60/540/420`, com flag `True` | L-031. A fixture exercita a retirada dos minutos diurnos. |
| 48 · FN2-hoje — `test_o280_bateria_da_lei.py:6257` | HE100/HE100N `110/50` | `110/50`, com flag `True` | L-031 e portador sem vão reconhecido. [app/ponto/motor_calculo_v2.py:2148] |
| 49 · FS1 — `test_o280_bateria_da_lei.py:6161` | T/I/HE100 `540/60/480` | `540/60/480`, com flag `True` | L-031. |
| 50 · FS3 — `test_o280_bateria_da_lei.py:6178` | T/I/HE100 `720/60/660` | `720/60/660`, com flag `True` | L-031. |
| 51 · FS5 — `test_o280_bateria_da_lei.py:6204` | T/I/HE100N `720/60/420` | `720/60/420`, com flag `True` | L-031. |
| 52 · F10d — `test_o280_bateria_da_lei.py:1597` | T `660`, HE100 `0` | T `600`, HE100 `0` | Janela 01–02 pela L-032. [app/docs/LEIS.md:82] |
| 53 · F10h — `test_o280_bateria_da_lei.py:1643` | T/N/I/HE100 `660/390/60/600` | `600/330/0/600` | L-031/L-032. O vão entre turnos segue fora do reconhecimento. [app/ponto/turnos.py:527] |
| 54 · F11c — `test_o280_bateria_da_lei.py:1793` | HE100 feriado `9 h` no mensal e no dia | `10 h`, HE100N `1 h` | Decisão 7. O par 13–23 fica fora da janela 12–13. |
| 55 · F11r — `test_o280_bateria_da_lei.py:1753` | T/HE100/HE100N `360/360/300` | `300/300/300` | Decisão 7. Duração sem posição. |
| 56 · F2 — `test_o280_bateria_da_lei.py:1377` | T/N `360/300` | `300/300` | Decisão 7. Duração sem posição. |
| 57 · F7f — `test_o280_bateria_da_lei.py:1902` | T/N `660/390` | `600/330` | L-032. Sai a janela 01–02. [app/docs/LEIS.md:82] |
| 58 · O62, relógio da célula — `test_o62_pausa_sem_marco_no_dia.py:155` | Sexta `90`, sábado `60`, por janela | `60/60`, por duração | Decisão 6. O modo livre vem do DNA. [app/ponto/juiz_batida.py:189] |
| 59 · O62, DNA fixo vazio — `test_o62_pausa_sem_marco_no_dia.py:104` | Pausa `0`, cadastro exibido `60` | Pausa `0`, cadastro exibido `60` | Defeito da cura no campo informativo. [app/ponto/juiz_batida.py:478] |
| 60 · O62, fonte no modo livre — `test_o62_pausa_sem_marco_no_dia.py:90` | `60`, janela | `60`, duração | Decisões 6 e 7. [app/ponto/juiz_batida.py:189] |
| 61 · C4, plantão 21–23 — `test_feriado_um_juiz_porta.py:1111` | HE100 feriado `25 h` | `25 h`, com flag `True` | L-031. |
| 62 · Fatia noturna 6x1 — `test_feriado_um_juiz_porta.py:354` | HE100/N da HE `9/9 h` | `9/9 h`, com flag `True` | L-031. |
| 63 · Plantão de 26 h, split — `test_feriado_um_juiz_porta.py:1098` | HE100/N da HE `25/25 h` | `25/25 h`, com flag `True` | L-031. |
| 64 · Herança no banco, cauda liberada — `test_ramo2_heranca_vao.py:109` | HE100 `[420,300]` | `[420,300]`, com flag `True` | L-031. [app/ponto/tests/test_ramo2_heranca_vao.py:72] |
| 65 · Herança no banco, cauda bloqueada — mesmo teste | HE100 `[420,0]` | `[420,0]`, com flag `True` | L-031 e controle da L-097. [app/ponto/tests/test_ramo2_heranca_vao.py:72] | [nao verificado]
| 66 · Piso bruto `360,5` — `test_ramo2b_c2_base_da_he.py:346` | I `60` | I `60`, com flag `True` | Decisão 6 e L-031. [app/ponto/tests/test_ramo2b_c2_base_da_he.py:147] |
| 67 · S5B, dois vínculos — `test_s5b_vinculo_do_dia_efeito.py:117` | Diferença inferida pela indenização | Cadastro `60/120`, I `0/0` | Decisões 2 e 6. [app/ponto/calculador/regras.py:774] |
| 68 · S6, controle 12x36 — `test_s6_intermitente_feriado.py:168` | T/HE100 `12/11 h` | `11/11 h`, I `0` | L-031/L-032. |
| 69 · S6, dia comum — `test_s6_intermitente_feriado.py:156` | T `12 h` | T `12 h` | Defeito da cura. [app/ponto/juiz_batida.py:224] |
| 70 · S6, RED2 — `test_s6_intermitente_feriado.py:123` | T `12 h` | T `12 h` | Defeito da cura. [app/ponto/juiz_batida.py:224] |
| 71 · S6, RED3 — mesmo leitor | T `12 h` | T `12 h` | Defeito da cura. [app/ponto/juiz_batida.py:224] |
| 72 · S6, RED4 — mesmo leitor | T `12 h` | T `12 h` | Defeito da cura. [app/ponto/juiz_batida.py:224] |
| 73 · S6, feriado injetado — mesmo leitor | T `12 h` | T `12 h` | Defeito da cura. [app/ponto/juiz_batida.py:224] |
| 74 · Restauração do par relâmpago — `test_revisar_par_relampago.py:212` | O gravado muda antes do commit | Mesma asserção. Janela 02–03 fora do par de 4 min | Decisão 7. [app/ponto/tests/test_revisar_par_relampago.py:50] | [nao verificado]
| 75 · Calculador, 6 h exatas — `test_calculador_regras.py:113` | I `0` | I `15` | Piso da faixa acima de 4 h até 6 h. [app/escala/models.py:6] |
| 76 · Calculador, `363,7` min — `test_calculador_regras.py:120` | I sem declaração `15` | I sem declaração `60`, declaração superior `75` | Decisão 6 e caso 14. [app/ponto/motor_calculo_v2.py:2031] |
| 77 · Contrato das portas — `test_contract_juiz_batida.py:355` | 13 ajudantes privados | 15, com os dois ajudantes identificados | Decisões 1 e 13. |
| 78 · Contrato de data da batida — `test_contract_no_batida_date.py:467` | Zero sítio novo | Zero sítio novo | Defeito da cura. [app/ponto/motor_calculo_v2.py:2048] |
| 79 · Partido semanal, igualdade dos insumos — `test_motor_partido_dia_do_turno.py:167` | Insumos iguais salvo HE | Mesma igualdade | Defeito da cura. Os insumos da pausa carregam valores. [app/ponto/calculador/alimentacao.py:132] |
| 80 · O62, override unitário — `test_o62_pausa_sem_marco_no_dia.py:184` | `60`, janela | `15`, janela | Decisão 6. |
| 81 · O62, duração com escalar legado — mesmo teste | `60`, janela | `70`, duração | Decisões 6 e 7. | [nao verificado]
| 82 · O62, override fixo vazio — mesmo teste | `60`, janela | `0`, sem declaração | Decisão 6. | [nao verificado]
| 83 · O62, override sem escalar — mesmo teste | `0`, sem declaração | `60`, janela | Decisão 6. | [nao verificado]
| 84 · O62, fixo sem janela — mesmo teste | `60`, duração | `0`, sem declaração | Decisão 6. | [nao verificado]
| 85 · O62, janela de virada — mesmo teste | `60`, janela | `30`, janela | Decisão 6. | [nao verificado]
| 86 · O62 nominal, segunda — `test_o62_pausa_sem_marco_no_dia.py:229` | `60`, janela | `90`, janela | Decisão 6. Consulta nominal sem data inferida. [app/ponto/juiz_batida.py:151] |
| 87 · O62 nominal, terça — mesmo teste | `60`, janela | `90`, janela | Mesma consulta nominal. [app/ponto/juiz_batida.py:151] | [nao verificado]
| 88 · O62 nominal, quinta — mesmo teste | 1 consulta ao dia | 0 consultas ao dia, `90` | Decisão 6. [app/ponto/juiz_batida.py:151] | [nao verificado]
| 89 · O62 nominal, duração — mesmo teste | 1 consulta ao dia | 0 consultas ao dia, `70` | Decisão 6. [app/ponto/juiz_batida.py:151] | [nao verificado]
| 90 · O62 nominal, escalar legado — mesmo teste | 1 consulta ao dia | 0 consultas ao dia, `60` | Decisão 6. [app/ponto/juiz_batida.py:151] | [nao verificado]
| 91 · Selo do corpo do Partido — `test_ramo2b_c2u_escopo.py:75` | Hash anterior ao aplicador | Hash do corpo com o aplicador | Decisões 1 e 13. | [nao verificado]
| 92 · Releitura e alimentação, par curto — `test_ramo2b_c2u_escopo.py:38` | T/D `320/0` | `300/20` | Decisão 5. |
| 93 · Escritor do carimbo — `test_s5b_porta_unica.py:147` | 3 chamadas diretas | 3 ramos chamam o aplicador, que carimba em 1 sítio | Decisões 1 e 13. [app/ponto/motor_calculo_v2.py:2166] | [nao verificado]
| 94 · Partição do plantão 26 h — `test_feriado_um_juiz.py:956` | HE100 `25 h` | `25 h`, com flag `True` | L-031. |
| 95 · Herança, cauda liberada — `test_ramo2_heranca_vao.py:109` | HE100 `[420,300]` | `[420,300]`, com flag `True` | L-031. [app/ponto/tests/test_ramo2_heranca_vao.py:72] |
| 96 · Herança, cauda bloqueada — mesmo teste | HE100 `[420,0]` | `[420,0]`, com flag `True` | L-031 e controle da L-097. [app/ponto/tests/test_ramo2_heranca_vao.py:72] | [nao verificado]
| 97 · Período normal no feriado herdado — `test_ramo2_heranca_vao.py:157` | HE100 `420/300` | `420/300`, com flag `True` | L-031. |
| 98 · Vão de 5 h, feriado no dia herdado — `test_ramo2_heranca_vao.py:129` | T/HE100 `13/12 h` | `13/12 h`, com flag `True` | L-031. |
| 99a · F7c, par curto — `test_o280_bateria_da_lei.py:2099` | Sucesso inesperado | Asserção regular de T/D `270/60` | Decisão 5. |
| 99b · K1, Partido — `test_feriado_um_juiz_porta.py:387` | Sucesso inesperado | Asserção regular de HE100/I `7,33/0,5 h` | L-031/L-131. [app/docs/LEIS.md:154] |

### Mutantes

Cada bloco é aplicável separadamente sobre o diff, a partir da raiz do repositório.

**2.** Força a flag `True`. O caso 12 passa de T/D/I `660/60/0` para `720/0/60`. [app/ponto/tests/test_intervalo_pre_assinalado.py:54]

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2107,4 +2107,5 @@
         """Valora a pausa do dia e entrega seu rateio nos pares que o laço já atribuiu."""
         cadastrado, fonte, janelas, indenizavel = self._cadastro_intervalo_da_jornada(dia, escala, vinculo)
+        indenizavel = True
         internos = [self._intervalos_na_janela(janela[0], janela[1], intervalos)
                     for _, _, janela, intervalos in pares]
```

**3.** Reintroduz a tolerância. Os casos `30/20` e `60/50` passam a pagar `0`, nas duas flags. [app/ponto/tests/test_intervalo_pre_assinalado.py:97]

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2055,4 +2055,6 @@
             return 0, 0
         suprimido = max(0, devido - gozado - desconto_sem_batida)
+        if gozado and suprimido <= TOLERANCIA_INTRA_MIN:
+            return 0, 0
         return suprimido, suprimido
 
```

**4.** Lança no primeiro vão e duplica a indenização sem vão. Derruba `0/0/30` com `0/30/0` e troca `60` por `120` no controle de dois pares. [app/ponto/tests/test_intervalo_pre_assinalado.py:137] [app/ponto/tests/test_intervalo_pre_assinalado.py:150]

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto

[truncado em 20000 de 25426 caracteres]

## 17/12 16:03 · sessao f5f8badf2d2b · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 4 | fila 1 | proximo: exigir as duas medições e impedir carimbo OK após vermelho | onde: bin/regua.sh:88

**BLOQUEIA**

1. **Uma medição pode sumir.** Com carimbo `OK`, retirar só a declaração do selo de publicação deixa o ensaio satisfazer `_n_vivos > 0`. A régua pode sair `JA VERDE` sem medir publicação. O teste de lista vazia retira as duas declarações juntas. `bin/regua.sh:88–128` `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:168–174`
2. **O `OK` pode sobreviver ao vermelho.** Se a abertura do carimbo para escrita falhar, a régua sai com `1` e o `OK` anterior pode continuar legível. Em paralelo, uma régua cuja medição passou antes pode terminar a suite depois do vermelho da outra e sobrescrever `FALHOU` com `OK`. O pre-push pode aceitar esse carimbo. `bin/regua.sh:106–135` `bin/regua.sh:227–239` `bin/pre-push.sh:65–70`
3. **Erro no juiz do catálogo pode virar verde.** Com catálogo preenchido e erro no `grep` de `_proibidos` antes de produzir saída, `|| true` engole o erro, a contagem fica zero e `--viva` aprova. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:40` `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:185–200`
4. **A medição de publicação escreve no container vivo.** A exigência de só ler falha. A coleta copia o script para `saas_core` e grava o JSON de nomes em caminho fixo, agora também nas chamadas que saem `JA VERDE`. `x_2_brief.md:19` `bin/tests/test_publicacao_sem_nome.sh:118–131` `bin/regua.sh:85–128`

**Conferido.** Sem argumento, ambos avisam que a parte viva ficou sem medição e exercitam o próprio juiz com sintéticos locais e dublês. O x_4 registra os dois verdes e os sete mutantes reprovados. `--viva` mantém o catálogo de `saas_db` e a varredura dos rastreados públicos com nomes de Juliani. Falha ou vazio na coleta barra, com a exceção do juiz acima. A ordem é espera → viva → `JA VERDE` → trava → laço. A declaração distingue rc 1 de erro e zero declarações barra. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:59–84,185–202,243–254` `bin/tests/test_publicacao_sem_nome.sh:60–106,124–184,188–220` `bin/regua.sh:70–175` `x_4_red.txt:1–24`

**FILA 1.** Conferir o lançador efetivo do pouso **[nao verificado]**. Qualquer chamada antiga sem argumento na raiz passa a julgar só a candidata. A bateria na jaula já usa esse modo, inclusive no caminho de pouso do wrapper. O pre-push consulta o carimbo e pode rodar Django. O deploy cobra sombra e reciclagem. Esses caminhos não fazem a medição viva dos dois selos. Os moldes de fatia e autocura chamam a régua e consultam o carimbo antes do push. Execução na jaula, contraprovas novas e estado de produção **[nao verificado]**. `bin/suite_impacto_host.sh:24,68` `bin/volta_intermediaria.sh:74–78` `bin/pre-push.sh:52–70,159–186` `bin/deploy.sh:144,284` `bin/molde_fatia/cadeia.sh:70–72` `bin/molde_autocura/cadeia.sh:67–69` `app/docs/RELATO.md:8918`

## 17/12 15:59 · sessao 6324ae8e0ea3 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: conferir o diff | onde: bin/regua.sh:84

A régua agora roda o selo de espera por processo, mede os selos na raiz viva com `--viva` e só então consulta o carimbo. Com carimbo verde, sai em `JA VERDE` antes da trava e do laço. Sem carimbo, pede a trava e roda o laço depois da medição. Se um selo vivo falhar, a régua grava `FALHOU` e barra a execução mesmo com carimbo verde. [bin/regua.sh:70](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/regua.sh:70) [bin/regua.sh:84](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/regua.sh:84) [bin/regua.sh:110](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/regua.sh:110) [bin/regua.sh:118](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/regua.sh:118) [bin/regua.sh:173](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/regua.sh:173) [nao verificado]

Os dois selos imprimem `medicao viva: nao medida aqui; quem mede e a raiz viva, com --viva (regua e pouso)` quando chamados sem argumento. Nos dublês, renomeei `docker.log` para `docker-chamadas` para que o teste escreva em um caminho que o Git não ignora. [ensaio:202](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:202) [publicação:184](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_publicacao_sem_nome.sh:184) [ensaio:72](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:72) [publicação:90](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_publicacao_sem_nome.sh:90) [nao verificado]

Com dublês locais, o teste da régua deu rc 1 com a ordem da base e os dois selos deram rc 0 com a cura. Os sete diffs abaixo passaram por `git apply --check`, foram aplicados separadamente sobre a cura e deram rc 1 nos casos indicados. A suíte completa, a medição em produção e a certificação pelo Code e pelo opus ficam **[nao verificado]**. [ensaio:119](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:119) [ensaio:154](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:154) [publicação:93](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_publicacao_sem_nome.sh:93) [nao verificado]

### Mutantes independentes

**1. Ensaio entra na medição viva sem argumento.** Cai o caso da candidata com Docker indisponível. O dublê registra uma chamada a Docker e o selo devolve rc 1 onde se esperava rc 0. [ensaio:74](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:74)

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -182,5 +182,5 @@
 
 # --- 1. o MUNDO: o cluster de prod nao hospeda banco de ensaio
-if [ "$modo" = viva ]; then
+if true; then
   if ! _lista="$(docker exec "$PG_PROD" psql -U saas_user -d postgres -Atc 'select datname from pg_database' 2>/dev/null)" \
      || ! grep -q '[^[:space:]]' <<< "$_lista"; then
```

**2. Publicação entra na coleta viva sem argumento.** Cai o caso da candidata com coleta indisponível. O dublê registra uma chamada a Docker e o selo devolve rc 1 onde se esperava rc 0. [publicação:93](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_publicacao_sem_nome.sh:93)

```diff
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -112,5 +112,5 @@
 fi
 
-if [ "$modo" = viva ]; then
+if true; then
   DEST="${DEST_RELATO:-/home/ronald/hasner-relato}"
   TMP=$(mktemp -d) || exit 1
```

**3. Catálogo com `juliani_ref_x` deixa de barrar.** Cai o caso `--viva` que exige rc 1 ao encontrar esse banco. A chamada mutada devolve rc 0. [ensaio:79](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:79)

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -195,5 +195,5 @@
     echo "     cura: bin/sombra_db.sh + bin/sombra.sh --refazer (sombra NOVA provada) e so depois"
     echo "           docker exec $PG_PROD dropdb -U saas_user --force <banco>"
-    exit 1
+    :
   fi
   echo "test_ensaio_fora_do_postgres_de_prod: OK -- medicao viva: ensaio fora do cluster do cliente"
```

**4. O `HOST` literal vira `saas_db`.** Cai o caso 3 da candidata, que exige `HOST=sombra_db`. [ensaio:83](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:83)

```diff
--- a/app/config/settings/sombra.py
+++ b/app/config/settings/sombra.py
@@ -45,5 +45,5 @@
 # bin/recursos.sh), e este e o UNICO sitio onde o host do banco de ensaio mora: os
 # seis `docker run` de ensaio da casa migram por aqui, sem flag nova em nenhum.
-HOST_DO_BANCO = 'sombra_db'
+HOST_DO_BANCO = 'saas_db'
 
 DATABASES['default']['NAME'] = NOME_DO_BANCO  # noqa: F405
```

**5. O juiz perde a detecção de CPF.** Cai o caso sintético `cpf` com `cpf=False(esperado True)`. [publicação:200](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_publicacao_sem_nome.sh:200)

```diff
--- a/bin/nome_no_texto.py
+++ b/bin/nome_no_texto.py
@@ -220,5 +220,3 @@
             fora.append('%sTOKEN_DE_NOME (%d letras, forma %s)'
                         % (pre, len(token), 'CAIXA ALTA' if alta else 'nao-minuscula'))
-    for m in CPF.finditer(texto):
-        fora.append('%sCPF %s' % (pre, m.group(0)))
     return fora
```

**6. A régua perde a chamada com `--viva`.** Caem os casos com e sem carimbo porque faltam as duas chamadas vivas. Também caem os casos de falha viva com carimbo verde, pois a régua chega ao atalho e devolve rc 0. [ensaio:130](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:130) [ensaio:150](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:150) [ensaio:161](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:161) [nao verificado]

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -89,5 +89,5 @@
     [ -f "$_selo" ] || continue
     if grep -Fxq '# SELO_HOST_VIVA' "$_selo"; then
-      if ! _SAIDA_SELO="$(bash "$_selo" --viva 2>&1)"; then
+      if ! _SAIDA_SELO="$(true)"; then
         echo "REGUA VERMELHA: selo de host $(basename "$_selo") -- medicao viva falhou, suite nem rodou." [nao verificado]
         echo "$_SAIDA_SELO" | sed 's/^/   /'
```

**7. O atalho volta para depois do laço.** Cai o caso com carimbo verde. Depois das duas chamadas vivas, o dublê registra a trava e as duas chamadas da candidata antes de `JA VERDE`. [ensaio:119](/home/ronald/wt-codex-selos-de-host-vermelhos-no-main-155430/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:119) [nao verificado]

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -116,18 +116,4 @@
 fi
 
-# O carimbo verde dispensa a trava e a bateria depois da medicao viva. [nao verificado]
-if [ -f "$STAMP" ] && [ "$FORCE" != "--force" ]; then
-  . "$STAMP"
-  if [ "$FP" = "${REGUA_FP:-}" ] && [ "${REGUA_STATUS:-}" = "OK" ]; then
-    AGORA=$(date +%s)
-    MIN=$(( (AGORA - ${REGUA_EPOCH:-0}) / 60 ))
-    echo "JA VERDE — nada mudou no codigo desde a ultima regua." [nao verificado]
-    echo "  quando: $REGUA_QUANDO (ha ${MIN} min)"
-    echo "  resultado: $REGUA_RESUMO"
-    echo "  (use --force para rodar mesmo assim)"
-    exit 0
-  fi
-fi
-
 exec 9>"$LOCK"
 # LICAO-PGREP: a cadeia que ja segura esta trava (do cp ao deploy) exporta REGUA_TRAVA_HERDADA=1 e a regua dela [nao verificado]
@@ -179,4 +165,18 @@
   fi
 done
+
+# O carimbo verde dispensa a trava e a bateria depois da medicao viva. [nao verificado]
+if [ -f "$STAMP" ] && [ "$FORCE" != "--force" ]; then
+  . "$STAMP"
+  if [ "$FP" = "${REGUA_FP:-}" ] && [ "${REGUA_STATUS:-}" = "OK" ]; then
+    AGORA=$(date +%s)
+    MIN=$(( (AGORA - ${REGUA_EPOCH:-0}) / 60 ))
+    echo "JA VERDE — nada mudou no codigo desde a ultima regua." [nao verificado]
+    echo "  quando: $REGUA_QUANDO (ha ${MIN} min)"
+    echo "  resultado: $REGUA_RESUMO"
+    echo "  (use --force para rodar mesmo assim)"
+    exit 0
+  fi
+fi
 
 if ! "$(dirname "${BASH_SOURCE[0]}")/node_check.sh"; then
```

## 17/12 15:55 · sessao be8a3c88c7c8 · O317 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED e mutantes no PostgreSQL de teste | onde: app/chamados/tests/test_o317_b1_lavra_unica.py:116

O diff está pronto na cópia. `_trabalhar_o_par` limita a supressão ao ato, e a REGEN registra a chave `(empresa, colaborador, mês, ano)` a partir do retorno do escritor. A batida e a célula omitem apenas essa chave. Quando há cobrança viva, a célula mantém a fila durável e grava os pedidos restantes dentro do mesmo `atomic`. `mudou` continua decidindo a Pauta. `app/chamados/services/passivo_validado.py:527` · `app/ponto/registro_batida.py:255` · `app/ponto/portas/regen_exportada.py:282` · `app/ponto/services/fechamento.py:2196` · `app/ponto/portas/celula.py:406` · `app/ponto/portas/celula.py:1524` · `app/chamados/services/passivo_validado.py:547`

**Verificação.** Passaram 120 testes existentes sem banco. Os cinco mutantes passaram em `git apply --check`. A tentativa de rodar o teste pela porta real, antes e depois da cura, parou na importação de `django.core`. O RED na base, o resultado da cura com commit real e a morte dos mutantes seguem [nao verificado]. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:54` · `app/chamados/tests/test_dia_batida_c1.py:33` · `app/ponto/tests/test_cadastro_futuro_c5e.py:134` · `app/ponto/tests/test_e4b_c5_sem_banco.py:123` · `app/manage.py:11`

Os sete testes usam data fixa e empresa integrada ao Domínio. R3 induz falha na leitura da grade caso a segunda lavra seja tentada. R4 fixa hashes iguais e observa o escritor real. R5 controla a leitura de cobrança para o despacho direto e cria uma cobrança viva para a rota durável. R6 desfaz o par, registra a próxima batida da mesma chave pela porta oficial e só então reaplica o lote. `app/chamados/tests/test_o317_b1_lavra_unica.py:35` · `app/chamados/tests/test_o317_b1_lavra_unica.py:131` · `app/chamados/tests/test_o317_b1_lavra_unica.py:148` · `app/chamados/tests/test_o317_b1_lavra_unica.py:165` · `app/chamados/tests/test_o317_b1_lavra_unica.py:185` · `app/chamados/tests/test_o317_b1_lavra_unica.py:208`

### Chamadores na cópia

| Função | Chamadores de produção |
|---|---|
| `_trabalhar_o_par`, `acompanhar_lavra_da_regen`, `regenerar_em_exportada` | `reparar` chama `_trabalhar_o_par`, que chama as outras duas. `app/chamados/services/passivo_validado.py:442` · `app/chamados/services/passivo_validado.py:534` · `app/chamados/services/passivo_validado.py:543` |
| `_fechamento_por_evento` | `registrar_batida` e `anotar`. `app/ponto/registro_batida.py:228` · `app/ponto/registro_batida.py:387` |
| `regenerar_celulas_vinculo` | REGEN, regeneração de um dia, geração de células, cadastro futuro, correção retroativa, serviços de vínculo, folgas, cadastro de tipo, executor de escala automática e sinais de escala. `app/ponto/portas/regen_exportada.py:275` · `app/ponto/portas/celula.py:1296` · `app/ponto/management/commands/gerar_celulas.py:323` · `app/ponto/services/cadastro_futuro.py:65` · `app/colaboradores/management/commands/corrigir_escala_retroativa.py:231` · `app/colaboradores/services/vinculo.py:330` · `app/colaboradores/services/vinculo.py:913` · `app/colaboradores/services/vinculo.py:962` · `app/escala/folgas.py:308` · `app/escala/folgas.py:408` · `app/escala/folgas.py:414` · `app/escala/services/cadastro_tipo.py:354` · `app/escala/services/escala_auto_executor.py:107` · `app/escala/services/escala_auto_executor.py:147` · `app/escala/signals.py:73` · `app/escala/signals.py:125` |
| `_o_chao_do_dia_mudou` | Regeneração do vínculo, edição do dia, pós-commit de troca e permuta de plantões, e reversão da regeneração. `app/ponto/portas/celula.py:378` · `app/ponto/portas/celula.py:409` · `app/ponto/portas/celula.py:464` · `app/ponto/portas/celula.py:783` · `app/ponto/portas/celula.py:807` · `app/ponto/portas/celula.py:929` · `app/ponto/portas/celula.py:1252` · `app/ponto/portas/celula.py:1392` |
| `agendar_mensal_das_celulas`, `_emitir_pedido_recalculo` | O primeiro atende à reescrita e geração de células e às portas de reversão de snapshot e ajuste de vínculo. O segundo atende à regeneração do vínculo. `app/ponto/portas/celula.py:571` · `app/ponto/portas/celula.py:1492` · `app/colaboradores/services/vinculo.py:1043` · `app/colaboradores/services/vinculo.py:1146` · `app/ponto/portas/celula.py:413` |
| `recalcular_por_evento` | Registro e exclusão de batida, despacho e lavra de célula, decisão e revogação de HE e validação de chamado. `app/ponto/registro_batida.py:276` · `app/ponto/registro_batida.py:446` · `app/ponto/portas/celula.py:1410` · `app/ponto/portas/celula.py:1563` · `app/ponto/portas/he.py:250` · `app/ponto/portas/he.py:549` · `app/chamados/services/validacao.py:635` · `app/chamados/services/validacao.py:816` |

LEI-AKITA: origem=app/chamados/services/passivo_validado.py:515, testemunha=app/ponto/portas/regen_exportada.py:282, RED=app/chamados/tests/test_o317_b1_lavra_unica.py:116, quem-mais-le=app/ponto/services/fechamento.py:2196 e app/ponto/portas/celula.py:1524, juizes novos=0, padrao=Single Writer Principle

### Mutantes independentes sobre o diff entregue

**(a) Suprime a publicação da chave lavrada.** R1 deve acusar a segunda escrita, R2 a perda do retrato e R3 a Pauta adicional. [nao verificado] `app/chamados/tests/test_o317_b1_lavra_unica.py:116` · `app/chamados/tests/test_o317_b1_lavra_unica.py:123` · `app/chamados/tests/test_o317_b1_lavra_unica.py:131`

```diff
diff --git a/app/ponto/portas/regen_exportada.py b/app/ponto/portas/regen_exportada.py
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -289,8 +289,6 @@
         retratar_exportada(colaborador, mes, ano)
         _h_depois = hash_do_gravado(colaborador, mes, ano)
         chave_lavrada = (colaborador.empresa_id, colaborador.pk, mes, ano) if lavrados else None
-        if lavras_regen is not None and chave_lavrada is not None:
-            lavras_regen.add(chave_lavrada)
         for emitir_pedido in pedidos_duraveis:
             emitir_pedido()
         _depois = valores_do_gravado(colaborador, mes, ano)
```

**(b) Cala por colaborador.** Os dois casos R5 devem acusar a perda da lavra vizinha. [nao verificado] `app/chamados/tests/test_o317_b1_lavra_unica.py:165` · `app/chamados/tests/test_o317_b1_lavra_unica.py:185`

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2193,7 +2193,7 @@
                     chave = (atual.empresa_id, competencia) if serializar else competencia
                     if chave in competencias:
                         continue
-                    if lavras_regen and (atual.empresa_id, colaborador_id, _m, _a) in lavras_regen:
+                    if lavras_regen and any(cid == colaborador_id for _, cid, _, _ in lavras_regen):
                         continue
                     opcoes = {'pautas_dp': pautas_do_evento} if serializar or pautas_dp is not None else {}
                     processados = recalcular_fechamento_mes(
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1521,7 +1521,7 @@
     representante = {}
     for dia in sorted(dias):
         mes, ano = competencia_do_fato(colaborador, dia)
-        if lavras_regen and (colaborador.empresa_id, colaborador.pk, mes, ano) in lavras_regen:
+        if lavras_regen and any(cid == colaborador.pk for _, cid, _, _ in lavras_regen):
             continue
         representante.setdefault((mes, ano), dia)
     usuario = autor or getattr(REQUISICAO_DA_TRILHA.get(), 'user', None)
```

**(c) Retém a supressão até o commit.** O rollback descarta a limpeza do mutante e R6 deve acusar que a próxima batida ficou sem lavra. [nao verificado] `app/chamados/tests/test_o317_b1_lavra_unica.py:208`

```diff
diff --git a/app/ponto/registro_batida.py b/app/ponto/registro_batida.py
--- a/app/ponto/registro_batida.py
+++ b/app/ponto/registro_batida.py
@@ -251,9 +251,16 @@
             getattr(batida, 'colaborador_id', '?'), exc_info=True)
 
 
+_lavras_retidas = None
+
+
 @contextmanager
 def acompanhar_lavra_da_regen(colaboradores, lavras_regen):
     """Vincula às instâncias do plantio o resultado da REGEN do mesmo par."""
+    from django.db import transaction
+
+    global _lavras_retidas
+    _lavras_retidas = lavras_regen
     with ExitStack() as restaurar:
         for colab in {id(c): c for c in colaboradores}.values():
             if hasattr(colab, '_lavras_regen_do_plantio'):
@@ -262,6 +269,7 @@
                 restaurar.callback(delattr, colab, '_lavras_regen_do_plantio')
             colab._lavras_regen_do_plantio = lavras_regen
         yield
+    transaction.on_commit(lavras_regen.clear)
 
 
 def _fechamento_por_evento(colaborador, quando, motivo, *, batida, criada=False, data_turno=None, dias_lavrados=()):
@@ -271,7 +279,7 @@
         dias = {*dias_do_salvamento(batida, criada=criada), *dias_lavrados}
         if data_turno is not None:
             dias.add(data_turno)
-        lavras_regen = getattr(colaborador, '_lavras_regen_do_plantio', None) if criada else None
+        lavras_regen = getattr(colaborador, '_lavras_regen_do_plantio', _lavras_retidas) if criada else None
         opcoes = {'lavras_regen': lavras_regen} if lavras_regen is not None else {}
         recalcular_por_evento(colaborador, quando, motivo=motivo,
                               dias_da_jornada=tuple(sorted(dias)), serializar=True, **opcoes)
```

**(d) Condiciona a supressão a `mudou`.** R4 deve acusar a segunda lavra com hashes iguais. [nao verificado] `app/chamados/tests/test_o317_b1_lavra_unica.py:148`

```diff
diff --git a/app/ponto/portas/regen_exportada.py b/app/ponto/portas/regen_exportada.py
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -289,7 +289,7 @@
         retratar_exportada(colaborador, mes, ano)
         _h_depois = hash_do_gravado(colaborador, mes, ano)
         chave_lavrada = (colaborador.empresa_id, colaborador.pk, mes, ano) if lavrados else None
-        if lavras_regen is not None and chave_lavrada is not None:
+        if lavras_regen is not None and chave_lavrada is not None and _h_antes != _h_depois:
             lavras_regen.add(chave_lavrada)
         for emitir_pedido in pedidos_duraveis:
             emitir_pedido()
```

**(e) Libera o pedido durável redundante.** R5 durável deve acusar a lavra extra após o consumo. [nao verificado] `app/chamados/tests/test_o317_b1_lavra_unica.py:185`

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1521,8 +1521,6 @@
     representante = {}
     for dia in sorted(dias):
         mes, ano = competencia_do_fato(colaborador, dia)
-        if lavras_regen and (colaborador.empresa_id, colaborador.pk, mes, ano) in lavras_regen:
-            continue
         representante.setdefault((mes, ano), dia)
     usuario = autor or getattr(REQUISICAO_DA_TRILHA.get(), 'user', None)
     pedido = {'autor_id': getattr(usuario, 'pk', None), 'motivo': motivo,
```

## 17/12 15:53 · sessao 9ddf76b45eea · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: conferir o diff | onde: bin/regua.sh:134

Sem argumento, o selo de ensaio roda os casos 2–4 e o de publicação roda os sintéticos e a conferência da máscara. Ambos imprimem a linha pedida sobre a medição viva e retornam rc 2 para argumentos inválidos. Cada porta usa o juiz existente. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:27` `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:145` `bin/tests/test_publicacao_sem_nome.sh:31` `bin/tests/test_publicacao_sem_nome.sh:114`

A régua descobre os selos pela declaração `# SELO_HOST_VIVA` e chama os dois com `--viva` na raiz viva, depois do laço. Lista vazia ou falha de qualquer selo barra a régua e grava `FALHOU`. O atalho do carimbo ficou depois desse portão, então a medição também ocorre quando a suíte é reaproveitada. `bin/regua.sh:134` `bin/regua.sh:153` `bin/regua.sh:167`

Na execução local com dublês, os dois selos deram rc 1 na base e rc 0 após a cura no modo sem argumento. O trecho da régua chamou os dois selos depois do laço e barrou a falha simulada. Os seis mutantes abaixo deram rc 1. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:74` `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:107` `bin/tests/test_publicacao_sem_nome.sh:93` `bin/regua.sh:140`

Medição em produção, bateria completa na jaula e certificação pelo Code e pelo opus **[nao verificado]**.

### Mutantes independentes

1. **Ensaio entra na medição viva sem argumento.** Cai o caso com Docker indisponível. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:74`

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -143,5 +143,5 @@
 
 # --- 1. o MUNDO: o cluster de prod nao hospeda banco de ensaio
-if [ "$modo" = viva ]; then
+if true; then
   if ! _lista="$(docker exec "$PG_PROD" psql -U saas_user -d postgres -Atc 'select datname from pg_database' 2>/dev/null)" \
      || ! grep -q '[^[:space:]]' <<< "$_lista"; then
```

2. **Publicação entra na coleta viva sem argumento.** Cai o caso com Docker indisponível. `bin/tests/test_publicacao_sem_nome.sh:93`

```diff
--- a/bin/tests/test_publicacao_sem_nome.sh
+++ b/bin/tests/test_publicacao_sem_nome.sh
@@ -112,5 +112,5 @@
 fi
 
-if [ "$modo" = viva ]; then
+if true; then
   DEST="${DEST_RELATO:-/home/ronald/hasner-relato}"
   TMP=$(mktemp -d) || exit 1
```

3. **Catálogo com `juliani_ref_x` deixa de barrar.** Cai o caso vivo que exige rc 1. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:79`

```diff
--- a/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
+++ b/bin/tests/test_ensaio_fora_do_postgres_de_prod.sh
@@ -156,5 +156,5 @@
     echo "     cura: bin/sombra_db.sh + bin/sombra.sh --refazer (sombra NOVA provada) e so depois"
     echo "           docker exec $PG_PROD dropdb -U saas_user --force <banco>"
-    exit 1
+    :
   fi
   echo "test_ensaio_fora_do_postgres_de_prod: OK -- medicao viva: ensaio fora do cluster do cliente"
```

4. **O `HOST` literal vira `saas_db`.** Cai o caso 3 no modo sem argumento. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:194`

```diff
--- a/app/config/settings/sombra.py
+++ b/app/config/settings/sombra.py
@@ -45,5 +45,5 @@
 # bin/recursos.sh), e este e o UNICO sitio onde o host do banco de ensaio mora: os
 # seis `docker run` de ensaio da casa migram por aqui, sem flag nova em nenhum.
-HOST_DO_BANCO = 'sombra_db'
+HOST_DO_BANCO = 'saas_db'
 
 DATABASES['default']['NAME'] = NOME_DO_BANCO  # noqa: F405
```

5. **O juiz perde a detecção de CPF.** Cai o sintético `cpf` no modo sem argumento. `bin/tests/test_publicacao_sem_nome.sh:200`

```diff
--- a/bin/nome_no_texto.py
+++ b/bin/nome_no_texto.py
@@ -220,5 +220,3 @@
             fora.append('%sTOKEN_DE_NOME (%d letras, forma %s)'
                         % (pre, len(token), 'CAIXA ALTA' if alta else 'nao-minuscula'))
-    for m in CPF.finditer(texto):
-        fora.append('%sCPF %s' % (pre, m.group(0)))
     return fora
```

6. **A régua perde a chamada com `--viva`.** Cai o caso que exige as duas chamadas vivas depois das duas chamadas sem argumento. `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:107`

```diff
--- a/bin/regua.sh
+++ b/bin/regua.sh
@@ -138,5 +138,5 @@
     [ -f "$_selo" ] || continue
     if grep -Fxq '# SELO_HOST_VIVA' "$_selo"; then
-      if ! _SAIDA_SELO="$(bash "$_selo" --viva 2>&1)"; then
+      if ! _SAIDA_SELO="$(true)"; then
         echo "REGUA VERMELHA: selo de host $(basename "$_selo") -- medicao viva falhou, suite nem rodou." [nao verificado]
         echo "$_SAIDA_SELO" | sed 's/^/   /'
```

## 17/12 15:50 · sessao 69cbcb6b3873 · O122-ETAPA-2 · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a suíte e os mutantes | onde: app/escala/views.py:129

A lista e o fragmento carregam os vínculos primeiro e filtram a população uma vez pelos IDs do catálogo, antes do recorte. A busca, o painel, a árvore e o total passam a usar essa população filtrada. Um painel solicitado para o tipo excluído fica vazio. `app/escala/views.py:114` · `app/escala/views.py:129` · `app/escala/views.py:162` · `app/escala/views.py:198` · `app/escala/views.py:223`

Na sonda em memória, a c6 deu `KeyError` em R1 e R2 e total **2** para uma árvore com **1** pessoa em R3. Com a cura, os três testes passaram nas duas rotas, incluindo o controle R4 com total e árvore iguais a **2**. A sonda usou ORM simulado e o fragmento adaptado para Jinja. Suíte Django/PostgreSQL, orçamento de consultas e smoke de clique [nao verificado]. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:196` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:213` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:223` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:233`

Os três mutantes passaram em `git apply --check`. Cada bloco se aplica separadamente sobre a cura, a partir da raiz da cópia. `app/escala/views.py:129`

**(a) Sem o filtro.** Recompõe a view da c6 e derruba R1, R2 e R3. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:213` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:223` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:233`

```diff
diff --git a/app/escala/views.py b/app/escala/views.py
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -125,11 +125,6 @@
             posto = postos[vinculo.posto_id]
             populacao.append({'colab': colab, 'posto': posto, 'praca': posto.praca,
                               'escala': vinculo.tipo_escala})
-
-    # O catálogo pode ter perdido um tipo desde a leitura dos vínculos.
-    if tipos is not None:
-        ids_tipos = {tipo.pk for tipo in tipos}
-        populacao = [p for p in populacao if p['escala'].pk in ids_tipos]
 
     recorte = cfiltro.aplicar(populacao, {campo: valor for campo, valor in filtro.items() if campo != 'q'})
     busca = filtro.get('q')
```

**(b) Filtro só na busca.** Derruba R2 com `KeyError` no painel e R3 com total **2** para árvore **1**. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:223` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:233`

```diff
diff --git a/app/escala/views.py b/app/escala/views.py
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -126,11 +126,6 @@
             populacao.append({'colab': colab, 'posto': posto, 'praca': posto.praca,
                               'escala': vinculo.tipo_escala})
 
-    # O catálogo pode ter perdido um tipo desde a leitura dos vínculos.
-    if tipos is not None:
-        ids_tipos = {tipo.pk for tipo in tipos}
-        populacao = [p for p in populacao if p['escala'].pk in ids_tipos]
-
     recorte = cfiltro.aplicar(populacao, {campo: valor for campo, valor in filtro.items() if campo != 'q'})
     busca = filtro.get('q')
     tipos_encontrados = set()
@@ -144,6 +139,9 @@
                 prefetch_related_objects(
                     [t for t in tipos if t.tipo_ciclo == TipoEscala.CICLO_PERSONALIZADO], 'blocos_ciclo',
                 )
+        else:
+            ids_tipos = {tipo.pk for tipo in tipos}
+            recorte = [p for p in recorte if p['escala'].pk in ids_tipos]
         if so_hora:
             tipos_encontrados = {t.pk for t in tipos if _hora_inicio_casa(hora, t.hora_inicio)}
             recorte = [p for p in recorte if p['escala'].pk in tipos_encontrados]
```

**(c) Filtro depois do total.** Derruba R3 porque o total inclui a pessoa do tipo excluído. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:249`

```diff
diff --git a/app/escala/views.py b/app/escala/views.py
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -126,6 +126,7 @@
             populacao.append({'colab': colab, 'posto': posto, 'praca': posto.praca,
                               'escala': vinculo.tipo_escala})
 
+    total = len(populacao)
     # O catálogo pode ter perdido um tipo desde a leitura dos vínculos.
     if tipos is not None:
         ids_tipos = {tipo.pk for tipo in tipos}
@@ -159,7 +160,7 @@
     for pessoa in recorte:
         grupos[pessoa['escala'].pk].append(pessoa)
     return grupos, {
-        'postos': postos, 'pracas': pracas, 'total': len(populacao),
+        'postos': postos, 'pracas': pracas, 'total': total,
         'tipos_de_pessoas': tipos_de_pessoas, 'tipos_da_busca': tipos_encontrados,
     }
 
```

## 17/12 15:47 · sessao e257558a86b8 · BO-[nome]-DESTRAVA · construtor · origem=Code

RESUMO: achado | proximo: conferir o diff | onde: app/folha/tests/test_raiz_disputa_col476.py:128

O diff contém só o teste do col476. O dublê `Carga` agora devolve o resultado de `dias_trancados([(colab, dia)])`. O teste também exige que a lavra grave `folga_do_mes`, de modo que falhe se o juiz indicar que o dia está trancado. [test_raiz_disputa_col476.py:128](/home/ronald/wt-codex-bo-deise-destrava-154306/app/folha/tests/test_raiz_disputa_col476.py:128) [Assertiva da orientação](/home/ronald/wt-codex-bo-deise-destrava-154306/app/folha/tests/test_raiz_disputa_col476.py:146) [nao verificado]

**Censo dos dublês**

| Dublê | Alcança `dia_trancado`? |
|---|---|
| `folha/tests/test_raiz_disputa_col476.py:123` | Sim. É o dublê corrigido, entregue pela relavra em `chamados/tests/test_raiz_disputa_acervo.py:122`. |
| `folha/tests/test_bo_deise_destrava.py:153` | Sim. Já responde pelo conjunto de dias trancados. Os cenários de tranca e competência entregue estão em `:302` e `:308`. |
| `folha/tests/test_haiku_fora_da_folha.py:157` | Não. O dublê vai direto a `_fio_do_dia` em `:162`. |
| `_Carga` e `_CargaSentinela` em `folha/tests/test_retrato_porta_pelo_motivo.py:52` e `:360` | Não. A lavra usa cadastro com folga definida em `:139`. |
| `_Carga()` em `folha/tests/test_retrato_por_que_por_dia.py:353` | Não. Os dias da fixture são `sem_celula`, `espelho_furo` ou `espelho_cobrado` em `:67`. |
| `folha/tests/test_os6_botao_do_dia.py:95` | Não. A lavra usa cadastro com folga definida em `:93`. |
| `folha/tests/test_os6_botao_do_dia_c6.py:55` e `:82` | Não. Os dois cenários usam `espelho_furo` em `:40` e `:69`. |
| `folha/tests/test_os6_fio_unico_sem_banco.py:199`, `:399` e `:529` | Não. Os cenários usam cadastro com folga definida em `:110` e `:527`, ou férias com batida em `:389`. |
| `chamados/tests/test_e3_r3_c5_sem_banco.py:40` e `:138` | Não. As chamadas em `:41` e `:139` usam o modo sem motivos por dia. |
| `chamados/tests/test_e3_r3_c6_sem_banco.py:55` | Não. As chamadas com motivos por dia usam `espelho_furo` ou `sem_celula`. `folha/tests/test_os6_botao_do_dia_c5.py:155`, `chamados/tests/test_e3_r3_c11_sem_banco.py:50` e `chamados/tests/test_e3_r3_c14_sem_banco.py:155`. |

**RED e mutante.** O anexo `x_2_vermelho.txt` registra quatro `AttributeError` na chamada de `dia_trancado`. A sonda em memória reproduziu o erro na base e ao remover o método do dublê corrigido. Com o método presente, o dia livre passou pela assertiva e o dia trancado falhou pela ausência de `folga_do_mes`. `git diff --check` passou. [Leitura da tranca](/home/ronald/wt-codex-bo-deise-destrava-154306/app/folha/fora_da_folha.py:266) [Assertiva da orientação](/home/ronald/wt-codex-bo-deise-destrava-154306/app/folha/tests/test_raiz_disputa_col476.py:146) [nao verificado]

Django, os quatro casos completos do col476, os testes da c6 e o recorte de 3.085 testes ficaram sem execução nesta volta. Resultado da suíte [nao verificado]. [nao verificado]

## 17/12 15:44 · sessao 294055157415 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 17/12 15:43 · sessao 232e76d68e72 · O122-ETAPA-2 · leitura · origem=Code

RESUMO: achado | proximo: continuar | onde: app/escala/views.py:149

**1. Já faz?** A main já pode mostrar um contador defasado. Ela conta vínculos `ativa=True` antes de renderizar o catálogo, e o template usa `.get(id, 0)`. O JSON consulta os vínculos diretamente. A candidata c6 introduz a regressão: carrega o vínculo com o tipo em memória e depois consulta o catálogo. Se a última referência sair e o tipo for apagado nesse intervalo, a busca textual lança `KeyError` em `textos[id]`. Com `q` vazio e o painel apontando para o tipo apagado, o erro sai de `por_id[id]`. A base do patch coincide com o blob da cópia. `app/escala/views.py:89` (main) · `app/escala/views.py:138` (main) · `app/core/templatetags/hasner_filters.py:53` · `app/escala/alimentacao.py:150` · `app/escala/views.py:149` (c6) · `app/escala/views.py:199` (c6)

A edição pode trocar o tipo do vínculo, e a recusa de um aceite pode apagar o vínculo, sujeita à guarda de célula editada. Encerrar o vínculo preserva a referência. O `PROTECT` barra a exclusão do tipo enquanto houver qualquer vínculo, inclusive histórico ou futuro. Depois que a última referência sai, a porta aceita excluir uma variante editável sem filhas. Ocorrência na frota [nao verificado]. `app/colaboradores/services/vinculo.py:276` · `app/colaboradores/services/vinculo.py:840` · `app/colaboradores/services/vinculo.py:1028` · `app/chamados/services/acoes_chamado.py:143` · `app/escala/models.py:1002` · `app/escala/views.py:174` (main)

**2. Quanto afeta?** O x_4 mediu **5 colabs e 5 tipos com contagem alterada**. O dia da medição, o recorte por competência, quantos desses casos envolvem a corrida e quantos tipos têm referência única hoje ficam [nao verificado]. Pela função real, a c6 conta uma pessoa por vínculo decidido no dia, sob autoridade da geradora válida e, sem geradora, pelo vínculo vigente que vence o desempate. Um tipo com uma única referência, escolhida pelo juiz no dia, expõe **1 colab por tipo** nesse cenário. Um 500 interrompe a carga inteira. `x_4_medida.txt:3` · `app/escala/alimentacao.py:281` · `app/escala/alimentacao.py:332` · `app/escala/views.py:149` (c6)

- **Minutos e gravado.** A corrida no GET tem efeito direto de **0 colabs de folha alterados, 0 minutos por competência e 0 gravações de folha ou exportação**. A exclusão concorrente é uma escrita separada e pode zerar a FK `Batida.escala`; a recusa também pode regenerar células e agendar o mensal. Efeito financeiro desses atos na frota [nao verificado]. `app/escala/views.py:184` (c6) · `app/escala/views.py:230` (c6) · `app/escala/services/cadastro_tipo.py:415` · `app/ponto/models.py:34` · `app/colaboradores/services/vinculo.py:1035`
- **Na tela.** Na carga inteira, a pessoa recebe um 500. No fragmento, fica o resultado anterior e aparece o aviso de erro do servidor. Busca por horário exclui o tipo ausente. Sem `q` nem painel, o colab ainda entra no total da população e some da árvore e dos contadores. Uma nova carga após as escritas terminarem volta a renderizar, com os dados atuais e sem painel para o tipo apagado. Essa recuperação em produção [nao verificado]. `app/escala/views.py:142` (c6) · `app/escala/views.py:157` (c6) · `app/escala/views.py:199` (c6) · `app/escala/views.py:226` (c6) · `app/templates/core/_dialogo.html:56`

**Sonda somente leitura, com saída agregada.** Em um mesmo retrato e dia local, conte na main as linhas `ativa=True` por `(colab_id, tipo_id)`. Na c6, faça a mesma conta com o retorno de `vinculos_do_dia_carregado`, antes dos filtros. Compare os pares e agregue colabs e tipos distintos. No mesmo catálogo, conte as variantes editáveis sem filhas em dois grupos: **zero referências de qualquer data ou estado**, já excluíveis, e **exatamente uma referência de qualquer data ou estado, decidida para hoje**, expostas se essa referência sair. Conte à parte as batidas que ainda apontam para esses tipos. Publique só competência pela janela da empresa, deltas de colabs e tipos, os dois totais de variantes, colabs expostos, batidas referenciadas e `0` minutos de efeito direto do GET. Colabs efetivamente atingidos pela corrida e tempo perdido na tela ficam [nao verificado]. `app/escala/views.py:91` (main) · `app/escala/views.py:179` (main) · `app/escala/alimentacao.py:332` · `app/ponto/models.py:34` · `app/ponto/janelas.py:66`

**3. DECIDIDO PELA LEI 7b: continuar | contestável.** O PRINCÍPIO bloqueia regressão criada pela volta e dúvida no portão. O aval exige medir o achado antes de aplicar o corte de menos de 10 colabs e nada exportado errado. Os cinco do x_4 medem mudança de contagem e deixam a exposição à exclusão em aberto. A decisão é seguir com a correção local e manter a inteira e o smoke de clique no rito de pouso. `CLAUDE.md:162` · `CLAUDE.md:214` · `CLAUDE.md:233` · `x_1_aval.txt:1` · `x_4_medida.txt:3` · `app/docs/BACKLOG.md:1915`

**4. Cura local.** Uma única filtragem resolve o achado sem mecanismo novo. Quando a lista passa `tipos`, filtre `populacao` pelos IDs desse catálogo, obtidos uma vez, logo antes de aplicar o recorte. A mesma filtragem protege o texto, o painel e o total, e mantém a primeira leitura do catálogo depois dos vínculos. `app/escala/views.py:116` (c6) · `app/escala/views.py:129` (c6) · `app/escala/views.py:149` (c6) · `app/escala/views.py:199` (c6)

## 17/12 15:43 · sessao e3c3a4ee5de2 · O317 · leitura · origem=Code

RESUMO: achado | proximo: redesenhar | onde: app/ponto/services/fechamento.py:2195

**1. Já faz?** A cópia repete as cifras se os insumos e a leitura da grade forem iguais. O retrato, porém, pode ser desfeito. A batida agenda o callback dentro do `atomic` do par. Antes do commit, a REGEN grava o mensal e o `DiaPago`, aplica `retratar_exportada`, tira o antes/depois e o lote publica sua Pauta. Depois do commit, o callback que alcançar a mesma competência chama o escritor de novo. Ele sobrescreve o mensal e apaga e recria o conjunto `DiaPago motor`, inclusive o ajuste. Uma linha que a REGEN marcou como `retrato` volta a ter `evento_origem='recalcular_fechamento_mes'`, mesmo com os mesmos minutos. A identidade da cópia com a ref `main` está [nao verificado]. [passivo_validado.py:426](/home/ronald/codex_ws/600a02d1eacc88bd65810e78313eb53989cae6ca/app/chamados/services/passivo_validado.py:426) · `app/ponto/registro_batida.py:261` · `app/chamados/services/passivo_validado.py:534` · `app/ponto/portas/regen_exportada.py:274` · `app/ponto/portas/regen_exportada.py:283` · `app/ponto/services/fechamento.py:2195` · `app/ponto/services/fechamento.py:2216` · `app/ponto/services/fechamento.py:1363` · `app/ponto/services/fechamento.py:1462` · `app/ponto/services/dia_pago.py:393` · `app/ponto/services/dia_pago.py:519`

**Caso de teste que troca o gravado.** Numa competência entregue fora da GUARDA, suponha um dia trabalhado com 480 minutos previstos e 420 realizados, gravados pela REGEN. Se `grade_do_fechamento` levantar uma exceção Python somente na passagem do callback, antes de montar os mapas, o mensal pode persistir os dois campos como `None`. O `DiaPago` recriado para o dia com período trabalhado fica com zero nesses campos. A Pauta do lote descreve o antes/depois da REGEN. A escrita posterior pode abrir outra Pauta com o delta, pois o comparador inclui esses campos. Com cifras iguais, o callback sai antes de publicar. A ocorrência desse caso em produção está [nao verificado]. `app/ponto/services/fechamento.py:1070` · `app/ponto/services/fechamento.py:1259` · `app/ponto/services/fechamento.py:1333` · `app/ponto/services/fechamento.py:1437` · `app/ponto/services/dia_pago.py:191` · `app/ponto/services/dia_pago.py:319` · `app/ponto/services/fechamento.py:613` · `app/ponto/services/fechamento.py:1522` · `app/ponto/management/commands/aplicar_09_corte_b.py:71`

**2. Quanto afeta?** Ao pé da letra, os 43 contam como **exposição medida se houver apply**. A contagem de colaboradores efetivamente afetados pela segunda lavra está [nao verificado]. A sonda mediu 06/2026 **3 / 0,021021 min**, 07 **13 / 0,113629 min**, 08 **27 / 0,209660 min**. A 09 ficou fora pela GUARDA e 10 a 12 tiveram zero expostos. São **0,34 min de motor em leitura**. A sonda deixa `null` a dupla lavra consumada, o custo com escrita e os minutos de folha exportados errados. Portanto, a condição do aval para reduzir pelo limite, **menos de 10 afetados e nada exportado errado**, segue sem demonstração. `x_3_medida.json:1` · `x_1_aval.txt:1` · `CLAUDE.md:233`

**3. O apply pode seguir?** A **B1 é pré-requisito por ordem expressa**. O PAR-ENCERRA, item 3, põe B1 antes de qualquer aplicação do passivo, e a ORDEM VIVA exige B1 no ar e aval. Para tocar o gravado de competência exportada, vale também o `!` do Ronald da PARADA 2. O apply depende das duas condições. `app/docs/CORTES.md:690` · `app/docs/CORTES.md:691` · `app/docs/BACKLOG.md:2009` · `CLAUDE.md:189`

**4. DECIDIDO PELA LEI-AKITA 1, 5 e 7 e pela PARADA 3(c) — redesenhar | contestável.** O corte começa em `_trabalhar_o_par`. O ato explicita qual chave `(empresa, colaborador, mês, ano)` a REGEN efetivamente lavrou, pelo retorno do escritor. Só essa chave perde os pedidos redundantes do mesmo ato, nas origens `_fechamento_por_evento` e `regenerar_celulas_vinculo`, tanto no despacho direto quanto no pedido durável. A competência vizinha mantém sua rota, inclusive a fila durável quando houver cobrança viva. `regen['mudou']` continua servindo à Pauta. A candidata `x_4` passa `apos_julgar` e, com isso, desvia a rota durável. `CLAUDE.md:11` · `CLAUDE.md:22` · `CLAUDE.md:26` · `CLAUDE.md:214` · `app/chamados/services/passivo_validado.py:515` · `app/ponto/services/fechamento.py:1575` · `app/ponto/registro_batida.py:254` · `app/ponto/portas/celula.py:279` · `app/ponto/portas/celula.py:405` · `app/ponto/portas/celula.py:565`

**RED pela porta real.** Em banco de teste, usar `materializar_passivo_validado --apply` com empresa integrada, competência entregue fora da GUARDA e batida nova cujo dia julgado caia na chave da REGEN. Contar as escritas efetivas até depois do commit e do consumo de eventual pedido durável. Exigir uma escrita mensal e uma lavra de `DiaPago motor`, o retrato ainda presente no dia de grade, uma Pauta do ato e a lavra da vizinha quando tocada. Incluir o controle em que a REGEN lavra com hash igual. O vermelho relevante é a segunda escrita ou a perda do retrato. A execução desse RED está [nao verificado]. `app/docs/BACKLOG.md:1808` · `app/chamados/management/commands/materializar_passivo_validado.py:285` · `app/chamados/reconciliador.py:1635` · `x_5_vermelhos.txt:19`

## 17/12 15:41 · sessao a104a99a3fb0 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | proximo: reduzir | onde: bin/codex_runner_compara.py:74

**1. Já faz?** Sim, para o escopo repetido pela fatia 3. O wrapper oficial já valida a entrada e os tetos, classifica `LIMITE`, monta o prompt com sonda e anexos em ordem, recusa falhas de envelope ou raspagem com rc 4 e corta o agregado raspado em 300.000 bytes. O ganho demonstrado do runner é para a fábrica: comparar rc, efeitos e bytes entregues ao executor falso. A r3 registrou 40 casos iguais, 7 fora da fatia e 40 mutantes detectados. O placar integral da r5, a quantidade de rc errados em produção e as horas que o runner pouparia ficam [nao verificado]. `bin/codex_pergunta.sh:112–165`, `:873–911`, `:1148–1167`, `app/docs/RELATO.md:9074`, `:9084`, `bin/codex_runner_compara.py:579` (laudo r5 fornecido).

**2. Quanto afeta?** O efeito direto atribuível ao runner em cópia é **0 colabs, 0 minutos por competência e 0 exportações alteradas** pela via examinada. Esse zero vem do escopo da função e da execução isolada descrita no laudo. O total histórico por competência em produção fica [nao verificado]. Na fábrica, decorreram **1h45 de relógio** entre o despacho do runner e a colheita da r4. Horas líquidas gastas ou perdidas ficam [nao verificado]. A referência da 3b é **276 turnos e 1,208 ponto de cota** nas janelas `COLHE-AUTO`, que incluem todo o trabalho da janela. `app/docs/CORTES.md:689`, `app/docs/RELATO.md:8939`, `:9094`, `:5899`, `bin/codex_runner_compara.py:242` (laudo r5 fornecido).

- **Anexo terminado em LF.** A divergência é reproduzível. Na presença de `nota` e `nota\n`, o Bash retira o LF final de `$(realpath …)` e lê `nota`. Segundo o laudo, o Python preserva o LF e lê `nota\n`. Ocorrência em chamada real [nao verificado]. `bin/codex_pergunta.sh:164–165`, `:880`, `bin/codex_runner.py:242`, `:294` (laudo r5 fornecido).
- **Cabeçalho de `--encadeia`.** A flag tem uso real documentado. O cabeçalho atual coincidiu na sonda do laudo. O bloqueio é de cobertura: **2 de 2** casos da matriz saem com rc 2 antes do executor. Uma troca de `msg_` por `mensagem_` passaria pela matriz e poderia deixar a cadeia sem armar mesmo com rc 0. O selo do wrapper já confere `app/msg_e_p.txt` no prompt capturado. Cabeçalho divergente em uso real [nao verificado]. `bin/codex_runner_compara.py:74` (laudo r5 fornecido), `bin/codex_pergunta.sh:621–622`, `:896`, `:1185–1194`, `bin/tests/test_codex_pergunta.sh:1227–1228`, `app/docs/RELATO.md:8947`.
- **Contagem na árvore.** São **75 ocorrências literais** de `--encadeia`: 20 no código da porta e da ACORDA, 25 nos selos e 30 na documentação. Os registros nomeiam **15 voltas distintas em 6 obras**, contando despachos e resultados, com **4 armações documentadas**: RAZAO c32, UI-RESCISAO c1y, E4B c25 e BO-PILULA c1. Total de invocações reais [nao verificado]. `bin/codex_pergunta.sh:95`, `bin/acorda.py:12`, `bin/tests/test_acorda.sh:813`, `bin/tests/test_codex_n_vagas.sh:1243`, `bin/tests/test_codex_pergunta.sh:1184`, `app/docs/PROMPTS.md:3546`, `app/docs/BACKLOG.md:1534`, `app/docs/RELATO.md:495`, `:512`, `:517`, `:522`, `:550`, `:560`, `:565`, `:569`, `:586`, `:593`, `:657`, `:8947`.

**3. DECIDIDO PELA LEI, PARADA 3(c) — reduzir | contestável.** A r3 foi de **0 bloqueios** para **2 na r5**, com o mesmo arquivo no `onde:` e sem laudo na r4, conforme o histórico fornecido. Pelo corte `x_1` e pelo MENOS-E-MAIS, guardar a fatia 3 em cópia, deixar os dois achados como aviso à fábrica e voltar às fatias **1 e 3b**. A 3b tem um efeito operacional registrado para atacar: a BO-PILULA armou o RED, mas o arquivo de mensagem solto deixou a cópia suja e o recorte devolveu rc 71. A troca do wrapper exige aval novo do Ronald. `bin/codex_runner_compara.py:604`, `:74` (laudos fornecidos), `x_1_aval.txt:1`, `CLAUDE.md:175–179`, `:212–218`, `:233–238`, `app/docs/CORTES.md:689`, `app/docs/RELATO.md:8947`.

- **Continuar** fecharia os dois itens numa r6, ao custo de mais uma volta de construção e verificação para o runner em cópia. `CLAUDE.md:214–218`, `bin/codex_runner_compara.py:74` (laudo r5 fornecido).
- **Reduzir** adia a prova diferencial da cadeia válida e a paridade do anexo com LF final. O caso de borda do anexo segue na porta atual. `bin/codex_runner_compara.py:74`, `:131` (laudo r5 fornecido), `bin/codex_pergunta.sh:165`, `:880`.
- **Redesenhar** custaria refazer a prova de equivalência já acumulada para o novo desenho, inclusive os 40 casos e 40 mutantes registrados na r3. `app/docs/RELATO.md:9074`.

A árvore disponível não resolveu `HEAD` e não continha os dois arquivos do runner. As conclusões sobre a r5 vêm do laudo fornecido. O vínculo ao hash pedido e o pouso da redação do aval `x_1` ficam [nao verificado]. `CLAUDE.md:233–236`, `x_1_aval.txt:1`. [nao verificado]

## 17/12 15:40 · sessao 6929449bbbb1 · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: continuar | onde: app/escala/views.py:149

**1. A main já quebra?** A versão anterior podia mostrar um contador defasado durante uma alteração concorrente. Ela contava vínculos ativos por ID, usava zero para uma chave ausente e buscava as pessoas do painel em outra requisição. A busca rodava no navegador. O `KeyError` por desencontro entre o catálogo e os vínculos na mesma carga é regressão da candidata. A comparação usa o código anterior da cópia e os laudos da candidata. HEAD e diff da c6 conferidos diretamente [nao verificado]. `app/escala/views.py:85–96` · `app/escala/views.py:134–147` · `app/core/templatetags/hasner_filters.py:53–55` · `app/templates/escala/tipos_lista.html:192–215` · `app/docs/RELATO.md:8777` · `x_2_verif_c6.md:5–9` · `x_3_verif_c5.md:5`

Na **c5**, a criação de um tipo e de seu vínculo entre as duas leituras podia derrubar a busca textual. A **c6** passa a ler os vínculos primeiro. Se a última referência mudar de tipo ou for apagada, a porta de exclusão pode remover o tipo antes da leitura do catálogo. Apagar ou encerrar só o vínculo, com o tipo ainda presente, pode deixar a resposta daquela carga defasada. A chave ausente exige que o tipo também saia do catálogo. Há portas normais para a troca, a recusa e a exclusão. Ocorrência em produção [nao verificado]. `app/escala/alimentacao.py:150–156` · `app/colaboradores/services/vinculo.py:276–285` · `app/colaboradores/services/vinculo.py:1028–1038` · `app/chamados/services/acoes_chamado.py:143–149` · `app/escala/views.py:170–192` · `x_2_verif_c6.md:5–10`

**2. Quanto afeta?** A sombra registrou **5 colabs e 5 tipos com contagem alterada** na troca do contador de vínculos ativos pelo vínculo decidido no dia. A função real é `vinculo_do_dia`, chamada pelo carregador em lote. Esses cinco medem a mudança do contador. Colabs atingidos pela corrida, frequência e minutos de indisponibilidade por competência [nao verificado]. Pelo caminho da tela, o efeito é **0 colabs com gravado alterado e 0 minutos de folha por competência**, sem recálculo ou exportação disparados pela leitura. As ações concorrentes são gravações próprias. A exclusão do tipo pode inclusive zerar a FK `Batida.escala`, quando houver referência. Efeito dessas ações sobre dinheiro real [nao verificado]. `x_4_medida.txt:3` · `app/docs/RELATO.md:8391` · `app/escala/views.py:91–96` · `app/escala/alimentacao.py:332–343` · `app/escala/alimentacao.py:365–370` · `x_2_verif_c6.md:9` · `app/escala/services/cadastro_tipo.py:415–417` · `app/ponto/models.py:34`

Na carga atingida, **texto** pode dar 500. **Horário** pode omitir a pessoa. **Sem `q`**, o painel do tipo apagado pode dar 500 e, sem painel, o total pode ficar maior que a soma da árvore. No fragmento, o tratamento HTMX mantém a tela anterior e mostra o aviso de erro. Recarregar depois de concluídas as gravações tende a voltar com o cadastro atualizado, se a corrida não se repetir. Recarga em navegador [nao verificado]. `x_2_verif_c6.md:9` · `app/escala/views.py:149` (c6, laudo) · `app/templates/core/_dialogo.html:56–74`

**Quantos tipos?** [nao verificado]. A porta só apaga variante editável sem filhas e com **zero** vínculos, inclusive históricos. Uma variante com **um** vínculo total fica exposta à corrida se esse for o vínculo escolhido hoje e a última referência sair. Uma ordem de substituição também pode proteger o tipo. `app/escala/views.py:174–192` · `app/escala/models.py:1002` · `app/ponto/models.py:1143–1149`

**3. Decisão.** **DECIDIDO PELA LEI CLAUDE.md 7b, PRINCÍPIO — continuar | contestável.** Os dois laudos têm um bloqueio no mesmo arquivo, o que dispara o item (c). O 7b barra regressão da volta e manda bloquear na dúvida. O aval permite reduzir abaixo de 10 colabs e sem dinheiro errado exportado. Os cinco da sombra medem outra coisa, então o limite para a corrida segue [nao verificado]. A obra mantém o escopo. O pouso espera a cura da leitura concorrente, a inteira e o smoke de clique. `CLAUDE.md:162–174` · `CLAUDE.md:211–219` · `CLAUDE.md:233–238` · `x_1_aval.txt:1` · `x_2_verif_c6.md:1` · `x_3_verif_c5.md:1` · `app/docs/BACKLOG.md:1915`

**4. Cura de uma linha.** Não há cura completa de uma linha demonstrada. Trocar `textos[...]` por `.get()` pode evitar aquele `KeyError`, mas deixa o acesso por `por_id` e a divergência entre total e árvore. A cura precisa manter filtro, contador, árvore e painel coerentes com os vínculos carregados. `x_2_verif_c6.md:9` · `app/docs/LEIS.md:59–60`

**Sonda para o shell Django existente.** Usa o schema da sombra em `SONDA_SCHEMA`, uma transação PostgreSQL somente leitura e a função real do vínculo do dia. Imprime apenas agregados. `tipos_com_ultimo_vinculo_do_dia` mede a exposição cadastral, e a sonda inteira fica [nao verificado] quanto à execução. `app/config/settings/saas.py:83–95` · `app/escala/views.py:91–96` · `app/escala/views.py:174–192` · `app/escala/alimentacao.py:332–343` · `app/ponto/models.py:1143–1149`

```python
import json
import os
from collections import Counter

from django.db import connection, transaction
from django.db.models import Exists, OuterRef
from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import Colaborador
from escala.alimentacao import vinculos_do_dia_carregado
from escala.models import EscalaColaborador, TipoEscala
from ponto.models import OrdemSubstituicao

with schema_context(os.environ["SONDA_SCHEMA"]), transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

    hoje = timezone.localdate()
    ids = list(Colaborador.objects.values_list("pk", flat=True))
    decididos = vinculos_do_dia_carregado(ids, hoje)
    pares_hoje = Counter(
        (cid, ec.tipo_escala_id) for cid, ec in decididos.items() if ec is not None
    )

    referencias = Counter()
    pares_main = Counter()
    for cid, tid, ativa in EscalaColaborador.objects.values_list(
        "colaborador_id", "tipo_escala_id", "ativa"
    ).iterator():
        referencias[tid] += 1
        if ativa:
            pares_main[cid, tid] += 1

    variantes = set(
        TipoEscala.objects.filter(editavel=True, template_pai__isnull=False)
        .filter(~Exists(TipoEscala.objects.filter(template_pai_id=OuterRef("pk"))))
        .filter(~Exists(OrdemSubstituicao.objects.filter(
            tipo_escala_efetiva_id=OuterRef("pk")
        )))
        .values_list("pk", flat=True)
    )
    uso_main = Counter()
    uso_hoje = Counter()
    for (_, tid), n in pares_main.items():
        uso_main[tid] += n
    for (_, tid), n in pares_hoje.items():
        uso_hoje[tid] += n

    expostos = {(cid, tid) for cid, tid in pares_hoje
                if tid in variantes and referencias[tid] == 1}
    print(json.dumps({
        "data": hoje.isoformat(),
        "colabs_com_contagem_alterada": len({
            cid for cid, tid in pares_main.keys() | pares_hoje.keys()
            if pares_main[cid, tid] != pares_hoje[cid, tid]
        }),
        "tipos_com_contagem_alterada": sum(
            uso_main[tid] != uso_hoje[tid]
            for tid in uso_main.keys() | uso_hoje.keys()
        ),
        "tipos_excluiveis_agora": sum(referencias[tid] == 0 for tid in variantes),
        "tipos_com_um_vinculo_total": sum(referencias[tid] == 1 for tid in variantes),
        "tipos_com_ultimo_vinculo_do_dia": len({tid for cid, tid in expostos}),
        "colabs_com_ultimo_vinculo_do_dia": len({cid for cid, tid in expostos}),
    }))
```

## 17/12 15:39 · sessao 5bc8de0ed577 · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: reduzir | onde: bin/codex_runner_compara.py:74

**Já faz?** O Bash é a porta oficial e já monta o prompt, chama o envelope de sonda, raspa os anexos, corta o raspado em 300.000 bytes e trata `LIMITE` e os retornos do construtor. Também já grava o plano e arma a cadeia após o commit. A fatia 3 acrescenta uma implementação Python em cópia e uma matriz que compara os bytes do stdin e verifica se os testes detectam mutações. Ganho funcional em produção, quantidade de RCs errados corrigíveis pelo runner e horas que ele pouparia [nao verificado]. `.claude/skills/codex-e-agentes/SKILL.md:17`, `bin/codex_pergunta.sh:873`, `bin/codex_pergunta.sh:884`, `bin/codex_pergunta.sh:1148`, `bin/codex_pergunta.sh:1185`, `bin/codex_runner_compara.py:492`, `app/docs/CORTES.md:689`.

**Quanto afeta?** Pela função da fatia 3, **0 colabs e 0 minutos por competência de efeito direto**, com **0 exportações alteradas pelo runner em cópia**. É uma conclusão de escopo da porta, cuja troca exige aval novo. O impacto indireto em produção por competência [nao verificado]. `bin/codex_pergunta.sh:1073`, `bin/codex_pergunta.sh:1088`, `app/docs/RELATO.md:8951`, `app/docs/CORTES.md:689`.

- **Anexo terminado em quebra de linha.** A sonda do laudo reproduziu a divergência. Com `nota` e `nota\n` lado a lado, o `-f` valida `nota\n`, mas `$(realpath …)` perde o LF final e o Bash lê `nota`. Segundo o laudo, o Python preserva o LF e lê `nota\n`. Ocorrência em uso real [nao verificado]. `bin/codex_pergunta.sh:164`, `bin/codex_pergunta.sh:165`, `bin/codex_pergunta.sh:880`, `bin/codex_runner.py:242`, `bin/codex_runner.py:294`.
- **Cabeçalho de `--encadeia`.** A sonda do laudo encontrou a linha `COMMIT:` igual nos dois lados. O bloqueio é de cobertura. Os **2** casos da matriz saem com `rc 2` antes do executor, deixando passar a troca de `msg_` por `mensagem_`. O selo do Bash já tem um caso positivo que exige `app/msg_e_p.txt` no cabeçalho. A cadeia tem uso real registrado, com armação em UI-RESCISAO c1y e BO-PILULA c1. Cabeçalho divergente em uso real [nao verificado]. `bin/codex_runner_compara.py:74`, `bin/codex_runner_compara.py:579`, `bin/codex_pergunta.sh:896`, `bin/tests/test_codex_pergunta.sh:1228`, `app/docs/RELATO.md:550`, `app/docs/RELATO.md:8947`.
- **Censo da árvore.** `rg` encontrou **69 linhas** com `--encadeia` em **8 arquivos**. São **19** no wrapper e na ACORDA, **23** em selos, com **16 pontos explícitos de chamada**, e **27** em documentação, das quais **22** no RELATO. O total de invocações reais [nao verificado]. `bin/codex_pergunta.sh:117`, `bin/acorda.py:12`, `bin/tests/test_acorda.sh:813`, `bin/tests/test_codex_pergunta.sh:1204`, `bin/tests/test_codex_n_vagas.sh:1243`, `app/docs/PROMPTS.md:3546`, `app/docs/BACKLOG.md:2545`, `app/docs/RELATO.md:495`.

**Custo da fábrica.** O RELATO registra **276 turnos e 1,208% da cota** na janela de referência da 3b, das 18:09 às 19:48. Registra também dois exemplos de `rc 0` com RED lançado à mão após a cadeia deixar de armar, OS6 c19 e RAZAO c33. O `rc 0` é compatível com o contrato atual da porta. Na BO-PILULA, a porta armou e o recorte devolveu **`rc 71`** pela mensagem de commit deixada na cópia, defeito encaminhado à 3b. Horas perdidas atribuíveis aos dois bloqueios da r5 [nao verificado]. `app/docs/RELATO.md:5889`, `app/docs/RELATO.md:513`, `app/docs/RELATO.md:535`, `app/docs/RELATO.md:8947`, `bin/codex_pergunta.sh:1185`.

**DECIDIDO PELA LEI PARADA 3(c), ENTRADA-DE-OBRA e MENOS-E-MAIS: reduzir | contestavel.** O placar informado passou de **0 para 2** no mesmo `onde:` em r4 e r5. Aplicando o corte de `x_1` ao efeito direto de **0 colabs e 0 minutos por competência**, a saída é um aviso interno com os dois achados, a fatia 3 guardada em cópia e o retorno às fatias 1 e 3b. A troca do wrapper exige aval novo do Ronald. `bin/codex_runner_compara.py:604`, `bin/codex_runner_compara.py:74`, `x_1_aval.txt:1`, `CLAUDE.md:175`, `CLAUDE.md:212`, `CLAUDE.md:233`, `app/docs/CORTES.md:689`.

- **Continuar** com r6 compraria o teste de cadeia válida e a paridade no caminho do anexo. Perde-se a próxima volta de construção e verificação que poderia ir para as fatias 1 e 3b. `bin/codex_runner_compara.py:74`, `app/docs/CORTES.md:689`.
- **Reduzir** adia essas duas provas e a migração para o runner único. Guarda-se o trabalho da cópia e prioriza-se a automação sobre a porta que já arma cadeias, incluindo o defeito observado na BO-PILULA. `bin/codex_runner_compara.py:74`, `app/docs/BACKLOG.md:2962`, `app/docs/RELATO.md:8947`.
- **Redesenhar** perde a continuidade com a matriz atual. Teria de demonstrar de novo os contratos de stdin, retorno e armação que o Bash e os selos já exercitam. `bin/codex_runner_compara.py:579`, `bin/codex_pergunta.sh:896`, `bin/codex_pergunta.sh:1185`, `bin/tests/test_codex_pergunta.sh:1202`.

A leitura foi só em cópia. A identidade Git da árvore, os dois arquivos Python citados e a execução integral da matriz e do RED da r5 no hash pedido ficaram [nao verificado].

## 17/12 15:39 · sessao 73864ee2ca0a · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda | onde: app/ponto/motor_calculo_v2.py:3072

## 1. Já faz?

| Caso | O que a main faz |
|---|---|
| **Controles 1–6, 8, 9 e 11** | O aval de 11/12 registra paridade na main. Os valores individuais e a repetição nesta cópia estão [nao verificado]. [app/docs/PROMPTS.md:3756] |
| **Pausa batida em par longo** | Já recorta a pausa reconhecida à janela efetiva, desconta o gozo e consegue indenizar `60/20 → 40` e `60/45 → 15` em 12x36 e Comercial, nas duas flags, quando o par passa pelos gatilhos desses ramos. O noturno também consome a janela reconhecida. [app/ponto/motor_calculo_v2.py:1090] [app/ponto/motor_calculo_v2.py:3061] [app/ponto/motor_calculo_v2.py:3525] |
| **Caso 12, pré-assinalada com flag `False`** | Erra. O juiz expõe o cadastro e a flag, mas o motor indeniza pelo mínimo e pelo gozo batido. Sem batida, falta o desconto da duração ou da interseção da janela fixa. Há controle da main que espera `I=60` no par de 12 h. A falha chega à lavra e ao mensal. [app/ponto/juiz_batida.py:389] [app/ponto/juiz_batida.py:433] [app/ponto/motor_calculo_v2.py:925] [app/ponto/motor_calculo_v2.py:3072] [app/ponto/tests/test_he_intra_dobrada.py:77] [app/ponto/services/dia_pago.py:210] [app/ponto/services/fechamento.py:1244] |
| **Pausa do dia, par curto e batida a menor** | O vínculo já lê as pausas do DNA. O motor ainda parte do cadastro nominal e o leitor nominal pode cair no template para override unitário ou falha. No 12x36, um par de 330 min pode conservar os 330 mesmo com 60 min de pausa reconhecida. Com ajuste aplicável, `30/20 → 10` pode virar `40`. `60/50 → 10` pode virar `0` pelo corte de 10 min. [app/escala/models.py:1305] [app/ponto/juiz_batida.py:165] [app/ponto/motor_calculo_v2.py:935] [app/ponto/motor_calculo_v2.py:2077] [app/ponto/motor_calculo_v2.py:3068] [app/ponto/motor_calculo_v2.py:69] [app/docs/LEIS.md:80] |
| **Caso 14, intervalo** | Erra quando recebe um par efetivo de 540 min, previsto de 240 e cadastro de zero. A main só usa a duração efetiva em lugar do previsto quando o previsto é vazio. O controle cobra **60 min devidos** e **zero indenizado** na hipótese `False` do contrato. A apuração de um período aberto retorna antes da valoração. [app/docs/BACKLOG.md:2900] [app/escala/models.py:6] [app/ponto/motor_calculo_v2.py:2077] [app/ponto/motor_calculo_v2.py:3044] |
| **Caso 15, destinatário do déficit** | Erra no Partido quando calcula um déficit por vão e credita cada sucessor. O contrato pede `I=0/0/30` para os blocos `240/105/135`, com 60 devidos e 30 gozados. A atribuição e o total são duas medidas: se sair `0/45/45`, há déficit fora do portador e também 60 min a mais na rubrica. A saída da fixture histórica nesta cópia está [nao verificado]. [app/docs/LEIS.md:154] [app/ponto/motor_calculo_v2.py:3253] |
| **Noturno, dobra e troca de vínculo** | A main já desconta do noturno a janela batida recebida. O controle sem batida mantém `420` onde o contrato com janela pré-assinalada pede `360`. Uma dobra pode ter HE100 coincidente e ainda carregar I indevida. O calculador já escolhe o vínculo por dia, mas ainda deriva I pela sua própria régua de mínimo e gozo. [app/ponto/tests/test_noturno_desconta_intervalo.py:50] [app/ponto/motor_calculo_v2.py:1994] [app/ponto/calculador/alimentacao.py:492] [app/ponto/calculador/regras.py:850] |

O recorte mede a valoração da pausa que chega pela porta atual. Órfã do caso 7, cauda do caso 10, fecho/C9 do caso 14, tolerância do caso 13 e HE por jornada têm encaminhamento próprio. O `540/0/540` é controle separado da virada de vínculo. A candidata c53 foi referência dos cenários. Sua execução está [nao verificado]. [app/docs/PROMPTS.md:3756] [app/docs/PROMPTS.md:3916] [app/docs/BACKLOG.md:2900] [app/ponto/tests/test_ramo2_heranca_vao.py:437]

## 2. Quanto afeta? Sonda para o shell do tenant

O dado histórico é **B1: 207 jornadas, 74 colabs** e **B2: 93 jornadas, 43 colabs**. A interseção, a união da obra revista, os minutos por competência e o dinheiro errado no TXT vigente estão [nao verificado]. A sonda usa as empresas **2, 3 e 4**, o corte de cada empresa e o universo do fechamento. [app/docs/BACKLOG.md:2900] [app/ponto/services/fechamento.py:505] [app/ponto/services/fechamento.py:832]

| Classe | O que os minutos significam |
|---|---|
| `a_I_false` | I publicada pela main em jornada com declaração de pausa, sem pausa batida reconhecida e com flag `False`. **Rubrica de dinheiro.** [app/docs/LEIS.md:79] [app/folha/export.py:462] | [nao verificado]
| `b_desconto_pre` | Desconto esperado do cadastro menos desconto publicado. Muda trabalhadas e pode mover dinheiro em noturno ou HE/dobra. `d_noturno_com_posicao` quantifica o efeito direto no relógio pela função do motor. Duração sem posição fica sem delta de noturno atribuído. [app/docs/LEIS.md:82] [app/ponto/motor_calculo_v2.py:1090] [app/ponto/motor_calculo_v2.py:1994] | [nao verificado]
| `c_portador` | I publicada fora do período após o último vão reconhecido. **Exibição por período** quando o total e os consumidores monetários ficam iguais. `c_portador_com_dobra_ou_ft` assinala as jornadas que exigem conferir HE100/noturno. A diferença no total de I aparece em `d_valor_I` ou em `a_I_false`. [app/docs/LEIS.md:154] [app/ponto/motor_calculo_v2.py:1994] [app/ponto/calculador/regras.py:398] | [nao verificado]
| `d_*` e `p_*` | `d_valor_I` mede diferença na rubrica. `d_desconto_batido` mede pausa reconhecida dentro do par que a main descontou a menor. `d_piso_par` mede diferença no devido, com efeito monetário quando também muda I. `p_*` indica condição que pede conferência, como ajuste de 30 min, fonte do dia indisponível ou geometria sem valoração. [app/docs/LEIS.md:80] [app/ponto/motor_calculo_v2.py:2077] [app/ponto/motor_calculo_v2.py:3068] [app/ponto/motor_calculo_v2.py:3530] |

O bloco chama o cálculo real em memória e observa os argumentos e os períodos que ele já produziu. Para a resposta do contrato que falta na main, lê as janelas pelo vínculo e pelo DNA, a duração por `intervalo_cadastrado(..., cadastro=True)` e a flag no tipo do vínculo daquele dia. O esperado aplica apenas o contrato da pausa sobre esses dados. O cadastro de 30 min, sozinho, deixa a validade do ajuste [nao verificado]. O DNA lido na cópia congela marcos e modo. A flag e o número da duração vêm do cadastro associado em leitura. [app/ponto/services/fechamento.py:627] [app/ponto/services/fechamento.py:965] [app/escala/alimentacao.py:240] [app/escala/models.py:1305] [app/ponto/juiz_batida.py:136] [app/ponto/management/commands/gerar_celulas.py:89] [app/docs/LEIS.md:80]

O relatório traz `txt_vigente` por empresa e estratifica cada classe por entrega. `I_errada_foto_conciliada` exige que a linha vigente, o mensal gravado e os dias lavrados conciliem com a base recalculada e que o devido medido mude a rubrica. O TXT agrega por matrícula e rubrica, então essa prova é mensal. Divergência sem conciliação e falta de prova para outras rubricas seguem [nao verificado]. [app/folha/export.py:224] [app/folha/export.py:462] [app/folha/export.py:668] [app/folha/export.py:841] [app/ponto/models.py:318]

```python
exec(r"""
import sys
bytecode_anterior = sys.dont_write_bytecode
sys.dont_write_bytecode = True

import json
import logging
import os
import signal
from collections import Counter, defaultdict
from contextlib import ExitStack
from datetime import datetime
from unittest.mock import patch

from django.db import connection, transaction
from colaboradores.models import Colaborador, Empresa
from escala.alimentacao import vinculo_do_dia
from escala.models import piso_intervalo_art71
from folha.export import (
    _rubricas_map, competencia_entregue, montar_linha_10, partes_da_linha,
)
from ponto.juiz_batida import intervalo_cadastrado
from ponto.management.commands.gerar_celulas import montar_lampadas
from ponto.models import DiaPago, FechamentoMensal
from ponto.motor_calculo_v2 import MotorBase, localizar
from ponto.services import fechamento as fech
from ponto.turnos import intervalos_do_turno, pausas_abaixo_do_piso

ANO, MESES, EMPRESAS = 2026, (9, 10, 11), (2, 3, 4)
LOTE, EPS = 24, 0.001
RECORTE = MotorBase._intervalos_na_janela
MINUTOS = MotorBase._intra_real
APURAR = fech.apurar_por_fatia
CLASSES = (
    "a_I_false", "b_desconto_pre", "c_portador",
    "c_portador_com_dobra_ou_ft", "d_valor_I", "d_piso_par",
    "d_desconto_batido", "d_noturno_com_posicao",
    "p_ajuste_30", "p_cadastro_nominal_difere", "p_sem_declaracao",
    "p_abaixo_piso_juiz", "p_geometria", "p_sem_vinculo", "p_perfil",
)

class Limite(BaseException):
    pass

def parar(*_):
    raise Limite()

# app/ponto/services/fechamento.py:398,965 e app/ponto/motor_calculo_v2.py:2742
def observador(destino):
    def observar(colab, ini, fim, batidas, escalas, celulas, montar, **kw):
        partes = {}
        with ExitStack() as pilha:
            def montar_observado(*args, **kwargs):
                motor = montar(*args, **kwargs)
                calcular = motor.calcular_periodo

                def observar_par(entrada, saida, intervalos=(), **kwargs):
                    p = calcular(entrada, saida, intervalos, **kwargs)
                    partes[id(p)] = (p, motor, tuple(intervalos or ()))
                    return p

                pilha.enter_context(patch.object(motor, "calcular_periodo", observar_par))
                return motor

            ap = APURAR(colab, ini, fim, batidas, escalas, celulas, montar_observado, **kw)
        destino[colab.pk] = colab, ini, fim, escalas, celulas, ap.resultado, partes
        return ap
    return observar

# app/escala/models.py:1305 e app/ponto/juiz_batida.py:136
def cadastro(ec, dia, celulas):
    tipo = ec.tipo_escala
    cel = celulas.get((ec.colaborador_id, dia))
    pausas = ec.pausas_do_dia(dia, celulas=celulas)
    livre = ((cel.dna or {}).get("intervalo_livre") if cel is not None
             else tipo._intervalo_livre())
    duracao = not pausas and livre is True
    minutos, _ = intervalo_cadastrado(
        tipo, cadastro=True, pausas=None if duracao else pausas,
    )
    janelas = ()
    if pausas:
        hi, hf, _, _ = ec.marcos_do_dia(dia, celulas=celulas)
        marcos = montar_lampadas(dia, hi, hf, pausas=pausas)
        if not marcos:
            raise ValueError("marcos_da_pausa")
        instantes = [localizar(datetime.fromisoformat(m["instante"])) for m in marcos[1:-1]]
        janelas = tuple(zip(instantes[::2], instantes[1::2]))
    return minutos, janelas, duracao, tipo.intervalo_indenizavel

# app/ponto/turnos.py:485,530 e app/ponto/motor_calculo_v2.py:2656
def vaos_do_motor(motor):
    bons, curtos = set(), set()
    for turno in motor._turnos_juiz_calc:
        bons.update((localizar(a), localizar(z)) for a, z in intervalos_do_turno(turno))
        curtos.update((localizar(a), localizar(z)) for a, z in pausas_abaixo_do_piso(turno))
    return bons, curtos

def medir(captura):
    col, ini, fim, escalas, celulas, resultado, partes = captura
    grupos, atuais, devidos, linhas = defaultdict(list), {}, {}, []
    ft = {id(p) for p in resultado.periodos_ft}
    juizes = {}
    for p in resultado.periodos + resultado.periodos_ft:
        dia = resultado.dia_da_jornada[id(p)]
        if ini <= dia <= fim:
            grupos[dia].append(p)

    for dia, grupo in sorted(grupos.items()):
        ps = sorted(grupo, key=lambda p: p.entrada)
        i = atuais[dia] = sum(float(p.minutos_intrajornada_indenizada or 0) for p in ps)
        devidos[dia] = None

        def anotar(classe, minutos=None):
            linhas.append((classe, dia, minutos))

        if any(p.saida is None or p.efetivo_entrada is None or p.efetivo_saida is None
               or p.efetivo_saida <= p.efetivo_entrada for p in ps):
            anotar("p_geometria")
            continue
        if any(p.efetivo_saida > q.efetivo_entrada for p, q in zip(ps, ps[1:])):
            anotar("p_geometria")
            continue
        ec = vinculo_do_dia(col.pk, dia, escalas, celulas=celulas)
        if ec is None or ec.tipo_escala is None:
            anotar("p_sem_vinculo")
            continue

        cad, janela, duracao, indenizavel = cadastro(ec, dia, celulas)
        ms = [partes[id(p)][1] for p in ps]
        brutos = internos = gozo = noturno_delta = 0.0
        portadores, bons, curtos = [], set(), set()
        tem_batida = False
        for p, m in zip(ps, ms):
            if m not in juizes:
                juizes[m] = vaos_do_motor(m)
            bons.update(juizes[m][0])
            curtos.update(juizes[m][1])
            e, s = p.efetivo_entrada, p.efetivo_saida
            base = p.saida_da_base_da_he or s
            brutos += (base - e).total_seconds() / 60
            internos += MINUTOS(p.intervalos_do_motor)
            dentro_base = RECORTE(e, base, p.intervalos_do_motor)
            gozo += MINUTOS(dentro_base)
            portadores.extend((z, p) for _, z in dentro_base)
            tem_batida |= bool(partes[id(p)][2])

        gaps = {(p.saida, q.entrada): q for p, q in zip(ps, ps[1:])}
        for vao in gaps.keys() & bons:
            gozo += MINUTOS((vao,))
            portadores.append((vao[1], gaps[vao]))
            tem_batida = True

        cortados = {v for v in curtos if v in gaps or
                     any(p.entrada <= v[0] < v[1] <= p.saida for p in ps)}
        if cortados:
            anotar("p_abaixo_piso_juiz", MINUTOS(cortados))

        desconto = sum(float(p.intra_descontada or 0) for p in ps)
        pre = not indenizavel and cad > 0 and not tem_batida and not cortados
        if pre:
            if i > EPS:
                anotar("a_I_false", i)
            # L-032: duração uma vez no dia, ou interseção das janelas posicionadas.
            d = 0.0
            for p, m in zip(ps, ms):
                e, s = p.efetivo_entrada, p.efetivo_saida
                recorte = RECORTE(e, s, janela)
                d += MINUTOS(recorte)
                if recorte:
                    relogio, _ = m.calcular_noturnas(e, s, recorte)
                    noturno_delta += relogio - p.minutos_noturnos_relogio
            if duracao:
                d = min(cad, sum((p.efetivo_saida - p.efetivo_entrada).total_seconds() / 60
                                 for p in ps))
            if abs(d - desconto) > EPS:
                anotar("b_desconto_pre", d - desconto)
            if abs(noturno_delta) > EPS:
                anotar("d_noturno_com_posicao", noturno_delta)
        elif internos - desconto > EPS:
            anotar("d_desconto_batido", internos - desconto)

        m = ms[0]
        previsto = m._previsto_do_dia(dia) or 0
        piso = piso_intervalo_art71(max(previsto, brutos))
        nominal = m.intrajornada_cadastrada
        if (tem_batida or pre or indenizavel) and cad != nominal:
            anotar("p_cadastro_nominal_difere", cad - nominal)

        # app/docs/LEIS.md:79,80,154. O piso vem da função dona.
        # O saldo diário abaixo é o gabarito do contrato, em cima do gozo entregue.
        if any(x._intra_do_perfil is not None for x in ms):
            anotar("p_perfil")
        elif pre:
            devidos[dia] = 0.0
        elif cortados or (tem_batida and not portadores):
            pass  # A valoração desta geometria fica indeterminada.
        elif not tem_batida and not indenizavel and piso:
            anotar("p_sem_declaracao")
        elif cad == 30 and piso > 30:
            anotar("p_ajuste_30", max(0.0, cad - gozo) - i)
        else:
            devidos[dia] = max(0.0, max(cad, piso) - gozo)

        if len(ps) == 1 and previsto and cad != 30:
            devido_main = m._intra_minima(ps[0].efetivo_entrada, brutos)
            if piso > max(cad, devido_main):
                anotar("d_piso_par", piso - devido_main)

        esperado = devidos[dia]
        if esperado is not None and abs(esperado - i) > EPS and not (pre and i > EPS):
            anotar("d_valor_I", esperado - i)
        if esperado is not None and esperado > EPS and portadores and len(ps) > 1:
            portador = max(portadores, key=lambda item: item[0])[1]
            fora = sum(p.minutos_intrajornada_indenizada for p in ps if p is not portador)
            if fora > EPS:
                anotar("c_portador", fora)
                if any(id(p) in ft or p.hora_extra_100 or p.minutos_extra_100_feriado
                       for p in ps):
                    anotar("c_portador_com_dobra_ou_ft", fora)
    return linhas, atuais, devidos

def matricula(codigo):
    return (codigo or "").strip().zfill(10)

# app/folha/export.py:224,668,841,1109
def ler_txt(empresa, mes):
    reg = competencia_entregue(empresa.pk, mes, ANO, registro=True)
    rubricas = _rubricas_map(empresa) if reg else {}
    rub = rubricas.get("intrajornada_diurna")
    codigo = str(rub.codigo_fopag).zfill(4) if rub else None
    valido = bool(rub and rub.tipo == "horas" and sum(
        str(r.codigo_fopag).zfill(4) == codigo for r in rubricas.values()
    ) == 1)
    valores, presentes = Counter(), set()
    comp = f"{ANO}{mes:02d}"
    for linha in reg.conteudo.splitlines() if reg else ():
        lida = partes_da_linha(linha)
        if lida is None:
            valido = False
        elif lida["reg"] == "10":
            if lida["competencia"] != comp:
                valido = False
                continue
            chave = lida["matricula"]
            presentes.add(chave)
            if lida["rubrica"] == codigo:
                valores[chave] += lida["valor"]
    return reg, valido, comp, codigo, presentes, valores

def conferir_foto(txt, col, codigos, atual, devido, mensal, gravado, dias):
    reg, valido, comp, rub, presentes, valores = txt
    if not reg:
        return "sem_txt_vigente", None
    mat = matricula(col.codigo_dominio)
    if mat not in presentes:
        return "sem_linha_colab_no_txt", None
    if not valido or codigos[mat] != 1 or None in devido.values():
        return "I_nao_verificada", None

    def em_txt(horas):
        linha = montar_linha_10(mat, comp, rub, "horas", horas, 0)
        return partes_da_linha(linha)["valor"]

    hoje = em_txt(mensal)
    alvo = em_txt(round(sum(devido.values()) / 60, 2))
    foto = valores[mat]
    if foto == alvo:
        return "I_txt_igual_devido_medido", 0.0
    if (gravado is not None and em_txt(gravado) == hoje == foto
            and em_txt(round(sum(atual.values()) / 60, 2)) == hoje
            and set(devido) <= dias.keys()
            and all(em_txt(h) == em_txt(atual.get(d, 0.0) / 60) for d, h in dias.items())):
        return "I_errada_foto_conciliada", (alvo - foto) * 0.6
    return "I_txt_diverge_sem_conciliacao", None

def acumular(baldes, chave, pk, dia, minutos):
    cel = baldes.setdefault(chave, [set(), set(), 0.0, 0.0, 0])
    cel[0].add((pk, dia))
    cel[1].add(pk)
    if minutos is None:
        cel[4] += 1
    else:
        cel[2] += minutos
        cel[3] += abs(minutos)

def rodar_lote(mes, emp, ids, txt, codigos, rel):
    capturas = {}
    try:
        with transaction.atomic(), patch.object(fech, "apurar_por_fatia", observador(capturas)):
            base = fech.recalcular_fechamento_mes(
                mes, ANO, empresa_id=emp, colaborador_ids=ids, somente_leitura=True,
                calcular_devido=True, lavrar_dias_pagos=False, retornar_objeto=True,
                propagar_falha=True,
            )
            gravados = dict(FechamentoMensal.objects.filter(
                mes=mes, ano=ANO, colaborador_id__in=ids
            ).values_list("colaborador_id", "horas_intra_indenizada"))
            dp = defaultdict(dict)
            for pk, dia, horas in DiaPago.objects.filter(
                mes=mes, ano=ANO, colaborador_id__in=ids, versao="motor"
            ).values_list("colaborador_id", "data", "horas_intra_indenizada"):
                dp[pk][dia] = dp[pk].get(dia, 0.0) + horas
    except Exception as erro:
        if len(ids) == 1:
            rel["erros"][ids[0]] = "recalculo_" + type(erro).__name__
        else:
  

[truncado em 20000 de 27699 caracteres]

## 17/12 15:37 · sessao aff9027f3326 · O317 · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda | onde: app/ponto/portas/regen_exportada.py:274

## 1. Já faz duas lavras?

**Sim, há dois caminhos para lavrar o mesmo par colaborador–competência.** O lote planta pela porta oficial. A batida nova agenda o mensal dos dias julgados no `on_commit`. Se o par é de competência entregue e o lote registra plantio, a REGEN chama o mesmo recalculador dentro da transação. Quando um dia julgado cai na competência da REGEN e ambos os caminhos passam pelas cercas, o callback volta ao mesmo escritor após o commit. Uma célula alterada pela REGEN pode ainda originar outro pedido, inclusive durável. A cadeia está na cópia fornecida. A identidade da ref `main` está [nao verificado]. `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/passivo_validado.py:526` · `app/chamados/services/materializacao.py:1703` · `app/ponto/registro_batida.py:223` · `app/ponto/registro_batida.py:254` · `app/ponto/portas/regen_exportada.py:269` · `app/ponto/services/fechamento.py:2195` · `app/ponto/services/fechamento.py:2216` · `app/ponto/portas/celula.py:279` · `app/ponto/portas/celula.py:411`

| Superfície | O que a segunda passagem pode fazer |
|---|---|
| Mensal | Recalcula e **sobrescreve** as cifras, além de atualizar os carimbos. Com os mesmos insumos, repete a conta. O callback pós-commit relê o estado, de modo que igualdade das cifras em todo ato não está provada. Mudança efetiva atribuível à segunda passagem [nao verificado]. `app/ponto/services/fechamento.py:1363` · `app/ponto/services/fechamento.py:1386` · `app/ponto/services/fechamento.py:2188` |
| `DiaPago motor` | Apaga e recria o conjunto da mesma chave, inclusive a linha de ajuste. Há duas escritas possíveis sobre o mesmo conjunto, sem acúmulo de duas diárias pela lavra. A REGEN também aplica o retrato de grade depois da sua lavra. Igualdade dos valores finais das diárias [nao verificado]. `app/ponto/services/fechamento.py:1425` · `app/ponto/services/dia_pago.py:389` · `app/ponto/services/dia_pago.py:393` · `app/ponto/portas/regen_exportada.py:283` |
| Pauta e aviso ao DP | O lote publica ou reaproveita a própria Pauta, com movimento ou sem movimento. O recálculo por evento pode publicar outra Pauta **se detectar nova diferença nas cifras gravadas**. Sem diferença, sai antes de publicar. A escrita de Pauta atualiza o contador do destinatário. Duplicação efetiva de Pauta ou de notificação [nao verificado]. `app/chamados/services/passivo_validado.py:184` · `app/chamados/services/passivo_validado.py:282` · `app/chamados/services/passivo_validado.py:538` · `app/ponto/services/fechamento.py:613` · `app/ponto/services/fechamento.py:1159` · `app/ponto/services/fechamento.py:1522` · `app/pautas/services.py:203` |

**Custo de referência:** o próprio código registra **122 ms no p50 e 243 ms no p95 por colaborador**, em 12 amostras da competência 09. Isso dá aproximadamente **0,0020 e 0,0041 minuto** por recálculo nessa amostra. O custo da segunda lavra da O317, por competência e com escrita, está [nao verificado]. `app/ponto/registro_batida.py:242`

## 2. Quanto afeta e sonda

O recorte histórico tem **121 perguntas em 64 mensais entregues expostos se o passivo for aplicado**. Os **735** em exportadas e os **381 plantios / 638 recusas em 1.019** são medidas de outro recorte. Colaboradores distintos afetados pela B1 hoje, pares com segunda lavra consumada e minutos de folha errados atribuíveis à B1 estão [nao verificado]. `app/docs/RELATO.md:27` · `app/docs/BACKLOG.md:1808` · `app/docs/BACKLOG.md:3337`

Cole o bloco no shell Django do tenant `juliani`, já conectado como `leitor`, com `PYTHONDONTWRITEBYTECODE=1` desde a inicialização do shell. O bloco usa o `classificar` chamado por `reparar`, a admissão de dia do lote e as cercas existentes. Ele exige transação `READ ONLY` e emite JSON com contagens, competências e IDs internos. O comando de gestão grava arquivo até no dry. Execução do bloco no tenant [nao verificado]. `bin/sonda_leitura.sh:228` · `bin/sonda_leitura.sh:235` · `app/chamados/services/passivo_validado.py:354` · `app/chamados/services/passivo_validado.py:371` · `app/chamados/management/commands/materializar_passivo_validado.py:113`

`pauta` é o encaminhamento ao DP das duas classes fora do plantio. `pauta_se_regen_ok` é um subconjunto de `exportada` e conta a rota que pode criar ou reaproveitar Pauta após plantio e REGEN. `recusada` conta os vetos detectáveis na leitura. `dupla_lavra_exposta` conta pares entregues, fora da GUARDA, no universo mensal e com ao menos um slot sem impedimento de nova batida na prévia. A confirmação depende do plantio sob trava, da geometria e do commit. A cronometragem mede uma derivação em leitura por par exposto sobre o retrato atual. O tempo efetivo com escrita vem como `null`. `app/docs/BACKLOG.md:1808` · `app/chamados/services/passivo_validado.py:59` · `app/chamados/services/passivo_validado.py:414` · `app/chamados/services/passivo_validado.py:439` · `app/chamados/services/passivo_validado.py:526` · `app/chamados/services/passivo_validado.py:626` · `app/ponto/services/fechamento.py:647` · `app/ponto/services/fechamento.py:1875`

```python
import io
import json
import logging
import sys
from collections import defaultdict
from contextlib import redirect_stderr, redirect_stdout
from functools import lru_cache
from time import perf_counter

sys.dont_write_bytecode = True


def sondar():
    from django.db import connection, transaction
    from django.utils import timezone

    from chamados.juizes import _dia_de_turno_da_pergunta, pergunta_respondida
    from chamados.models import DecisaoPergunta
    from chamados.services import materializacao as mat
    from chamados.services import passivo_validado as lote
    from folha.export import competencia_entregue
    from ponto.janelas import competencia_fechada
    from ponto.registro_batida import colisoes_tipo_oposto
    from ponto.services import fechamento as mensal

    destinos = ("aberta", "exportada", "pauta", "recusada")
    por_comp = defaultdict(lambda: defaultdict(set))
    geral = defaultdict(set)
    expostos = defaultdict(set)
    minutos = defaultdict(float)
    medidos = defaultdict(int)
    entrega = lru_cache(None)(competencia_entregue)

    @lru_cache(None)
    def no_mensal(empresa_id, colab_id, mes, ano):
        return mensal.universo_da_competencia(mes, ano, empresa_id).filter(pk=colab_id).exists()

    def contar(comp, destino, p, c):
        item = (p.pk, c.empresa_id, c.pk, comp)
        por_comp[comp][destino].add(item)
        geral[destino].add(item)

    def totais(itens):
        return {
            "perguntas": len({pid for pid, _, _, _ in itens}),
            "colabs": len({cid for _, _, cid, _ in itens}),
            "competencias": len({comp for _, _, _, comp in itens if comp is not None}),
            "pares_com_competencia": len({
                (eid, cid, comp) for _, eid, cid, comp in itens if comp is not None
            }),
        }

    def resumo(baldes):
        out = {d: totais(baldes.get(d, set())) for d in destinos}
        out["pendentes"] = totais(set().union(*(baldes.get(d, set()) for d in destinos)))
        out["pauta_se_regen_ok"] = totais(baldes.get("pauta_se_regen_ok", set()))
        return out

    with transaction.atomic(durable=True):
        with connection.cursor() as cur:
            cur.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cur.execute(
                "SELECT current_user, current_database(), current_schema(), "
                "current_setting('transaction_read_only')"
            )
            if cur.fetchone() != ("leitor", "saas_hasner", "juliani", "on"):
                raise RuntimeError("envelope divergente")

        agora = timezone.now()
        for p, classe, slot in lote.classificar(com_slot=True):
            if classe == lote.CLASSE_COM_REGISTRO:
                continue

            c = p.disputa.colaborador
            ts = slot.ts if slot is not None else None
            ancora = mat._dia_do_plantio(p, ts)
            if classe in lote.FORA_DO_ESCOPO:
                comp = lote._competencia(ancora, c.empresa) if ancora else None
                contar(comp, "pauta", p, c)
                continue

            dia, veto = lote._dia_admitido_no_lote(p, ancora, slot)
            if veto or dia is None:
                contar(None, "recusada", p, c)
                continue
            comp = mes, ano = lote._competencia(dia, c.empresa)

            if (mat._k6_que_barra(c, (p,)) or mat._data_em_disputa(p)
                    or not pergunta_respondida(DecisaoPergunta.composta(p))):
                contar(comp, "recusada", p, c)
                continue

            existente, retratada = mat._batidas_na_janela_do_plantio(c, ts, slot.tipo)
            slot_livre = existente is None and not retratada
            dia_turno = _dia_de_turno_da_pergunta(p) if p.tipo_resposta == "hora" else None
            if slot_livre and competencia_fechada(c, ts, data_turno=dia_turno):
                contar(comp, "recusada", p, c)
                continue

            entregue = entrega(c.empresa_id, mes, ano)
            contar(comp, "exportada" if entregue else "aberta", p, c)
            if not entregue:
                continue
            contar(comp, "pauta_se_regen_ok", p, c)
            if not slot_livre or comp in mensal.GUARDA_COMPETENCIA:
                continue
            _, opostas = colisoes_tipo_oposto(c, ts, slot.tipo, com_batidas=True)
            if not opostas and no_mensal(c.empresa_id, c.pk, mes, ano):
                expostos[comp].add((c.empresa_id, c.pk))

        for (mes, ano), pares in sorted(expostos.items()):
            for eid, cid in sorted(pares):
                inicio = perf_counter()
                leitura = mensal.recalcular_fechamento_mes(
                    mes, ano, empresa_id=eid, colaborador_ids=[cid],
                    somente_leitura=True, propagar_falha=True, agora=agora,
                )
                minutos[mes, ano] += (perf_counter() - inicio) / 60
                medidos[mes, ano] += int(cid in leitura)

    detalhes = {}
    comps = sorted(por_comp, key=lambda comp: (comp is None, comp or (0, 0)))
    for comp in comps:
        chave = f"{comp[1]:04d}-{comp[0]:02d}" if comp else "sem_competencia"
        pares = expostos.get(comp, set())
        detalhes[chave] = {
            **resumo(por_comp[comp]),
            "dupla_lavra_exposta": {
                "pares": len(pares),
                "colabs": len({cid for _, cid in pares}),
                "ids_empresa_colab": sorted(pares),
            },
            "pares_com_motor_lido": medidos.get(comp, 0),
            "minutos_motor_em_leitura": round(minutos.get(comp, 0), 6),
        }

    return {
        "total": resumo(geral),
        "por_competencia": detalhes,
        "pares_expostos": sum(map(len, expostos.values())),
        "colabs_expostos_distintos": len({cid for pares in expostos.values() for _, cid in pares}),
        "pares_dupla_lavra_confirmada": None,
        "minutos_lavra_extra_com_escrita": None,
        "minutos_de_folha_exportados_errados_pela_B1": None,
    }


nivel_anterior = logging.root.manager.disable
try:
    logging.disable(logging.CRITICAL)
    with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
        resultado = sondar()
except Exception:
    print('{"sonda_incompleta":1}')
    raise SystemExit(1) from None
finally:
    logging.disable(nivel_anterior)

print(json.dumps(resultado, sort_keys=True))
```

## 3. A saída menor existe?

**O menor corte é na origem do despacho, por chave coberta pela REGEN.** Retirar a chamada da REGEN perde o recálculo que fornece o antes/depois à Pauta do ato e deixa de executar o retrato de grade. Retirar a chamada genérica da batida perde o mensal em competência livre e pode perder outra competência julgada. Retirar só o pedido da célula deixa vivo o callback da batida. A forma menor a provar é conservar a REGEN como dona da chave que ela efetivamente lavrou e omitir somente os pedidos redundantes daquela chave neste ato. `apos_julgar` já entrega os dias tocados. O retorno do escritor informa se lavrou, enquanto `regen['mudou']` informa se o hash mudou. `app/chamados/services/passivo_validado.py:526` · `app/ponto/registro_batida.py:254` · `app/ponto/portas/regen_exportada.py:274` · `app/ponto/portas/regen_exportada.py:283` · `app/ponto/portas/regen_exportada.py:310` · `app/ponto/portas/celula.py:565` · `app/ponto/services/fechamento.py:652`

**Para a B1 medida até aqui, eu descartaria o `ContextVar` e o coordenador de `x_3`.** A candidata estende a deduplicação à competência livre e passa a capturar qualquer pedido do mesmo colaborador registrado dentro do contexto. Ao passar `apos_julgar`, também tira a regeneração da rota de pedido mensal durável quando há cobrança viva e redespacha os dias por callback. Essa troca de entrega merece prova própria, inclusive para a competência vizinha. A documentação da cópia pede a solução na origem e custo explícito para mecanismo novo. `app/ponto/services/fechamento.py:2145` · `app/ponto/services/fechamento.py:2211` · `app/ponto/portas/celula.py:279` · `app/ponto/portas/celula.py:405` · `CLAUDE.md:175` · `CLAUDE.md:233` · `x_3_diff_b1.patch` [nao verificado quanto à execução]

## 4. Vermelhos de `x_4`

| Casos | Diagnóstico |
|---|---|
| `c32_red_batida_serializa` | **Fixture AST.** Ela extrai `recalcular_por_evento` e injeta os globais à mão. A candidata passou a ler `_LAVRAS_DO_ATO` antes de agendar. `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:172` · `x_4_vermelhos.txt:19` |
| `reparar_none` e `_trabalhar_o_par_none` | **Fixture AST e assinatura.** O primeiro tem controle positivo que chega ao `with` novo, mas o loader seleciona funções e classes e não carrega o import do coordenador. `AtoDoPlantioMudou` aparece durante o tratamento da exceção. O segundo chama diretamente a função com a assinatura antiga e o `TypeError` vem antes da guarda de `hoje`. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:30` · `app/ponto/tests/test_cadastro_futuro_c5e.py:236` · `app/ponto/tests/test_cadastro_futuro_c5e.py:241` · `x_4_vermelhos.txt:31` |
| Razão sem banco, `agrupa`, `geracao_publica` e `lavra_isolada` | **Fixture AST.** Os três `NameError` batem com o mesmo global ausente no ambiente que extrai a função. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:74` · `x_4_vermelhos.txt:36` |
| Razão sem banco, `anotacao`, `retroativa_exportada`, `retroativa_trancada`, `entrada`, `regeneracao_frota`, `regeneracao_pos_commit` e `saida` | **Compatíveis com a mesma quebra da fixture.** O ambiente extrai a função e as portas capturam falhas de despacho. Isso pode deixar a fila vazia ou o gravado antigo. O nexo de cada assert sem traceback completo está [nao verificado]. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:80` · `app/ponto/registro_batida.py:244` · `app/ponto/portas/celula.py:556` · `x_4_vermelhos.txt:62` |
| Dia da batida, `overnight`, `faixa_anterior`, `primeira_entrada`, `outro_lado_do_corte` e `saida_com_dia_forte` | **Fixture AST.** O ambiente recria o lote e injeta módulos falsos. O import do coordenador fica fora da extração. `RegenRecusadaDoPar` aparece no tratamento em cascata. `app/chamados/tests/test_dia_batida_c1.py:67` · `app/chamados/tests/e4_apoio.py:52` · `x_4_vermelhos.txt:42` |
| C1 entregue, C4 rollback, C5 vizinha e C6 concorrência | **Fixture de integração Domínio.** A empresa de teste é criada sem integração. O comando, depois de `reparar`, tenta montar o TXT parcial dos pares exportados que mudaram e exige a integração. Esses quatro erros deixam as asserções de lavra sem veredito. `app/chamados/tests/test_o317_passivo_pela_porta.py:46` · `app/chamados/management/commands/materializar_passivo_validado.py:140` · `app/chamados/management/commands/materializar_passivo_validado.py:285` · `app/folha/export.py:23` · `x_4_vermelhos.txt:21` |
| C3 GUARDA | **Fixture com dado duplicado.** A preparação da candidata tenta inserir `DiaPago` e bate na unicidade de dia e versão. A origem da linha que já ocupava a chave está [nao verificado]. `app/ponto/models.py:392` · `x_4_vermelhos.txt:23` |
| C2 dois dias livres | **Falha na preparação da declaração.** O helper exige `declarada`; `indeterminado` é a saída da declaração quando falta ata no juízo. Qual dos dois dias falhou e por que faltou ata estão [nao verificado]. `app/chamados/tests/test_o317_passivo_pela_porta.py:129` · `app/chamados/services/declaracao_texto.py:348` · `x_4_vermelhos.txt:60` |
| Memória E4B, `mensal_da_celula_lavrado_sob_cerca` | **Fixture AST também exposta ao global ausente.** Ela extrai `recalcular_por_evento` sem o novo global e usa `Mock` para o escritor. A causa concreta de `1 dia(s) recusado(s)` e do `PicklingError` está [nao verificado]. `app/chamados/tests/test_e4b_c4v7_memoria.py:197` · `app/chamados/tests/test_e4b_c4v7_memoria.py:206` · `x_4_vermelhos.txt:57` |
| Linhas avulsas `RuntimeError`, `NameError` e `ImportError` | Há falha de recálculo injetada de propósito no E5 e há fixtures que substituem `django.db` por um objeto sem `IntegrityError`. A atribuição das linhas avulsas a testes individuais está [nao verificado]. `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:105` · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:81` · `x_4_vermelhos.txt:1` |

## 5. Decisão pelo aval

**De 0 a 9 colaboradores distintos afetados, com zero dinheiro errado já exportado, reduzir a lista ao DP ou aviso. Com 10 ou mais, ou dinheiro errado já exportado, seguir o rito do laço.** Os 64 mensais históricos dão a exposição daquele recorte. A contagem atual de colaboradores e a condição de dinheiro exportado continuam [nao verificado]. `x_1_aval.txt:1` · `CLAUDE.md:214` · `CLAUDE.md:233` · `app/docs/RELATO.md:27`

**Recomendação agora: reduzir o trabalho à sonda, sem abrir outra volta da candidata.** Se o resultado satisfizer o limite inferior e confirmar zero dinheiro errado já exportado, a saída é lista ou aviso. Se cruzar o limite, minha recomendação para o laço é **redesenhar na origem**, com prova de uma lavra efetiva após o commit e preservação dos efeitos da competência vizinha. `x_1_aval.txt:1` · `CLAUDE.md:175` · `CLAUDE.md:235` · `app/docs/BACKLOG.md:1808` · `app/ponto/portas/celula.py:1387`

## 17/12 15:35 · sessao 4738a84c392e · ENTRADA-DE-OBRA-1112-1620 · leitura · origem=Code

RESUMO: vermelho | proximo: devolver ao chat a reducao automatica do item (2) e aguardar o pouso do wrapper para a escrita | onde: CLAUDE.md:162–170,303–305 [nao verificado]

**1. Citações e limite.** A linha 214 está no item (c) e traz o gatilho LACO-SUITE. A decisão entre continuar, reduzir ou redesenhar está nas linhas 215–216. A linha 233 abre a ENTRADA-DE-OBRA. A pergunta 2 está nas linhas 235–236 e pede **colabs e dias medidos**. O aval acrescenta minutos por competência, com medição pela função real. O limiar numérico coincide, mas a condição viva é **abaixo de 10 colabs e sem dinheiro errado já exportado**. A saída escrita na pergunta 2 é correção de cadastro ou lista ao DP. O aviso aparece nas perguntas 1 e 3. (CLAUDE.md:205–218,233–238,29–30; anexo x_1_aval.txt:1) [nao verificado]

**2. O que o limite pode reduzir.**

- **Dinheiro errado em competência ABERTA.** Se o achado prova que a volta grava dinheiro errado, bloqueia o pouso mesmo com um colab. A cura segue DINHEIRO item 1 e, quando couber, ESPELHO-ONLINE. Nesse rito, a lista ao DP registra o efeito da correção. Tocar o gravado de exportada ou praticar outro ato da PARADA 2 exige `!` literal. Medir para decidir o laço preserva o rito do apply. (CLAUDE.md:162–172,189–192; .claude/skills/dinheiro-e-exportacao/SKILL.md:18–39)
- **Regressão criada pela obra.** Bloqueia, assim como bug provado no caminho e entrega obrigatória ou PRONTO pendente. CADASTRO e BATIDA vão à lista do admin pela L-099. Só saldo elegível de ESTRUTURA vira fatia. MENOS-E-MAIS já manda usar trava na origem e aviso simples quando isso resolve. (CLAUDE.md:24–25,162–180; app/docs/LEIS.md:124,159; .claude/skills/cura-e-selos/SKILL.md:42–51)
- **Código já pousado.** A redução pode decidir o saldo da obra. Defeito na `main` segue pelo dono e pela prova na porta real. O encerramento da candidata da PAR deixou os defeitos já pousados com suas donas ou em obra própria. Apagar ou voltar ao HEAD arquivo usado em produção exige `!`. (CLAUDE.md:165–170,189–192; app/docs/CORTES.md:690,694)
- **Medição, LACO-SUITE e B3.** AKITA 8 exige a função real e o universo da medida. AKITA 9 exige `PAROU` com o número quando a condição literal falha. LACO-SUITE mantém o disparo pelos mesmos testes falhando na inteira em duas voltas seguidas. O B3 continua segurando o merge de mão única até uma liberação da PARADA 4. (CLAUDE.md:29–32,211–226; .claude/skills/paradas-e-avais/SKILL.md:19–34)

A lacuna que o aval preenche é **quando medir impacto no laço e quando fazer isso na primeira colheita de uma obra antiga sem ENTRADA**. Dinheiro, regressão e código pousado já têm destino. Como aplicar a régua de colabs e minutos a um laço de instrumento sem esse universo fica **[nao verificado]**. A redução automática, lida como dispensa dos bloqueios, é a divergência a devolver ao chat. (CLAUDE.md:162–180,193–221,233–238; anexo x_1_aval.txt:1)

**3. Obras anteriores a 11/12.** Estas têm registro de abertura anterior e saldo aberto na cópia, sem registro de ENTRADA localizado para a própria obra. O universo completo e a passagem por ENTRADA fora dos registros da cópia ficam **[nao verificado]**.

| Obras | Registro na cópia |
|---|---|
| O317, O10-D-PERMUTA-RECIPROCA | app/docs/BACKLOG.md:1808,2786 |
| NOTURNO-NAO-APURADO, INTERVALO-PRE-ASSINALADO-CONTRATO, DESLIGADO-PORTA-DO-CHAMADO | app/docs/BACKLOG.md:2128,2900,2350 |
| VAO-DA-JORNADA-JUIZ, PREVISTO-ZERADO-SEM-GUARDA, EC141-JORNADA-42H-1012-1110 | app/docs/BACKLOG.md:2396,1532,2010 |
| PIRAMIDE-DOS-JUIZES, CONSTRUTOR-FORA-DA-VPS-1012-0352, HOOK-STOP-9G-1012-1335 | app/docs/BACKLOG.md:2386,2955,2958; app/docs/RELATO.md:304,4119 |

MOTOR-LE-O-TURNO e TOLERANCIA-SEM-LEITOR têm ENTRADA registrada. FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO e COMPETENCIA-PAGA-UM-JUIZ têm despachos que citam ENTRADA no laço. A resposta completa à pergunta 2 nesses dois casos fica **[nao verificado]**. (app/docs/BACKLOG.md:2537,1845; app/docs/RELATO.md:2528–2530,2588–2593)

**4. Rito e selos.** A frase espera o pouso do wrapper. O corte 0950 antecipou a reescrita da própria CLÁUSULA PÉTREA, que já pousou. A ENTRADA original também já pousou. Para esta fatia nova, o wrapper da cópia ainda proíbe `CLAUDE.md` ao Codex. A fatia do wrapper segue depois da ESMERIL fatia 1. Depois da habilitação, vale mão única com opus final completo e `APROVA-DIFF` antes do merge. (app/docs/CORTES.md:687–689; app/docs/BACKLOG.md:2963; app/docs/RELATO.md:2401,9054; CLAUDE.md:297–305; bin/codex_pergunta.sh:283–290)

`test_claude_md_regras_preservadas.sh` lê o trecho pelo composto de regras e pelos hashes das linhas. `test_wrapper2_lista_fechada.sh` cobre a guarda do wrapper e o recibo, e `test_codex_pergunta.sh` tem o caso que recusa escrita em `CLAUDE.md`. Esses dois cobrem o rito de escrita. (bin/tests/test_claude_md_regras_preservadas.sh:66–75,116–128; bin/tests/test_wrapper2_lista_fechada.sh:21–45,122–143; bin/tests/test_codex_pergunta.sh:1003)

**5. Frase proposta.** Inserir no fim do item (c), imediatamente depois de ``PAREI so em lei ou `!`.`` e antes de `ENTRADA-DE-OBRA`. (CLAUDE.md:232–233)

> Antes de decidir o LACO e na proxima colheita de obra aberta antes de 11/12 sem registro de entrada, o Codex responde a pergunta 2 da ENTRADA-DE-OBRA pela funcao real, em colabs e minutos por competencia, e abaixo do limite reduz o escopo a lista ao DP ou aviso, respeitados os bloqueios e portoes vigentes.

A ressalva preserva os bloqueios já escritos. A frase e a linha no RELATO ficam para o pouso autorizado. (CLAUDE.md:162–172,301–305; anexo x_1_aval.txt:1) [nao verificado]

_3860 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
