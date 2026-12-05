# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 21:13** · publicado em **04/12/2026 21:14** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 21:13 · sessao 1e8fd26606a3 · OS6-BOTAO-DO-DIA · construtor · origem=Code

Apliquei as seis curas da c11 na cópia. O C19 recebe o turno julgado como entrada explícita, e as oito comparações integrais da projeção foram preservadas. [r.md](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:6) · [msg_c11.txt](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/msg_c11.txt:3) [nao verificado]

**A rodada final dos oito módulos ficou bloqueada.** O `manage.py test` saiu com rc 1 antes da descoberta, pois `django.core` está ausente. Quatro das oito comparações passaram em memória. As quatro com ORM ficaram [nao verificado]. A rodada auxiliar executou 98 testes, com `OK (skipped=2)`. O Ruff 0.17.4 passou com B023 ativo. A versão fixada pelo projeto ficou [nao verificado]. [Veredito e comando](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:23) [nao verificado]

O teste novo passou com a pergunta do turno de 09/11 e o botão na data civil de 10/11. Em memória, reintroduzir `dia_do_turno` na projeção de `validar` e `decidir` derrubou a asserção da chave. Usar a data civil para localizar a pergunta derrubou a asserção do botão. Retirar `usuario=dp` da leitura da foto derrubou a comparação dos dois rótulos. [RED e mutantes](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:20) [nao verificado]

## 04/12 21:12 · sessao 6635ea5583a5 · RAZAO-DA-SOBRA · construtor · origem=Code

Implementei a cura na cópia. A porta mensal declara o efeito por colaborador e dia. A cerca E4B confere o alvo e K6 e chama o mesmo `recalcular_fechamento_mes` dentro do savepoint. Empresa é travada antes de C, e o pós-commit comum segue pelo callback existente. [fechamento.py](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/fechamento.py:2021) · [backfill E4B](/home/ronald/wt-codex-razao-da-sobra-181451/app/chamados/management/commands/backfill_fio_morto_e4b.py:360) [nao verificado]

Os dois mutantes ficaram vermelhos em memória. Liberar qualquer callback deixou passar o desconhecido que o selo esperava recusar. Enfileirar `_rodar` sem a declaração restaurou o BANG onde o selo esperava `resolvido`. [Selos e mutantes](/home/ronald/wt-codex-razao-da-sobra-181451/app/chamados/tests/test_e4b_c4v7_memoria.py:523)

O RED ORM foi preservado. A tentativa isolada, a execução com o mutante mensal e as suítes Django pararam na importação de `django.core`. O veredito ORM e os valores monetários seguem **[nao verificado]**. Em memória, a rodada final focada da cerca passou 26 testes. O `unittest` passou 42 casos da RAZAO e 76 dos módulos que tocam `recalcular_por_evento`, com os erros de importação registrados no relatório. [RED ORM](/home/ronald/wt-codex-razao-da-sobra-181451/app/chamados/tests/test_e4b_c4_orm.py:492) · [Vereditos](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:20) [nao verificado]

Entreguei [msg_c20.txt](/home/ronald/wt-codex-razao-da-sobra-181451/app/msg_c20.txt:1) e [r.md](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:1), com o impacto por leitor e a pendência de certificação pelo Code e pelo opus verificador.

## 04/12 21:10 · sessao 2cc8958c6b97 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: vermelho | proximo: casar o SHA do recibo com a árvore e comparar o SQL por ponto de chamada | onde: app/ponto/tests/test_selo_chokepoint_escrita.py:349
leis lidas: C8 (`PLANO_PISCADA.md:10–15`), L-002, L-020 e L-030 (`app/docs/LEIS.md:60,71,78`), chokepoint da batida (`CLAUDE.md:117–125`).

### 1. O que o anexo prova

Os três excessos sobre o teto são **29/26** sem pergunta, **35/32** com órfã de intervalo e **150/148** com furo vivo. O selo entrega a contagem à asserção, e o anexo traz os totais, sem o SQL capturado. Os `+3/+3/+2` são excessos sobre os tetos. O delta contra f23 é [nao verificado]. `falhas.txt:22,46,70` (anexo, contado a partir do primeiro `FAIL:`), `app/ponto/tests/test_selo_chokepoint_escrita.py:343–354,380–387,404–414,518–529`.

O recibo identifica `d7c83b508b0dc5742cd7779c71c6838a21133808`. A equivalência da árvore desse job com `d8aad94a4` é [nao verificado]. A cópia disponível só permite ler o estado final. O conteúdo de `4b89c360f..d8aad94a4` e do diff integral contra a base da obra fica [nao verificado]. O verificador da pista usa `AMBIENTE sha=` para conferir a árvore do run. `falhas.txt:84` (anexo), `bin/pista_certifica.sh:54–56`.

### 2. Onde o SQL pode entrar

Na cópia, `registrar_batida` insere a marca e dispara os receivers síncronos de núcleo, cartório e reconciliador. O núcleo chega ao carregador do histórico pelo julgamento do save. O cartório também pode chegar a `turnos_do_colab` pela grade por turno. O fechamento reaproveita os dias do save e agenda o cálculo via `on_commit`, cujo corpo fica fora da captura deste `TestCase`. `app/ponto/registro_batida.py:181–186,211–218`, `app/ponto/signals.py:19–48,153–157,228–237`, `app/ponto/turnos.py:3072–3084,3107–3118`, `app/ponto/services/cartorio.py:1203–1206`, `app/escala/utils.py:1952,2138–2144`, `app/ponto/services/fechamento.py:1985–2010`, `app/ponto/tests/test_selo_chokepoint_escrita.py:301–309`.

A chamada por célula é `periodos_do_dia(...)`. `_carregar_candidata_da_ata` pode disparar um `SELECT` de `EscalaColaborador` por PK quando recebe `None` e a FK está fria. O caminho de `turnos_do_colab` entrega um mapa, inclusive vazio, e usa `vinculos_por_id.get(...)`. A catraca da cópia registra a candidata como f22. Sua composição, contagens `9/77` e linhas registradas conferiram no censo AST local. A entrada de SQL por item em f24 é [nao verificado]. `app/ponto/turnos.py:1569–1575,1611–1613,1846–1849,1883`, `app/ponto/juiz_batida.py:168–179,202–212`, `app/escala/models.py:1703–1707`, `app/core/tests/test_medida_turno_do_par.py:114–126,525–530,555–575`.

Há um `SELECT` em lote que dá para apontar diretamente. `_carregar_dias_das_batidas` já carrega vínculos com `mais=` para todos os IDs de geradoras das células. Em seguida, sem `escalas_ata` fornecido, `_escalas_da_ata(cids)` consulta novamente `EscalaColaborador` por `colaborador_id__in`, inclusive com janela sem geradora. **Cura na origem:** alimentar o mapa das atas com os candidatos já carregados, mantendo os IDs nomeados pelo `mais=` e a validação de vigência no mesmo juiz. O efeito nos três tetos é [nao verificado]. `app/ponto/turnos.py:1536–1542,1569–1575,3039–3051`, `app/escala/alimentacao.py:148–159,273–288`.

### 3. Qual estado pode variar

**A ordem dos receivers no processo é uma fonte concreta de variação.** `test_03_INVERTIDO_cron_vigia_conta_e_nao_retrata` desconecta núcleo e reconciliador e os reconecta no fim da lista. Se o selo rodar depois no mesmo worker, o cartório pode chegar primeiro: `dias_do_salvamento` encontra a instância sem `_dias_salvamento` e faz o julgamento. Depois o núcleo chama `julgamento_do_salvamento` diretamente e repete a carga. Na ordem original, o núcleo preenche o memo e o cartório o reutiliza. `app/chamados/tests/test_reconciliador_gatilhos.py:62–75`, `app/ponto/tests/test_c3_ordem_dos_receivers_da_batida.py:34–47`, `app/ponto/signals.py:19–30,97–105,120–129,153–157`, `app/ponto/turnos.py:3107–3118`.

Na cópia, essa passagem repetida tem quatro pontos de `SELECT` para um histórico não vazio: batidas apuráveis, células da janela, vínculos candidatos e vínculos das atas. Isso identifica o trabalho duplicado pelo código. A ordem efetiva, a distribuição dos workers, outro cache por processo e o saldo líquido no job são [nao verificado]. A cura desse vazamento fica no teste que reordena os receivers: isolar temporariamente seus efeitos, preservando a ordem do `post_save`. `app/ponto/turnos.py:2992–2997,3016–3032,3039–3043,1536–1542`, `app/escala/alimentacao.py:73–77,148–159`, `app/core/runner_quarentena.py:41–45,89–93`, `app/chamados/tests/test_reconciliador_gatilhos.py:62–75`.

