# CODEX-ESTADO

> Ultima resposta processada: **29/11/2026 11:34** · publicado em **29/11/2026 11:36** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/11 11:34 · sessao 8a34b01f6732 · PAR-PELO-TURNO · construtor · origem=Code

**c1v18 implementada sobre `bd059925e`.** `Turno.c9` volta a sinalizar o par fechado acima do teto do dia. A supressão acontece em um único ponto, `cadastro_realidade.lista`, que já reúne as duas lavras. A lista só retira o C9 quando também entrega um C12 com `causa='l084_do_dia'` para o mesmo colaborador e dia. O leitor usa a publicação existente do motor. O diff adiciona **0 `except`**. `ponto/turnos.py:172,318,1522` · `escala/services/cadastro_realidade.py:1011,1032` · `ponto/motor_calculo_v2.py:1734,2832`

### RED-CERTO

No caso `07:00–12:00` com `03:59:59 E / 05:00 S / 08:30 E / 18:00 S`, a execução local entregou **C9 com HE desligada** e **C12 por L-084 com HE ligada**, com o C9 cru de `570 > 540 min` disponível nas duas condições. `ponto/tests/test_par_pelo_turno_c1v17.py:54,64,153,159`

| Prova | Falha na base | Mutante executado em memória |
|---|---|---|
| **a. HE desligada** | A lista devolve zero assinaturas para o dia. | Restaurar o pós-fecho que limpa o C9 no pareador reproduz a lista vazia. `ponto/tests/test_par_pelo_turno_c1v17.py:153` |
| **b. HE ligada** | O C12 chega, mas o C9 cru de `570/540` já foi perdido. | Remover a filtragem no leitor faz aparecer `C9` e `C12` juntos. `ponto/tests/test_par_pelo_turno_c1v17.py:159` · `escala/services/cadastro_realidade.py:1036` |
| **c. Limiar do RED c1v17** | Às `03:59:59`, desaparece o C9 cru. O teste preserva os dois fechamentos, a consulta à janela do motor e as expectativas da lista nos dois lados do limiar. | Remover o filtro deixa passar C9 às `03:59:59`. Suprimir C9 por qualquer causa de CxR apaga o C9 às `04:00`. `ponto/tests/test_par_pelo_turno_c1v17.py:167` |
| **d. AST** | A varredura encontra três chamadas da família `_cadastro_nao_descreve` no pareador. | Inserir uma chamada a `MotorBase._cadastro_nao_descreve` em `lista` reprova a catraca. O sítio preexistente em `_match_marcos` consulta o limiar para escolher o alinhamento dos papéis. `core/tests/test_medida_turno_do_par.py:509` · `escala/utils.py:611,619` |

Os dois controles preexistentes de par único preservam a checagem do fechamento e do julgamento do motor e agora exigem o C9 cru com dia, vão e teto exatos. Ambos falharam na base e com o mutante `l084_no_par`, que recoloca a supressão em `_c9_do_par`. Ao todo, a base deu **6 falhas de asserção e 0 erros** nos testes dirigidos. Na catraca geométrica, pareadores **8 → 9**, A1 **5 → 6**, derivações de dia **77 → 77** e B1 **74 → 74**. `_pares_marcados` voltou ao A1 externo. `ponto/tests/test_par_pelo_turno.py:360,797` · `ponto/tests/test_col129_par_separado_pelo_teto.py:62` · `core/tests/test_medida_turno_do_par.py:108,254`

### Quem escreve e quem lê

| Campo | Escritor e leitor |
|---|---|
| `Turno.c9` com dia, chaves das pontas, `hi/hf` e `teto_s` | `_c9_do_par` produz o carimbo e `_mk` o escreve no turno. `pares_separados_pelo_teto` lê o carimbo, confere as pontas e projeta o dia, os horários, o vão e o teto. `teto_na_lista.medir` monta o item, `lavrar` grava o retrato e `_teto_do_dia` lê a última lavra e escreve a assinatura `C9` com sua `data`. `ponto/turnos.py:167,172,179,312,323` · `ponto/services/teto_na_lista.py:51,91,101` · `escala/services/cadastro_realidade.py:425` |
| `dia` e `causa='l084_do_dia'` | O motor escreve o item e publica `ResultadoMes.dias_cadastro_x_realidade`. O espelho entrega esse resultado a `cxr_na_lista.medir`, que copia `causa` e projeta `dia` como `data`. `cxr_na_lista.lavrar` grava o retrato e `_cxr_do_motor` lê a última lavra e escreve `codigo`, `data` e `causa` na assinatura C12. `ponto/motor_calculo_v2.py:1733,2832` · `ponto/services/espelho.py:1320` · `ponto/services/cxr_na_lista.py:78,86,102,142,152` · `escala/services/cadastro_realidade.py:441,454` |
| Assinaturas por colaborador | `lista` lê `causa`, `data` e `codigo` e atualiza a coleção em memória. A resolução de dono e a saída da lista consomem essa coleção. Tela, PDF e Vigia leem a saída. `escala/services/cadastro_realidade.py:1032,1052,1115` · `escala/views.py:525` · `chamados/services/vigia_fio.py:196` |
| `janela_he_ativa` | A fixture alterna o campo em memória. A porta `atualizar_empresa` grava a configuração quando chamada pelo comando de cadastro. O motor e o espelho leem o campo. `ponto/tests/test_par_pelo_turno_c1v17.py:71` · `ponto/management/commands/aplicar_janela_he_total.py:101,119` · `colaboradores/services/estrutura.py:18` · `ponto/motor_calculo_v2.py:1504` · `ponto/services/espelho.py:400` |

### Arquivos e verificação

- **Arquivos tocados** — `ponto/turnos.py:172`, `escala/services/cadastro_realidade.py:454`, `ponto/tests/test_par_pelo_turno_c1v17.py:64`, `ponto/tests/test_par_pelo_turno.py:360`, `ponto/tests/test_col129_par_separado_pelo_teto.py:62` e `core/tests/test_medida_turno_do_par.py:108`.
- **Sem banco** — 153 testes passaram com dublês de infraestrutura. A seleção incluiu os REDs acima, os controles de pareamento, C9, L-084 e saída posicional, o selo de leitores do motor e a catraca. `ponto/tests/par_pelo_turno_c1v6_verificacao.py:30,59` · `ponto/tests/test_saida_pela_posicao_entre_turnos.py:226` · `ponto/tests/test_s3_leitor_nao_chama_motor.py:218` · `core/tests/test_medida_turno_do_par.py:502`
- **Para a pista [nao verificado]** — `ParPeloTurnoFinanceiroTest` e os módulos `test_cxr_tela_le_o_motor`, `test_col129_teto_vira_lista`, `test_revisar_par_relampago` e `test_classe_d_c5_por_dia`. A alimentação real das lavras em produção e a suíte integrada ficam **[nao verificado]**. A certificação cabe ao Code e ao opus verificador. `ponto/tests/test_par_pelo_turno.py:598` · `ponto/tests/test_cxr_tela_le_o_motor.py:47` · `ponto/tests/test_col129_teto_vira_lista.py:42` · `ponto/tests/test_revisar_par_relampago.py:36` · `escala/tests/test_classe_d_c5_por_dia.py:72` · `docs/LEIS.md:147`

## 29/11 11:26 · sessao 93856e7f7cf4 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Implementei a cura na seleção do cartório. Quando `COBRANCA_SEM_FURO` é o único protesto, a cobrança de turno sem marcos nomeados só sai da seleção com dia forte, premissa morta no catálogo e prova positiva do fim da pergunta ancorada na ata do julgamento em curso. Esse é o ponto em que o chamado vivo alimentava a lavra acusatória que, por sua vez, excluía a pergunta do E2. `ponto/services/cartorio.py:959–985,1590–1608`, `chamados/reconciliador.py:748–768`.

O fluxo usa **lavra → E2 → `reconciliar` → rejulgamento**. O E2 lê as células adiadas do lote cercado e `_gravar_estado` persiste a transição. A primeira lavra já fica dentro da cerca. Se uma porta de pergunta vetar a escrita, a cerca desfaz o ato do colaborador e o cartório descarta seus resultados em memória. `ponto/services/cartorio.py:988–1015,1085–1122`, `chamados/reconciliador.py:668–711`, `chamados/models.py:661–675`, `chamados/services/fio.py:1536–1592`.

**Arquivos tocados** — [cartorio.py](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-105023/app/ponto/services/cartorio.py:959), [reconciliador.py](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-105023/app/chamados/reconciliador.py:629) e [test_csf_turno_sem_marcos.py](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-105023/app/ponto/tests/test_csf_turno_sem_marcos.py:35). O diff adiciona **0 `except`**.

### REDs e mutantes para a pista

| RED | Falha esperada no HEAD | Mutante a matar |
|---|---|---|
| 1. Quatro lâmpadas, pergunta sem resposta | A cobrança segue em análise. O teste exige lavra persistida antes do E2, C6 morto antes de `resolvido/sistema`, saída da data nas duas leituras da folha e trilha idêntica na repetição. `ponto/tests/test_csf_turno_sem_marcos.py:121` | Esvaziar `sem_protesto_fim` antes da reclassificação. `ponto/services/cartorio.py:1605–1608` |
| 2. Marco nomeado ainda faltante | O dia faltante conserva `espelho_furo`. O RED no HEAD vem do outro dia do mesmo teste, em que a ata antiga tem o fim apagado e o julgamento corrente o prova. `ponto/tests/test_csf_turno_sem_marcos.py:176` | Usar a célula com a ata gravada na consulta ao juiz do marco. `ponto/services/cartorio.py:976–984` |
| 3. Resposta divergente sem veredito | A perna protegida exige C6 vivo, recusa registrada, resposta e retenção preservadas. O RED no HEAD vem do controle completo sem resposta. `ponto/tests/test_csf_turno_sem_marcos.py:197` | Retirar `pode_executar_csf(x)` da seleção. A cobrança protegida perde o protesto na lavra, e a asserção da retenção deve falhar. `ponto/services/cartorio.py:1605` |
| 4. Competência protegida | O HEAD não chega ao carimbo observado depois da lavra de novembro. O teste exige a tentativa e compara célula, chamado, pergunta, decisões, trilha e eventos após o veto. Também verifica a célula, o TXT e o retrato de setembro. `ponto/tests/test_csf_turno_sem_marcos.py:222` | Executar o mesmo callback dentro de `atomic()`, suprimindo `executar_sob_cerca`. O teste deve detectar a persistência do ato vetado. `ponto/services/cartorio.py:997–1006` |

### Quem escreve e quem lê

| Campos | Escritor e leitor neste fluxo |
|---|---|
| Chamado: `modulo_origem`, `subcategoria`, `contexto_json`, `celula_id` | O emissor fornece classe e contexto a `abrir`. `renovar_contexto` e `apontar_celula` mantêm esses dados. A seleção lê classe e marcos. O juiz do dia forte lê a célula ou o contexto, e o coletor da premissa consulta o turno. `ponto/management/commands/processar_alertas_turno.py:324–352`, `chamados/services/contexto.py:82`, `chamados/services/vinculos.py:93`, `ponto/services/cartorio.py:959–974`, `chamados/juizes.py:89`, `chamados/reconciliador.py:248–289` |
| Chamado: `status_local`, `resolvido_em`, `via_encerramento`, `atualizado_em` e urgência | `abrir` estabelece o estado inicial. `_gravar_estado`, chamado por `reconciliar`, escreve a transição. Cartório, porta de fechamento, fila e S143 leem o estado. `chamados/models.py:240–258,304–308,661–716,999–1037`, `ponto/services/cartorio.py:959–965`, `chamados/services/painel.py:188–190`, `chamados/signals.py:92–105` |
| Célula: identidade, dia, `trabalha`, `dna`, `ata`, lâmpadas, veredito, protestos, D4 e carimbos | Geração, edição e regeneração escrevem o insumo da célula. O cartório monta a ata corrente. `lavrar_veredito`, `carimbar` e `carimbar_precedencia` persistem a projeção. Seleção, juiz do marco, E2 e C6 leem a célula. A folha lê veredito e protestos e publica o motivo por data. `ponto/portas/celula.py:112,579,899,1069,1218,1242`, `ponto/services/cartorio.py:67–76,749,968–984,2000–2026`, `chamados/juizes.py:460,982,1554–1570`, `chamados/reconciliador.py:668–670,748–768`, `folha/export.py:1409–1431`, `folha/retrato_folha.py:1234–1281` |
| Pergunta e disputa: `celula_id`, `data_evento`, `motivo`, `conversa`, destino e pai, resposta, validação, materialização, via e `fechada_em` | Nascimento, emissão e reaponte escrevem identidade e âncoras. `DecisaoPergunta.registrar` e `validar_pergunta` alimentam o ato. E2 usa `carimbar` para materialização, autoria e via. `DisputaSupervisao.fechar` grava o fechamento. Seleção, C6, guarda de resposta, E2 e cerca leem esses dados. `chamados/models.py:349–368,2011–2036,2191–2195,3129–3167,3420–3426,3522–3524,4661–4669,4789`, `chamados/services/disputa_emissao.py:601`, `chamados/services/fio.py:964,1494–1519`, `chamados/services/validacao.py:711`, `ponto/services/cartorio.py:974–984` |
| Competência e efeitos do ato | `ExportacaoDominio.registrar` e `invalidar` escrevem a entrega. `trancar_periodo` escreve a tranca. A seleção lê ambas pelas autoridades de competência, e a cerca verifica os dias da pergunta nas portas de escrita. As portas existentes escrevem eventual rejeição, ocorrência, auditoria e outbox. `folha/models.py:143,174`, `ponto/services/fechamento.py:1527,1591`, `chamados/services/vigia_fio.py:833`, `chamados/juizes.py:2228`, `chamados/services/fio.py:1536–1592`, `ponto/services/justificativa.py:292`, `chamados/services/nota.py:75`, `core/observ.py:94`, `ponto/portas/celula.py:981–1002` |

**Verificação local.** Passaram 24 testes sem banco nos módulos `test_causas`, `test_e3_r3_c4_sem_banco` e `test_e3_r3_c12_sem_banco`. Também passaram a compilação em memória, o censo dos contadores, a sondagem da seleção com nove controles e a sondagem de publicação sob a cerca. A rodada adicional de 36 testes teve os mesmos 28 erros de importação na cópia e no HEAD. `folha/tests/test_causas.py:1`, `chamados/tests/test_e3_r3_c4_sem_banco.py:1`, `chamados/tests/test_e3_r3_c12_sem_banco.py:1`, `ponto/tests/test_out_do_lote.py:176`, `ponto/services/justificativa.py:10–11`, `chamados/services/trava_do_colaborador.py:9`.

Os quatro REDs ORM, o motivo de cada falha no HEAD e a execução dos mutantes ficam para o Code e o opus verificador **[nao verificado]**. A entrada exercitada pelos REDs usa `forcar=True`. A passada ordinária segue sujeita ao pulo por impressão em dia. O efeito no 36424, o custo SQL e o alcance sobre os 25 SC-A ficam **[nao verificado]**. `ponto/tests/test_csf_turno_sem_marcos.py:96`, `ponto/services/cartorio.py:1518–1522`.

## 29/11 11:25 · sessao b18ebdab7bf4 · FERIADO-L097-MOTOR · construtor · origem=Code

Implementei a c6 sobre `f7ac5dfbf9b523707c43e2b9e562a28e4d1b8627`. A revogação, o `FechamentoMensal`, o `DiaPago` e a atualização do retrato existente agora fecham na mesma transação. Escolhi esse desenho para que uma falha devolva a recusa ao estado vigente e a própria porta possa repetir o ato. A guarda de 09/2026 entregue continua vetando a lavra e o callback. Linhas já revogadas antes da c6 ainda retornam `ja revogada`. A existência de divergências anteriores em produção fica [nao verificado]. `ponto/portas/he.py:439–533` · `ponto/services/fechamento.py:721–724,1952–1974`

### RED-CERTO

| Caso | RED e mutante |
|---|---|
| Falha no DiaPago | Na c5, a recusa sai das vigentes apesar da falha. O RED cobra recusa vigente, folha e retrato anteriores, e sucesso ao repetir. **Mutante:** voltar a executar a relavra em `on_commit`. `ponto/tests/test_feriado_um_juiz_porta.py:915–944` |
| Falha no retrato | Na c5, a falha do callback deixa a revogação e a folha gravadas. O RED cobra a reversão das duas e a relavra na repetição. **Mutante:** voltar a executar o callback após o commit. `ponto/tests/test_feriado_um_juiz_porta.py:915–947` |
| Dry-run do feriado de 240 min | A sonda em memória reproduziu **1 dia / 1 pendência / 1 revogação** no seco da c5 e **0 / 0 / 1** no apply. Na c6 os dois deram **0 / 0 / 1**, com JSON igual. **Mutante:** fazer `vigentes()` ignorar os IDs projetados na segunda medição. `ponto/models.py:1255–1285` · `ponto/tests/test_feriado_um_juiz_porta.py:949–979` |
| Selo AST | O selo anterior aceitava os três mutantes. O reforçado falhou ao **inverter** `_marcar_revogada` e `recalcular_por_evento`, **duplicar** o evento ou **retirar** `apos_lavra`. `ponto/tests/test_o273_recusa_do_sistema_envelhece.py:440–456` |
| Serialização | O RED cobra que uma segunda conexão receba `55P03` antes da medição e imediatamente antes da escrita. **Mutante:** tirar a aquisição da trava antes da apuração. Na primeira foto, a c6 usa uma trava transacional PostgreSQL por empresa e janela até existir a linha do snapshot. `ponto/services/he_pendente_lavrado.py:197–205,237–251` · `ponto/tests/test_o273_recusa_do_sistema_envelhece.py:398–434` |
| Carimbo da foto | O RED cobra que a linha do feriado saia, que o carimbo continue sendo o do lote anterior e que o vigia recuse a foto antiga. **Mutante:** tirar `snapshot=snapshot` da publicação parcial e voltar ao `update_or_create` que dispara `auto_now`. `ponto/services/he_pendente_lavrado.py:207–227,275–277` · `ponto/tests/test_feriado_um_juiz_porta.py:981–1001` |

### Quem escreve e quem lê

| Campos | Escritores e leitores |
|---|---|
| `DecisaoHE` e trilha | `_gravar` escreve a chave `colaborador/data`, `estado`, `origem`, `motivo`, autoria e `minutos_na_decisao`. `_marcar_revogada` escreve `revogada_em`, `revogada_motivo`, `minutos_na_revogacao` e `atualizada_em`, e entrega a trilha a `registrar_log`. A porta lê a linha sob trava no apply. `vigentes()` lê `revogada_em` e os IDs projetados. Motor, lote, relavra e Gestão consomem as decisões vigentes. `ponto/portas/he.py:59–95,417–435,490–533` · `ponto/models.py:1255–1285` · `ponto/motor_calculo_v2.py:1574–1576` · `ponto/services/he_pendente_lavrado.py:200–202,265–266` · `ponto/services/gestao_he.py:69–128` |
| Insumos e retorno do ato | O cadastro da empresa fornece `limite_decisao_he_min`. O espelho produz `data`, `batidas` e `he_fora_da_janela`. O lote lê esses insumos, soma `minutos`, passa `dry_run` e lê `revogada`. A porta fornece `motivo`, `apos_lavra` e `no_atomic_do_ato`. O evento lê `lavrados/barrados` do escritor da folha. `colaboradores/admin.py:7–19` · `colaboradores/models.py:79–86` · `ponto/services/espelho.py:735–790` · `ponto/services/he_pendente_lavrado.py:58–114,182–205` · `ponto/portas/he.py:520–533` · `ponto/services/fechamento.py:1430–1433,1952–1969` |
| `MetricaSnapshot` e `detalhe` | `lavrar` grava `chave/escopo/escopo_id/data_ini/data_ref`, `numerador/denominador/valor` e `detalhe`. `apurar` monta competência, janela, colaboradores, dias, estados, pontas, minutos e contadores. A relavra lê o JSON e substitui `colabs/dias/pendentes`. `ler` busca pela chave e janela e retorna `detalhe/calculado_em`. O comando lê os contadores, e Gestão, seleção em lote, badge e vigia leem o JSON. Consumo direto de `numerador/denominador/valor` para essa chave [nao verificado]. `ponto/services/he_pendente_lavrado.py:96–180,207–291` · `ponto/management/commands/lavrar_he_pendente.py:38–48` · `ponto/services/gestao_he.py:258–346,426–433,488–505` · `ponto/management/commands/recusar_ponta_pequena.py:66–100` |
| `calculado_em` e folha | O `auto_now` carimba a foto completa. O `update` parcial conserva esse valor. Tela, PDF, `fotos_paradas` e `recusar_ponta_pequena` leem o carimbo. `recalcular_fechamento_mes` escreve o mensal e chama `dia_pago.lavrar` para as versões diárias. `fechamento_lido`, exportação e os leitores de `DiaPago` consomem essas lavras. `inteligencia/models.py:95–96` · `ponto/services/he_pendente_lavrado.py:207–227,313–335` · `ponto/views.py:846–850,978–983` · `ponto/management/commands/recusar_ponta_pequena.py:66–77` · `ponto/services/fechamento.py:1238–1383,1896–1904` · `ponto/services/dia_pago.py:372–396,583–596` · `folha/export.py:419,1018–1064` |

**Arquivos tocados (7).** `ponto/models.py:1255`, `ponto/portas/he.py:439`, `ponto/services/fechamento.py:1941`, `ponto/services/he_pendente_lavrado.py:122`, `ponto/management/commands/lavrar_he_pendente.py:27`, `ponto/tests/test_feriado_um_juiz_porta.py:915` e `ponto/tests/test_o273_recusa_do_sistema_envelhece.py:398`. `git diff --check` passou e a contagem do diff deu **0 `except` adicionados**.

**Rodado sem banco.** Compilei os sete arquivos, executei os nove selos de `RevogacaoEstruturalTest` com dependências substituídas e rodei sondas em memória de recuperação, paridade, trava, carimbo e guarda. Nas sondas, a c5 e os mutantes falharam pelos motivos da tabela. A suite Django, os quatro REDs de feriado, a trava em duas conexões e o teste existente da guarda de 09 ficam para a pista e a certificação do Code e do opus [nao verificado]. `ponto/tests/test_feriado_um_juiz_porta.py:943–1001` · `ponto/tests/test_o273_recusa_do_sistema_envelhece.py:246–268,398–587`

Memo por instância e herança D+1 ficam na fila. Gravado, hashes e concorrência em produção [nao verificado]. `ponto/motor_calculo_v2.py:1561–1578,2480–2509,2600–2661`

## 29/11 11:22 · sessao 0aa5dc1938c1 · PAR-PELO-TURNO · verificador · origem=Code

## 1. BLOQUEIA — a cura pode retirar o C9 sem entregar o dia ao Cadastro × Realidade

Reproduzi em memória com o próprio caso do teste novo, cadastro `07:00–12:00` e batidas `03:59:59 E / 05:00 S / 08:30 E / 18:00 S`. Os dois pares fecham nas três rodadas. Com a janela de HE desligada e a nova chamada final desativada em memória, sai o C9 do par `08:30–18:00` (`570 > 540 min`). Com a chamada final ativa e a janela de HE ainda desligada, saem **zero C9 e zero registros do motor para C12**. Ligando a janela de HE, o motor publica `l084_do_dia`. A L-084 manda encaminhar a divergência ao Cadastro × Realidade. A alimentação real dessa classe em produção é [nao verificado]. `app/ponto/tests/test_par_pelo_turno_c1v17.py:96`, `app/ponto/turnos.py:191`, `app/ponto/turnos.py:1556`, `app/ponto/motor_calculo_v2.py:1504`, `app/ponto/motor_calculo_v2.py:1647`, `app/ponto/motor_calculo_v2.py:1723`, `app/ponto/services/cxr_na_lista.py:79`, `app/escala/services/cadastro_realidade.py:441`, `app/docs/LEIS.md:116`

- **BLOQUEIA — derivação paralela da L-084 do dia.** O limiar continua único no motor, estritamente acima de 180 min nas duas pontas. O pareador e o motor, porém, montam separadamente o julgamento do dia. Ambos agrupam e ordenam turnos, escolhem a saída posicional ou a do último turno e calculam os deltas. O pareador lê `hi/hf` de um C9 provisório. O motor consulta `_marcos_do_dia_fn` e só chega ao julgamento depois das guardas da janela de HE. Há uma segunda resposta operacional à pergunta, apesar de o comparador e o juiz da virada serem compartilhados. `CLAUDE.md:180`, `app/docs/JUIZES.md:20`, `app/core/juizes.py:215`, `app/ponto/turnos.py:181`, `app/ponto/turnos.py:193`, `app/ponto/motor_calculo_v2.py:1647`, `app/ponto/motor_calculo_v2.py:1696`, `app/ponto/motor_calculo_v2.py:2044`, `app/ponto/janela_he.py:41`
- **SEM ACHADO — escritor fora da porta ou relógio novo.** `_mk` monta `Turno.c9` e o pós-fecho pode limpá-lo via `_replace`, dentro de `parear_turnos`. A escrita persistente do retrato C9 passa por `teto_na_lista.lavrar`. A lógica nova usa os instantes das batidas e o dia já julgado. `app/ponto/turnos.py:185`, `app/ponto/turnos.py:210`, `app/ponto/turnos.py:329`, `app/ponto/turnos.py:1553`, `app/ponto/services/teto_na_lista.py:91`
- **FILA — semântica exposta de `c9`.** Dentro da porta, o campo serve primeiro de candidato e fonte de marcos, depois de sinal publicável. Fora dela, `None` também pode significar que um par fechado excedeu o teto e foi suprimido pela L-084 do dia. A descrição da lista continua apresentando o universo como pares acima do teto dentro de 26 h. O leitor direto usa a presença do sinal, a identidade das pontas e o dia. `app/ponto/turnos.py:172`, `app/ponto/turnos.py:193`, `app/ponto/turnos.py:210`, `app/ponto/turnos.py:213`, `app/ponto/services/teto_na_lista.py:83`, `app/escala/services/cadastro_realidade.py:100`

