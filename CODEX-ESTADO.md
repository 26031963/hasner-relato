# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 14:27** · publicado em **23/12/2026 14:27** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 14:27 · sessao 647e862b7519 · PISTA-PESO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED e mutante | onde: bin/tests/test_pista_admissao.sh:249

**Cura**

- `saiu()` passa a retornar `True` também diante de `ProcessLookupError` (`bin/tests/test_pista_admissao.sh:249`).
- `encerra()` já trata essa exceção (`bin/tests/test_pista_admissao.sh:282`).
- Preservadas as verificações de identidade em `mata()` (258), do comando pai (39) e dos descritores (158, 928). Nenhum outro leitor com a semântica de saída foi encontrado.

**Verificação local**

- RED na base — `caso24`, rc 1 por `ProcessLookupError`.
- Cópia corrigida — `OK caso24`, rc 0.
- Caso de origem — `OK caso18`, rc 0.
- `bash -n` — rc 0.

O `caso24` verifica tanto o dono vivo quanto o ESRCH injetado, sem espera (`bin/tests/test_pista_admissao.sh:1079-1107`). Bateria host completa [nao verificado].

**Mutante**

```diff
--- a/bin/tests/test_pista_admissao.sh
+++ b/bin/tests/test_pista_admissao.sh
@@ -246,6 +246,6 @@
             try:
                 stat = Path(f"/proc/{pid}/stat").read_text().rsplit(")", 1)[1].split()
                 return stat[0] == "Z" or stat[19] != self.dono(id)[2]
-            except (FileNotFoundError, ProcessLookupError):
+            except FileNotFoundError:
                 return True
         ate(saiu, "saida do executor")
```

Mutante executado em memória, morto pelo `caso24` com rc 1 e `ProcessLookupError` (`bin/tests/test_pista_admissao.sh:1094`).

LEI-AKITA: origem=bin/tests/test_pista_admissao.sh:249, testemunha=bin/tests/test_pista_admissao.sh:282, RED=caso24 (1079), quem-mais-le=bin/suite_impacto_host.sh:20, juizes novos=0, padrao=n/a (instrumento).

## 23/12 14:26 · sessao bf18d05849fa · - · - · origem=Ronald (tmux)

### RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER

- **Viva como aviso.** A entrada de 13/12 determina saída simples. Os bloqueios LOST-UPDATE-AUSENCIA e DP-LOTE-SEM-TRAVA pousaram em 14/12 às 23:17. `app/docs/BACKLOG.md:833,2531,2709`
- O veto já consulta `ausencias_sobrepostas` e `linha_que_veta`. A criação informa tipo e período, a edição informa número, tipo e data inicial. Ainda faltam fatos e ações exigidos pelo corte, sobretudo status e documento. `app/ponto/turnos.py:2946`, `app/ponto/precedencia.py:166`, `app/ponto/services/ausencia.py:575,622,819`, `app/docs/CORTES.md:616`, `app/docs/LEIS.md:60`
- O aviso existente recebe `str(e)` nas três portas. Basta completar a apresentação pela autoridade existente. `app/ponto/views.py:2603,2852,3046`
- Sonda proposta: tentativas recusadas, juiz plural por período e `linha_que_veta`, agrupamento por colaborador, dias de interseção e competência. Persistência das tentativas [nao verificado]. Caso col298, #5209/#5210 registrado, frota e minutos [nao medido]. `app/docs/BACKLOG.md:833`
- Uma volta proposta, em `ponto/services/ausencia.py`, `ponto/views.py`, templates e selo. Sem alteração de juiz ou necessidade de `!`. `app/docs/CORTES.md:616`, `CLAUDE.md:193,270`

### O148-EDITAR

- **Viva como complemento O148/O152.** O corte de 20/11 13:30 resolveu a lei da versão com vigência. Falta aval próprio para construção. `app/docs/CORTES.md:753`, `app/docs/PROMPTS.md:2698`, `app/docs/RELATO.md:17059`
- A edição atual grava a definição no lugar, preservando a foto passada na sincronização futura. O modelo não tem versão/vigência e `FolgaDia.calendario_origem` usa `SET_NULL`. `app/escala/folgas.py:799,833`, `app/escala/models.py:1692,1748`
- A lista já mostra quantidade e nomes de colaboradores vinculados. A caixa de vínculo mostra somente nome do calendário. O filtro universal existe em `/escala/tipos/`. `app/escala/views.py:519`, `app/templates/escala/folga_calendarios_lista.html:33`, `app/templates/colaboradores/partials/painel_vinculo.html:204`, `app/templates/escala/tipos_lista.html:71`
- Sonda proposta: `vinculos_com_calendario_no_mes`, `datas_que_o_calendario_manda`, `divergencia_foto_x_calendario`, fotos materializadas e rubricas DiaPago agrupadas por competência. Impacto da versão [nao medido]. A medida de 16/11 de 62 calendários só com grade de 31 dias, 32 em uso e 37 vínculos refere-se à grade vazia. `app/escala/folgas.py:43,59,169`, `app/ponto/models.py:321`, `app/docs/BACKLOG.md:839`
- Duas voltas propostas, versão/arquivamento e UI/filtro. Arquivos de modelos, migração, folgas, views, URLs e templates. A sincronização consome a entrada de célula em ORDEM-CADASTRO-CELULA e a guarda de competência da O121, e mexe em cadastro de escala/vínculo, exigindo `!`. `app/escala/folgas.py:833`, `app/docs/BACKLOG.md:2232`, `CLAUDE.md:193`

### CHAMADO-PRESO-CLASSE-PORTAS-2611

- **Viva como fatia da ESCRITOR-UNICO-DE-CHAMADO.** A classe de órfãs da regeneração tem encaminhamento posterior para saneamento. `app/docs/BACKLOG.md:854,855,2936`, `app/docs/PROMPTS.md:3023`
- Medida de 24/11, Resolver oferecido em 1/6 dos chamados. Três requerem mesa do admin, dois pertencem à classe regeneração, nenhum fecha por script. A medida de 20/12 da classe regeneração corresponde a 54 perguntas, 9 colaboradores e zero em exportada. `app/docs/RELATO.md:16429,16430,16437`, `app/docs/BACKLOG.md:2936`
- Corrigir chama validar e só responde sucesso quando retorna `ok`. Validar relê sob trava e materializa pelo escritor canônico. Resolver simula e registra as batidas ou recusa. Reincidência nominal dos quatro defeitos de 26/11 [nao verificado]. `app/chamados/services/acoes_disputa.py:451`, `app/chamados/services/validacao.py:708,872`, `app/chamados/services/materializacao.py:2171`, `app/ponto/services/veredito_celula.py:494,559`
- Sonda proposta: `resolver_dia_oferecido_nas_datas`, `simular_trabalhou`, `pergunta_viva`, `estado_aplicacao_pergunta`, batidas e rubricas DiaPago por dia e competência. Minutos [nao medido]. `app/colaboradores/services/calendario.py:293`, `app/ponto/services/veredito_celula.py:27,388`, `app/chamados/juizes.py:936`, `app/chamados/services/materializacao.py:983`, `app/ponto/services/fechamento.py:2004`
- A mesa existente resolve os casos de mérito. Residual estrutural demonstrado integra a dona, com atenção à porta compartilhada com FOLGA-TRABALHADA-RESOLVE e à regeneração/guarda da ORDEM-CADASTRO-CELULA e O121. Zero voltas para lista, uma proposta para residual comprovado, nos serviços de contexto, reconciliador, materialização, validação ou Resolver e selos. `app/docs/BACKLOG.md:854,1165,2232`, `app/chamados/services/contexto.py:108`, `app/docs/LEIS.md:65,124,143`, `CLAUDE.md:270`

### FECHO-NAO-PROTESTA-UMA-UNIDADE

- **Encerrada por absorção na DST-L2-JZ1.** C6 e C7 pousaram em 19/11. `app/docs/BACKLOG.md:2454,2516,2517`, `app/docs/RELATO-ARQUIVO.md:44577`, `app/docs/RELATO.md:18232`
- Os dois fechos crus usam o mesmo escritor de rejeição, dentro da transação, como o reconciliador. O vínculo é consultado por origem ou ponteiro, excluindo a justificativa em aprovação. O D4 só contabiliza pendente nascida depois do fecho. `app/ponto/services/cartorio.py:1146,1877`, `app/chamados/reconciliador.py:647`, `app/ponto/services/justificativa.py:501,575,640`
- Medida de 19/11 00:26, 37 pares com ponteiro igual à origem, D4a/D4b zero. Ensaio c3 registrou dinheiro zero. `app/docs/RELATO-ARQUIVO.md:44691,44648`
- Sonda proposta: cartório `julgar_colab` com `apply_=False`, `pendentes_do_vinculo` e contador D4, agregando por competência. Minutos atuais [nao medido]. `app/ponto/services/cartorio.py:1015`, `app/ponto/services/justificativa.py:501,640`
- **FECHAR**, zero voltas ou arquivos novos. Os selos cobrem ponteiro, origem, fecho imediato, adiado e pendente posterior. `app/ponto/tests/test_dst_l2_jz1_rejeita_justificativa.py:149,157,244,299,394`



## 23/12 14:26 · sessao 66b0814b7b4a · - · - · origem=Ronald (tmux)

- **AUSENCIA-EFEITO-PELO-ESTADO — JA FAZ.** Fechada em 17/11, conforme BACKLOG.md:864. Coluna, filtros e contadores obedecem ao veredito do registro, incluindo rejeitada = SEM EFEITO (dia_decidido.py:84,512-540, ponto/views.py:2250-2309,2340, templates/ponto/ausencias.html:161). Zero voltas.
- **LAUDO-COL94-1610 — LISTA AO DP e saldos das classes 8/9.** O laudo de 27/10 refutou conflito de tipo no caso nominal e encontrou quatro perguntas divergentes na frota de 592. A guarda continua lendo tipo gravado (materializacao.py:96-128), assim como a regularização (regularizacao.py:45-63). O escritor usa a porta `anotar`, ainda capaz de alterar timestamp (regularizacao_ext.py:145-169, registro_batida.py:304-305). Medição histórica e encaminhamentos em RELATO-ARQUIVO.md:49730-49740, CORTES.md:576 e BACKLOG.md:824. O admin tem porta de retratação (ponto/views.py:3510). Impacto atual [nao medido].
- **FOLHA-ENTRA-COM-DISPUTA-ABERTA — FATIA DE O121.** Viva, aguardando aval de construção (BACKLOG.md:905, CORTES.md:727-728). O export ainda julga retenção pela célula (folha/export.py:1098-1104,1429-1488), enquanto o corte exige pergunta viva com ação de pessoa, respeitada L-033. Medição de 17/11 registrou 49 pessoas na comp11 pelo critério anterior e 70 pelo critério intermediário (RELATO-ARQUIVO.md:45227,45242). Dias e minutos pelo corte final [nao medido]. Teto proposto de duas voltas, condicionado ao aval.
- **SILENCIO-VENCIDO-VOLTA — FATIA DE QUARENTENA-DO-COLAB.** Interrompida, com pouso conjunto previsto em BACKLOG.md:928-929. Juiz da fila inclui vencidos, lista os esconde (painel.py:158-190, verbos.py:45-51, janela_colab.py:69-72). Em 28/10, 12 chamados vencidos, oito de isentos, e divergência de 22 no contador (RELATO-ARQUIVO.md:49276-49278, BACKLOG.md:928). Colabs, dias e minutos atuais [nao medido]. Uma volta proposta junto à dona, após remedição. [nao verificado]

## 23/12 14:26 · sessao 2a795558d537 · - · - · origem=Ronald (tmux)

- **ATA-DEFASADA-COMP09 — não, FECHAR.** Refutada em 01/11, substituída pelo diagnóstico COBPARC-ATA-DEFASADA-09, que encontrou o defeito PAR-NAO-ADJACENTE. Em 23/12, este encerrou sem pouso, com 6 colabs/7 dias/0 minutos em aberta e um dia exportado cujo gravado correto é 660 minutos. O caso segue à lista DP e à V3-BATERIA. BACKLOG.md:932,936,1378,1779; RELATO-ARQUIVO.md:55024,55043-55044,47282-47284. Sonda mínima: `recalcular_fechamento_mes(somente_leitura=True, lavrar_dias_pagos=False, calcular_devido=True)` e `InsumosDoDono.dono` por competência/dia, comparando gravado e devido. `fechamento.py:654-682`, `e6_oraculo.py:195-212`. Zero voltas de construção. L-099/L-113/L-124, LEIS.md:124,147,160-161. [nao verificado]

- **RECONCILIAR-SEM-GATILHO — sim, FATIA do dono do gatilho, a identificar pela medida.** Em 27/11, registro de 112 chamados. Na mesma data, a sonda dos três vigias pela função real encontrou zero na empresa 2, comp11, e não identificou o universo original dos 112. Colabs/dias/minutos restantes [nao medido]. BACKLOG.md:943; PROMPTS.md:3165; RELATO-ARQUIVO.md:56771,56824. Existe juiz de reconciliação acionado por batida, filho morto e consumidor do outbox. `ponto/signals.py:245-255`, `chamados/signals.py:383-403`, `chamados/reconciliador.py:1848-1930`. Sonda mínima reaproveita `reconciliar_chamados.py:46-102` e `ChamadoColaborador.reconciliaria` (`models.py:712-716`), por classe, dia de fato e competência, juntando valores lavrados. Uma volta de leitura, teto da construção após medida. Lei de evento/vigia existente, PROMPTS.md:1875. Dependência da ORDEM-CADASTRO-CELULA se a causa for cobrança/competência paga [nao verificado].