**O relógio também entra na fixture.** `setUpTestData` planta o dia e a âncora em `localdate() - 2`; a entrada é às 07h e a órfã fica dois dias antes dela. O caso FICA planta a célula e o chamado fora da captura e confirma depois que o chamado ficou vivo. A data absoluta pode mudar entre runs; a fase relativa à âncora é fixa. O runner aceita `CONGELAR_EM`. O relógio efetivo e seu efeito na contagem desses jobs são [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:325–341,380–387,404–414,501–529`, `app/core/runner_quarentena.py:98–105`.

**C8.** Os comentários ao lado de `26/32/148` justificam custos anteriores. Para estes excessos, a causa e o custo necessário continuam [nao verificado]. C8 exige a justificativa escrita ao lado do número e manda retirar o custo em caso de dúvida. **Manter os tetos.** `app/ponto/tests/test_selo_chokepoint_escrita.py:110,277,296`, `PLANO_PISCADA.md:10–15`.

## 04/12 21:07 · sessao 1f458df8492b · RESOLVER-F1 · construtor · origem=Code

**RESOLVER-F1 c9 bloqueada por uma decisão de regra.** No #25844, a vinculada `E 21:00` acendeu a volta, mas a resposta foi `20:01`. A tolerância de ±20 minutos reprova esse caso, que está entre os vínculos a preservar. No #27212, o mesmo critério aprova `S 12:00` embora a saída de intervalo siga apagada. Reproduzi os dois resultados em memória e deixei a cura pendente. [Relatório e censo de leitores](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:4)

O **RED na base** confirmou `PLANTIO_SEM_TS` e falhou pelo motivo esperado: a vinculada `S` devolveu `True` para uma pergunta de volta `E`. O controle `E` e os dois controles existentes de `SLOT` passaram. No experimento em memória, retirar apenas o filtro de tipo e manter a janela de hora fez o caso `S` falhar de novo. Suíte completa e certificação [nao verificado]. [Teste](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/tests/test_sentinela_volta5_sem_banco.py:59) [nao verificado]

Entreguei o [relatório](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:1) e a [mensagem de commit](/home/ronald/wt-codex-resolver-f1-124621/app/msg_c9.txt:1). [nao verificado]

## 04/12 21:03 · sessao 4a6f51cf191c · RAZAO-DA-SOBRA · leitura · origem=Code

RESUMO: vermelho | proximo: integrar o recálculo mensal à cerca E4B | onde: app/chamados/services/foto_e4b.py:75  
leis lidas: LEI-AKITA (`CLAUDE.md:11–28,39–45`), L-007/L-110/L-113/L-123 (`app/docs/LEIS.md:65,136,155,144`), RAZAO-1/2 e ESPELHO-ONLINE (`app/docs/CORTES.md:657–661`), CINCO-RESPOSTAS-0412-1815 item 3 (`app/ponto/services/fechamento.py:1956–1978`, `app/ponto/registro_batida.py:217–223`) e cerca E4B (`app/docs/FIO-E0-V4-E4B-c4.txt:52–62`).

### 1. Causa

**`_rodar` não executa e não levanta exceção nesse teste.** A cerca inspeciona os callbacks inscritos desde o início da tentativa. Ela compara a identidade do código com o censo, que não contém `_rodar`, registra `efeito_pos_commit:<nome>` e pula o callback. O comando imprime `bang:`, desfaz o savepoint e retira os callbacks do dia. Uma exceção do ato seguiria o caminho `recusa:<tipo>`. A exceção do anexo é a `AssertionError` da pré-condição. `app/chamados/services/foto_e4b.py:46–84`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:375–378,403–433`, `app/chamados/tests/test_e4b_c4_orm.py:489–492`.

**O agendamento vem da relavra da célula durante o ato.** O `setUp` fornece colaborador ativo, vínculo 5x2 e janela de 21/08 a 20/09. O teste prepara o vizinho de 02/09 com `FURO_PARCIAL`, entrada de 07:00 apagada, protesto cobravel, nenhuma pergunta e K6 falso. A lavra de preparação ocorre antes da fatia da fila que a cerca inspeciona. Dentro do ato, a fábrica emite a pergunta, o c2 abre o chamado do dia e o `post_save` aciona o cartório. A lavra do cartório e o carimbo de precedência podem salvar a ata por `salvar_e_emitir`, que agenda o mensal. Qual `save` inscreveu o primeiro callback e quantos foram inscritos ficam **[nao verificado]**. `app/chamados/tests/test_e4_backfill.py:27–30,44–81,94–106`, `app/chamados/tests/test_e4b_c4_orm.py:429–455,480–481`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:165–166,375–378`, `app/chamados/services/fabrica_da_celula.py:160–174,217–219`, `app/chamados/services/disputa_emissao.py:453–474`, `app/chamados/reconciliador.py:1049–1061`, `app/chamados/signals.py:195–224`, `app/ponto/services/cartorio.py:1960–1987,2181–2183`, `app/ponto/portas/celula.py:994–1009,1225–1260`, `app/ponto/services/fechamento.py:2009–2022`.

**A causa na cópia é o contrato entre o agendamento coberto pela c15n e a cerca E4B.** O selo da c15n exercita precisamente a lavra isolada que enfileira o mensal. A cópia veio sem metadados Git. O diff `0d867ae71..beb61243f`, a atribuição ao commit exato de c15n ou c16, o resultado na base e eventual contribuição do ambiente ficam **[nao verificado]**. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:227–240`, `app/ponto/portas/celula.py:994–1009`, `app/chamados/services/foto_e4b.py:51–80`.

### 2. Cura na origem

**A linha 1152 desta cópia atribui `horas_falta`.** O juiz dos turnos abertos entra nas linhas 1154–1160. Nenhuma dessas atribuições participa do veto da fila. A opção (a) que o código vincula a CINCO-RESPOSTAS é o pós-commit da batida, para preservar o fato gravado se a lavra falhar. O texto autônomo do aval da opção (a) da RAZAO fica **[nao verificado]**. `app/ponto/services/fechamento.py:1147–1160`, `app/chamados/services/foto_e4b.py:67–80`, `app/ponto/registro_batida.py:217–223`.

**Proposta:** declarar na porta do mensal um efeito identificável pelo tipo, com colaborador e alcance explícitos. Para o E4B, conferir o alvo e K6 pelo seletor canônico e executar o mesmo `recalcular_fechamento_mes`, com propagação de falha, dentro do savepoint e antes da foto final. Adquirir a trava de Empresa antes de C no topo do lote. Liberar `_rodar` diretamente faria o mensal pedir Empresa depois de o E4B já ter tomado C e usaria o tratamento de falha do callback comum. O pós-commit das portas comuns segue pela mesma escrita, e o rollback existente do E4B cobre a tentativa inteira. Essa integração é proposta de código **[nao verificado]** em ORM. `app/ponto/services/fechamento.py:556–581,1752–1783,2009–2055`, `app/folha/export.py:599–611`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:239–256,360–366,403–433`.

**Quem mais lê ou usa essa fronteira:** batida, geração/lavra de célula, HE e validação chamam `recalcular_por_evento`. A foto E4B lê `FechamentoMensal`, `DiaPago` e `fechamento_lido`. Cartão/espelho e PDF consomem os totais publicados, e a classificação da folha lê `turnos_abertos` para a trava de aprovação. `app/ponto/registro_batida.py:220–223`, `app/ponto/portas/celula.py:881–889,994–1009`, `app/ponto/portas/he.py:250,549`, `app/chamados/services/validacao.py:642,813`, `app/chamados/services/foto_e4b.py:288–290,324–333`, `app/relatorios/cartao_pela_celula.py:50–72,325–354`, `app/relatorios/pdf_espelho.py:519–526`, `app/folha/export.py:934–940`.

### 3. O teste está certo pela regra? [nao verificado]

**Sim.** O vizinho cobra uma pergunta pela fábrica na competência aberta do lote. A cascata para 10/2026 foi injetada só no primeiro dia. O teste exige que o vizinho saia do `sem_porta` e que sua pergunta persista com chamado de destino. Assim, `_Desfaz` não pode mascarar a falta de rollback do primeiro dia. O mensal pós-commit atualiza a projeção da competência aberta e sua integração precisa respeitar a cerca, sem transformar o agendamento em veto à emissão legítima. `app/chamados/tests/test_e4b_c4_orm.py:438–455,463–478,483–510`, `app/chamados/services/foto_e4b.py:145–163`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:438–461`, `app/ponto/services/fechamento.py:1956–1978`.

Conteúdo de `r.md` entregue nesta resposta por causa do sandbox somente leitura.

## 04/12 21:03 · sessao 15b709206657 · OS6-BOTAO-DO-DIA · leitura · origem=Code

RESUMO: bloqueia 15 | proximo: curar os seis pontos da obra e repetir a inteira | onde: app/chamados/services/tarefa_do_dia.py:1190  
leis lidas: LEI-AKITA (`CLAUDE.md:8`), cura na origem e selos (`.claude/skills/cura-e-selos/SKILL.md:11`), veredito da suíte (`.claude/skills/suite-e-pistas/SKILL.md:38`), padrões da casa (`app/docs/PLANO-PADROES.md:61`) e fonte única na UI (`app/docs/LEIS-UI.md:23`).

Os **15 blocos do anexo, 13 FAIL e 2 ERROR**, têm causa no diff da obra, distribuída pelos seis pontos abaixo. Comparei os arquivos das cópias de `0a1b59ab1`, `a8067cc31` e `54f9b267e`. A base e a main coincidem nos trechos que determinam estas falhas. Nenhum dos 15 foi atribuído a vermelho herdado, correção exclusiva da main ou infra. O resultado de uma execução na base ou na main é [nao verificado]. `app/chamados/services/tarefa_do_dia.py:1190`, `app/templates/chamados/painel_gestao.html:502`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:414`, `app/colaboradores/tests/test_retrato_no_drawer.py:49`, `app/folha/tests/test_os6_botao_do_dia_c3.py:153`, `app/chamados/tests/test_e3_r3_c14_sem_banco.py:148`.

O conteúdo de `r.md` está nesta resposta. A cópia está em modo somente leitura. A gravação pelo invólucro da sessão é [nao verificado]. `bin/codex_pergunta.sh:988`, `bin/codex_pergunta.sh:999`.

### Causas e linhas a curar

1. **Oito falhas — `dia_do_turno` entrou na projeção de `validar` e `decidir`.** Na base e na main, `porta_da_tarefa` transporta o campo quando `resolver_dia` está na ação ou nas instâncias (`app/chamados/services/tarefa_do_dia.py:888` nas duas árvores). A obra ampliou a condição em `app/chamados/services/tarefa_do_dia.py:1190`. Nos oito dicionários do anexo, `alvo` já coincide e a única diferença é a data extra. **Cura:** preservar o contrato da projeção em `:1190` e levar o dia do turno já julgado ao C19 como entrada explícita. O C19 usa o turno para localizar a pergunta e a data civil para identificar a oferta. Manter as comparações integrais dos dicionários. **Padrão:** *Parallel Change / Expand-Contract*. `app/chamados/services/tarefa_do_dia.py:1014`, `app/chamados/services/tarefa_do_dia.py:1043`, `app/chamados/services/fio.py:432`, `app/docs/GLOSSARIO.md:19`.

2. **Dois blocos — a sonda da Central chama a assinatura antiga.** A base e a main recebem três argumentos e fazem o `fetch` com o endereço montado no abridor (`app/templates/chamados/painel_gestao.html:498` e `:531` nas duas árvores). Na obra, `abrirFio` retorna sem carregar o fragmento quando falta o quinto argumento. A sonda ainda passa três. O primeiro selo encontra zero seletores e o mutante cai ao ler `[0]` na tela sadia. **Cura:** em `app/chamados/tests/test_bo_rotulo_encerrado.py:380`, passar `null` para a pergunta e o `rota_modal` já obtido por `reverse` como quinto argumento. Preservar o teste do seletor e da mutação no HTML carregado. **Padrão:** fonte única para o endereço e *selo* que exerce o abridor real. `app/templates/chamados/painel_gestao.html:502`, `app/templates/chamados/painel_gestao.html:536`, `app/chamados/tests/test_bo_rotulo_encerrado.py:353`, `app/chamados/tests/test_bo_rotulo_encerrado.py:416`, `app/chamados/tests/test_bo_rotulo_encerrado.py:464`, `app/docs/GLOSSARIO.md:11`, `app/docs/GLOSSARIO.md:15`.

3. **Dois blocos — importações ficaram para trás na migração das portas de vínculo.** `_link_da_retencao` existe na base e na main (`app/folha/portas_retencao.py:145` nas duas árvores). A obra deixou a referência antiga e acrescentou `link_do_destino_da_data` no mesmo import. O `ImportError` para no primeiro nome e o selo global acusa os dois. **Cura:** migrar `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:414`, `:418` e `:423` para `destino_antigo_da_retencao` e `destino_da_data`, com `link_do_endereco` nos dois caminhos. Manter as verificações do endereço exato e da ausência da chave `abrir`, que seleciona o drawer. **Padrão:** *Parallel Change / Expand-Contract*. `app/core/tests/test_contract_import_local_resolve.py:93`, `app/chamados/services/tarefa_do_dia.py:956`, `app/chamados/services/tarefa_do_dia.py:1070`, `app/chamados/services/tarefa_do_dia.py:1157`, `app/templates/folha/_retrato_o_que_fazer.html:72`, `app/docs/GLOSSARIO.md:19`.

4. **Uma falha — a renderização de referência omite `retrato_dias`.** A obra passou a fornecer a chave na view e a iterá-la no partial. `_bloco` ainda recorta o contexto pela lista antiga. O HTML do anexo mostra a diferença de espaços emitidos pelo laço mesmo sem rótulo visível. Na base e na main, o partial vai das portas à legenda sem esse laço (`app/templates/folha/_retrato_o_que_fazer.html:89` nas duas árvores). **Cura:** incluir `retrato_dias` em `app/colaboradores/tests/test_retrato_no_drawer.py:49`, para o render de referência usar o mesmo contexto do `include`. Preservar as duas asserções byte a byte. **Padrão:** *selo* sobre a composição real do painel. `app/colaboradores/views.py:1061`, `app/templates/colaboradores/partials/painel_colaborador.html:26`, `app/templates/folha/_retrato_o_que_fazer.html:85`, `app/colaboradores/tests/test_retrato_no_drawer.py:165`, `app/colaboradores/tests/test_retrato_no_drawer.py:192`, `app/docs/GLOSSARIO.md:15`.

5. **Uma falha — Ruff B023 na fixture nova.** O Ruff executou e apontou a captura de `user`, variável reatribuída no laço. **Cura:** vincular o usuário da iteração em `app/folha/tests/test_os6_botao_do_dia_c3.py:153`, por exemplo com `lambda tela, user=user: pode(user, tela)`. Preservar os três casos de permissão e a regra B023. **Padrão:** contrato estrutural de esmeril. `app/folha/tests/test_os6_botao_do_dia_c3.py:142`, `app/folha/tests/test_os6_botao_do_dia_c3.py:148`, `app/core/tests/test_contract_esmeril.py:24`, `app/ruff.toml:5`, `app/docs/GLOSSARIO.md:14`.

6. **Uma falha — o selo de `Decidir no fio` lê a foto sem usuário.** Na base e na main, o caso esperava o link genérico (`app/chamados/tests/test_e3_r3_c14_sem_banco.py:146` nas duas árvores). A obra passou a exigir dois links datados da Central. A fixture simula disponibilidade do cartão na lavra, mas na leitura chama `portas_retrato()` sem `usuario`. O portão da foto recusa os cartões com `usuario=None`, o que explica `[]`. **Cura:** em `app/chamados/tests/test_e3_r3_c14_sem_banco.py:148`, fornecer um gestor DP e preparar na fixture sem banco o chamado `101` do colaborador `7` e sua permissão de ação. Preservar o portão real e as asserções dos dois rótulos, das duas datas e do endereço. **Padrão:** porta que aplica a decisão de acesso. `app/chamados/tests/test_e3_r3_c14_sem_banco.py:141`, `app/chamados/tests/test_e3_r3_c14_sem_banco.py:151`, `app/folha/retrato_folha.py:1060`, `app/chamados/services/tarefa_do_dia.py:987`, `app/chamados/services/tarefa_do_dia.py:1144`, `app/chamados/services/tarefa_do_dia.py:1152`, `app/folha/tests/test_os6_botao_do_dia_c2.py:115`, `app/docs/GLOSSARIO.md:33`.

### Tabela final — 15 de 15

| Teste | Causa | Arquivo:linha da prova | [nao verificado]
|---|---|---|
| `test_MORDE_js_que_reescreve_opcao_derruba_o_selo` (`hospedeira`) | Diff da obra · abridor sem `href`, seletor ausente | `app/chamados/tests/test_bo_rotulo_encerrado.py:464`, `app/templates/chamados/painel_gestao.html:502` |
| `test_porta_do_vinculo_da_retencao_vai_pelo_drawer` | Diff da obra · importações obsoletas | `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:414` |
| `test_MORDE_cada_tela_mostra_o_rotulo_do_mapa` (`modal_fio` em `painel_gestao`) | Diff da obra · abridor sem `href`, zero seletores | `app/chamados/tests/test_bo_rotulo_encerrado.py:380`, `app/chamados/tests/test_bo_rotulo_encerrado.py:416`, `app/templates/chamados/painel_gestao.html:502` |
| `test_v8_R4_encerrada_ancora_externa` | Diff da obra · `dia_do_turno` extra | `app/chamados/tests/test_e3_portas_tarefa.py:261`, `app/chamados/services/tarefa_do_dia.py:1190` |
| `test_v8_R8_escritor_real_sem_celula_dia_forte` | Diff da obra · `dia_do_turno` extra | `app/chamados/tests/test_e3_portas_tarefa.py:299`, `app/chamados/services/tarefa_do_dia.py:1190` |
| `test_v8_R9_ancora_com_nao_sei` | Diff da obra · `dia_do_turno` extra | `app/chamados/tests/test_e3_portas_tarefa.py:308`, `app/chamados/services/tarefa_do_dia.py:1190` |
| `test_so_a_fila_sem_pergunta_e_chamado` | Diff da obra · `dia_do_turno` extra | `app/chamados/tests/test_o261e_f5b_juiz_porta.py:178`, `app/chamados/services/tarefa_do_dia.py:1190` |
| `test_com_a_competencia_o_painel_SO_cresce_o_BLOCO` | Diff da obra · contexto de referência incompleto | `app/colaboradores/tests/test_retrato_no_drawer.py:49`, `app/colaboradores/tests/test_retrato_no_drawer.py:192`, `app/colaboradores/views.py:1061` |
| `test_ruff_zero` | Diff da obra · B023, captura de `user` no laço | `app/core/tests/test_contract_esmeril.py:24`, `app/folha/tests/test_os6_botao_do_dia_c3.py:153` |
| `test_MORDE_todo_nome_importado_existe_no_modulo` | Diff da obra · dois nomes sem exportação | `app/core/tests/test_contract_import_local_resolve.py:93`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:414` |
| `test_RED_projecao_publica_rotulo_nao_sei` | Diff da obra · `dia_do_turno` extra | `app/chamados/tests/test_e3_portas_tarefa.py:446`, `app/chamados/services/tarefa_do_dia.py:1190` |
| `test_RED_drawer_da_folha_nao_publica_validar_para_residual_decidir` | Diff da obra · fixture sem usuário para o portão da foto | `app/chamados/tests/test_e3_r3_c14_sem_banco.py:148`, `app/chamados/services/tarefa_do_dia.py:1152` |
| `test_v8_R4_encerrada_externa_e_leitores` | Diff da obra · `dia_do_turno` extra | `app/chamados/tests/test_e3_portas_tarefa.py:563`, `app/chamados/services/tarefa_do_dia.py:1190` |
| `test_v8_R8_sem_celula_dia_forte` | Diff da obra · `dia_do_turno` extra | `app/chamados/tests/test_e3_portas_tarefa.py:612`, `app/chamados/services/tarefa_do_dia.py:1190` |
| `test_v8_R9_ancora_com_desconhecimento` | Diff da obra · `dia_do_turno` extra | `app/chamados/tests/test_e3_portas_tarefa.py:624`, `app/chamados/services/tarefa_do_dia.py:1190` |

## 04/12 21:02 · sessao a3859394d6ea · - · - · origem=Ronald (tmux)

A falha ocorre na cerca E4B. `medir_callbacks` classifica pela identidade do código e recusa `_rodar` antes de `callback()`. O comando converte a recusa em `bang:` e desfaz o savepoint desse dia. O ramo de exceção do comando produziria `recusa:<classe>`. [foto_e4b.py](/home/ronald/codex_ws/beb61243f219d31ccd7bc84c458e881a96f4aa21/app/chamados/services/foto_e4b.py:67) · [backfill_fio_morto_e4b.py](/home/ronald/codex_ws/beb61243f219d31ccd7bc84c458e881a96f4aa21/app/chamados/management/commands/backfill_fio_morto_e4b.py:406)

A pergunta da fábrica pode criar um chamado pelo c2 e acionar o cartório. A fixture planta a ata sem precedência e a porta do cartório pode gravá-la. Ao salvar os campos de ata ou veredito, a porta da célula agenda `_rodar` para a competência aberta. A linha fornecida comprova o callback registrado durante a tentativa. Qual gravação o registrou primeiro fica [nao verificado]. [test_e4_backfill.py](/home/ronald/codex_ws/beb61243f219d31ccd7bc84c458e881a96f4aa21/app/chamados/tests/test_e4_backfill.py:72) · [disputa_emissao.py](/home/ronald/codex_ws/beb61243f219d31ccd7bc84c458e881a96f4aa21/app/chamados/services/disputa_emissao.py:462) · [chamados/signals.py](/home/ronald/codex_ws/beb61243f219d31ccd7bc84c458e881a96f4aa21/app/chamados/signals.py:195) · [cartorio.py](/home/ronald/codex_ws/beb61243f219d31ccd7bc84c458e881a96f4aa21/app/ponto/services/cartorio.py:2178) · [ponto/portas/celula.py](/home/ronald/codex_ws/beb61243f219d31ccd7bc84c458e881a96f4aa21/app/ponto/portas/celula.py:994)

A cura proposta é declarar o evento de recálculo da célula na porta que o agenda, com identidade verificável e escopo de colaborador e competência. A cerca preserva-o para depois do commit somente no dia aceito, descarta-o no rollback e segue vetando callbacks desconhecidos. O escritor único revalida o escopo e o estado da competência sob Empresa → Colaborador. Autorizar o `_rodar` inteiro no grupo que roda dentro do savepoint inverteria a ordem de travas, pois o comando já segura Colaborador, além de autorizar os outros usos do callback. [backfill_fio_morto_e4b.py](/home/ronald/codex_ws/beb61243f219d31ccd7bc84c458e881a96f4aa21/app/chamados/management/commands/backfill_fio_morto_e4b.py:239) · [fechamento.py](/home/ronald/codex_ws/beb61243f219d31ccd7bc84c458e881a96f4aa21/app/ponto/services/fechamento.py:1970) · [fechamento.py](/home/ronald/codex_ws/beb61243f219d31ccd7bc84c458e881a96f4aa21/app/ponto/services/fechamento.py:2028)

O endereço `fechamento.py:1152` nesta cópia atribui `horas_falta`. O juiz da sobra entra em `:1154–1160`, onde determina `turnos_abertos`. Alterar esse cálculo não altera a classificação do callback. O gravado alimenta cartão, espelho, PDF e as travas de aprovação no TXT. A foto E4B lê mensal e `DiaPago` gravados mais a derivação online. [fechamento.py](/home/ronald/codex_ws/beb61243f219d31ccd7bc84c458e881a96f4aa21/app/ponto/services/fechamento.py:1152) · [cartao_pela_celula.py](/home/ronald/codex_ws/beb61243f219d31ccd7bc84c458e881a96f4aa21/app/relatorios/cartao_pela_celula.py:50) · [espelho.py](/home/ronald/codex_ws/beb61243f219d31ccd7bc84c458e881a96f4aa21/app/ponto/services/espelho.py:1332) · [pdf_espelho.py](/home/ronald/codex_ws/beb61243f219d31ccd7bc84c458e881a96f4aa21/app/relatorios/pdf_espelho.py:519) · [folha/views.py](/home/ronald/codex_ws/beb61243f219d31ccd7bc84c458e881a96f4aa21/app/folha/views.py:186) · [foto_e4b.py](/home/ronald/codex_ws/beb61243f219d31ccd7bc84c458e881a96f4aa21/app/chamados/services/foto_e4b.py:324)

O teste deve continuar exigindo que o vizinho legítimo pouse e que a cascata para a competência seguinte seja revertida isoladamente. O mensal pós-commit é consequência de um dia aceito. Sem um vizinho aceito, `_Desfaz` reverte o lote inteiro e encobre a falta do rollback diário que o teste procura. [test_e4b_c4_orm.py](/home/ronald/codex_ws/beb61243f219d31ccd7bc84c458e881a96f4aa21/app/chamados/tests/test_e4b_c4_orm.py:480) · [backfill_fio_morto_e4b.py](/home/ronald/codex_ws/beb61243f219d31ccd7bc84c458e881a96f4aa21/app/chamados/management/commands/backfill_fio_morto_e4b.py:434)

## 04/12 21:02 · sessao 6038e594f6cb · - · - · origem=Ronald (tmux)

A exceção observada foi `AssertionError` na exigência `-> resolvido`. A cerca viu `_rodar` na fila, classificou sua identidade como efeito pós-commit desconhecido e pulou sua execução. O comando imprimiu `bang`, reverteu o savepoint e retirou a tentativa da fila. Uma exceção lançada pelo ato teria produzido `recusa:<tipo>`. `app/chamados/tests/test_e4b_c4_orm.py:492`, `app/chamados/services/foto_e4b.py:51–80`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:403–433`.

Durante o vizinho, a fábrica pode emitir pergunta, o c2 abre o chamado devido ao protesto cobrável, o `post_save` rejulga a célula e a lavra da ata ou veredito agenda o mensal. A precedência também passa pela mesma porta de gravação. A inscrição do preparo ocorreu antes do corte da fila por dia. Qual save exato e quantos callbacks foram inscritos ficam [nao verificado]. `app/chamados/tests/test_e4b_c4_orm.py:429–455`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:165–166,375–378`, `app/chamados/services/disputa_emissao.py:453–474`, `app/chamados/reconciliador.py:1004–1009,1049–1061`, `app/chamados/models.py:1045`, `app/chamados/signals.py:195–224`, `app/ponto/services/cartorio.py:2169–2183`, `app/ponto/portas/celula.py:994–1009,1249–1260`, `app/ponto/services/fechamento.py:2009–2022`.

A incompatibilidade no código coincide com o comportamento selado pela c15n. Diff entre os hashes, execução na base e causa ambiental [nao verificado]. O registro histórico aponta ORM verde em `d2d753c20`, onde a falha anterior de fixture fora corrigida com `FURO_PARCIAL`. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:227–240`, `app/docs/RELATO.md:5617,5642,5650`.

Preservar a regra do mensal significa declarar a origem e o alcance real do efeito do ramo `somente_aberta`, manter o escritor existente e conferir sujeito, competência e K6. A foto já deriva o mensal online, mas o escritor também persiste `DiaPago`, e a antiguidade da foto ou uma entrega concorrente podem importar. Executar `_rodar` cru dentro da cerca inverteria a ordem Empresa → Colaborador, pois o lote adquire Colaborador primeiro. A linha 1152 da cópia atribui `horas_falta`. `app/ponto/services/fechamento.py:1152,1265–1279,1326–1351,1965–1966,2028–2056`, `app/chamados/services/foto_e4b.py:324–333`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:239–257`, `app/folha/export.py:599–611`.

O vizinho aceito continua necessário para a prova. Com os dois dias recusados, `_Desfaz` reverte o lote e mascara a falta do rollback exclusivo do dia. A mudança do mensal deve preservar a pergunta válida do vizinho e o veto da cascata de outubro. `app/chamados/management/commands/backfill_fio_morto_e4b.py:412–459`, `app/chamados/tests/test_e4b_c4_orm.py:483–510`.

## 04/12 21:02 · sessao 5eb00fa12d9d · - · - · origem=Ronald (tmux)

A pré-condição `-> resolvido` continua correta. O vizinho está na competência aberta do lote, tem `FURO_PARCIAL` com protesto cobravel e entrada de 07:00 apagada, e começa sem pergunta viva. A cascata para 10/2026 foi injetada apenas no dia anterior. `app/chamados/tests/test_e4_backfill.py:27`, `app/chamados/tests/test_e4b_c4_orm.py:429`, `app/chamados/tests/test_e4b_c4_orm.py:444`, `app/chamados/tests/test_e4b_c4_orm.py:463`.

O teste exige que a pergunta do vizinho persista com chamado de destino justamente para impedir que `_Desfaz` mascare a ausência do rollback por dia. O comando chama a fábrica, admite somente mudanças de alcance determinado na competência aberta e marca `resolvido` quando o dia sai do `sem_porta`. O mensal pós-commit é consequência da lavra da célula, pelo escritor único, e não altera essa regra de decisão. `app/chamados/tests/test_e4b_c4_orm.py:492`, `app/chamados/tests/test_e4b_c4_orm.py:495`, `app/chamados/tests/test_e4b_c4_orm.py:500`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:165`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:438`, `app/chamados/services/foto_e4b.py:145`, `app/ponto/services/fechamento.py:1956`, `app/ponto/portas/celula.py:994`.

A cerca identifica `_rodar` na fila por identidade de código, registra a recusa e desfaz o dia, removendo seus callbacks. `_rodar` não executa nesse caminho. A `AssertionError` do anexo é a da expectativa do teste. `app/chamados/services/foto_e4b.py:67`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:417`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:429`, `app/chamados/tests/test_e4b_c4_orm.py:492`.

Acrescentar `_rodar` à lista de callbacks executados pela cerca inverteria a ordem de travas Empresa → Colaborador, pois o comando já segura Colaborador quando faz a medição. A foto já lê o efeito monetário online pela autoridade canônica. Uma integração pós-commit precisa identificar e conferir explicitamente o alcance do evento, preservar a recusa de callbacks desconhecidos e a retirada do evento de qualquer savepoint desfeito. `app/chamados/management/commands/backfill_fio_morto_e4b.py:239`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:360`, `app/ponto/services/fechamento.py:2036`, `app/chamados/services/foto_e4b.py:324`, `app/chamados/services/foto_e4b.py:72`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:429`.

Leis lidas para o relatório: L-007, L-092, L-110, L-113, L-123, L-127, cortes RAZAO-1/2, ESPELHO-ONLINE e CINCO-RESPOSTAS-0412-1815 item 3, registrado no escritor. `app/docs/LEIS.md:65`, `app/docs/LEIS.md:125`, `app/docs/LEIS.md:136`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:148`, `app/docs/LEIS.md:155`, `app/docs/CORTES.md:657`, `app/docs/CORTES.md:658`, `app/docs/CORTES.md:661`, `app/ponto/services/fechamento.py:1965`. O `:1152` desta árvore atribui `horas_falta`, enquanto a opção (a) de CINCO-RESPOSTAS é mencionada no agendamento da batida. O texto autônomo do aval e o resultado na base seguem [nao verificado]. `app/ponto/services/fechamento.py:1152`, `app/ponto/registro_batida.py:217`.

## 04/12 20:59 · sessao 50b49cbc33a4 · RESOLVER-F1 · censo · origem=Code

RESUMO: achado 1 | proximo: corrigir a prova por vinculo e conferir o diff da base | onde: app/chamados/juizes.py:825  
leis lidas: L-007, L-020, L-025, L-032, L-099, L-110 e L-130 (`app/docs/LEIS.md:65,71,76,80,122,136,151`), cortes Resolver (`app/docs/CORTES.md:638,652,661`), DECLARADO-X-GRAVADO e F5 CONTRATO-V2 item 5 (`app/docs/PROMPTS.md:2175,2789`), PERGUNTA-RESPONDIDA-E-MARCO-ACESO (`app/docs/PROMPTS.md:1442,1445`), registros do CONTRATO-RESOLVER-REDUZIDO-V2 e do MAPA (`app/docs/BACKLOG.md:2110,2451`), mapa de materialização da cópia (`app/docs/MAPA/chamado.md:64–78`).

### 1. Por que o SLOT sumiu

**Na obra, a condição efetiva para produzir `SLOT` é o derivador entregar um `ts`.** A foto passada ao plantio inclui `celula_id` e a resposta vigente. Em `app/chamados/juizes.py:423`, `if ts is None:` leva a `PLANTIO_SEM_TS` na linha 426 quando há resposta elegível. A linha 427 retorna `SLOT` com `ts` e tipo. Só depois o juiz consulta as testemunhas, em `app/chamados/juizes.py:817–827,849–878`.

Para as 168 linhas, o anexo mostra `slot_fonte=juiz`, `plantio_ts` e `slot_ts` vazios. São **136** mensagens de marco oposto e **32** de hora inválida. Para intervalo com célula e texto elegível, `app/chamados/services/materializacao.py:704–712` recusa quando `_div or (_tm is not None and _tm != _tipo)`. O outro retorno sem instante vem do parse, nas linhas 714–719. A lista `candidatas_janelas=[]` fica vazia por construção quando o slot inexiste. `obra_168.tsv:2–169`, `app/chamados/management/commands/medir_ramo_slot_celula.py:119–126,157–159`.

**Antes:** o trecho completo da base tem 99 linhas, todas com `SLOT` e `slot_ts` preenchido, sendo 97 `slot_sem_lastro` e 2 `slot_janela`. A linha 101 começa com `slot_sem_lastro` e termina no meio do timestamp. A linha `870` registrada no TSV é a do **retorno**, conforme o coletor. A cópia está sem metadados Git, então a **condição textual anterior, sua linha exata e eventual mudança de ordem no diff** ficam [nao verificado]. O dado demonstra que a entrada do ramo mudou de resultado, de `SLOT` para `PLANTIO_SEM_TS`, nas linhas comparáveis. Uma guarda nova de lastro na célula como condição para produzir `SLOT` fica [nao verificado]. `base_168_curto.tsv:2–101`, `app/chamados/management/commands/medir_ramo_slot_celula.py:20–45,103–110`, `app/chamados/juizes.py:421–427`.

### 2–3. Casos pela regra, contagem e dono

| Grupo | Caso pela regra | Contagem e classificação |
|---|---|---|
| **`destino` — 110 `sim`** | **#12426**, célula de 17/08, escala 6×1, volta **E 17:00** apagada na ata. Resposta **20:00**, hora do marco de saída **S**, onde a ata mostra luz às 20:00. O plantio da resposta oposta é recusado. Na foto de 04/12, o destino está `fechado` e o dia está fora da janela viva de **20/10 a 20/12**. O item 5 do F5 autoriza `sim` por destino encerrado nessa situação. `obra_168.tsv:32`, `app/docs/PROMPTS.md:2175,2789`, `app/ponto/janelas.py:10–33,60–72`, `app/chamados/juizes.py:638–676,849–860`. | **110/110** sem slot, sem batida vinculada, sem trilha de retratação e com destino `resolvido` ou `fechado` fora da janela. **EFEITO COLATERAL CORRETO** para o retorno histórico por destino. A prova física do marco segue a ata. `obra_168.tsv:2–169`, `app/chamados/catalogo/motor.py:30`, `app/chamados/juizes.py:986–1035`, `app/docs/LEIS.md:71`. |
| **`vinculo` — 55 `sim`** | **#23194**, célula de 04/09, escala 5×2, volta **E 13:10** apagada. Resposta **12:00**. A batida vinculada **#91628**, **S 12:00:42**, acende a **saída** do intervalo, e o destino está `em_analise`. O vínculo é real, mas a regra exige prova do marco que a pergunta cobra. O retorno pelo vínculo deveria ser **`nao`** nesse caso. `obra_168.tsv:64`, `app/chamados/juizes.py:786–812,822–828,986–1035`, `app/chamados/tests/test_selo_batida_com_origem.py:87–94`. | **55/55** sem slot e com batida vinculada não retratada. Comparando o tipo e o minuto da vinculada com a luz da lâmpada cobrada, **26** coincidem, **24** têm a lâmpada apagada e **5** têm outra luz na lâmpada. **26 + 24 + 5 = 55. EFEITO COLATERAL ERRADO** no critério do grupo. `exists()` aceita os 55, inclusive os 24 em que a própria ata mostra o marco apagado. Dono **ESTRUTURA**. A linha a curar é `app/chamados/juizes.py:825`, para exigir prova da vinculada no marco da própria pergunta. O desfecho completo das 5 com outra luz fica [nao verificado]. `obra_168.tsv:2–169`, `app/chamados/juizes.py:822–828,986–1035`, `app/docs/LEIS.md:122`. |
| **`sem_lastro` — 3 `nao`** | **#50080**, célula de 25/10, escala 12×36, volta **E 15:00**. A resposta **14:00** coincide com a saída **S**, que a ata mostra às 14:00. A volta tem luz **E 14:55**. Sem slot, vínculo ou trilha, o destino `resolvido` dentro da janela viva é insuficiente para esse retorno. A regra dá **`nao`** nessa avaliação. `obra_168.tsv:159`, `app/docs/PROMPTS.md:2175,2789`, `app/chamados/juizes.py:822–860`. | **3/3** sem slot, vínculo, trilha ou destino elegível. #15542 está `em_analise`, #21300 está `superado` e #50080 está `resolvido` dentro da janela. **EFEITO COLATERAL CORRETO** na recusa pelo ramo medido. Em #21300, a ata também mostra **E 12:00** na própria lâmpada da volta, igual à resposta, com veredito `concorde`. Isso dá concordância pela regra de vitalidade quando a pergunta chega a essa avaliação. O TSV mediu `_pergunta_materializada_de_fato`, e o retorno de `pergunta_viva` fica [nao verificado]. `obra_168.tsv:47,62,159`, `app/chamados/catalogo/motor.py:30`, `app/docs/PROMPTS.md:1442,1445`, `app/chamados/juizes.py:1450–1495,1521–1555`. |

**Total conferido na obra: 110 + 55 + 3 = 168 IDs distintos.** As 165 recusas e os 3 aceites da base são os totais informados no enunciado. Do trecho completo da base, o cruzamento cobre **79 destino + 18 vínculo + 2 sem_lastro = 99**. O impacto completo por ID na base fica [nao verificado]. `obra_168.tsv:2–169`, `base_168_curto.tsv:2–101`, `app/docs/LEIS.md:136`.

O aval da F1 declara a oferta compatível na tela e o fechamento pelo escritor existente. O veto ao plantio de resposta em marco oposto está registrado em DECLARADO-X-GRAVADO. A intenção de mudar o retorno desses três grupos na F1 fica [nao verificado]. O relatório do dono, o contrato integral e o MAPA externo ficaram [nao verificado]. `app/docs/PROMPTS.md:2175,2896,3491`, `app/docs/BACKLOG.md:2110,2451`, `app/docs/CORTES.md:638,652,661`.

### 4. Censo de leitores

- **Seis sítios diretos de `_slot_esperado` na cópia.** Juiz de lastro (`app/chamados/juizes.py:817`), carga em lote (`app/chamados/services/carga_pergunta_viva.py:119,127`), explicador (`app/chamados/services/explicador.py:51–60`), classificação da validação em lote (`app/chamados/services/validacao.py:1330–1335`), vigia de carimbo (`app/chamados/services/vigia_carimbo.py:70–79`) e sonda (`app/chamados/management/commands/medir_ramo_slot_celula.py:116–125`). A exportação de compatibilidade está em `app/chamados/models.py:5352`.
- **A guarda que produz o instante** está no derivador `_ts_tipo_do_plantio`. Além do juiz, leem esse derivador a projeção do par, o estado de aplicação consultado antes do plantio e a própria porta de plantio. `app/chamados/juizes.py:421`, `app/chamados/services/materializacao.py:230,238,947,1498`.
- **O `sim` por vínculo** também chega à lavra e ao backfill do veredito, ao raio-X, ao encerramento por chamado, à checagem pós-plantio, à reconciliação de aprovadas e ao último degrau de vitalidade. `app/chamados/veredito_lavrado.py:264`, `app/chamados/management/commands/backfill_veredito_lavrado.py:105`, `app/chamados/services/raiox.py:211`, `app/chamados/services/disputa_emissao.py:2126`, `app/chamados/services/materializacao.py:2112,2417`, `app/chamados/juizes.py:1609`. Pelo vigia, chega ainda à seleção do passivo e ao censo de fio morto. `app/chamados/services/passivo_validado.py:460`, `app/chamados/services/vigia_fio.py:309`.

Relatório entregue nesta resposta. A cópia está somente leitura, com `r.md` em disco [nao verificado].

## 04/12 20:57 · sessao 1079f67c73d5 · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

Entregues [msg_c15.txt](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/msg_c15.txt:1) e [r.md](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:1). [nao verificado]

Os quatro sítios passaram a ler `competencia_guardada_do_dia`. O plano LISTA/DRY usa só o rótulo da competência. O censo em `app/` encontrou apenas os quatro sítios do laudo. [Fechamento](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/ponto/services/fechamento.py:1752) · [Censo](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:8) [nao verificado]

**Item 3.** Bug reproduzido em memória com destino legado de outra empresa. O apply agora recusa o plantio antes da escrita se faltar a trava de entrega dessa empresa. Incidência em produção [nao verificado]. [Cura](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/management/commands/backfill_fio_morto_e4b.py:170) · [RED](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/test_e4_backfill_porta_c3.py:655) [nao verificado]

**RED-CERTO.** Os três testes falharam sobre c14. Os seis mutantes falharam nas asserções esperadas. [Registro](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:12) [nao verificado]

- Trocar `[1]` por `[0]` classificou 18/08 como agosto livre em vez de setembro guardado. [Teste](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/test_e4c_f8_competencia_guardada_do_dia.py:18) [nao verificado]
- Restaurar a composição manual no plantio, no atomic ou no credor, ou restaurar a derivação local do rótulo no plano, derrubou o selo em cada sítio. [Selo](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/test_e4c_f8_competencia_guardada_do_dia.py:38) [nao verificado]
- Desativar a recusa por falta de trava fez o plantio voltar a chamar o save do destino da outra empresa. [Teste](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/test_e4_backfill_porta_c3.py:655) [nao verificado]

**178 testes sem banco passaram.** Integração ORM, suíte inteira e certificação final [nao verificado]. [Execução local](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:18) [nao verificado]

## 04/12 20:54 · sessao 6fef7e910a56 · GRADE-FONTE-EM-DADOS · construtor · origem=Code

**c16b implementada na cópia.** Entregas em [app/r.md](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/r.md:1) e [app/msg_c16.txt](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/msg_c16.txt:1), com `padrao=projecao reconstruivel`.

Os cinco REDs iniciais deram **6 falhas de asserção e 0 erros**. Os mutantes abaixo também morreram por asserção, com zero erros. `app/r.md:14`

| Bloqueio | Cura e mutante executado |
|---|---|
| 1. Par adulterado | O comparador confere o par contra a Grade da tomada privada. Usar o JSON recebido como referência aceitou a obra trocada. Retirar a checagem de tipo aceitou `true` como contagem. `bin/gerar_inventario.py:486` `bin/tests/test_grade_publicada.py:888` |
| 2. Balde intercalado | Agrupei por balde em ordem de primeira ocorrência, de modo que uma única seção contenha todas as obras que a Grade contou no título. Restaurar o agrupamento consecutivo duplicou `ESPINHA-E (2)`. `bin/placar_grade.py:459` `bin/tests/test_grade_publicada.py:913` |
| 3. TAB na raspagem | Markdown e JSON saem dos mesmos valores raspados. Raspar os dois textos já serializados voltou a divergir para `col1<TAB>IVO`. `bin/gerar_inventario.py:501` `bin/tests/test_grade_publicada.py:926` |
| 4. Idempotência | A identidade publicada usa o carimbo de deploy e o SHA da Grade. Reincluir o UUID privado mudou o JSON entre ciclos idênticos. `bin/gerar_inventario.py:462` `bin/tests/test_grade_publicada.py:938` |
| 5. `--check` | A emissão do RELATO e o `--check` avulso usam o mesmo formato em `logs/INVENTARIO`. Restaurar a lista JSON no modo avulso voltou a dar rc 1. `bin/gerar_inventario.py:602` `bin/tests/test_grade_publicada.py:973` |

Os **três mutantes vivos do ver_c15b** morreram. UUID fixo repetiu a tomada, ignorar só `grade_sha256` aceitou o SHA zerado e trocar `&&` por `;` após o raspador permitiu promoção com rc 1 da raspagem. `app/r.md:24`

**Testes locais:** publicação **54/54**, fonte **41/41**, Placar **37/37**, Inventário **4/4** e `bash -n` aprovado. A Grade da cópia conferiu **469 obras e zero recusas**. A ESPINHA-E leu **77** e emitiu **56**. `app/r.md:32`

`app/.git` e `bin/.git` já apareciam na primeira inspeção do sandbox como montagens `tmpfs` somente leitura. Estado fora do sandbox, inventário do wrapper, certificação pelo Code, verificação pelo Opus, suíte integral e produção [nao verificado]. `app/r.md:36`

## 04/12 20:54 · sessao 9c8bf0937ec6 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

C5 entregue em [r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:1) e [msg_c5.txt](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/msg_c5.txt:1).

**C.** O vigia e o fechador agora leem o mesmo `FURO_MODULES`. O RED mostrou quatro cobranças fecháveis, incluindo `intervalo_pendente`, das quais o filtro antigo via uma. Restaurar o filtro exclusivo de `batida_ausente` reproduziu a falha. `app/ponto/services/lastro.py:241,392`, `app/ponto/tests/test_e4b_c5_sem_banco.py:64`.

**D.** Quatro guardas ganharam prova. Cada alteração abaixo fez falhar o teste correspondente. [nao verificado]

- Remover `dia_encerrado(...)` liberou a retratação com turno vivo. `app/chamados/reconciliador.py:1630`, `app/ponto/tests/test_e4b_c5_sem_banco.py:120`.
- Remover o ramo `cobranca_orfa(...)` ou a chamada a `impedimento_csf` liberou a retratação da cobrança órfã. `app/ponto/supra_juiz.py:568`, `app/chamados/reconciliador.py:1644`, `app/ponto/tests/test_e4b_c5_sem_banco.py:125`.
- Remover a exigência de carimbo de regeneração ou edição liberou a retratação em folga sem reescrita. `app/chamados/reconciliador.py:1619`, `app/ponto/tests/test_e4b_c5_sem_banco.py:132`.
- Omitir `_campos_do_ato` no chamador ou na união de `update_fields` gravou a aprovação sem o período e o decisor. `app/ponto/services/ausencia.py:989,1102`, `app/ponto/tests/test_e4b_c5_sem_banco.py:145`.

**achado — `veredito_via`.** Remover o `continue` para vias diferentes de `cartorio` sobreviveu aos testes e a 112 combinações sintéticas. A porta reserva `cobranca_indevida` ao cartório. Registros fora desse contrato [nao verificado]. `app/chamados/reconciliador.py:1627`, `app/ponto/portas/celula.py:1043-1052`.

**E.**

- **Folga com `marcos_faltantes`.** O ramo `cobranca_indevida` reteve a órfã e o ramo de folga chamou o retratador diretamente. A diferença é de desenho. `app/chamados/reconciliador.py:1641-1651`.
- **«Retratada após a reescrita».** A frase pode ser cronologicamente verdadeira para um chamado criado depois. A nota sai igual para ambos os casos, e o carimbo pode vir de uma mudança de DNA numa folga preexistente. `app/chamados/reconciliador.py:1648-1651`, `app/ponto/portas/celula.py:289-310`.
- **Evento sem savepoint.** Bug [nao verificado]. `abrir` e `criar` mantêm nascimento e evento na mesma transação. O savepoint vizinho atende à volta a vivos. `app/chamados/signals.py:202-223`, `app/chamados/models.py:1039-1048,1155-1167`.

O recorte local sem banco passou com **49 testes**. Suíte inteira e produção [nao verificado]. A certificação cabe ao Code e ao opus verificador. `app/r.md:29`, `CLAUDE.md:224-227`.

## 04/12 20:53 · sessao c52607c72883 · RESOLVER-F1 · censo · origem=Code

RESUMO: achado 168 | proximo: conferir a perda do slot e o lastro dos 168 IDs na saída detalhada da sonda | onde: app/chamados/juizes.py:832  
leis lidas: L-099 `app/docs/LEIS.md:122` e L-110 `app/docs/LEIS.md:136`

**Censo.** `sim → nao`: **102**. `nao → sim`: **169**. Mudou só de ramo ou `ramo_id`: **0**. Ficou igual: **0**. A soma fecha em **271 chaves `tenant/id` distintas**, igual ao universo informado. A correspondência dos IDs com `muda_juiz.tsv` e os hashes das árvores [nao verificado]. `ramo_base_x_obra.tsv:2–272`

### Dono por ramo

| Ramo base → obra | Perguntas | Dono na obra e classificação pela regra |
|---|---:|---|
| `SLOT → SLOT` | **103** | **99 `sim → nao`** saem de `slot_janela` (26) ou `slot_vinculo` (73) e chegam a `slot_sem_lastro`, decidido na prova de janela ou retratação. **4 `nao → sim`** saem de `slot_sem_lastro` e passam pela batida viva na janela (`slot_janela`, 1) ou pelo plantio vinculado na hora do slot (`slot_vinculo`, 3). O grupo permanece no caminho da cura declarada. A origem do lastro na célula do colaborador, por ID, está [nao verificado]. `ramo_base_x_obra.tsv:2–272` · `app/chamados/juizes.py:828` · `app/chamados/juizes.py:877` |
| `SLOT → PLANTIO_SEM_TS` | **168** | **165 `nao → sim`** são decididas pelo destino encerrado que a guarda da janela viva aceita (`plantio_sem_ts_destino`, 110) ou pela existência de batida viva vinculada à pergunta (`plantio_sem_ts_vinculo`, 55). **3 `sim → nao`** chegam ao retorno sem lastro (`plantio_sem_ts_sem_lastro`). **Achado** nas 168: o juiz decide pelo caminho sem slot derivado, fora da cura declarada de lastro pelo slot da célula. A causa da perda do slot por ID está [nao verificado]. `ramo_base_x_obra.tsv:2–272` · `app/chamados/juizes.py:426` · `app/chamados/juizes.py:826` · `app/chamados/juizes.py:860` |

A contagem mede impacto pela L-110. Para conferir a cura pela regra em cada caso, a saída completa da sonda tem `slot_ts`, `slot_tipo`, `batidas_vinculadas`, `candidatas_janelas`, `celula_id` e `ata`. O recorte fornecido traz os retornos e os ramos. `app/docs/LEIS.md:136` · `app/chamados/management/commands/medir_ramo_slot_celula.py:193` · `ramo_base_x_obra.tsv:1`

### IDs dos achados

**`slot_sem_lastro → plantio_sem_ts_destino` (110).** `ramo_base_x_obra.tsv:2–272` · `app/chamados/management/commands/medir_ramo_slot_celula.py:43` · `app/chamados/juizes.py:860`

juliani/10208, juliani/11067, juliani/11732, juliani/11770, juliani/11983, juliani/11988, juliani/12007, juliani/12013, juliani/12037, juliani/12043, juliani/12051, juliani/12054, juliani/12067, juliani/12081, juliani/12088, juliani/12092, juliani/12300, juliani/12426, juliani/12465, juliani/12608, juliani/13029, juliani/13036, juliani/13040, juliani/13044, juliani/13048, juliani/13295, juliani/13319, juliani/14548, juliani/14756, juliani/14897, juliani/14901, juliani/15233, juliani/15557, juliani/15711, juliani/15722, juliani/16037, juliani/16190, juliani/16411, juliani/20841, juliani/20843, juliani/20846, juliani/20849, juliani/20850, juliani/20860, juliani/21093, juliani/22269, juliani/23359, juliani/26103, juliani/26574, juliani/2667, juliani/26738, juliani/26940, juliani/27249, juliani/27393, juliani/27394, juliani/27395, juliani/27396, juliani/27397, juliani/27398, juliani/27471, juliani/27567, juliani/27569, juliani/29373, juliani/29928, juliani/31353, juliani/31464, juliani/32652, juliani/33930, juliani/33931, juliani/33978, juliani/33979, juliani/34040, juliani/3499, juliani/35529, juliani/36073, juliani/36412, juliani/37383, juliani/37384, juliani/38151, juliani/38161, juliani/3828, juliani/38875, juliani/3964, juliani/40199, juliani/4064, juliani/40726, juliani/41013, juliani/42502, juliani/43443, juliani/43630, juliani/43879, juliani/43880, juliani/44046, juliani/44757, juliani/44758, juliani/45221, juliani/45222, juliani/45601, juliani/45819, juliani/45884, juliani/45885, juliani/45991, juliani/4939, juliani/6369, juliani/6373, juliani/7009, juliani/8973, juliani/9310, juliani/9716, juliani/9886.

**`slot_sem_lastro → plantio_sem_ts_vinculo` (55).** `ramo_base_x_obra.tsv:58–265` · `app/chamados/management/commands/medir_ramo_slot_celula.py:30` · `app/chamados/juizes.py:826`

juliani/20883, juliani/23194, juliani/24950, juliani/25140, juliani/25441, juliani/25844, juliani/25863, juliani/26882, juliani/26885, juliani/27212, juliani/27739, juliani/31938, juliani/31942, juliani/32340, juliani/33509, juliani/33585, juliani/33586, juliani/33654, juliani/33727, juliani/33818, juliani/33819, juliani/33956, juliani/34191, juliani/34460, juliani/34672, juliani/35300, juliani/36075, juliani/37232, juliani/37233, juliani/37621, juliani/38967, juliani/40200, juliani/40362, juliani/40757, juliani/41275, juliani/41656, juliani/41978, juliani/42486, juliani/43672, juliani/43843, juliani/44524, juliani/44819, juliani/45046, juliani/46434, juliani/49126, juliani/50801, juliani/51086, juliani/53446, juliani/54583, juliani/54789, juliani/58122, juliani/59061, juliani/59123, juliani/61136, juliani/65287.

**`slot_janela → plantio_sem_ts_sem_lastro` (3).** juliani/15542, juliani/21300, juliani/50080. `ramo_base_x_obra.tsv:37` · `ramo_base_x_obra.tsv:65` · `ramo_base_x_obra.tsv:231` · `app/chamados/juizes.py:860`

**ERROR.** As 15 linhas únicas raspadas são iguais nos dois lados e já existiam na base. O best-effort `tipo_marco_divergente` registra a divergência entre o tipo em `marcos_faltantes` e o tipo na ata. `erros_base.txt:1–15` · `erros_obra.txt:1–15` · `app/chamados/services/materializacao.py:598` · `app/core/observ.py:79`

## 04/12 20:47 · sessao 0f464d57d2d9 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

**F24 verde no recorte.** A f22 criou `_carregar_candidata_da_ata` e passou a chamá-la em `periodos_do_dia`. Foi a única inclusão medida no HEAD f23. A composição passou de 51 para 52 funções, com zero saídas e os mesmos contadores. Registrei a entrada na catraca com a referência à obra. [Origem na f22](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/juiz_batida.py:205) · [Registro](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/core/tests/test_medida_turno_do_par.py:126) [nao verificado]

O teste falhou no HEAD f23 pela asserção `composicao mudou: registrar no MESMO commit`. Com o registro, **35 de 35 testes passaram em memória**. O mutante removeu somente a entrada nova de `COMPOSICAO_REGISTRADA` em memória e fez a mesma asserção falhar novamente. [Resultados](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:14) [nao verificado]

Entregues [msg_f24.txt](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/msg_f24.txt:1) e [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:1). Suite inteira da f24 e certificação pelo Code e pelo opus [nao verificado]. [nao verificado]

## 04/12 20:43 · sessao 9379f114fac6 · RAMO2-HERANCA-VAO · sonda · origem=Code

RESUMO: vermelho | proximo: executar a sonda com acesso de leitura à produção | onde: [nao verificado]

A execução local retornou `Errno 2` para `sonda_prova09.py`. A saída da sonda em produção fica [nao verificado].

No dado raspado fornecido, a empresa **2** diverge da foto ANTES. **PROVA FALHOU**. A contagem abaixo vem apenas da comparação dos dados fornecidos. [nao verificado]

PROVA09-DEPOIS: empresas=7 iguais=6 diferentes=1

## 04/12 20:41 · sessao e7703ab8e994 · GRADE-FONTE-EM-DADOS · construtor · origem=Code

Implementei a c16 na cópia. O HEAD segue em `6eb627917c13a6a7526cb13ff4e680c25537b0cc`. Entreguei o [relato `app/r.md`](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:1) e a [mensagem `app/msg_c16.txt`](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/msg_c16.txt:1).

Os cinco testes novos deram **6 falhas de asserção e 0 erros na c15** e passaram na c16. Cada mutante abaixo falhou por asserção em execução isolada. [Evidência dos REDs e mutantes](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:12) [nao verificado]

| Bloqueio | Cura | Mutante detectado |
|---|---|---|
| 1 | O comparador reconstrói o par esperado pela Grade vinculada à tomada e confere os dois arquivos. | Reconstruir pelo JSON recebido. Em execução separada, aceitar a contagem recebida por igualdade numérica, admitindo `true` no lugar de `1`. [`bin/gerar_inventario.py:520`](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/gerar_inventario.py:520) |
| 2 | Cada balde reúne todas as suas obras em uma seção, na ordem da primeira ocorrência. Assim o título mantém a contagem da Grade e cobre a seção inteira. | Voltar a agrupar apenas registros consecutivos. [`bin/placar_grade.py:476`](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/placar_grade.py:476) |
| 3 | Markdown e JSON saem dos mesmos campos raspados antes da serialização, inclusive para o ID com TAB. | Usar os dados crus no JSON e os dados raspados no Markdown. [`bin/gerar_inventario.py:490`](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/gerar_inventario.py:490) |
| 4 | O SHA da Grade e o carimbo de deploy identificam a publicação. O UUID identifica a tomada privada. | Reintroduzir o UUID na identidade publicada e na expectativa do comparador. [`bin/gerar_inventario.py:463`](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/gerar_inventario.py:463) |
| 5 | A emissão e o `--check` avulso usam o mesmo formato no Inventário local. | Fazer o `--check` voltar a serializar só a lista de obras. [`bin/gerar_inventario.py:619`](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/gerar_inventario.py:619) |

Os três mutantes que passaram na c15 agora falham por asserção. Fixar o UUID torna iguais as duas tomadas privadas, ignorar só `grade_sha256` aceita o SHA zerado e trocar `&&` por `;` após o raspador promove cinco caminhos diante da falha injetada, ante zero no controle. [Resultados dos três mutantes](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:24)

**Verificação local** — publicação **54/54**, fonte **41/41**, Placar **37/37**, Inventário **4/4** e `bash -n` aprovado nos três shells conferidos. Contagem, reaproveitamento, barra escapada e espaços passaram também sob mutações isoladas de regressão. Quatro métodos anteriores tiveram ajustes de fixture ou leitura do formato, com as chamadas de asserção preservadas. [Recorte local](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:30)

Certificação do Code, verificação do Opus, suíte integral e efeito em produção [nao verificado]. [nao verificado]

## 04/12 20:28 · sessao 653c17bf5790 · RESOLVER-F1 · construtor · origem=Code

Entreguei o [comando `medir_ramo_slot_celula.py`](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/management/commands/medir_ramo_slot_celula.py:103), os [dois testes](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/tests/test_medir_ramo_slot_celula.py:66), o [relato](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:1) e a [mensagem de commit](/home/ronald/wt-codex-resolver-f1-124621/app/msg_c8.txt:3). [nao verificado]

O comando observa o retorno executado pelo juiz real e emite uma linha TSV por ID do schema ativo. A foto usa `REPEATABLE READ, READ ONLY` e passa o instante da transação ao juiz. Conferi as assinaturas locais na main `719b74cfe` e exercitei sete cenários por versão em memória. [Comando](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/management/commands/medir_ramo_slot_celula.py:265) · [Evidência](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:14)

- **M1** troca `SLOT / slot_vinculo` por `OUTRO / retorno_sem_ramo`, preservando o booleano. A checagem em memória rejeitou o ramo emitido. [Teste do ramo](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/tests/test_medir_ramo_slot_celula.py:79) [nao verificado]
- **M2** retira `READ ONLY` do `SET TRANSACTION`, preservando a saída. A captura em memória detectou a ausência da instrução esperada. [Teste de leitura pura](/home/ronald/wt-codex-resolver-f1-124621/app/chamados/tests/test_medir_ramo_slot_celula.py:94) [nao verificado]

Os testes Django em PostgreSQL, seus REDs e a medição dos 271 IDs em produção ficam **[nao verificado]**. A certificação cabe ao Code e ao opus. [Relato](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:40) [nao verificado]

## 04/12 20:27 · sessao df24fe9695f5 · GRADE-FONTE-EM-DADOS · verificador · origem=Code

RESUMO: bloqueia 5 | proximo: vincular o par ao conteúdo emitido e corrigir as regressões de projeção e publicação | onde: bin/gerar_inventario.py:489  
leis lidas: LEI-AKITA 1, 2, 5, 6, 8, 9 e 10, selo de conduta e cláusula pétrea (`CLAUDE.md:11`, `CLAUDE.md:57`, `CLAUDE.md:243`), L-106, L-123 e L-126 (`app/docs/LEIS.md:132`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`), RED-CERTO e avais (`app/docs/PROMPTS.md:3225`, `app/docs/PROMPTS.md:3258`, `app/docs/PROMPTS.md:3265`, `app/docs/PROMPTS.md:3495`).