## 2. SEM ACHADO — escritores e leitores identificados na cópia

| Campo | Quem escreve e quem lê |
|---|---|
| `Turno.c9` e seu conteúdo `(dia, chaves das pontas, hi, hf, teto_s)` | `_c9_do_par` produz, `_mk` põe no `Turno`, `_aplicar_l084_do_dia_a_c9` lê e pode limpar. Fora do diff, o leitor direto de produção é `pares_separados_pelo_teto`, que valida as chaves, deduplica e projeta `data_turno`, `entrada`, `saida`, `hi`, `hf`, `vao_min` e `teto_min`. `app/ponto/turnos.py:167`, `app/ponto/turnos.py:172`, `app/ponto/turnos.py:193`, `app/ponto/turnos.py:210`, `app/ponto/turnos.py:213`, `app/ponto/turnos.py:352` |
| C9 projetado e lavrado | `teto_na_lista.medir` lê a projeção e monta os itens. `lavrar` grava o snapshot, `ultimo_lavrado` lê, `_teto_do_dia` escreve a assinatura C9 na lista, `lista` consome e resolve a ação pelo dono lavrado. Tela, PDF e Vigia do Fio consomem a lista. `app/ponto/services/teto_na_lista.py:51`, `app/ponto/services/teto_na_lista.py:91`, `app/ponto/services/teto_na_lista.py:101`, `app/escala/services/cadastro_realidade.py:425`, `app/escala/services/cadastro_realidade.py:1011`, `app/escala/services/cadastro_realidade.py:1081`, `app/escala/views.py:521`, `app/chamados/services/vigia_fio.py:191` |
| `Turno.data_turno`, `entrada`, `saida`, `batidas`, `aberto` | `_mk` escreve. O pós-fecho lê dia e pontas, `_borda_posicional` e `_fim_fechado` leem a geometria e o miolo. Também leem esses campos a projeção C9, o adaptador do motor e o realizado do dia. A carga por segmento acrescenta `vinculo_id`. `app/ponto/turnos.py:329`, `app/ponto/turnos.py:197`, `app/ponto/turnos.py:213`, `app/ponto/turnos.py:659`, `app/ponto/turnos.py:725`, `app/ponto/turnos.py:769`, `app/ponto/turnos.py:2085`, `app/ponto/adaptador_motor.py:29` |
| `Batida.pk`, `timestamp`, `tipo`, `is_intervalo` e marcas de pausa | `registrar_batida` insere e recebe o PK da linha. O pareador escreve `_papel_ata`, `_intra_dur`, `_intra_ata` e `_intra_declarado` em memória. `_chave_batida` lê a identidade, a L-084 lê os instantes, `_fim_fechado` lê o tipo e `_pares_marcados` lê tipo, instantes e marcas de pausa. `app/ponto/models.py:8`, `app/ponto/registro_batida.py:170`, `app/ponto/turnos.py:167`, `app/ponto/turnos.py:185`, `app/ponto/turnos.py:659`, `app/ponto/turnos.py:848`, `app/ponto/turnos.py:925`, `app/ponto/turnos.py:1362` |
| `hi/hf` e teto diário | `montar_dna` congela os marcos do template e a porta da célula grava o DNA. `marcos_dna_periodo` alimenta o pareador. `EscalaColaborador.marcos_do_dia` alimenta o motor e pode cair no template. `_teto_da_jornada` deriva `teto_s`, `_c9_do_par` o carimba e a projeção C9 o lê. `app/ponto/management/commands/gerar_celulas.py:73`, `app/ponto/portas/celula.py:290`, `app/escala/utils.py:84`, `app/escala/models.py:1109`, `app/ponto/motor_calculo_v2.py:2403`, `app/ponto/turnos.py:68`, `app/ponto/turnos.py:178`, `app/ponto/turnos.py:222` |
| Campos financeiros e de HE lidos pelos REDs | O motor escreve `dia_da_jornada`, `minutos_trabalhados`, `minutos_extra` e os dois minutos noturnos. O fechamento mescla o mapa por fatia e escreve `horas_trabalhadas`. DiaPago, espelho e export leem pelas portas existentes. `montar_dias` publica `he_fora_da_janela`, `apurar/lavrar` montam e gravam o retrato, e `itens_sem_decisao` lê os minutos e o estado. `app/ponto/motor_calculo_v2.py:1038`, `app/ponto/motor_calculo_v2.py:1117`, `app/ponto/motor_calculo_v2.py:2573`, `app/ponto/motor_calculo_v2.py:2898`, `app/ponto/motor_calculo_v2.py:2963`, `app/ponto/services/fechamento.py:315`, `app/ponto/services/fechamento.py:897`, `app/ponto/services/fechamento.py:1159`, `app/ponto/services/dia_pago.py:174`, `app/ponto/services/espelho.py:98`, `app/ponto/services/espelho.py:789`, `app/folha/export.py:1045`, `app/ponto/services/he_pendente_lavrado.py:138`, `app/ponto/services/he_pendente_lavrado.py:183`, `app/ponto/services/gestao_he.py:428` |
| Cadastro exercitado pelos REDs | O cadastro de empresa passa por `criar_empresa`/`atualizar_empresa`. `ponto.janelas` lê o corte, motor e espelho leem a configuração de HE. `form_sindicato` grava vigências e prorrogação, a porta de aplicação grava a associação e `regua_para`/`get_motor_cct` selecionam e passam a cláusula ao motor. O valor do switch no teste é injetado, e seu escritor operacional é [nao verificado]. `app/colaboradores/services/estrutura.py:13`, `app/ponto/janelas.py:42`, `app/ponto/motor_calculo_v2.py:1486`, `app/ponto/motor_calculo_v2.py:1758`, `app/ponto/services/espelho.py:400`, `app/core/views_config.py:271`, `app/core/views_config.py:300`, `app/core/services/aplicacao_convencao.py:101`, `app/core/regua_cct.py:253`, `app/core/regua_cct.py:428`, `app/ponto/tests/test_par_pelo_turno_c1v17.py:170` |

Leitores explícitos de `Turno.c9` em teste fora do diff: o acesso direto de c1v14 e o `getattr` no teste do envelope. Pela projeção, também leem `_c9` e demais asserções da PAR, as sondas de portão e col129, a bateria e o teste da saída posicional. O c1v15 lê pela lavra. A cobertura de acessos dinâmicos ao campo é [nao verificado]. `app/ponto/tests/test_par_pelo_turno_c1v14.py:37`, `app/ponto/tests/test_par_pelo_turno.py:45`, `app/ponto/tests/test_par_pelo_turno.py:288`, `app/ponto/tests/test_par_pelo_turno.py:332`, `app/ponto/tests/test_par_pelo_turno.py:342`, `app/ponto/tests/test_h_portao_teto_do_dia.py:32`, `app/ponto/tests/test_col129_par_separado_pelo_teto.py:47`, `app/ponto/tests/test_col129_teto_vira_lista.py:237`, `app/ponto/tests/test_o280_bateria_da_lei.py:2235`, `app/ponto/tests/test_saida_pela_posicao_entre_turnos.py:292`, `app/ponto/tests/test_par_pelo_turno_c1v15.py:48`

## 3. Os quatro testes mordem [nao verificado]

Rodei os quatro na cópia com dublês de infraestrutura em memória. O C9 passou e os três REDs deram cinco falhas de asserção, zero erros. A execução na base Git, a suíte integrada e a confirmação dos pré-requisitos no `main` são [nao verificado]. `app/ponto/tests/par_pelo_turno_c1v6_verificacao.py:59`, `app/ponto/tests/test_par_pelo_turno_c1v17.py:59`

| Teste | Mutante morto e mutante sobrevivente | [nao verificado]
|---|---|
| **FILA — C9 × L-084** | **Morto em memória:** devolver `turnos` direto no retorno final. Em `03:59:59` reaparece o C9 `(570, 540)`. **Sobreviveu em memória:** desativar `_borda_posicional`. O teste tem dois turnos fechados, caso em que a própria borda se abstém. A janela de HE fica sempre ligada na fixture, então o teste também deixa passar a perda do encaminhamento para C12 do item 1. `app/ponto/turnos.py:725`, `app/ponto/turnos.py:1556`, `app/ponto/tests/test_par_pelo_turno_c1v17.py:21`, `app/ponto/tests/test_par_pelo_turno_c1v17.py:96` |
| **FILA — 4b, `RAMO2-HERANCA-VAO`** | O RED mede apropriação da jornada julgada e preservação da pausa, pela regra local e pela L-085. **Mortos em memória:** herdar incondicionalmente por vão de até 6 h deu `16/0` no caso independente. Suprimir toda herança deu `4/4` na pausa, ante `8/0`. **Sobreviveu em memória:** herdar só quando a segunda perna dura até 4 h. A fixture distingue pausa e jornada também pela duração das pernas. O fechamento percorre o corpo real em leitura, com janela e motor injetados. `app/docs/LEIS.md:117`, `app/ponto/tests/test_par_pelo_turno_c1v17.py:59`, `app/ponto/tests/test_par_c1v8_reds.py:71`, `app/ponto/motor_calculo_v2.py:2516` |
| **FILA — 07:00→01:00, `RAMO2-B`** | O RED mede a L-097 emendada: `1.080` min trabalhados, `180` noturnos, `300` pendentes e zero HE automática, com marco de ensaio às `20:00`. **Morto pelas asserções:** o comportamento atual que preserva o trabalhado, entrega lista vazia à Gestão e apura `300` de extra automática. **Sobrevivente plausível:** publicar a pendência e zerar só `periodo.minutos_extra`, deixando as rubricas 50/100. O teste não lê as rubricas e o subteste chamado `folha` lê o período vindo do espelho. Mutação em cima da cura integrada [nao verificado]. `app/docs/LEIS.md:115`, `app/ponto/janela_he.py:183`, `app/ponto/motor_calculo_v2.py:2963`, `app/ponto/services/espelho.py:114`, `app/ponto/tests/test_par_pelo_turno_c1v17.py:117` |
| **FILA — col129, `RAMO2-B`** | O RED mede a cauda noturna pela CCT de ensaio, com controles de vigência, hora reduzida e crédito único: `420/510` min de relógio e zero no dia seguinte. **Morto pela asserção:** recortar às `05:42` produziu `462` em vez de `510` com prorrogação. **Sobrevivente plausível:** escolher a régua por `fatia_fim` em vez de `fatia_ini`. Cada chamada pede um dia, e a CCT de ensaio cobre tanto 15 como 16/11. Mutação em cima da cura integrada e CCT efetiva do col129 [nao verificado]. `app/docs/CORTES.md:638`, `app/ponto/motor_calculo_v2.py:1854`, `app/ponto/motor_calculo_v2.py:2872`, `app/ponto/services/espelho.py:1122`, `app/ponto/tests/test_par_pelo_turno_c1v17.py:151` |

## 4. Contraexemplos adicionais

- **FILA — borda posicional efetivamente usada.** Cadastro `17:00–19:00`, marcas `10:00 E / 18:15 S / 19:00 E / 23:30 E`. Em memória, o C9 provisório é `495 > 360`. A borda posicional escolhe `23:30` e a cura retira o C9. Sem a última marca, o C9 permanece. É um caso que distingue o mutante posicional que passou no teste novo. `app/ponto/turnos.py:193`, `app/ponto/turnos.py:688`, `app/ponto/tests/test_par_pelo_turno_c1v17.py:93`
- **SEM ACHADO — dois C9 no mesmo dia.** Cadastro `18:00–22:00`, marcas `05:30 E / 20:00 S / 20:15 S órfã / 21:00 E / 10:45 S D+1`. O pós-fecho recebe dois C9 provisórios, `870/480` e `825/480`, e limpa ambos. Os dois pares permanecem fechados com o mesmo dia dono. `app/ponto/turnos.py:191`, `app/ponto/turnos.py:213`, `app/ponto/turnos.py:329`, `app/ponto/turnos.py:1553`
- **SEM ACHADO — limiar de saída, virada e pausa no mesmo caso.** Cadastro `21:30–05:42`, marcas `17:30 E / 18:30 S / 20:30 E / 08:42 S D+1`. A `08:42` sai C9 `912/732`. A `08:42:01` o C9 some. Nos dois casos fica um par fechado de D com pausa real de 120 min. No envelope absoluto, `19:00 E → 21:00 S D+1`, cadastro `19:00–07:00`, fecha com C9 `1560/960` em 26 h exatas. Com mais 1 s, ficam entrada aberta e saída órfã. `app/ponto/turnos.py:55`, `app/ponto/turnos.py:172`, `app/ponto/turnos.py:345`, `app/ponto/turnos.py:848`, `app/ponto/janela_he.py:41`, `app/ponto/motor_calculo_v2.py:2044`

## 5. SEM ACHADO — a mudança da catraca é legítima para o que ela mede

O AST vivo bateu com composição, identidades, contagens, linhas e `CLASSIFICAR`. O caminho novo `parear_turnos → _aplicar_l084_do_dia_a_c9 → _borda_posicional → _pares_marcados` põe na composição do juiz o `zip` com passo 2 que antes contava como A1 externo. Ao desligar só a chamada final em memória, A1 voltou de `5` para `6` e pareadores de `8` para `9`. Derivações ficaram em `77` e B1 em `74`. Os três sítios B1 do pareador batem em `3194`, `3163` e `2316`. Esse censo mede alcançabilidade estática. A duplicação semântica e a perda de encaminhamento do item 1 seguem bloqueantes. `app/core/medida_turno_do_par.py:336`, `app/core/medida_turno_do_par.py:381`, `app/core/tests/test_medida_turno_do_par.py:108`, `app/core/tests/test_medida_turno_do_par.py:347`, `app/core/tests/test_medida_turno_do_par.py:555`, `app/ponto/turnos.py:862`, `app/ponto/turnos.py:1556`

## 29/11 11:10 · sessao f127481d7f31 · INVENTARIO-GERADOR · leitura · origem=Code