- **REJULGAR-61-COBPARC — sim, ESPERA !.** Corte de 08/11 reservou obra própria, 55 atas entregues e 6 trancadas, e autorização nominal pendente. BACKLOG.md:947; PROMPTS.md:1984; RELATO.md:17585-17590. Colabs e minutos [nao medido]. Juiz atual `ausencia_explica_o_dia_inteiro` em `ponto/turnos.py:2807-2828`, leitor `chamados/services/materializacao.py:77-87`, impressão e pulo `cartorio.py:1657-1694`. Sonda de leitura das atas sem carimbo, resultado do juiz real, diferenças em minutos, K6 `folha/export.py:670`/K4 `fechamento.py:1857`. Uma volta para lista DP. Eventual retificação nominal pela porta `regen_exportada.py:186-203`, após autorização. O121 e ORDEM-CADASTRO-CELULA afetam as entradas de entrega/cobrança. L-124/L-113, LEIS.md:147,160-161.

- **CXR-BECO-SEM-BATIDA-FORA-DA-LAVRA — não, FECHAR.** Encerrada sem obra em 13/12 23:02, após medir 11 pessoas/96 dias de dezembro às 22:57. Lavrar ESTRUTURA mudaria rótulo e contagem, sem ação nova demonstrada. Minutos [nao medido], dinheiro exportado [nao verificado]. BACKLOG.md:954; RELATO.md:10041-10050. O universo da lavra depende de batida (`cxr_na_lista.py:68-77`), a cobertura faltante retorna None (`:165-181`), o leitor sem motor conserva a ausência de resposta (`e6_oraculo.py:195-212`), e a lista a consome (`cadastro_realidade.py:206-241`). Sonda mínima: cruzar dias do `vigia_fio.censo_alcance` (`:524`) com cobertura lavrada e `InsumosDoDono.dono` fora do request, estratificar por competência e confrontar DiaPago/ata. Zero voltas de construção; caso comprovado novo passaria à entrada da dona CXR-TELA-LE-O-MOTOR, já pousada (BACKLOG.md:944). L-040/L-099, LEIS.md:90,124.

## 23/12 14:26 · sessao cfb3ad03ad8a · ORDEM-CADASTRO-CELULA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar suite e mutantes, opus verificar diff | onde: app/chamados/tests/test_e4_backfill.py:214

**D-1 — Patch aplicado integralmente.** Os três hashes resultantes coincidem com `x_1`. [nao verificado]

| Arquivo:linha | Hash |
|---|---|
| app/chamados/tests/test_e4_backfill.py:214 | `bf64ab2fc` |
| app/ponto/tests/test_feriado_guarda_c11n.py:221 | `424872ca0` |
| bin/sombra_regras_pessoais.py:107 | `83d4a8575` |

**D-2 — Provas preservadas.**

- K6 consultado antes do primeiro `update_tipo` e entrega bloqueando a atualização. `app/ponto/tests/test_feriado_guarda_c11n.py:229-239`.
- Entrega externa visível somente após gravar e reler a reversão. Preservadas as verificações de ausência de escrita, estado final, hash e conteúdo. `app/chamados/tests/test_e4_backfill.py:221-270`.

**D-2b — Inventário pessoal.** Somente os dois motivos casam com `PADRAO_PESSOAL`. `marcado_por_id` e `desfeito_por_id` identificam indiretamente os usuários responsáveis pelos atos de auditoria. Os demais campos são identificadores, datas e estado da competência. `app/folha/migrations/0014_competenciapagaforadosistema.py:61-83`, `bin/sombra_regras_pessoais.py:163-166`.

**D-3 — Outros dublês.** Nenhum outro identificado com assinatura incompatível no caminho do marco. Há assinaturas restritas em consumidores que consultam K6 diretamente, como:

- `app/folha/tests/test_he_retem_so_o_colab.py:437` → `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:45`.
- `app/folha/tests/test_porta_sem_beco.py:363` → `app/ponto/services/he_pendente_lavrado.py:344`.
- `app/chamados/tests/test_e1_v5_portas_backfill.py:279` → `app/chamados/management/commands/backfill_decisoes_pergunta.py:505`.

Cobertura dinâmica dos demais caminhos [nao verificado].

**RED e mutantes.**

- Retirar `exportacoes` das assinaturas e repasses reproduz os dois `TypeError` de `x_2`. `app/folha/services/competencia_paga.py:58`.
- Antecipar a atualização do tipo à consulta K6 deve derrubar a asserção de ordem. `app/ponto/tests/test_feriado_guarda_c11n.py:231`.
- O mutante existente `ato_ignora_entrega` substitui a consulta da guarda por `False`. `app/chamados/tests/e4b_c4_verificar.py:34-37`.
- Retirar a entrada do inventário reproduz o RC 1 de `x_3`. O anexo registra RC 0 após a inclusão. `bin/sombra_regras_pessoais.py:107`.

Suíte e execução dos mutantes nesta cópia [nao verificado], conforme proibição expressa. [nao verificado]

## 23/12 14:26 · sessao a03a116c307f · - · - · origem=Ronald (tmux)

- A justificativa aprovada dispensa a cobrança de marcos em dia de trabalho, preservando o `tipo_dia`. A ata grava a dispensa e o leitor transporta o fato. `app/escala/utils.py:1317-1324,1386-1391`, `app/ponto/services/cartorio.py:881-894`, `app/escala/services/leitor_celula.py:134-145,577-578`.
- O fechamento chama `por_dia_da_grade`, que só abona dias classificados como ausência abonada. Assim, uma justificativa sem ausência coexistente produz abono zero nos três casos de realizado. Uma ausência abonada coexistente paga `previsto - min(realizado, previsto)`. `app/ponto/services/dia_pago.py:386-421`, `app/ponto/services/fechamento.py:1304-1305,1338-1342`.
- A sonda pode aproveitar `aut.celulas` de `autoridade_do_periodo` e chamar `grade_da_celula(col, ini, fim, celulas={d: c for (_, d), c in aut.celulas.items()})`. A grade fornece realizado bruto, inclusive turnos anteriores do mesmo dia. Não fornecer `aut.escalas` ao leitor porque a lista é janelada e o contrato exige lista completa. `app/ponto/services/espelho.py:1108-1117,1151-1158,1262-1264`, `app/escala/services/leitor_celula.py:494-508,541-559`, `app/ponto/turnos.py:690-754`.
- O desconto por falta vem de `folha.export.minutos_de_falta_por_dia`. Atraso vem de `credito_parcial.atraso_por_dia` com `abater_no_proprio_dia` aplicado ao próprio dia. Saída antecipada é a soma dos períodos normais do dia, mediante `resultado.dia_da_jornada`. `app/ponto/services/fechamento.py:1181-1183,1279-1288`, `app/ponto/services/dia_pago.py:184-197,280-310`.
- O espelho inicialmente usa abono do motor e parcial, depois recebe os totais da folha ou lavratura. `app/ponto/services/espelho.py:1353-1359,1372-1379`, `app/relatorios/cartao_pela_celula.py:354-386,111,179`.
- `competencia_entregue(empresa_id, mes, ano)` decide se há TXT vigente. O abono integra o mensal e a prontidão, enquanto o TXT emite desconto de atraso e saída antecipada em 8069 e falta decidida em 8792. Diferença efetivamente entregue depende do gravado e dos eventos publicados. `app/folha/export.py:670-708,400-416,845-857,1254-1258`.
- A saída existente para exportada é `pauta_pago_x_devido_exportada`, com lista fechada, gravado versus devido e hash preservado. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:1-32`.

## 23/12 14:26 · sessao 3b6e7e5088a8 · - · - · origem=Ronald (tmux)

- **Origem:** a justificativa aprovada dispensa os marcos e marca `justificado=True`, conservando `tipo_dia='trabalho'`. O cartório carimba as dispensas e o leitor transporta a informação. `app/escala/utils.py:1317`, `app/escala/utils.py:1386`, `app/ponto/services/cartorio.py:883`, `app/escala/services/leitor_celula.py:575`.
- **Pagamento atual:** `por_dia_da_grade` abona somente dias classificados como ausência com efeito ABONA ou ata legada. Dia de trabalho justificado recebe zero abono, mesmo com realizado zero ou inferior ao previsto. `app/ponto/services/dia_pago.py:386`.
- **Motor:** em dia previsto justificado, sem período normal trabalhado, contabiliza o previsto inteiro em `horas_abono`. Com qualquer período normal, contabiliza zero abono. A justificativa exclui o dia da lista de faltas injustificadas usada para DSR. `app/ponto/motor_calculo_v2.py:3023`.
- **Descontos:** o teto zera pontualidade para ausência de dia inteiro, enquanto a justificativa isolada recebe os tetos ordinários. `app/ponto/motor_calculo_v2.py:1244`. O fechamento calcula falta decidida pela função `minutos_de_falta_por_dia` e atraso abatido pelo crédito parcial do próprio dia. `app/ponto/services/fechamento.py:1181`, `app/ponto/services/fechamento.py:1279`.
- **Espelho:** inicialmente utiliza o resultado do motor. O resumo da competência recebe os totais do fechamento lido ou do DiaPago, quando disponíveis. `app/ponto/services/espelho.py:1353`, `app/ponto/services/espelho.py:1372`, `app/relatorios/cartao_pela_celula.py:111`, `app/relatorios/cartao_pela_celula.py:179`, `app/relatorios/cartao_pela_celula.py:353`.
- **Sonda:** uma chamada de `autoridade_do_periodo` por colaborador/competência, passando seu mapa de células convertido para chaves `date` a `grade_da_celula`, seguida de `por_dia_da_grade`. Utilize `minutos_realizados` da grade sem o cap dos mapas. O juiz soma todos os turnos do dia e declara zero quando nenhum turno é encontrado. `app/ponto/services/espelho.py:1262`, `app/escala/services/leitor_celula.py:494`, `app/ponto/services/dia_pago.py:409`, `app/ponto/turnos.py:702`, `app/ponto/turnos.py:754`, `app/escala/utils.py:2246`.
- **DSR:** ler `resultado.semanas_dsr_perdido` e contar separadamente as segundas-feiras únicas das datas justificadas presentes em `resultado.datas_falta`. O total real soma os resultados por fatia. `app/ponto/services/fechamento.py:120`, `app/ponto/services/fechamento.py:437`, `app/ponto/motor_calculo_v2.py:3028`.
- **Entrega:** `competencia_entregue(empresa_id, mes, ano)` é o juiz. O TXT não emite rubrica de abono, mas emite atraso e antecipada unidos na rubrica 8069. Divergência de abono em competência entregue não prova erro monetário no TXT. `app/folha/export.py:670`, `app/folha/export.py:453`. Valores efetivamente entregues [nao verificado].

## 23/12 14:26 · sessao e2598eca329d · O121 · verificador · origem=Code

RESUMO: verde | proximo: despachar a volta extra unica dos 4 pontos; se cair, encerrar a fatia | onde: CLAUDE.md:214 [nao verificado]

## 1. Compatibilidade do aval com a lei viva

**Verde.** A autorização expressa do Ronald resolve a restrição de apetite apontada pelo LAÇO. [nao verificado]

- Regra vigente — “Estourado o teto, decide so entre reduzir ao que cabe no teto ou encerrar”. `CLAUDE.md:280`.
- Autoridade para a exceção — “`corte Ronald` (decisao do proprio Ronald) ou `!` dele, que valem como ordem nos seus limites”. `CLAUDE.md:214`.
- Resposta literal — “opcao (a), mais uma volta so dos 4 pontos; se cair, encerra”. `x_1_aval.txt:1`, resposta ao `PAREI !` de `x_2_pergunta.txt:1`.
- Precedente — “e excecao ao teto de 2 voltas de verificador so para esta volta”. `app/docs/CORTES.md:1241`.

Continuam exigíveis os demais portões, inclusive suite inteira e opus final. A terceira volta Codex também exige o escalonamento ao opus previsto no rito. `CLAUDE.md:175-178`, `.claude/skills/cura-e-selos/SKILL.md:50-52`.

## 2. Correspondência entre pergunta e brief

**Verde.** Os quatro pontos correspondem ao escopo autorizado. [nao verificado]

| Ponto da pergunta | Trecho literal do brief | Conferência |
|---|---|---|
| Derivação de dia | “a contagem fica em 45” | D-1 e D-2. Catraca preservada. `x_3_brief.md:17-18`, `app/core/tests/test_medida_turno_do_par.py:140` |
| Vigência do vínculo | “Nada de comparar data_inicio e data_fim em ponto/turnos.py” | D-3. Autoridade existente preservada. `x_3_brief.md:19`, `app/escala/alimentacao.py:213-236` |
| Asserção desatualizada | “E a unica assercao existente que muda” | D-4. Escopo correspondente. `x_3_brief.md:20`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:117` |
| Leitura antecipada das folgas | “Falha nessa leitura responde igual com e sem a carga” | D-5. Responde diretamente ao bloqueio anterior. `x_3_brief.md:21`, `x_5_verificador.md:5` |

Os RED, mutantes e limites de consulta são provas dos próprios quatro pontos. D-6 exclui expressamente os demais achados. `x_3_brief.md:22-29`, `CLAUDE.md:24-25`, `CLAUDE.md:177-178`.

## 3. Caminho sugerido na D-1

**Verde.** Consumir o envelope calculado pelo carregador existente constitui alimentação do mesmo juiz. [nao verificado]

O trecho que decide está em `app/ponto/turnos.py:3201-3214`:

```python
dias_civis = {b.pk: data_local(b.timestamp) for b in batidas}
```

O próprio carregador calcula os extremos e forma:

```python
envelope = (frozenset(cids), carga_ini, carga_fim)
```