### Bloqueios reproduzidos em memória

1. **O comparador aceita um par coerente com a obra errada.** Mantive a emissão válida e troquei `OB-UM` por `OB-OUTRA` nos dois arquivos. O comparador deu `rc 0`. Também aceitou `obras_lidas: true` no JSON e `obras lidas: True` no Markdown diante de uma Grade com uma obra. A guarda confere a identidade e a igualdade numérica, depois reconstrói o Markdown a partir do próprio JSON recebido. (`bin/gerar_inventario.py:469`, `bin/gerar_inventario.py:484`, `bin/tests/test_grade_publicada.py:806`)
2. **O título repete o total inteiro em seções parciais.** Uma Grade válida na ordem `ESPINHA-E`, `20/20`, `ESPINHA-E` deu `rc 0` em `--cabecalho` e produziu duas seções `## ESPINHA-E (2)`, com uma obra em cada. O agrupamento opera sobre registros consecutivos e o título lê o total global do balde. (`bin/placar_grade.py:273`, `bin/placar_grade.py:476`, `bin/placar_grade.py:513`)
3. **A raspagem pode tornar divergente um par legítimo.** Com o ID válido `col1<TAB>IVO` e o universo sintético `IVO`, o raspador deu `rc 0`. O Markdown ficou com `col1 [nome]` e o JSON reteve o ID com tabulação. A regra de nome após ID vê a tabulação no Markdown e a sequência serializada `\t` no JSON. O comparador reteve o Inventário. (`bin/placar_grade.py:53`, `bin/placar_grade.py:109`, `bin/gerar_inventario.py:465`, `bin/raspar_publico.py:28`, `bin/nome_no_texto.py:42`, `bin/nome_no_texto.py:100`, `bin/gerar_inventario.py:493`)
4. **Publicar o UUID quebra a idempotência declarada do RELATO.** Com relógio fixo, mesmo deploy e mesma Grade, dois ciclos válidos mudaram somente `espinha_v0.json` no Inventário. A nova identidade impede o reaproveitamento, e o JSON alterado entra nos caminhos do commit. (`bin/relato.sh:12`, `bin/relato.sh:96`, `bin/gerar_inventario.py:409`, `bin/gerar_inventario.py:580`, `bin/relato.sh:256`, `bin/relato.sh:265`)
5. **O `--check` avulso acusa divergência logo após uma emissão válida do RELATO.** Na mesma rodada, `--check` deu `rc 1` com apenas `DIVERGE: espinha_v0.json`. Com `--grade-publicada` e os argumentos privados da rodada, deu `rc 0`. Os dois modos usam o mesmo destino padrão, mas geram formatos JSON diferentes. O RELATO remove o temporário ao sair. (`bin/gerar_inventario.py:465`, `bin/gerar_inventario.py:594`, `bin/gerar_inventario.py:613`, `bin/gerar_inventario.py:619`, `bin/relato.sh:28`, `bin/relato.sh:171`)