| id | estado_17_11 | estado_hoje | prova | dossie | mapa | censo | leis_com_arquivo_linha | matriz_como_red | perguntas_de_lei | dependencias_de_codigo | tamanho |
|---|---|---|---|---|---|---|---|---|---|---|---|
| PERGUNTA-SEM-SELO | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:37 / BACKLOG.md:808 / RELATO.md:5366 | [nao verificado] | [nao verificado] | parcial logs/pergunta_sem_selo/c7/censo.r (RELATO.md:5366) | [nao verificado] | parcial logs/pergunta_sem_selo/raia1_red_causa.out (RELATO.md:7387) | parcial RELATO.md:7387 / RELATO.md:5366 | FECHAR2 / FIO-E0-V4-E1-ENTRADAS / app/chamados/juizes.py (BACKLOG.md:808 / RELATO.md:5366) | [nao verificado] |
| JUIZ-DO-PAR-DUAS-ENTRADAS | REGISTRADA | NO AR hoje | GRADE-MESTRA.md:38 / BACKLOG.md:895 / b3bf529e / RELATO.md:4493 | [nao verificado] | [nao verificado] | [nao verificado] | sim CORTES.md:461 | parcial app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py (RELATO.md:7165) | sim RELATO.md:7203 | app/escala/utils.py:595 / app/ponto/turnos.py (RELATO.md:7165) | [nao verificado] |
| COBERTURA-PARCIAL-UM-JUIZ | PARADA | NO AR hoje | GRADE-MESTRA.md:39 / RELATO.md:13209 / 97bcb01c | [nao verificado] | sim MAPA.md:143 | parcial logs/cobparc/v4/pm/postmortem.r (RELATO.md:13107) | sim CORTES.md:462 / CORTES.md:466 / LEIS.md:145 | parcial logs/cobparc/h10/red.log (RELATO.md:13193) | sim RELATO.md:6077 / RELATO.md:13209 | app/ponto/services/cartorio.py / app/ponto/supra_juiz.py (RELATO.md:6077 / RELATO.md:6082) | [nao verificado] |
| FIO-LE-O-JUIZ | REGISTRADA | NO AR hoje | GRADE-MESTRA.md:40 / RELATO.md:7356 / RELATO.md:7262 / 7c9e4c27 | [nao verificado] | [nao verificado] | [nao verificado] | sim CORTES.md:459 | parcial RELATO.md:7304 | sim RELATO.md:7369 / RELATO.md:7379 | FECHAR-PERGUNTA-A-PREMISSA (BACKLOG.md:913) / app/chamados/services/fio.py:228 | [nao verificado] |
| CXR-TELA-LE-O-MOTOR | REGISTRADA | NO AR hoje | GRADE-MESTRA.md:41 / RELATO.md:5382 / RELATO.md:5390 / 94d41ea5 | [nao verificado] | [nao verificado] | [nao verificado] | sim LEIS.md:88 (RELATO.md:5383) | parcial logs/cxr_tela/red_head.log (RELATO.md:5384) | sim RELATO.md:5389 / RELATO.md:5390 | app/ponto/services/cxr_na_lista.py:142 / app/escala/services/cadastro_realidade.py:939 | [nao verificado] |
| C6-TETO-MARCO-PENDENTE | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:42 / BACKLOG.md:938 | [nao verificado] | [nao verificado] | [nao verificado] | sim LEIS.md:100 / BACKLOG.md:938 | [nao verificado] | [nao verificado] | app/chamados/juizes.py:1502 | [nao verificado] |
| PASSIVO-VALIDADO-K6 | REGISTRADA | NO AR hoje | GRADE-MESTRA.md:43 / RELATO.md:943 / RELATO.md:693 / ce4a9887e | [nao verificado] | [nao verificado] | [nao verificado] | sim RELATO.md:7543 | parcial logs/E4C-F5-1_2/v4/prova/ (RELATO.md:943) | sim RELATO.md:7543 | E4C-F5 (RELATO.md:943) / app/chamados/services/passivo_validado.py:133 / app/folha/export.py:661 | [nao verificado] |
| PROGRAMA-CELULA-E-O-DIA | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:44 / BACKLOG.md:941 | parcial app/docs/ADR/0002-celula-e-o-dia.md:3 | parcial app/docs/ADR/0002-celula-e-o-dia.md:6 | [nao verificado] | sim app/docs/ADR/0002-celula-e-o-dia.md:26 | parcial app/docs/ADR/0002-celula-e-o-dia.md:36 | [nao verificado] | app/ponto/portas/celula.py / app/ponto/status_dia.py (app/docs/ADR/0002-celula-e-o-dia.md:44) | [nao verificado] |
| GRADE-FOLGA-JUIZ | REGISTRADA | NO AR hoje | GRADE-MESTRA.md:45 / RELATO.md:13105 / RELATO.md:13133 / 6f583cbc | [nao verificado] | sim MAPA.md:110 | [nao verificado] | sim CORTES.md:504 | parcial logs/grade_juiz/vb/red_morde_calendario_ativo.log (RELATO.md:13098) | sim BACKLOG.md:965 / CORTES.md:504 | app/ponto/precedencia.py:212 / app/ponto/services/cartorio.py / app/escala/utils.py (RELATO.md:13133) | [nao verificado] |
| A2-RAISE-NO-FUROS | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:46 / BACKLOG.md:1004 | [nao verificado] | [nao verificado] | [nao verificado] | parcial BACKLOG.md:1004 | [nao verificado] | [nao verificado] | app/relatorios/furos.py:195 / app/escala/services/leitor_celula.py (app/relatorios/furos.py:195) | [nao verificado] |
| O261-E-F5C-PERGUNTA-SEM-ACAO-POSSIVEL | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:47 / BACKLOG.md:1017 / RELATO.md:1646 | parcial RELATO.md:1640 | [nao verificado] | [nao verificado] | sim CORTES.md:501 / LEIS.md:69 | [nao verificado] | sim RELATO.md:1641 / RELATO.md:1645 | app/chamados/services/raiox.py:160 / app/chamados/services/fio.py:310 / FIO-E0-V4-E3-LEITORES (RELATO.md:1646) | [nao verificado] |
| E1-PERGUNTA-AO-DP-CONTADOR | PARADA | PARADA | GRADE-MESTRA.md:48 / BACKLOG.md:1019 / RELATO.md:6342 | [nao verificado] | [nao verificado] | [nao verificado] | sim RELATO.md:6345 | [nao verificado] | sim docs/E1-PERGUNTA-AO-DP-CONTADOR.md (RELATO.md:6342) | [nao verificado] | [nao verificado] |
| V-FASE-AS-OF-CADASTRO-SEM-LINHA | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:49 / BACKLOG.md:1024 | [nao verificado] | [nao verificado] | [nao verificado] | sim LEIS.md:122 (BACKLOG.md:1024) | [nao verificado] | [nao verificado] | E6 / C10 (BACKLOG.md:1024) | [nao verificado] |
| BUG-ENC-CELULAS-FORMA | INTERROMPIDA | NO AR hoje | GRADE-MESTRA.md:50 / BACKLOG.md:1067 / RELATO.md:3607 / 7825fec5b | [nao verificado] | [nao verificado] | sim logs/bug_enc/censo_v1.r (BACKLOG.md:1067 / RELATO.md:13121) | sim LEIS.md:140 (BACKLOG.md:1948) | parcial app/ponto/tests/test_bug_enc_celulas_forma.py:1 (RELATO.md:3628) | [nao verificado] | app/ponto/turnos.py:2141 / app/ponto/services/cartorio.py (BACKLOG.md:1067) | [nao verificado] |
| MODO-COMUM-OUT-DO-LOTE | REGISTRADA | NO AR hoje | GRADE-MESTRA.md:51 / BACKLOG.md:1082 / fc62165a / RELATO.md:5978 | [nao verificado] | sim MAPA.md:27 | sim BACKLOG.md:1082 / RELATO.md:5978 | [nao verificado] | parcial app/ponto/tests/test_out_do_lote.py (MAPA.md:27) | [nao verificado] | app/ponto/services/cartorio.py (MAPA.md:27) / app/core/management/commands/gerar_diagrama.py (RELATO.md:5975) | [nao verificado] |
| BACKFILL-UNICO | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:52 / BACKLOG.md:1083 / CORTES.md:505 | [nao verificado] | [nao verificado] | [nao verificado] | sim LEIS.md:145 / CORTES.md:505 | [nao verificado] | sim BACKLOG.md:1083 | COBPARC-HORIZONTE-10 / app/ponto/services/cartorio.py (LEIS.md:145) | [nao verificado] |
| ISENTO-PONTO-JUIZ-REGISTRADO | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:53 / BACKLOG.md:1091 | [nao verificado] | [nao verificado] | parcial BACKLOG.md:1091 | [nao verificado] | [nao verificado] | [nao verificado] | app/core/constants.py:13 / app/ponto/services/cartorio.py (BACKLOG.md:1091) | [nao verificado] |
| RESPONDIDA-SEM-TEXTO-DUAS-COPIAS | REGISTRADA | NO AR hoje | GRADE-MESTRA.md:54 / RELATO.md:3525 / 3adf703e3 / app/chamados/juizes.py:1524 | [nao verificado] | [nao verificado] | [nao verificado] | sim LEIS.md:151 | parcial app/chamados/tests/test_f1nova_b1_juiz_respondida.py:30 | [nao verificado] | app/chamados/juizes.py:1629 / app/chamados/services/vigia_fio.py:780 | [nao verificado] |
| DIA-DA-PERGUNTA-E-O-TURNO | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:55 / BACKLOG.md:1162 / RELATO.md:6830 / RELATO.md:6831 | [nao verificado] | [nao verificado] | sim logs/o261/codex_ctx_data_escritores.txt (RELATO.md:6830) | [nao verificado] | parcial RELATO.md:6832 | [nao verificado] | O261-VETO-NA-PORTA / app/chamados/models.py / app/ponto/turnos.py (RELATO.md:6830 / RELATO.md:6831) | [nao verificado] |
| O261-VETO-NA-PORTA | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:56 / BACKLOG.md:1163 / RELATO.md:6789 | [nao verificado] | sim MAPA.md:176 | [nao verificado] | sim CORTES.md:500 / RELATO.md:6828 | parcial logs/o261/veto_a2/red_base.log (RELATO.md:6785) | sim RELATO.md:6828 | app/chamados/models.py / app/ponto/services/furos_vetados.py (RELATO.md:6785) | [nao verificado] |
| EXPIRACAO-DA-ABERTA-COPIA-ANTIGA | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:57 / BACKLOG.md:1213 / app/ponto/selecao_periodo.py:281 | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | ORFAS (BACKLOG.md:1213) / app/ponto/selecao_periodo.py:281 / app/ponto/turnos.py:2029 | [nao verificado] |
| JUIZ-PERGUNTA-VIVA-MUDA-SEM-FATO | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:58 / BACKLOG.md:1214 / RELATO.md:7341 | [nao verificado] | [nao verificado] | parcial logs/pvmuda/censo_passivo.out (RELATO.md:7344) | parcial LEIS.md:65 / BACKLOG.md:1215 | parcial logs/pvmuda/red_32a4b918.out (RELATO.md:7342 / RELATO.md:7344) | [nao verificado] | app/chamados/services/validacao.py / app/chamados/services/materializacao.py (RELATO.md:7341 / RELATO.md:7344) | [nao verificado] |
| JUIZ-DE-DONO-DO-DIA | PARADA | PARADA | GRADE-MESTRA.md:59 / BACKLOG.md:2111 / RELATO.md:12774 | parcial RELATO.md:1650 | [nao verificado] | [nao verificado] | sim LEIS.md:122 / CORTES.md:615 | [nao verificado] | sim RELATO.md:1652 / CORTES.md:615 | app/ponto/management/commands/e6_oraculo.py:53 (CORTES.md:615) | [nao verificado] |
| VINCULO-LINHA-DO-TEMPO | PARADA | PARADA | GRADE-MESTRA.md:60 / BACKLOG.md:1265 / RELATO.md:3634 | [nao verificado] | [nao verificado] | sim logs/ORDEM-VIVA-1511/VINCULO-LINHA-DO-TEMPO/censo.r (RELATO.md:3634) | sim LEIS.md:67 | parcial BACKLOG.md:1265 | parcial RELATO.md:1762 / RELATO.md:1763 | ESMERIL-MECANICO (BACKLOG.md:1265) / app/colaboradores/services/vinculo.py / app/ponto/turnos.py (RELATO.md:3634) | grande (RELATO.md:3634) |
| O-DIA-PAGO | REGISTRADA | PARADA | GRADE-MESTRA.md:61 / RELATO.md:3227 / BACKLOG.md:1279 | [nao verificado] | [nao verificado] | parcial RELATO-ARQUIVO.md:24485 / BACKLOG.md:1267 | sim LEIS.md:155 | parcial app/ponto/tests/test_s5b_porta_unica.py (RELATO-ARQUIVO.md:24851) | sim RELATO-ARQUIVO.md:24255 / BACKLOG.md:1279 | S5b-CALCULADOR-ESCREVE / app/ponto/services/fechamento.py (BACKLOG.md:1269 / BACKLOG.md:1279) | [nao verificado] |
| PLACAR-ESTRUTURAL | PARADA | PARADA | GRADE-MESTRA.md:62 / BACKLOG.md:1311 | [nao verificado] | sim BACKLOG.md:1311 | parcial BACKLOG.md:1311 / RELATO-ARQUIVO.md:39614 | sim LEIS.md:60 / LEIS.md:116 / LEIS.md:122 | [nao verificado] | [nao verificado] | app/core/placar_estrutural.py:627 / R4 / R6 (BACKLOG.md:1311) | [nao verificado] |
| L111-ORFAOS-DO-MOTOR | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:63 / BACKLOG.md:1319 / RELATO.md:14707 | [nao verificado] | [nao verificado] | parcial logs/o271/esmeril_orfaos.txt (BACKLOG.md:1319) | sim LEIS.md:137 | [nao verificado] | [nao verificado] | O275 / O277 (BACKLOG.md:1319) / app/ponto/calculador/regras.py:313 / app/ponto/motor_calculo_v2.py:334 | [nao verificado] |
| O219 | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:64 / BACKLOG.md:1337 / RELATO-ARQUIVO.md:39538 | parcial logs/o219/CONTRATO_DE_ENTRADA.md (BACKLOG.md:1343) | sim BACKLOG.md:1337 | parcial RELATO-ARQUIVO.md:39530 | sim LEIS.md:155 / LEIS.md:156 | parcial app/ponto/tests/test_o219_versao_da_regra.py:108 | sim BACKLOG.md:1337 | app/ponto/services/cartorio.py:490 / app/ponto/services/fechamento.py (RELATO-ARQUIVO.md:39527) / O211 (BACKLOG.md:1337) | [nao verificado] |
| O228 | REGISTRADA | NO AR hoje | GRADE-MESTRA.md:65 / BACKLOG.md:1341 / RELATO-ARQUIVO.md:39600 / 31fce87c | [nao verificado] | sim BACKLOG.md:1341 | sim bin/esmeril_celula_censo_de_hoje.txt / bin/esmeril_turno_censo_de_hoje.txt (RELATO-ARQUIVO.md:39625 / RELATO-ARQUIVO.md:39696) | sim LEIS.md:131 / LEIS.md:133 / LEIS.md:137 | sim bin/tests/test_esmeril_turno_censo.sh (RELATO-ARQUIVO.md:39602) | sim RELATO-ARQUIVO.md:39619 | app/ponto/turnos.py / bin/esmeril_turno_censo.py / bin/esmeril_celula_censo.py (RELATO-ARQUIVO.md:39624 / RELATO-ARQUIVO.md:39625 / RELATO-ARQUIVO.md:39696) | [nao verificado] |
| O218 | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:66 / BACKLOG.md:1354 | [nao verificado] | sim BACKLOG.md:1354 | parcial logs/o218/CENSO_PORTA_SOMBRA.md (BACKLOG.md:1344) | sim LEIS.md:122 / LEIS.md:136 | parcial BACKLOG.md:1354 | [nao verificado] | O217 (BACKLOG.md:1354) / app/ponto/services/cartorio.py:2078 / bin/sombra.sh (BACKLOG.md:1344) | [nao verificado] |
| O221 | REGISTRADA | NO AR hoje | GRADE-MESTRA.md:67 / RELATO.md:12816 / RELATO-ARQUIVO.md:34117 / 1f3d616f | [nao verificado] | sim BACKLOG.md:1355 | sim RELATO-ARQUIVO.md:34143 / RELATO-ARQUIVO.md:34144 | sim LEIS.md:127 / LEIS.md:131 / LEIS.md:133 | parcial bin/tests/test_papel_prazo_nao_deriva.sh (RELATO-ARQUIVO.md:34043) | [nao verificado] | O218 / O139 (BACKLOG.md:1355 / RELATO-ARQUIVO.md:34037) / app/core/censo_escritas.py (RELATO-ARQUIVO.md:34144) | [nao verificado] |
| O129 | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:68 / BACKLOG.md:1360 | [nao verificado] | [nao verificado] | parcial BACKLOG.md:1360 | sim LEIS.md:64 | [nao verificado] | [nao verificado] | O127 / O124 (BACKLOG.md:1360) / app/core/configuracao_efeito.py:38 | [nao verificado] |
| O117 | PARADA | PARADA | GRADE-MESTRA.md:69 / BACKLOG.md:1374 / RELATO-ARQUIVO.md:24143 | [nao verificado] | [nao verificado] | sim RELATO-ARQUIVO.md:24129 | [nao verificado] | parcial app/escala/tests/test_leitor_celula_minutos_pela_autoridade.py (BACKLOG.md:1374) | sim RELATO-ARQUIVO.md:24143 / RELATO-ARQUIVO.md:24144 | app/escala/tests/test_leitor_celula_minutos_pela_autoridade.py (BACKLOG.md:1374) | [nao verificado] |
| O105 | PARADA | PARADA | GRADE-MESTRA.md:70 / BACKLOG.md:1386 | [nao verificado] | [nao verificado] | parcial logs/txt_dominio/ (BACKLOG.md:1386) | [nao verificado] | [nao verificado] | sim BACKLOG.md:1386 | app/folha/export.py:844 (BACKLOG.md:1386) | [nao verificado] |
| O44 | REGISTRADA | NO AR hoje | GRADE-MESTRA.md:71 / RELATO.md:12815 / 4c9cad930 | [nao verificado] | sim BACKLOG.md:1465 | sim RELATO-ARQUIVO.md:12464 | sim LEIS.md:91 / LEIS.md:133 / LEIS.md:136 / LEIS.md:138 | sim app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:138 | sim BACKLOG.md:1465 | app/chamados/juizes.py / app/ponto/services/cartorio.py (RELATO-ARQUIVO.md:43288) | [nao verificado] |
| O54 | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:72 / BACKLOG.md:2671 / BACKLOG.md:2672 / RELATO.md:344 | [nao verificado] | sim logs/ESPELHO-VERDADE-FECHO/V0/mapa.md (BACKLOG.md:2664) | parcial logs/ESPELHO-VERDADE-FECHO/V0/causas.md (RELATO.md:3479) | [nao verificado] | [nao verificado] | sim BACKLOG.md:2670 / RELATO.md:3605 | O48 / O252 / O254 / O257 (BACKLOG.md:2671) / app/core/espelho_verdade.py:200 | [nao verificado] |
| O95 | PARADA | PARADA | GRADE-MESTRA.md:73 / BACKLOG.md:1513 / RELATO.md:3633 | [nao verificado] | parcial RELATO.md:3633 | parcial logs/ORDEM-VIVA-1511/O95/ (RELATO.md:3635) / logs/O95-DIFF-RESGATE-1511.out (RELATO.md:3629) | sim LEIS.md:100 | parcial app/ponto/tests/test_o95_pausa_so_absorve_quem_voltou.py:58 | [nao verificado] | app/ponto/turnos.py:1106 | [nao verificado] |
| O92 | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:74 / BACKLOG.md:1517 | [nao verificado] | sim BACKLOG.md:1517 | sim BACKLOG.md:1517 | [nao verificado] | parcial app/escala/tests/test_escalas_alimentadas_do_dia.py:82 | [nao verificado] | app/ponto/calculador/alimentacao.py / app/folha/porta_export.py / app/relatorios/pdf_espelho.py / app/ponto/models.py / app/escala/utils.py (BACKLOG.md:1517) | pequena (BACKLOG.md:1517) |
| O136 | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:75 / BACKLOG.md:1531 | [nao verificado] | [nao verificado] | sim BACKLOG.md:1531 | sim app/core/juizes.py:228 (BACKLOG.md:1531) | [nao verificado] | [nao verificado] | O134 (BACKLOG.md:1531) / app/ponto/motor_calculo_v2.py:3840 / app/escala/servico_jornada.py:130 | [nao verificado] |
| CHAMADO-EM-RAIA | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:76 / BACKLOG.md:1536 / RELATO-ARQUIVO.md:34128 / RELATO-ARQUIVO.md:34134 | parcial RELATO-CHAMADO-EM-RAIA.md:152 | sim BACKLOG.md:1536 | sim RELATO-CHAMADO-EM-RAIA.md:27 / RELATO-ARQUIVO.md:34144 | sim LEIS.md:67 (RELATO-CHAMADO-EM-RAIA.md:20) | parcial RELATO-CHAMADO-EM-RAIA.md:226 | sim RELATO-CHAMADO-EM-RAIA.md:9 | O123 / O139 (BACKLOG.md:1536) / app/core/censo_escritas.py:720 | grande (RELATO-ARQUIVO.md:34143 / RELATO-ARQUIVO.md:34144) |
| DOSSIES-DAS-CELULAS | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:77 / BACKLOG.md:1538 / RELATO-ARQUIVO.md:31343 | sim BACKLOG.md:1538 | sim BACKLOG.md:1538 | parcial BACKLOG.md:1538 | sim LEIS.md:128 / LEIS.md:136 / LEIS.md:152 (BACKLOG.md:1307 / BACKLOG.md:1538) | parcial BACKLOG.md:1538 | sim RELATO-ARQUIVO.md:31345 | O134 / SITUACAO-E-LAMPADA / app/ponto/services/bordas_realizado.py (BACKLOG.md:1538) | [nao verificado] |
| O142 | REGISTRADA | NO AR hoje | GRADE-MESTRA.md:78 / RELATO-ARQUIVO.md:37752 / RELATO-ARQUIVO.md:37754 / d1689254 | sim BACKLOG.md:1540 | sim BACKLOG.md:1540 / RELATO-ARQUIVO.md:28930 | sim RELATO-ARQUIVO.md:28930 / RELATO-ARQUIVO.md:38968 | sim LEIS.md:125 | sim app/ponto/tests/test_o142_turno_invariante_na_janela.py:182 | [nao verificado] | app/ponto/turnos.py:1850 (BACKLOG.md:1540) | [nao verificado] |
| O177 | REGISTRADA | NO AR hoje | GRADE-MESTRA.md:79 / RELATO-ARQUIVO.md:24004 / app/ponto/juiz_batida.py:132 / app/ponto/juiz_batida.py:293 | [nao verificado] | [nao verificado] | parcial BACKLOG.md:1574 | [nao verificado] | sim app/ponto/tests/test_o119_intra_de_todas_as_pausas.py:100 | [nao verificado] | O119 (RELATO-ARQUIVO.md:24002) / app/ponto/juiz_batida.py:293 / app/ponto/motor_calculo_v2.py:721 | [nao verificado] |
| O178 | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:80 / BACKLOG.md:1575 | [nao verificado] | [nao verificado] | parcial BACKLOG.md:1575 | sim LEIS.md:122 / LEIS.md:96 | [nao verificado] | [nao verificado] | app/pautas/models.py:76 (BACKLOG.md:1575) | [nao verificado] |
| O179 | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:81 / BACKLOG.md:1576 | [nao verificado] | [nao verificado] | parcial BACKLOG.md:1576 | sim LEIS.md:122 | [nao verificado] | [nao verificado] | app/folha/export.py:869 (BACKLOG.md:1576) | [nao verificado] |
| O180 | PARADA | PARADA | GRADE-MESTRA.md:82 / BACKLOG.md:1577 | [nao verificado] | [nao verificado] | sim logs/placar_estrutural/ (BACKLOG.md:1577) | sim LEIS.md:122 | [nao verificado] | sim BACKLOG.md:1577 | app/ponto/portas/celula.py:112 (BACKLOG.md:1577) | [nao verificado] |
| O183 | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:83 / BACKLOG.md:1580 / RELATO-ARQUIVO.md:38085 | [nao verificado] | sim BACKLOG.md:1580 | sim BACKLOG.md:1580 | sim CLAUDE.md:25 / LEIS.md:122 (RELATO-ARQUIVO.md:38090) | parcial app/chamados/tests/test_porta_chamado_ciclo.py:486 | [nao verificado] | O130 (BACKLOG.md:1580) / app/chamados/juizes.py:2606 / app/chamados/models.py:1152 | [nao verificado] |
| O229 | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:84 / BACKLOG.md:1608 | [nao verificado] | sim BACKLOG.md:1608 | parcial logs/o145_dois_v3.out (BACKLOG.md:1608) | sim LEIS.md:115 / LEIS.md:116 / LEIS.md:122 | nao BACKLOG.md:1608 | nao BACKLOG.md:1608 | O145 / O197 / app/ponto/services/espelho.py / app/escala/utils.py (BACKLOG.md:1608) | [nao verificado] |
| O216 | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:85 / BACKLOG.md:1610 | [nao verificado] | [nao verificado] | [nao verificado] | sim LEIS.md:129 / LEIS.md:136 | [nao verificado] | [nao verificado] | O195 (BACKLOG.md:1610) / app/ponto/turnos.py:1850 | [nao verificado] |
| SOBRA-NA-BORDA-O-QUE-FICOU | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:86 / BACKLOG.md:1635 / RELATO.md:2756 | parcial DOSSIES.md:193 | parcial BACKLOG.md:1635 | parcial BACKLOG.md:1635 | [nao verificado] | [nao verificado] | [nao verificado] | BUG-SOBRA-TIPO-TROCADO / app/escala/utils.py:595 (BACKLOG.md:1635) | [nao verificado] |
| ATA-NAO-DISPENSA-JUSTIFICADA | PARADA | NO AR hoje | GRADE-MESTRA.md:87 / RELATO.md:8918 / RELATO.md:8881 / 44e268a8 | [nao verificado] | [nao verificado] | parcial BACKLOG.md:1658 | sim LEIS.md:95 (RELATO.md:8921) | parcial app/ponto/tests/test_ausencia_ata_dispensa.py (RELATO.md:8920) | [nao verificado] | app/ponto/services/cartorio.py / app/escala/utils.py (RELATO.md:8920) | [nao verificado] |
| CONCORDE-PREVISTO-ZERO | REGISTRADA | REGISTRADA | GRADE-MESTRA.md:88 / BACKLOG.md:1660 | [nao verificado] | [nao verificado] | parcial RELATO.md:8949 | [nao verificado] | [nao verifica

[truncado em 20000 de 78868 caracteres]

## 29/11 11:06 · sessao 93149d8fff0b · AUSENCIA-EFEITO-PELO-ESTADO · construtor · origem=Code

Alterei apenas `ponto/tests/test_aus_salvar_erro.py`. O teste agora exige que o ramo `t.tipo === 'erro'` termine com `return` antes do `history.replaceState` que grava `ausenciaEditada` e antes de `location.reload()`. O template já segue essa ordem e usa `ausenciaEditada` para reabrir o painel no `DOMContentLoaded`. [Teste](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/ponto/tests/test_aus_salvar_erro.py:71) [Recusa e recarga](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/templates/ponto/ausencias.html:261) [Reabertura](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/templates/ponto/ausencias.html:202)

**Execução isolada, sem banco.** Reproduzi o `ValueError` da asserção antiga (`erro.txt:7879–7882`). O teste atualizado passou com o template da cópia e falhou por asserção em cada mutante aplicado em memória. [Teste executado](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/ponto/tests/test_aus_salvar_erro.py:64) [nao verificado]

- Mover `location.reload()` para antes do `if` de recusa falhou na checagem da ordem da recarga. [Asserção](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/ponto/tests/test_aus_salvar_erro.py:77)
- Mover `history.replaceState` com `ausenciaEditada` para antes do mesmo `if` falhou na checagem da ordem do registro da edição. [Asserção](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/ponto/tests/test_aus_salvar_erro.py:76)
- Remover o `return` do ramo de recusa falhou na checagem da saída do callback. [Asserção](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/ponto/tests/test_aus_salvar_erro.py:73)

A busca por `abrirPainel(id, row)`, `aus-row.ativo` e `data-col=data` encontrou apenas a asserção substituída e a regra CSS. Os testes vizinhos conferem o `onsubmit` e o estado após a recarga, sem depender das âncoras antigas. [CSS](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/templates/ponto/ausencias.html:15) [Formulário](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/ponto/tests/test_drawer_ausencia_no_molde.py:124) [Smoke](/home/ronald/wt-codex-ausencia-efeito-pelo-estado-091509/app/core/tests/test_smoke_clique_ausencia_efeito.py:175) [nao verificado]

Suíte inteira e certificação pelo Code e pelo opus [nao verificado]. [nao verificado]

## 29/11 10:59 · sessao e53eff328fbc · - · - · origem=Ronald (tmux)

Linhas 62–85 da ESPINHA-E conferidas. São 14 `REGISTRADA`, 5 `PARADA` e 5 `NO AR hoje`. Os cinco rótulos `NO AR hoje` recuperam entregas anteriores a 17/11: O228 em 10/10, O221 em 08/10, O44 em 12/10, O142 em 04/10 e O177 pelo escopo da O119 em 02/10. Não encontrei transição posterior comprovada da obra inteira no lote. [app/docs/RELATO-ARQUIVO.md:39600] [app/docs/RELATO.md:12816] [app/docs/RELATO.md:12815] [app/docs/RELATO-ARQUIVO.md:37752] [app/docs/RELATO-ARQUIVO.md:24004] [app/ponto/juiz_batida.py:132] [app/ponto/juiz_batida.py:293]

A contagem de 78 aparece também na leitura de 20/11, que registrou 78 no total e 75 faltantes e disse que a grade seguia sem edição. A tabela da cópia tem 77 linhas, incluindo PRE-MAPA-E4D e ESPURIAS-PRE-MAPA, registradas em 18/11 no marco `aaa4daf76`. O ID da 78ª linha da leitura de 20/11 está [nao verificado]. [app/docs/RELATO.md:1830] [app/docs/RELATO.md:1832] [app/docs/GRADE-MESTRA.md:37] [app/docs/GRADE-MESTRA.md:108] [app/docs/GRADE-MESTRA.md:109] [app/docs/GRADE-MESTRA.md:113] [app/docs/RELATO.md:6475]

## 29/11 10:58 · sessao 1c062981301d · - · - · origem=Ronald (tmux)

Auditoria das linhas 37–61 concluída em modo somente leitura. As provas, os ritos e as dependências verificadas foram encaminhados ao coordenador.

- Dez rótulos diferem da foto. O único pouso comprovado após 17/11 nessa faixa é `PASSIVO-VALIDADO-K6`, integrado em `f48d00eac` e publicado com a F5 em `ce4a9887e`. [app/docs/RELATO.md:943] [app/docs/RELATO.md:693] [app/chamados/services/passivo_validado.py:133]
- `COBERTURA-PARCIAL-UM-JUIZ` foi fechada e publicada em `97bcb01c`. A fatia de justificativa foi registrada como obra separada. [app/docs/RELATO.md:13209] [app/docs/CORTES.md:462]
- A contagem histórica de 78 aparece em um levantamento de 20/11 que registrou 78 obras e 75 faltantes, com a grade sem alteração naquele marco. A identidade da linha adicional está [nao verificado]. [app/docs/RELATO.md:1830] [app/docs/RELATO.md:1832]

## 29/11 10:57 · sessao 8b37489b187f · - · - · origem=Ronald (tmux)

Leitura das linhas 86–103 da ESPINHA-E enviada para consolidação. A transição pós-foto comprovada nesse recorte é `DIA-DA-BATIDA-JUIZ-UNICO` para `PARADA` por dependência de `PAR-PELO-TURNO`. [app/docs/RELATO.md:14076] [app/docs/RELATO.md:16088]

`ATA-NAO-DISPENSA-JUSTIFICADA`, `REABRIR-PERGUNTA-A-PREMISSA`, `PERGUNTA-DO-DIA-EM-CURSO` e a entrega absorvida de `PASSADO-SEM-MARCOS-SEM-TETO` têm pousos anteriores a 17/11. [app/docs/RELATO.md:8918] [app/docs/RELATO.md:8270] [app/docs/RELATO.md:7776] [app/docs/RELATO.md:5080] [app/docs/CORTES.md:508]

`O327` continua com a trava registrada para a competência 10. O fechamento por medida de 26/11 abrange a fatia da competência 11. [app/docs/BACKLOG.md:1805] [app/docs/BACKLOG.md:1806]

## 29/11 10:49 · sessao 59c43bea7216 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · sonda · origem=Code

Rodei a sonda anexa como está. A execução local parou em `ModuleNotFoundError: No module named 'django.core'`, antes de abrir o shell ou consultar o banco. A análise usa a saída raspada fornecida e o código da cópia. `app/manage.py:11`.

1. **A guarda que mantém o 36424 vivo na decisão sondada é `_gate_pergunta_viva`.** A pergunta **52715**, ancorada no 36424, continua viva pelo C6 mesmo com o chamado projetado como `resolvido`. A competência do fato está aberta e o plano devolve `reatas=None`. A guarda retorna `False`. Qual entrada de produção chegou à guarda numa passada anterior **[nao verificado]**. `app/chamados/models.py:368–414,429–450,708–712`.

2. **`_decisao_do_fechamento` recusa.** A matriz permite `em_analise → resolvido`, e as guardas de premissa e de conversa passam. A decisão completa devolve `None` pelo motivo `pergunta_viva_na_competencia_aberta`. A 52715 está sem resposta, sem validação e sem materialização. Seu marco `fim` está aceso, mas o degrau que usa essa evidência antes do veredito exige materialização. O degrau seguinte lê `cobranca_indevida` em `VEREDITOS_ACUSAM` e mantém a pergunta viva. Esse mesmo veredito exclui a 52715 do seletor E2. `app/chamados/catalogo/motor.py:110–117`, `app/chamados/models.py:691–712,441–450`, `app/chamados/juizes.py:1502–1524,1547–1570`, `app/chamados/reconciliador.py:747–762`, `app/escala/models.py:1780`.

3. **A lavra atual retém 01/11.** O retentor entra no ramo `c.veredito in CelulaDia.VEREDITOS_ACUSAM`. O único protesto, `COBRANCA_SEM_FURO`, fica fora das duas isenções desse ramo. O dia sai como `espelho_cobranca_indevida` e o export retorna `fora / furo_espelho`. `app/folha/export.py:1282–1297,1409–1431,1086–1091`, `app/ponto/supra_juiz.py:47–49`, `app/escala/models.py:1780`.

4. **Quantos dos 25 SC-A repetem esse predicado: [nao verificado].** O BACKLOG registra 25 colab-dia na medição de abertura. A sonda avalia a guarda e o plano C6 apenas para o 36424. `app/docs/BACKLOG.md:2414`, anexo `r.md`, seção 2 **[nao verificado]** na cópia.

### Entrega ao construtor

**Sítio mínimo proposto:** a seleção `_protesta` do cartório e o encaminhamento já existente para **lavra → E2 → `reconciliar` → rejulgamento**. O caso chega com `marcos_acesos=None` porque o chamado `turno_aberto/saida_pendente` carece de marcos nomeados no contexto. O recorte a tratar é o chamado com dia forte, premissa de turno morto no catálogo e prova positiva, pelo juiz do marco, de que o `fim` da pergunta ancorada está aceso na ata do próprio julgamento. Encaminhar esse caso pela sequência existente permite que E2 leia a nova lavra antes de a porta conferir C6. A eficácia desse ajuste em execução está **[nao verificado]**. `app/ponto/services/lastro.py:62–79,170–181`, `app/chamados/reconciliador.py:248–265`, `app/chamados/juizes.py:974–1021`, `app/ponto/services/cartorio.py:1469–1507,1575–1578,1019–1049`.

**RED 1 ajustado.** Reproduzir o 36424 vivo e na fila, sem marcos nomeados, com as quatro lâmpadas acesas, lavra `cobranca_indevida / COBRANCA_SEM_FURO` e uma 52715 equivalente, sem resposta nem materialização, em disputa já fechada. Antes de julgar, exigir `fato_do_marco_no_espelho=True`, `e2_aptidao=False`, C6 vivo no pós-estado, `reatas=None` e recusa da porta. Rodar `julgar_celula(..., apply_=True, forcar=True)` e exigir que a nova lavra preceda o carimbo E2, que a pergunta deixe de estar viva antes da gravação de `resolvido/sistema` e que 01/11 saia da retenção em `o_que_segura` e no retrato montado. Repetir o julgamento e conferir que a trilha de fechamento não duplica. Execução do RED **[nao verificado]**. `app/ponto/services/cartorio.py:2078–2115,1019–1049`, `app/chamados/reconciliador.py:695–707,747–762`, `app/chamados/models.py:368–450,661–695`, `app/chamados/catalogo/motor.py:95`, `app/folha/fora_da_folha.py:295–319`, `app/folha/retrato_folha.py:1191–1213`.

## 29/11 10:47 · sessao 6dceed679b06 · FERIADO-L097-MOTOR · verificador · origem=Code

**BLOQUEIA a c5.** A distinção `None` × `{}` fecha o achado do motor, e o evento respeita a guarda de 09/2026 entregue. O bloqueio está na publicação do retrato: o dry-run e o apply dão respostas diferentes para o mesmo feriado, a revogação já gravada impede que uma repetição recupere uma relavra que falhou, e uma medição parcial passa a carimbar a foto inteira como recente. `app/ponto/motor_calculo_v2.py:1561–1578,1613–1649` · `app/ponto/services/fechamento.py:640–658,721–724,1951–1967` · `app/ponto/portas/he.py:496–525` · `app/ponto/services/he_pendente_lavrado.py:151–182,193–215`

### 1. `None` × `{}` — SEM ACHADO

**Todo escritor e leitor de `_he_decisoes`.** Em produção, `_carregar_decisoes_he` é o único escritor. Marca `_he_decisoes_lidas=True` na primeira entrada, inicia o mapa em `None`, escreve `{data: estado}` quando a consulta a `vigentes()` responde, inclusive `{}` se vier vazia, e conserva `None` na falta de ID ou na exceção. O próprio carregador lê `_he_decisoes_lidas`. Os dois leitores do mapa são `_janela_do_dia`, que trata ambos como ausência de autorização, e `_dia_sem_previsto_fora_da_janela`, que exige mapa respondido para liberar o feriado de folga certa. Os três escritores de teste são os stubs de `setattr` nas linhas 533, 560 e 573. `app/ponto/motor_calculo_v2.py:1561–1578,1613–1648,1816–1828` · `app/ponto/tests/test_feriado_um_juiz_porta.py:532–573`

**Sem colaborador, nenhum caminho encontrado passa a bloquear o que pagava.** O fechamento por fatia e a passada órfã passam ID. Espelho, esmeril, PDF e comandos que chamam diretamente o mensal também passam ID. Sem ID explícito, o carregador ainda tenta o ID do vínculo. Sem ambos, o previsto normalmente responde `None` e a L-097 sai antes de consultar o mapa. Mesmo forçando previsto zero em memória, a exceção de feriado fica dentro de `_cid is not None`: o par de 240 min ficou bloqueado tanto no ramo c4, com `{}`, quanto no c5, com `None`. Com ID e consulta vazia, os dois liberaram os 240 min. Com ID e falha injetada, só a c5 os bloqueou. Ocorrência dessa falha e valores afetados em produção [nao verificado]. `app/ponto/services/fechamento.py:344–349,932–934` · `app/ponto/services/espelho.py:1220–1221` · `app/ponto/services/esmeril_espelho.py:174–175` · `app/relatorios/pdf_espelho.py:434–437` · `app/relatorios/management/commands/diff_extrato_parcial.py:68–69` · `app/ponto/management/commands/diff_espelho_alimentacao.py:58–59` · `app/ponto/management/commands/vigiar_motor_autoridade.py:58–59` · `app/ponto/motor_calculo_v2.py:1391–1400,1564–1578,1606–1649`

**FILA — memo por instância.** O mensal reinicia os memos vizinhos, mas deixa `_he_decisoes_lidas` e `_he_decisoes` na instância. Um segundo cálculo no mesmo motor pode herdar tanto o mapa quanto uma falha de leitura. O comportamento já existia na c4. Reuso entre colaboradores nos caminhos de produção examinados [nao verificado]. `app/ponto/motor_calculo_v2.py:1561–1578,2480–2509` · `app/ponto/services/fechamento.py:331–349`

### 2. Revogação, guarda e retrato

| Item | Veredito |
|---|---|
| **09/2026 entregue** | **SEM ACHADO.** A porta agenda o evento no commit. A competência vem do dia do fato pela janela da empresa. A guarda consulta a entrega vigente via K6 e pula o colaborador antes da escrita do mensal ou de `DiaPago`. O retorno zero também impede o callback do retrato. A decisão pode ser revogada e a guarda pode registrar sua própria trilha. O comando explícito `lavrar_he_pendente --mes 9 --ano 2026 --apply` ainda pode gravar o snapshot de Gestão pela rota de lote. Os valores e hashes de produção ficam [nao verificado]. `app/ponto/portas/he.py:515–525` · `app/ponto/services/fechamento.py:37–43,640–658,721–724,971–1003,1410–1433,1645–1667,1739–1749,1951–1970` · `app/ponto/management/commands/lavrar_he_pendente.py:34–39,62–73` |
| **Um escritor do retrato** | **SEM ACHADO na escrita ORM.** `he_pendente_lavrado.lavrar` é o único ponto que persiste a chave `he_pendente`. O lote entrega o retrato inteiro. O callback lê a foto existente sob trava, troca a linha do colaborador, recalcula dois totais e chama o mesmo escritor. Sem foto existente, o callback retorna. `app/ponto/services/he_pendente_lavrado.py:25,166–215` · `app/ponto/management/commands/lavrar_he_pendente.py:62–73` |
| **Duas chamadas, um estado e uma trilha** | **SEM ACHADO para a repetição da porta após sucesso.** A primeira chamada marca a linha, tenta uma trilha de revogação e agenda um evento. A segunda encontra a mesma linha fora de `vigentes()` e retorna `ja revogada` antes das três ações. A prova em memória contou um callback e uma trilha. Auditoria persistida é best-effort. Dois comandos de lote completos podem mudar `recusas_revogadas` de `1` para `0` e atualizar `calculado_em`, pois esses campos descrevem a execução da lavra. `app/ponto/portas/he.py:417–435,488–525` · `app/core/auditoria.py:17–30` · `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:199–208` · `app/ponto/services/he_pendente_lavrado.py:135–182` · `app/inteligencia/models.py:95–96` |
| **Recuperação após falha** | **BLOQUEIA.** A revogação já está em commit quando a lavra roda. Se a lavra do motor falhar, o mensal é revertido e o evento recebe zero. O lote ainda pode medir as pontas com a decisão já revogada e publicar zero pendências enquanto a folha conserva o valor anterior. Se falhar apenas o callback, a folha e o retrato também podem divergir. Repetir a porta retorna `ja revogada` e não agenda recuperação. Verifiquei em memória a sequência do evento com retorno zero e com falha no callback. Ocorrência em produção [nao verificado]. `app/ponto/services/fechamento.py:1292–1301,1338–1342,1397–1409,1430–1433,1951–1970` · `app/ponto/services/he_pendente_lavrado.py:151–167` · `app/ponto/management/commands/lavrar_he_pendente.py:62–71` · `app/ponto/portas/he.py:496–525` |
| **Dry-run e apply** | **BLOQUEIA.** O dry-run retorna `revogada=True` antes de escrever. O lote retira a decisão do mapa local e mede de novo. O motor ainda lê a recusa vigente no banco. Na prova em memória do feriado de 240 min, o dry-run produziu **1 dia, 1 pendência, 1 revogação projetada**. Com apply, produziu **0 dias, 0 pendências, 1 revogação**. O dry-run existente cobra a contagem de revogações, sem cobrar o retrato resultante. `app/ponto/portas/he.py:512–525` · `app/ponto/management/commands/lavrar_he_pendente.py:54–66` · `app/ponto/services/he_pendente_lavrado.py:151–167` · `app/ponto/motor_calculo_v2.py:1574–1576,1645–1649` · `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:380–387` |

### 3. REDs e mutantes

**FILA — execução integral.** Executei em memória os trechos da cópia para o carregador, a guarda do par, a segunda medição, a porta e o agendamento, com dependências simuladas. O diff c5 fornecido traz os testes, sem definição ou resultado de mutantes c5. A tabela nomeia a mutação conferida e distingue o que executei do que li na asserção. Suite Django, mutantes integrais contra banco de teste e refs Git `923ed1ad7..HEAD` [nao verificado].

| RED ou selo | Veredito e mordida |
|---|---|
| **c5 — falha em `vigentes()`** | **SEM ACHADO na mordida.** Remover `self._he_decisoes is not None` liberou os 240 min em memória, como no ramo c4. A primeira asserção do RED exige `(0, 240)`. As seguintes cobram a pendência, o mensal e o retrato. O stub falha a consulta do motor e deixa disponível a consulta do espelho. `app/ponto/motor_calculo_v2.py:1645–1666` · `app/ponto/tests/test_feriado_um_juiz_porta.py:821–851` |
| **c5 — revogar pela porta** | **SEM ACHADO na mordida.** Suprimir o evento deixou zero callbacks em memória. O RED, por leitura, então falha nas 4 h que exige do mensal e de `DiaPago`. O mutante que mantém o evento e suprimiu o callback do retrato deixaria a foto anterior com um dia, contra a asserção de zero. `app/ponto/portas/he.py:525` · `app/ponto/services/fechamento.py:1951–1956` · `app/ponto/tests/test_feriado_um_juiz_porta.py:67–92,855–897` |
| **c5 — lavrador mede depois da revogação** | **SEM ACHADO na mordida.** Remover a segunda medição produziu em memória **1 dia, 1 pendência, 1 revogação**, contra **0, 0, 1** da c5. O RED cobra esse efeito antes dos callbacks externos. `app/ponto/services/he_pendente_lavrado.py:151–167` · `app/ponto/tests/test_feriado_um_juiz_porta.py:899–912` |
| **O273 — guarda 09 entregue** | **SEM ACHADO na asserção.** Suprimir o evento elimina o aviso de bloqueio exigido. Pular a guarda elimina o aviso ou permite alterar os registros que o teste compara campo a campo. O caso cobre `FechamentoMensal` e `DiaPago`. `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:246–268` · `app/ponto/services/fechamento.py:640–658,721–724,1410–1424` |
| **O273 — selo AST da porta** | **BLOQUEIA como prova de ordem ou unicidade do ato.** Mata a remoção dos nomes `_marcar_revogada` e `recalcular_por_evento`, além das escritas diretas nomeadas na asserção. Sobrevive a inverter as duas chamadas, duplicar a chamada do evento ou retirar `apos_lavra`. O RED da Gestão cobre esse último mutante pelo conteúdo. `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:401–412` · `app/ponto/tests/test_feriado_um_juiz_porta.py:876–897` |
| **Quatro REDs c4 citados no laudo** | **SEM ACHADO na leitura das asserções.** Voltar a ler recusas revogadas ou ignorar `nao` derruba uma das duas fases do primeiro. Usar a data civil derruba a cauda da virada. Suprimir a troca de estado ou o evento de autorizar derruba o terceiro. Retirar só o retorno antecipado de `autorizado` pode sobreviver nesse feriado. Usar os 30 min da decisão como teto do motor ou como minutos da linha derruba o quarto, que cobra 240. `app/ponto/tests/test_feriado_um_juiz_porta.py:714–819` · `app/ponto/motor_calculo_v2.py:1613–1649` · `app/ponto/portas/he.py:75–86,206–231` |

### 4. Classes de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz, segundo escritor fora da porta e derivação paralela | **SEM ACHADO nas regras e na persistência.** A porta conserva `vigentes()` e `acima_do_limite`. O motor conserva os juízes de turno, escala certa e feriado. Lote e callback usam `dias_na_janela`, `minutos_fora_do_dia`, `_linha_do_colaborador` e `lavrar`. A divergência do dry-run vem de aplicar a revogação ao mapa e conservar a decisão na fonte que o motor consulta. `app/ponto/portas/he.py:130–148,488–525` · `app/ponto/motor_calculo_v2.py:1624–1648` · `app/ponto/services/he_pendente_lavrado.py:56–117,151–215` |
| Relógio fora da borda | **SEM ACHADO no predicado de dinheiro.** O lote passa o mesmo instante às duas medições. O callback captura o instante do seu próprio ato de leitura. O problema do relógio publicado está no significado de `calculado_em`. `app/ponto/services/he_pendente_lavrado.py:130–145,155–162,193–215` · `app/ponto/services/espelho.py:1306–1310` |
| Ordem de trava | **SEM ACHADO de inversão. BLOQUEIA a serialização do retrato.** A porta trava `DecisaoHE`, encerra o atomic e só depois o evento pode chegar ao lock do snapshot. Já o lote mede fora desse lock e escreve a foto inteira no fim. Sequência admitida pelo código: A mede com a recusa, B revoga e atualiza a foto, A recebe `ja revogada`, pula a segunda medição e grava a foto antiga sobre a atualização de B. Reproduzi em memória o ramo de A, que reteve o dia e a decisão antigos. Ocorrência concorrente em produção [nao verificado]. `app/ponto/portas/he.py:439–440,488–525` · `app/ponto/services/fechamento.py:1951–1970` · `app/ponto/services/he_pendente_lavrado.py:147–182,193–215` · `app/ponto/management/commands/lavrar_he_pendente.py:48–71` |
| Campo com dois significados | **BLOQUEIA.** `calculado_em` indicava a hora da foto da empresa. Agora o `auto_now` também avança quando só um colaborador é medido, mantendo os demais e os contadores `erros` e `recusas_revogadas` da foto anterior. Tela e PDF exibem esse horário para o retrato inteiro. O vigia de ponta pequena usa a data para aceitar a foto como sendo de hoje. `app/inteligencia/models.py:95–96` · `app/ponto/services/he_pendente_lavrado.py:166–182,204–229,264–273` · `app/ponto/views.py:846–850,978–983` · `app/ponto/management/commands/recusar_ponta_pequena.py:66–79` |
| `except` novo | **SEM ACHADO de captura adicional.** A captura do motor já existia e agora conserva `None`. A captura da medição foi movida para `medir` e alcança as duas passadas. O `except` existente do evento ganhou alcance sobre `apos_lavra`, com a falha de recuperação descrita no item 2. `app/ponto/motor_calculo_v2.py:1564–1578` · `app/ponto/services/he_pendente_lavrado.py:138–145,155–162` · `app/ponto/services/fechamento.py:1951–1967` |
| Herança D+1 | **FILA.** O laço ainda pode atribuir o par a D pelo vão de 6 h. A exceção exige identidade com o dia do turno e a obra própria segue registrada com dois `expectedFailure`. `app/ponto/motor_calculo_v2.py:1638–1648,2600–2609,2657–2661` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1120,1147` · `app/docs/BACKLOG.md:2212` |

### Censo de escrita e leitura dos campos do diff

| Campo ou parâmetro | Quem escreve e quem lê |
|---|---|
| `DecisaoHE.colaborador_id`, `data`, `estado`, `origem`, `motivo`, `minutos_na_decisao` | `_gravar` cria a chave e grava decisão, autoria e foto. `decidir_he` e `recusar_ponta_pequena` chegam por ele. A revogação lê a chave e os campos da recusa sob trava. O motor lê `data/estado` vigentes. Lote e callback indexam por colaborador e data e entregam `estado` ao retrato. Gestão lê os estados vivos e agrega os minutos da decisão para a faixa de ciência. Espelho e portão TXT leem o mapa vivo da Gestão. `app/ponto/portas/he.py:59–86,195–208,351–390,488–518` · `app/ponto/motor_calculo_v2.py:1574–1576` · `app/ponto/management/commands/lavrar_he_pendente.py:43–49` · `app/ponto/services/he_pendente_lavrado.py:94–105,204–207` · `app/ponto/services/gestao_he.py:69–128` · `app/ponto/services/espelho.py:939–948` · `app/folha/porta_export.py:695–704` |
| `revogada_em`, `revogada_motivo`, `minutos_na_revogacao`, `atualizada_em`, trilha | `_marcar_revogada` grava a marca, o motivo e os minutos atuais. `_gravar` limpa os três campos ao reativar a linha. `vigentes()` lê `revogada_em`. O marcador entrega os valores de antes e depois a `registrar_log`, que delega a `core.observ.evento`. O teste lê os campos da linha e da trilha. `app/ponto/portas/he.py:75–86,130–148,417–435` · `app/ponto/models.py:1251–1267,1336–1357` · `app/core/auditoria.py:8–30` · `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:125–148` |
| `colaborador`, `data` do fato, `minutos`, `limite`, `dry_run`, `revogada`, `motivo`, `apos_lavra` | O comando lê `Empresa.limite_decisao_he_min` e passa o limite, a data e os minutos do espelho à porta. A porta interpreta o limite e produz `revogada`, que o lote lê. `--apply` controla `dry_run`. A porta também fornece `motivo` e `apos_lavra`; o evento lê o motivo para log e o retorno da lavra para chamar o callback com colaborador, mês e ano. `app/colaboradores/models.py:79–86` · `app/colaboradores/admin.py:7–19` · `app/ponto/management/commands/lavrar_he_pendente.py:21–25,43–66` · `app/ponto/portas/he.py:481–526` · `app/ponto/services/fechamento.py:1941–1970` |
| ID, dia do par, folga, previsto, ciclo, minutos e pontas | Os chamadores do mensal fornecem ID e vínculo. O laço do motor escreve `_colab_do_calculo`, `_ec`, `_folga_do_par` e o dia de jornada. O mapa de entradas projeta `Turno.data_turno`. A guarda lê esses insumos, o previsto da escala e o ciclo cadastrado. Ao bloquear, ela zera as rubricas do par, acumula `minutos_fora_janela`, colapsa a saída efetiva e publica `dia/hora/minutos`. O oráculo lê o par efetivo. O espelho escreve `he_fora_da_janela` e `batidas`, e o retrato lê as pontas e soma minutos pela função comum. `app/ponto/motor_calculo_v2.py:961–972,1013–1028,1367–1424,1598–1666,2480–2509,2597–2661,2918–2920,3818` · `app/escala/services/cadastro_tipo.py:153–177` · `app/ponto/calculador/alimentacao.py:73–123` · `app/ponto/services/espelho.py:735–790` · `app/ponto/services/he_pendente_lavrado.py:56–111` |
| `detalhe`: `competencia/data_ini/data_ref`, `colabs`, `colab/nome/dias/dias_trabalhados/minutos/sem_decisao`, `data/estado/pontas`, `hora/marco/minutos/sentido`, `dias/pendentes/erros/recusas_revogadas` | `apurar` escreve janela e contadores do lote. `_linha_do_colaborador` projeta cadastro, dias com batida, pontas e decisão vigente. `_totais_do_retrato` escreve `dias/pendentes`. O callback lê o JSON e substitui `colabs/dias/pendentes`. Gestão lê janela, linhas, dias e minutos, sobrepõe o estado vivo e recalcula os totais exibidos. Tela, PDF, seleção em lote, badge e vigia consomem essas projeções. O comando imprime os contadores da apuração. `app/ponto/services/he_pendente_lavrado.py:94–167,199–229` · `app/ponto/services/gestao_he.py:261–346,426–433,488–505` · `app/ponto/views.py:820–849,948–983` · `app/ponto/management/commands/recusar_ponta_pequena.py:66–100` · `app/ponto/management/commands/lavrar_he_pendente.py:62–73` |
| `MetricaSnapshot` e gravado da folha | `lavrar` persiste `chave/escopo/escopo_id/data_ini/data_ref`, `numerador/denominador/valor` e `detalhe`. O model carimba `calculado_em`. `_snapshots_da_janela`, `ler` e `relavrar_colaborador` leem a chave, o JSON e o carimbo conforme o ato. Na folha, `recalcular_fechamento_mes` escreve as rubricas do mensal e chama `dia_pago.lavrar` para as versões diárias. `fechamento_lido`, exportação e leitores de `DiaPago` consomem as respectivas projeções. A entrega é gravada por `ExportacaoDominio` e lida pelo K6 para o veto de 09. `app/ponto/services/he_pendente_lavrado.py:170–229` · `app/inteligencia/models.py:87–105` · `app/ponto/services/fechamento.py:1238–1383,1896–1904` · `app/ponto/services/dia_pago.py:372–396,583–596` · `app/folha/models.py:143–162,175–190` · `app/folha/export.py:661–695,1018–1064` |

## 29/11 10:45 · sessao c701f5822e59 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · leitura · origem=Code

# DOSSIE-ANTES-DO-CONSTRUTOR — col246 · 01/11/2026

**O cartório deve encaminhar o chamado `36424` a `ChamadoColaborador.reconciliar()`.** A porta consulta `_decisao_do_fechamento` e, se autorizada, chama o escritor canônico `_gravar_estado`, que persiste `status_local='resolvido'` com `via_encerramento='sistema'`. **A guarda que efetivamente manteve `36424` vivo está [nao verificado].** O anexo mostra o resultado da retenção, sem os insumos ou o resultado de uma tentativa de fechamento. `app/ponto/services/cartorio.py:1618–1630`, `app/chamados/models.py:213–257,304–308,661–716`, `app/chamados/catalogo/motor.py:95,110–117`, anexo `r.md`, `sonda.py:59,73–74`.

## 1. Caminho e guardas candidatas

A foto fornecida traz a célula `136215` com quatro lâmpadas acesas, `COBRANCA_SEM_FURO`, `status_dia=ok` e o chamado `36424` vivo com verbo `cobrar`. O rótulo gravado na célula é `cobranca_indevida`. `espelho_cobranca_indevida` é o motivo que o retentor publica. A folha ainda trata esse veredito como acusatório, enquanto D4 pode publicar `ok` para o mesmo veredito. O calendário lê D4 e exige `falta`, `irregular`, `aberto` ou `sem_certidao` para oferecer **Resolver dia**. Anexo `r.md`, `sonda.py:59,73–74`; contagem de lâmpadas informada no enunciado **[nao verificado]** na cópia. `app/escala/models.py:1624,1780–1781`, `app/folha/export.py:1409–1431`, `app/ponto/status_dia.py:157–163`, `app/colaboradores/services/calendario.py:94–104,695–697,809–813`.

### Entradas que podem tentar o fechamento

| Entrada | Predicado que seleciona ou exclui `36424` |
|---|---|
| **Cartório, por marco** | O chamado precisa estar no grupo `FURO_MODULES` do dia pela chave declarada do módulo e em `VIVOS`. O julgamento de escrita pode pular pela impressão em dia, salvo `forcar`. Na passada efetiva, o chamado deixa de protestar se `dia_sem_trabalho` ou `marcos_acesos is True`. Havendo fio vivo entre os chamados sem protesto, o lote adiado segue **lavra → E2 → `reconciliar` → rejulgamento**. Os demais candidatos seguem pela porta na própria passada. Há também o ramo em que todos os marcos nomeados desapareceram da ata. `app/ponto/services/cartorio.py:131–157,1019–1049,1418–1452,1498–1507,1554–1617`. |
| **Cartório, pelo protesto do julgamento** | `apply_` e `cods` desta passada contém `COBRANCA_SEM_FURO` ou `COBRANCA_EM_DIA_SEM_TRABALHO`. Tenta `reconciliar` nos `vivos` remanescentes. Para produzir `COBRANCA_SEM_FURO`, o classificador exige dia de trabalho, previsto positivo, realizado ≥ previsto, todos os marcos casados e algum chamado protestando. Os quatro marcos acesos, por si, deixam em aberto se os marcos **nomeados no chamado** casam por hora e tipo. `app/ponto/services/cartorio.py:1498–1516,1618–1630`, `app/ponto/supra_juiz.py:471–484`, `app/ponto/services/lastro.py:62–95,153–181`. |
| **`supra_juiz --executar`, pela lavra** | Colaborador ativo da empresa, com batida na janela de carga, dia dentro da janela julgada e chamado de `FURO_MODULES` vivo naquele dia. Exige lavra `cobranca_indevida` com código reconhecido, `pode_executar_csf=True` e ausência de cobrança órfã por reescrita do dia. Passando, chama `retratador → reconciliar`. **Em 29/11 o executor padrão exclui 01/11 pela janela**, para qualquer corte admitido de 2 a 28. O cron da competência encerrada é de alarme. Execução ou recusa em rodada anterior **[nao verificado]**. `app/config/crons.py:599–604`, `app/ponto/janelas.py:24–33,36–63`, `app/ponto/management/commands/supra_juiz.py:85–118,190–215,239–290`. |
| **Outbox `EventoCelula`** | A retratação por absolvição exige chamado vivo de `MODULOS_DE_TURNO`, dia identificável, veredito preenchido **fora** de `VEREDITOS_ACUSAM` e zero marcos pendentes. Logo, **a lavra medida `cobranca_indevida` exclui essa entrada específica**. E2 também exclui perguntas ligadas a essa lavra do seletor `celula_absolveu`. No mesmo consumidor, a entrada por **lastro** é distinta: `batida_ausente` em `qs_na_fila`, com `marcos_acesos is True`; a entrada por **premissa morta** exige veredito do catálogo em escopo e `viva=False`. Ambas chegam a `reconciliar`. Módulo, evento e execução para `36424` **[nao verificado]**. `app/chamados/reconciliador.py:742–794,1083–1153,1513–1533,1600–1619`, `app/escala/models.py:1780`, `app/ponto/services/lastro.py:364–401`. |
| **Fechamento da disputa de origem** | C7 ordinário exige zero respostas sem veredito e zero perguntas vivas por C6. O signal S88, quando a disputa existente salva `fechada_em` e aponta para um pai ainda não encerrado, delega a `reconciliar`. Disputa de origem e desfecho de `36424` **[nao verificado]**. `app/chamados/models.py:2011–2044,2191–2195`, `app/chamados/signals.py:19–46`. |

### Recusas depois da seleção

| Ordem | Guarda e predicado |
|---|---|
| 1 | **Matriz.** Releitura do `status_local`. `decidir(estado, 'RECONCILIAR')` permite `aberto`, `em_analise` e `registrado`, todos com destino `resolvido`; os demais dão no-op. `app/chamados/models.py:691–695,761–781`, `app/chamados/catalogo/motor.py:110–117,158–164`. |
| 2 | **Premissa do fechamento.** A guarda aceita chamado fora do universo de furo ou sem dia forte. No universo com dia forte, aceita premissa regularizada para `'folha'`, agrupamento sob pai vivo do mesmo colaborador ou outro sobrevivente escolhido por C8. Caso contrário, recusa com `dia_furado_para_a_folha`. O coletor consulta justificativa aprovada, lavra admin, dia sem trabalho com a ressalva `turno_aberto*`, marcos acesos/inexistentes, ausência e ata, e depois os fatos de jornada nos recuos. Uma órfã na ata também pode manter `_celula_furada=True` se a escala for confiável. O C8 escolhe por `-criado_em, -pk` no mesmo colab-dia. `app/chamados/models.py:783–837,875–896,1310–1382`, `app/chamados/juizes.py:508–569,2355–2371`. |
| 3 | **Conversa do pai.** Aplica a `categoria='disputa_supervisao'`. Recusa se há resposta sem veredito em disputa de origem ou em pergunta que aponta ao chamado. A leitura composta exige instante de resposta e texto, sem validação e sem materialização. Este predicado ignora a tranca. O `supra_juiz` consulta a mesma lista antes de retratar, inclusive para chamado de destino comum. `app/chamados/models.py:718–759,2011–2036`, `app/ponto/supra_juiz.py:552–588`, `app/ponto/management/commands/supra_juiz.py:257–263`. |
| 4 | **Pergunta viva ancorada.** Na travessia `VIVOS → TERMINAIS`, lê perguntas sem validação pelo ato, ancoradas pelo destino ou pelo pai quando o destino é nulo. Entre as de competência com `competencia_do_dia_entregue(...) is False`, roda C6 no **pós-estado**. Recusa com `pergunta_viva_na_competencia_aberta` se alguma viva não puder ser reatada pelo C8 e por `resolvedora_valida`. No C6, a lavra acusatória pode manter viva uma pergunta sem resposta que tenha chegado ao degrau da célula. Uma resposta também pode manter C6 vivo se diverge da lâmpada ou a concordância é indeterminada, na ausência de decisão admin do dia. `_gravar_estado` repete a proteção como invariante. `app/chamados/models.py:219–239,349–414,429–464`, `app/chamados/juizes.py:1502–1570,2417–2475`. |
| Antes/depois da porta, em S128 | **Retração.** Antes da porta, `retencao_da_retratacao` barra irmã creditada com resposta ainda não consumida, ou outra justificativa pendente durante ato de aprovação. Durante a escrita, a cerca desfaz **todo** o ato se uma porta de pergunta efetivamente tocada vetar por competência entregue ou dia indecidível. O dry de `reconciliar` responde pelos gates do chamado. O resultado da cerca depende das escritas que o ato real alcançaria. `app/chamados/reconciliador.py:440–463,558–621`, `app/chamados/juizes.py:2183–2222`, `app/chamados/services/fio.py:1470–1491,1536–1592`. |

## 2. SONDA de leitura

Entrada por stdin no shell Django da cópia, no schema do retrato. A transação SQL é `REPEATABLE READ READ ONLY` e termina em `ROLLBACK`. Ela fica fora de `transaction.atomic()` do Django para a decisão real usar a releitura simples, sem `trava_na_ordem`. O PK do usuário de sistema é buscado por `SELECT` e injetado na tranca para evitar o fallback `get_or_create`. A sonda imprime a decisão da porta, o retorno separado da matriz, o plano em memória, C6 e os insumos observáveis. Ela consulta o estado disponível no momento da execução. Os insumos em memória de uma passada histórica do cartório e o resultado de um ato cercado continuam **[nao verificado]**. Execução da sonda em banco **[nao verificado]**. `app/config/settings/prod.py:9–11`, `app/chamados/models.py:677–716,761–781`, `app/chamados/juizes.py:1257–1265,1311–1335`, `app/core/utils.py:6–18`, `app/ponto/services/cartorio.py:1469–1474,1552–1553`, `app/chamados/services/fio.py:1483–1491`.

```bash
cd app && python3 -B manage.py shell <<'PY'
from datetime import date
from pprint import pprint

from django.contrib.auth.models import User
from django.db import connection
from django.db.models import Q
from django.utils import timezone

from chamados.catalogo.modulos import CALADOS_POR_ISENCAO, data_do_chamado
from chamados.catalogo.motor import VIVOS, decidir
from chamados.juizes import (
    _dia_de_turno_da_pergunta, _resposta_concorda_com_a_luz,
    cobranca_viva_do_dia, dia_da_pergunta_trancado, dia_do_fato,
    dia_sem_trabalho, fato_do_marco_no_espelho, fio_vivo,
    pergunta_respondida, pergunta_viva, tranca_em_lote,
)
from chamados.models import ChamadoColaborador, DecisaoPergunta, DisputaSupervisao, PerguntaDisputa
from chamados.reconciliador import (
    MODULOS_DE_TURNO, _absolvido_pela_celula, _veredito_premissa,
    perguntas_absolvidas_pela_celula, retencao_da_retratacao,
)
from chamados.services.fio import chamado_que_lista, dias_das_perguntas, veto_de_competencia
from chamados.services.painel import qs_na_fila
from chamados.services.vigia_fio import competencia_do_dia_entregue
from colaboradores.services.calendario import resolver_dia_oferecido_nas_datas
from escala.models import CelulaDia, EventoCelula
from escala.services.regeneracao import carimbos_de_reescrita, cobranca_orfa, janelas_de_regeneracao
from folha.fora_da_folha import o_que_segura
from ponto.janelas import janela_atual
from ponto.management.commands.supra_juiz import _CODS_COBRANCA_INDEVIDA
from ponto.services.cartorio import chamados_que_falam_de_batida
from ponto.services.lastro import marcos_acesos, marcos_inexistentes, marcos_pendentes
from ponto.supra_juiz import perguntas_que_seguram_csf
from ponto.turnos import ausencia_cobre

def sondar():
    dia = date(2026, 11, 1)
    agora = timezone.now()
    ch = ChamadoColaborador.objects.select_related(
        'colaborador__empresa', 'celula', 'justificativa_relacionada'
    ).get(pk=36424)
    c = ch.colaborador
    cel = CelulaDia.objects.get(pk=136215, colaborador_id=c.pk, data=dia)
    ctx = ch.contexto_json or {}
    forte = dia_do_fato(ch, fortes=True)
    base = ChamadoColaborador.objects.filter(pk=ch.pk)
    dia_catalogo = data_do_chamado(ch.modulo_origem, ctx)
    pprint({'chamado': ch.pk, 'colaborador': c.pk, 'empresa': c.empresa_id,
            'situacao': c.situacao, 'agora': agora, 'status_local': ch.status_local,
            'vivo': ch.status_local in VIVOS, 'resolvido_em': ch.resolvido_em,
            'via_encerramento': ch.via_encerramento, 'criado_em': ch.criado_em,
            'silenciado_ate': ch.silenciado_ate,
            'na_fila': qs_na_fila(_base=base, agora=agora).exists(),
            'modulo': ch.modulo_origem, 'categoria': ch.categoria,
            'subcategoria': ch.subcategoria, 'celula_fk': ch.celula_id,
            'dia_catalogo': dia_catalogo, 'dia_forte': forte, 'dia_amplo': dia_do_fato(ch),
            'contexto': {k: ctx.get(k) for k in (
                'data_turno', 'marcos_faltantes', 'horario_previsto',
                'agrupado_em', 'entrada_timestamp', 'batida_id')},
            'justificativa': ch.justificativa_relacionada_id,
            'status_justificativa': getattr(ch.justificativa_relacionada, 'status', None)})

    ata = cel.ata or {}
    pprint({'celula': cel.pk, 'veredito': cel.veredito, 'via': cel.veredito_via,
            'veredito_em': cel.veredito_em, 'protestos': cel.protestos,
            'julgada_em': cel.julgada_em, 'impressao_gravada': cel.impressao,
            'status_dia': cel.status_dia, 'trabalha': cel.trabalha,
            'ata': {k: ata.get(k) for k in (
                'tipo_dia', 'cobertura_parcial', 'lampadas', 'n_orfas',
                'n_celulas', 'n_missing', 'minutos_previstos', 'minutos_realizados')},
            'sem_trabalho': dia_sem_trabalho(cel), 'pendentes': marcos_pendentes(cel),
            'marcos_acesos': marcos_acesos(ch, cel),
            'marcos_inexistentes': marcos_inexistentes(ch, cel)})
    for efeito in ('folha', 'cobranca'):
        cobertura = ausencia_cobre(c, forte, para=efeito) if forte else None
        pprint({'efeito': efeito, 'ausencia': getattr(cobertura, 'pk', None),
                'status': getattr(cobertura, 'status', None)})
    grupo = chamados_que_falam_de_batida(c).get(dia.isoformat(), ())
    carimbos = carimbos_de_reescrita(c.pk, dias=[dia]).get(dia, {})
    absolvido = _absolvido_pela_celula(ch)
    pprint({'grupo_cartorio': [(x.pk, x.status_local) for x in grupo],
            'fio_destino_c6': fio_vivo(ch.perguntas_que_resolvem.all()),
            'janela_supra_hoje': janela_atual(timezone.localdate(agora), c.empresa),
            'janela_supra_2911': janela_atual(date(2026, 11, 29), c.empresa),
            'codigos_csf': sorted(_CODS_COBRANCA_INDEVIDA.intersection(cel.protestos or ())),
            'reescrita': carimbos,
            'cobranca_orfa': cobranca_orfa(janelas_de_regeneracao(c.pk), ch, **carimbos),
            'modulo_de_turno': ch.modulo_origem in MODULOS_DE_TURNO,
            'absolvicao_de_turno': (absolvido[0], absolvido[1].pk) if absolvido else None,
            'premissa_catalogo': _veredito_premissa(ch)})
    pprint({'eventos_recentes': list(EventoCelula.objects.filter(colaborador_id=c.pk, data=dia)
            .order_by('-pk').values('id', 'celula_id', 'criado_em', 'processado_em', 'tentativas')[:10])})

    ds = DisputaSupervisao.objects.filter(
        Q(chamado_id=ch.pk) | Q(perguntas__chamado_destino_id=ch.pk)
    ).distinct().order_by('pk')
    e2 = {p.pk for p in perguntas_absolvidas_pela_celula(c)}
    for d in ds:
        ps = list(d.perguntas.select_related('celula', 'chamado_destino').prefetch_related('decisoes').order_by('pk'))
        pprint({'disputa': d.pk, 'pai': d.chamado_id, 'fechada_em': d.fechada_em,
                'c7_pode_fechar': d.pode_fechar(perguntas=ps),
                'sem_veredito': [p.pk for p in d.respostas_sem_veredito(perguntas=ps)]})
        for p, dias in dias_das_perguntas(ps):
            lido = DecisaoPergunta.composta(p)
            respondida = pergunta_respondida(lido)
            pprint({'pergunta': p.pk, 'ancora': chamado_que_lista(p, d),
                    'destino': p.chamado_destino_id, 'estado_destino': getattr(p.chamado_destino, 'status_local', None),
                    'celula': p.celula_id, 'veredito': getattr(p.celula, 'veredito', None),
                    'via_veredito': getattr(p.celula, 'veredito_via', None),
                    'data_evento': p.data_evento, 'dia_do_turno': _dia_de_turno_da_pergunta(p),
                    'motivo': p.motivo, 'marco': p.instancia_marco, 'conversa': p.conversa,
                    'batida_origem': p.batida_origem_id, 'tipo_resposta': p.tipo_resposta,
                    'colunas': (p.respondida_em, p.validada_em),
                    'instantes_do_ato': (lido.respondida_em, lido.validada_em),
                    'texto_preenchido': bool((lido.resposta_colab or '').strip()),
                    'materializada_em': lido.materializada_em, 'via_resolucao': lido.via_resolucao,
                    'trancada': dia_da_pergunta_trancado(p),
                    'entregue_data_evento': competencia_do_dia_entregue(p.data_evento, d.colaborador.empresa),
                    'veto_se_tocada_em_ato_cercado': veto_de_competencia(d.colaborador.empresa, dias, {}) if dias else False,
                    'marco_no_espelho': fato_do_marco_no_espelho(p),
                    'resposta_concorda_com_luz': _resposta_concorda_com_a_luz(p) if respondida else None,
                    'c6': pergunta_viva(p), 'e2_aptidao': p.pk in e2})

    motor = decidir(ch.status_local, 'RECONCILIAR')
    decisao = ch._decisao_do_fechamento(registrar=False)
    sobrevivente = cobranca_viva_do_dia(c, CALADOS_POR_ISENCAO, forte) if forte else None
    pprint({'motor': motor, 'decisao_reconciliar': decisao,
            'premissa_da_porta': ch._gate_premissa_do_fechamento(registrar=False),
            'regularizada_para_folha': ch.premissa_regularizada(para='folha'),
            'agrupado_sob_pai_vivo': ch.agrupado_sob_pai_vivo(),
            'c8_sobrevivente': getattr(sobrevivente, 'pk', None),
            'passa_conversa_do_pai': ch._gate_conversa_do_pai(registrar=False),
            'perguntas_que_seguram_csf': perguntas_que_seguram_csf(ch),
            'retencao_s128_fora_de_aprovacao': retencao_da_retratacao(ch)})
    if motor.permitido:
        vivas, reatas = ch._plano_pergunta_viva(motor.novo_estado)
        pprint({'c6_vivas_ancoradas_no_pos_estado': [p.pk for p in vivas],
                'reatas': None if reatas is None else [(p.pk, x.pk) for p, x in reatas]})
    ret = o_que_segura(c, 11, 2026, agora=agora)
    pprint({'status_export': ret['entra'], 'motivo_export': ret['motivo'],
            'retencao_do_dia': [d for d in ret['dias'] if d['data'] == dia.isoformat()],
            'resolver_dia': resolver_dia_oferecido_nas_datas(c, [dia], agora=agora)[dia]})

if connection.vendor != 'postgresql' or not connection.get_autocommit() or connection.in_atomic_block:
    raise RuntimeError('A sonda exige uma sessão PostgreSQL nova em autocommit Django.')

with connection.cursor() as cur:
    cur.execute('BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY')
    try:
        cur.execute('SHOW transaction_read_only')
        if cur.fetchone()[0] != 'on':
            raise RuntimeError('Transação de leitura não confirmada.')
        sistema_pk = User.objects.values_list('pk', flat=True).get(username='sistema')
        with tranca_em_lote(sistema_pk=sistema_pk):
            sondar()
        cur.execute('SELECT 1')
    finally:
        cur.execute('ROLLBACK')
PY
```

## 3. Censo, contrato e entrega ao construtor

**Mapa curto.** Batida e grade alimentam o cartório → a porta da célula lavra ata, protestos, veredito e D4 → o cartório ou consumidor chama a porta de estado → o status alimenta fila, fio e a impressão do rejulgamento → o retentor lê a **nova lavra** → a tarefa do dia fornece o destino do chamado ao retrato. Mudar `status_local` pode retirar o link da fila. Para cair a retenção do dia, a nova lavra precisa sair do ramo que retém. A foto do anexo mostra um caso. O BACKLOG registra 25 colab-dia SC-A na medição de abertura. Contagem atual da classe **[nao verificado]**. `app/ponto/services/cartorio.py:1187–1206,1431–1449,1908`, `app/ponto/portas/celula.py:1069–1083,1218`, `app/chamados/signals.py:180–218`, `app/folha/export.py:1409–1431`, `app/chamados/services/tarefa_do_dia.py:689–703`, `app/folha/portas_retencao.py:17–22,92–94`, `app/folha/retrato_folha.py:1191–1213,1280–1281`, `app/docs/BACKLOG.md:2079,2414`.

| Campos | Quem escreve | Quem lê neste caminho |
|---|---|---|
| `ChamadoColaborador.status_local`, `resolvido_em`, `via_encerramento` | Estado inicial por `abrir`/`criar`. Transição persistida por `_gravar_estado`, chamado por `reconciliar`, `_aplicar`, `cancelar`, `analisar`, `reabrir`, `encerrar` e `encerrar_por_competencia_trancada`. `_vivas_entre` projeta e restaura `status_local` em memória. `app/chamados/models.py:213–265,304–308,374–390,466–469,661–675,839–872,999–1037,1120–1161,1508,1784,1804`; selo `app/chamados/tests/test_selo_status_so_pelas_portas.py:27–52`. | A decisão relê a coluna. Cartório lê `VIVOS` e inclui `pk:status_local` na impressão. Outbox, supra e C8 selecionam vivos

[truncado em 20000 de 30630 caracteres]

## 29/11 10:40 · sessao eeba4983fd41 · FERIADO-L097-MOTOR · construtor · origem=Code

Implementei os dois reparos da c5 na cópia `923ed1ad7`.

1. **Falha na consulta de HE.** O motor distingue uma consulta que falhou de uma consulta bem-sucedida sem decisão. A falha mantém o bloqueio total do feriado em folga certa. Os retornos de `autorizado` e folga incerta seguem no mesmo ponto. [Carregamento](ponto/motor_calculo_v2.py:1561) · [Guarda](ponto/motor_calculo_v2.py:1613)
   - **RED:** injeta falha em `vigentes()` e exige 240 min bloqueados no motor e publicados na Gestão. **Mutante:** remover `self._he_decisoes is not None` da exceção do feriado. O par volta a pagar e os 240 min somem da publicação. [Teste](ponto/tests/test_feriado_um_juiz_porta.py:821)

2. **Revogação.** A porta aciona o mesmo `recalcular_por_evento` de `decidir_he`. Após a lavra, o evento atualiza o retrato existente da Gestão para o colaborador. O lavrador também mede de novo as pontas após a revogação. A guarda de 09/2026 entregue continua no escritor canônico. [Porta](ponto/portas/he.py:515) · [Evento](ponto/services/fechamento.py:1941) · [Retrato](ponto/services/he_pendente_lavrado.py:155) · [Guarda](ponto/services/fechamento.py:640)
   - **RED da porta:** revoga pela porta real e exige 4 h no mensal e nas duas versões de `DiaPago`, além da retirada dos 240 min da Gestão. **Mutantes:** remover a chamada ao evento deixa o gravado zerado. Remover só o callback deixa a pendência velha na Gestão. [Teste](ponto/tests/test_feriado_um_juiz_porta.py:876)
   - **RED do lavrador:** exige que o retrato publicado pelo comando já saia sem a pendência. **Mutante:** remover a segunda medição faz o comando republicar os 240 min como `sem_decisao`. [Teste](ponto/tests/test_feriado_um_juiz_porta.py:899)
   - **Selo O273 atualizado:** exige que o evento alcance a guarda de 09/2026 entregue e compara todos os campos do mensal e das lavras antes e depois. Remover a chamada ao evento derruba a asserção da guarda. [Teste](ponto/tests/test_o273_recusa_do_sistema_envelhece.py:246)

**Arquivos tocados:** `ponto/motor_calculo_v2.py:1561`, `ponto/portas/he.py:440`, `ponto/services/fechamento.py:1941`, `ponto/services/he_pendente_lavrado.py:94`, `ponto/tests/test_feriado_um_juiz_porta.py:821` e `ponto/tests/test_o273_recusa_do_sistema_envelhece.py:246`.

As catracas estruturais rodaram em memória com um dublê de `SimpleTestCase`, com 39 testes aprovados. Suite Django, REDs integrados, mutantes na suite e gravado de produção ficam [nao verificado]. A certificação cabe ao Code e ao Opus verificador. [Catraca de turno](core/tests/test_medida_turno_do_par.py:566) · [Catraca de leitores](ponto/tests/test_s3_leitor_nao_chama_motor.py:238) · [Rito](../CLAUDE.md:387)

## 29/11 10:36 · sessao 4bdbabfd23c3 · RAIZ-DA-DISPUTA-17-SEM-PORTA · sonda · origem=Code

A saída da volta 2 chegou a `FIM` sem erro visível. As duas linhas constam do Retrato 10, com `lavrado_em=2026-11-29 06:50:57.328838-03:00`. O código de saída está **[nao verificado]**. As referências a `sonda_leitura` contam a partir do cabeçalho do trecho raspado. `sonda_leitura:1–20`

### 1. Lavra e porta causal

Pelo lavrador da cópia, os dois baldes exibidos correspondem a linhas com `status=fora`, `motivo=furo_espelho` e `acoes=[]`. Esses campos são reconstruídos pelo código. O JSON bruto das linhas está **[nao verificado]**. `app/folha/export.py:1086–1091` `app/folha/retrato_folha.py:388–413,1256–1268` `app/folha/fora_da_folha.py:95–100,230–249` `app/chamados/services/tarefa_do_dia.py:785–831`

| Caso | Dono e porta da lavra | Retenção na leitura atual |
|---|---|---|
| **col265 · 31/10** | `dono=nao_sei`, balde `sem_leitura_sistema`. `portas=[]`, sem porta causal publicada. `destinos_retencao` bruto **[nao verificado]**. `sonda_leitura:5` `app/folha/retrato_folha.py:230–231,473–486` | `espelho_cobrado`. O RELATO identifica a `52184` como `passivo_sem_linha`. A tarefa atual segue sem rota e traz `cobrar` no `36213`. O código exclui esse verbo da escolha da rota. `sonda_leitura:6–10` `app/docs/RELATO.md:15076,15081` `app/chamados/services/tarefa_do_dia.py:153–158,774–786` |
| **col476 · 25/10** | `dono=ninguem`, balde `sem_acao_disponivel`. **Plano de Folgas** é a porta causal exibida. Pelo renderizador, há um destino gravado com `tela=plano_folgas` e `motivo=espelho_indefinida`. O conteúdo completo de `destinos_retencao` está **[nao verificado]**. `sonda_leitura:12` `app/folha/retrato_folha.py:230–231,473–486` `app/folha/portas_retencao.py:87–90,109–111,206–222` | `espelho_indefinida`, com protesto `PREVISTO_COM_DIA_INDEFINIDO`. A tarefa atual retorna `fio=nada` e `PORTA_PUBLICADA=None`. `sonda_leitura:13–14` |

### 2. Perguntas e B2

| Caso | PK e C6 na leitura atual | Entre as 17 do B2 e classe |
|---|---|---|
| **col265 · 31/10** | `52174=False`, `52184=True`, `52362=True`. `sonda_leitura:9–11` | **[nao verificado]** para os três PKs. |
| **col476 · 25/10** | `50044=True`, `50127=True`, `50128=True`, `50129=True`. `sonda_leitura:16–19` | **[nao verificado]** para os quatro PKs. |

A `52184` é a única que, pelos campos impressos agora, atende ao recorte de destino, validação e materialização nulos e via vazia. As sete vieram com `reate=False`, e o seletor exige disputa aberta. O vínculo histórico de cada PK com o B2 permanece **[nao verificado]**. `r.md:45` `sonda_leitura:9–11,16–19` `app/chamados/reconciliador.py:1654–1661` `app/docs/RELATO.md:14639–14656`

### 3. Linhas para o `PROXIMO.md`

- **col265 · 31/10 · ESTRUTURA** — Provar a porta de decisão da `52184` e restabelecer a leitura do fio. Depois, conferir o `36213` pela tela do chamado e medir o efeito na nova lavra. `app/folha/fora_da_folha.py:48–66` `app/docs/RELATO.md:15076,15081–15083` `r.md:56`
- **col476 · 25/10 · CADASTRO (DP/admin)** — Conferir a escala de 25/10 no **Plano de Folgas** publicado, corrigir o cadastro do dia pela tela conforme o fato apurado e conferir o protesto e os quatro C6 após a relavra. Ajuste específico **[nao verificado]**. `sonda_leitura:12–19` `app/ponto/supra_juiz.py:35–39` `app/docs/RELATO.md:15079,15083` `app/escala/views_plano_folgas.py:98–139`

## 29/11 10:36 · sessao 27c335b6a42e · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · sonda · origem=Code

A saída da volta 2 traz as três linhas gravadas, as três montagens em memória e os cinco resultados do calendário. Os sete `ERROR tipo_marco_divergente` registram desacordo entre marcos faltantes e ata (`S × E` ou `E × S`). O código cria a exceção para o log e retorna em seguida. O `NoneType: None` vem do `exc_info=True` sem exceção ativa. Código de saída da sonda **[nao verificado]**. `sonda.py:54` e `sonda.py:70` no bloco Python do anexo, `app/chamados/services/materializacao.py:595`, `app/core/observ.py:73`.

### Lavra × memória

A lavra encontrada tem `lavrado_em=2026-11-29 06:50:57.328838-03:00`. A montagem usou `agora=2026-11-29 13:33:51.536936+00:00` e ficou em memória, com `lavrado_em=None`. Os campos comparados coincidem nas três linhas. Em ambas as leituras, as três têm `status=fora`, `motivo=furo_espelho`, `dono=ninguem` e `acoes=[]`. `sonda.py:31`, `sonda.py:42`, `sonda.py:59`, `app/folha/models.py:356`, `app/folha/retrato_folha.py:1256`.

| Caso | `destinos_retencao` iguais no gravado e na memória | “O que destrava” |
|---|---|---|
| **col246 · 01/11** | `data=2026-11-01`, `tela=chamado`, `id=36424`, `motivo=espelho_cobranca_indevida` | **Conferir chamado**. `sonda.py:59`, `app/folha/portas_retencao.py:92`. |
| **col327 · 10/11** | `data=2026-11-10`, `tela=ausencia`, `id=327`, `motivo=espelho_indefinida` | **Conferir ausência**, filtrada para col327 e 10/11. `sonda.py:59`, `app/folha/portas_retencao.py:33`, `app/folha/portas_retencao.py:162`. |
| **col97 · 01/11, 03/11 e 19/11** | `tela=vinculo`, `id=97`, `motivo=espelho_indefinida`, uma entrada por dia. A linha completa tem dez entradas, nos dias ímpares de 01 a 19/11. | **Vínculo da escala**. `sonda.py:59`, `app/folha/portas_retencao.py:47`, `app/folha/portas_retencao.py:128`. |

Nas três linhas, `dono=ninguem` aparece como **Sem ação disponível**. Os links acima vêm de `destinos_retencao` e aparecem em **O que destrava**. `sonda.py:59`, `app/folha/retrato_folha.py:230`, `app/folha/retrato_folha.py:1038`, `app/folha/retrato_folha.py:1122`.

### Calendário efetivo e vínculo do dia

Nos cinco dias, `pode_ultimo_recurso=True` e `resolver_dia_oferecido=False`. Todos são anteriores a hoje. A condição que falha é `status in STATUS_QUE_PEDEM_DECISAO`, cujo conjunto é `falta`, `irregular`, `aberto`, `sem_certidao`. `sonda.py:74`, `app/colaboradores/services/calendario.py:94`, `app/colaboradores/services/calendario.py:117`, `app/colaboradores/services/calendario.py:809`.

| Caso | Status efetivo | Resolver dia | Vínculo do dia |
|---|---|---|---|
| **col246 · 01/11** | `ok` | `False` | `212` |
| **col327 · 10/11** | `escala_suspeita` | `False` | `285` |
| **col97 · 01/11** | `escala_suspeita` | `False` | `None` |
| **col97 · 03/11** | `escala_suspeita` | `False` | `None` |
| **col97 · 19/11** | `escala_suspeita` | `False` | `None` |

Fonte das cinco linhas: `sonda.py:73`, `app/colaboradores/services/calendario.py:696`, `app/ponto/turnos.py:3142`, `app/escala/alimentacao.py:269`.

### PROXIMO.md

A **E4C/OS6** acompanha retentor × oferta nos três casos. `app/docs/BACKLOG.md:2079`.

- **col246 · 01/11 — E4B-SCA-25-COBRANCA-INDEVIDA.** Identificar a guarda que manteve o chamado `36424` vivo **[nao verificado]**, corrigir pelo reconciliador canônico e conferir a saída da retenção após rejulgamento. `app/docs/BACKLOG.md:2414`, `app/chamados/models.py:683`, `app/ponto/services/cartorio.py:1618`.
- **col327 · 10/11 — RETRATO-PORTA-PELO-MOTIVO, ampliação da FDS-FERIAS-COM-BATIDA-PORTA, com ato do DP.** Abrir **Conferir ausência**, localizar a parcial do dia, declarar o período e conferir a retenção na próxima leitura. `app/docs/BACKLOG.md:2229`, `app/docs/PROMPTS.md:3279`, `app/ponto/views.py:2836`.
- **col97 · 01/11, 03/11 e 19/11 — RETRATO-PORTA-PELO-MOTIVO, ampliação da FDS-FERIAS-COM-BATIDA-PORTA, com ato do DP.** Abrir **Vínculo da escala**, regularizar a vigência que deve cobrir os dias e conferir `vinculo_do_dia` e a retenção na próxima leitura. `app/docs/BACKLOG.md:2229`, `app/docs/PROMPTS.md:3222`, `app/escala/alimentacao.py:269`.

## 29/11 10:34 · sessao 743fc259df36 · RAIZ-DA-DISPUTA-17-SEM-PORTA · sonda · origem=Code

# RAIZ-DA-DISPUTA-17-SEM-PORTA

O aval **OS5-NA-FRENTE-2911-1030** coloca a obra logo depois da PAR na raia PRODUTO. A sonda confirma que os dois dias ainda tinham retenção na leitura feita, mas trouxe **zero linhas do Retrato para ambos** e nenhum vínculo entre suas perguntas e as 17 da autópsia. O caso de 31/10 de col265 está homologado para a obra, e o de 25/10 de col476 já está atribuído a ela no RELATO. A participação de seus PKs no lote histórico de 17 permanece **[nao verificado]**. `os5_na_frente_2911_1030.txt:1` `sonda_leitura:18–42` `app/docs/BACKLOG.md:2071,2079` `app/docs/RELATO.md:15076,15079`

## 1. Mapa das portas

O reate procura uma resolvedora usando a data da pergunta. Pode ligar a pergunta a um chamado vivo, costurá-la a um histórico elegível e chamar o S128, ou tentar c1 e c2 quando o histórico fica vazio. O S128 tem um ramo por destino e outro sem credor vivo. Ambos preservam o juízo do C6. O evento da célula tem duas portas próprias, a retratação `celula_absolveu` e o fecho pela lâmpada do marco perguntado. `app/chamados/reconciliador.py:1640–1661,1711–1826,695–707,1508–1525` `app/chamados/services/disputa_emissao.py:2044–2048,2093–2124,2164–2206`

| Grupo do B2 | Onde trava |
|---|---|
| **Classes 1–2 · 5 perguntas** | O seletor do reate requer disputa aberta. O S128 exclui disputa fechada tanto na seleção por destino quanto no fecho sem credor. O fecho `fantasma` pela lâmpada também seleciona abertas. O fio do admin pode mostrar a viva e, quando ela tem resposta e cartão alcançável, oferecer **Validar** sem reabrir a disputa. Um veredito explícito do admin sobre o dia é outra porta. O alcance individual dessas portas nas cinco é **[nao verificado]**. `r2.md:27` `app/chamados/reconciliador.py:1166–1173,1654–1661` `app/chamados/services/disputa_emissao.py:2044–2048,2164–2187` `app/chamados/services/fio.py:306–324,733–771` `app/ponto/services/veredito_celula.py:178–202` |
| **Classes 13 e 28 · 11 perguntas** | O B2 as encontrou vivas, fora do reate e sem FK. A falta da FK deixa `fato_do_marco_no_espelho` sem prova e exclui a pergunta da seleção para `celula_absolveu`. O S128 sem credor admite ausência de FK, mas pula a viva pelo C6. A primeira guarda do reate por PK e o desdobramento das 11 entre as duas classes estão **[nao verificado]**. `r2.md:29` `app/chamados/juizes.py:982–998` `app/chamados/reconciliador.py:740–762,1654–1661` `app/chamados/services/disputa_emissao.py:2173–2187` |
| **Classe 79 · 1 pergunta** | Entra no reate, com histórico vazio. O c1 recusa enquanto o C6 a dá por viva. A lâmpada fica sem prova pela FK nula. O c2 consulta a célula por **colaborador e dia** e pode costurar em chamado vivo da chave ou reemitir se as guardas passarem. O resultado do c2 está **[nao verificado]**. `r2.md:37` `app/chamados/reconciliador.py:400–402,956–1012,1766–1779` `app/chamados/juizes.py:982–998` |

### Os dois casos da OS5

| Caso | O que a sonda mostrou | O que a cópia documenta |
|---|---|---|
| **col265 · 31/10** | Célula `135811`, `espelho_cobrado`, `irregular`, quatro lâmpadas acesas e `orfas=[]` na ata. Tarefa `nao_sei=True`, sem rota, com verbo `cobrar` em `36213`. Zero linhas no Retrato consultado. `sonda_leitura:18–21` | O RELATO aponta a `52184` como `passivo_sem_linha`. Esse ramo da tarefa devolve desconhecimento sem ação, e `cobrar` sozinho não publica rota. O laudo homologa o dia para a obra. Classe da `52184` no B2 e sua situação na rodada atual **[nao verificado]**. `app/docs/RELATO.md:15076,15081` `app/chamados/services/tarefa_do_dia.py:143–158,821–834` `app/docs/BACKLOG.md:2071,2079` |
| **col476 · 25/10** | Célula `122565`, `espelho_indefinida`, `escala_suspeita`, protesto `PREVISTO_COM_DIA_INDEFINIDO`, quatro lâmpadas apagadas. Tarefa `nada`, `nao_sei=False`, sem rota e sem verbos. Zero linhas no Retrato consultado. `sonda_leitura:37–40` | O RELATO aponta `50044/50127/50128/50129` fora das pendentes do app e registra escala do dia como rota de **CADASTRO**. A tabela da retenção pode projetar vínculo, agenda ou plano de folgas conforme os insumos. FK, estado atual e classe B2 desses PKs, bem como a porta efetivamente publicada na lavra das 06:50, **[nao verificado]**. `app/docs/RELATO.md:15079,15083` `app/folha/portas_retencao.py:37–60,87–90` |

`orfas=[]` nas duas atas descreve a ata da célula. A presença de perguntas órfãs exige consultar `PerguntaDisputa`, e a associação com as 17 exige os PKs da autópsia. `app/chamados/models.py:2709–2728` `app/chamados/reconciliador.py:1640–1661` `app/docs/RELATO.md:14639–14651`

## 2. Censo do estado

O censo abaixo cobre as portas de escrita e os consumidores de decisão para **FK de célula, destino, carimbo, sequência de decisão e fecho da disputa**. A lista exata de arquivos do futuro diff está **[nao verificado]**. `app/chamados/models.py:2191–2199,2716–2728,3420–3426,3600–3607,4789–4832` `app/docs/RELATO.md:15221`

| Estado ou decisão | Escritores e entradas de escrita | Leitores da decisão |
|---|---|---|
| **Célula e destino da pergunta** | `abrir`/`abrir_conversa` → `_nascer` no nascimento e reúso. `_nascer` pode completar a FK no reúso. `reapontar_resolvedora` escreve o destino e relavra a projeção. `rechavear_data_evento` escreve dia e FK no mesmo ato. A FK também admite `SET_NULL` quando a célula é excluída. `app/chamados/models.py:2716–2722,3080–3132,3202–3205,3271–3292,3312–3336` `app/chamados/services/fio.py:1082–1095,1191–1208` | C6, prova da lâmpada, juiz da resolvedora, identidade da pergunta, reate, S128, fio, carga da tarefa e outbox. O consumidor de rejunção religa a FK do **chamado**. `app/chamados/juizes.py:674–708,982–998,1502–1592,2417` `app/chamados/models.py:3035–3051` `app/chamados/reconciliador.py:1508–1515,1654–1661` `app/chamados/services/disputa_emissao.py:2044–2048` `app/chamados/services/fio.py:297–324` `app/chamados/services/tarefa_do_dia.py:536–553` `app/chamados/signals.py:255` |
| **Carimbo, via e ato da pergunta** | `_escrever_carimbo`, pelas portas `carimbar`, `carimbar_identidade` e `descarimbar`. `descarimbar_em_lote` escreve o trio em lote. Há dois escritores específicos da via isolada, `encerrar_por_fato_no_espelho` e `relavra_via.relavrar`. `DecisaoPergunta.registrar` insere a sequência e, quando recebe projeção, grava ambas no mesmo ato. `validar_pergunta` é a porta do ato de validar. `app/chamados/models.py:3420–3426,3542–3598,3637–3686,4789–4832` `app/chamados/services/relavra_via.py:106–135` `app/chamados/services/validacao.py:164–182,711–737` | `DecisaoPergunta.composta`, `estado`, C6, C7 e `respostas_sem_veredito`, fila e gates do chamado, app, tarefa, calendário, vigia, outbox e Folha pela tarefa publicada. `app/chamados/models.py:332–401,1991–2044,3343–3362,4661–4670` `app/chamados/juizes.py:1502–1595` `app/chamados/services/pergunta_no_app.py:48–92` `app/chamados/services/tarefa_do_dia.py:536–553,625–642` `app/colaboradores/services/calendario.py:97–150,774` `app/chamados/services/vigia_fio.py:746–768` `app/chamados/signals.py:230–273` `app/folha/fora_da_folha.py:230–251,302–319` |
| **Fecho e reabertura da disputa** | `DisputaSupervisao.fechar` escreve o fecho, ator, resolução e motivo. C7, desligamento, tranca, S128, materializador e reconciliador chegam pela porta. `reabrir_admin` e `reabrir_sistema` limpam o fecho. `reabrir_por_colab` corrige questionário de disputa aberta. `app/chamados/models.py:2046–2209,2388–2486` `app/chamados/services/competencia_trancada.py:221–235` `app/chamados/services/disputa_emissao.py:2220–2231` `app/chamados/services/materializacao.py:2164–2181` `app/chamados/reconciliador.py:706–723,1303–1316` `app/colaboradores/services/desligamento.py:158–167` | Emissão e repasse, reate, S128, beco, materialização, ações de validar/reabrir, fio, partição do app e vigia. O `post_save` do fecho também acorda o pai, a regularização e o materializador. `app/chamados/services/disputa_emissao.py:541,992,1111,2044–2048,2164–2169` `app/chamados/reconciliador.py:1654–1661` `app/chamados/services/becos.py:25–35,56–61` `app/chamados/services/acoes_disputa.py:242–279` `app/chamados/services/fio.py:306–324,739–771` `app/chamados/services/pergunta_no_app.py:80–92` `app/chamados/services/vigia_fio.py:746–768` `app/chamados/signals.py:20–51,123–168` |

**Juízes a conservar.** Vida da pergunta → C6 `pergunta_viva`, com `q_vivas` como pré-filtro. Pode fechar → C7 `DisputaSupervisao.pode_fechar`. Resposta sem veredito → `DisputaSupervisao.respostas_sem_veredito`. Respondida → C21 `pergunta_respondida`. Dia trancado → C20 `dia_da_pergunta_trancado`. Destino admissível → `resolvedora_valida`. Disputa do fio → `_disputa_do_chamado`. Ação exigível do dia → C19 `tarefa_do_dia`. Competência entregue → K6 `competencia_entregue`. O C6 e o C7 constam do registro vivo, e a tabela de consulta nomeia as portas de validação, fio, tarefa, tranca e resposta. `app/core/juizes.py:292–316` `app/docs/JUIZES.md:38–43,62–65,81–113` `app/chamados/juizes.py:2417` `app/chamados/models.py:3758–3808`

## 3. Leis herdadas

- **L-007 e LEI-AKITA 7.** Um escritor canônico por estado, com guarda e trilha de ator, antes/depois e motivo. Exceção entra por porta separada com trilha. O ato relê as guardas sob a ordem de trava **Colaborador → Disputa → Chamado → Pergunta**. `app/docs/LEIS.md:65` `CLAUDE.md:32–36,180–183` `app/chamados/models.py:2141–2169,3130–3154`
- **L-020 e L-061.** Dia e marcos vêm da célula soberana. O evento da lavra fornece a prova, e seus consumidores leem a lâmpada. A regeneração de passado errado por cadastro tem porta formal. `app/docs/LEIS.md:71,95` `CLAUDE.md:152–160,173–177`
- **C6, C7 e FIO-LE-O-JUIZ.** Chamado encerrado, sozinho, é insuficiente para carimbar pergunta. O fecho comum exige ausência de viva e de resposta sem veredito. O admin pode validar a viva alcançável de disputa fechada sem reabertura em lote e sem push. Motivo novo, quando for a classe da F1, segue o corte da reabertura da discussão original. `app/docs/CORTES.md:415,459,470,613–614,618` `app/chamados/models.py:2038–2061`
- **L-099, L-051, L-092/L-113 e L-130.** Cadastro e batida têm suas portas de dado. A tranca e a cerca de competência entregue são consultadas no ato aplicável. O gravado da exportação é preservado. Resposta válida tem instante e texto, com trilha para a decisão. `app/docs/LEIS.md:92,122,125,151,155` `app/chamados/services/fio.py:1470–1495,1536–1598`

## 4. Contrato de entrada e REDs

**Fonte e unidade.** A autópsia B2 mede por PK de `PerguntaDisputa`, com corte `data_evento >= 21/10/2026`, destino, validação e materialização nulos e via vazia. Ela preserva disputas fechadas no universo e achou 1.895 perguntas, contra 1.890 do aval. As 17 são o recorte histórico das classes 1–2, 13, 28 e 79. Os PKs completos, a divisão interna das classes agregadas e a causa da diferença de cinco estão **[nao verificado]**. Para o Retrato, a unidade de apresentação é colaborador por empresa e competência. A prova de retenção e porta é colaborador × dia do turno. `r2.md:3–38` `app/docs/RELATO.md:14639–14656` `app/folha/retrato_folha.py:1191–1205,1256–1268` `app/folha/export.py:1300–1319`

**Alcance proposto.** Ler o fato por colaborador e dia do turno, com `conversa=False`, sequência de decisão e célula soberana. Testar o ramo estrutural com dados de cadastro e de batida como controles. A FK nula admite conversa, célula ausente ou vínculo perdido, então a identidade do fato precisa ser provada antes de qualquer costura. O acervo usa a cerca já existente, e o mesmo evento repetido deve produzir o mesmo estado e uma única trilha. `app/chamados/models.py:2716–2718,3035–3047,3200–3205` `app/chamados/services/fio.py:1185–1208,1470–1495` `app/docs/LEIS.md:122` `CLAUDE.md:180–183`

| RED descrito | Entrada → resultado a exigir |
|---|---|
| **1–2 · fechada com viva** | Reproduzir o resíduo com destino nulo e C6 vivo. Provar que reate e S128 atuais deixam a pergunta em pé. Exercitar a ação efetiva do admin para a respondida alcançável, preservando fecho, texto e trilha. Para a muda sem prova, exigir ausência de carimbo automático e de push. `app/chamados/reconciliador.py:1654–1661` `app/chamados/services/disputa_emissao.py:2044–2048,2164–2187` `app/chamados/services/fio.py:733–771` `app/docs/CORTES.md:459,470` |
| **13 e 28 · sem FK, fora do reate** | Duas variantes, célula soberana comprovada para o mesmo fato e célula inexistente ou de outro dia. Na primeira, provar o vínculo pela porta do fato e repetir o evento sem duplicar trilha. Na segunda, conservar ausência de prova, sem carimbo nem chamado fabricado. Incluir conversa como controle. `app/chamados/juizes.py:674–708,982–998` `app/chamados/models.py:3200–3205,3271–3292` `app/chamados/services/fio.py:1191–1208` |
| **79 · sem FK, no reate** | Histórico vazio e C6 vivo. Exercitar c1 recusando e c2 consultando por colaborador/dia. Separar chamado vivo da chave, ausência de protesto cobrante e veto do emissor. Provar que a FK nula sozinha não decide o c2. `app/chamados/reconciliador.py:400–402,956–1022,1766–1779` |
| **col265 · 31/10** | Reproduzir `espelho_cobrado` com `passivo_sem_linha` e verbo residual `cobrar`. Exigir ação que resolva a causa documentada da `52184`, ou o testemunho de desconhecimento enquanto a prova faltar. O aceite é a linha da nova lavra e o balde caindo pelo efeito observado. `app/docs/RELATO.md:15076,15081` `app/chamados/services/tarefa_do_dia.py:143–158,821–834` `os5_na_frente_2911_1030.txt:1` |
| **col476 · 25/10** | Reproduzir `espelho_indefinida` com `PREVISTO_COM_DIA_INDEFINIDO`. Provar a ação de cadastro datada que o projetor oferece e seu efeito na célula após o ato de cadastro. Medir também o C6 dos quatro PKs citados. O teste deve falhar se o balde cair só por mudar o rótulo ou esconder a pergunta. `app/docs/RELATO.md:15079,15333` `app/folha/portas_retencao.py:37–60,87–90` `app/folha/export.py:1300–1319` |
| **Guardas comuns** | Resposta sem veredito, dia trancado, competência entregue, célula de outro colaborador e corrida entre seleção e ato. Repetir a entrada depois do primeiro ato e verificar estado, trilha e ausência de duplicata. `app/chamados/models.py:2038–2064,2141–2169,3141–3149,4789–4832` `app/chamados/services/fio.py:1470–1495` |

## 5. Padrão, mão e arquivos em voo

**`padrao=Single Writer Principle`**, com a porta aplicando os juízes existentes, o **Policy Enforcement Point** do GLOSSARIO. O recorte registrado aponta `app/chamados/models.py` e `app/chamados/services/fio.py`. Rodei `bin/mao_unica.py` nessa família de caminhos, incluindo `reconciliador.py`, `services/disputa_emissao.py` e o caminho previsto de teste. O resultado foi **MAO DUPLA**. Um diff que toque `app/ponto/services/veredito_celula.py`, `app/folha/retrato_folha.py` ou migration passa a **MAO UNICA**. A classificação definitiva depende dos caminhos finais **[nao verificado]**. `app/docs/GLOSSARIO.md:11–12,33` `app/docs/PLANO-PADROES.md:53–67` `app/docs/RELATO.md:15221` `bin/mao_unica.py:22–34,198–237`

| Obra | Interseção para a raia |
|---|---|
| **DESLIGADO-PORTA-DO-CHAMADO** | Colisão direta em `app/chamados/models.py`. A outra ponta está em `app/colaboradores/services/desligamento.py`. A obra já tem a exceção com trilha para viva de disputa fechada no ato do desligamento. O RELATO registra espera dessa fatia pelo arquivo comum, e a cópia ainda registra a DESLIGADO em andamento. `app/docs/BACKLOG.md:2221` `app/docs/RELATO.md:15221,16070,16078–16081` |
| **C7-TELA-ADMIN-ENCERRA** | Colisão em `app/chamados/models.py`. A c4 também tocou `chamados/juizes.py`, a view e o teste C7. A c6 saiu da vaga pela lei do instante do silêncio e pelo B3. Conferir o diff ao retomar a raia. `app/docs/RELATO.md:15880–15881,15919–15924,16007` `CLAUDE.md:323–325` |
| **PAR-PELO-TURNO e RETRATO-PORTA-PELO-MOTIVO** | A PAR precede esta obra pelo aval. A fatia do Retrato já registra col476 entre os casos do projetor por motivo. Usar o projetor na prova e conferir interseções pelo diff da base de abertura. `os5_na_frente_2911_1030.txt:1` `app/docs/BACKLOG.md:2058,2229` `app/folha/portas_retencao.py:37–60,87–90` `CLAUDE.md:323–325` |

## 6. Perguntas de lei

**0 — abre pela lei existente.** O censo anterior registrou `Lei 0` para o mesmo recorte. A identificação nominal, a elegibilidade do c2 na classe 79 e a prova da porta em cada caso são pendências de evidência. A abertura de construção segue a precedência da PAR e a disponibilidade do arquivo comum com DESLIGADO. `app/docs/RELATO.md:14649–14656,15221,16078–16081` `os5_na_frente_2911_1030.txt:1` `CLAUDE.md:323–325,456–459`

## Sonda de conferência

Os registros `tipo_marco_divergente` são diagnósticos emitidos com uma `Exception` construída para o log. A função retorna em seguida, e a saída entregue chegou a `FIM`. O código de saída dessa rodada e o `lavrado_em` consultado estão **[nao verificado]**. A sonda complementar imprime o carimbo real da lavra, lê os casos pela porta do Retrato e cruza os PKs com o estado atual. Para afirmar classe **histórica**, o mapa precisa dos PKs da saída original B2. Sintaxe conferida, execução contra Django/banco **[nao verificado]**. `sonda_leitura:3–42` `app/chamados/services/materializacao.py:595–603` `app/core/observ.py:73–82` `app/folha/retrato_folha.py:505–530,967–990,1025–1090` `app/folha/export.py:1300–1319` `app/chamados/services/tarefa_do_dia.py:821–852`

```python
from datetime import date

from django.db import connection, transaction
from django.utils import timezone

from chamados.juizes import fato_do_marco_no_espelho, pergunta_viva
from chamados.models import DecisaoPergunta, PerguntaDisputa
from chamados.reconciliador import perguntas_orfas_reatavies
from chamados.services.tarefa_do_dia import carga_da_tarefa, porta_da_tarefa
from escala.models import CelulaDia
from folha.export import motivos_retencao_celula
from folha.models import RetratoFolha
from folha.retrato_folha import dono_da_linha, linha_do_colab, portas_da_linha
from ponto.janelas import janela_fechamento

CASOS = (
    ('col265', date(2026, 10, 31), 135811, (52184,)),
    ('col476', date(2026, 10, 25), 122565, (50044, 50127, 50128, 50129)),
)
CLASSE_HISTORICA = {}  # mapa pergunta_id -> classe da saída original do B2

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute('SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY')
    agora = timezone.now()
    retrato = RetratoFolha.objects.filter(empresa_id=2, mes=11, ano=2026).first()
    lavra = timezone.localtime(retrato.lavrado_em) if retrato else None
    print('RETRATO', retrato.pk if retrato else None, 'lavrado_em', lavra)
    print('LEITURA_ATUAL', timezone.localtime(agora))

    for alias, dia, cel_pk, pks_relato in CASOS:
        cel = CelulaDia.objects.select_related('colaborador__empresa').get(pk=cel_pk)
        colab = cel.colaborador
        if cel.data != dia or colab.empresa_id != 2:
            raise ValueError(f'{alias}: célula fora do dia ou da empresa esperados')
        ini, fim = janela_fechamento(11, 2026, colab.empresa)
        if not ini <= dia <= fim:
            raise ValueError(f'{alias}: dia fora da janela da competência 11/2026')

        linha = linha_do_colab(retrato, colab.pk)
        print(alias, 'RETRATO_LINHA', None if linha is None else {
            'balde': dono_da_linha(linha, hoje=lavra.date()),
            'datas': linha.get('datas'),
            'sem_leitura': linha.get('dias_sem_leitura'),
            'sem_porta': linha.get('dias_sem_porta'),
            'portas': [p['rotulo'] for p in portas_da_linha(linha)],
        })

        _, retidos = motivos_retencao_celula(
            colab, ini, fim, hoje=timezone.localdate(agora), com_dias=True,
        )
        tarefa = carga_da_tarefa([colab], ini, fim, agora).tarefa(colab, dia)
        print(alias, 'RETENCAO_ATUAL', [d for d in retidos if d['data'] == dia])
        print(alias, 'TAREFA_ATUAL', {
            k: tarefa[k] for k in ('fio', 'nao_sei', 'razao', 'rota', 'verbos')
        }, 'PORTA_PUBLICADA', porta_da_tarefa(tarefa))


[truncado em 20000 de 22129 caracteres]

## 29/11 10:33 · sessao 916f465148c2 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · sonda · origem=Code

A sonda respondeu pelo retentor e pela carga, mas ficou incompleta no passo decisivo. Registrou `linhas_no_retrato=0` para os três colaboradores e deixou de mostrar `portas_da_linha`, `o_que_fazer` e a oferta do calendário por dia. O aval relata os três no balde `sem_acao_disponivel` da lavra das 06:50. A causa do desencontro e as portas efetivamente gravadas nessa lavra ficam **[nao verificado]**. A cópia local veio sem metadados Git para confirmar o hash informado. **[nao verificado]**

Os `ERROR tipo_marco_divergente` registram desacordo entre o tipo inferido pelos marcos faltantes e pela ata, `S × E` ou `E × S`. O código constrói a exceção para registrá-la e retorna em seguida. O `NoneType: None` é compatível com o logger usando `exc_info=True` fora de uma exceção ativa. A associação desses IDs aos cinco dias fica **[nao verificado]**. `app/chamados/services/materializacao.py:595`, `app/core/observ.py:73`.

## 1. Retentor, carga e portas previstas pela cópia

O retentor inclui `cobranca_indevida` e `indefinida` em `VEREDITOS_ACUSAM`. Para esses protestos, as exceções de protesto não cobrável e de furo só da pausa deixam a retenção de pé. A saída por dia carrega data, motivo, célula, veredito e protestos. `app/escala/models.py:1780`, `app/ponto/supra_juiz.py:47`, `app/folha/export.py:1395`, `app/folha/export.py:1409`, `app/folha/export.py:1430`.

Nos cinco dias, a carga anexa trouxe `fio=nada`, `nao_sei=False`, `razao=''` e `rota=None`. Para essa combinação, `porta_da_tarefa` retorna `None`. `cobrar` fica de fora das ações residuais que dão dono à tarefa, mas o ID fica em `chamados_do_colab`, que o projetor de cobrança lê separadamente. `app/chamados/services/tarefa_do_dia.py:697`, `app/chamados/services/tarefa_do_dia.py:774`, `app/chamados/services/tarefa_do_dia.py:831`, `app/chamados/juizes.py:1790`.

| Caso | Retentor e carga no anexo | Destino que a cópia projeta em uma nova montagem |
|---|---|---|
| **col246 · 01/11** | `136215`, `espelho_cobranca_indevida`, `COBRANCA_SEM_FURO`. Quatro lâmpadas acesas, `status_dia=ok`, verbo `36424: cobrar`. | **Conferir chamado** `36424`. O motivo lê `chamados_do_colab` mesmo com `rota=None`. A tela de destino abre o chamado e seus follow-ups. `app/folha/portas_retencao.py:17`, `app/folha/portas_retencao.py:92`, `app/chamados/views.py:347`. |
| **col327 · 10/11** | `122970`, `espelho_indefinida`, `PARCIAL_SEM_PERIODO`, `status_dia=escala_suspeita`, verbos `{}`. | **Conferir ausência**, lista filtrada por colaborador e **10/11**. O protesto publicado pelo retentor basta para esse destino. O aval manda endereçar o dia, e a lista permite localizar o lançamento para declarar o período. `app/folha/portas_retencao.py:33`, `app/folha/portas_retencao.py:73`, `app/folha/portas_retencao.py:162`, `app/docs/PROMPTS.md:3279`, `app/ponto/views.py:2836`. |
| **col97 · 01/11, 03/11 e 19/11** | `140958`, `140960`, `140976`, todas `indefinida` e `escala_suspeita`. O trecho visível da retenção mostra `PREVISTO_COM_DIA_INDEFINIDO` em 01 e 03. A entrada detalhada de 19 ficou truncada **[nao verificado]**. Só 03 tem verbo, `36659: cobrar`. | **Vínculo da escala** por dia se a célula da carga corresponder à do retentor e `carga.vinculo` devolver `None`. Com vínculo, o mesmo protesto pode apontar para **Plano de Folgas** em ciclo 12×36, 24×48 ou 6×1, ou **Editar o dia da agenda**. A homologação registra vínculo encerrado depois de 30/10 como cenário de col97. O vínculo retornado pela carga da sonda fica **[nao verificado]**. `app/folha/portas_retencao.py:25`, `app/folha/portas_retencao.py:37`, `app/docs/PROMPTS.md:3222`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:187`. |

A montagem grava `destinos_retencao` separadamente do fio. `portas_da_linha` renderiza esses destinos e usa as ações da tarefa para os dias restantes. `o_que_fazer` usa o rótulo da porta causal em **O que destrava** quando ela existe. O balde segue o fio gravado. Se todos os dias retidos tiverem `nada`, o grupo é D, o fio gravado é `ninguem` e, havendo dia passado, o balde é `sem_acao_disponivel`. Assim, pela regra atual, o balde pode coexistir com um link causal. `app/folha/fora_da_folha.py:103`, `app/folha/fora_da_folha.py:230`, `app/folha/retrato_folha.py:216`, `app/folha/retrato_folha.py:505`, `app/folha/retrato_folha.py:1038`, `app/folha/retrato_folha.py:1122`, `app/folha/retrato_folha.py:1267`, `app/folha/retrato_folha.py:1280`.

## 2. Onde o Resolver dia perde a oferta

**O retentor pergunta se o veredito da célula acusa e passa pelas exceções. O calendário pergunta se o status do dia admite uma decisão de último recurso.** A oferta exige data anterior a hoje, data anterior ao início da competência corrente, ausência de pergunta viva **com resposta** pelo C6 e status em `falta`, `irregular`, `aberto` ou `sem_certidao`. Exercitei o predicado da cópia com `pode_ultimo_recurso=True` e os status lavrados do anexo. `ok` e `escala_suspeita` deram `False` nos cinco dias. O status efetivo do calendário ainda precisa ser lido, pois o D4 pode devolver `aberto` pelo relógio antes de ler a lavra. `app/folha/export.py:1409`, `app/colaboradores/services/calendario.py:94`, `app/colaboradores/services/calendario.py:117`, `app/colaboradores/services/calendario.py:491`, `app/colaboradores/services/calendario.py:696`, `app/ponto/status_dia.py:278`.

A carga consulta a mesma oferta em lote nos dias elegíveis sem rota. Só uma oferta positiva publica `resolver_dia` como `admin/porta_acao`. A view do calendário monta o contexto e dá `pode_veredito` mediante permissão. O template exige os dois sinais para renderizar a ação. `app/chamados/services/tarefa_do_dia.py:714`, `app/chamados/services/tarefa_do_dia.py:793`, `app/colaboradores/views.py:2016`, `app/colaboradores/views.py:2028`, `app/templates/colaboradores/partials/_calendario_grade.html:138`.

O POST é outra etapa. Sua view valida permissão, data e veredito e chama o serviço. Para `trabalhou`, o serviço simula a grade, recusa `tipo_dia != 'trabalho'` e aceita um dia já perfeito sem plantar batida. Se a simulação dos dias de col327 e col97 devolver respectivamente `ausencia` e `folga`, a recusa é nessa guarda. Para col246, se devolver trabalho perfeito, o serviço segue para o fecho do fio e a lavra humana. `faltou` e `justificado` passam pelo escritor de ausência. Resultado real de simulação, POST ou fecho para qualquer dos cinco dias **[nao verificado]**. `app/ponto/views.py:3517`, `app/ponto/views.py:3544`, `app/ponto/services/veredito_celula.py:243`, `app/ponto/services/veredito_celula.py:314`, `app/ponto/services/veredito_celula.py:336`, `app/ponto/services/veredito_celula.py:351`.

## 3. Donos, padrão e REDs

A **E4C é dona do acompanhamento OS6 retentor × oferta** para os três, conforme a linha da obra. A **RAIZ-DA-DISPUTA-17-SEM-PORTA** tem a classe das perguntas órfãs e, no aval anexo, col265 e col476. Nos três casos desta leitura, a correção de cada causa já tem endereço documentado. `app/docs/BACKLOG.md:2079`, `app/docs/BACKLOG.md:2071`.

- **Cobrança sem furo → E4B-SCA-25-COBRANCA-INDEVIDA.** O backlog nomeia col246 como caso literal. A classe é cobrança de turno ainda viva com o fato já satisfeito. O cartório tenta reconciliar e agenda rejulgamento se o fecho ocorrer. A guarda exata que segurou `36424` fica **[nao verificado]**. **RED proposto:** dia completo com cobrança indevida elegível deve encerrar pela porta canônica e parar de reter após rejulgamento. Cobrança com marco realmente faltante ou pergunta protegida deve conservar a guarda aplicável. `app/docs/BACKLOG.md:2414`, `app/ponto/supra_juiz.py:476`, `app/ponto/services/cartorio.py:1618`, `app/chamados/models.py:683`.
- **Cadastro que impede julgar o dia → RETRATO-PORTA-PELO-MOTIVO**, ampliação da **FDS-FERIAS-COM-BATIDA-PORTA**. A projeção encaminha parcial sem período à lista de ausências e célula indefinida sem vínculo válido ao painel de vínculo. O DP corrige o fato pelas portas existentes. A identidade da ausência que gerou o protesto tem fila própria, **B5-F4-DONA-DO-PROTESTO**. **REDs:** parcial com ação concorrente ou FK atual trocada mantém o link do colaborador-dia. Célula de trabalho sem vínculo vigente mantém a porta de vínculo com e sem batida órfã. Com vínculo válido, o destino segue o ciclo. Esses são contratos da montagem, com casos já codificados na cópia. `app/docs/BACKLOG.md:2229`, `app/docs/BACKLOG.md:2507`, `app/docs/LEIS.md:122`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:174`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:187`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:339`.
- **RED de integração da OS6:** uma linha com destino causal e `fio=nada` deve mostrar o destino em **O que destrava**. Um dia passado `irregular` que satisfaça o último recurso continua oferecendo Resolver dia. Os casos `ok` e `escala_suspeita` com o mesmo contexto exercitam a negativa. Isso realiza **fonte única / um juiz por pergunta**, com a porta aplicando a decisão, e **CQRS com projeção reconstruível** no retrato. O critério do fim de semana exige que a porta resolva a causa e que a sonda confira uma lavra posterior ao pouso. `app/folha/retrato_folha.py:1122`, `app/colaboradores/services/calendario.py:94`, `app/docs/GLOSSARIO.md:11`, `app/docs/GLOSSARIO.md:25`, `app/docs/GLOSSARIO.md:33`, `app/docs/PLANO-PADROES.md:28`, `app/docs/BACKLOG.md:2225`.

## 4. Quem escreve e quem lê

| Campo usado | Escrita e leitura no caminho da cura |
|---|---|
| `CelulaDia.veredito`, `protestos`, `veredito_via`, `veredito_em`, `ata`, `status_dia`, `status_rotulo` | O cartório fornece códigos, ata e fatos. A porta `lavrar_veredito` grava, inclusive quando chamada pelo ato humano. O retentor lê veredito e protestos, o D4 lê status e rótulo, a carga lê a grade fundada na célula e `decisao_do_dia` lê via e instante. `app/ponto/services/cartorio.py:1905`, `app/ponto/portas/celula.py:1046`, `app/ponto/portas/celula.py:1127`, `app/ponto/services/veredito_celula.py:356`, `app/folha/export.py:1409`, `app/ponto/status_dia.py:286`, `app/chamados/services/tarefa_do_dia.py:645`, `app/ponto/services/veredito_celula.py:104`. |
| `ChamadoColaborador.status_local`, `resolvido_em`, `via_encerramento` | `reconciliar` pede a decisão ao motor e despacha para `_gravar_estado`. A guarda lê o estado corrente e a carga lê a fila e seus verbos. `verbos`, `chamados_do_colab`, `fio`, `rota` e `acao` são saídas em memória da tarefa, lidas pelo projetor e pela Folha. `app/chamados/models.py:240`, `app/chamados/models.py:661`, `app/chamados/models.py:683`, `app/chamados/services/tarefa_do_dia.py:688`, `app/chamados/services/tarefa_do_dia.py:817`, `app/folha/portas_retencao.py:17`, `app/folha/fora_da_folha.py:79`. |
| `Ausencia.hora_ini`, `hora_fim`, `atualizado_em` | O DP envia pela tela. `decidir` aplica o par, salva, registra a trilha e acorda a projeção. `periodo_da_parcial_no_dia` lê as horas. O link do retrato usa o protesto publicado e o colaborador-dia. `app/ponto/views.py:2836`, `app/ponto/services/ausencia.py:1051`, `app/ponto/services/ausencia.py:1099`, `app/ponto/services/ausencia.py:1123`, `app/ponto/turnos.py:2653`, `app/folha/portas_retencao.py:33`. |
| Vigência e tipo do vínculo, `CelulaDia.escala_geradora` e `dna.tipo_ciclo` | O serviço de vínculo cria, atualiza ou encerra a vigência. As portas da célula geram, regeneram ou editam geradora e DNA. A carga chama `vinculo_do_dia`, que verifica a vigência da geradora. O projetor consulta o ciclo do DNA ou do tipo de escala do vínculo quando precisa escolher a tela. `app/colaboradores/services/vinculo.py:275`, `app/colaboradores/services/vinculo.py:828`, `app/ponto/portas/celula.py:294`, `app/ponto/portas/celula.py:656`, `app/ponto/portas/celula.py:949`, `app/ponto/turnos.py:3142`, `app/escala/alimentacao.py:269`, `app/folha/portas_retencao.py:47`. |
| `RetratoFolha.linhas`, `lavrado_em` | `montar_linhas` compõe `colab`, `status`, `motivo`, `datas`, `dono`, `tipo`, `acoes`, `motivos_por_dia` e `destinos_retencao` a partir da Folha. O comando de lavra grava a projeção. O drawer lê por `linha_do_colab`, `portas_da_linha` e `o_que_fazer`. `app/folha/retrato_folha.py:1233`, `app/folha/retrato_folha.py:1256`, `app/folha/retrato_folha.py:1276`, `app/folha/management/commands/lavrar_retrato_folha.py:77`, `app/colaboradores/views.py:1019`. |

## Sonda corrigida

O script abaixo usa a FK das células fornecidas para localizar as pessoas, imprime a lavra encontrada e compara suas linhas com `montar_linhas` em memória. Também imprime o status efetivo, o último recurso e a oferta que o calendário entrega ao template. É para a sessão Django de leitura do tenant, com transação PostgreSQL `READ ONLY`. A execução em produção e a causa do `linhas_no_retrato=0` original ficam **[nao verificado]**. `app/folha/models.py:293`, `app/folha/retrato_folha.py:967`, `app/folha/retrato_folha.py:1191`, `app/colaboradores/services/calendario.py:809`.

```python
from datetime import date
from pprint import pprint

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Empresa
from colaboradores.services.calendario import contexto_calendario
from escala.models import CelulaDia
from folha.export import motivos_retencao_celula
from folha.fora_da_folha import _carga
from folha.models import RetratoFolha
from folha.retrato_folha import linha_do_colab, montar_linhas, o_que_fazer, portas_da_linha
from ponto.janelas import janela_atual, janela_fechamento

alvos = {
    "col246": {1: 136215},
    "col327": {10: 122970},
    "col97": {1: 140958, 3: 140960, 19: 140976},
}
chaves_linha = (
    "status", "motivo", "dono", "tipo", "datas", "acoes",
    "dias_sem_porta", "motivos_por_dia", "destinos_retencao",
)
erros = []

with transaction.atomic(durable=True):
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

    agora = timezone.now()
    hoje = timezone.localdate(agora)
    emp = Empresa.objects.get(pk=2)
    ini, fim = janela_fechamento(11, 2026, emp)
    foto = RetratoFolha.objects.filter(empresa=emp, mes=11, ano=2026).first()
    lavra = timezone.localtime(foto.lavrado_em) if foto and foto.lavrado_em else None
    print("AGORA", agora, "COMP11", (ini, fim), "CORRENTE", janela_atual(hoje, emp))
    print("LAVRA ENCONTRADA", lavra)
    if lavra is None or lavra.strftime("%Y-%m-%d %H:%M") != "2026-11-29 06:50":
        erros.append("a lavra solicitada das 06:50 não está no registro encontrado")

    atual = RetratoFolha(linhas=montar_linhas(emp, 11, 2026, agora=agora, hoje=hoje))
    for alias, pks in alvos.items():
        dias = {date(2026, 11, n): pk for n, pk in pks.items()}
        cels = CelulaDia.objects.select_related("colaborador__empresa").in_bulk(pks.values())
        if any(pk not in cels or cels[pk].data != d for d, pk in dias.items()):
            erros.append(f"{alias}: célula ausente ou data divergente")
            continue
        colab = cels[next(iter(pks.values()))].colaborador
        if colab.empresa_id != emp.pk or any(c.colaborador_id != colab.pk for c in cels.values()):
            erros.append(f"{alias}: colaborador ou empresa divergente")
            continue

        for fonte, retrato in (("gravado encontrado", foto), ("montagem atual", atual)):
            linha = linha_do_colab(retrato, colab.pk)
            if linha is None:
                erros.append(f"{alias}: linha ausente em {fonte}")
                continue
            pprint((alias, fonte, {k: linha.get(k) for k in chaves_linha},
                    portas_da_linha(linha), o_que_fazer(linha, hoje=hoje)))

        _, retidos = motivos_retencao_celula(colab, ini, fim, hoje=hoje, com_dias=True)
        retidos = {r["data"]: r for r in retidos}
        carga = _carga([colab], ini, fim, agora)
        ctx = contexto_calendario(colab, {
            "modo": "custom", "data_ini": min(dias).isoformat(),
            "data_fim": max(dias).isoformat(), "mes": "11", "ano": "2026",
        }, agora=agora)
        calendario = {x["data"]: x for x in ctx["dias"]}
        for d, pk in dias.items():
            cel, cal = cels[pk], calendario.get(d)
            tarefa = carga.tarefa(colab, d) if ini <= d <= fim else {}
            vinculo = carga.vinculo(colab, d) if ini <= d <= fim else None
            pprint((alias, d, retidos.get(d), cel.status_dia,
                    getattr(vinculo, "pk", None),
                    {k: tarefa.get(k) for k in ("fio", "nao_sei", "razao", "rota",
                                               "acao", "verbos", "chamados_do_colab")},
                    {k: (cal or {}).get(k) for k in ("status", "pode_ultimo_recurso",
                                                    "resolver_dia_oferecido")}))
            if cal is None or cal.get("resolver_dia_oferecido") is None:
                erros.append(f"{alias} {d}: calendário sem resposta de oferta")

if erros:
    raise SystemExit("\n".join(erros))
```

## 5. Perguntas de lei abertas

**0 — abre a repetição da sonda e os REDs das portas já homologadas.** A lei da parcial, o destino do dia sem vínculo e o limite do último recurso têm resposta na cópia. Se a sonda mostrar destino eficaz com fio `ninguem`, a divergência passa a ser entre a meta operacional e o significado atual do balde. A adoção de outro significado fica **[nao verificado]**. `app/docs/PROMPTS.md:3222`, `app/docs/PROMPTS.md:3279`, `app/colaboradores/services/calendario.py:94`, `app/folha/retrato_folha.py:230`, `app/docs/BACKLOG.md:2225`.

## PROXIMO.md

- **col246 · 01/11 — E4C/OS6 acompanha, E4B-SCA-25 cura a cobrança.** Repetir a leitura da lavra e identificar a guarda do fecho de `36424`. Selar o RED de cobrança sem furo com fecho e rejulgamento pela porta. `app/docs/BACKLOG.md:2079`, `app/docs/BACKLOG.md:2414`, `app/chamados/models.py:683`, `app/ponto/services/cartorio.py:1618`.
- **col327 · 10/11 — RETRATO-PORTA-PELO-MOTIVO e DP.** Conferir **Conferir ausência** para o colaborador-dia na lavra. Com o lançamento identificado, o DP declara o período pela tela e a sonda confere de novo a retenção. `app/docs/PROMPTS.md:3279`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:174`, `app/ponto/views.py:2836`.
- **col97 · 01/11, 03/11 e 19/11 — RETRATO-PORTA-PELO-MOTIVO e DP.** Ler o vínculo vigente e o destino nos três dias, incluindo o protesto de 19/11. Confirmada a falta de vínculo, encaminhar ao painel de vínculo e conferir depois a saída pelo retentor. `app/docs/PROMPTS.md:3222`, `app/escala/alimentacao.py:269`, `app/folha/portas_retencao.py:37`, `app/folha/export.py:1300`.

## ESTADO do BACKLOG
OS6 em leitura. Oferta explicada pela cópia. Portas da lavra 06:50 [nao verificado]. E4B-SCA-25 para a cobrança e RETRATO-PORTA-PELO-MOTIVO para ausência e vínculo. `app/docs/BACKLOG.md:2079`, `app/docs/BACKLOG.md:2229`, `app/docs/BACKLOG.md:2414`.

## 29/11 10:29 · sessao 33df0ee07dc7 · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

**C17.** Reancorei o S20 em `transicionar_com_pauta(chamado, novo, autor, ato=chamado.encerrar)`. Confirmei que a c15 passou a calcular `novo` com `decidir(..., 'ENCERRAR')`, enquanto o mapa ainda procurava a chamada com `'fechado'`. Alterei apenas o campo `novo` do mapa, preservando o ID, a função e a porta. [desligamento.py:296](/home/ronald/wt-codex-desligado-porta-do-chamado-090726/app/colaboradores/services/desligamento.py:296) · [e4b_c12_sitios.json:158](/home/ronald/wt-codex-desligado-porta-do-chamado-090726/app/chamados/tests/e4b_c12_sitios.json:158) [nao verificado]

- **Testes sem banco.** Rodei `chamados.tests.test_e4b_c12_selo` e `chamados.tests.test_e4b_c12_base_sitio_mudou`. Antes do ajuste, reproduzi as cinco falhas do anexo, uma pela contagem zero da âncora e quatro por `sitio S20 ausente`. Depois, os 17 testes passaram. [test_e4b_c12_selo.py:21](/home/ronald/wt-codex-desligado-porta-do-chamado-090726/app/chamados/tests/test_e4b_c12_selo.py:21) · [test_e4b_c12_base_sitio_mudou.py:36](/home/ronald/wt-codex-desligado-porta-do-chamado-090726/app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:36) [nao verificado]
- **Mutante.** Rodei `chamados.tests.e4b_c12_verificar --mutante S20`. Ele substitui em memória a chamada da linha 297 por `chamado.encerrar()`. O selo voltou a vermelho apenas no subteste S20, com `Gate fora da porta` e `rc=1`. [e4b_c12_verificar.py:284](/home/ronald/wt-codex-desligado-porta-do-chamado-090726/app/chamados/tests/e4b_c12_verificar.py:284) · [test_e4b_c12_selo.py:28](/home/ronald/wt-codex-desligado-porta-do-chamado-090726/app/chamados/tests/test_e4b_c12_selo.py:28) [nao verificado]
- **Busca.** O `git grep` encontrou a âncora antiga apenas no S20. A ocorrência de `'fechado'` no selo O168 faz parte de um mutante sintético que verifica a contagem de chamadas por função. [e4b_c12_sitios.json:163](/home/ronald/wt-codex-desligado-porta-do-chamado-090726/app/chamados/tests/e4b_c12_sitios.json:163) · [test_o168_fechadores_fora_do_gate.py:274](/home/ronald/wt-codex-desligado-porta-do-chamado-090726/app/chamados/tests/test_o168_fechadores_fora_do_gate.py:274)

**[nao verificado]** Suíte inteira da c17, execução com banco, produção e certificação pelo Code e pelo opus verificador. [nao verificado]

## 29/11 10:18 · sessao 876ef01ba3be · AUSENCIA-EFEITO-PELO-ESTADO · verificador · origem=Code

**SEM ACHADO no fluxo pedido, pela leitura do código.** Após o POST bem-sucedido, `location.reload()` pede a mesma URL. A view volta a produzir a linha, os chips e o recorte por efeito. O JS guarda o ID e o aviso para reabrir o painel se a linha ainda estiver no recorte. O formulário **Filtrar** envia o `efeito` ativo no GET, junto com `status`. `app/templates/ponto/ausencias.html:71–76,202–213,257–270` · `app/ponto/views.py:2288–2320,2342–2367`

**BLOQUEIA o pouso pela evidência disponível.** RED executado, GREEN, smoke dos dois usuários do driver e inteira da pista 3 neste hash estão **[nao verificado]**. A revisão foi somente leitura, e a inteira verde é requisito do rito. `CLAUDE.md:197–198,433–446` [nao verificado]

## 1. Quem escreve e quem lê — SEM ACHADO

| Campo ou valor | Escritores e leitores |
|---|---|
| `history.state.ausenciaEditada` | O sucesso de `salvarAusencia` grava `{id, toast}` preservando as outras chaves. No `DOMContentLoaded`, o template lê e remove a chave, exibe o aviso e procura o `data-id` da linha. O ID vem do formulário do painel e o toast vem de `HX-Trigger`, escrito por `resposta_acao`. A sonda também chama `replaceState` para colocar a URL de teste no documento inicial. O HTMX tem seu próprio uso de `history.state` via `{htmx:true}` e `popstate`. `app/templates/ponto/ausencias.html:144–147,202–213,257–268` · `app/templates/ponto/partials/painel_ausencia.html:148` · `app/core/respostas.py:50–66` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:66–81` · `app/core/tests/vendor/htmx-1.9.10.min.js:1` |
| `?efeito=` e `filtro_efeito` | Os chips de efeito escrevem `abona`, `desconta` ou `suprime` no link. Os chips de status e o formulário GET propagam o valor ativo. `lista_ausencias` lê a query, valida pelo mapa `APRESENTACAO_AUSENCIA`, normaliza desconhecidos para `None` e publica `filtro_efeito`. A view usa o filtro normalizado para recortar a lista e contar os chips de status. O template o lê para montar links, marcar o chip ativo e preencher o campo oculto. `app/templates/ponto/ausencias.html:48–76` · `app/ponto/views.py:2261–2275,2288–2320,2365` · `app/ponto/services/dia_decidido.py:80–85` |
| Efeito da linha e contadores | `veredito_do_tipo` dá prioridade a `rejeitada` e consulta `efeito_vigente` para os demais estados. A view chama esse núcleo pelo par `(tipo, status)` para chips e recorte, e por `veredito_de(a)` para a linha. A view escreve `veredito_da_ausencia` e `apresentacao` no objeto de tela. A célula lê o veredito para `data-value` e estilo, e o mapa para texto e ajuda. A tabela compartilhada lê `data-value` para largura e ordenação, e a sonda lê valor, texto e contadores. `app/ponto/services/dia_decidido.py:511–539` · `app/ponto/views.py:2202–2203,2310–2320,2351–2352` · `app/templates/ponto/ausencias.html:48–67,159` · `app/static/js/hasner-table.js:31–38,189–207` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:27–46` |

## 2. Classes de reprovação

- **Segundo juiz, relógio e campo com dois significados — SEM ACHADO.** A autoridade registrada é `efeito_vigente`. O veredito visual aplica o estado do registro e delega o efeito do tipo a essa autoridade. O template pinta o valor recebido, e o JS pós-POST só guarda ID e toast e recarrega. O valor da URL, o veredito da linha e o efeito cadastral têm campos próprios. O relógio do mês padrão já está na entrada da view, e o prazo de 30 s é do driver de teste. `app/core/juizes.py:260–265` · `app/ponto/services/dia_decidido.py:80–85,511–539` · `app/ponto/views.py:2210–2213,2348–2352` · `app/templates/ponto/ausencias.html:159,267–268` · `app/core/tests/smoke_feriado_chromium.js:112–120`
- **Derivação paralela — FILA preexistente.** Lista e chips compartilham os pares julgados. Os três chips ainda repetem literalmente os tokens que o mapa do juiz publica. A linha nova do formulário propaga o valor validado pela view. `app/ponto/views.py:2265–2267,2288–2320` · `app/ponto/services/dia_decidido.py:80–85` · `app/templates/ponto/ausencias.html:65–76`
- **`except` novo — SEM ACHADO. Tratamento de erro — FILA.** O `.catch` do template já existia e agora também alcança `replaceState` e `reload`, executados após a resposta de sucesso. Uma exceção nesse trecho recebe a mensagem “nada foi salvo”. Ocorrência no navegador **[nao verificado]**. O driver acrescenta tratamento das rejeições de CDP no modo de recarga. `app/templates/ponto/ausencias.html:257–270` · `app/ponto/views.py:2987–2996` · `app/core/tests/smoke_feriado_chromium.js:58–65`
- **Selo/RED — SEM ACHADO de vacuidade na leitura.** Cada teste tem um mutante identificável pelas asserções. A execução dos mutantes está **[nao verificado]**. `CLAUDE.md:197–198` [nao verificado]
  - **Atualiza efeito, chips e painel.** Restaurar a edição local sem recarga deixa `abonado / ABONA` onde o teste exige `descontado / DESCONTA`. Recarregar sem reabrir o painel cai nas asserções do painel e do tipo. `app/core/tests/test_smoke_clique_ausencia_efeito.py:175–182`
  - **Retira a linha de `?efeito=abona`.** Restaurar a edição local deixa a linha presente. Recarregar sem o recorte falha na URL esperada ou na ausência da linha. O teste também exige chip Abona ativo, lista vazia e painel fechado. `app/core/tests/test_smoke_clique_ausencia_efeito.py:169–192`
  - **Filtrar conserva efeito e status.** Remover o `hidden` de `efeito` derruba a última asserção. Remover o de `status` derruba a anterior. Este teste verifica o HTML do formulário. Nos dois smokes de clique, o cliente Django faz o POST real no banco de teste, e o navegador recebe o `204` preparado quando clica. A rejeitada já tem testes próprios para célula, chip e recorte. `app/core/tests/test_smoke_clique_ausencia_efeito.py:69–86,132–162,194–199` · `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:132–161`

## 3. Driver compartilhado — SEM ACHADO antes da medição, FILA no diagnóstico final

O usuário de feriado passa até `arquivoRespostas` e deixa `urlRecarga` ausente. Segue aceitando `pronto` diretamente, usa o timeout original e mantém `encerrando` falso. A asserção do feriado continua exigindo `motivo` vazio, `pronto` verdadeiro e console limpo. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561–586` · `app/core/tests/smoke_feriado_chromium.js:10,34–42,54–65,112–133`

Na ausência, um `exit` **reportado antes do resultado** rejeita os pendentes e emite `fim` com `motivo`, que o teste reprova. A aceitação de `pronto` exige um GET `Document` para a URL esperada. Se vence o prazo sem esse GET, a sonda pode devolver a medição antiga sem `motivo`, mas ela ainda falha nas asserções. **FILA:** vale o primeiro `fim`. Uma falha entregue depois do resultado escolhido pode perder o diagnóstico, inclusive no fechamento intencional. Isso não transforma uma execução sem a medição final em verde. `app/core/tests/smoke_feriado_chromium.js:34–65,78–84,112–133` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:165–192`

## 4. Escopo e aval — SEM ACHADO

Os três blobs presentes na cópia conferem com os identificadores do diff anexo. O diff toca o template filho `ausencias.html`, cria o teste de tela e altera o driver em `core/tests`. O **PAREI** do aval por alteração em `static/js` ou template base não dispara. O grafo da tela passa por `lista_ausencias → ausencias.html → base.html`, que fornece o toast e o drawer. A abrangência do intervalo Git além do anexo está **[nao verificado]**. `app/templates/ponto/ausencias.html:1,76,202,267` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:97` · `app/core/tests/smoke_feriado_chromium.js:10` · `app/ponto/views.py:2353` · `app/templates/base.html:388,399` · `CLAUDE.md:206–207`

Fora do diff, `criar_ausencia` grava `tipo`, datas e status inicial. `editar_ausencia_registro` grava tipo e datas e reavalia o status quando a ausência está aberta. `mudar_estado` grava as transições usadas por decisão, anexo, prazo e reabertura. O cancelamento do agendamento tem a escrita específica de status para férias derivadas. O cadastro de tipos envia `efeito` por POST a `gravar_tipo_ausencia`, e o catálogo vigente lê `TipoAusencia.efeito`. `app/ponto/services/ausencia.py:483–486,559–562,648–692,955–988,1033–1035,1088,1180,1320,1494–1498,1761–1774` · `app/ponto/views_tipos_ausencia.py:64–94` · `app/ponto/catalogo/ausencias.py:249–251,267–295`

Na outra ponta, o calendário escreve o deep-link `registro`, a view o lê para selecionar o PK, e o template o usa na abertura direta. A rota do painel busca o registro e renderiza o formulário que chama `salvarAusencia`. Esses são os leitores e escritores externos à mudança que ligam a recarga à linha e ao painel. `app/templates/colaboradores/partials/_calendario_grade.html:103` · `app/ponto/views.py:2100–2116,2217–2235,2973–2982` · `app/templates/ponto/ausencias.html:210–225` · `app/templates/ponto/partials/painel_ausencia.html:148–167`

## 29/11 10:16 · sessao 5932d3f325dd · RAMO2-B-EM-TURNO-QUE-CRUZA · leitura · origem=Code

## 1. Estado por volta

**A última volta é a c2x, `d63a32aec0ff01e4909cef1801f4490723736aca`. O laudo vigente é REPROVADO pela L-111.** O `green3` passou em 796/796 testes, com três falhas esperadas. O `rc 0` do verificador registra a conclusão da execução. O parecer tem um bloqueio aberto. `wts.txt:6`, `wt_log.txt:1`, `relato_linhas.txt:14890,14894`, `r.md:1–3`

| Volta | Cura e resultado |
|---|---|
| **c2t-a `cec6c7af4`** | Restringiu o `<=` para a pausa colada à entrada recortada aos dias com cauda. Acrescentou os REDs do Plantão e do banco semanal Comercial. A volta tratava o achado do opus anterior de que a igualdade alcançava também os dias sem cauda. `wt_log.txt:7`, `app/ponto/calculador/alimentacao.py:145–154`, `app/ponto/tests/test_ramo2b_c2t_escopo.py:36–51`, `app/ponto/tests/test_ramo2b_c2t_motor.py:14,39` |
| **c2t-b `1f9541e71`** | Plantão voltou a parar no marco. O banco semanal Comercial passou a ler a base recortada da HE. O opus final reprovou a catraca, `_lim_dia` e `_dia_j` fora do `!`, e a cauda herdada pelo Intermitente. `wt_log.txt:6`, `app/ponto/tests/test_ramo2b_c2t_motor.py:14,39`, `relato_linhas.txt:14723` |
| **c2u `b4432cb58`** | Alimentação e releitura passaram a compartilhar o gatilho da pausa descontada pelo motor. A porta do export passou a ler o dia por `_dia_de`, inclusive para resultado vazio e período sem chave no mapa. Entraram catraca e REDs de escopo. Laudo autônomo da c2u [nao verificado]. `wt_log.txt:5`, `app/ponto/calculador/alimentacao.py:35–39`, `app/ponto/calculador/periodo.py:755–760`, `app/folha/porta_export.py:342–346`, `app/ponto/tests/test_ramo2b_c2u_export.py:15,22` |
| **c2v `368363b16`** | Restaurou o limite Comercial de 480 min no caso de virada, a pontualidade da base e o Intermitente no marco. Remapeou a catraca. O aval 1610 manteve fora os itens 3/4/7 discutidos na volta, incluindo a herança de 6 h. O recorte r7 rodou 8.131 testes e falhou em dois pontos, o corpo do Partido fora da base e o Ruff B023. `wt_log.txt:4`, `app/ponto/tests/test_ramo2b_c2v_borda.py:17–30`, `relato_linhas.txt:14813,14832,14852–14853,14863` |
| **c2w `570e13f24`** | Corrigiu o B023 ligando `previsto` ao argumento padrão da lambda. O laudo mostrou que restaurar só o Partido quebraria o desempacotamento da janela, que ainda devolvia cinco valores. `wt_log.txt:3`, `app/ponto/tests/test_ramo2b_c2u_escopo.py:56`, `relato_linhas.txt:14859–14862` |
| **c2x `d63a32aec`** | Restaurou Partido e PartidoNoturno de `59600163c`. A janela passou a devolver quatro valores por padrão e cinco por opção explícita. 12x36 e Comercial pedem a opção. Plantão e Intermitente reutilizam a chamada com a flag desligada. O verificador aceitou a aridade, os corpos contra a base histórica, a catraca 9→9 e 80→80 e o delta com zero `except`. Reprovou o órfão da L-111. `app/ponto/motor_calculo_v2.py:1919–1947,2987,3132,3470,3775,3798,3823,3841`, `app/ponto/tests/test_ramo2b_c2u_escopo.py:72–79`, `r.md:3,9–24,33` |

## 2. O que falta para o pouso [nao verificado]

1. **Fechar a L-111 na c2y.** O Partido voltou a somar `legais - relógio` diretamente. `_ganho_noturno_da_base_da_he` ficou com chamada só de teste e o campo perdeu seu leitor de negócio, embora o cálculo e a escrita continuem. Retirar função, campo e cálculo, registrar a lápide e ajustar no mesmo commit a porta de escrita, seus chamadores e os testes que sustentam o órfão. Preservar a base em minutos e seu instante de saída. [L-111](/home/ronald/codex_ws/d63a32aec0ff01e4909cef1801f4490723736aca/app/docs/LEIS.md:137), `app/ponto/motor_calculo_v2.py:244–246,267–271,293–297,1950–1979,2783–2788,3382`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:387–402,547,661`, `relato_linhas.txt:14894`
2. **Incorporar PAUSA-NA-BORDA-DO-PAR pelo aval 0950.** A cópia ainda usa `_ini < _a` no dia sem cauda e mantém o par vazio na base da HE. Medir `intra_quebrada_difere_da_descontada` na sombra da 11, provar as duas bordas com REDs e fazer a cura única pedida pela fatia. A célula antiga do BACKLOG ainda a coloca depois do pouso. `espurias_na_ordem_2911_0950.txt:1`, `app/docs/BACKLOG.md:2161`, `app/ponto/calculador/alimentacao.py:145–157,174,183–187`
3. **Fechar o RED-CERTO e colher novo laudo.** Contra c2w, o teste sem opção falhou pelos cinco valores e o teste com opção deu `TypeError` pela assinatura antiga. O caso comportamental do Partido passou no antecessor e mordeu o mutante que ignora a opção, mudando `(720, 540, 30)` para `(750, 570, 0)`. O mutante inverso mordeu no 12x36. Para a nova volta, registrar o vermelho pelo motivo esperado, o verde, a mordida dos mutantes e a revisão do delta e dos leitores. Essa prova no novo SHA está [nao verificado]. `r.md:24–26`, `app/ponto/tests/test_ramo2b_c2x_janela.py:28–51`, `CLAUDE.md:28–29,421–431`
4. **Rodar a inteira no candidato integrado e colher o opus final depois do verde.** O `green2` foi superado pelo recorte `green3`. Inteira certificada e opus final aprovando a nova árvore estão [nao verificado]. `relato_linhas.txt:14890,14901–14902,14919`, `CLAUDE.md:257–264,347–353,421–431` [nao verificado]
5. **Publicar o DIFF antecipado da frota da comp. 11 na sombra**, por colaborador e rubrica, com gravado, motor atual e candidato. Para a cura da cauda, o alvo é turno previsto que cruza e saída pós-marco, com **col1010 em 05/11: +26,2 min** como caso-prova e exportadas intactas. Medir o efeito da fatia da borda no mesmo candidato. Delta fora do critério do `!` pede `PAREI` com a tabela. Resultado final [nao verificado]. `app/docs/PROMPTS.md:3052`, `app/docs/BACKLOG.md:2159,2161`, `app/ponto/services/diff_frota.py:7–25,101–106`, `CLAUDE.md:448–467`
6. **Preparar a reversão antes do apply 11 e fechar o mesmo marco.** Guardar snapshot por colaborador, conferir a competência pela autoridade de entrega, aplicar pela porta de recálculo dentro do escopo medido e publicar a prova de frota posterior e os hashes antes/depois das exportadas. O gravado da 09 está protegido pelo aval. O PRONTO inclui pouso, apply, reversão, frota e homologação em `logs/RAMO2-CRUZA/HOMOLOGA-2611/`. Execução e homologação final [nao verificado]. `app/docs/BACKLOG.md:2159`, `app/docs/PROMPTS.md:3032,3042`, `app/folha/export.py:565–583`, `app/ponto/management/commands/recalcular_fechamento.py:117–146`, `CLAUDE.md:453–457`, `espurias_na_ordem_2911_0950.txt:1`

## 3. Deriva e cópias superadas

O **main local** aponta para `bafb36d5b`. A base comum é `59600163c`, com 27 commits exclusivos da cópia e 365 do main local. A referência local `origin/main` aponta para `6810e7343`. A ponta remota atual está [nao verificado]. Na comparação por caminhos, 8 dos 29 arquivos da obra também mudaram no main. O pouso FERIADO-SEM-LIMITE já alterou inclusive a dobra dentro de `MotorTurnoPartido`. O selo da c2x compara com `59600163c`. Na integração, preservar o Partido do main que receber a obra e conferir o selo contra essa base. `/home/ronald/saas-hasner/.git/refs/heads/main:1`, `/home/ronald/saas-hasner/.git/refs/remotes/origin/main:1`, `wt_log.txt:16–17`, `03e430f59:app/ponto/motor_calculo_v2.py:3286`, `app/ponto/tests/test_ramo2b_c2u_escopo.py:72–79`

| Obra | Cruzamento a conferir |
|---|---|
| **FERIADO-L097-MOTOR** | O delta da c4 `923ed1ad7` tem dois arquivos em comum com RAMO2-B, `app/ponto/motor_calculo_v2.py` e `app/core/tests/test_medida_turno_do_par.py`. O aval põe L097 antes de RAMO2-B e atribui o motor ao Codex. `923ed1ad7:app/ponto/motor_calculo_v2.py:1572`, `923ed1ad7:app/core/tests/test_medida_turno_do_par.py:253`, `relato_linhas.txt:15927,16010`, `par_na_frente_2911_0945.txt:1`, `espurias_na_ordem_2911_0950.txt:1` |
| **PAR-PELO-TURNO** | A c1v17 altera `turnos.py`, que o motor da RAMO2-B consulta para obter o dia do turno. `turnos.py` fica fora do delta da RAMO2-B. Os arquivos em comum são `test_medida_turno_do_par.py`, `folha/porta_export.py` e `test_o280_bateria_da_lei.py`. `relato_linhas.txt:16099`, `app/ponto/motor_calculo_v2.py:933–950,2557–2565`, `app/core/tests/test_medida_turno_do_par.py:351`, `app/folha/porta_export.py:342–346`, `app/ponto/tests/test_o280_bateria_da_lei.py:3792` |
| **RAMO2-HERANCA-VAO** | Mesmo `motor_calculo_v2.py`, em `MotorBase.calcular_mes`. A cópia ainda permite que o vão de até 6 h sobreponha o dia do juiz antes do filtro da competência. A HERANCA vem depois da RAMO2-B e tem cura e prova próprias. `app/ponto/motor_calculo_v2.py:2481,2615–2648`, `relato_linhas.txt:14863,15265`, `espurias_na_ordem_2911_0950.txt:1` |

**As outras 11 cópias estão superadas como base de trabalho.** Todos os SHAs listados são ancestrais da `-221946`. Podem sair da lista ativa:

- As três de `1f9541e71` (`diff-ramo2-c2t-085210`, `wt-codex-ramo2-b-em-turno-que-cruza-111717`, `wt-ramo2-c2t-mut-084458`) e as duas do DIFF histórico (`diff-ramo2-main-062726`, `diff-ramo2-obra-062726`). `wts.txt:1–4,10`, `wt_log.txt:6,10,17`
- `wt-codex-ramo2-b-em-turno-que-cruza-163306`, `wt-ramo2-c2l-base-030507`, `wt-ramo2-c2m-base-030256`, `wt-ramo2-c2p-mut-060049`, `wt-ramo2b-c1-133041` e `wt-ramo2b-c2f-mut-161814`. Limpeza local e eventual evidência exclusiva dessas cópias estão [nao verificado] para descarte físico. `wts.txt:5–12`, `wt_log.txt:11–17`

## 4. O que a PAR precisa

**O pouso da RAMO2-B cumpre um pré-requisito. O verde dos dois REDs no candidato integrado está [nao verificado].** Na c1v17 `bd059925e`, C9 × L-084 foi curado e os REDs **07:00→01:00** e **col129 15→16/11** seguiram vermelhos, aguardando a RAMO2-B. O RED **4b** espera a HERANCA. O merge de integração da PAR espera os dois pousos no main e o rearme do B3 por Ronald. `relato_linhas.txt:15265,16088–16089,16099`, anexo `PROXIMO.md:3–10`

- **07:00→01:00.** A retenção da cauda pela c2x exige que o **turno previsto** cruze, além da opção e da flag do motor. As pontas reais por si só não demonstram essa condição. O RED da PAR ainda precisa conferir a classificação dos **300 min** na Gestão de HE. `app/ponto/motor_calculo_v2.py:1909–1922`, `app/escala/servico_jornada.py:104–111`, `app/docs/LEIS.md:115`, anexo `PROXIMO.md:9`
- **col129.** A PAR precisa fechar o par e provar o noturno pela régua vigente, incluindo a prorrogação pós-05h. A triagem registra o corte por duração no grupo 17:30→06:30. O teste de cauda da RAMO2-B, com col1010, prova um caso diferente. `app/docs/RELATO.md:613–615`, `app/docs/CORTES.md:638`, `app/ponto/tests/test_ramo2b_turno_que_cruza.py:264–268,291–302`, anexo `PROXIMO.md:10`

## 5. Perguntas de lei abertas

0. **Abre a c2y.** O dossiê registra zero perguntas de lei para a fatia. A L-111 decide a remoção do órfão. A L-097(b), a pausa declarada de 60 min e a exclusão do Partido já têm decisão. O banco semanal Comercial pela base recortada foi registrado como decidido pela L-097, contestável. `app/docs/RELATO.md:163,188`, `app/docs/LEIS.md:115,137`, `app/docs/PROMPTS.md:3071,3087`, `relato_linhas.txt:14832`
1. **Em fila ESTRUTURA, fora da c2y:** o gatilho de 6 h do art. 71 usa jornada bruta ou líquida? O exemplo registrado tem 370 min brutos, 20 min de pausa e 350 min líquidos, com 40 min de indenização no motor e zero no oráculo. Resposta posterior [nao verificado]. `app/docs/RELATO.md:127`

## PROXIMO.md

Retomar a **c2y pelo Codex**, depois da L097 conforme o aval 0950. Levar `d63a32aec` à base de integração, preservar as mudanças do FERIADO no Partido, eliminar o órfão da L-111 no mesmo commit e incorporar **PAUSA-NA-BORDA-DO-PAR**. Fechar RED-CERTO e revisão do delta antes da inteira e do opus final. `wt_log.txt:1`, `espurias_na_ordem_2911_0950.txt:1`, `par_na_frente_2911_0945.txt:1`, `relato_linhas.txt:14894`, `app/docs/LEIS.md:137`, `app/docs/BACKLOG.md:2161`, `CLAUDE.md:421–431`

## ESTADO do BACKLOG

c2x d63a32aec REPROVADO (L-111). c2y Codex após L097, com PAUSA-NA-BORDA. Faltam RED-CERTO, inteira, opus final, DIFF 11, pouso, reversão, apply, frota e HOM. PAR espera RAMO2-B + HERANÇA. relato_linhas.txt:14894,15265; BACKLOG.md:2159; aval 0950:1.

_9155 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