A resposta sobre o dia continua sendo produzida por `_dia_das_batidas_puro`, depois do julgamento dos turnos. `app/ponto/turnos.py:3238-3240`.

D-1 permite reutilizar os limites já calculados, respeitando a L-002 e a proibição de juiz novo. `app/docs/LEIS.md:60`, `CLAUDE.md:74-76`, `x_3_brief.md:17,37`.

## Fila

- **Precisão do envelope.** As células usam `carga_fim`, enquanto os vínculos candidatos usam `fim_carga`, acrescidos das geradoras. D-2 exige preservar essa distinção. `app/ponto/turnos.py:3212-3216,3229-3231`.
- **Precisão da D-5.** A consulta histórica é dispensada quando `vinculos` está vazio. A foto do vínculo ativo e as geradoras declaradas pelas células também integram o comportamento anterior. `app/ponto/precedencia.py:380-397`, `app/colaboradores/services/calendario.py:531,730-743`.
- **Referências trocadas.** O quarto bloqueio e as duas filas vêm de x_5. O placar dos nove vermelhos vem de x_2. `x_5_verificador.md:5,11`, `x_2_pergunta.txt:1`, `x_3_brief.md:10,22,28`.

## [nao verificado]

A cópia disponível apresenta a assinatura de `CargaDaJanela` sem `historico_ensaio` e outra função na linha 3400. A implementação descrita nos anexos corresponde a outra revisão. `app/ponto/turnos.py:3318,3400`.

Viabilidade do alargamento único, RED, mutantes, suite, Ruff, quantidade de consultas e ganho de desempenho na frota [nao verificado]. A medida do caso de origem permanece portão até o pouso. `CLAUDE.md:46-49`. [nao verificado]

## 23/12 14:25 · sessao 0a099b44a606 · - · - · origem=Ronald (tmux)

- Regra vigente: `app/docs/CORTES.md:693`, `app/docs/LEIS.md:442`, `app/docs/PROMPTS.md:2302`, `app/docs/BACKLOG.md:791`. Em `PROMPTS.md:2312`, Ronald reafirma `max(0, previsto - trabalhado)` e mantém a porta de HE existente. Os registros posteriores tratam de desenho e medição, sem mudança dessa regra (`PROMPTS.md:2315,2400`, `BACKLOG.md:2570`).
- Limiar: dez colaboradores ou dinheiro errado exportado. Abaixo desse limite, cadastro ou lista DP. Proposta de teto expressa e dependências obrigatórias na entrada da obra (`CLAUDE.md:250–289`).
- Caso HJ-093 registrado em `BACKLOG.md:816`, com 24 dias de 22 colaboradores em outubro/empresa 2. Exportação [nao verificado].
- Motor exige novo `!`. `BACKLOG.md:3508` informa que o aval anterior foi gasto em `86c1d70ef`. Regra de pouso exige DIFF e exportada intacta (`CORTES.md:693`, `BACKLOG.md:2570`).
- O121 altera portas administrativas e preserva o juiz de exportação para relatórios e atos em lote (`CORTES.md:996–1010`). Juiz real `app/folha/export.py:670–708`.
- K1 reduzida à cobrança e marco (`LEIS.md:647`, `BACKLOG.md:2232`). Folga trabalhada muda a entrada do dia pela decisão administrativa (`BACKLOG.md:1165`). A Pirâmide rege composição e migração dos juízes (`CORTES.md:928,970`). A bateria V3 recebe casos pela regra (`BACKLOG.md:1779`, `CORTES.md:555`).
- A saída existente para entregue é Pauta DP com pago e devido, por lista fechada, com comando dry por padrão (`app/pautas/management/commands/pauta_pago_x_devido_exportada.py:5–32`). O «pago» desse comando é o gravado atual, conforme `:53–57`. Pagamento histórico efetivo [nao verificado].

## 23/12 13:52 · sessao 76736621e5fe · ENTRADA-LOTE-2312 · leitura · origem=Code

RESUMO: achado | proximo: JUSTIFICATIVA-PAGA-O-PERIODO — retomar pela sonda da HJ-093, medindo abono, falta e DSR | onde: app/docs/BACKLOG.md:816

## Regra de entrada

Apliquei os cinco critérios de abertura, incluindo o mínimo de 10 colaboradores, a possibilidade de resolver pela porta existente, a absorção pela obra dona do juiz e o teto de voltas. `CLAUDE.md:255-283`. [nao verificado]

Para todas as sondas propostas:

- Competência pela autoridade `janela_atual` ou `janela_fechamento`. `app/ponto/janelas.py:66-75`.
- Dinheiro pela função `recalcular_fechamento_mes`, com `somente_leitura=True`, `retornar_objeto=True`, `calcular_devido=True` e `lavrar_dias_pagos=False`. `app/ponto/services/fechamento.py:654-679,755`.
- Estratificação pelo atributo da causa, conferida na competência anterior. `CLAUDE.md:264-269`.

Os números históricos abaixo são os registrados nos documentos da cópia. Atualização em produção e identidade Git da cópia [nao verificado].

## 1. DESLIGAR-LIQUIDA-TUDO

**(0) Estado:** absorvida pela DESLIGADO-PORTA-DO-CHAMADO, inicialmente item (d) da O50. A fatia de origem pousou em 18/12, `b4ba47a7c`. A porta de reversão do passivo foi arquivada. `app/docs/BACKLOG.md:748,1524,2074,2385`, `app/docs/RELATO.md:14881`.

**(1) Já faz?** Sim, quanto à liquidação na origem. `executar_desligamento` chama `_efetivar`, percorre o universo de liquidação, encerra perguntas pela via própria e fecha disputas e chamados. O cron usa a mesma porta. O antigo requisito de criar especificamente `desligamento_revisao` não teve entrega confirmada. `app/colaboradores/services/desligamento.py:137-185,225-269`, `app/chamados/models.py:3744-3753`, `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:32-45`.

**(2) Medida:**

- 13/11: 39 respostas sem veredito em sete disputas e 396 chamados no levantamento inicial. `app/docs/RELATO-ARQUIVO.md:46371`.
- 18/12: saldo de 48 chamados de 10 desligados. `app/docs/PROMPTS.md:3994`.
- Dias e minutos por competência [nao medido].

Sonda mínima: `reparar_passivo_desligamento` em DRY, usando `classificar_vivos_desligados` e `universo_da_liquidacao`. Agrupar perguntas e chamados por colaborador, dia do fato e competência, consultando a conta correspondente. `app/chamados/management/commands/reparar_passivo_desligamento.py:24-59`.

**(3) Saída existente:** lista administrativa do passivo. O comando recusa `--apply`. `app/chamados/management/commands/reparar_passivo_desligamento.py:25-26`.

**(4) Dependência:** eventual alteração do encerramento dos vínculos ou da cobrança cruza ORDEM-CADASTRO-CELULA. A liquidação das perguntas já tem dona própria. `app/docs/BACKLOG.md:2232,2385`.

**(5) Apetite:** zero voltas independentes. Eventual retomada do passivo exige caso real e reversão. Tocaria `reparar_passivo_desligamento.py`, a porta de desligamento e seus testes. Alteração de escala, vínculo ou gravado exportado exige `!`. `app/docs/BACKLOG.md:2074`, `CLAUDE.md:193-196`.

## 2. HJ-091-REJEITADA-SOBREVIVE-A-JANELA

**(0) Estado:** decidida em 13/12, às 23:42, pela saída de aviso ao DP. Entrega do aviso específico [nao verificado]. `app/docs/BACKLOG.md:750`.

**(1) Já faz?** Parcialmente. O espelhamento preserva a rejeitada enquanto ela existe. A retirada do dia da janela pode apagar a ausência pela FK, inclusive rejeitada. O retorno do dia pode criar uma nova ausência aprovada. `app/ponto/services/ausencia.py:1615-1662,1711-1728`.

**(2) Medida:** 18 colaboradores candidatos e zero sequências provadas em 13/12. Dias e minutos [nao medido]. `app/docs/BACKLOG.md:750`.

Sonda mínima: cruzar a trilha de alterações do agendamento com a rejeição do DP, procurando a sequência rejeitada → retirada → retorno. Consultar `efeitos_da_ausencia` e a conta da competência para os casos encontrados. `app/ferias/views.py:544-550`, `app/ponto/services/ausencia.py:1732-1743`, `app/ponto/services/efeito_ausencia.py:28-65`.

**(3) Saída existente:** aviso na edição administrativa de férias, que já possui canal de avisos, e lista de vetos ao DP. `app/ferias/views.py:525-530,560-565`, `app/ponto/services/ausencia.py:1666-1696`.

**(4) Dependência:** o aviso é independente. Uma eventual cura da persistência da rejeição altera a entrada de ausência que repercute na célula, exigindo conferência com ORDEM-CADASTRO-CELULA. `app/docs/BACKLOG.md:2232`.

**Lei falta:** a rejeição deve sobreviver à retirada e posterior reinclusão do dia? O corte HJ-091-REJEITADA-GANHA-A-ORIGEM preserva o status no vínculo de uma rejeitada existente. L-007 disciplina escritor e trilha. Nenhum desses textos decide a sobrevivência depois da exclusão. `app/docs/PROMPTS.md:2281`, `app/docs/LEIS.md:65,140`, `app/docs/BACKLOG.md:750`.

**(5) Apetite:** zero voltas de obra. Se o aviso estiver faltando, proposta de uma volta em `ferias/views.py` e teste da edição. Sem necessidade de motor, escala, vínculo ou exportada para entregar o aviso. `CLAUDE.md:270-283`.

## 3. PARIDADE-ABSOLVIDAS-168

**(0) Estado:** absorvida pela BUG-PAR. A obra dona foi encerrada e a BUG-PAR-VOLTA-AGORA pousou em 16/11, merge `41f5648af`. `app/docs/BACKLOG.md:752,2683,2807`.

**(1) Já faz?** A porta e o universo congelado existem. O predicado lê a via, o carimbo anterior a 18/10 e a lâmpada do marco. O contador distingue pendência administrativa, entregue, sem dia e resolvida. Aplicação efetiva das 103 [nao verificado]. `app/chamados/services/materializacao.py:279-308,326-356`, `app/chamados/services/validacao.py:343-405`.

**(2) Medida:** em 13/11, 168 respostas de 70 colaboradores, competências 07–11. Das 168, 65 acesas e 103 destinadas ao tratamento da BUG-PAR, sendo 87 apagadas e 16 indecidíveis. `app/docs/BACKLOG.md:752`, `app/docs/RELATO-ARQUIVO.md:46340-46342`. Dias distintos e minutos [nao medido].

Sonda mínima: `bug_par_103` em DRY, contador real e `competencia_do_fato`, agrupando colaboradores, dias e respostas pelo destino. Consultar a lâmpada e a conta real do espelho para quantificar minutos. `app/chamados/management/commands/bug_par_103.py:37-95`, `app/chamados/services/materializacao.py:872-885`.

**(3) Saída existente:** lista ao DP para o saldo. O corte posterior mantém as listas 163/75/84 sem plantio. `app/docs/CORTES.md:1003`.

**(4) Dependência:** competência entregue e competência paga cruzam O121 e ORDEM-CADASTRO-CELULA. O corte das listas continua delimitando a ação. `app/docs/CORTES.md:1003`, `app/docs/PROMPTS.md:4297`.

**(5) Apetite:** zero voltas. Os arquivos da porta já existem em `chamados/services/materializacao.py`, `validacao.py` e `management/commands/bug_par_103.py`. Qualquer intervenção no gravado exportado exige `!` específico. `app/docs/PROMPTS.md:2242`, `CLAUDE.md:193-196`.

## 4. RAIOX-DIAS-DERIVA

**(0) Estado:** feita em 13/12, às 04:02, merge `00d5b2e31`. As sobras pertencem à RAIOX-DIAS-DERIVA-FILA. `app/docs/BACKLOG.md:753-754`.

**(1) Já faz?** Sim. Preview, matriz e PDF passaram a consumir os dias publicados pelo juiz e a mesma função de contagem. `app/folha/views.py:339-362,435-444,608-661`, `app/folha/fora_da_folha.py:119-188`, `app/folha/retidos_pdf.py:94`.

**(2) Medida:** em 13/12, 148 colaboradores tinham contagem divergente no preview/PDF e 146 colaboradores, com 620 dias divergentes, na matriz. `app/docs/RELATO.md:9112`. Minutos [nao medido].

Sonda mínima: chamar `dias_que_seguram` e `quantidade_dias_retidos` por empresa e competência, confrontando datas e contagens das três testemunhas e consultando a conta dos dias divergentes. `app/folha/fora_da_folha.py:129-188`.

**(3) Saída existente:** JA FAZ. As pequenas sobras documentais estão na lista de ajustes. `app/docs/BACKLOG.md:754`.

**(4) Dependência:** apenas o saldo de relógio e leitura repetida cruza RC1-6 e o juiz do export. Em 20/12, 154 pessoas poderiam mudar de porta numa virada de dia durante a exportação. `app/docs/RELATO.md:3390`.

**(5) Apetite:** zero voltas da obra original. O saldo toca `folha/export.py`, `views.py`, `fora_da_folha.py` e testes da RC1-6. Sem necessidade de alterar motor, escala, vínculo ou gravado exportado. `app/docs/BACKLOG.md:754`.

## 5. SITUACAO-LEITOR-CRU

**(0) Estado:** pousada em 03/12, às 19:55, merge `c06ed46c7`. Confirmada na varredura de 12/12. `app/docs/BACKLOG.md:755`, `app/docs/RELATO.md:10641,11086`.