### Curas da c14b e testemunhas

- **Contagem.** Título, denominador de `resolve`, `--cabecalho`, `--conferir` e diagnóstico de recusas migraram para a Grade. Injetei **13** para duas obras e obtive **13** no cabeçalho, no Placar e no Inventário pelo trecho do RELATO, com **2** obras emitidas. Cada processo lê os mesmos bytes vinculados e usa o mesmo leitor. O `Counter` fica em cache por instância, e `total_obras` soma esse mapa a cada acesso. As contagens por estado seguem em agregações próprias. (`bin/placar_grade.py:78`, `bin/placar_grade.py:318`, `bin/placar_grade.py:419`, `bin/placar_grade.py:480`, `bin/placar_grade.py:507`, `bin/placar_grade.py:518`, `bin/placar_grade.py:539`, `bin/placar_grade.py:665`, `bin/placar_grade.py:671`, `bin/gerar_inventario.py:403`, `bin/gerar_inventario.py:427`, `bin/gerar_inventario.py:463`, `bin/relato.sh:171`)
- **Reaproveitamento.** No RELATO, o mesmo carimbo exige igualdade byte a byte do par local com a projeção corrente. A tomada vincula rodada, SHA integral da emissão e SHA dos bytes da Grade. Repeti a passagem de uma para duas obras sob o mesmo carimbo e a recusa de um par de outra emissão com a mesma contagem. (`bin/relato.sh:171`, `bin/relato.sh:185`, `bin/placar_grade.py:346`, `bin/placar_grade.py:379`, `bin/gerar_inventario.py:580`, `bin/tests/test_grade_publicada.py:774`, `bin/tests/test_grade_publicada.py:784`)
- **Barra e espaços.** `O|X` no JSON sintético conferiu com `O\|X` na célula. O ID `' OB-ESPACO '` passou pelo raspador real em memória e conservou os espaços no JSON. A comparação cobre os bytes fora da tabela. (`bin/gerar_inventario.py:472`, `bin/gerar_inventario.py:493`, `bin/raspar_publico.py:28`, `bin/tests/test_grade_publicada.py:795`, `bin/tests/test_grade_publicada.py:815`)
- **`len()` restantes.** Contam linhas com coluna `fecha BO`, IDs da perspectiva, recusas, obras emitidas após o filtro de estado e mudanças desde a foto. Na cópia, a conferência leu **469 obras e zero recusas**. A ESPINHA-E leu **77** e emitiu **56**. (`bin/placar_grade.py:394`, `bin/placar_grade.py:471`, `bin/placar_grade.py:507`, `bin/placar_grade.py:533`, `bin/gerar_inventario.py:447`, `bin/gerar_inventario.py:478`, `bin/gerar_inventario.py:480`, `app/docs/GRADE-MESTRA.json:1`)