**(1) Já faz?** Sim, no escopo entregue. `esta_desligado` possui forma individual e em lote, consumida pelo fio, refresh, login, barreira de batida e retentor da folha. `app/colaboradores/services/desligamento.py:27-53`, `app/inteligencia/resumo.py:62`, `app/api/views.py:121,408-419`, `app/api/views_core.py:175,392-403`, `app/folha/export.py:1382`.

Resta um filtro por situação ativa na trava de âncora do export. Substituí-lo pelo predicado de desligado mudaria potencialmente seu universo. `app/folha/export.py:928-934`.

**(2) Medida:** em 03/12, universo de 974 colaboradores, com 544 ativos, 11 afastados, 419 desligados e zero fora dos estados autorizados. `app/docs/RELATO.md:12762`. Atingidos por competência, dias e minutos [nao medido].

Sonda mínima: comparar o juiz individual, em lote e os consumidores, incluindo a classe 12x36 sem âncora. Para divergências, consultar os dias retidos e a conta real. `app/colaboradores/services/desligamento.py:27-53`, `app/folha/export.py:928-934`.

**(3) Saída existente:** JA FAZ para a migração entregue. `app/docs/BACKLOG.md:755`.

**(4) Dependência:** eventual saldo do filtro de âncora deve entrar no censo da PIRAMIDE ou na dona da entrada de cadastro, conforme a pergunta comprovada. `app/docs/BACKLOG.md:2232,2421`, `app/docs/CORTES.md:970`.

**(5) Apetite:** zero voltas da linha pousada. Alterar a semântica restante exige medida e definição do escopo. `CLAUDE.md:263-283`.

## 6. PAR-CONFIRMADO-PELO-SUPERVISOR

**(0) Estado:** substituída integralmente por PAR-PELO-TURNO em 23/11. A substituta encerrou sem pouso em 17/12. O saldo de MOTOR-LE-O-TURNO foi transferido à DIA-DA-BATIDA-JUIZ-UNICO. `app/docs/BACKLOG.md:761,2195,2574`, `app/docs/CORTES.md:804,907`.

**(1) Já faz?** O mecanismo de confirmação proposto não está implementado. `parear_turnos` continua sem o parâmetro `pares_confirmados` e separa pares pelo teto. A lei posterior determina o tratamento do teto por aviso, respeitando o limite de 26h. `app/ponto/turnos.py:190-220,1177,1431-1465`, `app/docs/CORTES.md:813`.

**(2) Medida:** o corte posterior registra dois colaboradores e 2.404 minutos nos casos de HJ026 das competências 11/12. A repartição por competência e o delta monetário [nao medido]. `app/docs/CORTES.md:810,813`.

Sonda mínima: `teto_na_lista.medir`, retornando colaborador, data, vão, teto e dono. Confrontar os minutos com a apuração real por rubrica. O vão do par isoladamente não quantifica perda de pagamento. `app/ponto/services/teto_na_lista.py:39-109`.

**(3) Saída existente:** lista ao DP e caso na bateria V3, conforme a regra do dia e do turno. `app/docs/CORTES.md:813,907`, `app/docs/LEIS.md:138`.

**(4) Dependência:** DIA-DA-BATIDA-JUIZ-UNICO, FOLGA-TRABALHADA-RESOLVE e bateria V3 são os encaixes pertinentes ao saldo. `app/docs/BACKLOG.md:1165,1779,1943`.

**(5) Apetite:** zero voltas da proposta substituída. O saldo segue o teto da dona. Os arquivos relevantes são `turnos.py`, `espelho.py`, `fechamento.py` e `teto_na_lista.py`. Qualquer alteração no motor exige `!`. `app/docs/CORTES.md:907,1198`, `CLAUDE.md:193-196`.

## 7. RC1-2-VENCENDO-EXCLUI-VENCIDO

**(0) Estado:** não abriu em 12/12, às 21:25. `app/docs/BACKLOG.md:777`, `app/docs/RELATO.md:9228`.

**(1) Já faz?** O juiz `vencendo` exclui vencidos corretamente. O serviço `periodos_vencendo` e a lista da tela ainda possuem filtro divergente, baseado no limite superior e no estado salvo. `app/ferias/models.py:94-105,255-261`, `app/ferias/services.py:256-270`, `app/ferias/views.py:64-67`.

A lei escrita exige a exclusão de vencidos. `app/docs/CORTES.md:654`.

**(2) Medida:** zero vencidos entre 28 períodos listados, três empresas, em 12/12. `app/docs/BACKLOG.md:777`, `app/docs/RELATO.md:9228`. Dias e minutos [nao medido].

Sonda mínima: comparar `periodos_vencendo` com `vencendo` e `status_de_periodo` em todo o universo, agrupando as divergências por colaborador e competência do dia limite. `app/ferias/services.py:256-270`, `app/ferias/models.py:94-105,255-261`.

**(3) Saída existente:** acompanhamento pela lista de férias. A medida registrada fecha a entrada como obra. `app/docs/BACKLOG.md:777`.

**(4) Dependência:** eventual migração da pergunta pode integrar a PIRAMIDE mediante comprovação no censo. `app/docs/CORTES.md:970`.

**(5) Apetite:** zero voltas agora. Se reabrir pela medida, proposta de uma volta em `ferias/services.py`, `views.py` e teste próprio. Sem necessidade de motor, exportada, escala ou vínculo. `CLAUDE.md:268-283`.

## 8. RC1-3-FRACAO-14

**(0) Estado:** baixa em 12/12, às 21:32. `app/docs/BACKLOG.md:778`, `app/docs/RELATO.md:9223`.

**(1) Já faz?** Sim. No escopo autorizado, o texto informa até três frações, sendo uma de pelo menos 14 dias, e corresponde ao juiz. O piso de cinco dias pertence à FRAC5-MINIMO-5. `app/templates/ferias/agendar.html:10`, `app/ferias/models.py:264-273`, `app/ferias/test_frac5_texto_agendar.py:35-54`, `app/docs/CORTES.md:655,663`.

**(2) Medida:** em 14/11, cinco agendados e zero com fração inferior a cinco dias. `app/docs/CORTES.md:663`. Histórico, dias e minutos por competência [nao medido].

Sonda mínima: agrupar agendamentos por período aquisitivo, chamar `violacoes_de_fracionamento` e distribuir os dias das frações pelas competências. `app/ferias/models.py:264-273`.

**(3) Saída existente:** aviso já presente na tela de agendamento. `app/templates/ferias/agendar.html:10`.

**(4) Dependência:** o saldo de cinco dias está registrado na FRAC5, fora do escopo já entregue. `app/docs/BACKLOG.md:778,806`.

**(5) Apetite:** zero voltas e zero arquivos a alterar para esta linha. `app/docs/RELATO.md:9223`.

## 9. RC1-6-EXPORT-FILTRO-NO-JUIZ

**(0) Estado:** saldo vivo. A PAR deixou de travar em 17/12. Em 20/12, a RC1-6 recebeu a sobra de relógio e leitura repetida do Raio-X. `app/docs/BACKLOG.md:754,810`, `app/docs/RELATO.md:3390,3426`.

**(1) Já faz?** O TXT já recebe o filtro `STATUS_NO_TXT = ('aberto', 'aprovado')` pela montagem. O juiz ainda classifica fechamentos de todos os estados, contrariando a localização exigida pelo corte. `app/folha/export.py:801,828-839,881-911`, `app/docs/CORTES.md:658`.

**(2) Medida:** em 20/12 foram registradas 154 pessoas que poderiam mudar de porta na virada do relógio. O alcance exclusivo do filtro de status e seu delta em minutos [nao medido]. `app/docs/RELATO.md:3390`.

Sonda mínima:

- Chamar `classificar_export` sobre gravados e objetos destacados da recalculadora.
- Confrontar seu resultado com `montar_linhas_export`, indicando divergências de entrada por status, colaborador, competência e rubrica.
- Conferir também a segunda resposta do juiz, `travas_aprovacao`, e a igualdade do TXT.

`app/folha/export.py:804-859,881-897`, `app/core/juizes.py:338-339`.

**(3) Saída existente:** a correção cabe no juiz atual. Uma lista ao DP não resolve a divergência entre testemunhas. `app/docs/LEIS.md:60`, `app/docs/CORTES.md:658`.

**(4) Dependência:** proponho **FATIA DE O121**, que trabalha sobre a porta de geração do TXT e consome o mesmo veredito. Coordenar com ORDEM-CADASTRO-CELULA e a PIRAMIDE. Esse encaixe é proposta técnica. O registro existente ainda identifica RC1-6 como saldo próprio. `app/folha/views.py:207-260`, `app/docs/BACKLOG.md:810,1414-1416,2232`, `app/docs/RELATO.md:3426`, `app/docs/CORTES.md:970`.

**(5) Apetite:** proposta de uma volta depois da medida e do encaixe com a dona. Tocaria `folha/export.py`, `views.py`, `fora_da_folha.py`, testes e o texto da lei de 31/07. O corte exige TXT idêntico e competências 09/10 intactas. Qualquer alteração efetiva do gravado exportado exige `!`. `app/docs/CORTES.md:658`, `CLAUDE.md:193-196,277-283`.

## 10. FERIADO-RUBRICA-DO-FLAG-CORRENTE

**(0) Estado:** fechada sem obra em 13/12, às 22:22. O caso col940 pertence ao item G da FERIADO-K1-MOTOR. `app/docs/BACKLOG.md:819,2389`, `app/docs/PROMPTS.md:3166`.

**(1) Já faz?** Continua existindo a leitura do flag corrente. O caminho atual passa pelo fechamento, `particionar_ft`, `rubrica_da_folga` e `feriado_vira_folga`. O DNA gerado não contém aquele flag. `app/ponto/services/fechamento.py:1241-1264`, `app/ponto/calculador/regras.py:390-463`, `app/escala/models.py:1524-1555`, `app/ponto/management/commands/gerar_celulas.py:73-129`.

**(2) Medida:** em 15/11, zero mudanças atribuídas ao flag em 31 colab-competências. O único movimento, col940 em 09/2026, veio do fallback de dia de trabalho. `app/docs/BACKLOG.md:819`. Dias e minutos atribuíveis ao flag [nao medido].

Sonda mínima: medir a partição FT pela recalculadora em leitura, variando o flag somente em memória, e comparar os minutos de FT, HE de feriado e saldo. Identificar separadamente a ausência da célula pelo juiz `eh_dia_trabalho`. `app/ponto/calculador/regras.py:418-463`, `app/escala/models.py:1216-1243,1399,1516-1520`.

**(3) Saída existente:** fechamento da entrada. Novo caso de cadastro segue lista ao DP. `app/docs/BACKLOG.md:819`, `app/docs/LEIS.md:124`.

**(4) Dependência:** FOLGA-TRABALHADA-RESOLVE toca a fronteira de folga trabalhada. O saldo G já tem dona, FERIADO-K1-MOTOR. `app/docs/BACKLOG.md:1165,2389`.

**(5) Apetite:** zero voltas. Alterar DNA, vínculo, gravado exportado ou motor exige `!` no escopo correspondente. `CLAUDE.md:193-196`, `app/docs/LEIS.md:71`.

## 11. FRAC5-MINIMO-5

**(0) Estado:** viva guardada, sem construtor. A candidata `b7d6b6aed` depende de novo corte para pouso. `app/docs/BACKLOG.md:806`, `app/docs/CORTES.md:663`, `app/docs/PROMPTS.md:2290`.

**(1) Já faz?** Não. `violacoes_de_fracionamento` cobra o máximo de três frações e uma com pelo menos 14 dias. Falta o mínimo de cinco dias nas demais. `app/ferias/models.py:264-273,357-386`.

A regra dos cinco dias está registrada inclusive no inventário da CCT, como conflito do código atual. `app/docs/LEIS.md:852`.

**(2) Medida:** cinco agendados e zero com fração inferior a cinco dias em 14/11. O histórico completo, os colaboradores atingidos atualmente, dias e minutos [nao medido]. `app/docs/CORTES.md:663`, `app/docs/RELATO.md:17456-17462`.

Sonda mínima: chamar o juiz em todos os períodos aquisitivos com frações agendadas, em gozo ou concluídas. Identificar as frações de um a quatro dias aceitas, distribuir os dias pela competência e medir eventual repercussão na folha pela recalculadora. `app/ferias/models.py:264-273`, `app/ponto/services/fechamento.py:654-679`.

**(3) Saída existente:** aviso ao DP, seguido de eventual validação simples na origem. Há registro do aviso na fila da API-RETIDOS-ROTULO. `app/docs/RELATO.md:10312`, `CLAUDE.md:179-184`.

**(4) Dependência:** `AgendamentoFerias.clean` e seus escritores já constituem a origem da validação. A eliminação de leitores paralelos pode integrar a PIRAMIDE se confirmada no censo. `app/core/juizes.py:289`, `app/ferias/services.py:330-332,717-762,802`, `app/docs/CORTES.md:970`.

**(5) Apetite:** zero voltas agora. Se o novo corte autorizar após a medida, proposta de uma volta limitada ao juiz e às portas de agendamento, remarcação e aprovação. Arquivos `ferias/models.py`, `services.py`, `situacao.py`, templates e testes. `app/docs/BACKLOG.md:806`.

A regra material está identificada. Falta autorização de pouso, conforme o corte literal. `app/docs/CORTES.md:663`.

## 12. HJ-093

**(0) Estado:** absorvida pela JUSTIFICATIVA-PAGA-O-PERIODO em 13/12, às 23:42. A condição de retorno após HJ-090 está satisfeita documentalmente, pois HJ-090 pousou em 11/12. `app/docs/BACKLOG.md:816,2336,2570`, `app/docs/LEIS.md:142`.

**(1) Já faz?**

- **Pergunta:** sim. A resposta sem veredito permanece viva pelo juiz O168. A recusa administrativa exige motivo. `app/chamados/models.py:2082-2136`, `app/chamados/services/validacao.py:985-1021`, `app/docs/CORTES.md:651`.
- **Cadastro:**

[truncado em 20000 de 24615 caracteres]

## 23/12 13:50 · sessao ec410050f4a0 · - · - · origem=Ronald (tmux)

### RC1-6-EXPORT-FILTRO-NO-JUIZ

0. Viva, com saldo adicional da RAIOX-DIAS-DERIVA-FILA. PAR deixou de travar em 17/12. `app/docs/BACKLOG.md:754,810`.
1. O TXT filtra os estados previstos, porém a classificação ainda aceita todos os estados. O corte exige centralizar o filtro no juiz. `app/folha/export.py:801-839,881-911`; `app/docs/CORTES.md:658`.
2. Sonda somente leitura. Comparar `classificar_export` e `montar_linhas_export`, com fechamentos gravados e recalculados em memória, por competência. Contar pessoas divergentes, dias e minutos das rubricas e comparar TXT byte a byte. `app/ponto/services/fechamento.py:654-679`. Em 20/12, 154 pessoas poderiam mudar de porta caso a leitura atravessasse a virada do dia, risco do saldo RAIOX. Delta efetivo da RC1-6 [nao medido]. `app/docs/RELATO.md:3390`.
3. Cabe nas portas atuais do TXT. Preservar ambas as respostas do juiz, inclusive travas de aprovação. `app/folha/views.py:207-260`; `app/core/juizes.py:338-339`.
4. FATIA DE O121, com coordenação da K1 e dos selos da pirâmide. `app/docs/BACKLOG.md:1414,2232`; `app/docs/RELATO.md:3426`; `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:73-74`.
5. Teto proposto de uma volta, após as dependências. `folha/export.py`, `folha/views.py` e respectivos testes. TXT idêntico, 09/10 intactas conforme corte. Qualquer escrita em gravado exportado exige `!`. `app/docs/CORTES.md:658`; `CLAUDE.md:193-195,277-283`.

### FERIADO-RUBRICA-DO-FLAG-CORRENTE

0. Fechada sem obra em 13/12 às 22:22. G segue em sua própria decisão. `app/docs/BACKLOG.md:819`.
1. A dependência do flag corrente subsiste. `recalcular_fechamento_mes` chama `particionar_ft`, que lê `feriado_vira_folga` e consequentemente `trabalha_em_feriado` do vínculo. O DNA congela outros atributos. `app/ponto/services/fechamento.py:1241-1264`; `app/ponto/calculador/regras.py:418-463`; `app/escala/models.py:1524-1555`; `app/ponto/management/commands/gerar_celulas.py:73-129`.
2. Em 15/11, zero movimento pelo flag em 31 colab-comp. Col940 apresentou movimento no saldo da 09, de −4,24 para −6,44, pelo fallback de dia sem célula. `app/docs/BACKLOG.md:745,819`. Sonda contrafactual em memória isolando a flag na função `particionar_ft`, comparando minutos por rubrica e dias por competência. A fonte do fallback é `app/escala/models.py:1216-1243,1399-1520`. Minutos e exposição atual [nao medido].
3. Fecha pela medida. Eventual cadastro incorreto segue a lista ao DP. `app/docs/LEIS.md:124`; `CLAUDE.md:269-275`.
4. G transferida à FERIADO-K1-MOTOR por corte posterior. A FOLGA-TRABALHADA-RESOLVE altera a porta de decisão em folga. `app/docs/PROMPTS.md:3166`; `app/docs/BACKLOG.md:1165,2389`.
5. Zero voltas. Alterar retroativamente dados de escala, vínculo, gravado exportado ou motor exigiria `!`. `CLAUDE.md:193-195`.

### FRAC5-MINIMO-5

0. Viva guardada, sem autorização de pouso. FRAC5 original absorvida. `app/docs/BACKLOG.md:804,806`; `app/docs/PROMPTS.md:2290`.
1. O juiz verifica máximo de três frações e uma com pelo menos 14 dias. Uma fração adicional de 1–4 dias passa. `app/ferias/models.py:264-273,357-386`. Agendar chama `clean`, remarcar usa `_trocar_janela` e aprovar chama `full_clean`. `app/ferias/services.py:330-332,717-762,802`.
2. Em 14/11, cinco agendamentos, zero frações inferiores a cinco dias. `app/docs/CORTES.md:663`. Histórico [nao medido]. Sonda agrupa agendamentos válidos por período aquisitivo, roda `violacoes_de_fracionamento`, cruza frações de 1–4 dias com a grade real da competência, conta colabs/dias/minutos e compara abono em leitura. `app/ferias/models.py:264-273,362-365`; `app/folha/export.py:329-338`; `app/ponto/services/dia_pago.py:386-421`.
3. Aviso ao DP já previsto em `app/docs/RELATO.md:10312`. A autorização de construir e pousar a correção guardada depende de novo corte. `app/docs/RELATO.md:17456-17462`.
4. Dependência direta das cinco obras vivas [nao verificado]. A regra de fracionamento consta do conflito de CCT registrado. `app/docs/LEIS.md:852`.
5. Zero voltas independentes agora. Após nova medida e corte autorizando a cura, propor uma volta para `ferias/models.py`, `services.py`, `situacao.py` e testes. Cura na porta de férias sem alteração dos arquivos invioláveis, condicionada ao escopo do corte. `app/docs/BACKLOG.md:806`; `CLAUDE.md:193-195,277-283`.

### HJ-093

0. Absorvida pela JUSTIFICATIVA-PAGA-O-PERIODO, que permanece reaberta. `app/docs/BACKLOG.md:816,2570`; `app/docs/CORTES.md:709`.
1. A pergunta viva por resposta sem veredito está correta pela O168. `app/chamados/models.py:2082-2136`; `app/docs/CORTES.md:651`. O admin pode recusar com motivo. `app/chamados/services/validacao.py:985-1021`. A dimensão financeira permanece divergente da regra. A grade marca justificativa aprovada pelo dia, o cartório dispensa lâmpadas faltantes, o fechamento injeta datas justificadas, o motor abona dias previstos sem trabalho. `app/escala/utils.py:1317-1327,1386-1391`; `app/ponto/services/cartorio.py:860-891`; `app/ponto/services/fechamento.py:914-922`; `app/ponto/motor_calculo_v2.py:3001-3050`. A regra exige pagar o complemento até o previsto. `app/docs/CORTES.md:693`.
2. Em 13/12 às 23:42, 24 dias de 22 colabs em out/emp2. Minutos [nao medido], entregue [nao verificado]. `app/docs/BACKLOG.md:816`. Sonda pelo universo completo da competência, justificativas aprovadas `esqueci_saida` sem saída informada, cruzando atas com dispensa por justificativa, grade soberana, `por_dia_da_grade` e `recalcular_fechamento_mes(somente_leitura=True, retornar_objeto=True, calcular_devido=True)`. Medir dias, abono, faltas, DSR e minutos por competência, separando ausência de âncora. `app/ponto/models.py:120-154`; `app/folha/export.py:329-338`; `app/ponto/services/dia_pago.py:386-421`; `app/ponto/services/fechamento.py:654-679`.
3. Recusa humana e cadastro pela porta existente. Esqueci saída sem batida casada é CADASTRO pela regra. `app/docs/CORTES.md:614`. Cura financeira estrutural segue a dona.
4. FATIA DE JUSTIFICATIVA-PAGA-O-PERIODO. Coordenar a K1 para cobrança e marco da competência paga, e O121 se houver alteração nas portas humanas. `app/docs/BACKLOG.md:2570`; `app/docs/PROMPTS.md:4297`.
5. Propor uma volta de sonda e uma de cura na dona, após comprovação financeira. Possíveis arquivos `escala/utils.py`, `ponto/services/cartorio.py`, `fechamento.py`, `dia_pago.py` e testes. Motor ou gravado exportado exigem `!`. A condição histórica exige zero faltas inteiras adicionais, zero DSR perdido adicional e proteção das exportadas. `app/docs/CORTES.md:614,693`; `CLAUDE.md:193-195`.

| Obra | Viva | Saída | Medida | Próximo passo |
|---|---|---|---|---|
| RC1-6 | Sim | FATIA DE O121 | 154 risco de virada do relógio, delta [nao medido] | Sonda conjunta, `RELATO.md:3390` |
| FERIADO-RUBRICA | Não | FECHAR | 0/31 | Manter G na dona, `BACKLOG.md:819` |
| FRAC5-MINIMO-5 | Sim, guardada | LISTA AO DP | 0/5 agendamentos históricos | Medir e emitir aviso, `RELATO.md:10312` |
| HJ-093 | Não, absorvida | FATIA DE JUSTIFICATIVA-PAGA-O-PERIODO | 22 colabs, 24 dias, minutos [nao medido] | Sonda da dona e decisão humana, `BACKLOG.md:816` |

Nenhuma dessas quatro linhas prova dinheiro incorreto já entregue pela própria classe analisada. `app/docs/BACKLOG.md:806,810,816,819`; [nao verificado].

## 23/12 13:49 · sessao 704d88fd7971 · - · - · origem=Ronald (tmux)

| Linha | Viva independente | Saída | Medida | Próximo passo |
|---|---|---|---|---|
| DESLIGAR-LIQUIDA-TUDO | Não | FECHAR | 48 chamados de 10 desligados no saldo de 18/12. Dias/minutos [nao medido] | DRY administrativo. Passivo arquivado e aplicação proibida. Origem pousada. `BACKLOG.md:2074,2385`, `PROMPTS.md:3994`, `RELATO.md:14881` |
| HJ-091-REJEITADA-SOBREVIVE-A-JANELA | Não | LISTA AO DP | 18 candidatos, nenhuma sequência provada em 13/12. Minutos [nao medido] | Conferir aviso na edição. Preservação após saída e retorno da janela exige lei. `BACKLOG.md:750`, `ferias/views.py:525-530,560-565`, `ponto/services/ausencia.py:1711-1728` |
| PARIDADE-ABSOLVIDAS-168 | Não | FECHAR | 168 respostas, 70 colabs, 103 destinadas à obra BUG-PAR, comps 07–11. Dias/minutos [nao medido] | DRY pela porta existente, saldo entregue ao DP. `BACKLOG.md:752`, `RELATO-ARQUIVO.md:44841,46340-46342`, `CORTES.md:1003` |
| RAIOX-DIAS-DERIVA | Não | JA FAZ | Em 13/12, 148 colabs com contagem errada, 146 colabs e 620 dias divergentes. Minutos [nao medido] | Fechar original. Resíduo do relógio e leitura repetida na RC1-6. `BACKLOG.md:753-754`, `RELATO.md:9112,3390` |

As quatro consolidações completas, com caminhos, sondas, leis, dependências e limites das voltas, foram encaminhadas ao agente principal.

## 23/12 13:49 · sessao 7b5b3ef00235 · - · - · origem=Ronald (tmux)

- **SITUACAO-LEITOR-CRU** — não viva, pousada em 03/12 às 19:55. O juiz funciona por objeto e lote. Resta filtro cru por situação ativa na trava de âncora, cuja equivalência ao juiz exige medida e decisão de escopo. **JA FAZ**, 0 voltas da obra original. `app/docs/BACKLOG.md:755`, `app/colaboradores/services/desligamento.py:27`, `app/folha/export.py:928`.
- **PAR-CONFIRMADO-PELO-SUPERVISOR** — não viva, substituída pela PAR, posteriormente encerrada sem pouso. O resíduo HJ026 pertence à DIA-DA-BATIDA-JUIZ-UNICO. **FECHAR** a linha original, lista ao DP e fatia da dona. Medidos 2 colabs e 2.404 minutos nas competências 11 e 12, repartição [nao medido]. `app/docs/BACKLOG.md:761`, `app/docs/CORTES.md:804`, `app/docs/CORTES.md:810`, `app/docs/CORTES.md:907`.
- **RC1-2-VENCENDO-EXCLUI-VENCIDO** — não abre. O juiz exclui vencidos, mas o serviço e a lista possuem filtro divergente. 0 de 28 períodos afetados em 12/12. **FECHAR**, reabrir conforme a entrada vigente. `app/docs/BACKLOG.md:777`, `app/docs/RELATO.md:9228`, `app/ferias/models.py:255`, `app/ferias/services.py:256`, `app/ferias/views.py:64`.
- **RC1-3-FRACAO-14** — baixa em 12/12, texto alinhado ao juiz. **JA FAZ**, 0 voltas. A cobrança de cinco dias pertence à FRAC5-MINIMO-5. Medida anterior de cinco agendados, nenhum abaixo de cinco dias. `app/docs/RELATO.md:9223`, `app/docs/CORTES.md:663`, `app/templates/ferias/agendar.html:10`, `app/ferias/models.py:264`.

## 23/12 13:45 · sessao 82c7d8ebb1aa · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: medir o alcance atual e pedir ! para a cura na origem | onde: app/ponto/motor_calculo_v2.py:2217

## 1. Lei viva

**A L-084 responde ao caso. O desconto correto da pausa cadastrada é zero.**

| Grandeza | Minutos |
|---|---:|
| Trabalho entre 10:00 e 18:20 | 500 |
| Distância da entrada ao marco | 280 |
| Distância da saída ao marco | 280 |
| Desconto cadastral pela exceção L-084 | 0 |
| Trabalhado pela regra | **500** |

Fundamento: dado fornecido, `app/docs/LEIS.md:118` e `app/docs/PROMPTS.md:3996`.

### Confronto dos avais