### Selos, mutantes e retenção

- **Controle 90/90.** Os **14 mutantes da tabela** morreram por `AssertionError`, com **18 falhas de asserção e zero erros** nas execuções isoladas dos dois módulos. A comparação por quantidade de linhas e o reaproveitamento só pelo carimbo deram duas falhas cada. `split('|')` com `strip()` deu três. Cada outro mutante deu uma. (`bin/tests/test_grade_publicada.py:670`, `bin/tests/test_grade_publicada.py:693`, `bin/tests/test_grade_publicada.py:702`, `bin/tests/test_grade_publicada.py:774`, `bin/tests/test_grade_publicada.py:784`, `bin/tests/test_grade_publicada.py:795`, `bin/tests/test_grade_publicada.py:806`, `bin/tests/test_grade_publicada.py:815`, `bin/tests/test_grade_publicada.py:824`)
- **Três mutantes novos passaram 90/90.** Com UUID fixo, dois ciclos com o mesmo recibo e a mesma Grade produziram a mesma rodada e o mesmo SHA. Ignorando só `grade_sha256` no JSON publicado, o mutante aceitou um SHA zerado que o controle recusou. Trocando `&&` por `;` após o raspador, a sonda com falha de raspagem e comparador bem-sucedido promoveu cinco caminhos, ante zero no controle. (`bin/relato.sh:96`, `bin/placar_grade.py:350`, `bin/gerar_inventario.py:489`, `bin/relato.sh:183`, `bin/relato.sh:206`)
- **Asserções preservadas.** Reverti em memória os dois arquivos de teste e conferi os hashes de blob do delta. Os **81 métodos anteriores** ficaram idênticos por AST. As chamadas de asserção foram **140 → 173** em publicação e **175 → 175** na fonte. O delta acrescentou **zero `try/except`**. (`bin/tests/test_grade_publicada.py:43`, `bin/tests/test_grade_publicada.py:670`, `bin/tests/test_grade_fonte_em_dados.py:87`, `bin/tests/test_grade_fonte_em_dados.py:731`, `bin/placar_grade.py:385`, `bin/gerar_inventario.py:403`, `bin/relato.sh:185`)
- **Retenção.** Falhas injetadas no gerador, raspador e comparador deixaram zero caminhos do Inventário e o RELATO seguiu. Falhas no `mkdir` da área temporária ou na promoção pública encerraram o script com `rc 1`. (`bin/relato.sh:173`, `bin/relato.sh:181`, `bin/relato.sh:196`, `bin/relato.sh:209`, `bin/relato.sh:213`, `bin/relato.sh:228`)
- **LEI-AKITA.** O diff realiza **projeção reconstruível** ao derivar o Markdown do JSON e conferir os bytes com a mesma função. A linha literal de `app/msg_c15.txt:1`, o HEAD Git da cópia, a suíte integral e o efeito em produção ficam [nao verificado]. (`CLAUDE.md:57`, `app/docs/PLANO-PADROES.md:57`, `bin/gerar_inventario.py:466`, `bin/gerar_inventario.py:493`)

## 04/12 20:16 · sessao 299efece0215 · TELA-LINK-CALENDARIO · construtor · origem=Code

Retirei `modo='lista'` do link do Espelho para a Central. O link preserva `colab_id`, `foco`, a âncora e o envelope de volta. [espelho.html](/home/ronald/wt-codex-tela-link-calendario-103109/app/templates/ponto/espelho.html:237)

Os 14 testes locais que dispensam Django passaram. A reinserção de `modo='lista'` no Espelho, a leitura de `document.referrer` no Copiloto e a inclusão de `colab_id` no link do Copiloto falharam pelas asserções esperadas. [r.md](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:12) [nao verificado]

**Bloqueio de verificação.** Os testes de render cobrem as quatro portas de Chamados e o diagnóstico. O ambiente local não tem `django.template`, então os renders e os mutantes que retiram `da_pagina_pai=True` ficam [nao verificado]. Os comandos estão registrados para o Code, antes da verificação pelo opus. [r.md](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:81) [nao verificado]

Entreguei a [mensagem de commit com a linha LEI-AKITA](/home/ronald/wt-codex-tela-link-calendario-103109/app/msg_c6.txt:3) e o [relato da c6](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:1). [nao verificado]

_10452 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