| Fonte | Conclusão |
|---|---|
| `PROMPTS.md:3990` | Regra geral do desconto parcial, conforme o trecho alcançado. |
| `PROMPTS.md:3996` | Exceção expressa para dia L-084. Nomeia col1023 em 06/11 e 12/11. |
| `CORTES.md:859` e `CORTES.json:2819` | O aval posterior das 16:15 mantém col1023 de 06/11 entre os casos obrigatórios da L-084. |
| `LEIS.md:82,118` | Regra geral da pré-assinalação e regra do cadastro que não descreve o dia. |
| `BACKLOG.md:1957` | Registra expressamente a classe pausa × cadastro em dia L-084. |
| `PROMPTS.md:4175` | Autoriza a construção da fatia O49/L-031/L-032. Substitui a parte B do aval de 21/12 às 10:25. |
| `PROMPTS.md:4201` | Responde às duas perguntas de desenho registradas em `RELATO.md:149`. |
| `RELATO.md:14875` | Registra que a decisão específica da L-084 superou a c68. |

O anexo `x_2_aval_desenho.txt` declara expressamente que a resposta de 21/12 não constitui lei nova e remete ao item 2 do aval geral das 10:13 de 18/12. A pergunta registrada em `RELATO.md:149` trata da extensão do desconto e da indenização no turno curto.

Revogação da exceção L-084 por aval posterior: **[nao verificado]**.

**Veredito: a lei escrita responde. A lacuna é de implementação.** `app/docs/PROMPTS.md:3996`, `app/ponto/motor_calculo_v2.py:2157–2219`.

## 2. Caminho do código

### Origem e alimentação

| Etapa | Local |
|---|---|
| Carregamento das células, batidas apuráveis e vínculos | `app/ponto/services/fechamento.py:848–910` |
| Montagem do motor CCT com as células alimentadas | `app/ponto/services/fechamento.py:977–1011` |
| Apuração por fatia, sob o contexto das atas | `app/ponto/services/fechamento.py:400–424` |
| Montagem dos turnos pelo juiz | `app/ponto/motor_calculo_v2.py:976–991` |
| Associação do período ao dia da jornada | `app/ponto/motor_calculo_v2.py:2791–2798` |
| Classificação de folga e chamada de `calcular_periodo` | `app/ponto/motor_calculo_v2.py:2864–2879` |

### Onde nasce o desconto indevido

O escritor da decisão é `MotorBase._pausa_pre_assinalada`, em `app/ponto/motor_calculo_v2.py:2157`.

A função exige:

- célula alimentada, correspondente ao vínculo e com ata (`:2164–2180`);
- turno único, ausência de pausa batida e flag de indenização falsa (`:2182–2188`);
- resposta válida de `periodos_do_dia`, com pontas coincidentes (`:2190–2198`).

Em seguida lê as pausas declaradas, constrói as janelas, carimba `pausa_pre_assinalada_min` e devolve a interseção com o período efetivo. **Nesse caminho falta a pergunta à `_cadastro_nao_descreve`.** `app/ponto/motor_calculo_v2.py:2200–2219`.

Os dois ramos consumidores são:

- Comercial: `app/ponto/motor_calculo_v2.py:3663–3696`.
- 12x36: `app/ponto/motor_calculo_v2.py:3196–3239`.

Ambos descontam a pausa, gravam `intra_descontada` e alimentam o trabalhado, a base da HE e o noturno.

### Por que a L-084 existente não protege esse desconto

A janela de HE pergunta ao juiz pelas pontas reais em `app/ponto/motor_calculo_v2.py:1817–1829`. Sua resposta protege a geometria da janela. A decisão da pré-assinalação vem depois, em `:3663` ou `:3196`.

A pontualidade também pergunta ao juiz em `:2376`, mas pode retirar o marco de saída quando a saída está próxima do início da pausa, precisamente a classe do caso apresentado (`:2560–2565`).

Consequência: nem `_janela_fora_por_l084` nem a lista `dias_cadastro_x_realidade` constituem seleção completa para medir o problema. `app/ponto/motor_calculo_v2.py:1820–1829,2560–2565,3148`.

### Fixture versus produção

`PausaParcialCol1023PelaRegraTest` monta escala comercial, ata própria e janela HE desligada. Chama o motor real e o calculador, exigindo 480 trabalhados e zero de intra indenizada. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:39–125,737–753`.

Para as pontas exatas da fixture:

```text
500 minutos de envelope
− 20 minutos de pausa alcançada
= 480 minutos trabalhados
```

`app/ponto/motor_calculo_v2.py:2217–2218,3674–3691`.

**Em produção, o mesmo ramo existe.** Se a célula real satisfizer as guardas da função, ocorrerá o mesmo desconto. A ata, o DNA integral, o vínculo gerador e os segundos das batidas reais necessários para confirmar essa execução específica estão [nao verificado].

### Quem grava

| Destino | Local |
|---|---|
| Agregação das horas trabalhadas pelo motor | `app/ponto/motor_calculo_v2.py:324–325` |
| Gravação de `FechamentoMensal` | `app/ponto/services/fechamento.py:1265–1269,1423–1437` |
| Lavratura do dia pago, versão motor | `app/ponto/services/fechamento.py:1469–1506` |
| Alimentação do calculador pela pausa carimbada | `app/ponto/calculador/alimentacao.py:35–39,147–176` |
| Lavratura do oráculo | `app/ponto/services/fechamento.py:1520–1555` |
| Escrita de `DiaPago` | `app/ponto/services/dia_pago.py:364–382` |

O desconto nasce no motor e chega tanto ao mensal quanto à testemunha diária pelas respectivas portas. Os valores efetivamente gravados para col1023 estão [nao verificado].

## 3. Histórico e menor correção

### Onde a pergunta se perdeu

| Marco | Evidência |
|---|---|
| c64 | Barrada porque descontava pausa em dia L-084 e criava HE50. `app/docs/RELATO.md:14785` |
| c68 `5c4bd06b2` | Superada pelo aval específico das 11:43. `app/docs/RELATO.md:14872–14876` |
| c69 `d1d09c9f7` | Cura construída após esse aval. `app/docs/RELATO.md:14915` |
| c70 `96b3d9268` | Chegou a perguntar ao juiz em `turnos.py:1819`, ainda em candidata. `app/docs/RELATO.md:14941,14968` |
| c73 e voltas posteriores | Encerradas sem pouso. `app/docs/CORTES.md:859,977` |
| b1 `220d058f6` | Construção reduzida à pausa fixa. `app/docs/RELATO.md:12407` |
| `939e356b1` | Pouso documentado da b1 às 22:55 de 21/12. `app/docs/RELATO.md:12487` |

A b1 é o primeiro pouso documentado dessa construção reduzida. A cópia fornecida não contém histórico Git. O commit exato em que a consulta foi retirada ou deixou de ser incorporada está **[nao verificado]**. [nao verificado]

### Correção mínima proposta

1. **Origem.** Na função `_pausa_pre_assinalada`, antes de carimbar e devolver a janela, consultar `_cadastro_nao_descreve` com as pontas reais e os marcos datados pelo dia do turno. Reutilizar as funções de distância existentes. `app/ponto/motor_calculo_v2.py:2199–2219,2321–2337`, `app/ponto/janela_he.py:20–69`.

2. **Resposta.** Em dia L-084, impedir o desconto cadastral e preservar a valoração anterior determinada pelo aval. Publicar o dia em CADASTRO x REALIDADE pela origem existente, com deduplicação. `app/docs/PROMPTS.md:3996`, `app/ponto/motor_calculo_v2.py:1861–1884`.

3. **Testemunha.** Corrigir o gabarito de col1023 para 500 minutos trabalhados. Exigir desconto zero, HE e pendente iguais à main e publicação em CADASTRO x REALIDADE. Cobrir janela HE ligada e desligada, além do controle com cadastro que descreve o dia. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:737–753`, `app/docs/PROMPTS.md:3996`.

4. **Indenização e limite.** A retirada do carimbo também reabre o ramo anterior de intra suprimida, que influencia o limite de HE. É necessário conferir esse resultado contra a main. A c64 já demonstrou o efeito de retirar aquela indenização: 39,9 minutos indevidos de HE50. `app/ponto/motor_calculo_v2.py:3679–3690,3817–3824`, `app/docs/RELATO.md:14785`.

**Quem mais lê a decisão:**

- Teto da pontualidade: `app/ponto/motor_calculo_v2.py:1169–1178`.
- Agregação diária da HE: `app/ponto/motor_calculo_v2.py:3817–3824`.
- Calculador e releitura dos períodos: `app/ponto/calculador/alimentacao.py:147–176,627–638`, `app/ponto/calculador/periodo.py:761–783`.
- Lista CADASTRO x REALIDADE: `app/ponto/services/cxr_na_lista.py:79`.

**PAREI ! para construir.** A menor alteração proposta toca `motor_calculo_v2.py`. O aval das 11:20 de 21/12 era restrito àquela fatia, posteriormente encerrada. Exige aval explícito de Ronald. `CLAUDE.md:122–123`, `app/docs/PROMPTS.md:4175`, `app/docs/BACKLOG.md:2955`.

## 4. Sonda da frota

Existe uma medida histórica, registrada em `app/docs/RELATO.md:14901`, feita em 18/12 sobre a candidata c68.

| Comp. | Colabs L-084 | Dias L-084 | Minutos |
|---|---:|---:|---:|
| 10 | 11 | 23 | 596 |
| 11 | 6 | 9 | 191 |
| 12 | 5 | 6 | 112 |

Esses números abrangem a sondagem histórica da pausa em parte. A reprodução na árvore atual está [nao verificado].

### Sonda proposta

Duas etapas para reduzir o custo:

- Selecionar candidatos pelo juiz da ata e pelo mesmo juiz L-084, incluindo a margem de segundos que a ata perde ao registrar HH:MM. `app/ponto/juiz_batida.py:89–110,225`, `app/ponto/motor_calculo_v2.py:2196–2198`.
- Apurar somente as competências dos colaboradores candidatos pela `autoridade_do_periodo` e somar o desconto realmente devolvido pelo motor. `app/ponto/services/espelho.py:1031,1239–1259`, `app/ponto/calculador/alimentacao.py:35–39`.

```python
import signal
from collections import defaultdict

from django.db import connection, transaction

from escala.models import CelulaDia
from ponto.calculador.alimentacao import pausas_descontadas_do_motor
from ponto.calculador.nucleo import periodos_do_resultado
from ponto.janelas import periodo_apuracao, janela_fechamento
from ponto.janela_he import marco_de_saida, minutos_ate_o_marco
from ponto.juiz_batida import periodos_do_dia
from ponto.motor_calculo_v2 import MotorBase, localizar
from ponto.services.espelho import autoridade_do_periodo

ANO = 2026
MESES = (10, 11, 12)


def prazo(signum, frame):
    raise SystemExit("INCOMPLETA: prazo da sonda excedido")


def distancias(cel, entrada, saida):
    ec = cel.escala_geradora
    cels = {(cel.colaborador_id, cel.data): cel}
    hi, hf, _, _ = ec.marcos_do_dia(cel.data, celulas=cels)

    if hi is None or hf is None:
        return None, None

    e, s = localizar(entrada), localizar(saida)
    ms = marco_de_saida(s, hi, hf, e, cel.data)
    return (
        -minutos_ate_o_marco(e, hi, cel.data),
        (ms - s).total_seconds() / 60,
    )


signal.signal(signal.SIGALRM, prazo)
signal.alarm(50)

try:
    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL "
                "REPEATABLE READ, READ ONLY"
            )
            cursor.execute("SET LOCAL statement_timeout = '4s'")
            cursor.execute("SET LOCAL lock_timeout = '2s'")

        juiz = MotorBase()
        candidatos = {}
        janelas = {}
        dias_candidatos = set()
        totais = defaultdict(float)

        inicio = periodo_apuracao(10, ANO, 2)[0]
        fim = periodo_apuracao(12, ANO, 28)[1]

        qs = CelulaDia.objects.filter(
            data__range=(inicio, fim),
            escala_geradora__isnull=False,
            escala_geradora__tipo_escala__intervalo_indenizavel=False,
            ata__has_key="lampadas",
        ).select_related(
            "escala_geradora__tipo_escala",
            "colaborador__empresa",
        )

        # Primeira passagem: candidatos pela célula real.
        for cel in qs.iterator(chunk_size=2000):
            col = cel.colaborador
            ec = cel.escala_geradora
            cels = {(col.pk, cel.data): cel}

            if not ec.pausas_do_dia(cel.data, celulas=cels):
                continue

            r = periodos_do_dia(
                cel, ec.tipo_escala, com_intervalo=False
            )
            if (
                r["desalinhado"] or r["em_aberto"]
                or r["nao_sei"] or r["orfas"]
                or not r["entrada"] or not r["saida"]
            ):
                continue

            de, ds = distancias(cel, r["entrada"], r["saida"])
            if de is None or ds is None:
                continue

            # Margem conservadora para os segundos ausentes da ata.
            if not any(
                juiz._cadastro_nao_descreve(de + a, ds + b)
                for a in (-1, 1)
                for b in (-1, 1)
            ):
                continue

            for mes in MESES:
                chave = (col.empresa_id, mes)
                if chave not in janelas:
                    janelas[chave] = janela_fechamento(
                        mes, ANO, col.empresa
                    )
                ini, f = janelas[chave]
                if ini <= cel.data <= f:
                    candidatos[col.pk, mes] = (col, ini, f)
                    dias_candidatos.add((mes, col.pk, cel.data))

        # Segunda passagem: desconto efetivo pelo motor real.
        for (cid, mes), (col, ini, f) in candidatos.items():
            aut = autoridade_do_periodo(
                col, ini, f, competencia=(ANO, mes)
            )

            for p in periodos_do_resultado(aut.resultado):
                if p.pausa_pre_assinalada_min is None:
                    continue

                desconto, _ = pausas_descontadas_do_motor(p)
                if desconto <= 0:
                    continue

                dia = aut.resultado.dia_da_jornada[id(p)]
                if not ini <= dia <= f:
                    continue

                cel = aut.celulas[cid, dia]
                de, ds = distancias(cel, p.entrada, p.saida)

                if juiz._cadastro_nao_descreve(de, ds):
                    assert (mes, cid, dia) in dias_candidatos
                    totais[mes, cid, dia] += desconto

        transaction.set_rollback(True)

    for mes in MESES:
        linhas = {
            (cid, dia): minutos
            for (m, cid, dia), minutos in totais.items()
            if m == mes
        }
        print(
            "COMP", mes,
            "COLABS", len({cid for cid, dia in linhas}),
            "DIAS", len(linhas),
            "MINUTOS", round(sum(linhas.values()), 2),
        )

    print("COMPETENCIAS_APURADAS", len(candidatos))
    print("DIAS_CANDIDATOS", len(dias_candidatos))
    print("COMPLETA")

finally:
    signal.alarm(0)
```

A sonda usa o corte de cada empresa (`app/ponto/janelas.py:22–66`), o dia atribuído pelo motor e o leitor único do desconto (`app/ponto/calculador/alimentacao.py:35–39`).

O corpo é compatível com o molde `bin/sombra.sh --rodar`, identificado em `bin/sombra.sh:612–628`. Para execução sem alteração dos dados de apuração da sombra, há também `bin/sonda_leitura.sh --sombra`, pois o `--rodar` repõe a lavra antes de executar a sonda (`bin/sombra.sh:136–173,624`).

Execução, contagens atuais e conclusão integral em menos de um minuto: **[nao verificado]**. O limite de tempo proposto interrompe a sonda antes de publicar contagens incompletas.

Nenhum arquivo foi criado ou alterado durante esta leitura.

## 23/12 13:42 · sessao a065fa082653 · - · - · origem=Ronald (tmux)

**Achado:** a cópia não consulta `_cadastro_nao_descreve` antes de descontar a pausa pré-assinalada. `app/ponto/motor_calculo_v2.py:2157–2219`.

- **Insumo de produção.** O fechamento carrega células em lote, batidas apuráveis e vínculos, fornece as células ao motor e executa `apurar_por_fatia`. Cada fatia executa `calcular_mes`, sob o contexto das atas julgadas. `app/ponto/services/fechamento.py:848–857`, `:874–886`, `:906–910`, `:977–1011`, `:400–424`.
- **Geometria.** O motor consulta o juiz de turnos, monta períodos, atribui o dia da jornada e determina se é folga antes de chamar `calcular_periodo`. `app/ponto/motor_calculo_v2.py:976–991`, `:2734–2744`, `:2791–2798`, `:2864–2879`.
- **Desconto.** `_pausa_pre_assinalada` exige célula correspondente ao vínculo, ata válida, escala não indenizável, turno único, ausência de pausa batida, ausência de órfãs e pontas coincidentes. Lê pausas do DNA, monta janelas e devolve a interseção com o período efetivo. A L-084 está ausente desse julgamento. `app/ponto/motor_calculo_v2.py:2164–2219`, `app/escala/models.py:1336–1349`. Comercial e 12x36 descontam os minutos na origem, carimbam segmentos e calculam trabalhado, base HE e noturno. `app/ponto/motor_calculo_v2.py:3196–3239`, `:3663–3696`.
- **Fixture.** O teste chama motor real, mas constrói empresa com janela desativada, escala comercial 6x1, DNA e ata próprios. Depois chama o mesmo caminho de alimentação e rubricas usado na lavratura do oráculo. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:39–62`, `:75–125`, `:743–753`. A classe do motor, os segundos das batidas e a ata efetiva de produção permanecem [nao verificado].
- **Testemunha e escrita.** `ResultadoMes.horas_trabalhadas` soma minutos dos períodos. O fechamento grava o mensal e lavra `DiaPago` motor, depois oráculo. O oráculo lê os carimbos, desconta a pausa pela composição dos segmentos e consome a decisão de intra indenizada do motor. `app/ponto/motor_calculo_v2.py:324–325`, `app/ponto/services/fechamento.py:1265–1269`, `:1423–1437`, `:1469–1506`, `:1520–1555`, `app/ponto/calculador/alimentacao.py:35–39`, `:147–176`, `:341–353`, `:627–638`, `app/ponto/calculador/regras.py:863`, `:885–901`, `app/ponto/services/dia_pago.py:184–197`, `:341–349`, `:364–382`.

**Atenção à sonda e à cura.** A HE consulta L-084 apenas quando a janela está ativa e vigente. O primeiro ramo registra `_janela_fora_por_l084` e retorna. A pontualidade pode recusar o marco de saída porque 18:20 está dentro do raio de 90 minutos da pausa das 18:00. Assim, a lista CXR não constitui seleção completa dos dias L-084. A sonda deve usar as pontas reais e o juiz `_cadastro_nao_descreve`, com os marcos posicionados no dia da jornada pelas funções existentes. `app/ponto/motor_calculo_v2.py:1632–1638`, `:1817–1829`, `:2560–2565`, `:2605`, `app/escala/regua_defesa.py:387`, `:437–451`, `app/ponto/janela_he.py:20–69`.

O carimbo pré-assinalado também interfere na indenização e no limite de HE, além do desconto. Se retirado, reaparece o ramo anterior de intra suprimida, que pode alterar o limite. A cura deve provar o resultado de todas essas rubricas e a publicação CXR. `app/ponto/motor_calculo_v2.py:2089–2127`, `:3679–3690`, `:3817–3824`, `:3146–3149`, `app/ponto/calculador/regras.py:885–901`.

## 23/12 13:42 · sessao bafb19f1e209 · V3-BATERIA-DE-CASOS-PELA-REGRA · construtor · origem=Code

RESUMO: verde | proximo: Code repetir recorte, mutantes e suite inteira, seguido do opus verificador | onde: app/ponto/tests/test_v3_dobra_split_noturno_porta.py:183

- **R-1:** S2 retirado. S1 e gêmeo preservados (`app/ponto/tests/test_v3_dobra_split_noturno_porta.py:230`).
- **R-2 e R-3:** col1023 e col879 retirados. Ambos os arquivos conferidos byte a byte contra `b83ca6726` (`app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:733`, `app/ponto/tests/test_o280_bateria_da_lei.py:6304`).
- **R-4:** referência ao fundamento da deduplicação acrescentada à docstring (`app/ponto/tests/test_bateria_lavratura.py:1623`).
- **R-5:** S4 e sábado intactos (`app/ponto/tests/test_inventario_escala.py:530`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:306`).

**Mutante MA:** conservar a segunda saída, às 21:02, produz 662 contra 660, conforme o anexo `x_1_verificador.md`, seção 3 (`app/escala/utils.py:1483`).

RED, mutantes e suíte nesta volta: [nao verificado]. [nao verificado]

## 23/12 13:42 · sessao a0eb4fc76f1d · - · - · origem=Ronald (tmux)

**Histórico:** a cópia não contém repositório Git. O commit exato que introduziu ou retirou a pergunta está [nao verificado]. [nao verificado]

A documentação permite localizar a sequência.

- A c64 descontava a pausa em dia L-084 e foi bloqueada. `app/docs/RELATO.md:14785`.
- A c68 (`5c4bd06b2`) foi superada pelo aval específico da L-084. `app/docs/RELATO.md:14872-14876`.
- A c69 teve RED `8ab3debb1` e cura `d1d09c9f7`. A c70 teve RED `21901a81c` e cura `96b3d9268`. A c70 perguntava a `_cadastro_nao_descreve` em `turnos.py:1819`, segundo o registro da volta ainda vermelha. `app/docs/RELATO.md:14915,14941,14968`.
- As primeiras tentativas foram encerradas sem pouso. `app/docs/CORTES.md:859,977`.
- A b1 (`220d058f6`), restrita à pausa fixa, pousou em `939e356b1`, em 21/12 às 22:55. `app/docs/RELATO.md:12407,12487`. A obra foi posteriormente fechada. `app/docs/BACKLOG.md:2955`.

**Correção mínima proposta:** inserir a consulta à autoridade existente dentro de `_pausa_pre_assinalada`, antes do carimbo, usando as pontas reais e o dia do juiz. Reutilizar os marcos datados e a função de distância empregados pela janela de HE. `app/ponto/motor_calculo_v2.py:1805-1820,2190-2219,2321-2337`; `app/ponto/janela_he.py:20-69`.

A consulta deve funcionar também com a janela HE desligada, pois a janela retorna antes de perguntar à L-084 quando não encontra empresa habilitada. `app/ponto/motor_calculo_v2.py:1791-1793`.

A testemunha é composta pelo carimbo da pré-assinalação, as janelas financeiras e o caso das duas pontas afastadas. Corrigir o gabarito de 480 para 500, incluir contraprova de dia descrito e exigir a publicação em CADASTRO x REALIDADE. `app/ponto/motor_calculo_v2.py:2217-2230`; `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:737-753`; `app/docs/RELATO.md:4139-4141`.

Os leitores são os dois ramos do motor, o adicional noturno, o teto da pausa batida, a agregação diária e o calculador. `app/ponto/motor_calculo_v2.py:1149,1169-1178,3196-3198,3663-3665,3817`; `app/ponto/calculador/alimentacao.py:128,150-152,557`; `app/ponto/calculador/periodo.py:766-772,797`; `app/ponto/calculador/regras.py:414,460,963`.

**Exige ! novo de Ronald.** A correção proposta toca o motor. O aval de 21/12 era específico daquela fatia, já fechada. `CLAUDE.md:122-123`; `app/docs/PROMPTS.md:4175`; `app/docs/BACKLOG.md:2955`.

## 23/12 13:41 · sessao d809af7bc37c · - · - · origem=Ronald (tmux)

**DECIDIDO PELA LEI L-084.** As duas pontas do caso col1023 distam 280 minutos. A pausa cadastrada deve descontar zero e o dia contabiliza 500 minutos trabalhados, pelas batidas fornecidas e pela exceção nominal. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:3996`.

- `PROMPTS.md:3990` estabelece a regra geral de desconto parcial. `:3996` resolve expressamente a exceção L-084. `:4175` autoriza reconstruir a fatia O49/L-031/L-032. `:4201` reafirma o desconto parcial no contexto da pergunta de desenho.
- `CORTES.md:859` e `CORTES.json:2819` reafirmam que o caso col1023 de 06/11 pertence à matriz L-084 da refatoração no juiz.
- `LEIS.md:82` registra a regra geral. `:118` define o cadastro que não descreve o dia. `:140` exige corte literal para lei nova. `:555` registra a refatoração como corte de obra.
- `BACKLOG.md:1957` registra expressamente a classe pausa × cadastro em dia L-084. `:2955` registra o encerramento da obra e a passagem dos saldos do calculador à bateria V3.
- `RELATO.md:14875` confirma que o aval L-084 tornou a candidata c68 superada. `:149` delimita as duas perguntas de desenho posteriores. `:131` registra a resposta geral de 21/12. `:4140` confirma a obrigação de publicar o dia em CADASTRO × REALIDADE.

A revogação da exceção nominal está [nao verificado]. A lei escrita responde ao caso.

A medição histórica registrada em `RELATO.md:14901` encontrou 23, 9 e 6 dias L-084 com pausa em parte nas comps 10, 11 e 12, respectivamente, com 596, 191 e 112 minutos. Esses números pertencem à sombra de 18/12. Sua reprodução pelo código do hash atual está [nao verificado].

## 23/12 13:38 · sessao d234bb87fa9a · V3-BATERIA-DE-CASOS-PELA-REGRA · verificador · origem=Code

RESUMO: bloqueia 4 | fila 2 | proximo: corrigir os casos S2, col1023 e col879, repetir recorte e mutantes, colher suite inteira a parte | onde: app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:738

## 1. Conferência dos sete casos pela regra

| Caso | Conta pela regra | Veredito |
|---|---|---|
| S1 | 240 + 180 = 420 minutos noturnos. 420 × 60 ÷ 52,5 = **480** legais. | Correto. `app/docs/LEIS.md:85`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:223` |
| S2 | Pausa integral: 0 + 60 = **60**. Pausa de 20: 40 + 60 = **100**. | A aritmética fecha. A vigência e a classificação da fixture precisam de correção. `app/docs/LEIS.md:80`, `app/docs/PROMPTS.md:299` |
| S4 | 12x36: 22–05 = **420** legais. 6x1: 420 − 60 = 360; 360 × 60 ÷ 52,5 = **411,428571** legais. | Correto. `app/docs/LEIS.md:86`, `app/ponto/tests/test_inventario_escala.py:530` |
| Sábado | 08–12, sem pausa declarada = **240** minutos. | Correto. `app/docs/LEIS.md:71`, `app/docs/CORTES.md:811`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:279` |
| col1023 | 10–18:20 = **500** minutos. As duas pontas distam 280 minutos dos marcos. Aplica-se L-084. | **BLOQUEIA 2.** `app/docs/PROMPTS.md:3996` |
| col211 | 19–07 = 720; pausa 21–22 = 60; líquido **660**. | Correto, com ressalva sobre a lei citada. `app/docs/CORTES.md:737`, `app/ponto/tests/test_bateria_lavratura.py:1619` |
| col879 | Jornada prevista de 480 minutos. Cauda de 08:00 do dia 17 até 05:27 do dia 18 = **1.287** minutos. | **BLOQUEIA 3 e 4.** `app/ponto/tests/test_o280_bateria_da_lei.py:6333`, `:6344` |

### BLOQUEIA 1 — S2 usa uma competência fora da vigência citada

O aval da folga trabalhada estabelece vigência a partir da competência 10. A fixture usa 01/09, pertencente à competência 09 pelo corte 21. `app/docs/PROMPTS.md:299`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:253`, `app/ponto/tests/test_o280_bateria_da_lei.py:1155`, `app/ponto/janelas.py:22`.

**Contraexemplo:** uma implementação que aplique corretamente a regra a partir da competência 10 pode continuar falhando nesse teste. [nao verificado]

Além disso, a fixture injeta manualmente os períodos normal e FT no mesmo dia. Para aquele único vínculo, o motor consulta o mesmo dia da jornada para classificar ambos os períodos. O teste exercita a composição de rubricas depois da classificação. A origem dessa combinação pelas batidas apresentadas permanece [nao verificado]. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:257`, `app/ponto/motor_calculo_v2.py:2864`.

### BLOQUEIA 2 — col1023 afirma o número contrário ao corte nominal

O teste utiliza o aval das 10:13 de 18/12, que manda descontar somente o trecho alcançado da pausa. Às 11:42 houve resposta específica determinando que, em dia L-084, a pausa pré-assinalada não seja descontada pelo cadastro. O texto nomeia expressamente col1023 em 06/11. `app/docs/PROMPTS.md:3990`, `:3996`.

**Contraexemplo:** entrada 10:00 contra 14:40 e saída 18:20 contra 23:00. Ambas as distâncias são 280 minutos, superiores ao limite de 180 da L-084. Pela exceção nominal, são 500 minutos trabalhados. `app/docs/LEIS.md:118`, `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:745`.

Os avais gerais posteriores reafirmam o desconto parcial e intra zero. Uma revogação expressa da exceção nominal [nao verificado]. `app/docs/PROMPTS.md:4175`, `:4201`.

O MB demonstra sensibilidade ao desconto duplicado, com 460 contra 480. Esse resultado ainda carece do gabarito correto pela L-110. `x_6_provas.txt:6`, `app/docs/LEIS.md:138`.

### BLOQUEIA 3 — col879 tem geometria e decisão incompatíveis com o gabarito

O corte determina HE zero e 747 minutos pendentes. A fixture descreve uma cauda de 1.287 minutos e fornece 747 como argumento da autorização. A porta guarda esse argumento como fotografia da decisão. `app/docs/CORTES.md:869`, `app/ponto/tests/test_o280_bateria_da_lei.py:6344`, `:6361`, `app/ponto/portas/he.py:183`.

**Contraexemplo:** os próprios 120 + 1.167 minutos do gêmeo totalizam 1.287, diferença de 540 minutos perante o corte. `app/ponto/tests/test_o280_bateria_da_lei.py:6391`.

Há ainda uma recusa administrativa vigente no dia 16. Mesmo corrigindo a herança da jornada, o retrato consulta essa recusa pela data e publica `nao`. A revogação automática existente alcança recusas do sistema. O fundamento para transformar essa recusa administrativa em `sem_decisao` permanece [nao verificado]. `app/ponto/tests/test_o280_bateria_da_lei.py:6359`, `app/ponto/services/he_pendente_lavrado.py:103`, `app/ponto/portas/he.py:520`.

### BLOQUEIA 4 — col879, a montagem e o controle

A ata é produzida manualmente com as primeiras quatro batidas. Ficam ausentes os minutos realizados e o registro das sobras. O escritor de produção grava esses campos, inclusive quando vazios. O leitor aceita a ata incompleta e assume realizado zero na ausência do campo. `app/ponto/tests/test_o280_bateria_da_lei.py:6351`, `app/ponto/services/cartorio.py:778`, `app/escala/services/leitor_celula.py:553`.

A produção gerar essa ata para as seis batidas apresentadas está [nao verificado].

**Contraexemplo:** um calculador que continuasse pagando 1.287 minutos mesmo sem a autorização do dia 17 poderia deixar o controle verde. O controle descarta justamente as quatro rubricas de HE e cobra apenas `(5, 'nao')`, decorrente da ponta de entrada. `app/ponto/tests/test_o280_bateria_da_lei.py:6393`, `app/ponto/janela_he.py:282`.

### FILA 1 — col211, referência incompleta

O número 660 encontra fundamento adicional no corte que dá preferência à batida mais próxima do marco. A saída de 21:00 coincide com o marco e a de 21:02 está dentro do mesmo grupo de 15 minutos. `app/docs/CORTES.md:737`, `app/escala/orfa_classe.py:16`.

A LEI-PAR-ANINHADO trata de uma **pausa inteira** contida em outra. O teste apresenta somente uma saída interior repetida. `app/docs/PROMPTS.md:2003`, `app/ponto/tests/test_bateria_lavratura.py:1614`.

**Contraexemplo para ampliar a cobertura:** acrescentar S21:15/E21:35 dentro da pausa externa 21–22. Isso exercitaria o par interno completo.

### FILA 2 — sábado, contrato histórico concorrente

O teste antigo já exige 60 minutos do leitor datado diante de um override vazio. Quando o leitor passar a responder zero pela regra, esse teste antigo também precisará ser revisto na obra de correção. `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:189`, `:203`, `:306`.

## 2. Expected failures e gêmeos

O recorte fornecido terminou com 326 testes, 15 skips e 18 expected failures. Os cinco pinos novos possuem gêmeos que chamam os mesmos auxiliares. `x_6_provas.txt:2`. [nao verificado]

| Pino | Falha esperada pela leitura | Gêmeo de hoje |
|---|---|---|
| S1 | Primeira asserção, 420 contra 240. | 240 e 274,285714. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:238` |
| S2 | Asserção da tupla 60/100 contra 0/0. | 0 e 0. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:281` |
| S4 | Segunda asserção, 420 contra 480. | 411,428571 e 480. `app/ponto/tests/test_inventario_escala.py:535` |
| Sábado | Segunda posição da tupla, zero contra 60. | `(0, 60, 0, 240)`. `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:302` |
| col879 | Asserção final da tupla divergente. | `(120, 1167, 0, 0, 5, 'nao')`. `app/ponto/tests/test_o280_bateria_da_lei.py:6388` |

Nenhuma exceção de montagem compartilhada foi identificada nesses cinco auxiliares após a v2. Os gêmeos também executam as importações, consultas e asserções intermediárias. Os tracebacks individuais dos expected failures permanecem [nao verificado].

Os relógios estão congelados. O S4 associa resultados por data e usa `assertAlmostEqual`. O S2 usa `id()` somente para associar os objetos da própria execução. As tuplas de minutos dos demais gêmeos utilizam valores inteiros esperados. `app/ponto/tests/test_inventario_escala.py:494`, `:524`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:182`, `:269`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:260`, `app/ponto/tests/test_o280_bateria_da_lei.py:6307`.

Uma correção que satisfaça integralmente a asserção normativa torna o gêmeo incompatível e produz `unexpectedSuccess`. No S2 e col879, os bloqueios acima podem impedir que uma implementação correta da regra satisfaça a fixture problemática. `app/ponto/tests/test_o280_bateria_da_lei.py:50`.

## 3. col211 e MA

A batida interior efetivamente influencia o caminho exercitado. MA altera a deduplicação para conservar a segunda saída, às 21:02, e o teste cai por **662 != 660**. `app/escala/utils.py:1483`, `x_6_provas.txt:3`, `:6`.

A retirada do expectedFailure do col211 é justificada para esse caso específico. A cobertura do aninhamento integral permanece conforme a FILA 1. `app/ponto/tests/test_bateria_lavratura.py:1619`.

## 4. Integridade do diff e dados pessoais

- O diff fornecido é aditivo nos seis arquivos autorizados. Não há alteração de teste antigo identificada nele. Comparação independente contra a base [nao verificado]. [nao verificado]
- Os novos nomes são nomes de fixture. Existem CPF literais na cópia, com padrão numérico aparentemente construído. A origem fictícia dos números e sua eventual correspondência com pessoas reais permanecem [nao verificado]. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:195`, `app/ponto/tests/test_inventario_escala.py:503`, `app/ponto/tests/test_o280_bateria_da_lei.py:6338`.
- Nenhum relógio solto identificado nos casos novos, incluindo o congelamento local do col211. `app/ponto/tests/test_bateria_lavratura.py:1604`.

## 5. S3

A exclusão está expressa no contrato v1, decisão D-8. A falta de resposta normativa também está registrada em `app/docs/PROMPTS.md:4215`, que retira o número proposto para o dia misto e encaminha a pergunta da L-093 ao BACKLOG.

A exclusão está correta.

**Conclusão:** o recorte e os dois mutantes têm as provas fornecidas em `x_6_provas.txt:2`. Os quatro bloqueios são de conteúdo e montagem dos testes. A suíte inteira fica em `proximo:`, pendente de resultado [nao verificado]. [nao verificado]

## 23/12 13:34 · sessao 2afa463642ee · ORDEM-CADASTRO-CELULA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suite e conferir o G-4 | onde: app/chamados/services/fio.py:607

### G-1 e G-2 — Executados

`empresas_exportadas_no_escopo` restaurada byte a byte ao texto de `b83ca6726`. O restante de `fechamento.py` foi conferido byte a byte contra a BASE.

Diff final da volta de quatro linhas adicionadas e quatro retiradas, exclusivamente em `app/ponto/services/fechamento.py:1880`.

### G-3 — Respostas da guarda

| Cenário | Fonte K10 | `exportada` | Guarda de exportação |
|---|---|---|---|
| Marca ativa, sem TXT | `paga_fora_do_sistema` | False | Não inclui |
| TXT vigente e marca ativa | `exportacao` | True | Inclui |
| TXT vigente e holerite publicado | `exportacao` | True | Inclui | [nao verificado]

O TXT tem precedência sobre a marca no K10. A guarda responde como na main nesses três cenários, considerando os mesmos dados. Referências `app/folha/services/competencia_paga.py:57`, `app/ponto/services/fechamento.py:1902` e `app/ponto/services/fechamento.py:1926`.

### G-4 — Diff contra `b83ca6726`

Inventário de produção obtido por `git diff --name-only b83ca6726 -- app ':!*/tests/*' ':!app/docs'`.

| Arquivo e função | Resposta sem marca |
|---|---|
| `app/chamados/services/fio.py:607` — `montar_chamados_fio` | **Diferente.** Com cabeçalho fechado e sem alvo da porta, o formulário passa a aparecer e usa o contador do cabeçalho. |
| `app/ponto/management/commands/materializar_turnos.py:37` — `handle` | Igual. Preserva os vetos por TXT vigente e holerite publicado. |
| `app/folha/models.py:233` — `anotar_vigencia` | Igual na chamada padrão. A opção `acervo_completo` acrescenta eleição pela leitura já realizada. |
| `app/ponto/services/fechamento.py:1880` — `empresas_exportadas_no_escopo` | Corpo idêntico. Mesma resposta com dados estáveis. |
| `app/ponto/services/fechamento.py:1905` — `marcos_da_competencia` | Marco visual diferente por decisão da K1. |
| `app/chamados/services/cobranca_folha.py:39` — `muda_a_folha` | Mesmo predicado com dados estáveis, acrescentando motivo e destino. |
| `app/chamados/views_cobrar.py:24` — `cobrar_chamado` | Diferente. Passa a recusar cobrança individual com TXT vigente. |
| `app/chamados/views_cobrar.py:69` — `cobrar_massa` | Acrescenta informações de exclusão à resposta. |
| `app/templates/chamados/painel_gestao.html:69` | Acrescenta a lista de excluídos na confirmação da cobrança. |
| `app/core/juizes.py:367` | Novo registro do K10. |
| `app/core/portas.py:78` | Novo registro da entidade e da porta de escrita. |
| `app/folha/admin.py:24` | Novos métodos administrativos do cadastro da marca. |
| `app/folha/services/competencia_paga.py:23` | K10 e suas funções auxiliares são novos. |
| `app/folha/migrations/0014_competenciapagaforadosistema.py:10` | Nova operação de esquema. |

**Outro achado independente da marca:** `app/core/censo_escritas.py` também mudou.

- `__init__`, `_colher_ligacoes` e `visit_ClassDef` passam a registrar modelos do admin e origem dos parâmetros (`:293`, `:410`, `:507`).
- `_modelos_do_admin`, `visit_Call` e `_escrita_do_admin` passam a reconhecer escritas administrativas (`:517`, `:559`, `:609`).
- `_candidatos_por_vinculo`, `_valor_dos_vinculos` e `_projecao` passam a compartilhar a resolução de vínculos, inclusive parâmetros (`:637`, `:667`, `:690`).

O resultado do censo pode mudar independentemente da existência de marca. Inventário executado [nao verificado].

Há ainda uma diferença possível sob concorrência na guarda. O K10 julga a fotografia de TXT já lida, enquanto a leitura direta do K6 consulta novamente o acervo na anotação de vigência. A igualdade em todas as intercalações concorrentes permanece [nao verificado]. Referências `app/folha/models.py:242`, `app/folha/export.py:702` e `app/folha/tests/test_competencia_ja_paga.py:103`.

### RED e mutante

Nenhum teste foi alterado. O mutante consiste em recolocar o import de `competencia_entregue` na função restaurada e retornar diretamente pelo K6. [nao verificado]

Os selos existentes fornecem a resposta por `marcos_da_competencia`, conforme `app/chamados/tests/test_e4_backfill_porta_c3.py:774` e `app/chamados/tests/test_e4_backfill_guarda_competencia.py:37`.

Suíte, motivo individual dos 22 vermelhos e morte do mutante [nao verificado]. A certificação fica com o Code e o verificador. [nao verificado]

_6821 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
